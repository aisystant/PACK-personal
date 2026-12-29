---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Learner Role Characterisation Space (RCS): race car ontology (driver + machine),
  four Personal Development (LR) nodes (Thinking Mastery, Self-Development Mastery,
  IWE Management Mastery, and IWE Creation Mastery), seven Attestor bh characteristics
  (bh.sys/inv/met/awr/agn/scl/stb), and 13 Diagnostician cp slices
  (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  Five stages apply to a person in the learner role. The two-path calculation
  has been in effect since 8 December 2026. Under the procedure adopted on
  18 December 2026 and pending implementation, the Assessor automatically assigns
  stages 1–4 based on verifiable requirements and offers recommendations for
  self-assessment. The Diagnostician uses a checklist-based survey. The mentor
  assigns stages independently. Only a human mentor assigns stage 5 (§5.2).
  Stage 5 marks advanced completion of LR and readiness for Work Development (RR).
  It also requires the Proactive metric profile and verified real change under
  FORM.093. The two IWE mastery axes, cp.iwe and cp.cre, inform recommendations
  and do not block stage assignment. Formalism: FPF A.19 U.CharacteristicSpace.
  §13 (v6.0, implementation_status: partial) defines a unified catalog of
  characteristics (bh/cp plus four from FORM.093, with curiosity added on
  21 November 2026) and the consistent profile stage rule. The formula has been
  in production since 15 October 2026. Accounts without a stage log entry
  still use v5 (§13.6).'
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

# Formalization: Learner RCS

## 1. Purpose

### Four concepts, four different questions

The RCS uses four terms to answer different questions about the creator. Without this distinction, the terms may seem interchangeable. They are not.

| Question | Term | Example |
|--------|--------|--------|
| **What is the creator made of?** | **Node** | Organism, repositories, agents |
| **In which direction does the creator grow?** | **Axis** | Worldview / mastery (driver); database / program (machine) |
| **What does the machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — seven Attestor metrics |
| **How does the Diagnostician assess potential in a conversation?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — 13 Diagnostician slices |

A node is a physical object. An axis is a direction of growth. A bh characteristic is a continuous measure of behavior derived from events. A cp slice assesses potential at a specific point in time using a rubric. The four concepts answer four different questions.

### Race car ontology

For diagnosis, the **race car** analogy treats the person and IWE as one system: a driver (the biological person) and a machine (the IWE). The creator is a role the person performs, not the composite system that carries it. Different evidence shows how the driver, the machine, and their working relationship develop:

| Object | How it develops | Who develops it |
|--------|-----------------|---------------|
| **Driver** | Trains to build worldview and mastery | The person through the Personal Development (LR) program |
| **Machine** | Grows as the person adds to the pack, environment, and agents | The person designing the IWE |
| **Race car** | The driver and machine learn to work together | The driver and machine in real projects |

**Development of the operational projection “person ↔ IWE”** = developing the driver + creating the IWE + testing what they can do together.

### Driver nodes

```
Person (driver):
  Organism                         — body, rhythm, energy
  Personality:
    Thinking mastery               — worldview, systems distinctions ← LR
    Applied mastery:
      Self-development mastery     — learner role, M001–M008 ← LR
      IWE management mastery       — ORZ rituals, exocortex, agents ← LR (cp.iwe)
      IWE creation mastery         — pack design, new methods, MCP tools ← LR (cp.cre)
      Professional methods         — domain methods (outside LR)
      Other areas of applied mastery — sports, languages, crafts, etc. (outside LR)
```

> **LR develops four nodes:** thinking mastery, self-development mastery, IWE management mastery (cp.iwe), and IWE creation mastery (cp.cre).
>
> IWE management and creation are **two independent axes of IWE mastery**. They develop in parallel. For example, a confident user at User-3 can be at Developer-0 (not yet creating) or Developer-1 (starting to create). Both axes **inform recommendations**. The Tailor uses them to select content and make recommendations, but they do not block a learner stage (see §5).

### Machine nodes

```
IWE (machine):
  Repositories (database)          — pack and DS files: formalized knowledge
  Environment (program)            — VS Code, Git, hooks, configurations, protocols
  Agents                           — models + settings + MCP tools
```

### Growth axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Driver** | theory → **worldview** | How the person sees themselves, the world, and roles |
| **Driver** | methods → **mastery** | What the person can do reliably |
| **Machine** | information → **database** | The accumulated formalized knowledge |
| **Machine** | tools → **program** | The environment, scripts, and agent skills |

### Control loop (stage determination)

The decision of 31 October 2026 established **two independent paths** for assigning stages 1–4: an activity calculation (Attestor) and a diagnostic assessment (Diagnostician). The higher value determines the stage. Diagnosis can raise a stage, but a low diagnostic score cannot hold it back. The system does not lower a stage automatically. The previous v5 dual gate remained in production until the new rule took effect.

```
bh characteristics (Attestor, automatic)     → activity path   → stage
cp slices (Diagnostician, on request)         → diagnostic path → stage   (result = higher value)
```

1. The Attestor calculates the activity-based stage (§13.3b) from Activity Hub events and work products.
2. The Diagnostician asks up to five questions, assesses potential with the cp slices, and gives a diagnostic stage (§5.1).
3. Only a human mentor assigns stage 5. The Diagnostician assesses readiness, and §5.2 defines the composite gate. The activity calculation alone cannot assign stage 5.
4. The Attestor detects regression and notifies the participant without changing the stage (§5.1).

**What changed and why.** Before the decision of 31 October 2026, the model specified a dual gate: the result was the lower of the activity and diagnostic stages. That rule remained in production until 8 December 2026. It prevented people from advancing solely based on how often they acted, but it held back people who were improving without notifying them. Diagnostic results can become outdated faster than people progress. In one case, from 16 to 30 October 2026, the participant did not receive the notification that their stage was held back. The activity calculation captures the frequency and volume of behavior, while diagnosis assesses potential. Either path can now raise the stage independently. Stage 5 still requires diagnosis.

### Two measurement instruments

| Instrument | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Ongoing, every week | SQL queries against Activity Hub, §12 | Behavior: frequency, volume, regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when calculating a stage | Up to five questions, the rubrics in §4, and an artifact audit | Potential: depth of understanding, quality of the Work Rhythm (ORZ) |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe the learner stages (1 Sporadic → 5 Proactive) as a flat list of narrative states. When assessing a real person, two Diagnosticians can assign different stages. The result is not reproducible.

**Solution.** Use a **multidimensional profile** based on the FPF A.19 `U.CharacteristicSpace` formalism. Keep automatic bh metrics (Attestor) separate from diagnostic cp slices (Diagnostician). Calculate the stage from the profile using an explicit rule (§5).

**Three effects:**
1. **Diagnosis is reproducible.** Algorithm: bh signal → cp rubrics → stage + bottleneck.
2. **The bottleneck is visible.** It determines the focus for the quarter.
3. **The RCS component of the Disciplined → Proactive gate** requires stage 4 under §5.1 and the cp checks in §5.2. Two PD.FORM.093 checks complete the stage 5 gate (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician assessment)

> **Principle.** Each cp slice assesses a specific creator node on a 1–5 rubric. A slice is not a node: a node is a physical object, while a slice measures potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl`, and `cp.int` are valid for **6 months**. They must be current to confirm a stage or support any increase. Since 20 October 2026, the same rule applies to `cp.agt`, which counts toward the minimum at all stages (§5.1). If the core profile expires, the current assessment becomes indeterminate and requires reassessment. The historically attained stage remains on record.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Rhythmicity | Practice regularity: frequency, rhythm, and recovery after a disruption | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of a systems worldview (worldview arc, FORM.080 §3) | Thinking mastery | **mandatory** |
| **cp.skl** | Self-development mastery | Mastery of M001–M008: depth and automaticity of application | Self-development mastery | **mandatory** |
| **cp.iwe** | IWE management | ORZ rituals, pack/DS structures, knowledge routing, Week/Month Close | IWE management mastery | informational (recommendation axis) |
| **cp.int** | Systems thinking | Application of distinctions: role, system, boundary, emergence | Thinking mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioral gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE creation | Pack design, MCP tools, and protocol extensions | IWE creation mastery | informational (recommendation axis) |
| **cp.knw** | Systems knowledge | Mastery of state-of-the-art (SoTA) domain methods | Professional methods | informational |
| **cp.env** | Environment and surroundings | Deliberate management of the physical and digital environment | Environment (IWE environment) | informational |
| **cp.auto** | Autopilot | Depth of AI agent use as an autopilot | Agents (IWE agents) | informational |
| **cp.exo** | Exoskeleton | Use of IWE to augment thinking, not replace it | Environment + agents | informational |
| **cp.cult** | Culture and transfer | Passing on methods and worldview to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and reflection | Deliberate management of one's own development trajectory | Personality (reflection) | informational |

**Mandatory for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, cp.agt (agency counts toward the minimum at every stage since 20 October 2026).
**Informational (profile only, not blocking):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj.

> **v5.0 decision (17 May 2026):** The decision changed cp.iwe and cp.cre, two independent axes of IWE mastery, from mandatory to informational. The learner stage ladder (five narrative maturity levels) and the IWE mastery stages (two axes with three names each: User 1–3 and Developer 1–3) use different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **recommendation axes** for content (see §6.3). Under that decision, stages 1–4 depended on the core `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` profile, and `cp.agt` could block only the 4→5 transition. *(Superseded: `cp.agt` now counts toward the minimum at all stages, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice has four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | A property of the person as a system that the slice focuses on |
| **Indicator** | The selected scale and unit of measurement |
| **Value** | Two numbers: **current** (point-in-time) and **baseline** (stable level, smoothed over 4–8 weeks) |
| **Potential** | The best demonstrated value, with the conditions under which the person demonstrated it. The record follows the person being assessed (`PD.FORM.088` §2) |

**Goal formulation rule:** Any LR goal tied to a slice must name what it aims to change:
- “Raise the cp.rhy **baseline** from N to M in a quarter” → cp.skl/cp.iwe (methods)
- “Increase cp.int **potential** from N to M in a year” → cp.wld/cp.int (foundational development)

Reject goals based on the current value alone: they react to noise (PD.FORM.088 §2.1).

---

## 4. cp slice definitions

> **MVP constraint:** The specific scales and thresholds are drafts. The next iteration adds the final scales, all assessment tasks, and the measurement algorithm (§9 Roadmap).

### cp.rhy — Rhythmicity

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development practice: rhythm, frequency, and recovery |
| Indicator | Average practice days per week (4–8-week rolling average) + longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | 4–8-week rolling average |
| Potential | Daily practice as a way of life, with a maximum gap of one day |

**Rubric for baseline indices 1–5.**

| Index | Days/week | Observable baseline indicators |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Practices in isolated bursts, with no weekly pattern. Disruptions last months. Recovery takes at least a month |
| **2** | ~3 | Tries to practice regularly. Sets at least one or two fixed slots per week. Disruptions and recovery each take 2–3 weeks |
| **3** | ~5 | Maintains a stable weekly rhythm. Disruptions last two weeks or less, and recovery takes a week or less. Practice is a habit and does not rely on willpower |
| **4** | ~6 | Practices very regularly. Disruptions are rare and last no more than seven days. Adapts the rhythm to travel or urgent workloads without losing it |
| **5** | ~6.7+ | Practices daily as a way of life. Misses no more than one or two days per month. Can help someone else establish a rhythm |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of a systems worldview |
| Indicator | Phase of the worldview arc (FORM.080 §3), index 1–5 |
| Value (current) | Current phase based on answers in the conversation |
| Value (baseline) | Phase that consistently appears in artifacts for at least four weeks |
| Potential | 5 (systems worldview + agency) |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Explains problems through external circumstances. Does not use the language of systems or methods. Artifacts are absent or merely record events |
| **2** | Recognizes internal resources: attention, energy, and rhythm. Distinguishes state from task. Says things like “I am focused” or “I did not have the energy” |
| **3** | Notices the influence of the environment: people, memes, and spaces. Says things like “My surroundings pull me in that direction” or “I was influenced by that.” Artifacts record environmental influences |
| **4** | Describes tasks in terms of roles, boundaries, and interfaces. Distinguishes “me” from “my role.” Says things like “In my role as [role]” or “the system's promise.” Artifacts show systems analyses of situations |
| **5** | Combines an integrated systems worldview with agency. Creates ways for others to adopt and sustain a culture. Says things like “We as a system.” Artifacts document mentoring, publications, and initiatives |

**Discrepancy with §13.1.3 (21 November 2026).** The rubric describes the content of a person's worldview across phases. The maturity definition describes the quality of the reasoning behind decisions. Index 4 (“roles, boundaries, interfaces”) describes systems thinking (`cp.int`). Index 5 includes agency and scope (“mentoring, publications”). The rubric remains in place until it is replaced under Part 7 of the scale specification. The owner of the related work is responsible for the diagnostic question.

### cp.skl — Self-development mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity of applying methods M001–M008 |
| Indicator | Level of mastery: knows the methods / applies them occasionally / applies them systematically / teaches others |
| Value (current) | Methods the person applies in the current week |
| Value (baseline) | Methods the person has used consistently for at least six weeks |
| Potential | Uses all LR methods automatically as a way of life and can pass them on |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not know the LR methods (M001–M008) or knows them only in theory. Works by intuition and habit. Does not use Time Accounting, practice slots, or Day Open/Close |
| **2** | Knows two or three LR methods. Uses pomodoros or Day Open/Close occasionally. Maintains a rhythm for two or three weeks before it breaks |
| **3** | Uses four to six LR methods consistently. Uses pomodoros or practice slots out of habit. Uses Day Open/Close regularly |
| **4** | Applies the full M001–M008 stack automatically. Uses the methods daily without reminders. Understands edge cases |
| **5** | Uses LR methods as a way of life. Adapts methods to their context. Can pass on a method and help someone else master it |

**What this slice measures (21 November 2026).** The slice measures the means: how deeply and automatically the person applies the methods. The overall growth scale measures the outcome: changes in the characteristics themselves (scale specification, Part 10). These are separate measurements of the self-development mastery node (`01B` D.152). Neither substitutes for the other: applying a method does not establish that growth occurred. Use the [Rhythmicity scale](#cprhy--rhythmicity) to measure the time it takes to resume regular practice after a break. The rubric includes indicators from other scales. “Uses Day Open/Close regularly” reflects composure and regularity. At index 5, the ability to pass on a method can show mastery of that method, while the size of the audience reflects scope (§13.1, general rule 3).

### cp.iwe — IWE management

| Element | Value |
|---------|----------|
| Characteristic | Mastery of the work environment: ORZ rituals, pack/DS structures, knowledge routing, memory management, and agent configuration |
| Indicator | Exocortex maturity: share of tasks that use ORZ, presence of a pack and DS, and Week/Month Close activity |
| Value (current) | Percentage of tasks that use ORZ in the current week |
| Value (baseline) | A stable share and mature artifacts (work product contexts, captures, Week/Month Close) |
| Potential | Uses ORZ on 100% of significant tasks and has full IWE infrastructure |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. No exocortex, though a bot may serve as a channel. Artifacts are ad hoc and disconnected. No work product contexts |
| **2** | Uses Open/Close occasionally (on <30% of significant tasks). Starts a pack or DS structure but adds little content. Has one or two work product contexts. Day Open/Close is irregular. No Week Close |
| **3** | Uses ORZ on >60% of significant tasks and uses Day Open/Close regularly. Structures the pack and DS using templates. Has at least five work product contexts. Runs Week Close regularly and updates memory files |
| **4** | Uses ORZ by default (>90%). Applies protocols automatically. Has a mature exocortex: a pack with at least ten formalizations and a DS with clear routing. Runs Month Close as a ritual with an explicit feedback loop. Uses sub-agents |
| **5** | Uses ORZ on 100% of significant tasks. Extends protocols and documents the extensions for others. Passes on the method. The exocortex includes full infrastructure: a pack, DS, FMT templates, and a staging channel |

**The learner stage determines the IWE mastery stage name, not the cp index.**

The cp.iwe index (1–5) measures **demonstrated** IWE management mastery against the observable indicators above. The stage name (“User-1,” “Developer-2,” and so on) is the **expected name at each learner stage**. The same naming applies to both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Quick reference (see §6.3 for the full table and logic):

| Learner stage | IWE mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both apply at the transition point) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** This section and §6.3 define the stage names. The implementation uses the shared module `DS-autonomous-agents/scripts/iwe_stage_names.py`, which `iwe-stage-controller.py` and `render-pilot-guides.py` import. **The learner stage sets the name. The cp.iwe index does not.**

> **The link to the learner stage only informs recommendations.** At learner stage 3 (Systematic), the expected profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving IWE management. cp.iwe **does not block** stage assignment.

### cp.int — Systems thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to take a systems view and analyze situations in systems terms |
| Indicator | Use of distinctions (role, system, boundary, emergence, activity) when analyzing real situations |
| Value (current) | Number of distinctions the person uses in the week's tasks |
| Value (baseline) | Distinctions the person uses consistently |
| Potential | Integrative complexity and the caliber of tasks the person can handle |

**Rubric for baseline indices 1–5.** Assess the person's analysis of real situations, not their answers to a quiz.

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not apply distinctions. Uses everyday language and explains problems through narratives. Confuses a system with a group of people and a role with a job title |
| **2** | Applies one or two basic distinctions (system vs. process, method vs. tool). Makes frequent errors. Cannot apply the distinctions in an unfamiliar domain |
| **3** | Consistently applies five to seven distinctions in familiar contexts. Identifies roles, boundaries, and interfaces. Needs an example in a new context |
| **4** | Applies at least ten distinctions in new situations without an example. Identifies non-obvious systems independently. Critiques other people's analyses constructively |
| **5** | Uses integrated systems thinking. Creates new distinctions. Handles the caliber of problems posed by large systems. Passes on the method by teaching systems analysis |

**Caveat (21 November 2026).** The diagnostic question for this slice relies on self-assessment, even though the rubric requires analysis of real situations. At index 5, passing on the method can show mastery, while the size of the audience reflects scope (§13.1, general rule 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate change and act autonomously |
| Indicator | Share of self-initiated actions relative to reactive actions (tasks from other people or external circumstances) |
| Value (current) | Percentage for the week |
| Value (baseline) | Stable share and evidence of projects the person initiated rather than took on from others |
| Potential | ≥80% self-initiated actions (Proactive, FORM.087) |
| Collection method (current) | Self-assessment: question 5 in the diagnostic assessment (the `/diagnose` skill and the bot use the same question). Since survey version v6.2, answer 5 reads “Almost all my tasks (more than 80%) are my own initiative.” The previous answer (“I decide what other people work on”) described scope, not agency (§13.1, general rule 3). A follow-up question asks the person to assess their responsibility for the outcome. This answer replaces the slice value, up to a maximum of 4 (§6.1, phase 2). Answer 5 reads “I always take responsibility and deal with the consequences myself.” The previous answer (“I set the standard for others”) also described scope. Added on 21 November 2026 and updated on 20 December 2026 |
| Indicator of self-initiation (target) | The person's share in making the decision under §13.1.2. Neither the current question nor the events capture this indicator. The slice measures the self-reported share of actions but does not verify the person's share in the decision |

**Agency counts toward the minimum.** Since 20 October 2026, `cp.agt` counts toward the minimum across the five mandatory slices at every stage (§5.1, §5.2). Without a current `cp.agt` assessment, the diagnostic path cannot calculate a stage. Stage 5 requires a score of 5. The slice does not lower a previously saved `attained_stage`.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Puts off decisions while waiting for permission or someone else's initiative. Says things like “They told me to” or “When I am allowed to” |
| **2** | Has one or two intentions of their own. Initiates small changes. Most tasks come from others or from external circumstances. Makes decisions slowly and frequently asks for approval |
| **3** | About 50% of tasks come from personal goals. Maintains one self-chosen focus for several weeks, with or without a project. Makes decisions in familiar contexts without confirmation. Needs an example in unfamiliar contexts |
| **4** | Initiates >60% of actions. Runs several independent projects. Acts under uncertainty: sets up an experiment, evaluates it, and adjusts |
| **5** | Initiates >80% of actions. Sets an agenda for their immediate circle. Initiates changes in systems without formal authority. Creates conditions that help others become proactive |

> **Decision of 29 October 2026:** Index 3 requires the person to maintain one self-chosen focus for several weeks. It does not require a project. The previous wording (“maintains one active personal project”) made this criterion impossible to meet where no project was necessary.

### cp.cre — IWE creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to expanding IWE infrastructure (packs, tools, protocols) |
| Indicator | Level of contribution: from using existing components to creating new ones for others |
| Value (baseline) | Patterns the person consistently uses to create IWE components |
| Potential | Creates templates and tools that others use |

> **Recommendation axis.** cp.cre is an informational slice and does not block the learner stage. Participants start making safe changes to their personal IWE on the first day of S1. They create their own note, name a browser conversation, and define rules that link both to an external project. At stage 3 and above, participants start systematically building structures, pack sections, and automations. Once they start RR separately, they can deepen this mastery in their work environments. The Tailor uses cp.cre to recommend moving from using the environment to deliberately reshaping it.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses only ready-made IWE templates without changes. Does not create pack sections |
| **2** | Makes minor customizations, such as changing settings or renaming files. Starts a pack structure from a template |
| **3** | Creates personal pack sections (02-domain-entities). Uses basic MCP tools. Extends protocols through extensions/ |
| **4** | Designs pack domains from scratch. Writes MCP scripts and hooks. Creates a staging channel for personal rules |
| **5** | Creates FMT templates or MCP servers for others. Publishes methods for creating IWE. Teaches others to create an IWE |

**The learner stage determines the mastery stage name (see §4 cp.iwe and §6.3).**

The cp.cre index (0–5) measures **demonstrated** IWE creation mastery against the observable indicators above. Look up the stage name (“Developer-1,” “Developer-2,” or “Developer-3”) by learner stage in §6.3, not by cp.cre index. At stages 1–2, the named stage remains “User,” but `cp.cre` need not be zero. Creating a note, safely configuring a browser conversation, and setting a simple routing rule already show initial creation. Stage 3 marks the transition to systematic creation. Stages 4–5 involve more advanced reshaping of the IWE.

> **The link to the learner stage only informs recommendations.** Look up the stage name (“User-N” / “Developer-N”) by learner stage in §6.3. At stage 1, the Tailor already suggests a small IWE creation task in a safe personal project. At stage 3 and above, if `cp.cre = 0`, the Tailor recommends systematic customization and creating the first pack sections. cp.cre **does not block** stage assignment.

### cp.knw — Systems knowledge

| Element | Value |
|---------|----------|
| Characteristic | Mastery of SoTA methods in the person's professional domain |
| Indicator | Number of key domain methods the person integrates into their work |
| Value (baseline) | Consistent application and ability to recognize edge cases |
| Potential | Depends on the state of the art in the domain and expands as it advances |

> **Outside the main LR focus.** The Diagnostician assesses this slice for the profile. It becomes a focus at stage 5 and in Work Development (RR).

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not study the state of the art systematically. Picks methods at random. Does not use any method consistently |
| **2** | Knows two or three key methods. Applies them to typical tasks without understanding their limits |
| **3** | Uses four to six SoTA domain methods. Knows when each method fits. Switches methods when one does not fit the task |
| **4** | Uses a complete working stack of SoTA domain methods. Selects a method for a new task independently. Tracks advances in the state of the art |
| **5** | Creates or adapts methods for unusual tasks. Teaches others. Advances the state of the art |

### cp.env — Environment and surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital environment to support development |
| Indicator | Level of active environment management, from reacting to designing |
| Value (baseline) | Consistent patterns of environment management |
| Potential | Creates environments where others develop |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not recognize how the environment affects personal development. “That is just how things are. There is nothing I can do about it” |
| **2** | Notices harmful social interactions or distracting apps but does not manage these influences systematically |
| **3** | Actively chooses communities, tools, and spaces. Removes obvious obstacles |
| **4** | Designs the environment: builds a circle of people with high standards and creates conditions for regular practice |
| **5** | Creates an environment that helps others develop. Starts communities of practice and creates spaces for exchanging methods |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of AI agent use as an autopilot for standard and routine tasks |
| Indicator | Level of delegation and automation through AI, from no use to orchestration |
| Value (baseline) | Consistent patterns of AI agent use |
| Potential | Orchestrates multi-agent workflows and designs autopilots for others |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use AI tools or uses them only for search |
| **2** | Uses Claude or ChatGPT to ask and answer questions in a conversation. Does not build repeatable workflows |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the distinction between autopilot and exoskeleton |
| **4** | Builds repeatable agent workflows with skills, hooks, and protocols. Delegates standard tasks to autopilot |
| **5** | Orchestrates multi-agent systems. Designs autopilots for the team. Documents the boundaries of delegation |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Use of IWE to augment thinking (exoskeleton) rather than replace it (autopilot) |
| Indicator | Level of deliberate IWE use to augment thinking: capture, routing, and systems analysis |
| Value (baseline) | Consistently uses IWE to augment thinking by formalizing distinctions, not just storing information |
| Potential | Uses IWE as a seamless extension of thinking and can explain the result without saying “AI suggested it” |

> **Exoskeleton ≠ Autopilot** (DP.D.046). Test: “Can you explain the result without saying ‘AI suggested it’?” Yes → exoskeleton. No → autopilot.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use IWE to augment thinking. Uses it only for storage or chat |
| **2** | Uses IWE passively: reads and searches for ready-made answers. Captures information rarely and inconsistently |
| **3** | Actively captures information: extracts knowledge and records distinctions in a pack. Routes material by the rules. Reflects during Week Close |
| **4** | Runs the full ORZ cycle and captures material at every work milestone. The pack grows through regular use. Uses Month Close for strategic reflection |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying “AI suggested it.” Teaches others to think with an exoskeleton |

### cp.cult — Culture and transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberate transfer of methods, worldview, and a culture of development to others |
| Indicator | How systematically the person passes on culture, from no transfer to creating cultural infrastructure |
| Value (baseline) | Consistent patterns of transfer, not one-off explanations |
| Potential | Creates cultural infrastructure (programs, templates) that others use without the author's involvement |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not pass on methods. Practices only for personal benefit |
| **2** | Shares informally on request, such as explaining a method to someone they know. Has no system for sharing |
| **3** | Mentors one or two people. Creates notes or instructions for others. Publishes material, at least on a personal channel |
| **4** | Transfers knowledge systematically through an onboarding program, public publications, or workshops |
| **5** | Creates cultural infrastructure: develops courses and IWE templates and trains trainers. Extends their influence without direct involvement |

### cp.traj — Trajectory and reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of one's development trajectory: setting time horizons, reflecting on progress, and adjusting course |
| Indicator | How deliberately and systematically the person manages their trajectory |
| Value (baseline) | Consistent rituals for reflecting on progress, so the person sees where they are heading rather than just taking action |
| Potential | A long-term trajectory with time horizons and the ability to help others design theirs |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not reflect on personal development. “Whatever happens, happens” |
| **2** | Occasionally looks back when prompted. Reacts to events rather than steering their course |
| **3** | Runs Week Close regularly and analyzes progress. Sees how progress changes over time and adjusts the plan based on results |
| **4** | Runs Month/Quarter Close and a Strategy Session. Manages weekly, quarterly, and annual horizons. Recognizes patterns of growth and slowdown |
| **5** | Deliberately designs a long-term trajectory. Mentors others in trajectory design. Passes on a culture of reflection |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Stage assignment based on mandatory requirements

Stages 1–5 apply to people in the learner role. This procedure covers people without a qualification degree and those who hold the First-Year Student degree and have verified work actions. For Worker and higher degrees, the indicators for the corresponding degree describe current progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree), the Methods Council awards the degree, and the platform receives the verified result from the learning system.

**Adopted procedure.**

- **Assessor:** Automatically assigns stages 1–4 when the participant meets all requirements that the system checks automatically. The Assessor shows the evidence and offers checklist recommendations for self-assessment. If there is insufficient evidence for a requirement, the Assessor shows “no data” and can suggest a next step.
- **Mentor:** Assigns a stage independently based on their observations and the participant's evidence. The mentor can use the checklist.
- **Diagnostician:** Assigns stages 1–4 through a survey in the bot or IWE. The questions follow the checklist. The Diagnostician assesses readiness for stage 5 but does not assign it.

Only a human mentor assigns stage 5 (LR.DEC.2026-12-23-01), using the composite check in §5.2, which requires diagnostic results. New assessments do not remove a previously assigned stage. The owner of the related work manages implementation.

**Cumulative Assessor requirements.** For automatic assignment, the Assessor checks the requirements for the target stage and all lower stages, even when a participant skips stages. Stage 1 has no requirements. Only verified conditions with an unambiguous calculation become requirements. The calculations for new requirements still need verification on the new test stand. The LR program model lists the requirements, checks, and key work products for stages 1, 2, 3, 4, and 5.

**Assessor indicators.** For each indicator it checks, the Assessor shows the person's action, the actual value, the threshold, the time window, and the source of evidence. The Assessor checks a work product through observable creation, updating, completion, or use, depending on what the product requires. The relevant stage map defines the quantitative criteria for specific actions and products. If the Assessor lacks sufficient data, it shows “no data.” If no reliable automatic check exists, it shows a self-assessment question. The Assessor uses signals from text with the participant's consent. For memes and attitudes toward work, the Assessor offers self-assessment prompts without automatically assigning a stage from those signals.

**Self-assessment recommendations.** The participant checklist displays recommendations next to the automatic check results. From stage 2 onward, each stage checklist shows key work products from the previous stage. The participant presents the products at least to themselves and assesses them using the checklist. The Stakeholder Map is a stage 3 work product and appears in the recommendations for stage 4. The Assessor offers recommendations when it assigns a stage and when evidence is insufficient. It determines the stage from the requirements it checks automatically.

**Evidence for stage 3–4 requirements.** The Assessor uses a verified action and information about where, when, and by whom it was recorded. IWE, the learning system, the club, or the bot can provide the evidence. For each requirement, the Assessor verifies the action, the work product, and whether the record belongs to the participant. Opening an interface, posting a message, submitting an assignment, and receiving points each confirm only that specific action.

- **Week plan and outcome of the main work item.** A plan review event links the participant, the week, and the plan version. For stages 3 and 4, the participant must review the plan within the last seven days. Stage 3 also requires evidence that the participant achieved an outcome for at least one item marked as a main work item in the plan. For stage 4, the Assessor checks the plan for completeness against the current work items across projects.
- **Agreed project outcome.** The participant records the outcome they agreed with the recipient and links the work products to the project and the recipient. The platform records acceptance when the recipient explicitly confirms it and links the acceptance to the presented outcome. The Assessor checks that the participant completed the project's work products and separately checks that the recipient accepted the agreed outcome. Both pieces of evidence must refer to the same project. Until verifiable evidence exists for the requirement, the Assessor shows “no data.” The mentor and Diagnostician use their respective assignment methods from §5.1.

#### Systematicity index thresholds

To show the participant's rhythm over a time window, the Assessor counts days of verified study or practice under the rule in §12.2. It counts each calendar date once. The table shows the thresholds from the current calculation for reference. Verification covers the current thresholds and their conversion to whole days. These figures still need verification against days of confirmed practice.

| Stage equivalent of the index | Minimum days in the window | Window |
|---|---:|---:|
| 1 “Sporadic” | 1 | 7 days |
| 2 “Practitioner” | 12 | 28 days |
| 3 “Systematic” | 40 | 56 days |
| 4 “Disciplined” | 72 | 84 days |
| 5 “Proactive” | 161 | 168 days |

The current index calculation reads a broader set of events, including ritual check-ins and qualification degree awards. Before applying the numeric thresholds to the narrower source of practice days, compare the results over the same windows. The owner of the related work compares the calculations before implementation.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation from 8 December 2026

> **Status.** The following describes the calculation in effect since 8 December 2026. The procedure adopted on 18 December 2026 is pending implementation.

**Who receives a stage and what happens when data is missing.**

- The system does not assign a learner stage to people with the Worker degree or higher and does not write a stage log entry for them. It keeps existing entries and continues to show their learner-role diagnostic result (§6.1).
- For everyone else, the system calculates the stage from their actions and diagnostic results using the two paths below. A missing qualification record does not prevent stage assignment.
- If the system cannot calculate a stage, it assigns stage 1, “Sporadic.” This does not lower an already attained stage.
- A first assignment does not count as growth. The system does not notify the participant about it.

```
1. Activity path (Attestor): apply the aggregation rule in §13.3 to the behavior-based characteristics in §13.3b.
2. Diagnostic path (Diagnostician): ask up to five questions about the cp slices to build a cp profile. The stage is cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher value. A low result on either path does not block the other.
4. The system does not lower the stage automatically. A stage records what the participant has attained.
5. Stage 5 requires diagnosis, the composite gate in §5.2, and assignment by a human mentor.
```

**Participants can skip stages (decision of 31 October 2026, based on a shadow run with 55 participants who consented to tracking).** Diagnosis can raise the stage by any number of steps. The decision rejected the tested option of limiting the diagnostic stage to one above the activity stage. The system only calculates stages for participants who consent to behavior tracking.

**Agency counts toward the minimum at every stage (as implemented in `cp_assessment.compute_cp_stage`).** The previous version used only the four core slices to calculate the minimum for stages 1–4 and checked `cp.agt` only for the 4→5 transition.

**Regression (decision of 31 October 2026; regression notifications were not yet in production as of 8 December 2026).** Regression means that the activity path returns a stage below the current stage for four consecutive weekly assessments. While regression continues, the system sends the participant a weekly message: “We see a decline. Please repeat the diagnostic assessment.” The stage does not change. The messages stop when the activity path returns to the current stage. A missing activity signal does not count as regression. The decision removed the previous rule that a bh signal cannot exceed the cp profile. A person with high systematicity (bh.sys=5) and a weak worldview score (cp.wld=2) receives a stage through the activity path. Diagnosis remains an independent way to advance.

**Stage 1 (since 8 December 2026).** The system no longer distinguishes between an administrative starting point and a verified current stage (`current_stage = None` until seven days of observation or a current diagnosis). A participant without data receives stage 1, “Sporadic,” through the same record used for calculated stages. In the two-path calculation, the activity path itself returns this stage as the minimum of the scale. Zero indicator values in the record's evidence show the absence of activity. The system uses a separate “default” flag only when the calculation returns no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for RR

> **Program boundary under the current PD.FORM.003 §5:** Stage 4 marks basic completion of LR. Stage 5 marks advanced completion for participants who reach Proactive within LR. It also confirms readiness for entry to RR. The gate confirms readiness for stage 5, but a human mentor assigns the stage (§5.1). Passing the gate does not enroll the participant or start RR.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp checks below (§12.3 no longer applies to assignments from 15 October 2026; the change was accepted on 20 October 2026); (ii) a transition profile that passes the metric gate with at least medium confidence, based only on the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) current evidence of real change at scope level 2 or higher (PD.FORM.093 §7.2: confidence ≥ medium, with both the change and the diagnostic session within the last three months).

**cp component of the RCS gate:** The transition from stage 4 to stage 5 requires:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (a sustained share of self-initiated actions)

> **Decision of 20 October 2026: align the rule with the implementation.** The diagnostic stage is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`). Stage 5 therefore requires a score of 5 on every slice. This rule replaced the earlier, less strict requirement of ≥ 4 on each slice.
- **TTL gate:** All blocking cp slices have assessments no more than six months old.
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate is not the enrollment gate for a specific RR program.** A Work Development program can separately ask participants to demonstrate an operational cycle in their own AI environment. They enter the environment independently, define a real instance of work and an outcome criterion, delegate to AI within clear limits, save decisions and context, verify the response independently, recover from an interruption, and present the outcome with evidence. This check is not part of `stage5_gate_status`. It does not change `current_stage` or `attained_stage` or make `cp.iwe` or `cp.cre` blocking slices.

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
# Count consecutive, fully observed calendar days ending today.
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

