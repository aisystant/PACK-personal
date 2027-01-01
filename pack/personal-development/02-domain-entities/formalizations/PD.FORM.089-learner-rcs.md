---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Learner Role Characterisation Space (RCS): race car ontology (Driver + Machine),
  4 Personal Development (LR) nodes (Thinking Mastery, Self-Development Mastery,
  IWE Management Mastery and IWE Creation Mastery), 7 Attestor bh characteristics
  (bh.sys/inv/met/awr/agn/scl/stb) and 13 Diagnostician cp slices
  (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  The five stages apply to a person in the learner role. The two-path calculation
  has been in effect since 8 December 2026. Under the procedure adopted on
  18 December 2026 and now pending implementation, the Assessor automatically assigns
  stages 1–4 based on verifiable requirements and gives self-assessment recommendations.
  The Diagnostician uses a checklist-based survey. The mentor assigns stages
  independently. Only a human mentor assigns stage 5 (§5.2). Stage 5 marks advanced
  completion of LR and readiness for Work Development (RR). It also requires
  the Proactive metric profile and evidence of real change under FORM.093.
  The two IWE mastery axes, cp.iwe and cp.cre, inform recommendations and do not
  block stage assignment. Formalism: FPF A.19 U.CharacteristicSpace.
  §13 (v6.0, implementation_status: partial): a combined catalog of characteristics
  (bh/cp plus 4 from FORM.093, with curiosity added on 21 November 2026) and the
  consistent profile rule for stage assignment. The formula has run in production
  since 15 October 2026. v5 still applies to accounts with no stage log entry (§13.6).'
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

### Four concepts, four different questions

The RCS uses four terms to answer different questions about the Creator. Without this distinction, the terms may seem interchangeable. They are not.

| Question | Term | Example |
|--------|--------|--------|
| **What makes up the Creator?** | **Node** | Organism, repositories, agents |
| **In what direction does the Creator grow?** | **Axis** | Worldview / mastery (Driver); database / software (Machine) |
| **What does the Machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — 7 Attestor metrics |
| **How does the Diagnostician assess potential in a conversation?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — 13 Diagnostician slices |

A node is a physical object. An axis is a direction of growth. A bh characteristic is an ongoing measure of behavior based on events. A cp slice is a point-in-time assessment of potential using a rubric. The four concepts answer four different questions.

### Race car ontology

For diagnosis, the **race car** analogy describes the person + IWE system: the Driver is the biological person, and the Machine is the IWE. Creator is a role the person performs, not the composite that supports that role. Different evidence shows how the Driver, the Machine and their working relationship develop:

| Object | How it develops | Who develops it |
|--------|-----------------|---------------|
| **Driver** | Trains to develop worldview and mastery | The person through the LR program |
| **Machine** | Grows as the person adds to the pack, environment and agents | The person when designing the IWE |
| **Race car** | Gets a shakedown as the Driver and Machine learn to work together | Joint practice on real projects |

**Developing the person ↔ IWE operational projection** means developing the Driver, building the IWE and testing what they can do together.

### Driver nodes

```
Person (Driver):
  Organism                          — body, rhythm, energy
  Personality:
    Thinking mastery                — worldview, systems distinctions ← LR
    Applied mastery:
      Self-development mastery      — learner role, M001–M008 ← LR
      IWE management mastery        — ORZ rituals, exocortex, agents ← LR (cp.iwe)
      IWE creation mastery          — pack design, new methods, MCP tools ← LR (cp.cre)
      Professional methods          — domain methods (outside LR)
      Other forms of applied mastery — sports, languages, crafts, etc. (outside LR)
```

> **LR develops four nodes:** thinking mastery, self-development mastery, IWE management mastery (cp.iwe) and IWE creation mastery (cp.cre).
>
> Managing and creating an IWE are **two independent axes of IWE mastery**. They develop in parallel. A person can be User-3 (a confident user) and Developer-0 (has not started creating), or User-3 + Developer-1 (a confident user and a beginner creator). Both axes **inform recommendations**. The Tailor uses them to select content and make recommendations, but they do not block learner stage assignment (see §5).

### Machine nodes

```
IWE (Machine):
  Repositories (database)           — pack and DS files: formalized knowledge
  Environment (software)            — VS Code, Git, hooks, configurations, protocols
  Agents                            — models + settings + MCP tools
```

### Growth axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Driver** | theory → **Worldview** | How the person sees themselves, the world and roles |
| **Driver** | methods → **Mastery** | What the person can do consistently |
| **Machine** | information → **Database** | The stock of formalized knowledge |
| **Machine** | tools → **Software** | Environment, scripts and agent skills |

### Control loop (stage assignment)

On 31 October 2026, an architecture gate decision (`DRR-archgate-stage-monotonic-no-gate`) adopted **two independent paths** for assigning stages 1–4: activity-based calculation by the Attestor and diagnosis by the Diagnostician. The higher result determines the assigned stage. Diagnosis can raise a stage, but it cannot hold it back. The stage does not decrease automatically. The decision did not take effect in production until the rule was enabled. Until then, the v5 dual gate applied.

```
bh characteristics (Attestor, automatic) → activity path → stage
cp slices (Diagnostician, on request)     → diagnostic path → stage   (result = higher stage)
```

1. The Attestor calculates the activity-based stage (§13.3b) from Activity Hub events and work products.
2. The Diagnostician asks up to 5 questions, assesses potential using the cp slices and assigns a diagnostic stage (§5.1).
3. Only a human mentor assigns stage 5. The Diagnostician determines readiness using the composite gate in §5.2. The activity path cannot assign stage 5.
4. The Attestor detects a decline and notifies the participant. It does not change the stage (§5.1).

**What changed and why.** Before the decision on 31 October 2026, the model used a dual gate: the overall result was the lower of the activity and diagnostic results. This rule stayed in production until 8 December 2026. It prevented stage assignment based on activity frequency alone, but it also held back participants who were making progress without notifying them. Diagnostic results became outdated faster than participants developed. In one case, from 16 to 30 October 2026, the system did not deliver the notice that a stage was being held back. The activity calculation measures the frequency and volume of behavior, while diagnosis assesses potential. Either can now raise the stage independently. Diagnosis remains necessary for stage 5 eligibility.

### Two measurement tools

| Tool | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Continuously, with weekly assessments | SQL queries on Activity Hub, §12 | Behavior: frequency, volume and regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when assessing a stage | Up to 5 questions, §4 rubrics and artifact review | Potential: depth of understanding and quality of ORZ practice |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe learner stages (1 Sporadic → 5 Proactive) as one-dimensional narrative states. When assessing a person, the decision that “stage = N” is not reproducible. Two diagnosticians can arrive at different stages.

**Solution.** Use a **multidimensional profile** based on the FPF A.19 `U.CharacteristicSpace` formalism. Separate automatic bh metrics (Attestor) from diagnostic cp slices (Diagnostician). Apply an explicit rule to determine the stage from the profile (§5).

**Three effects:**
1. **Diagnosis is reproducible.** The algorithm is bh signal → cp rubrics → stage + bottleneck.
2. **The bottleneck is visible.** It determines the focus for the quarter.
3. **The RCS part of the composite Disciplined → Proactive gate** requires stage 4 under §5.1 and the cp checks in §5.2. Two PD.FORM.093 checks complete the stage 5 gate (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician assessment)

> **Principle.** Each cp slice assesses a specific Creator node using a 1–5 rubric. A slice is not a node: a node is a physical object, while a slice is a tool for measuring potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl` and `cp.int` are valid for **6 months**. They must be fresh to confirm the current stage or any promotion. Since 20 October 2026, the same rule applies to `cp.agt`: it contributes to the minimum at every stage (§5.1). An expired core profile makes the current assessment indeterminate and requires reassessment. It does not erase the previously attained stage.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Rhythmicity | Practice regularity: frequency, rhythm and recovery after interruptions | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of a systems perspective (worldview arc, FORM.080 §3) | Thinking mastery | **mandatory** |
| **cp.skl** | Self-development mastery | Command of M001–M008: depth and automaticity of use | Self-development mastery | **mandatory** |
| **cp.iwe** | IWE management | ORZ rituals, pack/DS structures, knowledge routing, Week Close and Month Close | IWE management mastery | informational (recommendation axis) |
| **cp.int** | Systems Thinking | Use of distinctions: role, system, boundary and emergence | Thinking mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioral gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE creation | Pack design, MCP tools and protocol extensions | IWE creation mastery | informational (recommendation axis) |
| **cp.knw** | Systems knowledge | Command of state-of-the-art (SoTA) domain methods | Professional methods | informational |
| **cp.env** | Environment and surroundings | Deliberate management of the physical and digital environment | Environment (IWE environment) | informational |
| **cp.auto** | Autopilot | Depth of AI agent use as an autopilot | Agents (IWE agents) | informational |
| **cp.exo** | Exoskeleton | Use of IWE to augment thinking rather than replace it | Environment + agents | informational |
| **cp.cult** | Culture and transfer | Passing on methods and worldview to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and reflection | Deliberate management of one's own development path | Personality (reflection) | informational |

**Mandatory for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, cp.agt (agency contributes to the minimum at every stage since 20 October 2026).
**Informational (part of the profile, not blocking):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj.

> **v5.0 decision (17 May 2026):** The two independent IWE mastery axes, cp.iwe and cp.cre, moved from mandatory to informational. The learner stage ladder (5 stages of maturity described in narrative form) and the IWE mastery stages (two axes × 3 names: User 1–3 / Developer 1–3) use different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **recommendation axes** for content (see §6.3). The core profile `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` limits stages 1–4. The additional `cp.agt` check blocks only the 4→5 transition. *(Superseded: `cp.agt` contributes to the minimum at every stage, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice has four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | A property of the person as a system that the assessment focuses on |
| **Indicator** | The selected scale and unit of measurement |
| **Value** | Two numbers: **current** (point-in-time) and **baseline** (stable level, smoothed over 4–8 weeks) |
| **Potential** | The best demonstrated value, with the conditions under which the person demonstrated it. The record follows the person (`PD.FORM.088` §2) |

**Goal formulation rule:** Every LR goal for a slice must name what changes:
- “Raise the **baseline** of cp.rhy from N to M in one quarter” → cp.skl/cp.iwe (methods)
- “Expand the **potential** of cp.int from N to M in one year” → cp.wld/cp.int (fundamental development)

Reject a goal based on the current value as a reaction to noise (PD.FORM.088 §2.1).

---

## 4. cp slice definitions

> **MVP constraint:** The specific scales and thresholds are drafts. The next iteration provides the final version with all test tasks and the measurement algorithm (§9 Roadmap).

### cp.rhy — Rhythmicity

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development practice: rhythm, frequency and recovery |
| Indicator | Average practice days per week (4–8 week rolling average) + longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | 4–8 week rolling average |
| Potential | Daily practice as a way of life, with a maximum gap of 1 day |

**Rubrics for baseline indices 1–5.**

| Index | Days/week | Observable baseline indicators |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Sporadic bursts. No weekly pattern. Interruptions last months. Recovery takes at least a month. |
| **2** | ~3 | Tries to practice regularly. Has at least 1–2 fixed slots per week. Interruptions last 2–3 weeks, and recovery takes 2–3 weeks. |
| **3** | ~5 | Maintains a steady weekly rhythm. Interruptions last up to 2 weeks, and recovery takes up to 1 week. Practice is a habit and does not require willpower. |
| **4** | ~6 | Practices very regularly. Rare interruptions last up to 7 days. Adapts the rhythm to business trips or urgent work without losing it. |
| **5** | ~6.7+ | Practices daily as a way of life. Misses no more than 1–2 days per month. Can help someone else establish a rhythm. |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of a systems worldview |
| Indicator | Phase of the worldview arc (FORM.080 §3), index 1–5 |
| Value (current) | Current phase based on answers in conversation |
| Value (baseline) | Phase that consistently appears in artifacts for at least 4 weeks |
| Potential | 5 (systems worldview + agency) |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Explains problems through external circumstances. Does not use the language of systems or methods. Artifacts are absent or merely record events. |
| **2** | Recognizes internal resources: attention, energy and rhythm. Distinguishes state from task. Says, for example, “I am composed” or “I did not have the resources.” |
| **3** | Notices the influence of the environment, including people, memes and physical space. Says, for example, “My surroundings pull me in a certain direction” or “I was influenced.” Records how the environment affects them. |
| **4** | Describes tasks in terms of roles, boundaries and interfaces. Distinguishes “me” from “my role.” Says, for example, “As [role], I…” or “the system's promise.” Produces systems analyses of situations. |
| **5** | Shows an integrated systems worldview and agency. Creates cultural forms. Says, for example, “we as a system.” Evidence includes mentoring, publications and initiatives. |

**Difference from §13.1.3 (21 November 2026).** The rubric describes the content of the worldview at each phase of the arc. The maturity definition describes the quality of the grounds for decisions. Index 4 (“roles, boundaries and interfaces”) describes systems thinking (`cp.int`), while index 5 includes agency and reach (“mentoring, publications”). The rubric stays in use until it is replaced under Part 7 of the scale specification. The owner of the related work handles the diagnostic question.

### cp.skl — Self-development mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity of use of methods M001–M008 |
| Indicator | Level of mastery: knows the methods / uses them occasionally / uses them systematically / teaches others |
| Value (current) | Methods the participant uses in the current week |
| Value (baseline) | Methods the participant has integrated into practice through at least 6 weeks of use |
| Potential | Uses all LR methods as a matter of habit and can teach them to others |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not know the LR methods (M001–M008) or knows them only in theory. Works by intuition and habit. Does not use Time Accounting, practice slots, Day Open or Day Close. |
| **2** | Knows 2–3 LR methods. Uses pomodoros, Day Open or Day Close occasionally. Keeps a rhythm for 2–3 weeks, then loses it. |
| **3** | Uses 4–6 LR methods consistently. Uses pomodoros or slots by habit. Runs Day Open and Day Close regularly. |
| **4** | Uses the full M001–M008 stack automatically. Builds the methods into the daily routine without reminders. Understands when the methods do not apply. |
| **5** | Uses LR methods as a way of life. Adapts them to the context. Can teach a method to another person and help them master it. |

**What the slice measures (21 November 2026).** This slice measures the means: depth and automaticity of method use. The overall development scale measures the outcome: change in the characteristics themselves (Part 10 of the scale specification). These are distinct measures of the self-development mastery node (`01B` D.152). Neither replaces the other: using a method does not prove growth. The [Rhythmicity scale](#cprhy--rhythmicity) measures how long it takes to return to regular practice after a break. The rubric includes signals from other scales. Regular Day Open and Day Close indicate composure and regularity. Teaching a method (index 5) can indicate mastery, while the size of the audience indicates reach (§13.1, general rule 3).

### cp.iwe — IWE management

| Element | Value |
|---------|----------|
| Characteristic | Command of the work environment: ORZ rituals, pack/DS structures, knowledge routing, memory management and agent configuration |
| Indicator | Exocortex maturity: share of tasks that use ORZ + presence of pack/DS + Week Close and Month Close activity |
| Value (current) | Percentage of tasks that use ORZ this week |
| Value (baseline) | Stable share + mature artifacts (work product contexts, captures, Week Close and Month Close) |
| Potential | Uses ORZ for 100% of significant tasks and has complete IWE infrastructure |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. Has no exocortex, though a bot may serve as a channel. Artifacts are sporadic and disconnected. Has no work product contexts. |
| **2** | Uses Opening and Closing occasionally (<30% of significant tasks). Has started a pack or DS structure with little content and has 1–2 work product contexts. Runs Day Open and Day Close irregularly. Does not run Week Close. |
| **3** | Uses ORZ on significant tasks (>60%). Runs Day Open, Day Close and Week Close regularly. Structures the pack and DS using templates. Has at least 5 work product contexts. Updates memory files. |
| **4** | Uses ORZ as the norm (>90%) and follows protocols automatically. Maintains a mature exocortex: a pack with at least 10 formalizations and a DS with clear routing. Runs Month Close as a ritual with an explicit feedback loop. Uses sub-agents. |
| **5** | Uses ORZ on 100% of significant tasks. Documents their own protocol extensions for others. Teaches the method. Maintains a complete exocortex: pack, DS, FMT templates and a staging channel. |

**The learner stage determines the IWE mastery stage name, not the cp index.**

The cp.iwe index (1–5) measures **demonstrated mastery** of IWE management using the indicators above. The stage name (“User-1,” “Developer-2” and so on) is the **expected name at each learner stage** and applies to both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Quick reference (see §6.3 for the full table and logic):

| Learner stage | IWE mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both apply at the transition) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** **This section and §6.3** define the stage names. The shared module `DS-autonomous-agents/scripts/iwe_stage_names.py` implements them. Both `iwe-stage-controller.py` and `render-pilot-guides.py` import it. **The learner stage determines the name, not the cp.iwe index.**

> **The link to the learner stage informs recommendations.** At learner stage 3 (Systematic), the expected profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving IWE management. cp.iwe **does not block** stage assignment.

### cp.int — Systems Thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to take a systems perspective and perform systems analysis |
| Indicator | Use of distinctions (role, system, boundary, emergence and activity) when analyzing real situations |
| Value (current) | Number of distinctions the person uses in this week's tasks |
| Value (baseline) | Distinctions the person uses consistently |
| Potential | Integrative complexity and the caliber of tasks the person can handle |

**Rubrics for baseline indices 1–5.** Assess this slice through analysis of real situations, not with a quiz.

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use distinctions. Uses everyday language and explains problems through narratives. Confuses a system with a group of people and a role with a job title. |
| **2** | Uses 1–2 basic distinctions (system vs. process, method vs. tool). Makes frequent errors. Cannot proceed in an unfamiliar domain. |
| **3** | Uses 5–7 distinctions consistently in familiar contexts. Identifies roles, boundaries and interfaces. Needs an example in a new context. |
| **4** | Uses at least 10 distinctions in new situations without an example. Independently identifies systems that are not obvious. Critiques others' analyses constructively. |
| **5** | Shows integrated systems thinking. Creates new distinctions. Can handle large systems and teach others to analyze them. |

**Caveat (21 November 2026).** The diagnostic question for this slice asks for a self-assessment, although the rubric requires analysis of real situations. Teaching the method (index 5) can indicate mastery, while the size of the audience indicates reach (§13.1, general rule 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate change and act autonomously |
| Indicator | Share of self-initiated vs. reactive actions (tasks assigned by others) |
| Value (current) | Percentage for the week |
| Value (baseline) | Stable share + projects the person originates rather than takes on from others |
| Potential | ≥80% self-initiated (Proactive, FORM.087) |
| Collection method (current) | Self-assessment: question 5 in the diagnostic survey (the `/diagnose` skill and the bot use the same question). Since survey v6.2, answer 5 is “I initiate almost all my tasks (more than 80%).” The previous answer, “I decide what other people work on,” described reach, not agency (§13.1, general rule 3). The follow-up question asks the participant to assess their responsibility for outcomes. Its answer replaces the slice value, capped at 4 (§6.1, phase 2). Answer 5 is “I always take responsibility and deal with the consequences myself.” The previous answer, “I set the standard for others,” also described reach. This collection method was added on 21 November 2026 and updated on 20 December 2026. |
| Indicator of self-initiation (target) | The person's share in making the decision under §13.1.2. Neither the current question nor the events capture this indicator. The slice measures the self-reported share of actions and does not verify the person's share in the decision. |

**Agency contributes to the minimum.** Since 20 October 2026, `cp.agt` is one of the five mandatory slices that determine the minimum at every stage (§5.1, §5.2). The diagnostic path cannot calculate a stage without a fresh `cp.agt` assessment. Stage 5 requires a score of 5. This slice does not lower a saved `attained_stage`.

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Defers decisions while waiting for permission or someone else to take the initiative. Says, for example, “I was told to” or “when we are allowed to.” |
| **2** | Has 1–2 intentions of their own. Initiates small changes. Most tasks come from others. Makes decisions slowly and often asks for approval. |
| **3** | Derives about half their tasks from their own goals. Maintains one focus of their own for several weeks, with or without a project. Makes decisions in familiar contexts without asking for confirmation. Needs an example in unfamiliar contexts. |
| **4** | Initiates more than 60% of actions and has several independent projects. Acts under uncertainty: runs an experiment, evaluates the outcome and adjusts. |
| **5** | Initiates more than 80% of actions. Sets the agenda for their immediate circle. Initiates changes in systems without formal authority. Creates conditions that help others become proactive. |

> **Decision of 29 October 2026:** Index 3 requires one focus of the person's own, maintained for several weeks. A project is optional. The previous wording, “maintains one active personal project,” made the criterion impossible to meet in contexts that do not require a project.

### cp.cre — IWE creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to extending IWE infrastructure (packs, tools and protocols) |
| Indicator | Level of original contribution: from using existing components to creating new ones for others |
| Value (baseline) | Consistent patterns for creating IWE components |
| Potential | Creates templates and tools that others use |

> **Recommendation axis.** cp.cre is an informational slice. It does not block learner stage assignment. The participant makes the first safe change to their own IWE on the first day of S1. They create their own note, a named browser conversation and rules that link these to an external project. From stage 3 onward, the participant systematically creates structures, pack sections and automations. Once they start the separate RR program, they can deepen this mastery in work settings. The Tailor uses cp.cre to recommend when to move from using the environment to redesigning it deliberately.

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses only ready-made IWE templates without changing them. Does not create pack sections. |
| **2** | Makes minor customizations, such as changing settings or renaming files. Has started a pack structure from a template. |
| **3** | Creates their own pack sections (02-domain-entities). Uses basic MCP tools. Extends protocols through extensions/. |
| **4** | Designs pack domains from scratch. Writes MCP scripts and hooks. Creates a staging channel for their own rules. |
| **5** | Creates FMT templates or MCP servers for others. Publishes IWE creation methods and teaches others to create an IWE. |

**The learner stage determines the stage name (see §4 cp.iwe and §6.3).**

The cp.cre index (0–5) measures **demonstrated mastery** of IWE creation using the indicators above. The learner stage determines the name (“Developer-1,” “Developer-2” or “Developer-3”) in the §6.3 table, not the cp.cre index. Stages 1–2 retain the “User” name, but `cp.cre` need not be zero. A personal note, a safe adjustment to a browser conversation and a simple routing rule already count as early evidence of creation. Stage 3 marks the transition to systematic creation. Stages 4–5 involve more advanced IWE redesign.

> **The link to the learner stage informs recommendations.** Use the learner stage to look up the name (“User-N” / “Developer-N”) in §6.3. At stage 1, the Tailor already suggests a small IWE creation task in a safe personal project. From stage 3 onward, if `cp.cre = 0`, the Tailor recommends systematic customization and creating the first pack sections. cp.cre **does not block** stage assignment.

### cp.knw — Systems knowledge

| Element | Value |
|---------|----------|
| Characteristic | Command of SoTA methods in the person's professional domain |
| Indicator | Number of key domain methods the person integrates into their work |
| Value (baseline) | Consistent use + recognition of cases where a method may not apply |
| Potential | The domain's SoTA determines the ceiling, which rises as the SoTA advances |

> **Outside the main LR focus.** The assessment contributes to the profile. This slice becomes a focus at stage 5 and in the Work Development program.

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not study the domain's SoTA systematically. Picks up methods haphazardly and uses none consistently. |
| **2** | Knows 2–3 key methods. Uses them for typical tasks without knowing their limits. |
| **3** | Uses 4–6 SoTA domain methods. Knows when each method fits and switches methods when one does not fit the task. |
| **4** | Uses a complete working stack of SoTA domain methods. Independently selects methods for new tasks and keeps up with advances. |
| **5** | Creates or adapts methods for unusual tasks. Teaches others and advances the SoTA. |

### cp.env — Environment and surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital environment to support development |
| Indicator | Level of active environment management, from reacting to designing |
| Value (baseline) | Consistent patterns of environment management |
| Potential | Creates environments in which others develop |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not recognize how the environment affects development. Says, “That is just how things are. I cannot do anything about it.” |
| **2** | Notices influences such as toxic people or distracting apps, but does not manage them systematically. |
| **3** | Actively chooses communities, tools and spaces. Removes obvious obstacles. |
| **4** | Designs the environment: builds a circle of people who set high standards and creates conditions for regular practice. |
| **5** | Creates environments that help others develop. Starts communities of practice and creates spaces for sharing methods. |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of AI agent use as an autopilot for standard and routine tasks |
| Indicator | Extent of delegation and automation through AI, from none to orchestration |
| Value (baseline) | Consistent patterns of AI agent use |
| Potential | Orchestrates multi-agent workflows and designs autopilots for others |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not use AI tools or uses them only as a search engine. |
| **2** | Uses Claude or ChatGPT to ask questions and get answers. Does not build repeatable workflows. |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the difference between autopilot and exoskeleton. |
| **4** | Builds repeatable agent workflows with skills, hooks and protocols. Delegates standard tasks to autopilot. |
| **5** | Orchestrates multi-agent systems. Designs autopilots for the team and documents delegation boundaries. |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Use of IWE to augment thinking (exoskeleton), not replace it (autopilot) |
| Indicator | Extent of deliberate use of IWE to augment thinking through capture, routing and systems analysis |
| Value (baseline) | Consistent use of IWE to augment thinking: formalizes distinctions rather than just storing them |
| Potential | Uses IWE as a seamless extension of thinking. Can explain results without saying “AI suggested it.” |

> **Exoskeleton ≠ Autopilot** (DP.D.046). Test: “Can you explain the result without saying ‘AI suggested it’?” Yes → exoskeleton. No → autopilot.

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Uses IWE only for storage or chat, not to augment thinking. |
| **2** | Uses IWE passively: reads and looks for ready-made answers. Captures knowledge rarely and without a system. |
| **3** | Actively captures knowledge: extracts it and records distinctions in a pack. Follows routing rules. Reflects during Week Close. |
| **4** | Runs a full ORZ cycle and captures knowledge at every work milestone. The pack grows as part of ordinary work. Uses Month Close for Strategic Reflection. |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying “AI suggested it.” Teaches others to think with an exoskeleton. |

### cp.cult — Culture and transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberate transfer of methods, worldview and a culture of development to others |
| Indicator | How systematically the person passes on culture, from no transfer to building cultural infrastructure |
| Value (baseline) | Consistent transfer practices rather than one-off explanations |
| Potential | Creates cultural infrastructure, such as programs and templates, that people use without the author's involvement |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not pass on methods. Keeps practice personal. |
| **2** | Shares informally on request, such as by explaining a method to someone they know. Has no system for sharing. |
| **3** | Mentors 1–2 people. Creates notes or instructions for others. Publishes at least on a personal channel. |
| **4** | Shares knowledge systematically through an onboarding program, public publications or workshops. |
| **5** | Builds cultural infrastructure: creates courses and IWE templates and trains trainers. Their influence grows without their direct involvement. |

### cp.traj — Trajectory and reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of one's own development path: setting time horizons, reflecting on progress and adjusting course |
| Indicator | How deliberately and systematically the person manages their trajectory |
| Value (baseline) | Consistent rituals for reflecting on progress, so the person sees where their actions are taking them |
| Potential | Maintains a long-term trajectory with defined horizons and can help others design theirs |

**Rubrics for baseline indices 1–5.**

| Index | Observable baseline indicators |
|--------|--------------------------------|
| **1** | Does not reflect on their development. Says, “Whatever happens, happens.” |
| **2** | Looks back occasionally when prompted. Reacts to events rather than steering their development. |
| **3** | Runs Week Close regularly and reviews progress. Sees how progress changes and adjusts the plan based on the results. |
| **4** | Runs Month Close or Quarter Close and holds a Strategizing session. Manages weekly, quarterly and yearly horizons. Recognizes patterns in progress and setbacks. |
| **5** | Designs their long-term trajectory deliberately. Mentors others in designing their trajectories and passes on a culture of reflection. |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Stage assignment based on mandatory requirements

Stages 1–5 apply to a person in the learner role. This procedure covers people with no assigned degree and First-Year Students with verified work actions. For Workers and above, the indicators of the corresponding degree describe current progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree), the Methods Council assigns the degree, and the platform receives the verified result from the learning system.

**Adopted procedure.**

- **The Assessor** automatically assigns stages 1–4 when all requirements for automatic verification are met. The Assessor shows the evidence and gives self-assessment recommendations from the checklist. If there is too little evidence for a requirement, the Assessor displays “No data” and can suggest a next step.
- **The mentor** assigns a stage independently based on their observations and the participant's evidence. The mentor can use the checklist.
- **The Diagnostician** assigns stages 1–4 based on a survey in the bot or IWE. The questions follow the checklist. The Diagnostician determines readiness for stage 5 but does not assign the stage.

Only a human mentor assigns stage 5 (LR.DEC.2026-12-23-01), using the composite check in §5.2, which requires diagnostic results. New assessments do not erase an assigned stage. The owner of the related work leads implementation.

**Cumulative Assessor requirements.** For automatic assignment, the Assessor checks the requirements for the target stage and every lower stage, including when the participant skips stages. Stage 1 has no requirements. Only verified conditions with unambiguous calculations become requirements. The new test stand still needs to validate the calculations for new requirements. The LR program model lists the requirements, verification methods and main work products for stages 1, 2, 3, 4 and 5.

**Assessor indicators.** For each indicator it can verify, the Assessor shows the person's action, actual value, threshold, time window and evidence source. A work product check relies on observable creation, updating, completion or use, as required for that product. The stage card defines quantitative criteria for specific actions and work products. If data is insufficient, the Assessor displays “No data.” If no reliable automatic check exists, it shows a self-assessment question. The Assessor uses signals from text with the participant's consent. For memes and attitudes toward work, it offers self-assessment prompts without drawing an automatic conclusion about the stage.

**Self-assessment recommendations.** The participant checklist shows recommendations next to automatic check results. From stage 2 onward, each checklist shows the previous stage's key work products. The participant presents the products at least to themselves and assesses them against the checklist. The Stakeholder Map is a stage 3 work product and appears in the recommendations for stage 4. The Assessor gives recommendations when it assigns a stage or lacks evidence. It determines the stage from the automatic verification requirements.

**Evidence for stage 3–4 requirements.** The Assessor uses a verified action and information about where, when and by whom it was recorded. The source can be IWE, the learning system, a club or a bot. For each requirement, the Assessor verifies the action, the work product and whether the record belongs to the participant. Opening an interface, posting a message, submitting an assignment or receiving points verifies only that specific action.

- **WeekPlan and outcome of the main work item.** A plan review event links the participant, week and plan version. For stages 3 and 4, the participant must review the plan within the last seven days. Stage 3 also requires evidence that the participant completed at least one work item marked as a priority in the plan. For stage 4, the check compares the plan against the current list of work items across projects to verify completeness.
- **Agreed project outcome.** The participant records the outcome agreed with the recipient and links work products to the project and recipient. The platform records acceptance only when the recipient explicitly confirms it and links the acceptance to the outcome presented. The Assessor verifies completion of the project's work products and separately verifies the recipient's acceptance of the agreed outcome. Both pieces of evidence must refer to the same project. Until verifiable evidence exists, the Assessor displays “No data” for this requirement. When a mentor or the Diagnostician assigns a stage, they use their own methods from §5.1.

#### Regularity index thresholds

To show the rhythm within a window, the Assessor uses days of verified study or practice under §12.2. It counts each calendar date once. The table gives the reference thresholds from the current calculation. Verification covers those thresholds and their conversion to whole days. The thresholds still need validation against days of verified practice.

| Equivalent stage | Minimum days in the window | Window |
|---|---:|---:|
| 1 “Sporadic” | 1 | 7 days |
| 2 “Practitioner” | 12 | 28 days |
| 3 “Systematic” | 40 | 56 days |
| 4 “Disciplined” | 72 | 84 days |
| 5 “Proactive” | 161 | 168 days |

The current index calculation reads a broader set of events, including ritual check-ins and records of qualification awards. Before applying the thresholds to the narrower source of practice days, compare results over the same windows. The owner of the related work compares the two calculations before implementation.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation in the 8 December 2026 version

> **Status.** This section describes the calculation from 8 December 2026. The procedure adopted on 18 December 2026 is pending implementation.

**Who receives a stage and what happens when data is insufficient.**

- The calculation does not assign a learner stage or write a stage log entry for participants at the Worker qualification degree or above. It does not delete earlier stage records. It still displays the learner role assessment (§6.1).
- For everyone else, the calculation uses their actions and diagnostic results through the two paths below. The absence of a qualification record does not prevent stage assignment.
- If neither path produces a result, the calculation assigns stage 1, “Sporadic.” This does not lower an attained stage.
- The first stage assignment does not count as growth and does not trigger a notification.

```
1. Activity path (Attestor): apply the aggregation in §13.3 to the behavior-based characteristics listed in §13.3b.
2. Diagnostic path (Diagnostician): up to 5 questions on cp slices → cp profile. Stage = cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher result. A low result on one path does not block the other.
4. The stage does not decrease automatically. It records what the participant has attained.
5. Stage 5 requires diagnosis, the composite gate in §5.2 and assignment by a human mentor.
```

**The diagnostic path can skip stages.** The decision on 31 October 2026 followed a shadow run with 55 participants who consented to tracking. It rejected a tested rule that limited the diagnostic stage to one above the activity-based stage. Diagnosis can raise the stage by any number of stages. The calculation runs only for participants who consent to behavior tracking.

**Agency contributes to the minimum at every stage** (`cp_assessment.compute_cp_stage`). The earlier version used only the four core slices to calculate the minimum for stages 1–4 and checked `cp.agt` only for the 4→5 transition.

**Decline (31 October 2026; production notifications were still pending as of 8 December 2026).** A decline occurs when the activity path returns a stage below the current stage in four consecutive weekly assessments. While the decline persists, the participant receives a weekly message: “We detected a decline. Please take the diagnostic assessment again.” The stage stays the same. The messages stop when the activity path returns to the current stage. A missing activity signal does not count as a decline. The previous rule that the bh signal could not exceed the cp profile no longer applies. A person with high regularity (bh.sys=5) and a weak worldview score (cp.wld=2) receives the activity-based stage. Diagnosis remains an independent path to a higher stage.

**First stage (since 8 December 2026).** The previous rule distinguished administrative entry from a confirmed current stage: `current_stage = None` until seven days of observation or a fresh diagnostic assessment. The new rule gives a participant with no data stage 1, “Sporadic,” using the same record as for calculated stages. In the two-path calculation, the activity path itself gives stage 1 as the minimum of the scale. Zero indicators in the record's evidence show that there are no actions. A separate “default” marker appears only when the calculation returns no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for RR

> **Program boundary under the current PD.FORM.003 §5:** Stage 4 marks basic completion of LR. Stage 5 marks advanced LR completion for participants who reach Proactive within the program. It also establishes readiness and eligibility for RR. The gate confirms readiness for stage 5. A human mentor assigns the stage (§5.1). Passing the gate neither enrolls the participant in RR nor starts the program.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp checks below (§12.3 no longer applies to assignment as of 15 October 2026; the change was accepted on 20 October 2026); (ii) the transition profile metric gate with at least medium confidence, calculated from only the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) fresh evidence of change at an activity scale of at least 2 (PD.FORM.093 §7.2: confidence ≥ medium, and both the change and the diagnostic session are no more than 3 months old).

**cp part of the RCS gate** for the stage 4→5 transition:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (stable share of self-initiated actions)

> **Decision of 20 October 2026: the rule follows the code.** The diagnostic stage is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`). Stage 5 therefore requires a 5 in all five slices. The previous wording (≥ 4 in each) was less strict than the implementation and was replaced.
- **TTL gate:** all blocking cp slices have assessments no more than 6 months old
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate differs from the enrollment gate for a specific RR program.** A Work Development program can separately require the participant to demonstrate an operational cycle in their own AI environment: enter the environment independently, define real work and an outcome criterion, delegate a bounded task to AI, save decisions and context, independently verify the response, resume after an interruption and present the result with evidence. This check is not part of `stage5_gate_status`. It does not change `current_stage` or `attained_stage` and does not make `cp.iwe` or `cp.cre` blocking slices.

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
# No events is acceptable; an ingestion gap is not.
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

