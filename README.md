# Kubernetes Deployment — Northline (Bank) & Sunday Supply (E-Commerce)

Two responsive landing pages — **Northline** (banking) and **Sunday Supply**
(e-commerce) — deployed to Kubernetes with Ingress host-based routing,
ConfigMaps, Secrets, PersistentVolumeClaims, health probes, resource limits,
HorizontalPodAutoscalers, and a GitHub Actions CI/CD pipeline.

Built by **Daniel Cyril Nnam** — DevOpsEasyLearning / University of Abuja.

- **Repository:** https://github.com/danielnnam/banking-k8s
- **GitHub:** https://github.com/danielnnam
- **Contact:** cyrilnnamsi@gmail.com

---

## Sites

| Site | Type | Local URL (port-forward) |
|------|------|--------------------------|
| Northline | Banking landing page | http://bank.local:8080 |
| Sunday Supply | E-commerce landing page | http://shop.local:8080 |

Both are static, fully responsive pages built with HTML5 + Tailwind CSS (CDN).

---

## Architecture
┌─────────────────────────────┐
Browser │ nginx Ingress │
──────── │ (sites-ingress) │
└──────────────┬──────────────┘
│
Host: bank.local │ Host: shop.local
┌───────────────────────────────┴───────────────────────────────┐
│ │
▼ ▼
┌───────────────┐ ┌───────────────┐
│ Service │ │ Service │
│ bank-site:80 │ │ shop-site:80 │
└───────┬───────┘ └───────┬───────┘
│ │
▼ ▼
┌───────────────────────┐ ┌───────────────────────┐
│ Deployment bank-site │ │ Deployment shop-site │
│ 2 replicas │ │ 2 replicas │
│ Northline (nginx) │ │ Sunday Supply (nginx) │
│ PVC cache volume │ │ PVC cache volume │
│ ConfigMap + Secret │ │ ConfigMap + Secret │
│ liveness/readiness │ │ liveness/readiness │
│ CPU/mem limits │ │ CPU/mem limits │
└───────────┬───────────┘ └───────────┬───────────┘
│ │
▼ ▼
HPA (2→6 @ 50% CPU) HPA (2→6 @ 50% CPU)

Namespace: `sites`

---

## Stack

| Layer        | Technology |
|--------------|------------|
| Cluster      | kind (Docker Desktop Kubernetes, v1.36) |
| Ingress      | nginx-ingress (kind manifest) |
| Autoscaling  | metrics-server + HorizontalPodAutoscaler (autoscaling/v2) |
| Containers   | Docker (nginx:alpine base), Docker Hub |
| CI/CD        | GitHub Actions |
| Frontend     | HTML5 + Tailwind CSS (CDN), fully responsive |

Images:
- `cyrildocker2k/bank-site:1.0` — Northline
- `cyrildocker2k/shop-site:1.0` — Sunday Supply

Docker Hub:
- https://hub.docker.com/r/cyrildocker2k/bank-site
- https://hub.docker.com/r/cyrildocker2k/shop-site

---

## Kubernetes resources (`k8s/`)

| File | Resource |
|------|----------|
| `namespace.yaml` | Namespace `sites` |
| `configmap.yaml` | ConfigMap `site-config` (env for pods) |
| `secret.yaml` | Secret `site-secret` (API key, injected as env) |
| `bank-pvc.yaml` | PVC `bank-cache-pvc` (500Mi, RWO) |
| `shop-pvc.yaml` | PVC `shop-cache-pvc` (500Mi, RWO) |
| `bank-deployment.yaml` | Deployment (2 replicas, RollingUpdate) + Service |
| `shop-deployment.yaml` | Deployment (2 replicas, RollingUpdate) + Service |
| `ingress.yaml` | Ingress with host routing `bank.local` / `shop.local` |
| `bank-hpa.yaml` | HPA bank-site (2→6, 50% CPU) |
| `shop-hpa.yaml` | HPA shop-site (2→6, 50% CPU) |

---

## Deploy

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secret.yaml
kubectl apply -f k8s/bank-pvc.yaml
kubectl apply -f k8s/shop-pvc.yaml
kubectl apply -f k8s/bank-deployment.yaml
kubectl apply -f k8s/shop-deployment.yaml
kubectl apply -f k8s/ingress.yaml
kubectl apply -f k8s/bank-hpa.yaml
kubectl apply -f k8s/shop-hpa.yaml
Install the ingress controller (kind):

bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
Install metrics-server (for HPA):

bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
Access
Local kind cluster — accessed via port-forward with host-based routing:

bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
Hosts file entries (C:\Windows\System32\drivers\etc\hosts):

text
127.0.0.1 bank.local
127.0.0.1 shop.local
Then open:

Northline (bank): http://bank.local:8080

Sunday Supply (e-commerce): http://shop.local:8080

On a cloud cluster, the Ingress would expose both hosts on port 80 directly,
without the port-forward.

CI/CD (GitHub Actions)
Workflow: .github/workflows/deploy.yml

Runs on every push to main that touches bank-site/, shop-site/, k8s/,
or the workflow file; also supports manual workflow_dispatch.

build-and-push — logs in to Docker Hub and builds + pushes both nginx
images, tagged latest and with the commit SHA.

deploy — applies all manifests and runs kubectl set image +
kubectl rollout status against a cluster using the KUBE_CONFIG secret.
Gated by the DEPLOY_ENABLED repository variable so it skips cleanly on the
local lab and runs when a remote cluster is configured.

Required repository secrets:

Secret	Purpose
DOCKERHUB_USERNAME	cyrildocker2k
DOCKERHUB_TOKEN	Docker Hub access token (Read & Write)
KUBE_CONFIG	base64-encoded kubeconfig for a remote cluster (only if deploying)
Repository variable:

Variable	Value	Purpose
DEPLOY_ENABLED	false (local) / true (remote)	Gate the deploy job
The build-and-push stage runs for real on every push (images are published
to Docker Hub with a commit-SHA tag). The deploy stage needs a reachable
cluster — a local kind cluster is not reachable from GitHub runners — so it is
configured for a remote cluster and skipped locally.

Demos performed
Rolling update + rollback: kubectl set image → kubectl rollout status →
kubectl rollout undo

Manual scaling: kubectl scale deployment/shop-site --replicas=4

HPA with live CPU metrics (kubectl top pods, kubectl get hpa)

Health probes, resource limits, ConfigMap/Secret env injection, PVC mounts

Host-based Ingress routing for both sites

Screenshots
See screenshots/:

File	Shows
bank-local.png	Northline running at http://bank.local:8080
shop-local.png	Sunday Supply running at http://shop.local:8080
get-all.png	kubectl get all -n sites
hpa.png	kubectl get hpa -n sites
rollout.png	Rolling update / rollback output
Author
Daniel Cyril Nnam
Abuja, Nigeria · cyrilnnamsi@gmail.com
GitHub: https://github.com/danielnnam
Repository: https://github.com/danielnnam/banking-k8s   