---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Learner RCS (Role Characterisation Space): race car ontology (Pilot + Machine),
  four Personal Development (LR) nodes (Thinking Mastery, Self-Development Mastery,
  IWE Management Mastery, IWE Creation Mastery), seven Attestor bh characteristics
  (bh.sys/inv/met/awr/agn/scl/stb), and 13 Diagnostician cp slices
  (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  Five stages apply to a person in the learner role. The two-path calculation
  has been in effect since 8 December. Under the procedure adopted on 18 December,
  which is pending implementation, the Assessor automatically assigns stages 1–4
  based on verifiable requirements and makes recommendations for self-assessment.
  The Diagnostician uses a checklist-based questionnaire, and the mentor assigns
  the stage independently. Only a human mentor assigns stage 5 (§5.2). Stage 5
  marks advanced completion of LR and readiness for Work Development (RR). It
  also requires the Proactive metric profile and verified real change under FORM.093.
  The two axes of IWE mastery, cp.iwe and cp.cre, guide recommendations and do not
  block stage assignment. Formalism: FPF A.19 U.CharacteristicSpace.
  §13 (v6.0, implementation_status: partial): unified characteristic catalog
  (bh/cp plus four from FORM.093, and curiosity since 21 November 2026) and the
  "consistent profile" stage rule. The formula has been in production since
  15 October 2026. v5 still applies to accounts with no entry in the stage log (§13.6).'
created: 2026-04-21
valid_from: 2026-04-21
updated: 2026-12-26
version: v6.2
epistemic_stage: draft
trust:
  F: 2
  G: domain
  R: 0.4
related:
  uses:
  - PD.FORM.088
  - PD.FORM.080
  - PD.FORM.087
  - PD.FORM.001
  - PD.FORM.003
  - PD.FORM.093
  - PD.FORM.095
  - PD.FORM.105
  - PD.FORM.113
  informs:
  - PD.FORM.080
  - MIM.R.007
  - MIM.R.009
  - MIM.SOP.001
  see_also:
  - PD.FORM.002
  - PD.FORM.081
  - PD.FORM.143
  - PD.SPEC.002
  - PD.METHOD.024
source: FPF A.19 U.CharacteristicSpace (github.com/ailev/FPF)
---

# Formalization: Learner RCS (Role Characterisation Space)

## 1. Purpose

### Four concepts answer four different questions

RCS uses four terms to answer different questions about the creator. The terms may look interchangeable, but each has a distinct purpose.

| Question | Term | Example |
|--------|--------|--------|
| **What makes up the creator?** | **Node** | Organism, repositories, agents |
| **In which direction does the creator grow?** | **Axis** | Worldview / mastery (pilot); database / software (machine) |
| **What does the machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — seven Attestor metrics |
| **How does the Diagnostician assess potential through dialogue?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — 13 Diagnostician slices |

A node is a physical object. An axis is a direction of growth. A bh characteristic is an ongoing measure of behavior based on events. A cp slice is a point-in-time assessment of potential using a rubric. Each concept answers a different question.

### Race car ontology

For diagnosis, the **race car** analogy models the person and IWE as a combined system: the pilot is the biological person, and the machine is IWE. Creator is a role the person plays, not the combined system. Different evidence shows how the pilot, the machine, and the combination develop:

| Object | How it develops | What develops it |
|--------|-----------------|---------------|
| **Pilot** | Trains to develop worldview and mastery | The person through the Personal Development (LR) program |
| **Machine** | Grows as the person adds to the pack, environment, and agents | The person when designing IWE |
| **Race car** | The pilot and machine learn to work together through use | Joint practice on real projects |

**Developing the operational projection of person ↔ IWE** = developing the pilot + creating IWE + testing their combined capability.

### Pilot nodes

```
Person (Pilot):
  Organism                          — body, rhythm, energy
  Personality:
    Thinking Mastery                — worldview, systems distinctions ← LR
    Applied Mastery:
      Self-Development Mastery      — learner role, M001–M008 ← LR
      IWE Management Mastery        — ORZ rituals, exocortex, agents ← LR (cp.iwe)
      IWE Creation Mastery          — pack design, new methods, MCP tools ← LR (cp.cre)
      Professional Methods          — domain methods (outside LR)
      Other Applied Masteries       — sports, languages, crafts, etc. (outside LR)
```

> **LR develops four nodes:** thinking mastery, self-development mastery, IWE management mastery (cp.iwe), and IWE creation mastery (cp.cre).
>
> IWE management and creation are **two independent axes of mastery of the environment**. They develop in parallel. A person can be User-3 (a confident user) and Developer-0 (not yet creating), or User-3 and Developer-1 (a confident user and a beginning creator). Both axes **guide recommendations**: the Tailor uses them to select content and make recommendations, but they do not block learner stage assignment (see §5).

### Machine nodes

```
IWE (Machine):
  Repositories (Database)           — pack and DS files: formalized knowledge
  Environment (Software)            — VS Code, Git, hooks, configurations, protocols
  Agents                            — models + settings + MCP tools
```

### Growth axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Pilot** | theory → **worldview** | How the person sees themselves, the world, and roles |
| **Pilot** | methods → **mastery** | What the person can do reliably |
| **Machine** | information → **database** | The formalized knowledge it accumulates |
| **Machine** | tools → **software** | The environment, scripts, and agent skills |

### Control loop (stage assignment)

The decision of 31 October 2026 (`DRR-archgate-stage-monotonic-no-gate`) established **two independent paths** for assigning stages 1–4: activity calculation by the Attestor and diagnosis by the Diagnostician. The higher result determines the stage. Diagnosis can raise a stage but cannot hold it back. The stage does not decrease automatically. The v5 dual gate remained in production until the new rule took effect.

```
bh characteristics (Attestor, automatic) → activity path   → stage
cp slices (Diagnostician, on request)     → diagnostic path → stage   (result = higher stage)
```

1. The Attestor calculates the activity-based stage (§13.3b) from Activity Hub events and work products.
2. The Diagnostician asks up to five questions, assesses potential using the cp slices, and assigns a diagnostic stage (§5.1).
3. Only a human mentor assigns stage 5. The Diagnostician assesses readiness for it, and §5.2 describes the composite gate. The activity path cannot assign it.
4. The Attestor detects regression. It notifies the participant without changing the stage (§5.1).

**What changed and why.** Before the decision of 31 October 2026, the model specified a dual gate, which remained in production until 8 December 2026. The final stage was the lower of the activity and diagnostic results. This prevented participants from reaching a stage based on activity frequency alone, but it also held back participants who were progressing and did not notify them. A diagnosis could become outdated before it reflected the participant's progress. For example, from 16 to 30 October 2026, a notification that the stage was being held back did not reach the participant. The activity calculation measures how often and how much a person does. Diagnosis assesses potential. Either path can now raise the stage independently, but stage 5 still requires diagnosis.

### Two measurement tools

| Tool | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Ongoing, with weekly calculations | SQL queries on Activity Hub, §12 | Behavior: frequency, volume, and regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when assessing the stage | Up to five questions, the rubrics in §4, and an artifact audit | Potential: depth of understanding and quality of the ORZ cycle |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe the learner stages (1 Sporadic → 5 Proactive) as narrative states without separate dimensions. The decision that a person is at stage N is not reproducible: two diagnosticians can assign different stages.

**Solution.** Use a **multidimensional profile** based on the FPF A.19 `U.CharacteristicSpace` formalism. Separate the Attestor's automatic bh metrics from the Diagnostician's cp slices. Apply an explicit rule to calculate the stage from the profile (§5).

**Three effects:**
1. **Diagnosis is reproducible.** The algorithm uses a bh signal, then cp rubrics, to determine the stage and bottleneck.
2. **The weakest area is visible.** The bottleneck determines the focus for the quarter.
3. **The RCS part of the composite Disciplined-to-Proactive gate** requires stage 4 under §5.1 and the cp criteria in §5.2. Two PD.FORM.093 checks complete the stage 5 gate (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician assessment)

> **Principle.** Each cp slice assesses a specific creator node using a rubric from 1 to 5. A slice is not a node: a node is a physical object, while a slice measures potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl`, and `cp.int` are valid for **6 months**. They must be current to confirm the current stage or any promotion. Since 20 October 2026, the same rule applies to `cp.agt`, which counts toward the minimum at every stage (§5.1). When the core profile expires, the current assessment becomes indeterminate and requires reassessment. The historically attained stage remains on record.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Rhythmicity | Regularity of practice: frequency, rhythm, and recovery after a lapse | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of a systems perspective (worldview progression in FORM.080 §3) | Thinking mastery | **mandatory** |
| **cp.skl** | Self-development mastery | Mastery of M001–M008: depth of application and ability to apply them automatically | Self-development mastery | **mandatory** |
| **cp.iwe** | IWE management | ORZ rituals, pack and DS structures, knowledge routing, and Week Close and Month Close | IWE management mastery | informational (recommendation axis) |
| **cp.int** | Systems thinking | Application of distinctions: role, system, boundary, and emergence | Thinking mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioral gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE creation | Pack design, MCP tools, and protocol extensions | IWE creation mastery | informational (recommendation axis) |
| **cp.knw** | Systems knowledge | Command of state-of-the-art (SoTA) domain methods | Professional methods | informational |
| **cp.env** | Environment and surroundings | Deliberate management of the physical and digital environment | Environment (IWE.Environment) | informational |
| **cp.auto** | Autopilot | Depth of use of AI agents as an autopilot | Agents (IWE.Agents) | informational |
| **cp.exo** | Exoskeleton | Use of IWE to strengthen thinking rather than replace it | Environment + agents | informational |
| **cp.cult** | Culture and transfer | Passing methods and worldview on to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and reflection | Deliberate management of one's own development path | Personality (reflection) | informational |

**Required for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, and cp.agt (agency counts toward the minimum at every stage since 20 October 2026).
**Informational (profile only; do not block stage assignment):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, and cp.traj.

> **v5.0 decision (17 May 2026):** The two independent axes of IWE mastery, cp.iwe and cp.cre, moved from mandatory to informational. The five narrative stages of learner maturity and the IWE mastery stages (two axes with three names each: User 1–3 / Developer 1–3) are different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **recommendation axes** for content (see §6.3). Under that decision, the core profile `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` constrained stages 1–4, and `cp.agt` blocked only the 4→5 transition. *(Superseded: `cp.agt` counts toward the minimum at every stage, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice has four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | The property of the person as a system that the slice focuses on |
| **Indicator** | The selected scale and unit of measurement |
| **Value** | Two numbers: **current** (point-in-time) and **baseline** (stable level, smoothed over 4–8 weeks) |
| **Potential** | The highest demonstrated value and the conditions under which the person demonstrates it. The record follows the person (`PD.FORM.088` §2). |

**Goal formulation rule:** Every LR goal for a slice must specify what changes:
- "Raise the **baseline** of cp.rhy from N to M over a quarter" → cp.skl/cp.iwe (methods)
- "Increase the **potential** of cp.int from N to M over a year" → cp.wld/cp.int (fundamental development)

A goal based on the **current value** is a reaction to noise and does not qualify (PD.FORM.088 §2.1).

---

## 4. Definitions of cp slices

> **MVP constraint:** The scales and thresholds are drafts. The next iteration includes the final test tasks and measurement algorithm (§9 Roadmap).

### cp.rhy — Rhythmicity

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development practice: rhythm, frequency, and recovery |
| Indicator | Average practice days per week (rolling 4–8 weeks) and longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | Rolling average over 4–8 weeks |
| Potential | Daily practice as a way of life, with no gap longer than one day |

**Rubric for baseline indices 1–5.**

| Index | Days/week | Observable baseline indicators |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Practices in sporadic bursts. No weekly pattern. Lapses last months, and recovery takes at least a month. |
| **2** | ~3 | Tries to practice regularly. Keeps at least 1–2 fixed slots per week. Lapses and recovery each take 2–3 weeks. |
| **3** | ~5 | Keeps a stable weekly rhythm. Lapses last no more than two weeks, and recovery takes no more than one week. Practice is a habit rather than an act of willpower. |
| **4** | ~6 | Practices very regularly. Lapses are rare and last no more than seven days. Adapts the rhythm to circumstances such as business trips or urgent workloads without losing it. |
| **5** | ~6.7+ | Makes daily practice a way of life. Misses at most 1–2 days per month. Can help someone else establish a rhythm. |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of a systems worldview |
| Indicator | Phase in the worldview progression (FORM.080 §3), index 1–5 |
| Value (current) | Current phase based on answers in dialogue |
| Value (baseline) | Phase consistently evident in artifacts for at least four weeks |
| Potential | 5 (systems worldview + agency) |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Explains problems through external circumstances. Does not use the language of systems or methods. Produces no artifacts or only records of events. |
| **2** | Recognizes internal resources: attention, energy, and rhythm. Distinguishes state from task. Says, "I am focused / unfocused" or "I did not have the resources." |
| **3** | Notices the influence of the environment: people, memes, and space. Says, "My surroundings pull me in that direction" or "I was influenced by it." Records how the environment affects them. |
| **4** | Describes tasks in terms of roles, boundaries, and interfaces. Distinguishes self from role. Says, "As the [role], I..." or "the system's promise." Produces systems analyses of situations. |
| **5** | Combines an integrated systems worldview with agency. Creates cultural forms. Says, "We as a system..." Produces evidence through mentoring, publications, and initiatives. |

**Difference from §13.1.3 (21 November 2026).** The rubric describes what the worldview contains at each phase. The definition of maturity describes how well grounded the person's decisions are. Index 4 ("roles, boundaries, interfaces") describes systems thinking (`cp.int`). Index 5 includes agency and reach ("mentoring, publications"). The rubric remains in use until the scale specification replaces it. The owner of the related work handles the diagnosis question.

### cp.skl — Self-Development Mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity in applying methods M001–M008 |
| Indicator | Method mastery level: knows the method / applies it occasionally / applies it systematically / teaches others |
| Value (current) | Methods the person applies in the current week |
| Value (baseline) | Methods the person consistently integrates into practice for at least six weeks |
| Potential | Applies all LR methods as habits and can pass them on |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not know LR methods (M001–M008) or knows them only in theory. Works by intuition and habit. Does not use time accounting, slots, Day Open, or Day Close. |
| **2** | Knows 2–3 LR methods. Uses pomodoros, Day Open, or Day Close occasionally. Keeps a rhythm for 2–3 weeks, then lapses. |
| **3** | Applies 4–6 LR methods consistently. Uses pomodoros or slots as a habit. Uses Day Open and Day Close regularly. |
| **4** | Applies the full M001–M008 stack automatically. Uses the methods in the daily routine without reminders. Understands their edge cases. |
| **5** | Makes LR methods a way of life. Adapts methods to the context. Can pass a method on to someone else and help them master it. |

**What the slice measures (21 November 2026).** The slice measures the means: how deeply and automatically the person applies methods. The overall growth scale measures the result: changes in the characteristics themselves. These are different measurements of the self-development mastery node (`01B` D.152). Neither replaces the other: applying a method is not the same as achieving growth. Use the [rhythmicity scale](#cprhy--rhythmicity) to assess how long it takes to resume regular practice after a break. The rubric also contains indicators from other scales. Using Day Open and Day Close regularly indicates composure and regularity. Passing on a method (index 5) can demonstrate mastery of the method, while the size of the audience indicates reach (§13.1, general rules, item 3).

### cp.iwe — IWE Management

| Element | Value |
|---------|----------|
| Characteristic | Mastery of the work environment: ORZ rituals, pack and DS structures, knowledge routing, memory management, and agent configuration |
| Indicator | Exocortex maturity: share of tasks that follow ORZ, presence of pack and DS structures, and Week Close and Month Close activity |
| Value (current) | Percentage of tasks that follow ORZ during the week |
| Value (baseline) | Stable share and well-developed artifacts (work product contexts, captures, Week Close, and Month Close) |
| Potential | Uses ORZ for 100% of significant tasks and has complete IWE infrastructure |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. Has no exocortex, though a bot may serve as a channel. Artifacts are incidental and disconnected. Has no work product contexts. |
| **2** | Uses Opening and Closing occasionally (for less than 30% of significant tasks). Starts a pack or DS structure but adds little to it. Has 1–2 work product contexts. Uses Day Open and Day Close irregularly. Does not use Week Close. |
| **3** | Uses ORZ for more than 60% of significant tasks. Uses Day Open and Day Close regularly. Organizes the pack and DS using templates. Has at least five work product contexts. Uses Week Close regularly. Updates memory files. |
| **4** | Uses ORZ as the norm (more than 90%). Follows protocols automatically. Has a mature exocortex: a pack with at least ten formalizations and DS with clear routing. Uses Month Close as a ritual with an explicit feedback loop. Uses sub-agents. |
| **5** | Uses ORZ for 100% of significant tasks. Creates protocol extensions and documents them for others. Passes on the method. Maintains a complete exocortex infrastructure: pack, DS, FMT templates, and a staging channel. |

**The learner stage determines the IWE mastery stage name, not the cp index.**

The cp.iwe index (1–5) measures **actual mastery** of environment management based on the indicators above. The stage name ("User-1", "Developer-2", and so on) is the **expected name at each learner stage** and applies across both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Summary mapping (see §6.3 for the full table and rationale):

| Learner stage | IWE mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both at the transition point) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** **This section and §6.3** define the stage names. The shared module `DS-autonomous-agents/scripts/iwe_stage_names.py` implements them. `iwe-stage-controller.py` and `render-pilot-guides.py` import it. **The learner stage determines the stage name, not the cp.iwe index.**

> **The link to the learner stage guides recommendations only.** At learner stage 3 (Systematic), the expected profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving environment management. cp.iwe **does not block** stage assignment.

### cp.int — Systems Thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to take a systems perspective and analyze situations in systems terms |
| Indicator | Application of distinctions (role, system, boundary, emergence, activity) when analyzing real situations |
| Value (current) | Number of distinctions the person applies to tasks during the week |
| Value (baseline) | Distinctions the person applies consistently |
| Potential | Integrative complexity and the caliber of tasks the person can handle |

**Rubric for baseline indices 1–5.** Assess the slice through analysis of real situations, not a quiz.

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not apply distinctions. Uses everyday language and explains problems through narratives. Confuses a system with a group of people and a role with a job title. |
| **2** | Applies 1–2 basic distinctions (system vs. process, method vs. tool). Makes frequent mistakes. Cannot apply the distinctions in an unfamiliar domain. |
| **3** | Consistently applies 5–7 distinctions in familiar contexts. Identifies roles, boundaries, and interfaces. Needs an example in a new context. |
| **4** | Applies at least ten distinctions in new situations without an example. Identifies systems that are not obvious without help. Critiques other people's analyses constructively. |
| **5** | Demonstrates integrated systems thinking. Creates new distinctions. Handles analysis of large systems. Passes on the method by teaching systems analysis. |

**Caveat (21 November 2026).** The diagnostic question for this slice uses self-assessment, although the rubric calls for analysis of real situations. At index 5, passing on the method can demonstrate mastery of the method, while the size of the audience indicates reach (§13.1, general rules, item 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate changes and act autonomously |
| Indicator | Share of self-initiated actions compared with reactive ones (tasks set by others) |
| Value (current) | Percentage for the week |
| Value (baseline) | Stable share and projects the person initiates rather than takes over from others |
| Potential | At least 80% self-initiated actions (Proactive, FORM.087) |
| Collection method (current) | Self-assessment: diagnostic question 5 (the `/diagnose` skill and the bot use the same question). As of questionnaire v6.2, answer 5 is "Almost all my tasks (more than 80%) are my own initiative." The previous answer, "I decide what other people work on," described reach rather than agency level (§13.1, general rules, item 3). A follow-up question asks the person to assess their responsibility for outcomes. The answer replaces the slice value but caps it at 4 (§6.1, phase 2). Answer 5 is "I always take responsibility and deal with the consequences myself." The previous answer, "I set the standard for others," also described reach. Added on 21 November 2026 and updated on 20 December 2026. |
| Indicator of self-initiation (target) | The person's share in the decision under §13.1.2. Neither the current question nor the events capture this indicator. The slice measures the person's estimate of their share of actions and does not verify their share in the decision. |

**Agency counts toward the minimum.** Since 20 October 2026, `cp.agt` is one of the five mandatory slices used to calculate the minimum at every stage (§5.1, §5.2). The diagnostic path cannot calculate a stage without a current `cp.agt`, and stage 5 requires a score of 5. The slice does not lower a saved `attained_stage`.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Puts off decisions while waiting for permission or someone else to take the initiative. Says, "They told me to" or "When I am allowed to." |
| **2** | Has 1–2 personal intentions. Initiates small changes. Most tasks come from others. Makes decisions slowly and often seeks approval. |
| **3** | Draws about 50% of tasks from personal goals. Maintains one focus of their own for several weeks, with or without a project. Makes decisions in familiar contexts without confirmation. Needs an example in an unfamiliar context. |
| **4** | Initiates more than 60% of actions. Has several independent projects. Acts under uncertainty by setting up an experiment, evaluating it, and adjusting course. |
| **5** | Initiates more than 80% of actions. Sets the agenda for their immediate circle. Initiates changes in systems without formal authority. Creates conditions in which others become proactive. |

> **Decision of 29 October 2026:** Index 3 now requires maintaining one focus of one's own for several weeks, regardless of whether it is a project. The earlier wording, "maintains one active personal project," made the indicator unattainable in contexts that did not require a project.

### cp.cre — IWE Creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to extending IWE infrastructure (packs, tools, and protocols) |
| Indicator | Level of original contribution, from using existing components to creating new ones for others |
| Value (baseline) | Consistent patterns for creating IWE components |
| Potential | Creates templates and tools that others use |

> **Recommendation axis.** cp.cre is informational and does not block learner stage assignment. The participant starts making safe changes to their personal IWE on the first day of S1. They create their own note, a named browser conversation, and rules that connect both to an external project. At stage 3 and above, they systematically create structures, pack sections, and automations. After a separate start in Work Development (RR), they can deepen this mastery in work environments. The Tailor uses cp.cre to recommend moving from using the environment to deliberately redesigning it.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses only existing IWE templates without changes. Does not create pack sections. |
| **2** | Makes minor customizations, such as changing settings or renaming files. Starts a pack structure from a template. |
| **3** | Creates their own pack sections (02-domain-entities). Uses basic MCP tools. Extends protocols through extensions/. |
| **4** | Designs pack domains from scratch. Writes MCP scripts and hooks. Creates a staging channel for their own rules. |
| **5** | Creates FMT templates or MCP servers for others. Publishes IWE creation methods. Teaches others to create IWE. |

**The learner stage determines the IWE mastery stage name (see §4 cp.iwe and §6.3).**

The cp.cre index (0–5) measures **actual mastery** of environment creation based on the indicators above. Look up the stage name ("Developer-1", "Developer-2", or "Developer-3") in §6.3 by learner stage, not by cp.cre index. At stages 1–2, the stage name is still "User," but `cp.cre` does not have to be zero. A personal note, a safely configured browser conversation, and a simple routing rule already show initial creation. Stage 3 marks the transition to systematic creation. Stages 4–5 involve more advanced redesign of IWE.

> **The link to the learner stage guides recommendations only.** Look up the stage name ("User-N" / "Developer-N") in §6.3 by learner stage. At stage 1, the Tailor already suggests minimal IWE creation on a safe personal project. At stage 3 or above with `cp.cre = 0`, the Tailor recommends systematic customization and initial pack sections. cp.cre **does not block** stage assignment.

### cp.knw — Systems Knowledge

| Element | Value |
|---------|----------|
| Characteristic | Command of SoTA methods in the person's professional domain |
| Indicator | Number of key domain methods the person integrates into their work |
| Value (baseline) | Consistent application and recognition of edge cases |
| Potential | Depends on the state of the art in the domain and expands as it evolves |

> **Outside the main focus of LR.** The slice contributes to the profile. It becomes a focus at stage 5 and in Work Development.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not systematically study the state of the art in the domain. Selects methods haphazardly. Does not consistently apply any method. |
| **2** | Knows 2–3 key methods. Applies them to typical tasks without understanding where they stop working. |
| **3** | Applies 4–6 SoTA domain methods. Knows when each method fits. Switches methods when one does not fit the task. |
| **4** | Uses a full working stack of SoTA domain methods. Selects a method independently for a new task. Keeps up with the state of the art. |
| **5** | Creates or adapts methods for unusual tasks. Teaches others. Advances the state of the art. |

### cp.env — Environment and Surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital environment to support development |
| Indicator | Level of active environment management, from reacting to designing |
| Value (baseline) | Consistent patterns for managing the environment |
| Potential | Creates environments in which others develop |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not recognize how the environment affects their development. Says, "That is just how things are. There is nothing I can do." |
| **2** | Notices influences such as toxic people and distracting apps but does not manage them systematically. |
| **3** | Actively chooses communities, tools, and spaces. Removes obvious obstacles. |
| **4** | Designs the environment: builds a circle of skilled peers and creates conditions for regular practice. |
| **5** | Creates an environment that helps others develop. Starts communities of practice and creates spaces for exchanging methods. |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of use of AI agents as an autopilot for typical and routine tasks |
| Indicator | Level of delegation and automation through AI, from none to orchestration |
| Value (baseline) | Consistent patterns of AI agent use |
| Potential | Orchestrates multi-agent workflows and designs autopilots for others |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use AI tools or uses them only for search. |
| **2** | Uses Claude or ChatGPT for questions and answers. Does not build repeatable workflows. |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the difference between autopilot and exoskeleton. |
| **4** | Builds repeatable agent workflows using skills, hooks, and protocols. Delegates routine tasks to the autopilot. |
| **5** | Orchestrates multi-agent systems. Designs autopilots for a team. Documents delegation boundaries. |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Use of IWE to strengthen thinking (exoskeleton) rather than replace it (autopilot) |
| Indicator | Level of deliberate use of IWE to strengthen thinking through capture, routing, and systems analysis |
| Value (baseline) | Consistent use of IWE to strengthen thinking, including formalizing distinctions rather than just storing information |
| Potential | Uses IWE as a seamless extension of thinking and can explain results without saying "AI told me" |

> **Exoskeleton ≠ autopilot** (DP.D.046). Test: "Can you explain the result without saying 'AI told me'?" Yes → exoskeleton. No → autopilot.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses IWE only for storage or chat, not to strengthen thinking. |
| **2** | Uses IWE passively: reads and looks for ready-made answers. Captures information rarely and without a system. |
| **3** | Actively captures information: extracts knowledge and records distinctions in a pack. Routes knowledge according to rules. Includes reflection in Week Close. |
| **4** | Uses the full ORZ cycle and captures knowledge at each work milestone. The pack grows as part of regular work. Uses Month Close for strategic reflection. |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying "AI told me." Teaches others to use an exoskeleton for thinking. |

### cp.cult — Culture and Transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberate transfer of methods, worldview, and development culture to others |
| Indicator | How systematically the person passes on the culture, from no transfer to building cultural infrastructure |
| Value (baseline) | Consistent patterns of transfer rather than one-off explanations |
| Potential | Creates cultural infrastructure (programs and templates) that others use without the author's involvement |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not pass methods on to others. Practices only for personal benefit. |
| **2** | Shares informally on request, such as explaining a method to someone they know. Has no systematic approach. |
| **3** | Mentors 1–2 people. Creates notes or instructions for others. Publishes, at least on a personal channel. |
| **4** | Transfers knowledge systematically through an onboarding program, public materials, or workshops. |
| **5** | Builds cultural infrastructure: creates courses and IWE templates and trains instructors. Their influence scales without their direct involvement. |

### cp.traj — Trajectory and Reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of one's development path: setting time horizons, reflecting on progress, and adjusting course |
| Indicator | How deliberately and systematically the person manages their trajectory |
| Value (baseline) | Consistent rituals for reflecting on progress and seeing where the work leads |
| Potential | Has a long-term trajectory with defined horizons and can help others design theirs |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not reflect on their development. Says, "Whatever happens, happens." |
| **2** | Looks back occasionally when prompted. Reacts to events rather than managing the trajectory. |
| **3** | Uses Week Close regularly to review progress. Sees how progress changes over time. Adjusts the plan based on results. |
| **4** | Uses Month Close or Quarter Close and a strategizing session. Manages weekly, quarterly, and annual horizons. Sees patterns in what drives or slows growth. |
| **5** | Deliberately designs a long-term trajectory. Mentors others in designing theirs. Passes on a culture of reflection. |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Assigning a stage based on mandatory requirements

Stages 1–5 apply to a person in the learner role. This procedure covers people with no assigned qualification degree and First-Year Students with verified work actions. For Worker and higher degrees, the indicators for the corresponding degree describe current progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree), the Methods Council assigns the degree, and the platform receives the verified result from the learning system.

**Adopted procedure.**

- The **Assessor** automatically assigns stages 1–4 when the participant meets all requirements for automatic verification. The Assessor shows the evidence and recommends checklist items for self-assessment. If there is not enough evidence for a requirement, the Assessor shows "No data" and may suggest a next step.
- The **mentor** independently assigns the stage based on their observations and the participant's evidence. The mentor can use the checklist.
- The **Diagnostician** assigns stages 1–4 based on a questionnaire in the bot or IWE. The questions draw on the checklist. The Diagnostician assesses readiness for stage 5 but does not assign it.

Only a human mentor assigns stage 5 (LR.DEC.2026-12-23-01) based on the composite check in §5.2, which requires diagnostic results. New assessments do not remove an assigned stage. The owner of the related work handles implementation.

**Cumulative Assessor requirements.** For automatic assignment, the Assessor checks the requirements of the target stage and all lower stages, including when the learner skips stages. Stage 1 has no requirements. Only validated conditions with an unambiguous calculation become requirements. The new test stand still needs to verify the calculations for new requirements. The LR program model lists the requirements, verification methods, and main work products for stages 1, 2, 3, 4, and 5.

**Assessor indicators.** For each indicator the Assessor verifies, it shows the person's action, the observed value, the threshold, the window, and the source of evidence. The work product check looks for observable creation, updating, completion, or use, as required for that product. The relevant stage map defines quantitative criteria for specific actions and products. If data is insufficient, the Assessor shows "No data." If no reliable automatic check exists, the Assessor offers a self-assessment question. The Assessor uses signals from texts with the participant's consent. For memes and attitudes toward work, the Assessor provides self-assessment prompts but does not automatically draw conclusions about the stage.

**Self-assessment recommendations.** The participant checklist shows recommendations alongside automatic verification results. Starting at stage 2, each stage checklist shows the key work products from the previous stage. At a minimum, the participant presents the products to themselves and assesses them using the checklist. The Stakeholder Map is a stage 3 work product and appears in the recommendations for stage 4. The Assessor makes recommendations when it assigns a stage or when evidence is insufficient. Only the automatic verification requirements determine the stage the Assessor assigns.

**Evidence for stage 3–4 requirements.** The Assessor uses a verified action and information about where, when, and by whom it was recorded. IWE, the learning system, a club, or a bot can supply the evidence. For each requirement, the Assessor checks the action, the work product, and whether the record belongs to the participant. Opening an interface, posting a message, submitting an assignment, and receiving points each verify only that specific action.

- **WeekPlan and the result of the main work item.** A review event links the participant, the week, and the plan version. At stages 3 and 4, the participant must review the plan within the past seven days. Stage 3 also requires evidence that at least one main work item marked in the plan produced a result. At stage 4, the check compares the plan against the list of current work items across projects.
- **Agreed project result.** The participant records the result agreed with the recipient and links the work products to the project and the recipient. The platform records acceptance based on explicit confirmation from the recipient and links it to the result presented. The Assessor verifies that the project's work products are complete and separately verifies that the recipient accepted the agreed result. Both pieces of evidence must refer to the same project. The Assessor shows "No data" until verifiable evidence is available. Mentors and the Diagnostician use their own assignment methods from §5.1.

#### Systematicity index thresholds

To show rhythm within a window, the Assessor counts days of verified learning or practice under §12.2. It counts each calendar date once. The table gives the current calculation thresholds for reference. Verification covers these thresholds and their conversion to whole days. Whether these numbers apply to verified practice days still needs testing.

| Equivalent learner stage | Minimum days in the window | Window |
|---|---:|---:|
| 1 Sporadic | 1 | 7 days |
| 2 Practitioner | 12 | 28 days |
| 3 Systematic | 40 | 56 days |
| 4 Disciplined | 72 | 84 days |
| 5 Proactive | 161 | 168 days |

The current index calculation reads a broader range of events, including ritual check-ins and a qualification assignment record. Applying the same thresholds to the narrower set of practice-day events requires comparing results over the same windows. The owner of the related work compares the calculations before implementation.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation as of 8 December 2026

> **Status.** This section describes the calculation introduced on 8 December 2026. The procedure adopted on 18 December 2026 is pending implementation.

**Who receives a stage and what happens when data is missing.**

- People with the Worker qualification degree or higher do not receive a learner stage, and the system does not write one to the stage log. Earlier stage records remain. The system still shows the diagnostic result for the learner role (§6.1).
- For everyone else, the system calculates the stage from their actions and diagnosis using the two paths below. A missing qualification record does not prevent stage assignment.
- If neither path can calculate a stage, the system assigns stage 1 (Sporadic). This does not lower an attained stage.
- The first assignment does not count as growth, so the system does not notify the participant.

```
1. Activity path (Attestor): Apply the aggregation in §13.3 to the behavior-based characteristics in §13.3b.
2. Diagnostic path (Diagnostician): Use ≤5 questions about the cp slices to build a cp profile. The stage is cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher result. A low result on one path does not block the other.
4. The stage does not decrease automatically. It records what the learner has attained.
5. Stage 5 requires diagnosis, the composite gate in §5.2, and assignment by a human mentor.
```

**A participant can skip multiple stages.** On 31 October 2026, a decision based on a shadow run with 55 participants who consented to tracking allowed diagnosis to raise the stage without limiting the number of stages skipped. The decision rejected the tested alternative that capped the diagnostic result at one stage above the activity result. The system calculates stages only for participants who consent to behavior tracking.

**Agency counts toward the minimum at every stage, as in `cp_assessment.compute_cp_stage`.** The previous version calculated the minimum for stages 1–4 using only the four core slices and checked `cp.agt` only for the 4→5 transition.

**Regression (31 October 2026; the production calculation did not yet implement regression notifications as of 8 December 2026).** Regression means the activity path calculates a stage below the current stage for four consecutive weekly assessments. While this continues, the participant receives a weekly message: "We see a decline in activity. Please repeat the diagnosis." The stage does not change. The messages stop when the activity result returns to the current stage. A missing activity signal does not count as regression. The decision removed the earlier rule that the bh signal could not exceed the cp profile. A person with high systematicity (bh.sys=5) and a weak worldview (cp.wld=2) receives a stage based on activity, while diagnosis remains an independent path to a higher stage.

**First stage (since 8 December 2026).** The earlier rule distinguished an administrative starting point from a confirmed current stage: `current_stage = None` until seven days of observations or a current diagnosis were available. The rule no longer applies. A participant without data receives stage 1 (Sporadic) in the same type of record as calculated stages. Under the two-path calculation, the activity path itself returns stage 1 as the scale minimum. Zero indicators in the evidence show that there were no actions. The system adds a separate "default" marker only when the calculation produces no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for RR

> **Program boundary under the active PD.FORM.003 §5:** Stage 4 marks basic completion of LR. Stage 5 marks advanced completion of LR for participants who become Proactive within the program. It also establishes readiness and eligibility for RR. The gate confirms readiness for stage 5, but only a human mentor assigns the stage (§5.1). Passing the gate does not enroll the participant in RR or start the program.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp requirements below (§12.3 no longer applies to stage assignment as of 15 October 2026; acceptance followed on 20 October 2026); (ii) the transition profile metric gate with at least medium confidence, calculated from only the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) current evidence of change at activity scale 2 or higher (PD.FORM.093 §7.2: confidence ≥ medium, and both the change and the diagnostic session occurred within the past three months).

**Cp part of the RCS gate:** For the stage 4 → 5 transition:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (a stable share of self-initiated actions)

> **Decision of 20 October 2026: The rule follows the code.** The stage confirmed by diagnosis is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`). Stage 5 therefore requires a score of 5 on all five slices. The previous rule (≥ 4 for each) was less strict than the actual behavior. The decision replaced it.
- **TTL gate:** All blocking cp slices have an assessment no more than six months old.
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate is not the enrollment gate for a specific RR program.** A Work Development program can separately require the participant to demonstrate an operational cycle in their own AI environment. They enter the environment independently, formulate a real work item and a result criterion, delegate only bounded tasks to AI, save decisions and context, verify the response independently, recover after an interruption, and present the result with evidence. This check does not contribute to `stage5_gate_status`, change `current_stage` or `attained_stage`, or make `cp.iwe` or `cp.cre` blocking slices.

