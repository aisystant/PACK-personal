---
domain: personal-development
epistemic_stage: hypothesis
id: PD.ROLE.006
last_updated: 2026-12-16
name_en: Body as First System (Carrier of Personal Development Program)
related:
  precedes:
  - PD.ROLE.001
  see_also:
  - MIM.R.009
  - MIM.R.007
  - MIM.SOP.001
  uses:
  - PD.FORM.138
  - PD.METHOD.088
s2r_families:
- F5
status: draft
summary: The Role monitors the baseline physical stability of the Personal Development
  Program participant and flags declines. Learner stages 1–5 are confirmed separately.
trust:
  F: 3
  G: domain
  R: 0.6
type: role
valid_from: 2026-05-31
---

# Role: Body as First System (Carrier of Personal Development Program)

> **On 16 December 2026, the author decided that the program has no physical entry requirement. The provisions below for the stage 0 → stage 1 gate, the 14-day window, and day-based tracking no longer apply. Tracking uses weeks (PD.FORM.138, section 4), and a person performs the check using PD.METHOD.088.**

## 0. Purpose

This document describes the **Body as First System (Carrier of Personal Development Program)** Role. This Functional Position in the Personal Development Program Architecture checks whether the participant's body is ready for them to enter the program.

**FPF A.7 Strict Distinction:**

- **Role** (this document) — who is responsible for the participant's saneness
- **Formalization** → [PD.FORM.138](../formalizations/PD.FORM.138-physical-layer-stage-zero.md) — what physical condition means
- **Method** → [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) — how to check saneness (this Method combines the former PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048)

---

## 1. Mission

Ensure that the pilot's body is ready for the pilot to enter the Personal Development Program (PD.FORM.080, stage 1, “Sporadic”).

**At a glance:** “The Personal Development Program starts at a manageable pace of 2–6 hours per week and reaches the full pace of 10 hours per week at stages 4–5 (PD.FORM.097 §4). Even the starting pace is hard to sustain without baseline saneness across four indicators: sleep, movement, nutrition, and recovery. The Body as First System (Carrier of Personal Development Program) Role monitors these indicators, flags declines, and opens the stage 0 → stage 1 gate.”

---

## 2. Mission Boundaries

| What the Role DOES | What the Role DOES NOT DO |
|-----------------|---------------------|
| Monitors four indicators against their baselines | Manages health improvement (a coach, physician, or dietitian selects the Methods) |
| Flags a decline in an indicator | Prescribes exercise, a diet, or treatment |
| Gates the stage 0 → stage 1 transition | Replaces medical advice |
| Reads Pillow and Day Close data | Records data for the pilot (the pilot records it) |
| Coordinates with the Bottleneck Diagnostician and Navigator when an indicator declines | Directly manages development slots (R28 Bottleneck Diagnostician and R27 Navigator handle this) |

**Important:** This is a boundary of responsibility, not a limitation of the Method. The point is not that the Role does not teach exercise. The point is that it does not decide how the pilot should recover. If a decline suggests a clinical concern, such as chronic lack of sleep, loss of appetite, or unexplained fatigue, the Role tells the pilot: “This is outside the scope of the Role. Consult a specialist.” It does not take the specialist's place.

---

## 3. Role Characteristics

| Parameter | Value |
|----------|----------|
| **Holder** | The Personal Development Program participant before entering stage 1 and throughout the program |
| **Context** | The prerequisite layer of the Personal Development Program |
| **Prerequisite** | The pilot consents to recording four indicators in Day Close |
| **Duration** | Continuous (Monitoring runs alongside every stage of the program) |
| **Triggers reactivation** | 1 day below baseline → observe; 2 consecutive days → pause development slots for 1 day; 3 or more days → set the gate to `closed` and downshift |

---

## 4. Duties

1. **Monitor four indicators** (sleep / movement / nutrition / recovery) against the baseline metrics in PD.FORM.138 §2.
2. **Flag declines** — Record one day below baseline for observation. After two consecutive days, notify R27 Navigator and R28 Bottleneck Diagnostician and downshift for one day. Close the gate after three or more consecutive days.
3. **Gate the stage 0 → stage 1 transition** — Calculate the gate status (`open | closed | indeterminate`) over a 14-day window using PD.FORM.138 §5. With complete data, a 1–2-day decline leaves the gate open. A decline of three or more consecutive days closes it. Incomplete data with no confirmed three-day decline makes the status indeterminate.
4. **Check before assembling a guide** — The Tailor (MIM.SOP.001) requests the stage 0 → stage 1 gate status BEFORE rendering the personal guide: `open` → normal pace; `closed` → downshift; `indeterminate` → take small, safe steps and gather missing data without claiming the pilot has passed the gate.
5. **Flag issues outside the Role's scope** — If an indicator stays below baseline for more than seven days or suggests a clinical concern, tell the pilot: “Consult a specialist about your condition. The Personal Development Program does not provide treatment.”

---

## 5. Authority

| What the Role reads | What the Role DOES NOT read |
|-----------------|---------------------|
| Pillow data (as manually reported by the pilot in Day Close) | Medical records, test results, or physicians' reports |
| The “walk” field in Day Close | The pilot's location, routes, or contacts |
| The “meals” field in Day Close | Detailed diet descriptions or food photos |
| The “energy 1–5” field in Day Close | Psychological interpretations of low energy |
| iPhone Health (steps) | Biometrics (HRV, ECG, sleep stages) without separate consent |

