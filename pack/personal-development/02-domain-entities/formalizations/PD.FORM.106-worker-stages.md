---
created: 2026-05-18
domain: personal-development
epistemic_stage: forming
id: PD.FORM.106
name_en: Worker Development Program Qualification Levels
related:
  informs:
  - PD.FORM.107
  - PD.FORM.108
  refines:
  - PD.FORM.105
  related_distinctions:
  - D.118
  - D.138
  - D.162
  - D.164
  see_also:
  - PD.FORM.003
  - PD.FORM.093
  - PD.FORM.096
  specializes:
  - U.Capability
  uses:
  - PD.FORM.001
  - PD.FORM.080
  - PD.FORM.087
  - PD.FORM.094
  - PD.FORM.105
schema_version: 1
source: PD.FORM.105, PD.FORM.080
status: draft
subtype: formalization
summary: 'The Work Development (RR) program takes people from Learner, the Personal
  Development (LR) outcome, to Master through four qualification degrees: Worker →
  Strategist → Specialist → Practitioner. The program uses 10 guides, R1-R10, with
  no fixed one-to-one mapping between guides and degrees. It develops the intellectual
  and professional roles. Stages describe a person''s development in the learner role.
  Qualification degrees describe recognized mastery across all roles, including the
  learner role.'
type: domain-entity
updated: 2026-05-18
valid_from: 2026-05-18
---

# Formalization: Work Development Program Qualification Degrees

## 1. Purpose

The Work Development (RR) program gives creators a structured path from **Learner, the first qualification degree** and the outcome of Personal Development (LR), through four intermediate degrees to **Master**. This document specifies **what people develop at each degree** and **what material** the program offers.

**What this document covers:**
- The four qualification degrees that RR focuses on (Worker, Strategist, Specialist, Practitioner) and the exit degree (Master)
- The objects of mastery at each degree
- The 10 guides, R1-R10, that make up the program material (NOT a fixed one-to-one mapping between guides and degrees)
- Parallel development in the intellectual and professional roles

**What it does NOT cover:**
- The catalog of graduate characteristics (see [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) and [PD.FORM.109](PD.FORM.109-professional-graduate.md))
- Diagnostic slices (see [PD.FORM.108](PD.FORM.108-intellectual-rcs.md))
- Specific methods (see [03-methods](../../03-methods/))

---

## 2. Distinction between a stage and a qualification degree

> **Key terminology clarification:** The pilot clarified this distinction on 18 May 2026. See D.164.

| Term | Where it applies | Source |
|---|---|---|
| **Learner stage** | Only in the learner role: five stages (Occasional/Practitioner/Systematic/Disciplined/Proactive) | [PD.FORM.003](PD.FORM.003-learner-maturity.md), [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) |
| **Qualification degree** | Across all creator roles, including the learner role: eight degrees in the School of Systems Management (ShSM), from Learner to Revolutionary | [PD.FORM.105](PD.FORM.105-msh-qualifications.md), School of Systems Management qualification map |

**Key implications:**
- **Learner** names both a role (PD.ROLE.001) and **the first qualification degree**.
- In LR, learners progress through five learner stages while staying at the first qualification degree.
- Worker through Practitioner are **qualification degrees** that RR develops, not "RR stages."
- At any qualification degree, a person can be at any of several learner stages. Learner stage is a separate axis.

---

## 3. RR program context

### 3.1. Program parameters

| Parameter | Value |
|---|---|
| Audience | LR graduates who hold the Learner qualification degree and are at Proactive, the fifth learner stage |
| Entry degree | Learner (first ShSM degree) |
| Exit degree | Master (sixth ShSM degree) |
| Duration | Several years (four intermediate degrees × about one year of work each) |
| Components | 10 guides, R1-R10, plus a residency and a qualification defense |
| Entry requirement | Hygiene minimum (six LR outcomes, [PD.FORM.001](PD.FORM.001-development-programs.md) §3) |

