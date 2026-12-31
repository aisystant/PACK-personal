---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Role Characterisation Space (RCS) for the learner: a race car ontology (Driver + IWE machine),
  four Personal Development (LR) nodes (thinking mastery, self-development mastery,
  IWE management mastery, and IWE creation mastery), seven Attestor bh characteristics
  (bh.sys/inv/met/awr/agn/scl/stb), and 13 Diagnostician cp slices
  (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  The five stages apply to a person in the learner role. The two-path calculation has been
  in use since 8 December 2026. Under the procedure adopted on 18 December 2026 and
  now being prepared for rollout, the Assessor automatically assigns stages 1–4 based
  on verifiable requirements and offers recommendations for self-assessment.
  The Diagnostician uses a checklist-based survey. The mentor assigns stages directly.
  Only a human mentor assigns stage 5 (§5.2). Stage 5 marks advanced completion of
  LR and readiness for Work Development (RR). It also requires the Proactive metric
  profile and evidence of real change under FORM.093. The two IWE mastery axes, cp.iwe
  and cp.cre, guide recommendations and do not block stage assignment. Formalism:
  FPF A.19 U.CharacteristicSpace. §13 (v6.0, implementation_status: partial) defines
  a unified catalog of characteristics (bh/cp plus four from FORM.093, and curiosity
  since 21 November 2026) and the consistent-profile rule for stage assignment.
  The formula has been in production since 15 October 2026. Accounts without a stage
  log entry still use v5 (§13.6).'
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

### Four concepts answer four different questions

The Role Characterisation Space (RCS) uses four terms to answer different questions about the creator. The terms may seem interchangeable, but they describe different things.

| Question | Term | Example |
|--------|--------|--------|
| **What does the creator consist of?** | **Node** | Organism, repositories, agents |
| **In which direction does the creator develop?** | **Axis** | Worldview / mastery (driver); database / software (IWE machine) |
| **What does the machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — three of the Attestor's seven metrics |
| **How does the Diagnostician identify potential in a conversation?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — three of the Diagnostician's 13 slices |

A node is a physical object. An axis is a direction of development. A bh characteristic continuously measures behaviour from events. A cp slice assesses potential at a specific point in time using a rubric. Each concept answers a different question.

### Race car ontology

For diagnosis, the **race car** analogy describes the person-and-IWE system: the driver is the biological person, and the IWE machine is their IWE. The creator is a role the person performs, not the combined entity. Different evidence shows how the driver, the IWE machine, and the two working together develop:

| Object | How it develops | Who develops it |
|--------|-----------------|---------------|
| **Driver** | Trains to develop worldview and mastery | The person through the Personal Development (LR) program |
| **IWE machine** | Grows as the person adds to the pack, environment, and agents | The person as they design their IWE |
| **Race car** | Driver and machine learn to work together through use | The person and their IWE working together on real projects |

**Developing the operational projection of the person–IWE relationship** means developing the driver, building the IWE, and testing what they can do together.

### Driver nodes

```
Person (driver):
  Organism                          — body, rhythm, energy
  Personality:
    Thinking mastery                — worldview, systems distinctions ← LR
    Applied mastery:
      Self-development mastery      — learner role, M001–M008 ← LR
      IWE management mastery        — ORZ rituals, exocortex, agents ← LR (cp.iwe)
      IWE creation mastery          — pack design, new methods, MCP tools ← LR (cp.cre)
      Professional methods          — domain methods (outside LR)
      Other areas of applied mastery — sports, languages, crafts, etc. (outside LR)
```

> **LR develops four nodes:** thinking mastery, self-development mastery, IWE management mastery (cp.iwe), and IWE creation mastery (cp.cre).
>
> IWE management and creation are **two independent axes of IWE mastery**. They develop in parallel. A person can be User-3 (a confident user) and Developer-0 (not yet building their IWE), or User-3 and Developer-1 (a confident user who has started building their IWE). Both axes **guide recommendations**. The Tailor uses them to select content and make recommendations, but they do not block a learner stage (see §5).

### IWE machine nodes

```
IWE (IWE machine):
  Repositories (database)           — pack and DS files: formalized knowledge
  Environment (software)            — VS Code, Git, hooks, configurations, protocols
  Agents                            — models + settings + MCP tools
```

### Development axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Driver** | Theory → **Worldview** | How the person sees themselves, the world, and roles |
| **Driver** | Methods → **Mastery** | What the person can do reliably |
| **IWE machine** | Information → **Database** | Accumulated formalized knowledge |
| **IWE machine** | Tools → **Software** | Environment, scripts, and agent skills |

### Control loop (stage assignment)

The decision of 31 October 2026 established **two independent paths** for assigning stages 1–4: activity calculation by the Attestor and diagnosis by the Diagnostician. The higher result determines the stage. Diagnosis can raise the stage but cannot hold it back. The stage does not decrease automatically. At the time of the decision, production still used the v5 dual gate pending rollout of the new rule.

```
bh characteristics (Attestor, automatic) → activity path  → stage
cp slices (Diagnostician, on request)     → diagnosis path → stage   (result = higher stage)
```

1. The Attestor calculates a stage from activity (§13.3b), using Activity Hub events and work products.
2. The Diagnostician asks up to five questions, assesses potential using the cp slices, and determines the stage based on diagnosis (§5.1).
3. Only a human mentor assigns stage 5. The Diagnostician determines readiness for it, and §5.2 describes the composite gate. The activity calculation does not assign it.
4. The Attestor detects regression and notifies the participant without changing the stage (§5.1).

**What changed and why.** Before the decision on 31 October 2026, the model used a dual gate: the result was the lower of the activity and diagnosis results. Production used it until 8 December 2026. It prevented action frequency alone from determining a stage, but it also held back participants who were progressing without notifying them. A diagnosis can become outdated faster than a person develops. In one case from 16 to 30 October 2026, the participant did not receive a notification that the gate was holding back their stage. The activity calculation captures the frequency and volume of behaviour, while diagnosis identifies potential. Each can now raise the stage independently. Diagnosis remains necessary for stage 5.

### Two measurement tools

| Tool | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Continuously, with weekly assessments | SQL queries against Activity Hub, §12 | Behaviour: frequency, volume, and regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when determining the stage | Up to five questions, the rubrics in §4, and an artifact audit | Potential: depth of understanding and quality of Work Rhythm (ORZ) practice |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe the learner stages (1 Sporadic → 5 Proactive) as one-dimensional narrative states. When assessing an actual participant, two diagnosticians can arrive at different stages.

**Solution.** Use a **multidimensional profile** based on FPF A.19 `U.CharacteristicSpace`. Separate automatic bh metrics (Attestor) from diagnostic cp slices (Diagnostician). Determine the stage from the profile using an explicit rule (§5).

**Three effects:**
1. **Diagnosis is reproducible.** The algorithm goes from bh signal to cp rubrics to stage and bottleneck.
2. **The bottleneck is visible.** It sets the focus for the quarter.
3. **The RCS part of the Disciplined → Proactive gate** requires stage 4 under §5.1 and the cp criteria in §5.2. Two PD.FORM.093 checks complete the stage 5 gate (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician assessment)

> **Principle.** Each cp slice assesses a specific creator node using a rubric from 1 to 5. A slice is not a node: a node is a physical object, and a slice is a tool for measuring potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl`, and `cp.int` are valid for **six months**. They must be current to confirm or raise the current stage. Since 20 October 2026, the same rule applies to `cp.agt`, which counts toward the minimum at every stage (§5.1). An expired core profile makes the current assessment indeterminate and requires reassessment. It does not erase the previously attained stage.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Rhythmicity | Regularity of practice: frequency, rhythm, and recovery after interruptions | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of the systems worldview (worldview development arc, FORM.080 §3) | Thinking mastery | **mandatory** |
| **cp.skl** | Self-Development Mastery | Mastery of M001–M008: depth and automaticity of use | Self-development mastery | **mandatory** |
| **cp.iwe** | IWE Management | ORZ rituals, pack and DS structures, knowledge routing, Week Close and Month Close | IWE management mastery | informational (guides recommendations) |
| **cp.int** | Systems Thinking | Applying distinctions: role, system, boundary, and emergence | Thinking mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioural gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE Creation | Pack design, MCP tools, and protocol extensions | IWE creation mastery | informational (guides recommendations) |
| **cp.knw** | Systems Knowledge | Mastery of state-of-the-art (SoTA) methods in the domain | Professional methods | informational |
| **cp.env** | Environment and Surroundings | Deliberate management of the physical and digital environment | Environment (IWE environment) | informational |
| **cp.auto** | Autopilot | Depth of AI agent use as autopilot | Agents (IWE agents) | informational |
| **cp.exo** | Exoskeleton | Using IWE to augment thinking, not replace it | Environment + agents | informational |
| **cp.cult** | Culture and Transfer | Passing on methods and worldview to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and Reflection | Deliberately directing one's own development | Personality (reflection) | informational |

**Mandatory for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, cp.agt (agency counts toward the minimum at every stage since 20 October 2026).  
**Informational (part of the profile, do not block the stage):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj.

> **v5.0 decision (17 May 2026):** The two independent IWE mastery axes, cp.iwe and cp.cre, changed from mandatory to informational. The learner ladder (five narrative maturity levels) and IWE mastery stages (two axes, each with three names: User 1–3 / Developer 1–3) use different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **axes for content recommendations** (see §6.3). The core `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` profile limited stages 1–4, and `cp.agt` could block only the 4→5 transition. *(Superseded: `cp.agt` now counts toward the minimum at every stage, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice records four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | The property of the person as a system that the slice focuses on |
| **Indicator** | The selected scale and unit of measure |
| **Value** | Two numbers: the **current** value (point-in-time) and the **baseline** (sustained level, smoothed over 4–8 weeks) |
| **Potential** | The best demonstrated value and the conditions under which the person demonstrated it, tracked for the bearer (`PD.FORM.088` §2) |

**Goal formulation rule:** Any LR program goal for a slice must specify what should change:
- "Raise the cp.rhy **baseline** from N to M over a quarter" → cp.skl/cp.iwe (methods)
- "Expand the cp.int **potential** from N to M over a year" → cp.wld/cp.int (foundational development)

Reject goals based on the current value alone, because they react to noise (PD.FORM.088 §2.1).

---

## 4. cp slice definitions

> **MVP constraint:** The specific scales and thresholds are drafts. The next iteration provides the final version with all test tasks and the measurement algorithm (§9 Roadmap).

### cp.rhy — Rhythmicity

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development practice: rhythm, frequency, and recovery |
| Indicator | Average practice days per week (rolling 4–8 weeks) and the longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | Rolling average over 4–8 weeks |
| Potential | Daily practice as a way of life, with no gap longer than one day |

**Rubric for baseline indices 1–5.**

| Index | Days/week | Observable baseline indicators |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Sporadic bursts. No weekly pattern. Interruptions last months. Recovery takes at least one month |
| **2** | ~3 | Tries to practise regularly. Keeps at least one or two fixed slots per week. Interruptions and recovery each last 2–3 weeks |
| **3** | ~5 | Keeps a steady weekly rhythm. Interruptions last at most two weeks and recovery at most one week. Practice is a habit, not an act of willpower |
| **4** | ~6 | Practises very regularly. Interruptions are rare and last at most seven days. Adapts the rhythm to business travel or urgent work without losing it |
| **5** | ~6.7+ | Daily practice is a way of life. Misses at most one or two days per month. Can help someone else establish a rhythm |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of the systems worldview |
| Indicator | Phase of the worldview development arc (FORM.080 §3), index 1–5 |
| Value (current) | Current phase based on answers in conversation |
| Value (baseline) | Phase consistently evident in artifacts for at least four weeks |
| Potential | 5 (systems worldview + agency) |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Explains problems through external circumstances. Does not use the language of systems or methods. Artifacts are absent or only record events |
| **2** | Recognizes internal resources: attention, energy, and rhythm. Distinguishes state from task. Says "I am focused / I am not focused" or "I did not have the energy" |
| **3** | Notices the influence of the environment, including people, memes, and physical space. Says "The people around me pull me in that direction" or "I was influenced by others." Records how the environment affects them |
| **4** | Describes tasks in terms of roles, boundaries, and interfaces. Distinguishes "me" from "my role." Says "As a [role]" or "the system's promise." Produces systems analyses of situations |
| **5** | Integrates a systems worldview with agency. Creates forms that help others adopt the culture. Says "we as a system." Evidence includes mentoring, publications, and initiatives |

**Mismatch with §13.1.3 (21 November 2026).** The rubric describes the content of the worldview across phases, but the maturity definition concerns the quality of the reasoning behind decisions. Index 4 ("roles, boundaries, interfaces") describes systems thinking (`cp.int`). Index 5 includes agency and scope ("mentoring, publications"). The rubric remains in use until the scale specification (Part 7) replaces it. The owner of the related work is responsible for the diagnostic question.

### cp.skl — Self-Development Mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity of use of methods M001–M008 |
| Indicator | Level of method mastery: knows / applies occasionally / applies systematically / teaches others |
| Value (current) | Methods used in the current week |
| Value (baseline) | Methods that are firmly established, with at least six weeks of use |
| Potential | Uses all LR methods automatically as part of daily life and can teach them |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not know the LR methods (M001–M008) or knows them only in theory. Works by intuition and habit. No Time Accounting, development slots, or Day Open/Close |
| **2** | Knows 2–3 LR methods. Uses pomodoros or Day Open/Close occasionally. Sustains a rhythm for 2–3 weeks, then breaks it |
| **3** | Uses 4–6 LR methods consistently. Pomodoros and development slots are habits. Uses Day Open/Close regularly |
| **4** | Uses the full M001–M008 stack automatically. Integrates the methods into the daily routine without reminders. Understands where they stop being applicable |
| **5** | LR methods are a way of life. Adapts methods to personal circumstances. Can teach someone a method and support them as they master it |

**What this slice measures (21 November 2026).** This slice measures the means: depth and automaticity of method use. The overall development scale (scale specification, Part 10) measures the result: change in the characteristics themselves. These are different measurements of the self-development mastery node (`01B` D.152). Neither replaces the other: applying a method is not the same as making progress. Use the [Rhythmicity scale](#cprhy--rhythmicity) to assess how long it takes to resume normal practice after an interruption. The rubric includes indicators from other scales: regular Day Open/Close reflects composure and regularity. Teaching a method (index 5) can show mastery, but the size of the audience reflects scope (§13.1, general rules, item 3).

### cp.iwe — IWE Management

| Element | Value |
|---------|----------|
| Characteristic | Mastery of the work environment: ORZ rituals, pack and DS structures, knowledge routing, memory management, and agent configuration |
| Indicator | Exocortex maturity: share of tasks that use ORZ, presence of pack and DS structures, and Week Close / Month Close activity |
| Value (current) | Percentage of tasks that use ORZ this week |
| Value (baseline) | Sustained share and mature artifacts (work product contexts, captures, Week Close and Month Close) |
| Potential | Uses ORZ for 100% of significant tasks and has complete IWE infrastructure |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. No exocortex, although a bot may serve as a channel. Artifacts are ad hoc and disconnected. No work product contexts |
| **2** | Uses Opening and Closing occasionally (less than 30% of significant tasks). Starts a pack or DS structure but adds little to it. Has 1–2 work product contexts. Uses Day Open/Close irregularly and does not use Week Close |
| **3** | Uses ORZ for more than 60% of significant tasks. Uses Day Open/Close and Week Close regularly. Structures the pack and DS using templates. Has at least five work product contexts. Updates memory files |
| **4** | Uses ORZ for more than 90% of significant tasks. Follows protocols automatically. Has a mature exocortex: a pack with at least ten formalizations and a DS structure with clear routing. Uses Month Close as a ritual with an explicit feedback loop. Uses sub-agents |
| **5** | Uses ORZ for 100% of significant tasks. Extends protocols and documents the extensions for others. Teaches the method. Has a complete exocortex infrastructure: pack, DS, FMT templates, and a staging channel |

**The learner stage determines the IWE mastery stage name, not the cp index.**

The cp.iwe index (1–5) measures **demonstrated mastery** of environment management using the observable indicators above. The stage name ("User-1", "Developer-2", and so on) is the **expected name at each learner stage** and applies to both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Summary mapping (see §6.3 for the full table and rules):

| Learner stage | IWE mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both apply at this transition point) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** This section and §6.3 define the stage names. The shared module `DS-autonomous-agents/scripts/iwe_stage_names.py` implements them. Both `iwe-stage-controller.py` and `render-pilot-guides.py` import it. **The learner stage determines the stage name, not the cp.iwe index.**

> **The link to the learner stage guides recommendations only.** At learner stage 3 (Systematic), the expected profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving environment management. cp.iwe **does not block** stage assignment.

### cp.int — Systems Thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to see and analyze situations in terms of systems |
| Indicator | Use of distinctions (role, system, boundary, emergence, activity) in analyses of real situations |
| Value (current) | Number of distinctions the person uses in tasks this week |
| Value (baseline) | Distinctions the person uses consistently |
| Potential | Integrative complexity and the caliber of tasks the person can handle |

**Rubric for baseline indices 1–5.** Assess this slice through analysis of real situations, not through a quiz.

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not apply distinctions. Uses everyday language and explains problems through stories. Confuses a system with a group of people and a role with a job title |
| **2** | Applies 1–2 basic distinctions (system vs. process, method vs. tool). Makes frequent mistakes. Cannot apply them in an unfamiliar domain |
| **3** | Consistently applies 5–7 distinctions in familiar contexts. Identifies roles, boundaries, and interfaces. Needs an example in a new context |
| **4** | Applies at least ten distinctions in new situations without an example. Independently identifies systems that are not obvious. Critiques other people's analyses constructively |
| **5** | Integrates systems thinking. Creates new distinctions. Can reason about large systems. Teaches others how to analyze situations in terms of systems |

**Caveat (21 November 2026).** The diagnostic question uses self-assessment, although the rubric requires analysis of real situations. At index 5, teaching the method can show mastery, but the size of the audience reflects scope (§13.1, general rules, item 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate change and act autonomously |
| Indicator | Share of self-initiated actions versus reactive actions (tasks assigned by others) |
| Value (current) | Percentage for the week |
| Value (baseline) | Sustained share and the presence of projects the person started themselves |
| Potential | At least 80% self-initiated (Proactive, FORM.087) |
| Collection method (current) | Self-assessment: question 5 in the diagnosis (the `/diagnose` skill and the bot use the same question). Since survey v6.2, answer 5 is "I initiate almost all my tasks (more than 80%)." The previous answer ("I decide what other people work on") described scope rather than agency (§13.1, general rules, item 3). The follow-up question asks the participant to assess their responsibility for results. Its answer replaces the slice value, with a maximum of 4 (§6.1, phase 2). Answer 5 is "I always take responsibility and deal with the consequences myself." The previous answer ("I set the bar for others") also described scope. Added on 21 November 2026 and updated on 20 December 2026 |
| Indicator of self-initiation (target) | The person's share in making the decision, as defined in §13.1.2. Neither the current question nor the events capture this indicator. The slice measures the person's self-reported share of actions and does not verify their share in the decisions |

**Agency counts toward the minimum.** Since 20 October 2026, `cp.agt` counts toward the minimum of five mandatory slices at every stage (§5.1, §5.2). Diagnosis cannot determine a stage without a current `cp.agt` assessment, and stage 5 requires a score of 5. The slice does not lower the stored `attained_stage`.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Puts off decisions while waiting for permission or someone else to act. Says "They told me to" or "when I am allowed to" |
| **2** | Has 1–2 personal intentions. Initiates small changes. Most tasks come from others. Makes decisions slowly and often asks for approval |
| **3** | About half of their tasks come from their own goals. Maintains one focus of their own for several weeks, whether or not it is a project. Makes decisions in familiar contexts without asking for confirmation. Needs an example in unfamiliar contexts |
| **4** | Initiates more than 60% of actions. Has several independent projects. Acts under uncertainty by setting up an experiment, evaluating it, and adjusting |
| **5** | Initiates more than 80% of actions. Sets the agenda for their immediate circle. Initiates changes in systems without formal authority. Creates conditions that help others become proactive |

> **Decision of 29 October 2026:** At index 3, the person maintains one focus of their own for several weeks. It does not have to be a project. The previous wording, "maintains one active personal project," made the criterion impossible to meet in contexts where no project is necessary.

### cp.cre — IWE Creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to extending IWE infrastructure (pack, tools, and protocols) |
| Indicator | Level of original contribution, from using existing materials to creating new materials for others |
| Value (baseline) | Consistent patterns for creating IWE components |
| Potential | Creates templates and tools that other people use |

> **Axis for recommendations.** cp.cre is informational and does not block learner stage assignment. The first safe change to a personal IWE starts on day one of S1: the participant creates a note, a named browser conversation, and rules that link them to an external project. Systematic creation of structures, pack sections, and automations starts at stage 3 and above. After a separate start in RR, the participant can deepen this mastery in work environments. The Tailor uses cp.cre to recommend moving from using the environment to deliberately reshaping it.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses only prebuilt IWE templates without changes. Does not create pack sections |
| **2** | Makes minor customizations, such as changing settings and renaming files. Starts a pack structure from a template |
| **3** | Creates their own pack sections (02-domain-entities). Uses basic MCP tools. Extends protocols through extensions/ |
| **4** | Designs pack domains from scratch. Writes MCP scripts and hooks. Creates a staging channel for their rules |
| **5** | Creates FMT templates or MCP servers for others. Publishes IWE creation methods. Teaches others to build an IWE |

**The learner stage determines the mastery stage name (see cp.iwe in §4 and §6.3).**

The cp.cre index (0–5) measures **demonstrated mastery** of environment creation using the observable indicators above. To find the stage name ("Developer-1", "Developer-2", or "Developer-3"), use the learner stage and the table in §6.3, not the cp.cre index. At learner stages 1–2, the stage name remains "User," but `cp.cre` can be above zero. A personal note, a safely configured browser conversation, and a simple routing rule already show initial creation activity. Stage 3 marks the shift to systematic creation. Stages 4–5 involve more advanced reshaping of the IWE.

> **The link to the learner stage guides recommendations only.** To find the stage name ("User-N" / "Developer-N"), look up the learner stage in §6.3. At stage 1, the Tailor already suggests a minimal IWE creation task in a safe personal project. At stage 3 or above, if `cp.cre = 0`, the Tailor recommends systematic customization and creating the first pack sections. cp.cre **does not block** stage assignment.

### cp.knw — Systems Knowledge

| Element | Value |
|---------|----------|
| Characteristic | Mastery of SoTA methods in the person's professional domain |
| Indicator | Number of key domain methods the person incorporates into their work |
| Value (baseline) | Consistent use and recognition of applicability limits |
| Potential | Depends on the domain's SoTA and expands as it advances |

> **Outside the main focus of LR.** This slice contributes to the profile. It becomes a focus at stage 5 and in Work Development.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not study the domain's SoTA systematically. Selects methods at random. Uses no method consistently |
| **2** | Knows 2–3 key methods. Applies them to routine tasks without understanding their limits |
| **3** | Applies 4–6 SoTA methods in the domain. Knows when each method fits. Switches methods when one does not fit the task |
| **4** | Uses a complete working set of SoTA methods in the domain. Independently selects a method for a new task. Tracks changes in the SoTA |
| **5** | Creates or adapts methods for nonstandard tasks. Teaches others. Contributes to advancing the SoTA |

### cp.env — Environment and Surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital environment to support development |
| Indicator | Level of active environment management, from reacting to designing |
| Value (baseline) | Consistent patterns for managing the environment |
| Potential | Creates environments where others develop |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not recognize how the environment affects their development. Says "That is just how things are here. There is nothing I can do about it" |
| **2** | Notices influences such as toxic people and distracting apps, but does not manage them systematically |
| **3** | Actively selects communities, tools, and spaces. Removes obvious obstacles |
| **4** | Designs the environment: builds a circle of highly skilled people and creates conditions for regular practice |
| **5** | Creates an environment that helps others develop. Starts communities of practice and spaces for sharing methods |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of AI agent use as autopilot for common and routine tasks |
| Indicator | Level of delegation and automation through AI, from none to orchestration |
| Value (baseline) | Consistent patterns of AI agent use |
| Potential | Orchestrates multi-agent workflows and designs autopilots for others |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use AI tools or uses them only for search |
| **2** | Uses Claude or ChatGPT for conversational questions and answers. Does not build repeatable workflows |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the difference between autopilot and exoskeleton |
| **4** | Builds repeatable agent workflows using skills, hooks, and protocols. Delegates routine tasks to autopilot |
| **5** | Orchestrates multi-agent systems. Designs autopilots for the team. Documents delegation boundaries |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Uses IWE to augment thinking (exoskeleton), not replace it (autopilot) |
| Indicator | Level of deliberate IWE use to augment thinking: capture, routing, and systems analysis in IWE |
| Value (baseline) | Consistent use of IWE to augment thinking: the person formalizes distinctions rather than just storing information |
| Potential | IWE is a seamless extension of thinking. The person can explain results without saying "AI suggested it" |

> **Exoskeleton ≠ Autopilot** (DP.D.046). Test: "Can you explain the result without saying 'AI suggested it'?" Yes → exoskeleton. No → autopilot.

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses IWE only for storage or chat, not to augment thinking |
| **2** | Uses IWE passively to read and find ready-made material. Captures knowledge rarely and inconsistently |
| **3** | Actively extracts knowledge and captures distinctions in the pack. Follows routing rules. Reflects during Week Close |
| **4** | Uses the full ORZ cycle and captures knowledge at each work milestone. The pack grows as part of everyday work. Uses Month Close for strategic reflection |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying "AI suggested it." Teaches others to think with an exoskeleton |

### cp.cult — Culture and Transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberate transfer of methods, worldview, and development culture to others |
| Indicator | How systematically the person transfers culture, from no transfer to building cultural infrastructure |
| Value (baseline) | Consistent patterns of transfer, not one-off explanations |
| Potential | Creates cultural infrastructure (programs and templates) that others can use without the author |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not transfer methods to others. Keeps their practice personal |
| **2** | Shares informally on request, for example by explaining a method to an acquaintance. Has no system for transfer |
| **3** | Mentors 1–2 people. Writes notes or instructions for others. Publishes material, even if only on a personal channel |
| **4** | Transfers knowledge systematically through an onboarding program, public material, and workshops |
| **5** | Creates cultural infrastructure: builds courses and IWE templates and trains trainers. Extends their influence without direct involvement |

### cp.traj — Trajectory and Reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberately directs personal development by setting time horizons, reflecting on progress, and adjusting course |
| Indicator | How deliberately and systematically the person manages their own trajectory |
| Value (baseline) | Consistent rituals for reflecting on progress, so the person can see where they are going rather than just carrying out tasks |
| Potential | Maintains a long-term trajectory with planning horizons and can help others design their own trajectories |

**Rubric for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not reflect on personal development. Says "It turned out the way it turned out" |
| **2** | Occasionally looks back when prompted. Reacts to events rather than steering their development |
| **3** | Regularly uses Week Close to analyze progress. Sees how progress changes over time. Adjusts plans based on results |
| **4** | Uses Month Close, Quarter Close, and a strategy session. Manages weekly, quarterly, and yearly horizons. Notices what helps or slows development |
| **5** | Deliberately designs a long-term trajectory. Mentors others in trajectory design. Passes on a culture of reflection |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Assigning stages based on mandatory requirements

The assignment procedure applies stages 1–5 to a person in the learner role. It covers people without a qualification degree and First-Year Students with verified work actions. For Worker and higher qualification degrees, the indicators for the corresponding degree describe current progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree), the Methods Council awards the degree, and the platform receives the verified result from the learning system.

**Adopted procedure.**

- **Assessor.** Automatically assigns stages 1–4 when the participant meets all requirements that the Assessor can verify automatically. It shows the evidence and offers recommendations for self-assessment from the checklist. If evidence for a requirement is insufficient, it shows "no data" and may suggest a next step.
- **Mentor.** Assigns the stage directly based on their own observations and evidence from the participant. The mentor can use the checklist.
- **Diagnostician.** Assigns stages 1–4 through a survey in the bot or IWE. The questions come from the checklist. The Diagnostician determines readiness for stage 5 but does not assign it.

Only a human mentor assigns stage 5 (LR.DEC.2026-12-23-01), based on the composite check in §5.2, which requires diagnostic results. New assessments do not remove an assigned stage. The owner of the related work manages implementation.

**Cumulative Assessor requirements.** For automatic assignment, the Assessor checks the requirements for the selected stage and for every lower stage, even when a participant skips stages. Stage 1 has no requirements. Only verified conditions with unambiguous calculations become requirements. The calculations for new requirements still need testing on the new test stand. The LR program model publishes the requirements, verification methods, and main work products for stage 1, stage 2, stage 3, stage 4, and stage 5.

**Assessor indicators.** For each indicator it checks, the Assessor shows the person's action, observed value, threshold, time window, and evidence source. For a work product, the Assessor checks for observable creation, updating, completion, or use, whichever the work product requires. The card for the corresponding stage defines quantitative criteria for specific actions and work products. When data is insufficient, the Assessor shows "no data." When no reliable automated check exists, it shows a self-assessment question. The Assessor uses signals from text with the participant's consent. For memes and attitudes toward work, it provides self-assessment prompts without automatically inferring a stage.

**Recommendations for self-assessment.** The participant checklist shows recommendations alongside the results of automated checks. Starting at stage 2, each stage checklist shows key work products from the previous stage. The participant presents the work products, at least to themselves, and assesses them against the checklist. The Stakeholder Map is a stage 3 work product and appears in the recommendations for stage 4. The Assessor offers recommendations both when assigning a stage and when evidence is missing. Only the requirements it can verify automatically determine the stage it assigns.

**Evidence for stage 3–4 requirements.** The Assessor uses evidence of a verified action and records of where, when, and by whom it was recorded. The source can be IWE, the learning system, the club, or the bot. For each requirement, the Assessor checks the action, the work product, and whether the record belongs to the participant. Opening an interface, publishing a message, submitting an assignment, or receiving points confirms only that specific action.

- **WeekPlan and the result of a top-priority work item.** The review event links the participant, the week, and the plan version. For stages 3 and 4, the participant must have reviewed the WeekPlan within the past seven days. Stage 3 also requires evidence that at least one item marked as a top priority in the plan produced a result. For stage 4, the Assessor checks plan completeness against the list of current project work items.
- **Agreed project outcome.** The participant records the outcome agreed with the recipient and links the work products to the project and recipient. The platform records acceptance when the recipient explicitly confirms it and links that confirmation to the outcome presented. The Assessor separately checks verified completion of the project's work products and acceptance of the agreed outcome by the recipient. Both pieces of evidence must refer to the same project. Until verifiable evidence exists, the Assessor shows "no data." Mentors and the Diagnostician use their own methods described in §5.1.

#### Systematicity index thresholds

To show the participant's rhythm over a time window, the Assessor counts days of verified study or practice under §12.2. It counts each calendar date once. The table gives reference thresholds for the current calculation. Verification covers the thresholds and their conversion to whole days. Whether these numbers apply to days of verified practice still needs testing.

| Index-equivalent stage | Minimum days in window | Window |
|---|---:|---:|
| 1 "Sporadic" | 1 | 7 days |
| 2 "Practitioner" | 12 | 28 days |
| 3 "Systematic" | 40 | 56 days |
| 4 "Disciplined" | 72 | 84 days |
| 5 "Proactive" | 161 | 168 days |

The current index calculation uses a broader set of events, including ritual check-ins and qualification award records. Applying the same thresholds to the narrower source of verified practice days requires comparing results over the same windows. The owner of the related work compares the calculations before rollout.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation as of 8 December 2026

> **Status.** This section describes the calculation as of 8 December 2026. The procedure adopted on 18 December 2026 is in preparation for rollout.

**Who receives a stage and what happens when data is missing.**

- The calculation does not assign a learner stage or write to the stage log for participants with a qualification degree of Worker or higher. Existing stage records remain. The diagnostic result for the learner role (§6.1) still appears as before.
- For everyone else, the calculation uses activity and diagnosis, the two paths below. A missing qualification record does not prevent stage assignment.
- If the calculation has no data to determine a stage, it assigns stage 1, "Sporadic." This does not lower an attained stage.
- The first assignment does not count as progress, so the participant receives no notification.

```
1. Activity path (Attestor): apply the aggregation rule in §13.3 to the behaviour-based characteristics in §13.3b.
2. Diagnosis path (Diagnostician): up to five questions on the cp slices → cp profile. Stage = cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher of the two results. A low result on one path does not block the other.
4. The stage does not decrease automatically. It represents a stage the participant attained.
5. Stage 5 requires diagnosis, the composite gate in §5.2, and assignment by a human mentor.
```

**Participants can skip stages (decision of 31 October 2026, based on a shadow run with 55 participants who consented to tracking).** Diagnosis can raise a participant by any number of stages. The decision rejected a tested alternative that capped diagnosis at one stage above the activity result. The calculation runs only for participants who consent to behaviour tracking.

**Agency counts toward the minimum at every stage (as implemented in `cp_assessment.compute_cp_stage`).** The previous revision used only the four core slices for stages 1–4 and checked `cp.agt` only for the 4→5 transition.

**Regression (decision of 31 October 2026; production did not yet send regression notifications as of 8 December 2026).** Regression occurs when the activity path returns a stage below the current one for four consecutive weekly assessments. While regression persists, the participant receives a weekly message: "Your activity has declined. Please take the diagnosis again." The stage does not change. Notifications stop when the activity path returns to the current stage. A missing activity signal does not count as regression. The old rule that the bh signal could not exceed the cp profile no longer applies. A person with high systematicity (bh.sys=5) and a low worldview score (cp.wld=2) receives the stage from the activity path, while diagnosis remains a separate path to a higher stage.

**First stage (since 8 December 2026).** The former distinction between an administrative starting point and a confirmed current stage no longer applies. Previously, `current_stage = None` until the participant had seven days of observations or a current diagnosis. Now a participant without data receives stage 1, "Sporadic," through the same record as a calculated stage. Under the two-path calculation, the activity path itself can return stage 1 as the scale minimum. Zero-valued indicators in the evidence record show that the participant has no activity. A separate "default" label appears only when the calculation returns no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for RR

> **Program boundary under the current PD.FORM.003 §5:** Stage 4 marks basic completion of LR. Stage 5 marks advanced completion of LR for participants who become Proactive within the program. It also establishes readiness and eligibility for RR. The gate confirms readiness for stage 5. A human mentor assigns the stage (§5.1). Passing the gate does not enroll the participant in RR or start the program.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp criteria below (§12.3 no longer applies to assignments from 15 October 2026; the change passed acceptance on 20 October 2026); (ii) the transition profile metric gate, with confidence of at least medium, based only on the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) recent evidence of an actual change in activity scope at level 2 or higher (PD.FORM.093 §7.2: confidence ≥ medium, and both the change and the diagnostic session occurred within the last three months).

**cp part of the RCS gate:** for the transition from stage 4 to stage 5:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (sustained share of self-initiated actions)

> **Decision of 20 October 2026: the rule follows the implementation.** The stage confirmed by diagnosis is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`). Stage 5 therefore requires a score of 5 on all five slices. The previous rule (at least 4 on each) was less strict than the implementation and no longer applies.
- **TTL gate:** All blocking cp slices have assessments from the past six months.
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate is not the enrollment gate for a specific RR program.** A Work Development program can separately require the participant to demonstrate an operational cycle in their own AI environment: enter the environment independently, formulate a real task and a result criterion, delegate a bounded part of the task to AI, save decisions and context, verify the answer independently, resume after an interruption, and present the result with evidence. This check is not part of `stage5_gate_status`, does not change `current_stage` or `attained_stage`, and does not make `cp.iwe` or `cp.cre` blocking slices.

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
# Number of consecutive, fully observed calendar days ending today.
# Days without events are valid; gaps in ingestion are not.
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