**Stage 5 assignment.** Passing the gate shows readiness for stage 5 (`stage5_gate_status = passed`; `rr_readiness_status` stays `not_ready` until assignment). Only a human mentor assigns the stage (`stage5_assigned_by_mentor`, decision of 23 December 2026, LR.DEC.2026-12-23-01). Until then, the calculation returns at most stage 4. The `stage5_assigned_by_mentor` input is the mentor's record that assigns stage 5 to this participant. This specification does not define where to store the record. The implementation determines its location.

**Separate states.** `candidate_stage` and `current_stage` are equal and show the current state supported by fresh data. If the 7-day bh window is incomplete, telemetry has a gap, or the core cp profile is expired or incomplete, both values are `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes a 4→5 transition that fails the gate from one that cannot yet be assessed. `attained_stage` records the highest learner stage the participant has attained. It is not a qualification. Before the first confirmed assessment, both `previous_attained_stage` and `attained_stage` are `None`. Expired or temporarily weaker evidence can therefore lower the current assessment or make it indeterminate, but it does not erase an attained stage. The LR lifecycle records four independent facts: `lr_basic_result_achieved_at` (first confirmation of stage 4), `lr_advanced_result_achieved_at` (first confirmation of stage 5), `lr_program_completed_at` (when the participant completes their chosen trajectory) and `lr_completion_stage ∈ {4, 5}` (the stage at completion). If the participant stays in the program after stage 4, the system can record completion at stage 5. If the participant completes the program at stage 4 and later reaches stage 5, the system records stage 5 as an advanced milestone without rewriting the completion record.

When a mentor assigns stage 5 and all gate evidence is fresh, `rr_readiness_status = ready`. This eligibility expires. Before the participant starts RR, the system checks the full gate again, including the TTL of blocking cp slices and the freshness of evidence of real change. Expired or weaker evidence results in `revalidation_required`, not a retroactive stage reduction. `rr_started` remains a separate historical event. The system records it only when `rr_ready_at_start = true`.

### 5.3 Bottleneck

**Bottleneck for stages 1–4** = the cp slice with the lowest index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and Tailor use the bottleneck to choose a content focus for the quarter. When the participant prepares for the 4→5 transition, a low `cp.agt` appears separately as a **transition blocker**. It does not lower a previously confirmed stage 4.

> **cp.iwe and cp.cre do not contribute to the bottleneck.** The Tailor reviews the named IWE mastery stages (User 1–3 / Developer 1–3) separately and recommends how to develop IWE mastery (see §6.3).

### 5.4 Informational cp slices do not block stage assignment

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult and cp.traj describe **the profile, not the stage**. They inform:
- Navigator recommendations
- Tailor content (cp.iwe and cp.cre → IWE mastery stage names, see §6.3)
- Channel selection (cp.auto → depth of autopilot use)

> **The IWE mastery axes (cp.iwe, cp.cre) are a special case of informational slices:** they have named stages (User 1–3 / Developer 1–3) and markers that link them to the learner stage. Together they form a two-dimensional map for IWE mastery recommendations. The Tailor displays it in the personal guide.

---

## 6. Use by platform roles

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and at most one follow-up** (five mandatory slices plus the informational `cp.iwe`; decision of 15 November 2026).

#### User-facing text boundary — mandatory for every interface

The Diagnostician uses plain language. Do not show users internal codes and fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, program expressions, or internal labels such as TTL, CAT, and RCS. Use them only to calculate and record the result.

- Ask questions **one at a time**. Do not show the whole survey, all rubrics, or an instruction to "add an artifact for each score" up front.
- Before the first question, say: "I will ask six short questions, one at a time, and sometimes one follow-up. Choose the closest option. If none fits or you have trouble choosing, answer in your own words. Practice here means doing something specific for your self-development: planning, keeping notes, applying a method you chose, or reviewing a result. A review is a quick check of what worked and what to change."
- Use the numbers 1–5 only to make the current question easier to answer. After the user chooses, acknowledge the answer in plain language instead of repeating the slice code.
- Replace "artifact" in user-facing text with a concrete example: a time accounting record, a weekly review, a review of a decision, or a finished piece of work.
- Call `bottleneck` the "growth priority" or "what is holding you back most from the next stage right now."
- Say that the result is saved "in your IWE development profile." Do not show the technical name of the data store.
- Explain the reassessment interval this way: "People usually repeat the assessment no more than once every seven days so that a passing mood does not skew the result." Do not use the word "cooldown."
- If the previous assessment date is unavailable, do not make the user handle a technical check by giving them a long warning. Ask one short question: "Have you taken this assessment in the past seven days?" If yes, show the current result and suggest coming back later. If no, continue.
- Ask everyone the initiative question (`cp.agt`): agency counts toward the minimum at every stage. This decision replaced the earlier rule to ask it only when checking the 4→5 transition.
- Check question wording against the concept and kind registry. A task or situation is not a system. Do not attribute actions to principles or rules. Use one kind per list.

> **CAT principle (Computerized Adaptive Testing):** start at the **middle stage (stage 3)**, not at stage 1. Do not send experienced people back to first grade. This adds friction without providing information. If the score is ≥ 3, skip Phase 2. If the score is ≤ 2, clarify the bottleneck in Phase 2.
>
> **Two modes:** platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons numbered 1–5). Coaching mode, with a human coach, uses open questions.

**Phase 1. Initial assessment** (six questions: five mandatory slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 reference point) | Rubric 1–5 |
|---------|--------------------------------------------|------------|
| **cp.rhy** | "How regularly do you set aside time for self-development and record the result?" | 1: I practice when I happen to think of it; 2: I come back to it from time to time, without a schedule; 3: I practice every week and log the time I spend; 4: I practice on most days and review my results regularly; 5: I practice daily and miss no more than one or two days a month |
| **cp.wld** | "What do you rely on when you make an important decision?" | 1: Mostly my first instinct; 2: I try different options without a consistent approach; 3: I deliberately rely on my principles; 4: I write down my views on life and find the best methods for putting them into practice; 5: I work through the decision step by step and check it against my principles. I change the principle and methods if experience shows that they do not work |
| **cp.skl** | "How do you choose and apply a self-development method to a real task?" | 1: I act on autopilot; 2: I think about what method to use but do not settle on one; 3: I follow an existing instruction, method, or algorithm; 4: I choose from several methods and adapt the one I choose to the situation; 5: I create or improve methods and test whether they work better in practice |
| **cp.int** | "How do you analyze a complex situation that involves several people or systems?" | 1: I do not use a specific method yet; 2: I know some concepts but do not apply them; 3: I identify the participants, their roles, and their boundaries; 4: I put together a coherent account of goals, constraints, and interactions; 5: I analyze every unfamiliar situation at work and in life this way |
| **cp.agt** | "What share of your tasks in the past month did you start on your own initiative?" | 1: I have not thought about it; 2: Others assigned almost everything, and I only occasionally started a task myself; 3: I started about half; 4: I started most of them; 5: I started almost all of them (more than 80%) |

One file, PD.FORM.089-survey.yaml, holds the actual questions and answer options in plain language based on these rubrics. The learning context service runs the survey from a snapshot of this file. The bot, website, and VS Code display the service response. Until the bot and the `/diagnose` skill switch to the service, they retain their own copies. When editing a question, update the file and both copies.

**Survey version.** A score of 5 describes the level of the characteristic itself. Five main-question answers and two follow-up answers (`cp.int`, `cp.agt`) changed. Helping and influencing others count toward reach (§13.1, general rule 3). For stage 5, reach requires separate confirmation (§5.2, condition iii). The service records answers to the revised wording as `v6.2` and earlier answers as `v5.0`. It does not recalculate earlier scores. Each assessment retains the version under which the user answered. This change did not affect the baseline index rubrics in §4. Evidence of passing on a method still indicates mastery at index 5 in those rubrics, but it is not a condition for the survey answer.

**Version `v6.3` (after the website trial).** This version revised the rhythm question and the answers about decisions (3–5), how people act (1–3), systems thinking (5), initiative (1–2), and the work environment (1 and 5). It also revised answer 5 in the accountability follow-up. Following an existing instruction now scores 3 instead of 2, so some people receive a higher `cp.skl` score than before. Results from `v6.2` remain valid. Do not ask users to retake the survey because of wording changes.

If all four scores are ≥ 3, skip Phase 2.

A separate question measures `cp.skl`. Rhythm and mastery can correlate, but neither slice determines the other. Everyone answers the `cp.agt` question, as decided on 20 October 2026. `bh.agn` remains an independent behavioral signal.

**Phase 2. Bottleneck follow-up** (1–2 questions, only if a candidate scores < 3)

The follow-up answer replaces the slice score, with a maximum of 4. A follow-up measures a related trait. For `cp.agt`, it measures accountability for the result rather than the share of self-initiated tasks. Only the main question can yield a 5.

| cp slice | Follow-up question |
|---------|--------------------|
| **cp.rhy bottleneck** | "After a long break, such as an illness or a period of urgent work, how long does it take you to get back into your routine?" |
| **cp.skl bottleneck** | "Show me the last time you used a method. What task did you tackle, why did you choose that method, and what changed?" |
| **cp.wld bottleneck** | "Have you ever had to explain an important decision to someone else? Did you explain what happened or which roles you chose?" |
| **cp.int bottleneck** | "Can you show me something you made where you used systems language, such as role, boundary, or interface?" |

**Phase 3. Cross-check independent bh signals** (0 questions, automatic in platform mode)

The Diagnostician requests bh data from the Attestor (DP.ROLE.041). `bh.*` does not overwrite `cp.*` or replace an answer. Agreement increases confidence. A discrepancy triggers a follow-up question or an artifact audit. A material discrepancy keeps the assessment `indeterminate` until resolved. It does not automatically raise the score.

| bh signal | Cross-check against | Rule |
|-----------|---------------------|------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time gives a reason to check rhythm and method mastery, but does not prove their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps support or contradict the person's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | These are independent measures of agency. Do not equate the codes or copy values automatically |

> **Coaching alternative (without Activity Hub):** an artifact audit provides evidence for assessing confidence. Examples include Git repositories, week-close and day-close records, speech analysis, and work product contexts. The audit does not create `cp.*` values automatically or replace a diagnostic question.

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
# Pilot decision of 20 October 2026: cp.agt counts toward the minimum at every stage; stage 5 requires a 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre guide recommendations and do not block a stage.
# current_stage comes from the full calculation in §5.2, so stage 5 assigned by a mentor
# yields "Developer-3" while the gate is fresh; an expired profile does not get a false current label.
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

**Admission table: stage → program phase** (Personal Development (LR) practicum README, "Defense Checklist" section; decision of 15 November 2026). Stage calculation and admission to a phase are separate decisions. The table only maps an already calculated stage to a phase.

| Stage | Program phase | Transition the phase prepares for |
|---|---|---|
| 1 Sporadic | S0 "Rhythmicity" (S1 is also open to people at stage 1) | 1 → 2 |
| 2 Practitioner | S1 "Composure" | 1–2 → 3 |
| 3 Systematic | S2 "Agency" | 3 → 4 |
| 4 Disciplined | S3 "Systematicity" or direct entry to Work Development (RR), after consultation in IWE or with a mentor | 4 → 5 |
| 5 Proactive | Work Development program | — |

The old formula "stage N → stream S N" pointed to a nonexistent S4 phase and placed participants one phase too far ahead. It no longer applies.

**Worker qualification and above.** Stages 1–5 and phases S0–S3 apply only to the learner role (PD.FORM.105 §2). For people with the Worker qualification or above, the assessment gives two separate answers:

1. **Program by qualification** — based on the qualification, not the assessment (PD.FORM.105 §3, §5): Worker, Strategist, Specialist, Practician — Work Development; Master — Research Development (IR) or another round of Work Development; Reformer — Research Development or the Enlightenment Program; Changemaker (revolutionary, also called "Revolutionary" or "Public Figure" in some records) — Enlightenment Program.
2. **Learner role** — based on the assessment: all fives (or confirmed stage 5) means there are no gaps and nothing else to take. At stage 4, S3 is also an option. Consult IWE or a mentor to decide whether it is needed. At stages 1–3, report the stage, weakest slice, and Personal Development phase from the table above as an additional recommendation.

Tell people who hold a qualification that the assessment measures their learner role: how well they develop themselves and their AI environment. It does not change or confirm their qualification. Do not show them the note about signs of stage 5. If qualification data is unavailable, give the learner result.

This block determines placement within the basic LR streams. Stage 5 first requires confirmation through the full gate in §5.2 and assignment by a human mentor. A learner can reach it on the advanced LR trajectory. When the full gate is fresh and stage 5 is assigned, `rr_readiness_status = ready`. Record the handoff and start of RR separately. A cp profile alone cannot award stage 5 without the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` for all five mandatory slices (the four core slices plus `cp.agt`), regardless of the current score. This rule took effect on 20 October 2026. Previously, it applied to `cp.agt` only for the 4→5 transition. An expired core profile gives `stage_evaluation_status = indeterminate` rather than lowering `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum time between assessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than seven days old, show the current result and suggest coming back after the interval. Do not force a reassessment. Use the explanation from the user-facing text boundary above, not the word "cooldown."
- For stage 4 and above: `bottleneck_slice = None`. All five mandatory slices (including `cp.agt`) score ≥ 4. The gap between them is too small for the stage 1–4 bottleneck concept to guide action. There is no separate transition blocker for `cp.agt`: agency counts toward the overall minimum. The old runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: 6 months, unchanged.

**Internal Diagnostician output** (do not show to the user as written):

```
Stage: 3 (Systematic) → program phase: S2 "Agency" (recommended_stream: S3, internal code)
Skip: start at stage 3 (skip_to_stage=3, no need to start with S1)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
4→5 gate: cp.agt=3 (does not apply yet at stage 3)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE mastery stage at stage 3: "User-3 + Developer-1" (the label depends on the stage, §6.3)
Actual vs expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — recommend that the Tailor suggest getting started with creating in IWE (cp.cre 0→1)
valid_until: 2026-11-17
Gap to stage 4: strengthen cp.skl (Self-Development Methods, baseline 2→3)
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

