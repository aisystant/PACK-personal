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
summary: 'Pipeline for developing and updating the universal guide: 10 input–action–output
  stages from concept to production, modeled on PD.FORM.100'
type: domain-entity
---

# Formalization: Guide Development and Update Pipeline

> This document describes the lifecycle of the universal guide for the Personal Development (LR) program, from concept to publication and updates. It follows the same structure as PD.FORM.100 (the IT program pipeline): each stage has an input, an action, and an output. The output of one stage becomes the input to the next. Each role has clear authority.

## 1. How to read the pipeline

Each stage follows this format: **Input → Action (method/tool) → Output**.
The output of one stage becomes the input to the next.
This structure applies to any production system, not just IT.

**Comparison with the IT pipeline (PD.FORM.100):**

| IT pipeline | Guide pipeline |
|-------------|----------------|
| PRD (what and why) | Guide concept (subject, growth axis, stages) |
| Architecture | S→SS structure + Pack mapping |
| Code in a branch | Subsection Markdown |
| Pull Request | Sub-agent review (🟡) |
| Docker image | Compiled subsection in staging |
| Container Registry | Git repository with version tags |
| Kubernetes | Documentation site (`aisystant/docs:main`) |
| QA engineer | Pilot reader (🟢) with a 6/6 checklist score |
| Production | Production site for pilot readers |
| Monitoring | Pilot reader feedback + Pack drift detector |

## 2. Pipeline (10 stages)

### Stage 1. Guide concept

- **Input:** a request for a new guide or a signal that an update is needed (a Pack change, a new stage, or a shift in worldview)
- **Action:** the author defines the subject of the guide (pilot, machine, or thinking tool), the growth axis (W / M / I), the stages it serves, and what it **does not** cover
- **Output:** a 1–2 page concept document, "What This Guide Is and Why It Is Needed," in the `## Distinguishing N Guides` section

> **Difference from IT:** in IT, the starting point is a business need. Here, the starting point is the Pack (the LR program ontology). The Pack owner plays a role similar to that of a product manager.

---

### Stage 2. Guide structure (S → SS)

- **Input:** guide concept
- **Action:** the author divides the guide into sections (S1...SN) and subsections (SS1...SSM) based on the progression across stages. For each subsection, the author records `mastery_node` (the node), `stage_relevant` (the stages it serves), and `prerequisites`
- **Output:** `structure-guide-N.md` in `DS-principles-curriculum/specs/v4-reference/` (structure without prose)

> **Decision between concept and structure:** what should define the sections: phases of the progression, mastery nodes, roles, or methods? This is a decision about how to teach the material, not a technical decision.

---

### Stage 3. Pack mapping

- **Input:** guide structure + PD Pack (FORM/METHOD/CAT/FAIL)
- **Action:** for each subsection, the author specifies `introduces` (new concepts), `uses` (concepts the subsection uses), the `cp_checks` / `bh_checks` arrays (which independent slices and characteristics to check; empty arrays are allowed), and a reference `(PD.FORM.NNN)` for each concept
- **Output:** `structure-guide-N.md` with completed subsection frontmatter and an evidence graph

> **The Pack is the source of truth.** Every concept in `introduces` must be in the Pack. If it is not, there is a gap in the Pack (FAIL.NNN) or the guide has drifted from the Pack.

---

### Stage 3.5. Pack-sufficiency gate (blocking)

- **Input:** guide structure with `introduces` for every subsection
- **Action:** an automated check verifies that the Pack covers every concept in `introduces`:
  1. The concept appears in `PACK-personal/ontology.md` §2 (the canonical registry).
  2. The concept has a Pack source (`PD.FORM.NNN`, `PD.METHOD.NNN`, `PD.CAT.NNN`, or `PD.WP.NNN`).
  3. A qualifier distinguishes homonyms (the same word with different `U.*` parents).
- **Output:** PASS (proceed to Stage 4) OR FAIL with a list of orphan concepts → **"Run a Pack sprint instead of writing"**

> **Principle:** if a concept is not in the Pack, it does not go in the guide. First formalize the concept through the Knowledge Extractor (`DP.AISYS.013`). Then add it to `ontology.md` §2 and to a Pack source before adding it to the subsection's `introduces`. Do not write the text first and formalize the concept later. That lets drift accumulate and blocks the Tailor.

