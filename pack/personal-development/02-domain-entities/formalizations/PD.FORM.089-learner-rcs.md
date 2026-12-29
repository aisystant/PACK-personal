---
id: PD.FORM.089
name_en: Learner RCS
type: domain-entity
status: draft
summary: 'Role Characterisation Space (RCS) for the learner: race car ontology (Driver + Machine),
  4 Personal Development (LR) nodes (thinking, self-development, IWE management, and IWE creation),
  7 Attestor bh characteristics (bh.sys/inv/met/awr/agn/scl/stb), and 13 Diagnostician cp slices
  (cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj).
  A person in the learner role can receive one of five stages. The two-path calculation has been in effect
  since 8 December 2026. Under the procedure adopted on 18 December 2026 and pending rollout, the Assessor
  automatically assigns stages 1–4 based on verifiable requirements and provides self-assessment recommendations.
  The Diagnostician uses a checklist-based questionnaire, and the mentor assigns stages independently.
  Only a human mentor assigns stage 5 (§5.2). Stage 5 marks advanced completion of LR and readiness for
  Work Development (RR). It also requires the Proactive metric profile and verified real change under FORM.093.
  The two IWE mastery axes, cp.iwe and cp.cre, guide recommendations and do not block stage assignment.
  Formalism: FPF A.19 U.CharacteristicSpace. §13 (v6.0, implementation_status: partial) describes the unified
  characteristic catalog (bh/cp plus 4 characteristics from FORM.093, and curiosity since 21 November 2026)
  and the consistent profile rule for stage assignment. The formula has been in production since 15 October 2026.
  Accounts without a stage log entry still use v5 (§13.6).'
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

The RCS uses four terms that answer different questions about the creator. They may look interchangeable, but each serves a different purpose.

| Question | Term | Example |
|--------|--------|--------|
| **What is the creator made up of?** | **Node** | Organism, repositories, agents |
| **In what direction does the creator develop?** | **Axis** | Worldview / mastery (Driver); database / software (Machine) |
| **What does the Machine calculate automatically from events?** | **bh characteristic** (bh. = behaviour) | bh.sys, bh.inv, bh.met — 7 Attestor metrics |
| **How does the Diagnostician assess potential in a conversation?** | **cp slice** (cp. = capacity) | cp.rhy, cp.wld, cp.int — 13 Diagnostician slices |

A node is a physical object. An axis is a direction of development. A bh characteristic is a continuously updated measure of behaviour based on events. A cp slice is a point-in-time assessment of potential against a rubric. Each concept answers a different question.

### Race car ontology

For diagnosis, the **Race Car** analogy describes the combined system of a person and their Intellectual Work Environment (IWE): the Driver is the biological human, and the Machine is the IWE. The creator is a role the person performs, not the combined system that supports the role. Different evidence shows how the Driver, the Machine, and the pair develop:

| Object | How it develops | Who develops it |
|--------|-----------------|---------------|
| **Driver** | Trains to develop worldview and mastery | The person, through the Personal Development (LR) program |
| **Machine** | Grows as the person adds to the pack, environment, and agents | The person, when designing their IWE |
| **Race Car** | The Driver and Machine learn to work together in practice | The person and IWE, through work on real projects |

**Developing the person ↔ IWE operational projection** = developing the Driver + creating the IWE + verifying what they can do together.

### Driver nodes

```
Person (Driver):
  Organism                         — body, rhythm, energy
  Personality:
    Thinking mastery               — worldview, systems distinctions ← LR
    Applied mastery:
      Self-development mastery     — learner role, M001–M008 ← LR
      IWE management mastery        — ORZ rituals, exocortex, agents ← LR (cp.iwe)
      IWE creation mastery          — pack design, new methods, MCP tools ← LR (cp.cre)
      Professional methods         — domain methods (outside LR)
      Other applied mastery        — sports, languages, crafts, etc. (outside LR)
```

> **LR develops four nodes:** thinking mastery, self-development mastery, IWE management mastery (cp.iwe), and IWE creation mastery (cp.cre).
>
> IWE management and creation are **two independent axes of IWE mastery**. They develop in parallel. A person can be User-3 (confident user) and Developer-0 (not yet creating), or User-3 and Developer-1 (confident user and beginner creator). Both axes **guide recommendations**: the Tailor uses them to select content and make recommendations, but they do not block learner stage assignment (see §5).

### Machine nodes

```
IWE (Machine):
  Repositories (database)          — packs and DS files: formalized knowledge
  Environment (software)           — VS Code, Git, hooks, configurations, protocols
  Agents                           — models + settings + MCP tools
```

### Development axes

| Object | Input → Axis | What changes |
|--------|-------------------|--------------|
| **Driver** | Theory → **worldview** | How the person sees themselves, the world, and roles |
| **Driver** | Methods → **mastery** | What the person can do reliably |
| **Machine** | Information → **database** | Accumulated formalized knowledge |
| **Machine** | Tools → **software** | Environment, scripts, and agent skills |

### Control loop (stage determination)

On 31 October 2026, the pilot decided (`DRR-archgate-stage-monotonic-no-gate`) that stages 1–4 use **two independent paths**: an activity calculation by the Attestor and a diagnosis by the Diagnostician. The higher result wins. Diagnosis can raise the stage but cannot hold it back. The stage does not decrease automatically. Status: the pilot adopted the rule on 31 October 2026. The production calculation switches when the rule is enabled. Until then, the v5 dual gate applies.

```
bh characteristics (Attestor, automatic)      → activity path  → stage
cp slices (Diagnostician, on request)         → diagnosis path → stage   (result = higher value)
```

1. The Attestor calculates the activity-based stage (§13.3b) from Activity Hub events and work products.
2. The Diagnostician asks up to five questions, assesses potential using cp slices, and assigns a diagnosis-based stage (§5.1).
3. Only a human mentor assigns stage 5. The Diagnostician determines readiness, and §5.2 describes the composite gate. The activity calculation does not assign this stage.
4. The Attestor detects regression and tells the participant without changing their stage (§5.1).

**What changed and why.** Until the decision on 31 October 2026, the model specified a dual gate. It remained in production until 8 December 2026. The result was the lower of the activity and diagnosis results. This prevented stage assignment based solely on activity frequency, but it held back participants who were making progress without notifying them. A diagnosis can become outdated before it reflects the person's progress. In one case, from 16 to 30 October 2026, the participant did not receive the notification that their stage was held back. The activity calculation captures the frequency and volume of behaviour, while diagnosis assesses potential. Either path can now raise the stage on its own. Stage 5 eligibility still requires diagnosis.

### Two measurement tools

| Tool | Codes | When | Method | What it measures |
|------------|------|-------|-------|--------------|
| **Attestor** | **bh.*** | Continuously, with weekly assessments | SQL queries against Activity Hub, §12 | Behaviour: frequency, volume, and regularity |
| **Diagnostician** (MIM.R.009) | **cp.*** | On request, when determining a stage | Up to five questions + §4 rubrics, artifact audit | Potential: depth of understanding and quality of the Work Rhythm (ORZ) |

### Problem and solution

**Problem.** PD.FORM.003 and PD.FORM.080 describe learner stages (1 Sporadic → 5 Proactive) as a flat list of narrative states. In practice, a decision such as “stage = N” is not reproducible. Two diagnosticians can assign different stages to the same person.

**Solution.** Use a **multidimensional profile** based on FPF A.19 `U.CharacteristicSpace`. Separate automatic bh metrics (Attestor) from diagnostic cp slices (Diagnostician). Use an explicit rule to calculate the stage from the profile (§5).

**Three effects:**
1. **Diagnosis is reproducible.** Procedure: bh signal → cp rubrics → stage + bottleneck.
2. **The weakest point is visible.** The bottleneck sets the focus for the quarter.
3. **The RCS part of the composite Disciplined → Proactive gate** requires stage 4 under §5.1 and the cp criteria in §5.2. The full stage 5 gate adds two checks from PD.FORM.093 (§5.2).

---

## 2. RCS structure: 13 cp slices (Diagnostician assessment)

> **Principle.** Each cp slice assesses a specific creator node using a 1–5 rubric. A slice is not a node: a node is a physical object, and a slice measures potential.
>
> **TTL rule.** The four core slices `cp.rhy`, `cp.wld`, `cp.skl`, and `cp.int` expire after **6 months**. They must be current to confirm the current stage or any increase. Since 20 October 2026, the same rule applies to `cp.agt`: the pilot added it to the minimum requirements for all stages (§5.1). If the core profile expires, the current assessment becomes indeterminate and requires a new diagnosis. The historically attained stage remains on record.

| Code | Slice | What it assesses | Node | Status |
|-----|------|-------------------|------|--------|
| **cp.rhy** | Rhythmicity | Practice regularity: frequency, rhythm, and recovery after a lapse | Organism | **mandatory** |
| **cp.wld** | Worldview | Maturity of the person's systems perspective (worldview arc, FORM.080 §3) | Thinking mastery | **mandatory** |
| **cp.skl** | Self-development mastery | Mastery of M001–M008: depth and automaticity of use | Self-development mastery | **mandatory** |
| **cp.iwe** | IWE management | ORZ rituals, pack and DS structures, knowledge routing, Week Close and Month Close | IWE management mastery | informational (recommendation axis) |
| **cp.int** | Systems Thinking | Use of distinctions: role, system, boundary, emergence | Thinking mastery | **mandatory** |
| **cp.agt** | Agency | Share of self-initiated actions and independence in decision-making | Behavioural gate (§5.2) | **mandatory** (since 20 October 2026; previously only for the 4→5 transition) |
| **cp.cre** | IWE creation | Pack design, MCP tools, and protocol extensions | IWE creation mastery | informational (recommendation axis) |
| **cp.knw** | Systems knowledge | Mastery of state-of-the-art (SoTA) methods in the domain | Professional methods | informational |
| **cp.env** | Environment and surroundings | Deliberate management of the physical and digital environment | Environment (IWE.Environment) | informational |
| **cp.auto** | Autopilot | Depth of use of AI agents as autopilot | Agents (IWE.Agents) | informational |
| **cp.exo** | Exoskeleton | Use of IWE to augment thinking rather than replace it | Environment + agents | informational |
| **cp.cult** | Culture and transfer | Passing on methods and worldview to others | Supersystem (community) | informational |
| **cp.traj** | Trajectory and reflection | Deliberate management of one's own development trajectory | Personality (reflection) | informational |

**Mandatory for stage calculation:** cp.rhy, cp.wld, cp.skl, cp.int, cp.agt (agency has been part of the minimum for all stages since 20 October 2026).
**Informational (contribute to the profile, do not block stage assignment):** cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, cp.traj.

> **v5.0 decision (17 May 2026):** cp.iwe and cp.cre, the two independent axes of IWE mastery, changed from mandatory to informational. The five narrative maturity levels of the learner stage ladder and the IWE mastery stages (two axes with three names each: User 1–3 / Developer 1–3) are different scales. A hard gate on cp.iwe conflated them. The Tailor now uses cp.iwe and cp.cre as **recommendation axes** for content (see §6.3). The core profile `cp.rhy`/`cp.wld`/`cp.skl`/`cp.int` limits stages 1–4. `cp.agt` additionally blocks only the 4→5 transition. *(The pilot superseded this rule on 20 October 2026: `cp.agt` is part of the minimum at every stage, §5.1.)*

---

## 3. Four elements of each slice (PD.FORM.088 §2)

Each cp slice has four elements:

| Element | What it records |
|---------|-----------------|
| **Characteristic** | A property of the person as a system that the assessment focuses on |
| **Indicator** | The selected scale and unit of measurement |
| **Value** | Two numbers: **current** (point in time) and **baseline** (stable level, smoothed over 4–8 weeks) |
| **Potential** | The best demonstrated value and the conditions under which the person demonstrated it. The record follows the person who demonstrated it (pilot decision on 20 November 2026, item 13; `PD.FORM.088` §2) |

**Goal formulation rule:** every LR goal for a slice must state what it aims to change:
- “Raise the **baseline** of cp.rhy from N to M over the quarter” → cp.skl/cp.iwe (methods)
- “Expand the **potential** of cp.int from N to M over the year” → cp.wld/cp.int (fundamental development)

Reject goals based on the current value alone. They react to noise (PD.FORM.088 §2.1).

---

## 4. cp slice definitions

> **MVP constraint:** specific scales and thresholds are drafts. The next iteration adds the final version with all test tasks and the measurement algorithm (§9 Roadmap).

### cp.rhy — Rhythmicity

| Element | Value |
|---------|----------|
| Characteristic | Regularity of self-development practice: rhythm, frequency, and recovery |
| Indicator | Average practice days per week (4–8-week rolling average) + longest gap |
| Value (current) | Practice days in the current week |
| Value (baseline) | 4–8-week rolling average |
| Potential | Daily practice as a lifestyle, with a maximum gap of one day |

**Rubric for baseline indices 1–5.**

| Index | Days/week | Operational baseline signs |
|--------|:------:|--------------------------------|
| **1** | ~1–2 | Sporadic bursts. No weekly pattern. Lapses last months. Recovery takes at least a month |
| **2** | ~3 | Tries to practise regularly. Keeps at least 1–2 fixed slots each week. Lapses and recovery each take 2–3 weeks |
| **3** | ~5 | Stable weekly rhythm. Short lapses (≤2 weeks) and recovery within a week. Practice is a habit, not an act of willpower |
| **4** | ~6 | High regularity. Rare lapses (≤7 days). The rhythm adapts to business trips or urgent work instead of breaking down |
| **5** | ~6.7+ | Daily practice as a lifestyle. Misses no more than 1–2 days per month. Can help another person establish a rhythm |

### cp.wld — Worldview

| Element | Value |
|---------|----------|
| Characteristic | Maturity of the person's systems worldview |
| Indicator | Phase of the worldview arc (FORM.080 §3), index 1–5 |
| Value (current) | Current phase based on answers in the conversation |
| Value (baseline) | Phase consistently evident in artifacts for at least four weeks |
| Potential | 5 (systems worldview + agency) |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Explains problems through external circumstances. Does not use the language of systems or methods. Produces no artifacts or only records of events |
| **2** | Recognizes internal resources: attention, energy, and rhythm. Distinguishes state from task. Says “I am focused / not focused” or “I did not have the resources” |
| **3** | Notices the influence of their environment: people, memes, and spaces. Says “My surroundings pull me in that direction” or “That influenced me.” Records how the environment affects them |
| **4** | Describes tasks in terms of roles, boundaries, and interfaces. Distinguishes “me” from “my role.” Says “As [role], I…” or “the system's promise.” Produces systems analyses of situations |
| **5** | Combines an integrated systems worldview with agency. Creates forms for passing on culture. Says “We as a system.” Evidence includes mentoring, publications, and initiatives |

**Difference from §13.1.3 (21 November 2026).** The rubric describes the content of the person's worldview at each phase of the arc. The maturity definition describes the quality of the grounds for their decisions. Index 4 (“roles, boundaries, interfaces”) describes systems thinking (`cp.int`). Index 5 includes agency and scope (“mentoring, publications”). The rubric stays in place until its replacement under the scale specification. The owner of the related work handles the diagnosis question.

### cp.skl — Self-development mastery

| Element | Value |
|---------|----------|
| Characteristic | Depth and automaticity of using methods M001–M008 |
| Indicator | Level of method mastery: knows the methods / uses them occasionally / uses them systematically / teaches them to others |
| Value (current) | Methods used in the current week |
| Value (baseline) | Methods in stable use (at least six weeks of application) |
| Potential | All LR methods are automatic habits, and the person can pass them on |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not know the LR methods (M001–M008) or knows them only in theory. Relies on intuition and habit. No Time Accounting, practice slots, Day Open, or Day Close |
| **2** | Knows 2–3 LR methods. Uses Pomodoros, Day Open, or Day Close occasionally. Keeps a rhythm for 2–3 weeks, then lapses |
| **3** | Uses 4–6 LR methods consistently. Uses Pomodoros or practice slots by habit. Runs Day Open and Day Close regularly |
| **4** | Uses the full M001–M008 stack automatically. The methods are part of the daily routine without reminders. Understands the limits of their application |
| **5** | LR methods are part of the person's lifestyle. Adapts methods to their context. Can pass a method on and help someone else master it |

