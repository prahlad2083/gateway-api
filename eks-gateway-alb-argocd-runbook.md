# EKS Gateway API + AWS ALB + Argo CD (HTTP) — End-to-End Runbook

> Region used in this example: `ap-south-1`  
> Namespace: `argocd`  
> GatewayClass: `aws-alb`  
> Gateway: `argocd-gateway`  
> HTTPRoute: `argocd-route`  
> Backend Service: `argocd-server`
>
> Replace the cluster name and AWS account-specific values with your own. These steps create an **internet-facing HTTP ALB**. For production, configure HTTPS with ACM and restrict access to the Argo CD UI.

---

## 0. Architecture

```text
Browser
   |
   | HTTP :80
   v
Internet-facing AWS Application Load Balancer
   |
   | Listener rule created by AWS Load Balancer Controller
   v
Target Group (target type: ip)
   |
   | Pod IP :8080
   v
Argo CD server Pod
```

Kubernetes resources involved:

- `GatewayClass` — identifies the AWS Load Balancer Controller as the Gateway controller.
- `Gateway` — requests an ALB and defines its listener.
- `HTTPRoute` — routes HTTP requests to the Argo CD Service.
- `LoadBalancerConfiguration` — configures the ALB scheme as `internet-facing`.
- `TargetGroupConfiguration` — configures the target group to use pod IP targets.

The AWS Load Balancer Controller creates and manages the AWS ALB, listener, listener rules, target group, and TargetGroupBinding.

---

## 1. Prerequisites

You need:

- An existing EKS cluster.
- `kubectl`, AWS CLI, and Helm installed on the machine running the commands.
- AWS CLI credentials with permission to inspect EKS, EC2, and ELB resources.
- AWS Load Balancer Controller installed in the cluster.
- The controller's IAM role/service account configured correctly.
- Public subnets in at least two Availability Zones for a highly available internet-facing ALB.
- Argo CD installed, with an `argocd-server` Service in namespace `argocd`.

Check your tools:

```bash
aws --version
kubectl version --client
helm version
```

Set your cluster and region. **Use your real EKS cluster name**; do not assume it is `prod-cluster`.

```bash
export AWS_REGION="ap-south-1"
export CLUSTER_NAME="REPLACE_WITH_YOUR_EKS_CLUSTER_NAME"

aws sts get-caller-identity

aws eks list-clusters --region "$AWS_REGION"

aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name "$CLUSTER_NAME"

kubectl get nodes
```

Get the VPC ID:

```bash
export VPC_ID=$(aws eks describe-cluster \
  --name "$CLUSTER_NAME" \
  --region "$AWS_REGION" \
  --query 'cluster.resourcesVpcConfig.vpcId' \
  --output text)

echo "$VPC_ID"
```

If `VPC_ID` is empty or `None`, check the cluster name and AWS region before continuing.

---

## 2. Check AWS Load Balancer Controller

Check whether the controller is already installed:

```bash
kubectl get deployment -n kube-system aws-load-balancer-controller

kubectl get pods -n kube-system \
  -l app.kubernetes.io/name=aws-load-balancer-controller

kubectl get deployment aws-load-balancer-controller \
  -n kube-system \
  -o jsonpath='{.spec.template.spec.containers[0].image}'

echo
```

The controller must support Gateway API ALB reconciliation. AWS Load Balancer Controller Gateway API ALB support requires controller version `2.14.0` or later. The cluster used in this example had controller image `v3.6.3`.

If the controller is not installed, install it by following the official AWS Load Balancer Controller installation guide. That setup includes creating/attaching the controller IAM policy, configuring the EKS OIDC provider and IAM role, and installing the Helm chart. Do not skip the IAM permissions or use an administrator role as a substitute.

Official installation guide:

https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/

Check controller logs:

```bash
kubectl logs -n kube-system \
  deployment/aws-load-balancer-controller \
  --since=10m
```

---

## 3. Install Gateway API CRDs

Install the standard Gateway API CRDs:

```bash
kubectl apply --server-side=true \
  -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.0/standard-install.yaml
```

Install the AWS Load Balancer Controller Gateway-specific CRDs:

```bash
kubectl apply \
  -f https://raw.githubusercontent.com/kubernetes-sigs/aws-load-balancer-controller/refs/heads/main/config/crd/gateway/gateway-crds.yaml
```

Verify the CRDs:

