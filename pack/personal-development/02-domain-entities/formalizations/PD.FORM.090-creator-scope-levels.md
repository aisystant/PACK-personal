---
created: 2026-04-25
epistemic_stage: formed
evidence_base: empirical-anchors-plus-single-author-applicability
id: PD.FORM.090
last_updated: 2026-12-16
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
summary: 'Six Creator Activity Scope Levels and an intermediate level, 1A: Self →
  Iron Human (1A, me and my AI Environment) → Inner Circle → Outer Circle → Community
  → Society → Humanity and Generations. This framework adapts System levels (PD.FORM.027)
  to the settings in which a Creator acts and connects them to the Creator Role Trajectory
  Model (PD.FORM.087). The framework''s structure—the number of levels, Dunbar''s
  group sizes, and Bronfenbrenner''s nested systems—has an empirical basis and does
  not depend on one person''s biography. The mapping from each scope level to an invariant
  Lifework document comes from the pack owner''s own set of documents and needs external
  validation (PD.METHOD.018).'
type: domain-entity
updated: 2026-12-16
valid_from: 2026-11-09
---

# Formalization: Creator Activity Scope Levels

## 1. Definition

A **Scope Level** is the scale of the System in which a Creator acts and for which they take responsibility. Six levels and the intermediate level 1A form a **growth arc**: from Self (one person) through Iron Human (the person and their AI Environment) to Humanity and Generations (billions of people plus their descendants). Each level has its own audience, scope size, document that records its invariants, and conditions for moving up.

Scope Levels are NOT:
- The full set of 10 System levels (PD.FORM.027): Scope Levels start at the agent level and extend to the anthroposphere. This formalization does not treat physical systems (substances, cyber-physical systems, organisms) or cosmic systems (the universe, the metaverse) as objects of the Creator's activity.
- Life stages (childhood → old age): A Scope Level depends on how firmly the pattern is established in the person's life, not on their age.
- Learner stages (PD.FORM.003): A Learner can work at different Scope Levels while at the same Learner stage.
- The Creator Role Trajectory Model (PD.FORM.087): Roles describe how the intellect works. Scope Levels describe what the activity covers. These are independent axes.
- The four levels at which the Development Ecosystem Charter examines development (individual, team, community, society): Those levels describe where the ecosystem observes development, not the scope of one Creator's activity. The mapping is: individual ≈ 1 and 1A (three systems: the person, the AI Environment, and the Iron Human), team ≈ 2–3, community = 4, society ≈ 5–6.

---

## 2. Scope Levels

| # | Level | Scope size (Dunbar 1992) | Object of attention at this level | Invariant document |
|---|---------|------------------------------|----------------------------|------------------------|
| 1 | **Self** | 1 | Body, time, resources, Methods, memes, rhythm | Personal Charter |
| 1A | **Iron Human** | 1 person + their AI Environment | The AI Environment (assistants, models, the Knowledge they can access, Memory, tools, and rules of interaction), its budget (money for models and Services), and how the person and the Environment work together | Iron Human Charter |
| 2 | **Inner Circle** | 1–15 | Family, partner, children, parents: the people I rely on over the long term | Agreement with Loved Ones |
| 3 | **Outer Circle** | 15–150 | Team, colleagues, clients, friends: the people I work with professionally | Professional Position |
| 4 | **Community** | 150–1,500 | A community of like-minded people, a professional movement, or a school of practice | Movement Manifesto |
| 5 | **Society** | Millions to tens of millions | Country, culture, a generation of contemporaries | Mission |
| 6 | **Humanity and Generations** | Billions + descendants | Civilization and the generations after me | Lifework Constitution |

---

## 3. Relationship to System levels (PD.FORM.027)

Creator Activity Scope Levels adapt System levels (PD.FORM.027) to the settings in which a Creator acts. Not every System level is an object of the Creator's activity. Physical systems (1–3) and cosmic systems (9–10) are outside the scope of this framework.

