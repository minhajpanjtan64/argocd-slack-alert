# Kubernetes Pod Alerts to Slack using Argo CD on Amazon EKS

## 1. Objective
Detect a failing Pod on Kubernetes, send a Slack notification, and send a second notification when the alert clears.

## 2. Architecture
```
GitHub repo → Argo CD → kube-prometheus-stack on EKS
Failing Pod → Prometheus rule → Alertmanager → Slack
```

| Component | Purpose |
|---|---|
| Amazon EKS Auto Mode | Kubernetes cluster `slack-alert-cluster`, `ap-southeast-2` |
| Argo CD | Deploys the monitoring stack from Git |
| Prometheus | Collects metrics and evaluates the alert rule |
| Alertmanager | Sends the alert to Slack |
| Grafana | Shows metrics and alert state |
| AWS ALB (two) | Temporary access to Grafana and Argo CD |

## 3. Repository files
- `argocd/application.yaml`: Argo CD Application (chart version 96.9.5)
- `monitoring/values.yaml`: Helm values, `PodDown` rule, Slack routing

## 4. Setup (all in AWS CloudShell)

### 4.1 Cluster and Argo CD
These two steps were done before this guide was written. The commands below are the standard way to reproduce them (requires `eksctl`).
```bash
eksctl create cluster --name slack-alert-cluster --region ap-southeast-2 --enable-auto-mode
aws eks update-kubeconfig --region ap-southeast-2 --name slack-alert-cluster
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl rollout status deployment argocd-server -n argocd
```

### 4.2 Slack webhook
1. Open https://api.slack.com/apps and create an app.
2. Turn on **Incoming Webhooks** and add one to a channel.
3. Store the URL as a Kubernetes Secret. Never commit it to Git.
```bash
kubectl create namespace monitoring
read -s -p "Webhook URL: " HOOK; echo
kubectl create secret generic slack-webhook -n monitoring --from-literal=slack_api_url="$HOOK"
kubectl get secret slack-webhook -n monitoring -o jsonpath='{.data}' | grep -o 'slack_api_url'
```

### 4.3 Deploy
```bash
git clone https://github.com/minhajpanjtan64/argocd-slack-alert.git
cd argocd-slack-alert
kubectl apply -f argocd/application.yaml
kubectl get application slack-alert-monitoring -n argocd
kubectl get prometheusrule -n monitoring | grep slack-alerts
```
Expected: `Synced`, `Healthy`, and one `slack-alerts` rule.

### 4.4 Alert rule
`PodDown` fires when a Pod in `alert-demo` has been in `CrashLoopBackOff`, `ImagePullBackOff` or `ErrImagePull` (checked over 2 minutes) for 1 minute. Only this alert is sent to Slack. See `monitoring/values.yaml`.

## 5. Public dashboards with ALB
EKS Auto Mode takes ALB settings such as scheme and allowed IPs from `IngressClassParams`. Access is HTTP only and limited to one IP.

```bash
MYIP=YOUR_BROWSER_IP   # from https://checkip.amazonaws.com
kubectl patch configmap argocd-cmd-params-cm -n argocd --type merge -p '{"data":{"server.insecure":"true"}}'
kubectl rollout restart deployment argocd-server -n argocd

make_alb() {   # name namespace service healthpath
cat <<EOF | kubectl apply -f -
apiVersion: eks.amazonaws.com/v1
kind: IngressClassParams
metadata: {name: $1}
spec: {scheme: internet-facing, inboundCIDRs: ["$MYIP/32"]}
---
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata: {name: $1}
spec:
  controller: eks.amazonaws.com/alb
  parameters: {apiGroup: eks.amazonaws.com, kind: IngressClassParams, name: $1}
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: $1
  namespace: $2
  annotations:
    alb.ingress.kubernetes.io/target-type: ip
    alb.ingress.kubernetes.io/healthcheck-path: $4
spec:
  ingressClassName: $1
  defaultBackend:
    service: {name: $3, port: {number: 80}}
EOF
}
make_alb grafana-alb monitoring slack-alert-monitoring-grafana /api/health
make_alb argocd-alb argocd argocd-server /healthz
kubectl get ingress -A
```

Open each address with `http://`. The username is `admin`.
```bash
kubectl get secret slack-alert-monitoring-grafana -n monitoring -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d; echo
```

## 6. Test failure and recovery
```bash
kubectl create namespace alert-demo
kubectl run broken-pod -n alert-demo --image=nginx:doesnotexist
kubectl get pods -n alert-demo        # ErrImagePull / ImagePullBackOff
```
Wait 2-3 minutes for `[FIRING] PodDown` in Slack.

```bash
kubectl delete pod broken-pod -n alert-demo
kubectl run broken-pod -n alert-demo --image=nginx:alpine
kubectl get pods -n alert-demo        # Running
```
Wait 3-5 minutes for `[RESOLVED] PodDown`.

**Result:** Slack received both FIRING and RESOLVED notifications.

**Grafana:** Explore → Prometheus → `ALERTS{alertname="PodDown"}`, and Dashboards → Kubernetes / Compute Resources.

**Argo CD:** stays `Synced` and `Healthy` during the test, because it manages the monitoring stack, not the hand-made test Pod.

## 7. Problems faced and fixes

| Problem | Fix |
|---|---|
| No custom Pod alert rule | Added `PodDown` to `values.yaml` |
| All alerts were routed to Slack | Routed only `PodDown`; others go to `null` |
| Stray `alertmanager:` line in values | Removed |
| Slack channel not visible | Opened the workspace that owns the webhook |
| `kubectl get ingress` showed nothing | The ALB manifests had not been applied yet |
| ALB URLs unreachable | Public IP had changed; updated `inboundCIDRs` |

```bash
for n in grafana-alb argocd-alb; do kubectl patch ingressclassparams $n --type merge -p '{"spec":{"inboundCIDRs":["YOUR_IP/32"]}}'; done
```

## 8. Prompts used with the AI assistant
This project was built with help from AI assistants (ChatGPT for an earlier attempt, then Claude). The main prompts, paraphrased:

1. Guide me to repeat a Kubernetes Slack alert task on my own AWS, repo and Slack.
2. Here is my current state; check whether it was done correctly and give the right solution.
3. Modify the file in my cloned repo.
4. Where do I see the alerts in Slack?
5. The ingress shows no resources; we must finish today.
6. The ALB URLs say the site can't be reached.
7. Why does Argo CD show so many objects, and stay Healthy when a Pod fails?
8. Which screenshots should I take to test and prove the assignment?
9. Write a clear README with the steps and commands.

## 9. Cleanup
```bash
kubectl delete ingress grafana-alb -n monitoring
kubectl delete ingress argocd-alb -n argocd
kubectl delete namespace alert-demo
# Wait 3 minutes. The next command permanently deletes the cluster.
aws eks delete-cluster --name slack-alert-cluster --region ap-southeast-2
```
Then check the AWS console for leftover load balancers, NAT gateways, Elastic IPs and volumes.
