# TaskOps-GitOps — Detailed Working Process

## What Is This Project?

TaskOps is a **cloud-native, microservice-based Todo application** built to demonstrate end-to-end DevOps and GitOps practices on Azure. It combines a React frontend, three independent FastAPI backend services, and a fully automated CI/CD + GitOps pipeline that builds, pushes, and deploys containers to Kubernetes without any manual intervention.

---

## Architecture at a Glance

```
User Browser
    |
    v
React UI (Nginx on AKS)
    |       |         |
    v       v         v
add-task  get-task  delete-task   <-- Three FastAPI microservices
    \        |        /
     \       v       /
      Azure SQL Server (MSSQL)
```

**Infrastructure layer:**  Terraform provisions all Azure resources (AKS, ACR, SQL Server, Resource Group).  
**Delivery layer:**  GitHub Actions builds Docker images → pushes to ACR → Argo CD syncs Helm charts to AKS.

---

## Component Breakdown

### 1. Frontend — `Services/TaskOps-ui/`
- Built with **React 18** and **Material-UI (MUI)**.
- Three actions: fetch all tasks, create a task, delete a task.
- Each action calls a separate backend service endpoint (microservice pattern).
- Built into a static bundle in **Stage 1** of the Dockerfile, then served by **Nginx** in Stage 2 (multi-stage build for minimal image size).
- Exposed at `ui.collegesmate.shop` via Kubernetes Ingress.

### 2. Backend Microservices — `Services/TaskOps-*/`
All three services follow the same pattern:

| Service | Path | Endpoint | Action |
|---|---|---|---|
| add-task | `/tasks` (POST) | Inserts a new task row |
| get-task | `/tasks` (GET), `/tasks/{id}` (GET) | Reads tasks from DB |
| delete-task | `/tasks/{id}` (DELETE) | Deletes a task by ID |

- Written in **Python (FastAPI)** with **pyodbc** for SQL Server connectivity.
- Each service creates the `Tasks` table on startup if it doesn't exist (idempotent init).
- Each is containerised with its own **Dockerfile** that installs the Microsoft ODBC driver for SQL Server.
- Database connection string is injected via environment variable (set through Helm values).

### 3. Infrastructure — `Terraform/`
Modular Terraform that provisions four Azure resources:

| Module | Resource |
|---|---|
| `azurerm_resource_group` | Resource group (`test`, North Europe) |
| `azurerm_kubernetes_services` | AKS cluster (`test32971`, 1 node) |
| `azurerm_container_registry` | ACR (`test32971`, Premium SKU) |
| `azurerm_database` | MSSQL Server + Database (`test32971`) |

- All resources have `prevent_destroy = true` to avoid accidental deletion.
- Environment-specific values live in `Terraform/environments/dev/terraform.tfvars`.

### 4. CI/CD Pipelines — `.github/workflows/`
Four independent GitHub Actions workflows, one per service, triggered by **path-based filters**:

```
Code pushed to Services/TaskOps-add-task/
    --> "Add Task Image Build-Push.yml" triggers
    --> Checkout code
    --> Authenticate to Azure (OIDC — no stored credentials)
    --> Login to ACR
    --> Docker build & tag (add-task-image:v2)
    --> Docker push to ACR
```

Path-based triggers mean only the changed service rebuilds — no unnecessary rebuilds.

### 5. GitOps Deployment — `Argocd/` + `Helm/taskOps/`
Argo CD watches this repository and syncs cluster state to match Git:

```
Git repo (Helm charts + values)
    --> Argo CD detects change
    --> Renders Helm templates with layered values:
        - Helm/taskOps/Values.yaml (base)
        - gitops/dev/Values.yaml (env override)
    --> Applies rendered manifests to AKS namespace "dev"
    --> Auto-prunes deleted resources
    --> Self-heals if cluster drifts from Git
```

Each service has three Kubernetes resources in `Helm/taskOps/templates/<service>/`:
- **Deployment** — runs the container (2 replicas, rolling update)
- **Service** — exposes the container internally on port 8080
- **Ingress** — routes external traffic from a hostname to the service

---

## End-to-End Flow: What Happens When You Push Code

1. Developer pushes changes to e.g. `Services/TaskOps-add-task/app.py`.
2. GitHub detects the path match → triggers `Add Task Image Build-Push.yml`.
3. Workflow authenticates to Azure via **OIDC** (no password stored in secrets).
4. Docker image is built, tagged `add-task-image:v2`, and pushed to **ACR**.
5. Developer updates the image tag in `gitops/dev/Values.yaml` and pushes.
6. **Argo CD** detects the values change in Git.
7. Argo CD re-renders the Helm chart with the new tag and applies it to **AKS**.
8. Kubernetes performs a rolling update — new pods come up, old ones terminate.
9. Traffic is routed to new pods via Ingress and the Kubernetes Service.

---

## Key Technologies Used

| Category | Technology |
|---|---|
| Frontend | React 18, Material-UI, Axios, Nginx |
| Backend | Python, FastAPI, pyodbc, Pydantic |
| Database | Azure SQL Server (MSSQL) |
| Containers | Docker (multi-stage builds) |
| Registry | Azure Container Registry (ACR) |
| Orchestration | Kubernetes (AKS) |
| IaC | Terraform (AzureRM provider) |
| CI/CD | GitHub Actions (OIDC auth) |
| GitOps | Argo CD |
| Packaging | Helm charts |

---

## Resume Blurbs (pick one)

**Option 1 (concise):**
> Built **TaskOps-GitOps**, a cloud-native microservices platform on Azure using FastAPI, React, Docker, Terraform, and GitHub Actions. Implemented a full GitOps pipeline with Argo CD and Helm that automatically syncs Kubernetes deployments on every Git push, eliminating manual deployment steps.

**Option 2 (impact-focused):**
> Designed and deployed a production-grade **GitOps automation system** on AKS — provisioned Azure infrastructure (AKS, ACR, SQL Server) with modular Terraform, built path-triggered GitHub Actions CI pipelines with OIDC authentication, and configured Argo CD with Helm to achieve zero-touch continuous delivery across microservices.

**Option 3 (skills-forward):**
> Developed **TaskOps**, a microservice Todo application demonstrating end-to-end DevOps: Python FastAPI backends with Azure SQL, React/Nginx frontend, multi-stage Docker builds, Terraform IaC, GitHub Actions CI, and Argo CD GitOps delivery to Kubernetes — showcasing the full cloud-native software delivery lifecycle.

**Option 4 (one-liner for skill lists):**
> TaskOps-GitOps: Full-stack cloud-native app with Terraform-provisioned Azure infrastructure, GitHub Actions CI, and Argo CD GitOps delivery to AKS using Helm charts.

**Option 5 (balanced):**
> Architected and automated a cloud-native **microservices platform** (Python FastAPI + React) on Azure Kubernetes Service — leveraged Terraform for reproducible infrastructure, GitHub Actions with OIDC for secure CI, and Argo CD for GitOps-based continuous delivery with auto-sync and self-healing enabled.