The Navigator uses the bottleneck to set the quarterly focus. The goal is to raise the baseline for the cp bottleneck by one index point.

### 6.3 Tailor (MIM.SOP.001)

- The quarterly content focuses on the bottleneck among the four core cp slices: cp.rhy, cp.wld, cp.skl, and cp.int.
- When preparing for 4→5, `cp.agt < 4` generates a separate recommendation on agency. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel: the extent of autopilot use determines the content type.
- cp.int: for 3→4, expand potential through M4 in LR. For 4→5, continue on the advanced LR trajectory and build readiness for RR.

**The IWE mastery stage depends on the learner stage, not on a cp index.** Source of truth:

| Learner stage | IWE mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (concurrent, during transition) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintained) | 2 |
| 5 Proactive | **Developer-3** | 3+ (passed on to others) | 3 |

**Ladder principle:** at stages 1–2, people learn to use the environment. Managing it is the main axis. Stage 3 marks a shift: people reach User-3 and start Developer-1 at the same time. At stages 4–5, creating in the environment becomes the main axis (Developer-2 → Developer-3). Use remains at level 3+ in the background.

**What the Tailor shows in the personal guide** (the "IWE Mastery Stage" block):
- The name of the current mastery stage, based on the learner stage in the table above.
- Actual cp.iwe and cp.cre values as measured by the Diagnostician.
- The gap to expectations. If cp.iwe or cp.cre falls below the expected value, highlight what to improve.

