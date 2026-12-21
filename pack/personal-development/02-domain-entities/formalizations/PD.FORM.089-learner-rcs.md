---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Learner RCS: race car ontology (Pilot + IWE machine), four Personal Development Program nodes (Thinking Mastery, Self-Development Mastery, IWE Management, IWE Creation), seven Attestor bh characteristics (bh.sys/inv/met/awr/agn/scl/stb), and 13 Diagnostician cp slices (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  The platform assigns five stages to people in the Learner role. The two-path calculation has been in use since 8 December 2026. Under the procedure adopted on 18 December 2026 and now being prepared for rollout, the Assessor automatically assigns stages 1–4 based on verifiable requirements and gives self-assessment recommendations.
  The Diagnostician uses a checklist-based survey. The Mentor assigns the stage independently. Stage 5, which marks advanced completion of the Personal Development Program and readiness for the Professional Development Program, also requires a Proactive metric profile and confirmed real change under FORM.093.
  The two IWE Mastery axes, cp.iwe and cp.cre, guide recommendations and do not block stage assignment. Formalism: FPF A.19 U.CharacteristicSpace. §13 (v6.0, implementation_status: partial): unified catalog of characteristics (bh/cp plus four from FORM.093, and curiosity since 21 November 2026) and the "consistent profile" stage rule. The formula has been in production since 15 October 2026. v5 still applies to accounts with no stage log entry (§13.6).'
created: 2026-04-21
valid_from: 2026-04-21
updated: 2026-12-20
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

RCS uses four terms to answer different questions about the Creator. Without this Distinction, the terms may seem interchangeable. They are not.

| Question | Term | Example |
|--------|--------|--------|
| **What does the Creator consist of?** | **Node** | Organism, Repositories, Agents |
| **In which direction does the Creator grow?** | **Axis** | Worldview / Mastery (Pilot); Database / Program (IWE machine) |
| **What does the machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — seven Attestor metrics |
| **How does the Diagnostician assess potential in a conversation?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — 13 Diagnostician slices |

A node is a physical object. An axis is a direction of growth. A bh characteristic is a continuously calculated behavior score based on events. A cp slice is a point-in-time Assessment of potential using a rubric. The four concepts answer four different questions.

### Race car ontology

For diagnostics, the **Race Car** analogy describes the person and IWE as a single System: the Pilot (the biological human) plus the IWE machine (IWE). Creator is a Role the person holds, not the combined bearer of that Role. Different evidence shows how the Pilot, the IWE machine, and their working relationship develop:

| Object | How it develops | Who develops it |
|--------|-----------------|---------------|
| **Pilot** | Trains to develop Worldview and Mastery | The person, through the Personal Development Program |
| **IWE machine** | Takes shape as the person adds to the Pack, Environment, and Agents | The person, while designing IWE |
| **Race Car** | Gets a trial run as the Pilot and the IWE machine learn to work together | The person and IWE, through Practice on real projects |

**Developing the operational Projection of the person ↔ IWE relationship** = developing the Pilot + creating IWE + verifying what they can do together.

### Pilot nodes

```
Person (Pilot):
  Organism                         — body, rhythm, energy
  Personality:
    Thinking Mastery               — view of the world, systems distinctions ← Personal Development Program
    Applied Mastery:
      Self-Development Mastery     — Learner role, M001–M008 ← Personal Development Program
      IWE Management Mastery       — ORZ rituals, Exocortex, Agents ← Personal Development Program (cp.iwe)
      IWE Creation Mastery         — Pack design, new Methods, MCP tools ← Personal Development Program (cp.cre)
      Professional Methods         — methods of the Domain (outside the Personal Development Program)
      Other forms of Applied Mastery — sports, languages, crafts, etc. (outside the Personal Development Program)
```

> **The Personal Development Program develops four nodes:** Thinking Mastery, Self-Development Mastery, IWE Management Mastery (cp.iwe), and IWE Creation Mastery (cp.cre).
>
> IWE Management and IWE Creation are **two independent axes of Environment Mastery**. They develop in parallel. A person can be User-3 (a confident user) and Developer-0 (has not started creating) at the same time, or User-3 + Developer-1 (a confident user and a beginning creator). Both axes **guide recommendations**. The Tailor uses them to select content and make recommendations, but they do not block Learner stage assignment (see §5).

### IWE machine nodes

```
IWE (IWE machine):
  Repositories (Database)         — Pack and DS files: formalized Knowledge
  Environment (Program)           — VS Code, Git, Hooks, Configurations, Protocols
  Agents                          — models + settings + MCP tools
```

### Growth axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Pilot** | theory → **Worldview** | How the Pilot sees themselves, the world, and Roles |
| **Pilot** | Methods → **Mastery** | What the Pilot can do reliably |
| **IWE machine** | information → **Database** | The body of formalized Knowledge |
| **IWE machine** | tools → **Program** | The Environment, Scripts, and agent Skills |

### Control loop (stage determination)

On 31 October 2026, the pilot approved **two independent paths** for assigning stages 1–4 (`DRR-archgate-stage-monotonic-no-gate`): an activity calculation by the Attestor and a diagnostic Assessment by the Diagnostician. The platform assigns the higher value. Diagnostics can raise a stage but cannot hold it back. The platform does not automatically lower a stage. The production calculation continued to use the v5 dual gate until the new rule took effect.

```
bh characteristics (Attestor, automatic) → activity path   → stage
cp slices (Diagnostician, on request)    → diagnostic path → stage   (result = higher value)
```

1. The Attestor calculates the stage based on activity (§13.3b), using Activity Hub events and Work Products.
2. The Diagnostician asks up to five questions, assesses potential using the cp slices, and assigns a stage through the diagnostic path (§5.1).
3. Only diagnostics and the composite gate can assign stage 5 (§5.2). The activity calculation cannot assign it.
4. The Attestor detects regression and notifies the participant without changing the stage (§5.1).

**What changed and why.** Before the decision on 31 October 2026, the model required a dual gate: the result was the lower of the activity and diagnostic stages. The production calculation used that rule until 8 December 2026. The gate kept people from gaining a stage on frequency alone, but it also held back people who were making progress without notifying them. A diagnostic Assessment can go stale before it captures a person's progress. In one case, from 16 to 30 October 2026, the participant did not receive a notice that their stage was held back. The activity calculation measures the frequency and volume of behavior. The diagnostic Assessment measures potential. Either path can now raise the stage independently, but only the diagnostic path can qualify a person for stage 5.

### Two measurement tools

| Tool | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Continuously, with weekly evaluations | SQL queries on Activity Hub, §12 | Behavior: frequency, volume, and regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when determining the stage | Up to five questions, rubrics from §4, and an Artifact Audit | Potential: depth of Understanding and quality of ORZ practice |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe the Learner stages (1 Sporadic → 5 Proactive) as a single sequence of narrative states. When assessing a person, two Diagnosticians can assign different stages. The decision "stage = N" is not reproducible.

**Solution.** Use a **multidimensional Profile** based on the FPF A.19 `U.CharacteristicSpace` formalism. Separate the automatic bh metrics (Attestor) from the diagnostic cp slices (Diagnostician). Calculate the stage from the Profile using an explicit rule (§5).

**Three effects:**
1. **Diagnostics are reproducible.** The algorithm takes the bh signal, applies the cp rubrics, and produces a stage and a bottleneck.
2. **The weak point is visible.** The bottleneck sets the focus for the quarter.
3. **The RCS part of the composite Disciplined → Proactive gate** consists of stage 4 under §5.1 and the cp requirements in §5.2. Two checks from PD.FORM.093 complete the gate for stage 5 (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician Assessment)

> **Principle.** Each cp slice assesses a specific Creator node using a 1–5 rubric. A slice is not a node: a node is a physical object, and a slice is a tool for measuring potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl`, and `cp.int` are valid for **six months**. They must be current to confirm the current stage or raise it. On 20 October 2026, the pilot added `cp.agt` to the minimum requirements for all stages (§5.1). An expired core Profile makes the current Assessment indeterminate and requires reassessment. It does not erase the stage the person has already attained.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Practice Rhythm | Regularity of Practice: frequency, rhythm, and recovery after a lapse | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of a systems perspective (the Worldview Arc in FORM.080 §3) | Thinking Mastery | **mandatory** |
| **cp.skl** | Self-Development Mastery | Depth and automaticity in applying M001–M008 | Self-Development Mastery | **mandatory** |
| **cp.iwe** | IWE Management | ORZ rituals, Pack/DS structures, IWE Knowledge Routing, Week/Month Close | IWE Management Mastery | informational (recommendation axis) |
| **cp.int** | Systems Thinking | Use of Distinctions: Role, System, boundary, and emergence | Thinking Mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioral gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE Creation | Pack design, MCP tools, and Protocol extensions | IWE Creation Mastery | informational (recommendation axis) |
| **cp.knw** | Systems Knowledge | Mastery of SoTA Methods in the Domain | Professional Methods | informational |
| **cp.env** | Environment and Surroundings | Deliberate management of the physical and digital Environment | Environment (IWE.Environment) | informational |
| **cp.auto** | Autopilot | Depth of use of AI Agents as Autopilot | Agents (IWE.Agents) | informational |
| **cp.exo** | Exoskeleton | Use of IWE to augment thinking rather than replace it | Environment + Agents | informational |
| **cp.cult** | Culture and Transfer | Passing on Methods and Worldview to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and Reflection | Deliberate management of one's Development Trajectory | Personality (Reflection) | informational |

**Mandatory for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, cp.agt (Agency is part of the minimum for all stages since 20 October 2026).
**Informational (part of the Profile, not blocking):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj.

> **v5.0 decision (17 May 2026):** The decision changed cp.iwe and cp.cre, the two independent IWE Mastery axes, from mandatory to informational. The five Learner stages describe maturity, while IWE Mastery uses two axes with three named stages each: User 1–3 and Developer 1–3. These are different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **recommendation axes** when selecting content (see §6.3). Under that decision, the core Profile `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` limited stages 1–4, while `cp.agt` could block only the 4→5 transition. *(The pilot superseded this rule on 20 October 2026: `cp.agt` is part of the minimum at all stages, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice has four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | A property of the person as a System, selected as a focus of attention |
| **Indicator** | The selected scale and unit of measurement |
| **Value** | Two numbers: **current** (a snapshot) and **baseline** (a stable level, smoothed over 4–8 weeks) |
| **Potential** | The best demonstrated value and the conditions under which the person demonstrated it. The record follows the bearer (pilot decision on 20 November 2026, item 13; `PD.FORM.088` §2) |

**Rule for formulating goals:** Any goal in the Personal Development Program that uses a slice must name what needs to change:
- "Raise the **baseline** of cp.rhy from N to M over a quarter" → cp.skl/cp.iwe (Methods)
- "Increase the **potential** of cp.int from N to M over a year" → cp.wld/cp.int (foundational development)

Reject goals based on the current value alone. They react to noise (PD.FORM.088 §2.1).

---

## 4. cp slice definitions

> **MVP Constraint:** The specific scales and thresholds are drafts. The next Iteration provides the final version, with all test tasks and the measurement algorithm (§9 Roadmap).

### cp.rhy — Practice Rhythm

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development Practice: rhythm, frequency, and recovery |
| Indicator | Average Practice days per week (rolling 4–8 weeks) + longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | Rolling average over 4–8 weeks |
| Potential | Daily Practice as a way of life, with a maximum gap of one day |

**Rubrics for baseline indexes 1–5.**

| Index | Days/week | Operational signs of the baseline |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Sporadic bursts. No weekly pattern. Lapses last months. Recovery takes at least a month |
| **2** | ~3 | Tries to practice regularly. Has at least 1–2 fixed slots per week. Lapses and recovery each take 2–3 weeks |
| **3** | ~5 | Stable weekly rhythm. Lapses are short (≤2 weeks), and recovery takes ≤1 week. Practice is a habit rather than an act of willpower |
| **4** | ~6 | High regularity. Rare lapses (≤7 days). The rhythm adapts to disruptions such as travel or urgent work without breaking down |
| **5** | ~6.7+ | Daily Practice as a way of life. Misses at most 1–2 days per month. Can help someone else establish a rhythm |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of a systems Worldview |
| Indicator | Phase of the Worldview Arc (FORM.080 §3), index 1–5 |
| Value (current) | Current Phase based on answers in the conversation |
| Value (baseline) | Phase consistently evident in Artifacts for at least four weeks |
| Potential | 5 (systems Worldview + Agency) |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Explains Problems through external circumstances. Does not use the language of Systems or Methods. Artifacts are absent or merely record events |
| **2** | Recognizes internal resources: attention, energy, and rhythm. Distinguishes a state from a task. Says things like "I am focused," "I am not focused," or "I did not have the energy" |
| **3** | Notices the influence of the Environment: people, memes, and space. Says things like "My surroundings pull me in that direction" or "That influenced me." Artifacts record the influence of the Environment |
| **4** | Describes tasks in terms of Roles, boundaries, and Interfaces. Distinguishes "I" from "my role." Says things like "I, as [role]" or "the system's promise." Artifacts include systems analyses of situations |
| **5** | Integrates a systems Worldview with Agency. Creates forms of cultural practice. Says things like "we as a system." Artifacts include mentoring, publications, and initiatives |

**Mismatch with §13.1.3 (21 November 2026).** The rubric describes what a person sees in the world at each Phase of the Worldview Arc. The maturity definition concerns the quality of the grounds for decisions. Index 4 ("roles, boundaries, interfaces") describes Systems Thinking (`cp.int`). Index 5 includes Agency and scope ("mentoring, publications"). The rubric remains in effect until its replacement under the scale specification, Part 7. The owner of the related work handles the diagnostic question.

### cp.skl — Self-Development Mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity in applying Methods M001–M008 |
| Indicator | Level of Method Mastery: knows the Methods / applies them occasionally / applies them systematically / teaches others |
| Value (current) | Methods in use this week |
| Value (baseline) | Methods integrated into Practice through at least six weeks of use |
| Potential | Uses all Personal Development Program Methods automatically as part of a way of life and can pass them on |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Knows none of the Personal Development Program Methods (M001–M008), or knows them only in theory. Works by intuition and habit. Does not track time, use slots, or practice Day Open/Close |
| **2** | Knows 2–3 Methods from the Personal Development Program. Uses Pomodoro timers or Day Open/Close occasionally. Keeps a rhythm for 2–3 weeks, then lapses. Recovery takes several weeks |
| **3** | Applies 4–6 Personal Development Program Methods consistently. Uses Pomodoro timers or slots out of habit. Practices Day Open/Close regularly. Recovers from a lapse in ≤1 week |
| **4** | Applies the full M001–M008 stack automatically. Uses the Methods in a daily routine without reminders. Understands when the Methods do and do not apply |
| **5** | Treats Personal Development Program Methods as a way of life. Adapts them to their context. Can pass on a Method and help someone else master it |

**What the slice measures (21 November 2026).** The slice measures the means: the depth and automaticity of Method use. The Overall Growth Scale measures the result: changes in the characteristics themselves (scale specification, Part 10). They measure different aspects of the Self-Development Mastery node (`01B` D.152). Neither replaces the other: applying a Method is not the same as achieving growth. The rubric includes signs from other scales. "Recovery after a lapse in ≤1 week" (indexes 2–3) reflects resilience under stress. "Regular Day Open/Close" reflects composure and regularity. Being able to pass on a Method (index 5) can demonstrate Mastery of the Method, but the size of the audience measures scope (§13.1, general rule 3).

### cp.iwe — IWE Management

| Element | Value |
|---------|----------|
| Characteristic | Mastery of the work Environment: ORZ rituals, Pack/DS structures, IWE Knowledge Routing, Memory management, and agent Configuration |
| Indicator | Exocortex maturity: share of tasks that use ORZ, presence of Pack/DS, and Week/Month Close activity |
| Value (current) | Percentage of tasks that use ORZ this week |
| Value (baseline) | Stable share plus mature Artifacts (Work Product contexts, Knowledge Capture records, Week/Month Close) |
| Potential | Uses ORZ for 100% of significant tasks and has complete IWE Infrastructure |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. Has no Exocortex, though a bot may serve as a channel. Artifacts are sporadic and disconnected. Has no Work Product contexts |
| **2** | Uses Open/Close occasionally (for <30% of significant tasks). Starts a Pack or DS structure but fills in little of it. Has 1–2 Work Product contexts. Uses Day Open/Close irregularly. Does not use Week Close |
| **3** | Uses ORZ for >60% of significant tasks. Uses Day Open/Close regularly. Structures Pack and DS using Templates. Has at least five Work Product contexts. Uses Week Close regularly. Updates Memory files |
| **4** | Uses ORZ as the norm (>90%). Follows Protocols automatically. Maintains a mature Exocortex: a Pack with at least 10 formalizations and a DS with clear routing. Treats Month Close as a ritual with an explicit feedback loop. Uses subagents |
| **5** | Uses ORZ for 100% of significant tasks. Documents custom Protocol extensions for others. Passes on the Method. Maintains a complete Exocortex Infrastructure: Pack, DS, FMT Templates, and a staging channel |

**The Learner stage determines the IWE Mastery stage name, not the cp index.**

The cp.iwe index (1–5) measures **actual** Mastery of Environment management using the operational signs above. The stage name ("User-1," "Developer-2," and so on) is **the expected name at each Learner stage** and applies to both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Quick reference (see §6.3 for the full table and logic):

| Learner stage | IWE Mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both at once, at the transition point) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** **This section and §6.3** define the stage names. In the implementation, `iwe-stage-controller.py` and `render-pilot-guides.py` import the shared Module `DS-autonomous-agents/scripts/iwe_stage_names.py`. **The Learner stage determines the stage name. The name does not come from the cp.iwe index.**

> **The link to the Learner stage guides recommendations.** At Learner stage 3 (Systematic), the expected Profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving Environment management. The cp.iwe axis guides recommendations and **does not block** the stage.

### cp.int — Systems Thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to take a systems perspective and analyze situations as Systems |
| Indicator | Use of Distinctions (Role, System, boundary, emergence, activity) when analyzing real situations |
| Value (current) | Number of Distinctions the person applies to tasks this week |
| Value (baseline) | Distinctions the person applies consistently |
| Potential | Integrative complexity and the scale of tasks the person can keep in view |

**Rubrics for baseline indexes 1–5.** Assess this slice through analysis of real situations, not a quiz.

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not apply Distinctions. Uses everyday language and explains Problems through narratives. Confuses a System with a group of people and a Role with a job title |
| **2** | Applies 1–2 basic Distinctions (System vs. process, Method vs. tool). Makes frequent errors. Cannot apply the Distinctions in an unfamiliar Domain |
| **3** | Consistently applies 5–7 Distinctions in familiar contexts. Identifies Roles, boundaries, and Interfaces. Needs an example in a new context |
| **4** | Applies at least 10 Distinctions in new situations without an example. Identifies non-obvious Systems independently. Gives constructive feedback on other people's analyses |
| **5** | Integrates Systems Thinking into Practice. Creates new Distinctions. Handles large-scale Systems. Passes on the Method by teaching others how to analyze Systems |

**Caveat (21 November 2026).** The diagnostic question for this slice asks for self-assessment, although the rubric requires analysis of real situations. At index 5, passing on a Method can demonstrate Mastery of it, but the size of the audience measures scope (§13.1, general rule 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate Changes and act autonomously |
| Indicator | Share of self-initiated actions versus reactive actions (tasks assigned by others) |
| Value (current) | Percentage for the week |
| Value (baseline) | Stable share plus projects the person initiates themselves |
| Potential | At least 80% self-initiated actions (Proactive, FORM.087) |
| Collection Method (current) | Self-assessment through diagnostic question 5 (the `/diagnose` Skill and the bot use the same question). As of survey v6.2, answer 5 is "I initiate almost all of my tasks (more than 80%)." The former answer, "I decide what other people work on," described scope rather than Agency (§13.1, general rule 3). The follow-up question asks the person to assess whether they take responsibility for outcomes. Its answer replaces the slice value, with a cap of 4 (§6.1, phase 2). Answer 5 is "I always take responsibility and fix the consequences myself." The former answer, "I set the bar for others," also described scope. This Collection Method was added on 21 November 2026 and updated on 20 December 2026 |
| Criterion for a self-initiated action (target) | The person's share in making the decision, as defined in §13.1.2. Neither the current question nor the events capture this criterion. The slice measures the self-reported share of actions and does not verify the person's share in making decisions |

**Agency as a minimum requirement.** On 20 October 2026, `cp.agt` joined the five mandatory slices for all stages (§5.1, §5.2). The diagnostic path cannot calculate a stage without a current `cp.agt` Assessment. Stage 5 requires a score of 5. The slice does not lower a stored `attained_stage`.

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Puts off decisions while waiting for permission or for someone else to act. Says things like "They told me to" or "When will I be allowed to?" |
| **2** | Has 1–2 personal intentions and initiates small Changes. Most tasks come from others. Makes decisions slowly and often asks for approval |
| **3** | Pursues about half of their tasks in support of their own goals. Maintains one focus of their own for several weeks; a project is not required. Makes decisions in familiar contexts without asking for confirmation. Needs an example in unfamiliar contexts |
| **4** | Initiates >60% of actions. Has several independent projects. Acts under uncertainty: runs an experiment, reviews the results, and adjusts |
| **5** | Initiates >80% of actions. Shapes the agenda for their immediate circle. Initiates Changes in Systems without formal authority. Creates conditions that help others become Proactive |

> **Pilot decision on 29 October 2026:** The pilot set the criterion for index 3 as maintaining one focus of the person's own for several weeks, with or without a project. The former wording, "maintains one active personal project," made the criterion impossible to meet in contexts that did not require a project.

### cp.cre — IWE Creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to IWE Infrastructure (Pack, tools, and Protocols) |
| Indicator | Level of original contribution, from using ready-made components to creating new ones for others |
| Value (baseline) | Consistent patterns for creating IWE Components |
| Potential | Creates Templates and tools that others use |

> **Recommendation axis.** cp.cre is informational and does not block the Learner stage. Safe modification of a personal IWE begins on the first day of S1: the participant creates their own note, a named browser conversation, and rules for linking both to an external project. From stage 3 onward, the participant systematically creates structures, Pack sections, and automations. After separately starting the Professional Development Program, the participant can deepen this Mastery in work environments. The Tailor uses cp.cre to recommend when to move from using the Environment to deliberately reshaping it.

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Uses only ready-made IWE Templates without changes. Does not create Pack sections |
| **2** | Makes minor customizations, such as changing settings or renaming files. Starts a Pack structure from a Template |
| **3** | Creates their own Pack sections (`02-domain-entities`). Uses basic MCP tools. Extends Protocols through `extensions/` |
| **4** | Designs Pack Domains from scratch. Writes MCP Scripts and Hooks. Creates a staging channel for their own rules |
| **5** | Creates FMT Templates or MCP servers for others. Publishes IWE Creation Methods. Teaches others to create IWE |

**The Learner stage determines the stage name (see §4 cp.iwe and §6.3).**

The cp.cre index (0–5) measures **actual** Mastery of Environment creation using the operational signs above. Look up the stage name ("Developer-1," "Developer-2," or "Developer-3") in the §6.3 table using the Learner stage, not the cp.cre index. At stages 1–2, the named stage remains "User," but `cp.cre` does not have to be zero. A personal note, a safely configured browser conversation, and a simple routing rule are already early evidence of creation. Stage 3 marks the transition to systematic creation. Stages 4–5 involve more advanced restructuring of IWE.

> **The link to the Learner stage guides recommendations.** Look up the stage name ("User-N" / "Developer-N") in the §6.3 table using the Learner stage. At stage 1, the Tailor already suggests a small IWE Creation task in a safe personal project. From stage 3 onward, if `cp.cre = 0`, the Tailor recommends systematic customization and creating the first Pack sections. cp.cre **does not block** the stage.

### cp.knw — Systems Knowledge

| Element | Value |
|---------|----------|
| Characteristic | Mastery of SoTA Methods in the person's professional Domain |
| Indicator | Number of key Domain Methods integrated into work |
| Value (baseline) | Consistent application and recognition of cases where the Methods may not apply |
| Potential | Depends on the SoTA of the Domain and expands as the SoTA evolves |

> **Outside the main focus of the Personal Development Program.** This slice contributes to the Profile. It becomes a focus at stage 5 and in the Professional Development Program.

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not study the Domain SoTA systematically. Picks Methods at random. Does not apply any one Method consistently |
| **2** | Knows 2–3 key Methods. Applies them to typical tasks without understanding where they stop being useful |
| **3** | Applies 4–6 SoTA Methods in the Domain. Knows when each Method is appropriate. Switches when a Method does not fit the task |
| **4** | Uses a complete working stack of SoTA Methods in the Domain. Independently selects a Method for a new task. Tracks changes in the SoTA |
| **5** | Creates or adapts Methods for unusual tasks. Teaches others and contributes to the SoTA |

### cp.env — Environment and Surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital Environment as a condition for development |
| Indicator | Level of active Environment management, from reacting to conditions to designing them |
| Value (baseline) | Consistent patterns of Environment management |
| Potential | Creates Environments in which others develop |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not recognize how the Environment affects their development. "That is just how things are. There is nothing I can do about it" |
| **2** | Notices influences such as toxic people or distracting apps but does not manage them systematically |
| **3** | Actively chooses communities, tools, and spaces. Removes obvious obstacles |
| **4** | Designs the Environment: builds a circle of capable peers and creates conditions for regular Practice |
| **5** | Creates an Environment that helps others develop. Starts communities of Practice and creates spaces for sharing Methods |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of use of AI Agents as Autopilot for standard and routine tasks |
| Indicator | Level of delegation and automation through AI, from none to orchestration |
| Value (baseline) | Consistent patterns of AI Agent use |
| Potential | Orchestrates multi-agent workflows and designs Autopilots for others |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not use AI tools or uses them only as a search engine |
| **2** | Uses Claude or ChatGPT for questions and answers in a conversation. Does not build repeatable workflows |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the difference between Autopilot and Exoskeleton |
| **4** | Builds repeatable agent workflows with Skills, Hooks, and Protocols. Delegates standard tasks to Autopilot |
| **5** | Orchestrates multi-agent Systems. Designs Autopilots for a team. Documents delegation boundaries |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Use of IWE to augment thinking (Exoskeleton) rather than replace it (Autopilot) |
| Indicator | Level of deliberate use of IWE to augment thinking: Knowledge Capture, routing, and systems analysis through IWE |
| Value (baseline) | Consistent use of IWE to augment thinking: formalizes Distinctions rather than merely storing them |
| Potential | IWE extends the person's thinking seamlessly. The person can explain the result without saying "AI suggested it" |

> **Exoskeleton ≠ Autopilot** (DP.D.046). Test: "Can you explain the result without saying 'AI suggested it'?" Yes → Exoskeleton. No → Autopilot.

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Uses IWE only for storage or chat, not to augment thinking |
| **2** | Uses IWE passively: reads and looks for ready-made answers. Captures Knowledge rarely and inconsistently |
| **3** | Actively extracts Knowledge and captures Distinctions in a Pack. Follows routing rules and includes Reflection in Week Close |
| **4** | Runs the full ORZ cycle and captures Knowledge at each Work milestone. The Pack grows through regular use. Uses Month Close for strategic Reflection |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying "AI suggested it." Teaches others to think with an Exoskeleton |

### cp.cult — Culture and Transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberately passes on Methods, Worldview, and a culture of development to others |
| Indicator | How systematically the person passes on the culture, from no transfer to building cultural Infrastructure |
| Value (baseline) | Consistent transfer practices rather than one-off explanations |
| Potential | Creates cultural Infrastructure, such as programs and Templates, that others use without the author |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not pass on Methods to others. Practices only for personal development |
| **2** | Shares informally on request, such as explaining a Method to someone they know. Has no system for sharing |
| **3** | Mentors 1–2 people. Creates notes or instructions for others. Publishes, even if only on a personal channel |
| **4** | Shares Knowledge systematically through an Onboarding program, public publications, or workshops |
| **5** | Builds cultural Infrastructure: creates courses and IWE Templates and trains instructors. Extends their influence without having to take part personally |

### cp.traj — Trajectory and Reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of one's Development Trajectory: setting time horizons, reflecting on Progress, and adjusting course |
| Indicator | How deliberately and systematically the person manages their Trajectory |
| Value (baseline) | Consistent rituals for reflecting on Progress, so the person can see where they are going as well as what they are doing |
| Potential | A long-term Trajectory with time horizons and the ability to help others design theirs |

**Rubrics for baseline indexes 1–5.**

| Index | Operational signs of the baseline |
|--------|--------------------------------|
| **1** | Does not reflect on personal development. "Whatever happens, happens" |
| **2** | Looks back occasionally when prompted. Reacts to events rather than managing the direction of development |
| **3** | Uses Week Close regularly to analyze Progress. Sees changes over time and adjusts the plan based on results |
| **4** | Uses Month/Quarter Close and a Strategy Session. Manages weekly, quarterly, and yearly horizons. Identifies patterns of growth and slowdown |
| **5** | Deliberately designs a long-term Trajectory. Mentors others in designing theirs. Passes on a culture of Reflection |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Stage assignment based on mandatory requirements

The platform assigns stages 1–5 to people in the Learner role. This procedure covers a person without an assigned qualification level and a First-Year Learner with verified work actions. For Worker and higher qualification levels, the indicators for the respective qualification level describe current Progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#qualification-level-assignment), the Methodology Council assigns the qualification level, and the platform receives the confirmed result from the learning system.

**Adopted procedure (pilot decision on 18 December 2026).**

- **The Assessor** automatically assigns stages 1–4 when the participant meets all requirements for automatic verification. It presents the evidence and gives recommendations from the self-assessment checklist. If evidence for a Requirement is insufficient, the Assessor shows "no data" and can suggest a next Step.
- **The Mentor** assigns the stage independently based on their observations and the participant's evidence. The Mentor can use the checklist.
- **The Diagnostician** assigns the stage based on a survey in the bot or IWE. The questions follow the checklist.

The Mentor or Diagnostician assigns stage 5 using the composite check in §5.2, which requires diagnostic results. New Assessments do not erase an assigned stage. The owner of the related work handles implementation.

**Cumulative Assessor requirements.** For automatic assignment, the Assessor checks the requirements for the target stage and all lower stages, even when the participant skips stages. Stage 1 has no requirements. Only verified conditions with a clearly defined calculation become requirements. The owner of the related work still needs to verify the calculation of new requirements on the new test bench. The Personal Development Program model lists the requirements, verification Methods, and key Work Products for stages 1, 2, 3, 4, and 5.

**Assessor indicators.** For each indicator it checks, the Assessor shows the person's action, actual value, threshold, observation window, and evidence source. Verification of a Work Product uses the observable creation, update, completion, or use that the product requires. For quantitative criteria for specific actions and products, use the map for the relevant stage. If data are insufficient, the Assessor shows "no data." If no reliable automatic check exists, it shows a self-assessment question. It uses signals from text only with the participant's consent. For memes and attitudes toward work, the Assessor provides prompts for self-assessment rather than drawing automatic conclusions about the stage.

**Self-assessment recommendations.** The participant checklist shows recommendations alongside the automatic check results. Starting at stage 2, each checklist shows the key Work Products from the previous stage. Participants review their Work Products at least for themselves and assess them against the checklist. The Stakeholder Map is a stage 3 Work Product and appears in the recommendations for stage 4. The Assessor makes recommendations when it assigns a stage and when it lacks evidence. It determines the stage from the requirements for automatic verification.

**Evidence for stages 3–4.** The Assessor uses a verified action and information about where, when, and by whom it was recorded. Sources include IWE, the learning system, a club, and the bot. For each Requirement, the Assessor checks the action, the Work Product, and whether the record belongs to the participant. Opening an Interface, publishing a message, submitting an assignment, and earning points each verify only the corresponding action.

- **Week plan and result of the main work item.** A Review event links the participant, the week, and the plan version. For stages 3 and 4, the participant must have reviewed the plan within the last seven days. Stage 3 also requires evidence that at least one item marked as a main work item in the plan produced a result. For stage 4, check that the plan covers the list of current project work items.
- **Agreed project result.** The participant records the result agreed with the recipient and links the Work Products to the project and the recipient. The platform records acceptance only after the recipient explicitly confirms it and links the acceptance to the result presented. The Assessor checks for verified completion of the project Work Products and separately checks that the recipient accepted the agreed result. Both pieces of evidence must relate to the same project. Until verifiable evidence is available for the Requirement, the Assessor shows "no data." The Mentor and the Diagnostician use their own Methods from §5.1 when assigning a stage.

#### Systematicity Index thresholds

To show the Practice Rhythm within a window, the Assessor uses days of verified study or Practice under the rule in §12.2. It counts each calendar date only once. The table gives reference thresholds for the current calculation. Verification covers both the thresholds and their conversion to whole days. The owner of the related work still needs to verify whether these numbers apply to days of verified Practice.

| Index equivalent by stage | Minimum days in the window | Window |
|---|---:|---:|
| 1 "Sporadic" | 1 | 7 days |
| 2 "Practitioner" | 12 | 28 days |
| 3 "Systematic" | 40 | 56 days |
| 4 "Disciplined" | 72 | 84 days |
| 5 "Proactive" | 161 | 168 days |

The current index calculation reads a broader set of events, including ritual check-ins and qualification assignment records. Before applying the numeric thresholds to the narrower set of verified Practice days, compare the results over the same windows. The owner of the related work compares the calculations before rollout.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation, version of 8 December 2026

> **Status.** The following calculation is the version of 8 December 2026. The procedure adopted on 18 December 2026 is being prepared for rollout.

**Who receives a stage and what happens when data are missing (pilot decision on 8 December 2026).**

- For Worker and higher qualification levels, the platform does not assign a Learner stage or write one to the stage log. It does not delete previously recorded stages. It continues to show the Learner role diagnostic results (§6.1).
- For everyone else, the platform calculates the stage from their actions and diagnostics using the two paths below. A missing qualification record does not prevent stage assignment.
- If the platform cannot calculate a stage, it assigns stage 1, "Sporadic." This does not lower a stage the participant has already attained.
- The first stage assignment does not count as Progress, so the platform does not notify the participant.

```
1. Activity path (Attestor): apply the aggregation in §13.3 to the behavior-based characteristics in §13.3b.
2. Diagnostic path (Diagnostician): use up to five questions on cp slices to produce a cp Profile. The stage is cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher value. A low result on one path does not block the other.
4. Do not lower the stage automatically. The stage records what the participant has attained.
5. Assign stage 5 only through diagnostics and the composite gate in §5.2.
```

**Participants can skip stages (pilot decision on 31 October 2026, based on a shadow run with 55 participants who consented to tracking).** Diagnostics can raise the stage by any number of stages. The pilot rejected the tested rule that would have limited the increase to one stage above the activity result. The platform calculates stages only for participants who consent to behavior tracking.

**Agency as a minimum requirement at all stages (pilot decision on 20 October 2026, in line with `cp_assessment.compute_cp_stage`).** The previous version used the minimum of only four core slices for stages 1–4 and checked `cp.agt` only at the 4→5 transition.

**Regression (31 October 2026; the production calculation did not yet send regression notifications as of 8 December 2026).** Regression occurs when the activity path returns a stage below the current one in four consecutive weekly Assessments. While regression persists, the participant receives a weekly message: "We see a drop in activity. Please take the diagnostic assessment again." The stage does not change. The messages stop when the activity path returns to the current stage. A missing activity signal does not count as regression. The pilot dropped the former rule that the bh signal could not exceed the cp Profile. A person with high systematicity (bh.sys=5) and a low Worldview score (cp.wld=2) receives a stage through the activity path. Diagnostics remain an independent path to a higher stage.

**First stage (since 8 December 2026).** The pilot dropped the previous Distinction between an administrative start and a confirmed current stage (`current_stage = None` until seven days of observation or a current diagnostic Assessment). The platform now records stage 1, "Sporadic," for a participant with no data in the same way it records calculated stages. Under the two-path calculation, the activity path itself returns stage 1 as the scale minimum. When there are no actions, the evidence in the record shows zero values. The platform adds a separate "default" label only when the calculation returns no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for the Professional Development Program

> **Program boundary under the active PD.FORM.003 §5:** Stage 4 marks basic completion of the Personal Development Program. Stage 5 marks advanced completion of the Personal Development Program for participants who reach Proactive within it. It also establishes readiness for the Professional Development Program. The gate confirms the stage and readiness, not enrollment or actual start.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp requirements below (stage assignments have not used §12.3 since 15 October 2026; acceptance followed on 20 October 2026); (ii) the transition Profile metric gate, with confidence of at least medium based only on the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) current evidence of a Change at scope level 2 or higher (PD.FORM.093 §7.2: confidence ≥ medium, with both the Change and the diagnostic Session within the last three months).

**cp requirements of the RCS gate:** For the transition from stage 4 to stage 5:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (a stable share of self-initiated actions)

> **Pilot decision on 20 October 2026: follow the rule in the code.** The diagnostic stage is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`), so stage 5 requires a score of 5 on all five. The pilot replaced the former rule (≥4 on each slice), which was less strict than the implementation.
- **TTL gate:** All blocking cp slices have a diagnostic Assessment from the last six months.
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate is not an enrollment gate for a particular Professional Development Program.** A program can separately require participants to demonstrate an operational cycle in its AI Environment: enter it independently, define a real task and its outcome criterion, delegate to AI within clear limits, preserve decisions and context, verify the answer independently, recover after an interruption, and present the result with evidence. This check is not part of `stage5_gate_status`. It does not change `current_stage` or `attained_stage` or make `cp.iwe` or `cp.cre` blocking slices.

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
# Number of consecutive fully observed calendar days ending today.
# Days without events count; days with ingestion gaps do not.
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
    candidate_stage = 5 if stage5_gate_passed_now else min(recommended_stage, cp_floor, 4)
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

