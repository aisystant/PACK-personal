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

> The Personal Development (LR) program uses this pipeline as a concrete example of a system with inputs, outputs, and clear roles at each stage. It provides a software context for practicing systems thinking.

## 1. How to Read the Pipeline

Each stage follows the same pattern: **Input → Action (method/tool) → Output**.
The output of one stage becomes the input to the next.
This pattern applies to any production system, not just software delivery.

## 2. Delivery Stages

### Stage 1. Defining the Need
- **Input:** A business need or user problem
- **Action:** The product manager conducts interviews and builds a user story map
- **Output:** A PRD (Product Requirements Document) that describes what to build and why

---

### Stage 2. Technical Design
- **Input:** The PRD
- **Action:** The architect or technical lead uses the C4 model and architecture decision records (ADRs)
- **Output:** A technical specification and an architecture decision covering services, databases, and APIs

---

### Stage 3. Writing Code
- **Input:** The technical specification and architecture decision
- **Action:** The developer writes code on a `feature/...` branch and adds unit tests
- **Output:** Code on the branch

---

### Stage 4. Code Quality Control — Pull Request
- **Input:** Code on the branch
- **Action:** Colleagues review the code for logic, security, and style
- **Output:** An approved PR merged into `main`

> A **Pull Request (PR)** is a checkpoint, not just a merge button. The code stays out of the main branch until other reviewers approve it.

---

### Stage 5. Packaging the Code into an Image — Docker Build
- **Input:** A commit in `main`
- **Action:** The CI pipeline runs `docker build` to package the code with all its dependencies
- **Output:** A Docker image (an artifact that packages the operating system, runtime, and code for use in one container)

> **Docker** addresses the “it works on my machine but not on the server” problem. The image contains everything the program needs so it runs consistently across machines.

---

### Stage 6. Checking and Storing the Image
- **Input:** The Docker image
- **Action:** The CI pipeline runs tests, a linter, and security checks inside the image, then runs `docker push`
- **Output:** A checked image in the container registry with a version tag (`v1.2.0`)

> A **Container Registry** stores image versions. It is like Git for code, but it stores packaged software.

---

### Stage 7. Delivery to the Test Environment — Staging Deployment
- **Input:** The image in the registry
- **Action:** The CD pipeline (ArgoCD / Helm) passes the new image tag to **Kubernetes**
- **Output:** Kubernetes starts pods with the new version and performs a rolling update without interrupting the service

> **Kubernetes** is a platform for running containers. It takes an image, runs the required number of replicas as pods, monitors their health, and restarts failed instances. **Deployment** is the act of rolling out a new image through Kubernetes.

---

### Stage 8. Testing
- **Input:** The new version running in Kubernetes in the staging environment
- **Action:** The QA engineer runs end-to-end tests, smoke tests, and manual checks
- **Output:** A “ready for production” decision or a list of defects → return to stage 3

---

### Stage 9. Production Deployment
- **Input:** QA approval
- **Action:** The CD pipeline deploys the same image to the production Kubernetes environment
- **Output:** The software runs for the customer

---

### Stage 10. Monitoring
- **Input:** The software running in production
- **Action:** Prometheus, Grafana, and Sentry continuously collect metrics and alerts
- **Output:** System health data → input for the next cycle (→ stage 1)

---

## 3. Tool Map

| Tool | Role in the Pipeline |
|------------|-----------------|
| **Git / PR** | Code quality control before merging (stage 4) |
| **Docker** | Packaging code into a portable artifact (stages 5–6) |
| **Container Registry** | Storing image versions (stage 6) |
| **CI Pipeline** | Automating builds and checks (stages 5–6) |
| **CD Pipeline** | Automating image delivery (stages 7, 9) |
| **Kubernetes** | Running, scaling, and providing self-healing for container workloads (stages 7, 9) |
| **Monitoring** | Showing whether the software works for the customer (stage 10) |

## 4. Systems Distinction

The pipeline is a **production system** (level 2 in PD.FORM.027: cyber-physical systems).
Each stage has a role with a clear input and output. There are no unnecessary steps.
A failure at any stage prevents the result from moving forward. This is the fail-fast principle.

In LR, use this pipeline as a model for analyzing any pipeline, such as learning, publishing, or research.