**Stage 5 assignment.** Passing the gate shows readiness for stage 5 (`stage5_gate_status = passed`). Until the mentor assigns it, `rr_readiness_status` remains `not_ready`. Only a human mentor assigns the stage (`stage5_assigned_by_mentor`, decision of 23 December 2026, LR.DEC.2026-12-23-01). Until then, the calculation returns at most stage 4. The `stage5_assigned_by_mentor` flag is an input to the calculation. It represents the mentor's record assigning stage 5 to this participant. The implementation determines where to store that record.

**Separate states.** `candidate_stage` and `current_stage` are equal and show the current state that recent data supports. If the seven-day bh window is incomplete, telemetry has a gap, or the core cp profile has expired or is incomplete, both are `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes between a failed 4→5 transition check and a transition the system cannot yet assess. `attained_stage` records the highest stage the learner has attained. It is not a qualification and never decreases. Before the first confirmed assessment, `previous_attained_stage` and `attained_stage` are both `None`. When evidence expires or results drop temporarily, the current assessment can fall or become indeterminate, but the attained stage remains on record. The LR lifecycle tracks four independent facts: `lr_basic_result_achieved_at` (first confirmation of stage 4), `lr_advanced_result_achieved_at` (first confirmation of stage 5), `lr_program_completed_at` (when the participant actually completes their chosen trajectory), and `lr_completion_stage ∈ {4, 5}` (stage at completion). If the participant continues in the program after stage 4, the system can record completion at stage 5. If the participant completes the program at stage 4 and later attains stage 5, the system records it as an advanced milestone without changing the historical completion record.

When the mentor assigns stage 5 and all gate evidence is current, `rr_readiness_status = ready`. This eligibility does not last indefinitely. Before the participant actually starts RR, the system checks the full gate again, including the TTL of blocking cp slices and how recent the evidence of real change is. Expired evidence or lower results produce `revalidation_required`, not a retroactive stage reduction. `rr_started` remains a separate historical event. The system records it only when `rr_ready_at_start = true`.

### 5.3 Bottleneck

**Bottleneck for stages 1–4** = the cp slice with the lowest index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and the Tailor use the bottleneck to choose the content focus for the quarter. When preparing for the 4→5 transition, they show a low `cp.agt` score separately as a **transition blocker**. It does not lower a previously confirmed stage 4.

> **cp.iwe and cp.cre do not count toward the bottleneck.** The Tailor separately reviews the IWE mastery stage names (User 1–3 / Developer 1–3) and recommends ways to develop mastery along those axes. See §6.3.

### 5.4 Informational cp slices do not block stage assignment

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, and cp.traj **describe the profile, not the stage**. They influence:
- The Navigator's recommendations
- The Tailor's content selection (cp.iwe and cp.cre → IWE mastery stage names, see §6.3)
- Channel selection (cp.auto → depth of autopilot use)

> **The IWE mastery axes (cp.iwe, cp.cre) are a special case of informational slices.** They have named stages (User 1–3 / Developer 1–3) and markers that link them to learner stages. The Tailor shows this two-dimensional map in the personal guide to recommend ways to develop mastery of the environment.

---

## 6. Use by platform roles

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and up to one follow-up** (five mandatory slices plus the informational `cp.iwe`; 15 November 2026).

#### User-facing language boundary — mandatory for every interface

The diagnostician uses plain language. Never show users internal codes or fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, code expressions, or internal labels such as TTL, CAT, or RCS. Use them only to calculate and record the result.

- Ask questions **one at a time**. Do not show the entire survey, all scoring rubrics, or instructions such as "Add an artifact for each score" up front.
- Before the first question, say: "I will ask six short questions, one at a time, and may ask one follow-up. Choose the closest option. If none fits or you are unsure, answer in your own words. Here, practice means doing something specific to develop yourself: planning, keeping records, applying a method you chose, or reviewing the result. A review is a quick check of what worked and what to change."
- Use the numbers 1–5 only to make the current question easier to answer. After the user chooses, acknowledge the answer in plain language rather than repeating the slice code.
- Replace "artifact" in user-facing text with a concrete example: a time accounting entry, a weekly review, an analysis of a decision, or a finished piece of work.
- Call the `bottleneck` the "growth priority" or "what is holding you back most from reaching the next stage."
- Save the result "in your IWE development profile." Do not show the user the technical name of the data store.
- Explain the limit on repeat assessments this way: "You usually take this assessment no more than once every seven days so that a passing mood does not distort the result." Do not use the word "cooldown."
- If the previous assessment date is unavailable, do not make the user handle the technical check by giving them a long warning. Ask one short question: "Have you taken this assessment in the past seven days?" If they say yes, show the current result and suggest returning later. If they say no, continue.
- Ask everyone the initiative question (`cp.agt`): agency counts toward the minimum at every stage. This decision replaces the previous rule that asked it only when checking the 4→5 transition.
- Check question wording against the registry of concepts and kinds. A task or situation is not a system. Do not describe principles or rules as taking action. Use one kind per list.

> **CAT principle (Computerized Adaptive Testing):** start in the **middle (stage 3)**, not at stage 1. Making experienced people start from the basics adds friction without providing information. A score of ≥ 3 skips Phase 2. A score of ≤ 2 triggers a follow-up on the bottleneck (Phase 2).
>
> **Two modes:** platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons numbered 1–5). Coaching mode uses open questions asked by a human coach.

**Phase 1. Initial assessment** (six questions: five mandatory slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 reference point) | Scoring rubric, 1–5 |
|---------|--------------------------------|-------------|
| **cp.rhy** | "How regularly do you set aside time for self-development and record the result?" | 1: I do it sporadically; 2: I come back to it from time to time, without a schedule; 3: I do it every week and track the time I spend; 4: I do it most days and review the results regularly; 5: I do it every day, missing no more than one or two days a month |
| **cp.wld** | "What do you rely on when making an important decision?" | 1: Mostly my first instinct; 2: I try different options without a consistent approach; 3: I deliberately rely on my principles; 4: I put my views on life into words and find the best methods that fit them; 5: I think it through step by step and check against my principles. I change the principle and methods if experience shows that they do not work |
| **cp.skl** | "How do you choose and apply a self-development method to a real task?" | 1: I act on autopilot; 2: I think about how to proceed but do not find an answer; 3: I follow existing instructions, a method, or an algorithm; 4: I choose from several methods and adapt one to the situation; 5: I create or improve methods and test whether they work better in practice |
| **cp.int** | "How do you analyze a complex situation that involves several people or systems?" | 1: I do not use a specific method yet; 2: I know some concepts but do not apply them; 3: I identify the participants, their roles, and the boundaries; 4: I put together a coherent analysis of goals, constraints, and interactions; 5: I do this for every unfamiliar situation at work and in life |
| **cp.agt** | "What share of your tasks in the past month did you start on your own initiative?" | 1: I have not thought about it; 2: Other people assign almost everything, and I only occasionally start something myself; 3: About half are my own; 4: I start most of them; 5: I start almost all of them (more than 80%) |

One file, PD.FORM.089-survey.yaml, holds the operational wording of the questions and answers in plain language based on these rubrics. The learning context service runs the survey using a snapshot of the file. The bot, website, and VS Code display the service response. Until the bot and the `/diagnose` skill switch to the service, both retain their own copies. When you edit a question, update the file and both copies.

**Survey version.** A score of 5 describes the level of the characteristic itself. The update changed five answers to main questions and two answers to follow-up questions (`cp.int`, `cp.agt`). Helping and influencing other people count as scope (§13.1, general rule 3). The stage 5 assessment verifies scope separately (§5.2, condition iii). The service records answers to the updated wording as `v6.2` and earlier answers as `v5.0`. It does not recalculate earlier scores. Each assessment uses the version under which the user answered. The update did not change the baseline index rubrics in §4. Signs that a person passes a method on to others still count as evidence of mastery at index 5 in those rubrics, not as a survey answer criterion.

**Version `v6.3` (after website testing).** The update changed the question about rhythm and the answers about decisions (3–5), how the person acts (1–3), systems thinking (5), initiative (1–2), and the work environment (1 and 5), as well as the fifth answer to the follow-up about responsibility. Following existing instructions now scores 3 rather than 2, so some people receive a higher `cp.skl` score. Results from `v6.2` remain valid. Do not ask people to retake the survey because the wording changed.

If all four scores are ≥ 3, skip Phase 2.

Score `cp.skl` with a separate question. Rhythm and mastery may correlate, but neither slice determines the other. Ask everyone about `cp.agt` (decision of 20 October 2026). `bh.agn` remains an independent behavioral signal.

**Phase 2. Bottleneck follow-up** (1–2 questions, only if a candidate scores < 3)

The follow-up answer replaces the slice score, up to a maximum of 4. The follow-up measures a related trait. For `cp.agt`, it measures responsibility for the result, not the share of self-initiated tasks. Only the main question can yield a score of 5.

| cp slice | Follow-up question |
|---------|-------------------|
| **cp.rhy bottleneck** | "After a long break, such as an illness or a rush at work, how long does it take you to get back into your routine?" |
| **cp.skl bottleneck** | "Show me the last time you used a method. What task were you working on, why did you choose that method, and what changed?" |
| **cp.wld bottleneck** | "Have you had to explain an important decision to someone else? Did you explain it by describing what happened or by describing which roles you chose?" |
| **cp.int bottleneck** | "Can you show me something you produced where you used systems language, such as roles, boundaries, or interfaces?" |

**Phase 3. Cross-check independent bh signals** (0 questions, automatic in platform mode)

The diagnostician requests bh data from the Attestor (DP.ROLE.041). `bh.*` does not overwrite `cp.*` or substitute for a survey answer. Agreement increases confidence. A discrepancy triggers a follow-up question or an artifact audit. The assessment remains `indeterminate` until a material discrepancy is resolved. It does not automatically increase.

| bh signal | Cross-check against | Rule |
|-----------|-----------------|---------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time gives a reason to check rhythm and method mastery, but does not prove their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps support or contradict the person's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | These are independent measures of agency. Do not equate the codes or copy values automatically |

> **Coaching alternative (without Activity Hub):** an artifact audit provides evidence for assessing confidence. Sources include Git repositories, week-close and day-close records, speech analysis, and work product contexts. The audit does not generate `cp.*` automatically or replace an assessment question.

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
# Pilot decision of 20 October 2026: cp.agt counts toward the minimum at every stage.
# Stage 5 requires a score of 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre guide recommendations. They do not block a stage.
# current_stage comes from the full calculation in §5.2. A mentor-assigned
# stage 5 with a fresh gate yields "Developer-3". An expired profile does not
# receive a misleading current-stage label.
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

**Admission table: learner stage → program phase** (Personal Development (LR) practicum README, "Defense Checklist" section; 15 November 2026). Calculating the learner stage and admitting someone to a program phase are separate decisions. The table only maps a stage that has already been calculated to a phase.

| Learner stage | Program phase | Transition the phase prepares the learner for |
|---|---|---|
| 1 Sporadic | S0 "Rhythmicity" (S1 is also open to learners at stage 1) | 1 → 2 |
| 2 Practitioner | S1 "Composure" | 1–2 → 3 |
| 3 Systematic | S2 "Agency" | 3 → 4 |
| 4 Disciplined | S3 "Systems Practice" or direct entry to Work Development (RR). Choose after consulting IWE or a mentor | 4 → 5 |
| 5 Proactive | Work Development | — |

The previous formula, "stage N → stream S N," pointed to a nonexistent S4 phase and moved the participant one phase ahead. It no longer applies.

**Worker qualification and above.** Stages 1–5 and phases S0–S3 apply only to the learner role (PD.FORM.105 §2). For anyone with a Worker qualification or higher, the result therefore gives two separate answers:

1. **Program based on qualification** — use the qualification, not the assessment (PD.FORM.105 §3, §5): Worker, Strategist, Specialist, or Practicing Professional — Work Development; Master — Research Development (IR) or the next round of Work Development; Reformer — Research Development or the Public Education Program; Changemaker (revolutionary, listed in some records as "Revolutionary" or "Public Figure") — Public Education Program.
2. **Learner role** — report what the assessment shows. With all scores at 5 or confirmed stage 5, there are no gaps and no extra phase to take. At stage 4, S3 is also available. Consult IWE or a mentor to decide whether to take it. At stages 1–3, show the stage and weakest slice, and recommend the corresponding Personal Development phase from the table above as an additional option.

Tell qualified participants directly that the assessment measures their ability in the learner role to develop themselves and their AI environment. It does not change or confirm their qualification. Do not show them the note about signs of stage 5. If no qualification data is available, show the standard learner result.

This block determines placement within the basic Personal Development streams. A learner can reach stage 5 on the advanced Personal Development trajectory. The first confirmation requires passing the full gate in §5.2 and a human mentor assigning the stage. When the full gate result is fresh and a mentor has assigned stage 5, `rr_readiness_status = ready` applies. The handoff to Work Development and the start of that program are separate steps. A cp profile alone cannot award stage 5 without the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` applies to all five mandatory slices (the four core slices plus `cp.agt`) at any current score. This has applied since 20 October 2026. Previously, `cp.agt` applied only to the 4→5 transition. An expired core profile yields `stage_evaluation_status = indeterminate` rather than lowering `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum interval between assessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than 7 days old, show the current result and suggest returning after the interval. Do not force a new assessment. In user-facing text, use the explanation above, not the word "cooldown."
- For stage 4 and above: `bottleneck_slice = None`. When all five mandatory slices (including `cp.agt`) score ≥ 4, the differences are too small for the stage 1–4 bottleneck to guide action. `cp.agt` no longer blocks the transition separately: agency counts toward the overall minimum. The old runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: 6 months, unchanged.

**Internal diagnostician output** (do not show this output to the user as is):

```
Stage: 3 (Systematic) → program phase: S2 "Agency" (recommended_stream: S3 — internal code)
Skip: start at stage 3 (skip_to_stage=3, not necessarily at S1)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
Gate 4→5: cp.agt=3 (does not yet apply at stage 3)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE mastery stage at stage 3: "User-3 + Developer-1" (the label depends on the learner stage, §6.3)
Actual vs. expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — recommend that the Tailor suggest getting started with creating in IWE (cp.cre 0→1)
valid_until: 2026-11-17
Gap to stage 4: strengthen cp.skl (Self-Development Methods, baseline 2→3)
```

**User-facing output:**

```text
Your current stage is Systematic (3 out of 5).

