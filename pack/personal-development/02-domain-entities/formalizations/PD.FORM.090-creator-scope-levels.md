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
summary: Six creator activity scales, from the self to humanity and future generations.
  At scope 1, either the person or the person and their AI environment (the Iron Human,
  labeled 1A) carries out the activity. The activity scales specialize the system
  scales (PD.FORM.027) for situations in which the creator acts and connect them to
  the Creator Role Trajectory Model (PD.FORM.087). The structural framework has an
  empirical basis and does not depend on any one person's biography. It covers the
  number of scales, Dunbar's group sizes, and Bronfenbrenner's nested systems. The
  mapping from each scale to an invariant Lifework document comes from the pack author's
  own set of documents and requires external validation (PD.METHOD.018).
type: domain-entity
updated: 2026-12-22
valid_from: 2026-11-09
---

# Formalization: Creator Activity Scales

> Until 31 December 2026, these were called "Creator Activity Scope Levels." The numbers, codes, and `scope_level` field remain unchanged.

## 1. Definition

An **activity scale** is the size of the system in which a creator acts and for which they take responsibility. The growth trajectory spans six scales, from the person to humanity and future generations. At scope 1, assess the activity of either the person alone or the person and their AI environment together. Each scale specifies its audience, scope size, documents, and conditions for moving up. At scope 1, each of the two has a different document.

Activity scales are NOT:
- The full set of 10 system scales (PD.FORM.027). Activity scales start at the agent and extend to the anthroposphere. In this formalization, physical scales (substances, cyber-physical systems, organisms) and cosmic scales (the universe, the metaverse) are outside the scope of the creator's activity.
- Life stages (childhood → old age). Scale depends on how deeply the person has established a way of life at that scale, not on age.
- Learner stages (PD.FORM.003). A learner at any given stage can work at different activity scales.
- The Creator Role Trajectory Model (PD.FORM.087). Roles describe how intelligence operates. Scales describe what the activity encompasses. These are independent axes.
- The six scales at which the ecosystem observes development (individual, team, organization, community, society, civilization). Those scales describe what the ecosystem observes, not the scope of a single creator's activity. The approximate mapping is individual ≈ scope 1 (the person or the Iron Human), team ≈ 2–3, community = 4, society ≈ 5–6.

---

## 2. Activity scales

| Activity scale | Who acts or where the activity takes place | Scope size (Dunbar 1992) | Object of attention | Invariant document |
|---|---------|------------------------------|----------------------------|------------------------|
| 1 | **Self** | 1 | Body, time, resources, methods, memes, rhythm | Personal Charter |
| 1 | **Iron Human (1A)** | 1 person | AI environment (assistants, models, knowledge available to them, memory, tools, interaction rules), its budget (money for models and services), and how the person and the environment work together | Iron Human Charter |
| 2 | **Inner Circle** | 1–15 | Family, partner, children, parents: who supports me over the long term | Family Way of Life ([PD.WP.057](../../04-work-products/PD.WP.057-family-way-of-life.md)) |
| 3 | **Outer Circle** | 15–150 | Team, colleagues, clients, friends: who I work with professionally | Professional Position |
| 4 | **Community** | 150–1,500 | A community of like-minded people, a professional movement, or a school of practice | Movement Manifesto |
| 5 | **Society** | Millions to tens of millions | Country, culture, generation of contemporaries | Mission |
| 6 | **Humanity and Future Generations** | Billions plus descendants | Civilization and the generations that come after me | Lifework Constitution |

---

## 3. Relationship to system scales (PD.FORM.027)

Creator activity scales specialize the system scales (PD.FORM.027) for situations in which creators act. Not all system scales are objects of a creator's activity. Physical scales (1–3) and cosmic scales (9–10) are outside the scope of this formalization.