**What the slice measures (21 November 2026).** The slice measures the means: depth and automaticity of method use. The overall growth scale in the scale specification measures the result: a change in the characteristics themselves. These are different measures of the self-development mastery node (`01B` D.152). One cannot replace the other: using a method does not establish that growth occurred. The [rhythmicity scale](#cprhy--rhythmicity) measures how long it takes to return to regular practice after a break. The rubric also contains signs used by other scales. “Runs Day Open and Day Close regularly” indicates composure and regularity. “Can pass a method on” (index 5) can show mastery of the method, while the size of the audience shows scope (§13.1, general rules, item 3).

### cp.iwe — IWE management

| Element | Value |
|---------|----------|
| Characteristic | Mastery of the work environment: ORZ rituals, pack and DS structures, knowledge routing, memory management, and agent configuration |
| Indicator | Exocortex maturity: share of tasks that use ORZ + presence of pack and DS structures + Week Close and Month Close activity |
| Value (current) | Percentage of tasks that use ORZ in the current week |
| Value (baseline) | Stable share + mature artifacts (work product contexts, captures, Week Close and Month Close) |
| Potential | All significant tasks use ORZ, with full IWE infrastructure in place |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not use ORZ. Tasks have no explicit Opening or Closing. No exocortex, though a bot may serve as a channel. Artifacts are incidental and disconnected. No work product contexts |
| **2** | Uses Opening and Closing occasionally (<30% of significant tasks). Starts a pack or DS structure, with little content. Has 1–2 work product contexts. Runs Day Open and Day Close irregularly. No Week Close |
| **3** | Uses ORZ on significant tasks (>60%). Runs Day Open and Day Close regularly. Structures packs and DS according to templates. Has 5+ work product contexts. Runs Week Close regularly. Updates memory files |
| **4** | Uses ORZ by default (>90%). Follows protocols automatically. Has a mature exocortex: a pack with 10+ formalizations and a DS structure with clear routing. Runs Month Close as a ritual with an explicit feedback loop. Uses subagents |
| **5** | Uses ORZ on all significant tasks. Documents personal protocol extensions for others. Passes on the method. The exocortex is full infrastructure: packs, DS, FMT templates, and a staging channel |

**The IWE mastery stage name comes from the learner stage, not the cp index.**

The cp.iwe index (1–5) measures **actual** mastery of IWE management against the operational signs above. The stage name (“User-1,” “Developer-2,” and so on) is the **expected name at each learner stage**. The same mapping applies to both IWE axes (cp.iwe and cp.cre). See §6.3 for the full table.

Mapping at a glance (see §6.3 for the full table and logic):

| Learner stage | IWE mastery stage |
|:---:|:---|
| 1 Sporadic | **User-1** |
| 2 Practitioner | **User-2** |
| 3 Systematic | **User-3 + Developer-1** (both at once, at the transition point) |
| 4 Disciplined | **Developer-2** |
| 5 Proactive | **Developer-3** |

> **Source of truth:** this section and §6.3 define the stage names. The shared module `DS-autonomous-agents/scripts/iwe_stage_names.py` implements them. `iwe-stage-controller.py` and `render-pilot-guides.py` import it. **The learner stage determines the stage name. The cp.iwe index does not.**

> **The link to the learner stage guides recommendations.** At learner stage 3 (Systematic), the expected profile is cp.iwe ≥ 3 (User-3). If cp.iwe < 3, the Tailor recommends improving IWE management. cp.iwe **does not block** stage assignment.

### cp.int — Systems Thinking

| Element | Value |
|---------|----------|
| Characteristic | Ability to take a systems perspective and perform systems analysis |
| Indicator | Use of distinctions (role, system, boundary, emergence, activity) to analyse real situations |
| Value (current) | Number of distinctions the person uses in tasks during the week |
| Value (baseline) | Distinctions the person uses consistently |
| Potential | Integrative complexity + the calibre of tasks the person can handle |

**Rubric for baseline indices 1–5.** Assess the person through analysis of real situations, not a quiz.

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not use distinctions. Uses everyday language and explains problems through narratives. Confuses a system with a group of people and a role with a job title |
| **2** | Uses 1–2 basic distinctions (system vs. process, method vs. tool). Makes frequent mistakes. Cannot apply them in an unfamiliar domain |
| **3** | Uses 5–7 distinctions consistently in familiar contexts. Identifies roles, boundaries, and interfaces. Needs an example in a new context |
| **4** | Uses 10+ distinctions in new situations without an example. Independently identifies systems that are not obvious. Gives constructive feedback on other people's analyses |
| **5** | Integrates systems thinking into practice. Creates new distinctions. Can reason about large systems. Passes on the method by teaching systems analysis |

**Caveat (21 November 2026).** The diagnostic question for this slice asks for self-assessment, although the rubric requires analysis of real situations. At index 5, passing on a method can show mastery of the method. The size of the audience shows scope (§13.1, general rules, item 3).

### cp.agt — Agency

| Element | Value |
|---------|----------|
| Characteristic | Ability to initiate change and act autonomously |
| Indicator | Share of self-initiated actions compared with reactive actions (tasks assigned by others) |
| Value (current) | Percentage for the week |
| Value (baseline) | Stable share + presence of original projects rather than projects taken on from others |
| Potential | ≥80% self-initiated (Proactive, FORM.087) |
| Collection method (current) | Self-assessment: question 5 of the diagnosis (the `/diagnose` skill and the bot use the same question). Since questionnaire v6.2, answer 5 reads “I initiate almost all my tasks (more than 80%).” The previous answer (“I decide what other people do”) described scope, not the level of agency (§13.1, general rules, item 3). The follow-up question asks the person to assess their responsibility for the outcome. Its answer replaces the slice value, capped at 4 (§6.1, phase 2). Answer 5 reads “I always take responsibility and deal with the consequences myself.” The previous answer (“I set the standard for others”) also described scope. Added on 21 November 2026 and updated on 20 December 2026 |
| Self-initiation criterion (target) | The person's share in making the decision, as defined in §13.1.2. Neither the current question nor the events capture this criterion. The slice measures the self-reported share of actions but does not verify the person's share in the decision |

**Agency is a minimum requirement.** Since 20 October 2026, `cp.agt` has been one of the five mandatory slices at every stage (§5.1, §5.2). The diagnosis path cannot calculate a stage without a current `cp.agt` assessment. Stage 5 requires a score of 5. The slice does not lower a recorded `attained_stage`.

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Acts almost exclusively on request. Has no projects of their own. Puts off decisions while waiting for permission or for someone else to take the initiative. Says “They told me to” or “When I am allowed to” |
| **2** | Has 1–2 personal intentions. Initiates minor changes. Gets most tasks from others. Makes decisions slowly and often seeks approval |
| **3** | Derives about 50% of tasks from personal goals. Maintains one focus of their own for several weeks (a project is not required). Makes decisions in familiar contexts without approval. Needs an example in an unfamiliar context |
| **4** | Initiates >60% of actions. Has several independent projects. Acts under uncertainty: runs an experiment, evaluates the result, and adjusts |
| **5** | Initiates >80% of actions. Sets the agenda for their immediate circle. Initiates changes in systems without formal authority. Creates conditions that help others become proactive |

> **Pilot decision on 29 October 2026:** the pilot defined index 3 as maintaining one focus of one's own for several weeks. A project is not necessary. The earlier wording (“keeps one active personal project”) made the sign unattainable in contexts that did not require a project.

### cp.cre — IWE creation

| Element | Value |
|---------|----------|
| Characteristic | Depth of contribution to IWE infrastructure (packs, tools, and protocols) |
| Indicator | Level of original contribution: from using ready-made components to creating new ones for others |
| Value (baseline) | Patterns the person uses consistently to create IWE components |
| Potential | Creates templates and tools that others use |

> **Recommendation axis.** cp.cre is informational and does not block learner stage assignment. The first safe modification of a personal IWE starts on the first day of S1. The participant creates a note, a named browser conversation, and rules that link both to an external project. At stage 3 and above, the participant starts creating structures, pack sections, and automations systematically. After a separate start in Work Development (RR), the participant can deepen this mastery in work settings. The Tailor uses cp.cre to recommend moving from using the environment to deliberately reshaping it.

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Uses only ready-made IWE templates without changes. Does not create pack sections |
| **2** | Makes minor customizations, such as changing settings or renaming files. Starts a pack structure from a template |
| **3** | Creates personal pack sections (02-domain-entities). Uses basic MCP tools. Extends protocols through extensions/ |
| **4** | Designs pack domains from scratch. Writes MCP scripts and hooks. Creates a staging channel for personal rules |
| **5** | Creates FMT templates or MCP servers for others. Publishes IWE creation methods. Teaches IWE creation |

**The mastery stage name comes from the learner stage (see §4 cp.iwe and §6.3).**

The cp.cre index (0–5) measures **actual** mastery of IWE creation against the operational signs above. The stage name (“Developer-1,” “Developer-2,” or “Developer-3”) comes from the learner stage in the §6.3 table, not from the cp.cre index. At learner stages 1–2 the named stage remains “User,” but `cp.cre` does not have to be zero. A personal note, a safely configured browser conversation, and a simple routing rule are early signs of creation. Stage 3 marks the transition to systematic creation. Stages 4–5 involve more advanced IWE redesign.

> **The link to the learner stage guides recommendations.** The stage name (“User-N” / “Developer-N”) comes from the learner stage in the §6.3 table. At stage 1, the Tailor already suggests trying a small IWE change in a safe personal project. At stage 3 or above, if `cp.cre = 0`, the Tailor recommends systematic customization and creating the first pack sections. cp.cre **does not block** stage assignment.

### cp.knw — Systems knowledge

| Element | Value |
|---------|----------|
| Characteristic | Mastery of SoTA methods in the person's professional domain |
| Indicator | Number of key domain methods integrated into work |
| Value (baseline) | Consistent use + recognition of the limits of applicability |
| Potential | Depends on the state of the art in the domain and expands as it advances |

> **Outside the main focus of LR.** The Diagnostician assesses this slice for the profile. It becomes a focus at stage 5 and in the Work Development program.

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not study the state of the art systematically. Picks methods at random. Does not use any method consistently |
| **2** | Knows 2–3 key methods. Uses them for typical tasks without understanding their limits |
| **3** | Uses 4–6 SoTA methods in the domain. Knows when each method fits. Switches methods when one does not fit the task |
| **4** | Uses a full working stack of SoTA domain methods. Independently selects a method for a new task. Tracks advances in the domain |
| **5** | Creates or adapts methods for unusual tasks. Teaches others. Advances the state of the art |

### cp.env — Environment and surroundings

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of the physical and digital environment to support development |
| Indicator | Level of active environment management, from reacting to conditions to designing them |
| Value (baseline) | Stable patterns of environment management |
| Potential | Creates environments in which others develop |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not recognize the effect of their environment on development. Says “That is just how things are. There is nothing I can do” |
| **2** | Notices influences such as toxic people or distracting apps, but does not manage them systematically |
| **3** | Actively chooses communities, tools, and spaces. Removes obvious obstacles |
| **4** | Designs their environment. Builds a circle of skilled peers and creates conditions for regular practice |
| **5** | Creates an environment that helps others develop. Starts communities of practice and creates spaces to exchange methods |

### cp.auto — Autopilot

| Element | Value |
|---------|----------|
| Characteristic | Depth of use of AI agents as autopilot for standard and routine tasks |
| Indicator | Level of delegation and automation through AI, from no use to orchestration |
| Value (baseline) | Stable patterns of AI agent use |
| Potential | Orchestrates multi-agent workflows and designs autopilots for others |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Uses no AI tools or uses them only as a search engine |
| **2** | Uses Claude or ChatGPT for conversational questions and answers. Does not build repeatable workflows |
| **3** | Uses Claude Code and MCP tools for specific tasks. Understands the difference between autopilot and exoskeleton |
| **4** | Builds repeatable agent workflows using skills, hooks, and protocols. Delegates standard tasks to autopilot |
| **5** | Orchestrates multi-agent systems. Designs autopilots for the team. Documents the limits of delegation |

### cp.exo — Exoskeleton

| Element | Value |
|---------|----------|
| Characteristic | Uses IWE to augment thinking (exoskeleton), not to replace it (autopilot) |
| Indicator | Level of deliberate use of IWE to augment thinking through capture, routing, and systems analysis |
| Value (baseline) | Consistent use of IWE to augment thinking: formalizes distinctions rather than merely storing them |
| Potential | IWE is a seamless extension of thinking. The person can explain the result without saying “AI suggested it” |

> **Exoskeleton ≠ autopilot** (DP.D.046). Test: “Can you explain the result without saying ‘AI suggested it’?” Yes → exoskeleton. No → autopilot.

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Uses IWE only for storage or chat, not to augment thinking |
| **2** | Uses IWE passively: reads and looks for ready-made answers. Captures knowledge rarely and inconsistently |
| **3** | Actively extracts knowledge and records distinctions in a pack. Routes material according to rules. Reflects during Week Close |
| **4** | Runs the full ORZ cycle and captures knowledge at each work milestone. The pack grows through regular use. Uses Month Close for strategic reflection |
| **5** | Uses IWE as a seamless extension of thinking. Can always explain results without saying “AI suggested it.” Teaches others to think with an exoskeleton |

### cp.cult — Culture and transfer

| Element | Value |
|---------|----------|
| Characteristic | Deliberate transfer of methods, worldview, and a culture of development to others |
| Indicator | How systematically the person passes on culture, from no transfer to creating cultural infrastructure |
| Value (baseline) | Stable patterns of transfer rather than one-off explanations |
| Potential | Creates cultural infrastructure, such as programs and templates, that others use without the author |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not pass methods on to others. Practices only for personal use |
| **2** | Shares informally on request, such as explaining a method to an acquaintance. Has no systematic approach |
| **3** | Mentors 1–2 people. Creates notes or instructions for others. Publishes material, at least on a personal channel |
| **4** | Shares knowledge systematically through onboarding programs, public material, or workshops |
| **5** | Creates cultural infrastructure, such as courses and IWE templates, and trains instructors. The work reaches more people without the author's direct involvement |

### cp.traj — Trajectory and reflection

| Element | Value |
|---------|----------|
| Characteristic | Deliberate management of one's development trajectory: sets time horizons, reflects on progress, and adjusts course |
| Indicator | How deliberately and systematically the person manages their trajectory |
| Value (baseline) | Stable rituals for reflecting on progress. The person tracks where they are going, not just what they do |
| Potential | Has a long-term trajectory with clear time horizons and can help others design theirs |

**Rubric for baseline indices 1–5.**

| Index | Operational baseline signs |
|--------|--------------------------------|
| **1** | Does not reflect on personal development. Says “It turned out how it turned out” |
| **2** | Occasionally looks back when prompted. Reacts to events instead of managing the trajectory |
| **3** | Runs Week Close regularly and analyses progress. Recognizes changes over time. Adjusts the plan based on results |
| **4** | Runs Month Close or Quarter Close and a Strategy Session. Manages weekly, quarterly, and yearly horizons. Recognizes patterns of growth and slowdown |
| **5** | Deliberately designs a long-term trajectory. Mentors others in designing theirs. Passes on a culture of reflection |

---

## 5. Stage calculation rules (composition rule)

### 5.1 Stage assignment based on mandatory requirements

A person in the learner role can receive one of stages 1–5. This procedure applies to people without a qualification degree and to First-Year Students with verified work actions. For people at the Worker degree and above, the indicators for the corresponding degree describe current progress. Under the [qualification rules](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree), the Methods Council assigns the degree, and the platform receives the verified result from the learning system.

**Procedure adopted by the pilot on 18 December 2026.**

- The **Assessor** automatically assigns stages 1–4 when all automatically verifiable requirements pass. It shows the evidence and provides checklist recommendations for self-assessment. If evidence for a requirement is insufficient, the Assessor shows “no data” and can suggest a next step.
- The **mentor** assigns the stage independently, based on observations and evidence from the participant. The mentor can use the checklist.
- The **Diagnostician** assigns stages 1–4 using a questionnaire in the bot or IWE. The questions come from the checklist. The Diagnostician determines readiness for stage 5 but does not assign it.

Only a human mentor assigns stage 5 (pilot decision on 23 December 2026, LR.DEC.2026-12-23-01). The composite check in §5.2 requires diagnosis results. New assessments do not revoke an assigned stage. The owner of the related work handles implementation.

**Cumulative Assessor requirements.** To assign a stage automatically, the Assessor checks the requirements for that stage and every lower stage, even when the participant skips several stages. Stage 1 has no requirements. Conditions become requirements once they are verified and have an unambiguous calculation. The new requirements still need testing on the new test stand. The LR program model lists the requirements, verification methods, and key work products for stage 1, stage 2, stage 3, stage 4, and stage 5.

**Assessor indicators.** For each verifiable indicator, the Assessor shows the person's action, the observed value, the threshold, the observation window, and the evidence source. A work product check looks for observable creation, updates, completion, or use, as required for that product. The relevant stage card defines quantitative criteria for specific actions and products. If data is insufficient, the Assessor shows “no data.” If no reliable automatic check exists, the Assessor shows a self-assessment question. It uses signals from text with the participant's consent. For memes and attitudes toward work, it offers self-assessment prompts without automatically drawing conclusions about the stage.

**Self-assessment recommendations.** The participant checklist shows recommendations alongside the automatic check results. From stage 2 onward, each stage checklist shows the key work products from the previous stage. The participant reviews the products against the checklist, even if they do not show them to anyone else. The Stakeholder Map is a stage 3 work product and appears in the recommendations for stage 4. The Assessor gives recommendations when it assigns a stage and when evidence is insufficient. It determines the stage from automatically verifiable requirements.

**Evidence for stage 3–4 requirements.** The Assessor uses a verified action and information about where, when, and by whom it was recorded. The source can be IWE, the learning system, a club, or a bot. For each requirement, the Assessor checks the action, the work product, and whether the record belongs to the participant. Opening an interface, posting a message, submitting an assignment, and earning points each confirm only that specific action.

- **WeekPlan and the outcome of a main work item.** The review event links the participant, the week, and the plan version. Stages 3 and 4 require a plan review within the past seven days. Stage 3 also requires evidence that the participant brought at least one work item marked as a main item in the plan to an outcome. For stage 4, the Assessor checks whether the plan covers the current work items across projects.
- **Agreed project outcome.** The participant records the outcome agreed with the recipient and links the work products to the project and the recipient. The platform records acceptance when the recipient explicitly confirms it and links it to the presented outcome. The Assessor verifies completion of the project work products and, separately, the recipient's acceptance of the agreed outcome. Both pieces of evidence must refer to the same project. Until verifiable evidence exists, the Assessor shows “no data” for that requirement. The mentor and the Diagnostician use their own assignment methods from §5.1.

#### Consistency index thresholds

To show rhythm within the observation window, the Assessor counts days of verified study or practice under the rule in §12.2. It counts each calendar date once. The table lists reference thresholds from the current calculation. Verification covers those thresholds and their conversion to whole days. Whether the thresholds also apply to verified practice days remains to be tested.

| Corresponding stage | Minimum days in the window | Window |
|---|---:|---:|
| 1 “Sporadic” | 1 | 7 days |
| 2 “Practitioner” | 12 | 28 days |
| 3 “Systematic” | 40 | 56 days |
| 4 “Disciplined” | 72 | 84 days |
| 5 “Proactive” | 161 | 168 days |

The current index calculation reads a wider range of events, including ritual check-ins and qualification assignment records. Applying the numerical thresholds to the narrower source of verified practice days requires comparing results over the same windows. The owner of the related work handles this comparison before rollout.

<a id="51-two-independent-stage-assignment-paths-attestor-and-diagnostician"></a>

#### Two-path calculation as of 8 December 2026

> **Status.** This section describes the calculation version from 8 December 2026. The procedure adopted on 18 December 2026 is pending rollout.

**Who receives a stage and what happens when data is missing (pilot decision on 8 December 2026).**

- Participants at the Worker qualification degree or above do not receive a learner stage or a new entry in the stage log. Previously recorded stages remain. The learner role diagnosis result (§6.1) still appears.
- For everyone else, the system calculates the stage from actions and diagnosis using the two paths below. A missing qualification record does not prevent stage assignment.
- If neither path produces a value, the system assigns stage 1 “Sporadic.” This does not lower an already attained stage.
- The first assignment does not count as an increase. The system does not notify the participant about it.

```
1. Activity path (Attestor): aggregate the behaviour-based characteristics in §13.3b using §13.3.
2. Diagnosis path (Diagnostician): up to 5 questions on cp slices → cp profile; stage = cp_floor, the minimum of the five mandatory slices (cp.rhy, cp.wld, cp.skl, cp.int, cp.agt).
3. For stages 1–4, assign the higher result. A low result from one path does not block the other.
4. A stage does not decrease automatically. It records what the participant has attained.
5. Stage 5 requires diagnosis, the composite gate in §5.2, and assignment by a human mentor.
```

**A participant can skip several stages.** The pilot decided this on 31 October 2026 after a shadow run with 55 participants who consented to tracking. Diagnosis can raise the stage by any number of stages. The pilot tested and rejected the option of capping the diagnosis result at one stage above the activity result. The system calculates stages only for participants who consent to behaviour tracking.

**Agency is part of the minimum at every stage.** The pilot adopted this rule on 20 October 2026, matching `cp_assessment.compute_cp_stage`. The previous version used only the four core slices for stages 1–4 and checked `cp.agt` only for the 4→5 transition.

**Regression (31 October 2026; production notifications are not implemented as of 8 December 2026).** Regression means the activity path returns a stage below the current stage for four consecutive weekly assessments. While regression persists, the participant gets a weekly message: “Your activity indicates regression. Please repeat the diagnosis.” The stage does not change. The messages stop when the activity path returns to the current stage. A missing activity signal does not count as regression. The previous rule that the bh signal could not exceed the cp profile no longer applies. A person with high consistency (bh.sys=5) and a weak worldview profile (cp.wld=2) receives the stage from the activity path. Diagnosis remains an independent path to a higher stage.

**First stage (since 8 December 2026).** The pilot dropped the distinction between “administrative start” and “verified current stage” (`current_stage = None` until seven days of observations or a current diagnosis). A participant with no data receives stage 1 “Sporadic,” using the same record format as a calculated stage. In the two-path calculation, the activity path itself returns stage 1, the minimum of the scale. Zero-valued indicators in the evidence record show that the participant has no recorded actions. The system adds a separate “default” flag only when the calculation returns no value.

### 5.2 Composite gate for the 4→5 transition: Proactive and readiness for RR

> **Program boundary under the current PD.FORM.003 §5:** stage 4 marks basic completion of LR. Stage 5 marks advanced completion for participants who reach Proactive within LR. It also establishes readiness and eligibility for RR. The gate confirms readiness for stage 5. A human mentor assigns the stage (§5.1). Passing the gate does not enroll the participant in RR or start the program.
>
> **Full three-part gate:** (i) stage 4 under §5.1 and the cp criteria below (§12.3 stopped applying to assignments on 15 October 2026; the pilot accepted the change on 20 October 2026); (ii) the transition profile metric gate, with at least `medium` confidence calculated only from the five mandatory characteristics (PD.FORM.093 §§5.4, 7.1); (iii) current evidence of change at scope level 2 or higher (PD.FORM.093 §7.2: confidence ≥ `medium`, with both the change and the diagnosis session within the past three months).

**cp part of the RCS gate:** for the stage 4 → 5 transition:
- **Core gate:** cp.rhy = 5, cp.wld = 5, cp.skl = 5, cp.int = 5
- **Agency gate:** cp.agt = 5 (stable share of self-initiated actions)

> **Pilot decision on 20 October 2026: the rule matches the code.** The diagnosis-based stage is the minimum of the five mandatory slices (`cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`; `activity_hub/cp_assessment.py::compute_cp_stage`). Stage 5 therefore requires a score of 5 on all five slices. This replaces the previous rule (≥4 for each), which was less strict than the actual behaviour.
- **TTL gate:** all blocking cp slices have diagnosis results from the past six months
- **cp.iwe and cp.cre are not part of the gate.** The Tailor uses them for recommendations (see §6.3). They do not block the transition.

**The stage gate is not the enrollment gate for a specific RR program.** A Work Development program can separately ask the participant to demonstrate an operational cycle in their own AI environment: enter the environment independently, define real work and an outcome criterion, delegate a bounded part of the task to AI, save decisions and context, verify the response independently, recover from an interruption, and present the result with evidence. This check is not part of `stage5_gate_status`. It does not change `current_stage` or `attained_stage`, and it does not make `cp.iwe` or `cp.cre` blocking slices.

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
# Count consecutive fully observed calendar days ending today.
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

**Stage 5 assignment.** Passing the gate shows readiness for stage 5 (`stage5_gate_status = passed`). Until assignment, `rr_readiness_status` remains `not_ready`. Only a human mentor assigns the stage (`stage5_assigned_by_mentor`, pilot decision on 23 December 2026, LR.DEC.2026-12-23-01). Until then, the calculation returns no higher than stage 4. The `stage5_assigned_by_mentor` input comes from the mentor's record assigning stage 5 to the participant. The implementation determines where to store the record.

**Separate states.** `candidate_stage` and its equivalent `current_stage` show the current stage that current evidence supports. If the seven-day bh window is incomplete, telemetry has a gap, or the core cp profile is expired or incomplete, both values are `None` and `stage_evaluation_status = indeterminate`. The separate `stage5_gate_status` distinguishes a failed 4→5 transition check from one that cannot yet be evaluated. `attained_stage` records the highest learner stage the person has historically attained. It is not a qualification degree. Before the first verified assessment, `previous_attained_stage` and `attained_stage` are both `None`. Expiration or a temporary dip can lower the current assessment or make it indeterminate, but it cannot revoke the historically attained stage. The LR lifecycle records four independent facts: `lr_basic_result_achieved_at` (first confirmation of stage 4), `lr_advanced_result_achieved_at` (first confirmation of stage 5), `lr_program_completed_at` (when the participant actually completes the chosen trajectory), and `lr_completion_stage ∈ {4, 5}` (stage at completion). If the participant stays in the program after stage 4, the system can record completion at stage 5. If the participant completes the program at stage 4, reaching stage 5 later is an advanced milestone and does not rewrite the completion record.

When the mentor assigns stage 5 and all the gate evidence is current, `rr_readiness_status = ready`. Readiness does not grant indefinite eligibility. Before the participant starts RR, the system rechecks the full gate, including the TTL of blocking cp slices and the recency of evidence of real change. Expired evidence or lower current scores result in `revalidation_required`, not a retroactive stage reduction. `rr_started` remains a separate historical event. The system records it only when `rr_ready_at_start = true`.

### 5.3 Bottleneck

**Bottleneck for stages 1–4** = the cp slice with the lowest baseline index among the four core slices:

```
bottleneck = argmin(cp.rhy, cp.wld, cp.skl, cp.int).baseline_idx
```

The Navigator and Tailor use the bottleneck to choose the content focus for the quarter. When the participant prepares for the 4→5 transition, a low `cp.agt` appears separately as a **transition blocker**. It does not lower an already confirmed stage 4.

> **cp.iwe and cp.cre do not count toward the bottleneck.** The Tailor separately reviews the IWE mastery stage names (User 1–3 / Developer 1–3) and recommends ways to develop mastery on those axes. See §6.3.

### 5.4 Informational cp slices do not block stage assignment

cp.iwe, cp.cre, cp.knw, cp.env, cp.auto, cp.exo, cp.cult, and cp.traj **describe the profile, not the stage**. They inform:
- Navigator recommendations
- Tailor content (cp.iwe and cp.cre → IWE mastery stage names, see §6.3)
- Channel selection (cp.auto → depth of autopilot use)

> **The IWE mastery axes (cp.iwe and cp.cre) are a special case of informational slices.** They have named stages (User 1–3 / Developer 1–3) and markers that link them to the learner stage. The Tailor shows this two-dimensional development map in the personal guide to help the learner decide where to develop their IWE mastery.

---

## 6. How platform roles use the RCS

### 6.1 Diagnostician (MIM.R.009 / DP.ROLE.042)

**Algorithm: three phases, six questions, and at most one follow-up** (five mandatory slices plus the informational `cp.iwe`; 15 November 2026).

#### User-facing text boundary — mandatory for every interface

The diagnostician uses plain language. Do not show the person internal codes or fields (`cp.*`, `bh.*`, `bottleneck_slot`, `recommended_stream`, `skip_to_stage`), table names, program expressions, or technical labels such as TTL, CAT, or RCS. Use them only to calculate and record the result.

- Ask questions **one at a time**. Do not show the entire survey, all the rubrics, or an instruction such as “Attach an artifact to each score” up front.
- Before the first question, it is enough to say: “I will ask six short questions, one at a time, and sometimes one follow-up. Choose the closest answer. If none fits or you are not sure which to choose, answer in your own words. Here, practice means doing something specific to develop yourself: planning, keeping notes, applying an approach you chose, or reviewing the result. A review is a short check of what worked and what to change.”
- Use the numbers 1–5 only as convenient answer options for the current question. After the person chooses, acknowledge their answer in plain language instead of repeating the slice code.
- Replace “artifact” in user-facing text with a concrete example: a time accounting entry, a weekly review, a review of a decision, or a completed piece of work.
- Call `bottleneck` the “growth priority” or “what most limits your progress to the next stage right now.”
- Save the result “in your IWE development profile.” Do not show the technical name of the storage system.
- Explain the limit on repeat assessments like this: “You usually take this assessment no more than once every seven days, so a passing mood does not skew the result.” Do not use the word “cooldown.”
- If the previous assessment date is unavailable, do not make the person do the technical check by giving them a long warning. Ask one short question: “Have you taken this assessment in the last seven days?” If they answer yes, show the current result and suggest returning later. If they answer no, continue.
- Ask everyone the initiative question (`cp.agt`): agency counts toward the minimum at every stage. On 20 October 2026, the pilot made this decision and revoked the earlier rule that asked the question only when checking the 4→5 transition.
- Check question wording against the registry of concepts and kinds. A task or situation is not a system. Do not attribute actions to principles or rules. Use only one kind in each list. The pilot noted this on 15 November 2026.

> **CAT principle (Computerized Adaptive Testing):** start at the **middle stage (stage 3)**, not stage 1. Making experienced people start at the beginning adds friction and yields no information. A score ≥ 3 skips Phase 2. A score ≤ 2 calls for a follow-up on the bottleneck (Phase 2).
>
> **Two modes:** platform mode (DP.ROLE.042) uses structured answers (chips or radio buttons, 1–5). Coaching mode (with a human coach) uses open-ended questions.

**Phase 1. Initial assessment** (six questions: five mandatory slices and `cp.iwe`)

| cp slice | Anchor question (stage 3 reference point) | Rubric 1–5 |
|---------|--------------------------------|-------------|
| **cp.rhy** | “How regularly do you set aside time for self-development and keep a record of the result?” | 1: I practice whenever it happens to fit; 2: I come back to it from time to time, without a schedule; 3: I practice every week and log the time I spend; 4: I practice most days and regularly review the results; 5: I practice every day and miss no more than one or two days a month |
| **cp.wld** | “What do you rely on when you make an important decision?” | 1: mostly my first impression; 2: I try different options without a consistent approach; 3: I deliberately rely on my principles; 4: I make my views on life explicit and find the best methods that fit them; 5: I work through the decision step by step and check it against my principles. I change a principle or method if experience shows it does not work |
| **cp.skl** | “How do you choose and apply a self-development method to a real task?” | 1: I act on autopilot; 2: I think about how to approach it but do not settle on an answer; 3: I follow an existing instruction, method, or algorithm; 4: I choose from several approaches and adapt one to the situation; 5: I create or improve approaches and test whether they work better in practice |
| **cp.int** | “How do you analyze a complex situation that involves several people or systems?” | 1: I do not use a specific approach yet; 2: I know some concepts but do not apply them; 3: I identify the participants, their roles, and their boundaries; 4: I produce a coherent analysis of goals, constraints, and interactions; 5: I analyze every unfamiliar situation at work and in life this way |
| **cp.agt** | “What share of your tasks last month did you start on your own initiative?” | 1: I have not thought about it; 2: other people assign almost all my tasks, and I only occasionally start one myself; 3: about half were my initiative; 4: most were my initiative; 5: almost all (more than 80%) were my initiative |

One file, PD.FORM.089-survey.yaml, holds the working wording of the questions and answers in plain language based on these rubrics. The pilot decided this on 25 December 2026. The Learning Context Service runs the survey from a snapshot of this file. The bot, website, and VS Code display the service response. Until the bot and the `/diagnose` skill switch to the service, they retain their own copies. When editing a question, update the file and both copies.

**Survey version (pilot decision on 20 December 2026).** Answer 5 describes the level of the characteristic itself. The decision changed five answers to the main questions and two follow-up answers (`cp.int`, `cp.agt`). Helping or influencing others counts as scope (§13.1, general rule 3). At stage 5, confirm scope separately (§5.2, condition iii). Store answers to the new wording with version `v6.2` and earlier answers with `v5.0`. Do not recalculate earlier scores: each assessment remains based on the version that yielded the answer. The change did not affect the baseline index rubrics in §4. Evidence that someone passes on a method still indicates mastery at index 5 in those rubrics. It is not a condition for a survey answer.

**Version `v6.3` (pilot decision on 26 December 2026, after a website trial).** The pilot changed the question about rhythm and the answers about decisions (3–5), approaches to action (1–3), systems thinking (5), initiative (1–2), and the work environment (1 and 5). The pilot also changed the fifth answer to the follow-up on responsibility. Following an existing instruction now scores 3 instead of 2, so some people receive a higher `cp.skl` score than before. Results from `v6.2` remain valid. Do not ask people to retake the survey because the wording changed.

If all four scores are ≥ 3, skip Phase 2.

Assess `cp.skl` with a separate question. Rhythm and mastery may correlate, but neither slice determines the other. Ask everyone about `cp.agt`, as decided on 20 October 2026. `bh.agn` remains an independent behavioral signal.

**Phase 2. Bottleneck follow-up** (1–2 questions, only when a candidate scores < 3)

The follow-up answer replaces the slice score, up to a maximum of 4. The pilot decided this on 20 December 2026. The follow-up measures a related indicator. For `cp.agt`, it measures responsibility for the result rather than the share of self-initiated tasks. Only the main question can yield a score of 5.

| cp slice | Follow-up question |
|---------|-------------------|
| **cp.rhy bottleneck** | “After a long break, such as illness or a work crunch, how long does it take you to get back into your routine?” |
| **cp.skl bottleneck** | “Show me the last time you applied a method. What task were you tackling, why did you choose that method, and what changed?” |
| **cp.wld bottleneck** | “Have you had to explain an important decision to someone else? Did you explain it by describing what happened or by describing which roles you chose?” |
| **cp.int bottleneck** | “Can you show something you made where you used systems language, such as role, boundary, or interface?” |

**Phase 3. Cross-check independent bh signals** (0 questions; automatic in platform mode)

The diagnostician requests bh data from the Attestor (DP.ROLE.041). `bh.*` does not overwrite `cp.*` or replace an answer. Agreement increases confidence. A discrepancy triggers a follow-up question or an artifact audit. Until the diagnostician resolves a material discrepancy, the assessment remains `indeterminate` rather than increasing automatically.

| bh signal | Cross-check against | Rule |
|-----------|-----------------|---------|
| `bh.inv` | `cp.rhy` + `cp.skl` | Time gives a reason to check rhythm and method mastery, but does not prove their level |
| `bh.sys` + `bh.stb` | `cp.rhy` | Frequency and gaps confirm or contradict the person's account of their rhythm |
| `bh.awr` | `cp.wld` + `cp.int` | Reflection events provide evidence for assessing depth |
| `bh.agn` | `cp.agt` | These are two independent measures of agency. Do not treat the codes as equivalent or copy values automatically |

> **Coaching alternative (without Activity Hub):** an artifact audit provides evidence for assessing confidence: Git repositories, week-close and day-close records, speech analysis, and work product contexts. It does not create `cp.*` values automatically or replace a diagnostic question.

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
# Pilot decision on 20 October 2026: cp.agt counts toward the minimum at every stage.
# Stage 5 requires a score of 5 on all five slices.
stage5_cp_gate_passed = cp_floor is not None and cp_floor >= 5
bottleneck_slice = (
    None if cp_floor is None or cp_floor >= 4
    else argmin(cp[slice_code] for slice_code in CP_FLOOR_SLICES)
)
skip_to_stage = min(cp_floor, 4) if cp_floor is not None else None

# cp.iwe and cp.cre guide recommendations and do not block a stage.
# current_stage comes from the full calculation in §5.2. A mentor-assigned
# stage 5 with a fresh gate yields "Developer-3". An expired profile gets no false current label.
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

**Admission table: learner stage → program phase** (Personal Development (LR) practicum README, “Defense Checklist” section; 15 November 2026). Calculating the learner stage and admitting someone to a program phase are separate decisions. The table only maps an already calculated stage to a phase.

| Stage | Program phase | Transition the phase prepares the learner for |
|---|---|---|
| 1 Sporadic | S0 “Rhythmicity” (stage 1 also allows entry to S1) | 1 → 2 |
| 2 Practitioner | S1 “Composure” | 1–2 → 3 |
| 3 Systematic | S2 “Agency” | 3 → 4 |
| 4 Disciplined | S3 “Systematicity” or direct entry to Work Development (RR). Choose after consulting in IWE or with a mentor, as the pilot decided on 15 November 2026 | 4 → 5 |
| 5 Proactive | Work Development | — |

The previous rule, “stage N → stream S N,” moved participants one phase ahead and could send them to a nonexistent phase S4. It no longer applies.

**Worker qualification degree and above** (pilot decision on 15 November 2026). Stages 1–5 and phases S0–S3 apply only to the learner role (PD.FORM.105 §2). For people with the Worker qualification degree or above, the assessment therefore gives two separate answers:

1. **Program by qualification degree** — based on qualification, not the assessment (PD.FORM.105 §3, §5): Worker, Strategist, Specialist, and Practitioner — Work Development; Master — Research Development (IR) or another round of Work Development; Reformer — Research Development or the Outreach Program; Changemaker (a revolutionary, called “Revolutionary” or “Public Figure” in some records) — the Outreach Program.
2. **Learner role** — based on the assessment: all scores of 5 or a confirmed stage 5 means no gaps and no additional phase to complete. At stage 4, the person can also take S3. Consult in IWE or with a mentor to decide whether it is needed. At stages 1–3, report the stage and the weakest slice, and recommend the Personal Development phase from the table above as an additional option.

Tell people who hold a qualification degree that the assessment measures the learner role: their ability to develop themselves and their AI environment. It neither changes nor confirms their qualification degree. Do not show them the note about stage 5 indicators. If qualification data is unavailable, report the result as for a learner.

This block determines placement in the basic Personal Development streams. First confirmation of stage 5 requires the full gate in §5.2 and assignment by a human mentor. A learner can reach it on the advanced Personal Development trajectory. With a fresh full gate and an assigned stage 5, `rr_readiness_status = ready`. Record the handoff and the start of Work Development separately. A cp profile alone cannot assign stage 5 or bypass the other conditions.

**TTL:** `valid_until = assessed_at + 6 months` for all five mandatory slices (the four core slices plus `cp.agt`), regardless of the current score. This rule took effect on 20 October 2026. Previously, `cp.agt` applied only to the 4→5 transition. An expired core profile sets `stage_evaluation_status = indeterminate` rather than lowering `attained_stage`.

**Reassessment parameters (v5.1):**
- Minimum interval between assessments: **7 days** (previously 30 days in diagnose-iwe v4.x). If the profile is less than 7 days old, show the current result and suggest returning after the interval. Do not force a reassessment. In user-facing text, use the explanation above, not the word “cooldown.”
- For stage 4 and above: `bottleneck_slice = None`. All five mandatory slices, including `cp.agt`, score ≥ 4. The difference between them is small, so the stage 1–4 bottleneck no longer guides action. There is no separate transition blocker for `cp.agt`: agency counts toward the shared minimum, as the pilot decided on 20 October 2026. The legacy runtime field name `bottleneck_slot` requires a separate adapter migration.
- Full profile TTL: 6 months, unchanged.

**Internal diagnostician output** (do not show this directly to the person):

```
Stage: 3 (Systematic) → program phase: S2 “Agency” (recommended_stream: S3 — internal code)
Skip: start at stage 3 (skip_to_stage=3; no need to start at S1)
Bottleneck: cp.skl (idx=2)
Core profile: cp.rhy=3, cp.wld=3, cp.skl=2, cp.int=3
4→5 gate: cp.agt=3 (does not apply at stage 3 yet)
Informational profile: cp.iwe=3, cp.cre=0, ...
IWE mastery stage at stage 3: “User-3 + Developer-1” (the name depends on the stage, §6.3)
Actual vs expected: cp.iwe 3/3 ✓; cp.cre 0/1 ✗ — recommend that the Tailor suggest learning to create in IWE (cp.cre 0→1)
valid_until: 2026-11-17
Gap to stage 4: strengthen cp.skl (Self-Development Methods, baseline 2→3)
```

**User-facing output:**

```text
Your current stage is Systematic (3 out of 5).

Strengths: [1–2 points in plain language].
Growth priority: [one clear point without an internal code].
Recommended action: [one concrete action].

I saved the result in your IWE development profile. It is usually best to wait at least seven days before taking the assessment again.
```

### 6.2 Navigator (MIM.R.007)

Uses the bottleneck to set the quarterly focus: raise the baseline index of the cp bottleneck by one point.

### 6.3 Tailor (MIM.SOP.001)

- Quarterly focus content targets the bottleneck in one of the four core cp slices: cp.rhy, cp.wld, cp.skl, or cp.int.
- When preparing for the 4→5 transition, `cp.agt < 4` produces a separate agency recommendation. It does not change the bottleneck or lower stage 4.
- cp.auto determines the delivery channel: the depth of autopilot use determines the type of content.
- cp.int: for 3→4, expand capacity through M4 in Personal Development. For 4→5, continue on the advanced Personal Development trajectory and build readiness for Work Development.

**The IWE mastery stage depends on the learner stage, not the cp index.** Source of truth:

| Learner stage | IWE mastery stage name | Expected cp.iwe | Expected cp.cre |
|---|---|:---:|:---:|
| 1 Sporadic | **User-1** | 1 | 0 |
| 2 Practitioner | **User-2** | 2 | 0 |
| 3 Systematic | **User-3 + Developer-1** (both at once, in transition) | 3 | 1 |
| 4 Disciplined | **Developer-2** | 3+ (maintained) | 2 |
| 5 Proactive | **Developer-3** | 3+ (passed on to others) | 3 |

**Ladder principle:** at stages 1–2, the person learns to use the environment, with environment management as the primary axis. Stage 3 marks a shift: the person reaches User-3 and starts Developer-1 at the same time. At stages 4–5, creation becomes the primary axis (Developer-2 → Developer-3), while use stays at level 3+ in the background.

**What the Tailor shows in the personal guide** (the “IWE Mastery Stage” block):
- The current mastery stage name, based on the learner stage in the table above.
- The actual cp.iwe and cp.cre values that the diagnostician measures.
- The gap from expectations: if cp.iwe or cp.cre is below the expected value, highlight what to improve.

**Tailor recommendation logic:**

1. If the actual cp.iwe is below the expected value for the stage, recommend content on mastering rituals (Day Open, Day Close, Week Close, and routing).
2. If cp.cre = 0 at stage 3 or above, recommend content on initial environment customization (settings, first pack sections, and extension files) as a way into the Developer-1 role.
3. If cp.cre is below the expected value at stages 4–5, recommend content on more advanced creation (pack domains, MCP tools, and extensions).
4. If the profile meets or exceeds expectations, recommend content from the next mastery stage or content that broadens the foundations (cp.wld, cp.int).

**cp.iwe and cp.cre do not block a learner stage.** These axes guide recommendations. The dual RCS gate determines stages 1–4 (§5.1). Stage 5 additionally requires the full Proactive gate (§5.2) and assignment by a human mentor, whether or not Work Development has started.

### 6.4 Orchestrator

Sees the full cp profile and bh metrics (§12). Triggers for adjusting the day:
- A sharp deviation in bh.sys from the norm → a protective response to restore the rhythm.
- A bh.stb signal (maximum gap) → suggest a short session to help the person resume.

---

## 7. Links to other formalizations

| Item | Relationship to RCS |
|---------|-------------|
| **PD.FORM.088** (Human Potential) | Each cp slice uses the four-part structure in §2 (four levels) |
| **PD.FORM.080** (Stage × Direction Matrix) | The two lines in §3.1 define the core cp slices. §7.1 defines the full 4→5 transition gate |
| **PD.FORM.087** (Creator Role Trajectory Model) | cp.agt contributes to the gate for stage 5, Proactive |
| **PD.FORM.003** (Learner Stages) | Describes the stages and the boundary between programs: stage 4 marks basic completion of Personal Development, while stage 5 marks advanced completion and readiness for Work Development. Starting Work Development is a separate event |
| **PD.FORM.093** (Proactive Profile) | Characteristic metric gate and real-change gate for stage 5 and readiness for Work Development |
| **PD.FORM.001** (Two Objects of Development) | cp.wld/cp.int = worldview; cp.rhy/cp.skl/cp.iwe = mastery |
| **D.139, D.140, D.141** | Prerequisite distinctions: system, characteristic, and role |
| **DP.D.046** | Exoskeleton ≠ Autopilot (cp.exo vs cp.auto) |

---

## 8. Current version limitations (known gaps)

1. **cp rubric calibration.** The baseline index rubrics need pilot validation, especially the boundaries between indices 3 and 4 and between 4 and 5. Status: **pending v5** (pilots, summer 2026).
2. **cp.knw (Systemic Knowledge).** The rubrics are a minimal, domain-independent version. Domain-specific rubrics (KW, UX, Engineer) are planned for **v5**, after the design of Work Development.
3. **cp.agt measurement.** `wp_created` has no `initiator` field. The MVP treats all `wp_created` events as self-initiated. Once the field is available, count only `initiator=user`.
4. **bh.scl without actual_hours data.** The actual time field for wp_completed depends on an Activity Hub update. Until then, bh.scl uses a fixed weight from iwe-actions-catalog.md.
5. **cp slice TTL is not automatic.** The diagnostician must manually check the date of the last assessment. An automatic TTL trigger remains pending.
6. **cp.auto and cp.exo are hard to distinguish.** In an actual assessment conversation, the boundary between autopilot and exoskeleton is unclear. The MVP asks: “Can you explain it without saying ‘AI suggested it’?”
7. **Downstream calculations do not yet use v5.0.1.** The running code still uses the earlier cp confirmation and routing rules. The migration must cover `current_stage = NULL` until a full one-week bh window and a fresh core cp profile are available; `activity_domain` as the source for practice days, excluding ritual markers; tri-state `form093_real_change_gate_status`; and nullable `attained_stage` until the first confirmation. Until the migration and consumer checks are complete, this version is a normative draft. Automatic assignment of the stage and readiness for Work Development under the new gate is not yet confirmed.

---

## 9. Roadmap

| Iteration | Contents | Status |
|----------|-----------|--------|
| v0 | Structure, 7 cp slices, four-part groupings, and stage rule | ✅ Done (21 April) |
| v1 | Baseline index rubrics 1–5 for core W, M1, M2, and M4 | ✅ Done (21 April) |
| v2 | Rubrics for M3, IT, and A; diagnostician measurement algorithm | ✅ Done (4 May) |
| v3 | MVP bh model (5 characteristics): §12 and the minimum thresholds matrix. stage_config.py. Pilot runs | ✅ Done (14 May) |
| v4 | Race Car Ontology in §1; 13 cp slices in §2 and §4; 7 bh characteristics in §12 (including bh.stb and bh.scl); dual gate in §5; K2/K4/Z2/Z4 fixes | ✅ Done (15 May) |
| v4.1 | bh.inv self_report source extension: 4 source values for slot_logged | ✅ Done (15 May) |
| v4.2 | §6.1 update: CAT principle (start at stage 3), structured answers 1–5, bh proxies in Phase 3, and formulas for cp_confirmed_stage, skip_to_stage, and recommended_stream. Implementation: DP.ROLE.042 | ✅ Done (16 May) |
| **v5.0** | cp.iwe moved from mandatory to informational (§2, §5.1–5.4, §6.1, §6.3). Named IWE mastery stages on two independent axes: cp.iwe → User-1/2/3 and cp.cre → Developer-0/1/2/3. Added links to the learner stage as guidance for recommendations. The Tailor gets a two-dimensional IWE mastery map for recommendations. **Breaking change:** the mandatory core array for stages 1–4 drops to four elements (cp.rhy, cp.wld, cp.skl, cp.int). cp.agt is a conditional fifth slice only for the 4→5 transition. Downstream stage_evaluator is unaffected because it uses bh, not cp | ✅ Done (17 May) |
| **v5.0.1 (for accounts without a stage log entry)** | The program boundary aligns with PD.FORM.003: stage 5 can complete the advanced Personal Development trajectory and indicates readiness for Work Development, not its start. The 4→5 transition has a dedicated gate with no alternative assignment route. Added PD.FORM.093 checks | Formalization ready (25 August); applies to accounts without a stage log entry (§13.6) |
| **v5.0.2 (user-facing language)** | Browser assessment presentation rules: ask one question at a time; do not show `cp.*`, `bottleneck`, TTL, or table names. Rubrics describe observable behavior, and the explanation for repeat assessments avoids “cooldown.” The new anchors may shift self-assessment scores relative to the earlier terse wording. Check comparability at the next validation and recalibrate thresholds if needed | Formalization ready (26 September); formula and thresholds unchanged |
| **v6.0 (§13; header version since 31 October 2026, by pilot decision)** | Combines the bh/cp catalog and four PD.FORM.093 characteristics into a catalog of nine. The decision on 15 October 2026 sets the rollout: five personal characteristics, four of which act as gates; environment capability in phase 2; and three supporting characteristics. The consistent profile rule replaces the minimum rule for stage assignment | Formalization ready (13 September); in production calculations since 15 October 2026, `implementation_status: partial` |
| **v6.0.1 (15 November 2026)** | §6.1: six questions, including `cp.agt` for everyone, resolving the discrepancy with the 20 October 2026 decision in §2, §4, and §6.1. Question wording uses plain language and follows the registry of concepts and kinds. The learner stage → program phase admission table replaces “stage N → stream S N.” Implementation: bot (aisystant/aist_bot#442), service (aisystant/activity-hub#13), and `/diagnose` skill v6 | Formalization ready; in the bot and service since 15 November 2026 (#442 and activity-hub#13 merged) |
| **v6.0.2 (15 November 2026)** | §6.1: at Worker qualification degree and above, report the program by qualification degree and the learner-role result separately. At stage 4, recommend S3 or direct entry to Work Development after consultation. Implementation: bot (aisystant/aist_bot#443) and `/diagnose` skill 6.1 | Formalization ready; implementation pending merge |
| **v6.0.3 (21 November 2026)** | §13.1: general measurement rules (bearer, “no data,” scope, pack, and scale specification). §13.1.2: four distinct objects of agency replace the consolidation from 13 September; share of the decision and cross-check against PD.FORM.113. §13.1.3: quality of evidence and conversation traces. §13.2: explicit source status for agency, maturity, systematicity, productivity, resource capacity, and stress resilience; discrepancy notes for `cp.wld`, `cp.skl`, `cp.int`, `cp.agt`, and `bh.agn`. Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.0.4 (21 November 2026)** | Removed the characteristic count from the §13 heading. Added §13.1.7 and the “curiosity” catalog row. The pilot decided to add it on 20 November 2026 and named it on 21 November 2026. The pilot's decisions on those dates exclude it from stage calculations and the graduate profile. §13.1.5: environment capability scores 3–5 use environment functions; the pair is the bearer. General rules: bearer and clarification in the scale specification on accepting an agent suggestion. Capacity follows item 13 of the decision on 20 November 2026 (§13.1, §13.7 item 2). Clarified the 4→5 gate (item 3). Code and thresholds unchanged | ✅ Done (21 November) |
| **v6.1 (8 December 2026)** | §5.1 is active in production calculations. Do not assign a learner stage at Worker qualification degree and above. If no data is available, use stage 1; the rule no longer distinguishes an administrative start from the current stage. Do not tell participants about their first assignment. §12.2: task responses and tables submitted in the learning system count toward practice days and methodical practice |
| **v6.1-draft (31 October 2026)** | §5.1 replaced the dual gate with two independent assignment paths for stages 1–4: activity and assessment. Use the higher result. Do not lower the assigned stage; regression produces a message once a week. Stage 5 is available only through assessment. New §13.3b “Activity Path” (composure, agency, and clarity). A shadow run on 31 October 2026 covered 55 participants who consented. The code is behind a feature flag in an activity-hub branch. It is not merged into main or enabled | ⏳ Pending activation |
| **v6.2 (pilot decision on 20 December 2026)** | §6.1: answer 5 for five main and two follow-up questions describes the characteristic level, not scope. Follow-up answers score no higher than 4. Store the survey version with the answer. Aligned the `cp.agt` “Collection Method” row in §4 |
| **Survey v6.3 (pilot decision on 26 December 2026)** | §6.1: updated question and answer wording after the website trial. Following an existing instruction scores 3 for `cp.skl`. The calculation model and thresholds are unchanged |
| v5.1 | Domain-specific cp.knw rubrics; automatic cp slice TTL; bh.scl with actual_hours; cp.agt with an initiator field | ⏳ Pending |

---

## 10. Related documents

- [PD.FORM.088](PD.FORM.088-human-potential.md) — Human Potential (four-level model)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Stage × Direction Matrix (two lines in §3.1 and the full 4→5 transition gate in §7.1)
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Learner Stages (narrative)
- [PD.FORM.093](PD.FORM.093-graduate-characteristics-catalog.md) — Personal Development → Work Development Transition Profile: characteristics and real change
- [PD.FORM.001](PD.FORM.001-development-programs.md) — Two Objects of Development (Worldview + Mastery)
- [PD.FORM.095](PD.FORM.095-artifact-role-accounting.md) — Event Model: defines the semantics of the `bh.*` events referenced in §13.2
- [PD.FORM.113](PD.FORM.113-agency.md) — Third, broader formalization of agency (§13.1.2); cross-check postponed
- [PD.FORM.143](PD.FORM.143-actor-normative-profile-notation.md) — Actor normative profile notation (NORM.axis.state.chr). Family A refers to the earlier list of characteristics. See the update in the cascade map in §13.7, item 8
- [D.139](../../01-domain-contract/01B-distinctions.md#d139-system-vs-characteristic) — System ≠ Characteristic
- [D.140](../../01-domain-contract/01B-distinctions.md#d140-characteristic-vs-measure-vs-value-vs-potential) — Four-Level Model
- [D.141](../../01-domain-contract/01B-distinctions.md#d141-system-vs-role) — System ≠ Role

## 11. Sources

- ailev, FPF A.19 `U.CharacteristicSpace & Dynamics Hook`, github.com/ailev/FPF

---

## 12. MVP: Automatic stage calculation (bh characteristics)

> **Status:** v4, May 2026. Seven bh characteristics from Activity Hub events provide an automatic signal for the Attestor. This signal does not replace the diagnostician or produce cp values. The result for stages 1–4 always requires the combined calculation in §5.1.
>
> **Encoding:** `bh.` = behavior (behavioral metrics from events). `cp.` = capacity (potential measured through the diagnostician's rubrics). Old codes S/T/M/W/A → bh.sys/bh.inv/bh.met/bh.awr/bh.agn.
>
> **Weight configuration:** `DS-ecosystem-development/…/Data-Governance/iwe-actions-catalog.md §7`.

### 12.1 Model of seven bh characteristics

| Code | Characteristic | Axis | Type | Metric |
|-----|----------------|-----|-----|------------|
| **bh.sys** | Systematicity | Mastery | Mandatory | `self_dev_days_per_week` — average days per week in a rolling window |
| **bh.inv** | Time Investment | Mastery | Mandatory | `avg_hours_per_week` — average hours per week (slot_logged + lesson_completed) |
| **bh.met** | Methodical Practice | Mastery | Compensatory | `methodical_events_per_month` — method application events per month |
| **bh.awr** | Awareness | Worldview | Primary | `worldview_score` — weighted sum of reflection events over 30 days |
| **bh.agn** | Agency | Worldview | Primary | `agency_score` — weighted sum of self-initiated events |
| **bh.scl** | Scale of Activity | Mastery | Informational | `scale_score` — work products with actual time (wp_completed × actual_hours) |
| **bh.stb** | Stability | Mastery | Gate | `max_gap_days` — longest gap without a confirmed `practice_day` |

> **Distinction between types.** “Mandatory” means a zero blocks the stage. “Compensatory” means a low value does not block the stage if other metrics offset it. “Primary” means the characteristic carries the most weight on the worldview axis. “Gate” means the characteristic serves as an additional threshold in the stage calculation.

### 12.2 Metrics and rubrics

#### bh.sys — Systematicity

**Meaning:** regularity of self-development specifically. `git_commit`, `wp_created`, and `coding_time` are work activity and do not count.

**Window principle:** the window grows with the stage. The Proactive stage uses 24 weeks to establish stability over time.

**Set of substantive events `SELF_DEV_EVENT_TYPES`** (full registry in `iwe-actions-catalog.md §0`):
```
lesson_completed, knowledge_extracted, pack_updated, qualification_granted,
task_submitted, table_submitted,
strategy_session_completed, iwe_session
```

Use this set to classify events by meaning. Count practice days separately under the rule below. Exclude day opening and closing markers (`day_plan_opened`, `day_open`, `day_plan_closed`, `day_close`), week and month closing markers (`week_plan_closed`, `month_plan_closed`), and the IWE session marker (`iwe_session`) from the count of confirmed learning and practice days. Count a substantive action on the same day if a separate confirmed event records it.

**Only source of `practice_day` for `bh.sys` and `bh.stb`:** a confirmed `learning.domain_event` with `activity_domain IN ('practice', 'learning')` and `event_type NOT IN RITUAL_MARKER_EVENT_TYPES`. Count each calendar date once, regardless of how many events occur. This implements D.146 and aligns with the Event Model in PD.FORM.095: a marker can accompany practice, but it does not replace it.

| Index | Corresponding stage | Threshold, days/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 1 | — |
| **1** | Sporadic | ≥ 1 | 1 week |
| **2** | Practitioner | ≥ 3 | 4 weeks |
| **3** | Systematic | ≥ 5 | 8 weeks |
| **4** | Disciplined | ≥ 6 | 12 weeks |
| **5** | Proactive | ≥ 6.7 | 24 weeks |

> **6.7 days per week over 24 weeks sets a threshold of 161 practice days.** In a 168-day window, this allows up to seven days without practice.

#### bh.inv — Time Investment

**Sources (K4 fix):** only `slot_logged.hours` + `lesson_completed.duration_minutes/60`.

> **K4:** `coding_time` (WakaTime) is excluded because it covers all repositories, including work repositories. Use only events that specifically record learning. The thresholds account for the undercount from these sources.

**K4 uplift (15 May):** `slot_logged` accepts the following `payload.source` values:
- `active` — manual entry through `/slot N` after actual practice
- `self_report_backfill` — one-time onboarding entry of average time over an earlier period
- `self_report_daily` — answer to the Day Close prompt if no slot is logged for that day
- `self_report_weekly` — answer to the Week Close prompt (catch-all)

All four sources carry equal weight for bh.inv. `coding_time` remains excluded because it measures time across all repositories without identifying learning. Self-reports count because the person deliberately reports learning time.

**bh.sys and bh.stb do not include self-reported events or ritual markers.** They use only confirmed domain activity under the `practice_day` rule above. A self-report confirms **time**, not regularity. Counting it for both would inflate two metrics from a single input.

**Editing history:** use UPDATE on `payload.hours` in the existing event (MVP overwrite). Corrective events in an immutable event log are a backlog item if an audit trail becomes necessary.

| Index | Corresponding stage | Threshold, hours/week | Window |
|--------|:---:|:---:|:---:|
| **0** | — | < 0.5 | — |
| **1** | Sporadic | ≥ 0.5 | 1 week |
| **2** | Practitioner | ≥ 4 | 4 weeks |
| **3** | Systematic | ≥ 6 | 8 weeks |
| **4** | Disciplined | ≥ 10 | 12 weeks |
| **5** | Proactive | ≥ 10 | 24 weeks |

#### bh.met — Methodical Practice

**Metric:** count events over 30 days from `lesson_completed`, `knowledge_extracted`, `pack_updated`, `qualification_granted`, `task_submitted`, and `table_submitted`. The pilot decided on 8 December 2026 to include task answers and completed tables in the learning system. Count the submission, not its text.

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

**Metric:** weighted sum of reflection events over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable indicators |
|--------|----------------------|
| **0** | No reflections |
| **1** | Occasional reflections |
| **2** | Starts to see patterns. Uses systems language occasionally |
| **3** | Reflects regularly (Week Close / Month Close). Distinguishes roles and methods |
| **4** | Uses clear systems language. Sees themselves as an actor in systems |
| **5** | Helps others develop a systems perspective |

#### bh.agn — Agency

**Metric:** weighted sum over 30 days → index 0–5. Weights: `iwe-actions-catalog.md §7`.

| Index | Observable indicators |
|--------|----------------------|
| **0** | No self-initiated actions |
| **1** | 1–2 self-initiated actions per month |
| **2** | Several self-initiated actions, including at least 1 independent work product |
| **3** | About 50% of tasks stem from personal goals. 1–2 active work products |
| **4** | Several independent work products. Acts under uncertainty |
| **5** | Sets the agenda for their immediate circle |

**Discrepancy with §13.1.2 (21 November 2026).** Events do not identify the initiator (§12.5, item 1: the MVP treats all `wp_created` events as self-initiated). The rubric therefore confirms neither initiative nor the person's share of the decision. The current index measures the volume of work product and strategizing events. Level 5 measures scope (§13.1, general rule 3). Keep the rubric until a replacement based on the scale specification is ready, after adding the initiator attribute and completing calibration.

#### bh.scl — Scale of Activity

**Metric:** sum actual_hours for wp_completed events over 30 days → weighted sum → index 0–5.

> **K2 fix:** bh.scl must measure the time actually spent on work products (actual_hours from the wp_completed payload), not the time budget declared at creation. If the event has no `actual_hours` field, use a fixed weight as an approximation. Adding the field remains pending.

**Informational characteristic.** It does not block the stage in the current MVP. The navigator uses it to assess the scale of activity of learners at stage 3 and above.

#### bh.stb — Stability

**Metric:** longest gap without a confirmed `practice_day`, in days, over the stage's measurement window.

> **bh.stb ≠ bh.sys.** bh.sys measures average frequency (how many days out of seven). bh.stb measures the longest gap. Both matter: frequent practice with a single three-week break gives a high bh.sys but a low bh.stb.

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

### 12.3 Minimum stage thresholds matrix

> **This matrix no longer assigns stages as of 15 October 2026.** The production calculation (`stage_evaluator`) determines the stage under §13.3 (`derive_stage_v6`). It calculates the matrix below only for v5/v6 comparison (`evidence.v5_computed_for_comparison`) and as a rollback reference. The cumulative hours hard gate no longer applies. On 15 October 2026, the pilot decided that hours serve as a recommendation until the system can tell whether time accounting is connected. The model owner accepted the change on 20 October 2026.

| Characteristic | Stage 1 | Stage 2 | Stage 3 | Stage 4 | Stage 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| **bh.sys** (mandatory) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **bh.inv** (mandatory) | — | ≥ 2 | ≥ 3 | ≥ 4 | ≥ 5 |
| **Cumulative hours** (hard gate) | — | ≥ 20 h | ≥ 48 h | ≥ 120 h | ≥ 161 h |
| **bh.met** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.awr** | — | — | ≥ 2 | ≥ 3 | ≥ 4 |
| **bh.agn** | — | — | ≥ 1 | ≥ 2 | ≥ 4 |
| **bh.stb** (gate) | — | ≥ 1 | ≥ 2 | ≥ 3 | ≥ 4 |

> **bh.met ≥ 4 for stage 5.** The previous threshold, ≥ 3, was too low for a Proactive learner who formalizes knowledge daily.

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
  total_hours — cumulative hours (only slot_logged + lesson_completed, K4).
  stb=bh.stb — stability index (max-gap).

  Gates in order:
  1. Mandatory: s==0 or t==0 → stage 1
  2. Minimum thresholds matrix (above): all 5 bh values ≥ their thresholds → bh candidate
  3. Cumulative hours hard gate: total_hours < min[candidate] → candidate−1
  4. bh.stb gate: stb < STB_GATE[candidate] → candidate−1
```

> For stages 1–4, this function returns only `recommended_stage`. A confirmed current assessment requires a full week of bh observations and a fresh profile for all five mandatory slices. The assessment then equals `min(recommended_stage, cp_floor)` (§5.1). A value of 5 means only `stage5_bh_gate_status = passed`. Stage 5 also requires `stage5_cp_gate_status = passed`, `form093_metric_gate_status = passed`, and `form093_real_change_gate_status = passed` (§5.2), plus assignment by a human mentor. Without that assignment, the calculation yields at most stage 4. Check the actual start of Work Development separately.

### 12.3a Target rhythm by stage (Navigator)

The navigator shows the practitioner the following “target rhythm for stage N”:

| Stage | Target hours/week | Purpose |
|---|:---:|---|
| 1 Sporadic | 2 | Start practicing |
| 2 Practitioner | 4 | Practice regularly |
| 3 Systematic | 6 | Master methods |
| 4 Disciplined | 10 | Sustain the work |
| 5 Proactive | 10 | Maintain the full target |

These figures are not bh.inv thresholds (see §12.2). They provide a **rhythm target** for notifications and guides. When the stage changes, the bot notification includes the corresponding target.

### 12.3b Source of truth and synchronization

This section (§12.1–§12.3a) is the **single source of truth** for the Attestor's norms. The implementation in `stage_config.py` mirrors them. Version v5.0.1 aligned the stage 4 norm with PD.FORM.001/.003 at 10 hours per week and 120 cumulative hours. The current runtime still uses the earlier values of 8 hours per week and 96 cumulative hours. This remains a known migration gap until a separate code commit and regression check. Do not assume the new norm is in effect automatically.

| Norm | Pack source | Code mirror |
|---|---|---|
| Calculation windows (ACCOUNTING_WEEKS) | §12.2 bh.sys/bh.inv tables | `ACCOUNTING_WEEKS` |
| bh.sys thresholds (S_THRESHOLDS) | §12.2 bh.sys table | `S_THRESHOLDS` |
| bh.inv thresholds (T_THRESHOLDS) | §12.2 bh.inv table | `T_THRESHOLDS` |
| bh.met/awr/agn rubrics | §12.2 tables | `norm_m / norm_w / norm_a` |
| bh.stb rubrics (norm_stb) | §12.2 bh.stb table | `norm_stb` |
| STAGE_GATE_MATRIX matrix | §12.3 matrix | `STAGE_GATE_MATRIX` |
| Cumulative hours (CUMULATIVE_HOURS_GATE) | §12.3 matrix, “Cumulative hours” row | `CUMULATIVE_HOURS_GATE` |
| STB_GATE | §12.2 bh.stb block | `STB_GATE` |
| AWR_WINDOW_DAYS | §12.2 bh.awr, “Window: 30 days” | `AWR_WINDOW_DAYS` |
| Target rhythm (TARGET_HOURS_PER_STAGE) | §12.3a | `TARGET_HOURS_PER_STAGE` |
| W_WEIGHTS / A_WEIGHTS weights | `iwe-actions-catalog.md §7.4/§7.5` | `W_WEIGHTS / A_WEIGHTS` |
| compute_stage_mvp algorithm | §12.3 pseudocode | `compute_stage_mvp` |

**Change rule:** update the norm here first in a pack commit. Then mirror it in `stage_config.py` in a code commit that references the pack commit. Use the reverse order (code → pack) only when mirroring a formula bug fix, not when changing values.

### 12.4 bh. ↔ cp. cross-check (§4)

| bh characteristic | cp slices for independent cross-check | Note |
|---|---|---|
| bh.sys | cp.rhy | Compare practice frequency with the person's account of their rhythm. Do not copy the value |
| bh.inv | cp.rhy + cp.skl | Time gives a reason to check rhythm and method mastery, but does not prove either |
| bh.met | cp.iwe + cp.knw | Cross-check the number of methodical events against the quality of IWE management and knowledge |
| bh.awr | cp.wld + cp.int | Reflection events provide evidence for checking worldview and thinking |
| bh.agn | cp.agt | Event volume and self-assessed share of self-initiated actions. Neither measures the person's share of the decision (§13.1.2, clarified on 21 November 2026). A discrepancy requires a follow-up |
| bh.scl | cp.agt + cp.traj | The scale of work products provides evidence for questions about agency and trajectory |
| bh.stb | cp.rhy | Compare gaps with the assessment of how the person gets back into a rhythm |

No row in this table defines an assignment function `bh → cp`. Agreement increases confidence. A material discrepancy leads to a follow-up question, an artifact audit, or an `indeterminate` status.

### 12.5 Known MVP limitations

1. **bh.agn without initiator.** `wp_created` has no `initiator` field. The MVP treats all wp_created events as self-initiated.
2. **Do not use WakaTime in bh.inv.** It covers all repositories. Use slot_logged (four sources: active and the self_report_* variants) plus lesson_completed to measure learning time accurately.
3. **rcs-collector does not implement bh.stb.** Add the missing max_gap query to stage_evaluator.py.
4. **bh.scl without actual_hours.** The implementation uses a fixed weight instead of actual time. Adding the field remains pending.
5. **cp slice TTL is not automatic.** The diagnostician checks it manually. An automatic trigger remains pending.
6. **The runtime does not implement the dedicated stage 5 gate.** Do not treat the current calculations as an implementation of §5.2 until a separate migration and a regression check confirm fail-closed behavior.

## 13. v6.0 model — consistent characteristic profile

> **Status:** `draft`, `implementation_status: partial`. Active since 15 October 2026: the §13.3 formula, with four characteristics acting as gates (§13.1). Active since 8 December 2026: the two-path rule in §5.1. Not active: environment capability (phase 2) and time spent on new activities as a stage condition (§13.3a). This model is versioned alongside §1–12 (v5.0.1). §1–12 apply to accounts without a stage log entry (§13.6). Each rule states its own status.

### 13.1 Characteristic Catalog

The table below lists the characteristics of the competency axis (`mastery`). The pilot decided on 20 November 2026 to add curiosity, and it entered the catalog on 21 November 2026. The list is not an invariant of the model: the pilot can expand or change it. Each characteristic has aspects. An aspect clarifies a characteristic rather than introducing an independent counter: one indicator has one home.

| Characteristic | canonical_id | Definition (one line) | Type (personal/environmental) | Status in production calculation |
|---|---|---|---|---|
| Composure | `composure` | Keeps attention and work on the chosen focus and brings them back after a distraction, over a slot, day, week, month, quarter, or year (clarified on 17 November 2026, PD.FORM.145) | Personal | In the profile; counts toward the stage minimum |
| Agency | `agency` | Sets the direction of activity, makes decisions, and initiates changes with their consequences in mind | Personal | In the profile; counts toward the stage minimum |
| Worldview maturity | `maturity` | Develops a considered view of self, world, and development, as reflected in the reasons for decisions | Personal | In the profile; counts toward the stage minimum |
| Systemic thinking | `systemic_thinking` | Uses system descriptions to examine and change the objects of activity | Personal | In the profile; counts toward the stage minimum |
| Tool readiness | `tool_readiness` | Has tools that are available, fit for purpose, and operational | Environmental | In the catalog; phase 2, no source yet |
| Clarity | `clarity` | Integrates worldview and systems thinking into a working artifact rather than merely repeating terms | Personal; `gate` in `PD.FORM.093` | In the profile; does not count toward the stage minimum (clarity bridge, decision of 15 October 2026) |
| Productivity | `productivity` | Produces value per unit of time | Personal; `supporting` in `PD.FORM.093` | In the catalog; not included in the calculation |
| Resourcefulness | `resourcefulness` | Mobilizes available resources for an activity | Personal; `supporting` in `PD.FORM.093` | In the catalog; not included in the calculation |
| Curiosity | `curiosity` | Shows a sustained drive to understand the unfamiliar, seek new things, and ask questions without an external prompt; treats what is unclear as material to explore, not as a threat (the pilot chose option A of the scale specification, §11.1, on 20 November 2026 and chose the name on 21 November 2026; §13.1.7) | Personal | In the catalog; excluded from the stage calculation by the pilot's decision of 20 November 2026 and from the graduate profile in `PD.FORM.093` by the decision of 21 November 2026; no source |
| Stress resilience | `stress_resilience` | Returns to a working state after emotional disruption; see `PD.FORM.093`, card 8, §3.2, for the measure and its boundaries (clarified on 21 November 2026 following the pilot's decision of 20 November 2026; previously, “handles pressure without disrupting practice”) | Personal; `supporting` in `PD.FORM.093` | In the catalog; not included in the calculation |

**Status legend.** “In the profile” covers exactly five personal characteristics, as the pilot decided on 15 October 2026. “Counts toward the stage minimum” means the characteristic participates in the calculation of that minimum.

**Terminology clarification (updated on 31 October 2026).** “In the profile,” “counts toward the stage minimum,” and “supporting” describe participation in the stage calculation in THIS model (§13.3). They form a separate axis. In the “Status in production calculation” column, counting toward the minimum is distinct from `gate` in `PD.FORM.093`. There, `gate` refers to a composite condition for advancing to stage 5 (§5.4 of that document). The pilot clarified on 20 November 2026, item 3, that this condition applies to stage 5, not to the qualification degree. The threshold values belong to calibration. `PD.FORM.093` labels clarity as `gate`, while this model includes it in the profile but does not yet count it toward the stage minimum, under the clarity bridge decision of 15 October 2026. The two statuses stay separate.

**Two meanings of “Tool readiness.”** The platform state axis `belonging` (tiers T0–T4) uses the same name. It is a different entity: it describes what the system knows about the user, not a characteristic. The pilot rejected renaming the characteristic on 13 September 2026 because participants in the Composure practicum had already heard the term at the kickoff that day. Context, not the name, distinguishes the entities.

**Measurement structure (FORM.088 §2, “quartet”).** Every characteristic, both in the v5 catalog and in this v6 section, uses four elements: characteristic / indicator / value (current + baseline) / potential (best demonstrated value and the conditions under which it was demonstrated). Characteristic, indicator, and value stay unchanged (see §13.2). The pilot defined potential on 20 November 2026, item 13 (`PD.FORM.088` §2). Record it for the entity that exhibits it. Do not credit the person with a result from the pair unless the person's contribution to the decision is identifiable. See §13.7 item 2 for how to record potential for each characteristic.

**General measurement rules (pilot decisions of 17 and 20 November 2026).** These rules apply to every characteristic in the catalog. Individual entries supply only references and details specific to that characteristic.
1. **Bearer.** The person is the bearer of the learner stage. As the pilot put it on 20 November 2026, “they are like that even without the tools.” The pilot accepted three tests on the same date. Remove the AI environment for the duration of the measurement window: if the trait remains, it belongs to the person. Keep the environment but replace the person: if the trait remains, it belongs to the AI environment (the catalog captures it under tool readiness for the person–AI environment pair, §13.1.5). If the trait disappears in both cases, it belongs to the pair. The development program builds an Iron Human, the person–AI environment pair (`PD.FORM.001`). The stage records the person's growth in the learner role. The Iron Human ladder is a separate draft (IWE mastery stages, §6.3). By default, an IWE event is evidence about the pair. Credit the person with their contribution to the decision. If that contribution cannot be isolated, record the evidence for the pair and mark the person's value “no data,” not zero. The scale specification (Parts 6 and 10) clarifies that an agent proposal accepted unchanged also provides no data about the person's contribution. Do not count the same evidence twice. Assign a given trait to one characteristic only, but distinct traits from the same episode, such as who chose the direction and why, can belong to different characteristics.
2. **“No data” ≠ a low value.** Zero events over 30 days means “no data.” When there are no data, the person's previous stage stays in effect, as the pilot decided on 17 November 2026.
3. **Scope ≠ level (scale model, pilot decision of 17 November 2026).** The size of the audience for an action or a transfer of knowledge (oneself, immediate circle, community, or society) measures scope. Indicators in older rubrics that describe only audience size, such as “sets the agenda for the immediate circle” or “I decide what others do,” do not establish the characteristic's level. The act of teaching a method can itself provide evidence of mastery.
4. **Pack and scale specification.** The pack maintains the definitions, aspects, boundaries, bearers, and actual source status. The scale specification defines levels 0–5, thresholds, and the annotation procedure. Calibration and calculation belong to separate work. Keep the old rubrics (`cp.*`, `bh.*`, and the `PD.FORM.093` cards) until the scale specification replaces them. Note discrepancies with definitions in the rubrics themselves. A note marked “pilot decision” records a decision. Clarifications from the scale specification and its independent check point to the specification.

**Profile composition and supporting characteristics.** Not every characteristic in the catalog contributes to the stage calculation in the same way (§13.3). Curiosity does not contribute at all (§13.1.7). **In the profile (pilot decision of 15 October 2026):** five personal characteristics: composure, agency, maturity, systemic thinking, and clarity. **Four count toward the stage minimum** (`min_lichn`/`v2`). Clarity is in the profile but does not count toward the minimum while the clarity bridge gives everyone the minimum score. Tool readiness is an environmental characteristic in the catalog. It joins the profile in phase 2, once it has a source (§13.2). **Supporting characteristics:** productivity, resourcefulness, and stress resilience. The same read endpoint serves these and the profile characteristics (dashboard contract, §13.7 item 4). The system tracks them alongside the others, but they **do not enter the `stage_v6` calculation** and cannot block it through `dormant-no-source`. Two of the three, resourcefulness and stress resilience, currently have no source (§13.2). If all nine characteristics were mandatory, the formula could never produce a result. That would be a reason not to introduce it at all.

**Composition by phase (pilot decision of 15 October 2026).** The initial production profile has five personal characteristics with sources: composure, agency, clarity, maturity, and systemic thinking. The decision called these characteristics “mandatory.” Tool readiness joins the profile once it has a source (§13.2). Check each change to the profile in a separate shadow run alongside the production calculation. Adding a characteristic can lower the stage: [3,4,4,4,4] → 4; with tool readiness scored 1, [1,3,4,4,4,4] → 3.

#### 13.1.1 Aspects of composure

> **Clarification of 17 November 2026 (pilot decisions; hypothesis pending calibration in PD.FORM.145).** The series “in an instance of work / over time / in the result” mixes two dimensions: scale (one instance of work or several) and timing. The target model describes composure by window (slot → day → week → month → quarter → year), with a level from 0 to 5 in each window. The phases “before / during / after” apply to the slot. Consistently setting aside a slot to learn something new, regardless of its length, and resuming after breaks remain aspects of composure for windows of one week or longer. The number of hours is a separate condition (§13.3a). Composure does not measure how a person manages their state. That belongs to productive state (PD.FORM.038). The aspects below remain the current description until the calculation switches.

- **In a specific instance of work:** attentiveness, concentration, control over switching, and management of state and routine.
- **Over time:** systematic practice is the broad aspect that captures repeatability. Regularity, rhythmicity, and recovery after breaks refine it; they do not need separate counters.
- **In the result** (added on 13 September 2026): brings what they start to completion and produces an artifact instead of stopping midway. This aspect uses the same behavioral signals as the other aspects over time: Time Accounting, time investment, and sustained practice. It does not introduce a new counter. **The boundary is structural, not technical** (see §13.1.6). This aspect has an independent place in the stage model regardless of the status of a nearby characteristic on another ladder. See §13.2 for the operational caveat about the partial overlap with signals from the broken formula on the other ladder. This section defines the boundary between concepts; §13.2 addresses what the source can support.

Boundaries: composure ≠ agency. Agency sets the direction; composure keeps the work moving in that direction. Composure ≠ tool readiness. Composure concerns mastery in using tools; tool readiness concerns whether the tools are available.

#### 13.1.2 Aspects of agency

Independent goal setting, initiative, autonomy in decisions, responsibility for decisions, course correction, and the scale of changes a person initiates. Agency does not mean “do everything yourself.” Deliberately adopting someone else's goal or delegating to AI also demonstrates agency. The criterion is who made the decision and on what grounds.

**Contribution to the decision.** The pilot decided on 20 November 2026 who bears agency and how to credit a person's contribution to a decision (§13.1, general rule 1). The agency scale specification (Part 6) counts any of the following as a personal contribution: setting the task or direction yourself; correcting or adding to an agent's proposal; or deliberately adopting someone else's goal or delegating to AI and stating why. Assign a low value only when the person has an open choice: the agent asks for a direction instead of suggesting one. The specification describes the procedure, and the pilot decided on 20 November 2026 how often to offer an open choice. Current sources do not independently substantiate initiative or responsibility for decisions. Do not use event counts as substitutes. The agency scale specification (Part 6) defines the levels, thresholds, and annotation procedure. Calibration is separate.

**Four distinct objects (corrected on 21 November 2026).** (1) The agency characteristic is the catalog entry above and `CHR.K.001`. (2) `cp.agt` is the current diagnostic slice: a self-assessment of the share of self-initiated actions. It does not measure the person's contribution to decisions. (3) The Profiler's `agency_idx` combines activity and regularity: slot regularity, activity, learning, responses to notifications, and tenure. It does not measure agency, but it contributes to the graduate profile threshold in `PD.FORM.093` under that name. (4) `bh.agn` is the volume of work product and Strategizing events over 30 days. The owner of the calculation is responsible for distinguishing “no data” from a low value and deciding whether to rename `agency_idx` or remove it from the graduate threshold. The owner of the related work received the requirement to distinguish who made a proposal from who made the decision in event records. `MIM.M.004`, the delegation scale by qualification degree, is a different concept: it describes how responsibility is distributed on an external qualification ladder, not personal agency. Its name is now “delegation,” and it is outside this catalog.

**Comparison with `PD.FORM.113` (21 November 2026).** `PD.FORM.113` describes a broader concept: desire + opportunity + responsibility, with scope extending to humanity and an “Elite” cluster. It does not enter the calculation. The desire to initiate and the willingness to take responsibility are aspects of agency here. Opportunity in the sense of resources, mastery, and context is not agency: tools belong to tool readiness, and the owners of the other characteristic definitions check the remaining overlaps. Community, society, and humanity measure scope, not level of agency. Both documents distinguish agency from activity. In `PD.FORM.113` §2, the distinction rests on scale, which this model treats as scope. Here it rests on the person's contribution to a decision. The agency measure currently used as a gate is the narrow version: `PD.FORM.108` uses `cp.agt` with a threshold of ≥4 for entry to Work Development (RR).

#### 13.1.3 Aspects of worldview maturity

Considered and well-grounded beliefs, consistency, willingness to revise beliefs when new evidence appears, a connection between beliefs and activity, and reflection on one's development. Counting reflection events does not establish maturity. The sources are diagnostics for comparison and conversation records, as the pilot decided on 20 November 2026.

**What the scale measures (clarified on 21 November 2026; scale specification, Part 7; pilot decision of 20 November 2026).** The scale measures the quality of the reasons for decisions, not the content of a person's worldview. The current `cp.wld` slice measures the phase of the worldview arc (`PD.FORM.080` §3). Those phases already map to stages, so using the phase as a measure of maturity would derive the stage from itself. Use conversation records as evidence of maturity: decisions that people make and the reasons they give. Follow the annotation procedure in the scale specification (Part 7, §7.7): automated export, independent blind annotation, mentor review of a sample, and a monthly test without the agent. If the agent supplies a ready-made rationale, apply general rule 1 in §13.1.

Boundaries: agency concerns who decided and whether they changed direction. Maturity concerns the quality of their stated rationale and how they revise it. Systemic thinking concerns the description of the object that informs their decision. Do not count the same episode twice as an event.

#### 13.1.4 Aspects of systemic thinking

Command of system distinctions, building models, working with relationships and levels, and accounting for dynamics and consequences. The central aspect is using a system description to make a decision: the person justifies a choice, identifies effects and constraints, and checks the consequences. The existence of an analysis alone does not establish this characteristic.

#### 13.1.5 Aspects of tool readiness

Functional coverage, access to information, integration among tools, availability and reliability, and configurability. This characteristic describes the relationship between the performer and the environment. It is a property of the working conditions, not an internal ability.

Boundary with agency and systemic thinking: the availability, fitness, and operability of tools indicate tool readiness. The ability to build tools and manage the environment indicates agency or systemic thinking. Mastery in using the environment for work indicates composure.

Boundary with resourcefulness (§13.1.6): tool readiness is having the necessary tools available, a passive state. Resourcefulness is being able to mobilize them, an active quality.

**Tool readiness scale (pilot decision of 15 October 2026).**

| Score | Indicator |
|---|---|
| 1 | The person has no work environment of their own and uses only a bot or browser. |
| 2 | The environment is partial: a browser-based Assistant or a connected digital twin, but no repository of their own. |
| 3 | The person's own environment provides tools for the main work functions: planning and tracking, knowledge and memory, and an AI Assistant. Day Open and Day Close, or their equivalents, work. Example: the IWE template is installed and a browser version of the AI environment is available. |
| 4 | All of score 3. The tools are integrated and exchange data without manual transfer. The environment receives updates and has no critical failures in a month. At least 50% of the methods in the lifestyle and work method catalog (LMS.M) that have a tool in the environment are set up and working. Example: the IWE template is current and the installation check finds no critical gaps. |
| 5 | All of score 4. At least 80% of those methods are set up and working. The environment supports configuring rules, agent roles, and memory, and it applies and retains those settings. |

Scores 3–5 describe environment functions: coverage, integration, reliability, and configurability. The IWE template is an example, not a requirement. Score another environment with the same functions the same way, as the pilot decided on 20 November 2026, item 19. The bearer of tool readiness is the person–AI environment pair, the Iron Human (§13.1, general rule 1). Count methods that are set up and work in the environment, regardless of how often the person uses them. Frequency belongs to composure, as does mastery in using the environment. The T0–T4 account tier is not a source; it only shares the name (§13.1).

#### 13.1.6 Clarity, productivity, resourcefulness, and stress resilience

The pilot decided on 13 September 2026 to bring four entries from `PD.FORM.093` into the catalog as distinct characteristics (§3.2, “Eight Characteristic Cards”: clarity in card 1, and productivity, resourcefulness, and stress resilience in cards 6–8). Keep them separate from existing characteristics. Clarity, in particular, is distinct from maturity and systemic thinking. It concerns combining the two into a concrete result now, rather than evaluating the rationale or tool in isolation.

Clarity is a gate characteristic for the 4→5 transition in `PD.FORM.093` (summary table in §3.1, composition rule in §5.4; baseline ≥4). Productivity, resourcefulness, and stress resilience are supporting characteristics. Their baseline target is ≥3. A lower score does not block the transition, but requires an individual plan.

**“Production capacity” is outside this catalog. The boundary is structural, not technical.** `PD.FORM.093` defines production capacity as a separate gate characteristic: does the person bring work to an artifact at all? The 0–5 score depends on the number of completed instances of work, but the underlying distinction is whether there is a result. Productivity measures a different axis: how much value the person produces per hour. The two use different measurement intervals and are not directly comparable. Production capacity gates the qualification degree (the external ladder, §13.4), not the RCS stage in this document. **It is outside the stage catalog BECAUSE it belongs to another ladder, not because its formula is currently broken.** The fact that `production_capacity_idx` is always 0 in production reflects a collector bug, not a reason to draw the conceptual boundary. Fixing the bug does not move the characteristic into this catalog.

Separately, the “in the result” aspect of composure (§13.1.1) **has an independent place in the stage model**. Finishing what one starts and producing an artifact are part of composure. Some of its signals (`bh.inv`, `bh.met`) overlap with those of the broken production capacity formula. This does not make either one an aspect of the other. The two have independent rationales and use overlapping but distinct data, which is acceptable across different ladders.

#### 13.1.7 Curiosity (pilot decision of 20 November 2026; added on 21 November 2026)

The pack points to the “Curiosity as a background trait” marker (`PD.FORM.099`). The bearer is the person. For the person–AI environment pair, mark it “not applicable” until there is a separate measure. Curiosity is in the catalog but not in the stage calculation, as the pilot decided on 20 November 2026. It is also outside the graduate profile in `PD.FORM.093`: on 21 November 2026 the pilot rejected the proposal to expand that profile from eight to nine characteristics (scale specification §11.6, item 1).

Boundaries: maturity and systemic thinking concern the quality of understanding and reasoning; curiosity is the drive to understand. Dropping work already taken on to pursue a new interest, or using curiosity as avoidance, concerns composure. The decision to create a work product concerns agency. Momentary interest is a state; curiosity as a characteristic is the typical level over 4–8 weeks. Do not count questions that arise solely from a schedule or exercise. The scale specification (Part 11) describes the annotation unit, levels, and candidate sources. Thresholds and the choice of source belong to calibration.

### 13.2 Sources and Measurement Integrity

Each characteristic has an explicit source: an automatically recorded event, a diagnostic task, a self-report questionnaire, or no source. A norm without a source **does not activate** and does not feed recommendations (rule D4, unchanged). `PD.FORM.095` defines the semantics of `bh.*` events and distinguishes behavioral evidence from diagnostics. This document only maps existing events to the aspects where they belong. It does not redefine them.

| Characteristic | Current source | Status |
|---|---|---|
| Composure | `bh.sys`/`bh.met`/`bh.stb` (events; semantics in `PD.FORM.095`). Time spent learning new things (`bh.inv`) is a separate condition (§13.3a) and does not count toward composure. | Active |
| Agency | `bh.agn` (event volume; no initiator field) + `cp.agt` (self-assessment) | Active as a technical source, but does not measure the person's contribution to the decision (§13.1.2). The target source is conversation records: tasks framed by the person, decisions about direction, and changes to agent proposals. The scale specification defines the annotation procedure (clarified on 21 November 2026). |
| Maturity | `cp.wld` (diagnostic) | Active with a caveat: the slice measures the phase of the worldview arc (`PD.FORM.080` §3), not the quality of reasons for decisions (§13.1.3). v6 does not use `bh.awr`. v5 uses it for accounts without a stage log entry (§13.6), but it is not a source for maturity (§13.1.3). The target source is conversation records containing people's decisions and the reasons they give, as the pilot decided on 20 November 2026. |
| Systemic thinking | `cp.int` (diagnostic self-assessment) | Active with a caveat: the rubric requires analysis of real situations, but the diagnostic question asks for self-assessment. `cp.knw` is an informational slice and does not enter the calculation (clarified on 21 November 2026). |
| Tool readiness | Planned self-report questionnaire: installation version and components, failures over the past month, and integration among tools. The target source collects the template version and installation check results automatically. | Planned for phase 2 of the profile rollout. No calculation was in place as of 15 October 2026. |
| Clarity | `clarity_idx` (automatic calculation, `PD.FORM.093`) | Active |
| Productivity | Activity log over 4–8 weeks, partly based on self-report | Active with a caveat: the Profiler measures the share of days with a Day Open, not value. The `PD.FORM.093` “golden hour” rubric measures how the person manages their productive state. See `PD.FORM.093`, card 6, §3.2, for the two bearers and their measures (pilot decision of 20 November 2026, clarified on 21 November 2026). |
| Resourcefulness | — | **`dormant-no-source`** in production (pilot decision of 17 July 2026). There is no active source for mobilization, and the Profiler's technical indicator does not substantiate it. `PD.FORM.062` mentions mobilization in one line but contains no resourcefulness scale (clarified on 21 November 2026). The measure is mobilization (`PD.CHR.008` §2, scale 1–5). Access to tools belongs to tool readiness, as the pilot decided on 20 November 2026. The Profiler nevertheless uses the share of days with WakaTime for resourcefulness. This does not measure mobilization. The owners of calculation and calibration received the discrepancy. |
| Curiosity | — | No source. Candidate signals include new topics and research topics that lead to work products (scale specification, Part 11). Thresholds are part of calibration. |
| Stress resilience | Planned: recovery time (measure and related indicators in `PD.FORM.093`, card 8) | **`dormant-no-source`**. The code does not compute it: `stress_resilience_idx` is always `None`. Do not substitute a value. |

**Production status.** Resourcefulness and stress resilience, two of the four characteristics imported from `PD.FORM.093` (§13.1.6), both have status `dormant-no-source` in `learning.characteristic_norm`. The dashboard (§13.5) must show “no data” for both rather than substitute scores.

**The “in the result” aspect of composure** (§13.1.1) shares some signals with the broken `production_capacity_idx`: the collector does not populate `collected["work_products"]`. The `broken-zero` label applies to THAT qualification degree formula, not to the composure aspect itself. The aspect uses a narrower calculation with `bh.inv`/`bh.met`, both of which work as intended.

### 13.3 Stage: A Consistent Profile

> **The Architecture Gate is mandatory before the first code changes** that implement this rule in the stage evaluator (minimum matrix in §12.3 v5). The rule changes the algorithm for assigning a system-level stage. The pack formalization below does not require the gate. **The rule passed the Architecture Gate on 14 October 2026 and entered production on 15 October 2026.** `stage_evaluator` calls `activity_hub/core/stage_v6.py::derive_stage_v6`. The pilot decided on the initial set of mandatory characteristics on 15 October 2026. On 20 October 2026, the model owner accepted §5.1 and the strict interpretation of the `cp` component of §5.2 above. Two components of §5.2 are still missing from the code: (ii) the metric gate and (iii) confirmation of change scope. These omissions block clearance for the 4→5 transition pending the first candidate.

**Formula.** The profile is a vector of integer scores from 1 to 5 for the characteristics in §13.1. The formula reduces the vector to a stage using only the characteristics that count toward the minimum. Four currently qualify: composure, agency, maturity, and systemic thinking. Clarity is in the profile but does not count toward the minimum. Supporting characteristics (productivity, resourcefulness, and stress resilience) stay outside the formula and appear separately on the dashboard (§13.7 item 4). Sort the qualifying scores in ascending order: v1≤v2≤…≤vn. Currently n=4; it changes with the set of qualifying characteristics. `min_lichn` is the lowest score among the qualifying personal characteristics. Tool readiness is currently in neither v1..vn nor `min_lichn`: it is in the catalog for phase 2 and has no source. This change does not alter the rules for including it once a source is available. See §5.1 for the assignment procedure, including the two paths and stage 5. The decision of 31 October 2026 was not yet in the code at that point.

```
stage_v6 = min( v2 , min_lichn + 1 )
```

The same formula applies regardless of how many characteristics count toward the minimum, but its VALUE depends on which ones qualify. Adding or removing a qualifying characteristic can change the second-lowest score `v2` and `min_lichn`. The formula is total for profiles with at least two qualifying characteristics. It is monotone: raising any score cannot lower the result. This version does not cover `n < 2`. If the set ever shrinks that far, make a separate decision.

Examples with four qualifying characteristics. Clarity is in the profile but does not affect the result. Examples with tool readiness return in phase 2.
- Composure=3, agency=3, maturity=5, systemic thinking=5 → sorted [3,3,5,5] → `v2=3`, `min_lichn+1=4` → **stage_v6=3**
- Composure=1, agency=5, maturity=5, systemic thinking=5 → [1,5,5,5] → `v2=5`, `min_lichn+1=2` → **stage_v6=2**
- Composure=4, agency=4, maturity=4, systemic thinking=4 → [4,4,4,4] → `v2=4`, `min_lichn+1=5` → **stage_v6=4**
- Composure=2, agency=4, maturity=4, systemic thinking=4 → [2,4,4,4] → `v2=4`, `min_lichn+1=3` → **stage_v6=3**

**Hypothesis: composure requirements by window (17 November 2026, PD.FORM.145 §5; inactive until calibration).** Stage 2 requires level ≥3 in the slot window; stage 3, in the day window; stage 4, in both the week and month windows; and stage 5, in the quarter window for two consecutive quarters. Stage 1 has no requirement. This is stricter than the formula above, which allows composure to be one point below the stage. Calibration must reconcile the two. The formula above remains in effect.

**Consistency is a flag, not a blocker.** A spread of `vn−v1 ≥ 3` flags the profile as inconsistent. This is a diagnostic finding, not a separate stage. It lowers confidence and makes the lagging characteristic a development priority, replacing the bottleneck indicator. Inconsistency does not revoke the stage.

**Agency gate for 4→5.** Stage 5 (Proactive) also requires agency ≥4. At stages 1–4, agency participates like the other qualifying characteristics, with no separate threshold. The current formula already implies this condition because `min_lichn ≥ 4` at stage 5. Keep the explicit rule as a safeguard if the composition changes.

**§13.3a Time spent learning new things and additional stage conditions (pilot decision of 15 October 2026).** The final stage is the minimum of independent calculations: the characteristic profile (formula above), time spent learning new things, and mastery of methods. Each calculation returns a stage from 1 to 5 or `null`. If an enabled condition is unknown, the final result is `null`.

Time spent learning new things is the average number of hours per week invested in self-development. Count tracked slots, including self-reports at Day Close and Week Close, plus completed lessons. Do not count programming for work.

| Stage | Requirement |
|---|---|
| 2 | ≥ 4 h/week over 4 weeks |
| 3 | ≥ 6 h/week over 8 weeks |
| 4 | ≥ 10 h/week over 12 weeks |
| 5 | ≥ 10 h/week over 24 weeks |

There are no cumulative hour thresholds. The condition currently informs a recommendation and a question for the person. It does not enter the final minimum until a signal confirms that Time Accounting is enabled, gives its start date, and confirms complete coverage for the window. Without that signal, the calculation cannot distinguish “not tracked” from “zero hours.”

Mastery of catalog methods does not enter the minimum until the minimum set of methods receives approval.

**Missing data is a hard rule, not a reduction in confidence.** If a qualifying characteristic has no signal (`needs_refresh`; see §13.1 for composition), return `stage_v6 = null` until the data gap is filled. Do not calculate a less confident stage instead. Missing clarity does not invalidate the stage because clarity does not count toward the minimum. The v5 stage remains in effect (see `rcs_version`, §13.6). Do not invent values or hide missing data behind a lower precision. The lower confidence mentioned in §13.6 applies to a stage ALREADY ASSIGNED. It is not an alternative to the rule for missing data on qualifying characteristics.

**Partial profile when `stage_v6 = null`.** A `null` stage does not mean the dashboard has an empty profile. Display the value or an explicit `null` for each profile characteristic, so the reader can identify the gap. Show all three supporting characteristics regardless of the status of `stage_v6`. Withhold only the stage itself.

**Stress resilience is outside the profile by design.** It already has status `dormant-no-source` (§13.2), which is why it is a supporting characteristic (§13.1). If it counted toward the minimum, `stage_v6` would always be null for everyone, making the formula unusable. The same argument applies to resourcefulness.

**R1 (pilot decision of 13 September 2026; implemented on 15 October 2026).** The new formula replaces `check_rcs_stage()` directly at implementation. It does not introduce a separate, **user-facing** `stage_vnext` field that persists in the database alongside production results for weeks. It also does not require a formal comparison of real profiles as a **separate decision gate before the switch**. After the Architecture Gate, the v6 implementation switches algorithms atomically. The formula has been in production since 15 October 2026. v5 remains available for accounts with no entry in the stage log (§13.6). Live acceptance testing during the cascade rollout catches discrepancies. There is no separate decision gate before the switch. This decision concerns the order of work and the scope of the user-facing surface, not whether to perform ordinary engineering checks. **Clarification:** a shadow or test run of the new calculation on historical data BEFORE the switch is standard engineering practice when replacing a calculation. The decision rejects only `stage_vnext` as a separate, long-lived parallel path with its own decision gate.

**R2 (pilot decision of 13 September 2026; implemented on 14 October 2026 in `PD.FORM.093 §5.2`, card 4): narrow the regularity formula (`regularity_idx`) for the 4→5 transition gate (§5.4).** **Corrected rationale:** the original wording attributed the overlap to `cp.skl`, which regularity does not use. `cp.skl` appears in composure, production capacity, and productivity (§5.2, cards 3, 5, and 6). Regularity (§5.2, card 4) and composure (§5.2, card 3, `composure_idx`) use the same automatically calculated inputs: hours per week spent on Self-Development Methods (WakaTime/LMS) and regularity of slot planning (`day_open_completed`/`day_close_completed`). They differ mainly in the observation window, which is shorter for composure and explicitly 12 weeks for regularity. Regularity also tracks a four-week streak of autonomous activity: `wp_created.initiator=self` without external triggers. The pilot decided to narrow regularity to what composure does not measure: the 12-week window and the autonomous streak. The decision keeps the characteristics separate and leaves the 4→5 thresholds unchanged. **This redefines the concept, not just the formula.** In `PD.FORM.093`, regularity previously meant composure over a longer window. With the change, it means long-term stability and autonomy, without duplicating composure's inputs. The `≥4` threshold and the gate calculation in §5.4 stay unchanged. The formula itself belongs in `PD.FORM.093 §5.2`. This item records the decision and the corrected rationale for both documents.

### 13.3b Activity Path (pilot decision of 31 October 2026)

**The pilot decided on 31 October 2026, and the path went live on 8 December 2026.** Set `STAGE_TWO_PATHS=0` to restore the previous calculation. The activity path uses `stage = min(v2, min_lichn + 1)` (§13.3) with characteristics that behavior and work artifacts can measure, without diagnostic slices. The set is **composure, agency, and clarity**. **Clarity remains optional** because the clarity bridge gives everyone the minimum score (pilot decision of 15 October 2026; see §13.3 and `OPTIONAL` in the calculation). The path therefore calculates the stage from composure and agency. The main production calculation currently uses four qualifying characteristics (§13.1). Clarity appears separately and does not enter the minimum until the bridge changes. Adding clarity to the minimum changes results, so check the change in a shadow run. Maturity and systemic thinking manifest in reasons for decisions and system descriptions (§13.1), so they stay on the diagnostic path. The activity path does not assign stage 5 (§5.1, §5.2). The missing-data rule (§13.3) applies: no signal for a required characteristic yields `null`, not a result based on partial data. Diagnostics then determine the stage. The pilot decides changes to the set, and each change goes through a shadow run alongside the production calculation (§13.6).

Switch production only after a shadow run on all participants who have given consent. Produce a “stage before → stage after” table. The first production run does not send advancement notifications. The Architecture Gate decision record `DRR-archgate-stage-monotonic-no-gate` describes the rationale and risks.

### 13.4 Three Distinct Ladders

This model calculates only the **stage** defined in §13.3. It has five values and has been in production since 15 October 2026. The model is still a draft, with `implementation_status: partial`. The stage differs from:
- **Qualification degree** (eight degrees, from Learner to Revolutionary). The Methods Council decides the degree based on a defense and the person's results. The learning system sends the confirmed degree to the platform. See the [qualification system](../qualification/PD.QUAL.001-qualification-system.md#awarding-a-degree) for the procedure and its mapping to initial platform statuses. PD.FORM.105 describes the degree characteristics.
- **Scope of change** (a separate scale from 1 to 6). `PD.FORM.093` uses it as a gate for the 4→5 transition.

Sources regularly conflate the ladders. Production capacity (§13.1.6) is a case in point: it gates the qualification degree, not the stage.

### 13.5 The Attention–Worldview–Mastery–Systems Cascade

This is an explanatory projection, not a formal mapping from each column to a characteristic. The pilot decided on 13 September 2026 not to force a mapping for the Mastery column. Read the cascade through the practicums: S0 Rhythmicity introduces attention; S1 Composure strengthens attention and introduces worldview; S2 Agency strengthens worldview and introduces mastery; S3 Systemic Thinking strengthens mastery and introduces systems. Growth accumulates rather than switching from one focus to the next. Nothing drops out along the way. All characteristics confirm a stage together, not one at a time.

The mismatch between the name of a practicum and its actual focus predates this model. S1 and S2 actually target `cp.wld` and `cp.skl`, respectively. This is an intentional part of the cumulative design, not an error.

### 13.6 Versioning and Backward Compatibility

- **Do not confuse the stage version with the survey version.** The self-assessment log has a field also named `rcs_version`. It stores the version of the survey text: `v5.0`, `v6.2` from 20 December 2026, and `v6.3` from 26 December 2026 (§6.1). It does not identify the stage calculation model.
- `rcs_version`: `v5.0` (§§1–12) and `v6` (this section; stage calculation in production since 15 October 2026) coexist. The digital twin (`3_derived.3_4_qualification`) reports the stage version explicitly in `rcs_version`. It uses `v6` for results from the `learning.stage_transitions` log and `v5` for results from the previous Profiler ladder when the account has no log entry. Do NOT rewrite existing `cp_assessments` records. Store the v6 assessment as a new record with `source_assessment_id`, `source_rcs_version='v5.0'`, `derivation_version='v6.mig.1'`, and `derived_at`.
- **Renaming and consolidation** go through the `canonical_id` + `alias_name` layer only. See the delegation scale rename in §13.1.2. The agency consolidation of 13 September 2026 was reversed on 21 November 2026. **Mechanism: a separate physical satellite table** with `(catalog_version, canonical_id, alias_name, legacy_key)`. Do not use `registry-view` or **add nullable fields to `learning.characteristic_norm`**. Adding fields would still change the production table schema and require a backfill. Set the minimum schema requirements before coding. The row primary key `(catalog_version, canonical_id, alias_name)` identifies each record. A separate **`UNIQUE (catalog_version, alias_name)`** constraint enforces the rule that an alias resolves to exactly one `canonical_id` per catalog version. The composite primary key alone would allow the same alias with different canonical IDs. In the other direction, a `canonical_id` can have several `alias_name` values, such as `cp.agt`, `agency_idx`, and `CHR.K.001` for agency. Both constraints allow this. Records for a published `catalog_version` are immutable. A consolidation creates a new version rather than rewriting a published one. Existing readers (`dt_calc.py`, `cp_assessment.py`) keep reading the legacy keys until a separate switch decision. The satellite table adds a mapping; it does not migrate the underlying data. This is a backward-compatible ROLLOUT, not a promise of no schema changes. Switching primary keys, uniqueness or foreign-key constraints, or API contracts to canonical IDs, if needed, requires a separate and potentially breaking decision during implementation.
- Deterministic derivation pass: `cp_scores` + bh metrics → a v6 profile with a confidence field for every scored characteristic. Confidence describes how much to trust a value already assigned, based on factors such as source freshness. Missing signals for qualifying characteristics follow the stricter rule in §13.3: `stage_v6 = null`, not low confidence.
- **Stages 1–4:** two independent paths (§5.1, in effect since 8 December 2026). Diagnostics do not block assignment. Do not assign a stage at Worker qualification degree or above. If there are no data, assign stage 1. **Stage 5:** the formula in §13.3 can yield 5 when all four characteristics score high enough, but a stage entry requires a `cp` stage of at least 5 and a fresh `cp.agt` score of 5. The current rule requires scores of 5 on all five slices (decision of 20 October 2026). The wording in §5.1, dated 31 October 2026, and the acceptance decision of 20 October 2026 specify “only through diagnostics and the composite gate in §5.2.” The pilot decided on 23 December 2026 that only a human mentor assigns stage 5. The calculation and diagnostics show readiness. Neither `main` nor the branch implements parts (ii) and (iii) of the §5.2 gate. Profile inconsistency remains a flag (§13.3, “Consistency is a flag, not a blocker”).

### 13.7 Open Items Before Coding

1. Resourcefulness. Resuming the calculation requires a verified source of observations about mobilization under the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). Source verification and calibration remain a separate decision.
1a. Stress resilience. Resuming the calculation requires observations of recovery time after emotional disruption, under the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). A GAD-7 anxiety questionnaire result can accompany the episode description. PD.FORM.093 §5.2, card 8, clarifies the measure and the open question about its source.
1b. **The derivation pass is not fully specified.** §§13.3 and 13.6 define the formula and the confidence rule, but do not define how to reduce each sourced profile characteristic's raw signals to an integer from 1 to 5. The missing details include weights, freshness windows, and `needs_refresh` thresholds for each characteristic. The initial description of tool readiness (§13.1.5) had only qualitative aspects and no metric scale. This did not block marking this section `draft`/`not_implemented`. A complete derivation specification remains a required part of the cascade plan. **Update of 15 October 2026:** the tool readiness scale is in §13.1.5. Composure, agency, and clarity need conversion rules for the v6 scale before they enter the calculation. Values from the graduate profile (`PD.FORM.093`, a different ladder) are candidates only.
2. **Potential** (§13.1, FORM.088 quartet). On 20 November 2026, item 13, the pilot defined potential as the best demonstrated value for the bearer, with the conditions of the demonstration (`PD.FORM.088` §2). Only the recording procedure for each catalog characteristic remains open: fields, window, and demonstration conditions. This belongs to the scale specification and calculation work (clarified on 21 November 2026).
3. The cascade plan covers where to apply updates (bot, `activity-hub`, template rubric, guides, and practicums) and how to migrate existing profiles from v5 to v6. This section does not specify those changes.
4. The cascade plan specifies a unified characteristic dashboard. It gives practicums and guides a read contract instead of having them read `cp`, `bh`, and `PD.FORM.093` directly. Implementation is separate.
5. Collect telemetry for aspects marked ⚠ in the v5→v6 mapping from the v6 release onward. Use aggregate proxies until separate events exist. Do not backfill telemetry.
6. ~~Update the regularity formula in `PD.FORM.093 §5.2`, card 4, in that document (§13.3 R2).~~ **Completed on 14 October 2026.** See R2 above.
7. **Document maintenance is complete.** The `updated` field reflects the update, the Roadmap (§9) lists v6.0 instead of v6.0-draft, `related` and `source` include FORM.095, FORM.113, and FORM.143, and the `PD.MAP.001` Pack Navigation Map entry reflects the changes. **The header `version` intentionally stayed unchanged until 31 October 2026**, first at `v5.0.1` and later at `v5.0.3`, because it identified the production calculation. Section 13 entered production on 15 October 2026 (`implementation_status: partial`), so “§13 is not implemented” no longer applied. The pilot raised `version` to v6.0 on 31 October 2026. The next header version, v6.1, corresponds to the two-path rule (§5.1) going live. The document has no separate table of contents or section index. The `##` and `###` headings provide navigation, so the table-of-contents item does not apply.
8. **Implementation finding; requires a separate check.** Both `PD.FORM.143` (Actor normative profile notation (NORM.axis.state.chr)) and `characteristics-by-state-draft.md` already use nine families, A–I. Family A still lists the old set of eight `PD.FORM.093` characteristics: clarity, agency, composure, regularity, production capacity, and three supporting characteristics. That list treats regularity as a separate entry and includes production capacity without distinguishing its ladder. The families are not a competing catalog: they describe qualification degrees and extend FORM.093. The wording of Family A needs to reflect this change and the regularity change in `PD.FORM.093 §5.2` (R2, §13.3). The cascade plan covers that update.

## 14. Working with AI by Stage (from Addressing AI, PD.METHOD.024)

### 14.1 Three Modes of Working with AI: Learner → Professor → Team

As people advance through the stages of Personal Development (LR), they change both how they interact with the model and how they see their role in that interaction. The modes are not mutually exclusive, but each takes priority at particular stages.

#### Learner Mode (Stages 1–2)

Use AI primarily for explanations, examples, and answers to questions. The main aim is to gain knowledge you do not yet have.

**Interaction pattern:** “Explain X to me,” “Give me an example of Y,” “What is Z?”

**Risk:** mistaking the feeling of understanding for actual understanding (→ antipattern M-080). An explanation can make you feel that you understand. Test yourself: can you explain it to someone else in your own words, without AI?

**How to develop:** after reading the AI explanation, close the window and write what you understood in your own words. Then compare it with the answer.

#### Professor Mode (Stages 3–4)

Use AI as an intellectual partner to test hypotheses, find weaknesses in arguments, and consider more alternatives. Start with your own position and use AI to sharpen it.

**Interaction pattern:** “Here is my understanding of X. Find a weak point,” “I think that... What have I missed?” “What alternatives are available in this situation?”

**What changes from Learner mode:** you bring a position of your own, not just a question. AI serves as a mirror and a challenger rather than a source of knowledge.

**Risk:** accepting AI criticism without assessing it yourself: “AI found a weakness, so it must be there.” Treat AI criticism as a hypothesis, not a verdict. You make the final judgment.

#### Team Mode (Stages 4–5)

Use AI to help produce artifacts for real tasks: code, text, analysis, or structured information. Act as producer and editor: set the direction, assess the result, and accept or reject each iteration.

**Interaction pattern:** “Write a first version of X using this logic,” “Revise section Y to account for Z,” “Suggest three ways to phrase this and explain the reasoning for each.”

**What changes:** the focus moves from discussion to producing a real work product. The cycle is assignment → result → assessment → adjustment → next assignment.

**Risk:** loss of authorship. AI produces a work product, but you have not thought it through. To check the exoskeleton boundary (→ LMS.M.018, PD.METHOD.091, Using AI as an Exoskeleton), ask: “Can I explain the reasoning behind this result without saying ‘AI did it that way’?”

#### Summary of the Three Modes

| Mode | Stage | User's position | AI role | Main risk |
|-------|---------|---------------------|---------|-------------------|
| Learner | 1–2 | Recipient of knowledge | Teacher or encyclopedia | Illusion of understanding (M-080) |
| Professor | 3–4 | Holds a position | Partner or critic | Treating AI criticism as truth |
| Team | 4–5 | Producer of artifacts | Collaborator | Loss of authorship (M-077) |

You can use several modes in one session. Know which mode you are using at any given time.

### 14.2 Relationship to Personal Development (LR) Stages

Apply the method from stage 2, when the person starts using AI tools regularly. At stage 1, introduce the distinction between an exoskeleton and a prosthesis.

| Stage | Priority element of the method | Typical shift |
|---------|----------------------------|------------------|
| Occasional (1) | M-081 distinction: actor versus observer | From “threat or savior” to a first concrete use |
| Practitioner (2) | Context + prompt + request (PD.METHOD.024, Addressing AI), plus the M-077 and M-080 distinctions | From “I just ask” to deliberate interaction |
| Systematic (3) | Professor mode (§14.1) and the model as a mirror (D.168) | From “get an answer” to “test my thinking” |
| Disciplined (4) | Team mode (§14.1) and the exoskeleton boundary (PD.METHOD.091) | From interacting with AI to producing artifacts with AI |
| Proactive (5) | All elements plus teaching the culture to others | Working deliberately and systematically, and explaining the method to others |

**Key transition 2→3:** Professor mode emerges. The person brings their own position to AI rather than just a question. This is an observable marker of growth.

**Key transition 3→4:** the person preserves the exoskeleton boundary in Team mode. They produce real artifacts without losing authorship.

**Meme M-081: “AI is either a threat or a savior.”** To move past it, treat AI as a tool in the environment, not an actor (distinction D.207). Use Team mode to take the position of an actor, not an observer.

> On 23 December 2026, the pilot decided that only a human mentor assigns stage 5 and that the diagnostic system determines readiness. On 26 December 2026, §5.1, the calculation in §5.2, §13.6, and the related sections were updated to reflect the decision.