```python
CORE_CP = ('rhy', 'wld', 'skl', 'int')
def cp_is_fresh(slice_code):
    slice_value = cp.get(slice_code)
    return (
        slice_value is not None
        and type(slice_value.baseline_idx) is int
        and 1 <= slice_value.baseline_idx <= 5
        and slice_value.assessed_at is not None
        and slice_value.assessed_at >= now() - interval('6 months')
        and slice_value.assessed_at <= now()
    )

core_cp_fresh = all(cp_is_fresh(slice_code) for slice_code in CORE_CP)
cp_agt = cp.get('agt')
cp_agt_fresh = cp_agt is not None and cp_is_fresh('agt')
core_cp_known_failure = any(
    cp_is_fresh(slice_code) and cp[slice_code].baseline_idx < 5
    for slice_code in CORE_CP
)
cp_agt_known_failure = cp_agt_fresh and cp_agt.baseline_idx < 5
CP_FLOOR_SLICES = CORE_CP + ('agt',)
cp_floor = (
    min(cp[slice_code].baseline_idx for slice_code in CP_FLOOR_SLICES)
    if core_cp_fresh and cp_agt_fresh else None
)
# Number of fully observed consecutive calendar days, ending today.
# Days without events are valid; ingestion gaps are not.
bh_signal_evaluable = (
    bh_observation_window_days >= 7
    and activity_hub_ingestion_complete IS TRUE
    and type(recommended_stage) is int
    and 1 <= recommended_stage <= 5
)

stage5_cp_gate_status = (
    'not_passed' if core_cp_known_failure or cp_agt_known_failure else
    'indeterminate' if not core_cp_fresh or not cp_agt_fresh else
    'passed'
)
stage5_bh_gate_status = (
    'indeterminate' if not bh_signal_evaluable else
    'passed' if recommended_stage >= 5 else
    'not_passed'
)

stage5_gate_status = (
    'not_passed' if stage5_bh_gate_status == 'not_passed'
        or stage5_cp_gate_status == 'not_passed'
        or form093_metric_gate_status == 'not_passed'
        or form093_real_change_gate_status == 'not_passed' else
    'indeterminate' if stage5_bh_gate_status == 'indeterminate'
        or stage5_cp_gate_status == 'indeterminate'
        or form093_metric_gate_status == 'indeterminate'
        or form093_real_change_gate_status == 'indeterminate' else
    'passed' if stage5_bh_gate_status == 'passed'
        and stage5_cp_gate_status == 'passed'
        and form093_metric_gate_status == 'passed'
        and form093_real_change_gate_status == 'passed' else
    'not_passed'
)
stage5_gate_passed_now = stage5_gate_status == 'passed'

if not bh_signal_evaluable or cp_floor is None:
    candidate_stage = None
    stage_evaluation_status = 'indeterminate'
else:
    # Stage 5 is assigned only by a human mentor; a passed gate without it means readiness.
    candidate_stage = 5 if stage5_gate_passed_now and stage5_assigned_by_mentor else min(recommended_stage, cp_floor, 4)
    stage_evaluation_status = 'confirmed'

current_stage = candidate_stage
attained_stage = (
    previous_attained_stage
    if candidate_stage is None
    else max(previous_attained_stage or candidate_stage, candidate_stage)
)

rr_readiness_status = (
    'ready' if current_stage == 5 and stage5_gate_passed_now else
    'revalidation_required' if attained_stage is not None and attained_stage >= 5 else
    'reassessment_required' if stage5_gate_status == 'indeterminate' else
    'not_ready'
)
rr_ready_at_start = current_stage == 5 and stage5_gate_passed_now
```