| Activity scale and who acts (FORM.090) | System scale (FORM.027) | Comment |
|---------------------------|------------------------------|-------------|
| 1. Self | 4. Agent | Direct match |
| 1. Iron Human (1A) | 4. Agent | The person and their AI environment form a supersystem that includes the self. |
| 2. Inner Circle | Between 4 (Agent) and 5 (Organization) | The family is a **micro-organization** (Bronfenbrenner's microsystem). FORM.090 treats it as a separate scale; FORM.027 does not. |
| 3. Outer Circle | 5. Organization | A team, project, or department operates at the organizational scale. |
| 4. Community | 6. Community | Direct match |
| 5. Society | 7. Society | Direct match |
| 6. Humanity and Future Generations | 8. Anthroposphere | Direct match, with an added time dimension: future generations. |

> **Recording scope and who acts (clarified on 21 November 2026 and recorded on 22 December 2026).** The scope field (`scope_level`) contains an integer from 1 to 6. At scope 1, record separately who acts. For the self, it is the person. For the Iron Human, it is the person and their AI environment together. The label "1A" identifies this pair at scope 1. In the Lifework method, templates, and documents, "1A" also identifies documents for the pair.

**Iron Human at scope 1.** The person and their personal AI environment act together. The self is part of this system, and the pair has its own characteristics and indicators. For example, a change in sleep habits applies to the person. A change in the rules for dividing work between the person and their assistants applies to the pair. Both have scope 1. In FORM.027, the pair belongs to the Agent system scale (scale 4).

Dunbar and Bronfenbrenner provide grounds for treating the inner circle as a separate scale. Dunbar identifies a cognitive limit of 5–15 close ties that differ in kind from other relationships. Bronfenbrenner distinguishes the microsystem from the mesosystem as the person's primary environment of influence.

---

## 4. Relationship to the Creator Role Trajectory Model (PD.FORM.087)

Activity scale and role mastery are independent axes. Each role requires a **minimum activity scale**. Below that scale, the person performs the role inconsistently or only goes through the motions.

| Role (FORM.087) | How intelligence operates | Minimum scope and who must act |
|-----------------|---------------------------|----------------------------------------|
| Learner | Applies methods and builds habits in their own life. | 1 (Self) |
| Intellectual | Thinks rigorously and views the world as a system. Needs a partner to check their thinking. | 1 (the person and the Iron Human) + 2 (inner circle) |
| Professional | Uses state-of-the-art methods in the domain and works productively in their environment. Needs a team and clients. | 1 (the person and the Iron Human) + 2 + 3 (outer circle) |
| Researcher | Creates new theories. Needs a community to challenge and peer-review their work. | 1 (the person and the Iron Human) + 2 + 3 + 4 (community) |
| Enlightener | Drives change at the scale of civilization. Needs society and future generations. | 1 (the person and the Iron Human) + 2 + 3 + 4 + 5 + 6 |

**Principle:** The Creator Role Trajectory Model is not linear (PD.FORM.087, §1), but a person cannot skip activity scales. A person can take on the professional role right away, but without a stable inner circle (scale 2), they burn out. Without an orderly personal life (scale 1), no role works. Roles beyond learner rely on a functioning partnership between the person and their AI environment at scope 1.

---

## 5. Relationship to learner stages (PD.FORM.003)

The core material in Personal Development (LR) applies at activity scale 1. Stage 4 is the standard completion outcome for LR. At stage 5, changing oneself is not enough: the combined gate in PD.FORM.089/.093 requires at least one recent, verified change at activity scale 2 or higher. Reorganizing one's own AI environment provides evidence of a scope 1 change for the pair. The transition requires scope 2 or higher. This is the minimum evidence that the action extends beyond the self. It does not show mastery of the whole of scale 2 or completion of its invariant document. Stage 5 can serve as an advanced completion outcome for LR. Readiness for Work Development (RR) and the actual start of RR are recorded separately.

| Learner stage (FORM.003) | What happens at scale 1 | Relationship to scale 2+ |
|-----------------------------|------------------------------|---------------------|
| 1. Sporadic | Chaos, no system | — |
| 2. Practitioner | First methods, first development slots, and building blocks for the Personal Charter. | — |
| 3. Systematic | All methods work, and the rhythm is part of daily life. Personal Charter v0.1 → v1.0. | — |
| 4. Disciplined | Scale 1 is stable. Using the Personal Charter for ≥6 months can provide supporting evidence that the local Lifework pattern is mature, but it is not a condition for awarding this stage. This is the standard LR outcome. | An outline of scale 2: conversations with close contacts, not a formal document. |
| 5. Proactive | Scale 1 is stable, and the person has made a verified change at scope ≥2. This is the advanced LR outcome. | Meeting the minimum gate does not show mastery of the whole of scale 2. Confirm readiness for RR and record the start separately. |

---

## 6. Principles for moving through activity scales

> These conditions govern how a person assembles their own Lifework document set under PD.METHOD.018. They do not govern transitions between learner stages or add conditions to PD.FORM.089/.093.

| Principle | Meaning |
|---------|------------|
| **Moving up requires a trial period** | The person uses the document at the lower scale for a set period: 6 months each before moving from the Personal Charter to work on the Iron Human Charter at scope 1, from using the Iron Human Charter to scope 2, and from scope 2 to scope 3; 1 year each for 3 → 4 and 4 → 5; and 3 years for 5 → 6 (§6.1). Entering scale 1 requires at least 3 months of practice. During the trial period, the person checks concrete decisions against the invariants of the lower scale. |
| **The document captures an established pattern** | Live that way first, then write it down. Without a real pattern at that scale, the document describes a fiction. |
| **A breakdown above points to a gap below** | A person cannot lead a community without a reputation. That reputation breaks down if their personal life is not in order. If something is failing, look for the gap at a lower scale. |
| **Minimum complete document set for scale N** | The set contains the invariant documents for scales 1 through N. At scale 2 and above, it also contains the Iron Human Charter. Scale 4 without a Personal Charter is a house of cards. |
| **Each scale requires a shift in perspective** | Working with an AI environment requires the person to stay in charge and keep the Mission in view. In Kegan's terms, scale 2 requires seeing yourself through the eyes of those close to you, scale 3 through the eyes of a client, and scale 6 through the eyes of a descendant. Moving up takes both a new document and a different way of holding a perspective. |
| **The document for lifework that outlives its founder belongs at scale 6** | A person has a lifework from the start, and it can change (Systemic Self-Development guide, section 9). The term "lifework" applies at any scale. The Lifework Constitution (scale 6) sets out what must outlive the founder, pass to successors, and belong to the community. |
| **A document's lifespan grows with scale** | Personal Charter and Iron Human Charter: one quarter. Family Way of Life: one year. Professional Position: one year. Movement Manifesto: 2–3 years. Mission: 5–10 years. Lifework Constitution: 10–30 years. |
| **Ethical framework for moving up** | Expanding the circle of moral concern (Singer's expanding circle) is a sign of maturity, not ambition. A person can stop at any scale, provided they do the work honestly. |

### 6.1. Activity scale framework: structure, conditions for entry and advancement, and document set contents

> On 16 December 2026, the pack author moved this material from the previous description of PD.METHOD.018. The activity scale framework describes the scales; it does not prescribe steps in the method. Its conditions neither assign nor lower a learner stage. Only PD.FORM.089 and PD.FORM.093 establish the stage.

**Structure of a scale.** For each activity scale, specify the scope size (how many people or systems, using Dunbar's figures for scales 2–4), object of attention, invariant, main document, audience, review cycle, and condition for entry or advancement. At scope 1, the main document depends on who acts: the person alone or the person and their AI environment together.

**Conditions for entry and advancement.**

| Transition | Condition |
|---|---|
| Entry into scale 1 | The person maintains one practice for at least 3 months (Time Accounting, a daily development slot, or a weekly session) and can name at least three decisions that the practice informed. |
| Scope 1, from the Personal Charter to the Iron Human Charter | The person uses the Personal Charter for at least 6 months and checks decisions against its invariants during that time: what to decline, what to choose, and what to prioritize. The person works with their AI environment regularly rather than using AI only occasionally. |
| From scope 1 with the Iron Human Charter to scope 2 | The person uses the Iron Human Charter for at least 6 months and checks decisions about the AI environment against its invariants: the budget, rules for assistants, and what to delegate. The person has a real inner circle: at least one person with whom they share their life over the long term. |
| 2 → 3 | The person uses the Family Way of Life for at least 6 months. They have a real professional circle: about 15 or more people, including team members, clients, and colleagues, with whom they work regularly. Their professional position grows out of practice, not ambition. |
| 3 → 4 | The person uses the Professional Position for at least 1 year. A real community forms around the movement, with about 150 or more people who share its framework. A working style emerges that can be described as a school of practice or a movement. |
| 4 → 5 | The community uses the Movement Manifesto for at least 1 year. The community is stable, has successors, and acts beyond its own boundaries through media, legislation, or culture. |
| 5 → 6 | The Mission guides activity for at least 3 years. The activity continues through changes in life stage. There is a need to pass it on, and there are successors and arrangements that allow the lifework to continue without depending on one person. |

**Warning sign of going through the motions (at any transition):** The person cannot name concrete decisions they checked against the invariants of the lower-scale document while using it. It is too early to move up. The person needs to return to the lower scale and spend more time putting it into practice.

**Document set contents and review cycles.** Templates: [lifework-templates](../../04-work-products/lifework-templates/README.md).

| Activity scale and who acts | Main document | Optional documents | Review cycle |
|---|---|---|---|
| 1. Self | Personal Charter: rhythm, methods, resource invariants, and what I do not do | — | Quarterly |
| 1. Iron Human (1A) | Iron Human Charter: assistants and their rules, memory and knowledge, tools, AI budget, what I decide myself, and what I delegate to the environment | — | Quarterly |
| 2. Inner Circle | Family Way of Life: what we rule out, how we decide, how we budget attention, and what we promise each other | Family Goal Map; an account of my lifework for those close to me | Yearly |
| 3. Outer Circle | Professional Position: who I am professionally, what I offer, my niche, my standards, and what I do not do | Personal Strategy; Price List; Contact Map | Yearly |
| 4. Community | Movement Manifesto: what we do together, who belongs, and rules for joining and leaving | Community Charter; Community Program | Every 2–3 years |
| 5. Society | Mission: a public one-page statement of what I change in society and what standard I uphold | Books, open letters, talks | Every 5–10 years |
| 6. Humanity and Future Generations | Lifework Constitution: non-negotiable principles, signs of failure, and succession rules | Lifework Defense (when competing with AI providers); Ecosystem Charter (at organizational scale or above) | Every 10–30 years |

Add optional documents only when the situation calls for them. The minimum complete document set for scale N contains the main documents for scales 1 through N. At scale 2 and above, it also contains the Iron Human Charter. Once the set has three or more documents, maintain a list that records their audiences, review cycles, and relationships to one another.

**Adaptation of the guide.** The Systemic Self-Development guide describes a person's caliber in terms of the scale of "their own life, the life of their family, team, community, society, or humanity." It treats family and team as one scale. The pack framework uses Dunbar's figures to distinguish the inner circle (up to 15 people) from the outer circle (up to 150). It also includes the Iron Human at scope 1. The pack author decided on this adaptation on 16 December 2026. It does not reproduce the guide's wording.

---

## 7. Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Skipping a scale** | Trying to write the Lifework Constitution while still working at scales 1–3, without going through the intermediate scales. | The document is for show. It claims a scale the person has not reached and does not guide decisions. |
| **Focusing on the role and ignoring the scale** | "I am a professional," without an orderly personal life (scale 1) or a functioning inner circle (scale 2). | Burnout, identity crisis, and a forced return to lower scales after a breakdown. |
| **Focusing on the scale and ignoring the role** | Operating at a large activity scale (leading a community of 500 or more) without the necessary role mastery, for example as a skilled professional rather than a researcher. | The person reproduces others' frameworks without contributing to the domain's development. |
| **Becoming tied to one formulation of the lifework** | Refusing to rethink the lifework at a new stage of life because "I already wrote it into the constitution." | Crisis and a gap between how the person lives and what the constitution says. |
| **Lack of successors at scale 6** | The person writes a Lifework Constitution, but the bus factor is 1. | The lifework falls apart if the founder can no longer continue. |

---

## 8. Sources and evidence

| Source | Contribution to the formalization | Strength of evidence |
|----------|------------------------|----------------------|
| **Robin Dunbar — social brain hypothesis** (1992–2020) | Quantitative thresholds for scales 2–4: ~5/15/50/150/500/1,500 | Strong (neurobiology, cross-cultural validation) |
| **Pack author's decision on 9 November 2026; Development Ecosystem Charter** | The Iron Human as a distinct system with its own characteristics that can be developed | No external validation (the pack author's position) |
| **Peter Singer — expanding circle of moral concern** (1981) | Ethical framework for expanding scope | Moderate (philosophical theory with updates from effective altruism) |
| **Urie Bronfenbrenner — bioecological systems theory** (1979) | How the scales nest within one another | Strong (developmental psychology) |
| **Robert Kegan — orders of mind** (1982) | How moving up involves a shift in perspective | Moderate (constructive-developmental psychology) |

For a full review of the supporting methods, see [PD.SOTA.005 Lifework Design Methods Across Activity Scales](../../06-sota/PD.SOTA.005-lifework-design-methods.md).

---

## 9. Application

| Where it applies | How it applies |
|------------------|------------------|
| **PD.METHOD.018 Composing an Activity-Scale Document** | The framework sets out the scales, the conditions for entry and advancement, and the document set contents (§2, §6.1). The person uses it to compose the document for their scale. |
| **PD.FORM.087 Creator Role Trajectory Model** | Add a "minimum activity scale" column to specify what each role requires. |
| **PD.FORM.001 Development Programs** | Personal Development → scope 1 (the person and the pair of person and AI environment); Partnership Development (does not exist) → scale 2; Work Development → scale 3; Research Development (IR) → scale 4; Enlightenment Program (does not exist) → scales 5–6. |
| **Creator self-diagnosis** ([PD.METHOD.016 Self-Observation in the Moment](../../03-methods/PD.METHOD.016-self-diagnostics.md)) | Identify the current activity scale as part of diagnosing the bottleneck. |
| **Strategizing** ([PD.METHOD.008](../../03-methods/PD.METHOD.008-strategizing.md)) | Dissatisfactions at different activity scales call for different strategies: personal methods at scales 1 (both the person alone and the pair) and 2, organizational methods at scales 3–4, and society-wide or long-term methods at scales 5–6. |

---

> 16 December 2026 — §6.1 now sets out the scale structure, conditions for entry and advancement, warning sign of going through the motions, document set contents, and review cycles. This material previously appeared in PD.METHOD.018. Entry into scale 1 now requires 3 months of practice, and the thresholds in §6 match those in §6.1. The guide replaces the rule that lifework in the strict sense begins at scale 4 or 5. The text records how the pack adapts the guide and awaits the pack author's confirmation.

> 22 December 2026 — At the pilot's direction, the way of recording scope was brought into line with the rule established on 20–21 November 2026. Both six-month conditions involving the Iron Human Charter remained in place, as did the separate stage 5 requirement for evidence of a change at scope 2 or higher.

