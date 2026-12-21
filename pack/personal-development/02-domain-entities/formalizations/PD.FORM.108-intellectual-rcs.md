---
created: 2026-05-18
domain: personal-development
epistemic_stage: forming
id: PD.FORM.108
name_en: 'Intellectual RCS: Diagnostic Slices of Thinking Mastery'
related:
  refines:
  - PD.FORM.089
  related_distinctions:
  - D.118
  - D.138
  - D.151
  - D.152
  - D.162
  - D.164
  see_also:
  - PD.FORM.093
  - MIM.M.004
  specializes:
  - U.Capability
  uses:
  - PD.FORM.087
  - PD.FORM.094
  - PD.FORM.099
  - PD.FORM.102
  - PD.FORM.105
  - PD.FORM.106
  - PD.FORM.107
schema_version: 1
source: PD.FORM.089, PD.FORM.099, PD.FORM.106-107, MIM.M.004
status: draft
subtype: formalization
summary: 'Role Characterisation Space (RCS) for the Intellectual role. It defines
  diagnostic slices of thinking mastery across the Professional Development Program
  qualification levels Worker → Strategist → Specialist. Like PD.FORM.089 (Learner
  RCS), it provides a diagnostic profile, but it measures the maturity of thinking
  in practice. It adds six cp slices specific to the Intellectual and reuses cp.wld,
  cp.int, cp.knw, and cp.agt from FORM.089. The Diagnostician, Tailor, and Assessor
  use it to support participants through the program. IMPORTANT: Use “qualification
  level,” not “stage” (D.164).'
type: domain-entity
updated: 2026-08-25
valid_from: 2026-05-18
---

# Formalization: Intellectual RCS: Diagnostic Slices of Thinking Mastery

## 1. Purpose

The **Role Characterisation Space (RCS) for the Intellectual** defines diagnostic slices that measure the maturity of thinking mastery across the Professional Development Program qualification levels (PD.FORM.106): Worker → Strategist → Specialist.

**What this document covers:**
- Six new cp slices specific to the Intellectual (cp.cnc, cp.mod, cp.sys, cp.trn, cp.dom, cp.met)
- Four slices reused from FORM.089 (cp.wld, cp.int, cp.knw, cp.agt) that continue to develop during the Professional Development Program
- A 1–5 scale for each slice, with observable indicators
- Two gates for the Intellectual → Professional transition (graduation from the Intellectual phase of the Professional Development Program)

**What this document does NOT cover:**
- The Catalog of Master-Graduate Characteristics (PD.FORM.109, in development)
- Bh characteristics (behavioral metrics), which it reuses from FORM.089
- The Diagnostician's algorithm, which the Community of Engineer-Managers pack (not published in English) describes

**Distinction from FORM.089:**
FORM.089 describes Learner RCS through seven behavioral characteristics (`bh.*`) and 13 diagnostic slices (`cp.*`). FORM.108 extends the `cp.*` set to cover thinking mastery across the Professional Development Program qualification levels. The M1–M4 labels below denote the learning directions in FORM.094, not RCS fields.

---

## 2. Structure of Intellectual RCS

### 2.1. Slices by group

| Group | Slice | What it measures | Place in FORM.094 |
|---|---|---|---|
| **Conceptual Work** | cp.cnc | Working with concepts rather than memorizing definitions | M4 |
| **Modelling as Thinking Technique** | cp.mod | Building models rather than repeating quotations | M4 |
| **Systems Analysis** | cp.sys | Applying Distinctions to new tasks | M4 |
| **Transfer of Learning** | cp.trn | Applying a principle in a new Domain | M4 + W |
| **Domain Formation** | cp.dom | Whether the person has an area of SoTA study | Bridge to M3 |
| **Method Selection** | cp.met | How well the Method fits the situation | M4 |
| **Worldview maturity** | cp.wld (from FORM.089) | Progress along the worldview arc | W |
| **Systems Thinking** | cp.int (from FORM.089) | M4 lever | M4 |
| **Domain knowledge** | cp.knw (from FORM.089) | M3 lever (emerging) | M3 |
| **Agency** | cp.agt (from FORM.089) | Taking initiative in projects | A |