**Stage 5 assignment.** Passing the gate indicates readiness for stage 5 (`stage5_gate_status = passed`; `rr_readiness_status` remains `not_ready` until assignment). The decision of 23 December 2026 (LR.DEC.2026-12-23-01) reserved stage 5 assignment for a human mentor (`stage5_assigned_by_mentor`). Until then, the calculation returns no more than 4. The `stage5_assigned_by_mentor` input represents the mentor's record assigning stage 5 to that participant. The implementation determines where to store the record.

**Separate states.** `candidate_stage` and `current_stage` have the same value and represent the current state that fresh data confirms. If the seven-day bh window is incomplete, the telemetry has a gap, or the core cp profile is expired or incomplete, both equal `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes a failed 4→5 transition check from one the system cannot yet evaluate. `attained_stage` records the highest learner stage attained, not a qualification degree. Before the first confirmed assessment, both `previous_attained_stage` and `attained_stage` equal `None`. An expired TTL or a temporary drop can lower the current assessment or make it indeterminate, but cannot erase the historically attained stage. The LR lifecycle records four independent facts: `lr_basic_result_achieved_at` (first confirmed stage 4), `lr_advanced_result_achieved_at` (first confirmed stage 5), `lr_program_completed_at` (when the participant completes the chosen trajectory), and `lr_completion_stage ∈ {4, 5}` (stage at completion). If a participant stays in the program after stage 4, the system can record completion at stage 5. If the participant completes the program at stage 4, reaching stage 5 later records an advanced milestone without rewriting the original completion record.

When a mentor assigns stage 5 and all gate evidence is current, `rr_readiness_status = ready`. This eligibility can expire. Before the participant actually starts RR, the system rechecks the full gate, including the TTL of the blocking cp slices and whether the evidence of real change is current. Expired evidence or lower scores produce `revalidation_required`, not a retroactive stage reduction. `rr_started` remains a separate historical event. The system records it only when `rr_ready_at_start = true`.

### 5.3 Bottleneck

**The bottleneck for stages 1–4** is the cp slice with the lowest index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and Tailor use the bottleneck to focus content for the quarter. When the participant prepares for the 4→5 transition, the system shows a low `cp.agt` separately as a **transition blocker**. It does not lower a confirmed stage 4.

> **cp.iwe and cp.cre are not part of the bottleneck.** The Tailor analyzes the IWE mastery stage names (User 1–3 / Developer 1–3) separately and recommends how to develop mastery on each axis. See §6.3.

### 5.4 Informational cp slices do not block stage assignment

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, and cp.traj describe the **profile, not the stage**. They inform:
- Recommendations from the Navigator
- Content from the Tailor (cp.iwe and cp.cre → IWE mastery stage names, see §6.3)
- Channel selection (cp.auto → depth of autopilot use)

> **The IWE mastery axes (cp.iwe, cp.cre) are a special case of informational slices.** They have named stages (User 1–3 / Developer 1–3) and markers that link them to the learner stage. Together, they form a two-dimensional recommendation map for mastering the environment. The Tailor shows the map in the personal guide.

---

## 6. Use by platform roles

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and up to one follow-up question** (five required slices plus the informational `cp.iwe`; 15 November 2026).

#### User-facing text boundary — required for every interface

The diagnostician uses plain language. Do not show people internal codes or fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, program expressions, or internal labels such as TTL, CAT, and RCS. Use these only to calculate and record the result.

- Ask questions **one at a time**. Do not show the full survey, all rubrics, or an instruction to "add an artifact to every score" in advance.
- Before the first question, say: "I will ask six short questions, one at a time, and sometimes one follow-up question. Choose the closest option. If none fits or you are not sure which to pick, answer in your own words. Here, practice means taking a specific step to develop yourself: planning, keeping records, applying a method you chose, or reviewing the result. A review is a quick check of what worked and what to change."
- Use numbers 1–5 only to make the options for the current question easy to select. After the person answers, acknowledge the answer in plain language instead of repeating the slice code.
- Replace "artifact" in user-facing text with a concrete example: a Time Accounting record, a weekly review, a decision review, or a completed piece of work.
- Call `bottleneck` a "growth priority" or "what is holding you back most from reaching the next stage."
- Say that the result is saved "in your IWE development profile." Do not show the technical name of the data store.
- Explain the reassessment interval like this: "We usually repeat the assessment no more than once every seven days so that a passing mood does not skew the result." Do not use the word "cooldown."
- If the previous assessment date is unavailable, do not burden the person with a long warning about the technical check. Ask one short question: "Have you taken this assessment in the past seven days?" If yes, show the current result and suggest coming back later. If no, continue.
- Ask everyone the initiative question (`cp.agt`). Agency counts toward the minimum at every stage. This decision supersedes the earlier rule that the question applies only to the 4→5 transition.
- Check question wording against the registry of concepts and kinds. A task or situation is not a system. Do not attribute actions to principles or rules. List only items of the same kind together.

> **CAT principle (Computerized Adaptive Testing):** Start at the **middle stage (stage 3)**, not stage 1. Do not make experienced people start from scratch. It creates friction and yields no information. A score of ≥ 3 skips Phase 2. A score of ≤ 2 triggers a bottleneck follow-up in Phase 2.
>
> **Two modes:** Platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons, 1–5). Coaching mode (a human coach) uses open-ended questions.

**Phase 1. Initial assessment** (six questions: five required slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 benchmark) | Rubric 1–5 |
|---------|--------------------------------|-------------|
| **cp.rhy** | "How regularly do you set aside time for self-development and keep a record of the result?" | 1: I practice sporadically; 2: I return to it from time to time, without a schedule; 3: I practice every week and log the time I spend; 4: I practice on most days and review my results regularly; 5: I practice every day and miss no more than one or two days a month |
| **cp.wld** | "What do you rely on when you make an important decision?" | 1: mostly my first instinct; 2: I try different options without a consistent approach; 3: I deliberately draw on my principles; 4: I make my views on life explicit and find the best methods that fit them; 5: I break the decision down into steps and check it against my principles. I change the principle and methods if experience shows that they do not work |
| **cp.skl** | "How do you choose and apply a self-development method to a real task?" | 1: I act on autopilot; 2: I think about how to proceed but do not settle on an answer; 3: I follow an existing instruction, method, or algorithm; 4: I choose from several methods and adapt the one I choose to the situation; 5: I create or improve methods and test whether they work better in practice |
| **cp.int** | "How do you make sense of a complex situation that involves several people or systems?" | 1: I do not use any particular method yet; 2: I know some of the concepts but do not apply them; 3: I identify the participants, their roles, and their boundaries; 4: I explain how the goals, constraints, and interactions fit together; 5: I use this approach in every unfamiliar situation at work and in life |
| **cp.agt** | "What share of your tasks in the past month did you start on your own initiative?" | 1: I have not thought about it; 2: other people assign nearly all my tasks, and I only occasionally start one myself; 3: I start about half; 4: I start most of them; 5: I start nearly all of them (more than 80%) |

A single file, PD.FORM.089-survey.yaml, holds the plain-language questions and options based on these rubrics. The learning context service runs the survey from a snapshot of this file. The bot, website, and VS Code display the service response. Until the bot and the `/diagnose` skill switch to the service, they keep local copies. When a question changes, update the file and both copies.

**Survey version.** A score of 5 describes the level of the characteristic itself. Five answers to main questions and two answers to follow-up questions (`cp.int`, `cp.agt`) changed. Helping and influencing others are measures of reach (§13.1, general rule 3). For stage 5, confirm reach separately (§5.2, condition iii). Record answers to the revised questions with version `v6.2` and earlier answers with `v5.0`. Do not recalculate earlier values. Each assessment remains based on the survey version that produced the answer. This change did not affect the baseline index rubrics in §4. Evidence of passing on a method at index 5 still demonstrates command of the method, but it is not a requirement for that survey answer.

**Version `v6.3` (after a trial on the website).** This version revises the question about rhythm and the answers about decisions (3–5), choice of method (1–3), systems thinking (5), initiative (1–2), and the work environment (1, 5). It also revises the fifth answer to the follow-up about responsibility. Following an existing instruction now scores 3 instead of 2, so some people score higher on `cp.skl` than before. Results from `v6.2` remain valid. Do not ask people to retake the survey because of the wording changes.

If all four scores are ≥ 3, skip Phase 2.

Assess `cp.skl` with a separate question. Rhythm and mastery may correlate, but neither slice determines the other. Ask everyone about `cp.agt` (decision of 20 October 2026). `bh.agn` remains an independent behavioral signal.

**Phase 2. Bottleneck follow-up** (1–2 questions, only if a candidate scores < 3)

The follow-up answer replaces the slice score, up to a maximum of 4. It measures a related attribute: for `cp.agt`, it measures responsibility for the outcome, not the share of self-initiated tasks. Only the main question can yield a 5.

| cp slice | Follow-up question |
|---------|-------------------|
| **cp.rhy bottleneck** | "After a long break, such as illness or an unusually busy period, how long does it take you to get back into your routine?" |
| **cp.skl bottleneck** | "Show me the last time you used a method. What task were you working on, why did you choose that method, and what changed?" |
| **cp.wld bottleneck** | "Have you ever had to explain an important decision to someone else? Did you describe what happened or explain how you chose which role to take?" |
| **cp.int bottleneck** | "Can you show me something you made where you used systems language, such as role, boundary, or interface?" |

**Phase 3. Cross-check independent bh signals** (0 questions; automatic in platform mode)

The diagnostician requests bh data from the Attestor (DP.ROLE.041). `bh.*` does not overwrite `cp.*` or substitute for an answer. Agreement raises confidence. A discrepancy triggers a follow-up question or an artifact audit. Until a significant discrepancy is resolved, the assessment stays `indeterminate` rather than increasing automatically.

| bh signal | Cross-check against | Rule |
|-----------|-----------------|---------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time spent is a reason to check rhythm and mastery of the method, not proof of their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps support or contradict the person's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | These are independent measures of agency. Do not equate the codes or copy values automatically |

> **Coaching alternative (without Activity Hub):** An artifact audit provides evidence for judging confidence. It can use Git repositories, week-close and day-close records, speech analysis, and work product contexts. It does not generate `cp.*` automatically or replace a diagnostic question.

**Result calculation:**

```python
core_cp_fresh = all(cp_is_fresh(slice_code) for slice_code in CORE_CP)
cp_agt = cp.get('agt')
cp_agt_fresh = cp_agt is not None and cp_is_fresh('agt')
CP_FLOOR_SLICES = CORE_CP + ('agt',)
cp_floor = (
    min(cp[slice_code].baseline_idx for slice_code in CP_FLOOR_SLICES)
    if core_cp_fresh and cp_agt_fresh else None
)
# Pilot decision on 20 October 2026: cp.agt counts toward the minimum at every stage. Stage 5 requires a 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre inform recommendations. They do not block a stage.
# current_stage comes from the full calculation in §5.2. With a current gate,
# mentor-assigned stage 5 gives "Developer-3". An expired profile gets no false current label.
iwe_profile_stage = current_stage
iwe_master_stage = (
    'reassessment_required' if iwe_profile_stage is None
    else iwe_master_stage_label(iwe_profile_stage)
)
(expected_iwe, expected_cre) = (
    (None, None) if iwe_profile_stage is None
    else expected_profile(iwe_profile_stage)
)
iwe_fact_vs_expected = (cp.iwe, expected_iwe)
cre_fact_vs_expected = (cp.cre, expected_cre)