Strengths: [one or two points in plain language].
Growth priority: [one clear point without an internal code].
Recommended action: [one concrete action].

I saved your result in your IWE development profile. It is usually best to wait at least seven days before taking the assessment again.
```

### 6.2 Navigator (MIM.R.007)

The navigator uses the bottleneck to set the quarterly focus. The goal is to raise the baseline index of the bottleneck cp slice by one point.

### 6.3 Tailor (MIM.SOP.001)

- The quarterly content focus is the bottleneck among the four core cp slices: cp.rhy, cp.wld, cp.skl, and cp.int.
- When preparing for the 4→5 transition, `cp.agt < 4` yields a separate recommendation on agency. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel: the degree of autopilot use determines the type of content.
- cp.int: For 3→4, expand potential through M4 in Personal Development. For 4→5, continue along the advanced Personal Development trajectory and build readiness for Work Development.

**The IWE mastery stage depends on the learner stage, not the cp index.** Source of truth:

| Learner stage | IWE mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (both at once, during the transition) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintained) | 2 |
| 5 Proactive | **Developer-3** | 3+ (taught to others) | 3 |

**Ladder principle:** At stages 1–2, the person learns to use the environment. Managing the environment is the primary axis. Stage 3 marks a transition: the person reaches User-3 and starts Developer-1 at the same time. At stages 4–5, the primary axis is creation (Developer-2 → Developer-3). The person continues to use the environment at level 3 or higher.

**What the tailor shows in the personal guide** (the "IWE Mastery Stage" block):
- The name of the current mastery stage, based on the learner stage in the table above.
- The actual cp.iwe and cp.cre scores from the diagnostician.
- The gap from expectations. If cp.iwe or cp.cre falls below the expected value, highlight what to improve.

**Tailor recommendation logic:**

1. If actual cp.iwe is below the value expected for the stage, recommend content on mastering routines such as Day Open, Day Close, Week Close, and routing.
2. If cp.cre = 0 at stage 3 or above, recommend content on basic environment customization (settings, first pack sections, extension files) as a way into Developer-1.
3. If cp.cre is below expectations at stages 4–5, recommend content on more advanced creation (pack domains, MCP tools, extensions).
4. If the profile meets or exceeds expectations, recommend content for the next mastery stage or for broadening foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block the learner stage.** These axes guide recommendations. The dual RCS gate (§5.1) determines stages 1–4. Stage 5 also requires the full Proactive gate (§5.2) and assignment by a human mentor, regardless of whether the learner has started Work Development.

### 6.4 Orchestrator

The orchestrator sees the full cp profile and the bh metrics (§12). Triggers for adjusting the day:
- A sharp deviation in bh.sys from the norm triggers a protective response to restore the rhythm.
- A bh.stb signal (maximum gap) triggers a suggestion to restart with a short session.

---

## 7. Links to other formalizations

| Item | Relationship to RCS |
|---------|-------------|
| **PD.FORM.088** (Human Potential) | Each cp slice uses the four-level model in §2 |
| **PD.FORM.080** (Stage × Direction Matrix) | The two lines in §3.1 provide the core cp slices. §7.1 defines the full gate for the 4→5 transition |
| **PD.FORM.087** (Creator Role Trajectory Model) | cp.agt is part of the gate for stage 5, Proactive |
| **PD.FORM.003** (Learner Stages) | Describes the stages and the boundary between programs: stage 4 completes basic Personal Development, and stage 5 completes advanced Personal Development and indicates readiness for Work Development. Starting Work Development is a separate event |
| **PD.FORM.093** (Proactive Profile) | The characteristic metrics gate and the real change gate for stage 5 and Work Development readiness |
| **PD.FORM.001** (Two Objects of Development) | cp.wld/cp.int = worldview; cp.rhy/cp.skl/cp.iwe = mastery |
| **D.139, D.140, D.141** | Prerequisite distinctions (system, characteristic, role) |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs. cp.auto) |

---

## 8. Known gaps in the current version

1. **cp rubric calibration.** The baseline index rubrics need validation in pilot testing, especially at the 3↔4 and 4↔5 boundaries. Status: **pending v5** (pilot tests, summer 2026).
2. **cp.knw (Systems Knowledge).** The rubrics are a minimal, domain-independent version. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the design of Work Development.
3. **cp.agt measurement.** `wp_created` has no `initiator` field. The MVP treats all `wp_created` events as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl lacks actual_hours data.** An Activity Hub update adds actual time to wp_completed. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **cp slice TTL is not automated.** The diagnostician must manually check the date of the last assessment. An automatic TTL trigger is pending.
6. **cp.auto and cp.exo are difficult to distinguish.** The boundary between autopilot and exoskeleton is unclear in an actual assessment conversation. The MVP uses this question to distinguish them: "Can you explain it without saying 'AI suggested it'?"
7. **Downstream calculators have not migrated to v5.0.1.** Current code still uses the previous cp confirmation and routing rules. The migration must cover `current_stage = NULL` until the full week-long bh window and a fresh core cp profile are available; `activity_domain` as the source of practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` until first confirmation. Until the migration and consumer checks are complete, this version remains a normative draft. Do not treat automatic stage assignment and Work Development readiness under the new gate as implemented.