```bash
kubectl get crd | grep -E \
  'gateways.gateway.networking.k8s.io|gatewayclasses.gateway.networking.k8s.io|httproutes.gateway.networking.k8s.io|loadbalancerconfigurations.gateway.k8s.aws|targetgroupconfigurations.gateway.k8s.aws'
```

Wait until the CRDs are established:

```bash
kubectl wait --for=condition=Established \
  crd/gatewayclasses.gateway.networking.k8s.io \
  crd/gateways.gateway.networking.k8s.io \
  crd/httproutes.gateway.networking.k8s.io \
  --timeout=120s
```

> Keep the Gateway API CRD version compatible with the installed controller. For a controlled production rollout, pin CRD manifests to a tested release rather than automatically tracking `main`.

---

## 4. Check public subnet readiness

An internet-facing ALB needs public subnets. A public subnet normally has a route to an Internet Gateway. The AWS Load Balancer Controller also needs to discover the intended subnets.

List the subnets in the EKS VPC:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'Subnets[*].[SubnetId,AvailabilityZone,CidrBlock,MapPublicIpOnLaunch,Tags]' \
  --output table
```

Check route tables:

```bash
aws ec2 describe-route-tables \
  --region "$AWS_REGION" \
  --filters "Name=vpc-id,Values=$VPC_ID" \
  --query 'RouteTables[*].[RouteTableId,Associations[*].SubnetId,Routes[*].[DestinationCidrBlock,GatewayId,State]]' \
  --output json
```

For subnet auto-discovery, tag the intended public subnets with:

```text
kubernetes.io/role/elb = 1
```

If the cluster uses cluster ownership/shared tags, ensure the appropriate cluster tag is also present:

```text
kubernetes.io/cluster/CLUSTER_NAME = shared
```

Replace `CLUSTER_NAME` with the actual cluster name. Do not tag private subnets as public ALB subnets.

Example — apply tags only after identifying the correct public subnet IDs:

```bash
aws ec2 create-tags \
  --region "$AWS_REGION" \
  --resources subnet-REPLACE_PUBLIC_SUBNET_1 subnet-REPLACE_PUBLIC_SUBNET_2 \
  --tags \
    Key=kubernetes.io/role/elb,Value=1 \
    Key=kubernetes.io/cluster/$CLUSTER_NAME,Value=shared
```

Confirm the tags and routes before creating the Gateway. The ALB must be placed in public subnets in at least two Availability Zones for normal ALB availability.

---

## 5. Install Argo CD (skip if already installed)

If Argo CD is already installed and `argocd-server` exists, skip this section.

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait for the pods:

```bash
kubectl wait --for=condition=Ready pods \
  --all -n argocd \
  --timeout=600s
```

Check the Services:

```bash
kubectl get svc -n argocd
```

The route in this runbook uses:

```text
Service: argocd-server
Service port: 80
```

Confirm the Service and its ports:

```bash
kubectl get svc argocd-server -n argocd -o yaml
```

The Argo CD Service is normally `ClusterIP`; it does not need to be changed to `LoadBalancer` or `NodePort` when using ALB IP targets.

---

## 6. Create the GatewayClass

Create `gatewayclass.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: aws-alb
spec:
  controllerName: gateway.k8s.aws/alb
```

Apply it:

```bash
kubectl apply -f gatewayclass.yaml
```

Verify:

```bash
kubectl get gatewayclass aws-alb
kubectl describe gatewayclass aws-alb
```

Expected condition:

```text
Accepted=True
```

If the GatewayClass is not accepted, inspect the AWS Load Balancer Controller logs and confirm the Gateway CRDs were installed successfully.

---

## 7. Create the public ALB configuration

Create `argocd-public-lb.yaml`:

```yaml
apiVersion: gateway.k8s.aws/v1
kind: LoadBalancerConfiguration
metadata:
  name: argocd-public-lb
  namespace: argocd
spec:
  scheme: internet-facing
  ipAddressType: ipv4
```

Apply it:

```bash
kubectl apply -f argocd-public-lb.yaml
```

Verify it in the **argocd namespace**:

```bash
kubectl get loadbalancerconfigurations.gateway.k8s.aws -n argocd

kubectl get loadbalancerconfiguration.gateway.k8s.aws \
  argocd-public-lb \
  -n argocd \
  -o yaml
