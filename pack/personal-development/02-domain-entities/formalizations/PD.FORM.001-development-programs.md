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

**Development programs** provide a structure for systematic self-development at different levels of system complexity.

## 2. Three development programs

| Program | Scale | Focus | System of interest | Activity scope (PD.FORM.090) |
|-----------|---------|-------|------------------|--------------------------------|
| **Personal Development (LR)** | Self | Learn to manage yourself, master Self-Development Methods, and build a personal IWE. AI can be one of its replaceable components. | Operational projection of the relationship between the biological body and the personal IWE (the Iron Human) | 1 (Self) |
| **Work Development (RR)** | Work | Find and master the current state of the art for your work. | The work system: the Iron Human in action | 3 (Wider circle) |
| **Research Development (IR)** | Research | Advance the state of the art at the frontier. | Community / knowledge frontier | 4 (Community) |

**Activity scopes covered by the programs:** The three existing programs cover scopes 1, 3, and 4. The current program system does not cover scope 2 (the inner circle: family and partner) or scopes 5–6 (society and humanity).

| Activity scope | Program | Program status |
|-----------------|------------|-------------------|
| 1. Self | Personal Development | Exists |
| 2. Inner circle | Partnership Development | Does not exist yet; planned as a separate program |
| 3. Wider circle | Work Development | Exists |
| 4. Community | Research Development | Exists |
| 5–6. Society, humanity, and generations | Public Education Program | Does not exist yet; planned for the future |

Scopes 5–6 share one program for the Public Educator, with two horizons: the country and humanity. The role is the same (Public Educator, PD.FORM.087), and the tools are similar. The horizon and the audience differ.

> **How to add a development program.** See the extension recipe in §11 of the `program × stage × domain` contract. The recipe describes three steps: add a DS program, optionally add new universal seeds, and optionally add a content repository. It also describes the `roadmap.yaml` format, three levels of linting, and a smoke test. When you add a program, update **the map above** (§2). It is the other end of the two-way cross-reference in §11.7 of the contract.

---

## 2a. How the programs contribute to the Lifework Package (a framing artifact)

Each development program produces documents for a particular activity scope. Together, these documents form the creator’s **Lifework Package**, a framing artifact that describes the creator’s life, activities, and life’s work across six activity scopes.

Use [PD.METHOD.018 Composing a Scope-Level Document](../../03-methods/PD.METHOD.018-lifework-pack-composition.md). Each scope has one invariant document:

| Activity scope | Program | Invariant Lifework document |
|-----------------|------------|-----------------------------------|
| 1. Self | Personal Development | Personal Charter |
| 2. Inner circle | Partnership Development | Family Way of Life |
| 3. Wider circle | Work Development | Professional Position + Personal Strategy |
| 4. Community | Research Development | Manifesto for the Field (+ Community Charter) |
| 5. Society | Public Education Program | Mission |
| 6. Humanity and generations | Public Education Program | Constitution of the Life’s Work (+ Protection of the Life’s Work, Ecosystem Charter) |

LR produces the first document in the package, the Personal Charter, at phase S3 as part of the outcome “describing your own rules and methods.” The creator assembles the full package over a lifetime by completing several development programs.

## 3. The hygiene minimum principle

> Some practices do not build mastery directly, but they are **necessary to develop and sustain it**.

The pack author compares it to washing your hands: “Washing your hands does not make you a surgeon or enable you to perform a complex operation. That takes a distinct mastery and a lot of hard work, including mastering complex knowledge. But without basic hygiene, you cannot achieve an excellent result” (“The Hygiene Minimum for Work Development: What Personal Development Provides,” club post, 5 December 2025).

**The hygiene minimum consists of six Personal Development outcomes** (from the pack author’s post of 5 December 2025; see section 4 for their characteristics):

