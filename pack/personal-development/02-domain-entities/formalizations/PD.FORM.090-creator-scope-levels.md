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
summary: Six scales of creator activity, from the self to humanity and future generations.
  At scope 1, the acting unit is either a person or the pair of a person and their
  AI environment (Iron Human, labeled 1A). This framework applies system scales (PD.FORM.027)
  to situations in which the creator acts and connects them to the Creator Role Trajectory
  Model (PD.FORM.087). The framework's structure—the number of scales, group sizes
  based on Dunbar, and the nesting of systems based on Bronfenbrenner—has an empirical
  basis and does not depend on one person's life story. The link between each scale
  and its invariant Lifework document comes from the pack author's materials. Its
  applicability still needs external validation (PD.METHOD.018).
type: domain-entity
updated: 2026-12-22
valid_from: 2026-11-09
---

# Formalization: Creator Activity Scales

> Until 31 December 2026, these were called "Creator Activity Scope Levels." The numbers, codes, and `scope_level` field stay the same.

## 1. Definition

**Activity scale** is the size of the system in which a creator acts and for which they take responsibility. The growth trajectory spans six scales, from the person to humanity and future generations. At scope 1, the activity under assessment is either the person's own or the joint activity of the person and their AI environment. Each scale has a defined audience, scope size, set of documents, and conditions for moving up. The two acting units at scope 1 have different documents.

Activity scales are NOT:
- The full set of 10 system scales (PD.FORM.027): activity scales start at the agent scale and extend up to the anthroposphere. In this formalization, physical systems (substances, cyber-physical systems, organisms) and cosmic systems (the universe and the metaverse) are not objects of the creator's activity.
- Life stages (childhood → old age): the scale depends on how deeply the person has established a way of living at that scale, not on their age.
- Learner stages (PD.FORM.003): a learner at any one stage can work at different activity scales.
- The Creator Role Trajectory Model (PD.FORM.087): roles describe how the intellect works, while scales describe what the activity covers. These are independent axes.
- The six scales at which the ecosystem observes development (individual, team, organization, community, society, civilization): these are observation scales, not the scope of one creator's activity. The approximate correspondence is individual ≈ scope 1 (either the person or the Iron Human), team ≈ 2–3, community = 4, and society ≈ 5–6.

---

## 2. Activity scales

| Activity scale | Acting unit or area of activity | Scope size (Dunbar 1992) | Object of attention | Invariant document |
|---|---------|------------------------------|----------------------------|------------------------|
| 1 | **Self** | 1 | Body, time, resources, methods, memes, rhythm | Personal Charter |
| 1 | **Iron Human (1A)** | 1 person | The AI environment (assistants, models, knowledge available to them, memory, tools, and interaction rules), its budget (money for models and services), and how the person and the environment work together | Iron Human Charter |
| 2 | **Inner Circle** | 1–15 | Family, partner, children, and parents—people I can rely on over the long term | Family Way of Life ([PD.WP.057](../../04-work-products/PD.WP.057-family-way-of-life.md)) |
| 3 | **Outer Circle** | 15–150 | Team, colleagues, clients, and friends—people I work with professionally | Professional Position |
| 4 | **Community** | 150–1,500 | A community of like-minded people, a professional movement, or a school of thought | Movement Manifesto |
| 5 | **Society** | Millions to tens of millions | Country, culture, and the generation living alongside me | Mission |
| 6 | **Humanity and Future Generations** | Billions plus descendants | Civilization and the generations that come after me | Lifework Constitution |

---

## 3. Relationship to system scales (PD.FORM.027)

Creator activity scales apply system scales (PD.FORM.027) to the context in which the creator acts. Not every system scale is an object of the creator's activity. Physical scales (1–3) and cosmic scales (9–10) fall outside the focus.