**Separate states.** `candidate_stage` and its equal, `current_stage`, show the current state that fresh data confirm. If the seven-day bh window is incomplete, there is a telemetry gap, or the core cp Profile is expired or incomplete, both values are `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes a failed 4→5 transition check from one that the platform cannot yet evaluate. `attained_stage` records the highest Learner stage the person has attained. It never decreases and is not a qualification. Before the first confirmed Assessment, `previous_attained_stage` and `attained_stage` are both `None`. An expired TTL or a temporary decline can lower the current Assessment or make it indeterminate, but neither erases an attained stage. The Personal Development Program lifecycle records four independent facts: `lr_basic_result_achieved_at` (first confirmation of stage 4), `lr_advanced_result_achieved_at` (first confirmation of stage 5), `lr_program_completed_at` (actual completion of the chosen Trajectory), and `lr_completion_stage ∈ {4, 5}` (stage at completion). If the participant stays in the program after stage 4, they can complete it at stage 5. If they complete it at stage 4 and later reach stage 5, the platform records the advanced milestone without rewriting the completion record.

When the platform confirms stage 5, `rr_readiness_status = ready`. Readiness is not permanent. Before the participant starts the Professional Development Program, the platform reruns the full gate, including the TTL for blocking cp slices and the age of the evidence of real Change. Expired or weaker evidence results in `revalidation_required`, not a retroactive drop in stage. `rr_started` remains a separate historical event. The platform records it only when `rr_ready_at_start = true`.

### 5.3 Bottleneck

**Bottleneck for stages 1–4** = the cp slice with the lowest index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and the Tailor use the bottleneck to set the content focus for the quarter. When the participant prepares for the 4→5 transition, the platform shows a low `cp.agt` separately as a **transition blocker**. It does not lower an already confirmed stage 4.

> **cp.iwe and cp.cre do not contribute to the bottleneck.** The Tailor separately considers the named IWE Mastery stages (User 1–3 / Developer 1–3) and recommends how to develop Mastery on each axis. See §6.3.

### 5.4 Informational cp slices do not block the stage

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, and cp.traj **describe the Profile, not the stage**. They inform:
- Navigator recommendations
- Tailor content (cp.iwe and cp.cre → IWE Mastery stage names; see §6.3)
- Channel selection (cp.auto → depth of Autopilot use)

> **The IWE Mastery axes (cp.iwe, cp.cre) are a special case of informational slices.** They have named stages (User 1–3 / Developer 1–3) and markers that link them to the Learner stage. The Tailor shows this two-dimensional map in the personal guide to recommend ways to develop Environment Mastery.

---

## 6. Use by platform Roles

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and up to one follow-up question** (five required slices plus the informational `cp.iwe`; 15 November 2026).

#### User-facing text boundary — mandatory for every interface

The Diagnostician uses plain language. Do not show people internal codes or fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, code expressions, or internal terms such as TTL, CAT, and RCS. Use them only to calculate and record the result.

- Ask questions **one at a time**. Do not show the full survey, all the rubrics, or an instruction to “add an artifact for each score” in advance.
- Before the first question, simply say: “I will ask six short questions, one at a time. I may also ask one follow-up question. Choose the closest option. If none fits or you are unsure, answer in your own words. Here, practice means doing something specific to develop yourself: planning, keeping notes, using an approach you chose, or reviewing a result. A review is a quick check of what worked and what to change.”
- Use numbers 1–5 only as a convenient way to present the options for the current question. After the person chooses, acknowledge their answer in plain language. Do not repeat the slice code.
- Replace “artifact” in user-facing text with a concrete example: a time log entry, a weekly review, a write-up of a decision, or a completed piece of work.
- Call `bottleneck` the “growth priority” or “what is holding you back most from reaching the next stage.”
- Save the result “in your IWE development profile.” Do not show the technical name of the data store.
- Explain the limit on repeat assessments as follows: “People usually repeat this assessment no more than once every seven days so that a passing mood does not skew the result.” Do not use the word “cooldown.”
- If the date of the previous assessment is unavailable, do not burden the person with a long technical warning. Ask one short question: “Have you taken this assessment in the last seven days?” If they say yes, show the current result and suggest returning later. If they say no, continue.
- Ask everyone the question about initiative (`cp.agt`). Agency counts toward the minimum at every stage. On 20 October 2026, the pilot decided to replace the previous rule that limited this question to the 4→5 transition.
- Check question wording against the registry of concepts and kinds. A task and a situation are not systems. Do not attribute actions to principles or rules. List only items of the same kind together. The pilot noted this on 15 November 2026.

> **CAT principle (Computerized Adaptive Testing):** Start at the **middle level (stage 3)**, not at stage 1. Starting experienced people at the lowest level creates friction without yielding useful information. If the score is ≥ 3, skip Phase 2. If the score is ≤ 2, clarify the bottleneck in Phase 2.
>
> **Two modes:** Platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons numbered 1–5). Coaching mode uses open-ended questions from a human coach.

**Phase 1. Initial assessment** (six questions: five required slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 reference point) | Rubric 1–5 |
|---------|--------------------------------|-------------|
| **cp.rhy** | “How regularly do you set aside time for self-development and keep a record of what you accomplish?” | 1: I practice sporadically; 2: I come back to it from time to time, without a schedule; 3: I practice every week and record the time I spend; 4: I practice most days and review my results regularly; 5: I practice every day and miss no more than one or two days a month |
| **cp.wld** | “What do you rely on when you make an important decision?” | 1: Mostly my first impression; 2: I try different options without a consistent approach; 3: I can name the principles I use to guide my decisions; 4: I compare goals, constraints, participants, and consequences; 5: I compare those factors and check them against my principles. I change a principle if experience shows that it does not work |
| **cp.skl** | “How do you choose and apply a self-development method to a real task?” | 1: I do not know a suitable method; 2: I follow a set of instructions; 3: I use a familiar method on my own; 4: I choose from several methods and adapt the one I choose to the situation; 5: I create or improve methods and test whether they work better in practice |
| **cp.int** | “How do you analyze a complex situation that involves several people or systems?” | 1: I do not yet use a specific approach; 2: I know some of the concepts but do not apply them; 3: I identify the participants, their roles, and their boundaries; 4: I explain how the goals, constraints, and interactions fit together; 5: I do this even in unfamiliar situations, without an example to follow. If existing concepts do not suffice, I introduce my own |
| **cp.agt** | “What share of your tasks in the past month did you start on your own initiative?” | 1: Other people assigned almost all of them; 2: I started a few on my own, but rarely; 3: I started about half; 4: I started most of them; 5: I started almost all of them (more than 80%) |

The bot and the `/diagnose` skill use plain-language questions based on these rubrics. When you revise a question, update it in both places.

**Survey version (pilot decision on 20 December 2026).** An answer of 5 describes the level of the characteristic itself. The pilot revised five answers to main questions and two answers to follow-up questions (`cp.int`, `cp.agt`). Helping and influencing others are measures of scope (§13.1, general rule 3). Confirm scope separately for stage 5 (§5.2, condition iii). Record answers to the revised questions with version `v6.2` and earlier answers with `v5.0`. Do not recalculate earlier scores. Each assessment remains based on the version used to collect the answer. This change did not affect the baseline index rubrics in §4. At index 5, signs of teaching the method to others remain evidence of mastery, not a condition for choosing a survey answer.

If all four scores are ≥ 3, skip Phase 2.

Assess `cp.skl` with a separate question. Rhythm and mastery may correlate, but do not infer one slice from the other. The pilot decided on 20 October 2026 to ask everyone about `cp.agt`. The `bh.agn` slice remains an independent behavioral signal.

**Phase 2. Bottleneck clarification** (1–2 questions, only if a candidate scores < 3)

The follow-up answer replaces the slice score, up to a maximum of 4. The pilot decided this on 20 December 2026. A follow-up question measures a related trait. For example, for `cp.agt`, it measures responsibility for the result rather than the share of tasks the person started. Only the main question can yield a score of 5.

| cp slice | Follow-up question |
|---------|-------------------|
| **cp.rhy bottleneck** | “After a long break, such as an illness or a particularly busy period, how long does it take you to get back into your routine?” |
| **cp.skl bottleneck** | “Show me the last time you used a method. What task were you working on, why did you choose that method, and what changed?” |
| **cp.wld bottleneck** | “Have you had to explain an important decision to someone else? Did you explain what happened or which roles you chose?” |
| **cp.int bottleneck** | “Can you show me something you made where you used systems terms such as role, boundary, or interface?” |

**Phase 3. Cross-check against independent bh signals** (0 questions, automatic in platform mode)

The Diagnostician requests bh data from the Assessor (DP.ROLE.041). Do not use `bh.*` to overwrite `cp.*` or to stand in for an answer. Agreement increases confidence. A discrepancy triggers a follow-up question or an artifact audit. If a significant discrepancy remains unresolved, the assessment stays `indeterminate`; do not raise it automatically.

| bh signal | Cross-check against | Rule |
|-----------|-----------------|---------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time spent gives a reason to check rhythm and mastery of the method, but does not prove their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps either support or contradict the person's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | These are independent measures of agency. Do not equate the codes or copy values automatically |

> **Coaching alternative (without Activity Hub):** An artifact audit provides evidence for assessing confidence. Examples include Git repositories, week-close and day-close records, speech analysis, and Work Product contexts. The audit does not generate `cp.*` automatically or replace a diagnostic question.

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
# On 20 October 2026, the pilot decided that cp.agt counts toward the minimum at every stage
# and that stage 5 requires a score of 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre are advisory axes. They do not block a stage.
# current_stage comes from the full calculation in §5.2. A current stage 5 gate
# gives "Developer-3"; an expired profile does not get a misleading current label.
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

**Admission table: Mastery stage → program stage** (Personal Development practicum README, “Defense Checklist” section; 15 November 2026). Calculating a Mastery stage and admitting someone to a program stage are separate decisions. The table maps an already calculated Mastery stage to a program stage.

| Mastery stage | Program stage | Transition the program stage prepares for |
|---|---|---|
| 1 Sporadic | S0 “Regular Rhythm” (S1 is also an option from stage 1) | 1 → 2 |
| 2 Practitioner | S1 “Composure” | 1–2 → 3 |
| 3 Systematic | S2 “Agency” | 3 → 4 |
| 4 Disciplined | S3 “Systems Practice” or direct entry to the Professional Development Program. Choose after consulting IWE or a Mentor (pilot decision on 15 November 2026) | 4 → 5 |
| 5 Proactive | Professional Development Program | — |

The previous formula, “Mastery stage N → stream S N,” pointed to a nonexistent S4 stage and moved participants one stage too far ahead. It no longer applies.

**Worker qualification and above** (pilot decision on 15 November 2026). Mastery stages 1–5 and program stages S0–S3 apply only to the Learner Role (PD.FORM.105 §2). For someone with a Worker qualification or higher, report two separate results:

1. **Program by qualification** — based on the person's qualification, not the assessment (PD.FORM.105 §3, §5): Worker, Strategist, Specialist, or Applied Practitioner — Professional Development Program; Master — Research Development Program or another round of the Professional Development Program; Reformer — Research Development Program or Public Education Program; Changemaker (a revolutionary, labeled “Revolutionary” or “Public Figure” in some records) — Public Education Program.
2. **Learner Role** — based on the assessment: if every score is 5 or stage 5 is confirmed, there are no gaps and no need for additional program stages. At stage 4, S3 is also an option. Consult IWE or a Mentor to decide whether it is needed. At stages 1–3, report the Mastery stage and the weakest slice, and recommend the Personal Development Program stage from the table as an additional option.

Tell qualified people explicitly that the assessment measures the Learner Role: their ability to develop themselves and their AI environment. It neither changes nor confirms their qualification. Do not show them the note about signs of stage 5. If qualification data is unavailable, report the result as you would for a Learner.

This block governs placement in the basic Personal Development Program streams. Only the full gate in §5.2 can confirm stage 5 for the first time. A person can reach it on the advanced Personal Development Program Trajectory. When the full gate result is current, `rr_readiness_status = ready`. Record the handoff and the start of the Professional Development Program separately. A cp profile alone cannot assign stage 5 without meeting the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` for all five required slices (the four core slices plus `cp.agt`), regardless of the current score. This applies from 20 October 2026. Previously, `cp.agt` applied only to the 4→5 transition. An expired core profile sets `stage_evaluation_status = indeterminate`; it does not lower `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum interval between assessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than seven days old, show the current result and suggest returning after the interval ends. Do not force a reassessment. Use the wording from the user-facing text boundary above, not the word “cooldown.”
- For stage 4 and above: `bottleneck_slice = None`. When all five required slices, including `cp.agt`, score ≥ 4, the differences are small enough that the bottleneck concept used for stages 1–4 no longer guides action. There is no separate `cp.agt` transition blocker. On 20 October 2026, the pilot decided that agency counts toward the overall minimum. The old runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: six months, unchanged.

**Internal Diagnostician output** (do not show it to the person as written):

```
Mastery stage: 3 (Systematic) → program stage: S2 "Agency" (recommended_stream: S3 — internal code)
Skip: start at Mastery stage 3 (skip_to_stage=3; starting at S1 is not required)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
Gate 4→5: cp.agt=3 (does not yet apply at stage 3)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE Mastery stage at stage 3: "User-3 + Developer-1" (the label is a function of the stage; §6.3)
Actual vs. expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — the Tailor should suggest getting started with creation (cp.cre 0→1)
valid_until: 2026-11-17
Gap to stage 4: strengthen cp.skl (self-development methods, baseline 2→3)
```

**User-facing output:**

```text
Your current stage is Systematic (3 out of 5).