| Orphan concept scenario | Action |
|---|---|
| A new concept comes up during writing | **Stop.** Record it in the pipeline's candidate registry (`07-concept-candidates-v4.md`) → use the Knowledge Extractor → wait for the concept to appear in `ontology.md` §2 → resume writing. |
| The concept appears in an older guide but not in the Pack | The older guide is legacy material, not the source of truth. Extract the concept → formalize it → use it. |
| The concept appears in the Concept Graph or candidate registry | These are derived artifacts, not sources of truth. Wait for formalization. |

**Exception:** everyday analogies and cases (not theoretical concepts) do not need a Pack source, but **do not go** in `introduces` and **do not become** concept nodes in the graph.

**IT pipeline analogy:** the Pack-sufficiency gate is like a type check before compilation. Without it, the code may build, but it fails at runtime for the first user: the Tailor cannot build a route through an orphan concept.

**Implementation:** `v4-lint.py porter` + `v4-lint.py structure` return FAIL if they find an orphan concept (CHECKLIST-subsection §🔴 A.8). Without a PASS result, `build-skeleton.py` does not create the PR skeleton.

---

### Stage 4. Subsection skeleton (deterministic assembly)

- **Input:** `subsection_id` + structure + Pack
- **Action:** the author or the `build-skeleton.py` script assembles a Markdown skeleton from the structure: frontmatter, headings, and placeholders, without prose
- **Output:** a subsection Markdown file with a skeleton ready for content

> **Goal:** eliminate the routine of starting from a blank screen. The skeleton provides the structure, and the author adds the content.

---

### Stage 5. Writing the content (author or LLM Build)

- **Input:** subsection skeleton + context (structure + Pack + role prefixes + narrative arc) + **PACK-rhetoric**, when available: illustration cards tagged by concept and stage
- **Action:** the author writes the text using WRITING-PIPELINE Stage 4, or an LLM (Claude API) generates a draft and the author edits it. Follow the "meme → method → worldview" ontology (see PD.FORM.087). For illustrations (cases and analogies), **check PACK-rhetoric first** for the concept and stage, and reuse a suitable illustration. If none fits, create one and submit it for formalization
- **Output:** a subsection Markdown file with the content in place

> **PACK-rhetoric:** a shared collection of anonymized illustrations, including paradigms, analogies, and antitheses, tagged by domain, stage, and concept. The goal is to explain the same concept with a consistent analogy across all four guides instead of making up a different one each time.

> **Docker image analogy:** one artifact packages the content, structure, and metadata.

---

### Stage 6. Automated quality control (🔴 lint)

- **Input:** completed subsection
- **Action:** `v4-lint` runs five checks (structure, porter, cross-guide, pack-drift, graph). Exit code 0 means PASS
- **Output:** PASS (proceed) or FAIL (send diagnostics to the author)

> **CI analogy:** automated checks cover the structure, frontmatter, Pack references, and concept graph. They apply formal rules and do not interpret the content.

---

### Stage 7. Content quality control (🟡 sub-agent)

- **Input:** subsection with a 🔴 PASS result
- **Action:** a Claude Opus sub-agent reads the text and checks semantic criteria: concept boundaries (A.6), the narrative sequence (meme → method → worldview), tone and progression at the intended stage, practice and time, the analogy, and consistency with the Pack
- **Output:** a PASS/FAIL report with quotes from the text

> **Pull Request review analogy:** a separate reviewer checks the work and decides whether to approve it for merge or send it back.

---

### Stage 8. Delivery to staging

- **Input:** subsection with 🔴+🟡 PASS results
- **Action:** the CD pipeline (GitHub Actions) copies the file to `aisystant/docs:staging-v4/docs/ru/personal-new-staging/`, rebuilds the documentation site, and publishes it at a URL
- **Output:** a staging version of the subsection that pilot readers can access at the URL

> **Kubernetes staging cluster analogy:** the environment uses production-grade infrastructure but stays isolated from production users.

---

### Stage 9. Pilot test (🟢 human reader)

- **Input:** staging version of the subsection
- **Action:** at least three pilot readers read the subsection and use the `pilot-feedback` issue template to assess six criteria: the meme no longer gets in the way, the method is usable, the time required is appropriate, the analogy helps, there are no barriers, and the reader's worldview shifts
- **Output:** the `pilot-approved` label (at least three pilot readers, each scoring 6/6) OR the `needs-rework` label (return to Stage 5)

> **QA engineer analogy:** test whether the product works for a real user outside the lab.

---

### Stage 10. Production deployment + monitoring

