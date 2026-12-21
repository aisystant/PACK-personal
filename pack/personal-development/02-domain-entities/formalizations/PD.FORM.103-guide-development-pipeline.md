---
created: 2026-05-17
epistemic_stage: formed
id: PD.FORM.103
related:
  context:
  - PD.FORM.100
  - PD.FORM.089
  - PD.FORM.087
status: active
subtype: formalization
summary: 'Universal guide development and change pipeline: 10 input–action–output
  stages from concept to production, analogous to PD.FORM.100'
type: domain-entity
---

# Formalization: Guide Development and Change Pipeline

> This document describes the lifecycle of a universal guide for the LR program, from concept through publication and updates. It follows the same structure as PD.FORM.100 (the IT pipeline): each stage has an input, an action, and an output. The output of one stage becomes the input to the next, and each Role has clearly defined authority.

## 1. How to Read the Pipeline

Each stage follows **Input → Action (Method or tool) → Output**.
The output of one stage becomes the input to the next.
This pattern applies to any production System, not just IT.

**Analogy with the IT pipeline (PD.FORM.100):**

| IT Pipeline | Guide Pipeline |
|-------------|----------------|
| PRD (what and why) | Guide Concept (subject, growth axis, Mastery stages) |
| Architecture | S→SS structure + Pack Mapping |
| Code on a branch | Subsection Markdown |
| Pull Request | Sub-agent Review (🟡) |
| Docker image | Compiled subsection in staging |
| Container Registry | Git Repository with version tags |
| Kubernetes | Documentation site (`aisystant/docs:main`) |
| QA engineer | Pilot (🟢) with a 6/6 checklist |
| Production | Production site for pilots |
| Monitoring | Pilot feedback + Pack drift detector |

## 2. Pipeline (10 Stages)

### Stage 1. Guide Concept

- **Input:** a request for a new guide or a signal to update an existing one (a Pack Change, a new Mastery stage, or a worldview shift)
- **Action:** the author defines the guide's subject (Pilot / IWE machine / thinking tool), growth axis (W / M / I), target Mastery stages, and scope (what it does NOT cover)
- **Output:** a 1–2-page Concept document titled "What This Guide Is and Why It Is Needed" (section `## Distinction Among N Guides`)

> **Difference from IT:** in IT, a business Need drives the work. Here, the Pack (the LR program Ontology) drives it. The Pack Owner is the counterpart of the product manager.

---

### Stage 2. Guide Structure (S → SS)

- **Input:** Guide Concept
- **Action:** the author divides the guide into sections (S1...SN) and subsections (SS1...SSM), taking into account the progression across Mastery stages. For each subsection, the author records `mastery_node` (the node), `stage_relevant` (the stages where it is useful), and `prerequisites`
- **Output:** `structure-guide-N.md` in `DS-principles-curriculum/specs/v4-reference/` (structure without text)

> **Decision between Concept and structure:** what should define the sections: phases of the progression, Mastery nodes, Roles, or Methods? This is an instructional decision, not a technical one.

---

### Stage 3. Pack Mapping

- **Input:** Guide Structure + PD Pack (FORM/METHOD/CAT/FAIL)
- **Action:** for each subsection, the author specifies `introduces` (new concepts), `uses` (concepts the subsection draws on), the `cp_checks` / `bh_checks` arrays (which independent slices and characteristics to check; an empty array is valid), and a `(PD.FORM.NNN)` reference for each concept
- **Output:** `structure-guide-N.md` with completed subsection frontmatter and an evidence graph

> **The Pack is the source of truth.** Every concept in `introduces` must appear in the Pack. Otherwise, it indicates a Pack gap (FAIL.NNN) or drift.

---

### Stage 3.5. Pack Sufficiency Gate (Blocking)

- **Input:** Guide Structure with `introduces` for every subsection
- **Action:** an automated check verifies that the Pack covers every concept in `introduces`:
  1. The concept appears in `PACK-personal/ontology.md` §2 (the canonical Registry).
  2. The concept has a Pack source (`PD.FORM.NNN`, `PD.METHOD.NNN`, `PD.CAT.NNN`, or `PD.WP.NNN`).
  3. A qualifier distinguishes concepts that share a name but have different `U.*` parents.
- **Output:** PASS (proceed to Stage 4) OR FAIL with a list of orphan concepts → **"Run a Pack Sprint instead of writing"**

> **Principle:** if a concept is not in the Pack, it does not belong in the guide. First, formalize the concept with the Knowledge Extractor (`DP.AISYS.013`). Then add it to `ontology.md` §2 and to a Pack source. Only then add it to the subsection's `introduces`. Do not write the text first and formalize the concept later. That order lets drift accumulate and blocks the Tailor.

