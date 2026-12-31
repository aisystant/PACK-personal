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
  before starting, record the actual time afterward, and link both to the work product.
  A specialization of PD.METHOD.001 for tracking work within a day.
---

# [PD.METHOD.036] Session Time Accounting

> **The pack author retired this method on 16 December 2026. Session Time Accounting duplicated established methods: [Day Rhythm (PD.METHOD.012)](PD.METHOD.012-day-rhythm.md) opens and closes a session with a result; [Role-Entry Ritual (PD.METHOD.090)](PD.METHOD.090-role-entry-ritual.md) uses a task, a work product, and a timer; [Session Three-Results Test (PD.METHOD.061)](PD.METHOD.061-session-three-results-test.md) checks a session against three results; and [Time Accounting (PD.METHOD.001)](PD.METHOD.001-time-accounting.md) records work intervals and the daily total. The pack author moved the only new step to [Planning (PD.METHOD.009)](PD.METHOD.009-planning.md), in the S2 program, topic 2, "All Commitments." That step estimates time before work, compares the estimate with the actual time, and adjusts the estimate for that type of work. The IWE multiplier remains an environment indicator in [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md), and Time Accounting (PD.METHOD.001) supplies the actual time.** The text below is retained unchanged as a historical record.

## Definition

This method records actual work time for a single session. It specializes [Time Accounting (PD.METHOD.001)](./PD.METHOD.001-time-accounting.md) for about 30 minutes to 3 hours of uninterrupted work on one work product. It records time at two points: **the estimated budget before work starts** and **the actual time after work ends**. Both entries use the same work product ID.

The method does NOT prescribe session length, break frequency, or focus techniques. Related methods cover these, including Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023).

## Purpose

| Function | Description |
|---------|----------|
| **Estimate calibration** | Comparing the initial estimate with the actual time provides feedback for future estimates |
| **Linking time to a work product** | WakaTime does not distinguish work on work product X from other activity. Manual recording fills that gap |
| **Cumulative accounting** | The sum of actual session times for a work product gives its final time budget |
| **Input for the IWE multiplier** | See [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) §6 (manual multiplier) |

## Forces

_Optional. The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Initial estimate ↔ independently recorded actual time | Estimate calibration depends on comparing the initial estimate with the actual time. Recording the estimate first creates an anchoring risk: at session close, the practitioner may unconsciously adjust the actual time to match the estimate instead of recording it independently. |
| Session granularity (≥30 min on one work product) ↔ multitasking in practice | The method requires one work product ID per session. "When it does not apply" explicitly lists rapid switching between work products (<15 min each). The session structure does not cover this way of working. |
| Actual session time (self-reported) ↔ WakaTime (automatically measured) | The distinction "Actual session time ≠ WakaTime" identifies two independent sources of time data for the same day. Point 3 treats a difference between them as a signal rather than assuming either source is the only correct one. |

## Protocol

### Point 1: Session Opening

Record these fields before starting work:

| Field | Description | Required? |
|------|----------|--------------|
| Work product ID | Work product identifier (WP-NNN or equivalent) | Yes |
| Estimated duration | Planned work time in hours, in 0.5-hour increments | Yes |
| Expected result | Artifact or intermediate state | Yes |
| Method | Method in use, if known | No |

If there is no work product ID before work starts, the session does not count under this method. Either (a) identify the work product before starting or (b) mark the session as "unplanned" and follow the WP Gate opening protocol.

### Point 2: Session Closing

Record these fields after work ends:

| Field | Description | Required? |
|------|----------|--------------|
| Work product ID | Same ID as at opening | Yes |
| Actual duration | Actual work time in hours | Yes |
| Result achieved | What the session actually produces (artifact or state) | Yes |
| Discrepancy | If the actual time differs from the estimate by >20%, give the reason in one line | Conditional |

An unexplained discrepancy of >20% indicates a poor estimate. Repeated discrepancies for the same type of work product signal that its baseline estimate needs recalibration.

### Point 3: Day Closing

Aggregate the day's sessions:

- `Closed budget` = `Σ budget(WP.status=closed during the day)` — the numerator of the IWE multiplier in PD.FORM.104.
- `Total actual session time` = `Σ actual time(sessions for the day)` — a source of time data independent of WakaTime.
- A discrepancy between `Total actual session time` and `WakaTime` for the day signals that either some sessions are missing from the record or WakaTime does not cover some work, such as non-coding work.

## Distinctions

| Distinction | Why it matters |
|------------|--------------|
| Session ≠ Pomodoro | A session is a unit for tracking work on a work product. A Pomodoro is a focus technique (25/5 min). A session can include a Pomodoro. |
| Estimate ≠ plan | An estimate records how long the work is expected to take. A plan records what the practitioner intends to do. A plan can exist without an estimate, but an estimate requires a work product. |
| Actual session time ≠ WakaTime | The practitioner reports actual time against a work product. WakaTime automatically measures time at the keyboard without linking it to a work product. See also [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md). |

## Bias-Annotation

_Optional. Where the practitioner's attention tends to drift. "Failure Modes" describes what can go wrong; this section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Explaining away discrepancies instead of tracking them as a signal | When actual time differs from the estimate by >20%, the practitioner focuses on filling in the reason field for that session. They miss the pattern of repeated discrepancies for the same type of work product, which should prompt a review of the baseline estimate. |
| Adding a missing work product ID after the fact instead of following the protocol | When there is no work product ID before the session, the practitioner starts work and adds the ID later. This skips both options the method specifies: identify the work product in advance or mark the session as "unplanned" through WP Gate. |

## Failure Modes

- [Time Accounting Confused with Discipline (PD.FAIL.002)](../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md) — confusing the recording of actual time with discipline. The method records work time; it does not prescribe it.

## Applicability

**When it applies:**
- Work splits into discrete sessions of ≥30 min on a single work product
- There is a place to record sessions (DayPlan, a chat, or a log)
- The accuracy of time estimates matters and needs calibration

**When it does not apply:**
- Long stretches of uninterrupted work with no natural boundaries
- Multitasking with rapid switching between work products (<15 min each)
- Exploratory or research work without a clear expected result

## Related Documents

- [Time Accounting (PD.METHOD.001)](./PD.METHOD.001-time-accounting.md) — parent method
- [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) — IWE multiplier (uses the method's output)
- [PD.FORM.065](../02-domain-entities/formalizations/PD.FORM.065-learner-time-budgets.md) — time budgets by stage (context for estimates)
- [Time Budget (PD.WP.001)](../04-work-products/PD.WP.001-time-budget.md) — method output

## SoTA Status

**Status:** `current`

**Basis:** Recording work in discrete sessions and linking it to an artifact or task is an established engineering practice (timesheets, JIRA work logs, and Pomodoro with a task list). The IWE specialization records both the estimate and the actual time to support calibration.

**Review criterion:** The status changes to `deprecated-interpretation` if (a) the environment automatically links time to work products with >85% accuracy (using a file open detector and AI inference), or (b) a series of sessions shows that manually recording both values does not improve estimate accuracy by more than 10%.

---

> 23 July 2026 — The method card moved to an expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method and moved the time estimation step to Planning (PD.METHOD.009).

