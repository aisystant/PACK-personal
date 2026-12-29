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
summary: 'The Work Development (RR) program takes a learner who graduates from Personal
  Development (LR) through four qualification degrees on the way to Master: Worker
  → Strategist → Specialist → Practitioner. The program uses 10 guides, R1-R10, with
  no fixed mapping between guides and degrees. It develops the roles of Intellectual
  and Professional. Stages describe development in the learner role. Qualification
  degrees describe recognized mastery across all roles, including the learner role.'
type: domain-entity
updated: 2026-05-18
valid_from: 2026-05-18
---

# Formalization: Work Development Program Qualification Degrees

## 1. Purpose

The Work Development (RR) program gives creators a structured path from **Learner, the first qualification degree** awarded on completion of Personal Development (LR), to **Master** through four intermediate degrees. This document explains **what develops at each degree** and **what material the program offers**.

**What this document covers:**
- The four qualification degrees at the center of RR (Worker, Strategist, Specialist, Practitioner) and the exit degree (Master)
- The focus of mastery at each degree
- The 10 guides R1-R10 that make up the program material (NOT a fixed mapping between guides and degrees)
- Parallel development in the Intellectual and Professional roles

**What this document does NOT cover:**
- The catalog of graduate characteristics (see [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) and [PD.FORM.109](PD.FORM.109-professional-graduate.md))
- Diagnostic slices (see [PD.FORM.108](PD.FORM.108-intellectual-rcs.md))
- Specific methods (see [03-methods](../../03-methods/))

---

## 2. Distinction: Stage vs. Qualification Degree

> **Key terminology clarification:** The program author clarified this distinction on 18 May 2026. See D.164.

| Term | Application | Source |
|---|---|---|
| **Learner stage** | Applies only to the learner role. There are five stages: Casual, Practitioner, Systematic, Disciplined, and Proactive. | [PD.FORM.003](PD.FORM.003-learner-maturity.md), [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) |
| **Qualification degree** | Applies to all creator roles, including the learner role. The School of Systems Management (ShSM) defines eight degrees, from Learner to Revolutionary. | [PD.FORM.105](PD.FORM.105-msh-qualifications.md), School of Systems Management qualification map |

**Key implications:**
- **Learner** names both a role (PD.ROLE.001) and the **first qualification degree**.
- In LR, a learner progresses through five learner stages while remaining at the first qualification degree.
- RR treats Worker through Practitioner as **qualification degrees**, not as “RR stages.”
- At any qualification degree, a person can be at different learner stages. Learner stages form a second axis.

---

## 3. RR Program Context

### 3.1. Program Parameters

| Parameter | Value |
|---|---|
| Audience | LR graduates who hold the Learner qualification degree and have reached Proactive, the fifth learner stage |
| Entry degree | Learner (ShSM degree 1) |
| Exit degree | Master (ShSM degree 6) |
| Duration | Several years (four intermediate degrees, with about a year of work each) |
| Components | 10 guides R1-R10, a residency, and a defense |
| Entry requirement | Hygiene Minimum of Development (six LR outcomes, [PD.FORM.001](PD.FORM.001-development-programs.md) §3) |

### 3.2. Program Material: 10 Guides R1-R10

