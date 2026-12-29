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
summary: The role monitors the baseline physical stability of the Personal Development
  (LR) participant and flags declines. Learner stages 1–5 are confirmed separately.
trust:
  F: 3
  G: domain
  R: 0.6
type: role
valid_from: 2026-05-31
---

# Role: Body as First System (Carrier of Personal Development Program)

> **Author's decision on 16 December 2026: The program has no physical entry requirement. The stage 0 → stage 1 gate, the 14-day window, and the day-based counting rules below no longer apply. Count by week (PD.FORM.138, section 4). A person performs the check using PD.METHOD.088.**

## 0. Purpose

This document describes the **Body as First System (Carrier of Personal Development Program)** role. It is a functional position in the architecture of the Personal Development (LR) program. It checks whether the participant's body is ready for program entry.

**FPF A.7 Strict Distinction:**

- **Role** (this document) — who is responsible for checking whether the participant's physical condition is adequate
- **Formalization** → [PD.FORM.138](../formalizations/PD.FORM.138-physical-layer-stage-zero.md) — what physical condition means
- **Method** → [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) — how to check whether physical condition is adequate (this method combines the former methods numbered 046–048)

---

## 1. Mission

Ensure that the practitioner's body is ready for entry into the Personal Development program (PD.FORM.080, stage 1, "Occasional").

**At a glance:** "The Personal Development program starts at a manageable pace of 2–6 hours per week and reaches the full pace of 10 hours per week at stages 4–5 (PD.FORM.097 §4). Even the starting pace is hard to maintain without meeting the baseline for four indicators: sleep, movement, nutrition, and recovery. The Body as First System (Carrier of Personal Development Program) role monitors these indicators, flags declines, and opens the stage 0 → stage 1 gate."

---

## 2. Mission Boundaries

| What the role DOES | What the role DOES NOT DO |
|--------------------|----------------------------|
| Monitors four indicators against their baselines | Manages health improvement (a coach, physician, or dietitian provides the methods) |
| Flags an indicator that falls below baseline | Prescribes exercise, diet, or treatment |
| Controls the stage 0 → stage 1 gate | Replaces medical advice |
| Reads Pillow and Day Close data | Records data for the practitioner (the practitioner records it) |
| Coordinates with the diagnostician and navigator when an indicator falls below baseline | Directly manages daily development slots (R28 Diagnostician and R27 Navigator handle this) |

**Important:** This boundary concerns the role ("the role does not decide how the practitioner should recover"), not the method ("the physical condition check does not teach anyone how to exercise"). If the decline raises a clinical concern, such as chronic sleep deprivation, loss of appetite, or unexplained fatigue, the role tells the practitioner, "This is outside the role's scope. Consult a specialist." The role does not take the specialist's place.

---

## 3. Role Characteristics

| Parameter | Value |
|-----------|-------|
| **Holder** | The Personal Development participant, before stage 1 and throughout the program |
| **Context** | The prerequisite layer of the Personal Development program |
| **Prerequisite** | The practitioner consents to recording the four indicators in Day Close |
| **Duration** | Continuous (monitoring runs alongside every program stage) |
| **Triggers reactivation** | 1 day below baseline → monitor; 2 consecutive days → pause daily development slots for 1 day; ≥3 days → set the gate to `closed` and reduce the pace |

---

## 4. Responsibilities

1. **Monitor four indicators** (sleep / movement / nutrition / recovery) using the baseline metrics in PD.FORM.138 §2.
2. **Flag declines** — Log 1 day below baseline for monitoring. After 2 consecutive days, notify the R27 Navigator and the R28 Diagnostician and reduce the pace for 1 day. Close the gate after ≥3 consecutive days.
3. **Determine the stage 0 → stage 1 gate status** — Use the 14-day window to determine whether the gate is `open | closed | indeterminate`, as specified in PD.FORM.138 §5. With a complete window, a short decline of 1–2 days leaves the gate open. A decline of ≥3 consecutive days closes it. Incomplete data with no known three-day decline yields `indeterminate`.
4. **Run a pre-check when assembling the guide** — The tailor (MIM.SOP.001) requests the stage 0 → stage 1 gate status BEFORE rendering the personal guide: `open` → normal pace; `closed` → reduced pace; `indeterminate` → take small, safe steps and collect missing data without claiming the practitioner has passed the gate.
5. **Flag issues outside the role's scope** — If an indicator stays below baseline for >7 days or the indicators raise a clinical concern, tell the practitioner: "Consult a specialist about your condition. The Personal Development program does not provide treatment."

---

## 5. Permissions

| What the role reads | What the role DOES NOT read |
|---------------------|------------------------------|
| Pillow data (as reported manually by the practitioner in Day Close) | Medical records, lab results, or clinical assessments |
| The "walk" field in Day Close | The practitioner's location, routes, or contacts |
| The "meals" field in Day Close | Detailed diet descriptions or photos of meals |
| The "energy 1–5" field in Day Close | Psychological interpretations of low energy |
| iPhone Health (step count) | Biometric data (HRV, ECG, sleep stages) without separate consent |