**Tailor recommendation logic:**

1. If actual cp.iwe falls below the expected value for the stage, suggest content on mastering routines (Day Open, Day Close, Week Close, and routing).
2. If cp.cre = 0 at stage 3 or above, suggest content on basic environment customization (settings, first Pack sections, and extension files) as a way into the Developer-1 role.
3. If cp.cre falls below expectations at stages 4–5, suggest content on more advanced creation (Pack domains, MCP tools, and extensions).
4. If the profile meets or exceeds expectations, suggest content for the next stage or content that broadens the foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block a learner stage.** These axes guide recommendations. The dual RCS gate (§5.1) determines stages 1–4. Stage 5 also requires the full Proactive gate (§5.2) and assignment by a human mentor, regardless of whether RR has started.

### 6.4 Orchestrator

The Orchestrator sees the full cp profile and bh metrics (§12). Triggers for adjusting the day:
- A sharp deviation of bh.sys from the norm triggers a protective response to restore rhythm.
- A bh.stb signal (maximum gap) triggers a suggestion to resume with a mini-session.

---

## 7. Links to other formalizations

| Item | Link to RCS |
|------|-------------|
| **PD.FORM.088** (Potential) | Each cp slice uses the four-level model in §2 |
| **PD.FORM.080** (Matrix) | The two lines in §3.1 define the core cp slices. §7.1 defines the full 4→5 transition gate |
| **PD.FORM.087** (Trajectory) | cp.agt provides the gate mechanism for stage 5, Proactive |
| **PD.FORM.003** (Stages) | Stage narrative and overall program boundary: stage 4 completes basic LR; stage 5 completes advanced LR and establishes readiness for RR. Starting RR is a separate event |
| **PD.FORM.093** (Proactive Profile) | Characteristic metric gate and real-change gate for stage 5 and RR readiness |
| **PD.FORM.001** (Two Objects) | cp.wld/cp.int = worldview; cp.rhy/cp.skl/cp.iwe = mastery |
| **D.139, D.140, D.141** | Prerequisite distinctions (system, characteristic, role) |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs cp.auto) |

---

## 8. Current version limitations (known gaps)

