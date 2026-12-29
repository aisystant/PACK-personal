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
summary: A method for recording time spent in a session. Estimate the time before
  work starts, record the actual time afterward, and link both to the work product.
  A specialization of PD.METHOD.001 for day-to-day use.
---

# [PD.METHOD.036] Session Time Accounting

> **The author retired this method on 16 December 2026. Session Time Accounting duplicates established methods: opening and closing a session with a result ([PD.METHOD.012 Day Rhythm](PD.METHOD.012-day-rhythm.md)), entering a role with a task, a work product, and a timer ([PD.METHOD.090 Role Entry Ritual](PD.METHOD.090-role-entry-ritual.md)), checking a session against three results ([PD.METHOD.061 Session Three-Results Test](PD.METHOD.061-session-three-results-test.md)), and recording work intervals and daily totals ([PD.METHOD.001 Time Accounting](PD.METHOD.001-time-accounting.md)). The author moved the only new step to [PD.METHOD.009 Planning](PD.METHOD.009-planning.md) (S2 program, topic 2, "All Commitments"). That step is to estimate time before work, compare the estimate with the actual time, and adjust future estimates for that type of work. The IWE multiplier remains an indicator of the environment in [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md). Time Accounting (PD.METHOD.001) provides the actual times.** The text below remains unchanged as a historical record.

## Definition

This method records the actual time spent in a session. It specializes [PD.METHOD.001 Time Accounting](./PD.METHOD.001-time-accounting.md) for a single session (about 30 minutes to 3 hours of uninterrupted work on one work product). It records two things: **the time estimate before work starts** and **the actual time afterward**. Both records use the same work product ID.

The method does NOT prescribe session length, break frequency, or focus techniques. Related methods cover those topics (PD.METHOD.023 Weekly Identification and Removal of a Stream Bottleneck).

## Purpose

| Function | Description |
|---------|----------|
| **Estimate calibration** | Comparing the estimate with the actual time provides feedback for future estimates. |
| **Linking time to a work product** | WakaTime does not distinguish work on a specific work product from other activity. Manual recording fills that gap. |
| **Cumulative accounting** | The sum of actual session times for a work product gives its final Time Budget. |
| **Input to the multiplier** | See [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md), §6 (manual multiplier). |

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Upfront estimate ↔ unbiased record of actual time | Calibration depends on comparing the estimate with the actual time. But recording the estimate first creates an anchoring risk: when closing the session, the practitioner may unconsciously adjust the recorded time to match the estimate instead of recording it independently. |
| Session granularity (≥30 minutes on one work product) ↔ multitasking in practice | The method requires one work product ID per session. The "When it does not apply" section explicitly excludes multitasking with rapid switching between work products (<15 minutes on each). The session structure does not accommodate that way of working. |
| Actual session time (practitioner report) ↔ WakaTime (automated measurement) | The distinction "Actual session time ≠ WakaTime" identifies two independent sources for time accounting on the same day. Step 3 treats a discrepancy as a signal to investigate, not a reason to choose one source as the only correct one. |

## Protocol

### Step 1: Session Opening

Record these fields before starting work:

| Field | Description | Required? |
|------|----------|--------------|
| Work product ID | Identifier of the work product (WP-NNN or equivalent) | Yes |
| Estimated duration | Planned time in hours, in 0.5-hour increments | Yes |
| Expected result | Artifact or intermediate state | Yes |
| Method | Method to use, if known | No |

If you do not identify the work product before starting, the session does not count under this method. Either (a) identify the work product before starting or (b) mark the session as "unplanned" and follow the WP Gate opening protocol.

### Step 2: Session Closing

Record these fields when the session ends:

| Field | Description | Required? |
|------|----------|--------------|
| Work product ID | Same as at opening | Yes |
| Actual duration | Actual time spent working, in hours | Yes |
| Result achieved | Actual outcome (artifact or state) | Yes |
| Discrepancy | If the actual duration differs from the estimate by more than 20%, give the reason in one line. | Conditional |

A discrepancy of more than 20% without an explanation signals a poor estimate. Repeated discrepancies for the same type of work product signal that you need to recalibrate the baseline estimate for that type.

### Step 3: Day Close

Aggregate the day's sessions:

- `Closed budget` = `Σ budget(work products whose status becomes closed during the day)` — the numerator of the multiplier in PD.FORM.104.
- `Total actual session time` = `Σ actual time(sessions for the day)` — a source for time accounting independent of WakaTime.
- A daily discrepancy between `Total actual session time` and `WakaTime` signals either that some sessions are missing or that WakaTime does not capture some work, such as non-coding work.

## Distinctions

| Distinction | Why it matters |
|------------|--------------|
| Session ≠ pomodoro | A session is a unit for tracking work on a work product. A pomodoro is a focus technique (25 minutes of work, 5 minutes of rest). A pomodoro can fit inside a session. |
| Estimate ≠ plan | An estimate records how long you expect the work to take. A plan records what you intend to do. You can have a plan without an estimate, but under this method an estimate must refer to a work product. |
| Actual session time ≠ WakaTime | The practitioner reports actual session time against a work product. WakaTime automatically measures time at the keyboard without linking it to a work product. See also [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md). |

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. "Failure Modes" covers what goes wrong; this section covers what draws attention away._

| Bias | Direction of distortion |
|------|--------------------------|
| Explaining discrepancies instead of tracking them as a signal | When the actual time differs from the estimate by more than 20%, attention shifts to filling in the reason as a one-off explanation. The practitioner loses sight of recurring discrepancies for the same type of work product. Under the method, that pattern calls for revising the baseline estimate. |
| Adding a work product ID after the fact instead of following the protocol | When there is no work product ID at the start, the practitioner tends to start working and add the ID later. This skips both options in the method: identify the work product in advance or mark the session as "unplanned" through WP Gate. |

## Failure Modes

- [PD.FAIL.002 Time Accounting Confused with Discipline](../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md) — confusing the recording of actual time with discipline. The method records what happens; it does not prescribe behavior.

## Applicability

**When it applies:**
- Work breaks into distinct sessions of at least 30 minutes on one work product.
- There is a place to record the data, such as DayPlan, a chat, or a log.
- Estimate accuracy matters and requires calibration.

**When it does not apply:**
- Long stretches of uninterrupted work with no natural boundaries.
- Multitasking with rapid switching between work products (<15 minutes on each).
- Exploratory or research work with no clear expected result.

## Related Documents

- [PD.METHOD.001 Time Accounting](./PD.METHOD.001-time-accounting.md) — parent method
- [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) — IWE multiplier (uses the method's output)
- [PD.FORM.065](../02-domain-entities/formalizations/PD.FORM.065-learner-time-budgets.md) — Time Budgets by stage (context for estimates)
- [PD.WP.001 Time Budget](../04-work-products/PD.WP.001-time-budget.md) — method output

## SoTA Status

**Status:** `current`

**Basis:** Recording work in discrete sessions and linking it to an artifact or task is an established engineering practice. Examples include timesheets, Jira work logs, and Pomodoro timers paired with to-do lists. The IWE specialization adds two records for calibration: estimated time and actual time.

**Review criterion:** The status changes to `deprecated-interpretation` if either (a) the environment automatically links time to work products with >85% accuracy (using file-open detection and AI inference), or (b) a series of sessions shows that manually recording both values improves estimate accuracy by no more than 10%.

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The author retired the method and moved the time estimation step to PD.METHOD.009 Planning.