```

Important: `LoadBalancerConfiguration` is namespaced. The Gateway and this configuration must be in the same namespace. A lookup without `-n argocd` may return `NotFound` if your current namespace is not `argocd`.

---

## 8. Create the TargetGroupConfiguration

Create `argocd-target-group.yaml`:

```yaml
apiVersion: gateway.k8s.aws/v1
kind: TargetGroupConfiguration
metadata:
  name: argocd-target-group
  namespace: argocd
spec:
  targetReference:
    group: ""
    kind: Service
    name: argocd-server
  defaultConfiguration:
    targetType: ip
```

Apply it:

```bash
kubectl apply -f argocd-target-group.yaml
```

Verify:

```bash
kubectl get targetgroupconfigurations.gateway.k8s.aws -n argocd

kubectl get targetgroupconfiguration.gateway.k8s.aws \
  argocd-target-group \
  -n argocd \
  -o yaml
```

Why `targetType: ip`?

- ALB sends traffic directly to pod IP addresses.
- The Argo CD Service can remain `ClusterIP`.
- The EKS VPC CNI must provide pod networking that is reachable by the ALB.
- With IP targets, the target group health check uses the pod target port. In this example, the observed Argo CD target was `10.0.3.229:8080`.

---

## 9. Create the Gateway

Create `gateway.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: argocd-gateway
  namespace: argocd
spec:
  gatewayClassName: aws-alb

  infrastructure:
    parametersRef:
      group: gateway.k8s.aws
      kind: LoadBalancerConfiguration
      name: argocd-public-lb

  listeners:
    - name: http
      port: 80
      protocol: HTTP
      allowedRoutes:
        namespaces:
          from: Same
```

Apply it:

```bash
kubectl apply -f gateway.yaml
```

Verify:

```bash
kubectl get gateway -n argocd

kubectl describe gateway argocd-gateway -n argocd
```

The `parametersRef` points to `argocd-public-lb`, which sets the ALB scheme to `internet-facing`.

---

## 10. Create the HTTPRoute

Create `httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: argocd-route
  namespace: argocd
spec:
  parentRefs:
    - group: gateway.networking.k8s.io
      kind: Gateway
      name: argocd-gateway
      sectionName: http

  rules:
    - matches:
        - path:
            type: PathPrefix
            value: /

      backendRefs:
        - group: ""
          kind: Service
          name: argocd-server
          port: 80
          weight: 1
```

Apply it:

```bash
kubectl apply -f httproute.yaml
```

Verify:

```bash
kubectl get httproute -n argocd

kubectl describe httproute argocd-route -n argocd
```

The `backendRefs.port` is the **Kubernetes Service port** (`80`), not the pod's target port (`8080`).

---

## 11. Wait for ALB provisioning

Watch the Gateway:

```bash
kubectl get gateway argocd-gateway -n argocd -w
```

In another terminal, check the Gateway status:

```bash
kubectl get gateway argocd-gateway \
  -n argocd \
  -o jsonpath='{.status.conditions}'
echo
```

Expected important conditions:

```text
Accepted=True
Programmed=True
```

Get the public ALB DNS name:

```bash
kubectl get gateway argocd-gateway \
  -n argocd \
  -o jsonpath='{.status.addresses[0].value}'
echo
```

Save it in a shell variable:

```bash
export ALB_DNS=$(kubectl get gateway argocd-gateway \
  -n argocd \
  -o jsonpath='{.status.addresses[0].value}')

echo "$ALB_DNS"
```

Check that AWS has created an internet-facing ALB:

```bash
aws elbv2 describe-load-balancers \
  --region "$AWS_REGION" \
  --query 'LoadBalancers[?contains(LoadBalancerName, `argocd`)].[LoadBalancerName,Scheme,State.Code,DNSName,LoadBalancerArn]' \
  --output table
```

Expected:

```text
Scheme: internet-facing
State: active
```

The ALB can take a few minutes to provision. Do not assume it has failed while its state is `provisioning`.

---

## 12. Verify the TargetGroupBinding and target health

Check the Kubernetes TargetGroupBinding:

```bash
kubectl get targetgroupbinding -n argocd

kubectl describe targetgroupbinding -n argocd
```

Get the target group ARN from AWS:

```bash
aws elbv2 describe-target-groups \
  --region "$AWS_REGION" \
  --query 'TargetGroups[?contains(TargetGroupName, `argocd`)].[TargetGroupName,TargetType,Port,TargetGroupArn,LoadBalancerArns]' \
  --output table
```

Copy the correct target group ARN and inspect its health:

```bash
export TARGET_GROUP_ARN="REPLACE_WITH_TARGET_GROUP_ARN"

