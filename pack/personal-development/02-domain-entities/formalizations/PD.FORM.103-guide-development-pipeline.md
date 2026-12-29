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
summary: 'Universal guide development and update pipeline: 10 input–action–output
  steps from concept to production, modeled on PD.FORM.100'
type: domain-entity
---

# Formalization: Guide Development and Update Pipeline

> This document describes the lifecycle of a universal guide for the Personal Development (LR) program, from concept to publication and updates. It follows the same structure as PD.FORM.100 (the IT program pipeline). Each step has an input, an action, and an output. The output of one step feeds the next, and each role has clearly defined authority.

## 1. How to Read the Pipeline

Each step: **Input → Action (method/tool) → Output**.
The output of one step becomes the input of the next.
This structure applies to any production system, not just IT.

**Analogy with the IT pipeline (PD.FORM.100):**

| IT pipeline | Guide pipeline |
|-------------|----------------|
| PRD (what and why) | Guide concept (subject, axis, stages) |
| Architecture | S→SS structure + pack mapping |
| Code on a branch | Subsection Markdown |
| Pull Request | Subagent review (🟡) |
| Docker image | Compiled subsection in staging |
| Container Registry | Git repository with version tags |
| Kubernetes | Documentation site (`aisystant/docs:main`) |
| QA engineer | Pilot tester (🟢) with a 6/6 checklist |
| Production | Production site for pilot testers |
| Monitoring | Pilot feedback + pack drift detector |

## 2. Pipeline (10 Steps)

### Step 1. Guide Concept

- **Input:** a request for a new guide or a signal to update one (a pack change, a new stage, or a shift in worldview)
- **Action:** the author defines the subject of the guide (practitioner, machine, or thinking tool), the growth axis (W / M / I), the stages the guide serves, and what it excludes
- **Output:** a 1–2 page concept document titled “What This Guide Is and Why It Is Needed”

> **Difference from IT:** the IT pipeline starts with a business need. The guide pipeline starts with the pack (the ontology of the Personal Development program). The pack owner plays a role similar to that of a product manager.

---

### Step 2. Guide Structure (S → SS)

- **Input:** guide concept
- **Action:** the author divides the guide into sections (S1...SN) and subsections (SS1...SSM), following the progression across stages. For each subsection, the author records `mastery_node` (the node), `stage_relevant` (the stages where the subsection is useful), and `prerequisites`
- **Output:** `structure-guide-N.md` in `DS-principles-curriculum/specs/v4-reference/` (structure without body text)

> **Decision between concept and structure:** decide what to organize sections around: phases of the progression, mastery nodes, roles, or methods. This is a decision about the teaching method, not a technical one.

---

### Step 3. Pack Mapping

- **Input:** guide structure + the PD pack (FORM/METHOD/CAT/FAIL)
- **Action:** for each subsection, the author fills in `introduces` (new concepts), `uses` (concepts the subsection draws on), and the `cp_checks` / `bh_checks` arrays (which independent slices and characteristics to check; empty arrays are allowed). The author also adds a `(PD.FORM.NNN)` reference for each concept
- **Output:** `structure-guide-N.md` with completed subsection frontmatter and an evidence graph

> **The pack is the source of truth.** Every concept in `introduces` must be in the pack. If it is not, this indicates a pack gap (FAIL.NNN) or drift.

---

### Step 3.5. Pack-Sufficiency Gate (Blocking)

- **Input:** guide structure with `introduces` for every subsection
- **Action:** an automated check verifies pack coverage. For each concept in `introduces`, it checks that:
  1. The concept appears in `PACK-personal/ontology.md` §2 (the canonical registry).
  2. The concept has a pack source (`PD.FORM.NNN`, `PD.METHOD.NNN`, `PD.CAT.NNN`, or `PD.WP.NNN`).
  3. A qualifier distinguishes homonyms (the same word with different `U.*` parents).
- **Output:** PASS (proceed to Step 4) OR FAIL with a list of orphan concepts → **“Run a pack sprint, not a writing sprint”**

> **Principle:** if a concept is not in the pack, it does not belong in the guide. First formalize the concept through Knowledge Extractor (`DP.AISYS.013`). Then add it to `ontology.md` §2 and to a pack source. Only then add it to the subsection's `introduces` list. Do not write the text first and formalize the concept later. That order causes drift to accumulate and blocks the Tailor.

