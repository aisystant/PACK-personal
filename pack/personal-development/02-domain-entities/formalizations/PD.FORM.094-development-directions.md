---
created: 2026-05-04
epistemic_stage: formed
id: PD.FORM.094
related:
  informs:
  - PD.FORM.091
  see_also:
  - PD.FORM.003
  - PD.FORM.038
  - PD.FORM.034
  uses:
  - PD.FORM.001
  - PD.FORM.080
  - PD.FORM.087
  - PD.FORM.089
status: active
summary: 'Dual-track Learner development model: Worldview and Mastery, with suggested
  emphasis by stage. M1–M4 are curriculum branches, not fields in the current RCS.
  Measurement uses the 7 bh characteristics and 13 cp slices in FORM.089.'
type: domain-entity
updated: 2026-08-25
valid_from: 2026-05-04
---

# Formalization: Development Tracks — Worldview and Mastery

## 1. Definition

The **dual-track development model** describes two parallel tracks of Learner growth in the Personal Development Program:

- **Worldview (track W)** — the upper track: memes, beliefs, and a view of oneself and the world as systems. Worldview guides behavior automatically (PD.FORM.001 §5.1).
- **Mastery (track M)** — the lower track: proficiency with tools and Methods, organized into four branches.

The model describes how Learners **divide their investment** between the two tracks at each stage. Both tracks develop in parallel. The emphasis changes, not the order.

**Relationship to the Creator Growth Map (PD.FORM.091):** The dual-track model applies the basic Distinction between Worldview and Mastery (FORM.091 §2) to the Personal Development Program. The Creator Growth Map describes the structure. The dual-track model describes how to allocate investment by stage.

---

## 2. Two Development Tracks

### 2.1. Track W — Worldview

| Element | Description |
|---------|-------------|
| **What it is** | Memes, beliefs, and compiled Distinctions guide behavior automatically. Analogy: machine code (FORM.091 §2) |
| **How it develops** | Knowledge compiles through Practice, Reflection, and encounters with contradictions. Reading alone does not compile it. Learners must put it into practice |
| **Relationship to the current RCS** | The main indicators for this track are `bh.awr`, `cp.wld`, and `cp.int` (PD.FORM.089). The current schema has no single `W` slot |
| **Tools** | Memes, seminars, Reflection, dialogue, and reviews of real situations |
| **Antipattern** | PD.FAIL.055: Knowledge Without Compilation. The Learner gains Knowledge, but behavior does not change |

**Worldview arc** (PD.FORM.080 §3, PD.FORM.087 §5):

| Index | Phase | Learner stage |
|-------|-------|---------------|
| 1 | "I do not see things as systems" | Casual (stage 1) |
| 2 | "I am a system" | Practitioner (stage 2) |
| 3 | "My surroundings influence me" | Systematic (stage 3) |
| 4 | "The world is a system, and I act within it" | Disciplined (stage 4) |
| 5 | "Systems worldview and agency" | Proactive (stage 5) |

---

### 2.2. Track M — Mastery (4 Curriculum Branches)

For curriculum design, the model divides Mastery into four **curriculum branches**. M1–M4 are not fields or independent diagnostic slices in the current RCS (PD.FORM.089). Observable evidence for the branches spans multiple bh characteristics and cp slices.

> **Curriculum branch ≠ node ≠ diagnostic slice.** A branch groups program content. A node belongs to the Creator model. The `bh.*` and `cp.*` fields measure observable characteristics and potential. The mapping is many-to-many.

| Branch | Name | What it covers | Main signals in the current RCS | LR focus |
|--------|------|----------------|---------------------------------|----------|
| **M1** | Composure | Attention management and regularity: Pomodoro sessions, slots, rituals, and attention hygiene | `bh.sys`, `bh.inv`, `bh.stb`; `cp.rhy`, `cp.skl` | ✅ Through Methods M001–M008 |
| **M2** | IWE/ORZ | Proficiency with the Exocortex: the Environment, Work Rhythm (ORZ) Protocols, and Pack/DS tools | `bh.met`; advisory indicators `cp.iwe`, `cp.cre`, `cp.exo`, `cp.auto` | ✅ Through Work Rhythm (ORZ) Practice |
| **M3** | Professional Methods | Domain-specific Methods such as coding, writing, and design | Informational indicators `cp.knw`, `cp.traj`; project context also helps identify the Domain | ❌ Outside the core LR curriculum (→ Professional Development Program) |
| **M4** | Systems Thinking | A systems view: Roles, boundaries, activities, and emergence | `bh.awr`; `cp.wld`, `cp.int` | ✅ Through theory and Distinctions |

