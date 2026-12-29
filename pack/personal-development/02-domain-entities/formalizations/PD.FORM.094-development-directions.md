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
summary: 'Dual-track development model for the learner: worldview and mastery, with
  a suggested balance of emphasis by stage. M1–M4 are learning branches, not fields
  in the current RCS. Measurement uses the 7 bh characteristics and 13 cp slices in
  FORM.089.'
type: domain-entity
updated: 2026-08-25
valid_from: 2026-05-04
---

# Formalization: Development Directions — Worldview and Mastery

## 1. Definition

The **dual-track development model** formalizes two parallel directions of learner growth in the Personal Development (LR) program:

- **Worldview (W track)** — the upper track: memes, beliefs, and a view of oneself and the world as systems. It guides behavior automatically (PD.FORM.001 §5.1).
- **Mastery (M track)** — the lower track: proficiency with tools and methods, grouped into four branches.

The model describes the **balance** of investment between the two tracks at each learner stage. Both tracks develop in parallel. What changes is the emphasis, not the order.

**Relationship to the Creator Growth Map (PD.FORM.091):** The dual-track model applies the basic distinction between worldview and mastery (FORM.091 §2) to the LR program. The map describes the structure. The dual-track model describes how to balance investment by stage.

---

## 2. Two Development Tracks

### 2.1. W Track — Worldview

| Element | Description |
|---------|-------------|
| **What it is** | Memes, beliefs, and compiled distinctions that guide behavior automatically. Analogy: machine code (FORM.091 §2) |
| **How it develops** | Learners compile knowledge through practice, reflection, and working through contradictions. Reading alone does not do this. Learners need to put the knowledge into practice and experience the results |
| **Relationship to the current RCS** | The main signals for this track are `bh.awr`, `cp.wld`, and `cp.int` (PD.FORM.089). The current schema has no single `W` field |
| **Tools** | Memes, seminars, reflection, dialogue, and review of real situations |
| **Antipattern** | PD.FAIL.055: Knowledge Without Compilation. The learner has the knowledge, but their behavior does not change |

**Worldview arc** (PD.FORM.080 §3, PD.FORM.087 §5):

| Index | Phase | Learner Stage |
|-------|-------|---------------|
| 1 | “I do not yet see things as systems” | Casual (stage 1) |
| 2 | “I am a system” | Practitioner (stage 2) |
| 3 | “My surroundings influence me” | Systematic (stage 3) |
| 4 | “The world is a system, and I act within it” | Disciplined (stage 4) |
| 5 | “Systems worldview + agency” | Proactive (stage 5) |

---

### 2.2. M Track — Mastery (4 Learning Branches)

For curriculum design, the model divides mastery into four **learning branches**. M1–M4 are not fields or independent diagnostic slices in the current RCS (PD.FORM.089). The bh characteristics and cp slices capture different observable signs of each branch.

> **Learning branch ≠ node ≠ diagnostic slice.** A branch groups program content. A node belongs to the creator model. The `bh.*` and `cp.*` fields measure observable characteristics and potential. The mapping is many-to-many.

| Branch | Name | What It Covers | Main Signals in the Current RCS | LR Focus |
|--------|------|----------------|---------------------------------|----------|
| **M1** | Composure | Attention control and regularity: pomodoros, slots, rituals, and attention hygiene | `bh.sys`, `bh.inv`, `bh.stb`; `cp.rhy`, `cp.skl` | ✅ Through methods M001–M008 |
| **M2** | IWE/ORZ | Proficiency with the exocortex: the environment, ORZ protocols, and Pack/DS tools | `bh.met`; advisory slices `cp.iwe`, `cp.cre`, `cp.exo`, `cp.auto` | ✅ Through ORZ practice |
| **M3** | Professional Methods | Domain-specific methods, such as coding, writing, and design | Informational slices `cp.knw`, `cp.traj`; project context also helps identify the domain | ❌ Outside the core LR curriculum (→ Work Development (RR)) |
| **M4** | Systems Thinking | A systems view: roles, boundaries, activities, and emergence | `bh.awr`; `cp.wld`, `cp.int` | ✅ Through theory and distinctions |