| Orphan concept scenario | Action |
|---|---|
| A new concept comes up during writing | **Stop.** Record it in the pipeline's concept candidate registry (`07-concept-candidates-v4.md`) → use Knowledge Extractor → wait for the concept to appear in `ontology.md` §2 → resume writing. |
| A concept appears in an old guide but not in the pack | The old guide is legacy material, not the source of truth. Extract the concept → formalize it → use it. |
| A concept appears in the Concept Graph or candidate registry | These are derived artifacts, not sources of truth. Wait for formalization. |

**Exception:** everyday analogies and cases are allowed without a pack source because they are not theoretical concepts. They **do not go into** `introduces` and **do not become** concept nodes in the graph.

**Analogy with the IT pipeline:** the pack-sufficiency check is like a type check before compilation. Without it, the code may build but fail at runtime for the first user. Likewise, the Tailor cannot build a route through an orphan concept.

**Implementation:** `v4-lint.py porter` and `v4-lint.py structure` return FAIL if they find an orphan concept (CHECKLIST-subsection §🔴 A.8). Without a PASS, `build-skeleton.py` does not create a PR skeleton.

---

### Step 4. Subsection Skeleton (Deterministic Build)

- **Input:** `subsection_id` + structure + pack
- **Action:** the author or the `build-skeleton.py` script builds a Markdown skeleton from the structure. It contains frontmatter, headings, and placeholders, but no body text
- **Output:** a subsection Markdown file with a skeleton ready to fill in

> **Goal:** eliminate the routine of starting from a blank screen. The skeleton provides the structure, and the author adds the content.

---

### Step 5. Content Writing (by the Author or with LLM Build)

- **Input:** subsection skeleton + context (structure, pack, role prefixes, and narrative arc) + **PACK-rhetoric** (when available), with illustration cards tagged by concept and stage
- **Action:** the author writes the text according to WRITING-PIPELINE Step 4, or an LLM (Claude API) generates a draft and the author revises it. Apply the “meme → method → worldview” ontology (see PD.FORM.087). For illustrations (cases and analogies), **check PACK-rhetoric first** for the concept and stage. Reuse a suitable illustration. If none fits, create one and submit it for formalization
- **Output:** a subsection Markdown file with complete content

> **PACK-rhetoric:** a shared collection of anonymized illustrations: paradigms, analogies, and antitheses tagged by domain, stage, and concept. The goal is to explain a concept with a consistent analogy across all four guides rather than inventing one on the spot for each guide.

> **Docker image analogy:** one artifact packages the content, structure, and metadata.

---

### Step 6. Automated Quality Control (🔴 Lint)

- **Input:** completed subsection
- **Action:** `v4-lint` runs five checks (structure, porter, cross-guide, pack-drift, graph). Exit code 0 means PASS
- **Output:** PASS (proceed) or FAIL (return diagnostics to the author)

> **CI analogy:** automated checks cover the structure, frontmatter, pack references, and Concept Graph. They apply formal rules only and do not assess the meaning of the content.

---

### Step 7. Content Quality Control (🟡 Subagent)

- **Input:** subsection with a 🔴 PASS
- **Action:** a Claude Opus subagent reads the text and checks concept boundaries (A.6), the narrative chain (meme → method → worldview), tone for the intended stage, practice and timing, the analogy, and consistency with the pack
- **Output:** PASS/FAIL report with quotations from the text

> **Pull request review analogy:** another reviewer examines the work and decides whether to merge it or send it back.

---

### Step 8. Delivery to Staging

- **Input:** subsection with both 🔴 and 🟡 PASS results
- **Action:** the CD pipeline (GitHub Actions) copies the file to `aisystant/docs:staging-v4/docs/ru/personal-new-staging/`, rebuilds the documentation site, and publishes it at a URL
- **Output:** a staging version of the subsection, available at a URL for pilot testing

> **Kubernetes staging cluster analogy:** the staging environment uses production-grade infrastructure but remains isolated from production users.

---

### Step 9. Pilot Test (🟢 Human)

- **Input:** staging version of the subsection
- **Action:** at least three pilot testers read the subsection and use the `pilot-feedback` issue template to report against six criteria: the meme no longer gets in the way, the method is applicable, the time requirement fits, the analogy helps, there are no barriers, and the reader's worldview shifts
- **Output:** the `pilot-approved` label (at least three pilot testers, each with 6/6) OR the `needs-rework` label (return to Step 5)

> **QA engineer analogy:** check whether the product works for real users, not just under lab conditions.