M1 and M2 are the core curriculum branches of LR. M3 falls outside the core curriculum. The program reminds Learners to develop their professional Methods, but it does not award a qualification level for them. M4 develops in parallel and supports the Worldview track. This rule guides content selection. It does not determine the stage.

---

## 3. Balancing Investment by Stage

> **Purpose of the table:** It shows where to **focus investment** of time, attention, and curriculum content. It does not suggest that Learners can forgo the other track. Both tracks remain active at every stage.

| Stage | Name | Mastery emphasis (M) | Worldview emphasis (W) | Rationale |
|-------|------|----------------------|------------------------|-----------|
| **1–2** | Casual / Practitioner | **80%** | 20% | Build Composure first. Without M1, Learners lack regularity. Without regularity, Worldview does not compile |
| **3–4** | Systematic / Disciplined | **50%** | 50% | With Composure in place, Learners can look outward. Both tracks develop at an even pace |
| **5** | Proactive | 20% | **80%** | Using Methods becomes automatic. The focus shifts to changes in Worldview and passing on the culture |

### 3.1. Transition Notes

**Stages 1→2 (20% W):** Include a small amount of Worldview content: memes such as "I can change" and initial Distinctions such as "system vs. process." Focus on M1 (regularity).

**Stages 2→3 (shift to 50/50):** The transition occurs when the two-part RCS gate in FORM.089 confirms stage 3, including the core `cp.*` profile. M1 is not a separate threshold in the calculation. After confirmation, add more Worldview content about the Environment, the Learner's surroundings, and memes such as "My surroundings influence me."

**Stages 3→4:** M2 (IWE/ORZ) becomes a priority alongside broader Worldview content. Learners work more actively on Systems Thinking (M4).

**Stages 4→5 (Disciplined → Proactive gate):** The transition requires all three parts of the gate in PD.FORM.089 §5.2: (1) a stage 5 behavioral signal and up-to-date `cp.rhy/cp.wld/cp.skl/cp.int/cp.agt ≥ 4`; (2) a Proactive metric profile across all five required characteristics; and (3) a recent, verified real change under PD.FORM.093. After the transition, place more emphasis on Reflection about Worldview. Passing on the culture can provide strong supporting evidence, but it is not a separate required gate.

---

## 4. Relationship to the Current RCS (PD.FORM.089)

The dual-track model is a conceptual layer for choosing content. It does not calculate the stage or introduce a separate RCS schema:

| Track or dimension | Indicators in the current RCS | Role in stage calculation |
|--------------------|-------------------------------|---------------------------|
| **Worldview** | `bh.awr`; `cp.wld`, `cp.int` | Contributes to the behavioral signal and the `core_cp_floor` under the rules in FORM.089 |
| **Self-development Mastery and rhythm** | `bh.sys`, `bh.inv`, `bh.met`, `bh.stb`; `cp.rhy`, `cp.skl` | Contributes to the two-part RCS gate for stages 1–4 |
| **IWE Mastery** | `cp.iwe`, `cp.cre`, `cp.exo`, `cp.auto` | Advisory dimensions for the Tailor. They do not block stage progression |
| **Professional branch** | `cp.knw`, `cp.traj` + project context | Informational signal. It does not replace the qualification defense in the Professional Development Program |
| **Agency** | `bh.agn`, `cp.agt` | `cp.agt` adds a blocking criterion only for the 4→5 transition |

**Key rule:** Only PD.FORM.089 §§5 and 12 define how to determine the stage. "Mastery without Worldview" is a diagnostic hypothesis that helps select the next content. It does not provide a separate formula for lowering the stage.

---

## 5. How the Navigator Uses the Dual-Track Model

**Inputs:** The current RCS profile from the Diagnostician (7 `bh.*`, 13 `cp.*`, `recommended_stage`, `current_stage`, and `bottleneck_slice` or `transition_blocker`) and the actual distribution of time across the two tracks.

**Algorithm:**