| Scope Level (FORM.090) | System level (FORM.027) | Notes |
|---------------------------|------------------------------|-------------|
| 1. Self | 4. Agent | Direct match |
| 1A. Iron Human | 4. Agent | An agent that consists of a person and their AI Environment. It is a Supersystem of Self. FORM.090 distinguishes it as a separate level; FORM.027 does not. |
| 2. Inner Circle | Between 4 (Agent) and 5 (Organization) | The family as a **micro-organization** (Bronfenbrenner's microsystem). FORM.090 distinguishes it as a separate level; FORM.027 does not. |
| 3. Outer Circle | 5. Organization | A team, project, or department at the organizational level |
| 4. Community | 6. Community | Direct match |
| 5. Society | 7. Society | Direct match |
| 6. Humanity and Generations | 8. Anthroposphere | Direct match, with generations adding a time dimension |

> **Recording a Scope Level (the pilot accepted this convention on 20 November 2026).** Record the scope as an integer from 1 to 6 (`scope_level`). Iron Human is the measurement subject, meaning who or what is measured. Record it in a separate "measurement subject" field, not as a fractional Scope Level. Throughout this document (in the summary, the levels table, the roles, and the document sets), "1A" means scope 1 with the person and their AI Environment as the measurement subject. This notation separates two questions: what changes (the scope) and who or what is measured (the measurement subject).

**Level 1A, Iron Human,** is the System formed by a person and their personal AI Environment working together. Anyone who works with AI already acts at this level. Level 1A includes Self as a Subsystem but has a different object of attention. Changing something about your body is level 1 work. Dealing with an insufficient AI budget, poor Memory in the Environment, or ineffective rules for its assistants is level 1A work. The Iron Human has its own characteristics and indicators. A person's productivity and an Iron Human's productivity require different measures (Development Ecosystem Charter). The scope size remains one person, so the label is 1A rather than the next number. Dunbar's scale for levels 2–4 stays the same. FORM.027 does not distinguish the person and AI Environment as a separate level: together they form an agent (level 4), a Supersystem of Self.

Dunbar and Bronfenbrenner support treating the Inner Circle as a separate level. Dunbar identifies a cognitive limit of 5–15 close ties that differ in kind from other relationships. Bronfenbrenner distinguishes the microsystem from the mesosystem as the primary setting of influence.

---

## 4. Relationship to the Creator Role Trajectory Model (PD.FORM.087)

Scope Level and Role Mastery are independent axes. Each Role has a **minimum required Scope Level**. Without it, the person performs the Role erratically or only imitates it.

| Role (FORM.087) | How the intellect works | Minimum required Scope Level |
|-----------------|---------------------------|----------------------------------------|
| Learner | Applies Methods and habits to themselves | 1 (Self) |
| Intellectual | Thinks rigorously and sees the world as a System. Needs a partner to check their thinking. | 1 + 1A + 2 (Inner Circle) |
| Professional | Uses the state of the art in the Domain and works productively in the Environment. Needs a team and clients. | 1 + 1A + 2 + 3 (Outer Circle) |
| Researcher | Creates new theories. Needs a Community to challenge and peer-review the work. | 1 + 1A + 2 + 3 + 4 (Community) |
| Public Educator | Drives change at the scale of civilization. Needs to reach Society and future generations. | 1 + 1A + 2 + 3 + 4 + 5 + 6 |

**Principle:** The Creator Role Trajectory Model is not linear (PD.FORM.087, §1), but a Creator cannot skip Scope Levels. A person can take on the Professional Role right away, but without a stable Inner Circle (level 2), they burn out. Without stability at Self (level 1), no Role works. Level 1A sits between 1 and 2 and cannot be skipped either: Roles beyond Learner rely on an effective working relationship with the AI Environment.

---

## 5. Relationship to Learner stages (PD.FORM.003)

The core Personal Development material applies at Scope Level 1. Stage 4 is the standard completion outcome for Personal Development. For stage 5, changing oneself is not enough. The composite gate in PD.FORM.089/.093 requires at least one recent, verified Change at Scope Level 2 or higher. A level 1A Change (reorganizing one's own AI Environment) does not meet this requirement: the scope remains one person. This is the minimum evidence that the person's activity extends beyond Self. It does not show that the person has mastered all of level 2 or completed its invariant document. Stage 5 can serve as an advanced completion outcome for Personal Development. Readiness for the Professional Development Program and the actual start are recorded separately.

| Learner stage (FORM.003) | What happens at level 1 | Relationship to level 2+ |
|-----------------------------|------------------------------|---------------------|
| 1. Sporadic | Chaos, no System | — |
| 2. Practitioner | First Methods, first time slots, and building blocks for the Personal Charter | — |
| 3. Systematic | All Methods work, and the rhythm is part of daily life. Personal Charter v0.1 → v1.0 | — |
| 4. Disciplined | Level 1 is stable. A Personal Charter in use for at least six months can support a finding that the Lifework pattern at this level is mature, but it is not a condition for attaining the stage. This is the standard completion outcome for Personal Development. | Sketch of level 2: conversations with loved ones, not a formal document |
| 5. Proactive | Level 1 is stable, and the person has made a verified Change at Scope Level 2 or higher. This is an advanced completion outcome for Personal Development. | Meeting the minimum gate does not mean mastering all of level 2. Readiness for the Professional Development Program requires confirmation, and the start is recorded separately. |

---

## 6. Principles for moving through Scope Levels

> These conditions govern how a person assembles their own Lifework document set under PD.METHOD.018. They do not govern transitions between Learner stages or add conditions to PD.FORM.089/.093.

| Principle | What it means |
|---------|------------|
| **Moving up requires a trial period** | Use the lower-level document for the required period: six months for each transition in 1 → 1A → 2 → 3, one year for 3 → 4 and 4 → 5, and three years for 5 → 6 (§6.1). Entry to level 1 requires at least three months of Practice. During the trial period, check concrete decisions against the lower-level invariants. |
| **The document records an established pattern** | Live the pattern first, then document it. Without a real pattern at that level, the document describes a fantasy. |
| **A problem higher up points to a gap below** | You cannot lead a Community without a reputation, and that reputation suffers if Self is not in order. When something breaks, look for the gap at a lower level. |
| **Minimum complete document set for level N** | It contains the invariant documents for levels 1 through N. Every set for level 2 or higher includes level 1A. Level 4 without a Personal Charter is a house of cards. |
| **Each level requires a shift in perspective** | At level 1A, see yourself as the pilot of the Iron Human, not as a passenger (see Mission). In Kegan's terms, level 2 means seeing yourself through the eyes of loved ones, level 3 through the eyes of a client, and level 6 through the eyes of a descendant. A new document is not enough: you need to be able to hold a different perspective. |
| **The document for a Lifework that outlasts its founder belongs at level 6** | A person has a Lifework from the start, and it can change (*Systems Self-Development*, §9). The term "Lifework" applies at any level. The Lifework Constitution (level 6) defines what must outlast the founder, continue under successors, and belong to the Community. |
| **The review cycle gets longer at higher levels** | Personal Charter and Iron Human Charter: quarterly. Agreement with Loved Ones and Professional Position: annually. Movement Manifesto: every 2–3 years. Mission: every 5–10 years. Lifework Constitution: every 10–30 years. |
| **Moving up has an ethical basis** | Expanding the circle of moral concern (Singer's expanding circle) reflects maturity, not ambition. Anyone can stop at any level where they have done the work honestly. |

### 6.1. Scope Level framework: structure, entry and advancement conditions, and document set

> On 16 December 2026, the pack owner decided to move this framework from the previous description of PD.METHOD.018. It describes the Scope Levels, not the Steps of the Method. These conditions do not award or lower a Learner stage. Only PD.FORM.089 and PD.FORM.093 confirm the stage.

**Level structure.** Use the same structure to describe each Scope Level: scope size (how many people or systems, based on Dunbar for levels 2–4); object of attention; invariant (what must remain intact when moving up: the lower level serves as an invariant for the higher one); the document that records the invariant (one primary document per level); its audience (who it is for, who reads it, and who can object to a Change); review cycle; and conditions for entry or advancement.

**Entry and advancement conditions.**

| Transition | Condition |
|---|---|
| Enter level 1 | The person keeps up one Practice for at least three months (time tracking, a daily time slot, or a weekly Session) and can name at least three decisions they make because of it. |
| 1 → 1A | The person uses the Personal Charter for at least six months and checks decisions against its invariants during that time: what to decline, what to choose, and what to prioritize. The person works regularly with their AI Environment instead of using AI only occasionally. |
| 1A → 2 | The person uses the Iron Human Charter for at least six months and checks decisions about the working relationship against its invariants: resources for AI, rules for assistants, and what to delegate. The person has a real Inner Circle: at least one person they share their life with over the long term. |
| 2 → 3 | The person uses the Agreement with Loved Ones for at least six months. They have a real professional circle: a team, clients, and colleagues, with roughly 15 or more people they work with regularly. The Professional Position grows out of Practice, not ambition. |
| 3 → 4 | The person uses the Professional Position for at least one year. A real Community forms around the movement, with roughly 150 or more people who share its framework. Its way of working is established enough to describe as a school of practice or a movement. |
| 4 → 5 | The Community uses the Movement Manifesto for at least one year. The Community is stable, has successors, and reaches beyond itself through media, legislation, or culture. |
| 5 → 6 | The Mission guides the work for at least three years. The activity continues through changes in life stage, and there is a need to hand it over. The Lifework has successors and a structure that does not depend on one person. |

**Sign of imitation (at any transition):** The person cannot name concrete decisions they check against the lower-level document's invariants while using it. Moving up is premature. Return to the lower level and spend more time putting it into practice.

**Document set and review cycles.** Templates: [lifework-templates](../../04-work-products/lifework-templates/README.md).

| Level | Primary document | Optional documents | Review cycle |
|---|---|---|---|
| 1. Self | Personal Charter: rhythm, Methods, rules for preserving resources, and what I do not take on | — | Quarterly |
| 1A. Iron Human (me and my AI Environment) | Iron Human Charter: assistants and their rules, Memory and Knowledge, tools, resources for AI, and what I decide myself or delegate to the Environment | — | Quarterly |
| 2. Inner Circle | Agreement with Loved Ones: what we rule out, how we make decisions, our attention budget, and what we promise each other | Family Goal Map; a description of my Lifework for loved ones | Annually |
| 3. Outer Circle | Professional Position: who I am professionally, what I offer, my niche, my standards, and what I do not do | Personal Strategy; price list; contact map | Annually |
| 4. Community | Movement Manifesto: what we do together, who belongs, and the rules for joining and leaving | Community Charter; Community Program | 2–3 years |
| 5. Society | Mission: a public, one-page statement of what I change in Society and what standard I uphold | Books, open letters, talks | 5–10 years |
| 6. Humanity and Generations | Lifework Constitution: non-negotiable principles, signs of failure, and succession rules | Lifework Defense (when competing with AI providers); Ecosystem Charter (at organizational scale or above) | 10–30 years |

Add optional documents only when the situation calls for them. The minimum complete document set for level N contains the primary documents for levels 1 through N. At level 2 and above, it also includes the level 1A document. When the set contains three or more documents, keep a list that records each document's audience, review cycle, and links to the other documents.

**Adaptation of the guide.** The *Systems Self-Development* guide describes a person's scale in terms of "their own life, the life of a family, a team, a community, a society, or humanity." It treats family and team as one level and does not include level 1A. The Pack framework uses Dunbar to distinguish the Inner Circle (up to 15 people) from the Outer Circle (up to 150) and adds level 1A. The pack owner adopted this adaptation on 16 December 2026. It is not part of the guide.

---

## 7. Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Skipping a level** | Trying to write the Lifework Constitution at level 1–3 without going through the levels in between | The person claims a scope they do not have, and the document is for show rather than use. |
| **Focusing on the Role and ignoring the level** | "I am a Professional," without a stable Self (level 1) or a functioning Inner Circle (level 2) | Burnout or an identity crisis forces a return to lower levels. |
| **Focusing on the level and ignoring the Role** | Operating at a large scale (leading a Community of 500 or more) without the Role maturity to match (working as a skilled Professional rather than as a Researcher) | The person reproduces other people's frameworks without advancing the Domain. |
| **Treating one formulation of the Lifework as permanent** | Refusing to rethink the Lifework when life changes because "it is already in the Constitution" | A crisis opens a gap between the person's life and the documented framework. |
| **No successors at level 6** | The Lifework Constitution exists, but the bus factor is 1. | The Lifework falls apart if the founder can no longer lead it. |

---

## 8. Sources and evidence

| Source | Contribution to the formalization | Strength of evidence |
|----------|------------------------|----------------------|
| **Robin Dunbar — social brain hypothesis** (1992–2020) | Numerical thresholds for levels 2–4: approximately 5/15/50/150/500/1,500 | Strong (neurobiology, cross-cultural validation) |
| **Pack owner decision of 9 November 2026; Development Ecosystem Charter** | Level 1A: the Iron Human as a distinct System that can be developed and has its own characteristics | No external validation (the pack owner's position) |
| **Peter Singer — expanding circle of moral concern** (1981) | Ethical framework for expanding scope | Moderate (philosophical theory with updates from Effective Altruism) |
| **Urie Bronfenbrenner — bioecological systems theory** (1979) | How levels nest within one another | Strong (developmental psychology) |
| **Robert Kegan — orders of mind** (1982) | Explains advancement as a shift in perspective | Moderate (constructive-developmental psychology) |

For a full review of the supporting Methods, see [PD.SOTA.005 Lifework Design Methods Across Scope Levels](../../06-sota/PD.SOTA.005-lifework-design-methods.md).

---

## 9. Applications

| Where it applies | How it applies |
|------------------|------------------|
| **PD.METHOD.018 Composing a Scope-Level Document** | This framework defines the levels, entry and advancement conditions, and document sets (§2, §6.1) that people use to compose a document for their own level. |
| **PD.FORM.087 Creator Role Trajectory Model** | The model adds a "Minimum required Scope Level" column for each Role. |
| **PD.FORM.001 Development Programs** | Personal Development Program → level 1; level 1A has no separate program; Partnership Development Program (does not exist) → level 2; Professional Development Program → level 3; Research Development Program → level 4; Public Education Program (does not exist) → levels 5–6. |
| **Creator Self-Diagnostics** ([PD.METHOD.016 Self-Observation in the Moment](../../03-methods/PD.METHOD.016-self-diagnostics.md)) | Identify the current Scope Level as part of diagnosing the bottleneck. |
| **Strategizing** ([PD.METHOD.008](../../03-methods/PD.METHOD.008-strategizing.md)) | Dissatisfactions at different Scope Levels call for different strategies: personal Methods at levels 1, 1A, and 2; organizational Methods at levels 3–4; societal or long-term Methods at levels 5–6. |

---

> 16 December 2026 — The revision added §6.1, "Scope Level framework." It moved the level structure, entry and advancement conditions, sign of imitation, document sets, and review cycles from PD.METHOD.018. It added a three-month Practice requirement for entry to level 1, aligned the thresholds in §6, replaced the rule that Lifework in the strong sense begins at levels 4–5 with the guide's account, and documented how the framework adapts the guide. The wording awaits confirmation from the pack owner.