M1 and M2 are the core learning branches of LR. M3 lies outside the core LR curriculum: the program highlights the need to develop professional methods but does not award a qualification degree for them. M4 develops in parallel and supports the worldview track. This rule guides content selection. It does not determine the stage.

---

## 3. Balancing the Tracks by Stage

> **Purpose of the table:** It shows where to **focus investment** of time, attention, and content. It does not mean that the other track is unnecessary. Both tracks remain active at every stage.

| Stage | Name | Mastery Emphasis (M) | Worldview Emphasis (W) | Rationale |
|-------|------|----------------------|------------------------|-----------|
| **1–2** | Casual / Practitioner | **80%** | 20% | Build composure first. Without M1, the learner does not build regularity. Without regularity, the learner does not compile worldview knowledge |
| **3–4** | Systematic / Disciplined | **50%** | 50% | With composure in place, the learner can look outward. Both tracks develop at an even pace |
| **5** | Proactive | 20% | **80%** | The methods are habitual. The focus shifts to changes in worldview and passing on the culture |

### 3.1. Notes on Transitions

**Stages 1→2 (20% W):** Include a small amount of worldview content: memes such as “I can change” and initial distinctions such as “system vs. process.” The main focus is M1 (regularity).

**Stages 2→3 (shift to 50/50):** The transition occurs when the two-part RCS gate in FORM.089 confirms stage 3, including the core `cp.*` profile. The M1 label is not a separate threshold in the calculation. After confirmation, add more worldview content on the environment and social surroundings, including memes about how “my surroundings influence me.”

**Stages 3→4:** M2 (IWE/ORZ) comes to the fore as the worldview track expands. The learner works more actively on systems thinking (M4).