**Distinction D.151:** `cp.*` denotes a type of diagnostic slice in the current RCS. Each measurement stores a value, a date, and a confidence level. Do not confuse it with the old W/M1–M4/IT/A slot scheme or with the learning rubrics of the same names in FORM.094.

### 2.2. Common scale (1–5)

| Level | Meaning |
|---|---|
| 1 | Does not distinguish, apply, or observe |
| 2 | Makes the Distinction in theory and applies it with a prompt |
| 3 | Applies it systematically in familiar situations |
| 4 | Applies it automatically in new situations and passes it on to others |
| 5 | Creates new techniques and justifies their limits of applicability |

---

## 3. Slice cards

### 3.1. cp.cnc — Conceptual Work

**What it measures:** The ability to work with a concept (a node with links in a graph), rather than just a term (a word with a definition).

| Idx | Baseline indicator |
|---|---|
| 1 | Recites the definition on request. Does not distinguish the concept from the term. |
| 2 | Explains the concept using familiar examples but does not build links. |
| 3 | Links the concept to other concepts (≥3 links) and uses it in their own speech. |
| 4 | Applies the Anchor Question "Description of What?" (PD.METHOD.035) to disputed claims. Distinguishes layers of the Ontology: object / description / Role. |
| 5 | Creates new concepts as needed and justifies them using FPF (Object/Description/Carrier). |

**Source:** PD.FORM.101, PD.METHOD.035, PD.FORM.102.

**Data type:** Automated assessment + self-report.
**Automated composite:** Analysis of the person's own work notes. An NLP classifier distinguishes definitions from links.
**Self-report composite:** The Diagnostician asks the person to model a new concept using unfamiliar material.

### 3.2. cp.mod — Modelling as Thinking Technique

**What it measures:** The ability to build a model of a situation instead of repeating someone else's wording.

| Idx | Baseline indicator |
|---|---|
| 1 | Quotes the source. When asked “How do you see it?”, repeats someone else's wording. |
| 2 | Can redraw someone else's diagram but does not revise it when the situation changes. |
| 3 | Draws a reproducible model that shows what the object is, its parts, and their relationships. |
| 4 | Revises the model when the situation changes. Recognizes that models depend on who builds them: different Professionals model the same situation differently. |
| 5 | Creates new models and explains them using FPF modelling techniques. |

**Source:** PD.FORM.102, D.158.

**Transfer test:** Ask the person to apply a concept to an unfamiliar situation. Score cp.mod = 2 if they cannot apply it, 3 if they apply it partially, 4 if they apply it fully, and 5 if they create a new model.

### 3.3. cp.sys — Systems Analysis

**What it measures:** The application of systems Distinctions to real tasks: Role / Role Performer, description / implementation, Method / tool, and System of Interest / creation systems.

| Idx | Baseline indicator |
|---|---|
| 1 | Does not distinguish a System from a process. Does not apply Distinctions. |
| 2 | Recognizes 2–3 basic Distinctions (D.139, D.140, D.141) in familiar tasks. |
| 3 | Applies 5–7 Distinctions in new contexts and builds systems models of tasks. |
| 4 | Applies Distinctions automatically. Identifies the System of Interest, Supersystem, and creation systems in new projects. |
| 5 | Creates new Distinctions as needed and justifies them using FPF (Strict Distinction A.7). |

**Source:** PD.FORM.080 §3.1, PD.FORM.099 #1.

**Data type:** Review by the Diagnostician and analysis of Work Product contexts for language that describes structure.

### 3.4. cp.trn — Transfer of Learning

**What it measures:** The ability to apply a principle from one Domain to a new Domain.

