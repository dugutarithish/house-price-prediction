# House Price Prediction | End-to-End MLOps & GitOps

An educational house-price prediction application deployed as a containerized, observable Kubernetes workload. This repository extends the original School of DevOps MLOps Bootcamp project with CI and continuous training, versioned images, Kubernetes manifests, GitOps delivery, and event-driven autoscaling.

**Infrastructure integration:** [Rithish Kumar Duguta](https://github.com/dugutarithish) · **Original application:** Gourav Shah / School of DevOps ([MIT license](LICENSE)).

**Delivery branch:** `clean-main` · **Demonstrated release:** `v1.0.0` · **Environment:** local KIND / WSL2 (Linux AMD64)

[![Argo CD showing the healthy GitOps deployment](docs/screenshots/argocd.webp)](docs/screenshots/argocd.webp)

*Deployment evidence, 18 December 2026: commit `eeb37ab`, Synced / Healthy, auto-sync enabled, five desired resources synchronized, both application Pods running. Author email is redacted.*

## Architecture

```mermaid
flowchart TB
    subgraph CI["GitHub Actions • CI and continuous training"]
        Code["Source code / data"] --> Tests["Dependency checks and pytest"]
        Tests --> Prep["Clean data and engineer features"]
        Prep --> Train["Train and track experiments"]
        Train --> MLflow["MLflow tracking"]
        Train --> Artifacts["Model and preprocessor artifacts"]
        Artifacts --> Build["Build FastAPI and Streamlit images"]
        Build --> Hub["Docker Hub • SHA / vX.Y.Z tags"]
    end
    Hub -. "Select published image tag" .-> Git["Git • Kustomize manifests"]
    Git --> Argo["Argo CD • auto-sync and self-heal"]
    subgraph K8S["KIND Kubernetes • default namespace"]
        User["Local browser"] --> UI["Streamlit • Service :8501"]
        UI --> API["FastAPI • model Service :8000"]
        API --> Model["Trained model + preprocessor"]
        Argo --> UI
        Argo --> API
        Argo --> KEDA["KEDA ScaledObject"]
        KEDA --> HPA["HPA • 1–5 model replicas"]
        HPA --> API
    end
    Hub -->|"Pull container images"| UI
    Hub -->|"Pull container images"| API
    subgraph Obs["monitoring / kube-system"]
        API -->|"/metrics"| Prom["Prometheus • ServiceMonitor"]
        Prom --> Grafana["Grafana"]
        Prom -->|"P95 HTTP latency"| KEDA
        Metrics["Metrics Server"] -->|"CPU utilization"| HPA
    end
```

The current delivery process separates image publication from deployment approval: a selected published tag is committed to the manifests, and Argo CD automatically reconciles the cluster. The CI workflow does not itself promote image tags into Git.

See the [architecture and design notes](docs/architecture.md) and [deployment & troubleshooting runbook](docs/runbook.md).

## Infrastructure implemented

| Capability | Implementation |
|---|---|
| CI / continuous training | [GitHub Actions](.github/workflows/mlops-ci-workflow.yaml), Python 3.11, dependency checks, pytest, preprocessing, feature engineering and MLflow training |
| Artifact management | Trained model and preprocessor uploaded as workflow artifacts; MLflow experiment data and logs archived |
| Image publication | Docker Buildx, Linux AMD64 images, SHA tags for commits and version tags for Git releases; pull requests build without publishing |
| Model serving and UI | FastAPI, Streamlit, Dockerfiles and internal Kubernetes service discovery |
| Kubernetes | Kustomize, separate deployments and NodePort services, rolling updates and backend CPU/memory requests and limits |
| GitOps | Argo CD auto-sync, pruning and self-heal, plus a reproducible [Application manifest](deployment/argocd/application.yaml) |
| Observability | Prometheus ServiceMonitor scraping FastAPI `/metrics`; Grafana for inspection |
| Autoscaling | KEDA-managed HPA, 1–5 replicas, CPU 50% of requests and P95 HTTP latency target 500 ms |

## Screenshots & verification

### FastAPI API

![FastAPI Swagger documentation showing health, metrics, predict and batch-predict endpoints](docs/screenshots/fastapi.webp)

### Streamlit prediction interface

![Streamlit house price prediction interface with example results](docs/screenshots/streamlit.webp)

The application UI and Swagger documentation were observed running. The Streamlit screenshot is a demonstration, not an accuracy or latency benchmark. The original UI contains fixed illustrative model/confidence/timing labels and can show explicitly labeled mock data on API failure. See [known limitations](#known-limitations).

| Evidence | Result |
|---|---|
| [CI/CD run #16 for eeb37ab](https://github.com/dugutarithish/house-price-prediction/actions/runs/50234264316) | Successful |
| Both `v1.0.0` image tags inspected in Docker Hub | Published |
| Argo CD dashboard at commit `eeb37ab` | Synced and Healthy |
| FastAPI and Streamlit Pods | Running, 1/1 ready |
| KEDA ScaledObject and its HPA | Ready / healthy after controller reconciliation |
| New-release Prometheus scraping, request-level API verification and sustained autoscaling load test | Verify with the [runbook](docs/runbook.md); no measured performance claim |

## Quick start: deploy the published release

Prerequisites: Docker, a working Kubernetes context (demonstrated with KIND v1.33.1 on WSL2), kubectl, KEDA, Metrics Server, kube-prometheus-stack in `monitoring`, and Argo CD v3.5.13. See [installation and exact service assumptions](docs/runbook.md#1-prerequisites-and-bootstrap).

```bash
git clone --branch clean-main https://github.com/dugutarithish/house-price-prediction.git
cd house-price-prediction
kubectl config current-context
kubectl get nodes

# Preview the workload resources before creating the GitOps Application.
kubectl kustomize deployment/kubernetes
kubectl apply -f deployment/monitoring/servicemonitor.yaml
kubectl apply -f deployment/argocd/application.yaml
kubectl get applications -n argocd -w
```

The application watches `deployment/kubernetes` on `clean-main`; do not manually apply the workload manifests once Argo CD manages them. Sync will create the FastAPI and Streamlit deployments and services, plus the ScaledObject. Automated pruning removes resources previously managed by this Application if removed from Git.

### Access the applications locally

Run each port-forward in its own terminal. Stop it with Ctrl+C. Reconnect after a Pod is replaced.

| Component | Command | Browser URL |
|---|---|---|
| Streamlit | `kubectl port-forward svc/streamlit 8501:8501` | http://localhost:8501 |
| FastAPI | `kubectl port-forward svc/model 31000:8000` | http://localhost:31000/docs |
| Argo CD | `kubectl -n argocd port-forward svc/argocd-server 8088:443` | https://localhost:8088 |
| Grafana | `kubectl -n monitoring port-forward svc/prom-grafana 13000:80` | http://localhost:13000 |
| Prometheus | `kubectl -n monitoring port-forward svc/prometheus-operated 9090:9090` | http://localhost:9090 |

```bash
curl -fsS http://localhost:31000/health
curl -fsS -X POST http://localhost:31000/predict \
  -H 'Content-Type: application/json' \
  -d '{"sqft":2550,"bedrooms":2,"bathrooms":3,"location":"suburban","year_built":2000,"condition":"Good"}'
```

These checks should return a health response and prediction JSON if the model and preprocessor loaded successfully.

## Published images

| Component | Docker Hub | Container port |
|---|---|---|
| FastAPI | [rithishkumar/fastapi-house-price-predictor:v1.0.0](https://hub.docker.com/r/rithishkumar/fastapi-house-price-predictor/tags) | 8000 |
| Streamlit | [rithishkumar/streamlit-house-price-predictor:v1.0.0](https://hub.docker.com/r/rithishkumar/streamlit-house-price-predictor/tags) | 8501 |

### Release process

1. Commit application changes and let GitHub Actions test, train and build both SHA-tagged images.
2. Create a new semantic Git tag (do not reuse an existing release tag), then push it. The tag-triggered workflow publishes both release-tagged images.
3. Verify the published tags with `docker manifest inspect`.
4. Update both deployment image references in Git, validate Kustomize, review the diff, and push the manifest changes to `clean-main`.
5. Argo CD automatically syncs; confirm the new revision and run API, monitoring and scaling checks.

The Docker Hub username is configured as a repository variable `DOCKERHUB_USERNAME`; the token is a GitHub Actions secret `DOCKERHUB_TOKEN`. Never commit credentials.

## Repository map

```text
.github/workflows/                 CI and continuous training
configs/                           Model training configuration
data/                              Raw and processed data
deployment/
  argocd/application.yaml          GitOps Application and replica ownership
  kubernetes/                      Workloads, Services, KEDA and Kustomize
  mlflow/                          Local MLflow Docker Compose
  monitoring/                      ServiceMonitor, sample request and optional VPA
docs/
  architecture.md                  Design and control-plane responsibilities
  runbook.md                       Reproduction, validation and troubleshooting
  local-development.md             Local training and image builds
  screenshots/                     Deployment and application evidence
models/trained/                    Training output directory (artifacts generated by CI)
notebooks/                         Exploratory learning notebooks
src/{data,features,models,api}/    Processing, training and serving
streamlit_app/                     User interface and Dockerfile
tests/                             Dependency tests
Dockerfile                         FastAPI image build
```

## Known limitations

- This is a learning/demo deployment, not a production housing valuation service. The UI displays fixed illustrative confidence, model name and timing values; the API price range is a simple ±10% range, not a statistically calibrated interval. The checked-in model configuration identifies RandomForest, despite the UI label “XGBoost.”
- Feature engineering currently derives `price_per_sqft` from the target price, while inference supplies a placeholder. This is a train/serve mismatch and target leakage risk. Remove target-derived features and retrain/evaluate with a leakage-safe split before presenting accuracy results.
- The current tests focus on dependency checks and do not establish comprehensive model quality, integration or security coverage. The current Pod readiness status is not a substitute for an HTTP integration test.
- The environment is local. No public production endpoint, production security certification, high availability benchmark, or latency/SLA claim is made.
- A new image release still requires a reviewed Git manifest promotion. Production improvements include automated reviewed image promotion, calibrated prediction metadata, probes, pinned image digests, secured ingress, persistent MLflow storage, and measured load testing.

## Credits and license

Based on the MLOps Bootcamp house-price prediction project authored by Gourav Shah / [School of DevOps](https://schoolofdevops.com/). The infrastructure and delivery integration in this repository was implemented and practiced by Rithish Kumar Duguta. The original [MIT license](LICENSE) and attribution are retained.

The complete source is for educational and demonstration purposes.

