---
domain: personal-development
epistemic_stage: hypothesis
id: PD.FORM.138
last_updated: 2026-12-16
name_en: Physical Condition (Sufficiency) — Four Indicators
related:
  consumed_by:
  - PD.METHOD.088
  - PD.ROLE.006
  - MIM.R.009
  - MIM.R.007
  - MIM.SOP.001
  refines:
  - PD.FORM.080
  - PD.FORM.020
  uses:
  - PD.METHOD.020
  - PD.FORM.097
  - PD.FAIL.021
s2r_families:
- F5
status: draft
summary: 'Physical condition: four indicators, common lower thresholds, and responses
  when an indicator falls below baseline. Use PD.METHOD.088 to check physical condition
  in phase S2, topic 5. The author decided on 16 December 2026 that physical condition
  is not a program entry requirement. “Stage 0” is neither phase S0 nor a learner
  stage.'
trust:
  F: 3
  G: domain
  R: 0.6
type: formalization
updated: 2026-12-16
valid_from: 2026-05-31
---

# Formalization: Physical Condition (Sufficiency)

> **Author's decision on 16 December 2026.** The program has no physical entry requirement. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) belongs to phase S2, topic 5, “Load and Recovery.” In phase S0, week 2, “Keeping the Rhythm,” participants only log whether they keep their sleep and meal regimes (PD.METHOD.080 and PD.METHOD.081). They do not calculate baselines or use alerts. PD.METHOD.088 replaces PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048. In this description, “stage 0” is shorthand for physical condition below mastery stages 1–5. It is neither the program's “Marathon” phase S0 (phase ≠ stage) nor a learner stage. The sections below flag where the decision supersedes earlier statements about entry requirements. The gate in section 5 no longer applies.

## 1. Main Claim

**Physical condition** is **stage 0 sufficiency**: four indicators show whether the body can sustain the initial rhythm of the Personal Development (LR) program and handle a gradual increase in load. The author decided on 16 December 2026 that physical condition is not a program entry requirement. Participants start without a physical condition check and use [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) to check it in phase S2. The full schedule of 10 hours per week (PD.FORM.097 §4) applies only at stages 4–5 and is not an entry requirement. Even the initial rhythm can be hard to sustain if physical condition is insufficient.

**Boundary** (keep these five distinctions clear):

| What physical condition IS | What physical condition IS NOT |
|--------------------------------|-----------------------------------|
| A check that the body functions well enough to support participation (a sufficiency check) | Methods for improving health, treating illness, or training for sports |
| The body functions well enough | The body is in perfect condition or is physically fit |
| A check participants perform using PD.METHOD.088 in phase S2, topic 5 | The first stage of the Personal Development program or a program entry requirement (the author decided this on 16 December 2026) |
| A physical foundation for development methods | A method for self-development, learning, or reflection |
| A description of four indicators against their baselines | A description of progress in self-development |

**Opposite** (PD.FAIL.021 Ignoring Sleep and Daily Routine): moving on to advanced self-development practices while sleep is disrupted and there is no daily routine. This formalization defines the concept behind that failure mode.

---

## 2. Four Indicators of Physical Condition

Measure the four indicators independently. Each has a baseline that marks sufficiency, not optimal performance, and a metric that shows when it falls below that baseline.

| # | Indicator | What it describes | Baseline for sufficiency |
|---|---------|---------------|-------------------|
| 1 | **Sleep** | Duration and quality of overnight recovery for the nervous system | At least 8 hours of sleep and a self-rated quality of at least 3 out of 5 |
| 2 | **Movement** | Basic physical activity, such as walking, taking the stairs, and getting around | At least 20 minutes of movement on at least 2 days per week (for example, walking, running, swimming, or cycling), OR an average of at least 5,000 steps per day |
| 3 | **Nutrition** | Regularity of meals, not diet quality, which is outside this check | At least 3 meals per day, with no gaps longer than 6 hours during active hours. The weekly indicator falls below baseline if you miss 3 or more meals. Count every missed meal. |
| 4 | **End-of-day energy** (formerly “recovery”) | A self-rating that indicates whether you recover during the day. The morning state rating (PD.METHOD.022) and the sleep quality log (PD.METHOD.080) are separate records. | An end-of-day self-rating of at least 3 out of 5, averaged over the week |