aws elbv2 describe-target-health \
  --region "$AWS_REGION" \
  --target-group-arn "$TARGET_GROUP_ARN" \
  --output table
```

Expected:

```text
TargetHealth.State = healthy
```

For IP targets, expect a pod IP and the pod target port. In the tested setup, the target was `10.0.3.229:8080`.

---

## 13. Test the application

Test from an EC2 instance or another machine that can reach the ALB:

```bash
curl -I --connect-timeout 10 "http://$ALB_DNS"
```

Expected successful response:

```text
HTTP/1.1 200 OK
```

Open the URL in a browser:

```text
http://YOUR-ALB-DNS-NAME
```

The Argo CD login page should appear.

Initial username:

```text
admin
```

Retrieve the initial password from Kubernetes:

```bash
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath='{.data.password}' | base64 -d
echo
```

Do not paste the password into chat, Git, shell scripts, or logs. Change the initial password after the first login.

If the initial secret does not exist, inspect the Argo CD secret and installation state. Do not assume the initial password is still available after it has been removed or the admin password has been changed.

---

## 14. Useful troubleshooting commands

### Gateway and route status

```bash
kubectl get gatewayclass
kubectl get gateway -n argocd
kubectl describe gateway argocd-gateway -n argocd

kubectl get httproute -n argocd
kubectl describe httproute argocd-route -n argocd
```

### Controller logs

```bash
kubectl logs -n kube-system \
  deployment/aws-load-balancer-controller \
  --since=15m
```

### Events

```bash
kubectl get events -n argocd \
  --sort-by='.lastTimestamp'
```

### Services and pods

```bash
kubectl get pods -n argocd -o wide
kubectl get svc -n argocd
kubectl describe svc argocd-server -n argocd
```

### ALB listeners

First get the ALB ARN:

```bash
aws elbv2 describe-load-balancers \
  --region "$AWS_REGION" \
  --query 'LoadBalancers[?contains(LoadBalancerName, `argocd`)].[LoadBalancerName,LoadBalancerArn]' \
  --output table
```

Then:

```bash
export ALB_ARN="REPLACE_WITH_ALB_ARN"

aws elbv2 describe-listeners \
  --region "$AWS_REGION" \
  --load-balancer-arn "$ALB_ARN"
```

For this HTTP example, expect a listener on port `80`.

---

## 15. Common errors and fixes

### A. `no matches for kind "GatewayClass"`

Example:

```text
no matches for kind "GatewayClass" in version "gateway.networking.k8s.io/v1"
ensure CRDs are installed first
```

Fix:

```bash
kubectl apply --server-side=true \
  -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.6.0/standard-install.yaml

kubectl get crd | grep gateway.networking.k8s.io
```

Then reapply the GatewayClass.

### B. `TargetGroup port is empty` / Instance target error

Example:

```text
TargetGroup port is empty. When using Instance targets,
your service must be of type NodePort or LoadBalancer
```

This means the controller is trying to use instance targets with a Service that is not NodePort/LoadBalancer.

For this setup, use IP targets:

```yaml
apiVersion: gateway.k8s.aws/v1
kind: TargetGroupConfiguration
metadata:
  name: argocd-target-group
  namespace: argocd
spec:
  targetReference:
    group: ""
    kind: Service
    name: argocd-server
  defaultConfiguration:
    targetType: ip
```

Apply it and verify the TargetGroupBinding:

```bash
kubectl apply -f argocd-target-group.yaml
kubectl get targetgroupbinding -n argocd
```

### C. `TargetGroupAssociationLimit`

Example:

```text
TargetGroupAssociationLimit:
The following target groups cannot be associated with more than one load balancer
```

This can happen during ALB replacement/reconciliation when a target group is still associated with another load balancer.

Check:

```bash
kubectl get gateway argocd-gateway -n argocd -o yaml

kubectl get events -n argocd \
  --sort-by='.lastTimestamp' | tail -30

aws elbv2 describe-target-groups \
  --region "$AWS_REGION" \
  --target-group-arns "$TARGET_GROUP_ARN" \
  --query 'TargetGroups[0].[TargetGroupName,TargetType,LoadBalancerArns]' \
  --output json