**Stage 5 assignment.** Passing the gate confirms readiness for stage 5 (`stage5_gate_status = passed`; `rr_readiness_status` remains `not_ready` until assignment). Only a human mentor assigns the stage (`stage5_assigned_by_mentor`, decision of 23 December 2026, LR.DEC.2026-12-23-01). Until then, the calculation returns at most stage 4. The calculation takes `stage5_assigned_by_mentor` as an input. This input is the mentor's record assigning stage 5 to the participant. The implementation determines where to store the record.

**Separate states.** `candidate_stage` and `current_stage`, which have the same value, show the current stage supported by fresh evidence. If the seven-day bh window is incomplete, telemetry has a gap, or the core cp profile has expired or is incomplete, both values are `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes a failed 4→5 transition check from one that cannot yet be evaluated. `attained_stage` records the highest stage the learner has reached. It is not a qualification degree. Before the first confirmed assessment, `previous_attained_stage` and `attained_stage` are both `None`. Expiry or a temporary decline can lower the current assessment or make it indeterminate, but neither erases an attained stage. The LR lifecycle stores four independent facts: `lr_basic_result_achieved_at` (first confirmation of stage 4), `lr_advanced_result_achieved_at` (first confirmation of stage 5), `lr_program_completed_at` (the participant completes their chosen trajectory), and `lr_completion_stage ∈ {4, 5}` (stage at completion). If the participant remains in the program after stage 4, the system can record completion at stage 5. If the participant completes the program at stage 4, the system records any subsequent attainment of stage 5 as an advanced milestone without rewriting the historical completion record.

When the mentor assigns stage 5 and all gate evidence is current, `rr_readiness_status = ready`. This readiness is not permanent. Before the participant actually starts RR, the system checks the full gate again, including the TTL of the blocking cp slices and the age of the evidence of real change. Expired evidence or lower scores result in `revalidation_required`, not a retroactive stage reduction. `rr_started` remains a separate historical event. The system records it only if `rr_ready_at_start = true`.

### 5.3 Bottleneck

**Bottleneck for stages 1–4** = the cp slice with the lowest index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and Tailor use the bottleneck to focus content for the quarter. When the participant prepares for the 4→5 transition, the system shows a low `cp.agt` separately as a **transition blocker**. It does not lower an already confirmed stage 4.

> **cp.iwe and cp.cre do not enter the bottleneck calculation.** The Tailor separately reviews the named IWE mastery stages (User 1–3 / Developer 1–3) and recommends how to develop IWE mastery. See §6.3.

### 5.4 Informational cp slices do not block stage assignment

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj describe **the profile, not the stage**. They inform:
- The Navigator's recommendations
- The Tailor's content (cp.iwe and cp.cre → IWE mastery stage names, see §6.3)
- Channel selection (cp.auto → depth of autopilot use)

> **The IWE mastery axes (cp.iwe and cp.cre) are a special case among informational slices.** They have named stages (User 1–3 / Developer 1–3) and links to learner stages. The Tailor shows this two-dimensional development map in the personal guide to recommend ways to build IWE mastery.

---

## 6. How platform roles use the RCS

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and up to one follow-up** (five required slices plus the informational `cp.iwe` slice; 15 November 2026).

#### User-facing language rules for every interface

The Diagnostician uses plain language. Do not show users internal codes or fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, code expressions, or internal labels such as TTL, CAT, and RCS. Use them only to calculate and record the result.

- Ask questions **one at a time**. Do not show the full survey, all the rubrics, or an instruction such as "Add an artifact for each score" upfront.
- Before the first question, say: "I will ask six short questions, one at a time. I may ask one follow-up. Choose the closest answer. If none fits or you are not sure which to choose, answer in your own words. Here, practice means something specific you do to develop yourself: planning, keeping notes, trying a method, or reviewing a result. A wrap-up is a quick check of what worked and what to change."
- Use the numbers 1–5 only to make the options for the current question easy to select. After the user chooses, acknowledge their answer in plain language rather than repeating the slice code.
- Replace "artifact" in user-facing text with a concrete example: a Time Accounting entry, a weekly wrap-up, a review of a decision, or a finished piece of work.
- Refer to `bottleneck` as "growth priority" or "what is most limiting your progress to the next stage right now."
- Save the result "in your IWE development profile." Do not show the technical name of the data store.
- Explain the limit on reassessment this way: "You usually take this assessment no more than once every seven days, so a passing mood does not skew the result." Do not use the word "cooldown."
- If the date of the previous assessment is unavailable, do not burden the user with a long warning about a technical check. Ask one short question: "Have you taken this assessment in the last seven days?" If yes, show the current result and suggest coming back later. If no, continue.
- Ask everyone about initiative (`cp.agt`). Agency counts toward the minimum at every stage. This decision superseded the rule that it applied only to the 4→5 transition.
- Check the wording against the registry of concepts and kinds. A task or a situation is not a system. Do not describe principles or rules as if they act. Use one kind per list.

> **CAT principle (Computerized Adaptive Testing):** Start at the **middle level (stage 3)**, not stage 1. Starting experienced users at the beginning adds friction without yielding useful information. A score ≥ 3 skips Phase 2. A score ≤ 2 triggers a bottleneck follow-up in Phase 2.
>
> **Two modes:** Platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons, 1–5). Coaching mode, led by a human trainer, uses open questions.

**Phase 1. Initial assessment** (six questions: five required slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 reference point) | Rubric, 1–5 |
|---------|--------------------------------|-------------|
| **cp.rhy** | "How regularly do you make time for self-development and record what you achieve?" | 1: I do it sporadically; 2: I come back to it now and then, without a schedule; 3: I do it every week and track how much time I spend; 4: I do it most days and regularly review the results; 5: I do it every day, missing no more than one or two days a month |
| **cp.wld** | "What guides you when you make an important decision?" | 1: I mostly go with my first instinct; 2: I try different options without a consistent approach; 3: I deliberately follow my principles; 4: I make my views on life explicit and identify the best methods that fit them; 5: I work through the decision step by step and check it against my principles. I change a principle or method when experience shows it does not work |
| **cp.skl** | "How do you choose and apply a self-development method to a real task?" | 1: I act on autopilot; 2: I think about how to proceed but do not settle on an approach; 3: I follow an existing instruction, method, or algorithm; 4: I choose from several approaches and adapt one to the situation; 5: I create or improve approaches and test whether they work better in practice |
| **cp.int** | "How do you make sense of a complex situation involving several people or systems?" | 1: I do not yet use a specific approach; 2: I know some concepts but do not use them; 3: I identify the participants, their roles, and their boundaries; 4: I build a coherent account of the goals, constraints, and interactions; 5: I use this approach for every unfamiliar situation at work and in life |
| **cp.agt** | "What share of your tasks in the past month did you start on your own initiative?" | 1: I have not thought about it; 2: Other people assign almost everything, and I only occasionally start something myself; 3: I initiate about half; 4: I initiate most of them; 5: I initiate almost all of them (more than 80%) |

One file, PD.FORM.089-survey.yaml, holds the live questions and answer options in plain language, based on these rubrics. The Learning Context Service runs the survey from a snapshot of that file. The bot, website, and VS Code display the service response. Until the bot and the `/diagnose` skill switch to the service, they retain their own copies. When you edit a question, update the file and both copies.

**Survey version.** Answer 5 describes the level of the characteristic itself. Five answers to main questions and two follow-up answers (`cp.int`, `cp.agt`) changed. Helping or influencing others measures scope (§13.1, general rule 3). For stage 5, scope requires separate confirmation (§5.2, condition iii). The survey records answers to the new wording under `v6.2` and earlier answers under `v5.0`. It does not recalculate earlier scores. Each assessment remains based on the version the user answered. This change did not affect the baseline index rubrics in §4. Passing on a method remains evidence of mastery at index 5 in those rubrics, not a condition for choosing a survey answer.

**Version `v6.3` (after testing on the website).** This version changes the rhythm question and the answers about decisions (3–5), choice of approach (1–3), Systems Thinking (5), initiative (1–2), and the work environment (1 and 5). It also changes answer 5 in the follow-up on responsibility. Following an existing instruction now scores 3 rather than 2, so some people receive a higher `cp.skl` score than before. Results from `v6.2` remain valid. Do not ask people to retake the survey because the wording changed.

If all four scores are ≥ 3, skip Phase 2.

Assess `cp.skl` with a separate question. Rhythm and mastery may correlate, but neither slice determines the other. The pilot decided on 20 October 2026 to ask everyone about `cp.agt`. `bh.agn` remains an independent behavioral signal.

**Phase 2. Bottleneck follow-up** (1–2 questions, only when a candidate scores < 3)

The follow-up answer replaces the slice score but cannot raise it above 4. The follow-up measures a related indicator. For `cp.agt`, it measures responsibility for the outcome, not the share of self-initiated tasks. Only the main question can yield a score of 5.

| cp slice | Follow-up question |
|---------|-------------------|
| **cp.rhy bottleneck** | "After a long break, for example because you were ill or had an urgent deadline, how long does it take you to get back into your rhythm?" |
| **cp.skl bottleneck** | "Show me the last time you used a method. What task were you tackling, why did you choose that method, and what changed?" |
| **cp.wld bottleneck** | "Have you ever had to explain an important decision to someone? Did you describe what happened, or explain how you chose which roles to take on?" |
| **cp.int bottleneck** | "Can you show me something you wrote or drew that uses terms such as role, boundary, or interface?" |

**Phase 3. Cross-check independent bh signals** (0 questions, automatic in platform mode)

The Diagnostician requests bh data from the Attestor (DP.ROLE.041). `bh.*` neither overwrites `cp.*` nor substitutes for a survey answer. Agreement increases confidence. A discrepancy prompts a follow-up question or a review of the artifact. Until a material discrepancy is resolved, the assessment remains `indeterminate`; it does not rise automatically.

| bh signal | Cross-check against | Rule |
|-----------|-----------------|---------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time gives a reason to check rhythm and mastery of the method. It does not prove their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps support or contradict the user's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | Two independent measures of agency. Do not treat the codes as equivalent or copy the values automatically |

> **Coaching alternative (without Activity Hub):** Reviewing artifacts provides evidence for assessing confidence. Examples include Git repositories, Week Close and Day Close records, speech analysis, and work product contexts. This review does not create `cp.*` values automatically or replace a diagnostic question.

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
# The pilot decided on 20 October 2026 that cp.agt counts toward the minimum at every stage. Stage 5 requires a score of 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre inform recommendations and do not block stage assignment.
# current_stage comes from the full calculation in §5.2. A mentor-assigned
# stage 5 with a current gate yields "Developer-3". An expired profile does not receive a misleading current label.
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

**Admission table: learner stage → program phase** (Personal Development (LR) practicum README, "Defense Checklist"; 15 November 2026). Calculating the learner stage and admitting someone to a program phase are separate decisions. The table only maps an already calculated stage to a phase.

| Stage | Program phase | Transition the phase prepares for |
|---|---|---|
| 1 Sporadic | S0 "Rhythmicity" (stage 1 also allows entry to S1) | 1 → 2 |
| 2 Practitioner | S1 "Composure" | 1–2 → 3 |
| 3 Systematic | S2 "Agency" | 3 → 4 |
| 4 Disciplined | S3 "Systematic Practice" or direct entry to Work Development (RR), after a consultation in IWE or with a mentor | 4 → 5 |
| 5 Proactive | Work Development | — |

The previous formula, "stage N → stream S N," placed participants one phase too far ahead and pointed to a nonexistent S4 phase. It no longer applies.

**Worker qualification degree and above.** Stages 1–5 and phases S0–S3 apply only to the learner role (PD.FORM.105 §2). For a person with a Worker qualification degree or above, the assessment gives two separate answers:

1. **Program based on qualification degree.** The qualification degree, not the assessment, determines the program (PD.FORM.105 §3, §5). Worker, Strategist, Specialist, and Practicing Professional: Work Development. Master: Research Development (IR) or another cycle of Work Development. Reformer: Research Development or the Outreach Program. Change Agent (a revolutionary, also called "Revolutionary" or "Public Figure" in some records): the Outreach Program.
2. **Learner role.** This answer describes what the assessment shows. All scores of 5, or a confirmed stage 5, mean there are no gaps and no additional phase is needed. At stage 4, the person can also take S3 and can consult IWE or a mentor to decide whether to do so. At stages 1–3, show the stage and the weakest slice, and recommend the Personal Development phase from the table as an additional option.

Tell people with a qualification degree that the assessment measures their learner role: how well they develop themselves and their AI environment. It neither changes nor confirms their qualification degree. Do not show them the note on stage 5 indicators. If qualification data is unavailable, show the result for the learner role.

This block determines placement within the basic Personal Development streams. Initial confirmation of stage 5 requires the full gate in §5.2 and assignment by a human mentor. A learner can reach stage 5 in the advanced Personal Development trajectory. If the full gate is current and the mentor has assigned stage 5, `rr_readiness_status = ready`. Record the handoff and the start of Work Development separately. A cp profile alone cannot assign stage 5 by bypassing the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` for all five required slices (the four core slices plus `cp.agt`), regardless of the current score. This rule took effect on 20 October 2026. Previously, `cp.agt` applied only to the 4→5 transition. An expired core profile sets `stage_evaluation_status = indeterminate` rather than lowering `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum interval between reassessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than 7 days old, show the current result and suggest returning after the interval. Do not force a reassessment. Use the user-facing explanation above, not the word "cooldown."
- For stage 4 and above: `bottleneck_slice = None`. All five required slices, including `cp.agt`, score ≥ 4. The differences are too small for the bottleneck used at stages 1–4 to be useful. `cp.agt` no longer blocks the transition on its own: agency is part of the shared minimum. The old runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: 6 months, unchanged.

**Internal Diagnostician output** (do not show it to the user as written):

```
Stage: 3 (Systematic) → program phase: S2 "Agency" (recommended_stream: S3 — internal code)
Skip: start at stage 3 (skip_to_stage=3, no need to start at S1)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
4→5 gate: cp.agt=3 (does not yet apply at stage 3)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE mastery stage at stage 3: "User-3 + Developer-1" (label derived from the learner stage, §6.3)
Actual vs. expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — recommend that the Tailor suggest learning to build extensions (cp.cre 0→1)
valid_until: 2026-11-17
Gap to stage 4: strengthen cp.skl (Self-Development Methods, baseline 2→3)
```

**User-facing output:**

```text
Your current stage is "Systematic" (3 out of 5).