| Orphan Concept Scenario | Action |
|---|---|
| A new concept comes up during writing | **Stop.** Record it in the pipeline's candidate Registry (`07-concept-candidates-v4.md`), run it through the Knowledge Extractor, and wait for it to appear in `ontology.md` §2 before writing. |
| A concept appears in an older guide but not in the Pack | The older guide is legacy material, not the source of truth. Extract the concept and formalize it before using it. |
| A concept appears in the Concept Graph or the candidate Registry | These are derived Artifacts, not sources of truth. Wait for formalization. |

**Exception:** everyday analogies and case examples are allowed without a Pack source because they are not theoretical concepts. They **do not go** in `introduces` and **do not become** concept nodes in the graph.

**Analogy with the IT pipeline:** the Pack Sufficiency Gate works like a type check before compilation. Without it, the code appears to build, but it fails at runtime for the first user: the Tailor cannot build a route through an orphan concept.

**Implementation:** `v4-lint.py porter` + `v4-lint.py structure` return FAIL when they find an orphan concept (CHECKLIST-subsection §🔴 A.8). Without a PASS, `build-skeleton.py` does not create a PR skeleton.

---

### Stage 4. Subsection Skeleton (Deterministic Assembly)

- **Input:** `subsection_id` + structure + Pack
- **Action:** the author or the `build-skeleton.py` Script assembles a Markdown skeleton with frontmatter, headings, and placeholders based on the structure. The skeleton contains no body text
- **Output:** a Markdown subsection file with a skeleton ready for content

> **Goal:** eliminate the routine of starting from a blank screen. The Subsection Skeleton provides the structure, and the author fills in the content.

---

### Stage 5. Write the Content (Manually or with LLM Build)

- **Input:** Subsection Skeleton + context (structure + Pack + Role prefixes + narrative arc) + **PACK-rhetoric** (when available), which contains illustration cards tagged by concept and Mastery stage
- **Action:** the author writes the text using WRITING-PIPELINE Stage 4, OR an LLM (Claude API) generates a Draft that the author edits. Follow the "meme → Method → worldview" Ontology (see PD.FORM.087). For illustrations (case examples and analogies), **check PACK-rhetoric first** for the concept and Mastery stage. Reuse a suitable illustration if one exists. Otherwise, create one and submit it for formalization
- **Output:** a Markdown subsection file with the content filled in

> **PACK-rhetoric:** a shared collection of anonymized illustrations: illustrative examples, analogies, and antitheses tagged by Domain, Mastery stage, and concept. All four guides explain the same concept with a consistent analogy instead of improvising a new one each time.

> **Docker image analogy:** the content, structure, and metadata form a single Artifact.

---

### Stage 6. Quality Gate — Automated (🔴 Lint)

- **Input:** completed subsection
- **Action:** `v4-lint` runs five checks (structure, porter, cross-guide, pack-drift, graph). Exit code 0 means PASS
- **Output:** PASS (proceed) or FAIL (send diagnostics to the author)

> **CI analogy:** automated checks cover structure, frontmatter, Pack references, and the concept graph. They apply formal rules without interpreting the content.

---

### Stage 7. Quality Gate — Content Review (🟡 Sub-agent)

- **Input:** subsection with 🔴 PASS
- **Action:** a Claude Opus sub-agent reads the text and applies semantic criteria: concept boundaries (A.6), narrative chain (meme→Method→worldview), tone across the Mastery-stage progression, Practice and time, the analogy, and alignment with the Pack
- **Output:** a PASS/FAIL report with quotes from the text

> **Pull Request Review analogy:** a separate reviewer looks at the work and decides whether to merge it or send it back.

---

### Stage 8. Deliver to Staging

- **Input:** subsection with 🔴+🟡 PASS
- **Action:** the CD pipeline (GitHub Actions) copies the file to `aisystant/docs:staging-v4/docs/ru/personal-new-staging/`, rebuilds the documentation site, and publishes it at a URL
- **Output:** staging version of the subsection, accessible at a URL for Pilot Testing

> **Kubernetes staging cluster analogy:** production-grade Infrastructure isolated from production users.

---

### Stage 9. Pilot Testing (🟢 Human)

- **Input:** staging version of the subsection
- **Action:** at least 3 pilots read the subsection and use the `pilot-feedback` issue Template to assess it against six criteria: it dispels the meme, the Method is applicable, the timing is appropriate, the analogy helps, there are no barriers, and the subsection prompts a worldview shift
- **Output:** `pilot-approved` label (at least 3 pilots each score it 6/6) OR `needs-rework` (return to Stage 5)