| Idx | Baseline indicator |
|---|---|
| 1 | Does not distinguish Knowledge from application: “I read it, so I know it.” |
| 2 | Applies a principle in the Domain where they learned it. |
| 3 | Applies it in a related Domain with a prompt. |
| 4 | Applies it independently in a substantially different Domain and documents ≥2 cases of transfer. |
| 5 | Regularly transfers principles across disciplines and formulates generalizations that apply in several Domains. |

**Source:** FPF-B (Transdisciplinary), PD.FORM.099 #4.

**Data type:** The Diagnostician asks the person to apply what they have learned to an unfamiliar task and reviews their Work Product portfolio.

### 3.5. cp.dom — Domain Formation

**What it measures:** Whether the person has a well-defined Domain in which they want to master SoTA.

| Idx | Baseline indicator |
|---|---|
| 1 | Has no defined Domain. Interests are scattered. |
| 2 | Names several Domains but does not distinguish how deeply they engage with each. |
| 3 | Names one Domain and starts building their own conceptual framework in a draft Pack. |
| 4 | Has a draft Pack with ≥10 linked concepts and documents the Domain in their personal strategy. |
| 5 | Masters SoTA in the Domain, gets the Pack peer-reviewed, and publishes the Domain description. |

**Source:** PD.FORM.091 §3, PD.FORM.096.

**Note:** cp.dom bridges the Intellectual and Professional roles. Across the Strategist → Specialist transition in the Professional Development Program, this slice rises from 1 to 3–4. At the Practitioner qualification level, cp.knw (Domain knowledge) becomes active.

### 3.6. cp.met — Method Selection

**What it measures:** The ability to choose a Method that fits the situation, justify the choice, and document its limits of applicability.

| Idx | Baseline indicator |
|---|---|
| 1 | Uses a favorite Method without explaining the choice. |
| 2 | Treats guides as standards to comply with. |
| 3 | Chooses an appropriate Method for the situation and explains why. |
| 4 | Explains the Method's limits and distinguishes where it works from where it does not. |
| 5 | Proposes Improvements where the guides do not work well (Reformer level). |

**Link to MIM.M.004:** This slice is the RCS Projection of the “Methodological Discipline” scale in the Community of Engineer-Managers framework. Measuring cp.met measures Discipline as defined by that framework.

### 3.7. Slices reused from FORM.089

| Slice | What it measures | Progress in the Professional Development Program |
|---|---|---|
| **cp.wld** | Worldview maturity along the arc (PD.FORM.087 §5) | Worker: 3; Strategist: 3–4; Specialist: 4; Practitioner: 4–5; Master: 5 |
| **cp.int** | M4 lever (Systems Thinking) | Rises from 2 (Worker) to 4–5 (Specialist and above) |
| **cp.knw** | M3 lever (Domain knowledge) | Emerges at the Specialist level and reaches maturity at the Master level |
| **cp.agt** | Agency (taking initiative) | Must be ≥4 at entry to the Professional Development Program (graduation from the Personal Development Program). Rises to 5 at the Master level. |

> **Link to FORM.089:** Intellectual RCS extends Learner RCS rather than replacing it. At the Worker level, cp.wld/cp.int/cp.agt still follow the measurement rules in FORM.089. The FORM.108 slices (cp.cnc, cp.mod, cp.sys, cp.trn, cp.dom, cp.met) apply from the Strategist level onward.

---

## 4. Target baselines by Professional Development Program qualification level

> Source: PD.FORM.106 + PD.FORM.107.

### 4.1. Target scores at a glance