What you do well: [1–2 points in plain language].
Growth priority: [one clear point with no internal code].
Recommended action: [one specific action].

I saved the result in your IWE development profile. It is usually best to wait at least seven days before taking the assessment again.
```

### 6.2 Navigator (MIM.R.007)

The Navigator uses the bottleneck to set the quarterly focus. The goal is to raise the baseline index of the bottleneck cp slice by one point.

### 6.3 Tailor (MIM.SOP.001)

- The quarterly content focus comes from the bottleneck among the four core cp slices: cp.rhy, cp.wld, cp.skl, and cp.int.
- When preparing for the 4→5 transition, `cp.agt < 4` prompts a separate recommendation on agency. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel. The degree of autopilot use determines the content type.
- cp.int: For 3→4, build capacity through M4 in Personal Development. For 4→5, continue on the advanced Personal Development trajectory to prepare for Work Development.

**The IWE mastery stage depends on the learner stage, not the cp index.** Source of truth:

| Learner stage | IWE mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (both apply at the transition) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintains proficiency) | 2 |
| 5 Proactive | **Developer-3** | 3+ (passes proficiency on to others) | 3 |

**Ladder principle:** At stages 1–2, the person learns to use the environment. The leading axis is managing it. Stage 3 marks a change: the person reaches User-3 and starts Developer-1 at the same time. At stages 4–5, the leading axis is building (Developer-2 → Developer-3). The person maintains proficiency in use at level 3 or above.

**What the Tailor shows in the personal guide** ("IWE Mastery Stage" block):
- The current IWE mastery stage name, based on the learner stage in the table above.
- The actual cp.iwe and cp.cre values measured by the Diagnostician.
- The gap against expectations. If cp.iwe or cp.cre falls below the expected value, highlight what to improve.

**Tailor recommendation logic:**

1. If the actual cp.iwe value falls below the expectation for the stage, recommend content on mastering routines (Day Open, Day Close, Week Close, and routing).
2. If cp.cre = 0 at stage 3 or above, recommend content on basic environment customization (settings, first pack sections, and extension files) as an introduction to the Developer-1 role.
3. If cp.cre falls below the expected value at stage 4 or 5, recommend content on building more advanced components (pack domains, MCP tools, and extensions).
4. If the profile meets or exceeds expectations, recommend content for the next mastery stage or ways to broaden the foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block learner stage assignment.** They inform recommendations. The dual RCS gate determines stages 1–4 (§5.1). Stage 5 additionally requires the full Proactive gate (§5.2) and assignment by a human mentor, regardless of whether Work Development has started.

### 6.4 Orchestrator

The Orchestrator sees the full cp profile and bh metrics (§12). Triggers for adjusting the day:
- A sharp deviation in bh.sys from the norm prompts a protective response to restore the rhythm.
- A bh.stb signal (maximum gap) prompts a suggestion to resume with a short session.

---

## 7. Links to other formalizations

| Item | Link to RCS |
|---------|-------------|
| **PD.FORM.088** (Potential) | The quartet for each cp slice follows the four levels in §2 |
| **PD.FORM.080** (Matrix) | The two lines in §3.1 define the core cp slices. §7.1 defines the full gate for the 4→5 transition |
| **PD.FORM.087** (Trajectory) | cp.agt contributes to the gate for stage 5, Proactive |
| **PD.FORM.003** (Stages) | Describes the stages and the program boundary: stage 4 completes basic Personal Development; stage 5 completes advanced Personal Development and establishes readiness for Work Development. Starting Work Development is a separate event |
| **PD.FORM.093** (Proactive Profile) | The characteristic metric gate and the real change gate for stage 5 and readiness for Work Development |
| **PD.FORM.001** (Two Objects) | cp.wld/cp.int = worldview; cp.rhy/cp.skl/cp.iwe = mastery |
| **D.139, D.140, D.141** | Prerequisite distinctions: system, characteristic, role |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs. cp.auto) |

---

## 8. Known gaps in the current version

1. **cp rubric calibration.** Pilot testing needs to validate the baseline index rubrics, especially the boundaries between indexes 3 and 4 and between 4 and 5. Status: **awaits v5** (pilot testing, summer 2026).
2. **cp.knw (Systemic Knowledge).** The rubrics are a minimal, domain-independent version. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the Work Development program is designed.
3. **cp.agt measurement.** `wp_created` lacks the `initiator` field. The MVP treats all wp_created events as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl without actual_hours data.** Activity Hub needs an update to include actual time in wp_completed. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **No automatic TTL for cp slices.** The Diagnostician must check the date of the last assessment manually. An automatic TTL trigger is pending.
6. **cp.auto and cp.exo are hard to distinguish.** In a real assessment conversation, the boundary between autopilot and exoskeleton is not clear. The MVP asks, "Can you explain it without saying 'AI told me'?"
7. **Downstream calculators have not migrated to v5.0.1.** The current code still uses the old cp confirmation and routing rules. The migration needs to cover `current_stage = NULL` until a full week of bh observations and a current core cp profile are available; `activity_domain` as the source for practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` before initial confirmation. Until that migration and consumer verification are complete, this version remains a normative draft. It does not claim that automatic assignment of stages or readiness for Work Development uses the new gate.

