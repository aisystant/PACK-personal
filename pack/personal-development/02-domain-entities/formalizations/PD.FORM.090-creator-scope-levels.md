---
created: 2026-04-25
epistemic_stage: formed
evidence_base: empirical-anchors-plus-single-author-applicability
id: PD.FORM.090
last_updated: 2026-12-22
name_en: Creator Activity Scales
related:
  informs:
  - PD.METHOD.018
  - PD.FORM.001
  see_also:
  - PD.SOTA.005
  - PD.FORM.091
  uses:
  - PD.FORM.027
  - PD.FORM.087
  - PD.FORM.003
  - PD.FORM.089
  - PD.FORM.091
  - PD.FORM.093
status: active
subtype: formalization
summary: Six Creator Activity Scales, from the self to humanity and future generations.
  At scope 1, the acting unit is either a person or a person paired with their AI
  environment (the Iron Human, labeled 1A). This framework applies the system scales
  (PD.FORM.027) to situations in which the creator acts and links them to the Creator
  Role Trajectory Model (PD.FORM.087). The structural framework—the number of scales,
  Dunbar's group sizes, and Bronfenbrenner's nested systems—has an empirical basis
  and does not depend on one person's life story. The mapping from activity scales
  to invariant Lifework documents comes from the pack author's own set of documents
  and still needs external validation (PD.METHOD.018).
type: domain-entity
updated: 2026-12-22
valid_from: 2026-11-09
---

# Formalization: Creator Activity Scales

> Before 31 December 2026, these were called "creator activity scope levels." The numbers, codes, and `scope_level` field remain unchanged.

## 1. Definition

**Activity scale** is the size of the system in which a creator acts and for which they take responsibility. The growth path spans six scales, from the individual to humanity and future generations. At scope 1, the assessment looks at the activity of either the person alone or the person and their AI environment together. Each scale specifies the audience, scope size, documents, and conditions for moving up. The two acting units at scope 1 use different documents.

Activity scales are NOT:
- The full set of 10 system scales (PD.FORM.027). Activity scales start at the agent and extend to the anthroposphere. This formalization does not treat physical systems (substances, cyber-physical systems, organisms) or cosmic systems (the universe, the metaverse) as objects of the creator's activity.
- Life stages (childhood → old age). The scale does not depend on age. It depends on how established the pattern of living is at that scale.
- Learner stages (PD.FORM.003). A learner can work at different activity scales while at the same stage.
- The Creator Role Trajectory Model (PD.FORM.087). Roles describe how intelligence works. Scales describe what the activity covers. These are independent axes.
- The six scales at which the ecosystem observes development (individual, team, organization, community, society, civilization). These describe where the ecosystem observes development, not the scope of one creator's activity. The approximate mapping is: individual ≈ scope 1 (a person or an Iron Human), team ≈ scopes 2–3, community = scope 4, and society ≈ scopes 5–6.

---

## 2. Activity scales

| Activity scale | Acting unit or area of activity | Scope size (Dunbar 1992) | Object of attention | Invariant document |
|---|---------|------------------------------|----------------------------|------------------------|
| 1 | **Self** | 1 | Body, time, resources, methods, memes, rhythm | Personal Charter |
| 1 | **Iron Human (1A)** | 1 person | The AI environment (Assistants, models, knowledge they can access, memory, tools, and rules for working together), its budget for models and services, and how the person and the environment work together | Iron Human Charter |
| 2 | **Inner circle** | 1–15 | Family, partner, children, parents: the people I can count on over the long term | Family Way of Life ([PD.WP.057](../../04-work-products/PD.WP.057-family-way-of-life.md)) |
| 3 | **Outer circle** | 15–150 | Team, colleagues, clients, friends: the people I work with professionally | Professional Position |
| 4 | **Community** | 150–1,500 | A community of like-minded people, a professional movement, or a school of thought | Movement Manifesto |
| 5 | **Society** | Millions to tens of millions | A country, a culture, or a generation of contemporaries | Mission |
| 6 | **Humanity and future generations** | Billions plus future generations | Civilization and the generations that come after me | Lifework Constitution |