**Personal baseline (the author decided this on 16 December 2026).** The table gives the common lower thresholds. For sleep, step count, and energy, calculate a personal baseline by subtracting a margin from the average. Use the higher of the personal baseline and the common threshold. For nutrition and days with movement, use only the common threshold. Using the higher value prevents a low personal baseline from making a problem such as chronic sleep deprivation look normal. See [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) for the calculation. The author set the thresholds on 31 May 2026. They remain a hypothesis and have not been tested with participants.

**The baseline marks sufficiency, not optimal performance.** Below this threshold, the body can no longer reliably sustain the rhythm of the Personal Development program. The baseline does not specify ideal sleep (8.5 hours plus REM sleep), ideal movement (10,000 steps plus strength training), or ideal nutrition (macronutrients plus micronutrients). It means the body functions well enough to keep up with the program.

**Independence of indicators:** one indicator cannot make up for another falling below baseline. Excellent sleep does not make up for a lack of movement, and eating plenty does not make up for too little sleep.

---

## 3. Sufficiency Metrics and Data Sources

The metrics use tools participants already have. They do not require new pack infrastructure.

| Indicator | Metric | Data source |
|---------|---------|-----------------|
| Sleep | Nightly sleep duration in hours; self-rated quality on a scale of 1–5 | Pillow (an iOS app for tracking sleep), a record of actual sleep duration, and a morning rating |
| Movement | At least 20 minutes of movement (yes/no); steps per day | Day Close log and the Health app on iPhone (steps) |
| Nutrition | Number of meals per day; longest gap between meals | Free-form Day Close log |
| End-of-day energy | Self-rated energy at the end of the day on a scale of 1–5 | Day Close (a new “energy” field on a scale of 1–5) |

**Logging principle:** record facts without interpreting them. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) explains how to log observations, calculate the baseline, and compare observations with it. Use PD.METHOD.080 for sleep records and PD.METHOD.081 for meal records. Pillow, a phone for counting steps, and a field in Day Close are examples, not requirements.

---

## 4. Trigger for Resuming the Program After an Indicator Drops

Respond when **any one of the four indicators** falls below baseline. On 16 December 2026, the author chose a weekly assessment with a separate single-day alert. A single day's self-rating is noisy, and movement and energy already use weekly baselines.

| Observation | Response |
|---|---|
| 1 day below baseline | Monitor without pausing. Check again the next day. |
| A week below baseline (the weekly value for an indicator falls below baseline) or a single-day alert (end-of-day energy is 1) | Pause self-development slots for no more than 1 day. Prioritize the indicator that dropped on the next day. |
| An indicator stays below baseline for a second consecutive week | Switch to a lighter schedule with very small steps until you recover. Signs of illness or a drop lasting more than 7 days are outside the program's scope. Consult a specialist. |
| No records or too few records for the week | Collect more observations. Do not conclude that the indicator meets the baseline for that week. |

A brief drop does not retroactively invalidate sufficiency. It signals that you should take steps to recover early. There is no “gate status” column because the program has no physical entry requirement (section 5 no longer applies).

**Limit a full pause to 1 day.** A long pause can lead to dropping out (PD.FAIL.069 Fragility Under Learning Difficulty). If an indicator is still below baseline after a one-day pause, do not return to the usual load. Use safe, very small steps until you recover. Keep the return to activity brief and focused.

**What it means to prioritize recovery:**
- Sleep drops (a week below baseline) → The next evening, go to bed early and skip evening slots.
- Movement drops (fewer than two days with movement and step count below your personal baseline) → The next day, prioritize a walk or at least 20 minutes of another activity over the slot.
- Nutrition drops (three or more missed meals in a week or days below the common threshold) → The next day, prioritize a clear meal schedule over the slot.
- End-of-day energy drops (a week below baseline or a rating of 1 on any day) → The next day, prioritize leisure over the slot (PD.METHOD.006 Leisure Organization).

---

## 5. Gate for the Transition from Stage 0 to Stage 1

> **This section no longer applies (the author decided this on 16 December 2026).** The program has no physical entry requirement. It does not require 14 days of records before starting and does not use an `open | closed | indeterminate` gate. When an indicator drops, follow section 4 rather than closing a gate. The text below records the former approach.

The gate has three states, not two: `open | closed | indeterminate`. The diagnostician (MIM.R.009, see PD.ROLE.006) checks a rolling 14-day window across all four indicators.