---

### Step 10. Production Deployment + Monitoring

- **Input:** subsection with the `pilot-approved` label
- **Action:** merge `staging-v4` into `main`. The CD pipeline deploys to `aisystant/docs/docs/ru/personal-new/` and sends a Telegram notification to active pilot testers. In parallel, Pack-watcher monitors pack changes and opens an issue when drift is greater than zero
- **Output:** subsection in the production guide + pilot feedback + a drift issue if a pack change causes drift → input for the next update cycle (→ Step 1 or Step 5)

> **Prometheus/Grafana analogy:** monitor the system continuously. A failure is a signal, not a catastrophe.

---

## 3. Tool Map

| Tool | Role in the pipeline | Step |
|------|----------------------|------|
| **structure-guide-N.md** | Structure artifact (S→SS) | 2–3 |
| **PD pack** | Source of the ontology and metrics | 1, 3, 6, 10 |
| **build-skeleton.py** | Deterministic skeleton build | 4 |
| **WRITING-PIPELINE Step 4** | Prompt for LLM Build | 5 |
| **Claude API** | Draft generation by an LLM | 5 (optional) |
| **v4-lint** | Automated quality control | 6 |
| **Claude Opus subagent** | Content quality control (🟡) | 7 |
| **GitHub Actions** | CI/CD automation | 6, 8, 10 |
| **Staging site** | Isolated test environment | 8–9 |
| **pilot-feedback issue template** | Pilot feedback channel | 9 |
| **Pack-watcher** | Detects drift between pack and curriculum | 10 |

---

## 4. Pipeline Roles

| Role | Steps | Source |
|------|-------|--------|
| **Author/Editor** | 1, 2, 3, 5, 7 (fixes) | — |
| **Pack owner** | 1 (for updates), 10 (drift detection) | PACK-personal |
| **Navigator (R27)** | 5 (tone for the stage), 7 (🟡 narrative arc) | role-prefixes.md |
| **Diagnostician (R28)** | 9 (indirectly, through the pilot tester's cp profile) | — |
| **Tailor** | 5 (LLM Build), 10 (rebuilds the personal guide when the universal guide changes) | — |
| **Review subagent** | 7 (Claude Opus, isolated context) | WRITING-PIPELINE Step 9 |
| **Pilot tester** | 9 (human test) | — |
| **Attestor** | 10 (bh metrics inform the rebuild) | — |
| **Platform (CI/CD)** | 4, 6, 8, 10 | — |

---

## 5. System Distinction

The guide pipeline is a **production system for instructional materials**. It is a level 3 sociotechnical system under PD.FORM.027 because people perform the pilot tester and author roles.

Each step assigns a role with a clear input and output. The pipeline has no unnecessary steps.
A failure at any step stops the pipeline from proceeding. This is the fail-fast principle:
- FAIL 🔴 → return to Step 5 with diagnostics
- FAIL 🟡 → return to Step 5 with the subagent's feedback
- FAIL 🟢 → return to Step 5 with the `needs-rework` label

## 6. Differences from PD.FORM.100 (IT Pipeline)

| Aspect | PD.FORM.100 (IT) | PD.FORM.103 (Guide) |
|--------|-----------------|--------------------|
| **Source** | User's business need | PD pack (ontology) |
| **Artifact** | Docker image (executable code) | Markdown subsection (text) |
| **QA** | E2E and smoke tests | Six pilot test criteria |
| **Quality control** | 🔴 only (lint and tests) | 🔴+🟡+🟢 (automated checks, agent review, pilot test) |
| **Monitoring** | Prometheus (operational metrics) | Pack drift + pilot feedback |
| **Deployment** | Kubernetes (rolling update) | Git push to `aisystant/docs:main` |
| **Versioning** | Semver `v1.2.0` | Guide semver `v4.X.Y` |

**Main difference:** in IT, automated checks can tell whether something works. For instructional materials, a significant part of the review requires judgment from a subagent (Step 7) or a person (Step 9). This is a property of the domain, not a flaw.

## 7. Use in the Personal Development Program

The pipeline supports three modes:

1. **Create a new guide** — run the full pipeline, 1→10
2. **Update a subsection** — start at Step 5 (content), then run 6→10
3. **Respond to drift** — start at Step 10 when a drift issue arrives → go to Step 1 to decide whether the guide needs an update → if it does, run 5→10

Context: the Personal Development program guides, the platform pipeline, and ownership of PACK-personal.