> Source for the guide titles: `index.md` in each directory of [aisystant/docs/ru/professional](https://github.com/aisystant/docs/tree/main/docs/ru/professional), May 2025.

| # | Guide | Directory | Key Concepts |
|---|---|---|---|
| **R1** | Preventing Fires Instead of Fighting Them | `firefighting/` | Modeling, rationality, composure, ontology and logic, cause and effect, operations management. Entry-level material with no specialized prerequisites. |
| **R2** | Modeling as a Foundation for Communication and Leadership | `modeling-1/` | Models as tools for collaboration, keeping attention on models, and presenting models. |
| **R3** | Modeling in Engineering and Management Practice | `modeling-2/` | Languages and signs, model types, the ontology of modeling, and the use of models in teamwork. |
| **R4** | Causality, Interventions, and Counterfactuals in Engineering and Management | `counterfactuality/` | Cause and effect, types of causes, formal modeling, and counterfactual analysis for management decisions. |
| **R5** | Systems Thinking | `systems-thinking/` | System of interest, supersystem, creation systems, functional and constructional descriptions, scale independence, and the third generation of the systems approach. |
| **R6** | Systems Modeling | `systems-modeling/` | Multiscale modeling, four aspects (function, construction, placement, and cost), emergence, and system levels. Builds on R5. |
| **R7** | Methodology | `methodology/` | Methods as first-class objects, strategizing, checklists, and engineering processes. Prerequisites: R5 and rational work. |
| **R8** | Systems Engineering | `systems-engineering/` | The engineering process, creator and engineer roles, division of engineering labor, evolutionary architecture, and DevOps. |
| **R9** | Mastery Engineering | `personality-engineering/` | Personal development through learning (learning science), spreading culture, writing learning materials, learning architecture, teaching, assessment, and corporate culture. As of May 2025, `introduction.md` still used the older title “Personality Engineering.” |
| **R10** | Systems Management | `systems-management/` | Businessperson, organizational architect, organizer, and administrator roles; strategizing, enterprise architecture, organizational design, leadership, and management of work and finances. Systems management applies systems engineering to organizations. |

### 3.3. Program Design: No Fixed Mapping Between Guides and Qualification Degrees

> **Clarification on 18 May 2026:** The program author clarified that R1-R10 make up the program material and **do not map one-to-one to qualification degrees**.

This means:
- A single guide can support several qualification degrees.
- Learners work through a guide at different depths depending on their degree. A Learner reads it for an overview, a Strategist applies it in projects, and a Practitioner uses it to change team culture.
- A qualification defense depends on **demonstrated mastery** (artifacts, reviews, and a masterpiece), not on how many guides someone reads.

**Guide themes** (for orientation, not a fixed mapping):

| Theme | Guides | What Develops |
|---|---|---|
| Getting started and staying composed at work | R1 | Composure at work, basic rationality, and operations management |
| Modeling and causality | R2, R3, R4 | Models as tools for thinking, communication, and management decisions |
| Systems thinking and modeling | R5, R6 | Systems analysis and multiscale modeling |
| Methods and engineering | R7, R8 | Methods as objects, the engineering process, and division of labor |
| Learning engineering and management | R9, R10 | Developing people through learning and developing organizations |

### 3.4. Pace and Routine

- **1.5 hours of focused work per day.** Do not count work done in transit, while lying down, or while tired.
- R1-R10 form a **multi-year cycle**. A first pass does not establish mastery.
- **One pass is almost never enough.** Revisit the material in cycles.
- **Learn during working hours** on real projects, not as a hobby.
- Hold regular **reviews with a mentor**.

---

## 4. Four Qualification Degrees at the Center of RR

### 4.1. Summary Table

| Degree | What Develops | Main Creator Role | Main Guide Themes |
|---|---|---|---|
| **Worker** | Working rationally within the organization and reasoning about cause and effect | Learner, with the Intellectual role beginning to emerge | R1 (getting started), parts of R2 (modeling as a tool) |
| **Strategist** | Choosing a method and deciding what to work on under uncertainty; systems thinking | Intellectual (main focus) | R5 and R6 (systems thinking and modeling), R7 (methods), R2-R4 (modeling and causality) |
| **Specialist** | Understanding the generalized engineering process and division of labor | Intellectual → emerging Professional | R7 and R8 (methodology and systems engineering); R3 and R4 (modeling in practice and counterfactuals) |
| **Practitioner** | Changing one's own work culture and organizing a team of up to 10 people | Professional (main focus) | R9 and R10 (mastery engineering and systems management), plus practical application of all earlier guides |
| **Master** (program exit) | Company-wide organizational development and a masterpiece | Mature Professional | Mastery of R9 and R10, with an approach assembled for one's own domain |

### 4.2. Qualification Degree Cards

#### Worker (ShSM qualification degree 2)

**Observable behavior:** The person takes on an assignment, understands why it matters, and sees it through to a result. They distinguish important from urgent work, use checklists, and have eliminated unnecessary work from their own activities. They demonstrate initial composure in real work.

**Main guides:** R1, “Preventing Fires Instead of Fighting Them,” is the starting guide and requires no specialized preparation. Parts of R2 introduce models as tools for collaboration.

**Focus of mastery:** Bringing the personal composure developed in LR into the organization's work.

**Artifacts for the degree:** A log of unnecessary work eliminated, checklists for key processes, and initial examples of using models in work discussions.

**Defense requirements:** Demonstrate mastery of R1, document at least three applications in real projects, and obtain an external assessment from a mentor or the Methods Council.

#### Strategist (ShSM qualification degree 3)

**Observable behavior:** The person identifies the system of interest, supersystem, and creation systems. They distinguish functional descriptions from constructional descriptions. They choose a method that fits the situation and justify that choice. They keep work moving under uncertainty and use modeling to think, not just to communicate.

**Main guides:** R5, “Systems Thinking”; R6, “Systems Modeling”; and the parts of R7, “Methodology,” that treat a method as an object. Supporting guides are R2 (modeling in communication), R3 (modeling in practice), and R4 (causality).

**Focus of mastery:** Using systems thinking at work and choosing and justifying a method.

**Artifacts for the degree:** At least three system models of real work situations, documented method choices for nonstandard tasks, and a case showing how the person acted under uncertainty.

**Defense requirements:** Defend work based on R5 (R6 is optional) and obtain an external assessment of how the person applies systems thinking in their own projects.

#### Specialist (ShSM qualification degree 4)

**Observable behavior:** The person understands the generalized engineering process (vision → architecture → design → preparation → operations). They understand three roles in the work: entrepreneur, engineer, and manager. They transfer methods between domains and have started defining their own domain in a draft pack.

**Main guides:** R7, “Methodology,” and R8, “Systems Engineering”; R4 on causality as applied to management decisions; and parts of R3 on modeling in practice.

**Focus of mastery:** Understanding the generalized engineering process and putting theory into practice.

**Artifacts for the degree:** A description of the engineering process in one's own project; a project strategy that separates roles; at least two documented cases of transferring a method between domains; and a draft pack for one's own domain with at least 10 connected concepts.

**Defense requirements:** Defend work based on R7 and R8 and obtain an external assessment of how the person applies the engineering process.

**Known limitation of the degree** ([PD.FORM.105](PD.FORM.105-msh-qualifications.md) §3.4): “The person has changed neither their own work culture nor that of others.” This is **knowledge that has not yet changed behavior**. The transition to Practitioner starts here.

#### Practitioner (ShSM qualification degree 5, the last degree at the center of RR)

**Observable behavior:** The person has changed their own work culture, with visible rituals, routines, and artifacts. They have organized a team of up to 10 people using engineering methods. At least one of their learners has reached the Intellectual level. The person mentors beginners and shows clear gains in productivity and quality.

**Main guides:** R9, “Mastery Engineering,” and R10, “Systems Management,” plus all earlier guides as applied to the team's real work.

**Focus of mastery:** Changing one's own work culture and organizing the work of a team.

**Artifacts for the degree:** A before-and-after record of changes in one's own work culture; a team of up to 10 people working with engineering methods; and at least one learner who has reached the Intellectual level and passed their own defense.

**Defense requirements:** Defend work based on R9 and R10, complete a residency (MIM.FMT.003), and obtain an external assessment of the change in team culture.

#### Master (ShSM qualification degree 6, RR program exit)

**Observable behavior:** The person initiates and leads company-wide organizational development projects. They have presented a masterpiece (MIM.WP.002), can become a mentor (MIM.R.001), and work at the scale of about 100 to 1,000 people. A panel review confirms the qualification.

**Beyond standard RR:** The person can develop further through Research Development (IR), which covers the Intelligence Stack and fundamental thinking methods, or through the Public Education Program.

**Validity:** Three years, with mandatory renewal. Without ongoing practice, the person does not retain the Master qualification (MIM.R.004).

---

## 5. How the Worldview Develops Through RR

> This section extends the worldview progression in [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) §5 to the RR qualification degrees.

| Qualification Degree | Worldview |
|---|---|
| Worker | “I work rationally within my organization. I bring my composure to my work.” |
| Strategist | “The world consists of systems. I can distinguish their structures and choose a method that fits the situation.” |
| Specialist | “Engineering has a process and roles. I find my place in it and transfer principles between domains.” |
| Practitioner | “I change how my team and I work. We use engineering methods.” |
| Master (exit) | “I initiate change at company scale. I have presented a masterpiece, and a panel has validated it.” |

**Principle throughout:** “Work gives me material for developing mastery. It is not a reason to put development off.” See [PD.FORM.098](PD.FORM.098-style-as-lr-material.md), which also applies to RR.

---

## 6. Parallel Development in the Intellectual and Professional Roles

> Distinction D.162: A qualification degree indicates a position on an ordered scale; a role is a functional position.

RR develops the two roles at different rates as the person advances through the qualification degrees:

| Degree | Intellectual | Professional |
|---|---|---|
| Worker | 30% — emerging | 0% — no domain yet |
| Strategist | **50% — main focus** | 10% — takes shape in projects |
| Specialist | 60% — peak | 30% — the person has chosen a domain |
| Practitioner | 30% — supporting role | **50% — main focus** |
| Master (exit) | 30% — background role | **50% — mature** |

**Key transition:** From Specialist to Practitioner, the focus shifts from mastery of thinking to applied mastery in a specific domain.

---

## 7. Qualification Defense Requirements

### 7.1. Common Defense Structure

Every qualification defense has three components (see [PD.FORM.105](PD.FORM.105-msh-qualifications.md) §4):

1. **Presentation of artifacts** — work products that show how the person applies what they learn in real projects
2. **Reviews with a mentor** (MIM.FMT.004) — external calibration
3. **Panel decision** — a decision by the Methods Council or a defense panel

**Validity of each qualification degree:** Three years, with mandatory renewal.

### 7.2. Common Defense Mistakes

| Mistake | Description | Remedy |
|---|---|---|
| **Skipping a degree** | “I can already do this, so I will skip Worker.” | The defense requires artifacts. You cannot skip a degree. |
| **Defense without artifacts** | The person reads the guides but does not apply them in projects. | Bring artifacts. They are mandatory. |
| **Artifacts without a defense** | The person applies the material at work but does not complete a formal defense. | External calibration is mandatory. The qualification is valid for three years. |
| **Rushing through the material** | The person spends a month on a guide instead of a year. | Quality suffers. As the RR program notes say, “One pass is almost never enough.” |
| **Fixed mapping between guides and degrees** | “I read R5, so I am a Strategist.” | R5 provides material. A defense based on artifacts earns the degree. |

---

## 8. Links to the LR and IR Programs

### 8.1. LR → RR

RR starts with a proactive learner (the fifth learner stage, [PD.FORM.003](PD.FORM.003-learner-maturity.md)). The person has graduated from LR and holds the first qualification degree, Learner.

RR requires all six LR outcomes in the Hygiene Minimum of Development:

| LR Outcome | Why RR Needs It |
|---|---|
| A development rhythm that does not depend on heroic effort | Without it, the person cannot sustain 1.5 hours a day for several years. |
| Acting as one's own customer | Without it, the person lacks agency in work projects. |
| Balance and capacity | Without them, the person burns out. |
| Ability to get unstuck | Without it, the person gets stuck on sections of the guides. |
| Organization and control of distractions | Without them, the work environment disrupts development slots. |
| Exocortex and modeling | Without them, the person does not turn knowledge into a pack. |

**Signs that someone is not ready for RR** (and needs to return to LR):
- No protected development slot
- Difficulty reading complex texts
- Procrastination when working through the guides
- Reliance on enthusiasm, with routines breaking down under stress

### 8.2. RR → IR

After earning the Master degree, the person can go deeper through IR (the Intelligence Stack and 18 layers of fundamental thinking methods) or move into the Public Education Program.

**Open Question** (see [PD.FORM.105](PD.FORM.105-msh-qualifications.md) §9.1): The IR program notes say that “IR is a prerequisite for mastering RR.” This conflicts with the LR → RR → IR sequence in [PD.FORM.001](PD.FORM.001-development-programs.md) §6. This document does not resolve the conflict.

---

## 9. Open Questions for the Program Author to Verify

1. **Mapping guides to qualification degrees in §4.2** is a working hypothesis. The prerequisites for R1-R10 are not strictly linear. R7 points to R5; R9 lists R8 and R10 as prerequisites, while R10 lists R9 as a prerequisite. The program author needs to clarify these dependencies.

2. **R9 “Mastery Engineering” vs. “Personality Engineering”:** The directory's `index.md` uses “Mastery Engineering,” while `introduction.md` uses “Personality Engineering.” The program documents use different names. This document uses “Mastery Engineering” because `index.md` gives the more current title.

3. **Mapping qualification degrees to roles** (§6) is a working hypothesis. Calibrate it using a pilot sample of at least 5 to 10 people with known qualification degrees.

4. **The cp/bh vocabulary for RR** ([PD.FORM.108](PD.FORM.108-intellectual-rcs.md)) extends FORM.089 with new diagnostic slices for the Intellectual role. It needs calibration.

---

## 10. Related Formalizations

- [PD.FORM.001](PD.FORM.001-development-programs.md) — Framework for the three programs: LR, RR, and IR
- [PD.FORM.003](PD.FORM.003-learner-maturity.md) — Five learner stages (NOT qualification degrees)
- [PD.FORM.080](PD.FORM.080-stage-direction-normative-matrix.md) — Normative matrix for LR by learner stage
- [PD.FORM.087](PD.FORM.087-creator-role-trajectory.md) — Creator Role Trajectory Model
- [PD.FORM.094](PD.FORM.094-development-directions.md) — M1-M4 two-track model
- [PD.FORM.096](PD.FORM.096-three-by-three-areas-and-roles.md) — 3×3 matrix of areas and roles for RR at Specialist and above
- [PD.FORM.105](PD.FORM.105-msh-qualifications.md) — Eight ShSM qualification degrees
- [PD.FORM.107](PD.FORM.107-worker-stage-matrix.md) — Work Development Qualification Degree × Direction Normative Matrix
- [PD.FORM.108](PD.FORM.108-intellectual-rcs.md) — Intellectual RCS
- [PD.FORM.109](PD.FORM.109-professional-graduate.md) — Characteristics of graduates who earn the Master degree

### Distinctions

- [D.162](../../01-domain-contract/01B-distinctions.md#d162-qualification-vs-role) — Qualification ≠ role
- [D.164](../../01-domain-contract/01B-distinctions.md#d164-stage-of-learner-vs-qualification-level) — Learner stage ≠ qualification degree

### External Sources

- [RR program: 10 guides R1-R10](https://github.com/aisystant/docs/tree/main/docs/ru/professional)
- [Work Development program notes from the Community of Engineer-Managers](https://systemsworld.club/t/pamyatka-po-programme-rabochego-razvitiya-inzhenerov-menedzherov-mim/25895)