```python
window_complete = all(
    has_one_valid_observation(day, layer)
    for day in last_14_calendar_days
    for layer in ('sleep', 'movement', 'nutrition', 'recovery')
)
known_sustained_drop = any(
    has_consecutive_valid_days_below_baseline(layer, days=3)
    for layer in ('sleep', 'movement', 'nutrition', 'recovery')
)

saneness_gate_status = (
    'closed' if known_sustained_drop else
    'indeterminate' if not window_complete else
    'open'
)
```

- `open` — The window is complete, and no indicator falls below baseline for 3 or more consecutive days. A drop of one or two days remains visible and triggers the response in §4, but does not close the gate.
- `closed` — Valid observations show that at least one indicator falls below baseline for 3 or more consecutive days. The completeness of the remaining data cannot override a confirmed drop.
- `indeterminate` — The window is incomplete or some values are invalid, and no three-day drop is confirmed. This means neither `open` nor `closed`.

When the gate is `closed`, the Personal Development program uses a lighter schedule: very small steps, minimal load, and no expectation of a stable rhythm. When the gate is `indeterminate`, participants can take only safe introductory steps and collect missing data. They cannot confirm that they meet the protective condition. Both modes are valid for PD.METHOD.015 First Development Slot, but neither confirms the transition from stage 0 to stage 1. The RCS gate in FORM.089 separately determines the transition from Casual to Practitioner.

**Relationship to the RCS gate for stages 1 → 2 (PD.FORM.089; PD.FORM.061):** the transition from stage 0 to stage 1 uses a protective sufficiency check. A separate two-part `bh → cp` gate confirms the transition from stage 1 to stage 2. FORM.097 §4 describes the full program schedule of 10 hours and $10 per week. It does not set an entry requirement or a requirement for moving from stage 1 to stage 2.

---

## 6. Scope Boundary with PACK-personal / Personal Development

Physical condition is not a development method. It does not teach people to work, learn, reflect, or strategize. Methods for Time Accounting (PD.METHOD.001), learning (PD.METHOD.003-005, PD.METHOD.087), closing the day (PD.METHOD.012), and Strategizing (PD.METHOD.008) build on it. The author decided on 16 December 2026 that Physical Condition Check (PD.METHOD.088) belongs within the program, in phase S2, topic 5.

**What the physical condition description does not do:**

- Prescribe a diet. That is the role of a dietitian and is outside the pack's scope.
- Prescribe a training plan. That is the role of a coach and is outside the pack's scope.
- Prescribe medical interventions. That is the role of a physician and is outside the pack's scope.
- Describe methods for improving health, such as yoga, biohacking, or fasting. That is a separate knowledge domain outside the focus of PACK-personal.

**What the physical condition description specifies:** four indicators, common lower thresholds, and responses when an indicator falls below baseline. Participants use PD.METHOD.088 to check whether their body functions well enough to support participation and to notice when an indicator drops. The author decided on 16 December 2026 that there is no program entry gate.

**How this reflects the scope of PACK-personal's state-of-the-art coverage:** the [pack manifest](../../00-pack-manifest.md), § “Out of Scope,” says that the pack does not cover therapy or clinical practice. Physical condition is an engineering-level check of sufficiency. Therapy, medical treatment, and high-performance sports belong to other domains.

---

## 7. Relationship to Existing Formalizations

| Formalization | Relationship |
|--------------|-------|
| PD.FORM.080 (Stage-Direction Matrix) | Physical condition sits below stages 1–5, but it is not itself a stage or a requirement for entering stage 1, “Casual” (the author decided this on 16 December 2026). It does not change the existing stages 1–5. |
| PD.METHOD.088 (Physical Condition Check) | Participants use this method to log all four indicators, calculate baselines, and respond when an indicator falls below baseline. It replaces PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048. |
| PD.FORM.020 (Dissatisfaction Levels) | A drop in physical condition is a dissatisfaction at the level of the body, the lowest system level of dissatisfaction. |
| PD.METHOD.020 (Checking the Hygiene Minimum) | The hygiene minimum comprises six outcomes of the Personal Development program (PD.FORM.001 §3). A separate method sustains each outcome. PD.METHOD.020 checks once a week whether participants sustain them. Physical condition sits one level below: the body needs to function well enough to apply these methods. Records from PD.METHOD.088 help verify the “Balance and Resources” outcome. |
| PD.FAIL.021 (Ignoring Sleep and Daily Routine) | This failure mode describes what happens when physical condition is insufficient. The formalization defines what sufficiency looks like. |
| PD.FORM.097 (Worldview as Executable Code) §4 | 10 hours and $10 per week define the full program schedule, not an entry gate. Sufficient physical condition supports a safe start and a gradual increase toward that schedule. |
| PD.PRINC.034 (Evening Alarm) | The principle “the daily routine starts when you fall asleep” follows from prioritizing sleep in stage 0 physical condition. |

