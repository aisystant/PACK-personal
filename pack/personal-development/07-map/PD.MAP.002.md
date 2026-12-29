---
created: 2026-09-08
generated: false
id: PD.MAP.002
last_updated: 2026-12-16
name: Personal Development Pattern Map
scope: cross-cutting (03-methods, 05-failure-modes, 02-domain-entities/principles,
  06-sota)
status: active
summary: 'Eight core patterns of Personal Development (LR): problem and Forces → principle
  → pack methods and anti-patterns → original FPF source → signal. FPF citations pin
  the source version.'
---

# [PD.MAP.002] Personal Development Pattern Map

Eight core patterns of personal development. Each describes a recurring configuration: a context and opposing Forces call for a principle that resolves the tension. Each pattern draws on several existing pack methods and anti-patterns instead of introducing a new entity for every combination.

## Ontology and relationship to FPF (adopted integration model)

These patterns specialize Anatoly Levenchuk's general functional patterns (FPF) for personal development. They do not form a parallel ontology. The boundaries are:

- **Do not copy the original FPF source.** Each pattern cites a specific file and section in `~/IWE/FPF/` and pins the commit used for the citation. The FPF repository changes almost daily. An unpinned link can point to different content a month later.
- **Citation format:** `<path-in-FPF>#<anchor-or-code> (FPF @<short-hash>, <date>)`.
- **FPF takes precedence in a conflict** unless the pack documents an empirical reason to diverge. In pattern 1, the pack already documents evidence that supports its position. FPF confirms that position rather than contradicting it.
- **Two patterns have no direct FPF counterpart.** Patterns 2 and 5 carry the label "domain original." This does not mean they have weaker support. FPF does not yet treat them as separate patterns in its capability-development framework (HCD.1–19). Revisit them at the next substantive review against upstream FPF, not on a fixed schedule.
- **A mastery stage on the 1–5 scale is not an aggregate score.** FPF (HCD.4) warns that "overall mastery: 72%" hides which contributions the evidence supports. Here, the stage indicates where a pattern applies. Program binding (stage → pattern → signal) belongs in a separate section of `DS-my-strategy/docs/personal-dev-program-architecture.md`, not in an aggregate score in this map.
- **The pack names the signal but does not implement it.** The pack identifies the observable indicator for each pattern. The product implements the measure, whether it uses WakaTime, a digital twin event, or a stage from diagnostics.

---

## 1. Accumulating Practice Hours

**Problem and Forces:** Development requires time in the target activity, but urgent tasks displace important ones (see `PD.PRINC.041`). Without Time Accounting, people misjudge how much time they spend.

**Pack methods:** [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) (Time Accounting), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md) (Day Rhythm), [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md) (Learner Planning Cascade).

**Pack anti-patterns:** [PD.FAIL.001](../05-failure-modes/PD.FAIL.001-time-accounting-is-pomodoro.md)–[004](../05-failure-modes/PD.FAIL.004-time-accounting-is-productivity-hack.md) (Time Accounting Confused with Pomodoro, Time Accounting Confused with Discipline, Time Accounting Confused with Control, and Time Accounting Confused with Productivity Hack), [PD.FAIL.079](../05-failure-modes/PD.FAIL.079-practice-without-deliberate-work.md) (Practice Without Deliberate Work), [PD.FAIL.036](../05-failure-modes/PD.FAIL.036-overtraining-without-recovery.md) (Overtraining Without Recovery), [PD.FAIL.010](../05-failure-modes/PD.FAIL.010-high-accounting-without-leisure.md) (High Time Accounting Without Echeloned Leisure).

**Existing state-of-the-art caveat:** [PD.SOTA.011](../06-sota/PD.SOTA.011-deliberate-practice-replication-failure-2019.md) — A Direct Replication of the Original Experiment Does Not Confirm Deliberate Practice (Macnamara & Maitra, 2019). Hours alone do not guarantee capability.

**Correction from the original source (adopted, not a divergence):** `FPF/Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-9` — Perform Deliberate Practice with Feedback (FPF @f6ee315, 8 September 2026) states that practice is "not for accumulating nominal hours." Hours logged without informative feedback do not show whether a genuine attempt took place.

The pattern therefore centers on a loop: attempt → informative feedback → adjustment → repeat. Hours are a proxy for access to practice, not a measure of capability. This agrees with `PD.FAIL.001-004` and `PD.SOTA.011`. FPF reinforces the pack's existing position.

