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
summary: 'The Intellectual''s Role Characterisation Space (RCS) is a set of diagnostic
  slices for thinking mastery across the Worker → Strategist → Specialist qualification
  degrees of Work Development (RR). It parallels PD.FORM.089 (Learner RCS) but measures
  the maturity of thinking work. It adds six cp slices specific to the Intellectual
  and reuses cp.wld, cp.int, cp.knw, and cp.agt from FORM.089. The Diagnostician,
  Tailor, and Attestor use it to guide people through the RR program. IMPORTANT: Use
  "qualification degree," not "stage" (D.164).'
type: domain-entity
updated: 2026-08-25
valid_from: 2026-05-18
---

# Formalization: Intellectual RCS: Diagnostic Slices of Thinking Mastery

## 1. Purpose

**The Intellectual's Role Characterisation Space (RCS)** is a set of diagnostic slices that measure the maturity of thinking mastery across the qualification degrees of the Work Development (RR) program (PD.FORM.106): Worker → Strategist → Specialist.

**What this document describes:**
- Six new cp slices specific to the Intellectual (cp.cnc, cp.mod, cp.sys, cp.trn, cp.dom, cp.met)
- Four slices reused from FORM.089 (cp.wld, cp.int, cp.knw, cp.agt) that continue to develop during RR
- A 1–5 scale with observable criteria for each slice
- A two-part gate for the transition from Intellectual to Professional (graduation from the Intellectual phase of RR)

**What this document does NOT describe:**
- The characteristics of a Master graduate (PD.FORM.109, in development)
- Bh characteristics (behavioral metrics), which come from FORM.089
- The Diagnostician's algorithm, which the Community of Engineer-Managers pack (not published in English) describes

**How this differs from FORM.089:**
FORM.089 describes the Learner RCS through seven behavioral characteristics (`bh.*`) and 13 diagnostic slices (`cp.*`). FORM.108 extends the `cp.*` set to cover thinking mastery across the RR qualification degrees. The labels M1–M4 below refer to learning directions in FORM.094, not to RCS fields.

---

## 2. Intellectual RCS Structure

### 2.1. Slices by Group

| Group | Slice | What it measures | Where it fits in FORM.094 |
|---|---|---|---|
| **Conceptual work** | cp.cnc | Working with a concept versus memorizing a definition | M4 |
| **Modeling** | cp.mod | Building a model versus repeating a quotation | M4 |
| **Systems analysis** | cp.sys | Applying distinctions to new tasks | M4 |
| **Transfer from theory to practice** | cp.trn | Applying a principle in a new domain | M4 + W |
| **Domain formation** | cp.dom | Whether the person has chosen a domain in which to learn the state of the art (SoTA) | Bridge to M3 |
| **Method selection** | cp.met | How well the method fits the situation | M4 |
| **Worldview maturity** | cp.wld (from FORM.089) | Worldview development over time | W |
| **Systems Thinking** | cp.int (from FORM.089) | M4 lever | M4 |
| **Domain knowledge** | cp.knw (from FORM.089) | Emerging M3 lever | M3 |
| **Agency** | cp.agt (from FORM.089) | Taking initiative in projects | A |

**Distinction D.151:** `cp.*` denotes a kind of diagnostic slice in the current RCS. Each measurement records a value, a date, and a confidence rating. Do not confuse these slices with the old W/M1–M4/IT/A slot scheme or the learning rubrics with the same labels in FORM.094.

### 2.2. Summary of the 1–5 Scale

| Level | Meaning |
|---|---|
| 1 | Does not distinguish, apply, or notice |
| 2 | Makes the distinction in theory and applies it with a prompt |
| 3 | Applies it systematically in familiar situations |
| 4 | Applies it automatically in new situations and teaches it to others |
| 5 | Creates new techniques and explains when they apply |

---

## 3. Diagnostic Slice Cards

### 3.1. cp.cnc — Conceptual Work

**What it measures:** The ability to work with a concept (a node with links in a graph), not just a term (a word with a definition).

| Index | Baseline criterion |
|---|---|
| 1 | Repeats the definition on request. Does not distinguish a concept from a term. |
| 2 | Explains the concept using familiar examples but does not connect it to other concepts. |
| 3 | Connects the concept to others through at least three links and uses it in their own speech. |
| 4 | Applies the Anchor Question "Description of What?" (PD.METHOD.035) to disputed claims. Distinguishes ontology layers: object, description, and role. |
| 5 | Creates new concepts as needed and justifies them using FPF (Object/Description/Carrier). |