---

## 9. Roadmap

| Iteration | Scope | Status |
|----------|-----------|--------|
| v0 | Structure, 7 cp slices, groups of four, stage rule | ✅ Done (21 April) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, and M4 | ✅ Done (21 April) |
| v2 | Rubrics for M3, IT, and A; diagnostician measurement algorithm | ✅ Done (4 May) |
| v3 | MVP bh model (5 characteristics): §12 and minimum requirements matrix. stage_config.py. Pilot tests | ✅ Done (14 May) |
| v4 | Race Car Ontology (§1); 13 cp slices (§2 and §4); 7 bh characteristics (§12, adding bh.stb and bh.scl); dual gate (§5); K2/K4/Z2/Z4 fixes | ✅ Done (15 May) |
| v4.1 | bh.inv self-report source extension: 4 source values for slot_logged | ✅ Done (15 May) |
| v4.2 | §6.1 update: CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, formula for cp_confirmed_stage, skip_to_stage, and recommended_stream. Implementation: DP.ROLE.042 | ✅ Done (16 May) |
| **v5.0** | Moves cp.iwe from mandatory to informational (§2, §5.1–5.4, §6.1, §6.3). Adds IWE mastery stage names on two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Links them to the learner stage as expectations for recommendations. The tailor receives a two-dimensional IWE mastery map for recommendations. **Breaking change:** the mandatory core array for stages 1–4 shrinks to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt is a conditional fifth slice only for the 4→5 transition. The downstream stage_evaluator is unaffected because it uses bh, not cp | ✅ Done (17 May) |
| **v5.0.1 (for accounts without a stage log entry)** | Aligns the program boundary with PD.FORM.003: stage 5 can complete the advanced Personal Development trajectory and indicates readiness for Work Development, but does not start it. The 4→5 transition has a dedicated gate with no alternate route to stage 5 assignment. Adds PD.FORM.093 checks | Formalization ready (25 August). Applies to accounts without a stage log entry (§13.6) |
| **v5.0.2 (user-facing language)** | Sets the language boundary for the browser assessment: one question at a time, without `cp.*`, `bottleneck`, TTL, or table names. Uses observable behavior in rubrics and explains repeat assessments without "cooldown." The new anchors may shift self-assessments compared with the earlier terse wording. Check comparability at the next validation and recalibrate thresholds if needed | Formalization ready (26 September, accepted in live testing). Formula and thresholds unchanged |
| **v6.0 (§13; header version since 31 October 2026)** | Combines the bh/cp catalog and 4 PD.FORM.093 characteristics into one catalog of 9. The 15 October decision defined the rollout: include five personal characteristics, use four in stage gates, add environment capability in Phase 2, and include three supporting characteristics. The consistent profile rule replaces the stage minimum | Formalization ready (13 September). In production calculations since 15 October 2026, `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: six questions, including `cp.agt` for everyone. This resolves the discrepancy with the 20 October decision in §2, §4, and §6.1. Operational question wording uses plain language and follows the registry of concepts and kinds. The learner stage → program phase admission table replaces "stage N → stream S N." Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization ready. In the bot and service since 15 November 2026 |
| **v6.0.2 (15 November 2026)** | §6.1: for Worker qualifications and above, shows the program based on qualification and a separate result for the learner role. Stage 4 allows S3 or direct entry to Work Development after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization ready. Implementation pending merge |
| **v6.0.3 (21 November 2026)** | §13.1: general measurement rules (bearer, "no data," scope, pack, and scale specification). §13.1.2: four distinct objects of agency instead of the 13 September consolidation, decision share, and cross-check with PD.FORM.113. §13.1.3: quality of evidence and conversation traces. §13.2: explicit status of sources for agency, maturity, systems practice, productivity, resource capacity, and stress resilience. Adds discrepancy notes to `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.0.4 (21 November 2026)** | Removes the characteristic count from the §13 heading. Adds §13.1.7 and the curiosity catalog entry. The name was set on 21 November. Decisions on 20 and 21 November excluded it from the stage calculation and graduate profile. §13.1.5: scores 3–5 for environment capability use environment functions; the pair is the bearer. General rules clarify the bearer and how the scale specification treats an accepted agent suggestion. Adds potential as decided on 20 November, item 13 (§13.1, §13.7 item 2), and clarifies the 4→5 gate (item 3). Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.1 (8 December 2026)** | Enables §5.1 in production calculations. Does not assign a stage to people qualified as Worker or above. No data means stage 1, with no distinction between the administrative starting stage and the current stage. Does not notify participants of their first assignment. §12.2: submitted task answers and tables in the learning system count toward practice days and methodical practice |
| **v6.1-draft (31 October 2026)** | §5.1: replaces the dual gate with two independent paths to stages 1–4 (activity and assessment, taking the higher result). The stage does not decrease. A setback triggers a message once a week. Only assessment can lead to stage 5. Adds §13.3b, "Activity Path" (composure, agency, clarity). A shadow run took place on 31 October with 55 consenting participants. Code is behind a feature flag on the activity-hub branch. It has not merged into main and is not enabled | ⏳ Awaiting activation |
| **v6.2 (20 December 2026)** | §6.1: a score of 5 on five main and two follow-up questions describes the characteristic level, not scope. A follow-up answer scores at most 4. The service records the survey version with the answer. The "Collection Method" row for `cp.agt` in §4 now follows this rule |
| **Survey v6.3 (26 December 2026)** | §6.1: revises question and answer wording after website testing. Following existing instructions scores 3 on `cp.skl`. The calculation model and thresholds are unchanged |
| v5.1 | Domain-specific cp.knw rubrics; automatic TTL for cp slices; bh.scl with actual_hours; cp.agt with the initiator field | ⏳ Pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage × Direction Matrix (two lines in §3.1 and the full gate for the 4→5 transition in §7.1)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — Personal Development → Work Development Transition Profile: Characteristics and Real Change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (worldview and mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: defines the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — The third, broader formalization of agency (§13.1.2). Cross-check deferred
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr) for qualification degrees. Family A refers to the list of characteristics from before the reform. See the update in the cascade map in §13.7, item 8
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics from Activity Hub events provide automated signals for the Attestor. These signals do not replace the diagnostician or create cp values. The result for stages 1–4 always requires the composition in §5.1.
>
> **Codes:** `bh.` = behavior (behavioral metrics from events). `cp.` = capacity (potential as measured by the diagnostician's rubrics). Previous codes S/T/M/W/A map to bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Indicator |
|-----|----------------|-----|-----|------------|
| **bh.sys** | Consistency | Mastery | Mandatory | `self_dev_days_per_week` — average days per week in a rolling window |
| **bh.inv** | Time Investment | Mastery | Mandatory | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | Compensatory | `methodical_events_per_month` — method use events per month |
| **bh.awr** | Awareness | Worldview | Primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | Primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Scale | Mastery | Informational | `scale_score` — work products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | Gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Type distinctions.** A zero on a mandatory characteristic blocks the stage. A low score on a compensatory characteristic does not block the stage if another score offsets it. Primary characteristics carry the most weight on the worldview axis. A gate adds a threshold to the stage calculation.

### 12.2 Indicators and rubrics

#### bh.sys — Consistency

**What it measures:** regular self-development. `git_commit`, `wp_created`, and `coding_time` are work activity and do not count.

**Window rule:** the window grows with the stage. Proactive uses a 24-week window to verify stability over time.

**Set of substantive events, `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

This set classifies events by meaning. Apply the rule below to count practice days separately. Exclude day opening and closing markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) from the count of confirmed learning and practice days. A substantive action on the same day counts if a separate confirmed event records it.

**The only source of `practice_day` for `bh.sys` and `bh.stb`:** a confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date once, regardless of the number of events. This implements D.146 and follows the Event Model (PD.FORM.095): a marker can accompany practice but cannot replace it.

| Index | Corresponding stage | Threshold, days/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **A threshold of 6.7 days per week over 24 weeks requires 161 practice days.** This allows up to seven dates without practice in a 168-day window.

#### bh.inv — Time Investment

**Sources (K4 fix):** only `slot_logged.hours` and `lesson_completed.duration_minutes/60`.

> **K4:** Exclude `coding_time` (WakaTime) because it covers all repositories, including work repositories. Use only learning events. The thresholds account for underreporting from these sources.

**K4 uplift (15 May):** `slot_logged` accepts these values for `payload.source`:
- `active` — manual entry through `/slot N` after actual practice
- `self_report_backfill` — a one-time onboarding entry for average time over a previous period
- `self_report_daily` — an answer to the Day Close prompt if no time is logged for the day
- `self_report_weekly` — an answer to the Week Close prompt as a fallback

All four sources count equally for bh.inv. `coding_time` remains excluded because it tracks all repositories and does not identify learning. Self-reports count because the person explicitly and deliberately reports the time.

**bh.sys and bh.stb do not include self-reported events or ritual markers.** They use only confirmed domain activity that meets the `practice_day` rule above. Self-reporting establishes time, not regularity. Counting it for both would inflate both measures from a single entry.

**Editing history:** update `payload.hours` on the existing event (overwrite in the MVP). Correction events in an immutable event log are in the backlog if an audit trail is needed.

| Index | Corresponding stage | Threshold, hours/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Indicator:** count events over 30 days from `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. Under the pilot decision of 8 December 2026, task answers and completed tables submitted in the learning system count. Count the submission, not the text.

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

**Indicator:** weighted sum of reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Operational signs |
|--------|----------------------|
| **0** | Does not reflect |
| **1** | Reflects occasionally |
| **2** | Starts to see patterns. Uses systems language occasionally |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes roles and methods |
| **4** | Uses systems language clearly. Sees how they act within systems |
| **5** | Helps others develop a systems perspective |

#### bh.agn — Agency

**Indicator:** weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Operational signs |
|--------|----------------------|
| **0** | Initiates no actions |
| **1** | Initiates 1–2 actions per month |
| **2** | Initiates several actions, with at least one independent work product |
| **3** | About 50% of tasks come from personal goals. Has 1–2 active work products |
| **4** | Has several independent work products. Acts under uncertainty |
| **5** | Sets the agenda for their immediate circle |

**Discrepancy with §13.1.2 (21 November 2026).** Events do not identify the initiator (§12.5 item 1 treats all `wp_created` events as self-initiated). The rubric therefore confirms neither initiative nor the person's share in making the decision. The current index measures the volume of work product and strategizing events. Level 5 measures scope (§13.1, general rule 3). Keep the rubric until its replacement under the scale specification (Part 6), after adding the initiator field and calibrating the scale.

#### bh.scl — Scale

**Indicator:** sum `actual_hours` from `wp_completed` over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl must measure actual time spent on work products (`actual_hours` from the wp_completed payload), not the budget declared at creation. If the event lacks `actual_hours`, use a fixed weight as an approximation.

**Informational characteristic:** it does not block the stage in the current MVP. The navigator uses it to assess the scale of activity for learners at stage 3 and above.

#### bh.stb — Stability

**Indicator:** the longest gap without a confirmed `practice_day`, in days, within the stage's measurement window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency (how many days out of seven). bh.stb measures the longest gap. Both matter: a person can practice frequently enough to have high bh.sys and still have low bh.stb because of a single three-week gap.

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

> **This matrix has not determined stage assignments since 15 October 2026.** The production calculator (`stage_evaluator`) determines the stage using §13.3 (`derive_stage_v6`). It calculates the matrix below only to compare v5 and v6 (`evidence.v5_computed_for_comparison`) and to support rollback. Cumulative hours no longer act as a hard gate. Hours remain a recommendation until the system can tell whether time tracking is connected. The model owner accepted the change on 20 October 2026.

| Characteristic | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **bh.sys** (mandatory) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **bh.inv** (mandatory) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **Cumulative hours** (hard gate) | — | ≥ 20 h | ≥ 48 h | ≥ 120 h | ≥ 161 h |
| **bh.met** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.awr** | — | — | ≥ 2 | ≥ 3 | ≥ 4 |
| **bh.agn** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.stb** (gate) | — | ≥ 1 | ≥ 2 | ≥ 3 | ≥ 4 |

> **bh.met ≥ 4 for stage 5.** The previous threshold of ≥ 3 was too low for a Proactive learner who formalizes knowledge daily.

**Normalization: bh.sys / bh.inv** — use multiple windows and take the highest index that meets its threshold:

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

  Gates in order:
  1. Mandatory: s==0 or t==0 → stage 1
  2. Minimums matrix (above): all 5 bh values ≥ their minimums → bh candidate
  3. Cumulative hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment requires a full week of bh observations and a fresh profile for all five mandatory slices (§5.1). It then equals `min(recommended_stage, cp_floor)`. A value of 5 means only `stage5_bh_gate_status = passed`. Stage 5 also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, and `form093_real_change_gate_status = passed` (§5.2), plus assignment by a human mentor. Without that assignment, the calculation yields at most 4. Check separately whether Work Development has actually started.

### 12.3a Target rhythm by stage (Navigator)

The navigator shows the practitioner this guideline as the "target rhythm for stage N":

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Start practicing |
| 2 Practitioner | 4 | Establish regular practice |
| 3 Systematic | 6 | Master methods |
| 4 Disciplined | 10 | Sustain the work |
| 5 Proactive | 10 | Meet the full target |

These numbers are not bh.inv thresholds (see §12.2). They are **rhythm guidelines** for notifications and guides. When the learner moves to a new stage, the bot notification includes the corresponding value.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **only source of truth** for Attestor thresholds. The implementation in `stage_config.py` mirrors it. Version v5.0.1 aligned the stage 4 targets with PD.FORM.001/.003 at 10 hours per week and 120 cumulative hours. The current runtime still uses the previous values of 8 hours per week and 96 cumulative hours. Until a separate code commit and regression check, this remains a known migration gap. Do not treat the new targets as implemented automatically.

| Requirement | Pack source | Code mirror |
|---|---|---|
| Calculation windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX matrix | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Cumulative hours (CUMULATIVE_HOURS_GATE) | §12.3 matrix, "Cumulative hours" row | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb block | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr, "Window: 30 days" | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| Weights W_WEIGHTS / A_WEIGHTS | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** update the requirement here first in a pack commit. Then mirror it in `stage_config.py` in a code commit that references the pack commit. Updating the code before the pack is allowed only when fixing how the formulas are mirrored, not when changing values.

### 12.4 Cross-check bh. ↔ cp. (§4)

| bh characteristic | cp slices for independent cross-checking | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare frequency with the person's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time gives a reason to check rhythm and method mastery, but does not prove either |
| bh.met | cp.iwe + cp.knw | Compare the number of method-related events with how well the person manages IWE and what they know |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for verifying worldview and thinking |
| bh.agn | cp.agt | Compare event volume with the person's estimate of the share of actions they initiated. Neither measures the person's share in making the decision (§13.1.2, clarified on 21 November 2026). A discrepancy requires follow-up |
| bh.scl | cp.agt + cp.traj | Work product scale provides evidence for questions about agency and trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person restores their rhythm |

No row defines a `bh → cp` assignment. Agreement raises confidence. A material discrepancy leads to a follow-up question, an artifact audit, or an `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn lacks initiator data.** `wp_created` has no `initiator` field. The MVP treats every wp_created event as self-initiated.
2. **Do not use WakaTime in bh.inv.** It includes all repositories. For an accurate bh.inv value, use slot_logged (four sources: active and the self_report_* sources) plus lesson_completed.
3. **rcs-collector does not implement bh.stb.** stage_evaluator.py does not query max_gap. Add that query.
4. **bh.scl lacks actual_hours.** It uses a fixed weight instead of actual time. Add the field to the event.
5. **cp slice TTL is not automated.** The diagnostician checks it manually. An automatic trigger is pending.
6. **The runtime does not implement the dedicated stage 5 gate.** Do not treat the current calculators as implementing §5.2 until a separate migration and regression checks confirm fail-closed behavior.

## 13. v6.0 Model — Consistent Characteristic Profile

> **Status:** `draft`, `implementation_status: partial`. Enabled since 15 October 2026: the §13.3 formula, with four characteristics used in the gates (§13.1). Enabled since 8 December 2026: the two-path rule in §5.1. Not enabled: environment capability (Phase 2) and time spent on new activities as a stage condition (§13.3a). This model is versioned alongside §1–12 (v5.0.1). Sections 1–12 apply to accounts without a stage log entry (§13.6). Each rule states its own status.

### 13.1 Characteristic Catalog

The table below lists the characteristics of the competency axis (`mastery`). The catalog includes curiosity as of 21 November 2026. Its membership is not a model invariant: the pilot can add or change characteristics. Each characteristic has aspects that clarify what it measures. An aspect is not an independent counter. The rule is “one indicator, one home.”

| Characteristic | canonical_id | Definition (one line) | Type (personal/environmental) | Production calculation status |
|---|---|---|---|---|
| Composure | `composure` | Keeps attention and work on the chosen focus and returns to it after a distraction, within a slot or over a day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | Personal | In the profile; gates the stage |
| Agency | `agency` | Sets the direction of activity, makes decisions, and initiates changes with their consequences in mind | Personal | In the profile; gates the stage |
| Worldview maturity | `maturity` | How well a person has thought through their views of themselves, the world, and development, as shown in their reasons for decisions | Personal | In the profile; gates the stage |
| Systemic thinking | `systemicity` | Examines and changes objects of activity through system descriptions | Personal | In the profile; gates the stage |
| Tooling readiness | `tooling_readiness` | Availability, suitability, and operability of the tools needed for an activity | Environmental | In the catalog; phase 2; no source yet |
| Clarity | `clarity` | Integrates worldview and systems thinking into a working artifact rather than merely repeating terms | Personal; `gate` in `PD.FORM.093` | In the profile; does not gate the stage (clarity bridge, decision of 15 October 2026) |
| Productivity | `productivity` | Value produced per unit of time | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Resourcefulness | `resourcefulness` | Ability to mobilize available resources for an activity | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Curiosity | `curiosity` | A lasting desire to understand what is unclear, seek out new things, and ask questions without external prompting, treating the unknown as material to explore rather than a threat (option A of the Scale Specification, §11.1, selected on 20 November 2026; the pilot chose the name on 21 November 2026; §13.1.7) | Personal | In the catalog; excluded from both the stage calculation and the graduate profile in `PD.FORM.093`; no source |
| Stress resilience | `stress_resilience` | Returns to a working state after an emotional disruption; see `PD.FORM.093`, card 8, §3.2, for the measure and its boundaries (clarified on 21 November 2026; previously, “handles pressure without disrupting practice”) | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |

**Status key.** “In the profile” applies to exactly five personal characteristics. A characteristic “gates the stage” if it counts toward the stage minimum.

**Terminology clarification (identified by an independent check on 14 September 2026 and updated on 31 October 2026).** “In the profile,” “gates the stage,” and “supporting” describe how characteristics participate in this model's stage calculation (§13.3). They form a separate axis. In the “Production calculation status” column, “gates the stage” means “counts toward the stage minimum.” It does not reuse `gate` from `PD.FORM.093`, where the term refers to a composite condition for moving to stage 5 (§5.4 of that document). The clarification of 21 November 2026 establishes that this condition applies to stage 5, not to a qualification degree. Calibration determines the thresholds. `PD.FORM.093` labels clarity as `gate`. In this model, clarity is in the profile but does not yet gate the stage (clarity bridge, decision of 15 October 2026). The column does not mix the two sets of statuses.

**Two meanings of “Tooling Readiness.”** The platform state axis `belonging` (tiers T0–T4) uses the same name. It is a different entity: it describes what the system knows about the user, not a characteristic. The pilot rejected renaming the characteristic on 13 September 2026. The term was already in use with the live Composure practicum cohort at its kickoff meeting that day. Context, not the name, distinguishes the two entities.

**Measurement structure (the “quartet” in FORM.088 §2).** Every characteristic in both the v5 catalog and this v6 section uses four elements: characteristic / indicator / value (current and baseline) / potential (best demonstrated value and the conditions under which it was demonstrated). The characteristic, indicator, and value stay unchanged (see §13.2). `PD.FORM.088` §2 defines potential. Track it for the bearer of the characteristic. Do not credit a person's potential with a pair's result unless the person's share of the decision can be identified. See §13.7 item 2 for how to record potential for each characteristic.

**General measurement rules (recorded on 21 November 2026).** These rules apply to every characteristic in the catalog. Individual characteristics only link to these rules and describe what is specific to them.
1. **Bearer.** The person is the bearer of the learner stage: “the person is like this even without tools.” Use three tests to identify the bearer of a trait (criterion adopted on 20 November 2026). Remove the AI environment for the scale's measurement window. If the trait persists, it belongs to the person. Keep the environment and replace the person. If the trait persists, it belongs to the AI environment; the catalog captures it under the tooling readiness of the person–AI environment pair (§13.1.5). If the trait disappears in both cases, it belongs to the pair. The development program builds the Iron Human (the person–AI environment pair, `PD.FORM.001`), while the stage tracks the person's growth in the learner role. The Iron Human ladder is a separate draft (IWE mastery phases, §6.3). By default, an IWE event is a trace of the pair. Credit the person with their share of the decision. If that share cannot be isolated, record the evidence for the pair and mark the person as “no data,” not zero. The Scale Specification (parts 6 and 10) clarifies, following the independent check on 20 November 2026, that accepting an agent's suggestion unchanged also gives “no data” about the person's share. Do not count the same evidence twice. Do not assign the same trait to two characteristics. Different traits from one episode, such as who chose the direction and on what grounds, may belong to different characteristics.
2. **“No data” is not a low value.** Zero events in 30 days means “no data.” With “no data,” the person keeps their previous stage.
3. **Scope is not level (scale model).** The audience for an action or for passing on a method (oneself, one's immediate circle, the community, or society) is a measure of scope. Old rubric items that only describe audience size (“sets the agenda for their immediate circle,” “I decide what others do”) do not determine the characteristic level. Passing on a method can itself be evidence of command of that method.
4. **Pack and Scale Specification.** The pack maintains definitions, aspects, boundaries, the bearer, and the actual status of each source. The Scale Specification defines levels 0–5, thresholds, and labeling procedures. Calibration and calculation are maintained separately. The old rubrics (`cp.*`, `bh.*`, and the cards in `PD.FORM.093`) stay in place until the Scale Specification replaces them. Each rubric notes where it differs from the definitions. Clarifications from the Scale Specification or its independent check cite the specification.

**Profile membership and supporting characteristics.** The catalog's characteristics contribute to the stage calculation (§13.3) in different ways. Curiosity does not contribute at all (§13.1.7). **In the profile:** composure, agency, worldview maturity, systemic thinking, and clarity. All five are personal characteristics. Four of these **gate** the stage by contributing to `min_personal` and `v2`. Clarity is in the profile but does not gate the stage while the clarity bridge gives everyone the minimum. Tooling readiness is environmental and is in the catalog. It joins the profile in phase 2 once a source is available (§13.2). **Supporting:** productivity, resourcefulness, and stress resilience use the same single read point as the profile characteristics (the display contract, §13.7 item 4). The system tracks them alongside the others, but they **do not enter the `stage_v6` calculation** or block it through `dormant-no-source`. Two of the three, resourcefulness and stress resilience, currently have no source (§13.2). If the model required all nine, the formula would never produce a result. That would be a valid reason not to introduce it at all.

**Profile membership by phase.** The active initial profile contains five personal characteristics with sources: composure, agency, clarity, worldview maturity, and systemic thinking. The decision of 15 October 2026 called them “required” characteristics. Tooling readiness joins the profile once a source is available (§13.2). Test every membership change in a separate shadow run alongside the active calculation. Adding a characteristic can lower the stage: [3,4,4,4,4] → 4; adding a tooling readiness score of 1 gives [1,3,4,4,4,4] → 3.

#### 13.1.1 Aspects of composure

> **Clarification of 17 November 2026 (hypothesis pending calibration: PD.FORM.145).** The categories “during work / over time / in the result” mix two dimensions: scope (one instance of work or a series of instances) and timing. The target model describes composure by window (slot → day → week → month → quarter → year), with a level from 0 to 5 in each. The “before, during, after” phases apply to the slot. Consistently setting aside a slot for new development, regardless of its length, and resuming after interruptions remain aspects of composure in windows of a week or longer. The number of hours is a separate condition in §13.3a. Composure does not assess how a person manages their state. That belongs to productive state (PD.FORM.038). The aspects below remain the active description until the calculation changes.

- **During a specific instance of work:** attentiveness, concentration, control over switching, and management of state and routine.
- **Over time:** consistency, the broad aspect that captures whether a person can reproduce a practice. Regularity, rhythmicity, and resumption after interruptions refine consistency. They are not separate counters.
- **In the result** (added on 13 September 2026): the person finishes what they start with an artifact rather than abandoning it halfway. This aspect reuses the same behavioral signals as the other aspects “over time,” including time accounting, time investment, and sustained practice. It does not introduce a new counter. **The boundary is structural, not technical** (see §13.1.6). This aspect stands on its own in the stage model, regardless of the status of a neighboring characteristic on another ladder. See §13.2 for the operational caveat about overlapping signals from a broken formula on the other ladder. This section defines what belongs to the characteristic; §13.2 explains what the source can actually measure.

Boundaries: composure ≠ agency. Agency sets the direction; composure keeps the work moving in that direction. Composure ≠ tooling readiness. Composure concerns mastery of tool use; tooling readiness concerns whether the tools are available.

#### 13.1.2 Aspects of agency

Independent goal setting, initiative, autonomy in decisions, responsibility for decisions, course correction, and the scale of changes a person initiates. Agency does not mean “doing everything yourself.” Knowingly adopting someone else's goal or delegating to AI also counts. The criterion is who made the decision and on what grounds.

**Share of the decision (recorded on 21 November 2026).** The decisions of 20 November 2026 establish the bearer of agency and the rule for the person's share of a decision (§13.1, general rule 1). The agency section of the Scale Specification (part 6, following the independent check on 20 November 2026) counts the following as the person's share: framing the task or setting the direction; correcting or adding to an agent's suggestion; or knowingly adopting someone else's goal or delegating to AI and stating why. Assign a low value only when the choice is open: the agent asks rather than suggesting a direction. The pilot decided how often to offer open choices on 20 November 2026. Current sources do not independently substantiate initiative or responsibility for decisions. Do not assign event proxies to these aspects. Part 6 of the Scale Specification defines levels, thresholds, and labeling. Calibration is separate.

**Four distinct objects (corrected on 21 November 2026; the consolidation of 13 September 2026 incorrectly treated the first three as one).** (1) Agency as a characteristic: this catalog entry and `CHR.K.001`. (2) `cp.agt`: the active diagnostic slice, a self-assessment of the proportion of self-initiated actions. It does not measure the person's share of a decision. (3) The profiler's `agency_idx`: a composite index of activity and regularity (regularity of slots, activity, learning, response to notifications, and length of participation). It does not measure agency, but the `PD.FORM.093` graduate profile uses it under that name in its threshold. (4) `bh.agn`: the volume of work product and strategizing events over 30 days. The owner of the calculation work is responsible for distinguishing “no data” from a low value and deciding whether to rename `agency_idx` or remove it from the graduate threshold. The owner of the related work received the requirement to distinguish who made a suggestion from who made the decision. `MIM.M.004`, the delegation scale by qualification degree, measures something different: distribution of responsibility on an external qualification ladder, not personal agency. It was renamed “Delegation” and is not in this catalog.

**Comparison with `PD.FORM.113` (21 November 2026; previously an open item).** `PD.FORM.113` describes a broad concept combining desire, opportunity, and responsibility. Its scope extends to humanity and includes the “Elite” cluster. It does not contribute to the calculation. The desire to initiate and the willingness to take responsibility are aspects of agency. Opportunity (resources, mastery, and context) is not agency. Tools belong to tooling readiness. The other elements overlap with other characteristics, and the owners of those definitions check the boundaries. Community, society, and humanity describe scope, not levels of agency. Both documents distinguish agency from activity, but `PD.FORM.113` §2 uses scale to draw the distinction. This model treats scale as scope and distinguishes agency by the person's share of the decision. The active agency measure used as a gate is the narrow one: `cp.agt`, used by `PD.FORM.108` with a threshold of ≥4 for entry into Work Development (RR).

#### 13.1.3 Aspects of worldview maturity

Thoughtful, well-founded, and coherent beliefs; willingness to revise them when new evidence appears; links between beliefs and activity; and reflection on one's development. The number of reflection events does not determine maturity. The sources are diagnostics for cross-checking and conversation traces for evidence, as described below.

**What the scale measures (clarified on 21 November 2026; Scale Specification, part 7, after the independent check of 20 November 2026; decision of 20 November 2026).** The scale measures the quality of the reasons for decisions, not the content of the person's worldview. The active `cp.wld` slice measures the phase of the worldview arc (`PD.FORM.080` §3). The phases of the arc already map to stages. Using the phase as a measure of maturity would derive the stage from itself. Conversation traces provide evidence of maturity: decisions the person makes and the reasons they give. Follow the labeling procedure in the Scale Specification (part 7, §7.7): programmatic export, independent blind labeling, review of a sample by a mentor, and a monthly assessment without an agent. For reasons supplied by the agent, follow §13.1, general rule 1.

Boundaries: agency asks who decided and whether they changed direction. Maturity asks how good the stated reasons are and how well the person revises them. Systemic thinking asks what description of the object informs the decision. Do not count one episode twice as an event.

#### 13.1.4 Aspects of systemic thinking

Command of systems distinctions, model building, work with relationships and levels, and attention to dynamics and consequences. The central aspect is applying a system description to a decision: the person justifies the choice, identifies effects and constraints, and checks the consequences. Merely producing an analysis is not enough.

#### 13.1.5 Aspects of tooling readiness

Functional coverage, availability of information, integration of tools, accessibility and reliability, and configurability. This characteristic describes the relationship between the role performer and the environment. It describes working conditions, not an internal ability.

Boundary with agency and systemic thinking: tool availability, suitability, and operability → tooling readiness; ability to create tools and manage the environment → agency or systemic thinking; mastery of using the environment in actual work → composure.

Boundary with resourcefulness (§13.1.6): tooling readiness means having the right tools (a passive state); resourcefulness means being able to mobilize them (an active quality).

**Tooling readiness scale.**

| Score | Indicator |
|---|---|
| 1 | The person has no work environment of their own, only a bot or a browser. |
| 2 | The person has a partial environment: an Assistant in the browser or a connected Digital Twin, but no repository of their own. |
| 3 | The person's own environment covers core work functions: planning and tracking, knowledge and memory, and an AI Assistant. Opening and closing the day, or equivalent routines, work. Example: the person has installed the IWE template and has a browser-based version of the AI environment. |
| 4 | Meets score 3. The tools are integrated: data moves between them without manual transfer. The environment receives updates and has no critical failures over a month. At least 50% of the methods in the Lifestyle and Work Method Catalog (`LMS.M`) that have supporting tools in the environment are set up and working. Example: the IWE template is up to date, and the installation check finds no critical gaps. |
| 5 | Meets score 4. At least 80% of those methods are set up and working. The environment supports configuration of rules, agent roles, and memory. It applies and retains the settings. |

Scores 3–5 describe what the environment can do: coverage, integration, reliability, and configurability. The IWE template is an example, not a requirement. Assess another environment with the same functions in the same way (wording adopted on 21 November 2026). The bearer of tooling readiness is the person–AI environment pair: the Iron Human (§13.1, general rule 1). Count whether a method is set up and works in the environment, not how often the person uses it. Frequency belongs to composure, as does mastery of using the environment. Account tiers T0–T4 are not a source. They use the same name for a different entity (§13.1).

#### 13.1.6 Clarity, productivity, resourcefulness, and stress resilience

The catalog imports these as separate characteristics from `PD.FORM.093` (§3.2, “Eight Characteristic Cards”: card 1 for clarity and cards 6–8 for productivity, resourcefulness, and stress resilience). It does not merge them with existing characteristics. In particular, clarity is separate from maturity and systemic thinking. It measures whether the person brings the two together in a concrete result now, not the reasons or tools in isolation.

Clarity is a `gate` characteristic for the 4→5 transition in `PD.FORM.093` (summary table in §3.1, composition rule in §5.4; baseline ≥4). Productivity, resourcefulness, and stress resilience are `supporting` (baseline target ≥3). A lower score does not block the transition, but it requires an individual plan.

**“Production capacity” is outside this catalog for structural, not technical, reasons.** `PD.FORM.093` defines production capacity as a separate `gate` characteristic. It asks whether work reaches an artifact at all and uses a 0–5 score based on the number of instances of work brought to completion. Its underlying distinction is whether there is a result. Productivity measures a different axis: how much value the person produces per hour. The two measures use different intervals and cannot be compared directly. Production capacity gates the qualification degree (the external ladder, §13.4), not the RCS stage in this document. **The clarification of 13 September 2026 established that production capacity stays outside the stage catalog because it belongs to a different ladder, not because its formula is broken.** The fact that `production_capacity_idx` is always 0 in production because of a collector bug is a diagnosis of the code, not a reason for the classification. Fixing the bug does not automatically move production capacity into this catalog. It remains a characteristic of the qualification degree.

Separately, the “in the result” aspect of composure (§13.1.1) **stands on its own in the stage model**. Finishing what one starts with an artifact is a valid aspect of composure. Some of its signals (`bh.inv`, `bh.met`) overlap with the signals used by the broken production capacity formula. This does not make either an aspect of the other. Different ladders may use overlapping but nonidentical data to measure characteristics that have independent reasons for being there.

#### 13.1.7 Curiosity (added on 21 November 2026)

The corresponding marker in the pack is “Curiosity as a Baseline” (`PD.FORM.099`). The bearer is the person. For the person–AI environment pair, curiosity is “not applicable” until a separate measure exists. Curiosity is in the catalog but does not enter the stage calculation. The `PD.FORM.093` graduate profile does not include it either. The profile retains eight characteristics; the proposal to expand it from eight to nine was rejected (Scale Specification, §11.6 item 1). Boundaries: maturity and systemic thinking concern the quality of understanding and reasoning; curiosity concerns the desire to understand. Abandoning a commitment for a new interest or using curiosity to avoid work belongs to composure. Deciding to create a work product belongs to agency. Interest in the moment is a state; the characteristic measures the person's usual level over 4–8 weeks. Do not count questions prompted entirely by a schedule or exercise. Part 11 of the Scale Specification defines the labeling unit, levels, and candidate sources. Calibration determines the thresholds and the source.

### 13.2 Sources and measurement integrity

Each characteristic has an explicit source: an automatic event, a diagnostic task, a self-report questionnaire, or no source. A normative target without a source **does not activate** or feed recommendations (rule D4, unchanged). `PD.FORM.095` defines the semantics of `bh.*` events, including the distinction between behavioral and diagnostic signals. This document only maps the events already defined there to their new aspects. It does not redefine them.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (events; semantics in `PD.FORM.095`); time for new development (`bh.inv`) is a separate condition in §13.3a and does not enter the composure calculation | Active |
| Agency | `bh.agn` (event volume; no indication of who initiated the action) + `cp.agt` (self-assessment) | Active as a technical source. It does not measure the person's share of the decision (§13.1.2). The target source is conversation traces: the person's own task formulations, decisions about direction, and corrections to agent suggestions. The Scale Specification defines labeling (clarified on 21 November 2026). |
| Worldview maturity | `cp.wld` (diagnostics) | Active with a caveat: the slice measures the phase of the worldview arc (`PD.FORM.080` §3), not the quality of the reasons for decisions (§13.1.3). v6 does not use `bh.awr`. v5 uses it for accounts without an entry in the stage log (§13.6), but it is not a source of maturity (§13.1.3). The target source is conversation traces: the person's decisions and stated reasons. |
| Systemic thinking | `cp.int` (diagnostic self-assessment) | Active with a caveat: the rubric requires analysis of real situations, but the diagnostic question asks for a self-assessment. `cp.knw` is an informational slice and does not enter the calculation (clarified on 21 November 2026). |
| Tooling readiness | Self-report questionnaire on installation version and components, failures over the past month, and tool integration. The target source automatically collects the template version and installation check results. | Planned for phase 2 of profile membership. No calculation yet (checked on 15 October 2026). |
| Clarity | `clarity_idx` (automatic calculation, `PD.FORM.093`) | Active |
| Productivity | Activity log over 4–8 weeks, partly self-reported | Active with a caveat: the profiler counts the proportion of day openings, not the value produced (code checked on 20 November 2026). The `PD.FORM.093` “golden hour” rubric measures management of productive state. For the two bearers and their measures, see `PD.FORM.093`, card 6, §3.2 (clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production (decision of 17 July 2026). No active source measures resource mobilization. The profiler's technical indicator, described below, does not substantiate this measure. `PD.FORM.062` does not contain a resourcefulness scale; it has one line about mobilization (clarified on 21 November 2026). The measure is mobilization (`PD.CHR.008` §2, scale 1–5). Access to tools belongs to tooling readiness. The profiler still calculates resourcefulness from the proportion of days with WakaTime activity (code checked and decision recorded on 20 November 2026). This is not mobilization. The owners of the calculation and calibration work received the finding (clarified on 21 November 2026). |
| Curiosity | — | No source. The Scale Specification, part 11, describes candidate sources (new topics and research topics that lead to work products) and thresholds. Calibration remains separate. |
| Stress resilience | Planned: recovery time (measure and accompanying indicators in `PD.FORM.093`, card 8) | **`dormant-no-source`**. The code does not calculate this value: `stress_resilience_idx` is always `None`. Do not substitute a value. |

**Production finding of 13 September 2026.** Resourcefulness and stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), both have status `dormant-no-source` in `learning.characteristic_norm`. The display (§13.5) must show “no data” for both instead of substituting scores.

**The “in the result” aspect of composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`. The collector does not populate `collected["work_products"]`. The `broken-zero` label applies to that specific qualification-degree formula, not to the composure aspect itself. The aspect has its own narrower calculation based on `bh.inv` and `bh.met`, both of which calculate normally.

### 13.3 Stage: a consistent profile

> **The Architecture Gate is required before the first code that implements this rule.** The change affects the system-level stage assignment algorithm in the stage evaluator and the v5 minimums matrix in §12.3. The pack formalization below does not require the gate. **The change passed the Architecture Gate on 14 October 2026 and entered production on 15 October 2026.** `stage_evaluator` calls `activity_hub/core/stage_v6.py::derive_stage_v6`. The decisions of 15 October 2026 set the initial required characteristics. The model owner accepted the implementation on 20 October 2026: it complies with §5.1 and follows the stricter wording above for the `cp` portion of §5.2. Parts (ii) and (iii) of §5.2, the metric gate and confirmation of change scope, are not implemented in code. This blocks admission to the 4→5 transition until the first candidate.

**Formula.** The profile is a vector of integer scores from 1 to 5 for the characteristics in the profile (§13.1). The formula below derives the stage using only the characteristics that gate it. Four currently do so: composure, agency, worldview maturity, and systemic thinking. Clarity is in the profile but does not gate the stage. The supporting characteristics (productivity, resourcefulness, and stress resilience) do not enter the formula. They appear separately in the display (§13.7 item 4). Sort the gating scores in ascending order: v1 ≤ v2 ≤ … ≤ vn. Currently n = 4 and changes with profile membership. `min_personal` is the minimum among the personal characteristics that gate the stage. Tooling readiness does not currently contribute to v1 through vn or to `min_personal`. It is in the catalog, planned for phase 2, and has no source. This change does not alter how it will participate once a source is available. See §5.1 for stage assignment, including the two paths and stage 5. The decision was made on 31 October 2026; the code was not merged at that point.

```
stage_v6 = min( v2 , min_personal + 1 )
```

The formula does not fix a particular n. Its definition stays the same for any set of gating characteristics, but its **value** depends on membership. Adding or removing a gating characteristic can change `v2`, the second-lowest score, and `min_personal`. The formula is total for every profile with at least two gating characteristics and monotone: raising any score cannot lower the result. It does not cover `n < 2`. If the set of gating characteristics ever falls below two, that requires a separate decision.

Examples (four gating characteristics; clarity is in the profile but does not affect the result; examples with tooling readiness return in phase 2):
- composure=3, agency=3, maturity=5, systemic thinking=5 → sorted [3,3,5,5] → `v2=3`, `min_personal+1=4` → **stage_v6=3**
- composure=1, agency=5, maturity=5, systemic thinking=5 → [1,5,5,5] → `v2=5`, `min_personal+1=2` → **stage_v6=2**
- composure=4, agency=4, maturity=4, systemic thinking=4 → [4,4,4,4] → `v2=4`, `min_personal+1=5` → **stage_v6=4**
- composure=2, agency=4, maturity=4, systemic thinking=4 → [2,4,4,4] → `v2=4`, `min_personal+1=3` → **stage_v6=3**

**Proposed composure requirement by window (17 November 2026, PD.FORM.145 §5; inactive pending calibration).** Stage 2 requires level ≥3 in the slot window; stage 3, in the day window; stage 4, in both the week and month windows; and stage 5, in the quarter window for two consecutive quarters. Stage 1 has no requirement. This is stricter than the formula above, which allows composure one level below the stage. Calibration determines how the requirements fit together. The formula above remains active.

**Consistency is a flag, not a blocker.** A spread of `vn−v1 ≥ 3` flags the profile as inconsistent. This is a diagnostic finding, not a separate stage. It lowers confidence and makes the lowest-scoring characteristic a growth priority, replacing the earlier bottleneck label. Inconsistency does not revoke the stage.

**Agency gate for 4→5.** Stage 5 (Proactive) also requires agency ≥4. At stages 1–4, agency participates like the other gating characteristics and has no separate threshold. With the current profile, the formula already implies this condition: `min_personal ≥ 4` at stage 5. Keep the gate as a safeguard against future changes in profile membership.

**§13.3a Time for new development and additional stage conditions.** The final stage is the minimum of the independent calculations for the characteristic profile (formula above), time for new development, and command of methods. Each calculation returns a stage from 1 to 5 or `null`. If any enabled condition is unknown, the final result is `null`.

Time for new development is the average number of hours per week spent on self-development. It includes tracked slots, self-reports at Day Close and Week Close, and completed lessons. It excludes programming done for work.

| Stage | Target |
|---|---|
| 2 | ≥4 hours per week over 4 weeks |
| 3 | ≥6 hours per week over 8 weeks |
| 4 | ≥10 hours per week over 12 weeks |
| 5 | ≥10 hours per week over 24 weeks |

There are no thresholds for cumulative hours. This condition informs recommendations and prompts a question to the person. It does not enter the final minimum until an indicator confirms that time accounting is connected and shows the start date and coverage for the window. Without that indicator, the calculation cannot distinguish “time accounting is not in use” from “zero hours.”

Command of catalog methods does not enter the minimum until the minimum set of methods receives approval.

**Data gaps are a hard rule, not a reduction in confidence.** If a gating characteristic has no signal (`needs_refresh`; see §13.1 for membership), set `stage_v6 = null` until the missing data is filled in. Do not calculate a stage with lower confidence. Missing clarity does not null out the stage, because clarity does not gate it. The v5 stage remains active (see `rcs_version`, §13.6). Do not substitute invented values or hide the gap by reducing precision. The clarification of 13 September 2026 distinguishes this rule from “lower confidence” in §13.6. Confidence applies to a stage that the system has **already assigned**, not to assignment with missing data for a gating characteristic.

**Partial profile when `stage_v6 = null` (clarified on 13 September 2026).** A `null` stage does not mean the display has an empty profile. Show the value or an explicit `null` separately for every characteristic in the profile, so readers can see which characteristic has a gap. Show all three supporting characteristics regardless of the `stage_v6` status. Withhold only the stage result.

**Stress resilience stays outside the profile for a reason.** It already has status `dormant-no-source` (§13.2), which is why it is a supporting characteristic (§13.1). If it gated the stage, `stage_v6` would always be `null` for everyone. That would make the formula unusable. The same reasoning applies to resourcefulness.

**R1 (implemented on 15 October 2026).** On implementation, the new formula replaces `check_rcs_stage()` immediately. It does not introduce a separate **user-facing** `stage_vnext` field that remains visible to people and persists as a second calculation alongside production for weeks. It also does not require a formal comparison of real profiles as a **separate Decision Gate before switching**. After the Architecture Gate, the v6 implementation switches the algorithm atomically. The formula entered production on 15 October 2026. v5 remains available for accounts with no entry in the stage log (§13.6). Live acceptance during the cascade phase catches discrepancies. A separate Decision Gate before the switch is not required. The decision concerns the order of implementation and the scope of the user-facing surface; it does not remove ordinary engineering checks. **Clarification from the independent check of 14 September 2026:** running the new calculation in shadow or test mode on historical data **before** switching remains standard engineering practice. The decision rejects only `stage_vnext` as a separate, long-lived parallel path with its own Decision Gate.

**R2 (implemented on 14 October 2026 with the update to `PD.FORM.093` §5.2, card 4): narrow the regularity formula (`regularity_idx`) relative to the 4→5 gate calculation (§5.4).** **The independent check of 14 September 2026 corrected the rationale.** The earlier wording attributed the overlap to `cp.skl`, which does not appear in the regularity formula. It appears in composure, production capacity, and productivity (§5.2, cards 3, 5, and 6). Regularity (§5.2, card 4) and composure (§5.2, card 3, `composure_idx`) use the same automatic composite input: hours per week spent on Self-Development Methods (WakaTime/LMS) and regularity of slot planning (`day_open_completed`/`day_close_completed`). They differ mainly in the observation window. Composure uses a shorter window; regularity specifies 12 weeks. Regularity also includes a four-week streak of autonomous work product creation (`wp_created.initiator=self` without external triggers). The decision narrows regularity to the elements composure does not use: the 12-week window and the autonomous streak. It does not recalculate the 4→5 thresholds or merge the characteristics. **This redefines the concept, not just the formula.** Regularity in `PD.FORM.093` previously meant “composure with a longer window.” After the change, it means “continuity and autonomy over a longer period,” without duplicating composure's input signals. The `≥4` threshold and the structure of the §5.4 gate calculation stay unchanged. `PD.FORM.093` §5.2 holds the formula; this item records the shared decision and its corrected rationale.

### 13.3b Activity path (31 October 2026)

**Decided on 31 October 2026 and enabled on 8 December 2026.** Set `STAGE_TWO_PATHS=0` to restore the previous calculation. The activity path calculates the stage using `stage = min(v2, min_personal + 1)` (§13.3) and characteristics measured from behavior and working artifacts, without diagnostic slices. It covers **composure, agency, and clarity**. **Clarity is optional for now.** The clarity bridge gives everyone the minimum (see §13.3 and `OPTIONAL` in the calculation). The activity path therefore calculates the stage from composure and agency. The main production calculation currently has four gating characteristics (§13.1). The activity path displays clarity separately and excludes it from the minimum until the bridge is revised. Including clarity in the activity-path minimum changes results and requires a shadow run. Worldview maturity and systemic thinking show up in reasons for decisions and system descriptions, respectively (§13.1). They stay on the diagnostic path. The activity path does not assign stage 5 (§5.1, §5.2). The data-gap rule (§13.3) still applies: if a required characteristic on the path has no signal, the path returns `null` rather than calculating from incomplete data. Diagnostics then determine the stage. The pilot decides any membership change, and a shadow run tests it alongside the active calculation (§13.6).

Switch the production calculation after a shadow run on all consenting participants. Produce a table of “stage before → stage after.” The first production run does not send growth notifications. The Architecture Gate record `DRR-archgate-stage-monotonic-no-gate` documents the rationale and risks.

### 13.4 Three distinct ladders

The model calculates only the **stage** (§13.3, five values, in production since 15 October 2026, status `draft`, `implementation_status: partial`). The stage is distinct from:
- **Qualification degree** (eight degrees, from Learner to Revolutionary). The Methods Council decides based on the defense and the person's results. The learning system sends the confirmed degree to the platform. The [qualification system](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree) describes the process and the mapping to initial platform statuses. PD.FORM.105 describes degree characteristics.
- **Scope of change** (a separate 1–6 scale, used as a gate for the 4→5 transition in `PD.FORM.093`).

Sources often confuse these ladders. Production capacity (§13.1.6) is an example: it gates the qualification degree, not the stage.

### 13.5 The attention–worldview–mastery–systems cascade

This projection explains the progression. It does not formally map each column to a characteristic, as the decision of 13 September 2026 clarified. In particular, the Mastery column does not need a characteristic of its own. Read the cascade by practicum: S0 “Rhythmicity” starts building attention; S1 “Composure” strengthens attention and introduces worldview; S2 “Agency” strengthens worldview and introduces mastery; S3 “Systemic Thinking” strengthens mastery and introduces systems. Growth accumulates rather than switching from one focus to the next. Nothing turns off along the way. Stage confirmation considers all characteristics together, not one at a time.

The difference between a practicum's name and its actual focus predates this model. S1 and S2 target `cp.wld` and `cp.skl`, respectively. The live presentation of the Composure practicum on 13 September 2026 showed this to be deliberate cumulative design, not an error.

### 13.6 Versioning and backward compatibility

- **Do not confuse the stage version with the survey version.** In the self-assessment log, a field also called `rcs_version` stores the survey wording version, not the stage calculation model (`v5.0`, `v6.2` from 20 December 2026, and `v6.3` from 26 December 2026; §6.1).
- `rcs_version`: `v5.0` (§1–12) and `v6` (this section; production stage calculation since 15 October 2026) coexist. In the Digital Twin (`3_derived.3_4_qualification`), `rcs_version` explicitly identifies the stage version: `v6` comes from the `learning.stage_transitions` log; `v5` is the old profiler ladder for accounts without a log entry. The bridge dates to 20 October 2026. Do not rewrite existing `cp_assessments` records. A v6 assessment is a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renaming and consolidation** use only the `canonical_id` + `alias_name` layer. Examples include the delegation scale rename in §13.1.2 and the agency consolidation of 13 September 2026, which was reversed on 21 November 2026. **Mechanism:** the decision of 13 September 2026 selected a satellite table and rejected `registry-view` to avoid ambiguity in implementation. **Do not add nullable fields to the existing `learning.characteristic_norm` table.** That approach would still change the live schema and require a backfill. **Use a separate physical satellite table** with `(catalog_version, canonical_id, alias_name, legacy_key)`. The minimum schema requirements before implementation are as follows: the primary key `(catalog_version, canonical_id, alias_name)` identifies the row, and a separate **`UNIQUE (catalog_version, alias_name)`** constraint ensures that one alias resolves to exactly one canonical ID per catalog version. The composite primary key alone does not prevent the same alias from appearing with different canonical IDs. In the other direction, one `canonical_id` can have multiple `alias_name` values (for example, `cp.agt`, `agency_idx`, and `CHR.K.001` for agency). Both key constraints permit this. Records for a `catalog_version` are immutable after publication. A new consolidation requires a new version, not a retroactive edit. Existing readers (`dt_calc.py`, `cp_assessment.py`) continue to read the old keys unchanged until a separate cutover decision. The satellite table adds a mapping. It does not migrate primary data. This is a backward-compatible **rollout**, not a guarantee of no schema changes. Any necessary switch of primary keys, uniqueness or foreign key constraints, or API contracts to canonical IDs remains a separate, potentially breaking implementation decision.
- Deterministic derivation pass: `cp_scores` + `bh` metrics → a v6 profile with a confidence field for each assigned characteristic. Confidence describes how much to trust an assigned value, based on factors such as source recency. A missing signal for a gating characteristic triggers the separate, stricter rule in §13.3: `stage_v6 = null`, not low confidence.
- **Stages 1–4:** two independent paths (§5.1, since 8 December 2026). Diagnostics do not hold back assignment. The system does not assign a stage to people with a qualification degree of Worker or higher. Without data, it assigns stage 1. **Stage 5:** the §13.3 formula can return 5 when all four characteristics score high, but a stage entry also requires a `cp` stage of at least 5 and a recent `cp.agt` score of 5. Currently, this means a score of 5 on all five slices, as decided on 20 October 2026. The §5.1 wording of 31 October 2026 and the acceptance of 20 October 2026 require diagnostics and the composite gate in §5.2. Only a human mentor assigns stage 5. The calculation and diagnostics show readiness. Neither `main` nor the implementation branch contains parts (ii) and (iii) of the §5.2 gate. Profile inconsistency remains a flag (§13.3, “Consistency is a flag, not a blocker”).

### 13.7 Open implementation items

1. Resourcefulness. Resuming the calculation requires a confirmed source of observations of resource mobilization under the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). Source verification and calibration remain a separate decision.
1a. Stress resilience. Resuming the calculation requires observations of recovery time after an emotional disruption under the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). A GAD-7 anxiety questionnaire score can accompany the episode description. PD.FORM.093 §5.2, card 8, clarifies the measure and the open question about its source.
1b. **The derivation pass is not fully specified.** §13.3 and §13.6 define the formula and confidence rule but not a common procedure for converting each sourced profile characteristic's raw signals into an integer score from 1 to 5. The missing details include weights, recency windows, and characteristic-specific `needs_refresh` thresholds. The initial tooling readiness description (§13.1.5) was particularly abstract: it had qualitative aspects but no numeric scale. This gap did not block publishing the section as `draft`/`not_implemented`. The cascade map requires a complete derivation procedure as part of implementation. **Update of 15 October 2026:** §13.1.5 now defines a tooling readiness scale. Composure, agency, and clarity each require a rule for converting scores to the v6 scale before they enter the calculation. Graduate-profile values (`PD.FORM.093`, a different ladder) are candidates only.
2. Potential (§13.1, FORM.088 quartet). `PD.FORM.088` §2 defines it as the best demonstrated value and its conditions, tracked for the bearer. Only the recording method for each catalog characteristic remains open: fields, time window, and conditions of demonstration. The Scale Specification and calculation work cover this item (clarified on 21 November 2026).
3. The cascade map covers routing all artifacts that need updates (the bot, `activity-hub`, the template rubric, guides, and practicums) and the migration strategy for existing v5 profiles. This section does not specify either.
4. The cascade map specifies a single characteristic display with a read contract for practicums and guides, replacing direct reads of `cp`, `bh`, and `PD.FORM.093`. Implementation is separate.
5. Collect telemetry for aspects marked ⚠ in the v5→v6 mapping from the v6 release onward, not retroactively. Use aggregate proxies until separate events exist.
6. ~~Update the regularity formula in `PD.FORM.093` §5.2, card 4 (R2 in §13.3), in that document rather than here.~~ **Completed on 14 October 2026.** See the R2 status above.
7. Document upkeep is **complete** (clarified on 14 September 2026): `updated` reflects the update, the Roadmap (§9) has a v6.0 row in place of v6.0-draft, `related` and `source` include FORM.095, FORM.113, and FORM.143, and the entry in the Pack Navigation Map (`PD.MAP.001`) is current. **The frontmatter `version` deliberately stayed unchanged until 31 October 2026.** It stayed at `v5.0.1` and then `v5.0.3` because the field identified the active calculation. §13 entered production on 15 October 2026 (`implementation_status: partial`), so “§13 is not implemented” no longer applied. The version changed to v6.0 on 31 October 2026. The frontmatter moves to v6.1 when the two-path rule (§5.1) enters production. The document has no separate table of contents or section index. The `##` and `###` headings provide navigation, so the table-of-contents item does not apply.
8. **Identified during implementation; requires a separate check.** `PD.FORM.143` (Actor normative profile notation (NORM.axis.state.chr)) and `characteristics-by-state-draft.md` already use nine families, A–I. Family A lists the “eight characteristics in PD.FORM.093 (clarity, agency, composure, regularity, production capacity, plus three supporting characteristics).” This is the old list: it treats regularity as a separate item and puts production capacity on the same list rather than identifying it as a characteristic of another ladder. It is not a competing catalog. Families A–I concern qualification degrees and continue the approach of FORM.093. The wording of family A needs to catch up with this change and the update to `PD.FORM.093` §5.2 (R2, §13.3). The cascade map covers the family A update separately.

