---
created: 2026-09-08
generated: false
id: PD.MAP.002
last_updated: 2026-12-16
name: Personal Development Pattern Map
scope: cross-cutting (03-methods, 05-failure-modes, 02-domain-entities/principles,
  06-sota)
status: active
summary: Eight core personal development patterns (problem and forces → principle
  → Pack Methods and anti-patterns → FPF primary source → signal), with FPF references
  pinned to a specific version
---

# [PD.MAP.002] Personal Development Pattern Map

Eight core personal development patterns describe stable configurations: context and opposing forces point to a principle for resolving the tension. Each pattern draws on several existing Pack Methods and anti-patterns instead of introducing a new entity for every combination.

## Ontology and relationship to FPF (accepted model)

These patterns are domain specializations of Anatoly Levenchuk's generic functional patterns (FPF), not a parallel Ontology. The boundaries are:

- **The map does not copy the FPF primary source.** Each pattern cites a specific file and section in `~/IWE/FPF/` and pins the version at the time of citation. The FPF Repository changes almost daily. An unpinned link may point to different content a month later.
- **Reference format:** `<path-in-FPF>#<anchor-or-code> (FPF @<short-hash>, <date>)`.
- **FPF takes precedence in a conflict** unless the Pack has a documented empirical reason to diverge. Pattern 1 illustrates why practice hours alone are insufficient. In that case, FPF supports the Pack's existing anti-patterns rather than contradicting them.
- **Two patterns have no direct FPF counterpart.** Patterns 2 and 5 carry the label "domain original." This does not mean they have weaker support. The FPF capability development framework (HCD.1–19) does not yet treat them as separate patterns. Revisit them at the next substantive comparison with upstream FPF, not on a fixed schedule.
- **A Mastery stage (1–5) is not an aggregate score.** FPF (HCD.4) explicitly warns that "overall mastery: 72%" hides which contributions the evidence confirms. Here, the stage indicates where a pattern applies. A separate section in `DS-my-strategy/docs/personal-dev-program-architecture.md` maps stages to patterns and signals. The map does not combine them into an aggregate score.
- **The map names the signal but does not implement it.** The Pack identifies the observable sign for each pattern. The product implements the metric, whether it comes from WakaTime, a Digital Twin event, or a diagnostic Assessment.

---

## 1. Accumulating Practice Hours

**Problem and forces:** Development requires time spent on the target activity, but urgent work displaces important work (see `PD.PRINC.041`). Without Time Accounting, people misjudge how much time they spend.

**Pack Methods:** [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) (Time Accounting), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md) (Day Rhythm), [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md) (Learner Planning Cascade).

**Pack anti-patterns:** [PD.FAIL.001](../05-failure-modes/PD.FAIL.001-time-accounting-is-pomodoro.md) (Time Accounting Confused with Pomodoro) through [PD.FAIL.004](../05-failure-modes/PD.FAIL.004-time-accounting-is-productivity-hack.md) (Time Accounting Confused with Productivity Hack): Time Accounting is not Pomodoro, Discipline, control, or a productivity hack. See also [PD.FAIL.079](../05-failure-modes/PD.FAIL.079-practice-without-deliberate-work.md) (Practice Without Deliberate Work), [PD.FAIL.036](../05-failure-modes/PD.FAIL.036-overtraining-without-recovery.md) (Overtraining Without Recovery), and [PD.FAIL.010](../05-failure-modes/PD.FAIL.010-high-accounting-without-leisure.md) (High Time Accounting Without Echeloned Leisure).

**SoTA caveat:** [PD.SOTA.011](../06-sota/PD.SOTA.011-deliberate-practice-replication-failure-2019.md) — A Direct Replication of the Original Experiment Does Not Confirm Deliberate Practice (Macnamara & Maitra, 2019). Hours alone do not guarantee capability.

**FPF primary source:** `FPF/Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-9` — Perform Deliberate Practice with Feedback (FPF @f6ee315, 8 September 2026). FPF explicitly says practice is "not for accumulating nominal hours." Hours logged without informative feedback do not show whether the practitioner made a genuine attempt.

**Correction based on the primary source (accepted, not a divergence):** Following FPF, the pattern centers on a loop: attempt → informative feedback → correction → repeat. Hours are a proxy for access to Practice, not a measure of capability. This is consistent with `PD.FAIL.001-004` and `PD.SOTA.011`. FPF reinforces the Pack's existing position.

**Applicable stages:** Mainly 1–3. See `PD.NAMING` for stage definitions and `docs/personal-dev-program-architecture.md` for the program mapping.

**Status:** FPF specialization.

---

## 2. Focus