| Slice | Worker | Strategist | Specialist | Practitioner | Master |
|---|---|---|---|---|---|
| cp.wld (worldview) | 3 | 3–4 | 4 | 4–5 | 5 |
| cp.int (M4) | 2 | **3–4** | **4** | 4 | 4–5 |
| cp.cnc (concepts) | 2 | 3 | **4** | 4 | 4–5 |
| cp.mod (modelling) | 2 | **3** | **4** | 4 | 4–5 |
| cp.sys (Systems Analysis) | 2 | **3–4** | **4** | 4 | 4–5 |
| cp.trn (transfer) | 1–2 | 2–3 | **4** | 4 | 4–5 |
| cp.dom (Domain) | 1 | 2 | **3–4** | 4–5 | 5 |
| cp.met (Method Selection) | 2 | **3** | **3–4** | 4 | 4–5 |
| cp.knw (Domain knowledge) | 1 | 1–2 | 2–3 | **3–4** | 4–5 |
| cp.agt (Agency) | 4 | 4 | 4 | 4–5 | 5 |

**Bold marks the priority slices for each qualification level.** The Tailor focuses on these slices.

### 4.2. Two gates for graduating from the Intellectual phase of the Professional Development Program (Specialist → Practitioner)

```
metric_gate_intellectual = (
    cp.wld >= 4 AND
    cp.int >= 4 AND
    cp.cnc >= 4 AND
    cp.mod >= 4 AND
    cp.sys >= 4 AND
    cp.trn >= 4 AND
    cp.dom >= 3 AND
    cp.met >= 3 AND
    cp.agt >= 4
)

# Condition 2: The person demonstrates an engineering process in their own project
real_application_gate = (
    pack_draft >= 10 linked concepts AND
    transfer_cases >= 2 (documented) AND
    team_role_split >= 1 project (with explicit role separation)
)

graduate_intellectual_ready = metric_gate_intellectual AND real_application_gate
```

### 4.3. Two gates for graduating from the Professional Development Program (Practitioner → Master)

> See PD.FORM.107 §8. The gates use the RCS as follows:

```
metric_gate_master = (
    all cp.* >= 4 except cp.knw >= 4-5 AND
    cp.dom >= 4-5 AND
    cp.knw >= 4-5  # Professional maturity
)

# Condition 2: Masterpiece + Residency
mastery_gate = (
    masterpiece (MIM.WP.002) presented AND
    residency (MIM.FMT.003) completed AND
    team_culture_change documented AND
    intellectual_student >= 1 (one of the person's own learners passes their defense)
)

master_ready = metric_gate_master AND mastery_gate
```

---

## 5. Anti-Goodhart safeguard: link to Internal Markers of Intellectual Development (PD.FORM.099)

> Objective: Prevent people from gaming the questionnaire by giving the “right” answers without changing how they think.

| RCS cp slice | Internal marker from PD.FORM.099 |
|---|---|
| cp.cnc | #1 Clarity (seeing how the situation is structured) |
| cp.mod | #5 Ease of switching between levels of abstraction |
| cp.sys | #1 Clarity + #4 Sense that something does not fit |
| cp.trn | #4 Sense that something does not fit (a catalyst for transfer) |
| cp.dom | #7 Curiosity as a baseline |
| cp.met | #3 Calibrated confidence (in the way of working, not the result) |
| cp.wld | #6 Sense of how much one does not know (counterbalance) |

**Rule:** The FORM.099 markers support the anti-Goodhart check. They do not form a separate gate. If `cp.cnc = 4` and the available evidence for marker #1 looks like R (illusory), the Diagnostician lowers confidence and asks a follow-up question or requests a new Artifact. A missing marker does not, by itself, lower `cp.*` or block a qualification level.

---

## 6. Diagnostician's algorithm for Intellectual RCS

> This extends the algorithm in FORM.089 §6.

### 6.1. Three diagnostic phases

1. **Initial assessment (3–4 questions):** Ask anchor questions about cp.sys, cp.mod, cp.met, and cp.dom. These provide the most information for a preliminary assessment of the person's qualification level in the Professional Development Program. Follow the CAT principle: start at the estimated level, not the lowest level.

2. **Bottleneck follow-up (1–2 questions):** Probe a weak slice (idx < 3). Skip this phase if all scores are ≥3.