## 14. Working with AI by stage (moved from PD.METHOD.024 on 11 December 2026)

### 14.1 Three modes of working with AI: learner → professor → team

As a person advances through the Personal Development (LR) stages, both their interaction techniques and their relationship to the model change. The three modes can coexist, but each takes priority at particular stages.

#### Learner mode (stages 1–2)

The user relies on AI mainly for explanations, examples, and answers. The main goal is to gain knowledge they do not have yet.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** the illusion of understanding (→ antipattern M-080). An explanation can feel like understanding. Test it: can you explain it to someone else in your own words, without AI?

**How to develop:** after reading the AI explanation, close the window and write down what you understand in your own words. Then check it against the answer.

#### Professor mode (stages 3–4)

The user treats AI as an intellectual partner. They use it to test hypotheses, find weaknesses in their reasoning, and explore more alternatives. The user brings a position of their own and uses AI to sharpen it.

**Interaction pattern:** “Here is how I understand X. Find a weak point,” “I think that ... What did I miss?” “What alternatives are available in this situation?”

**What changes from learner mode:** the user brings a position of their own rather than an open-ended question. AI acts as a mirror and a challenger rather than a source of knowledge.

**Risk:** accepting AI criticism without evaluating it: “If AI found a weakness, it must be there.” Treat AI criticism as a hypothesis, not a verdict. The user makes the final judgment.

