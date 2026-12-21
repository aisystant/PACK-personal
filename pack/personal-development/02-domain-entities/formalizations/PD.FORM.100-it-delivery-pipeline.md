---
created: 2026-05-13
epistemic_stage: formed
id: PD.FORM.100
related:
  context:
  - PD.FORM.027
  - PD.METHOD.024
status: active
subtype: formalization
summary: 'Software delivery pipeline from product manager to customer: input–action–output
  and the roles of Docker, pull requests, and Kubernetes'
type: domain-entity
---

# Formalization: Software Delivery Pipeline

> The Personal Development Program (LR) uses this pipeline as a concrete example of a system with inputs, outputs, and clear roles at each stage. It provides a software context for practicing Systems Thinking.

## 1. How to Read the Pipeline

Each stage follows the same pattern: **Input → Action (Method or tool) → Output**.
The output of one stage becomes the input to the next.
This pattern applies to any production system, not just software delivery.

## 2. Pipeline Stages

### Stage 1. Define the Need
- **Input:** a business Need or a user Problem
- **Action:** the product manager conducts interviews and creates a user story map
- **Output:** a PRD (Product Requirements Document) that describes what to build and why

---

### Stage 2. Design the System
- **Input:** PRD
- **Action:** the architect or technical lead uses the C4 model and records decisions in ADRs
- **Output:** a technical specification and an Architecture decision covering Services, databases, and APIs

---

### Stage 3. Write the Code
- **Input:** technical specification and Architecture decision
- **Action:** the developer writes code in a `feature/...` branch and covers it with unit tests
- **Output:** code in the branch

---

### Stage 4. Review the Code — Pull Request
- **Input:** code in the branch
- **Action:** colleagues review the code for logic, security, and style
- **Output:** an approved PR merged into `main`

> A **Pull Request (PR)** is a checkpoint, not a button for pushing code. Code does not enter the main branch until other reviewers approve it.

---

### Stage 5. Package the Code as an Image — Docker Build
- **Input:** a commit in `main`
- **Action:** the CI Pipeline runs `docker build` to package the code with its dependencies
- **Output:** a Docker image (an Artifact that bundles the operating system, runtime, and code for use in a container)

> **Docker** addresses the “it works on my machine but not on the server” problem. The image contains everything the program needs, so it runs the same way across machines.

---

### Stage 6. Check and Store the Image
- **Input:** Docker image
- **Action:** the CI Pipeline runs tests, a linter, and security checks inside the image, then runs `docker push`
- **Output:** a checked image in the Container Registry with a version tag (`v1.2.0`)

> A **Container Registry** stores image versions. It serves a similar purpose to Git, but for packaged software rather than source code.

---

### Stage 7. Deliver to the Test Environment — Staging Deployment
- **Input:** an image in the Registry
- **Action:** the CD Pipeline (ArgoCD / Helm) passes the new image tag to **Kubernetes**
- **Output:** Kubernetes starts Pods with the new version and performs a rolling update without interrupting the Service

> **Kubernetes** is a Platform for running containers. It takes an image, starts the required number of copies as Pods, monitors their health, and restarts containers that fail. **Deployment** is the act of giving Kubernetes the new image to run.

---

### Stage 8. Test the New Version
- **Input:** the new version running in the Kubernetes staging Environment
- **Action:** the QA engineer runs end-to-end tests, smoke tests, and manual checks
- **Output:** “ready for production” or a list of defects → return to stage 3

---

### Stage 9. Deploy to Production
- **Input:** QA approval
- **Action:** the CD Pipeline deploys the same image to the Kubernetes production Environment
- **Output:** the software runs for the customer

---

### Stage 10. Monitoring
- **Input:** software running in production
- **Action:** Prometheus, Grafana, and Sentry continuously collect metrics and surface alerts
- **Output:** data on System health → input to the next cycle (stage 1)

---

## 3. Tool Map

| Tool | Role in the pipeline |
|------------|-----------------|
| **Git / PR** | Code quality checks before merging (stage 4) |
| **Docker** | Packages code as a portable Artifact (stages 5–6) |
| **Container Registry** | Stores image versions (stage 6) |
| **CI Pipeline** | Automatically builds and checks the image (stages 5–6) |
| **CD Pipeline** | Automatically delivers the image (stages 7 and 9) |
| **Kubernetes** | Platform for running, scaling, and Self-healing (stages 7 and 9) |
| **Monitoring** | Shows whether the software works for the customer (stage 10) |

## 4. Systems Distinction

The pipeline is a **production system** (level 2 in PD.FORM.027: cyber-physical systems).
Each stage plays a Role with a clear input and output. No Step is redundant.
A failure at any stage stops the pipeline from proceeding. This is the fail-fast principle.

In the Personal Development Program, use this pipeline as a model for analyzing any pipeline, including learning, publishing, or research.