1. “A development rhythm you can sustain without heroic effort: daily attention and a weekly time budget” — section 4.1
2. “I am my own client: purpose, meaning, life’s work, and personal caliber” — section 4.2
3. “Balance and resources: state, workload, recovery, and self-support” — section 4.3
4. “Getting unstuck: worldview, habits, instant gratification, and resilience to stress” — section 4.4
5. “Staying organized and cutting noise: priorities, strategizing, iterations, work products, and working with dissatisfaction” — section 4.5
6. “Exocortex and modeling: the creative pipeline and turning thoughts into public artifacts” — section 4.6

The pack has no other hygiene minimum lists. On 16 December 2026, the pack author retired the previous list (“Sustainable Practice Rhythm, Attention Management, Recovery Routine, Noise Reduction, Organizing Actions, Exocortex”) and the “six pillars” in PD.METHOD.020. Each outcome relies on its own methods. Use [PD.METHOD.020 Checking the Hygiene Minimum](../../03-methods/PD.METHOD.020-hygienic-minimum.md) to check whether each outcome holds, once a week and after any disruption. The pack links the practices that sustain rhythm, resources, organization, and the exocortex to [learner culture as admission to complexity](PD.FORM.147-learner-culture-as-admission.md) (PD.FORM.147).

## 4. Personal Development outcomes

### 4.1. A development rhythm without heroic effort

**Characteristics:**
- A protected Daily development slot on the calendar
- A weekly Time Budget for learning new things (about 10 hours per week, **all seven days**, not just five)
- Attention to development **every day**, without requiring exactly two hours each day
- Stability through architecture rather than inspiration
- A low threshold for getting started so practice stays continuous
- Development as a lifestyle that does not take a lot of time or energy (PD.D.100)
- Development time comes **out of** the workday rather than adding to it (PD.D.101)

### 4.2. I am my own client (agency in development)

**Characteristics:**
- An explicit development goal and a clear reason for pursuing it
- Understanding how development benefits you personally
- Intrinsic motivation to explore the world
- A focus on expanding personal caliber

### 4.3. Balance and resources

**Characteristics:**
- Managing a productive state through routine, sleep, and movement
- Adjusting cognitive load
- Using self-reflection to support yourself
- Balancing roles and areas of life

### 4.4. Getting unstuck

**Characteristics:**
- Reviewing your worldview regularly
- Relying less on quick fixes for relief
- Practicing replacement behaviors
- Using resilience to stress as an operational capability
- Building the skill of bouncing back

### 4.5. Staying organized and cutting noise

**Characteristics:**
- Resisting information noise and distractions
- Keeping important, current, and urgent work separate
- Making progress in iterations
- Treating dissatisfaction as a signal

### 4.6. Exocortex and modeling

**Characteristics:**
- Using the exocortex to work with methodology
- Using the Creative Pipeline (thought → note → draft → seed → public text → decision)
- Understanding what a work product is

## 5. Personal Development program architecture (v3)

### 5.1. Two objects of development

LR develops **two things in a person**:

| Object | What it is | Analogy | How to develop it | Antipattern |
|--------|---------|----------|---------------|-------------|
| **Worldview** | Memes, beliefs, and compiled distinctions that guide behavior automatically | Machine code (PD.FORM.022, PD.FORM.042) | Provide knowledge, then compile it through practice, reflection, and engagement with contradictions. | PD.FAIL.055: Knowledge Without Compilation. The person gains knowledge, but their behavior does not change. |
| **Mastery** | How well a person applies methods (method = knowledge + tool) | Runtime | Practice through assignments, repetition, and increasing difficulty. | PD.FAIL.040: Getting stuck in the current model. |

**Knowledge** (source code) is not a third object of development. It is the **program content** (input material). The program provides knowledge. The learner compiles it into their worldview and builds mastery.

**Reverse cycle (decompilation):** Test mastery in practice → reflect → identify new knowledge → capture it in the pack → enrich the program.

### 5.2. Five application areas

> The program maps six development directions (PD.FORM.002) to five application areas. It omits “skills and mastery” as redundant: a method combines knowledge and a tool, and skill reflects how well someone has mastered a method. PD.FORM.079 uses a similar approach for beginners, reducing six directions to three. See PD.FORM.081 for details.