> **QA engineer analogy:** check whether the product works for a real user, not just under lab conditions.

---

### Stage 10. Production Deployment + Monitoring

- **Input:** subsection with the `pilot-approved` label
- **Action:** merge `staging-v4` into `main`. The CD pipeline deploys to `aisystant/docs/docs/ru/personal-new/` and notifies active pilots in Telegram. In parallel, the Pack watcher tracks Pack Changes and creates an issue when drift > 0
- **Output:** subsection in the production guide + pilot feedback + a drift issue when the Pack changes → input to the next update cycle (→ Stage 1 or Stage 5)

> **Prometheus/Grafana analogy:** monitor the System continuously. A failure is a signal, not a disaster.

---

## 3. Tool Map

| Tool | Role in the Pipeline | Stage |
|------|----------------------|-------|
| **structure-guide-N.md** | Structure Artifact (S→SS) | 2–3 |
| **PD Pack** | Source of the Ontology and metrics | 1, 3, 6, 10 |
| **build-skeleton.py** | Deterministic Subsection Skeleton assembly | 4 |
| **WRITING-PIPELINE Stage 4** | Prompt for LLM Build | 5 |
| **Claude API** | LLM Draft generation | 5 (optional) |
| **v4-lint** | Automated Quality Gate | 6 |
| **Claude Opus sub-agent** | Content Review (🟡) | 7 |
| **GitHub Actions** | CI/CD automation | 6, 8, 10 |
| **Staging site** | Isolated test Environment | 8–9 |
| **pilot-feedback issue Template** | Pilot feedback channel | 9 |
| **Pack watcher** | Detects drift between the Pack and the curriculum | 10 |

---

## 4. Pipeline Roles

| Role | Stages | Reference |
|------|--------|-----------|
| **Author/Editor** | 1, 2, 3, 5, 7 (Fixes) | — |
| **Pack Owner** | 1 (updates), 10 (drift detection) | PACK-personal |
| **Navigator (R27)** | 5 (tone by Mastery stage), 7 (🟡 narrative arc) | role-prefixes.md |
| **Diagnostician (R28)** | 9 (indirectly, through the Pilot's cp Profile) | — |
| **Tailor** | 5 (LLM Build), 10 (rebuilds the personal guide when the universal guide changes) | — |
| **Sub-agent Reviewer** | 7 (Claude Opus, context isolation) | WRITING-PIPELINE Stage 9 |
| **Pilot** | 9 (human testing) | — |
| **Certifier** | 10 (bh metrics inform the rebuild) | — |
| **Platform (CI/CD)** | 4, 6, 8, 10 | — |

---

## 5. System Distinction

The guide pipeline is a **production System for instructional materials**. It is a level 3 sociotechnical System under PD.FORM.027 because people perform the Pilot and Author Roles.

Each stage has a Role with a clear input and output. There are no redundant steps.
A failure at any stage stops the pipeline from advancing. This is the fail-fast principle:
- FAIL 🔴 → return to Stage 5 with diagnostics
- FAIL 🟡 → return to Stage 5 with the sub-agent's comments
- FAIL 🟢 → return to Stage 5 with the `needs-rework` label

## 6. Differences from PD.FORM.100 (IT Pipeline)

| Aspect | PD.FORM.100 (IT) | PD.FORM.103 (Guide) |
|--------|------------------|---------------------|
| **Source** | User's business Need | PD Pack (Ontology) |
| **Artifact** | Docker image (executable code) | Markdown subsection (text) |
| **QA** | E2E and smoke tests | Six Pilot Testing criteria |
| **Quality Gate** | 🔴 only (lint and tests) | 🔴+🟡+🟢 (machine + agent + Pilot) |
| **Monitoring** | Prometheus (operational metrics) | Pack drift + pilot feedback |
| **Deployment** | Kubernetes (rolling update) | Git push to `aisystant/docs:main` |
| **Versioning** | Semver `v1.2.0` | Guide semver `v4.X.Y` |

**Main difference:** in IT, machines can check whether something works. In instructional work, automated checks are not enough: Stage 7 uses a sub-agent to interpret the content, and Stage 9 requires a human Pilot. This is a property of the Domain, not a flaw.

## 7. Use in the LR Program

The pipeline supports three modes:

1. **Create a new guide** — run the full pipeline 1→10
2. **Update a subsection** — start at Stage 5 (content), then run 6→10
3. **Respond to drift** — start at Stage 10 when a drift issue arrives → Stage 1 to decide whether an update is needed → 5→10 if needed

Context: LR program guides, the Platform pipeline, and ownership of PACK-personal.