**Applicable stages:** Mainly 1–3 (see the `PD.NAMING` stage contract; program binding is in `docs/personal-dev-program-architecture.md`).

**Status:** FPF specialization.

---

## 2. Focusing

**Problem and Forces:** Progress requires deep concentration on one instance of work, but context switching and an environment that demands constant reactions fragment attention.

**Pack methods:** [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md) (State Management), [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md) (First Development Slot).

**Pack formalizations:** [PD.FORM.032](../02-domain-entities/formalizations/PD.FORM.032-flow-conditions.md) (Csikszentmihalyi's conditions for flow: a balance of challenge and skill, concentration, and feedback) describes this pattern more precisely than Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023). That method uses the Theory of Constraints to manage the Creator's three resource streams. It does not address concentration in the moment.

**Pack anti-patterns:** [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md) (Too Much Urgent Displacing Important), [PD.FAIL.042](../05-failure-modes/PD.FAIL.042-unclosed-loops-accumulation.md) (Unclosed Loops Accumulation), [PD.FAIL.041](../05-failure-modes/PD.FAIL.041-quick-pleasure-displacement-cycle.md) (Quick Pleasure Displacement Cycle), [PD.FAIL.058](../05-failure-modes/PD.FAIL.058-no-time-thinking-bug.md) (No-Time Thinking Bug), [PD.FAIL.047](../05-failure-modes/PD.FAIL.047-pomodoro-without-conceptual-guidance.md) (Pomodoro Without Conceptual Guidance).

**Original FPF source:** No dedicated pattern for personal concentration appears in `HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md` or `OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops-5` (FPF @f6ee315, 8 September 2026). The closest structural counterparts are `OPS.5 — Admit Work and Limit Starts`, which limits simultaneous starts and concerns work admission rather than a person's attention, and `HCD.4 — Architect a Balanced Human Capability Profile Across Simultaneous Work`.

**Status:** Domain original. Revisit at the next review against upstream FPF. FPF may later define a separate pattern for attention.

**Applicable stages:** Mainly 2–4.

---

## 3. First Development Slot

**Problem and Forces:** Unless you reserve the first stable slot of the day or cycle for development, operational work takes all the available time.

**Pack methods:** [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md), [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md).

**Pack anti-patterns:** [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md), [PD.FAIL.058](../05-failure-modes/PD.FAIL.058-no-time-thinking-bug.md).

**Pack principles:** [PD.PRINC.044](../02-domain-entities/principles/PD.PRINC.044-self-development-as-hygiene.md) (Self-Development as Hygiene: do not give up the slot), [PD.PRINC.034](../02-domain-entities/principles/PD.PRINC.034-evening-alarm.md) (Evening Alarm: protect tomorrow's slot by protecting sleep).

**Original FPF source:** `FPF-Spec.md#a-15-3-slotfillingsplanitem` (A.15.3 — SlotFillingsPlanItem: specify what fills a declared plan slot before work starts) and `FPF-Spec.md#a-15-5` (A.15.5 — Work-Entry Readiness and Full-Kit Preparation) (FPF @f6ee315, 8 September 2026).

**Applicable stages:** Mainly 1–2.

**Status:** FPF specialization.

---

## 4. Development Planning Cascade

**Problem and Forces:** Unless you break a long-term goal down into shorter planning horizons, development fragments into disconnected efforts.

**Pack methods:** [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md), [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md), [PD.METHOD.023](../03-methods/PD.METHOD.023-flow-management.md).

**Pack anti-patterns:** [PD.FAIL.017](../05-failure-modes/PD.FAIL.017-blaming-everything-on-planning.md) (Blaming Everything on Planning), [PD.FAIL.048](../05-failure-modes/PD.FAIL.048-knowledge-base-without-priorities.md) (Knowledge Base Without Priorities), [PD.FAIL.042](../05-failure-modes/PD.FAIL.042-unclosed-loops-accumulation.md).

**Pack principles:** [PD.PRINC.036](../02-domain-entities/principles/PD.PRINC.036-no-wp-no-completion.md) (No Work Product, No Completion: the cascade ends with an artifact at each horizon).

**Original FPF source:** `FPF-Spec.md#a-15-2-u-workplan` (A.15.2 — U.WorkPlan) + `FPF-Spec.md#c-27-ta` (C.27.TA — Temporal Aspect: Time Windows, Rhythm, Cadence) + `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-2` (HCD.2 — Compose and Compare Capability-Development Programmes) (FPF @f6ee315, 8 September 2026). FPF has no single pattern for a cascade across multiple planning horizons. This pattern combines three upstream sources.

**Applicable stages:** Mainly 2–4.

**Status:** FPF specialization (combines several original sources).

---

## 5. State Self-Regulation

**Problem and Forces:** Performance depends on cognitive state and energy, but people consistently overestimate what willpower can do in place of regulation.

**Pack methods:** [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md), [PD.METHOD.023](../03-methods/PD.METHOD.023-flow-management.md).

**Pack anti-patterns:** [PD.FAIL.035](../05-failure-modes/PD.FAIL.035-force-through-instead-of-regulation.md) (Force-Through Instead of Regulation), [PD.FAIL.021](../05-failure-modes/PD.FAIL.021-ignoring-sleep-and-routine.md) (Ignoring Sleep and Daily Routine), [PD.FAIL.029](../05-failure-modes/PD.FAIL.029-discomposure-cycle.md) / [030](../05-failure-modes/PD.FAIL.030-excessive-composure.md) (Discomposure Cycle / Excessive Composure / Hyper-Focus), [PD.FAIL.066](../05-failure-modes/PD.FAIL.066-evening-trap.md) (Evening Trap: automatic habits override intentions when willpower runs low. This fits state self-regulation better than the development slot; see `applies_to` in the card).

**Pack principles:** [PD.PRINC.031](../02-domain-entities/principles/PD.PRINC.031-productive-state-primacy.md) (Productive State Takes Precedence over the Schedule), [PD.PRINC.043](../02-domain-entities/principles/PD.PRINC.043-anti-entropy-through-architecture.md) (Counter Entropy through Architecture, Not Willpower).

**Original FPF source:** No dedicated pattern for state self-regulation appears in `HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md` (FPF @f6ee315, 8 September 2026). The closest mentions are `HCD.3 — Diagnose the Limiting Capability, Misconception, or Behaviour`, which lists self-regulation as a target rather than a separate pattern, and `HCD.5 — Select Capability-Development Methods`, which lists self-regulation aids as a family of interventions and explicitly warns against "motivation rhetoric." The closest structural counterpart of a different kind is `FPF-Spec.md#e-23-cae` (E.23.CAE — Capability Access and Expression Differential Probe: distinguish an absent capability from one that the context or state makes inaccessible).

**Status:** Domain original. The pack has a more developed body of practical evidence on this topic than upstream FPF, with four methods and supporting principles.

**Applicable stages:** Mainly 3–5.

---

## 6. Learning Hypothesis Loop

**Problem and Forces:** Without explicit hypotheses and regular retrospectives, people do not build on what they learn from experience. Repeated mistakes look like signs of being busy.

**Pack methods:** [PD.METHOD.060](../03-methods/PD.METHOD.060-pre-registration-hypotheses-metrics-before-data-query.md) (Writing Down a Hypothesis Before Looking at the Data), [PD.METHOD.010](../03-methods/PD.METHOD.010-daily-reflective-review.md) (Daily Reflective Role-Product Review), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md) (Day Rhythm), [PD.METHOD.039](../03-methods/PD.METHOD.039-epistemic-rhythm.md) (Epistemic Rhythm), [PD.METHOD.061](../03-methods/PD.METHOD.061-session-three-results-test.md) (Session Three-Results Test).

**Pack anti-patterns:** [PD.FAIL.079](../05-failure-modes/PD.FAIL.079-practice-without-deliberate-work.md), [PD.FAIL.061](../05-failure-modes/PD.FAIL.061-insight-without-rhythm.md) (Insight Without Rhythm).

**Pack principles:** [PD.PRINC.045](../02-domain-entities/principles/PD.PRINC.045-error-as-signal.md) (Error as a Signal: an error is evidence that the system is actively experimenting, not a breakdown), [PD.PRINC.032](../02-domain-entities/principles/PD.PRINC.032-close-the-loop.md) (Close the Loop or Write a Reflection).

**Original FPF source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-14` — Revise the Development Arrangement from Evidence (a revision hypothesis you can act on, a fresh test, and rules for retaining, adapting, or abandoning the arrangement form a hypothesis loop) + `FPF-Spec.md#b-5` (Canonical Reasoning Cycle) + `FPF-Spec.md#b-4` (Canonical Evolution Loop) (FPF @f6ee315, 8 September 2026). This is the closest FPF match among the eight patterns.

**Applicable stages:** Mainly 2–5.

**Status:** FPF specialization.

---

## 7. Stage-by-Stage Progression

**Problem and Forces:** The same intervention does not work at every level of maturity. Choose a practice that fits the current stage instead of applying a universal recipe.

**Pack methods:** [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md), [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md), [PD.METHOD.016](../03-methods/PD.METHOD.016-self-diagnostics.md) (Self-Observation in the Moment, used for self-diagnostics; in the product, see the Diagnostician role, R28, FORM.089).

**Pack anti-patterns:** [PD.FAIL.023](../05-failure-modes/PD.FAIL.023-high-agency-without-mastery.md) (High Agency Without Mastery), [PD.FAIL.011](../05-failure-modes/PD.FAIL.011-master-stagnation.md) (Master Stagnation Without Transition to Educator), [PD.FAIL.064](../05-failure-modes/PD.FAIL.064-five-breakpoints-of-adult-learning.md) (Five Breakpoints of Adult Learning).

**Pack principles:** [PD.PRINC.030](../02-domain-entities/principles/PD.PRINC.030-continuous-reflash.md) (Continuous Reflashing: development is not a course. It consists of a slot, an increment, and a review), [PD.PRINC.035](../02-domain-entities/principles/PD.PRINC.035-readiness-precedes-resources.md) (Readiness Precedes Resources).

**Original FPF source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-10` — Vary, Space, Interleave, and Progress Practice (adjust difficulty, independence, or support based on previous attempts) + `FPF-Spec.md#a-2-2` (A.2.2 — U.Capability: System Ability Envelope and Measures) (FPF @f6ee315, 8 September 2026).

**Explicit warning from the original source (reflected in the stage contract):** `HCD.4` warns against an aggregate mastery score. "Overall mastery: 72%" hides which contributions the evidence supports. Stages 1–5 in the `PD.NAMING` contract indicate the range of application. The product uses confirmed contributions to define program binding. The pack does not combine them into one score.

**Applicable stages:** 1–5. Program binding specifies which transitions use the pattern.

**Status:** FPF specialization.

---

## 8. Development Environment

**Problem and Forces:** Personal development depends heavily on social and physical context, including access to providers, tools, and a supportive social environment. Without that support, even the right method does not stick.

**Pack methods:** [PD.METHOD.007](../03-methods/PD.METHOD.007-environment-formation.md) (Environment Formation), [PD.FORM.147](../02-domain-entities/formalizations/PD.FORM.147-learner-culture-as-admission.md) (learner culture), [PD.METHOD.073](../03-methods/PD.METHOD.073-daily-development-slot-protection.md) (Daily Development Slot Protection).

**Pack anti-patterns:** [PD.FAIL.028](../05-failure-modes/PD.FAIL.028-social-environment-dependency.md) (Social Environment Dependency Cycle), [PD.FAIL.025](../05-failure-modes/PD.FAIL.025-indoctrination-default.md) (Indoctrination Default / Unexamined Beliefs), [PD.FAIL.012](../05-failure-modes/PD.FAIL.012-environment-driven-reading.md) (Environment-Driven Reading).

**Original FPF source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-7` — Arrange Providers, Access, Tools, and AI Support + `#hcd-8` — Build the Recursive Capability-Development Arrangement + `Engineering DPF Suite/MUSIC-AND-DANCE-PRACTICE-...-FRAMEWORK.md#mdpe-22` — Test a Support-Environment Change for a Music-or-Dance Practice (the closest structural counterpart for practice environments outside music and dance) + `#hcd-17` — Deliberately Continue and Change HCD Culture (FPF @f6ee315, 8 September 2026).

**Signal:** The product does not yet measure a direct signal. The signal remains "in development" pending a request from a mentor. It belongs to program binding and does not block the map.

**Applicable stages:** 1–5 (the environment matters at every stage).

**Status:** FPF specialization.

---

## Open questions

- Patterns 2 (Focusing) and 5 (State Self-Regulation) are domain originals with no direct FPF counterpart as of 8 September 2026. Revisit them at the next substantive review against upstream FPF, when the personal development program is next reviewed, rather than on a fixed schedule.
- Program binding (stage → pattern → signal → owner) belongs in a separate section of `DS-my-strategy/docs/personal-dev-program-architecture.md`, not in this map.

> On 16 December 2026, the author decided to replace references to the withdrawn methods 028 and 021 with references to PD.METHOD.012 (closing the day), the concept in PD.FORM.147, and PD.METHOD.073. The revised text awaits the author's confirmation.
> On 16 December 2026, the name of PD.METHOD.061 changed to "Session Three-Results Test." The revised text awaits the author's confirmation.