The areas are contexts in which worldview and mastery show up. Both matter in every area, but their relative importance changes by stage.

| Area | Worldview (what the learner compiles) | Mastery (what the learner develops) |
|---------|-----------------------------------|---------------------------|
| **Knowledge** | Memes, distinctions, and a set of concepts | Thinking in Writing, reading, and refactoring assumptions |
| **Tools** (developing the exobody: physical media and information content; the familiar name for the modular assembly is the exocortex) | “IWE is an environment, not a set of tools” | Setting up and using the pipeline |
| **Constraints** | “Setbacks are normal; the skill is getting back on track” | Pausing, breaking problems down, and interrupting unproductive loops |
| **Social surroundings** | Seeing systems and broadening the scope of vision to include “us and the world” | Shaping the environment and passing on culture |
| **Organism** | “Resources are a foundation, not a luxury” | Progressing through increasingly advanced methods and keeping a routine |

### 5.3. Generative framework

LR has three axes:
- **Objects axis** (what the program develops): worldview + mastery
- **Content axis** (four phases): Foundations → Distinctions → Creation → Autonomy
- **Learner stage axis** (PD.FORM.003): Occasional → Practitioner → Systematic → Disciplined → Proactive

Each phase introduces a new layer of content and its own learning practices. A phase can prepare learners for a stage transition, but it does not determine that transition. Completing the lessons and meeting the local criteria does not confer a stage unless the learner meets all the gate requirements in PD.FORM.089.

### 5.4. Four phases

| Phase | Content range | Content | Practices | Local phase completion criterion |
|------|-------------------------|-----------|----------|-------------------------------------|
| **1. Foundations** | Occasional → Practitioner | ZP.1, ZP.5, composure, emotions, worldview, technological evolution, life mastery, road map | Time Accounting, slow reading | 2 slots per week × 2 weeks |
| **2. Distinctions** | Practitioner → Systematic | Systems Thinking (Guide 3), ZP.2, ZP.3, Creative Pipeline, exocortex | + Thinking in Writing, Planning, leisure | Daily × 4 weeks, 6 hours per week |
| **3. Creation** | Systematic → Disciplined | Strategizing, AI, IWE, packs, transdisciplinary transfer, ZP.4, ZP.6, progression through methods | + Strategizing, Thinking by Speaking, Environment Formation | 10 hours per week × 12 weeks |
| **4. Autonomy** | Disciplined → Proactive | Life’s work, ethics, IWE integration, pack validation, digital twin, mentoring, lifestyle | All practices at the skill level | Learning evidence A+B+C; separate gate for stage 4→5 under PD.FORM.089/.093 |

The local criteria of two slots, daily practice, and six or ten hours check whether a learner completes a phase. Stages 2–4 also require the corresponding `recommended_stage` and a recent `core_cp_floor`. Stage 5 requires all three gate conditions. Participants can master the phase content and remain at their current stage until they confirm their profile.

Phase 4 is an advanced path within LR, not a requirement for everyone who completes the program. Participants can complete LR at confirmed stage 4 or continue to stage 5. In the latter case, the result also serves as their readiness profile for RR. Starting RR requires a separate decision. The stage number does not grant entry automatically.

### 5.5. Phase 4 learning evidence (not a stage gate)

A+B+C help the mentor and the participant assess whether the participant is ready to present evidence. They do not confer stage 5. PD.FORM.089 §5.2 and PD.FORM.093 §7 define the only gate for the Disciplined → Proactive transition: a composite RCS profile, five required characteristics, and a recent, real change in scope to at least scope 2.

**A. Work products:**
- A pack contains at least 10 entities and passes peer review.
- IWE operates autonomously.
- The participant brings at least one project to a result.
- The participant shares what they know at least once through a post, mentoring, or a talk.