---

## 9. Roadmap

| Iteration | Scope | Status |
|----------|-----------|--------|
| v0 | Structure, 7 cp slices, quartets, and the stage rule | ✅ Done (21 April) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, and M4 | ✅ Done (21 April) |
| v2 | Rubrics for M3, IT, and A; Diagnostician measurement algorithm | ✅ Done (4 May) |
| v3 | MVP bh model (5 characteristics): §12 and minimums matrix. stage_config.py. Pilot testing | ✅ Done (14 May) |
| v4 | Race Car Ontology in §1; 13 cp slices in §2 and §4; 7 bh characteristics in §12 (bh.stb and bh.scl); dual gate in §5; K2/K4/Z2/Z4 fix | ✅ Done (15 May) |
| v4.1 | bh.inv self_report source extension: 4 source values for slot_logged | ✅ Done (15 May) |
| v4.2 | §6.1 updated: CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, and the formula for cp_confirmed_stage, skip_to_stage, and recommended_stream. Implementation: DP.ROLE.042 | ✅ Done (16 May) |
| **v5.0** | Moved cp.iwe from required to informational (§2, §5.1–5.4, §6.1, §6.3). Added IWE mastery stage names on two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Added links to learner stages as recommendations. The Tailor receives a two-dimensional IWE mastery map for recommendations. **Breaking change:** The required core array for stages 1–4 shrank to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt became a conditional fifth slice for the 4→5 transition only. The downstream stage_evaluator did not change because it uses bh, not cp | ✅ Done (17 May) |
| **v5.0.1 (for accounts without an entry in the stage log)** | Aligned the program boundary with PD.FORM.003: stage 5 can complete the advanced Personal Development trajectory and establish readiness for Work Development, but it does not start the program. The 4→5 transition has a dedicated gate with no bypass for assigning stage 5. Added PD.FORM.093 checks | Formalization ready (25 August). Applies to accounts without an entry in the stage log (§13.6) |
| **v5.0.2 (user-facing language)** | Established browser assessment display rules: one question at a time, no `cp.*`, `bottleneck`, TTL, or table names. Rewrote rubrics in terms of observable behavior and explained reassessment without the word "cooldown." The new anchors may shift self-assessments relative to the previous terse wording. Check comparability in the next validation and recalibrate the thresholds if necessary | Formalization ready (26 September). Formula and thresholds unchanged |
| **v6.0 (§13; version in header since 31 October 2026)** | Combines the bh/cp catalog with 4 characteristics from PD.FORM.093 into one catalog of 9. The decision on 15 October set the rollout: five personal characteristics are included, four determine the gate, environment capabilities come in phase 2, and three characteristics are auxiliary. The consistent profile rule replaces the minimum rule for stage assignment | Formalization ready (13 September). In production calculation since 15 October 2026; `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: six questions, with `cp.agt` for everyone, in line with the 20 October decision in §2, §4, and §6.1. Live questions use plain language and follow the registry of concepts and kinds. Replaces "stage N → stream S N" with an admission table mapping learner stages to program phases. Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization ready. In the bot and service since 15 November 2026 |
| **v6.0.2 (15 November 2026)** | §6.1: for Worker qualification degree and above, show the program based on qualification degree and a separate result for the learner role. Stage 4 allows S3 or direct entry to Work Development after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization ready. Implementation awaits merge |
| **v6.0.3 (21 November 2026)** | §13.1: general measurement rules (bearer, "no data," scope, pack, and Scale Specification). §13.1.2: four distinct objects of agency instead of the 13 September consolidation, share of decision-making, and cross-check with PD.FORM.113. §13.1.3: quality of evidence and conversation records. §13.2: explicit status of the sources for agency, maturity, systematic practice, productivity, resource capacity, and stress tolerance. Notes discrepancies for `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.0.4 (21 November 2026)** | Removes the characteristic count from the §13 heading. Adds §13.1.7 and the Curiosity catalog row (named on 21 November; excluded from the stage calculation and graduate profile by the decisions of 20 and 21 November). §13.1.5 defines environment capability scores 3–5 through functions of the environment. The pair is the bearer. General rules clarify the bearer and how the Scale Specification treats an accepted agent suggestion. Updates potential based on item 13 of the 20 November decision (§13.1 and §13.7, item 2). Clarifies the 4→5 gate (item 3). Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.1 (8 December 2026)** | §5.1 enabled in production calculation. The system does not assign a learner stage to people with a Worker qualification degree or above. No data means stage 1, with no distinction between an administrative starting point and the current stage. The system does not notify the participant of the first assignment. §12.2: task answers and submitted tables in the learning system count toward practice days and methodical practice |
| **v6.1-draft (31 October 2026)** | §5.1 replaces the dual gate with two independent routes to stages 1–4: activity and assessment. The higher result wins. The assigned stage does not decrease. A decline triggers a message once a week. Stage 5 is available only through assessment. New §13.3b, "Activity Route" (composure, agency, and clarity). A shadow run took place on 31 October with 55 consenting participants. The code is behind a feature flag in the activity-hub branch. It has not merged into main and is not enabled | ⏳ Awaiting activation |
| **v6.2 (20 December 2026)** | §6.1: answer 5 in five main questions and two follow-ups describes the characteristic level, not scope. Follow-ups score no higher than 4. The system records the survey version with the answer. Aligns the `cp.agt` "Collection Method" row in §4 | |
| **Survey v6.3 (26 December 2026)** | §6.1: updates question and answer wording after testing on the website. Following an existing instruction scores 3 on `cp.skl`. Calculation model and thresholds unchanged | |
| v5.1 | Domain-specific cp.knw rubrics, automatic TTL for cp slices, bh.scl with actual_hours, and cp.agt with the initiator field | ⏳ Pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage × Direction Matrix (two lines in §3.1; full 4→5 gate in §7.1)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — Personal Development to Work Development Transition Profile: characteristics and real change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (worldview and mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: defines the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — The third, broader formalization of agency (§13.1.2). The cross-check is deferred
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr). Family A refers to the characteristic list from before the reform. The Cascade Map lists the update in §13.7, item 8
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics derived from Activity Hub events provide an automatic signal for the Attestor. This signal does not replace the Diagnostician or create cp values. The result for stages 1–4 still requires the combination in §5.1.
>
> **Coding:** `bh.` = behavior (behavioral metrics from events). `cp.` = capacity (potential measured through the Diagnostician's rubrics). Old codes S/T/M/W/A → bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Metric |
|-----|----------------|-----|-----|------------|
| **bh.sys** | Regularity | Mastery | Required | `self_dev_days_per_week` — average days per week in a rolling window |
| **bh.inv** | Time Investment | Mastery | Required | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | Compensatory | `methodical_events_per_month` — instances of method use per month |
| **bh.awr** | Awareness | Worldview | Primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | Primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Scale of Activity | Mastery | Informational | `scale_score` — work products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | Gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Type distinctions.** "Required" means a zero score blocks stage assignment. "Compensatory" means a low score does not block assignment if other scores compensate for it. "Primary" means the characteristic has the greatest weight on the worldview axis. "Gate" means the characteristic adds a threshold to the stage calculation.

### 12.2 Metrics and rubrics

#### bh.sys — Regularity

**What it measures:** Regularity of self-development. `git_commit`, `wp_created`, and `coding_time` are work activities and do not count.

**Window:** The window grows with the stage. The Proactive stage uses a 24-week window to demonstrate stability over time.

**Set of substantive events, `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

Use this set to classify the meaning of events. Count practice days separately using the rule below. Exclude Day Open and Day Close markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) from the count of confirmed learning and practice days. A substantive action on the same date counts if it has a separate confirmed event.

**The only source of `practice_day` for `bh.sys` and `bh.stb`:** a confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date once, regardless of the number of events. This implements D.146 and aligns with the Event Model in PD.FORM.095: a marker can accompany practice but does not replace it.

| Index | Corresponding stage | Threshold, days/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **6.7 days per week over 24 weeks gives a threshold of 161 practice days.** In a 168-day window, this allows up to seven days without practice.

#### bh.inv — Time Investment

**Sources (K4 fix):** only `slot_logged.hours` + `lesson_completed.duration_minutes/60`.

> **K4:** The calculation excludes `coding_time` (WakaTime) because it covers all repositories, including work repositories. Only learning events count. The thresholds account for underreporting by these sources.

**K4 uplift (15 May):** `slot_logged` accepts these `payload.source` values:
- `active` — manual entry via `/slot N` after actual practice
- `self_report_backfill` — one-time onboarding entry of average time for a past period
- `self_report_daily` — answer to the Day Close prompt if no slot time is logged for the day
- `self_report_weekly` — answer to the Week Close prompt for time not captured elsewhere

All four sources count equally for bh.inv. `coding_time` remains excluded because it measures all repositories and does not identify learning. Self-reports count because the user explicitly and deliberately reports the time.

**bh.sys and bh.stb do not include self-reported events or ritual markers.** They count only confirmed domain activity under the `practice_day` rule above. Self-reporting provides evidence of time, not regularity. Counting it for both would inflate two metrics from one input.

**Editing historical records:** UPDATE `payload.hours` in the existing event (overwrite, MVP). Corrective events in an immutable event log remain in the backlog if an audit trail is needed.

| Index | Corresponding stage | Threshold, hours/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Metric:** Count events over 30 days of these types: `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. The pilot decided that task answers and completed tables in the learning system count from 8 December 2026. Count the submission, not its text.

| Index | Range |
|--------|----------|
| **0** | 0 |
| **1** | 1–3 per month |
| **2** | 4–10 per month |
| **3** | 11–25 per month |
| **4** | 26–50 per month |
| **5** | > 50 per month |

#### bh.awr — Awareness (worldview score)

**Window:** 30 days (Z4, explicitly set in `AWR_WINDOW_DAYS = 30`).

**Metric:** Weighted sum of reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable indicators |
|--------|----------------------|
| **0** | No reflections |
| **1** | Isolated reflections |
| **2** | Starts to notice patterns. Uses systems language occasionally |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes roles and methods |
| **4** | Uses clear systems language. Sees how their own actions fit into systems |
| **5** | Helps other people develop a systems view |

#### bh.agn — Agency

**Metric:** Weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable indicators |
|--------|----------------------|
| **0** | No self-initiated actions |
| **1** | 1–2 self-initiated actions per month |
| **2** | Several self-initiated actions, including at least one independent work product |
| **3** | About 50% of tasks stem from personal goals. 1–2 active work products |
| **4** | Several independent work products. Acts under uncertainty |
| **5** | Sets the agenda for the people they work with closely |

**Discrepancy with §13.1.2 (21 November 2026).** Events have no initiator field (§12.5, item 1: all `wp_created` events count as self-initiated). The rubric therefore confirms neither initiative nor the person's share of decision-making. The current index measures the volume of work product and Strategizing events. Level 5 measures scope (§13.1, general rule 3). The rubric remains in place until the initiator field is available, calibration is complete, and the replacement defined in the Scale Specification is ready.

#### bh.scl — Scale of Activity

**Metric:** Sum `actual_hours` from `wp_completed` events over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl should measure actual time spent on work products (actual_hours from the wp_completed payload), not the budget declared at creation. Without the `actual_hours` field in the event, it uses a fixed weight as an approximation. The field still needs to be added.

**Informational characteristic:** It does not block a stage in the current MVP. The Navigator uses it to assess the scale of learners' activity at stage 3 and above.

#### bh.stb — Stability

**Metric:** Longest gap without a confirmed `practice_day`, measured in days over the stage's accounting window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency (how many days out of seven). bh.stb measures the longest break. Both matter: a person can have high bh.sys and low bh.stb if they take one three-week break.

**bh.stb normalization:**

| bh.stb index | Maximum gap | Corresponding stage |
|:---:|:---:|:---:|
| **5** | ≤ 1 day | Proactive |
| **4** | 2–3 days | Disciplined |
| **3** | 4–7 days | Systematic |
| **2** | 8–14 days | Practitioner |
| **1** | 15–30 days | Sporadic |
| **0** | > 30 days | — |

**STB_GATE** (minimum bh.stb for stage assignment): stage 2 ≥ 1, stage 3 ≥ 2, stage 4 ≥ 3, stage 5 ≥ 4.

### 12.3 Stage minimums matrix

> **This matrix no longer determines stage assignment as of 15 October 2026.** The production calculation (`stage_evaluator`) determines the stage using §13.3 (`derive_stage_v6`). The system calculates the matrix below only to compare v5 and v6 (`evidence.v5_computed_for_comparison`) and retain a fallback for rollback. Accumulated hours no longer act as a hard gate. They remain a recommendation until an indicator shows whether time tracking is connected. The model owner accepted this on 20 October 2026.

| Characteristic | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **bh.sys** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **bh.inv** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **Accumulated hours** (hard gate) | — | ≥ 20 h | ≥ 48 h | ≥ 120 h | ≥ 161 h |
| **bh.met** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.awr** | — | — | ≥ 2 | ≥ 3 | ≥ 4 |
| **bh.agn** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.stb** (gate) | — | ≥ 1 | ≥ 2 | ≥ 3 | ≥ 4 |

> **bh.met ≥ 4 for stage 5.** The earlier threshold of ≥ 3 was too low for someone at the Proactive stage, who formalizes knowledge daily.

**Normalization: bh.sys / bh.inv** — evaluate multiple windows and take the highest index whose threshold is met:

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

  s=bh.sys, t=bh.inv, m=bh.met, w=bh.awr, a=bh.agn — indexes 0–5.
  total_hours — accumulated hours (only slot_logged + lesson_completed, K4).
  stb=bh.stb — stability index (max-gap).

  Gates in order:
  1. Mandatory: s==0 or t==0 → stage 1
  2. Minimums matrix (above): all 5 bh values ≥ minimums → bh candidate
  3. Accumulated hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment requires a full week of bh observations. With a current profile for all five required slices, the result is `min(recommended_stage, cp_floor)` (§5.1). A value of 5 means only `stage5_bh_gate_status = passed`. The system also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, and `form093_real_change_gate_status = passed` (§5.2). A human mentor must assign stage 5. Without that assignment, the calculation returns no more than 4. Check the actual start of Work Development separately.

### 12.3a Target rhythm by stage (Navigator)

The Navigator shows the person a "target rhythm for stage N" as a guide:

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Get started with practice |
| 2 Practitioner | 4 | Practice regularly |
| 3 Systematic | 6 | Master the methods |
| 4 Disciplined | 10 | Sustain the work |
| 5 Proactive | 10 | Meet the full target |

These numbers are not bh.inv thresholds (see §12.2). They provide a **rhythm target** for notifications and guides. The bot includes the relevant target in its notification when the learner changes stage.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **single source of truth** for the Attestor thresholds. The implementation in `stage_config.py` mirrors it. Version v5.0.1 aligned the stage 4 thresholds with PD.FORM.001 and PD.FORM.003: 10 hours per week and 120 accumulated hours. The current runtime still mirrors the old thresholds of 8 hours per week and 96 accumulated hours. Until a separate code change and regression check are complete, this remains a known migration gap. Do not assume the runtime uses the new thresholds.

| Threshold or rule | Pack source | Code mirror |
|---|---|---|
| Calculation windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Accumulated hours (CUMULATIVE_HOURS_GATE) | §12.3 matrix, "Accumulated hours" row | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb block | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr, "Window: 30 days" | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| W_WEIGHTS / A_WEIGHTS | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** Update the rule here first, in a pack commit. Then mirror it in `stage_config.py` in a code commit that references the pack commit. Reverse the order (code → pack) only to mirror a formula bug fix, not to change values.

### 12.4 Cross-check bh. ↔ cp. (§4)

| bh characteristic | cp slices for independent cross-check | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare frequency with the user's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time gives a reason to check rhythm and mastery of the method. It does not prove either |
| bh.met | cp.iwe + cp.knw | Compare the count of method-related events with how well the person manages IWE and uses knowledge |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for checking worldview and thinking |
| bh.agn | cp.agt | The first counts events. The second is a self-assessment of the share of self-initiated actions. Neither measures the person's share of decision-making (§13.1.2, clarified on 21 November 2026). A discrepancy requires follow-up |
| bh.scl | cp.agt + cp.traj | The scale of work products provides evidence for questions about agency and trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person restores their rhythm |

No row in the table assigns a value from `bh → cp`. Agreement increases confidence. A material discrepancy prompts a follow-up question, an artifact audit, or an `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn without initiator.** `wp_created` lacks the `initiator` field. The MVP treats all wp_created events as self-initiated.
2. **bh.inv excludes WakaTime.** WakaTime covers all repositories. A valid bh.inv uses slot_logged (4 source values: active and self_report_*) plus lesson_completed.
3. **rcs-collector does not implement bh.stb.** stage_evaluator.py does not query max_gap. Add the query in a future update.
4. **bh.scl without actual_hours.** The calculation uses a fixed weight instead of actual time. The event still needs the field.
5. **No automatic TTL for cp slices.** The Diagnostician checks validity manually. An automatic trigger is pending.
6. **The runtime does not implement the dedicated stage 5 gate.** Do not treat current calculators as implementations of §5.2 until a separate migration and regression check verify that the gate fails closed.

## 13. v6.0 model — consistent characteristic profile

> **Status:** `draft`, `implementation_status: partial`. The §13.3 formula went live on 15 October 2026, with four characteristics determining the gate (§13.1). The two-route rule in §5.1 went live on 8 December 2026. Environment capabilities (phase 2) and time invested in new activities as a condition for stage assignment (§13.3a) are not enabled. This model is versioned alongside §1–12 (v5.0.1). Sections 1–12 apply to accounts without an entry in the stage log (§13.6). Each rule lists its own status.

### 13.1 Characteristic Catalog

The table below lists the characteristics of the competency axis (`mastery`). The axis includes curiosity as of 21 November 2026. The list is not a model invariant: the pilot can add or change characteristics. Each characteristic has aspects. An aspect refines a characteristic rather than introducing an independent counter. The rule is “one indicator, one home.”

| Characteristic | canonical_id | Definition (one line) | Type (personal/environmental) | Status in production calculation |
|---|---|---|---|---|
| Composure | `composure` | Keeps attention and work on the chosen focus and returns to it after distractions within a slot, day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | Personal | In the profile; gates the stage |
| Agency | `agency` | Sets the direction of activity, makes decisions, and initiates changes with their consequences in mind | Personal | In the profile; gates the stage |
| Worldview maturity | `maturity` | Shows how well-developed a person's views of themselves, the world, and development are through the reasons they give for decisions | Personal | In the profile; gates the stage |
| Systematicity | `systematicity` | Uses system descriptions to examine and change the objects of activity | Personal | In the profile; gates the stage |
| Tool readiness | `tool_readiness` | Measures whether the tools needed for the activity are available, suitable, and operational | Environmental | In the catalog; phase 2, no source yet |
| Clarity | `clarity` | Combines worldview and systems thinking in a working artifact rather than repeating terminology | Personal; `gate` in `PD.FORM.093` | In the profile; does not gate the stage (clarity bridge, decision of 15 October 2026) |
| Productivity | `productivity` | Measures the value produced per unit of time | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Resourcefulness | `resourcefulness` | Mobilizes available resources for an activity | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Curiosity | `curiosity` | Shows a sustained drive to understand the unfamiliar, seek out new things, and ask questions without external prompting. Treats what is unclear as something to explore, not as a threat (scale specification option A, §11.1, selected on 20 November 2026; the pilot named it on 21 November 2026; §13.1.7) | Personal | In the catalog; excluded from the stage calculation and the graduate profile in `PD.FORM.093`; no source |
| Stress resilience | `stress_resilience` | Returns to a working state after an emotional disruption. For the measure and its boundaries, see `PD.FORM.093`, card 8, §3.2 (clarified on 21 November 2026; previously “handles pressure without interrupting practice”) | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |

**Status legend.** “In the profile” applies to exactly five personal characteristics. “Gates the stage” means the characteristic counts toward the stage minimum.

**Terminology clarification (14 September 2026; updated on 31 October 2026).** “In the profile,” “gates the stage,” and “supporting” describe how a characteristic participates in THIS model's stage calculation (§13.3). This is a separate axis. In the “Status in production calculation” column, “gates the stage” means “counts toward the stage minimum.” It does not reuse the term `gate` from `PD.FORM.093`, where the term refers to a composite condition for advancing to stage 5 (§5.4 of that document). The clarification of 21 November 2026 confirms that this condition applies to stage 5, not to a qualification degree. Threshold values are set through calibration. `PD.FORM.093` calls clarity a gate. In this model, clarity is in the profile but does not yet gate the stage because of the clarity bridge (decision of 15 October 2026). The column keeps the two sets of statuses separate.

**Two meanings of “tool readiness.”** The platform state axis `belonging` (tiers T0–T4) has the same name. It describes what the system knows about the user and is not a characteristic. On 13 September 2026, the pilot rejected renaming the characteristic because the term had already been used with the Composure practicum cohort at its kickoff meeting that day. Context distinguishes the two entities; their names do not.

**Measurement structure (the “quartet” in FORM.088 §2).** Every characteristic in both the v5 catalog and this v6 section uses four elements: characteristic / indicator / value (current + baseline) / potential (best demonstrated value and the conditions under which it was demonstrated). The characteristic, indicator, and value stay unchanged (see §13.2). `PD.FORM.088` §2 defines potential: record it for the entity being measured. Do not transfer the pair's result to the person unless the person's share in the decision can be identified. See §13.7 item 2 for how to record it for each characteristic.

**General measurement rules (recorded on 21 November 2026).** These rules apply to every characteristic in the catalog. Each characteristic section provides only references and details specific to that characteristic.
1. **Entity being measured.** The learner stage measures the person: “They show the same qualities even without tools.” Use three tests to attribute an indicator (criterion accepted on 20 November 2026). Remove the AI environment for the full measurement window. If the indicator persists, it belongs to the person. Keep the environment but replace the person. If the indicator persists, it belongs to the AI environment; the catalog captures it under tool readiness for the person + AI environment pair (§13.1.5). If it disappears in both cases, it belongs to the pair. The development program builds an Iron Human (the person + AI environment pair, `PD.FORM.001`), while the stage tracks the person's growth in the learner role. The Iron Human ladder is a separate draft (IWE mastery stages, §6.3). By default, an IWE event is evidence about the pair. Credit the person only for their share in the decision. If that share cannot be identified, record the evidence for the pair and mark the person's value as “no data,” not zero. The scale specification (Parts 6 and 10) clarifies that an agent proposal accepted unchanged also yields “no data” about the person's share. Do not count the same evidence twice: one indicator does not belong to two characteristics. Different indicators from the same episode, such as who chose the direction and why, can belong to different characteristics.
2. **“No data” ≠ a low value.** Zero events in 30 days means “no data.” When there is no data, the person keeps their previous stage.
3. **Scope ≠ level (scale model).** Who an action or knowledge transfer reaches—oneself, an immediate circle, a community, or society—determines its scope. Older rubric indicators that describe only the audience, such as “sets the agenda for the immediate circle” or “I decide what other people work on,” do not determine a characteristic's level. Transferring a method can itself provide evidence of mastery.
4. **Pack and scale specification.** The pack maintains definitions, aspects, boundaries, the entity measured, and the actual status of each source. The scale specification defines levels 0–5, thresholds, and annotation procedures. Calibration and calculation are handled separately. The old rubrics (`cp.*`, `bh.*`, and the `PD.FORM.093` cards) remain in use until the scale specification replaces them. Each rubric notes where it diverges from the definitions. Clarifications from the scale specification and its independent review cite the specification.

**Profile composition and supporting characteristics.** The catalog's characteristics do not all contribute to the stage calculation in the same way (§13.3). Curiosity does not contribute at all (§13.1.7). **In the profile:** composure, agency, worldview maturity, systematicity, and clarity. All five are personal. Four **gate** the stage through `min_lichn` and `v2`. Clarity is in the profile but does not gate the stage while the clarity bridge assigns everyone the minimum. Tool readiness is an environmental characteristic in the catalog. It joins the profile in phase 2 once a source is available (§13.2). **Supporting:** productivity, resourcefulness, and stress resilience. The same read endpoint serves these and the profile characteristics (the display contract, §13.7 item 4). The system tracks them alongside the others, but they **do not enter the `stage_v6` calculation** or block it when marked `dormant-no-source`. Two of the three—resourcefulness and stress resilience—currently have no source (§13.2). Making all nine mandatory would make the formula permanently uncomputable. That would be a valid reason not to introduce it at all.

**Composition by phase.** The current initial profile consists of five personal characteristics with sources: composure, agency, clarity, worldview maturity, and systematicity. The decision of 15 October 2026 called these “mandatory.” Tool readiness joins the profile when a source becomes available (§13.2). Test each change in a separate shadow run alongside the current calculation. Adding a characteristic can lower the stage: [3,4,4,4,4] → 4; adding tool readiness at 1 gives [1,3,4,4,4,4] → 3.

#### 13.1.1 Aspects of composure

> **Clarification of 17 November 2026 (hypothesis pending calibration: PD.FORM.145).** The sequence “in an instance of work / over time / in the result” mixes two dimensions: scope (one instance of work or several) and timing within the work. The target model describes composure across windows (slot → day → week → month → quarter → year), with a level of 0–5 in each window. The phases “before, during, and after” apply to the slot. Consistently setting aside a slot for something new, regardless of duration, and getting back on track after breaks remain aspects of composure in windows of a week or longer. Hours are a separate condition in §13.3a. Composure does not measure how a person manages their state. That belongs to productive state (PD.FORM.038). The aspects below remain in effect until the calculation switches over.

- **In a specific instance of work:** attentiveness, concentration, control over switching tasks, and management of state and routine.
- **Over time:** systematic practice, which describes how reproducible the practice is. Regularity, rhythmicity, and recovery after breaks refine this aspect rather than introducing separate counters.
- **In the result** (added on 13 September 2026): follows through to a result. Completes what they start with an artifact instead of abandoning it halfway. This aspect uses the same behavioral signals as the other “over time” aspects: time accounting, time invested, and sustained practice. It does not introduce another counter. **The boundary is structural, not technical** (see §13.1.6): this aspect belongs in the stage model regardless of the condition of a related characteristic on another ladder. See §13.2 for the operational caveat about signals that overlap with a broken formula on the other ladder. This section defines the conceptual boundary; §13.2 describes the reliability of the source.

Boundaries: composure ≠ agency. Agency sets the direction; composure keeps work moving in that direction. Composure ≠ tool readiness: mastery in using the tools differs from having them available.

#### 13.1.2 Aspects of agency

Setting goals independently, taking initiative, making autonomous decisions, taking responsibility for decisions, correcting course, and initiating changes at different scales. Agency does not mean “doing everything yourself.” Deliberately adopting someone else's goal or delegating to AI also shows agency. The test is who made the decision and why.

**Share in the decision (recorded on 21 November 2026).** The decisions of 20 November 2026 establish who agency measures and how to attribute a share in a decision (§13.1, general rule 1). The agency scale specification (Part 6) counts the following toward the person's share: defining a task or direction themselves; correcting or adding to an agent's proposal; or deliberately adopting an external goal or delegating to AI and stating why. Assign a low value only when the choice is open: the agent asks for a direction without proposing one. The pilot decided how often to offer open choices on 20 November 2026. Current sources do not separately substantiate “taking initiative” or “taking responsibility for decisions.” Do not assign them an event-based proxy. Part 6 of the agency scale specification covers levels, thresholds, and annotation. Calibration is handled separately.

**Four distinct objects (corrected on 21 November 2026; the consolidation of 13 September 2026 incorrectly treated the first three as one).** (1) The agency characteristic is this catalog entry and `CHR.K.001`. (2) The `cp.agt` slice is a current diagnostic self-assessment of the proportion of self-initiated actions. It does not measure the share in the decision. (3) The Profiler's `agency_idx` combines activity and regularity: regularity of slots, activity, learning, responses to notifications, and length of participation. It does not measure agency, although it contributes to the `PD.FORM.093` graduate profile threshold under that name. (4) `bh.agn` counts work product and strategizing events over 30 days. The owner of the stage calculation received the discrepancy and is responsible for distinguishing “no data” from a low value and deciding whether to rename `agency_idx` or remove it from the graduate threshold. The owner of the related work received the need to distinguish who originated a proposal from who made the decision in the event record. `MIM.M.004`, the delegation scale by qualification degree, measures something different: the distribution of responsibility on an external qualification ladder, not personal agency. It is now called “delegation” and is not part of the catalog.

**Comparison with `PD.FORM.113` (21 November 2026; previously an open item).** `PD.FORM.113` describes a broader concept: desire + opportunity + responsibility, with a scope extending to humanity and including the “Elite” cluster. It does not contribute to the calculation. The desire to initiate and responsibility are aspects of this characteristic. “Opportunity” (resources, mastery, context) is not agency. Tools belong to tool readiness. The rest overlaps with other characteristics, and the owners of those definitions resolve the overlaps. Community, society, and humanity describe scope, not the level of agency. Both documents distinguish agency from activity, but `PD.FORM.113` §2 draws the line by scale, which this model treats as scope. Here the distinction is the person's share in the decision. The current gate uses the narrower version of agency (`cp.agt`, used in `PD.FORM.108` with a threshold of ≥4 for entry to Work Development (RR)).

#### 13.1.3 Aspects of worldview maturity

Well-considered beliefs, sound reasoning, coherence, willingness to revise beliefs in light of new evidence, links between beliefs and activity, and reflection on one's development. A count of reflection events does not establish maturity. The sources are diagnostics for comparison and conversation records, described below.

**What the scale measures (clarified on 21 November 2026, based on the decision of 20 November 2026 and Part 7 of the scale specification).** It measures the quality of the reasons behind decisions, not the content of a person's worldview. The current `cp.wld` slice measures the phase of the worldview arc (`PD.FORM.080` §3). The phases of that arc correspond to stages, so using the arc phase as a measure of maturity amounts to deriving the stage from itself. Conversation records provide evidence of maturity through the person's decisions and the reasons they give. Follow the annotation procedure in Part 7, §7.7 of the scale specification: programmatic export, independent blind annotation, mentor review of a sample, and a monthly trial without an agent. For reasons supplied by the agent, see §13.1, general rule 1.

Boundaries: agency asks who decided and whether they changed direction. Maturity asks how sound the stated reasons are and how the person revises them. Systematicity asks what description of the object informs the decision. Do not count the same episode twice as an event.

#### 13.1.4 Aspects of systematicity

Mastery of system distinctions, model building, work with relationships and levels, and attention to dynamics and consequences. The central aspect is using a system description to make a decision: justify a choice, identify impacts and constraints, and check consequences. Analysis alone does not demonstrate it.

#### 13.1.5 Aspects of tool readiness

Functional coverage, information resources, integration between tools, availability and reliability, and configurability. This characteristic describes the relationship between the performer and the environment. It measures the conditions, not an internal capability.

Boundary with agency and systematicity: tool availability, suitability, and operability → tool readiness; ability to create tools and manage the environment → agency or systematicity; mastery in using the environment at work → composure.

Boundary with resourcefulness (§13.1.6): tool readiness is having the necessary tools available (a passive state). Resourcefulness is the ability to mobilize them (an active quality).

**Tool readiness scale.**

| Score | Indicator |
|---|---|
| 1 | The person has no work environment of their own and uses only a bot or browser. |
| 2 | The person has a partial environment: a browser-based Assistant or a connected digital twin, but no repository of their own. |
| 3 | The person's own environment covers the main work functions: planning and tracking, knowledge and memory, and an AI Assistant. Day Open and Day Close, or equivalent routines, work. Example: the IWE template is installed and a browser-based AI environment is available. |
| 4 | Everything at score 3. The tools are integrated, so data moves between them without manual transfer. The environment stays up to date and has no critical failures over a month. At least 50% of the lifestyle and work method catalog entries (LMS.M) that have supporting tools in the environment are set up and working. Example: the IWE template is current, and the installation check finds no critical omissions. |
| 5 | Everything at score 4. At least 80% of those methods are set up and working. The environment supports configuring rules, agent roles, and memory, and applies and retains those settings. |

Scores 3–5 describe what the environment does: coverage, integration, reliability, and configurability. The IWE template is an example, not a requirement. Assess other environments with the same functions in the same way (wording of 21 November 2026). Tool readiness measures the person + AI environment pair, the Iron Human (§13.1, general rule 1). Count a method if it is set up and works in the environment, regardless of how often the person uses it. Frequency belongs to composure, as does mastery in using the environment. Account tier T0–T4 is not a source for this characteristic; the two concepts merely share a name (§13.1).

#### 13.1.6 Clarity, productivity, resourcefulness, and stress resilience

The catalog adopts these as separate characteristics from `PD.FORM.093` (§3.2, “Eight characteristic cards”: clarity is card 1; productivity, resourcefulness, and stress resilience are cards 6–8). They do not merge with existing characteristics. Clarity, in particular, differs from worldview maturity and systematicity: it brings both together in a concrete result now, rather than assessing either the reasons or the tool in isolation.

In `PD.FORM.093`, clarity gates the 4→5 transition (summary table in §3.1, composition rule in §5.4; baseline ≥4). Productivity, resourcefulness, and stress resilience are supporting characteristics. Their baseline target is ≥3. A drop does not block the transition but requires an individual plan.

**“Ability to produce” is outside this catalog for structural, not technical, reasons.** `PD.FORM.093` defines “ability to produce” as a separate gating characteristic. It measures whether work reaches the point of producing an artifact at all. The 0–5 scale uses a count of completed instances of work to score what is essentially a result/no-result distinction. Productivity measures a different axis: value produced per hour. The two use different measurement intervals and are not directly comparable. “Ability to produce” gates the qualification degree on the external ladder (§13.4), not the RCS stage in this document. **The decision, clarified on 13 September 2026, was to exclude it because it belongs to another ladder, not because its current formula is broken.** The fact that `production_capacity_idx` is always 0 in production because of a collector bug is a code diagnosis, not a basis for classifying the characteristic. Fixing the bug will not move the characteristic from the qualification ladder into this catalog.

Separately, the “in the result” aspect of composure (§13.1.1) **belongs in the stage model on its own merits**: following through to an artifact is an aspect of composure. Some of its signals (`bh.inv`, `bh.met`) overlap with those of the broken “ability to produce” formula. That does not make one an aspect of the other. The two independently justified measures use overlapping but distinct data, which is acceptable across different ladders.

#### 13.1.7 Curiosity (added on 21 November 2026)

The pack refers to the marker “Curiosity as a baseline” (`PD.FORM.099`). The characteristic measures the person. Mark it “not applicable” for the person + AI environment pair until a separate measure exists. The characteristic is in the catalog but does not enter the stage calculation. It is not part of the `PD.FORM.093` graduate profile either. That profile still has eight characteristics: the proposal to increase the count from eight to nine was rejected (scale specification §11.6 item 1). Boundaries: worldview maturity and systematicity measure the quality of understanding and reasoning; curiosity measures the drive to understand. Abandoning a commitment for a new interest or using curiosity as avoidance belongs to composure. Deciding to create a work product belongs to agency. Interest in the moment is a state, whereas the characteristic measures the usual level over 4–8 weeks. Do not count questions prompted entirely by a schedule or exercise. Part 11 of the scale specification covers the annotation unit, levels, and candidate sources. Thresholds and the source are set through calibration.

### 13.2 Measurement Sources and Limitations

Each characteristic has an explicit source: an automatic event, a diagnostic assignment, a self-report questionnaire, or no source. A norm without a source **does not activate** or appear in recommendations (rule D4, unchanged). `PD.FORM.095` defines the semantics of `bh.*` events and distinguishes behavioral events from diagnostics. This document maps existing events to aspects without redefining them.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (events defined in `PD.FORM.095`). Time for new learning (`bh.inv`) is a separate condition in §13.3a and does not contribute to composure. | Active |
| Agency | `bh.agn` (event count, with no indicator of who initiated the event) + `cp.agt` (self-assessment) | Active as a technical source, but does not measure the person's share in a decision (§13.1.2). The target source is conversation records: task definitions, decisions about direction, and changes to agent proposals that originate with the person. The scale specification defines the annotation procedure (clarified on 21 November 2026). |
| Worldview maturity | `cp.wld` (diagnostics) | Active with a caveat: the slice measures the phase of the worldview arc (`PD.FORM.080` §3), not the quality of reasoning (§13.1.3). `bh.awr` does not enter the v6 calculation. v5 uses it for accounts without a stage log entry (§13.6), but it is not a source of maturity evidence (§13.1.3). The target source is conversation records that capture the person's decisions and their stated reasons. |
| Systematicity | `cp.int` (diagnostic self-assessment) | Active with a caveat: the rubric requires analysis of real situations, but the diagnostic question asks for self-assessment. `cp.knw` is an informational slice and does not enter the calculation (clarified on 21 November 2026). |
| Tool readiness | Self-report questionnaire: installation version and components, failures over a month, and integration between tools. The target source is automatic collection of the template version and installation check results. | Planned for phase 2 of the profile; no calculation yet (verified on 15 October 2026). |
| Clarity | `clarity_idx` (automatic calculation, `PD.FORM.093`) | Active |
| Productivity | Activity log for a 4–8-week window, partly self-reported | Active with a caveat: the Profiler counts the share of days opened, not value. The `PD.FORM.093` “golden hour” rubric measures management of productive state. For the two entities measured and their measures, see `PD.FORM.093`, card 6, §3.2 (clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production, by the decision of 17 July 2026. No active source measures mobilization. The Profiler's technical indicator does not substantiate it. `PD.FORM.062` has no resourcefulness scale, only a line about mobilization (clarified on 21 November 2026). Mobilization is the measure (`PD.CHR.008` §2, scale 1–5); access to tools belongs to tool readiness. The Profiler calculates resourcefulness from the share of days with WakaTime. The decision of 20 November 2026 recorded that this does not measure mobilization. The owners of the stage calculation and calibration received the discrepancy (clarified on 21 November 2026). |
| Curiosity | — | No source. Candidate signals include new topics and research topics that lead to a work product. See Part 11 of the scale specification and calibration for thresholds. |
| Stress resilience | Planned: recovery time. See `PD.FORM.093`, card 8, for the measure and associated indicators. | **`dormant-no-source`**. The code does not currently calculate it (`stress_resilience_idx` is always `None`). Do not substitute a value. |

**Production finding of 13 September 2026.** Resourcefulness and stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), both have status `dormant-no-source` in `learning.characteristic_norm`. The display (§13.5) must show “no data” for both, without substituting scores.

**The “in the result” aspect of composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`, whose collector does not populate `collected["work_products"]`. The `broken-zero` label applies to that specific qualification-degree formula, not directly to the composure aspect. The aspect has a narrower calculation based on `bh.inv` and `bh.met`, which calculate normally.

### 13.3 Stage: A Consistent Profile

> **The Architecture Gate is mandatory before writing the first code** that implements this rule. The rule changes how the stage evaluator assigns a system-level stage (minimums matrix, v5 §12.3). Updating the pack formalization below does not require the gate. **The change passed the Architecture Gate on 14 October 2026, and production has used the rule since 15 October 2026** (`activity_hub/core/stage_v6.py::derive_stage_v6`, called from `stage_evaluator`). The initial mandatory set follows the decisions of 15 October 2026. The model owner accepted the implementation on 20 October 2026: it complies with §5.1 and the strict version of the `cp` part of §5.2 above. The code does not implement parts (ii), the metric gate, and (iii), confirmation of the scope of changes, of the composite gate in §5.2. This blocks the 4→5 transition until the first candidate.

**Formula.** The profile is a vector of characteristic scores (§13.1, integers 1–5). The formula below uses only the characteristics that gate the stage. Four currently qualify: composure, agency, worldview maturity, and systematicity. Clarity is in the profile but does not gate the stage. The formula excludes the supporting characteristics—productivity, resourcefulness, and stress resilience. The display shows them separately (§13.7 item 4). Sort the gating scores in ascending order: v1≤v2≤…≤vn. Currently n=4; it changes with profile composition. `min_lichn` is the lowest score among the gating personal characteristics. Tool readiness is in the catalog but does not yet have a source. It belongs to phase 2 and does not currently enter either v1..vn or `min_lichn`. This change does not alter the rule for adding it once a source exists. See §5.1 for stage assignment, including the two paths and stage 5. The decision was made on 31 October 2026 and had not yet been merged into the code.

```
stage_v6 = min( v2 , min_lichn + 1 )
```

The formula is the same for any set of gating characteristics. It does not fix n, but its **value** depends on the set: adding or removing a gating characteristic can change the second-lowest score `v2` and `min_lichn`. The formula is total for profiles with at least two gating characteristics and monotonic: raising any score cannot lower the result. It does not cover the edge case `n < 2`. If the set ever shrinks that far, a separate decision is needed.

Examples (four gating characteristics; clarity is in the profile but does not affect the result; examples with tool readiness return in phase 2):
- composure=3, agency=3, worldview maturity=5, systematicity=5 → sorted [3,3,5,5] → `v2=3`, `min_lichn+1=4` → **stage_v6=3**
- composure=1, agency=5, worldview maturity=5, systematicity=5 → [1,5,5,5] → `v2=5`, `min_lichn+1=2` → **stage_v6=2**
- composure=4, agency=4, worldview maturity=4, systematicity=4 → [4,4,4,4] → `v2=4`, `min_lichn+1=5` → **stage_v6=4**
- composure=2, agency=4, worldview maturity=4, systematicity=4 → [2,4,4,4] → `v2=4`, `min_lichn+1=3` → **stage_v6=3**

**Hypothesis for composure requirements by window (17 November 2026, PD.FORM.145 §5; not in effect until calibration).** Stage 2 requires level ≥3 in the slot window; stage 3, in the day window; stage 4, in the week and month windows; and stage 5, in the quarter window for two consecutive quarters. Stage 1 has no requirement. This is stricter than the formula above, which allows composure to be one point below the stage. Calibration determines how the two rules relate. The formula above remains in effect.

**Consistency is a flag, not a blocker.** A spread of `vn−v1 ≥ 3` marks the profile “inconsistent.” This is a diagnostic finding, not a separate stage. It lowers confidence and makes the lowest-scoring characteristic the development priority, replacing the previous bottleneck designation. Inconsistency does not revoke the stage.

**Agency gate for 4→5.** Stage 5 (Proactive) also requires agency ≥4. On stages 1–4, agency participates like the other gating characteristics, with no separate threshold. With the current set, the requirement follows from the formula: `min_lichn ≥ 4` at stage 5. The explicit condition stays as a safeguard if the set changes.

**§13.3a Time for new learning and additional stage conditions.** The final stage is the minimum of independent calculations: the characteristic profile (formula above), time for new learning, and mastery of methods. Each calculation returns a stage from 1 to 5 or `null`. If an enabled condition is unknown, the final result is `null`.

Time for new learning is the average weekly time spent on self-development. It includes tracked slots, self-reports at Day Close and Week Close, and completed lessons. It excludes programming done for work.

| Stage | Requirement |
|---|---|
| 2 | ≥ 4 hours/week over 4 weeks |
| 3 | ≥ 6 hours/week over 8 weeks |
| 4 | ≥ 10 hours/week over 12 weeks |
| 5 | ≥ 10 hours/week over 24 weeks |

There are no cumulative hour thresholds. For now, this condition informs recommendations and questions for the person. It does not enter the final minimum until the system can tell when Time Accounting started and whether it covers the full window. Without that information, the system cannot distinguish “not tracking time” from “zero hours.”

Mastery of the methods in the catalog does not enter the minimum until the minimum set of methods is approved.

**Data gaps trigger a strict rule, not a confidence adjustment.** A missing signal for a gating characteristic (`needs_refresh`; see §13.1 for the set) means `stage_v6 = null` until the gap is filled. Do not calculate with lower confidence instead. Missing clarity does not nullify the stage because clarity does not gate it. The v5 stage stays in effect (see `rcs_version`, §13.6). Do not invent values or conceal the gap by reporting less precision. The clarification of 13 September 2026 distinguishes this rule from the earlier reference to lower confidence in §13.6. Confidence describes trust in a stage **already assigned**, not whether to assign a stage when a gating characteristic lacks data.

**Partial profile when `stage_v6 = null` (clarified on 13 September 2026).** `stage_v6 = null` does not mean the display shows an empty profile. Show each profile characteristic with its value or an explicit `null`, so the reader can see which characteristic caused the gap. Show all three supporting characteristics regardless of `stage_v6`. Hide only the stage result, not the profile.

**Stress resilience is outside the profile by design.** It is already `dormant-no-source` (§13.2) and is supporting for that reason (§13.1). If it gated the stage, `stage_v6` would always be null for everyone, effectively disabling the formula. The same argument supports the decision on resourcefulness.

**R1 (implemented on 15 October 2026).** The new formula replaces `check_rcs_stage()` directly. It does not introduce `stage_vnext` as a separate **user-facing** field that stores a second calculation alongside the production result for weeks. Nor does it require a formal comparison on real profiles as a **separate decision gate before the switch**. After the Architecture Gate, the v6 implementation switches the algorithm atomically. The formula has run in production since 15 October 2026. v5 remains in use for accounts without a stage log entry (§13.6). Acceptance testing during the rollout cascade catches discrepancies rather than a separate decision gate before switching. This decision concerns the order of work and what users see. It does not waive standard engineering verification. **Clarification of 14 September 2026:** a shadow or test run on historical data **before** the switch is standard practice when replacing a calculation. The decision rejects only `stage_vnext` as a separate, long-lived parallel path with its own decision gate.

**R2 (implemented on 14 October 2026): narrow the regularity formula in `PD.FORM.093 §5.2` (card 4, `regularity_idx`) for the 4→5 gate calculation (§5.4).** **The rationale was corrected on 14 September 2026. The original wording named `cp.skl` as the shared term, but the regularity formula does not contain it. It appears in the formulas for composure, ability to produce, and productivity (§5.2, cards 3, 5, and 6).** “Regularity” (§5.2, card 4) and “composure” (§5.2, card 3, `composure_idx`) use the same automatic composite input: weekly hours spent on Self-Development Methods (WakaTime/LMS) and regularity of slot planning (`day_open_completed`/`day_close_completed`). They differ mainly in the observation window: shorter for composure and explicitly 12 weeks for regularity. Regularity also includes an additional component: a four-week streak of independent activity, measured by `wp_created.initiator=self` without external triggers. The decision was to narrow regularity to what composure does not cover: a 12-week window and the streak of independent activity. The decision does not recalculate thresholds for the 4→5 transition or merge the characteristics. **This redefines the concept, not just the formula.** In `PD.FORM.093`, regularity previously meant “the same as composure, but with a longer window.” It now means “consistency and autonomy over a longer period,” without duplicating the composure inputs. The `≥4` threshold and the structure of the gate calculation in §5.4 stay the same. The formula change belongs in `PD.FORM.093 §5.2`. This section records the decision and corrected rationale for both documents.

### 13.3b Activity Path (31 October 2026)

**Decided on 31 October 2026 and enabled on 8 December 2026 (`STAGE_TWO_PATHS=0` restores the previous calculation).** The activity path calculates the stage using `stage = min(v2, min_lichn + 1)` (§13.3). It uses characteristics measured through behavior and working artifacts, without diagnostic slices. The set is **composure, agency, and clarity**. **Clarity remains optional**: the clarity bridge assigns everyone the minimum (see §13.3 and `OPTIONAL` in the calculation). The activity path therefore calculates the stage using composure and agency. The main production calculation currently has four gating characteristics (§13.1). The display shows clarity separately, and it stays out of the activity path minimum until the bridge is updated. Adding clarity to this minimum changes results and requires a shadow run. By definition (§13.1), worldview maturity and systematicity show up in the reasons for decisions and in system descriptions. They remain on the diagnostic path. The activity path does not assign stage 5 (§5.1, §5.2). The data gap rule (§13.3) applies here too: a missing signal for a characteristic used by the path returns `null`, not a result based on incomplete data. Diagnostics then determine the stage. The pilot decides changes to the set, and a shadow run checks them alongside the production calculation (§13.6).

Switch the production calculation after a shadow run for all participants who have given consent. The run produces a “stage before → stage after” table. The first production run does not send notifications about stage increases. The Architecture Gate record `DRR-archgate-stage-monotonic-no-gate` documents the rationale and risks.

### 13.4 Three Distinct Ladders

The model calculates only the **stage** defined in §13.3. It has five possible values and has been in production since 15 October 2026, with status `draft` and `implementation_status: partial`. Do not confuse it with:
- **Qualification degree** (eight degrees, from Learner to Revolutionary). The Methods Council decides the degree based on the defense and activity results. The learning system passes the confirmed degree to the platform. The [qualification system](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree) describes the process and how degrees map to initial platform statuses. PD.FORM.105 describes the characteristics of each degree.
- **Scope of changes** (a separate scale of 1–6 that gates the 4→5 transition in `PD.FORM.093`).

Sources often confuse these ladders. “Ability to produce” (§13.1.6) is one example: it gates the qualification degree, not the stage.

### 13.5 The Attention → Worldview → Mastery → Systems Cascade

The cascade explains how development builds up. It does not formally map each column to a characteristic. The decision of 13 September 2026 resolved the question of where to map the mastery column. Read the cascade through the practicums: S0 “Rhythmicity” introduces attention; S1 “Composure” reinforces attention and introduces worldview; S2 “Agency” reinforces worldview and introduces mastery; S3 “Systematicity” reinforces mastery and introduces systems. Growth accumulates rather than switching from one area to another. Earlier areas remain active, and stage confirmation considers all characteristics together, not one at a time.

The names of the S1 and S2 practicums differed from their actual focus before this model: S1 targets `cp.wld` and S2 targets `cp.skl`. The Composure practicum presentation on 13 September 2026 showed that this is a deliberate cumulative design, not a mistake.

### 13.6 Versioning and Backward Compatibility

- **Do not confuse the stage calculation version with the survey version.** In the self-assessment log, the field also named `rcs_version` stores the version of the survey text, not the stage calculation model (`v5.0`, `v6.2` as of 20 December 2026, and `v6.3` as of 26 December 2026; §6.1).
- `rcs_version`: `v5.0` (§1–12) and `v6` (this section; production stage calculation since 15 October 2026) coexist. The digital twin (`3_derived.3_4_qualification`) explicitly records the stage version in `rcs_version`. It uses `v6` from `learning.stage_transitions` and `v5`, the previous Profiler ladder, for accounts without a stage log entry. The bridge dates to 20 October 2026. Do not rewrite existing `cp_assessments` records. A v6 assessment is a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renames and consolidations** use only the `canonical_id` + `alias_name` layer. Examples include the rename of the delegation scale (§13.1.2) and the agency consolidation of 13 September 2026, which was reversed on 21 November 2026. **Mechanism:** use a separate physical satellite table, not a `registry-view` or new nullable fields on `learning.characteristic_norm`. The view was rejected to avoid implementation ambiguity. Nullable fields would still change the production table schema and require backfill. **The satellite table** has the shape `(catalog_version, canonical_id, alias_name, legacy_key)`. Before implementation, the schema must meet these minimum requirements: the primary key `(catalog_version, canonical_id, alias_name)` identifies the record. A separate **`UNIQUE (catalog_version, alias_name)`** constraint makes each alias resolve to exactly one canonical ID per catalog version. The composite primary key alone would allow the same alias under different canonical IDs. In the other direction, one `canonical_id` can have multiple `alias_name` values. For example, agency can have `cp.agt`, `agency_idx`, and `CHR.K.001` as aliases. Both constraints allow this. Records in a `catalog_version` are immutable once published. A new consolidation requires a new version, not a retroactive edit. Existing readers (`dt_calc.py`, `cp_assessment.py`) continue using the old keys until a separate decision switches them over. The satellite table provides a mapping without migrating primary data. This makes the **rollout** backward compatible, but does not guarantee that the schema never changes. Switching primary keys, uniqueness or foreign-key constraints, or API contracts to canonical IDs, if needed, remains a separate and potentially breaking implementation decision.
- Deterministic derivation pass: `cp_scores` + bh metrics → v6 profile with a confidence field for each characteristic with an assigned value. Confidence describes trust in an assigned value, including source freshness. When a gating characteristic has no signal, the stricter rule in §13.3 applies: `stage_v6 = null`, not low confidence.
- Assigning stages 1–4: two independent paths (§5.1, since 8 December 2026). Diagnostics do not hold back the result. The system does not assign a stage to anyone with the Worker qualification degree or above. With no data, it assigns stage 1. For stage 5, the §13.3 formula can return 5 when all four characteristics score high. However, a stage 5 entry requires a `cp` stage of at least 5 and a fresh `cp.agt` score of 5. Under the decision of 20 October 2026, that currently means scores of 5 on all five slices. “Only through diagnostics and the composite gate in §5.2” follows §5.1 as written on 31 October 2026 and the acceptance decision of 20 October 2026. Only a human mentor assigns stage 5. The calculation and diagnostics indicate readiness. Neither the main branch nor the working branch implements parts (ii) and (iii) of the §5.2 gate. Profile inconsistency remains a flag (§13.3, “Consistency is a flag, not a blocker”).

### 13.7 Open Implementation Items

1. Resourcefulness. Resuming the calculation requires a verified source of observations about mobilization under the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). Source verification and calibration remain a separate decision.
1a. Stress resilience. Resuming the calculation requires observations of recovery time after an emotional disruption under the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). A GAD-7 anxiety questionnaire result can accompany the episode description. PD.FORM.093 §5.2, card 8, clarifies the measure and the open question about the source.
1b. **The derivation pass is not fully specified.** §13.3 and §13.6 define the formula and the confidence rule, but not a common procedure for turning raw signals into an integer from 1 to 5 for each profile characteristic with a source. The missing details include weights, freshness windows, and specific `needs_refresh` thresholds for each characteristic. Tool readiness (§13.1.5) originally had only qualitative aspects and no metric scale. This did not prevent publishing the section as `draft`/`not_implemented`, but the missing details are a required part of the rollout cascade map, not an already completed specification. **Update of 15 October 2026:** the tool readiness scale was added (§13.1.5). Composure, agency, and clarity must have rules for conversion to the v6 scale before they enter the calculation. Values from the graduate profile (`PD.FORM.093`) belong to another ladder and serve only as candidates.
2. “Potential” (§13.1, FORM.088 quartet): `PD.FORM.088` §2 defines it as the best demonstrated value, with the conditions of the demonstration, for the entity measured. The only open question is how to record it for each catalog characteristic: fields, window, and demonstration conditions. This belongs to the scale specification and the stage calculation (clarified on 21 November 2026).
3. The rollout cascade map covers the full routing of artifacts for updates (bot, `activity-hub`, template rubric, guides, and practicums) and the migration strategy for existing profiles from v5 to v6. This change does not cover them.
4. A unified characteristic display provides a read contract for practicums and guides instead of direct reads from `cp`, `bh`, or `PD.FORM.093`. The rollout cascade map specifies it. Implementation is separate.
5. Collect telemetry for aspects marked ⚠ in the v5→v6 mapping from the v6 release onward, not retroactively. Use aggregate proxies until separate events exist.
6. ~~`PD.FORM.093 §5.2`, card 4 (regularity formula, §13.3 R2): change the formula in that document separately, not here.~~ — **Completed on 14 October 2026.** See R2 above.
7. Document housekeeping is **complete**. The update of 14 September 2026 changed `updated`, added the v6.0 row (formerly v6.0-draft) to the Roadmap (§9), added FORM.095, FORM.113, and FORM.143 to `related`/`source`, and updated the Pack Navigation Map (`PD.MAP.001`). The header deliberately kept `version` at `v5.0.1` and then `v5.0.3` until 31 October 2026 because the field identified the active calculation. §13 has been in production since 15 October 2026 (`implementation_status: partial`), so “§13 is not implemented” no longer applies. The header version changed to v6.0 on 31 October 2026. It is due to change to v6.1 when the two-path rule (§5.1) goes live. The document has no separate table of contents or section index. Its `##` and `###` headings provide navigation, so the table of contents item does not apply.
8. **Found during implementation; requires a separate review.** Actor normative profile notation (NORM.axis.state.chr), `PD.FORM.143`, already uses “nine families A–I.” Family A lists “eight `PD.FORM.093` characteristics: clarity, agency, composure, regularity, ability to produce, and three supporting characteristics.” This older list treats regularity as a separate entry and places ability to produce alongside the others rather than on a separate ladder. It is not a competing catalog: families A–I describe qualification degrees and continue the approach in FORM.093. The wording of family A becomes outdated after these changes and the change to `PD.FORM.093 §5.2` (R2, §13.3). The rollout cascade map covers the update to family A; this change does not.