Strengths: [one or two points in plain language].
Growth priority: [one clear point without an internal code].
Recommended action: [one concrete action].

I saved the result in your IWE development profile. It is usually best to wait at least seven days before taking the assessment again.
```

### 6.2 Navigator (MIM.R.007)

Use the bottleneck to set the quarterly focus. The goal is to raise the baseline index of the cp bottleneck by one point.

### 6.3 Tailor (MIM.SOP.001)

- Base the quarter's focus content on the bottleneck among the four core cp slices: cp.rhy, cp.wld, cp.skl, and cp.int.
- When preparing for the 4→5 transition, `cp.agt < 4` prompts a separate recommendation on agency. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel: the depth of Autopilot use determines the content type.
- cp.int: for the 3→4 transition, expand potential through M4 in the Personal Development Program. For 4→5, continue on the advanced Personal Development Program Trajectory and build readiness for the Professional Development Program.

**The IWE Mastery stage is a function of the Learner stage, not the cp index.** Source of truth:

| Learner stage | IWE Mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (concurrent, transitional) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintained) | 2 |
| 5 Proactive | **Developer-3** | 3+ (passed on to others) | 3 |

**Ladder principle:** At stages 1–2, the person learns to use the environment. The operation axis leads. Stage 3 marks a transition: the person reaches User-3 and starts Developer-1 at the same time. At stages 4–5, the creation axis leads (Developer-2 → Developer-3), while use stays at level 3 or higher.

**What the Tailor shows in the personal guide** (the “IWE Mastery Stage” block):
- The current stage name, based on the Learner stage in the table above.
- The actual cp.iwe and cp.cre values measured by the Diagnostician.
- The gap against expectations. If cp.iwe or cp.cre falls below the expected value, highlight what to improve.

**Tailor recommendation logic:**

1. If actual cp.iwe is below the expected level for the stage, recommend content on learning the routines: Day Open, Day Close, Week Close, and routing.
2. If cp.cre = 0 at stage 3 or above, recommend content on basic environment customization (settings, first Pack sections, and extension files) as a starting point for Developer-1.
3. If cp.cre is below expectations at stages 4–5, recommend content on more advanced creation (Pack domains, MCP tools, and extensions).
4. If the profile meets or exceeds expectations, recommend content for the next stage or content that broadens the person's foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block a Learner stage.** They are advisory axes. The two-part RCS gate determines stages 1–4 (§5.1). Stage 5 also requires the full Proactive gate (§5.2), whether or not the Professional Development Program has started.

### 6.4 Orchestrator

The Orchestrator sees the full cp profile and the bh metrics (§12). The following signals trigger changes to the day's plan:
- A sharp deviation in bh.sys from the norm triggers a protective response to restore the rhythm.
- A bh.stb signal (maximum gap) prompts a suggestion to hold a short session to get started again.

---

## 7. Links to other formalizations

| Element | Link to RCS |
|---------|-------------|
| **PD.FORM.088** (Human Potential) | The four levels of each cp slice follow §2 |
| **PD.FORM.080** (Stage-by-Direction Matrix) | The two lines in §3.1 are the source of the core cp slices. §7.1 defines the full gate for the 4→5 transition |
| **PD.FORM.087** (Creator Role Trajectory Model) | cp.agt is part of the gate for stage 5, Proactive |
| **PD.FORM.003** (Learner Stages) | Describes the stages and the boundary between programs. Stage 4 marks basic completion of the Personal Development Program. Stage 5 marks advanced completion and readiness for the Professional Development Program. Starting that program is a separate event |
| **PD.FORM.093** (Proactive Profile) | Defines the characteristic metrics gate and the real-change gate for stage 5 and readiness for the Professional Development Program |
| **PD.FORM.001** (Two Objects of Development) | cp.wld/cp.int = Worldview; cp.rhy/cp.skl/cp.iwe = Mastery |
| **D.139, D.140, D.141** | Prerequisite Distinctions: System, Characteristic, and Role |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs. cp.auto) |

---

## 8. Known gaps in the current version

1. **cp rubric calibration.** The baseline index rubrics need validation in the pilot, especially at the idx 3↔4 and 4↔5 boundaries. Status: **awaiting v5** (pilots, summer 2026).
2. **cp.knw (Systems Knowledge).** The rubrics are minimal and domain-independent. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the Professional Development Program design.
3. **cp.agt measurement.** `wp_created` does not have an `initiator` field. In the MVP, all `wp_created` events count as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl without actual_hours data.** The actual time field for wp_completed is pending an Activity Hub update. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **No automatic TTL for cp slices.** The Diagnostician must check the date of the last assessment manually. An automatic TTL trigger is pending.
6. **cp.auto and cp.exo are hard to separate.** In a real assessment conversation, the boundary between Autopilot and Exoskeleton is hard to identify. In the MVP, ask: “Can you explain it without saying ‘the AI suggested it’?”
7. **Downstream calculators have not migrated to v5.0.1.** The current code still uses the old rules for cp confirmation and routing. The migration must cover each of the following: `current_stage = NULL` until a full weekly bh window and a current core cp profile are available; `activity_domain` as the source for practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` until the first confirmation. Until the migration and consumer verification are complete, this version is a normative draft. It does not claim that automatic stage assignment and Professional Development Program readiness under the new gate are implemented.

