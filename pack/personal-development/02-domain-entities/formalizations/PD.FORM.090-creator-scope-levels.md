---
created: 2026-04-25
epistemic_stage: formed
evidence_base: empirical-anchors-plus-single-author-applicability
id: PD.FORM.090
last_updated: 2026-12-22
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
summary: Six levels of creator activity scope, from the self to humanity and future
  generations. At scope level 1, the acting system is either the person alone or the
  person and their AI environment working together (the Iron Human, labeled 1A). This
  framework specializes the system levels (PD.FORM.027) for situations in which the
  creator acts and connects them to the Creator Role Trajectory Model (PD.FORM.087).
  The number of levels, Dunbar's group sizes, and Bronfenbrenner's nested systems
  provide an empirical basis for the framework that does not depend on a single biography.
  The proposed mapping from scope levels to invariant Lifework documents comes from
  the pack author's own set of documents and still needs external validation (PD.METHOD.018).
type: domain-entity
updated: 2026-12-22
valid_from: 2026-11-09
---

# Formalization: Creator Activity Scope Levels

## 1. Definition

A **scope level** describes the scale of the system in which a creator acts and for which they take responsibility. The growth trajectory spans six levels, from the person alone to humanity and future generations. At scope level 1, the assessment covers either the person alone or the person and their AI environment working together. Each level specifies an audience, a group size, documents, and conditions for moving up. The two acting systems at scope level 1 have different documents.

Scope levels are NOT:
- The full set of 10 system levels (PD.FORM.027): scope levels start at the agent level and go up to the anthroposphere. In this formalization, physical systems (substances, cyber-physical systems, organisms) and cosmic systems (the universe, the metaverse) fall outside the scope of the creator's activity.
- Life stages (childhood → old age): scope depends on how established the way of life is at that level, not on age.
- Learner stages (PD.FORM.003): a learner at any given stage can work at different scope levels.
- The Creator Role Trajectory Model (PD.FORM.087): roles describe how intelligence operates, while levels describe what the activity encompasses. The two axes are independent.
- The four levels at which the Development Ecosystem Charter considers the ecosystem (individual, team, community, society): these are the levels at which the ecosystem observes development, not the scope of one creator's activity. The mapping is: individual ≈ scope level 1 (the person or the Iron Human), team ≈ 2–3, community = 4, society ≈ 5–6.

---

## 2. Scope levels

| Scope level | Acting system or area of activity | Group size (Dunbar 1992) | Attention object | Invariant document |
|---|---------|------------------------------|----------------------------|------------------------|
| 1 | **Self** | 1 | Body, time, resources, methods, memes, rhythm | Personal Charter |
| 1 | **Iron Human (1A)** | 1 person | The AI environment (assistants, models, knowledge available to them, memory, tools, and rules for interaction), its budget (spending on models and services), and how the person and the environment work together | Iron Human Charter |
| 2 | **Inner circle** | 1–15 | Family, partner, children, parents: who supports me over the long term | [Family Way of Life (PD.WP.057)](../../04-work-products/PD.WP.057-family-way-of-life.md) |
| 3 | **Outer circle** | 15–150 | Team, colleagues, clients, friends: who I work with professionally | Professional Position |
| 4 | **Community** | 150–1,500 | A community of like-minded people, a professional field, or a school of practice | Field Manifesto |
| 5 | **Society** | Millions to tens of millions | Country, culture, the generation I live alongside | Mission |
| 6 | **Humanity and future generations** | Billions plus descendants | Civilization and the generations that come after me | Lifework Constitution |

---

## 3. Relationship to system levels (PD.FORM.027)

The creator's scope levels specialize the system levels (PD.FORM.027) for contexts in which the creator acts. Not all system levels are objects of the creator's activity. Physical levels (1–3) and cosmic levels (9–10) fall outside this framework.