---

## 3. Relationship to system scales (PD.FORM.027)

Creator Activity Scales apply the system scales (PD.FORM.027) to the creator's activity. This framework covers only some of the system scales. The physical scales (1–3) and cosmic scales (9–10) are outside its scope.

| Activity scale and acting unit (FORM.090) | System scale (FORM.027) | Notes |
|---------------------------|------------------------------|-------------|
| 1. Self | 4. Agent | Direct match |
| 1. Iron Human (1A) | 4. Agent | The person and their AI environment form a supersystem of the self |
| 2. Inner circle | Between 4 (Agent) and 5 (Organization) | The family is a **micro-organization** (Bronfenbrenner's microsystem). FORM.090 treats it as a separate scale; FORM.027 does not. |
| 3. Outer circle | 5. Organization | Teams, projects, and departments are at the organizational scale |
| 4. Community | 6. Community | Direct match |
| 5. Society | 7. Society | Direct match |
| 6. Humanity and future generations | 8. Anthroposphere | Direct match, with an added time dimension: future generations |

> **Recording scope and acting unit (clarified on 21 November and recorded on 22 December 2026).** The scope field (`scope_level`) holds an integer from 1 to 6. At scope 1, record the acting unit separately. For the self, the acting unit is the person. For the Iron Human, it is the person and their AI environment together. The label "1A" identifies this pair at scope 1. The method, templates, and documents in the Lifework pack use "1A" in the same way to identify the pair's documents.

**Iron Human at scope 1.** The person and their personal AI environment act together. The self is part of this system, and the pair has its own characteristics and indicators. For example, changing sleep habits is a change to the person. Changing the rules for dividing work between the person and their Assistants is a change to the pair. Both changes have scope 1. In FORM.027, the pair belongs to the Agent system scale (scale 4).

Dunbar and Bronfenbrenner support treating the inner circle as a separate scale. Dunbar identifies a cognitive limit of 5–15 close relationships that differ in kind from more distant ones. Bronfenbrenner distinguishes the microsystem as the immediate environment of influence, separate from the mesosystem.

---

## 4. Relationship to the Creator Role Trajectory Model (PD.FORM.087)

Activity scale and role mastery are independent axes. Each role requires a **minimum activity scale**. Without it, role performance is disorganized or becomes an imitation.

| Role (FORM.087) | How intelligence works | Minimum scope and required acting units |
|-----------------|---------------------------|----------------------------------------|
| Learner | Applies methods and builds habits in their own life | 1 (self) |
| Intellectual | Thinks rigorously and views the world as a system. Needs a partner to check their thinking. | 1 (person and Iron Human) + 2 (inner circle) |
| Professional | Uses the domain's state of the art and works productively in that environment. Needs a team and clients. | 1 (person and Iron Human) + 2 + 3 (outer circle) |
| Researcher | Creates new theories. Needs a community to challenge and peer-review their work. | 1 (person and Iron Human) + 2 + 3 + 4 (community) |
| Public Educator | Drives change at the scale of civilization. Needs society and future generations. | 1 (person and Iron Human) + 2 + 3 + 4 + 5 + 6 |

**Principle:** The role trajectory is not linear (PD.FORM.087, §1), but you cannot skip activity scales. You can take on the professional role right away, but without a stable inner circle (scale 2), you burn out. Without order in your own life (scale 1), you cannot perform any role effectively. Roles beyond the learner rely on a person and their AI environment working together at scope 1.

---

## 5. Relationship to learner stages (PD.FORM.003)

Most Personal Development (LR) material applies at activity scale 1. Stage 4 is the baseline outcome for completing LR. For stage 5, changing yourself is not enough. The combined gate in PD.FORM.089/.093 requires at least one recent, verified change at activity scale 2 or above. Reorganizing your own AI environment provides evidence of a change to the pair at scope 1. The transition requires scope 2 or above. This is minimum evidence that the action reaches beyond the self. It does not mean that you master all of scale 2 or complete its invariant document. Stage 5 can be an advanced LR completion outcome. Readiness for Work Development (RR) and the actual start of RR are recorded separately.

| Learner stage (FORM.003) | What happens at scale 1 | Relationship to scale 2 or above |
|-----------------------------|------------------------------|---------------------|
| 1. Occasional | Chaos, no system | — |
| 2. Practitioner | First methods, first slots, and building blocks for the Personal Charter | — |
| 3. Systematic | All methods work, and the rhythm is part of the routine. Personal Charter v0.1 → v1.0 | — |
| 4. Disciplined | Scale 1 is stable. Using the Personal Charter for ≥6 months can support a claim that the local Lifework pattern is mature, but it is not a condition for awarding the stage. This is the baseline LR outcome. | A sketch of scale 2 (conversations with loved ones, not a formal document) |
| 5. Proactive | Scale 1 is stable, and the learner has made a verified change at scope ≥2. This is the advanced LR outcome. | Meeting the minimum gate does not mean mastering all of scale 2. Readiness for RR is confirmed separately from its start. |

---

## 6. Principles for moving through activity scales

> These conditions govern local assembly of the Lifework pack under PD.METHOD.018. They do not govern transitions between learner stages or add conditions to PD.FORM.089/.093.

| Principle | Description |
|---------|------------|
| **Moving up requires a trial period** | Use the document for the lower scale for the required period. Allow 6 months for each of these transitions: from the Personal Charter to work on the Iron Human Charter at scope 1, from using the Iron Human Charter to scope 2, and from scope 2 to scope 3. Allow 1 year each for 3 → 4 and 4 → 5, and 3 years for 5 → 6 (§6.1). Entering scale 1 requires at least 3 months of practice. During each trial period, make concrete decisions against the invariants of the lower scale. |
| **The document captures an established pattern** | Live the pattern first, then document it. Without a real pattern at that scale, the document describes a fantasy. |
| **A failure higher up points to a gap lower down** | You cannot lead a community without a reputation. Without order in your own life, your reputation suffers. When something breaks, look for the gap at a lower scale. |
| **Minimum complete pack for scale N** | The pack holds the invariant documents for scales 1 through N. At scale 2 or above, it also holds the Iron Human Charter. Scale 4 without a Personal Charter is a house of cards. |
| **Each scale requires a shift in perspective** | Working with an AI environment requires you to stay in the pilot role (Mission). In Kegan's terms, scale 2 requires seeing yourself through the eyes of loved ones, scale 3 through a client's eyes, and scale 6 through a descendant's eyes. A new document is not enough. You need a different way to hold a perspective. |
| **The document for an endeavor that outlives its founder belongs at scale 6** | A person can have a lifework from the start, and it can change (the *Systemic Self-Development* guide, section 9). You can talk about an endeavor at any scale. The Lifework Constitution (scale 6) sets down what must outlive the founder, continue under successors, and belong to the community. |
| **Documents last longer at larger scales** | Personal Charter and Iron Human Charter: one quarter. Family Way of Life and Professional Position: one year. Movement Manifesto: 2–3 years. Mission: 5–10 years. Lifework Constitution: 10–30 years. |
| **Ethical framework for moving up** | Expanding the circle of moral concern (Singer's expanding circle) is a matter of maturity, not ambition. You can stop at any scale if you have done the work honestly. |

### 6.1. Activity-scale framework: structure, conditions for entry and progression, and pack contents

> On 16 December 2026, the pack author decided to move this framework from the earlier description of PD.METHOD.018 because it describes the scales rather than the steps of the method. These conditions do not award or lower a learner stage. Only PD.FORM.089 and PD.FORM.093 confirm it.

**Scale structure.** For each activity scale, specify the scope size (how many people or systems, using Dunbar's figures for scales 2–4), the object of attention, the invariant, the main document, its audience, the review cycle, and the condition for entry or progression. At scope 1, the main document depends on the acting unit: the person alone or the person paired with their AI environment.

**Conditions for entry and progression.**

| Transition | Condition |
|---|---|
| Entering scale 1 | The person keeps up one practice for at least 3 months (Time Accounting, a daily development slot, or a weekly session) and can name at least three decisions they made because of it. |
| Scope 1: from the Personal Charter to the Iron Human Charter | The person uses the Personal Charter for at least 6 months and makes decisions against its invariants, including what to decline, what to choose, and what to prioritize. They work with their AI environment regularly, not just occasionally. |
| From scope 1 with the Iron Human Charter to scope 2 | The pair uses the Iron Human Charter for at least 6 months. Decisions about the AI environment—its budget, rules for Assistants, and what to delegate—draw on the charter's invariants. The person has a real inner circle: at least one person with whom they share their life over the long term. |
| 2 → 3 | The Family Way of Life guides decisions for at least 6 months. The person has a real professional circle: a team, clients, or colleagues, totaling about 15 or more people they work with regularly. Their professional position grows out of practice, not ambition. |
| 3 → 4 | The Professional Position guides decisions for at least 1 year. A real community forms around the movement, with about 150 or more people who share its framework. Its way of working is established enough to describe as a school of thought or a movement. |
| 4 → 5 | The Movement Manifesto guides decisions for at least 1 year. The community is stable, has successors, and reaches beyond its own members through media, legislation, or culture. |
| 5 → 6 | The Mission guides decisions for at least 3 years. The activity persists through changes in life stage, and a handover becomes necessary. There are successors and arrangements that let the endeavor continue without depending on one person. |

**Sign of imitation (at any transition):** The person cannot name specific decisions they checked against the lower-scale document's invariants during its trial period. Moving up is premature. Return to the lower scale and spend more time living by its document.

**Pack contents and review cycles.** For templates, see [lifework-templates](../../04-work-products/lifework-templates/README.md).

| Activity scale and acting unit | Main document | Optional documents | Review cycle |
|---|---|---|---|
| 1. Self | Personal Charter: rhythm, methods, rules for managing resources, and what I do not take on | — | Quarterly |
| 1. Iron Human (1A) | Iron Human Charter: Assistants and their rules, memory and knowledge, tools, the AI budget, and what I decide myself or delegate to the environment | — | Quarterly |
| 2. Inner circle | Family Way of Life: what we rule out, how we make decisions, how we budget attention, and what we promise one another | Family Goals Map; an account of my lifework for loved ones | Annually |
| 3. Outer circle | Professional Position: who I am professionally, what I offer, my niche, my standards, and what I do not do | Personal Strategy; price list; Contact Map | Annually |
| 4. Community | Movement Manifesto: what we do together, who belongs, and how people join and leave | Community Charter; Community Program | Every 2–3 years |
| 5. Society | Mission: a public one-page statement of what I change in society and what standard I uphold | Books, open letters, talks | Every 5–10 years |
| 6. Humanity and future generations | Lifework Constitution: non-negotiable principles, signs of failure, and rules for succession | Lifework Defense (when competing with AI providers); Ecosystem Charter (at organizational scale or above) | Every 10–30 years |

Include optional documents only when the situation calls for them. The minimum complete pack for scale N holds the main documents for scales 1 through N. At scale 2 or above, it also holds the Iron Human Charter. Once the pack contains three or more documents, keep a list of them with their audiences, review cycles, and links to one another.

**Adaptation from the guide.** The *Systemic Self-Development* guide describes a person's caliber in terms of "their own life, the life of a family, a team, a community, a society, or humanity." It treats the family and the team as one scale. The pack framework uses Dunbar's figures to distinguish the inner circle (up to 15 people) from the outer circle (up to 150) and describes the Iron Human as an acting unit at scope 1. The pack author decided on this adaptation on 16 December 2026. It is not part of the guide itself.

---

## 7. Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Skipping a scale** | Trying to write a Lifework Constitution while at scales 1–3 without working through the intermediate scales | Pretending to operate at a larger scale; the document is for show and does not guide decisions |
| **Focusing on the role and ignoring the scale** | "I am a professional," despite a disorganized personal life (scale 1) and an inner circle that does not function well (scale 2) | Burnout, an identity crisis, and a forced return to lower scales |
| **Focusing on the scale and ignoring the role** | Acting at a large scale (leading a community of 500 or more) without the corresponding role maturity (working as a skilled professional rather than a researcher) | Repeating other people's frameworks without advancing the domain |
| **Getting stuck with one formulation of the lifework** | Refusing to rethink the lifework when life enters a new stage because "I already wrote it into the constitution" | A crisis and a gap between life and the written framework |
| **No successors at scale 6** | The Lifework Constitution exists, but the bus factor is 1 | The endeavor falls apart when the founder can no longer lead it |

---

## 8. Sources and evidence

| Source | Contribution to the formalization | Strength of evidence |
|----------|------------------------|----------------------|
| **Robin Dunbar — social brain hypothesis** (1992–2020) | Quantitative thresholds for scales 2–4: ~5/15/50/150/500/1500 | Strong (neurobiology, cross-cultural validation) |
| **Pack author's decision on 9 November 2026; Development Ecosystem Charter** | Treats the Iron Human as a distinct system that can develop and has its own characteristics | No external validation (the pack author's position) |
| **Peter Singer — expanding circle of moral concern** (1981) | Ethical framework for expanding scope | Moderate (philosophical theory with updates from effective altruism) |
| **Urie Bronfenbrenner — bioecological systems theory** (1979) | Nesting of system scales | Strong (developmental psychology) |
| **Robert Kegan — orders of mind** (1982) | Explains progression as a shift in perspective | Moderate (constructive-developmental psychology) |

For a full review of the supporting methods, see [PD.SOTA.005 Lifework Design Methods Across Activity Scales](../../06-sota/PD.SOTA.005-lifework-design-methods.md).

---

## 9. Application

| Where it applies | How it applies |
|------------------|------------------|
| **PD.METHOD.018 Composing an Activity-Scale Document** | Use the scales, conditions for entry and progression, and pack contents (§2, §6.1) to compose a document for your activity scale. |
| **PD.FORM.087 Creator Role Trajectory Model** | Add a "minimum activity scale" column to show what each role requires. |
| **PD.FORM.001 Development Programs** | Personal Development → scope 1 (the person and the person paired with their AI environment); Partner Development (no program exists) → scale 2; Work Development → scale 3; Research Development (IR) → scale 4; Public Education (no program exists) → scales 5–6. |
| **Creator self-diagnostics** ([PD.METHOD.016](../../03-methods/PD.METHOD.016-self-diagnostics.md)) | Identify the current activity scale as part of diagnosing the bottleneck. |
| **Strategizing** ([PD.METHOD.008](../../03-methods/PD.METHOD.008-strategizing.md)) | Dissatisfactions at different activity scales call for different strategies: personal methods for scales 1 (both acting units) and 2, organizational methods for scales 3–4, and societal or long-term methods for scales 5–6. |

---

> 16 December 2026 — The update added §6.1, "Scale Framework." It moved the scale structure, entry and progression conditions, signs of imitation, pack contents, and review cycles from PD.METHOD.018. It added the 3-month practice requirement for entering scale 1 and aligned the thresholds in §6. It also replaced the rule that an endeavor in the strong sense starts at scale 4 or 5 and documented how the framework adapts the guide.

> 22 December 2026 — At the pilot's request, the scope notation was brought into line with the rule from 20–21 November. The update kept both 6-month conditions for work with the Iron Human Charter and the separate requirement for stage 5 to show evidence of a change at scope 2 or above.

