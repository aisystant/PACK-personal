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

## 1. How to read the pipeline

Each stage follows the same pattern: **Input → Action (method/tool) → Output**.
The output of one stage becomes the input to the next.
This pattern applies to any production system, not just software.

## 2. Delivery stages

### Stage 1. Define the need
- **Input:** Business need or user problem
- **Action:** The product manager interviews users and builds a user story map
- **Output:** PRD (Product Requirements Document) that describes what to build and why

---

### Stage 2. Design the solution
- **Input:** PRD
- **Action:** The architect or technical lead uses the C4 model and architecture decision records (ADRs)
- **Output:** Technical specification and architecture decision covering services, databases, and APIs

---

### Stage 3. Write the code
- **Input:** Technical specification and architecture decision
- **Action:** The developer writes code on a `feature/...` branch and covers it with unit tests
- **Output:** Code on the branch

---

### Stage 4. Check code quality — pull request
- **Input:** Code on the branch
- **Action:** Peers review the code for logic, security, and style
- **Output:** Approved PR merged into `main`

> A **Pull Request (PR)** is a checkpoint, not a button for pushing code. The code does not enter the main branch until other people approve it.

---

### Stage 5. Package the code into an image — Docker build
- **Input:** Commit in `main`
- **Action:** The CI pipeline runs `docker build` to package the code with all its dependencies
- **Output:** A Docker image (an artifact that packages the operating system environment, runtime, and code for use in one container)

> **Docker** addresses the “it works on my machine but not on the server” problem. The image contains everything the application needs, so it runs the same way across machines.

---

### Stage 6. Check and store the image
- **Input:** Docker image
- **Action:** The CI pipeline runs tests, a linter, and security checks inside the image, then runs `docker push`
- **Output:** A checked image in the Container Registry with a version tag (`v1.2.0`)

> A **Container Registry** stores versions of images. It is like Git for code, but for packaged applications.

---

### Stage 7. Deliver to the test environment — staging deployment
- **Input:** Image in the Container Registry
- **Action:** The CD pipeline (ArgoCD / Helm) passes the new image tag to **Kubernetes**
- **Output:** Kubernetes starts pods with the new version and performs a rolling update without interrupting the service

> **Kubernetes** is a platform for running containers. It uses the image to start the required number of pods, monitors their health, and restarts failed workloads. **Deployment** is the process of handing the new image to Kubernetes.

---

### Stage 8. Test the new version
- **Input:** New version running in the Kubernetes staging environment
- **Action:** The QA engineer runs end-to-end tests, smoke tests, and manual checks
- **Output:** “Ready for production” or a list of defects → return to stage 3

---

### Stage 9. Deploy to production
- **Input:** QA approval
- **Action:** The CD pipeline deploys the same image to the Kubernetes production environment
- **Output:** The application runs for the customer

---

### Stage 10. Monitor the application
- **Input:** Application running in production
- **Action:** Prometheus, Grafana, and Sentry continuously collect metrics and alerts
- **Output:** System health data → input for the next cycle (→ stage 1)

---

## 3. Tool map

| Tool | Role in the pipeline |
|------------|-----------------|
| **Git / PR** | Code quality checks before merging (stage 4) |
| **Docker** | Packaging code into a portable artifact (stages 5–6) |
| **Container Registry** | Storage for image versions (stage 6) |
| **CI Pipeline** | Automated builds and checks (stages 5–6) |
| **CD Pipeline** | Automated image delivery (stages 7 and 9) |
| **Kubernetes** | Platform for running, scaling, and recovering workloads (stages 7 and 9) |
| **Monitoring** | Visibility into whether the application works for the customer (stage 10) |

## 4. Systems distinction

The pipeline is a **production system** (scale 2 in PD.FORM.027: cyber-physical systems).
Each stage serves a distinct role with a clear input and output. There are no unnecessary steps.
A failure at any stage prevents the output from moving forward. This is the fail-fast principle.

In Personal Development, use this model to analyze any pipeline, such as one for learning, publishing, or research.