---

## 9. Roadmap

| Iteration | Scope | Status |
|----------|-----------|--------|
| v0 | Structure, seven cp slices, four-level groupings, and the stage rule | ✅ Done (21 April) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, and M4 | ✅ Done (21 April) |
| v2 | Rubrics for M3, IT, and A; Diagnostician measurement algorithm | ✅ Done (4 May) |
| v3 | MVP bh model (five characteristics): §12 and the minimums matrix. stage_config.py. Pilots | ✅ Done (14 May) |
| v4 | Race Car Ontology in §1; 13 cp slices in §2 and §4; seven bh characteristics in §12 (bh.stb and bh.scl); two-part gate in §5; K2/K4/Z2/Z4 fixes | ✅ Done (15 May) |
| v4.1 | bh.inv self_report source extension: four source values for slot_logged | ✅ Done (15 May) |
| v4.2 | Updated §6.1: CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, and a formula for cp_confirmed_stage, skip_to_stage, and recommended_stream. Implementation: DP.ROLE.042 | ✅ Done (16 May) |
| **v5.0** | cp.iwe moved from required to informational (§2, §5.1–§5.4, §6.1, §6.3). IWE Mastery stage names use two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Advisory expectations link them to the Learner stage. The Tailor uses a two-dimensional IWE Mastery map for recommendations. **Breaking change:** The required core array for stages 1–4 shrank to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt was a conditional fifth slice for the 4→5 transition only. The downstream stage_evaluator was unaffected because it uses bh, not cp | ✅ Done (17 May) |
| **v5.0.1 (for accounts without a stage history entry)** | The program boundary now matches PD.FORM.003. Stage 5 can complete the advanced Personal Development Program Trajectory and indicates readiness for the Professional Development Program, not its start. The 4→5 transition has its own gate, with no alternative path to stage 5. This version adds PD.FORM.093 checks | Formalization ready (25 August). Applies to accounts without a stage history entry (§13.6) |
| **v5.0.2 (user-facing language)** | Browser assessment asks one question at a time and hides `cp.*`, `bottleneck`, TTL, and table names. The rubrics use observable behavior, and the explanation of reassessment avoids the word “cooldown.” The new anchors may shift self-assessments compared with the earlier terse wording. Check comparability at the next validation and recalibrate thresholds if needed | Formalization ready (26 September). Formula and thresholds unchanged |
| **v6.0 (§13; header version from 31 October 2026 by pilot decision)** | Combines the bh/cp catalog and four characteristics from PD.FORM.093 into one catalog of nine. On 15 October 2026, the pilot decided that the catalog includes five personal characteristics, four of which gate progression. Environment Capability is for the second stage, and three characteristics are supporting. The Consistent Profile stage rule replaces the minimum rule | Formalization ready (13 September). Production calculation uses it from 15 October 2026; `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: Six questions, with `cp.agt` for everyone. This resolves the discrepancy with the 20 October 2026 decision in §2, §4, and §6.1. Questions use plain language and follow the registry of concepts and kinds. The admission table maps Mastery stage to program stage instead of “Mastery stage N → stream S N.” Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization ready. In the bot and service from 15 November 2026 (#442 and activity-hub#13 merged) |
| **v6.0.2 (15 November 2026)** | §6.1: At Worker qualification and above, report the program by qualification separately from the Learner Role result. At stage 4, choose S3 or direct entry to the Professional Development Program after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization ready. Implementation awaiting merge |
| **v6.0.3 (21 November 2026)** | §13.1: General measurement rules for the bearer, “no data,” scope, the Pack, and the Scale Specification. §13.1.2: Four distinct objects of agency replace the consolidation from 13 September 2026; adds the person's share in the decision and a cross-check against PD.FORM.113. §13.1.3: Quality of evidence and conversation traces. §13.2: States what the sources actually measure for agency, maturity, systems practice, productivity, resource capacity, and stress resilience. Notes discrepancies for `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.0.4 (21 November 2026)** | Removes the characteristic count from the §13 heading and adds §13.1.7 and the Curiosity catalog row. The pilot added the characteristic on 20 November 2026 and named it on 21 November 2026. The pilot decided on those dates to exclude it from stage calculation and the graduate profile. §13.1.5 defines Environment Capability scores 3–5 through environment functions, with the pair as the bearer. The general rules clarify the bearer and the Scale Specification's treatment of an accepted agent suggestion. Potential follows item 13 of the 20 November 2026 decision (§13.1 and §13.7, item 2). Item 3 clarifies the 4→5 gate. Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.1 (8 December 2026)** | §5.1 runs in production. Do not assign a stage at Worker qualification or above. With no data, assign stage 1; the distinction between administrative start and current stage no longer applies. Do not notify the participant of the first assignment. §12.2 counts task answers and tables submitted in the learning system toward practice days and Methodical Practice | |
| **v6.1-draft (31 October 2026)** | §5.1 replaces the two-part gate with two independent paths for assigning stages 1–4: activity and assessment. Use the higher result. The stage does not decrease; a drop in the evaluation triggers a message once a week. Only the assessment can assign stage 5. New §13.3b, “Activity Path” (Composure, Agency, Clarity). A shadow run on 31 October 2026 covered 55 participants who gave consent. Code is behind a feature flag on the activity-hub branch. It has not merged into main and is not enabled | ⏳ Awaiting activation |
| **v6.2 (pilot decision on 20 December 2026)** | §6.1: A score of 5 on five main and two follow-up survey questions describes the level of the characteristic, not scope. A follow-up answer can yield at most 4. The answer record includes the survey version. §4 updates the `cp.agt` “Collection method” row accordingly | |
| v5.1 | Domain-specific cp.knw rubrics, automatic TTL for cp slices, bh.scl with actual_hours, and cp.agt with an initiator field | ⏳ Pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage-by-Direction Matrix (two lines in §3.1, full 4→5 gate in §7.1)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — Transition profile from the Personal Development Program to the Professional Development Program: characteristics and real change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (Worldview and Mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: owns the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — Third, broader formalization of agency (§13.1.2); cross-check deferred
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr) by qualification level. Family A refers to the previous list of characteristics. See the cascade map update in §13.7, item 8
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF
- Personal Development Program — formalization of stages through the characteristic space

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics derived from Activity Hub events give the Assessor an automatic signal. This signal does not replace the Diagnostician or generate cp values. The final result for stages 1–4 always requires the combination described in §5.1.
>
> **Coding:** `bh.` = behaviour (behavioral metrics from events). `cp.` = capacity (potential measured by the Diagnostician's rubrics). The old codes S/T/M/W/A map to bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight Configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Metric |
|-----|----------------|-----|-----|------------|
| **bh.sys** | Regularity | Mastery | Required | `self_dev_days_per_week` — average days per week over a rolling window |
| **bh.inv** | Time Investment | Mastery | Required | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | Compensatory | `methodical_events_per_month` — method application events per month |
| **bh.awr** | Awareness | Worldview | Primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | Primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Scale | Mastery | Informational | `scale_score` — Work Products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | Gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Type Distinctions.** “Required” means a zero blocks the stage. “Compensatory” means a low score does not block the stage if another score compensates for it. “Primary” means it carries the most weight on the Worldview axis. “Gate” means it adds a threshold to the stage calculation.

### 12.2 Metrics and rubrics

#### bh.sys — Regularity

**What it measures:** Regular self-development specifically. `git_commit`, `wp_created`, and `coding_time` are work activity and do not count.

**Window principle:** The window grows with the stage. Assess Proactive over 24 weeks to establish long-term stability.

**Set of substantive events `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

Use this set to classify events by meaning. Count practice days separately using the rule below. Exclude Day Open and Day Close markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) from the count of confirmed learning and practice days. Substantive activity on the same day counts if a separate confirmed event records it.

**Sole source of `practice_day` for `bh.sys` and `bh.stb`:** A confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date once, regardless of how many events it has. This implements D.146 and aligns with the Event Model in PD.FORM.095: a marker can accompany practice, but it cannot replace it.

| Index | Equivalent stage | Threshold (days/week) | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **6.7 days per week over 24 weeks gives a threshold of 161 practice days.** This allows up to seven days without practice in the 168-day window.

#### bh.inv — Time Investment

**Sources (K4 fix):** Only `slot_logged.hours` + `lesson_completed.duration_minutes/60`.

> **K4:** Exclude `coding_time` (WakaTime) because it covers all repositories, including work repositories. Use only events that specifically record learning. The norms account for underreporting by these sources.

**K4 extension (15 May):** `slot_logged` accepts these `payload.source` values:
- `active` — manual entry via `/slot N` after actual practice
- `self_report_backfill` — one-time Onboarding entry of average time over an earlier period
- `self_report_daily` — answer to the Day Close prompt (if no time slot is logged for the day)
- `self_report_weekly` — answer to the Week Close prompt (catch-all)

All four sources count equally toward bh.inv. `coding_time` remains excluded: it tracks all repositories and does not specifically identify learning. Self-reports are acceptable because the person explicitly and deliberately reports the time.

**bh.sys and bh.stb do not include self-reported events or ritual markers.** They use only confirmed domain activity under the `practice_day` rule above. A self-report confirms time, not regularity. Counting it for both would inflate two metrics from one input.

**Editing history:** In the MVP, update `payload.hours` on the existing event by overwriting the value. Corrective events in an immutable event log remain in the Backlog if an audit trail becomes necessary.

| Index | Equivalent stage | Threshold (hours/week) | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Metric:** Count events over 30 days from `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. On 8 December 2026, the pilot decided to include task answers and completed tables in the learning system. Count the submission, not its text.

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

**Metric:** Weighted sum of Reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|--------|----------------------|
| **0** | No Reflection |
| **1** | Isolated instances of Reflection |
| **2** | Starts to see patterns. Occasionally uses systems language |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes Roles and Methods |
| **4** | Uses clear systems language. Sees themselves as an actor in systems |
| **5** | Helps others develop a systems perspective |

#### bh.agn — Agency

**Metric:** Weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable signs |
|--------|----------------------|
| **0** | No self-initiated actions |
| **1** | 1–2 self-initiated actions per month |
| **2** | Several self-initiated actions, including at least one independent Work Product |
| **3** | About 50% of tasks come from the person's own goals. 1–2 active Work Products |
| **4** | Several independent Work Products. Acts under uncertainty |
| **5** | Sets the agenda for their immediate circle |

**Discrepancy with §13.1.2 (21 November 2026).** Events do not identify the initiator (§12.5, item 1: all `wp_created` events count as self-initiated). The rubric therefore confirms neither initiative nor the person's share in the decision. The current index measures the volume of Work Product and Strategizing events. Level 5 measures scope (§13.1, general rule 3). Keep this rubric until its replacement under the Scale Specification (Part 6), after the initiator field is available and calibration is complete.

#### bh.scl — Scale

**Metric:** Sum `actual_hours` across `wp_completed` events over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl must measure actual time spent on Work Products (actual_hours in the wp_completed payload), not the budget declared when the Work Product was created. If the event does not have an `actual_hours` field, use a fixed weight as an approximation.

This **informational characteristic** does not block a stage in the current MVP. The Navigator uses it to assess the scale of activity for Learners at stage 3 and above.

#### bh.stb — Stability

**Metric:** The longest gap, in days, without a confirmed `practice_day` in the stage's measurement window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency: how many days out of seven. bh.stb measures the worst gap: the longest break. Both are necessary. High average frequency with one three-week break gives a high bh.sys score but a low bh.stb score.

**bh.stb normalization:**

| bh.stb index | Maximum gap | Equivalent stage |
|:---:|:---:|:---:|
| **5** | ≤ 1 day | Proactive |
| **4** | 2–3 days | Disciplined |
| **3** | 4–7 days | Systematic |
| **2** | 8–14 days | Practitioner |
| **1** | 15–30 days | Sporadic |
| **0** | > 30 days | — |

**STB_GATE** (minimum bh.stb score to attain a stage): stage 2 ≥ 1, stage 3 ≥ 2, stage 4 ≥ 3, stage 5 ≥ 4.

### 12.3 Stage minimums matrix

> **This matrix no longer applies to stage assignment from 15 October 2026.** Production calculation (`stage_evaluator`) determines the stage under §13.3 (`derive_stage_v6`). Calculate the matrix below only to compare v5 with v6 (`evidence.v5_computed_for_comparison`) and to support rollback. Cumulative hours no longer act as a hard gate. On 15 October 2026, the pilot decided that hours are advisory until there is a signal that tracking is connected. The model owner accepted this on 20 October 2026.

| Characteristic | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **bh.sys** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **bh.inv** (required) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **Cumulative hours** (hard gate) | — | ≥ 20 h | ≥ 48 h | ≥ 120 h | ≥ 161 h |
| **bh.met** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.awr** | — | — | ≥ 2 | ≥ 3 | ≥ 4 |
| **bh.agn** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.stb** (gate) | — | ≥ 1 | ≥ 2 | ≥ 3 | ≥ 4 |

> **Stage 5 requires bh.met ≥ 4.** The previous threshold of ≥ 3 was too low for a Proactive person who formalizes Knowledge daily.

**Normalization: bh.sys / bh.inv** — multiple windows (use the highest index whose threshold is met):

| Index | bh.sys window | bh.sys threshold | bh.inv window | bh.inv threshold |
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

**Calculation algorithm** (this section is the source of truth; `stage_config.py::compute_stage_mvp` mirrors it):

```
compute_stage_mvp(s, t, m, w, a, total_hours, stb) → recommended_stage ∈ {1..5}

  s=bh.sys, t=bh.inv, m=bh.met, w=bh.awr, a=bh.agn — indices 0–5.
  total_hours — cumulative hours (slot_logged + lesson_completed only, K4).
  stb=bh.stb — Stability index (maximum gap).

  Gates, in order:
  1. Mandatory: s==0 or t==0 → stage 1
  2. Minimums matrix (above): all 5 bh scores ≥ minimums → bh candidate
  3. Cumulative hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment requires a full week of bh observations and a current profile for all five required slices. It equals `min(recommended_stage, cp_floor)` (§5.1). A value of 5 means only `stage5_bh_gate_status = passed`. Stage 5 also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, and `form093_real_change_gate_status = passed` (§5.2). Check separately whether the person has actually started the Professional Development Program.

### 12.3a Target rhythm by stage (Navigator)

The Navigator shows the pilot the following as the “target rhythm for stage N”:

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Start practicing |
| 2 Practitioner | 4 | Practice regularly |
| 3 Systematic | 6 | Master Methods |
| 4 Disciplined | 10 | Sustain the work |
| 5 Proactive | 10 | Meet the full norm |

These numbers are **rhythm targets** for notifications and guides, not bh.inv thresholds (see §12.2). The bot includes the corresponding value in its stage transition notification.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **single source of truth** for the Assessor's norms. The implementation in `stage_config.py` mirrors it. Version v5.0.1 aligned the stage 4 norm with PD.FORM.001/.003 at 10 hours per week and 120 cumulative hours. The current runtime still uses the old values of 8 hours per week and 96 hours. Until the code is updated and regression checks pass, this remains a known migration gap. Do not treat the new norm as implemented automatically.

| Norm | Pack source | Code mirror |
|---|---|---|
| Measurement windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Cumulative hours (CUMULATIVE_HOURS_GATE) | “Cumulative hours” row in the §12.3 matrix | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb block | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr “Window: 30 days” | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| W_WEIGHTS / A_WEIGHTS | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** Update the norm here first, then mirror it in `stage_config.py` and link the code change to the Pack change. Update the code first only to fix formula mirroring, not to change values.

### 12.4 Cross-check: bh. ↔ cp. (§4)

| bh characteristic | cp slices for independent verification | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare frequency with the person's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time spent gives a reason to check rhythm and Method mastery but does not prove either |
| bh.met | cp.iwe + cp.knw | Compare the number of Method application events with the quality of IWE operation and Knowledge |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for checking Worldview and thinking |
| bh.agn | cp.agt | Event volume and self-assessed share of self-initiated actions. Neither measures the person's share in the decision (§13.1.2, clarified on 21 November 2026). Investigate discrepancies |
| bh.scl | cp.agt + cp.traj | The scale of Work Products provides evidence for questions about Agency and Trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person gets back into their rhythm |

No row defines a `bh → cp` assignment. Agreement increases confidence. A significant discrepancy leads to a follow-up question, an artifact audit, or the `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn without initiator.** `wp_created` does not have an `initiator` field. The MVP counts all wp_created events as self-initiated.
2. **Do not use WakaTime for bh.inv.** It includes all repositories. To measure bh.inv accurately, use slot_logged (four sources: active and the self_report_* variants) and lesson_completed.
3. **rcs-collector does not implement bh.stb.** stage_evaluator.py does not query max_gap. This query still needs to be added.
4. **bh.scl lacks actual_hours.** The calculation uses a fixed weight instead of actual time.
5. **cp slice TTL is not automatic.** The Diagnostician checks it manually. An automatic trigger is pending.
6. **The runtime does not implement the dedicated stage 5 gate.** Do not treat the current calculators as an implementation of §5.2 until a separate migration and regression checks confirm fail-closed behavior.

## 13. v6.0 model — Consistent Characteristic Profile

> **Status:** `draft`, `implementation_status: partial`. Enabled from 15 October 2026: the §13.3 formula, with four characteristics gating progression (§13.1). Enabled from 8 December 2026: the two-path rule in §5.1. Not enabled: Environment Capability (second stage) and time for new activities as a stage criterion (§13.3a). This model has its own version alongside §§1–12 (v5.0.1). §§1–12 apply to accounts without a stage history entry (§13.6). Each rule shows its own status.

### 13.1 Characteristic Catalog

The table below lists the characteristics on the Competency axis (`mastery`). The pilot decided on 20 November 2026 to add curiosity, and the catalog includes it from 21 November 2026. The set is not a model invariant: the pilot can expand or change it. Each characteristic has aspects. An aspect clarifies a characteristic rather than introducing an independent counter. The rule is “one indicator, one home.”

| Characteristic | canonical_id | Definition (one line) | Type (personal/environmental) | Status in the production calculation |
|---|---|---|---|---|
| Composure | `sobrannost` | Keeps attention and work on the chosen focus and returns to it after a distraction, within a slot and across a day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | Personal | In the profile; gates the stage |
| Agency | `agentnost` | Sets the direction of activity, makes decisions, and initiates changes while considering their consequences | Personal | In the profile; gates the stage |
| Worldview maturity | `zrelost` | The extent to which a person has thought through their views of themselves, the world, and development, as shown by the grounds for their decisions | Personal | In the profile; gates the stage |
| Systemic practice | `sistemnost` | Examines and changes the objects of activity using system descriptions | Personal | In the profile; gates the stage |
| Tool readiness | `osnashchennost` | The availability, suitability, and operational status of the tools used for the activity | Environmental | In the catalog; phase 2, no source yet |
| Clarity | `yasnost` | Integrates worldview and Systems Thinking into a working Artifact rather than repeating terms | Personal; `gate` in `PD.FORM.093` | In the profile; does not gate the stage (clarity bridge, decision of 15 October 2026) |
| Productivity | `produktivnost` | Value produced per unit of time | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Resourcefulness | `resursnost` | Ability to mobilize available resources for the activity | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |
| Curiosity | `lyuboznatelnost` | A sustained drive to make sense of the unfamiliar, seek new things, and ask questions without prompting, treating what is unclear as something to explore rather than a threat (the pilot chose option A of the Scale Specification, §11.1, on 20 November 2026 and chose the name on 21 November 2026; see §13.1.7) | Personal | In the catalog; excluded from the stage calculation by the pilot's decision of 20 November 2026 and from the graduate profile in `PD.FORM.093` by the pilot's decision of 21 November 2026; no source |
| Stress resilience | `stressoustoychivost` | Returns to a working state after an emotional disruption. For the measure and its boundaries, see `PD.FORM.093`, card 8, §3.2 (clarified on 21 November 2026 following the pilot's decision of 20 November 2026; previously “handles pressure without disrupting practice”) | Personal; `supporting` in `PD.FORM.093` | In the catalog; excluded from the calculation |

**Status key.** “In the profile” means exactly five personal characteristics, as the pilot decided on 15 October 2026. “Gates the stage” means the characteristic contributes to the stage minimum.

**Terminology clarification (identified by independent verification on 14 September 2026; updated on 31 October 2026).** “In the profile,” “gates the stage,” and “supporting” describe how a characteristic participates in this model's stage calculation (§13.3). They form a separate axis. In the “Status in the production calculation” column, “gates the stage” means “contributes to the stage minimum.” It does not reuse `gate` from `PD.FORM.093`, where the term means a composite condition for advancing to stage 5 (§5.4 of that document). The clarification of 21 November 2026 follows item 3 of the pilot's decision of 20 November 2026: the condition applies to stage 5, not to a qualification level, and threshold values are a matter for calibration. `PD.FORM.093` calls clarity a gate. This model includes clarity in the profile, but it does not gate the stage yet because of the clarity bridge, as decided on 15 October 2026. The column keeps the two statuses separate.

**Two meanings of “Tool readiness.”** The Platform state axis `belonging` (tiers T0–T4) uses the same display name. It is a different entity: what the System knows about the user, not a characteristic. On 13 September 2026, the pilot rejected renaming the characteristic because the name was already in use with the Composure practicum cohort. Context, not naming, distinguishes the two entities.

**Measurement structure (the “quartet” in `PD.FORM.088`, §2).** Both the v5 catalog and this v6 section measure each characteristic with four elements: characteristic / indicator / value (current + baseline) / potential (best demonstrated value and the conditions under which it was demonstrated). Characteristic, indicator, and value stay unchanged (see §13.2). The pilot defined potential on 20 November 2026, item 13 (`PD.FORM.088`, §2): track it for the bearer. Do not credit the person with a result produced by the pair unless the person's contribution to the decision can be identified. See §13.7, item 2, for how to record potential for each characteristic.

**General measurement rules (pilot decisions of 17 and 20 November 2026).** These rules apply to every characteristic in the catalog. Individual entries only link to the rules and describe what is specific to that characteristic.
1. **Bearer.** The person is the bearer of the learner stage. As the pilot put it on 20 November 2026, “They are like that even without the tools.” The pilot adopted three tests on 20 November 2026: remove the AI Environment for the full measurement window; if the trait remains, it belongs to the person. Keep the Environment and replace the person; if the trait remains, it belongs to the AI Environment. In the catalog, Tool readiness tracks that trait for the person–AI Environment pair (§13.1.5). If the trait disappears in both cases, it belongs to the pair. The development program builds an Iron Human (a person–AI Environment pair, `PD.FORM.001`), while the stage tracks the person's growth in the learner Role. The Iron Human has a separate draft ladder (IWE Mastery stages, §6.3). An Event in IWE is evidence about the pair by default. Credit the person only for their contribution to the decision. If that contribution cannot be identified, record the evidence for the pair and mark the person as having “no data,” not zero. The Scale Specification (Parts 6 and 10) clarifies that accepting an agent's proposal unchanged also yields “no data” on the person's contribution. Do not count evidence twice. Do not assign the same trait to two characteristics, but different traits from one episode (who chose the direction and on what grounds) can belong to different characteristics.
2. **“No data” is not a low value.** Zero Events in 30 days means “no data.” When there is no data, the person keeps their previous stage, as the pilot decided on 17 November 2026.
3. **Scope is not level (scale model, pilot decision of 17 November 2026).** The audience for an action or for passing on a Method (oneself, an inner circle, a community, or society) defines the scope coordinate. Older rubric items that describe only the audience size (“sets the agenda for the inner circle,” “I decide what others work on”) do not establish the characteristic's level. Passing on a Method can itself be evidence of Mastery.
4. **Pack and Scale Specification.** The Pack maintains definitions, aspects, boundaries, bearers, and accurate source statuses. The Scale Specification defines levels 0–5, thresholds, and annotation procedures. Calibration and stage calculation are separate work. Older rubrics (`cp.*`, `bh.*`, and the cards in `PD.FORM.093`) remain in place until they are replaced under the Scale Specification. The rubrics themselves flag differences from the definitions. A note marked “pilot decision” records a decision. Clarifications from the Scale Specification cite that specification.

**Profile membership and supporting characteristics.** The stage calculation (§13.3) treats catalog characteristics differently. It does not use curiosity at all (§13.1.7). **In the profile (pilot decision of 15 October 2026):** Composure, Agency, Worldview maturity, Systemic practice, and Clarity are the five personal characteristics. **Four gate** the stage by contributing to `min_lichn` and `v2`. Clarity belongs to the profile but does not gate the stage while the clarity bridge assigns everyone the minimum. Tool readiness is environmental and already appears in the catalog. It joins the profile in phase 2 once a source is available (§13.2). **Supporting:** Productivity, Resourcefulness, and Stress resilience use the same read point as the profile characteristics (the dashboard read contract, §13.7, item 4). The model tracks them alongside the others, but they **do not contribute to `stage_v6`** and cannot block it through `dormant-no-source`. Two of the three, Resourcefulness and Stress resilience, currently have no source (§13.2). Making all nine mandatory would make the formula permanently uncomputable, which would be a valid reason not to introduce it.

**Profile composition by phase (pilot decision of 15 October 2026).** The starting set in production consists of five personal characteristics with sources: Composure, Agency, Clarity, Worldview maturity, and Systemic practice. The decision calls these characteristics “mandatory.” Tool readiness joins the profile once a source is available (§13.2). Test each change to the set in a separate shadow run alongside the current calculation. Adding a characteristic can lower the stage (example: [3,4,4,4,4] → 4; with Tool readiness at 1 → [1,3,4,4,4,4] → 3).

#### 13.1.1 Aspects of Composure

> **Clarification of 17 November 2026 (pilot decisions; hypothesis pending calibration in PD.FORM.145).** The series “in a specific work item / over time / in the result” mixes two dimensions: scale (one work item or a series of work items) and timing. The target model describes Composure in windows (slot → day → week → month → quarter → year), each with a level of 0–5. The before, during, and after Phases apply to the slot. Consistently setting aside a slot for new learning (regardless of duration) and resuming after breaks remain aspects of Composure in windows of a week or longer. The number of hours is a separate condition in §13.3a. Composure does not assess how a person organizes their state; that belongs to the productive state (PD.FORM.038). The aspects below remain the current description until the calculation changes.

- **In a specific work item:** attentiveness, concentration, control over switching, and management of state and routine.
- **Over time:** systematic practice, the broad aspect that captures whether the practice is repeatable. Regularity, rhythm, and resuming after breaks clarify systematic practice rather than introducing separate counters.
- **In the result** (added on 13 September 2026): follows through to a result by producing an Artifact instead of stopping midway. This aspect reuses the same behavioral signals as the “over time” aspects (time tracking, time invested, and sustained practice) without introducing a new counter. **The boundary is structural, not technical** (see §13.1.6). This aspect has its own rationale within the stage model, regardless of the status of a related characteristic on another ladder. See §13.2 for the operational caveat about signals that overlap with a broken formula on the other ladder. This section defines the conceptual boundary; §13.2 describes what the sources can support.

Boundaries: Composure ≠ Agency. Agency sets the direction; Composure maintains progress in that direction. Composure ≠ Tool readiness: Mastery of tool use is not the same as tool availability.

#### 13.1.2 Aspects of Agency

Independent goal setting, initiative, autonomy in decisions, responsibility for decisions, course correction, and the scope of changes initiated. Agency does not mean “doing everything yourself.” Deliberately adopting someone else's goal or delegating to AI also demonstrates Agency. The criterion is who made the decision and on what grounds.

**Contribution to the decision.** The bearer of Agency and the rule for crediting a person's contribution follow the pilot's decisions of 20 November 2026 (§13.1, general rule 1). Part 6 of the Scale Specification defines what counts as the person's contribution: framing a task or choosing a direction, correcting or extending an agent's proposal, deliberately adopting someone else's goal and stating why, or delegating to AI and stating why. Assign a low value only when the choice is open: the agent asks rather than suggesting a direction. The pilot set the frequency of open choices on 20 November 2026. Current sources do not separately substantiate initiative or responsibility for decisions. Do not assign an Event-based proxy to either aspect. For levels, thresholds, and annotation procedures, see Part 6 of the Scale Specification. Calibration is separate.

**Four distinct objects (corrected on 21 November 2026).** (1) Agency as a characteristic is this catalog entry and `CHR.K.001`. (2) `cp.agt` is the current diagnostic slice: a self-assessment of the share of self-initiated actions. It does not measure the person's contribution to decisions. (3) The Profiler's `agency_idx` combines activity and regularity (slot regularity, activity, learning, responses to notifications, and tenure). It does not measure Agency, although `PD.FORM.093` uses it under that name in the graduate profile threshold. (4) `bh.agn` counts Work Product and Strategizing Events over 30 days. The owner of the stage calculation received the discrepancy and must distinguish “no data” from a low value. That owner decides whether to rename `agency_idx` or remove it from the graduate threshold. The need to distinguish where a proposal comes from and who makes the decision in Event records went to the owner of the related work. `MIM.M.004`, the delegation scale for qualification levels, is different in kind: it describes distribution of responsibility on an external qualification ladder, not personal Agency. It now uses the name “delegation” and does not belong to this catalog.

**Comparison with `PD.FORM.113` (21 November 2026; previously an open item).** `PD.FORM.113` describes a broad concept (desire + ability + responsibility, with scope up to humanity and an “Elite” cluster). The calculation does not use it. The desire to initiate and responsibility are aspects of this characteristic. “Ability” (resources, Mastery, and context) is not Agency. Tools belong to Tool readiness. The rest overlaps with other characteristics, whose definition owners check those boundaries. Scale levels (community, society, humanity) describe scope, not levels of Agency. Both documents distinguish Agency from activity, but `PD.FORM.113`, §2, makes that distinction by scale, which this model treats as scope. Here, the distinction rests on the person's contribution to decisions. The current gating measure of Agency (`cp.agt`, used in `PD.FORM.108` with a threshold of ≥4 for entry into Professional Development) is the narrower version.

#### 13.1.3 Aspects of Worldview Maturity

Thoughtful, well-founded, and consistent beliefs; willingness to revise them in light of new evidence; a connection between beliefs and activity; and Reflection on one's path. Counts of Reflection Events do not establish maturity. Sources are diagnostic assessments for cross-checking and conversation traces, as the pilot decided on 20 November 2026.

**What the scale measures (clarified on 21 November 2026; Scale Specification, Part 7; source selected by the pilot on 20 November 2026).** The scale measures the quality of the grounds for decisions, not the content of a person's worldview. The current slice `cp.wld` measures the Phase of the worldview arc (`PD.FORM.080`, §3). Those Phases map to stages, so using the Phase as a measure of maturity would derive the stage from itself. The source for Worldview maturity is conversation traces in which people make decisions and state their grounds. Follow the Scale Specification annotation procedure (Part 7, §7.7): export the data programmatically, annotate it independently and blind, have a Mentor review a sample, and run a monthly check without the agent. When the agent supplies ready-made grounds, follow §13.1, general rule 1.

Boundaries: Agency concerns who decided and whether they changed direction. Worldview maturity concerns the quality of the grounds they stated and how they revise them. Systemic practice concerns the description of the object that they use to decide. Do not count one episode twice as an Event.

#### 13.1.4 Aspects of Systemic Practice

Mastery of system Distinctions, model building, work with relationships and System levels, and attention to dynamics and consequences. The central aspect is using a system description to make a decision: justifying a choice, identifying effects and Constraints, and checking consequences. Completing an analysis is not enough on its own.

#### 13.1.5 Aspects of Tool Readiness

Functional coverage, information availability, integration among tools, accessibility and reliability, and configurability. Tool readiness describes the relationship between the performer and the Environment. It is a property of the working conditions, not an internal ability.

Boundary with Agency and Systemic practice: tool availability, suitability, and operational status → Tool readiness; ability to create tools and manage the Environment → Agency or Systemic practice; Mastery of using the Environment in work → Composure.

Boundary with Resourcefulness (§13.1.6): Tool readiness means having the necessary tools (a passive state). Resourcefulness means being able to mobilize them (an active quality).

**Tool Readiness Scale (pilot decision of 15 October 2026).**

| Score | Criterion |
|---|---|
| 1 | The person has no workspace of their own and uses only a bot or a browser. |
| 2 | The Environment is partial: the person has a browser assistant or a connected digital twin but no Repository of their own. |
| 3 | The person's own Environment covers the main work functions: planning and tracking, Knowledge and Memory, and an AI assistant. Day Open and Day Close (or their equivalents) work. Example: the IWE Template is installed and the AI Environment is available in a browser. |
| 4 | Everything in score 3. Tools are integrated, and data moves between them without manual transfer. The Environment receives updates and has no critical failures over a month. At least 50% of the Methods in the Lifestyle and Work Method Catalog (`LMS.M`) that have a tool in the Environment are set up and working. Example: the IWE Template is current and the installation check finds no critical omissions. |
| 5 | Everything in score 4. At least 80% of those Methods are set up and working. The Environment supports Configuration of rules, agent Roles, and Memory, and applies and retains those settings. |

Scores 3–5 describe what the Environment does (coverage, integration, reliability, and configurability). The IWE Template is an example, not a Requirement. An Environment from another provider with the same capabilities earns the same score (pilot decision of 20 November 2026, item 19). The bearer of Tool readiness is the person–AI Environment pair, the Iron Human (§13.1, general rule 1). Count a Method that is set up and works in the Environment, regardless of how often the person uses it. Frequency belongs to Composure, as does Mastery of using the Environment. The T0–T4 account tier is not a source here; it is a different entity with the same display name (§13.1).

#### 13.1.6 Clarity, Productivity, Resourcefulness, and Stress Resilience

These are separate characteristics imported from `PD.FORM.093` (§3.2, the eight characteristic cards: card 1 for Clarity and cards 6–8 for Productivity, Resourcefulness, and Stress resilience), as the pilot decided on 13 September 2026. They do not merge with existing characteristics. In particular, Clarity is distinct from Worldview maturity and Systemic practice: it concerns bringing both together in a concrete result now, not the grounds or the tool in isolation.

Clarity gates the 4→5 transition in `PD.FORM.093` (summary table in §3.1, composition rule in §5.4; baseline ≥4). Productivity, Resourcefulness, and Stress resilience are supporting characteristics (baseline target ≥3). A lower value does not block the transition, but it requires an individual plan.

**“Production capacity” is outside this catalog (a structural boundary, not a technical one).** `PD.FORM.093` defines Production capacity as a separate gating characteristic. It asks whether work reaches an Artifact at all, with a 0–5 scale based on the number of completed work items. Productivity is a different axis: how much value the person produces per hour. The two use different measurement intervals and cannot be compared directly. Production capacity gates the qualification level (the external ladder, §13.4), not the RCS stage in this document. **The decision: Production capacity stays out of the stage catalog because it belongs to another ladder, not because its formula is currently broken.** The fact that `production_capacity_idx` always returns 0 in production is a collector bug, not a reason to classify the characteristic differently. Fixing the bug does not move the characteristic into this catalog.

Separately, the “in the result” aspect of Composure (§13.1.1) **has its own rationale within the stage model**: following through to an Artifact is part of Composure. Its signals (`bh.inv`, `bh.met`) overlap partly with those of the broken Production capacity formula. That does not make either an aspect of the other. The two have independent rationales and use overlapping but distinct data, which is acceptable across different ladders.

#### 13.1.7 Curiosity (pilot decision of 20 November 2026; added on 21 November 2026)

The Pack uses the “Curiosity as a background disposition” marker (`PD.FORM.099`). The bearer is the person. For the person–AI Environment pair, the status is “not applicable” until a separate measure exists. The catalog includes Curiosity, but the stage calculation does not use it, as the pilot decided on 20 November 2026. The `PD.FORM.093` graduate profile does not use it either. On 21 November 2026, the pilot rejected expanding that profile from eight to nine characteristics. Boundaries: Worldview maturity and Systemic practice concern the quality of Understanding and its grounds; Curiosity concerns the drive to understand. Abandoning work for a new interest and using curiosity to avoid work concern Composure. The decision to create a Work Product concerns Agency. Interest in the moment is a state; the characteristic reflects the usual level over 4–8 weeks. Do not count questions prompted entirely by a schedule or exercise. Part 11 of the Scale Specification lists the unit of annotation, levels, and candidate sources. Calibration determines the thresholds and source.

### 13.2 Sources and Measurement Integrity

Each characteristic explicitly identifies its source: an automatically recorded Event, a diagnostic assignment, a self-report questionnaire, or no source. A norm without a source **does not activate** or feed recommendations (rule D4, unchanged). `PD.FORM.095` defines the semantics of `bh.*` Events and distinguishes behavioral data from diagnostics. This document assigns those existing Events to the relevant aspects without redefining them.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (Events defined in `PD.FORM.095`). Time for new learning (`bh.inv`) is a separate condition in §13.3a, not part of Composure. | Active |
| Agency | `bh.agn` (Event volume, with no indication of the initiator) + `cp.agt` (self-assessment) | Active as a technical source, but does not measure the person's contribution to decisions (§13.1.2). The target source is conversation traces: tasks people frame, decisions about direction, and corrections to agent proposals. The Scale Specification defines annotation (clarified on 21 November 2026). |
| Worldview maturity | `cp.wld` (diagnostics) | Active with a caveat: the slice measures the Phase of the worldview arc (`PD.FORM.080`, §3), not the quality of the grounds for decisions (§13.1.3). The v6 calculation does not use `bh.awr`. v5 uses it for accounts with no stage-log entry (§13.6), but it is not a source for Worldview maturity (§13.1.3). The target source is conversation traces that capture decisions and the person's stated grounds (pilot decision of 20 November 2026). |
| Systemic practice | `cp.int` (diagnostic self-assessment) | Active with a caveat: the rubric requires analysis of real situations, but the diagnostic question asks for self-assessment. `cp.knw` is informational and does not enter the calculation (clarified on 21 November 2026). |
| Tool readiness | Self-report questionnaire (installation version and components, failures in the past month, tool integration). The target source automatically collects the Template version and installation check results. | Planned for phase 2 of profile expansion. No current calculation (verified on 15 October 2026). |
| Productivity | Activity log over 4–8 weeks, in part self-reported | Active with a caveat: the Profiler counts the share of days with Day Open, not the value produced (verified on 20 November 2026). The `PD.FORM.093` “golden hour” rubric measures management of the productive state. For the two bearers and their measures, see `PD.FORM.093`, card 6, §3.2 (pilot decision of 20 November 2026; clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production (pilot decision of 17 July 2026). There is no active source for resource mobilization. The Profiler's technical indicator does not substantiate that measure. `PD.FORM.062` contains no Resourcefulness scale, only one line on mobilization (clarified on 21 November 2026). The measure is mobilization (`PD.CHR.008`, §2, scale 1–5); access to tools belongs to Tool readiness (pilot decision of 20 November 2026). The Profiler nevertheless calculates Resourcefulness from the share of days with WakaTime, as verified and noted in the pilot's decision of 20 November 2026. This does not measure mobilization. The issue went to the owners of the stage calculation and calibration (clarified on 21 November 2026). |
| Curiosity | — | No source. Candidate sources include new topics and research topics that lead to Work Products. See Part 11 of the Scale Specification and the calibration work for candidate sources and thresholds. |
| Stress resilience | Planned: recovery time (measure and accompanying signs in `PD.FORM.093`, card 8) | **`dormant-no-source`**. The code does not calculate it: `stress_resilience_idx` always returns `None`. Do not substitute a value. |

**Production finding of 13 September 2026.** Resourcefulness and Stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), have `dormant-no-source` status in `learning.characteristic_norm`. The dashboard (§13.5) must show “no data” for both instead of filling in scores.

**The “in the result” aspect of Composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`: the collector leaves `collected["work_products"]` empty. The `broken-zero` label applies to that specific qualification formula, not directly to the Composure aspect. The aspect has its own narrower calculation using `bh.inv`/`bh.met`, which work as expected.

### 13.3 Stage: Consistent Profile

> **The Architecture Gate is mandatory before writing the first code that implements this rule** in the stage evaluator (the v5 minimum matrix is in §12.3). The rule changes the System-level stage assignment algorithm. Editing the Pack formalization below does not require the gate. **The rule passed the Architecture Gate on 14 October 2026 and entered production on 15 October 2026** (`activity_hub/core/stage_v6.py::derive_stage_v6`, called by `stage_evaluator`). The starting set of mandatory characteristics follows the pilot's decisions of 15 October 2026. When the model owner accepted the implementation on 20 October 2026, it met §5.1, and the `cp` part of §5.2 followed the stricter wording above. The code did not implement the metric gate in §5.2(ii) or verification of the scope of changes in §5.2(iii). Those omissions block admission to the 4→5 transition pending the first candidate.

**Formula.** The Profile is a vector of scores for its characteristics (§13.1, integers 1–5). The formula below calculates the stage using only the characteristics that gate it. There are four today: Composure, Agency, Worldview maturity, and Systemic practice. Clarity is in the profile but does not gate. Supporting characteristics (Productivity, Resourcefulness, and Stress resilience) do not enter the formula. They appear separately on the dashboard (§13.7, item 4). Sort the gating scores in ascending order: v1≤v2≤…≤vn (n=4 today and changes when the set changes). `min_lichn` is the minimum among the personal characteristics that gate. Tool readiness currently belongs to neither v1..vn nor `min_lichn`: it is in the catalog, with no source until phase 2. This rule does not change how Tool readiness will participate once a source exists. See §5.1 for the assignment procedure (two paths and stage 5), decided on 31 October 2026 and not yet integrated at that point.

```
stage_v6 = min( v2 , min_lichn + 1 )
```

The formula has the same form for any set of gating characteristics. It does not fix n, but its **value** depends on the set: adding or removing a characteristic can change the second-lowest score, `v2`, and `min_lichn`. The formula is total for profiles with at least two gating characteristics and monotonic: increasing any score cannot lower the result. It does not cover `n < 2`. If the set ever drops below two, that requires a separate decision outside this version.

Examples (four gating characteristics; Clarity is in the profile but does not affect the result; examples with Tool readiness return in phase 2):
- Composure=3, Agency=3, Worldview maturity=5, Systemic practice=5 → sorted [3,3,5,5] → `v2=3`, `min_lichn+1=4` → **stage_v6=3**
- Composure=1, Agency=5, Worldview maturity=5, Systemic practice=5 → [1,5,5,5] → `v2=5`, `min_lichn+1=2` → **stage_v6=2**
- Composure=4, Agency=4, Worldview maturity=4, Systemic practice=4 → [4,4,4,4] → `v2=4`, `min_lichn+1=5` → **stage_v6=4**
- Composure=2, Agency=4, Worldview maturity=4, Systemic practice=4 → [2,4,4,4] → `v2=4`, `min_lichn+1=3` → **stage_v6=3**

**Proposed Composure Requirement by window (17 November 2026, PD.FORM.145, §5; inactive pending calibration).** Stage 2 requires level ≥3 in the slot window; stage 3, in the day window; stage 4, in both the week and month windows; stage 5, in the quarter window for two consecutive quarters. Stage 1 has no Requirement. This proposal is stricter than the formula above, which allows Composure to be one point below the stage. Calibration addresses the relationship between the two. The formula above remains in effect.

**Consistency is a flag, not a blocker.** A spread of `vn−v1 ≥ 3` flags the Profile as “inconsistent.” This is a diagnostic finding, not a separate stage. It lowers confidence, and the lowest characteristic becomes the growth Priority, replacing the former bottleneck designation. Inconsistency does not take away the stage.

**Agency gate for 4→5.** Stage 5 (Proactive) additionally requires Agency ≥4. At stages 1–4, Agency contributes on the same terms as the other characteristics, with no separate threshold. With the current set, this condition already follows from the formula: `min_lichn ≥ 4` at stage 5. It remains explicit in case the set changes.

**§13.3a Time for new learning and additional stage conditions (pilot decision of 15 October 2026).** The final stage is the minimum of three independent calculations: the characteristic Profile (formula above), time for new learning, and Method Mastery. Each calculation returns a stage from 1 to 5 or `null`. If an enabled condition is unknown, the result is `null`.

Time for new learning is the average number of hours per week spent on self-development. It includes tracked slots, self-reports at Day Close and Week Close, and completed lessons. It excludes programming done for work.

| Stage | Norm |
|---|---|
| 2 | ≥ 4 hours/week over 4 weeks |
| 3 | ≥ 6 hours/week over 8 weeks |
| 4 | ≥ 10 hours/week over 12 weeks |
| 5 | ≥ 10 hours/week over 24 weeks |

There are no cumulative hour thresholds. For now, the condition serves as a recommendation and a question to ask the person. It does not contribute to the final minimum until the System can tell whether time tracking is connected, when it started, and whether it covers the full window. Without that signal, it cannot distinguish “not tracked” from “zero hours.”

Mastery of the Methods in the Lifestyle and Work Method Catalog does not contribute to the minimum until the minimum set of Methods is approved.

**Missing data is a hard rule, not a reduction in confidence.** If a gating characteristic has no signal (`needs_refresh`; see §13.1 for the set), return `stage_v6 = null` until the data is available. Do not calculate a stage at lower confidence. Missing Clarity does not invalidate the stage because Clarity does not gate it. The v5 stage remains in effect (see `rcs_version`, §13.6). Do not invent values or hide missing data by lowering precision. The reference to lower confidence in §13.6 applies to trust in a stage **already assigned**, not to assigning a stage when gating data is missing.

**Partial Profile when `stage_v6 = null`.** A `null` stage does not mean a blank dashboard. Show each characteristic in the Profile with its own value or an explicit `null`, so the viewer can identify the missing data. Show all three supporting characteristics regardless of `stage_v6`. Hide only the derived stage result.

**Stress resilience stays outside the Profile for a reason.** It is already `dormant-no-source` (§13.2) and is therefore supporting (§13.1). If it gated the stage, `stage_v6` would be `null` for everyone all the time, defeating the purpose of the formula. The same rationale applies to Resourcefulness.

**R1 (pilot decision of 13 September 2026; implemented on 15 October 2026).** The new formula replaces `check_rcs_stage()` directly. It does not introduce a separate **user-facing** `stage_vnext` field that remains in the database alongside the production calculation for weeks. Nor does it require a formal comparison on real profiles as a **separate Decision Gate before switching**. The v6 implementation switches the algorithm atomically after the Architecture Gate. The formula has been in production since 15 October 2026. v5 remains available for accounts without a stage-log entry (§13.6). Acceptance testing during the rollout catches discrepancies, rather than a separate Decision Gate before the switch. This decision concerns the order of work and what users see, not whether to perform routine engineering checks. **Clarification of 14 September 2026:** a shadow or test run on historical data **before** switching is standard engineering practice when replacing a calculation. The decision rejects `stage_vnext` as a separate, long-lived parallel path with its own Decision Gate, not the shadow run.

**R2 (pilot decision of 13 September 2026; implemented on 14 October 2026 in `PD.FORM.093`, §5.2, card 4) — Narrow the regularity formula (`regularity_idx`) for the 4→5 gate calculation (§5.4).** **The rationale was corrected on 14 September 2026:** `cp.skl` is not part of the regularity formula. It appears in Composure, Production capacity, and Productivity (§5.2, cards 3, 5, and 6). Regularity (§5.2, card 4) and Composure (§5.2, card 3, `composure_idx`) use the same automatically computed composite input: weekly hours spent on Self-Development Methods (WakaTime/LMS) and regularity of slot planning (`day_open_completed`/`day_close_completed`). They differ primarily in the observation window (shorter for Composure, explicitly 12 weeks for regularity) and one regularity-only element: a four-week streak of autonomous activity (`wp_created.initiator=self` with no external triggers). The pilot decided to narrow regularity to elements not covered by Composure: the 12-week window and the autonomous streak. The decision does not recalculate 4→5 thresholds or merge the characteristics. **This redefines the concept, not only the formula.** Regularity in `PD.FORM.093` changes from “Composure plus a longer window” to “sustained autonomous practice over a longer period,” without duplicating Composure inputs. The `≥4` threshold and the gate structure in §5.4 stay unchanged. `PD.FORM.093`, §5.2, owns the formula; this section records the decision and its rationale for both documents.

### 13.3b Activity Path (pilot decision of 31 October 2026)

**The pilot approved the path on 31 October 2026, and it went live on 8 December 2026.** `STAGE_TWO_PATHS=0` restores the previous calculation. The Activity Path applies `stage = min(v2, min_lichn + 1)` (§13.3) to characteristics measured through behavior and working Artifacts, without diagnostic slices. The set is **Composure, Agency, and Clarity**. **Clarity remains optional:** the clarity bridge gives everyone the minimum (pilot decision of 15 October 2026; see §13.3 and `OPTIONAL` in the calculation). The path therefore calculates the stage using Composure and Agency. The main production calculation currently uses four gating characteristics (§13.1). The Activity Path shows Clarity separately and excludes it from the minimum until the bridge changes. Including Clarity in the path minimum changes results and requires a shadow run. By definition (§13.1), Worldview maturity and Systemic practice show up in the grounds for decisions and in system descriptions, so they stay on the Diagnostic Path. The Activity Path does not assign stage 5 (§5.1, §5.2). Under the missing-data rule (§13.3), a missing signal for a characteristic required by the path yields `null` instead of a calculation on incomplete data. Diagnostics then determine the stage. The pilot decides changes to the set, and each change requires a shadow run alongside the production calculation (§13.6).

Switch the production calculation after a shadow run covering all participants who consent, with a table showing “stage before → stage after.” The first production run does not send growth notifications. The Architecture Gate decision `DRR-archgate-stage-monotonic-no-gate` records the rationale and risks.

### 13.4 Three Distinct Ladders

The model calculates only the **stage** defined in §13.3 (five values; in production since 15 October 2026; status `draft`, `implementation_status: partial`). It is not the same as:
- **Qualification level** (eight levels, from Learner to Revolutionary). The methodology council decides the level based on the defense and demonstrated results. The learning System sends the confirmed level to the Platform. The [qualification system](../qualification/PD.QUAL.001-qualification-system.md) describes the procedure and its mapping to initial Platform statuses. PD.FORM.105 describes the characteristics of a qualification level.
- **Scope of changes** (a separate 1–6 scale, used as a gate for the 4→5 transition in `PD.FORM.093`).

Sources often conflate the ladders. Production capacity (§13.1.6) illustrates the issue: it gates the qualification level, not the stage.

### 13.5 Attention–Worldview–Mastery–Systems Cascade

This is an explanatory Projection, not a formal mapping from each column to a characteristic. The pilot decided on 13 September 2026 not to force a mapping for the Mastery column. Read the cascade through the practicums: S0 “Rhythm” introduces Attention; S1 “Composure” strengthens Attention and introduces Worldview; S2 “Agency” strengthens Worldview and introduces Mastery; S3 “Systemic Practice” strengthens Mastery and introduces Systems. Growth accumulates rather than switching tracks. Nothing drops out along the way, and stage confirmation considers all characteristics together, not just one.

The gap between a practicum's name and its actual focus predates this model. S1 and S2 target `cp.wld` and `cp.skl`, respectively. The Composure practicum demonstrates that this is a deliberate cumulative design, not an error.

### 13.6 Versioning and Backward Compatibility

- **Distinguish the stage version from the survey version.** The self-assessment log uses a field also named `rcs_version` to store the version of the survey text (`v5.0`, then `v6.2` from 20 December 2026, §6.1), not the stage calculation model.
- `rcs_version`: `v5.0` (§1–12) and `v6` (this section; in production since 15 October 2026) coexist. In the digital twin (`3_derived.3_4_qualification`), `rcs_version` explicitly identifies the stage version. `v6` comes from `learning.stage_transitions`. `v5` is the Profiler's previous ladder for accounts without a log entry. Do not rewrite existing `cp_assessments`. A v6 assessment is a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renaming and consolidation** (for example, renaming the delegation scale in §13.1.2; the Agency consolidation of 13 September 2026 was reversed on 21 November 2026) go only through the `canonical_id` + `alias_name` layer. **Use a separate physical satellite table**, not a `registry-view` or **new nullable fields in `learning.characteristic_norm`**, which would still require changing an active table's schema and backfilling it. The satellite table contains `(catalog_version, canonical_id, alias_name, legacy_key)`. The minimum schema requirements are: the primary key `(catalog_version, canonical_id, alias_name)` identifies the row; a separate **`UNIQUE (catalog_version, alias_name)`** constraint ensures that each alias resolves to exactly one `canonical_id` per catalog version. The primary key alone does not prevent the same alias from pointing to different `canonical_id` values. Conversely, one `canonical_id` can have multiple `alias_name` values (for example, Agency aliases include `cp.agt`, `agency_idx`, and `CHR.K.001`). Both key constraints allow that. Records for a `catalog_version` are immutable after publication. A new consolidation creates a new version rather than rewriting the past. Existing readers (`dt_calc.py`, `cp_assessment.py`) keep using legacy keys until a separate decision switches them. The satellite table adds a mapping without migrating primary data. This is a backward-compatible **rollout**, not a guarantee of no schema changes. Switching the primary key, uniqueness or foreign-key constraints, or API contracts to canonical IDs may be necessary later. If so, that is a separate, potentially breaking implementation decision.
- Deterministic derivation: `cp_scores` + `bh` metrics → v6 Profile with a confidence field for each characteristic that receives a score. Confidence expresses trust in a value the System has already assigned, based on source freshness and similar factors. A missing signal for a gating characteristic triggers the stricter rule in §13.3: `stage_v6 = null`, not low confidence.
- Stages 1–4: two independent paths (§5.1, since 8 December 2026). Diagnostics do not hold back assignment. The System does not assign a stage to someone qualified as Worker or higher. Without data, it assigns stage 1. Stage 5: the §13.3 formula can return 5 when all four characteristics score high, but the System can record it only if the `cp` stage is at least 5 and a fresh `cp.agt` equals 5. Under the decision of 20 October 2026, this currently means a score of 5 on all five slices. Section 5.1 (31 October 2026) and the acceptance decision of 20 October 2026 specify “only through diagnostics and the composite gate in §5.2.” The code does not implement parts (ii) and (iii) of the §5.2 gate in either `main` or the development branch. Profile inconsistency remains a flag (§13.3, “Consistency is a flag, not a blocker”).

### 13.7 Open Items Before Implementation

1. Resourcefulness: reactivation from `dormant-no-source` by connecting a scale from `PD.FORM.062` to the calculation requires a separate decision and is outside the current scope.
1a. Stress resilience: reactivation from `dormant-no-source` by introducing a self-report questionnaire (GAD-7 is planned) needs the same kind of decision as item 1, but separately. The integration mechanisms differ: checking an existing scale versus adding a new questionnaire. **Clarification:** GAD-7 measures anxiety symptoms, not Stress resilience directly. Using it as a source requires a separate justification for how to interpret it.
1b. **The derivation procedure is not fully specified.** §13.3 and §13.6 define the formula and the confidence rule but do not provide a consistent procedure for reducing raw signals to an integer score of 1–5 for each sourced Profile characteristic. The procedure needs weights, freshness windows, and specific `needs_refresh` thresholds. The initial description of Tool readiness (§13.1.5) gave qualitative aspects only. This does not prevent publishing the section as `draft` or `not_implemented`, but the procedure is a mandatory part of the Cascade Map and is not already specified. **Update of 15 October 2026:** §13.1.5 now defines the Tool Readiness Scale. Composure, Agency, and Clarity require conversion rules for the v6 scale before they enter the calculation. Graduate profile values (`PD.FORM.093`, a separate ladder) are candidates only.
2. “Potential” (§13.1, the `PD.FORM.088` quartet): the pilot defined it on 20 November 2026, item 13, as the best demonstrated value and its conditions, tracked by bearer (`PD.FORM.088`, §2). Only the recording format for each catalog characteristic remains open: fields, window, and conditions of demonstration. This belongs to the Scale Specification and stage calculation work (clarified on 21 November 2026).
3. The Cascade Map covers routing all affected Artifacts for updates (the bot, `activity-hub`, the Template rubric, guides, and practicums) and the Migration strategy for existing v5 profiles to v6. This section does not specify that work.
4. The Cascade Map specifies a unified Characteristic Dashboard. It provides a read contract for practicums and guides instead of direct reads from `cp`, `bh`, or `PD.FORM.093`. Implementation is outside the current scope.
5. Collection of telemetry for aspects marked ⚠ in the v5→v6 mapping starts with the v6 Release, without backfilling. Use aggregate proxies until separate Events exist.
6. ~~Update the regularity formula in `PD.FORM.093`, §5.2, card 4 (§13.3, R2).~~ — **Completed on 14 October 2026.** See R2 above.
7. Document maintenance is **complete**: `updated` was refreshed, v6.0 (formerly v6.0-draft) was added to the Roadmap (§9), `related` and `source` now include `FORM.095`, `FORM.113`, and `FORM.143`, and the Pack Navigation Map (`PD.MAP.001`) reflects the change. **The frontmatter `version` deliberately stayed at `v5.0.1`, then `v5.0.3`, until 31 October 2026**, because it identified the active calculation. Section 13 entered production on 15 October 2026 (`implementation_status: partial`), so the rationale that §13 was unimplemented no longer applied. The pilot raised `version` to v6.0 on 31 October 2026. The frontmatter is to use v6.1 when the two-path rule (§5.1) enters production. There is no separate table of contents or section index. The `##` and `###` headings provide navigation, so a table-of-contents update is not applicable.
8. **Requires a separate implementation review.** `PD.FORM.143` (Actor normative profile notation (NORM.axis.state.chr)) and `characteristics-by-state-draft.md` already use “nine families, A–I.” Family A lists the old set of eight characteristics from `PD.FORM.093`: Clarity, Agency, Composure, regularity, Production capacity, and three supporting characteristics. That list treats regularity as a separate entry and puts Production capacity on the same list rather than distinguishing it as a characteristic of another ladder. This is not a competing catalog: families A–I describe qualification levels and follow `PD.FORM.093`. The wording of family A needs updating to reflect this section and the change to `PD.FORM.093`, §5.2 (R2, §13.3). The Cascade Map covers that update.

## 14. Working with AI by Stage

### 14.1 Three Modes of Working with AI: Learner → Professor → Team

As a person advances in the Personal Development Program, both their interaction technique and their stance toward the model change. The three modes can coexist, but each tends to take priority at particular stages.

#### Learner Mode (Stages 1–2)

Use AI primarily for explanations, examples, and answers to questions. The main task is to gain Knowledge you do not yet have.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** The illusion of Understanding without actual Understanding (→ antipattern M-080). Getting an explanation feels like understanding it. Test yourself: can you explain it to someone else in your own words without AI?

**How to develop:** After reading the AI explanation, close the window and write what you understood in your own words. Then compare it with the answer.

#### Professor Mode (Stages 3–4)

Use AI as an Intellectual Partner to test your hypotheses, find weak points in your reasoning, and consider more alternatives. Bring your own position and use AI to sharpen it.

**Interaction pattern:** “Here is how I understand X. Find a weak point,” “I think that... What have I missed?” “What alternatives are available in this situation?”

**What changes from Learner mode:** You bring a position rather than just a question. AI acts as a mirror and a challenger rather than a source of Knowledge.

**Risk:** Accepting AI criticism without evaluating it yourself (“If AI found a weak point, it must be there”). AI criticism is a hypothesis, not a verdict. You make the final judgment.

#### Team Mode (Stages 4–5)

Use AI to help complete real tasks and produce Artifacts, such as code, text, analysis, and structured material. Act as the producer and editor: set the direction, assess the result, and accept or reject each Iteration.

**Interaction pattern:** “Write a first version of X using this reasoning,” “Revise section Y to account for Z,” “Suggest three ways to phrase this and justify each one.”

**What changes:** The focus moves from discussion to producing a real Work Product. The cycle is assignment → result → Assessment → adjustment → next assignment.

**Risk:** Loss of authorship. AI produces a Work Product without the user thinking it through. Test the Exoskeleton boundary (→ LMS.M.018, PD.METHOD.091): “Can I explain the reasoning behind this result without saying ‘AI did it that way’?”

#### Summary of the Three Modes

| Mode | Stage | User stance | AI Role | Main risk |
|-------|---------|---------------------|---------|-------------------|
| Learner | 1–2 | Recipient of Knowledge | Teacher/encyclopedia | Illusion of Understanding (M-080) |
| Professor | 3–4 | Holds a position | Partner/critic | Treating AI criticism as truth |
| Team | 4–5 | Producer of Artifacts | Co-performer | Loss of authorship (M-077) |

You can use all three modes in one Session. Know which mode you are using at any given moment.

### 14.2 How the Modes Relate to Personal Development Program Stages

The Method applies from stage 2, when the person begins to use AI tools regularly. At stage 1, introduce the basic Distinction between an Exoskeleton and a prosthesis.

| Stage | Priority element of the Method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | Distinction M-081 (actor versus observer) | From “threat or savior” to a first concrete use |
| Practitioner (2) | Context + Prompt + Request triad (PD.METHOD.024) and the Distinctions in M-077/M-080 | From “just asking” to deliberate interaction |
| Systematic (3) | Professor mode (§14.1) and the model as a mirror (D.168) | From “get an answer” to “test my thinking” |
| Disciplined (4) | Team mode (§14.1) and the Exoskeleton boundary (PD.METHOD.091) | From “interact” to “produce Artifacts with AI” |
| Proactive (5) | All elements, plus passing the culture on to others | Deliberate, systematic work and explaining the Method to others |

**Key transition 2→3:** Professor mode appears. The user approaches AI with a position rather than just a question. This is a visible marker of growth.

**Key transition 3→4:** The user maintains the Exoskeleton boundary in Team mode, producing real Artifacts without losing authorship.

**Meme M-081**, “AI is either a threat or a savior,” comes from the earlier antipattern table for Addressing AI (PD.METHOD.024). Move past it by treating AI as a tool in the Environment, not an actor (Distinction D.207), and by using Team mode, where the user acts rather than observes.