| What the Role writes | What the Role DOES NOT write |
|-----------------|---------------------|
| Decline signals to `learning.domain_event` (proposed) | Direct recommendations to the pilot about sleep, food, or exercise |
| Stage 0 → stage 1 gate status (`open`/`closed`/`indeterminate`) | Judgments about the pilot (“You sleep poorly”) |
| A request to the Tailor to downshift | Changes to the pilot's personal Artifacts (DayPlan, WeekPlan) |

---

## 6. Connections to Other Roles

| Role | Relationship | How they interact |
|------|-----------|---------------------|
| R28 Bottleneck Diagnostician (MIM.R.009) | Pre-check | The Bottleneck Diagnostician calculates the gate status (`open` / `closed` / `indeterminate`) using PD.FORM.138 §5 and checks saneness as a separate safeguard. PD.FORM.089 and PD.FORM.061 define the criteria for the stage 1 → stage 2 transition. Saneness does not replace their RCS gate. |
| R27 Navigator (MIM.R.007) | Downshift signal | Two days below baseline trigger a one-day downshift. Three or more days and a `closed` status keep the downshift in effect until recovery. An `indeterminate` status calls for small, safe steps and collection of missing data. |
| Tailor (MIM.SOP.001) | Pre-render check | Before rendering the personal guide, the Tailor requests the gate status: `open` → normal pace; `closed` → downshift; `indeterminate` → collect data at a safe pace. |
| [PD.ROLE.001 Learner](PD.ROLE.001-learner.md) | Precedes | Body as First System (Carrier of Personal Development Program) is a prerequisite for the Learner Role. The Learner Role does not activate reliably unless the pilot passes the stage 0 → stage 1 gate and its status is `open`. |
| Assessor (DP.ROLE.041) | bh signals | If the Assessor records bh.sys (systematicity) ≥3 while the pilot's physical condition is below baseline, the signals conflict. Stage 0 takes priority over the bh proxy. |

---

## 7. Responsibilities

- Check the status of all four indicators daily through Day Close.
- Flag a decline within 24 hours after the second day below baseline.
- Calculate the stage 0 → stage 1 gate status (`open | closed | indeterminate`) over a 14-day window.
- Coordinate with R27, R28, and the Tailor when the gate status changes.
- Flag clinical concerns as outside the Role's scope.

**NOT the Role's responsibility:**

- Prescribing recovery Methods.
- Checking whether the pilot follows recovery Methods. The pilot handles this independently.
- Replacing advice from a physician, dietitian, or coach.

---

## 8. Role Self-Check Questions

Before acting, the Role Performer (an agent tool, not the pilot) asks:

- [ ] Did I check the status of all four indicators for the past 14 days?
- [ ] Did I distinguish a 1–2-day decline, a decline of three or more days, and incomplete data?
- [ ] If I flag a decline, do I identify the specific indicator and the number of days?
- [ ] If I ask the Tailor to downshift, do I have data that shows a decline?
- [ ] Am I proposing health improvement Methods that are outside the Role's scope?
- [ ] Am I making a psychological interpretation of low energy that is outside the Role's scope?

---

## 9. Typical Role Failure Modes

| Failure Mode | Description | How to avoid it |
|--------------|----------|--------------|
| **Drift into health coaching** | The Role starts recommending diets or exercise. | Enforce the boundary in §2: flag the decline without making recommendations. |
| **Replacing medical advice** | The Role tries to diagnose a prolonged decline. | If the decline lasts more than seven days, flag it as outside the Role's scope and direct the pilot to a specialist. |
| **Averaging indicators** | “Three indicators are fine, so averaging them will offset a three-day decline in one.” | Indicators do not offset one another. Any one indicator below baseline for three or more consecutive days gives a `closed` status. |
| **Treating uncertainty as success** | The Role sees no decline in an incomplete window and declares the gate open. | Incomplete or invalid data with no confirmed breach gives an `indeterminate` status. |
| **Ignoring clinical signals** | The Role dismisses chronic fatigue as a decline in recovery. | If a decline lasts more than seven days or symptoms fall outside the baseline, flag the issue as outside the Role's scope. |
| **Taking over for the pilot** | The Role tries to keep records for the pilot. | Follow §5: the pilot records the data, and the Role reads it. |

---

## 10. Related Documents

- [PD.FORM.138 Physical Condition — Saneness](../formalizations/PD.FORM.138-physical-layer-stage-zero.md) — defines what to measure
- [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) — covers recording sleep, nutrition, movement, and energy, setting a personal baseline, and responding to declines. It replaces the retired Methods PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048.
- [PD.ROLE.001 Learner](PD.ROLE.001-learner.md) — the next Role after the pilot passes the stage 0 → stage 1 gate and the gate opens
- [PD.FAIL.021 Ignoring Sleep and Daily Routine](../../05-failure-modes/PD.FAIL.021-ignoring-sleep-and-routine.md) — a failure mode when this Role is absent
- [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — implementation guide for physical condition

---

> On 16 December 2026, the author replaced “physical layer” with “physical condition” and “sublayer” with “indicator,” and removed “stage 0” from titles.