**Source:** PD.FORM.101, PD.METHOD.035, PD.FORM.102.

**Data type:** Automated data + self-report.
**Automated composite:** An NLP classifier analyzes the person's own work notes to distinguish definitions from links between concepts.
**Self-report composite:** The Diagnostician asks the person to model a new concept using unfamiliar material.

### 3.2. cp.mod — Modeling

**What it measures:** The ability to model a situation instead of repeating someone else's wording.

| Index | Baseline criterion |
|---|---|
| 1 | Quotes a source. When asked "How do you see it?", repeats someone else's wording. |
| 2 | Redraws someone else's diagram but does not revise it when the situation changes. |
| 3 | Draws a diagram that identifies the object, its parts, and their relationships. Others can reproduce the model. |
| 4 | Revises the model when the situation changes. Recognizes that different professionals can model the same situation differently. |
| 5 | Creates new models and explains them using FPF modeling techniques. |

**Source:** PD.FORM.102, D.158.

**Transfer test:** Apply a concept to an unfamiliar situation. No successful application: cp.mod = 2. Partial application: 3. Full application: 4. Creates a new model: 5.

### 3.3. cp.sys — Systems Analysis

**What it measures:** The use of systems distinctions in real tasks: role versus role performer, description versus embodiment, method versus tool, and system of interest versus creation systems.

| Index | Baseline criterion |
|---|---|
| 1 | Does not distinguish a system from a process or apply other distinctions. |
| 2 | Recognizes 2–3 basic distinctions (D.139, D.140, D.141) in familiar tasks. |
| 3 | Applies 5–7 distinctions in new contexts and builds systems models of tasks. |
| 4 | Applies distinctions automatically. Identifies the system of interest, supersystem, and creation systems in new projects. |
| 5 | Creates new distinctions as needed and justifies them using FPF (Strict Distinction A.7). |

**Source:** PD.FORM.080 §3.1, PD.FORM.099 #1.

**Data type:** Diagnostician review + analysis of work product contexts for language that makes the structure explicit.

### 3.4. cp.trn — Transfer from Theory to Practice

**What it measures:** The ability to apply a principle from one domain to a new domain.

| Index | Baseline criterion |
|---|---|
| 1 | Does not distinguish knowledge from application: "I read it, so I know it." |
| 2 | Applies the principle in the domain where they learned it. |
| 3 | Applies it in a related domain with a prompt. |
| 4 | Applies it independently in a substantially different domain and documents at least two cases of transfer. |
| 5 | Regularly transfers principles across disciplines and formulates generalizations that apply in several domains. |

**Source:** FPF-B (Transdisciplinary), PD.FORM.099 #4.

**Data type:** Diagnostician review (the Diagnostician asks the person to apply what they learned to an unfamiliar task) + analysis of the work product portfolio.

### 3.5. cp.dom — Domain Formation

**What it measures:** Whether the person has chosen a clear domain in which they want to master the state of the art.

| Index | Baseline criterion |
|---|---|
| 1 | Has no chosen domain and has scattered interests. |
| 2 | Names several domains but does not distinguish how deeply they engage with each one. |
| 3 | Names one domain and starts building their own set of concepts in a draft pack. |
| 4 | Includes at least 10 connected concepts in the draft pack and documents the domain in their personal strategy. |
| 5 | Masters the state of the art in the domain and publishes a peer-reviewed pack that describes it. |

**Source:** PD.FORM.091 §3, PD.FORM.096.

**What sets this slice apart:** cp.dom bridges the Intellectual and Professional roles. During the transition from Strategist to Specialist in RR, this slice rises from 1 to 3–4. At the Practitioner degree, cp.knw (domain knowledge) comes into focus.

### 3.6. cp.met — Method Selection

**What it measures:** The ability to choose a method that fits the situation, justify the choice, and document where the method applies.

| Index | Baseline criterion |
|---|---|
| 1 | Uses a favorite method without explaining the choice. |
| 2 | Treats guides as standards to comply with. |
| 3 | Chooses a method that fits the situation and explains why. |
| 4 | Explains the method's limits and distinguishes where the method works from where it does not. |
| 5 | Proposes improvements where the guides give poor results (Reformer level). |

**Relationship to MIM.M.004:** This slice is the RCS projection of the Community of Engineer-Managers framework's Methodological Discipline scale. A cp.met measurement measures discipline as that framework defines it.

### 3.7. Slices Reused from FORM.089