3. **Marker Audit (0 questions, automatic):** Analyze notes and Work Product contexts for evidence that supports the FORM.099 markers. A mismatch lowers confidence and calls for clarification. It does not automatically lower `cp.*`.

### 6.2. Preliminary qualification-level assessment using RCS

```python
intellectual_profile_floor = min(cp.cnc, cp.mod, cp.sys, cp.trn, cp.met)
domain_profile_floor = min(cp.dom, cp.knw)
bottleneck_slice = argmin(cp.cnc, cp.mod, cp.sys, cp.trn, cp.met, cp.dom, cp.knw)
```

These values identify the profile and bottleneck, but **do not assign a qualification level**. Use the PD.FORM.106–107 rubrics to identify a candidate level (Worker / Strategist / Specialist / Practitioner / Master) and confirm it through a defense under PD.FORM.105. The old `rp_stage` calculation used undefined `W` and `M4` values and could not run, so it no longer applies.

### 6.3. Maximum of five questions

After five questions, make a preliminary assessment from the evidence you have. Do not go through all ten slices in conversation. This tires the person and reduces the quality of their answers.

---

## 7. Consumers of Intellectual RCS

| Consumer | Input | How they use it |
|---|---|---|
| **Diagnostician** (MIM.R.009) | Cp profile + FORM.099 markers | Gives a preliminary qualification-level assessment and identifies the bottleneck |
| **Tailor** (MIM.SOP.001) | Bottleneck + target baseline | Selects material from the six Professional Development Program guides |
| **Navigator** (MIM.R.007) | Current profile + arc | Explains why the next steps matter |
| **Assessor** (DP.ROLE.041 in IWE) | Activity in Activity Hub | Automatically updates bh metrics under the FORM.089 rules |
| **Professional Development Program** | Target baselines | Aligns guide content with the five qualification levels without imposing a strict one-to-one mapping |

---

## 8. Links to other formalizations

- [PD.FORM.089](PD.FORM.089-learner-rcs.md) — Learner RCS; FORM.108 extends it for the Intellectual
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model (context)
- [PD.FORM.094](PD.FORM.094-development-directions.md) — M1–M4 as learning directions; the `cp.*` profile spans several directions and is not limited to M4
- [PD.FORM.099](PD.FORM.099-inner-markers-of-intellectual-development.md) — Internal Markers of Intellectual Development (anti-Goodhart)
- [PD.FORM.102](PD.FORM.102-thinking-as-modeling.md) — Modelling as Thinking Technique (basis for cp.mod)
- [PD.FORM.105](PD.FORM.105-msh-qualifications.md) — ShSM Qualification Scale: Eight Levels of Creator Mastery
- [PD.FORM.106](PD.FORM.106-worker-stages.md) — Worker Development Program Qualification Levels
- [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) — Worker Development Qualification-Level × Direction Normative Matrix
- [PD.FORM.109](PD.FORM.109-professional-graduate.md) — Catalog of Master-Graduate Characteristics (in development)

### External references
- MIM.M.004 — Qualification Framework: Three Scales (mapping to cp.met)

---

## 9. Open questions (calibration)

1. **Weights for automated data and self-report.** Automated data for cp.cnc, cp.mod, and cp.trn is limited, so the Diagnostician needs to review these slices. Are five questions in 30 minutes enough for a reliable assessment?
2. **cp.dom threshold.** The target baseline at the Strategist level is 2. At the Specialist level, cp.knw does not become active unless cp.dom ≥3. Is this the right sequence?
3. **Link between cp.* and the FORM.099 markers.** The table in §5 is a hypothesis. In a pilot with at least five participants, check whether cp scores correlate with the presence of markers at level F.
4. **Alignment of cp.met with MIM.M.004.** If cp.met = 3 (SoTA in RCS) is equivalent to “SoTA” in MIM.M.004, use one scale, not two. Decide after the pilot.

---

*Created: 18 May 2026 | Intellectual RCS: Diagnostic Slices of Thinking Mastery*