## 14. Working with AI by Stage (moved from Addressing AI, PD.METHOD.024, on 11 December 2026)


### 14.1 Three Modes of Working with AI: Learner → Professor → Team

As a person advances through the stages of Personal Development (LR), both their interaction techniques and their stance toward the model change. The three modes can overlap, but each takes priority at particular stages.

#### Learner Mode (stages 1–2)

Use AI primarily for explanations, examples, and answers. The main goal is to gain knowledge you do not yet have.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** an illusion of understanding (→ antipattern M-080). An explanation can make you feel that you understand. Test yourself: can you explain it to someone else in your own words, without AI?

**How to develop:** after reading the AI explanation, close the window and write what you understood in your own words. Then compare it with the answer.

#### Professor Mode (stages 3–4)

Use AI as a thinking partner to test hypotheses, find weak points in your reasoning, and consider more alternatives. Bring your own position and use AI to sharpen it.

**Interaction pattern:** “Here is how I understand X. Find a weak point.” “I think that… What did I miss?” “What alternatives are available in this situation?”

**What changes from Learner mode:** you bring a position of your own rather than just a question. AI reflects your thinking back to you and challenges it instead of supplying knowledge.

**Risk:** accepting AI criticism without evaluating it yourself: “If AI found a weak point, it must be there.” Treat AI criticism as a hypothesis, not a verdict. You make the final call.