| Slice | What it measures | Progress through RR |
|---|---|---|
| **cp.wld** | Worldview maturity along the development trajectory (PD.FORM.087 §5) | Worker: 3; Strategist: 3–4; Specialist: 4; Practitioner: 4–5; Master: 5 |
| **cp.int** | M4 lever (systems thinking) | Rises from 2 at Worker to 4–5 at Specialist and beyond |
| **cp.knw** | M3 lever (domain knowledge) | Emerges at Specialist and matures at Master |
| **cp.agt** | Agency (taking initiative) | Must be ≥4 at entry to RR, on graduating from Personal Development (LR). Rises to 5 at Master. |

> **Relationship to FORM.089:** The Intellectual RCS extends FORM.089 rather than replacing it. At the Worker degree, the FORM.089 rules still apply when measuring cp.wld, cp.int, and cp.agt. Starting at the Strategist degree, FORM.108 adds cp.cnc, cp.mod, cp.sys, cp.trn, cp.dom, and cp.met.

---

## 4. Target Baselines by RR Qualification Degree

> Source: PD.FORM.106 + PD.FORM.107.

### 4.1. Summary of Target Scores

| Slice | Worker | Strategist | Specialist | Practitioner | Master |
|---|---|---|---|---|---|
| cp.wld (worldview) | 3 | 3–4 | 4 | 4–5 | 5 |
| cp.int (M4) | 2 | **3–4** | **4** | 4 | 4–5 |
| cp.cnc (concepts) | 2 | 3 | **4** | 4 | 4–5 |
| cp.mod (modeling) | 2 | **3** | **4** | 4 | 4–5 |
| cp.sys (systems analysis) | 2 | **3–4** | **4** | 4 | 4–5 |
| cp.trn (transfer) | 1–2 | 2–3 | **4** | 4 | 4–5 |
| cp.dom (domain) | 1 | 2 | **3–4** | 4–5 | 5 |
| cp.met (method selection) | 2 | **3** | **3–4** | 4 | 4–5 |
| cp.knw (domain knowledge) | 1 | 1–2 | 2–3 | **3–4** | 4–5 |
| cp.agt (agency) | 4 | 4 | 4 | 4–5 | 5 |

**Bold marks the lead slices for each qualification degree.** The Tailor focuses on these slices.

### 4.2. Two-Part Gate for Graduating from the Intellectual Phase of RR (Specialist → Practitioner)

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

# Condition 2: "The person demonstrates an engineering process on their own project"
real_application_gate = (
    pack_draft >= 10 connected concepts AND
    transfer_cases >= 2 (documented) AND
    team_role_split >= 1 project (with an explicit division of roles)
)

graduate_intellectual_ready = metric_gate_intellectual AND real_application_gate
```

### 4.3. Two-Part Gate for Graduating from RR (Practitioner → Master)

> See PD.FORM.107 §8. The following shows how this gate relates to the RCS:

```
metric_gate_master = (
    all cp.* >= 4 except cp.knw >= 4-5 AND
    cp.dom >= 4-5 AND
    cp.knw >= 4-5  # Professional maturity
)