1. **cp rubric calibration.** The baseline index rubrics need pilot validation, especially the boundaries at idx 3↔4 and 4↔5. Status: **pending v5** (pilots, summer 2026).
2. **cp.knw (Systemic Knowledge).** The rubrics provide a minimal domain-independent version. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the design of the Work Development program.
3. **cp.agt measurement.** `wp_created` lacks the `initiator` field. The MVP treats all wp_created events as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl without actual_hours data.** The field for actual time on wp_completed will be available after Activity Hub changes. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **No automatic TTL check for cp slices.** The Diagnostician checks the last assessment date manually. An automatic TTL trigger is pending.
6. **cp.auto / cp.exo are hard to distinguish.** In a real diagnostic conversation, the boundary between autopilot and Exoskeleton is unclear. The MVP uses the question "Can you explain it without saying 'AI suggested it'?" to distinguish them.
7. **Downstream calculations have not migrated to v5.0.1.** The current code still uses the previous cp confirmation and routing rules. The migration must separately cover `current_stage = NULL` until a full week of bh observations and fresh core cp data are available; the `activity_domain` source for practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` until the first confirmation. Until the separate migration and consumer verification are complete, this version remains a normative draft. It does not claim that automatic stage assignment and RR readiness under the new gate are implemented.

---

## 9. Roadmap

| Iteration | Scope | Status |
|----------|-------|--------|
| v0 | Structure, 7 cp slices, sets of four, stage rule | ✅ done (21 April) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, and M4 | ✅ done (21 April) |
| v2 | M3, IT, and A rubrics; Diagnostician measurement algorithm | ✅ done (4 May) |
| v3 | MVP bh model (5 characteristics): §12 and matrix of minimums. stage_config.py. Pilots | ✅ done (14 May) |
| v4 | Race Car Ontology (§1); 13 cp slices (§2 and §4); 7 bh characteristics (§12, including bh.stb and bh.scl); dual gate (§5); fixes K2/K4/Z2/Z4 | ✅ done (15 May) |
| v4.1 | bh.inv self_report source extension: 4 source values for slot_logged | ✅ done (15 May) |
| v4.2 | §6.1 added the CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, and the formula for cp_confirmed_stage + skip_to_stage + recommended_stream. Implementation: DP.ROLE.042 | ✅ done (16 May) |
| **v5.0** | Moved cp.iwe from mandatory to informational (§2, §5.1–5.4, §6.1, §6.3). Added IWE mastery stage names for two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Added mappings to learner stages as expectations for recommendations. The Tailor uses this two-dimensional IWE mastery map to recommend content. **Breaking change:** the mandatory core array for stages 1–4 shrank to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt became a conditional fifth slice for the 4→5 transition only. The downstream stage_evaluator was unaffected because it uses bh, not cp | ✅ done (17 May) |
| **v5.0.1 (for accounts with no stage journal entry)** | Aligned the overall program boundary with PD.FORM.003: stage 5 can complete the advanced LR trajectory and establish RR readiness, but does not start RR. A separate gate governs the 4→5 transition and prevents assignment of stage 5 through another route. Added PD.FORM.093 checks | Formalization ready (25 August); applies to accounts with no stage journal entry (§13.6) |
| **v5.0.2 (user-facing language)** | Set the presentation boundary for browser-based assessment: one question at a time, without `cp.*`, `bottleneck`, TTL, or table names. Rewrote rubrics in terms of observable behavior and explained reassessment without the word "cooldown." The new anchors may shift self-assessment scores compared with the earlier terse wording. The next validation must check comparability and recalibrate thresholds if needed | Formalization ready (26 September); formula and thresholds unchanged |
| **v6.0 (§13; header version from 31 October 2026)** | Combines the bh/cp catalog with four PD.FORM.093 characteristics into a single catalog of nine. Phase composition, as decided on 15 October 2026: five personal characteristics are included, four act as gates, environment capabilities are in phase 2, and three are auxiliary. The consistent-profile stage rule replaces the minimum | Formalization ready (13 September); in production calculation since 15 October 2026, `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: six questions, with `cp.agt` for everyone. This resolved the discrepancy with the 20 October 2026 decision in §2, §4, and §6.1. The actual survey uses plain language and follows the concept and kind registry. The stage-to-program-phase admission table replaces "stage N → stream S N." Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization ready; in the bot and service since 15 November 2026 |
| **v6.0.2 (15 November 2026)** | §6.1: for Worker qualification and above, give a program by qualification and a separate learner-role result. At stage 4, offer S3 or direct entry to Work Development after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization ready; implementation awaiting merge |
| **v6.0.3 (21 November 2026)** | §13.1: general measurement rules (bearer, "no data," reach, pack, and scale specification). §13.1.2: four distinct objects of agency instead of the 13 September consolidation, the person's share in the decision, and a cross-check against PD.FORM.113. §13.1.3: quality of evidence and conversation records. §13.2: explicit status for the sources of agency, maturity, systematicity, productivity, resource capacity, and stress resilience. Added discrepancy notes for `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ done (21 November) |
| **v6.0.4 (21 November 2026)** | Removed the characteristic count from the §13 heading. Added §13.1.7 and a Curiosity catalog row (named on 21 November 2026; excluded from stage calculation and the graduate profile by decisions on 20 and 21 November 2026). §13.1.5: scores 3–5 for environment capabilities use environment functions; the pair is the bearer. General rules: clarified the bearer and how the scale specification treats an accepted agent suggestion. Potential follows item 13 of the 20 November 2026 decision (§13.1, §13.7 item 2). Clarified the 4→5 gate (item 3). Code and thresholds unchanged | ✅ done (21 November) |
| **v6.1 (8 December 2026)** | Enabled §5.1 in production calculation. No stage assignment for Worker qualification and above. With no data, assign stage 1: the distinction between administrative start and current stage no longer applies. Do not notify the participant of the first assignment. §12.2: submitted tasks and tables in the learning system count toward practice days and methodical practice | |
| **v6.1-draft (31 October 2026)** | §5.1: two independent routes replaced the dual gate for stages 1–4 (activity and assessment; take the higher result). Do not lower the stage. A regression triggers a message once a week. Stage 5 is available only through assessment. New §13.3b, "Activity Route" (composure, agency, and clarity). A shadow run on 31 October 2026 covered 55 participants who consented. The code is behind a feature flag on an activity-hub branch. It has not merged into main and is not enabled | ⏳ awaiting activation |
| **v6.2 (20 December 2026)** | §6.1: score 5 on five main questions and two follow-up questions now describes the characteristic level, not reach. A follow-up scores at most 4. The survey version is recorded with the answer. The `cp.agt` "Collection Method" row in §4 now matches | |
| **Survey v6.3 (26 December 2026)** | §6.1: revised questions and answers after the website trial. A score of 3 on `cp.skl` means following an existing instruction. The calculation model and thresholds remain unchanged | |
| v5.1 | Domain-specific cp.knw rubrics; automatic TTL for cp slices; bh.scl with actual_hours; cp.agt with an initiator field | ⏳ pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage × Direction Matrix (two lines in §3.1, full 4→5 gate in §7.1)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — LR→RR Transition Profile: Characteristics and Real Change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (Worldview + Mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: defines the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — the third, broader formalization of agency (§13.1.2); cross-check deferred
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr) for qualification degrees. Family A refers to the earlier list of characteristics. See the cascade map in §13.7 item 8 for the update
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics from Activity Hub events provide an automatic signal for the Attestor. The signal does not replace the Diagnostician or create cp values. The result for stages 1–4 always requires the combination specified in §5.1.
>
> **Encoding:** `bh.` = behaviour (behavioral metrics from events). `cp.` = capacity (potential measured through the Diagnostician's rubrics). Old codes S/T/M/W/A map to bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Indicator |
|------|----------------|------|------|-----------|
| **bh.sys** | Systematicity | Mastery | mandatory | `self_dev_days_per_week` — average days per week in a rolling window |
| **bh.inv** | Time Investment | Mastery | mandatory | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | compensatory | `methodical_events_per_month` — method application events per month |
| **bh.awr** | Awareness | Worldview | primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Activity Scale | Mastery | informational | `scale_score` — work products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Type distinctions.** "Mandatory" means a zero blocks the stage. "Compensatory" means a low value does not block the stage if another value compensates for it. "Primary" means the highest weight on the worldview axis. "Gate" means an additional threshold in the stage calculation.

### 12.2 Indicators and rubrics

#### bh.sys — Systematicity

**Meaning:** regularity of self-development specifically. `git_commit`, `wp_created`, and `coding_time` are work activity and do not count.

**Window principle:** the window grows with the stage. Proactive uses a 24-week window to verify stability over time.

**Set of substantive events `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

Use this set to classify events by meaning. Count practice days separately under the rule below. Exclude day opening and closing markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) when counting confirmed learning and practice days. Count a substantive action on the same date if a separate confirmed event records it.

**Only source of `practice_day` for `bh.sys` and `bh.stb`:** a confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date once, regardless of the number of events. This implements D.146 and aligns with Event Model PD.FORM.095: a marker may accompany practice, but does not replace it.

| Index | Equivalent stage | Threshold, days/week | Window |
|-------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **6.7 days per week over 24 weeks gives a threshold of 161 practice days.** A 168-day window allows up to seven dates without practice.

#### bh.inv — Time Investment

**Sources (K4 fix):** only `slot_logged.hours` + `lesson_completed.duration_minutes/60`.

> **K4:** the calculation excludes `coding_time` (WakaTime) because it includes all repositories, including work repositories. Only dedicated learning events count. The thresholds account for the time these sources underreport.

**K4 uplift (15 May):** `slot_logged` accepts the following `payload.source` values:
- `active` — manual entry through `/slot N` after actual practice
- `self_report_backfill` — one-time onboarding entry of average time for a past period
- `self_report_daily` — answer to the Day Close prompt (if the day's slot is 0)
- `self_report_weekly` — answer to the Week Close prompt (catch-all)

All four sources count equally toward bh.inv. `coding_time` remains excluded because it measures ALL repositories without identifying learning. Self-reporting is acceptable because the person explicitly declares the time.

**bh.sys and bh.stb do NOT include self-reported events or ritual markers.** Count only confirmed domain activity under the `practice_day` rule above. Self-reporting confirms TIME, not regularity. Counting it toward regularity would inflate both metrics from a single input.

**Editing history:** UPDATE `payload.hours` on the existing event (overwrite, MVP). Corrective events for an immutable event log remain in the backlog if an audit trail becomes necessary.

| Index | Equivalent stage | Threshold, hours/week | Window |
|-------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Indicator:** count events over 30 days from `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. On 8 December 2026, the pilot decided to include submitted task answers and completed tables in the learning system. Count the submission, not its text.

| Index | Range |
|-------|-------|
| **0** | 0 |
| **1** | 1–3/month |
| **2** | 4–10/month |
| **3** | 11–25/month |
| **4** | 26–50/month |
| **5** | > 50/month |

#### bh.awr — Awareness (worldview score)

**Window:** 30 days (Z4, set explicitly in `AWR_WINDOW_DAYS = 30`).

**Indicator:** weighted sum of reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|-------|------------------|
| **0** | No reflections |
| **1** | Occasional reflections |
| **2** | Starts to see patterns. Uses systems language occasionally |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes roles and methods |
| **4** | Uses systems language clearly. Sees how they act within systems |
| **5** | Helps others develop a systems perspective |

#### bh.agn — Agency

**Indicator:** weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|-------|------------------|
| **0** | No self-initiated actions |
| **1** | 1–2 self-initiated actions per month |
| **2** | Several self-initiated actions, with at least one independent work product |
| **3** | About 50% of tasks stem from personal goals. 1–2 active work products |
| **4** | Several independent work products. Acts under uncertainty |
| **5** | Sets the agenda for their immediate circle |

**Discrepancy with §13.1.2 (21 November 2026).** Events do not identify the initiator (§12.5 item 1: all `wp_created` events count as self-initiated). The rubric therefore does not confirm initiative or the person's share in the decision. The current index measures the volume of work product and strategizing events. Level 5 describes reach (§13.1, general rule 3). Keep this rubric until a replacement follows the scale specification, after the initiator field is available and calibration is complete.

#### bh.scl — Activity Scale

**Indicator:** sum actual_hours from wp_completed over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl must measure actual time spent on work products (actual_hours from the wp_completed payload), not the budget declared at creation. When the event lacks `actual_hours`, use a fixed weight as an approximation. Adding the field is pending.

**Informational characteristic** — does not block a stage in the current MVP. The Navigator uses it to assess the activity scale of learners at stage 3 and above.

#### bh.stb — Stability

**Indicator:** the longest gap without a confirmed `practice_day`, in days, within the stage's measurement window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency (how many days out of seven). bh.stb measures the longest gap. Both matter: a high average with one three-week gap gives a high bh.sys but a low bh.stb.

**bh.stb normalization:**

| bh.stb index | Maximum gap | Equivalent stage |
|:---:|:---:|:---:|
| **5** | ≤ 1 day | Proactive |
| **4** | 2–3 days | Disciplined |
| **3** | 4–7 days | Systematic |
| **2** | 8–14 days | Practitioner |
| **1** | 15–30 days | Sporadic |
| **0** | > 30 days | — |

**STB_GATE** (minimum bh.stb for stage assignment): stage 2 ≥ 1, stage 3 ≥ 2, stage 4 ≥ 3, stage 5 ≥ 4.

### 12.3 Matrix of stage minimums

> **This matrix no longer determines stage assignments as of 15 October 2026.** The production calculation (`stage_evaluator`) determines the stage under §13.3 (`derive_stage_v6`). The system calculates the matrix below only for v5/v6 comparison (`evidence.v5_computed_for_comparison`) and as a fallback. Cumulative hours do not act as a hard gate. They guide recommendations until an indicator shows whether time tracking is connected. The model owner accepted this on 20 October 2026.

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

**Normalization: bh.sys / bh.inv** — use multiple windows and take the highest index whose threshold is met:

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
  total_hours — cumulative hours (slot_logged + lesson_completed only, K4).
  stb=bh.stb — stability index (max-gap).

  Gates in order:
  1. Mandatory: s==0 or t==0 → stage 1
  2. Matrix of minimums (above): all 5 bh indices ≥ minimums → bh candidate
  3. Cumulative hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment requires a full week of bh observations and a fresh profile of the five mandatory slices. It equals `min(recommended_stage, cp_floor)` (§5.1). A value of 5 means only `stage5_bh_gate_status = passed`. Stage 5 also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, `form093_real_change_gate_status = passed` (§5.2), and assignment by a human mentor. Without that assignment, the calculation returns at most 4. Check the actual start of RR separately.

### 12.3a Target rhythm by stage (Navigator)

The Navigator shows the practitioner this reference as the "target rhythm for stage N":

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Get started with practice |
| 2 Practitioner | 4 | Build regularity |
| 3 Systematic | 6 | Master methods |
| 4 Disciplined | 10 | Sustain the work |
| 5 Proactive | 10 | Meet the full norm |

These numbers are not bh.inv thresholds (see §12.2). They guide **practice rhythm** in notifications and guides. The bot includes the corresponding value in the stage transition notification.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **single source of truth** for Attestor norms. The implementation in `stage_config.py` is a technical mirror. Version v5.0.1 aligned the stage 4 norm with PD.FORM.001/.003 at 10 hours/week and 120 cumulative hours. The current runtime still uses the previous mirror of 8 hours/week and 96 hours. Until a separate code commit and regression check are complete, this remains a known migration gap. Do not assume that the runtime implements the new norm.

| Norm | Pack source | Code mirror |
|---|---|---|
| Calculation windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Cumulative hours (CUMULATIVE_HOURS_GATE) | §12.3 matrix, "Cumulative hours" row | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb block | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr, "Window: 30 days" | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| W_WEIGHTS / A_WEIGHTS weights | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** update the norm here first in a Pack commit, then mirror it in `stage_config.py` in a code commit that links to the Pack commit. Use the reverse order (code → Pack) only to mirror formula bug fixes, not to change values.

### 12.4 bh. ↔ cp. cross-check (§4)

| bh characteristic | cp slices for independent cross-check | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare frequency with the person's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time gives a reason to check rhythm and method mastery, but does not prove either |
| bh.met | cp.iwe + cp.knw | Compare the number of method-related events with how well the person manages IWE and what they know |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for checking worldview and thinking |
| bh.agn | cp.agt | Event volume and the self-reported share of self-initiated actions. Neither measures the person's share in the decision (§13.1.2, clarified on 21 November 2026). Follow up on discrepancies |
| bh.scl | cp.agt + cp.traj | The scale of work products provides evidence for questions about agency and trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person restores their rhythm |

No row in the table assigns a value from `bh → cp`. Agreement increases confidence. A material discrepancy leads to another question, an artifact audit, or an `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn without initiator.** `wp_created` lacks the `initiator` field. The MVP treats all wp_created events as self-initiated.
2. **WakaTime is excluded from bh.inv.** It includes all repositories. For accurate bh.inv, use slot_logged (four sources: active and self_report_*) and lesson_completed.
3. **rcs-collector does not implement bh.stb.** stage_evaluator.py does not query max_gap. This is a pending change.
4. **bh.scl without actual_hours.** A fixed weight stands in for actual time. The field is pending.
5. **No automatic TTL check for cp slices.** The Diagnostician checks manually. An automatic trigger is pending.
6. **The runtime does not implement the separate stage 5 gate.** Do not treat the current calculations as an implementation of §5.2 until a separate migration and regression check verify fail-closed behavior.

## 13. v6.0 model — consistent characteristic profile

> **Status:** `draft`, `implementation_status: partial`. Enabled since 15 October 2026: the formula in §13.3, with four characteristics acting as gates (§13.1). Enabled since 8 December 2026: the two-route rule in §5.1. Not enabled: environment capabilities (phase 2) and time spent on new activities as a stage condition (§13.3a). This model has its own version alongside §1–12 (v5.0.1). §1–12 apply to accounts with no stage journal entry (§13.6). Each rule lists its own status.

### 13.1 Characteristic catalog

The competency axis (`mastery`) includes the characteristics in the table below. It has included curiosity since 21 November 2026. The set is not a model invariant: the pilot can add or change characteristics. Each characteristic has aspects. An aspect clarifies a characteristic rather than introducing an independent counter. The rule is “one indicator, one home.”

| Characteristic | canonical_id | Definition (one line) | Type (personal/environmental) | Production calculation status |
|---|---|---|---|---|
| Composure | `sobrannost` | Keeps attention and work on the chosen focus and returns to it after a distraction, within a slot or over a day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | personal | in the profile; gates the stage |
| Agency | `agentnost` | Sets the direction of activity, makes decisions, and initiates changes with their consequences in mind | personal | in the profile; gates the stage |
| Worldview maturity | `zrelost` | Reflects how well a person has thought through their views of themselves, the world, and development, as shown by the grounds for their decisions | personal | in the profile; gates the stage |
| Systemicity | `sistemnost` | Examines and changes the objects of activity through system descriptions | personal | in the profile; gates the stage |
| Tool readiness | `osnashchennost` | Captures whether tools are available, fit for purpose, and operational | environmental | in the catalog; phase 2, no source yet |
| Clarity | `yasnost` | Integrates worldview and Systems Thinking into a working artifact rather than reciting terms | personal; gate in `PD.FORM.093` | in the profile; does not gate the stage (clarity bridge, decision of 15 October 2026) |
| Productivity | `produktivnost` | Measures the value produced per unit of time | personal; supporting in `PD.FORM.093` | in the catalog; excluded from the calculation |
| Resourcefulness | `resursnost` | Mobilizes available resources for the activity | personal; supporting in `PD.FORM.093` | in the catalog; excluded from the calculation |
| Curiosity | `lyuboznatelnost` | Shows a sustained drive to understand unfamiliar things, seek out new material, and ask questions without prompting. Treats the unfamiliar as something to explore, not a threat (option A in the scale specification, §11.1, selected on 20 November 2026; the pilot named it on 21 November 2026; §13.1.7) | personal | in the catalog; excluded from the stage calculation and the `PD.FORM.093` graduate profile; no source |
| Stress resilience | `stressoustoychivost` | Returns to a working state after an emotional disruption. For the measure and its limits, see `PD.FORM.093`, card 8, §3.2 (clarified on 21 November 2026; previously “withstands pressure without a breakdown in practice”) | personal; supporting in `PD.FORM.093` | in the catalog; excluded from the calculation |

**Status legend.** “In the profile” covers exactly five personal characteristics. “Gates the stage” means that the characteristic counts toward the stage minimum.

**Terminology clarification (updated on 31 October 2026).** “In the profile,” “gates the stage,” and “supporting” describe participation in **this model’s** stage calculation (§13.3). They form a separate axis. In the “Production calculation status” column, “gates the stage” means “counts toward the stage minimum.” It does not reuse the term “gate” from `PD.FORM.093`, where it refers to a composite condition for advancement to stage 5 (§5.4 of that document). The clarification of 21 November 2026 confirms that the condition applies to stage 5, not to the qualification degree, and that threshold values are a calibration matter. `PD.FORM.093` calls clarity a gate. In this model, clarity is in the profile but does not yet gate the stage (clarity bridge, decision of 15 October 2026). The column does not mix these statuses.

**Two meanings of “tool readiness.”** The platform state axis `belonging` (tiers T0–T4) has the same name. It describes what the system knows about the user and is not a characteristic. On 13 September 2026, the pilot rejected renaming the characteristic because the Composure practicum cohort had already heard the term at its kickoff that day. Context, not the name, distinguishes the two.

**Measurement structure (the quartet in FORM.088 §2).** Both the v5 catalog and this v6 section measure every characteristic with four elements: characteristic / indicator / value (current + baseline) / potential (best demonstrated value and the conditions under which it was demonstrated). The characteristic, indicator, and value stay unchanged (see §13.2). `PD.FORM.088` §2 defines potential: record it for the entity that exhibits it. Do not credit a result achieved by a pair to the person unless you can isolate their contribution to the decision. See §13.7, item 2, for how to record potential for each characteristic.

**General measurement rules (recorded on 21 November 2026).** These rules apply to all characteristics in the catalog. Each characteristic lists only its own specifics and references.
1. **Entity measured.** The learner stage measures the person: “They are like this even without tools.” Three tests determine which entity exhibits an attribute (criterion accepted on 20 November 2026). Remove the AI environment for the full measurement window. If the attribute persists, it belongs to the person. Keep the environment but replace the person. If the attribute persists, it belongs to the AI environment and the catalog captures it under tool readiness for the person–AI environment pair (§13.1.5). If the attribute disappears in both cases, it belongs to the pair. The development program builds an Iron Human (the person–AI environment pair, `PD.FORM.001`), while the stage tracks the person’s growth in the learner role. The Iron Human ladder is a separate draft (IWE mastery stages, §6.3). By default, an IWE event is a trace of the pair. Credit the person for their contribution to the decision. If you cannot isolate it, record the evidence against the pair and record “no data” for the person, not zero. The scale specification (Parts 6 and 10) also treats an agent suggestion accepted unchanged as “no data” about the person’s contribution. Do not count evidence twice. Assign each attribute to only one characteristic. Different attributes of the same episode, such as who chose the direction and on what grounds, can count toward different characteristics.
2. **“No data” ≠ a low value.** Zero events in 30 days means “no data.” The person retains their previous stage when there is no data.
3. **Reach ≠ level (scale model).** Reach describes the audience for an action or for passing on a method: oneself, one’s close circle, a community, or society. Indicators from older rubrics that describe only audience size, such as “sets the agenda for their close circle” or “I decide what others work on,” do not determine the characteristic level. Passing on a method can itself be evidence of mastery.
4. **Pack and scale specification.** The pack maintains the definitions, aspects, boundaries, the entity measured, and the actual status of each source. The scale specification covers levels 0–5, thresholds, and labeling procedures. Calibration and calculation are separate. The older rubrics (`cp.*`, `bh.*`, and the `PD.FORM.093` cards) stay in place until replacements from the scale specification are available. Each rubric notes where it differs from the definitions. Clarifications to the scales refer back to the scale specification.

**Profile membership and supporting characteristics.** The stage calculation (§13.3) does not treat all catalog characteristics alike. It does not account for curiosity at all (§13.1.7). **In the profile:** composure, agency, maturity, systemicity, and clarity. All five are personal characteristics. Four **gate** the stage by contributing to `min_lichn` and `v2`. Clarity is in the profile but does not gate the stage while the clarity bridge gives everyone the minimum. Tool readiness, an environmental characteristic, is in the catalog. It joins the profile in phase 2 once a source is available (§13.2). **Supporting:** productivity, resourcefulness, and stress resilience. The same read endpoint serves these and the profile characteristics (the dashboard contract, §13.7, item 4). The system tracks them like the others, but they **do not enter the `stage_v6` calculation** or block it through `dormant-no-source`. Two of the three, resourcefulness and stress resilience, currently have no source (§13.2). If all nine characteristics were mandatory, the formula would always be impossible to evaluate. That would be a valid reason not to introduce it.

**Profile membership by phase.** The initial production profile consists of five personal characteristics with sources: composure, agency, clarity, maturity, and systemicity. The decision of 15 October 2026 called them “mandatory.” Tool readiness joins once a source is available (§13.2). Test every membership change in a separate shadow run alongside the production calculation. Adding a characteristic can lower the stage. Example: [3,4,4,4,4] → 4; with a tool readiness score of 1, [1,3,4,4,4,4] → 3.

#### 13.1.1 Aspects of composure

> **Clarification of 17 November 2026 (hypothesis pending calibration: PD.FORM.145).** The categories “in an instance of work / over time / in the result” mix two criteria: scale (one instance of work or a series of them) and timing. The target model describes composure in windows (slot → day → week → month → quarter → year), with a level of 0–5 per window. The “before / during / after” phases apply to a slot. Consistently setting aside a slot for something new, regardless of its length, and resuming after interruptions remain aspects of composure for windows of a week or longer. The number of hours is a separate condition (§13.3a). Composure does not assess how a person organizes their state. That belongs to productive state (PD.FORM.038). The aspects below remain current until the calculation switches.

- **In a specific instance of work:** attentiveness, concentration, control over switching, and management of state and routine.
- **Over time:** systematicity, the overarching aspect that captures whether a practice is repeatable. Regularity, Rhythmicity, and resumption after interruptions clarify systematicity. They are not separate counters.
- **In the result** (aspect added on 13 September 2026): follows through, finishing what they start with an artifact rather than abandoning it halfway. This aspect uses the same behavioral signals as the aspects under “over time”: Time Accounting, time investment, and practice stability. It does not introduce a counter. **The boundary is structural, not technical** (see §13.1.6). This aspect belongs in the stage model on its own merits, regardless of the status of a related characteristic on another ladder. See §13.2 for the operational caveat about signals that partly overlap with a broken formula on another ladder. This section defines the concepts; §13.2 explains what the sources can support.

Boundaries: composure ≠ agency. Agency sets the direction; composure keeps work moving in that direction. Composure ≠ tool readiness. Composure concerns mastery in using the tools; tool readiness concerns whether the tools are in place.

#### 13.1.2 Aspects of agency

Sets goals independently, takes initiative, makes autonomous decisions, takes responsibility for them, corrects direction, and initiates changes of varying scope. Agency does not mean “doing everything yourself.” Deliberately adopting someone else’s goal or delegating to AI also shows agency. The criterion is who made the decision and on what grounds.

**Contribution to the decision (recorded on 21 November 2026).** The decisions of 20 November 2026 established who exhibits agency and how to credit a person’s contribution to a decision (§13.1, general rules, item 1). The agency scale specification (Part 6) counts the following as contributions: formulating the task or setting the direction, revising or adding to the agent’s suggestion, deliberately adopting another person’s goal and stating why, or delegating to AI and stating why. Assign a low value only when the choice is open: the agent asks what direction to take rather than suggesting one. The pilot decided how often to offer an open choice on 20 November 2026. Current sources do not substantiate initiative or responsibility for decisions separately. Do not assign them an event-based proxy. See the agency scale specification (Part 6) for levels, thresholds, and the labeling procedure. Calibration is separate.

**Four distinct objects (corrected on 21 November 2026).** The consolidation of 13 September 2026 incorrectly treated the first three as one. (1) The agency characteristic is this catalog entry and `CHR.K.001`. (2) `cp.agt` is the current diagnostic slice. It asks people to estimate the share of actions they initiate; it does not measure their contribution to decisions. (3) The Profiler’s `agency_idx` is a composite index of activity and regularity. It uses slot regularity, activity, learning, response to notifications, and tenure. It does not measure agency, but the `PD.FORM.093` graduate profile uses it under that name in its threshold. (4) `bh.agn` counts work product and Strategizing events over 30 days. The owner of the calculation needs to distinguish “no data” from a low value and decide whether to rename `agency_idx` or remove it from the graduate threshold. The owner of the related work received a requirement to distinguish where a suggestion originated from who made the decision in the event data. `MIM.M.004`, the delegation scale by qualification degree, measures something different: how responsibility is distributed on the external qualification ladder, not personal agency. It is now called “delegation” and is not in this catalog.

**Comparison with `PD.FORM.113` (21 November 2026; previously open).** `PD.FORM.113` describes a broad concept that combines desire, Opportunity, and responsibility, extends to humanity, and belongs to the “Elite” cluster. It does not enter the calculation. The desire to initiate and the willingness to take responsibility are aspects of this characteristic. “Opportunity,” meaning resources, mastery, and context, is not agency. Tools belong to tool readiness. The rest overlaps with other characteristics, whose definition owners review the boundaries. Community, society, and humanity are points on the reach axis, not levels of agency. Both documents distinguish “agency ≠ activity,” but `PD.FORM.113` §2 draws the line by scale, which this model treats as reach. This model draws it by the person’s contribution to the decision. The agency measure that currently acts as a gate is narrower: `PD.FORM.108` uses `cp.agt` at a threshold of ≥4 for entry into Work Development (RR).

#### 13.1.3 Aspects of worldview maturity

Holds considered, well-grounded, and consistent beliefs. Revises them in light of new evidence, connects them to activity, and reflects on their development. The number of Reflection events does not establish maturity. Sources are diagnostics for cross-checking and conversation traces, described below.

**What the scale measures (clarified on 21 November 2026, based on the decision of 20 November 2026 and the scale specification, Part 7).** It measures the quality of the grounds for decisions, not the content of a person’s worldview. The current `cp.wld` slice measures the phase of the worldview arc (`PD.FORM.080` §3). Those phases map to stages, so presenting the arc phase as maturity would derive the stage from itself. The source for maturity is conversation traces: decisions the person makes and the grounds they state. Follow the labeling procedure in the scale specification (Part 7, §7.7): export the data with the program, label it independently and blind, have a mentor review a sample, and run a monthly exercise without the agent. See §13.1, general rules, item 1, for grounds supplied by the agent.

Boundaries: agency asks who decided and whether they changed direction. Maturity looks at the quality of the stated grounds and how the person revises them. Systemicity looks at the description of the object that informs the decision. Do not count one episode twice as an event.

#### 13.1.4 Aspects of systemicity

Uses systems distinctions, builds models, works with relationships and levels, and accounts for dynamics and consequences. The central aspect is applying a system description to a decision: explaining the choice, identifying effects and constraints, and checking the consequences. Producing an analysis is not enough on its own.

#### 13.1.5 Aspects of tool readiness

Functional coverage, information resources, integration between tools, availability and reliability, and manageability. This characteristic describes the relationship between the performer and the environment. It concerns the conditions for activity, not an innate capability.

Boundary with agency and systemicity: the availability, fitness, and operability of tools → tool readiness; the ability to build tools and manage the environment → agency or systemicity; mastery in using the environment for work → composure.

Boundary with resourcefulness (§13.1.6): tool readiness = having the necessary tools, a passive state; resourcefulness = being able to mobilize them, an active quality.

**Tool readiness scale.**

| Score | Indicator |
|---|---|
| 1 | The person has no work environment of their own and uses only a bot or browser. |
| 2 | The environment is partial: it includes a browser-based Assistant or a connected digital twin, but no repository of the person’s own. |
| 3 | The person’s own environment covers the main work functions: Planning and tracking, knowledge and Memory, and an AI Assistant. Day Open and Day Close, or their equivalents, work. Example: the IWE template is installed and a browser version of the AI environment is available. |
| 4 | Everything at score 3. Tools are integrated and pass data without manual transfer. The environment is reliable, with no critical failures in a month, and receives updates. At least 50% of the methods in the lifestyle and work method catalog (LMS.M) that have a supporting tool in the environment are set up and working. Example: the current IWE template passes the installation check with no critical gaps. |
| 5 | Everything at score 4. At least 80% of those methods are set up and working. The environment supports configuring rules, agent roles, and Memory. It applies and retains these settings. |

Scores 3–5 describe what the environment does: coverage, integration, reliability, and manageability. The IWE template is an example, not a requirement. Assess any other environment with the same functions in the same way (wording of 21 November 2026). Tool readiness describes the person–AI environment pair, the Iron Human (§13.1, general rules, item 1). Count a method if it is set up and works in the environment, regardless of how often the person uses it. Frequency belongs to composure, as does mastery in using the environment. The account tier T0–T4 is not a source for this characteristic; it shares the name but measures something else (§13.1).

#### 13.1.6 Clarity, productivity, resourcefulness, and stress resilience

The catalog imports these as separate characteristics from `PD.FORM.093` (§3.2, “Cards for the Eight Characteristics”: clarity is card 1; productivity, resourcefulness, and stress resilience are cards 6–8). It does not merge them with existing characteristics. In particular, clarity is distinct from maturity and systemicity. It integrates both into a concrete result now, rather than assessing the grounds for a decision or the tool separately. The reference to “§2.6–2.9” in earlier records of the decision does not refer to `PD.FORM.093`.

Clarity gates the 4→5 transition in `PD.FORM.093` (summary table in §3.1 and composition rule in §5.4; baseline ≥4). Productivity, resourcefulness, and stress resilience are supporting characteristics. The baseline target is ≥3. A lower value requires an individual plan but does not block advancement.

**Production capacity is outside this catalog. The boundary is structural, not technical.** `PD.FORM.093` defines production capacity as a separate gate characteristic. It asks whether the person brings work to the point of producing an artifact at all. The 0–5 score reflects the number of completed instances of work, but the underlying distinction is between getting a result and not getting one. Productivity is a different axis: how much value the person produces per hour. The two use different measurement intervals and are not directly comparable. Production capacity gates the qualification degree (the external ladder, §13.4), not the RCS stage in this document. **The decision, clarified on 13 September 2026, excludes production capacity from the stage catalog because it belongs to another ladder, not because its formula is currently broken.** A collector bug causes `production_capacity_idx` to return 0 in production. That is a code defect, not a reason to draw the conceptual boundary. Fixing the bug does not move the characteristic from the qualification degree to this catalog.

Separately, the “in the result” aspect of composure (§13.1.1) **belongs in the stage model on its own merits**. Following through on what you start until you have an artifact is an aspect of composure. Its signals (`bh.inv`, `bh.met`) partly overlap with those of the broken production capacity formula. This does not make one an aspect of the other. The two have independent justifications and use overlapping but distinct data, which is acceptable across different ladders.

#### 13.1.7 Curiosity (added on 21 November 2026)

The pack uses the “Curiosity as a Baseline” marker (`PD.FORM.099`). The characteristic describes the person. For the person–AI environment pair, it is “not applicable” until a separate measure exists. The characteristic is in the catalog but does not enter the stage calculation. It is also outside the `PD.FORM.093` graduate profile, which retains eight characteristics. The proposal to increase the count from eight to nine was rejected (scale specification, §11.6, item 1). Boundaries: maturity and systemicity concern the quality of understanding and grounds for decisions; curiosity concerns the drive to understand. Abandoning work already taken on to pursue a new interest, or using “curiosity as avoidance,” concerns composure. Deciding to create a work product concerns agency. Interest in the moment is a state; curiosity is the usual level over 4–8 weeks. Do not count questions prompted entirely by a schedule or exercise. See the scale specification (Part 11) for the labeling unit, levels, and candidate sources. Thresholds and the source remain calibration decisions.

### 13.2 Sources and measurement integrity

Identify the source for every characteristic: automatically recorded event / diagnostic task / self-report questionnaire / no source. A norm without a source **does not activate** or feed recommendations (rule D4, unchanged). `PD.FORM.095` defines the event semantics for `bh.*`, including the distinction between behavioral and diagnostic events. This document only maps those events to aspects. It does not redefine them.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (events defined in `PD.FORM.095`). Time for new learning (`bh.inv`) is a separate condition under §13.3a and does not enter the composure measure. | active |
| Agency | `bh.agn` (event count, without an initiator attribute) + `cp.agt` (self-assessment) | Active as a technical source. It does not measure the person’s contribution to a decision (§13.1.2). The target source is conversation traces: tasks the person formulates, decisions about direction, and revisions to agent suggestions. See the scale specification for the labeling procedure (clarified on 21 November 2026). |
| Maturity | `cp.wld` (diagnostics) | Active with a caveat: the slice measures the phase of the worldview arc (`PD.FORM.080` §3), not the quality of the grounds for decisions (§13.1.3). The v6 calculation excludes `bh.awr`. The v5 calculation uses it for accounts without a stage log entry (§13.6), but it is not a maturity source (§13.1.3). The target source is conversation traces: decisions the person makes and the grounds they state. |
| Systemicity | `cp.int` (diagnostics, self-assessment) | Active with a caveat: the rubric requires analysis of real situations, but the diagnostic question asks for a self-assessment. `cp.knw` is an informational slice and does not enter the calculation (clarified on 21 November 2026). |
| Tool readiness | Self-report questionnaire (installation version and components, failures in the past month, tool integration). The target source collects the template version and installation check results automatically. | planned for phase 2; no calculation yet (verified on 15 October 2026) |
| Clarity | `clarity_idx` (automatic calculation, `PD.FORM.093`) | active |
| Productivity | Activity log over a 4–8 week window, partly self-reported | Active with a caveat: the Profiler counts the proportion of days with Day Open, not value (verified in code on 20 November 2026). The “golden hour” rubric in `PD.FORM.093` measures productive state management. For the two entities measured and their respective measures, see `PD.FORM.093`, card 6, §3.2 (clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production (decision of 17 July 2026). No current source measures mobilization, and the Profiler’s technical indicator does not substantiate it. `PD.FORM.062` mentions mobilization in one line but has no resourcefulness scale (clarified on 21 November 2026). The measure is mobilization (`PD.CHR.008` §2, scale 1–5). Access to tools belongs to tool readiness. The Profiler nevertheless uses the proportion of days with WakaTime, which does not measure mobilization. The 20 November 2026 decision records the finding, and the owners of the calculation and calibration received it (clarified on 21 November 2026). |
| Curiosity | — | No source. See the scale specification (Part 11) for candidates, including new topics and research topics that lead to work products. Thresholds are a calibration matter. |
| Stress resilience | Planned: recovery time (measure and related indicators in `PD.FORM.093`, card 8) | **`dormant-no-source`**. The code does not calculate it: `stress_resilience_idx` is always `None`. Do not substitute a value. |

**Production finding of 13 September 2026.** Resourcefulness and stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), have status `dormant-no-source` in `learning.characteristic_norm`. The dashboard (§13.5) must show “no data” for both rather than substitute scores.

**The “in the result” aspect of composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`. The collector does not populate `collected["work_products"]`. The `broken-zero` label applies to that specific qualification degree formula, not directly to the composure aspect. The aspect has a narrower calculation based on `bh.inv` and `bh.met`, both of which work as intended.

### 13.3 Stage: consistent profile

> **The Architecture Gate is mandatory before writing the first code** that implements this rule. The stage evaluator and the v5 matrix of minimums (§12.3) implement a system-level change to the stage assignment algorithm. Editing the pack formalization below does not require the gate. **The Architecture Gate passed on 14 October 2026. The rule has been in production since 15 October 2026** (`activity_hub/core/stage_v6.py::derive_stage_v6`, called by `stage_evaluator`). The decisions of 15 October 2026 established the initial set of mandatory characteristics. On 20 October 2026, the model owner accepted that the implementation meets §5.1 and that the `cp` part of §5.2 follows the stricter wording above. The code does not implement parts (ii) and (iii) of §5.2: the metric gate and confirmation of the reach of changes. This blocks the 4→5 transition for the first candidate until those parts are ready.

**Formula.** The profile is a vector of scores for its characteristics (§13.1), each an integer from 1 to 5. The formula below derives the stage from the characteristics that gate it. Four currently gate it: composure, agency, maturity, and systemicity. Clarity is in the profile but does not gate. The supporting characteristics (productivity, resourcefulness, and stress resilience) do not enter the formula. The dashboard shows them separately (§13.7, item 4). Sort the gating scores in ascending order: v1≤v2≤…≤vn. Currently n=4; it changes with profile membership. `min_lichn` is the minimum among the gating personal characteristics. Tool readiness is currently in neither v1..vn nor `min_lichn`. It is in the catalog for phase 2 and has no source yet. This revision does not change how it participates once it has a source. See §5.1 for the stage assignment procedure, including the two paths and stage 5. The decision of 31 October 2026 had not yet been merged into the code.

```
stage_v6 = min( v2 , min_lichn + 1 )
```

The formula is the same for any set of gating characteristics. It does not fix n, but its **value** depends on the set: adding or removing a gating characteristic can change the second-lowest score `v2` and `min_lichn`. The formula is total for profiles with at least two gating characteristics and monotone: increasing a score cannot lower the result. It does not cover `n < 2`. If the set ever shrinks below two, that case requires a separate decision.

Examples (four gating characteristics; clarity is in the profile but does not affect the result; examples with tool readiness return in phase 2):
- composure=3, agency=3, maturity=5, systemicity=5 → sorted [3,3,5,5] → `v2=3`, `min_lichn+1=4` → **stage_v6=3**
- composure=1, agency=5, maturity=5, systemicity=5 → [1,5,5,5] → `v2=5`, `min_lichn+1=2` → **stage_v6=2**
- composure=4, agency=4, maturity=4, systemicity=4 → [4,4,4,4] → `v2=4`, `min_lichn+1=5` → **stage_v6=4**
- composure=2, agency=4, maturity=4, systemicity=4 → [2,4,4,4] → `v2=4`, `min_lichn+1=3` → **stage_v6=3**

**Hypothesis for the composure requirement by window (17 November 2026, PD.FORM.145 §5; inactive until calibrated).** Stage 2 requires level ≥3 in the slot window; stage 3, in the day window; stage 4, in both the week and month windows; and stage 5, in the quarter window for two consecutive quarters. Stage 1 has no requirement. This is stricter than the formula above, which permits composure one point below the stage. Calibration determines how the two fit together. The formula above remains in effect.

**Consistency is a flag, not a blocker.** A spread of `vn−v1 ≥ 3` flags the profile as inconsistent. This is a diagnostic finding, not a separate stage. It lowers confidence, and the lowest-scoring characteristic becomes the growth priority, replacing the former bottleneck designation. An inconsistent profile does not lose its stage.

**Agency gate for 4→5.** Stage 5 (Proactive) also requires agency ≥4. At stages 1–4, agency participates like the other characteristics, with no separate threshold. With the current set, the formula already implies this requirement: `min_lichn ≥ 4` at stage 5. The explicit requirement stays in place in case the set changes.

**§13.3a Time for new learning and additional stage conditions.** The final stage is the minimum of independent calculations: the characteristic profile (formula above), time for new learning, and mastery of methods. Each calculation returns a stage from 1 to 5 or `null`. An unknown value for an enabled condition makes the final result `null`.

Time for new learning is the average weekly time spent on Self-Development. Count tracked slots, including self-reports at Day Close and Week Close, and completed lessons. Do not count programming for work.

| Stage | Requirement |
|---|---|
| 2 | ≥ 4 h/week over 4 weeks |
| 3 | ≥ 6 h/week over 8 weeks |
| 4 | ≥ 10 h/week over 12 weeks |
| 5 | ≥ 10 h/week over 24 weeks |

There are no cumulative hour thresholds. For now, use this condition as a recommendation and a question for the person. It does not enter the final minimum until the system can tell whether Time Accounting is connected, when it started, and whether records cover the full window. Without that signal, the system cannot distinguish “not tracked” from “zero hours.”

Mastery of the methods in the catalog does not enter the minimum until the minimum set of methods is approved.

**Missing data is a strict rule, not a confidence adjustment.** If a gating characteristic has no signal (`needs_refresh`; see §13.1 for the set), return `stage_v6 = null` until the data is available. Do not calculate a stage with lower confidence. Missing clarity does not make the stage `null` because clarity does not gate it. The v5 stage remains in effect (see `rcs_version`, §13.6). Do not fabricate values or mask the gap by reporting lower precision. The earlier wording about “lower confidence” in §13.6 applies to confidence in a stage **already assigned**, not to assigning a stage when data is missing for a gating characteristic.

**Partial profile when `stage_v6 = null`.** `stage_v6 = null` does not mean an empty dashboard profile. Show each profile characteristic separately with its value or an explicit `null` so the reader can see which characteristic has missing data. Show all three supporting characteristics regardless of `stage_v6` status. Withhold only the stage result, not the rest of the profile.

**Stress resilience is outside the profile by design.** It is already `dormant-no-source` (§13.2), which is why it is supporting (§13.1). If it gated the stage, `stage_v6` would always be `null` for everyone, making the formula unusable. The same argument applies to resourcefulness.

**R1 (implemented on 15 October 2026).** The new formula replaces `check_rcs_stage()` at implementation. It does not introduce a separate **user-facing** `stage_vnext` field that people can see and that persists as a second calculation alongside production for weeks. It also does not require a formal comparison on real profiles as a **separate decision gate before the switch**. After the Architecture Gate, v6 switches the algorithm atomically. The formula has been in production since 15 October 2026. v5 remains for accounts without an entry in the stage log (§13.6). Acceptance testing during the cascade catches discrepancies. There is no separate decision gate **before** the switch. This is a decision about the order of work and what users see, not a waiver of ordinary engineering checks. **Clarification:** running the new calculation in shadow or test mode on historical data **before** switching is standard engineering practice whenever a calculation changes. The decision rejects only `stage_vnext` as a separate, long-lived parallel path with its own decision gate.

**R2 (implemented on 14 October 2026 in `PD.FORM.093 §5.2`, card 4): narrow the regularity formula (`regularity_idx`) used by the 4→5 gate (§5.4).** **The original rationale incorrectly named `cp.skl` as the source of overlap. The regularity formula does not use that term. Composure, production capacity, and productivity use it (§5.2, cards 3, 5, and 6).** Regularity (§5.2, card 4) and composure (§5.2, card 3, `composure_idx`) use the same automatic composite input: weekly hours spent on Self-Development Methods (WakaTime/LMS) and regularity of slot planning (`day_open_completed`/`day_close_completed`). They differ mainly in their observation windows: composure uses a shorter window, and regularity explicitly uses 12 weeks. Regularity also includes a four-week streak of autonomous activity: `wp_created.initiator=self` with no external triggers. The decision narrowed regularity to elements that composure does not have: the 12-week window and the autonomous streak. It did not recalculate the 4→5 thresholds or merge the characteristics. **This redefines the concept, not just the formula.** In `PD.FORM.093`, regularity previously meant “the same as composure, with a longer window.” Under the revised formula it means “stability and autonomy over a longer period” and does not duplicate composure’s inputs. The threshold `≥4` and the §5.4 gate structure stay unchanged. `PD.FORM.093 §5.2` contains the formula change itself. This item records the decision and its corrected rationale for both documents.

### 13.3b Activity path (31 October 2026)

**The pilot decided this on 31 October 2026. The path went live on 8 December 2026. Set `STAGE_TWO_PATHS=0` to restore the previous calculation.** The activity path uses `stage = min(v2, min_lichn + 1)` (§13.3) on characteristics measured through behavior and working artifacts, without diagnostic slices. It includes **composure, agency, and clarity**. **Clarity is optional for now.** The clarity bridge gives everyone the minimum (§13.3 and `OPTIONAL` in the calculation), so the path uses composure and agency to calculate its stage. The current production calculation on main has four gating characteristics (§13.1). The dashboard shows clarity separately, and it does not enter the activity path minimum until the bridge is revised. Adding clarity to that minimum changes results and requires a shadow run. Maturity and systemicity manifest in the grounds for decisions and in system descriptions (§13.1), so they stay on the diagnostic path. The activity path does not assign stage 5 (§5.1, §5.2). The missing-data rule (§13.3) applies: if a characteristic on the path has no signal, the path returns `null` instead of calculating from partial data. Diagnostics then determine the stage. The pilot decides changes to the set, and a shadow run tests them alongside the production calculation (§13.6).

Switch the production calculation after a shadow run for all participants who consent. Compare results in a “stage before → stage after” table. The first production run does not send growth notifications. The Architecture Gate record `DRR-archgate-stage-monotonic-no-gate` covers the rationale and risks.

### 13.4 Three distinct ladders

The model calculates only the **stage** (§13.3, five possible values, in production since 15 October 2026, status `draft`, `implementation_status: partial`). It is distinct from:
- **Qualification degree** (eight degrees, from Learner to Revolutionary). The Methods Council decides based on the defense and results of the person’s activity. The learning system sends the confirmed degree to the platform. The [qualification system](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree) describes the procedure and its mapping to initial platform statuses. PD.FORM.105 describes the qualification characteristics.
- **Reach of changes** (a separate scale from 1 to 6, used as a gate for the 4→5 transition in `PD.FORM.093`).

Sources often confuse these ladders. Production capacity (§13.1.6) was one possible source of confusion: it gates a qualification degree, not a stage.

### 13.5 The attention → worldview → mastery → systems cascade

The cascade explains the progression. It does not formally map each column to a characteristic. The decision of 13 September 2026 removed the need to assign the mastery column to a characteristic. Read the cascade through the practicums: S0 “Rhythmicity” starts with attention. S1 “Composure” strengthens attention and introduces worldview. S2 “Agency” strengthens worldview and introduces mastery. S3 “Systemicity” strengthens mastery and introduces systems. Growth accumulates rather than switching from one focus to another. Nothing switches off along the way, and stage confirmation considers all characteristics together, not just one.

The distinction between a practicum’s name and its actual focus predates this model. S1 and S2 target `cp.wld` and `cp.skl`, respectively. The Composure practicum presentation on 13 September 2026 showed that this was a deliberate cumulative design, not an error.

### 13.6 Versioning and backward compatibility

- **Do not confuse the stage calculation version with the survey version.** In the self-assessment log, a field also named `rcs_version` stores the survey text version, not the stage calculation model (`v5.0`, `v6.2` from 20 December 2026, and `v6.3` from 26 December 2026; §6.1).
- `rcs_version`: `v5.0` (§1–12) and `v6` (this section; stage calculation in production since 15 October 2026) coexist. In the digital twin (`3_derived.3_4_qualification`), `rcs_version` explicitly identifies the stage version. `v6` comes from `learning.stage_transitions`. `v5` is the Profiler’s previous ladder for accounts without a log entry. The version bridge dates to 20 October 2026. Do **not** rewrite existing `cp_assessments` records. A v6 assessment is a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renames and consolidations** use only the `canonical_id`+`alias_name` layer. Examples include renaming the delegation scale (§13.1.2) and reversing the agency consolidation of 13 September 2026 on 21 November 2026. **Mechanism:** the decision of 13 September 2026 selected a separate physical satellite table, not a `registry-view`, to avoid ambiguity about the implementation. Do **not** add nullable fields to `learning.characteristic_norm`: that would still change the live table schema and require a backfill. Use a satellite table with `(catalog_version, canonical_id, alias_name, legacy_key)`. Minimum schema requirements before coding: the primary key `(catalog_version, canonical_id, alias_name)` identifies a row. Add a separate **`UNIQUE (catalog_version, alias_name)`** constraint so that each alias resolves to exactly one `canonical_id` per catalog version. The composite primary key alone does not prevent two rows from using the same alias with different canonical IDs. In the other direction, one `canonical_id` can have several `alias_name` values. For example, agency can have `cp.agt`, `agency_idx`, and `CHR.K.001`. Both constraints permit this. Records for a `catalog_version` are immutable after publication. A new consolidation creates a new version rather than rewriting history. Existing readers (`dt_calc.py`, `cp_assessment.py`) continue using the old keys until a separate switch decision. The satellite table adds a mapping without migrating the primary data. This is a backward-compatible **rollout**, not a guarantee of no schema changes. If implementation requires switching primary keys, uniqueness or foreign key constraints, or API contracts to canonical IDs, that is a separate, potentially breaking decision.
- Deterministic derivation pass: `cp_scores` + `bh` metrics → a v6 profile with a confidence field for each assigned characteristic. Confidence describes trust in a value that already exists, based on factors such as source freshness. If a gating characteristic has no signal, the separate, stricter rule in §13.3 applies: `stage_v6 = null`, not “low confidence.”
- Assignment of stages 1–4: two independent paths (§5.1, active since 8 December 2026). Diagnostics do not hold back assignment. The system does not assign a stage at the Worker qualification degree or above. Without data, it assigns stage 1. For stage 5, the §13.3 formula can return 5 if all four scores are high. The system can record it only with a `cp` stage of at least 5 and a fresh `cp.agt` score of 5. Under the decision of 20 October 2026, this currently requires scores of 5 on all five slices. “Only through diagnostics and the composite gate in §5.2” reflects the wording of §5.1 from 31 October 2026 and the acceptance of 20 October 2026. Only a human mentor assigns stage 5. The calculation and diagnostics indicate readiness. Neither main nor the branch implements parts (ii) and (iii) of the §5.2 gate. Profile inconsistency remains a flag (§13.3, “Consistency is a flag, not a blocker”).

### 13.7 Open items before implementation

1. Resourcefulness. Resuming calculation requires a verified source of observations about mobilization under the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). Source verification and calibration remain separate decisions.
1a. Stress resilience. Resuming calculation requires observations of recovery time after emotional disruption under the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). A GAD-7 anxiety questionnaire result can accompany the episode description. PD.FORM.093 §5.2, card 8, clarifies the measure and the open question about its source.
1b. **The derivation pass is not fully specified.** §13.3 and §13.6 define the formula and the confidence rule, but do not give consistent rules for combining raw signals into an integer from 1 to 5 for each profile characteristic with a source. The rules still need weights, freshness windows, and specific `needs_refresh` thresholds for each characteristic. The original tool readiness description (§13.1.5) was especially abstract: it gave qualitative aspects without a numeric scale. The missing rules do not prevent publishing this section as `draft`/`not_implemented`, but the cascade map must specify them before implementation. **Update of 15 October 2026:** §13.1.5 now includes a tool readiness scale. Composure, agency, and clarity require rules for converting values to the v6 scale before entering the calculation. Graduate profile values (`PD.FORM.093`, a different ladder) are candidates only.
2. Potential (§13.1, the FORM.088 quartet). `PD.FORM.088` §2 defines it as the best demonstrated value, together with the conditions of the demonstration, for the entity measured. The only open issue is how to record it for each catalog characteristic: fields, window, and conditions. This belongs in the scale specification and the calculation (clarified on 21 November 2026).
3. The cascade map, not this revision, covers full routing of artifacts for the update (bot, `activity-hub`, template rubric, guides, and practicums) and the migration strategy for existing v5 profiles to v6.
4. Unified characteristic dashboard: the cascade map specifies the read contract for practicums and guides so they do not read `cp`, `bh`, or `PD.FORM.093` directly. Implementation is separate.
5. Collect telemetry for aspects marked ⚠ in the v5→v6 mapping starting with the v6 release, not retroactively. Use aggregate proxies until separate events exist.
6. ~~`PD.FORM.093 §5.2`, card 4 (regularity formula, §13.3 R2): change the formula in a separate commit to that document, not in this revision.~~ — **Completed on 14 October 2026.** See R2 above.
7. Document maintenance — **complete.** The update raised `updated`, added the v6.0 entry (previously v6.0-draft) to the Roadmap (§9), added FORM.095, FORM.113, and FORM.143 to `related` and `source`, and updated the Pack Navigation Map (`PD.MAP.001`). **The header intentionally kept the working `version` unchanged until 31 October 2026** (first `v5.0.1`, then `v5.0.3`). The field identified the active calculation. Section 13 has been in production since 15 October 2026 (`implementation_status: partial`), so “§13 is not implemented” no longer applies. The header `version` moved to v6.0 on 31 October 2026. It moves to v6.1 when the two-path rule (§5.1) goes into production. This document has no separate table of contents or section index. The `##` and `###` headings provide navigation, so the table-of-contents item does not apply.
8. **Finding from implementation; requires a separate check.** `PD.FORM.143` (Actor normative profile notation (NORM.axis.state.chr)) and the draft `characteristics-by-state-draft.md` already use “nine families A–I.” Family A lists “eight `PD.FORM.093` characteristics: clarity, agency, composure, regularity, production capacity, and three supporting characteristics.” This is the old list. It treats regularity as a separate entry and production capacity as a characteristic on the same list rather than on a different ladder. It is not a competing catalog: families A–I concern qualification degrees and build on FORM.093. However, this revision and the formula change in `PD.FORM.093 §5.2` (R2, §13.3) make the wording for family A outdated. Updating it belongs in the cascade map, not this revision.

