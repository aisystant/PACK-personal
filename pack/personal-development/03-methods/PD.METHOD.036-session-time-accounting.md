---
created: 2026-05-17
id: PD.METHOD.036
last_updated: 2026-12-16
name: Session Time Accounting
related:
  produces:
  - PD.WP.001
  see_also:
  - PD.METHOD.023
  specializes:
  - PD.METHOD.001
  uses:
  - PD.FORM.104
  - PD.FORM.065
sota: current
status: deprecated
summary: A method for recording actual work time by session. Estimate the time budget
  before starting, record the actual time afterward, and link both to the Work Product.
  A specialization of PD.METHOD.001 for day-level tracking.
---

# [PD.METHOD.036] Session Time Accounting

> **The pack author retired this method on 16 December 2026. Session Time Accounting duplicates established methods: opening a session and closing it with a result ([Day Rhythm, PD.METHOD.012](PD.METHOD.012-day-rhythm.md)); entering a Role with a task, a Work Product, and a timer ([Role Entry Ritual, PD.METHOD.090](PD.METHOD.090-role-entry-ritual.md)); checking a session against three results ([Session Three-Results Test, PD.METHOD.061](PD.METHOD.061-session-three-results-test.md)); and recording work intervals and the daily total ([Time Accounting, PD.METHOD.001](PD.METHOD.001-time-accounting.md)). The pack author moved the only new step to [Planning, PD.METHOD.009](PD.METHOD.009-planning.md) (S2 program, topic 2, “All Commitments”): estimate time before work, compare the estimate with actual time, and adjust the estimate for that type of work. The IWE multiplier remains an Environment indicator in [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md). Time Accounting (PD.METHOD.001) supplies the actual time.** The text below remains unchanged as a historical record.

## Definition

This method records actual work time by session. It specializes [Time Accounting, PD.METHOD.001](./PD.METHOD.001-time-accounting.md) for a single session (about 30 minutes to 3 hours of continuous work on one Work Product). It records two values: **the estimated time budget before work** and **the actual time after work**. Both link to the Work Product ID.

The method does NOT prescribe session length, break frequency, or a focus technique. These are covered by related methods, such as Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023).

## Purpose

| Function | Description |
|----------|-------------|
| **Estimate calibration** | Comparing the initial estimate with the actual time provides feedback for future estimates. |
| **Linking time to a Work Product** | WakaTime does not distinguish work on a specific Work Product from other activity. Manual recording fills that gap. |
| **Cumulative tracking** | The sum of actual session times for a Work Product gives its total time cost. |
| **Multiplier input** | See [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) §6 (manual multiplier). |

## Forces

_(Optional)_ Competing pressures the method balances.

