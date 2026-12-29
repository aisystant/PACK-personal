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
summary: A method for recording work time by session. Estimate the time budget before
  starting, log the actual time afterward, and link both to the work product. This
  specialization of PD.METHOD.001 supports day-level accounting.
---

# [PD.METHOD.036] Session Time Accounting

> **The pack author retired Session Time Accounting on 16 December 2026. It duplicated established methods: opening and closing a session with a result in Day Rhythm ([PD.METHOD.012](PD.METHOD.012-day-rhythm.md)); naming the task and work product and setting a timer in Role Entry Ritual ([PD.METHOD.090](PD.METHOD.090-role-entry-ritual.md)); checking the session against three results in Session Three-Results Test ([PD.METHOD.061](PD.METHOD.061-session-three-results-test.md)); and logging time intervals and totaling them at the end of the day in Time Accounting ([PD.METHOD.001](PD.METHOD.001-time-accounting.md)). The only new step was to estimate the time before starting, compare the estimate with the actual time, and adjust the estimate for that type of work. That step moved to Planning ([PD.METHOD.009](PD.METHOD.009-planning.md), S2 program, Topic 2, “All Commitments”). The IWE multiplier remains an environment indicator in [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md). Time Accounting (PD.METHOD.001) supplies the actual time.** The text below remains unchanged as a historical record.

## Definition

Session Time Accounting is a specialization of [Time Accounting (PD.METHOD.001)](./PD.METHOD.001-time-accounting.md) for a single session: about 30 minutes to 3 hours of continuous work on one work product. You record time at two points: **the estimated time budget before you start** and **the actual time after you finish**. Link both to the work product ID.

The method does NOT prescribe how long a session lasts, how often you take breaks, or which focus technique you use. Related methods cover those questions, such as Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023).

## Purpose

| Function | Description |
|----------|-------------|
| **Calibrate estimates** | Compare the initial estimate with the actual time to improve future estimates. |
| **Link time to a work product** | WakaTime does not distinguish work on a specific work product from other activity. Manual logging fills that gap. |
| **Track cumulative time** | Add up the actual time from all sessions on a work product to get its total time spent. |
| **Supply data for the multiplier** | See [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) §6 (manual multiplier). |

## Forces

_Optional. The competing pressures this method balances._

| Force | Tension |
|-------|---------|
| Initial estimate ↔ unbiased record of actual time | Calibration depends on comparing the estimate with the actual time. But writing down the estimate first can anchor you to it. At session close, you may unconsciously make the actual time fit the estimate instead of recording it independently. |
| Session granularity (≥30 min on one work product) ↔ multitasking in practice | The method requires one work product ID per session. The “When it does not apply” section explicitly excludes rapid switching between work products (<15 min on each). The session structure does not cover that way of working. |
| Actual session time (practitioner report) ↔ WakaTime (automated measurement) | The distinction “Actual session time ≠ WakaTime” identifies two independent sources of logged time for the same day. At Step 3, check the difference as a signal rather than treating either source as the only correct one. |

## Protocol

### Step 1: Open the session

Record the following before you start:

| Field | Description | Required? |
|-------|-------------|-----------|
| Work product ID | Identifier of the work product (WP-NNN or equivalent) | Yes |
| Estimated duration | Planned time in hours, in 0.5-hour increments | Yes |
| Expected result | An artifact or intermediate state | Yes |
| Method | The method you use, if known | No |

If you do not identify the work product before starting, the session does not count as work under this method. Either (a) identify the work product before starting or (b) mark the session as “unplanned” and follow the WP Gate opening protocol.

### Step 2: Close the session

Record the following when you finish:

| Field | Description | Required? |
|-------|-------------|-----------|
| Work product ID | The same ID you record at opening | Yes |
| Actual duration | Time spent working, in hours | Yes |
| Result achieved | The artifact or state you actually produce | Yes |
| Discrepancy | If the actual time differs from the estimate by >20%, give the reason in one line. | Conditional |

