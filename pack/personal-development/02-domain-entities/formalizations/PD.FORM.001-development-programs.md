---
created: 2026-02-07
epistemic_stage: formed
id: PD.FORM.001
last_updated: 2026-12-16
migrated_from: ecosystem-development/A2.2.Architecture/2.2.1
related:
  see_also:
  - PD.FORM.090
  - PD.FORM.091
  - PD.FORM.097
  - PD.METHOD.018
  - PD.METHOD.020
  - PD.FORM.147
  uses:
  - PD.CHR.001
  - PD.FORM.003
  - PD.FORM.089
  - PD.FORM.093
status: active
summary: 'Formalization of three levels of systematic development: personal, work,
  and research'
trust:
  F: 4
  G: domain
  R: 0.7
type: domain-entity
updated: 2026-08-25
---

# Formalization: Development Programs

## 1. Definition

**Development programs** provide structured environments for systematic self-development at different levels of system complexity.

## 2. Three Development Programs

| Program | Scale | Focus | System of interest | Activity scale (PD.FORM.090) |
|-----------|---------|-------|------------------|--------------------------------|
| **Personal Development (LR)** | Self | Learn to manage yourself, master Self-Development Methods, and build a personal IWE. AI can be one of its replaceable components. | Operational projection of the biological body ↔ personal IWE relationship (the Iron Human) | 1 (Self) |
| **Work Development (RR)** | Work | Find and master the current state of the art in your work | The Iron Human at work as a working system | 3 (Outer circle) |
| **Research Development (IR)** | Research | Advance the state of the art at the research frontier | Community / knowledge frontier | 4 (Community) |

**Activity scales covered by the programs:** The three existing programs cover scales 1, 3, and 4. The current set of programs does not cover scale 2 (the inner circle: family and partner) or scales 5–6 (society and humanity). The table shows these gaps.

| Activity scale | Program | Program status |
|-----------------|------------|-------------------|
| 1. Self | Personal Development | Exists |
| 2. Inner circle | Partnership Development | Does not exist yet — planned as a separate program |
| 3. Outer circle | Work Development | Exists |
| 4. Community | Research Development | Exists |
| 5–6. Society, humanity, and future generations | Public Education Program | Does not exist yet — planned |

Scales 5–6 share one public education program with two horizons: the country and humanity. Both use the same role (Public Educator, PD.FORM.087) and similar tools. The horizon and audience differ.

> **How to add a development program.** See the extension recipe in §11 of the `program × stage × domain` contract. The recipe covers three steps (DS program → optional new universal seeds → optional content repository), the `roadmap.yaml` format, lint checks at three levels, and a smoke test. When you add a program, update **the map above** (this §2). It is the other end of the two-way cross-reference in §11.7 of the contract.

---

## 2a. Relationship to the Lifework Package (Framework Artifact)

Each development program produces documents at a particular activity scale. Together, these documents form the creator's **Lifework package**, a framework artifact that describes the creator's life, activity, and life's work across six activity scales.

Use [PD.METHOD.018 Composing an Activity-Scale Document](../../03-methods/PD.METHOD.018-lifework-pack-composition.md) to produce the document for each scale. Each scale has one invariant document:

| Activity scale | Program | Invariant Lifework document |
|-----------------|------------|-----------------------------------|
| 1. Self | Personal Development | Personal Charter |
| 2. Inner circle | Partnership Development | Family Way of Life |
| 3. Outer circle | Work Development | Professional Position + Personal Strategy |
| 4. Community | Research Development | Manifesto for the Field (+ Community Charter) |
| 5. Society | Public Education Program | Mission |
| 6. Humanity and future generations | Public Education Program | Constitution for the Life's Work (+ Protection Plan for the Life's Work, Ecosystem Charter) |

LR produces the first document in the package, the Personal Charter, in phase S3 as part of the outcome "description of your own rules and methods." The creator assembles the full package over a lifetime by completing several development programs.

## 3. Hygiene Minimum Principle

> Some practices do not build mastery directly, but they are **necessary conditions** for developing and maintaining it.

The pack author uses this analogy: "It is like washing your hands. Washing your hands does not make you a surgeon or enable you to perform a complex operation. That takes a separate kind of mastery and a lot of hard work, including learning complex material. But without basic hygiene, you will not get an excellent result." (Club post, "The Hygiene Minimum for Work Development: What the Personal Development Program Provides," 5 December 2025.)