```

Then re-check the Gateway conditions:

```bash
kubectl get gateway argocd-gateway -n argocd
```

If `Accepted=True` and `Programmed=True` for the current `metadata.generation`, and the ALB listener and target health are correct, the Gateway has reconciled successfully. Old warning events can remain visible after recovery.

**Do not manually delete the target group or ALB as the first fix.** The controller owns these resources. First inspect current Gateway status, target-group associations, and controller events.

### D. ALB is internal instead of internet-facing

Check the Gateway's `LoadBalancerConfiguration`:

```bash
kubectl get loadbalancerconfiguration.gateway.k8s.aws \
  argocd-public-lb -n argocd -o yaml
```

It should contain:

```yaml
spec:
  scheme: internet-facing
```

Also verify the Gateway references it:

```bash
kubectl get gateway argocd-gateway -n argocd -o yaml
```

The `parametersRef` should contain:

```yaml
infrastructure:
  parametersRef:
    group: gateway.k8s.aws
    kind: LoadBalancerConfiguration
    name: argocd-public-lb
```

### E. ALB is active, but browser connection times out

Check:

1. The ALB scheme is `internet-facing`.
2. The ALB uses public subnets with routes to an Internet Gateway.
3. The ALB security group allows inbound TCP/80 from your intended client IP ranges.
4. Network ACLs allow the required traffic and return traffic.
5. The ALB listener exists on port 80.
6. The target group has healthy targets.

An internet-facing DNS name alone does not guarantee the ALB is reachable.

### F. ALB returns 503

Check target health and controller reconciliation:

```bash
aws elbv2 describe-target-health \
  --region "$AWS_REGION" \
  --target-group-arn "$TARGET_GROUP_ARN"

kubectl get pods -n argocd -o wide
kubectl get svc argocd-server -n argocd -o yaml
kubectl get targetgroupbinding -n argocd
```

A 503 commonly indicates that the ALB has no healthy registered targets.

### G. `LoadBalancerConfiguration ... NotFound`

The resource is namespaced. Query the `argocd` namespace:

```bash
kubectl get loadbalancerconfigurations.gateway.k8s.aws -A

kubectl get loadbalancerconfiguration.gateway.k8s.aws \
  argocd-public-lb -n argocd -o yaml
```

---

## 16. Production hardening — do not leave the admin UI on public HTTP

The example above is for initial connectivity validation. Before production:

- Use HTTPS with an ACM certificate and an HTTPS listener.
- Configure HTTP-to-HTTPS redirect.
- Restrict inbound access to trusted IP ranges, VPN, or a private access layer.
- Use a DNS name such as `argocd.example.com`.
- Store credentials in a secrets manager; do not commit them to Git.
- Rotate the initial admin password.
- Consider disabling the built-in admin account after configuring appropriate SSO and admin access.
- Review ALB access logs, CloudWatch metrics, and controller logs.
- Keep the AWS Load Balancer Controller and Gateway API CRDs on tested, compatible versions.

Do not simply add an HTTPS listener without configuring the certificate and listener settings. Test TLS and redirect behavior after applying the HTTPS configuration.

---

## 17. Final verification checklist

Run these commands:

```bash
kubectl get gatewayclass aws-alb

kubectl get gateway argocd-gateway -n argocd

kubectl get httproute argocd-route -n argocd

kubectl get targetgroupbinding -n argocd

kubectl get pods -n argocd

kubectl get svc argocd-server -n argocd

kubectl get loadbalancerconfiguration.gateway.k8s.aws \
  argocd-public-lb -n argocd

kubectl get targetgroupconfiguration.gateway.k8s.aws \
  argocd-target-group -n argocd
```

Success criteria:

- GatewayClass: `Accepted=True`
- Gateway: `Accepted=True`
- Gateway: `Programmed=True`
- Gateway listener: `Accepted=True`, `Programmed=True`
- HTTPRoute: attached to the Gateway
- TargetGroupBinding: created for `argocd-server`
- ALB: `internet-facing` and `active`
- Target group: target health `healthy`
- `curl -I http://ALB-DNS`: HTTP success response

---

## Official documentation

- AWS Load Balancer Controller — Gateway API: https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/gateway/
- LoadBalancerConfiguration: https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/loadbalancerconfig/
- TargetGroupConfiguration: https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/guide/gateway/targetgroupconfig/
- AWS Load Balancer Controller installation: https://kubernetes-sigs.github.io/aws-load-balancer-controller/latest/deploy/installation/
- Gateway API: https://gateway-api.sigs.k8s.io/
- Argo CD getting started: https://argo-cd.readthedocs.io/en/stable/getting_started/