- **Input:** subsection with the `pilot-approved` label
- **Action:** merge `staging-v4` → `main`. The CD pipeline deploys to `aisystant/docs/docs/ru/personal-new/`, and active pilot readers receive a Telegram notification. In parallel, Pack-watcher monitors Pack changes and creates an issue when drift > 0
- **Output:** subsection in the production guide + pilot reader feedback + a drift issue when the Pack changes → input to the next update cycle (→ Stage 1 or Stage 5)

> **Prometheus/Grafana analogy:** continuously monitor the state of the system. A failure is a signal, not a catastrophe.

---

## 3. Tool map

| Tool | Role in the pipeline | Stage |
|------|----------------------|-------|
| **structure-guide-N.md** | Structure artifact (S→SS) | 2–3 |
| **PD Pack** | Source of the ontology and metrics | 1, 3, 6, 10 |
| **build-skeleton.py** | Deterministic skeleton assembly | 4 |
| **WRITING-PIPELINE Stage 4** | Prompt for LLM Build | 5 |
| **Claude API** | LLM draft generation | 5 (optional) |
| **v4-lint** | Automated quality control | 6 |
| **Claude Opus sub-agent** | Content quality control (🟡) | 7 |
| **GitHub Actions** | CI/CD automation | 6, 8, 10 |
| **Staging site** | Isolated test environment | 8–9 |
| **pilot-feedback issue template** | Pilot reader feedback channel | 9 |
| **Pack-watcher** | Detects drift between the Pack and the curriculum | 10 |

---

## 4. Pipeline roles

| Role | Stages | Source |
|------|--------|--------|
| **Author/Editor** | 1, 2, 3, 5, 7 (fixes) | — |
| **Pack owner** | 1 (updates), 10 (drift detection) | PACK-personal |
| **Navigator (R27)** | 5 (tone by stage), 7 (🟡 narrative arc) | role-prefixes.md |
| **Diagnostician (R28)** | 9 (indirectly, through the pilot reader's cp profile) | — |
| **Tailor** | 5 (LLM Build), 10 (rebuilds the personal guide when the universal guide changes) | — |
| **Review sub-agent** | 7 (Claude Opus, context isolation) | WRITING-PIPELINE Stage 9 |
| **Pilot reader** | 9 (human test) | — |
| **Attestor** | 10 (bh metrics inform the rebuild) | — |
| **Platform (CI/CD)** | 4, 6, 8, 10 | — |

---

## 5. System distinction

The guide pipeline is **a production system for instructional materials**. It operates at scale 3 in PD.FORM.027 (sociotechnical systems) because people perform the author and pilot reader roles.

Each stage has a role with a clear input and output. There are no extra steps.
A failure at any stage blocks progression. This is the fail-fast principle:
- FAIL 🔴 → return to Stage 5 with diagnostics
- FAIL 🟡 → return to Stage 5 with the sub-agent's feedback
- FAIL 🟢 → return to Stage 5 with the `needs-rework` label

## 6. Differences from PD.FORM.100 (IT pipeline)

| Aspect | PD.FORM.100 (IT) | PD.FORM.103 (Guide) |
|--------|-----------------|---------------------|
| **Source** | User's business need | PD Pack (ontology) |
| **Artifact** | Docker image (executable code) | Markdown subsection (text) |
| **QA** | End-to-end and smoke tests | Six pilot test criteria |
| **Quality control** | 🔴 only (lint and tests) | 🔴+🟡+🟢 (automation, agent, and pilot reader) |
| **Monitoring** | Prometheus (operational metrics) | Pack drift + pilot reader feedback |
| **Deployment** | Kubernetes (rolling update) | Git push to `aisystant/docs:main` |
| **Versioning** | Semver `v1.2.0` | Guide semver `v4.X.Y` |

**Main difference:** in IT, automated checks can tell whether the product works. For instructional materials, much of the review calls for judgment: a sub-agent reviews the content at Stage 7, and pilot readers test it at Stage 9. This is a feature of the domain, not a shortcoming.

## 7. Use in the LR program

The pipeline supports three modes:

1. **Create a new guide** — run the full pipeline from Stage 1 to Stage 10
2. **Update a subsection** — start at Stage 5 (content), then proceed through Stages 6–10
3. **Respond to drift** — start at Stage 10 when a drift issue appears → go to Stage 1 to decide whether to update the guide → if so, proceed through Stages 5–10

Context: LR program guides, the platform pipeline, and Pack ownership (PACK-personal).