**Problem and forces:** Progress requires deep concentration on one work item, but context switching and a reactive Environment fragment attention.

**Pack Methods:** [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md) (State Management), [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md) (First Development Slot).

**Pack formalizations:** [PD.FORM.032](../02-domain-entities/formalizations/PD.FORM.032-flow-conditions.md) (Csikszentmihalyi's Conditions for Flow: balanced challenge, concentration, and feedback) describes this pattern more precisely than Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023). That Method uses the Theory of Constraints (TOC) to manage three Creator resource Streams. It does not address concentration in the moment.

**Pack anti-patterns:** [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md) (Too Much Urgent Displacing Important), [PD.FAIL.042](../05-failure-modes/PD.FAIL.042-unclosed-loops-accumulation.md) (Accumulation of Unclosed Loops), [PD.FAIL.041](../05-failure-modes/PD.FAIL.041-quick-pleasure-displacement-cycle.md) (Quick-Pleasure Displacement Cycle), [PD.FAIL.058](../05-failure-modes/PD.FAIL.058-no-time-thinking-bug.md) (No-Time Thinking Bug), [PD.FAIL.047](../05-failure-modes/PD.FAIL.047-pomodoro-without-conceptual-guidance.md) (Pomodoro Without Conceptual Guidance).

**FPF primary source:** No dedicated pattern for personal concentration appears in `HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md` or `OPERATIONS-MANAGEMENT-PRINCIPLES-FRAMEWORK.md#ops-5` (FPF @f6ee315, 8 September 2026). The closest structural analogues are `OPS.5 — Admit Work and Limit Starts`, which limits concurrent work starts rather than managing a person's attention, and `HCD.4 — Architect a Balanced Human Capability Profile Across Simultaneous Work`.

**Status:** Domain original. Revisit at the next comparison with FPF. Upstream FPF may later define a separate attention pattern.

**Applicable stages:** Mainly 2–4.

---

## 3. First Development Slot

**Problem and forces:** Unless the first reliable slot of the day or cycle is reserved for development, operational work crowds development out entirely.

**Pack Methods:** [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md), [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md).

**Pack anti-patterns:** [PD.FAIL.018](../05-failure-modes/PD.FAIL.018-urgent-displaces-important.md), [PD.FAIL.058](../05-failure-modes/PD.FAIL.058-no-time-thinking-bug.md).

**Pack principles:** [PD.PRINC.044](../02-domain-entities/principles/PD.PRINC.044-self-development-as-hygiene.md) (Self-Development as Hygiene: the slot is non-negotiable), [PD.PRINC.034](../02-domain-entities/principles/PD.PRINC.034-evening-alarm.md) (Evening Alarm: protecting sleep protects tomorrow's slot).

**FPF primary source:** `FPF-Spec.md#a-15-3-slotfillingsplanitem` (A.15.3 — SlotFillingsPlanItem: specify what fills a declared plan slot before work begins) and `FPF-Spec.md#a-15-5` (A.15.5 — Work-Entry Readiness and Full-Kit Preparation) (FPF @f6ee315, 8 September 2026).

**Applicable stages:** Mainly 1–2.

**Status:** FPF specialization.

---

## 4. Development Planning Cascade

**Problem and forces:** Unless a long-term goal breaks down into shorter planning horizons, development becomes a series of disconnected efforts.

**Pack Methods:** [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md), [PD.METHOD.015](../03-methods/PD.METHOD.015-first-development-slot.md), [PD.METHOD.023](../03-methods/PD.METHOD.023-flow-management.md).

**Pack anti-patterns:** [PD.FAIL.017](../05-failure-modes/PD.FAIL.017-blaming-everything-on-planning.md) (Blaming Everything on Planning), [PD.FAIL.048](../05-failure-modes/PD.FAIL.048-knowledge-base-without-priorities.md) (Knowledge Base Without Priorities), [PD.FAIL.042](../05-failure-modes/PD.FAIL.042-unclosed-loops-accumulation.md).

**Pack principles:** [PD.PRINC.036](../02-domain-entities/principles/PD.PRINC.036-no-wp-no-completion.md) (No Work Product, No Completion: the cascade produces an Artifact at each planning horizon).

**FPF primary source:** `FPF-Spec.md#a-15-2-u-workplan` (A.15.2 — U.WorkPlan) + `FPF-Spec.md#c-27-ta` (C.27.TA — Temporal Aspect: Time Windows, Rhythm, Cadence) + `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-2` (HCD.2 — Compose and Compare Capability-Development Programmes) (FPF @f6ee315, 8 September 2026). FPF has no single pattern for a cascade across multiple planning horizons. This pattern combines three upstream components.

**Applicable stages:** Mainly 2–4.

**Status:** FPF specialization (combines several primary sources).

---

## 5. State Self-Regulation

**Problem and forces:** Performance depends on cognitive state and energy, but practitioners routinely overestimate how well willpower can substitute for regulation.

**Pack Methods:** [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md), [PD.METHOD.023](../03-methods/PD.METHOD.023-flow-management.md).

**Pack anti-patterns:** [PD.FAIL.035](../05-failure-modes/PD.FAIL.035-force-through-instead-of-regulation.md) (Force-Through Instead of Regulation), [PD.FAIL.021](../05-failure-modes/PD.FAIL.021-ignoring-sleep-and-routine.md) (Ignoring Sleep and Daily Routine), [PD.FAIL.029](../05-failure-modes/PD.FAIL.029-discomposure-cycle.md) (Discomposure Cycle) / [030](../05-failure-modes/PD.FAIL.030-excessive-composure.md) (Excessive Composure / Hyper-Focus), [PD.FAIL.066](../05-failure-modes/PD.FAIL.066-evening-trap.md) (Evening Trap: when willpower runs low, habits override intentions. It fits this pattern better than First Development Slot; see `applies_to` in the card).

**Pack principles:** [PD.PRINC.031](../02-domain-entities/principles/PD.PRINC.031-productive-state-primacy.md) (Productive State Takes Priority over the Schedule), [PD.PRINC.043](../02-domain-entities/principles/PD.PRINC.043-anti-entropy-through-architecture.md) (Counter Entropy with Architecture, Not Willpower).

**FPF primary source:** No dedicated pattern for State Self-Regulation appears in `HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md` (FPF @f6ee315, 8 September 2026). The closest mentions are `HCD.3 — Diagnose the Limiting Capability, Misconception, or Behaviour`, which lists self-regulation as a target rather than a separate pattern, and `HCD.5 — Select Capability-Development Methods`, which lists self-regulation aids as an intervention family and explicitly warns against "motivation rhetoric." The closest structural analogue of a different kind is `FPF-Spec.md#e-23-cae` (E.23.CAE — Capability Access and Expression Differential Probe: distinguish a missing capability from one that the current context or state makes inaccessible).

**Status:** Domain original. The Pack has a more developed body of empirical material on this topic than upstream FPF currently has, including four Methods and supporting principles.

**Applicable stages:** Mainly 3–5.

---

## 6. Learning Hypothesis Loop

**Problem and forces:** Without explicit hypotheses and regular Retrospectives, lessons from Experience do not build on one another, and busyness masks recurring mistakes.

**Pack Methods:** [PD.METHOD.060](../03-methods/PD.METHOD.060-pre-registration-hypotheses-metrics-before-data-query.md) (Writing Down a Hypothesis Before Looking at the Data), [PD.METHOD.010](../03-methods/PD.METHOD.010-daily-reflective-review.md) (Daily Reflective Role-Product Review), [PD.METHOD.012](../03-methods/PD.METHOD.012-day-rhythm.md) (Day Rhythm: opening and closing the day and the Session), [PD.METHOD.039](../03-methods/PD.METHOD.039-epistemic-rhythm.md) (Epistemic Rhythm), [PD.METHOD.061](../03-methods/PD.METHOD.061-session-three-results-test.md) (Session Three-Results Test).

**Pack anti-patterns:** [PD.FAIL.079](../05-failure-modes/PD.FAIL.079-practice-without-deliberate-work.md), [PD.FAIL.061](../05-failure-modes/PD.FAIL.061-insight-without-rhythm.md) (Insight Without Rhythm).

**Pack principles:** [PD.PRINC.045](../02-domain-entities/principles/PD.PRINC.045-error-as-signal.md) (Error as Signal: an error is not a breakdown but a sign that the System is actively experimenting), [PD.PRINC.032](../02-domain-entities/principles/PD.PRINC.032-close-the-loop.md) (Close the Loop or Write a Reflection).

**FPF primary source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-14` — Revise the Development Arrangement from Evidence (a testable hypothesis about what to revise, a fresh test, and rules for whether to retain, adapt, or abandon the arrangement) + `FPF-Spec.md#b-5` (Canonical Reasoning Cycle) + `FPF-Spec.md#b-4` (Canonical Evolution Loop) (FPF @f6ee315, 8 September 2026). This is the closest FPF match among the eight patterns.

**Applicable stages:** Mainly 2–5.

**Status:** FPF specialization.

---

## 7. Stage-Based Progression

**Problem and forces:** The same intervention does not work at every maturity level. Choose Practice that fits the current stage instead of applying a universal recipe.

**Pack Methods:** [PD.METHOD.025](../03-methods/PD.METHOD.025-planning-cascade.md), [PD.METHOD.022](../03-methods/PD.METHOD.022-state-management.md), [PD.METHOD.016](../03-methods/PD.METHOD.016-self-diagnostics.md) (Self-Observation in the Moment, used for self-diagnosis; in the product, see the Diagnostician Role R28, FORM.089).

**Pack anti-patterns:** [PD.FAIL.023](../05-failure-modes/PD.FAIL.023-high-agency-without-mastery.md) (High Agency Without Mastery), [PD.FAIL.011](../05-failure-modes/PD.FAIL.011-master-stagnation.md) (Master Stagnation Without Transition to Educator), [PD.FAIL.064](../05-failure-modes/PD.FAIL.064-five-breakpoints-of-adult-learning.md) (Five Breakpoints of Adult Learning).

**Pack principles:** [PD.PRINC.030](../02-domain-entities/principles/PD.PRINC.030-continuous-reflash.md) (Continuous Reflashing: development is not a course; it takes a slot, an increment, and a Review), [PD.PRINC.035](../02-domain-entities/principles/PD.PRINC.035-readiness-precedes-resources.md) (Readiness Precedes Resources).

**FPF primary source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-10` — Vary, Space, Interleave, and Progress Practice (adjust difficulty, independence, and support based on previous attempts) + `FPF-Spec.md#a-2-2` (A.2.2 — U.Capability: System Ability Envelope and Measures) (FPF @f6ee315, 8 September 2026).

**Explicit warning from the primary source (reflected in the stage contract):** `HCD.4` warns against aggregate Mastery scores. A score such as "overall mastery: 72%" hides which contributions the evidence confirms. Stages 1–5 (see `PD.NAMING`) label ranges of applicability. The product maps stages to confirmed contributions. The Pack does not reduce them to a single score.

**Applicable stages:** 1–5. The program mapping defines which transitions use the pattern.

**Status:** FPF specialization.

---

## 8. Development Environment

**Problem and forces:** Personal development depends heavily on the social and physical context, including access to providers, tools, and a supportive Environment. Without an Environment that supports it, even the right Method does not stick.

**Pack Methods:** [PD.METHOD.007](../03-methods/PD.METHOD.007-environment-formation.md) (Environment Formation), the concept of Learner Culture in [PD.FORM.147](../02-domain-entities/formalizations/PD.FORM.147-learner-culture-as-admission.md), and [PD.METHOD.073](../03-methods/PD.METHOD.073-daily-development-slot-protection.md) (Daily Development Slot Protection).

**Pack anti-patterns:** [PD.FAIL.028](../05-failure-modes/PD.FAIL.028-social-environment-dependency.md) (Social Environment Dependency Cycle), [PD.FAIL.025](../05-failure-modes/PD.FAIL.025-indoctrination-default.md) (Indoctrination Default / Unexamined Beliefs), [PD.FAIL.012](../05-failure-modes/PD.FAIL.012-environment-driven-reading.md) (Environment-Driven Reading).

**FPF primary source:** `Engineering DPF Suite/HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md#hcd-7` — Arrange Providers, Access, Tools, and AI Support + `#hcd-8` — Build the Recursive Capability-Development Arrangement + `Engineering DPF Suite/MUSIC-AND-DANCE-PRACTICE-...-FRAMEWORK.md#mdpe-22` — Test a Support-Environment Change for a Music-or-Dance Practice (the closest structural analogue for Practice Environments outside music and dance) + `#hcd-17` — Deliberately Continue and Change HCD Culture (FPF @f6ee315, 8 September 2026).

**Signal:** The production system does not yet measure a direct signal. Its status stays "in development" until a Mentor requests it. This belongs in the program mapping and does not block the map.

**Applicable stages:** 1–5. The Environment matters at every stage.

**Status:** FPF specialization.

---

## Open questions

- Patterns 2 (Focus) and 5 (State Self-Regulation) have no direct FPF counterparts as of 8 September 2026. Revisit them at the next substantive comparison with upstream FPF, when the Personal Development Program is next reviewed, rather than on a fixed schedule.
- The program mapping (stage → pattern → signal → responsible role) belongs in `DS-my-strategy/docs/personal-dev-program-architecture.md`, not in this map.
> On 16 December 2026, the pack author decided to replace the references to the two removed Methods with references to Day Rhythm (PD.METHOD.012) for closing the day, Learner Culture (PD.FORM.147), and Daily Development Slot Protection (PD.METHOD.073). The wording awaits the pack author's confirmation.
> On 16 December 2026, the name of PD.METHOD.061 changed to "Session Three-Results Test." The wording awaits the pack author's confirmation.