#### Team Mode (stages 4–5)

Use AI to work on real tasks and help produce artifacts: write code or text, analyze information, or organize material. Act as producer and editor: set the direction, assess the result, and accept or reject each iteration.

**Interaction pattern:** “Write a first version of X using this reasoning,” “Revise section Y to account for Z,” “Suggest three ways to phrase this and explain why each works.”

**What changes:** the focus shifts from discussion to producing a real work product. The cycle is task → result → assessment → adjustment → next task.

**Risk:** losing authorship. AI produces the work product, but you have not thought it through. The Exoskeleton Boundary (→ LMS.M.018, Using AI as an Exoskeleton, PD.METHOD.091) asks: “Can I explain the reasoning behind this result without saying ‘AI did it that way’?”

#### Summary of the Three Modes

| Mode | Stage | User's position | AI's role | Main risk |
|-------|---------|---------------------|---------|-------------------|
| Learner | 1–2 | Receives knowledge | Teacher/encyclopedia | Illusion of understanding (M-080) |
| Professor | 3–4 | Brings their own position | Partner/critic | Taking AI criticism as fact |
| Team | 4–5 | Produces artifacts | Collaborator | Loss of authorship (M-077) |

You can use more than one mode in a session. Know which mode you are using at any given moment.

### 14.2 Connection to Personal Development Stages