This formalization does not cite the *Systemic Fitness* guide for measurement. The guide describes ways to work with the body, but does not cover measuring sleep, movement, nutrition, or energy.

---

## 8. Application Antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Treating physical condition as the first stage of the program** | Reading “stage 0” as a formal stage of the Personal Development program | The program drifts into health improvement. |
| **Using the formalization to recommend health practices** | Using PD.FORM.138 to justify recommendations about yoga, diets, or workouts | The pack takes on work that belongs to coaches, dietitians, or physicians. |
| **Perfectionism about sufficiency** | Treating the baseline as an ideal, such as “optimal sleep = 8.5 hours plus REM sleep” | Every week looks like a drop below baseline. The participant stays on a lighter schedule instead of following the usual program rhythm. |
| **Averaging across indicators** | “Sleep is poor, but movement is excellent, so physical condition is fine on average.” | The drop goes unnoticed, and the 10-hour weekly rhythm breaks down for no apparent reason. |
| **Taking a long pause when an indicator drops** | “An indicator dropped, so I will take a week off from the program.” | The participant drops out instead of resuming (PD.FAIL.069 Fragility Under Learning Difficulty). |

---

## 9. Open Questions for Future Phases

1. **Calibrating the baseline to individual needs.** The common baselines apply to everyone (8 hours of sleep, as the author decided on 16 December 2026, and 2 days with movement per week). Individual needs may vary by chronotype, age, or occupation (see PD.FORM.073 Chronotype Synchrony Effect). The open question was how to calibrate the baseline for each participant. **The author resolved this on 16 December 2026:** for sleep, steps, and energy, subtract a margin from the personal average and use the higher of that value and the common threshold. For nutrition and days with movement, use only the common threshold. See [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) for the calculation.
2. **Integrating Pillow through MCP.** Participants currently check Pillow and enter sleep data manually in Day Close. Automatically sending data from Pillow to the digital twin through MCP is a System Development (DS) task outside the pack's scope.
3. **Expanding the recovery metric.** A self-rated energy score of 1–5 is a simple proxy. More precise proxies (HRV, ECG, and sleep stages) require wearable devices and validation. This remains open.
4. **Relationship to PD.FORM.038 (Productive State Scale).** The productive state scale (0–5) overlaps with the recovery metric (1–5). The open question was whether the recovery metric applies the PD.FORM.038 scale to physical condition. **The author resolved this on 16 December 2026:** participants rate their state twice a day. In the morning, they rate their productive state from 0 to 5 to decide what to take on that day (PD.METHOD.022, PD.FORM.038). In the evening, they rate their end-of-day energy from 1 to 5 to see whether they recovered during the day (PD.METHOD.088). They record sleep quality in the morning sleep log under PD.METHOD.080. It does not count as a separate state rating.

---

## 10. Decision History

- **31 May 2026** — The author set the initial thresholds. The formalization distinguishes a 10-hour weekly time investment from the physical sufficiency needed to sustain it.
- **16 December 2026** — The author aligned the formalization with PD.METHOD.088. The author removed the physical entry requirement, distinguished “stage 0” from phase S0, and adopted weekly assessment with a separate single-day alert. The author removed the reference to *Systemic Fitness* as a measurement guide and resolved questions 9.1 and 9.4.
- **16 December 2026** — The author approved the revised text. It limits personal baselines to sleep, steps, and energy, keeps common thresholds for nutrition and days with movement, and uses three or more missed meals as the weekly signal for nutrition. It uses “physical condition” in place of “physical layer” and “indicator” in place of “sublayer.”
- **16 December 2026** — PD.METHOD.012 replaced the reference to the retired PD.METHOD.028 in the list of methods that build on physical condition. The description of PD.METHOD.020 clarified that the hygiene minimum consists of six program outcomes, each sustained by its own method, and that PD.METHOD.020 checks those outcomes.