## 14. Working with AI by stage (moved from Addressing AI, PD.METHOD.024, on 11 December 2026)

### 14.1 Three modes of working with AI: learner → professor → team

As people advance through the stages of Personal Development (LR), they change not only how they interact with the model but also how they approach it. The three modes can coexist, but each takes priority at particular stages.

#### Learner mode (stages 1–2)

Use AI mainly for explanations, examples, and answers. The main goal is to gain knowledge you do not yet have.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** the illusion of understanding without real understanding (→ antipattern M-080). Getting an explanation can make you feel that you understand. Test it: can you explain it to someone else in your own words, without AI?

**How to develop:** after reading the AI explanation, close the window and write what you understand in your own words. Then check it against the response.

#### Professor mode (stages 3–4)

Use AI as an intellectual partner to test your hypotheses, find weaknesses in your reasoning, and consider more alternatives. Bring your own position and use AI to sharpen it.

**Interaction pattern:** “Here is my understanding of X. Find a weak point.” “I think that … What have I overlooked?” “What alternatives are available in this situation?”

**What changes from Learner mode:** you bring a position, not just a question. AI acts as a mirror and challenges your thinking rather than supplying knowledge.

**Risk:** accepting AI criticism without assessing it yourself. “If AI found a weak point, it must be there.” Treat AI criticism as a hypothesis, not a verdict. You make the final call.