1. **Determine the current balance:** Use Activity Hub or the Learner's self-report to find the actual percentage of investment in W and M.
2. **Compare it with the guideline** for the current stage (table in §3): Does one track receive too much emphasis?
3. **Adjust the content plan:**
   - Too much emphasis on M → Add Worldview content: memes, seminars, and Reflection
   - Too much emphasis on Worldview → Add assignments that practice Methods relevant to the current `bottleneck_slice`. Use M1/M2/M4 only as content categories
4. **Choose the next step:** Specify one concrete action for the coming week.

**Example:** The behavioral signal points to stage 3, but the latest assessment gives `cp.skl=2`. The current two-part gate therefore confirms at most stage 2. The Learner spends 70% of their time on Worldview content and 30% on Methods. For two weeks, the Navigator shifts the emphasis to M1: strengthen the Work Rhythm (ORZ) ritual and make the study slot repeatable. Recalculate the stage using FORM.089 only, not the percentages.

---

## 6. Diagnostic Signs of Imbalance

### 6.1. Too Much Emphasis on Mastery (Too Much M, Too Little W)

**Symptoms:**
- The Learner "does a lot but does not know why" — Mastery without purpose
- The Learner applies Methods mechanically, without using Distinctions
- RCS: Behavioral rhythm is strong, but `cp.wld` or `cp.int` lags behind the other core slices
- Speech: The Learner talks about what they "use" and "do" but does not use systems language such as Roles, boundaries, and promises

**What to do:** Add W content. Introduce a relevant meme, review a situation through Reflection, or attend a seminar on a Distinction.

### 6.2. Too Much Emphasis on Worldview (Too Much W, Too Little M)

**Symptoms:**
- The Learner "understands everything but does not act" — PD.FAIL.055 (Knowledge Without Compilation)
- The Learner uses many Distinctions but follows the Work Rhythm (ORZ) ritual irregularly and does not protect study slots
- RCS: `cp.wld` is high, but `cp.rhy` or `cp.skl` is low
- Speech: The Learner talks a lot at the meta level but mentions few concrete Artifacts

**What to do:** Bring M1 back into focus. Use concrete Practice: Pomodoro sessions, a regular slot, and Day Open and Day Close. "Knowledge without Practice is dead weight."

### 6.3. Both Tracks Are Low

**Symptoms:** The Learner feels disoriented and says, "I do not know where to start." Often, they lack regularity (`cp.rhy=1`) and a systems view (`cp.wld=1`).

**What to do:** Start with M1. Take one concrete action today. Worldview develops through Practice.

---

## 7. Relationships to Other Formalizations

| Document | Relationship |
|----------|--------------|
| [PD.FORM.001](PD.FORM.001-development-programs.md) §5.1 | The basic Distinction between Worldview and Mastery underpins the dual-track model |
| [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) §3.1 | Source for the suggested balance and the division into M1–M4 |
| [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) | The Creator Role Trajectory Model builds on the dual-track model. At stage 5, the Proactive Learner is ready to shift their Role focus |
| [PD.FORM.089](PD.FORM.089-learner-rcs.md) | Learner RCS is the sole operational reference: 7 bh characteristics, 13 cp slices, stage calculation rules, and the Diagnostician's algorithm |
| [PD.FORM.091](PD.FORM.091-creator-growth-map.md) | The Creator Growth Map provides the overall structure. The dual-track model applies the basic Distinction in §2 of the map to LR |

---

## 8. Antipatterns in Applying the Model

| Antipattern | Description | Remedy |
|-------------|-------------|--------|
| **Treating the tracks as sequential** | "I will master M1–M4 first, then work on Worldview" | Both tracks remain active. Only the emphasis changes |
| **Ignoring the stage** | Applying the 20/80 balance to a stage 1 Learner | Use the guideline for the current stage: at stages 1–2, the suggested emphasis is 80% M |
| **Equating W with reading books** | "I read a lot of books, so my Worldview is developing" | W develops through compilation (Practice + Reflection), not passive reading |
| **Treating M1–M4 as RCS fields** | Calculating the stage as `min(W,M1,M2,M4)` | M1–M4 are curriculum branches only. Use the bh/cp rules in FORM.089 |
| **Treating M3 as the main LR gate** | "Professional Methods determine the Learner's stage" | M3 is a curriculum branch outside the core focus of LR. Confirm the qualification level separately |