# Condition 2: masterpiece + residency
mastery_gate = (
    masterpiece (MIM.WP.002) presented AND
    residency (MIM.FMT.003) completed AND
    team_culture_change documented AND
    intellectual_student >= 1 (the person's own learner passed their defense)
)

master_ready = metric_gate_master AND mastery_gate
```

---

## 5. Anti-Goodhart Safeguard: Relationship to Internal Markers (PD.FORM.099)

> Goal: Prevent people from giving the "right" answers to the questionnaire without a real change in how they think.

| RCS cp slice | Internal marker from PD.FORM.099 |
|---|---|
| cp.cnc | #1 Clarity (you see how the situation is structured) |
| cp.mod | #5 Ease of switching between levels of abstraction |
| cp.sys | #1 Clarity + #4 Sense that something does not fit |
| cp.trn | #4 Sense that something does not fit (a catalyst for transfer) |
| cp.dom | #7 Persistent curiosity |
| cp.met | #3 Calibrated confidence (in the method, not the result) |
| cp.wld | #6 Sense of how much you do not know (a counterbalance) |

**Rule:** The FORM.099 markers support the anti-Goodhart check. They do not form a separate gate. If `cp.cnc = 4` and the available evidence for marker #1 appears to be R (illusory), the Diagnostician lowers the confidence rating and asks a follow-up question or requests a new artifact. The absence of a marker does not by itself lower a `cp.*` score or block a qualification degree.

---

## 6. The Diagnostician's Algorithm for the Intellectual RCS

> Extends the algorithm in FORM.089 §6.

### 6.1. Three Phases of Diagnosis

1. **Initial assessment (3–4 questions):** Ask anchor questions about cp.sys, cp.mod, cp.met, and cp.dom. These slices give the clearest initial indication of the person's RR qualification degree. Use the CAT principle: start at the likely degree, not the lowest one.

2. **Bottleneck follow-up (1–2 questions):** Ask follow-up questions about the weakest slice if its index is below 3. Skip this step if all scores are ≥3.

3. **Marker audit (0 questions, automated):** Analyze notes and work product contexts for evidence of the FORM.099 markers. A discrepancy lowers confidence and calls for clarification. It does not automatically lower a `cp.*` score.

### 6.2. Preliminary Qualification Degree Assessment Using the RCS

```python
intellectual_profile_floor = min(cp.cnc, cp.mod, cp.sys, cp.trn, cp.met)
domain_profile_floor = min(cp.dom, cp.knw)
bottleneck_slice = argmin(cp.cnc, cp.mod, cp.sys, cp.trn, cp.met, cp.dom, cp.knw)
```

These values describe the profile and identify the bottleneck. They **do not assign a qualification degree**. Use the rubrics in PD.FORM.106–107 to identify the candidate degree (Worker, Strategist, Specialist, Practitioner, or Master). Confirm it through a defense under PD.FORM.105. The old `rp_stage` calculation used undefined values for `W` and `M4`, so it could not run and is no longer used.

### 6.3. Maximum of Five Questions

After five questions, make a preliminary assessment from the evidence already available. Do not walk the person through all 10 slices in the conversation. This tires them and lowers the quality of their answers.

---

## 7. Consumers of the Intellectual RCS

| Consumer | What it takes | How it uses it |
|---|---|---|
| **Diagnostician** (MIM.R.009) | cp profile + FORM.099 markers | Estimates the qualification degree and identifies the bottleneck |
| **Tailor** (MIM.SOP.001) | Bottleneck + target baseline | Selects material from the six RR guides |
| **Navigator** (MIM.R.007) | Current profile + development trajectory | Explains why the next step matters |
| **Attestor** (DP.ROLE.041 in IWE) | Activity in Activity Hub | Automatically credits bh metrics under the FORM.089 rules |
| **RR program** | Target baselines | Aligns guide content with the five qualification degrees without requiring a strict one-to-one mapping |

---

## 8. Related Formalizations

- [PD.FORM.089](PD.FORM.089-learner-rcs.md) — Learner RCS; FORM.108 extends it for the Intellectual
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model (context)
- [PD.FORM.094](PD.FORM.094-development-directions.md) — M1–M4 as learning directions; the `cp.*` profile spans several directions, not just M4
- [PD.FORM.099](PD.FORM.099-inner-markers-of-intellectual-development.md) — Internal Markers of Intellectual Development (anti-Goodhart safeguard)
- [PD.FORM.102](PD.FORM.102-thinking-as-modeling.md) — Thinking as Modeling (basis for cp.mod)
- [PD.FORM.105](PD.FORM.105-msh-qualifications.md) — Qualification scale
- [PD.FORM.106](PD.FORM.106-worker-stages.md) — Qualification degrees covered by RR
- [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) — RR normative matrix
- [PD.FORM.109](PD.FORM.109-professional-graduate.md) — Catalog of Master-Graduate Characteristics (in development)

### External References
- MIM.M.004 — Three-axis framework that corresponds to cp.met

---

## 9. Open Calibration Questions

1. **Weights for automated data versus self-report.** Automated data is limited for cp.cnc, cp.mod, and cp.trn, so the Diagnostician needs to review them. Test whether five questions in 30 minutes are enough for an adequate assessment.
2. **cp.dom threshold.** The target baseline at Strategist is 2, but cp.knw does not activate at Specialist unless cp.dom ≥3. Is this the right sequence?
3. **Relationship between `cp.*` and the FORM.099 markers.** The table in §5 states a hypothesis. In a pilot with at least five people, do cp scores correlate with the presence of markers at level F?
4. **Alignment between cp.met and MIM.M.004.** If cp.met = 3 (the SoTA level in the RCS) is equivalent to "SoTA" in MIM.M.004, use one scale, not two. Decide after the pilot.

---

*Created: 18 May 2026 | Intellectual RCS: Diagnostic Slices of Thinking Mastery*

