# Deployment and troubleshooting runbook

[Return to README](../README.md)

## 1. Prerequisites and bootstrap

This runbook assumes a dedicated local development cluster. Confirm the context before installing or reconciling anything. Do not apply the manifests to an unrelated production cluster.

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get ns
```

The demonstrated cluster used three KIND nodes, Kubernetes v1.33.1, Linux AMD64, and WSL2. Install KEDA, Metrics Server and kube-prometheus-stack using their official installation instructions for your Kubernetes version, before registering the application. Use the demonstrated namespaces `keda`, `kube-system`, and `monitoring`. For the Prometheus chart use Helm release name `prom`. The ScaledObject refers to `http://prom-kube-prometheus-stack-prometheus.monitoring.svc:9090`; ensure the Prometheus Service has this name and port or update the ScaledObject in Git. In the demonstrated environment this service was exposed explicitly.

```bash
kubectl get pods -n keda
kubectl top nodes
kubectl get svc -n monitoring
kubectl get servicemonitor -n monitoring
```

Official prerequisite resources: [KEDA](https://keda.sh/docs/), [Metrics Server](https://github.com/kubernetes-sigs/metrics-server), [kube-prometheus-stack](https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack). A local KIND kubelet using a self-signed certificate may require a local-only Metrics Server configuration; do not disable TLS verification for production.

For a fresh local cluster without Argo CD, install the demonstrated pinned version:

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.5.13/manifests/install.yaml
kubectl get pods -n argocd -w
```

Wait for all Argo CD workloads to be ready. If Argo CD is already installed, skip this installation. Initial local UI access:

```bash
kubectl -n argocd port-forward svc/argocd-server 8088:443
```

In another terminal, obtain the initial admin password when needed; keep it private and rotate after login:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath='{.data.password}' | base64 -d; echo
```

Open https://localhost:8088. A local self-signed certificate warning may occur. Do not expose this admin interface to the public internet. See [Argo CD Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/).

## 2. Deploy using GitOps

From the repository root:

```bash
kubectl kustomize deployment/kubernetes
kubectl apply -f deployment/monitoring/servicemonitor.yaml
kubectl apply -f deployment/argocd/application.yaml
kubectl get applications -n argocd -w
```

The bootstrap Application is intentionally outside the managed Kustomize directory. It tracks this public repo, branch `clean-main`, directory `deployment/kubernetes`, and in-cluster destination. Sync may temporarily show Progressing while the images pull and Pods roll out. Do not independently run `kubectl apply -k deployment/kubernetes` once Argo CD owns these workloads.

```bash
kubectl get applications -n argocd
kubectl rollout status deployment/model --timeout=300s
kubectl rollout status deployment/streamlit --timeout=300s
kubectl get deploy,pods,svc -n default
kubectl get scaledobject,hpa -n default
kubectl get deployments model streamlit \
  -o custom-columns='NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
kubectl get endpointslice -l kubernetes.io/service-name=model
kubectl get endpointslice -l kubernetes.io/service-name=streamlit
```

Expected: both deployments have ready Pods, the Service endpoints are populated, both image references use the intended release, and Argo CD reports Synced / Healthy. KEDA Ready=True with Active=False is normal when scaling triggers are inactive.

## 3. Access and functional smoke tests

Run port-forward commands in separate terminals or keep track of background jobs. These are local-only, and terminate when the selected Pod or forwarding process stops.

```bash
kubectl port-forward svc/model 31000:8000
kubectl port-forward svc/streamlit 8501:8501
```

In another terminal:

```bash
curl -fsS http://localhost:31000/health
curl -fsS -H 'Content-Type: application/json' \
  -d '{"sqft":2550,"bedrooms":2,"bathrooms":3,"location":"suburban","year_built":2000,"condition":"Good"}' \
  http://localhost:31000/predict
curl -fsS http://localhost:31000/metrics | head
```

Open http://localhost:31000/docs and http://localhost:8501. Submit a valid form and check the API response independently; the original Streamlit interface can show mock results if the API is unavailable.

## 4. Verify monitoring and scaling

```bash
kubectl -n monitoring port-forward svc/prometheus-operated 9090:9090
kubectl -n monitoring port-forward svc/prom-grafana 13000:80
```

Open http://localhost:9090/targets and confirm the model target is UP. Example PromQL:

```promql
up{service="model"}
sum(rate(http_requests_total{service="model"}[1m]))
histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket{service="model"}[1m])))
```

Generate actual requests and allow enough scrapes for rate calculations. If queries are empty, check that the model Service has a named `metrics` port on 8000 and that the ServiceMonitor selects `app: model` in the default namespace with `release: prom` (assuming that Helm release's selectors). View Grafana at http://localhost:13000 using your local configured credentials, not a published password.

Observe scaling and resource consumption:

```bash
kubectl get hpa -n default -w
kubectl get pods -l app=model -w
kubectl top pods -l app=model
kubectl describe hpa keda-hpa-fastapi-latency-autoscaler
```

With `hey` installed, an optional bounded local smoke load test is:

```bash
hey -z 60s -c 5 -m POST -T application/json \
  -D deployment/monitoring/predict.json \
  http://localhost:31000/predict
```

Use modest concurrency on a local lab. A service port-forward connects to one selected Pod; for distributed load testing use a generator inside the same cluster targeting `http://model.default.svc:8000/predict`, or the NodePort if reachable. A load test does not guarantee scale-up: compare actual CPU/latency metrics against the configured targets. The scale-down stabilization is 300 seconds. Record actual metrics before making performance claims.

## 5. Troubleshooting

| Symptom | Checks and corrective action |
|---|---|
| Argo CD Synced but Degraded | Inspect actual Deployment conditions and each resource in the application tree; check ScaledObject Ready status, not just Pod readiness. |
| ScaledObject reports `deployments.apps "model" not found` | Confirm the target exists in namespace default. If its status is stale after recreating the Deployment, inspect KEDA operator logs; for this local lab, restarting the operator can trigger reconciliation. |
| Replicas repeatedly scale up then back to 1 | Ensure the Argo CD Application ignores `/spec/replicas` on Deployment/model and enables RespectIgnoreDifferences. HPA owns live scaling. |
| Kubernetes `ImagePullBackOff` | Describe the Pod; verify tag and architecture using Docker manifest inspection. Do not overwrite existing releases. |
| `OOMKilled` | Inspect Pod status, logs and Metrics Server usage; review memory request/limit in Git and sync. |
| Kustomize duplicate Service ID | Each Service must have a distinct resource name, `model` and `streamlit`. Validate `kubectl kustomize deployment/kubernetes` before committing. |
| Browser `ERR_CONNECTION_REFUSED` | Check `pgrep -af 'kubectl port-forward'`, start the missing forward, and use the right local port; no workload redeployment is necessary. |
| Service has no endpoints | Verify the Deployment exists and its ready Pods match the Service selector. |

```bash
kubectl describe deployment model
kubectl describe scaledobject fastapi-latency-autoscaler
kubectl logs deployment/model --tail=100
kubectl logs deployment/keda-operator -n keda --since=5m
kubectl get application housepriceprediction -n argocd -o yaml
```

If the stale KEDA condition persists after confirming Deployment/model exists, a controlled local-lab restart can be used:

```bash
kubectl rollout restart deployment/keda-operator -n keda
kubectl rollout status deployment/keda-operator -n keda
kubectl wait --for=condition=Ready scaledobject/fastapi-latency-autoscaler --timeout=120s
kubectl annotate application housepriceprediction -n argocd \
  argocd.argoproj.io/refresh=hard --overwrite
```

This was the successful recovery in the demonstrated cluster. The operator restart temporarily interrupts its control loop, so use care on a shared cluster.

## 6. Release, verification and rollback

After a new tested and published release, update the image tags in both Deployment manifests, validate Kustomize, review Git diff, and push the intended branch. Argo CD auto-sync will reconcile. Wait for the new Git revision and both rollout statuses, then repeat the functional/monitoring checks. For rollback, revert the image-tag manifest commit (or select a previously verified release in Git) and let Argo CD reconcile. Avoid manual live changes that self-healing will overwrite.

The demonstration screenshots are historical evidence of the successful `v1.0.0` deployment at commit `eeb37ab`, not a live status dashboard. The Argo CD screenshot is cropped and the author email redacted.