**The hygiene minimum consists of six outcomes of Personal Development** (headings from the pack author's post of 5 December 2025; see Section 4 for the characteristics of each outcome):

1. "A development rhythm that does not depend on heroic effort: daily attention + a weekly time budget" — Section 4.1
2. "I am my own customer: purpose, meaning, life's work, and personal caliber" — Section 4.2
3. "Balance and resources: state, workload, recovery, and self-support" — Section 4.3
4. "Getting unstuck: worldview, habits, instant gratification, and resilience to stress" — Section 4.4
5. "Staying organized and cutting noise: priorities, strategizing, iterations, work products, and working with dissatisfaction" — Section 4.5
6. "Exocortex and modeling: the creative pipeline and turning thoughts into public artifacts" — Section 4.6

The pack contains no other lists of the hygiene minimum. On 16 December 2026, the pack author retired the previous list ("Sustainable practice rhythm, attention management, recovery, noise reduction, organizing actions, exocortex") and the "six pillars" from PD.METHOD.020. Each outcome depends on its own methods. Use [PD.METHOD.020 Checking the Hygiene Minimum](../../03-methods/PD.METHOD.020-hygienic-minimum.md) once a week and after any disruption to check whether each outcome still holds. The pack links the practices that sustain rhythm, resources, organization, and the exocortex to learner culture as admission to complexity ([PD.FORM.147](PD.FORM.147-learner-culture-as-admission.md)).

## 4. Personal Development Outcomes

### 4.1. A Development Rhythm Without Heroic Effort

**Characteristics:**
- A protected daily development slot on the calendar
- A weekly time budget for learning something new (about 10 hours a week, spread across **all seven days**, not just the five workdays)
- The key is to pay attention to development **every day**, not to spend exactly two hours on it
- A stable rhythm that comes from the setup, not from inspiration
- A low threshold for getting started so the rhythm continues
- Development as a lifestyle that does not require substantial resources or effort (PD.D.100)
- Time for development comes **out of** the workday rather than adding to it (PD.D.101)

### 4.2. I Am My Own Customer (Agency in Development)

**Characteristics:**
- A clear development goal and a reason to pursue it
- Understanding how development benefits you personally
- Intrinsic motivation to explore the world
- A focus on growing your personal caliber

### 4.3. Balance and Resources

**Characteristics:**
- Managing a productive state through routine, sleep, and movement
- Adjusting cognitive load
- Using self-reflection for support
- Balancing roles and areas of life

### 4.4. Getting Unstuck

**Characteristics:**
- Reviewing your worldview regularly
- Relying less on quick fixes for relief
- Replacing unhelpful habits with other practices
- Treating resilience to stress as an operational capability
- Building the skill of getting back on track ("bouncing back")

### 4.5. Staying Organized and Cutting Noise

**Characteristics:**
- Resisting information noise and distractions
- Separating what is important, what is in progress, and what is urgent
- Making progress in iterations
- Treating dissatisfaction as a signal

### 4.6. Exocortex and Modeling

**Characteristics:**
- Using the exocortex to work with methodology
- Using the creative pipeline (thought → note → draft → seed → public text → decision)
- Understanding what a work product is

## 5. Personal Development Program Architecture (v3)

### 5.1. Two Objects of Development

LR develops **two aspects of the person**:

| Object | What it is | Analogy | How to develop it | Antipattern |
|--------|---------|----------|---------------|-------------|
| **Worldview** | Memes, beliefs, and compiled distinctions that guide behavior automatically | Machine code (PD.FORM.022, PD.FORM.042) | Introduce knowledge and compile it through practice, reflection, and encounters with contradictions | PD.FAIL.055 Knowledge Without Compilation: the learner has the knowledge, but behavior does not change |
| **Mastery** | Degree of command of methods (method = knowledge + tool) | Runtime | Practice: assignments × repetition × increasing difficulty | PD.FAIL.040: the learner stays stuck in the current model |

**Knowledge** (source code) is not a third object. It is **program content** (input material). The program provides knowledge. The learner compiles it into a worldview and builds mastery.

**Reverse cycle (decompilation):** Test mastery in real situations → reflect → produce new knowledge → record it in the pack → enrich the program.

### 5.2. Five Application Areas

> The six development directions (PD.FORM.002) map to five areas. The program omits "Skills and Mastery" as redundant: a method consists of knowledge and a tool, and a skill reflects how well the learner masters the method. PD.FORM.079 uses a similar simplification (six to three for beginners). For details, see PD.FORM.081.

The areas are contexts in which worldview and mastery come into play. Both matter in every area, but their relative importance changes by stage.

| Area | Worldview (what the learner compiles) | Mastery (what the learner builds) |
|---------|-----------------------------------|---------------------------|
| **Knowledge** | Memes, distinctions, and conceptual tools | Thinking in Writing, reading, and refactoring assumptions |
| **Tools** (developing the exobody: media + information content; the modular assembly is commonly called the exocortex) | "IWE is an environment, not a set of tools" | Setting up and using the pipeline |
| **Constraints** | "Setbacks are normal; the skill is getting back on track" | Pausing to intervene, decomposition, and breaking unhelpful loops |
| **Social environment** | Scope of vision: seeing "us and the world" and recognizing systems | Shaping the environment and passing on culture |
| **Body** | "Resources are a foundation, not a luxury" | Method Ladder and daily routine |

### 5.3. Generative Framework

LR combines three axes:
- **Objects** (what the learner develops): worldview + mastery
- **Content** (four phases): Foundations → Distinctions → Creation → Autonomy
- **Learner stages** (PD.FORM.003): Casual → Practitioner → Systematic → Disciplined → Proactive

Each phase introduces new content and practice specific to that phase. A phase can prepare the learner for a stage transition, but it does not confer the stage. Completing the lessons and meeting the local criteria does not confer a stage unless the learner meets the full gate in PD.FORM.089.

### 5.4. Four Phases

| Phase | Content range | Content | Practices | Local phase completion criterion |
|------|-------------------------|-----------|----------|-------------------------------------|
| **1. Foundations** | Casual → Practitioner | ZP.1, ZP.5, composure, emotions, worldview, technological evolution, life mastery, and a roadmap | Time Accounting, slow reading | 2 slots/week × 2 weeks |
| **2. Distinctions** | Practitioner → Systematic | Systems Thinking (Guide 3), ZP.2, ZP.3, Creative Pipeline, and exocortex | + Thinking in Writing, Planning, and leisure | Daily × 4 weeks, 6 hours/week |
| **3. Creation** | Systematic → Disciplined | Strategizing, AI, IWE, pack, transdisciplinary transfer, ZP.4, ZP.6, and Method Ladder | + Strategizing, Thinking by Speaking, and Environment Formation (conscious shaping of one's social surroundings) | 10 hours/week × 12 weeks |
| **4. Autonomy** | Disciplined → Proactive | Life's work, ethics, IWE integration, pack validation, digital twin, mentoring, and lifestyle | All practices at the skill level | Learning evidence A+B+C; the separate gate for stages 4→5 follows PD.FORM.089 and PD.FORM.093 |

The local criteria of two slots, daily practice, and six or ten hours establish whether the learner completes a phase. For stages 2–4, the learner also needs the corresponding `recommended_stage` and a current `core_cp_floor`. For stage 5, the learner must meet the full three-part gate. A participant can master the content of a phase and remain at the current stage until their profile is confirmed.

Phase 4 is an advanced trajectory within LR, not a requirement for completing the program. Participants can complete LR with a confirmed stage 4 or continue to stage 5. A confirmed stage 5 also serves as the readiness profile for RR. Starting RR requires a separate enrollment step. The stage number alone does not start the program.

### 5.5. Phase 4 Learning Evidence (Not the Stage Gate)

A+B+C help the mentor and participant judge whether the participant is ready to present evidence. They do not confer stage 5. PD.FORM.089 §5.2 and PD.FORM.093 §7 define the only gate from Disciplined to Proactive: a composite RCS profile, five mandatory characteristics, and a recent, actual change in activity scope at scale 2 or higher.

**A. Work products:**
- A pack with at least 10 entities that passes peer review
- An IWE that operates autonomously
- At least one project that delivers a result
- At least one instance of passing on knowledge or culture (a post, mentoring, or a talk)

**B. IWE maturity (four architecture views):**
- Systems (U.System): Claude Code, the bot, MCP, and Git work together
- Descriptions (U.Description): the exocortex contains 15+ new notes per week, the pack has a clear structure, and the participant uses methodology at the skill level
- Roles (U.RoleAssignment): the participant sets up and uses the Strategist, Extractor, and Synchronizer roles
- Artifacts (U.Work): DS-strategy is current, the pack repository has at least 10 entities, and the participant uses the digital twin for reflection

**C. Autonomy:**
- The participant maintains the rhythm for four weeks without an external assignment

### 5.6. Variability

The framework stays the same (four phases × stages). Teaching methods vary by age, the digital twin supports personalization, and the interface can be a bot, a website, or a seminar. Depth varies across Express, Standard, and Deep. Time requirements vary with the gate metrics.

### 5.7. Graduate Profile

LR has two valid confirmed outcomes: the baseline outcome of a Disciplined learner (stage 4) and the advanced outcome of a Proactive learner (stage 5). The program allows participants to reach stage 5 but does not require it.

**Advanced profile — Proactive learner (stage 5 in PD.FORM.003):**
- Bases their worldview on testable assumptions
- Distinguishes systems from processes, roles from role performers, and functions from designs
- Uses self-development practices at the skill level
- Has a working IWE and a pack for their domain
- Passes on the culture of self-development to others
- Is ready for Work Development

> **Implementation Note.** See the downstream program implementation in `DS-principles-curriculum/programs/personal-development-v3.md`.

## 6. How the Programs Relate

```
Personal Development (LR) ← 4 phases, stage transitions from 1 to 5; can end at stage 4 or 5
        ↓ (foundation)
Work Development (RR) ← Intellectual and Professional roles
        ↓ (expansion)
        ├──────────────────────────────┐ (two equally valid options, PD.FORM.105 §5)
        ↓                              ↓
Research Development (IR)        Public Education Program (does not exist yet)
  ← Researcher role                ← Public Educator role
```

[PD.CHR.007](../characteristics/PD.CHR.007-personality-caliber.md) §4 maps the programs to phases of the development trajectory as personal caliber grows. The mapping is not one-to-one: Work Development covers phase 2 and the transition to phase 3.

**Rule:** Each program requires mastery of the preceding program.

The three programs develop the same system. LR creates a functioning Iron Human: a biological person acts together with a personal IWE. The connection between them is a relationship, not a third module. The IWE is part of the exobody and can include notes, knowledge bases, tools, and replaceable AI components. It is not just one Assistant. RR directs this system toward mastering the current state of the art at work. IR directs it toward advancing the state of the art at the research frontier.

## 7. Related Documents

- [PD.FORM.002 Development Directions](PD.FORM.002-development-directions.md)
- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.FORM.096 3×3 Matrix: Areas of Interest × Activity Roles](PD.FORM.096-three-by-three-areas-and-roles.md) — a tool for exploring work roles from stage 3 onward: domain / work method / team × entrepreneur / engineer / manager. Using the tool does not count as entry into RR. Formal enrollment and the start of the program require a confirmed stage 5 and a separate decision.
- [PD.ROLE.001 Learner](../roles/PD.ROLE.001-learner.md)
- [PD.FORM.087 Creator Role Trajectory Model](PD.FORM.087-creator-role-trajectory.md)
- Implementation: DS-principles-curriculum/programs/personal-development-v3.md
- [PD.METHOD.020 Checking the Hygiene Minimum](../../03-methods/PD.METHOD.020-hygienic-minimum.md)
- [PD.FORM.147 Learner Culture as Admission to Complexity](PD.FORM.147-learner-culture-as-admission.md)

---

> On 16 December 2026, the pack author approved aligning Section 3 with the six Personal Development outcomes in the post of 5 December 2025. The revision removed the old list of hygiene minimum components, used the pack author's wording for the headings in Sections 4.2 and 4.3, and added references to Checking the Hygiene Minimum (PD.METHOD.020) and learner culture (PD.FORM.147).
> On 16 December 2026, the pack author confirmed that the pack links these practices to learner culture. The link is not a claim that the pack author used that term in the post.
> On 17 December 2026, the pack author decided to use "scope of vision" as the worldview parameter because personal caliber is assessed by what the person creates. See PD.METHOD.086 Caliber Lens for the field of vision.