### 3.2. Program material: 10 guides, R1-R10

> Source for the titles: `index.md` in each directory in [aisystant/docs/ru/professional](https://github.com/aisystant/docs/tree/main/docs/ru/professional), May 2025.

| # | Guide | Directory | Key concepts |
|---|---|---|---|
| **R1** | Fire Prevention at Work: How to Prevent Fires Instead of Fighting Them | `firefighting/` | Modeling, rationality, composure, ontology and logic, cause and effect, operations management. No prior training required |
| **R2** | Modeling as the Basis for Communication and Leadership | `modeling-1/` | Models as tools for collaboration, keeping attention on models, presenting models |
| **R3** | Modeling in Engineering and Management Practice | `modeling-2/` | Languages and signs, types of models, the ontology of modeling, using models in teamwork |
| **R4** | Causality, Interventions, and Counterfactuals in Engineering and Management | `counterfactuality/` | Cause and effect, types of causes, formal modeling, counterfactual analysis for management decisions |
| **R5** | Systems Thinking | `systems-thinking/` | System of interest, supersystem, creation systems, functional and constructional descriptions, scale invariance, the third generation of the systems approach |
| **R6** | Systems Modeling | `systems-modeling/` | Multiscale modeling, four aspects (function, construction, placement, and cost), emergence, system levels. Builds on R5 |
| **R7** | Methodology | `methodology/` | Methods as first-class objects, strategizing, checklists, engineering processes. Prerequisites: R5 and rational work |
| **R8** | Systems Engineering | `systems-engineering/` | Engineering process, creator and engineer roles, division of engineering labor, evolutionary architecture, DevOps |
| **R9** | Mastery Engineering | `personality-engineering/` | Personal development through learning (learning science), spreading culture, authoring materials, learning architecture, teaching, assessment, corporate culture. Note: As of May 2025, `introduction.md` still used the older title "Personality Engineering" |
| **R10** | Systems Management | `systems-management/` | Businessperson, organizational architect, organizer, and administrator as roles; strategizing, enterprise architecture, organizational design, leadership, and management of work and finances. Systems management is an example of applying systems engineering to organizations |

### 3.3. Program design: No fixed mapping from guides to qualification degrees

> **Pilot clarification, 18 May 2026:** The pilot clarified that R1-R10 make up the program material and **do not map one-to-one to qualification degrees**.

This means:
- The same guide can support several qualification degrees.
- People engage with a guide at different depths. A learner reads it for an overview, a strategist applies it in projects, and a practitioner uses it to change a team's culture.
- To defend a qualification degree, candidates **demonstrate mastery** through artifacts, reviews, and a masterpiece, rather than reporting how many guides they read.

**Guide themes** (for orientation, not as a fixed mapping):

| Theme | Guides | What develops |
|---|---|---|
| Getting started and staying composed at work | R1 | Composure at work, basic rationality, operations management |
| Modeling and causality | R2, R3, R4 | Using models to think, communicate, and make management decisions |
| Systems thinking and modeling | R5, R6 | Systems analysis, multiscale modeling |
| Method and engineering | R7, R8 | Methods as objects, engineering processes, division of labor |
| Learning engineering and management | R9, R10 | Developing people through learning, organizational development |

### 3.4. Pace and routine

- **1.5 hours of focused work per day**. Do not count time spent working while traveling, lying down, or tired.
- Working through R1-R10 takes **several years**. The first pass does not establish mastery.
- **One pass is almost never enough**. Participants revisit the material in cycles.
- **Build mastery during working hours** on real projects, not as a hobby.
- **Review work with a mentor** regularly.

---

## 4. The four qualification degrees RR focuses on

### 4.1. Summary table

| Degree | What develops | Primary creator role | Main guide themes |
|---|---|---|---|
| **Worker** | Working rationally within the organization and reasoning about cause and effect | Learner, with early development as an intellectual | R1 (getting started), parts of R2 (modeling as a tool) |
| **Strategist** | Choosing a method and deciding what to work on under uncertainty; systems thinking | Intellectual (focus) | R5 and R6 (systems thinking and modeling), R7 (method), R2-R4 (modeling and causality) |
| **Specialist** | Understanding the general engineering process and the division of labor | Intellectual, moving into the professional role | R7 and R8 (methodology and systems engineering); R3 and R4 (modeling in practice and counterfactuals) |
| **Practitioner** | Changing one's own work culture and organizing a team of up to 10 people | Professional (focus) | R9 and R10 (mastery engineering and systems management), with practical application of all earlier guides |
| **Master** (program outcome) | Company-wide organizational development; a masterpiece | Mature professional | Mastery of R9 and R10, combined with an approach tailored to one's domain |

### 4.2. Qualification degree cards

#### Worker (ShSM qualification degree 2)

**Observable evidence:** The person accepts an assignment, understands its purpose, and delivers the result. They distinguish important work from urgent work, use checklists, eliminate unnecessary work from their own activities, and show basic composure on real tasks.

**Main guides:** R1, "Fire Prevention at Work," as the starting guide (no prior training required), and parts of R2 (models as tools for collaboration).

**Object of mastery:** Bringing the personal composure developed in LR into the organization's work context.

**Artifacts for the degree:** A log of unnecessary work eliminated, checklists for key processes, and first examples of using models in work discussions.

**Defense requirements:** Demonstrate mastery of R1, document at least three applications in real projects, and obtain external assessment from a mentor or the Methods Council.

#### Strategist (ShSM qualification degree 3)

**Observable evidence:** The person identifies the system of interest, supersystem, and creation systems. They distinguish functional from constructional descriptions, choose a method that fits the situation, and explain their choice. They keep work moving under uncertainty and use modeling to think, not just to communicate.

**Main guides:** R5, "Systems Thinking"; R6, "Systems Modeling"; and parts of R7, "Methodology," on methods as objects. Supporting material comes from R2 (modeling in communication), R3 (modeling in practice), and R4 (causality).

**Object of mastery:** Using systems thinking as a tool for work and choosing and justifying a method.

**Artifacts for the degree:** At least three system models of real work situations, documented decisions about which methods to use for nonstandard tasks, and a case that shows how the person acted under uncertainty.

**Defense requirements:** Defend work based on R5, with R6 optional. Obtain an external assessment of how the person applies systems thinking in their own projects.

#### Specialist (ShSM qualification degree 4)

**Observable evidence:** The person understands the general engineering process (vision setting → architecture → design → preparation → operations) and knows the three roles involved (entrepreneur, engineer, and manager). They transfer methods across domains and start formalizing their own domain in a draft pack.

**Main guides:** R7, "Methodology"; R8, "Systems Engineering"; R4 on applying causality to management decisions; and parts of R3 on modeling in practice.

**Object of mastery:** The general engineering process and putting theory into practice.

**Artifacts for the degree:** A description of the engineering process in one's own project, a project strategy that distinguishes the roles, at least two documented cases of method transfer across domains, and a draft pack for one's own domain with at least 10 linked concepts.

**Defense requirements:** Defend work based on R7 and R8, and obtain an external assessment of how the person applies the engineering process.

**Known limitation of the degree** ([PD.FORM.105](PD.FORM.105-msh-qualifications.md) §3.4): "The person has not changed their own work culture or anyone else's." This is **knowledge that has not changed behavior**. The transition to Practitioner starts here.

#### Practitioner (ShSM qualification degree 5, the last degree RR focuses on)

**Observable evidence:** The person changes their own work culture, as seen in their rituals, rhythm, and artifacts. They organize the work of a team of up to 10 people using engineering methods, coach beginners, and have at least one learner who reaches the intellectual level. Productivity and quality improve noticeably.

**Main guides:** R9, "Mastery Engineering," and R10, "Systems Management." The person applies all earlier guides to real team work.

**Object of mastery:** Changing one's own work culture and organizing the team's work.

**Artifacts for the degree:** Before-and-after documentation of changes to one's own work culture, a team of up to 10 people using engineering methods, and at least one learner in the intellectual role who passes their own defense.

**Defense requirements:** Defend work based on R9 and R10, complete a residency (MIM.FMT.003), and obtain an external assessment of the change in team culture.

#### Master (ShSM qualification degree 6, RR program outcome)

**Observable evidence:** The person initiates and runs company-wide organizational development projects and presents a masterpiece (MIM.WP.002). They can become a mentor (MIM.R.001) and operate at a scale of roughly 100-1,000 people. A panel review confirms the qualification.

**Beyond the standard RR program:** Continue developing through Research Development (IR), which covers the Intelligence Stack and fundamental thinking methods, or through the Outreach Program.

**Validity:** Three years, with mandatory renewal. Without continued practice, a person does not retain the Master qualification (MIM.R.004).

---

## 5. How the worldview develops across RR

> This section extends the worldview progression in [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) §5 to the RR qualification degrees.

| Qualification degree | Worldview |
|---|---|
| Worker | "I work rationally within the organization and bring composure to my work." |
| Strategist | "The world consists of systems. I recognize their structure and choose a method that fits the situation." |
| Specialist | "Engineering has a process and distinct roles. I know where I fit and transfer principles across domains." |
| Practitioner | "I change how I work and how my team works. We use engineering methods." |
| Master (outcome) | "I initiate company-wide change. I have presented my masterpiece and a panel has accepted it." |

**Guiding principle:** "Work gives you material for developing mastery. It is not a reason to put development off." See [PD.FORM.098](PD.FORM.098-style-as-lr-material.md), which also applies to RR.

---

## 6. Parallel development in the intellectual and professional roles

> Distinction D.162: A qualification degree is a place on a scale. A role is a functional position.

RR develops the two roles at different rates as people advance through the qualification degrees:

| Degree | Intellectual | Professional |
|---|---|---|
| Worker | 30% — starts to develop | 0% — no domain yet |
| Strategist | **50% — in focus** | 10% — develops through projects |
| Specialist | 60% — peaks | 30% — the person chooses a domain |
| Practitioner | 30% — supports the professional role | **50% — in focus** |
| Master (outcome) | 30% — in the background | **50% — mature** |

**Key transition:** The move from Specialist to Practitioner shifts the focus from thinking mastery to applied mastery in a specific domain.

---

## 7. Qualification defense requirements

### 7.1. General defense structure

Each qualification defense has three components (see [PD.FORM.105](PD.FORM.105-msh-qualifications.md) §4):

1. **Presentation of artifacts** — work products that demonstrate application in real projects
2. **Reviews with a mentor** (MIM.FMT.004) — external calibration
3. **Panel decision** — a decision by the Methods Council or the defense panel

**Validity of each qualification degree:** Three years, with mandatory renewal.

### 7.2. Common qualification defense mistakes

| Mistake | Description | Remedy |
|---|---|---|
| **Skipping a degree** | "I already know how to do this, so I will skip Worker." | You cannot skip a degree. Each defense requires artifacts. |
| **Defending without artifacts** | You read the guides but did not apply them in projects. | Bring artifacts. They are required. |
| **Producing artifacts without a defense** | You apply the methods at work but do not formally defend the degree. | External calibration is mandatory. The degree is valid for three years. |
| **Compressing the schedule** | You work through a guide in a month instead of a year. | Quality suffers. As the RR program guide notes, "One pass is almost never enough." |
| **Treating guides and degrees as a fixed mapping** | "I read R5, so I am a Strategist." | R5 provides material. You earn the degree by defending it with artifacts. |

---

## 8. Relationship to the LR and IR programs

### 8.1. LR → RR

RR starts with a proactive learner at the fifth learner stage ([PD.FORM.003](PD.FORM.003-learner-maturity.md)). This is an LR graduate at the first qualification degree, Learner.

RR requires all six outcomes of the LR hygiene minimum:

| LR outcome | Why RR needs it |
|---|---|
| Sustainable development rhythm without heroic effort | Without it, people cannot sustain 1.5 hours a day for several years. |
| Acting as one's own customer | Without it, people lack the agency to drive their work projects. |
| Balance and capacity | Without them, people burn out. |
| Ability to get unstuck | Without it, people get stuck on sections of the guides. |
| Organization and distraction control | Without them, the work environment disrupts development slots. |
| Exocortex and modeling | Without them, people do not turn knowledge into a pack. |

**Signs a person is not ready for RR** (return to LR):
- No protected development slot
- Difficulty reading complex texts
- Procrastination when working through the guides
- Dependence on enthusiasm, with progress breaking down under stress

### 8.2. RR → IR

After reaching Master, a person can deepen their mastery through IR (the Intelligence Stack, with 18 layers of fundamental thinking methods) or enter the Outreach Program.

**Open question** (see [PD.FORM.105](PD.FORM.105-msh-qualifications.md) §9.1): The IR program guide states that "IR is a prerequisite for mastering RR." This conflicts with the sequence "LR → RR → IR" in [PD.FORM.001](PD.FORM.001-development-programs.md) §6. This document does not resolve the conflict.

---

## 9. Open questions to verify with the program author

1. **Mapping guides to qualification degrees in §4.2:** This is a working hypothesis. The prerequisites across R1-R10 are not strictly linear. R7 refers to R5, R9 lists R8 and R10 as prerequisites, and R10 lists R9 as a prerequisite. The last two claims conflict. Confirm the prerequisites with the program author.

2. **R9 "Mastery Engineering" vs. "Personality Engineering":** The directory's `index.md` uses "Mastery Engineering," while `introduction.md` uses "Personality Engineering." The program documents use inconsistent terminology. This document uses the more current title from `index.md`.

3. **Qualification degree × role mapping** (§6): This is a working hypothesis. Calibrate it on a pilot sample (≥5-10 people with a known qualification degree).

4. **RR cp/bh vocabulary** ([PD.FORM.108](PD.FORM.108-intellectual-rcs.md)): This extends FORM.089 with new diagnostic slices for the intellectual role. It needs calibration.

---

## 10. Related formalizations

- [PD.FORM.001](PD.FORM.001-development-programs.md) — framework for the three programs: LR, RR, and IR
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — five learner stages (do NOT confuse them with qualification degrees)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — LR normative matrix by learner stage
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.094](PD.FORM.094-development-directions.md) — two-track M1-M4 model
- [PD.FORM.096](PD.FORM.096-three-by-three-areas-and-roles.md) — 3×3 matrix of areas × roles (for RR at Specialist and above)
- [PD.FORM.105](PD.FORM.105-msh-qualifications.md) — eight ShSM qualification degrees
- [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) — RR normative matrix by qualification degree
- [PD.FORM.108](PD.FORM.108-intellectual-rcs.md) — RCS for the intellectual role
- [PD.FORM.109](PD.FORM.109-professional-graduate.md) — characteristics of graduates who reach Master

### Distinctions

- [D.162](../../01-domain-contract/01B-distinctions.md#d162-qualification-vs-role) — Qualification ≠ role
- [D.164](../../01-domain-contract/01B-distinctions.md#d164-stage-of-learner-vs-qualification-level) — Learner stage ≠ qualification degree

### External references

- [RR program: 10 guides, R1-R10](https://github.com/aisystant/docs/tree/main/docs/ru/professional)
- [Community of Engineer-Managers guide to the RR program](https://systemsworld.club/t/pamyatka-po-programme-rabochego-razvitiya-inzhenerov-menedzherov-mim/25895)

