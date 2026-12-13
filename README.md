# StockFlow

Inventory and sales web application for small businesses. Personal portfolio project focused on data consistency, reliability, and verifiable delivery.

Supports managing **categories and products**, recording **inventory movements (in/out)**, confirming sales with **stock** deduction, viewing sales history, and a **daily dashboard**. Includes administrator authentication with BCrypt/JWT for private deployments.

**Published release:** [v1.0.0](https://github.com/JulianAscenzi/StockFlow/releases/tag/v1.0.0) · [Release CI run](https://github.com/JulianAscenzi/StockFlow/actions/runs/43548667219)

![StockFlow demo (10s): catalog, daily dashboard, sales history, and sale detail](docs/images/stockflow-demo.gif)

Real captures from 2026-11-13, commit `3699a59`, isolated local instance with sample data. Individual views: [product overview](docs/images/product-overview.png), [dashboard](docs/images/dashboard-demo.png), [sales history](docs/images/sales-history.png), and [sale detail](docs/images/sale-detail.png). Five-minute walkthrough: [demo script](docs/portfolio/Guion%20de%20demostracion.md).

## What it demonstrates

| Area | Evidence |
| --- | --- |
| Backend Engineering / Databases | Modular monolith in Java 21 + Spring Boot, PostgreSQL 17/Flyway, transactions, concurrency control, and persistent idempotency. |
| Testing | Unit, MVC, real PostgreSQL integration tests, and React/TypeScript browser flows in Chromium. |
| Reliability / Observability | Probes, graceful shutdown, JSON logs with request ID, Micrometer, dashboards, SLI/SLO, error budget, and alerts. |
| Containers / Kubernetes / Platform Engineering | Reproducible Compose setup, two replicas in kind, persistent storage, and Helm chart with recovery experiments. |
| CI / Supply Chain | GitHub Actions validates and publishes OCI images to GHCR with SBOM/provenance and digest-based promotion. |
| Infrastructure as Code / Cloud Architecture | Statically validated Terraform, ECS/EKS/EC2 ADR, and AWS cost analysis; no AWS resources provisioned. |

## Architecture

```mermaid
flowchart TB
    User[User] --> Frontend[React + TypeScript Frontend] --> Backend[Spring Boot Backend] --> DB[PostgreSQL]
    subgraph Local[Local lab: Kubernetes / Helm or Docker Compose]
      Frontend
      Backend
      DB
      Prom[Prometheus] --> Grafana[Grafana]
      Prom --> Alerts[Alertmanager]
    end
    Backend -->|scraped metrics| Prom
    GitHub[GitHub] --> CI[CI: tests + OCI + smoke] --> GHCR[GHCR: digest-pinned artifacts]
    GHCR -.->|manual promotion| Local
    TF[Terraform] -.-> AWS[AWS design: ECS Fargate + ALB + RDS]
```

Dashed arrows represent manual promotion and unprovisioned cloud design. Kind runs on a single node with a single PostgreSQL instance; its limits are documented. [Technical architecture](docs/ARCHITECTURE.md).

## Quick start

Prerequisites: Docker with Compose; internet access for the initial build.

```bash
git clone https://github.com/JulianAscenzi/StockFlow.git
cd StockFlow
cp .env.example .env
```

Edit `.env`: replace `POSTGRES_PASSWORD`, `APP_ADMIN_PASSWORD`, `APP_JWT_SECRET`, and `GRAFANA_ADMIN_PASSWORD`. Generate **each value separately** with `openssl rand -hex 32`; the JWT secret requires at least 32 characters. Keep `APP_AUTH_ENABLED=true`.

```bash
docker compose up --build
```

Open **http://localhost:5173** and sign in with `APP_ADMIN_EMAIL` and your password. Create a category/product → record stock entry → confirm a sale → view summary. Grafana: http://localhost:3000. To stop while preserving data: `docker compose down`.

Configuration, ports, Maven/Vite development, and troubleshooting: [local development guide](docs/LOCAL_DEVELOPMENT.md). The [Vercel/Render demo](docs/DEPLOYMENT.md) uses sample data and depends on free-tier services; it is not required to evaluate the repository.

## Tests

**406 backend tests and 35 Playwright scenarios** in the latest recorded evidence: [STATUS](docs/STATUS.md). They cover domain logic, services, HTTP contracts, PostgreSQL migrations/repositories, rollback, concurrency, idempotency, and browser flows. Local validation and [v1.0.0 CI](https://github.com/JulianAscenzi/StockFlow/actions/runs/43548667219) passed for release commit `8cfd8c7`.

```bash
(cd backend && ./mvnw test)
npm --prefix frontend ci
npm --prefix frontend exec -- playwright install --with-deps chromium
npm --prefix frontend run test:e2e
```

Browser tests run against isolated backend and PostgreSQL instances. [Execution details](docs/LOCAL_DEVELOPMENT.md#pruebas-de-navegador-aisladas).

## Engineering highlights

- Sale, stock, movements, and idempotency key commit or roll back in a single transaction.
- Pessimistic locks ordered by product ID with lock-scoped refresh prevent overselling and stale JPA reads.
- Persisted UUID + SHA-256 fingerprint recover a sale without repeating stock deductions; snapshots preserve history.
- Separate liveness and readiness probes avoid restarting healthy JVMs when PostgreSQL goes down.
- Success metrics recorded after commit with bounded labels; PostgreSQL remains the source of truth.
- Explicit-coverage SLOs, error budget, and two-window burn-rate alerts.
- CI promotes the exact tested OCI image without rebuilding; Helm deploys by digest with attached SBOM/provenance.

## Reliability experiments

Local samples executed on 2026-10-03, preserved in [Kubernetes](docs/KUBERNETES.md#resultados-medidos-2026-10-03) and [STATUS](docs/STATUS.md); these are point-in-time observations, not performance guarantees.

| Experiment | Observed result |
| --- | --- |
| Self-healing | Pod deleted and replaced in 26.59 s; 121 HTTP 200 reads. |
| PostgreSQL outage | Liveness UP, readiness DOWN, scraper UP; Compose returned infrastructure 503 and recovered without restarting the JVM. Kubernetes removed endpoints without restarting the backend. |
| Graceful shutdown | In-flight blocked request completed with 200; clean HTTP/JPA/Hikari shutdown, exit code 143 on SIGTERM, no SIGKILL. |
| Rolling deployment / rollback | 232 / 237 reads respectively, all HTTP 200. |
| Liveness failure | Suspended JVM; kubelet restarted the replica (`restartCount` 0→1); recovered in 49.33 s. |

Provisional SLI/SLO, error budget, and burn-rate alerts: [SRE](docs/SRE.md). Diagnostics: [runbooks](docs/RUNBOOK.md). Operations and packaging: [OPERATIONS](docs/OPERATIONS.md), [Helm](docs/HELM.md).

## CI / Supply chain

`commit → tests → OCI → smoke → GHCR → digest`

Only `main` and stable tags publish after all validations pass. OCI images carry SHA tags, SPDX SBOMs, and SLSA v1 provenance; CI verifies the remote digest. Publication and anonymous pull from kind are recorded. Attestations are not equivalent to third-party signing or SLSA certification. [Contract and limits](docs/CONTAINER_REGISTRY.md).

## Cloud / Terraform

AWS architecture designed and Terraform implemented, with static validation and seven mock tests. **No AWS deployment or permanent provisioning**, deliberately to avoid unnecessary cloud costs. ECS/EKS/EC2 comparison and the ECS Fargate + ALB + RDS choice are documented; tests do not certify live cloud operation.

[ADR](docs/adr/0001-cloud-runtime.md) · [Terraform](terraform/README.md) · [Costs and assumptions](docs/AWS_COSTS.md).

## Explore the portfolio

[Documentation map](docs/Inicio.md) · [CV, LinkedIn, and interview notes](docs/PORTFOLIO.md) · [Pending captures](docs/images/README.md) · [Completed roadmap and optional improvements](docs/ROADMAP.md) · [v1.0.0 draft](docs/RELEASE_NOTES_1.0.0.md).

[MIT](LICENSE) License.