#### Team mode (stages 4–5)

Use AI to help carry out real tasks and produce artifacts: code, writing, analysis, and structured material. Act as producer and editor. Set the direction, assess the result, and accept or reject each iteration.

**Interaction pattern:** “Write a first version of X following this logic,” “Revise section Y to account for Z,” “Suggest three phrasings and explain why each works.”

**What changes:** the focus is on producing an actual work product, not on discussing it. The cycle is assignment → result → assessment → revision → next assignment.

**Risk:** losing authorship. AI produces the work product, but you have not thought it through. Test the Exoskeleton boundary (→ LMS.M.018, Using AI as an Exoskeleton, PD.METHOD.091): “Can I explain the reasoning behind this result without saying ‘that is what AI did’?”

#### Summary of the three modes

| Mode | Stage | User’s position | AI role | Main risk |
|-------|---------|---------------------|---------|-------------------|
| Learner | 1–2 | Receives knowledge | Teacher or encyclopedia | Illusion of understanding (M-080) |
| Professor | 3–4 | Brings a position | Partner or critic | Treating AI criticism as fact |
| Team | 4–5 | Produces artifacts | Collaborator | Loss of authorship (M-077) |

You can use several modes in one session. Know which mode you are in at any given moment.

### 14.2 Relationship to Personal Development stages