#### Team mode (stages 4–5)

AI helps carry out real tasks and produce artifacts: code, text, analysis, or structured material. The user acts as producer and editor. They set the direction, evaluate the result, and accept or reject iterations.

**Interaction pattern:** “Write a first version of X using this logic,” “Revise section Y to account for Z,” “Suggest three ways to phrase this and explain the reasoning behind each.”

**What changes:** the focus moves from discussion to producing a real work product. The cycle is assignment → result → assessment → correction → next assignment.

**Risk:** losing authorship. AI produces the work product, but the user does not think it through. Check the exoskeleton boundary (→ LMS.M.018, PD.METHOD.091): “Can I explain the logic of this result without saying ‘AI did it that way’?”

#### Summary of the three modes

| Mode | Stage | User's position | AI's role | Main risk |
|-------|---------|---------------------|---------|-------------------|
| Learner | 1–2 | Receives knowledge | Teacher or encyclopedia | Illusion of understanding (M-080) |
| Professor | 3–4 | Brings and tests a position | Partner or critic | Treating AI criticism as fact |
| Team | 4–5 | Produces artifacts | Collaborator | Loss of authorship (M-077) |

A single session can use more than one mode. Know which mode you are in at each point.

### 14.2 Connection to LR stages

Apply the method starting at stage 2, when the person begins using AI tools regularly. At stage 1, introduce the basic distinction between an exoskeleton and a prosthesis.

