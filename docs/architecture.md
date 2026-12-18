# Architecture and operational design

[Return to project README](../README.md) · [Runbook](runbook.md)

## System overview

```mermaid
flowchart LR
    Dev["Developer"] -->|"Code commit / Git tag"| Source["GitHub clean-main"]
    Source --> Actions["GitHub Actions"]
    subgraph training["Ephemeral CI runner"]
        Actions --> Check["Dependency checks + pytest"]
        Check --> Process["Raw → clean → feature data"]
        Process --> Train["Train and evaluate"]
        Train --> Tracking["MLflow 2.3.1"]
        Train --> Art["Model / preprocessor"]
        Art --> Build["Build two AMD64 images"]
    end
    Build --> Registry["Docker Hub"]
    Registry -. "Reviewed tag selection" .-> Desired["Git Kustomize manifests"]
    Desired --> CD["Argo CD Application"]
    CD --> Front["Streamlit deployment"]
    CD --> Back["FastAPI deployment"]
    CD --> Scale["KEDA ScaledObject"]
    Registry --> Front
    Registry --> Back
    EndUser["Local browser"] --> Front
    Front -->|"http://model:8000/predict"| Back
    Back -->|"joblib load"| Inference["Packaged model + preprocessor"]
    Back -->|"/metrics"| Scrape["Prometheus"]
    Scrape --> Dash["Grafana"]
    Scrape --> Scale
    Scale --> HPA["HorizontalPodAutoscaler"]
    Metrics["Metrics Server"] --> HPA
    HPA -->|"Replica count"| Back
```

### Trust boundaries and environments

- The repository and public image registry hold source and built container artifacts. Registry credentials are used only in GitHub Actions secrets. No credentials are present in the bootstrap Application.
- Training and model tracking run in the CI job; the local MLflow Compose environment is optional for experiments. CI uploads trained model and MLflow results as artifacts. The model is copied into the backend image because the Docker build uses the runner's local context.
- The demonstration cluster is a local three-node KIND cluster running Kubernetes v1.33.1 in WSL2. Argo CD v3.5.13 is installed in `argocd`; the workload namespace is `default`. Monitoring is in `monitoring`, KEDA in `keda`, Metrics Server in `kube-system`.
- NodePort Services expose model port 30100 and UI port 30000 when the host networking supports them. In this KIND/WSL setup, loopback port-forwarding is the reliable local access method. It is not a public production endpoint.

## Inference request and observability

```mermaid
sequenceDiagram
    actor User
    participant UI as Streamlit Service / Pod
    participant Model as model Service / FastAPI Pod
    participant ML as Packaged ML model
    participant Prom as Prometheus
    User->>UI: Enter house features, Predict Price
    UI->>Model: POST /predict (JSON)
    Model->>ML: Preprocess and predict
    ML-->>Model: Estimated price
    Model-->>UI: Prediction response
    UI-->>User: Render estimate
    loop Scrape every 15 seconds
        Prom->>Model: GET /metrics
        Model-->>Prom: HTTP and process metrics
    end
```

The `model` Service has a named `metrics` port on **8000**, matching the [ServiceMonitor](../deployment/monitoring/servicemonitor.yaml). The Streamlit deployment resolves `http://model:8000` by Kubernetes DNS. The backend exposes `/health`, `/predict`, `/batch-predict`, `/metrics` and Swagger `/docs`. The original UI includes demo fallback behavior; successful HTTP responses should be checked separately.

## Scaling ownership

| Responsibility | Controller / configuration |
|---|---|
| Desired applications, Services and ScaledObject | Argo CD and [Kustomize](../deployment/kubernetes/kustomization.yaml) |
| Backend live replica count | Kubernetes HPA managed by KEDA |
| P95 response latency | Prometheus histogram query with 1-minute rate and 0.5-second target |
| CPU utilization | Metrics Server and HPA, target 50% of CPU requests |
| Min/max backend replicas | 1 / 5 |
| Scale-down stabilization | 300 seconds |

The [Application manifest](../deployment/argocd/application.yaml) ignores only `/spec/replicas` for the `model` Deployment and enables `RespectIgnoreDifferences=true`. This prevents Argo CD self-healing from resetting replicas that the autoscaler changes. It does not ignore container image or other Deployment fields. The declarative initial replica count remains 1. The optional VPA manifest in monitoring is not part of the GitOps workload and should not be activated blindly alongside CPU-based HPA.

The P95 query deliberately falls back to zero when a valid metric series is absent; a displayed zero therefore cannot independently prove that scraping is working. Verify `up{service="model"}`, actual HTTP metric samples, and HPA status.

## Release boundaries

GitHub Actions runs on pushes to main/clean-main, pull requests, manual dispatch, and version tags. Branch builds publish SHA tags; tag-triggered builds also publish version tags. A reviewed manifest commit selects a release and triggers Argo CD. The deployed release `v1.0.0` is a named tag, not a cryptographically immutable digest. Do not overwrite it.

Automatic manifest promotion, production ingress/TLS, persisted tracking services, stronger health probes, and more complete performance and quality testing are future work. No claim of production readiness or statistical model accuracy is made.