Use the method from stage 2, when people start using AI tools regularly. At stage 1, introduce the basic distinction between an Exoskeleton and a prosthesis.

| Stage | Priority element of the method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | Distinction M-081 (actor versus observer) | From “threat or savior” → to a first concrete use |
| Practitioner (2) | Context + prompt + request triad (Addressing AI, PD.METHOD.024) and distinctions M-077/M-080 | From “I just ask” → to deliberate interaction |
| Systematic (3) | Professor mode (§14.1) and the model as a mirror (D.168) | From “get an answer” → to “check my thinking” |
| Disciplined (4) | Team mode (§14.1) and the Exoskeleton boundary (Using AI as an Exoskeleton, PD.METHOD.091) | From “interact with AI” → to “produce artifacts with AI” |
| Proactive (5) | All elements and passing the culture on to others | “Deliberate, systematic work” and explaining the method to others |

**Key transition 2→3:** Professor mode appears. You approach AI with a position, not just a question. This is an observable sign of growth.

**Key transition 3→4:** you maintain the Exoskeleton boundary in Team mode. You produce real artifacts without giving up authorship.

**Meme M-081: “AI is either a threat or a savior”** (formerly in the PD.METHOD.024 antipattern table). Move beyond it by treating AI as a tool in the environment, not an actor (former §5, now distinction D.207), and by using Team mode to take the position of an actor rather than an observer.

> 16 December 2026 — The Exoskeleton boundary references changed from EM.METHOD.009 to PD.METHOD.091.
> 17 December 2026 — The author approved the text.
> 26 December 2026 — Only a human mentor assigns stage 5. The Assessor determines readiness. §5.1, the calculation in §5.2, §13.6, and related passages now follow the decision of 23 December 2026.