| Stage | Priority element of the method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | Distinction M-081 (actor vs. observer) | From “threat or savior” → to a first concrete use |
| Practitioner (2) | The context + prompt + request triad (PD.METHOD.024) and the M-077/M-080 distinction | From “just asking” → to deliberate interaction |
| Systematic (3) | Professor mode (§14.1) and the model as a mirror (D.168) | From “get an answer” → to “test my thinking” |
| Disciplined (4) | Team mode (§14.1) and the exoskeleton boundary (PD.METHOD.091) | From “interact with AI” → to “produce artifacts with AI” |
| Proactive (5) | All elements, plus passing the culture on to others | Deliberate, systematic work and explaining the method to others |

**Key transition 2→3:** professor mode appears. The user brings a position to AI instead of asking an open-ended question. This is a visible marker of growth.

**Key transition 3→4:** the user keeps the exoskeleton boundary in team mode. They produce real artifacts without losing authorship.

**Meme M-081, “AI is either a threat or a savior,”** appeared in the earlier antipattern table for PD.METHOD.024. To move past it, treat AI as a tool in the environment, not as an actor (formerly §5, now distinction D.207). Use team mode from the position of an actor, not an observer.

> 16 December 2026 — The exoskeleton boundary references changed from EM.METHOD.009 to PD.METHOD.091.
> 17 December 2026 — The author approved the text.
> 26 December 2026 — Only a human mentor assigns stage 5. The Diagnostic Tool determines readiness for it. §5.1, the calculation in §5.2, §13.6, and related sections now reflect the decision of 23 December 2026.