**B. IWE maturity (four architectural views):**
- Systems (U.System): Claude Code, the bot, MCP, and Git work together.
- Descriptions (U.Description): The exocortex gains at least 15 notes per week, the pack has a clear structure, and the participant applies methodology at the skill level.
- Roles (U.RoleAssignment): The participant configures and uses the Strategist, Extractor, and Synchronizer roles.
- Artifacts (U.Work): DS-strategy is up to date, the pack repository contains at least 10 entities, and the participant uses the digital twin for reflection.

**C. Autonomy:**
- The participant sustains the rhythm for four weeks without an external assignment.

### 5.6. What can vary

The framework (four phases × learner stages) stays fixed. The teaching methods can vary by age. The digital twin supports personalization. The interface can be a bot, web app, or seminar. Depth can vary (Express, Standard, or Deep), as can time requirements in the gate metrics.

### 5.7. Graduate profile

LR has two valid, confirmed outcomes: a basic outcome, the disciplined learner (stage 4), and an advanced outcome, the proactive learner (stage 5). The program lets participants reach stage 5 but does not require it.

**Advanced profile — proactive learner (stage 5 under PD.FORM.003):**
- Bases their worldview on testable assumptions.
- Distinguishes a system from a process, a role from its performer, and a function from its construction.
- Uses self-development practices at the skill level.
- Has a working IWE and a pack for their domain.
- Passes on the culture of self-development to others.
- Is ready for Work Development.

> **Implementation Note.** See `DS-principles-curriculum/programs/personal-development-v3.md` for the downstream implementation.

## 6. How the programs relate

```
Personal Development (LR)  ← 4 phases, stage transitions 1→5; completion at stage 4 or 5
        ↓ (foundation)
Work Development (RR)  ← Intellectual and Professional roles
        ↓ (expansion)
        ├──────────────────────────────┐ (two equally valid options, PD.FORM.105 §5)
        ↓                              ↓
Research Development (IR)          Public Education Program (does not exist yet)
  ← Researcher role                  ← Public Educator role
```

[PD.CHR.007](../characteristics/PD.CHR.007-personality-caliber.md) §4 maps the programs to the phases of the development trajectory, which expands personal caliber. The mapping is not one-to-one: Work Development covers phase 2 and the transition into phase 3.

**Rule:** Each successive program requires mastery of the previous one.

The three programs develop one system. LR creates a functioning Iron Human: the biological person works with their personal IWE. The link between them is a relationship, not a third module. IWE is part of the exobody. It can include notes, knowledge bases, tools, and replaceable AI components. It is more than a single assistant. RR directs this system toward mastering the current state of the art in the person’s work. IR takes it to the frontier, where it advances the state of the art.

## 7. Related documents

- [PD.FORM.002 Development Directions](PD.FORM.002-development-directions.md)
- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.FORM.096 3×3 Matrix: Areas of Interest × Activity Roles](PD.FORM.096-three-by-three-areas-and-roles.md) — a tool for exploring work roles from stage 3: domain / work method / team × entrepreneur / engineer / manager. Using the tool does not count as entry into RR. Formal enrollment and the start of the program require confirmed stage 5 and a separate decision.
- [PD.ROLE.001 Learner](../roles/PD.ROLE.001-learner.md)
- [PD.FORM.087 Creator Role Trajectory Model](PD.FORM.087-creator-role-trajectory.md)
- Implementation: `DS-principles-curriculum/programs/personal-development-v3.md`
- [PD.METHOD.020 Checking the Hygiene Minimum](../../03-methods/PD.METHOD.020-hygienic-minimum.md)
- [PD.FORM.147 Learner Culture as Admission to Complexity](PD.FORM.147-learner-culture-as-admission.md)

---

> 16 December 2026 — The pack author approved aligning section 3 with the six Personal Development outcomes from the post of 5 December 2025, retiring the previous hygiene minimum list, updating the headings in sections 4.2 and 4.3, and adding links to Checking the Hygiene Minimum (PD.METHOD.020) and Learner Culture as Admission to Complexity (PD.FORM.147).
> 17 December 2026 — The pack author decided to assess caliber by what a person creates and to use “scope of vision” as the worldview parameter (see Caliber Lens, PD.METHOD.086, for “field of vision”).