An unexplained discrepancy of >20% signals a low-quality estimate. If discrepancies recur for one type of work product, recalibrate the baseline estimate for that type.

### Step 3: Close the day

Aggregate the day's sessions:

- `Budget for closed work products` = `Σ budget(work products with status=closed during the day)` — the numerator of the multiplier in PD.FORM.104.
- `Total actual session time` = `Σ actual time(sessions for the day)` — a source of logged time independent of WakaTime.
- A difference between `Total actual session time` and `WakaTime` for the day is a signal: either some sessions are missing from the log or WakaTime does not capture some of the work, such as non-coding work.

## Distinctions

| Distinction | Why it matters |
|-------------|----------------|
| Session ≠ Pomodoro | A session is a unit for tracking work on a work product. A Pomodoro is a focus technique (25 minutes of work, 5 minutes of rest). A Pomodoro can fit inside a session. |
| Estimate ≠ plan | An estimate records how long you expect the work to take. A plan records what you intend to do. You can have a plan without an estimate, but an estimate needs a work product. |
| Actual session time ≠ WakaTime | The practitioner reports actual time and links it to a work product. WakaTime measures time at the keyboard automatically and does not link it to a work product. See also [DP.FM.036](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/05-failure-modes/DP.FM.036-wakatime-coding-time-bias.md). |

## Bias-Annotation

_Optional. Where the practitioner's attention tends to drift. Unlike “Failure Modes,” which describes what can go wrong, this section describes what draws attention away._

| Bias | Direction of distortion |
|------|-------------------------|
| Explaining away discrepancies instead of tracking them as a signal | When the actual time differs from the estimate by >20%, you focus on filling in the “reason” field as a one-time explanation. You miss the recurring discrepancies for a type of work product that should prompt you to revise its baseline estimate. |
| Adding a work product ID after the fact instead of following the protocol | When you do not have a work product ID before starting, you may start anyway and add an ID later. This skips both options the method specifies: identify the work product in advance or mark the session as “unplanned” through WP Gate. |

## Failure Modes

- [PD.FAIL.002 — Time Accounting Confused with Discipline](../05-failure-modes/PD.FAIL.002-time-accounting-is-discipline.md). The method records what happens. It does not prescribe what to do.

## Applicability

**When it applies:**
- You can divide work into distinct sessions of ≥30 minutes, each on one work product.
- You have somewhere to record the time, such as DayPlan, a chat, or a log.
- You need to assess the quality of your time estimates and calibrate them.

**When it does not apply:**
- Long stretches of continuous work without natural boundaries
- Multitasking with rapid switching between work products (<15 min on each)
- Exploratory or research work without a clear expected result

## Related documents

- [PD.METHOD.001](./PD.METHOD.001-time-accounting.md) — Time Accounting, the parent method
- [PD.FORM.104](../02-domain-entities/formalizations/PD.FORM.104-iwe-multiplier.md) — IWE multiplier, which uses the method's output
- [PD.FORM.065](../02-domain-entities/formalizations/PD.FORM.065-learner-time-budgets.md) — time budgets by stage, which provide context for estimates
- [PD.WP.001](../04-work-products/PD.WP.001-time-budget.md) — Time Budget, the method's output

## SoTA Status

**Status:** `current`

**Basis:** Logging work in distinct sessions against an artifact or task is an established engineering practice. Examples include timesheets, Jira work logs, and Pomodoros paired with a to-do list. The IWE specialization adds two records, estimated time and actual time, to calibrate estimates.

**Review criterion:** The status changes to `deprecated-interpretation` if either (a) the environment links time to work products automatically with >85% accuracy using file-open detection and AI inference or (b) a series of sessions shows that manually logging both values does not improve estimate accuracy by more than 10%.

---

> 23 July 2026 — The card moved to an expanded format that includes Forces and Bias-Annotation. Format reference: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — The pack author retired the method and moved the time estimation step to Planning (PD.METHOD.009).