| Activity scale and acting unit (FORM.090) | System scale (FORM.027) | Comment |
|---------------------------|------------------------------|-------------|
| 1. Self | 4. Agent | Direct correspondence |
| 1. Iron Human (1A) | 4. Agent | The person and their AI environment form a supersystem for the self |
| 2. Inner circle | Between 4 (Agent) and 5 (Organization) | The family as a **micro-organization** (Bronfenbrenner's microsystem) is a separate scale in FORM.090 but not in FORM.027 |
| 3. Outer circle | 5. Organization | A team, project, or department operates at the organizational scale |
| 4. Community | 6. Community | Direct correspondence |
| 5. Society | 7. Society | Direct correspondence |
| 6. Humanity and future generations | 8. Anthroposphere | Direct correspondence, with an added time dimension: future generations |

> **Recording the scope and acting unit (clarified on 21 November 2026 and recorded on 22 December 2026).** The scope field (`scope_level`) contains an integer from 1 to 6. At scope 1, record the acting unit separately. For the self, the acting unit is the person. For the Iron Human, it is the person and their AI environment together. The label "1A" identifies this pair at scope 1. The method, templates, and Lifework pack documents use "1A" in the same way to identify the pair's documents.

**Iron Human at scope 1.** The person and their personal AI environment act together. The self is part of this system, and the pair has its own characteristics and indicators. For example, changing sleep habits concerns the person, while changing the rules for dividing work between the person and the assistants concerns the pair. The scope is 1 in both cases. In FORM.027, the pair belongs to the Agent system scale (scale 4).

Dunbar's and Bronfenbrenner's research supports treating the inner circle as a separate scale. Dunbar identifies a cognitive limit of 5–15 close ties that differ qualitatively from other relationships. Bronfenbrenner distinguishes the microsystem from the mesosystem as the person's primary environment of influence.

---

## 4. Relationship to the Creator Role Trajectory Model (PD.FORM.087)

Activity scale and role mastery are independent axes. Each role requires a **minimum activity scale**. Without it, the person performs the role erratically or only goes through the motions.

| Role (FORM.087) | How the intellect works | Minimum scope and required acting units |
|-----------------|---------------------------|----------------------------------------|
| Learner | Applies methods and builds habits in their own life | 1 (self) |
| Intellectual | Thinks rigorously and views the world as a system. Needs a partner to cross-check their thinking | 1 (person and Iron Human) + 2 (inner circle) |
| Professional | Uses the state of the art in the domain and works productively in their environment. Needs a team and clients | 1 (person and Iron Human) + 2 + 3 (outer circle) |
| Researcher | Creates new theories. Needs a community to challenge the work and provide peer review | 1 (person and Iron Human) + 2 + 3 + 4 (community) |
| Public Educator | Drives change at the scale of civilization. Needs to reach society and future generations | 1 (person and Iron Human) + 2 + 3 + 4 + 5 + 6 |

**Principle:** the Creator Role Trajectory Model is not linear (PD.FORM.087, §1), but a person cannot skip activity scales. A person can take on the professional role right away, but without a stable inner circle (scale 2), the professional burns out. Without order in one's own life (scale 1), no role works. Roles beyond learner rely on a person and their AI environment working together at scope 1.

---

## 5. Relationship to learner stages (PD.FORM.003)

The core material of Personal Development (LR) applies at activity scale 1. Stage 4 is the baseline outcome for completing LR. To reach stage 5, changing oneself is not enough. The composite gate in PD.FORM.089 and PD.FORM.093 requires at least one recent, verified change at activity scale 2 or higher. Restructuring one's own AI environment provides evidence of change in the pair at scope 1. The transition requires scope 2 or higher. This is the minimum evidence that the person's action extends beyond the self. It does not show that the person has mastered all of scale 2 or completed its invariant document. Stage 5 can mark advanced completion of LR. Readiness for Work Development (RR) and the actual start of RR are recorded separately.

| Learner stage (FORM.003) | What happens at scale 1 | Relationship to scale 2+ |
|-----------------------------|------------------------------|---------------------|
| 1. Sporadic | Chaos; no system | — |
| 2. Practitioner | First methods, first development slots, and the building blocks of a personal charter | — |
| 3. Systematic | All methods work and the rhythm is part of daily life. Personal charter v0.1 → v1.0 | — |
| 4. Disciplined | Scale 1 is stable. A personal charter that works for ≥6 months can support a claim that the local Lifework pattern is mature, but it is not a condition for awarding the stage. Baseline LR outcome | An outline of scale 2 (conversations with loved ones, not a formal document) |
| 5. Proactive | Scale 1 is stable, and the person has made a verified change at scope ≥2. Advanced LR outcome | Meeting the minimum gate does not mean the person has mastered all of scale 2. Readiness for RR is verified, and the start is documented separately |

---

## 6. Principles for moving up activity scales

> The conditions in this section govern the assembly of a local Lifework pack under PD.METHOD.018. They do not govern transitions between learner stages or add conditions to PD.FORM.089 or PD.FORM.093.

| Principle | Meaning |
|---------|------------|
| **Moving up requires a trial period** | The lower-scale document must guide activity for the required period: 6 months for each transition from the personal charter to work on the Iron Human Charter at scope 1, from work under the Iron Human Charter to scope 2, and from scope 2 to scope 3; 1 year each for 3 → 4 and 4 → 5; and 3 years for 5 → 6 (§6.1). Entering scale 1 requires at least 3 months of practice. During each period, the person checks concrete decisions against the lower scale's invariants. |
| **The document captures an established pattern** | Live that way first, then write it down. Without a real pattern at that scale, the document describes a fantasy. |
| **A breakdown above points to a gap below** | A person cannot lead a community without a reputation, and that reputation suffers when their own life is in disarray. When something starts to break, look for the gap at a lower scale. |
| **Minimum complete pack at scale N** | The pack keeps the invariant documents for scales 1 through N. At scale 2 or higher, it also includes the Iron Human Charter. Scale 4 without a personal charter is a house of cards. |
| **Each scale requires a shift in perspective** | Working with an AI environment requires the person to stay in charge (Mission). In Kegan's terms, scale 2 requires seeing yourself through the eyes of someone close to you, scale 3 through a client's eyes, and scale 6 through a descendant's eyes. The shift is not just a new document; it is a different way of holding a perspective. |
| **A lifework that outlasts its founder needs a scale 6 document** | A person has a lifework from the start, and it can change (section 9 of the *Systemic Self-Development* guide). The term "lifework" applies at any scale. The Lifework Constitution (scale 6) sets out what must outlast the founder, continue under successors, and belong to the community. |
| **Document lifespan grows with scale** | Personal Charter and Iron Human Charter: one quarter. Family Way of Life: 1 year. Professional Position: 1 year. Movement Manifesto: 2–3 years. Mission: 5–10 years. Lifework Constitution: 10–30 years. |
| **Ethical framework for moving up** | Expanding the circle of moral concern (Singer's expanding circle) is a sign of maturity, not ambition. A person can stop at any scale where they have done the work honestly. |

### 6.1. Activity scale framework: structure, entry and progression conditions, and pack contents

> On 16 December 2026, the pack author decided to move this framework from the previous description of PD.METHOD.018 because it describes the scales rather than the steps of the method. These conditions neither award nor lower a learner stage. Only PD.FORM.089 and PD.FORM.093 confirm the stage.

**Scale structure.** For each activity scale, describe the scope size (the number of people or systems, based on Dunbar for scales 2–4), the object of attention, the invariant, the main document, its audience, the review cycle, and the condition for entering or moving up. At scope 1, the main document depends on the acting unit: the person alone or the person and their AI environment together.

**Conditions for entering and moving up.**

| Transition | Condition |
|---|---|
| Entering scale 1 | The person keeps up one practice for at least 3 months, such as time accounting, a daily development slot, or a weekly session. They can name at least three decisions they made because of it. |
| Scope 1: from the personal charter to the Iron Human Charter | The personal charter guides activity for at least 6 months. The person checks decisions against its invariants during that time: what to decline, what to choose, and what to prioritize. The person works with the AI environment regularly rather than using AI occasionally. |
| From scope 1 with an Iron Human Charter to scope 2 | The Iron Human Charter guides activity for at least 6 months. The person checks decisions about working with the AI environment against its invariants, including what to spend, what rules the assistants follow, and what to delegate. The person has a real inner circle: at least one person with whom they share their life over the long term. |
| 2 → 3 | The Family Way of Life guides activity for at least 6 months. The person has a real professional circle of about 15 people or more, including team members, clients, and colleagues with whom they work regularly. Their position grows out of practice, not ambition. |
| 3 → 4 | The professional position guides activity for at least 1 year. A real community of about 150 people or more shares the movement's framework. A way of working has emerged that the person can describe as a school of thought or movement. |
| 4 → 5 | The movement manifesto guides activity for at least 1 year. The community is stable and has successors. Its activity extends beyond the community into areas such as media, legislation, or culture. |
| 5 → 6 | The mission guides activity for at least 3 years. The activity continues across changes in life stage. It needs to be handed on: successors are in place, and the lifework no longer depends on one person. |

**Sign that the transition is only on paper (at any scale):** the person cannot name concrete decisions from the period in which they used the lower-scale document that they checked against its invariants. Moving up is premature. Return to the lower scale and spend more time practicing at it.

**Pack contents and review cycles.** See [lifework-templates](../../04-work-products/lifework-templates/README.md) for templates.

| Activity scale and acting unit | Main document | Optional documents | Review cycle |
|---|---|---|---|
| 1. Self | Personal Charter: rhythm, methods, fixed resource commitments, and what I do not take on | — | Quarterly |
| 1. Iron Human (1A) | Iron Human Charter: assistants and their rules, memory and knowledge, tools, the AI budget, and what I decide myself versus what I delegate to the environment | — | Quarterly |
| 2. Inner circle | Family Way of Life: what we rule out, how we make decisions, how we budget attention, and what we promise one another | Family Goals Map; a description of my lifework for loved ones | 1 year |
| 3. Outer circle | Professional Position: who I am professionally, what I offer, my niche, my standards, and what I do not do | Personal Strategy; price list; Contact Map | 1 year |
| 4. Community | Movement Manifesto: what we do together, who belongs, and the rules for joining and leaving | Community Charter; Community Program | 2–3 years |
| 5. Society | Mission: a public, one-page statement of what I change in society and what standard I uphold | Books, open letters, talks | 5–10 years |
| 6. Humanity and future generations | Lifework Constitution: nonnegotiable principles, signs of failure, and succession rules | Lifework Defense (when competing with AI providers); Ecosystem Charter (at organizational scale or higher) | 10–30 years |

Add optional documents only when the situation calls for them. A minimum complete pack at scale N keeps the main documents for scales 1 through N. From scale 2 onward, the pack also includes the Iron Human Charter. Once the pack contains at least three documents, the person keeps a list that records each document's audience, review cycle, and links to the other documents.

**Adaptation of the guide.** The *Systemic Self-Development* guide describes personal caliber at the scales of "one's own life, the life of one's family or team, the community, society, or humanity." It puts family and team at the same scale. This pack uses Dunbar's work to distinguish the inner circle (up to 15 people) from the outer circle (up to 150). It also describes the Iron Human as an acting unit at scope 1. The pack author adopted this adaptation on 16 December 2026. It is not part of the guide itself.

---

## 7. Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Skipping a scale** | The person tries to write a Lifework Constitution while operating at scales 1–3, without working through the intermediate scales | The person claims a scope they do not have. The document is for show and does not guide decisions. |
| **Focusing on the role and ignoring scale** | "I am a professional," despite disorder in one's own life (scale 1) and an inner circle that does not function well (scale 2) | Burnout, an identity crisis, and a forced return to lower scales |
| **Focusing on scale and ignoring the role** | The person leads a community of 500 or more but still operates as a skilled practitioner rather than as a researcher | The person reproduces other people's frameworks and does not advance the domain. |
| **Getting stuck on one definition of the lifework** | The person refuses to rethink the lifework when their life stage changes because "it is already in the constitution" | A crisis and a gap between the person's life and the written framework |
| **No successors at scale 6** | The person has written a Lifework Constitution, but the bus factor is 1 | The lifework falls apart if the founder can no longer lead it. |

---

## 8. Sources and evidence

| Source | Contribution to the formalization | Strength of evidence |
|----------|------------------------|----------------------|
| **Robin Dunbar — social brain hypothesis** (1992–2020) | Quantitative thresholds for scales 2–4: approximately 5, 15, 50, 150, 500, and 1,500 | Strong (neurobiology, cross-cultural validation) |
| **The pack author's decision on 9 November 2026; Development Ecosystem Charter** | Treats the Iron Human as a distinct system that can develop and has its own characteristics | No external validation (the pack author's position) |
| **Peter Singer — expanding circle of moral concern** (1981) | Ethical framework for expanding scope | Moderate (philosophical theory with updates from effective altruism) |
| **Urie Bronfenbrenner — bioecological systems theory** (1979) | How systems nest across scales | Strong (developmental psychology) |
| **Robert Kegan — orders of mind** (1982) | Explains moving up as a shift in perspective | Moderate (constructive-developmental psychology) |

For a full review of the supporting methods, see [PD.SOTA.005 Lifework Design Methods Across Scope Levels](../../06-sota/PD.SOTA.005-lifework-design-methods.md).

---

## 9. Application

| Where it applies | How it applies |
|------------------|------------------|
| **PD.METHOD.018 Composing a Scope-Level Document** | Defines the scales, the conditions for entering and moving up, and the pack contents (§2, §6.1). The person uses these to compose the document for their current scale. |
| **PD.FORM.087 Creator Role Trajectory Model** | Adds a "minimum activity scale" column for each role. |
| **PD.FORM.001 Development Programs** | Personal Development (LR) → scope 1 (the person and the pair of a person and their AI environment); Partner Development (does not exist) → scale 2; Work Development (RR) → scale 3; Research Development (IR) → scale 4; Public Education Program (does not exist) → scales 5–6. |
| **Creator self-diagnosis** ([PD.METHOD.016](../../03-methods/PD.METHOD.016-self-diagnostics.md)) | Identifies the current activity scale as part of diagnosing the bottleneck. |
| **Strategizing** ([PD.METHOD.008](../../03-methods/PD.METHOD.008-strategizing.md)) | Dissatisfactions at different scales call for different strategies: personal methods at scales 1 (both acting units) and 2, organizational methods at scales 3–4, and societal or long-term methods at scales 5–6. |

---

> 16 December 2026 — The pack author added §6.1, "Activity scale framework," and aligned the thresholds in §6. The new entry condition for scale 1 was 3 months of practice. The pack author also recorded the adaptation of the guide and replaced the rule that lifework in the strict sense starts at scales 4–5.

> 22 December 2026 — The pack updated how it records scope to follow the rule set on 20–21 November 2026. It kept both six-month conditions for work with the Iron Human Charter and the separate requirement for evidence of a change at scope 2 or higher for stage 5.