# Programme stage by the admission table below, not "stage N → S N".
programme_stage = (
    "reassessment_required" if skip_to_stage is None
    else ADMISSION_TABLE[skip_to_stage]   # 1 → S0 (or S1), 2 → S1, 3 → S2, 4 → S3 or Work Development
)
# Runtime field recommended_stream keeps the code S{skip_to_stage} (S1..S4): it is a storage
# code, not a programme stage; screens show programme_stage.
```

**Admission table: learner stage → program phase** (Personal Development (LR) practicum README, "Defense Checklist" section; 15 November 2026). Calculating the stage and admitting someone to a program phase are separate decisions. The table only maps an already calculated stage to a phase.

| Stage | Program phase | Transition the phase prepares for |
|---|---|---|
| 1 Sporadic | S0 "Rhythmicity" (stage 1 also allows entry to S1) | 1 → 2 |
| 2 Practitioner | S1 "Composure" | 1–2 → 3 |
| 3 Systematic | S2 "Agency" | 3 → 4 |
| 4 Disciplined | S3 "Systemic Practice" or direct entry to Work Development (RR). Decide after a consultation in IWE or with a mentor | 4 → 5 |
| 5 Proactive | Work Development | — |

The previous formula, "stage N → stream S N," moved participants one phase too far and pointed to a nonexistent phase S4. It no longer applies.

**Worker qualification and above.** Stages 1–5 and phases S0–S3 apply only to the learner role (PD.FORM.105 §2). For people with a Worker qualification or above, the assessment therefore gives two separate answers:

1. **Program by qualification** — based on the qualification, not the assessment (PD.FORM.105 §3, §5): Worker, Strategist, Specialist, and Applied Practitioner → Work Development; Master → Research Development (IR) or another round of Work Development; Reformer → Research Development or the Enlightenment Program; Change Agent (a revolutionary, called "Revolutionary" or "Public Figure" in some records) → the Enlightenment Program.
2. **Learner role** — based on the assessment: scores of 5 across the board or confirmed stage 5 → no gaps and no further phases to complete; stage 4 → S3 is also available, and a consultation in IWE or with a mentor helps decide whether it is needed; stages 1–3 → report the stage and weakest slice, and recommend a Personal Development phase from the table above as an additional option.

Tell qualified participants directly that the assessment measures the learner role: their ability to develop themselves and their AI environment. It neither changes nor confirms their qualification. Do not show them the note about signs of stage 5. If qualification data is unavailable, report the result as for a learner.

This section determines placement within the basic LR streams. Stage 5 is first confirmed through the full gate in §5.2 and assignment by a human mentor. It can be reached through the advanced LR trajectory. When the full gate is current and stage 5 is assigned, `rr_readiness_status = ready`. Record the handoff to RR and its start separately. A cp profile alone cannot assign stage 5 without the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` for all five required slices (the four core slices plus `cp.agt`), regardless of the current assessment. This rule took effect on 20 October 2026. Previously, `cp.agt` applied only to the 4→5 transition. An expired core profile yields `stage_evaluation_status = indeterminate` rather than lowering `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum interval between assessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than seven days old, show the current result and suggest coming back after the interval. Do not force a reassessment. In user-facing text, use the explanation above, not the word "cooldown."
- For stage 4 and above: `bottleneck_slice = None`. When all five required slices (including `cp.agt`) are ≥ 4, the difference between them is small and the bottleneck no longer guides action. There is no separate transition blocker for `cp.agt`: agency counts toward the overall minimum. The old runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: six months, unchanged.

**Internal diagnostician output** (do not show it to the person as written):

```
Stage: 3 (Systematic) → program phase: S2 "Agency" (recommended_stream: S3 — internal code)
Skip: start at stage 3 (skip_to_stage=3, not necessarily at S1)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
Gate 4→5: cp.agt=3 (does not yet apply at stage 3)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE mastery stage at stage 3: "User-3 + Developer-1" (the name depends on the stage, §6.3)
Actual vs expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — recommend that the Tailor suggest getting started with creation (cp.cre 0→1)
Assessment source: dialogue + independent_bh_cross_check
valid_until: 2026-11-17
Gap to stage 4: improve cp.skl (Self-Development Methods, baseline 2→3)
```

**User-facing output:**

```text
Your current stage is Systematic (3 out of 5).

Strengths: [1–2 points in plain language].
Growth priority: [one clear point without an internal code].
Recommended action: [one specific action].

I saved the result in your IWE development profile. It is usually best to wait at least seven days before taking the assessment again.
```

### 6.2 Navigator (MIM.R.007)

The navigator uses the bottleneck to set the quarterly focus. The goal is to raise the baseline index of the bottleneck cp slice by one point.

### 6.3 Tailor (MIM.SOP.001)

- Quarterly content focuses on the bottleneck in one of the four core cp slices: cp.rhy, cp.wld, cp.skl, cp.int.
- When preparing for 4→5, `cp.agt < 4` prompts a separate recommendation about agency. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel: the degree of reliance on autopilot guides the choice of content.
- cp.int: the 3→4 transition expands potential through M4 in LR. The 4→5 transition continues along the advanced LR trajectory and builds readiness for RR.

**The IWE mastery stage depends on the learner stage, not the cp index.** Source of truth:

| Learner stage | IWE mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (concurrent during the transition) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintained) | 2 |
| 5 Proactive | **Developer-3** | 3+ (passed on to others) | 3 |

**Ladder principle:** At stages 1–2, the person learns to use the environment, with management as the primary axis. Stage 3 marks a shift: the person reaches User-3 and starts Developer-1 at the same time. At stages 4–5, creation becomes the primary axis (Developer-2 → Developer-3). The person maintains their ability to use the environment at level 3 or above.

**What the tailor shows in the personal guide** (the "IWE Mastery Stage" section):
- The current mastery stage name, based on the learner stage in the table above.
- The actual cp.iwe and cp.cre values from the diagnostician.
- The gap between actual and expected values. If either cp.iwe or cp.cre falls short, highlight what to improve.

**Tailor recommendation logic:**

1. If actual cp.iwe is below the expected value for the stage, recommend content on mastering rituals (Day Open/Close, Week Close, routing).
2. If cp.cre = 0 at stage 3 or above, recommend introductory environment customization (settings, first pack sections, extension files) as a way into the Developer-1 role.
3. If cp.cre is below expectations at stages 4–5, recommend more advanced creation topics (pack domains, MCP tools, extensions).
4. If the profile meets or exceeds expectations, recommend content for the next mastery stage or content that broadens foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block a learner stage.** They inform recommendations. The dual RCS gate determines stages 1–4 (§5.1). Stage 5 also requires the full Proactive gate (§5.2) and assignment by a human mentor, regardless of whether RR has started.

### 6.4 Orchestrator

The orchestrator sees the full cp profile and bh metrics (§12). Triggers for adjusting the day:
- A sharp deviation in bh.sys from the norm → take protective action to restore rhythm.
- A bh.stb signal (maximum gap) → suggest a short session to resume practice.

---

## 7. Links to other formalizations

| Item | Link to RCS |
|---------|-------------|
| **PD.FORM.088** (Human Potential) | The four levels of each cp slice follow §2 |
| **PD.FORM.080** (Stage × Direction Matrix) | The two lines in §3.1 are the source of the core cp slices. §7.1 defines the full gate for the 4→5 transition |
| **PD.FORM.087** (Creator Role Trajectory Model) | cp.agt contributes to the stage 5 Proactive gate |
| **PD.FORM.003** (Learner Stages) | Describes the stages and the boundary between programs: stage 4 completes basic LR; stage 5 completes advanced LR and establishes readiness for RR. Starting RR is a separate event |
| **PD.FORM.093** (Proactive Profile) | Defines the characteristic metric gate and the real-change gate for stage 5 and RR readiness |
| **PD.FORM.001** (Two Objects of Development) | cp.wld/cp.int = worldview; cp.rhy/cp.skl/cp.iwe = mastery |
| **D.139, D.140, D.141** | Prerequisite distinctions: system, characteristic, and role |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs cp.auto) |

---

## 8. Current version limitations (known gaps)

1. **cp rubric calibration.** The baseline index rubrics need validation in pilot trials, especially at the idx 3↔4 and 4↔5 boundaries. Status: **pending v5** (pilot trials, summer 2026).
2. **cp.knw (Systems Knowledge).** The rubrics provide a minimal, domain-independent version. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the design of Work Development.
3. **cp.agt measurement.** `wp_created` has no `initiator` field. The MVP treats all wp_created events as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl without actual_hours data.** The actual time field for wp_completed is pending an Activity Hub update. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **cp slice TTL is not automatic.** The diagnostician must check the date of the last assessment manually. An automatic TTL trigger is pending.
6. **cp.auto and cp.exo are hard to distinguish.** In a real assessment conversation, the line between autopilot and exoskeleton is blurred. The MVP uses this question to distinguish them: "Can you explain it without saying 'AI suggested it'?"
7. **Downstream calculations have not migrated to v5.0.1.** The current code still uses the previous cp confirmation and routing rules. The migration must cover `current_stage = NULL` until there is a full week of bh observations and a current core cp profile; `activity_domain` as the source for practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` until first confirmation. Until a separate migration and consumer verification are complete, this version remains a normative draft. It does not claim to implement automatic stage assignment or RR readiness under the new gate.

---

## 9. Roadmap