The method applies from stage 2, when the person starts using AI tools regularly. At stage 1, the person learns the basic distinction between an exoskeleton and a prosthesis.

| Stage | Priority element of the method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | Distinction M-081 (actor vs. observer) | From “threat or savior” to a first concrete use |
| Practitioner (2) | The context + prompt + request triad in Addressing AI (PD.METHOD.024), plus distinctions M-077/M-080 | From “I just ask questions” to deliberate interaction |
| Systematic (3) | Professor mode (§14.1), plus the model as a mirror (D.168) | From “get an answer” to “test my thinking” |
| Disciplined (4) | Team mode (§14.1), plus the Exoskeleton Boundary in Using AI as an Exoskeleton (PD.METHOD.091) | From “interact with AI” to “produce artifacts with AI” |
| Proactive (5) | All elements, plus passing on the culture of working with AI | Work deliberately and systematically, and explain the method to others |

**Key transition 2→3:** Professor mode appears. The user brings a position to AI rather than just a question. This is a visible sign of growth.

**Key transition 3→4:** the user maintains the Exoskeleton Boundary in Team mode. They produce real artifacts without losing authorship.

**Meme M-081**, “AI is either a threat or a savior,” comes from the earlier PD.METHOD.024 antipattern table. Counter it by treating AI as a tool in the environment, not an actor (formerly §5, now distinction D.207), and using Team mode: take the position of an actor, not an observer.

> 16 December 2026 — The Exoskeleton Boundary references changed from EM.METHOD.009 to PD.METHOD.091.
> 17 December 2026 — The pack author confirmed the text.
> 26 December 2026 — Only a human mentor assigns stage 5. The Detector determines readiness. §5.1, the calculation in §5.2, §13.6, and related sections were updated to reflect the decision of 23 December 2026.