**Stages 4→5 (Disciplined → Proactive gate):** The transition requires all three parts of the gate in PD.FORM.089 §5.2: (1) a stage 5 behavioral signal and recent scores of at least 4 for each of `cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, and `cp.agt`; (2) the Proactive metric profile for the five required characteristics; and (3) a recent, verified real-world change under PD.FORM.093. After the transition, put more emphasis on worldview reflection. Passing on the culture can be a strong supporting signal, but it is not a separate requirement.

---

## 4. Relationship to the Current RCS (PD.FORM.089)

The dual-track model is a conceptual layer for selecting content. It does not calculate the stage or introduce a parallel RCS schema:

| Model Track | Signals in the Current RCS | Role in Stage Calculation |
|-------------|----------------------------|---------------------------|
| **Worldview** | `bh.awr`; `cp.wld`, `cp.int` | Contributes to the behavioral signal and the core `core_cp_floor` under the rules in FORM.089 |
| **Self-development mastery and rhythm** | `bh.sys`, `bh.inv`, `bh.met`, `bh.stb`; `cp.rhy`, `cp.skl` | Contributes to the two-part RCS gate for stages 1–4 |
| **IWE mastery** | `cp.iwe`, `cp.cre`, `cp.exo`, `cp.auto` | Advisory dimensions for the Tailor. They do not block progression |
| **Professional branch** | `cp.knw`, `cp.traj` + project context | Informational signal. It does not replace the defense of a qualification degree in RR |
| **Agency** | `bh.agn`, `cp.agt` | `cp.agt` is an additional requirement only for the 4→5 transition |

**Key rule:** Only PD.FORM.089 §§5 and 12 define how to calculate the stage. An imbalance such as “mastery without worldview” is a diagnostic hypothesis for choosing what to study next. It does not provide a separate rule for lowering the stage.

---

## 5. How the Navigator Uses the Dual-Track Model

**Inputs:** The current RCS profile from the Diagnostician (7 `bh.*` fields, 13 `cp.*` fields, `recommended_stage`, `current_stage`, and `bottleneck_slice` or `transition_blocker`) and the actual time spent on each learning track.

**Algorithm:**

1. **Determine the current balance:** Find the actual percentage of investment in W versus M using Activity Hub or self-reported data.
2. **Compare it with the stage guideline** (table in §3): Is either track receiving too much emphasis?
3. **Adjust the content plan:**
   - Too much emphasis on M → add worldview content: memes, seminars, and reflection.
   - Too much emphasis on worldview → add assignments that practice methods relevant to the current `bottleneck_slice`. Use M1/M2/M4 only as content categories.
4. **Choose the next step:** Specify one concrete action for the coming week.

**Example:** The behavioral signal points to stage 3, but the latest result is `cp.skl=2`. The two-part gate therefore confirms stage 2 at most. The learner spends 70% of their time on worldview content and 30% on methods. For two weeks, the Navigator shifts the emphasis to M1: strengthen the ORZ ritual and establish a repeatable study slot. Recalculate the stage using only FORM.089, not the percentages.

---

## 6. Diagnostic Signs of Imbalance

### 6.1. Too Much Emphasis on Mastery (Too Much M, Too Little W)

**Symptoms:**
- The person “does a lot but does not understand why”: mastery without purpose.
- The person applies methods mechanically, without using distinctions.
- RCS: The behavioral rhythm is strong, but `cp.wld` or `cp.int` lags behind the other core slices.
- Speech: The person talks about tools and actions (“I use,” “I do”) but does not use systems language such as roles, boundaries, and promises.

**What to do:** Add W content. Start with a relevant meme, a reflective review, or a seminar on a distinction.

### 6.2. Too Much Emphasis on Worldview (Too Much W, Too Little M)

**Symptoms:**
- The person “understands everything but does not act”: PD.FAIL.055, Knowledge Without Compilation.
- The person has a rich vocabulary of distinctions but does not keep a regular ORZ ritual or stick to scheduled slots.
- RCS: `cp.wld` is high, but `cp.rhy` or `cp.skl` is low.
- Speech: The person talks a lot at the meta level but has few concrete artifacts to show.

**What to do:** Bring M1 back into focus. Pick a concrete practice: pomodoros, a regular slot, or Day Open and Day Close. “Knowledge without practice is dead weight.”

### 6.3. Both Tracks Are Weak

**Symptoms:** The person feels lost: “I do not know where to start.” Often there is no regularity (`cp.rhy=1`) and no systems view (`cp.wld=1`).

**What to do:** Start with M1. Take one concrete action today. Worldview develops through practice.

---

## 7. Relationships to Other Formalizations

| Document | Relationship |
|----------|--------------|
| [PD.FORM.001](PD.FORM.001-development-programs.md) §5.1 | The basic distinction between worldview and mastery underpins the dual-track model |
| [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) §3.1 | Defines the balance of emphasis and the four learning branches, M1–M4 |
| [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) | The Creator Role Trajectory Model builds on the dual-track model. At stage 5, the Proactive learner is ready to shift their role focus |
| [PD.FORM.089](PD.FORM.089-learner-rcs.md) | The Learner RCS is the sole operational authority: 7 bh characteristics, 13 cp slices, stage calculation rules, and the Diagnostician's algorithm |
| [PD.FORM.091](PD.FORM.091-creator-growth-map.md) | The Creator Growth Map provides the broader structure. The dual-track model applies the basic distinction in §2 of the map to LR |

---

## 8. Antipatterns in Applying the Model

| Antipattern | Description | Remedy |
|-------------|-------------|--------|
| **Treating parallel tracks as a sequence** | “I will master M1–M4 first, then work on my worldview” | Keep both tracks active. Change only the emphasis |
| **Ignoring the stage** | Applying a 20/80 balance to a stage 1 learner | Use the guideline for the learner's stage: stages 1–2 put 80% of the emphasis on M |
| **Equating W with reading books** | “I read a lot of books, so my worldview is developing” | W develops through compilation (practice + reflection), not through passive reading |
| **Treating M1–M4 as RCS fields** | Calculating the stage as `min(W,M1,M2,M4)` | M1–M4 are learning branches only. Combine bh and cp signals as specified in FORM.089 |
| **Treating M3 as the main LR gate** | “Professional methods determine the learner's stage” | M3 is a learning branch outside the core LR curriculum. Verify the qualification degree separately |