| Iteration | Scope | Status |
|----------|-----------|--------|
| v0 | Structure, seven cp slices, groups of four, stage rule | ✅ done (21 April 2026) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, M4 | ✅ done (21 April 2026) |
| v2 | Rubrics for M3, IT, A; diagnostician measurement algorithm | ✅ done (4 May 2026) |
| v3 | MVP bh model (five characteristics): §12 and minimum requirements matrix. stage_config.py. Pilot trials | ✅ done (14 May 2026) |
| v4 | Race Car Ontology in §1; 13 cp slices in §2 and §4; seven bh characteristics in §12 (bh.stb and bh.scl); dual gate in §5; K2/K4/Z2/Z4 fixes | ✅ done (15 May 2026) |
| v4.1 | bh.inv self-report source extension: four source values for slot_logged | ✅ done (15 May 2026) |
| v4.2 | Updated §6.1: CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, and the formula for cp_confirmed_stage + skip_to_stage + recommended_stream. Implementation: DP.ROLE.042 | ✅ done (16 May 2026) |
| **v5.0** | cp.iwe moved from required to informational (§2, §5.1–5.4, §6.1, §6.3). Added IWE mastery stage names on two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Added links to learner stages as expectations for recommendations. The tailor gets a two-dimensional map of IWE mastery to guide recommendations. **Breaking change:** The required core array for stages 1–4 shrank to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt is a conditional fifth slice only for the 4→5 transition. The downstream stage_evaluator is unaffected because it uses bh, not cp | ✅ done (17 May 2026) |
| **v5.0.1 (for accounts with no stage log entry)** | Aligned the boundary between programs with PD.FORM.003. Stage 5 can complete the advanced LR trajectory and establishes readiness for RR, but does not start RR. The 4→5 transition has a separate gate with no alternate route to stage 5. Added PD.FORM.093 checks | Formalization complete (25 August 2026). Applies to accounts with no stage log entry (§13.6) |
| **v5.0.2 (user-facing language)** | Defined the browser assessment's display boundary: one question at a time, with no `cp.*`, `bottleneck`, TTL, or table names. The rubrics describe observable behavior. The reassessment explanation avoids "cooldown." The new anchors may shift self-ratings compared with the earlier terse wording. Check comparability at the next validation and recalibrate thresholds if needed | Formalization complete (26 September 2026, live acceptance). Formula and thresholds unchanged |
| **v6.0 (§13; header version since 31 October 2026)** | Combines the bh/cp catalog with four PD.FORM.093 characteristics in one catalog of nine. Rollout decision of 15 October 2026: five personal characteristics are included, four determine admission, environment capability is in phase 2, and three characteristics are auxiliary. The consistent profile rule replaces the minimum rule for stage assignment | Formalization complete (13 September 2026); in production calculations since 15 October 2026, `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: six questions, with `cp.agt` for everyone. This resolves the discrepancy with the 20 October 2026 decision in §2, §4, and §6.1. Survey questions use plain language and follow the registry of concepts and kinds. The learner-stage-to-program-phase admission table replaces "stage N → stream S N." Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization complete; in the bot and service since 15 November 2026 (#442 and activity-hub#13 merged) |
| **v6.0.2 (15 November 2026)** | §6.1: for Worker qualification and above, report the program by qualification and the learner role result separately. Stage 4 allows S3 or direct entry to Work Development after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization complete; implementation awaits merge |
| **v6.0.3 (21 November 2026)** | §13.1: general measurement rules for bearer, "no data," reach, the pack, and the Scale Specification. §13.1.2: four distinct objects of agency instead of the 13 September 2026 consolidation, the person's share of the decision, and cross-checking against PD.FORM.113. §13.1.3: quality of evidence and conversation traces. §13.2: states what the sources actually support for agency, maturity, systemic practice, productivity, resource capacity, and stress resilience. Flags discrepancies in `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ done (21 November 2026) |
| **v6.0.4 (21 November 2026)** | §13 heading no longer specifies a characteristic count. Added §13.1.7 and a curiosity catalog row. The name was set on 21 November 2026. Curiosity does not count toward the stage calculation or graduate profile, per decisions on 20 November 2026 and 21 November 2026. §13.1.5: environment capability scores 3–5 depend on environment functions, and the bearer is the pair. General rules clarify the bearer and how the Scale Specification treats an accepted agent suggestion. Potential follows the decision of 20 November 2026, item 13 (§13.1, §13.7 item 2). Clarified the 4→5 gate (item 3). Code and thresholds unchanged | ✅ done (21 November 2026) |
| **v6.1 (8 December 2026)** | Enabled §5.1 in production calculations. Do not assign a stage to people with Worker qualification or above. With no data, assign stage 1. The distinction between administrative starting stage and current stage no longer applies. Do not tell participants about the first assignment. §12.2: task answers and learning system tables count toward practice days and methodical practice |
| **v6.1-draft (31 October 2026)** | §5.1: two independent paths replace the dual gate for assigning stages 1–4 (activity and assessment; use the higher result). The assigned stage does not decrease. A drop in the measured result triggers a message once a week. Stage 5 is available only through assessment. New §13.3b, "Activity Path" (composure, agency, clarity). A shadow run on 31 October 2026 included 55 consenting participants. The activity-hub branch has code behind a feature flag. It is not merged into main or enabled | ⏳ pending activation |
| **v6.2 (20 December 2026)** | §6.1: a score of 5 on five main questions and two follow-up questions describes the level of the characteristic, not its reach. A follow-up answer scores at most 4. The system records the survey version with the answer. The "Collection Method" row for `cp.agt` in §4 now matches |
| **survey v6.3 (26 December 2026)** | §6.1: revised questions and answers after a website trial. Following an existing instruction scores 3 on `cp.skl`. Calculation model and thresholds unchanged |
| v5.1 | Domain-specific cp.knw rubrics; automatic TTL for cp slices; bh.scl with actual_hours; cp.agt with the initiator field | ⏳ pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage × Direction Matrix (§3.1: two lines; §7.1: full gate for the 4→5 transition)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — LR→RR Transition Profile: Characteristics and Real Change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (worldview and mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: owns the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — the third, broader formalization of agency (§13.1.2); cross-check pending
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr) by qualification degree. Family A refers to the previous list of characteristics. The cascade map in §13.7, item 8, tracks the update
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics derived from Activity Hub events provide an automatic signal for the Attestor. The signal does not replace the diagnostician or generate cp values. The result for stages 1–4 always requires the combination described in §5.1.
>
> **Codes:** `bh.` = behavior (behavioral metrics from events). `cp.` = capacity (potential assessed through the diagnostician's rubrics). Old codes S/T/M/W/A → bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Indicator |
|-----|----------------|-----|-----|------------|
| **bh.sys** | Consistency | Mastery | Required | `self_dev_days_per_week` — average days per week over a rolling window |
| **bh.inv** | Time Investment | Mastery | Required | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | Compensatory | `methodical_events_per_month` — applications of methods, measured in events per month |
| **bh.awr** | Awareness | Worldview | Primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | Primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Scale of Activity | Mastery | Informational | `scale_score` — work products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | Gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Type distinctions.** "Required" means a zero blocks the stage. "Compensatory" means a low value does not block the stage if another value compensates for it. "Primary" means the highest weight on the worldview axis. "Gate" means an additional threshold in the stage calculation.

### 12.2 Indicators and rubrics

#### bh.sys — Consistency

**Meaning:** Regularity of self-development specifically. `git_commit`, `wp_created`, and `coding_time` represent work activity and do not count.

**Window rule:** The window grows with the stage. The Proactive stage uses 24 weeks to establish long-term stability.

**Set of substantive events `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

This set classifies events by meaning. Count practice days separately using the rule below. Exclude day opening and closing markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) from the count of confirmed learning and practice days. Count substantive activity on the same day if a separate confirmed event records it.

**Only source of `practice_day` for `bh.sys` and `bh.stb`:** A confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date only once, regardless of the number of events. This implements D.146 and aligns with Event Model PD.FORM.095: a marker can accompany practice but cannot replace it.

| Index | Equivalent stage | Threshold, days/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **6.7 days per week over 24 weeks gives a threshold of 161 practice days.** A 168-day window allows up to seven days without practice.

#### bh.inv — Time Investment

**Sources (K4 fix):** Only `slot_logged.hours` + `lesson_completed.duration_minutes/60`.

> **K4:** Exclude `coding_time` (WakaTime) because it includes all repositories, including work repositories. Use only events specific to learning. The norms account for undercounting in these sources.

**K4 extension (15 May 2026):** `slot_logged` accepts the following `payload.source` values:
- `active` — manual entry through `/slot N` after actual practice
- `self_report_backfill` — one-time onboarding entry of average time for a previous period
- `self_report_daily` — response to a Day Close prompt if the day has no logged slot time
- `self_report_weekly` — response to a Week Close prompt to capture time not yet reported

All four sources count equally toward bh.inv. `coding_time` remains excluded because it measures time across all repositories without identifying learning. Self-reports are acceptable because the person reports the time explicitly and deliberately.

**bh.sys and bh.stb do not include self-reported events or ritual markers.** Use only confirmed domain activity under the `practice_day` rule above. Self-reports confirm time, not regularity. Using the same entry for both would inflate both indicators.

**Editing history:** Run UPDATE on `payload.hours` in the existing event (overwrite in the MVP). Corrective events in an immutable event log remain in the backlog if an audit trail becomes necessary.

| Index | Equivalent stage | Threshold, hours/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Indicator:** Count events over 30 days: `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. On 8 December 2026, the pilot decided to include task answers and completed tables in the learning system. Count the submission, not its text.

| Index | Range |
|--------|----------|
| **0** | 0 |
| **1** | 1–3/month |
| **2** | 4–10/month |
| **3** | 11–25/month |
| **4** | 26–50/month |
| **5** | > 50/month |

#### bh.awr — Awareness (worldview score)

**Window:** 30 days (Z4, explicitly set in `AWR_WINDOW_DAYS = 30`).

**Indicator:** Weighted sum of reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|--------|----------------------|
| **0** | No reflections |
| **1** | Isolated reflections |
| **2** | Starts to see patterns. Uses systems language occasionally |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes roles and methods |
| **4** | Uses clear systems language. Sees themselves as an actor in systems |
| **5** | Helps others develop a systems perspective |

#### bh.agn — Agency

**Indicator:** Weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|--------|----------------------|
| **0** | No initiated actions |
| **1** | 1–2 self-initiated actions per month |
| **2** | Several self-initiated actions and at least one independent work product |
| **3** | About 50% of tasks come from personal goals. One or two active work products |
| **4** | Several independent work products. Acts under uncertainty |
| **5** | Sets the agenda for their immediate circle |

**Discrepancy with §13.1.2 (21 November 2026).** Events do not identify the initiator (§12.5, item 1: all `wp_created` events count as self-initiated). The rubric therefore confirms neither initiative nor the person's share of the decision. The current index measures the volume of work product and Strategizing events. Level 5 measures reach (§13.1, general rule 3). Keep the rubric until it can be replaced in line with the Scale Specification, after adding the initiator attribute and calibrating the measure.

#### bh.scl — Scale of Activity

**Indicator:** Sum `actual_hours` from wp_completed over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl must measure actual time spent on a work product (actual_hours from the wp_completed payload), not the budget declared when the work product was created. If the event lacks `actual_hours`, use a fixed weight as an approximation. Adding the field is pending.

**Informational characteristic** — does not block a stage in the current MVP. The navigator uses it to assess learners' scale of activity at stage 3 and above.

#### bh.stb — Stability

**Indicator:** Longest gap without a confirmed `practice_day`, in days, during the stage's measurement window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency (how many days out of seven). bh.stb measures the longest gap. Both matter: a high bh.sys with a three-week break still means low bh.stb.

**bh.stb normalization:**

| bh.stb index | Longest gap | Equivalent stage |
|:---:|:---:|:---:|
| **5** | ≤ 1 day | Proactive |
| **4** | 2–3 days | Disciplined |
| **3** | 4–7 days | Systematic |
| **2** | 8–14 days | Practitioner |
| **1** | 15–30 days | Sporadic |
| **0** | > 30 days | — |

**STB_GATE** (minimum bh.stb for a stage): stage 2 ≥ 1, stage 3 ≥ 2, stage 4 ≥ 3, stage 5 ≥ 4.

### 12.3 Stage minimum requirements matrix

> **This matrix stopped determining stage assignments on 15 October 2026.** The production calculation (`stage_evaluator`) determines the stage under §13.3 (`derive_stage_v6`). It calculates the matrix below only for v5/v6 comparison (`evidence.v5_computed_for_comparison`) and as a rollback source. Cumulative hours do not act as a hard gate. Hours inform recommendations until an indicator shows whether Time Accounting is connected. The model owner accepted this on 20 October 2026.

| Characteristic | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **bh.sys** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **bh.inv** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **Cumulative hours** (hard gate) | — | ≥ 20 h | ≥ 48 h | ≥ 120 h | ≥ 161 h |
| **bh.met** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.awr** | — | — | ≥ 2 | ≥ 3 | ≥ 4 |
| **bh.agn** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.stb** (gate) | — | ≥ 1 | ≥ 2 | ≥ 3 | ≥ 4 |

> **bh.met ≥ 4 for stage 5.** The previous threshold of ≥ 3 was too low for someone at the Proactive stage who formalizes knowledge daily.

**Normalization: bh.sys / bh.inv** — check multiple windows and use the highest index whose threshold is met:

| Index | bh.sys: window | bh.sys: threshold | bh.inv: window | bh.inv: threshold |
|:---:|:---:|:---:|:---:|:---:|
| **5** | 24 weeks | ≥ 6.7 | 24 weeks | ≥ 10.0 |
| **4** | 12 weeks | ≥ 6.0 | 12 weeks | ≥ 10.0 |
| **3** | 8 weeks | ≥ 5.0 | 8 weeks | ≥ 6.0 |
| **2** | 4 weeks | ≥ 3.0 | 4 weeks | ≥ 4.0 |
| **1** | 1 week | ≥ 1.0 | 1 week | ≥ 0.5 |

**Normalization: bh.met, bh.awr, bh.agn** (weighted sum → index):

| Index | bh.met: events/month | bh.awr: weighted | bh.agn: weighted |
|:---:|:---:|:---:|:---:|
| **5** | > 50 | > 50 | > 30 |
| **4** | 26–50 | 29–50 | 18–30 |
| **3** | 11–25 | 13–28 | 9–17 |
| **2** | 4–10 | 5–12 | 4–8 |
| **1** | 1–3 | 1–4 | 1–3 |
| **0** | 0 | 0 | 0 |

**Calculation algorithm** (this section is the source; `stage_config.py::compute_stage_mvp` mirrors it):

```
compute_stage_mvp(s, t, m, w, a, total_hours, stb) → recommended_stage ∈ {1..5}

  s=bh.sys, t=bh.inv, m=bh.met, w=bh.awr, a=bh.agn — indices 0–5.
  total_hours — cumulative hours (only slot_logged + lesson_completed, K4).
  stb=bh.stb — stability index (max-gap).

  Gates, in order:
  1. Required: s==0 or t==0 → stage 1
  2. Minimum requirements matrix (above): all 5 bh values ≥ minimums → bh candidate
  3. Cumulative hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment becomes available only after a full week of bh observations. With a current profile for all five required slices, it equals `min(recommended_stage, cp_floor)` (§5.1). A value of 5 means only `stage5_bh_gate_status = passed`. Stage 5 also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, and `form093_real_change_gate_status = passed` (§5.2), plus assignment by a human mentor. Without the mentor's assignment, the calculation gives at most 4. Check the actual start of RR separately.

### 12.3a Target rhythm by stage (Navigator)

The navigator shows the pilot this guidance as "target rhythm for stage N":

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Start practicing |
| 2 Practitioner | 4 | Build regularity |
| 3 Systematic | 6 | Master methods |
| 4 Disciplined | 10 | Sustain practice |
| 5 Proactive | 10 | Meet the full norm |

These values are **rhythm targets** for notifications and guides, not bh.inv thresholds (see §12.2). The bot notification for a stage transition includes the corresponding value.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **single source of truth** for Attestor norms. The implementation in `stage_config.py` is a technical mirror. Version v5.0.1 aligns the stage 4 norm with PD.FORM.001/.003 at 10 hours per week and 120 cumulative hours. The current runtime still mirrors the old values of eight hours per week and 96 cumulative hours. This remains a known migration gap until a separate code commit and regression check. Do not assume the runtime applies the new norm.

| Norm | Pack source | Code mirror |
|---|---|---|
| Measurement windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Cumulative hours (CUMULATIVE_HOURS_GATE) | §12.3 matrix, "Cumulative hours" row | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb section | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr, "Window: 30 days" | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| W_WEIGHTS / A_WEIGHTS weights | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** Update the norm here first in a pack commit. Then mirror it in `stage_config.py` in a code commit that links to the pack commit. Reverse the order (code → pack) only to mirror formula bug fixes, not to change values.

### 12.4 Cross-checking bh. ↔ cp. (§4)

| bh characteristic | cp slices for independent cross-check | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare frequency with the person's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time spent is a reason to check rhythm and mastery of the method, but proves neither |
| bh.met | cp.iwe + cp.knw | Compare the number of methodical events with the quality of IWE management and knowledge |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for checking worldview and thinking |
| bh.agn | cp.agt | Compare the volume of events with the person's estimate of the share of self-initiated actions. Neither measures the person's share of the decision (§13.1.2, clarified on 21 November 2026). Follow up on discrepancies |
| bh.scl | cp.agt + cp.traj | Work product scale provides evidence for questions about agency and trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person restores their rhythm |

No row defines a `bh → cp` assignment. Agreement raises confidence. A significant discrepancy leads to a follow-up question, an artifact audit, or an `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn without initiator.** `wp_created` has no `initiator` field. The MVP treats all wp_created events as self-initiated.
2. **WakaTime is excluded from bh.inv.** It covers all repositories. To measure bh.inv accurately, use slot_logged (the four source values: active and self_report_*) plus lesson_completed.
3. **rcs-collector does not implement bh.stb.** stage_evaluator.py has no max_gap query. The query is pending.
4. **bh.scl has no actual_hours.** It uses a fixed weight instead of actual time. Adding the field is pending.
5. **cp slice TTL is not automatic.** The diagnostician checks it manually. An automatic trigger is pending.
6. **The runtime does not implement the separate stage 5 gate.** Do not treat the current calculations as an implementation of §5.2 until a separate migration and regression verification confirm fail-closed behavior.

## 13. v6.0 model — consistent characteristic profile

> **Status:** `draft`, `implementation_status: partial`. The §13.3 formula and the four characteristics that determine admission (§13.1) went live on 15 October 2026. The two-path rule in §5.1 went live on 8 December 2026. Environment capability (phase 2) and time spent on new activities as a stage requirement (§13.3a) are not enabled. This model is versioned alongside §1–12 (v5.0.1). Sections 1–12 apply to accounts with no stage log entry (§13.6). Each rule lists its own status.

### 13.1 Catalog of characteristics

The table lists the characteristics on the mastery axis. The catalog includes curiosity as of 21 November 2026. Its composition is not a model invariant: the pilot can add or change characteristics. Each characteristic has aspects. An aspect clarifies a characteristic rather than adding an independent counter. The rule is “one indicator, one home.”

| Characteristic | canonical_id | Definition (one line) | Kind (personal/environmental) | Status in production calculation |
|---|---|---|---|---|
| Composure | `sobrannost` | Keeps attention and work on the chosen focus and returns to it after a distraction, within a slot and across a day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | Personal | In the profile; counts toward the stage minimum |
| Agency | `agentnost` | Sets the direction of activity, makes decisions, and initiates changes with their consequences in mind | Personal | In the profile; counts toward the stage minimum |
| Worldview maturity | `zrelost` | Shows how well-developed a person's views of themselves, the world, and development are through the reasons they give for decisions | Personal | In the profile; counts toward the stage minimum |
| Systemic thinking | `sistemnost` | Uses system descriptions to examine and change the objects of activity | Personal | In the profile; counts toward the stage minimum |
| Tool readiness | `osnashchennost` | The availability, suitability, and working condition of the tools needed for the activity | Environmental | In the catalog; phase 2, no source yet |
| Clarity | `yasnost` | Integrates worldview and systems thinking into a working artifact rather than repeating terminology | Personal, gate in `PD.FORM.093` | In the profile; does not count toward the stage minimum (clarity bridge, decision of 15 October 2026) |
| Productivity | `produktivnost` | Value produced per unit of time | Personal, supporting in `PD.FORM.093` | In the catalog; not used in the calculation |
| Resourcefulness | `resursnost` | Ability to mobilize available resources for an activity | Personal, supporting in `PD.FORM.093` | In the catalog; not used in the calculation |
| Curiosity | `lyuboznatelnost` | A persistent drive to understand unfamiliar things, seek out new topics, and ask questions without an external prompt, treating what is unfamiliar as material to explore rather than as a threat (scale specification, §11.1, option A selected on 20 November 2026; the pilot chose the name on 21 November 2026; see §13.1.7) | Personal | In the catalog; not used in the stage calculation or the graduate profile in `PD.FORM.093`; no source |
| Stress resilience | `stressoustoychivost` | Returns to a working state after an emotional disruption. For the measure and its boundaries, see `PD.FORM.093`, card 8, §3.2 (clarified on 21 November 2026; previously, “withstands pressure without disrupting practice”) | Personal, supporting in `PD.FORM.093` | In the catalog; not used in the calculation |

**Status legend.** “In the profile” refers to exactly five personal characteristics. “Counts toward the stage minimum” means the characteristic gates the stage.

**Terminology clarification (updated on 31 October 2026).** “In the profile,” “counts toward the stage minimum,” and “supporting” describe how characteristics participate in this model's stage calculation (§13.3). This is a separate axis. “Counts toward the stage minimum” in the production status column does not reuse the term “gate” from `PD.FORM.093`. There, “gate” means the composite condition for moving to stage 5 (§5.4 of that document). The clarification of 21 November 2026 established that this condition applies to stage 5, not to a qualification degree. Threshold values remain a calibration question. `PD.FORM.093` treats clarity as a gate. In this model, clarity is in the profile but does not yet count toward the stage minimum (clarity bridge, decision of 15 October 2026). The column does not mix these statuses.

**“Tool readiness” has two meanings.** The platform state axis `belonging` (tiers T0–T4) uses the same name. It is a different entity, not a characteristic: it describes what the system knows about the user. The pilot rejected renaming the characteristic on 13 September 2026 because the name was already in use with the Composure practicum cohort. Context, not the name, distinguishes the two entities.

**Measurement structure (the “quartet” in FORM.088 §2).** Each characteristic in both the v5 catalog and this v6 section has four measurement elements: characteristic / indicator / value (current + baseline) / potential (the best demonstrated value and the conditions under which it was demonstrated). The characteristic, indicator, and value stay unchanged (see §13.2). `PD.FORM.088` §2 defines potential. Track it for the entity that exhibits it. Do not credit the pair's result to the person unless the person's contribution to the decision can be identified. See §13.7, item 2, for how to record potential for each characteristic.

**General measurement rules (recorded on 21 November 2026).** These rules apply to every characteristic in the catalog. Individual characteristics only refer back to the rules and describe what is specific to them.
1. **Who or what exhibits the characteristic.** The learner stage applies to the person: “They are like this even without the tools.” Use three tests to attribute an observed trait (criterion accepted on 20 November 2026). Remove the AI environment for the duration of the scale window. If the trait persists, it belongs to the person. Keep the environment but replace the person. If the trait persists, it belongs to the AI environment. The catalog accounts for it under tool readiness for the person-plus-AI-environment pair (§13.1.5). If the trait disappears in both cases, it belongs to the pair. The development program builds an Iron Human (the person-plus-AI-environment pair, `PD.FORM.001`), while the stage tracks the person's growth in the learner role. The Iron Human ladder is a separate draft (IWE mastery stages, §6.3). An IWE event is evidence about the pair by default. Credit the person with their contribution to the decision. If that contribution cannot be identified, record the evidence for the pair and record “no data” for the person, not zero. The clarification in the scale specification (parts 6 and 10) also treats an agent suggestion accepted unchanged as “no data” about the person's contribution. Do not count the same evidence twice. One observed trait cannot belong to two characteristics, but different traits in the same episode can belong to different characteristics. For example, who chose the direction is distinct from the reasons for the choice.
2. **“No data” is not a low value.** Zero events in 30 days means “no data.” When there is no data, the person keeps their previous stage.
3. **Reach is not level (scale model).** The audience for an action or for passing on a method is a coordinate of reach: oneself, one's close circle, a community, or society. Indicators from older rubrics that describe only the audience, such as “sets the agenda for their close circle” or “I decide what others do,” do not establish a characteristic's level. Passing on a method can itself provide evidence of mastery of that method.
4. **Pack and scale specification.** The pack maintains definitions, aspects, boundaries, what each characteristic applies to, and the actual status of each source. The scale specification defines levels 0–5, thresholds, and the labeling procedure. Calibration and calculation are maintained separately. Keep the older rubrics (`cp.*`, `bh.*`, and the `PD.FORM.093` cards) until the scale specification replaces them. Note discrepancies with the definitions in the rubrics themselves. Clarifications based on the scale specification refer to it.

**Profile composition and supporting characteristics.** The stage calculation (§13.3) does not treat all catalog characteristics alike. It does not use curiosity at all (§13.1.7). **The profile contains** five personal characteristics: composure, agency, maturity, systemic thinking, and clarity. Four **count toward the stage minimum** through `min_lichn` and `v2`. Clarity is in the profile but does not count toward the minimum while the clarity bridge supplies the minimum value for everyone. Tool readiness is environmental and is already in the catalog. It joins the profile in phase 2 once a source becomes available (§13.2). **Supporting characteristics** are productivity, resourcefulness, and stress resilience. The same read endpoint serves them and the profile characteristics (characteristics view contract, §13.7, item 4). The model tracks them alongside the others, but they **do not enter the `stage_v6` calculation**, and `dormant-no-source` does not block it. Two of the three, resourcefulness and stress resilience, have no source today (§13.2). Making all nine mandatory would leave the formula permanently uncomputable, which would be a reason not to introduce it at all.

**Profile composition by phase.** The initial production profile contains five personal characteristics with sources: composure, agency, clarity, maturity, and systemic thinking. The decision of 15 October 2026 called them “mandatory.” Tool readiness joins the profile once a source becomes available (§13.2). Test every composition change in a separate shadow run alongside the current calculation. Adding a characteristic can lower the stage. For example, [3,4,4,4,4] → 4; with tool readiness at 1, [1,3,4,4,4,4] → 3.

#### 13.1.1 Aspects of composure

> **Clarification of 17 November 2026 (hypothesis pending calibration: PD.FORM.145).** “In the work / over time / in the result” mixes two dimensions: scale (one instance of work or a series of them) and timing. The target model describes composure across windows (slot → day → week → month → quarter → year), with a level from 0 to 5 in each window. The phases “before / during / after” apply to the slot. Consistently setting aside a slot for something new and resuming after breaks remain aspects of composure in windows of a week or longer. Only the presence of a slot counts here, not its duration. Hours are a separate condition in §13.3a. Composure does not assess management of one's state; that belongs to productive state (PD.FORM.038). The aspects below remain the current description until the calculation switches.

- **In a specific instance of work:** attentiveness, concentration, control over switching, and management of one's state and routine.
- **Over time:** systematic practice is the general aspect that captures whether the person can reproduce the practice. Regularity, rhythmicity, and resuming after breaks clarify this aspect. They are not separate counters.
- **In the result** (aspect added on 13 September 2026): follows through to a result by producing an artifact rather than stopping partway through. It reuses the behavioral signals from the other aspects measured over time: time accounting, time invested, and continuity of practice. It adds no new counter. **The boundary is structural, not technical** (see §13.1.6). The stage model warrants this aspect independently of any characteristic on another ladder. See §13.2 for the partial overlap with the signals of a broken formula on another ladder. This section defines the boundary between concepts; §13.2 addresses source validity.

Boundaries: composure is not agency. Agency sets the direction; composure sustains progress in that direction. Composure is not tool readiness. The former concerns mastery in using tools; the latter concerns whether the tools are available and usable.

#### 13.1.2 Aspects of agency

Independent goal setting, initiative, autonomy in decision-making, responsibility for decisions, course correction, and the scale of changes initiated. Agency does not mean “doing everything yourself.” Deliberately adopting someone else's goal and delegating to AI can also show agency. The test is who made the decision and on what grounds.

**Contribution to the decision (recorded on 21 November 2026).** The decisions of 20 November 2026 establish who exhibits agency and how to attribute a contribution to a decision (§13.1, general rule 1). Part 6 of the scale specification counts any of the following as a human contribution: framing the task or setting the direction; correcting or extending an agent's suggestion; or deliberately adopting someone else's goal or delegating to AI and stating why. Assign a low value only when the person has an open choice: the agent asks for a direction rather than suggesting one. The pilot decided on the frequency of open-choice prompts on 20 November 2026. Current sources do not separately substantiate initiative or responsibility for decisions. Do not assign event-based proxies to them. For levels, thresholds, and the labeling procedure, see part 6 of the agency scale specification. Calibration is separate.

**Four distinct objects (corrected on 21 November 2026; the consolidation of 13 September 2026 incorrectly treated the first three as one).** (1) The agency characteristic is this catalog entry and `CHR.K.001`. (2) `cp.agt` is the current diagnostic slice. It measures the self-reported share of self-initiated actions, not the person's contribution to decisions. (3) The profiler's `agency_idx` is a composite index of activity and regularity: slot regularity, activity, learning, responses to notifications, and time on the platform. It does not measure agency, although `PD.FORM.093` uses it under that name in the graduate profile threshold. (4) `bh.agn` is the volume of work product and strategizing events over 30 days. The owner of the related work received the discrepancy and must distinguish “no data” from a low value. That owner decides whether to rename `agency_idx` or remove it from the graduate threshold. The owner of the related work also received the need to distinguish where a suggestion came from and who made the decision in event records. `MIM.M.004` is the delegation scale by qualification degree. It measures something different: how responsibility is distributed on an external qualification ladder, not personal agency. It now uses the name “delegation” and is outside this catalog.

**Cross-check with `PD.FORM.113` (21 November 2026; previously an open item).** `PD.FORM.113` describes a broad concept: desire, opportunity, and responsibility at scales up to humanity, in the “Elite” cluster. The calculation does not use that concept. The desire to initiate and responsibility are aspects of agency in this catalog. Opportunity, in the sense of resources, mastery, and context, is not agency. Tools belong under tool readiness. The rest overlaps other characteristics, and the owners of those definitions check the boundaries. The scales of community, society, and humanity describe reach, not agency level. Both documents distinguish agency from activity, but `PD.FORM.113` §2 bases the distinction on scale, which this model treats as reach. This model bases it on the person's contribution to the decision. The current agency gate uses the narrow version: `cp.agt`, with a threshold of ≥4 for entry into Work Development (RR) in `PD.FORM.108`.

#### 13.1.3 Aspects of worldview maturity

Reflective beliefs, sound reasons, coherence, willingness to revise beliefs when new evidence appears, links between beliefs and activity, and reflection on one's development. The number of reflection events does not establish maturity. Sources are diagnostics for cross-checking and conversation records, described below.

**What the scale measures (clarified on 21 November 2026, based on the decision of 20 November 2026 and part 7 of the scale specification).** The scale measures the quality of the reasons for decisions, not the content of a person's worldview. The current `cp.wld` slice measures a phase of the worldview arc (`PD.FORM.080` §3). Those phases already map to stages, so using the phase as a maturity measure derives the stage from itself. The source for maturity is conversation records that show the person's decisions and their stated reasons. Follow part 7, §7.7, of the scale specification for labeling: the software exports the records, independent reviewers label them blind, a mentor reviews a sample, and the person completes a monthly check without the agent. For ready-made reasoning supplied by the agent, see §13.1, general rule 1.

Boundaries: agency concerns who decided and whether they changed direction. Maturity concerns the quality of the stated reasoning and how the person revises it. Systemic thinking concerns the description of the object that informs the decision. Do not count the same episode twice as an event.

#### 13.1.4 Aspects of systemic thinking

Mastery of systems distinctions, model building, working with relationships and levels, and accounting for dynamics and consequences. The central aspect is applying a system description to a decision: the person explains the choice, identifies effects and constraints, and checks the consequences. Having an analysis on its own is not enough.

#### 13.1.5 Aspects of tool readiness

Functional coverage, access to information, integration between tools, availability and reliability, and configurability. Tool readiness describes the relationship between the performer and the environment. It is a property of the working conditions, not an internal capability.

Boundary with agency and systemic thinking: whether tools are available, suitable, and working belongs to tool readiness. The ability to create tools and manage the environment belongs to agency or systemic thinking. Mastery in using the environment during work belongs to composure.

Boundary with resourcefulness (§13.1.6): tool readiness means having the tools needed, a passive state. Resourcefulness means being able to mobilize those tools, an active quality.

**Tool readiness scale.**

| Score | Indicator |
|---|---|
| 1 | The person has no work environment of their own and uses only a bot or browser. |
| 2 | The person has a partial environment: a browser-based Assistant or a connected digital twin, but no repository of their own. |
| 3 | The person's own environment covers the main work functions: planning and tracking, knowledge and memory, and an AI assistant. Day Open and Day Close, or equivalent routines, work. Example: the person has installed the IWE template and has a browser-based AI environment. |
| 4 | All score 3 conditions apply. Tools exchange data without manual transfer. The environment receives updates and has no critical failures for a month. At least 50% of the methods in the lifestyle and work methods catalog (`LMS.M`) that have a supporting tool in the environment are set up and working. Example: the IWE template is up to date, and the installation check finds no critical omissions. |
| 5 | All score 4 conditions apply. At least 80% of those methods are set up and working. The environment lets the person configure rules, agent roles, and memory, and applies and retains those settings. |

Scores 3–5 describe what the environment does: coverage, integration, reliability, and configurability. The IWE template is an example, not a requirement. Assess a different environment with the same functions in the same way (wording of 21 November 2026). Tool readiness applies to the person-plus-AI-environment pair, the Iron Human (§13.1, general rule 1). Count methods that are set up and work in the environment, not how often the person uses them. Frequency belongs to composure, which covers mastery in using the environment. The account tier T0–T4 is not a source: it uses the same name for a different concept (§13.1).

#### 13.1.6 Clarity, productivity, resourcefulness, and stress resilience

The catalog takes these four characteristics from `PD.FORM.093` (§3.2, “Cards for the eight characteristics”: card 1 for clarity and cards 6–8 for productivity, resourcefulness, and stress resilience). Each remains distinct from the existing characteristics. In particular, clarity is distinct from maturity and systemic thinking. Clarity brings both together in a concrete result now, rather than measuring the reasoning or the tool separately. The reference to “§2.6–2.9” in earlier descriptions of the decision uses the concept document's numbering, not the numbering in `PD.FORM.093`.

Clarity gates the 4→5 transition in `PD.FORM.093` (summary table in §3.1, composition rule in §5.4, baseline ≥4). Productivity, resourcefulness, and stress resilience are supporting characteristics. The baseline target is ≥3. A lower score does not block the transition but calls for an individual plan.

**“Capacity to produce” is outside this catalog for structural, not technical, reasons.** `PD.FORM.093` defines a separate gating characteristic, “capacity to produce.” It asks whether the person brings work to an artifact at all. Its 0–5 scale reflects how many instances of work reach completion, with the emphasis on whether a result exists. Productivity measures a different axis: how much value the person produces per hour. The two use different intervals and cannot be compared directly. Capacity to produce gates a qualification degree on the external ladder (§13.4), not the RCS stage in this document. **The decision clarified on 13 September 2026 excludes it because it belongs to another ladder, not because its formula is currently broken.** In production, `production_capacity_idx` is always 0 because of a collector bug. That is a diagnosis of the code, not a reason to classify the characteristic differently. Fixing the bug does not move the characteristic into this catalog.

Separately, the “in the result” aspect of composure (§13.1.1) **stands on its own in the stage model**. Following through to an artifact is an aspect of composure in its own right. Some of its signals (`bh.inv`, `bh.met`) also feed the broken capacity-to-produce formula. This does not make one an aspect of the other. The two have independent rationales and can use overlapping, but not identical, data because they belong to different ladders.

#### 13.1.7 Curiosity (added on 21 November 2026)

The pack basis is the “Curiosity as a baseline tendency” marker (`PD.FORM.099`). Curiosity applies to the person. For the person-plus-AI-environment pair, it is “not applicable” until a separate measure exists. Curiosity is in the catalog but does not enter the stage calculation or the `PD.FORM.093` graduate profile. The graduate profile still contains eight characteristics: the proposal to expand it to nine was rejected. Boundaries: maturity and systemic thinking concern the quality of understanding and reasoning; curiosity concerns the drive to understand. Dropping existing work for a new interest or using curiosity to avoid work concerns composure. The decision to create a work product concerns agency. Momentary interest is a state; curiosity as a characteristic is the person's usual level over 4–8 weeks. Questions prompted entirely by a schedule or exercise do not count. Part 11 of the scale specification defines the labeling unit, levels, and candidate sources. Thresholds and the choice of source remain calibration questions.

### 13.2 Sources and measurement validity

Each characteristic has an explicit source: an automated event, a diagnostic task, a self-report questionnaire, or no source. A normative target without a source **does not activate** or appear in recommendations (rule D4, unchanged). `PD.FORM.095` defines the meaning of `bh.*` events and distinguishes behavioral events from diagnostics. This document only maps existing events to the aspects they belong to. It does not redefine the events.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (events defined in `PD.FORM.095`). Time spent on new activities (`bh.inv`) is a separate condition in §13.3a and does not enter the composure score. | Active |
| Agency | `bh.agn` (event volume, with no initiator indicator) + `cp.agt` (self-assessment) | Active as a technical source. It does not measure the person's contribution to decisions (§13.1.2). The target source is conversation records: the person's own task framing, decisions about direction, and changes to agent suggestions. See the scale specification for labeling (clarified on 21 November 2026). |
| Maturity | `cp.wld` (diagnostics) | Active with a limitation: the slice measures the phase of the worldview arc (`PD.FORM.080` §3), not the quality of reasoning (§13.1.3). `bh.awr` does not enter the v6 calculation. V5 uses it for accounts with no stage log entry (§13.6), but it is not a maturity source (§13.1.3). The target source is conversation records of decisions and the reasons the person gives. |
| Systemic thinking | `cp.int` (diagnostics, self-assessment) | Active with a limitation: the rubric requires analysis of real situations, but the diagnostic question asks for self-assessment. `cp.knw` is informational and does not enter the calculation (clarified on 21 November 2026). |
| Tool readiness | Self-report questionnaire: version and components of the installation, failures over the past month, and integration between tools. The target source automatically collects the template version and installation check results. | Planned for phase 2 of the profile. Production does not calculate it (verified on 15 October 2026). |
| Clarity | `clarity_idx` (automatic calculation, `PD.FORM.093`) | Active |
| Productivity | Activity log over a 4–8-week window, partly self-reported | Active with a limitation: the profiler calculates the share of days with Day Open, not value. The “golden hour” rubric in `PD.FORM.093` measures how the person manages their productive state. For the two entities measured and their respective measures, see `PD.FORM.093`, card 6, §3.2 (clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production (decision of 17 July 2026). No active source measures mobilization. The profiler's technical indicator does not substantiate it. `PD.FORM.062` mentions mobilization in one line but does not provide a resourcefulness scale (clarified on 21 November 2026). The measure is mobilization (`PD.CHR.008` §2, scale 1–5). Access to tools belongs to tool readiness. The profiler calculates resourcefulness from the share of days with WakaTime activity, which is not mobilization. The decision of 20 November 2026 recorded the discrepancy, and the owners of the related work received it. |
| Curiosity | — | No source. Part 11 of the scale specification identifies candidate sources, such as new topics and research topics that lead to work products. Thresholds remain a calibration question. |
| Stress resilience | Planned: recovery time (see `PD.FORM.093`, card 8, for the measure and accompanying indicators) | **`dormant-no-source`**. The code does not calculate it. `stress_resilience_idx` is always `None`. Do not substitute a value. |

**Production status.** Resourcefulness and stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), have the status `dormant-no-source` in `learning.characteristic_norm`. The characteristics view (§13.5) must show “no data” for both rather than substitute scores.

**The “in the result” aspect of composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`. The collector does not populate `collected["work_products"]`. The `broken-zero` label applies to that specific qualification formula, not to the composure aspect. The aspect has a narrower calculation that uses `bh.inv`/`bh.met`, which calculate normally.

### 13.3 Stage: a consistent profile

> **The Architecture Gate is mandatory before writing the first code** that implements this rule in the stage evaluator (v5 minimum matrix, §12.3). The rule changes the stage assignment algorithm and affects the whole system. The pack formalization below does not require the gate. **The rule passed the Architecture Gate on 14 October 2026 and entered production on 15 October 2026** (`activity_hub/core/stage_v6.py::derive_stage_v6`, called by `stage_evaluator`). The decisions of 15 October 2026 set the initial mandatory characteristics. The model owner accepted the implementation on 20 October 2026: it complies with §5.1 and uses the stricter version of the `cp` part of §5.2 described above. It does not yet implement §5.2(ii), the metric gate, or §5.2(iii), confirmation of the reach of change. This blocks admission to the 4→5 transition and must be resolved before the first candidate.

**Formula.** The profile is a vector of integer scores from 1 to 5 for the characteristics in the profile (§13.1). The formula below derives a stage from the characteristics that gate it. Today these are composure, agency, maturity, and systemic thinking. Clarity is in the profile but does not gate the stage. The formula excludes the supporting characteristics: productivity, resourcefulness, and stress resilience. The characteristics view shows them separately (§13.7, item 4). Sort the scores of the gating characteristics in ascending order: v1≤v2≤…≤vn. Today n=4; it changes with the composition. `min_lichn` is the minimum score among the gating personal characteristics. Tool readiness is in the catalog but currently enters neither v1..vn nor `min_lichn`: it belongs to phase 2 and has no source yet. This revision does not change how it participates once a source becomes available. See §5.1 for stage assignment, including the two paths and stage 5. The decision of 31 October 2026 had not yet entered the code at that point.

```
stage_v6 = min( v2 , min_lichn + 1 )
```

The formula uses the same rule for any set of gating characteristics. It does not fix n, but its **result** depends on which characteristics participate: adding or removing one can change the second-lowest score `v2` and `min_lichn`. The formula is defined for every profile with at least two gating characteristics. It is monotonic: raising any score cannot lower the result. This version does not cover `n < 2`. Reducing the set to fewer than two gating characteristics requires a separate decision.

Examples with four gating characteristics. Clarity is in the profile but does not affect the result. Examples with tool readiness return in phase 2:
- Composure=3, agency=3, maturity=5, systemic thinking=5 → sorted [3,3,5,5] → `v2=3`, `min_lichn+1=4` → **stage_v6=3**
- Composure=1, agency=5, maturity=5, systemic thinking=5 → [1,5,5,5] → `v2=5`, `min_lichn+1=2` → **stage_v6=2**
- Composure=4, agency=4, maturity=4, systemic thinking=4 → [4,4,4,4] → `v2=4`, `min_lichn+1=5` → **stage_v6=4**
- Composure=2, agency=4, maturity=4, systemic thinking=4 → [2,4,4,4] → `v2=4`, `min_lichn+1=3` → **stage_v6=3**

**Hypothesis: composure requirements by window (17 November 2026, PD.FORM.145 §5; inactive pending calibration).** Stage 2 requires level ≥3 in the slot window; stage 3 uses the day window; stage 4 uses the week and month windows; stage 5 uses the quarter window for two consecutive quarters. Stage 1 has no requirement. This is stricter than the formula above, which allows composure one point below the stage. Calibration must reconcile the two. The formula above remains in effect.

**Consistency is a flag, not a blocker.** If `vn−v1 ≥ 3`, flag the profile as “inconsistent.” This is a diagnostic finding, not a separate stage. It lowers confidence and makes the lowest-scoring characteristic the growth priority, replacing the bottleneck designation. Inconsistency does not revoke the stage.

**Agency gate for 4→5.** Stage 5 (Proactive) also requires agency ≥4. At stages 1–4, agency participates on the same terms as the other characteristics, with no separate threshold. With the current composition, the formula already implies this condition: `min_lichn ≥ 4` at stage 5. Keep it as a safeguard in case the composition changes.

**§13.3a Time for new activities and additional stage conditions.** The final stage is the minimum of independent calculations: the characteristics profile (the formula above), time for new activities, and mastery of methods. Each calculation returns a stage from 1 to 5 or `null`. If an active condition is unknown, the final result is `null`.

Time for new activities is the average number of hours per week devoted to self-development. Count tracked slots, including self-reports at Day Close and Week Close, and completed learning sessions. Do not count programming done for work.

| Stage | Norm |
|---|---|
| 2 | ≥ 4 hours/week over 4 weeks |
| 3 | ≥ 6 hours/week over 8 weeks |
| 4 | ≥ 10 hours/week over 12 weeks |
| 5 | ≥ 10 hours/week over 24 weeks |

There are no cumulative hour thresholds. For now, this condition informs recommendations and prompts a question to the person. It does not enter the final minimum until an indicator confirms that time tracking is connected, when tracking began, and whether it covers the entire window. Without that indicator, the model cannot distinguish “not tracking” from “zero hours.”

Mastery of catalog methods does not enter the minimum until approval of the minimum set of methods.

**Data gaps are a hard rule, not a reason to lower confidence.** If a gating characteristic has no signal (`needs_refresh`; see §13.1 for the set), `stage_v6 = null` until the missing data arrives. Do not calculate a stage with lower confidence instead. Missing clarity does not null out the stage because clarity does not gate it. The v5 stage stays in effect (see `rcs_version`, §13.6). Do not substitute invented values or hide missing data behind a lower confidence rating. The clarification of 13 September 2026 distinguishes this rule from the earlier wording in §13.6: lower confidence applies to a stage that is already assigned, not to assigning a stage when a gating characteristic has no data.

**Partial profile when `stage_v6 = null` (clarified on 13 September 2026).** A null stage does not mean an empty profile in the characteristics view. Show each profile characteristic with its own value or an explicit `null` so the reader can see what caused the gap. Show the three supporting characteristics regardless of the `stage_v6` status. Withhold only the stage result, not the full profile.

**Stress resilience is outside the profile by design.** It already has status `dormant-no-source` (§13.2) and is supporting for that reason (§13.1). If it gated the stage, `stage_v6` would always be null for everyone, defeating the purpose of the formula. The same reasoning applies to resourcefulness.

**R1 (implemented on 15 October 2026).** The new formula replaces `check_rcs_stage()` directly. It does not introduce a separate **user-facing** `stage_vnext` field that would remain in the database for weeks as a second calculation next to production. It also does not introduce a formal comparison on real profiles as a **separate Decision Gate before the switch**. After the Architecture Gate, the v6 implementation switched the algorithm atomically. The formula has run in production since 15 October 2026. V5 remains in use for accounts with no stage log entry (§13.6). Acceptance testing during rollout catches discrepancies. There is no separate Decision Gate before the switch. This decision concerns the sequence of work and the size of the user-facing surface; it does not waive normal engineering checks. **Clarification:** a shadow or test run on historical data **before** switching remains standard engineering practice when replacing a calculation. The decision rejects `stage_vnext` as a separate, long-lived parallel path with a Decision Gate of its own, not the shadow run.

**R2 (implemented on 14 October 2026 in `PD.FORM.093 §5.2`, card 4): narrow the regularity formula (`regularity_idx`) used in the 4→5 gate calculation (§5.4).** **The original rationale incorrectly identified `cp.skl` as the source of the overlap. The regularity formula does not use it. Composure, capacity to produce, and productivity use it instead (§5.2, cards 3, 5, and 6).** Regularity (§5.2, card 4) and composure (§5.2, card 3, `composure_idx`) use the same automatic composite input: weekly hours spent on self-development methods (WakaTime/LMS) and slot-planning regularity (`day_open_completed`/`day_close_completed`). They mainly differ in their observation windows: composure uses a shorter window, while regularity explicitly uses 12 weeks. Regularity also adds a four-week streak of autonomous activity (`wp_created.initiator=self`, with no external triggers). The decision narrows regularity to what composure does not cover: the 12-week window and the autonomous streak. It does not recalculate the 4→5 thresholds or merge the characteristics. **This redefines the concept, not just the formula.** Regularity in `PD.FORM.093` changes from “the same as composure, plus a longer window” to “continuity and autonomy over a longer period,” without duplicating composure inputs. The `≥4` threshold and the gate calculation structure in §5.4 remain unchanged. `PD.FORM.093 §5.2` contains the formula change. This section records the decision and its corrected rationale for both documents.

### 13.3b Activity path (31 October 2026)

**The decision was made on 31 October 2026 and enabled on 8 December 2026. Set `STAGE_TWO_PATHS=0` to restore the previous calculation.** The activity path uses `stage = min(v2, min_lichn + 1)` (§13.3) with characteristics measured through behavior and work artifacts rather than diagnostic slices. The set is **composure, agency, and clarity**. **Clarity is optional for now.** The clarity bridge gives everyone the minimum (§13.3 and `OPTIONAL` in the calculation), so the activity path currently derives the stage from composure and agency. The current main production calculation has four gating characteristics (§13.1). The activity path shows clarity separately and excludes it from the minimum until the bridge changes. Adding clarity to the minimum changes results and requires a shadow run. Maturity and systemic thinking, by definition (§13.1), appear in the reasons people give for decisions and in system descriptions. They remain on the diagnostic path. The activity path does not assign stage 5 (§5.1, §5.2). The data gap rule applies (§13.3): if a required characteristic has no signal, the path returns `null` instead of calculating from incomplete data. Diagnostics then determine the stage. The pilot decides on changes to the set, and a shadow run tests each change alongside the production calculation (§13.6).

Switch production only after a shadow run covering all participants who gave consent. The run produces a “stage before → stage after” table. The first production run does not send growth notifications. For the rationale and risks, see Architecture Gate record `DRR-archgate-stage-monotonic-no-gate`.

### 13.4 Keep the three ladders separate

The model only calculates the **stage** defined in §13.3. It has five values and has run in production since 15 October 2026 (status `draft`, `implementation_status: partial`). It differs from:
- **Qualification degree** (eight degrees, from Learner to Revolutionary). The Methods Council decides the degree based on the defense and the results of the person's activity. The learning system sends the confirmed degree to the platform. See the [qualification system](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree) for the procedure and its mapping to initial platform statuses. PD.FORM.105 describes the degree characteristics.
- **Reach of change** (a separate scale from 1 to 6, used as a gate for the 4→5 transition in `PD.FORM.093`).

Sources regularly confuse these ladders. “Capacity to produce” (§13.1.6) is a case in point: it gates the qualification degree, not the learner stage.

### 13.5 The attention → worldview → mastery → systems cascade

This cascade explains the progression. It does not formally map each column to a characteristic, as the decision of 13 September 2026 clarified. Read it through the practicums. S0 “Rhythmicity” starts with attention. S1 “Composure” reinforces attention and introduces worldview. S2 “Agency” reinforces worldview and introduces mastery. S3 “Systemic Thinking” reinforces mastery and introduces systems. Growth accumulates rather than switching tracks. Nothing drops out along the way. The profile confirms the stage across all characteristics together, not one at a time.

The difference between a practicum's name and its actual focus predates this model. S1 and S2 target `cp.wld` and `cp.skl`, respectively. The Composure practicum presentation on 13 September 2026 showed that this was a deliberate cumulative design, not an error.

### 13.6 Versioning and backward compatibility

- **Do not confuse the model version with the survey version.** In the self-assessment log, a field also called `rcs_version` stores the survey text version, not the stage calculation model. The survey uses `v5.0`, `v6.2` from 20 December 2026, and `v6.3` from 26 December 2026 (§6.1).
- `rcs_version`: `v5.0` (§§1–12) and `v6` (this section; in production for stage calculation since 15 October 2026) coexist. The digital twin (`3_derived.3_4_qualification`) explicitly records the stage version in `rcs_version`. It uses `v6` from the `learning.stage_transitions` log or `v5` from the profiler's previous ladder for accounts with no log entry. The bridge dates to 20 October 2026. Do not rewrite existing `cp_assessments` records. A v6 assessment creates a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renames and consolidations** use only the `canonical_id` + `alias_name` layer. Examples include renaming the delegation scale (§13.1.2) and reversing the agency consolidation of 13 September 2026 on 21 November 2026. **The selected mechanism uses a separate physical satellite table**, not `registry-view` or **new nullable columns in the existing `learning.characteristic_norm` table**. Adding columns would still change the production schema and require a backfill. The satellite table has the form `(catalog_version, canonical_id, alias_name, legacy_key)`. Set these minimum schema requirements before implementation: the row primary key `(catalog_version, canonical_id, alias_name)` establishes record identity. Separately, **`UNIQUE (catalog_version, alias_name)`** ensures that each alias resolves to exactly one `canonical_id` per catalog version. The composite primary key alone would allow the same alias with different `canonical_id` values. In the other direction, one `canonical_id` can have multiple `alias_name` values. For example, agency can have `cp.agt`, `agency_idx`, and `CHR.K.001`. Both key constraints permit this. Records for a published `catalog_version` are immutable. A new consolidation creates a new version rather than rewriting a published one. Existing readers (`dt_calc.py`, `cp_assessment.py`) continue to use legacy keys until a separate decision switches them. The satellite table maps existing data; it does not migrate primary data. This is a backward-compatible **rollout**, not a promise of no schema changes. Switching primary keys, uniqueness or foreign key constraints, or API contracts to canonical IDs remains a separate, potentially breaking implementation decision.
- Deterministic derivation: `cp_scores` + `bh` metrics → a v6 profile with a confidence field for each assigned characteristic value. Confidence describes how much to trust a value already assigned, based on factors such as source freshness. If a gating characteristic has no signal, the stricter rule in §13.3 applies: `stage_v6 = null`, not “low confidence.”
- Stages 1–4 use two independent paths (§5.1, from 8 December 2026). Diagnostics do not hold back assignment. Do not assign a stage at qualification degree Worker or higher. With no data, assign stage 1. For stage 5, the §13.3 formula can return 5 when all four scores are high. The system can record stage 5 only if the `cp` stage is at least 5 and a fresh `cp.agt` equals 5. Under the decision of 20 October 2026, this currently means scoring 5 on all five slices. §5.1, as decided on 31 October 2026, and the acceptance of 20 October 2026 specify that stage 5 is available only through diagnostics and the composite gate in §5.2. Only a human mentor assigns stage 5. The calculation and diagnostics indicate readiness. Neither `main` nor the branch implements parts (ii) and (iii) of the §5.2 gate. Profile inconsistency remains a flag, not a blocker (§13.3).

### 13.7 Open items before implementation

1. Resourcefulness. Resuming calculation requires a verified source of observations about mobilization under the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). Source verification and calibration remain a separate decision.
1a. Stress resilience. Resuming calculation requires observations of the time it takes to recover from an emotional disruption under the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). A GAD-7 anxiety questionnaire result can accompany the description of an episode. PD.FORM.093 §5.2, card 8, explains the measure and the open question about the source.
1b. **The derivation is not fully specified.** §§13.3 and 13.6 define the formula and confidence rule but do not define how to combine raw signals for each sourced profile characteristic into an integer score of 1–5. The missing rules include weights, freshness windows, and characteristic-specific `needs_refresh` thresholds. The original tool readiness description (§13.1.5) was particularly abstract: it listed qualitative aspects without a numerical scale. This gap does not block publishing this section as `draft`/`not_implemented`, but it is a mandatory part of the rollout plan and not a finished specification. **Update of 15 October 2026:** §13.1.5 now includes the tool readiness scale. Composure, agency, and clarity each need a rule for converting inputs to the v6 scale before they enter the calculation. Values from the `PD.FORM.093` graduate profile belong to another ladder and serve only as candidates.
2. Potential (§13.1, the FORM.088 quartet). `PD.FORM.088` §2 defines it as the best demonstrated value and its conditions for the entity measured. The only open question is how to record it for each catalog characteristic: fields, window, and demonstration conditions. This belongs to the scale specification and calculation work (clarified on 21 November 2026).
3. The rollout plan, not this revision, covers routing all artifacts that need updates: the bot, `activity-hub`, the template rubric, guides, and practicums. It also covers migrating existing profiles from v5 to v6.
4. The rollout plan specifies the unified characteristics view, a read contract for practicums and guides that replaces direct reads from `cp`, `bh`, and `PD.FORM.093`. Implementation is separate.
5. Collect telemetry for aspects marked ⚠ in the v5→v6 mapping beginning with the v6 release, not retroactively. Use aggregate proxies until separate events become available.
6. ~~Update the formula in `PD.FORM.093 §5.2`, card 4 (regularity formula, R2 in §13.3), separately from this revision.~~ — **Done on 14 October 2026**. See R2 above.
7. Document housekeeping is **complete**. The document updates `updated`, adds a v6.0 row (formerly v6.0-draft) to the Roadmap (§9), extends `related` and `source` with FORM.095, FORM.113, and FORM.143, and updates the Pack Navigation Map (`PD.MAP.001`). **The frontmatter `version` deliberately stayed at `v5.0.1` and then `v5.0.3` until 31 October 2026**, because that field identified the production calculation. Since §13 entered production on 15 October 2026 (`implementation_status: partial`), “§13 is not implemented” no longer applies. The frontmatter `version` changed to v6.0 on 31 October 2026. It is due to change to v6.1 when the two-path rule (§5.1) enters production. The document has no separate table of contents or section index. The `##` and `###` headings provide navigation, so the table-of-contents item does not apply.
8. **Open implementation finding: verify separately during rollout.** Actor normative profile notation (NORM.axis.state.chr) (`PD.FORM.143`) and `characteristics-by-state-draft.md` already use “nine families, A–I.” Family A lists “the eight `PD.FORM.093` characteristics: clarity, agency, composure, regularity, capacity to produce, and three supporting characteristics.” This is the earlier list. It treats regularity as a separate list item and capacity to produce as another item on the same list rather than a characteristic on a different ladder. This is not a competing catalog: families A–I concern qualification degrees and build on FORM.093. The family A wording becomes outdated after this revision and the `PD.FORM.093 §5.2` change (R2, §13.3). Updating it belongs to the rollout plan, not this revision.

## 14. Working with AI by stage (from Addressing AI, PD.METHOD.024, 11 December 2026)

### 14.1 Three modes of working with AI: learner → professor → team

As a person progresses through the Personal Development (LR) stages, both their interaction technique and their stance toward the model change. The three modes are not mutually exclusive, but each takes priority at particular stages.

#### Learner mode (stages 1–2)

The user relies on AI primarily for explanations, examples, and answers. The main goal is to gain knowledge they do not already have.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** feeling that you understand without actually understanding (→ antipattern M-080). An explanation can give you the feeling that you understand. The test is whether you can explain it to someone else in your own words without AI.

**How to develop:** after reading the AI explanation, close the window and write what you understood in your own words. Then check it against the answer.

#### Professor mode (stages 3–4)

The user treats AI as an intellectual partner to test hypotheses, find weaknesses in arguments, and explore more alternatives. The user brings a position of their own and uses AI to sharpen it.

**Interaction pattern:** “Here is how I understand X. Find a weakness in my reasoning,” “I think that... What have I missed?” “What alternatives are available in this situation?”

**What changes from learner mode:** the user brings a position of their own rather than a question without a starting point. AI acts as a mirror and a challenger, not as a source of knowledge.

**Risk:** accepting AI criticism without evaluating it: “If the AI found a weakness, it must be real.” Treat AI criticism as a hypothesis, not a verdict. The user makes the final judgment.

#### Team mode (stages 4–5)

AI helps carry out real tasks and produce artifacts: code, text, analysis, and structured information. The user acts as producer and editor. They set the direction, evaluate results, and accept or reject iterations.

**Interaction pattern:** “Write the first version of X using this reasoning,” “Revise section Y to account for Z,” “Suggest three phrasings and explain the rationale for each.”

**What changes:** the focus shifts from discussion to producing a real work product. The cycle is assignment → result → evaluation → correction → next assignment.

**Risk:** loss of authorship. AI produces the work product, but the user has not thought it through. Use the exoskeleton boundary (→ LMS.M.018, PD.METHOD.091, Using AI as an Exoskeleton): “Can I explain the reasoning behind this result without saying ‘the AI did it’?”

#### Summary of the three modes

| Mode | Stage | User stance | AI role | Main risk |
|-------|---------|---------------------|------------------|-------------------|
| Learner | 1–2 | Receives knowledge | Teacher or encyclopedia | Illusion of understanding (M-080) |
| Professor | 3–4 | Brings a position | Partner or critic | Taking AI criticism as fact |
| Team | 4–5 | Produces artifacts | Collaborator | Loss of authorship (M-077) |

You can use more than one mode in a session. Know which mode you are using at any given moment.

### 14.2 How the method maps to Personal Development stages

Use the method from stage 2, when the person starts using AI tools regularly. At stage 1, introduce the basic distinction between an exoskeleton and a prosthesis.

| Stage | Priority element of the method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | Distinction M-081: actor versus observer | From “threat or savior” to a first concrete use |
| Practitioner (2) | Context + prompt + request (PD.METHOD.024), plus the M-077/M-080 distinction | From “I just ask questions” to deliberate interaction |
| Systematic (3) | Professor mode (§14.1) and the model as a mirror (D.168) | From “get an answer” to “test my thinking” |
| Disciplined (4) | Team mode (§14.1) and the exoskeleton boundary (PD.METHOD.091) | From interacting with AI to producing artifacts with it |
| Proactive (5) | All elements, plus passing the culture on to others | Working deliberately and systematically, and explaining the method to others |

**Key transition 2→3:** professor mode appears. The user comes to AI with a position rather than a question without a starting point. This is an observable marker of growth.

**Key transition 3→4:** the user maintains the exoskeleton boundary in team mode. They produce real artifacts without losing authorship.

**Meme M-081**, “AI is either a threat or a savior,” appeared in the earlier antipattern table for PD.METHOD.024. Treat AI as a tool in the environment, not as an actor in its own right (formerly §5, now distinction D.207). In team mode, take the stance of an actor rather than an observer.

> 26 December 2026 — Only a human mentor assigns stage 5. The diagnostician determines readiness. §5.1, the calculation in §5.2, §13.6, and related sections now reflect the decision of 23 December 2026.
