# Production-Grade DevOps CRUD Application

A concise, production-minded reference for building, testing, and deploying the CRUD backend used across local, containerized, and Kubernetes environments. This repository contains the application code, Docker assets, a Helm chart, GitHub Actions workflows, and Terraform modules for cloud infrastructure.

Contents
- `Dockerfile`, `.dockerignore` — production-ready image build
- `docker-compose.yaml` — local multi-service orchestraton (backend + Postgres)
- `helm/fastapi-crud/` — Helm chart for Kubernetes deployments
- `.github/workflows/` — CI/CD pipelines (main & feature)
- `terraform/` — IaC modules and top-level configs
- `k8s/` — Kubernetes manifests (reference)

Quick start — Local (Docker)
1. Build image:
```bash
docker build -t aniket036/fastapi-crud:local .
```
2. Run with Docker Compose:
```bash
docker compose up -d
docker compose logs -f
```

Kubernetes & Helm (quick)
- Lint the chart:
```bash
helm lint helm/fastapi-crud
```
- Render templates locally:
```bash
helm template fastapi-crud helm/fastapi-crud -f helm/fastapi-crud/values.yaml
```
- Install / upgrade:
```bash
helm upgrade --install crud helm/fastapi-crud -f helm/fastapi-crud/values-prod.yaml
```

CI/CD (GitHub Actions)
- Workflows:
  - `build-main.yml` — triggers on `push` to `main`, builds and pushes production images.
  - `dynamic.yml` — triggers on feature branches (e.g. `feat/*`, `feature/*`) and relevant path changes; builds images, pushes, and optionally auto-updates `helm/fastapi-crud/values.yaml` with the new image tag.
- Required repository secrets:
  - `DOCKER_USERNAME` — Docker registry username
  - `DOCKER_PASSWORD` — Docker registry password or token

Notes on tagging and GitOps
- Workflows use `github.sha` as the image tag to keep images traceable to commits.
- The feature workflow can `sed`-update the Helm `values.yaml` `backend.image.tag` and commit back (requires `permissions: contents: write`). This enables a GitOps flow where the Helm values in the repo represent the desired cluster state.

Infrastructure (Terraform)
- Location: `terraform/` with modular layout under `terraform/modules/` (network, ec2, eks, iam, s3, ecr).
- IMPORTANT: If a module variable has no default, create a `terraform.tfvars` in the `terraform/` root or pass `-var-file` at apply time.

Example `terraform.tfvars` snippet (fill before `terraform apply`):
```hcl
region = "ap-south-1"
bucket_name = "my-crud-app-bucket-unique"
repository_name = "crud-api"
eks_cluster_name = "crud-eks-cluster"
```

Monitoring & Observability
- Recommended stack (Helm): `kube-prometheus-stack` (Prometheus + Alertmanager + Grafana) and `loki-stack` (Loki + Promtail).
- Example PrometheusRule alerts include high CPU and Pod crash-loop detection. Install these into a `monitoring` namespace.

Diagrams & Documentation
- Architecture diagram: `docs/architecture.png` (rendered architecture overview)
- CI/CD flow diagram: `docs/cicd-flow.png`

If you need editable sources, I can export the Excalidraw JSON into `diagrams/` and produce PNG/SVG exports.

Contributing
- Open a PR for changes. For CI/CD and infra changes, include validation steps (Helm lint, Terraform plan).

What I can do next
- Export the architecture and CI/CD diagrams as PNG/SVG and add them to `docs/` for immediate viewing.
- Run quick validation steps (helm lint, terraform fmt) locally and report output.

---