| Force | Tension |
|-------|---------|
| Upfront estimate ↔ unbiased record of actual time | Calibration depends on comparing the initial estimate with the actual time. But recording the estimate first creates an anchoring risk: at session close, the practitioner may unconsciously adjust the actual time to match the estimate instead of recording it independently. |
| Session granularity (≥30 minutes on one Work Product) ↔ multitasking in practice | The method requires one Work Product ID per session. The “When it does not apply” section explicitly excludes rapid switching between Work Products (<15 minutes each). The session structure does not accommodate that pattern. |
| Actual session time (pilot's report) ↔ WakaTime (automated measurement) | The distinction “Actual session time ≠ WakaTime” identifies two independent sources of tracked time for the same day. Point 3 treats a discrepancy as a signal rather than assuming one source is correct. |

## Protocol

### Point 1: Session Opening

Record the following before work starts:

| Field | Description | Required? |
|-------|-------------|-----------|
| Work Product ID | Work Product identifier (WP-NNN or equivalent) | Yes |
| Estimated duration | Planned work time in hours (0.5-hour increments) | Yes |
| Expected result | Artifact or intermediate state | Yes |
| Method | Method in use, if known | No |

If you do not identify the Work Product before starting, the session does not count as work under this method. Either (a) identify the Work Product before starting or (b) mark the session as “unplanned” and follow the WP Gate opening protocol.

### Point 2: Session Closing

Record the following after work ends:

| Field | Description | Required? |
|-------|-------------|-----------|
| Work Product ID | Same ID as at Opening | Yes |
| Actual duration | Actual work time in hours | Yes |
| Result achieved | What the work actually produced (Artifact / state) | Yes |
| Discrepancy | If actual time differs from the estimate by >20%, give the reason in one line. | Conditional |

An unexplained discrepancy of >20% signals a poor estimate. Repeated discrepancies for the same type of Work Product signal that you need to recalibrate its baseline estimate.

### Point 3: Day Close

Aggregate the day's sessions:

- `Closed budget` = `Σ budget(Work Products closed during the day)` — the numerator of the multiplier in PD.FORM.104.
- `Total actual session time` = `Σ actual time(day's sessions)` — a source of tracked time independent of WakaTime.
- A discrepancy between `Total actual session time` and `WakaTime` for the day indicates that some sessions may be missing or WakaTime may not cover some work, such as non-coding work.

## Distinctions

| Distinction | Why it matters |
|-------------|----------------|
| Session ≠ Pomodoro | A session is a unit for tracking work on a Work Product. A Pomodoro is a focus technique (25/5 minutes). A session can include a Pomodoro. |
| Estimate ≠ plan | An estimate records how long you expect the work to take. A plan records what you intend to do. You can have a plan without an estimate, but you cannot make an estimate under this method without a Work Product. |
| Actual session time ≠ WakaTime | The pilot reports actual session time and links it to a Work Product. WakaTime automatically measures time at the keyboard without that link. See also [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md). |

## Bias-Annotation

_(Optional)_ Where the Practitioner's attention tends to drift. “Failure Modes” describes what can go wrong. This section describes where attention drifts.

| Bias | Direction of distortion |
|------|--------------------------|
| Explaining discrepancies away instead of tracking them as a signal | When actual time differs from the estimate by >20%, attention shifts to filling in the “reason” field for that session. The Practitioner overlooks recurring discrepancies for the same type of Work Product, which should prompt a review of the baseline estimate. |
| Adding a missing Work Product ID after the fact instead of following the Protocol | If there is no Work Product ID at the start, the Practitioner tends to start work and add the ID later. This bypasses both options in the method: identify the Work Product up front or mark the session as “unplanned” through WP Gate. |

## Failure Modes

- [Time Accounting Confused with Discipline, PD.FAIL.002](../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md) — confusing the recording of actual time with Discipline. The method records work time. It does not prescribe how to work.

## Applicability

**When it applies:**
- Work breaks down into discrete sessions of ≥30 minutes on one Work Product.
- You have a place to record sessions (DayPlan, a chat, or a log).
- Estimate accuracy matters and you need to calibrate estimates.

**When it does not apply:**
- Long stretches of continuous work with no natural boundaries.
- Rapid switching between Work Products (<15 minutes each).
- Exploratory or research work with no clear expected result.

## Related Documents

- [Time Accounting, PD.METHOD.001](./PD.METHOD.001-time-accounting.md) — parent Method
- [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) — IWE multiplier (uses the Method's output)
- [PD.FORM.065](../02-domain-entities/formalizations/PD.FORM.065-learner-time-budgets.md) — time budgets by Mastery stage (context for estimates)
- [Time Budget, PD.WP.001](../04-work-products/PD.WP.001-time-budget.md) — Method output

## SoTA Status

**Status:** `current`

**Basis:** Recording work in discrete sessions and linking it to an Artifact or task is an established engineering practice. Examples include timesheets, JIRA work logs, and Pomodoro timers paired with to-do lists. The IWE specialization records both estimated and actual time to calibrate estimates.

**Review criterion:** The status changes to `deprecated-interpretation` if (a) the Environment automatically links time to Work Products with >85% accuracy (file-open detection + AI inference), or (b) a series of sessions shows that manually recording both values does not improve estimate accuracy by more than 10%.

---

> 23 July 2026 — The Method card moved to the extended format (Forces + Bias-Annotation). Reference Template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the Method. The time estimation step moved to Planning (PD.METHOD.009).