| Scope level and acting system (FORM.090) | System level (FORM.027) | Comment |
|---------------------------|------------------------------|-------------|
| 1. Self | 4. Agent | Direct correspondence |
| 1. Iron Human (1A) | 4. Agent | The person and their AI environment together form a supersystem of the self. |
| 2. Inner circle | Between 4 (Agent) and 5 (Organization) | The family as a **micro-organization** (Bronfenbrenner's microsystem) has its own level in FORM.090 but not in FORM.027. |
| 3. Outer circle | 5. Organization | A team, project, or department operates at the organizational level. |
| 4. Community | 6. Community | Direct correspondence |
| 5. Society | 7. Society | Direct correspondence |
| 6. Humanity and future generations | 8. Anthroposphere | Direct correspondence, with an added time dimension: generations. |

> **Recording the scope and the acting system (the pilot decided on 20 November 2026, item 7a; clarified on 21 November 2026 and recorded on 22 December 2026).** The `scope_level` field contains an integer from 1 to 6. At scope level 1, record the acting system separately. For the self, the acting system is the person. For the Iron Human, it is the person and their AI environment together. The label “1A” identifies this pair at scope level 1. The method, templates, and documents in the Lifework pack use “1A” in the same way to identify documents for the pair.

**Iron Human at scope level 1.** The person and their personal AI environment act together. The self is part of this system, and the pair has its own characteristics and indicators. For example, a change in sleep habits concerns the person. A change in the rules for dividing work between the person and the assistants concerns the pair. Both changes are at scope level 1. In FORM.027, the pair belongs to the agent system level (level 4).

Dunbar and Bronfenbrenner provide grounds for treating the inner circle as a separate level. Dunbar identifies a cognitive limit of 5–15 close ties whose nature differs from that of other relationships. Bronfenbrenner distinguishes the microsystem, the primary environment of influence, from the mesosystem.

---

## 4. Relationship to the Creator Role Trajectory Model (PD.FORM.087)

Scope level and role mastery are independent axes. Each role requires a **minimum scope level**. Below that level, role performance becomes erratic or amounts to imitation.

| Role (FORM.087) | How intelligence operates | Minimum scope and required acting systems |
|-----------------|---------------------------|----------------------------------------|
| Learner | Applies methods and habits to oneself. | 1 (self) |
| Intellectual | Thinks well and sees the world as a system. Needs a partner to check their thinking. | 1 (person and Iron Human) + 2 (inner circle) |
| Professional | Applies the domain's state of the art and works productively in their environment. Needs a team and clients. | 1 (person and Iron Human) + 2 + 3 (outer circle) |
| Researcher | Creates new theories. Needs a community to challenge the work and provide peer review. | 1 (person and Iron Human) + 2 + 3 + 4 (community) |
| Educator | Brings about change at the scale of civilization. Needs to engage society and future generations. | 1 (person and Iron Human) + 2 + 3 + 4 + 5 + 6 |

**Principle:** The role trajectory is not linear (PD.FORM.087, section 1), but creators cannot skip scope levels. A person can become a professional right away, but without a stable inner circle (level 2), they burn out. Without a well-ordered personal life (level 1), no role works. Roles beyond the learner depend on the person and their AI environment working effectively together at scope level 1.

---

## 5. Relationship to learner stages (PD.FORM.003)

The core material in Personal Development (LR) applies at scope level 1. Stage 4 is the standard completion outcome for LR. At stage 5, changing oneself is not enough. The combined gate in PD.FORM.089 and PD.FORM.093 requires at least one recent, verified change at scope level 2 or higher. Reorganizing one's AI environment provides evidence of a change at scope level 1 for the pair. The transition requires scope level 2 or higher. This is the minimum evidence that the action extends beyond the self. It does not establish mastery of all of level 2 or completion of its invariant document. Stage 5 can be an advanced completion outcome for LR. Readiness for Work Development (RR) and the actual start of RR are recorded separately.

| Learner stage (FORM.003) | What happens at scope level 1 | Relationship to scope level 2 or higher |
|-----------------------------|------------------------------|---------------------|
| 1. Sporadic | Chaos, with no system in place. | — |
| 2. Practitioner | First methods, first development slots, and building blocks for the Personal Charter. | — |
| 3. Systematic | All methods work and the rhythm is part of daily life. Personal Charter v0.1 → v1.0. | — |
| 4. Disciplined | Scope level 1 is stable. Using the Personal Charter for at least 6 months can support a finding that the local Lifework pattern is mature, but it is not a requirement for awarding the stage. Standard LR completion outcome. | An outline of scope level 2: conversations with close contacts, not a formal document. |
| 5. Proactive | Scope level 1 is stable, and the learner has made a verified change at scope level 2 or higher. Advanced LR completion outcome. | Meeting the minimum gate does not establish mastery of all of scope level 2. Confirm readiness for RR and record the start separately. |

---

## 6. Principles for moving through scope levels

> The conditions in this section govern how a person assembles their own Lifework pack using PD.METHOD.018. They do not govern transitions between learner stages or add conditions to PD.FORM.089 or PD.FORM.093.

| Principle | Description |
|---------|------------|
| **Moving up requires a trial period** | The document at the lower level must be in use for a set period. Allow 6 months for each of these transitions: from the Personal Charter to work on the Iron Human Charter at scope level 1, from working under the Iron Human Charter to scope level 2, and from scope level 2 to scope level 3. Allow 1 year each for 3 → 4 and 4 → 5, and 3 years for 5 → 6 (§6.1). Entry to level 1 requires at least 3 months of practice. During each period, check specific decisions against the lower-level invariants. |
| **The document captures an established pattern** | Live that way first, then document it. Without an established pattern at that level, the document describes an imagined way of life. |
| **A breakdown above points to a gap below** | You cannot lead a community without a reputation, and your reputation suffers if your personal life is not in order. When something breaks, look for the gap at a lower level. |
| **Minimum complete pack for level N** | The pack contains the invariant documents for levels 1 through N. At level 2 and above, it also contains the Iron Human Charter. Level 4 without a Personal Charter is a house of cards. |
| **Each level requires a shift in perspective** | Working with an AI environment requires keeping the pilot role (Mission). In Kegan's terms, level 2 requires seeing yourself through the eyes of those close to you, level 3 through a client's eyes, and level 6 through a descendant's eyes. Moving up means changing how you hold a perspective, not just writing a new document. |
| **A Lifework that outlasts its founder has its document at level 6** | A person has a Lifework from the start, and it can change (see section 9 of *Systemic Self-Development*). The term “Lifework” applies at any level. The Lifework Constitution (level 6) sets down what must outlast the founder, pass to successors, and belong to the community. |
| **Documents last longer at higher levels** | Personal Charter and Iron Human Charter: one quarter. Family Way of Life: one year. Professional Position: one year. Field Manifesto: 2–3 years. Mission: 5–10 years. Lifework Constitution: 10–30 years. |
| **Moving up has an ethical basis** | Expanding the circle of moral concern (Singer's expanding circle) reflects maturity, not ambition. You can stop at any level if you have done the work honestly. |

### 6.1. Scope-Level Framework: structure, entry and advancement conditions, and pack contents

> On 16 December 2026, the pack author decided to move this framework from the previous description of PD.METHOD.018. The framework describes the levels, not the steps of the method. These conditions neither award nor lower a learner stage. Only PD.FORM.089 and PD.FORM.093 confirm the stage.

**Level structure.** For each scope level, specify the size of the scope (how many people or systems, using Dunbar's group sizes for levels 2–4), the attention object, the invariant, the main document, its audience, its review cycle, and the conditions for entry or advancement. At scope level 1, the main document depends on the acting system: the person alone or the person and their AI environment together.

**Entry and advancement conditions.**

| Transition | Condition |
|---|---|
| Entry to 1 | The person keeps up one practice for at least 3 months (time accounting, a daily development slot, or a weekly session) and can name at least three decisions they made because of it. |
| Within scope level 1, from the Personal Charter to the Iron Human Charter | The person uses the Personal Charter for at least 6 months and checks decisions from that period against its invariants, including what to decline, what to choose, and what to prioritize. They work regularly with the AI environment rather than using AI only occasionally. |
| From scope level 1 with the Iron Human Charter to scope level 2 | The person uses the Iron Human Charter for at least 6 months and checks decisions about working with the AI environment against its invariants. These decisions cover resources, rules for assistants, and what to delegate. They have an actual inner circle: at least one person with whom they share their life over the long term. |
| 2 → 3 | The Family Way of Life is in use for at least 6 months. The person has an actual professional circle: around 15 or more people they work with regularly, including team members, clients, and colleagues. The Professional Position grows out of practice, not ambition. |
| 3 → 4 | The Professional Position guides work for at least 1 year. An actual community exists around the field: about 150 or more people share the framework. An established way of working can be described as a school of practice or a distinct field. |
| 4 → 5 | The Field Manifesto guides work for at least 1 year. The community is stable and has successors. Its activity extends beyond the community into areas such as media, legislation, or culture. |
| 5 → 6 | The Mission guides work for at least 3 years. The activity continues through changes in life stage. The need for a handover is clear: there are successors and an organizational setup that does not depend on one person. |

**Sign of imitation at any transition:** The person cannot name specific decisions they made while the lower-level document was in use and checked against its invariants. Moving up is premature. Return to the lower level and spend more time living by the document.

**Pack contents and review cycles.** See [lifework-templates](../../04-work-products/lifework-templates/README.md) for templates.

| Scope level and acting system | Main document | Optional documents | Review cycle |
|---|---|---|---|
| 1. Self | Personal Charter: rhythm, methods, resource invariants, and what I do not take on | — | Quarterly |
| 1. Iron Human (1A) | Iron Human Charter: assistants and their rules, memory and knowledge, tools, AI budget, what I decide myself, and what I delegate to the environment | — | Quarterly |
| 2. Inner circle | Family Way of Life: what we rule out, how we make decisions, how we budget attention, and what we promise each other | Family Goals Map; an account of my Lifework for those close to me | Yearly |
| 3. Outer circle | Professional Position: who I am professionally, what I offer, my niche, my standards, and what I do not do | Personal strategy; price list; contact map | Yearly |
| 4. Community | Field Manifesto: what we do together, who belongs, and the rules for joining and leaving | Community Charter; community program | Every 2–3 years |
| 5. Society | Mission: a public one-page statement of what I change in society and what standard I uphold | Books, open letters, talks | Every 5–10 years |
| 6. Humanity and future generations | Lifework Constitution: non-negotiable principles, signs of failure, and succession rules | Lifework Defense (when competing with AI providers); Ecosystem Charter (when the work reaches organizational scale or beyond) | Every 10–30 years |

Add optional documents only when the situation calls for them. The minimum complete pack for level N contains the main documents for levels 1 through N. From level 2 onward, it also contains the Iron Human Charter. When the pack contains three or more documents, keep a list that records each document's audience, review cycle, and links to other documents.

**Adaptation of the guide.** The *Systemic Self-Development* guide describes personal caliber in terms of the scope of one's own life or the life of a family, team, community, society, or humanity. It treats family and team as one level. The pack framework uses Dunbar's group sizes to distinguish the inner circle (up to 15 people) from the outer circle (up to 150). It also describes the Iron Human as an acting system at scope level 1. The pack author adopted this adaptation on 16 December 2026. It is not part of the guide itself.

---

## 7. Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Skipping a level** | Trying to write a Lifework Constitution at scope levels 1–3 without going through the intervening levels. | The person claims a scope they do not yet have. The document is for show and does not guide decisions. |
| **Claiming a role without the necessary scope** | Saying “I am a professional” without a well-ordered personal life (level 1) or a functioning inner circle (level 2). | Burnout, identity crisis, and a disruptive return to lower levels. |
| **Expanding scope without developing the role** | Leading a community of 500 or more without the corresponding role mastery, for example as a skilled professional rather than as a researcher. | The person reproduces other people's frameworks without contributing to the development of the domain. |
| **Getting locked into one definition of the Lifework** | Refusing to rethink the Lifework at a new life stage because “it is already written into the constitution.” | A crisis and a growing gap between the person's life and the documented framework. |
| **Having no successors at level 6** | The Lifework Constitution exists, but the bus factor is 1. | The Lifework falls apart when the founder can no longer lead it. |

---

## 8. Sources and evidence

| Source | Contribution to the formalization | Strength of evidence |
|----------|------------------------|----------------------|
| **Robin Dunbar — social brain hypothesis** (1992–2020) | Numerical thresholds for scope levels 2–4: approximately 5, 15, 50, 150, 500, and 1,500 | Strong (neurobiology and cross-cultural validation) |
| **Pack author's decision of 9 November 2026; Development Ecosystem Charter** | Establishes the Iron Human as a distinct system that can develop and has its own characteristics | No external validation (the pack author's position) |
| **Peter Singer — expanding circle of moral concern** (1981) | Ethical framework for expanding scope | Moderate (philosophical theory with updates from effective altruism) |
| **Urie Bronfenbrenner — bioecological systems theory** (1979) | How the system levels nest | Strong (developmental psychology) |
| **Robert Kegan — orders of mind** (1982) | Explains advancement as a shift in perspective | Moderate (constructive-developmental psychology) |

For a full review of the supporting methods, see [PD.SOTA.005 Lifework Design Methods Across Scope Levels](../../06-sota/PD.SOTA.005-lifework-design-methods.md).

---

## 9. Applications

| Where it applies | How it applies |
|------------------|------------------|
| **PD.METHOD.018 Composing a Scope-Level Document** | This framework specifies the levels, entry and advancement conditions, and pack contents (§2, §6.1) that a person uses to compose a document for their scope level. |
| **PD.FORM.087 Creator Role Trajectory Model** | Adds a column that gives the minimum required scope level for each role. |
| **PD.FORM.001 Development Programs** | Personal Development → scope level 1 (the person and the person–AI environment pair); Partnership Development (does not exist) → level 2; Work Development → level 3; Research Development (IR) → level 4; Educator Program (does not exist) → levels 5–6. |
| **Creator self-diagnostics** ([PD.METHOD.016 Self-Observation in the Moment](../../03-methods/PD.METHOD.016-self-diagnostics.md)) | Identify the current scope level as part of diagnosing the bottleneck. |
| **[Strategizing (PD.METHOD.008)](../../03-methods/PD.METHOD.008-strategizing.md)** | Dissatisfactions at different scope levels call for different strategies: personal methods at levels 1 (both acting systems) and 2, organizational methods at levels 3–4, and societal or long-term methods at levels 5–6. |

---

> 16 December 2026 — Added §6.1, “Scope-Level Framework.” Moved the level structure, entry and advancement conditions, sign of imitation, pack contents, and review cycles from PD.METHOD.018. The entry conditions now include 3 months of practice for level 1. Aligned the thresholds in §6, replaced the rule that Lifework in the strong sense begins at levels 4–5 with the guide's framing, and documented how the framework adapts the guide.

> 22 December 2026 — At the pilot's direction, the scope recording format was aligned with the rule of 20–21 November 2026. Both six-month requirements for work on and under the Iron Human Charter remained in place, as did the separate stage 5 requirement for evidence of a change at scope level 2 or higher.