| What the role writes | What the role DOES NOT write |
|----------------------|-------------------------------|
| Signals when an indicator falls below baseline in `learning.domain_event` (proposed) | Direct recommendations to the practitioner about sleep, nutrition, or exercise |
| Stage 0 → stage 1 gate status (`open`/`closed`/`indeterminate`) | Judgments about the practitioner ("You sleep poorly") |
| A request to the tailor to reduce the pace | Changes to the practitioner's personal artifacts (DayPlan, WeekPlan) |

---

## 6. Relationships with Other Roles

| Role | Relationship | How the roles interact |
|------|--------------|------------------------|
| R28 Diagnostician (MIM.R.009) | Pre-check | The diagnostician determines `open | closed | indeterminate` under PD.FORM.138 §5 and checks physical condition as a separate safeguard. PD.FORM.089 and PD.FORM.061 set the criteria for moving from stage 1 to stage 2. The physical condition check does not replace their RCS gate. |
| R27 Navigator (MIM.R.007) | Pace reduction signal | Two days below baseline trigger a one-day reduction in pace. After ≥3 days, a `closed` gate keeps the pace reduced until recovery. An `indeterminate` status calls for small, safe steps and more data. |
| Tailor (MIM.SOP.001) | Pre-render check | Before rendering the personal guide, the tailor requests the gate status: `open` → normal pace; `closed` → reduced pace; `indeterminate` → collect data safely. |
| [PD.ROLE.001 Learner](PD.ROLE.001-learner.md) | Precedes | The Body as First System (Carrier of Personal Development Program) role is a prerequisite for the learner role. The learner role cannot operate reliably until the practitioner passes the stage 0 → stage 1 gate and it opens. |
| Attestor (DP.ROLE.041) | bh signals | If the attestor records bh.sys (systematicity) ≥3 while physical condition fails the check, the signals conflict. Stage 0 takes priority over the bh proxy. |

---

## 7. Area of Responsibility

- Check the four indicators regularly (daily through Day Close).
- Flag a decline within 24 hours after the second day below baseline.
- Determine the stage 0 → stage 1 gate status (`open | closed | indeterminate`) using a 14-day window.
- Coordinate with R27, R28, and the tailor when the gate status changes.
- Flag clinical concerns as outside the role's scope.

**NOT in scope:**

- Prescribing recovery methods.
- Checking whether the practitioner follows recovery methods (the practitioner handles this independently).
- Replacing advice from a physician, dietitian, or coach.

---

## 8. Self-Check Questions for the Role

Before acting, the agent that performs the role, not the practitioner, checks:

- [ ] Have I checked all four indicators for the past 14 days?
- [ ] Have I distinguished a short decline of 1–2 days from a decline of ≥3 days and from incomplete data?
- [ ] If I flag a decline, do I name the indicator and state how many days it has been below baseline?
- [ ] If I ask the tailor to reduce the pace, do I have data showing the decline?
- [ ] Am I staying within scope by not suggesting ways to improve the practitioner's health?
- [ ] Am I avoiding psychological interpretations of low energy?

---

## 9. Common Role Failure Modes

| Failure Mode | Description | How to avoid it |
|--------------|-------------|-----------------|
| **Drift into health advice** | The role starts recommending diets or exercise. | Follow the boundary in §2: flag the decline without recommending a remedy. |
| **Replacing medical care** | The role tries to diagnose a prolonged decline. | Flag a decline lasting >7 days as outside scope and direct the practitioner to a specialist. |
| **Averaging across indicators** | "Three indicators are fine, so we can average out the three-day decline in the fourth." | Indicators do not offset one another. Any one indicator below baseline for ≥3 consecutive days yields `closed`. |
| **Treating uncertainty as success** | The role sees no decline in an incomplete window and declares the gate open. | Incomplete or invalid data without a confirmed failure yields `indeterminate`. |
| **Ignoring clinical signs** | The role dismisses chronic fatigue as a dip in recovery. | Flag the issue as outside scope if the decline lasts >7 days or symptoms go beyond what baseline monitoring covers. |
| **Taking over for the practitioner** | The role tries to keep records for the practitioner. | Follow the permissions in §5: the practitioner records the data, and the role reads it. |

---

## 10. Related Documents

- [PD.FORM.138 Physical Condition — Sufficiency](../formalizations/PD.FORM.138-physical-layer-stage-zero.md) — formalization that describes what to measure
- [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) — how to record sleep, nutrition, movement, and energy, establish a personal baseline, and respond to a decline; replaces the retired methods PD.METHOD.046, 047, and 048
- [PD.ROLE.001 Learner](PD.ROLE.001-learner.md) — the next role (after the practitioner passes the stage 0 → stage 1 gate and it opens)
- [PD.FAIL.021 Ignoring Sleep and Daily Routine](../../05-failure-modes/PD.FAIL.021-ignoring-sleep-and-routine.md) — failure mode when this role is absent
- [systems-based-fitness](https://github.com/aisystant/docs/tree/main/docs/ru/personal/systems-based-fitness) — implementation guide for physical condition

---

> 16 December 2026 — The document replaced references to the retired methods PD.METHOD.046–048 with PD.METHOD.088. The author decided that the program has no physical entry requirement and that the stage 0 → stage 1 gate, the 14-day window, and day-based counting no longer apply. The summary no longer says that the role opens the gate.
> 16 December 2026 — The author renamed "physical layer" to "physical condition" and "sublayer" to "indicator", and removed "stage 0" from names.
> 16 December 2026 — The author approved the text.

