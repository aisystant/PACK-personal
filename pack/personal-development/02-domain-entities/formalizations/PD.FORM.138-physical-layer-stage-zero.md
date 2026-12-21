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
summary: The Physical Condition description defines four indicators, common lower
  thresholds, and responses when an indicator falls below baseline. PD.METHOD.088
  checks Physical Condition in stage S2, topic 5. The pack author decided on 16 December
  2026 that Physical Condition is not a program entry condition. "Level 0" is neither
  stage S0 nor a Learner mastery stage.
trust:
  F: 3
  G: domain
  R: 0.6
type: formalization
updated: 2026-12-16
valid_from: 2026-05-31
---

# Formalization: Physical Condition (Saneness)

> **Pack author's decision on 16 December 2026.** The program has no physical entry condition. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) is part of stage S2, topic 5, "Load and Recovery." In stage S0, week 2, "Keep the Rhythm," participants only record whether they keep their sleep regime (PD.METHOD.080) and meal regime (PD.METHOD.081). They do not calculate baselines or use alerts. PD.METHOD.088 replaces PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048. In this description, "level 0" is shorthand for Physical Condition below mastery stages 1–5. It is neither the program's S0 Marathon stage (a program stage is not a mastery stage) nor a Learner mastery stage. The notes below mark where this decision supersedes earlier references to a physical entry condition. The gate in section 5 no longer applies.

## 1. Thesis

**Physical Condition** is **level 0 saneness**: four indicators show whether the body can sustain the initial rhythm of the Personal Development Program and handle a gradual increase in load. On 16 December 2026, the pack author decided that Physical Condition is not a program entry condition. Participants start without a physical check and use [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) in stage S2. The full schedule of 10 hours per week (PD.FORM.097 §4) applies only at mastery stages 4–5 and is not an entry condition. Without adequate Physical Condition, even the initial rhythm may be hard to sustain.

**Boundary** (keep these five distinctions clear):

| What Physical Condition IS | What Physical Condition IS NOT |
|--------------------------------|-----------------------------------|
| A check that the body can meet basic operating conditions (a saneness check) | A method for improving health, treating illness, or training for sport |
| A measure of whether the body functions well enough | A measure of whether the body is in ideal shape |
| A check that participants perform using PD.METHOD.088 in stage S2, topic 5 | The first mastery stage of the Personal Development Program or a program entry condition, per the pack author's decision on 16 December 2026 |
| The physical foundation for applying development methods | A development method, such as self-development, learning, or Reflection |
| A description of four indicators at baseline | A description of self-development Progress |

**Opposite** (PD.FAIL.021, Ignoring Sleep and Daily Routine): moving on to advanced self-development practices when sleep is disrupted and there is no daily routine. This formalization defines the condition that is missing in this failure mode.

---

## 2. Four Physical Condition indicators

Physical Condition has four indicators that participants measure independently. Each has a baseline (a threshold for saneness, not an optimum) and a measure of when it falls below that baseline.

| # | Indicator | What it describes | Saneness baseline |
|---|---------|---------------|-------------------|
| 1 | **Sleep** | Duration and quality of overnight nervous system recovery | At least 8 hours of sleep and a self-rated quality of at least 3 out of 5 <!-- The pack author set the sleep threshold at 8 hours on 16 December 2026. --> |
| 2 | **Movement** | Basic physical activity, such as walking, climbing stairs, and getting around | At least 20 minutes of movement on at least 2 days per week (any activity, such as walking, running, swimming, or cycling), OR an average of at least 5,000 steps per day |
| 3 | **Meals** | Regularity of meals, not diet quality, which is a downstream concern | At least 3 meals per day, with no gaps of more than 6 hours without food during active hours. For the weekly check, 3 or more missed meals count as a drop below baseline. Count every missed meal. |
| 4 | **End-of-day energy** (formerly "recovery") | A self-rating at the end of the day that signals whether the participant recovered during the day. The morning state assessment (PD.METHOD.022) and the sleep quality entry (PD.METHOD.080) are separate records. | An end-of-day self-rating of at least 3 out of 5, averaged over the week |

**Personal baseline (pack author's decision on 16 December 2026).** The table gives common lower thresholds. For sleep, steps, and energy, calculate a personal baseline as the average minus a margin. Use the higher of the personal baseline and the common threshold. For meals and days with movement, use only the common threshold. A personal baseline below the common threshold could normalize a pattern such as chronic sleep deprivation. See [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) for the calculation. The pack author set the thresholds on 31 May 2026 as a hypothesis. They have not been tested with participants.

**"Baseline, not optimum" criterion:** The saneness baseline is the threshold below which the body can no longer reliably sustain the Personal Development Program. It does not define ideal sleep (8.5 hours plus REM sleep), ideal movement (10,000 steps plus strength training), or ideal nutrition (macronutrients plus micronutrients). It defines what is good enough to keep the program's rhythm.

**Independence of indicators:** One indicator cannot make up for another falling below baseline. Ideal sleep does not make up for a lack of movement, and eating plenty does not make up for insufficient sleep.

---

## 3. Saneness metrics and data sources

The metrics use tools already available to the pilot. They require no new Pack Infrastructure.

| Indicator | Metric | Data source |
|---------|---------|-----------------|
| Sleep | Nighttime sleep duration (hours); self-rated quality (1–5) | Pillow (an iOS sleep-tracking app), with actual sleep duration and a morning rating |
| Movement | At least 20 minutes of movement (yes/no); steps per day | Day Close entry; iPhone Health (steps) |
| Meals | Meals per day; longest gap without food | Day Close entry (free text) |
| End-of-day energy | Self-rated energy at the end of the day (1–5) | Day Close (new "energy" field, 1–5) |

**Recording principle:** Record facts without interpreting them. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) defines how to record observations, calculate the baseline, and compare observations with it. Take sleep entries from PD.METHOD.080 and meal entries from PD.METHOD.081. Pillow, a phone step counter, and a Day Close field are examples, not requirements.

---

## 4. Program reactivation trigger (an indicator falls below baseline)

Respond when **any one of the four indicators** falls below baseline. On 16 December 2026, the pack author decided to assess drops by week, with a separate "one-day" signal. A single day's self-rating is noisy, and the movement and energy baselines already use weekly measures.

| Observation | Response |
|---|---|
| One day below baseline | Keep observing without pausing. Check the next day. |
| A week below baseline (the indicator's weekly value is below baseline) or a "one-day" signal (an end-of-day energy rating of 1) | Pause self-development slots for no more than one day. Give the affected indicator Priority the next day. |
| The indicator remains below baseline for a second consecutive week | Switch to a lighter schedule with micro-steps until recovery. Signs of illness or a drop lasting more than 7 days are out of scope: consult a specialist. |
| The week has no entries or too few entries | Collect more entries. Do not conclude that the indicator meets baseline for that week. |

A brief drop does not retroactively invalidate an earlier finding of adequate Physical Condition. It is a signal to act early on recovery. The former "gate status" column no longer applies because the program has no entry condition (see section 5).

**"Pause fully for only one day" principle:** A long pause can turn into dropping out (PD.FAIL.069, Fragility Under Learning Difficulty). If the indicator stays below baseline after a one-day pause, do not return to the usual load. Switch to safe micro-steps until recovery. Keep reactivation brief and focused.

**What "give recovery Priority" means:**
- Sleep falls below baseline for the week → the next evening, go to bed early and skip evening slots.
- Movement falls below baseline (fewer than two days with movement and steps below the personal baseline) → the next day, prioritize a walk or another activity of at least 20 minutes over a development slot.
- Meals fall below baseline (three or more missed meals in a week or days below the common threshold) → the next day, prioritize a clear meal schedule over a development slot.
- End-of-day energy falls below baseline for the week or receives a rating of 1 on one day → the next day, prioritize leisure over a development slot (PD.METHOD.006, Leisure Organization).

---

## 5. Gate from level 0 to mastery stage 1

> **This section no longer applies (pack author's decision on 16 December 2026):** The program has no physical entry condition. It does not require 14 days of observations before starting and does not use an `open | closed | indeterminate` gate. When an indicator falls below baseline, follow section 4 instead of closing a gate. The text below is historical.

The gate has three states rather than two: `open | closed | indeterminate`. The Bottleneck Diagnostician (MIM.R.009, see PD.ROLE.006) checks a rolling 14-day window across all four indicators.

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

- `open` — the window is complete, and no indicator falls below baseline for three or more consecutive days. A one- or two-day drop remains visible and triggers the response in §4, but it does not close the gate.
- `closed` — valid observations show that at least one indicator falls below baseline for three or more consecutive days. Complete data for the other indicators cannot hide a known drop.
- `indeterminate` — the window is incomplete or contains invalid values, and no evidence establishes a three-day drop. This is neither `open` nor `closed`.

When the gate is `closed`, the Personal Development Program uses a lighter schedule: micro-steps, minimal load, and no expectation of a steady rhythm. When the gate is `indeterminate`, it permits only safe introductory micro-steps and collection of missing data. Neither state confirms that the protective condition is met. Both allow PD.METHOD.015, First Development Slot, but neither confirms the transition from level 0 to mastery stage 1. The RCS gate in PD.FORM.089 separately governs the transition from Casual to Practitioner.

**Relation to the RCS gate from mastery stage 1 to mastery stage 2 (PD.FORM.089; PD.FORM.061):** The transition from level 0 to mastery stage 1 uses a protective precondition (saneness). A separate double gate, `bh → cp`, confirms the transition from mastery stage 1 to mastery stage 2. PD.FORM.097 §4 describes the full program commitment of 10 hours and $10 per week. It sets no requirement for entry or for the transition from mastery stage 1 to mastery stage 2.

---

## 6. Boundary with PACK-personal / personal-development

Physical Condition is not a development method. It does not teach people to work, learn, reflect, or strategize. It supports methods for Time Accounting (PD.METHOD.001), learning (PD.METHOD.003–005, PD.METHOD.087), closing the day (PD.METHOD.012), and Strategizing (PD.METHOD.008). On 16 December 2026, the pack author decided that Physical Condition Check (PD.METHOD.088) belongs inside the program, in stage S2, topic 5.

**What the Physical Condition description does not do:**

- It does not prescribe a diet. That is a dietitian's responsibility (downstream, outside the Pack).
- It does not prescribe a training plan. That is a coach's responsibility (downstream, outside the Pack).
- It does not prescribe medical interventions. That is a physician's responsibility (downstream, outside the Pack).
- It does not describe methods for improving health, such as yoga, biohacking, or fasting. These belong to a separate Knowledge Domain outside the focus of PACK-personal.

**What the Physical Condition description defines:** four indicators, common lower thresholds, and responses when an indicator falls below baseline. Participants use PD.METHOD.088 to check whether their bodies function well enough to sustain the program and to notice when an indicator drops. On 16 December 2026, the pack author decided that there is no program entry gate.

**Analogy with the SoTA boundary of PACK-personal:** The Manifest ([00-pack-manifest.md](../../00-pack-manifest.md), "Out of Scope") states that the Pack does not cover therapy or clinical practice. Physical Condition defines saneness at the engineering level. Therapy, treatment, and high-performance sport remain in downstream domains.

---

## 7. Relation to existing formalizations

| Formalization | Relation |
|--------------|-------|
| PD.FORM.080 (Stage-Direction Matrix) | Physical Condition sits below mastery stages 1–5. On 16 December 2026, the pack author decided that it is neither a mastery stage nor a condition for entering mastery stage 1, "Casual." It does not change the existing mastery stages. |
| PD.METHOD.088 (Physical Condition Check) | Participants use this method to record the four indicators, calculate baselines, and respond when an indicator falls below baseline. It replaces PD.METHOD.046, PD.METHOD.047, and PD.METHOD.048. |
| PD.FORM.020 (Dissatisfaction Levels) | A drop in Physical Condition is Dissatisfaction at the level of the body, the lowest System level of Dissatisfaction. |
| PD.METHOD.020 (Checking the Hygiene Minimum) | The Hygiene Minimum consists of six Personal Development Program outcomes (PD.FORM.001 §3). A separate method sustains each outcome. PD.METHOD.020 checks once a week whether these outcomes hold. Physical Condition sits one level below: it describes whether the body can sustain these methods. Records from PD.METHOD.088 support the check of the "Balance and Resources" outcome. |
| PD.FAIL.021 (Ignoring Sleep and Daily Routine) | This failure mode describes what happens when Physical Condition is inadequate. The formalization defines what adequate Physical Condition looks like. |
| PD.FORM.097 (Worldview as Executable Code) §4 | The full program commitment is 10 hours and $10 per week, not an entry gate. Adequate Physical Condition supports a safe start and a gradual increase to that level. |
| PD.PRINC.034 (Evening Alarm) | The principle "the daily routine starts with falling asleep" follows from the Priority of sleep as an indicator of level 0 Physical Condition. |

*Systems Fitness* describes techniques for working with the body. It does not cover measuring sleep, movement, meals, or energy.

---

## 8. Application antipatterns

| Antipattern | Description | Consequence |
|-------------|----------|-----------|
| **Physical Condition as the first mastery stage** | Treating level 0 as the "zero mastery stage" of the Personal Development Program | The program drifts into health improvement. |
| **Substituting health improvement methods** | Using PD.FORM.138 to justify recommendations about yoga, diet, or exercise | The Pack starts duplicating the work of coaches, dietitians, and physicians. |
| **Saneness perfectionism** | Treating the baseline as an ideal, such as "optimal sleep = 8.5 hours plus REM sleep" | Every week looks like a drop below baseline. The participant stays on a lighter schedule instead of following the usual program rhythm. |
| **Averaging across indicators** | "Sleep is poor, but movement is excellent, so saneness is fine on average." | A drop goes unnoticed, and the 10-hour weekly rhythm breaks down without an obvious cause. |
| **Taking a long pause when an indicator drops** | "An indicator fell below baseline, so I will take a week off from the program." | The participant drops out instead of restarting (PD.FAIL.069, Fragility Under Learning Difficulty). |

---

## 9. Open questions (for future phases)

1. **Calibrating baselines to individual norms.** The common thresholds apply to everyone: 8 hours of sleep, as the pack author decided on 16 December 2026, and 2 days with movement per week. Individual norms may vary by chronotype, age, or occupation (see PD.FORM.073, Chronotype Synchrony Effect). The original question was how to calibrate the baseline to the pilot. **The pack author resolved this on 16 December 2026:** For sleep, steps, and energy, calculate a personal baseline as the average minus a margin and use the higher of that value and the common threshold. For meals and days with movement, use only the common threshold. See [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) for the calculation.
2. **Integrating Pillow through MCP.** The pilot currently checks Pillow and records sleep data manually in Day Close. Automatically sending Pillow data to the Digital Twin through MCP is a technical task for System Development (DS), outside the Pack.
3. **Extending the recovery metric.** A self-rating of energy from 1 to 5 is the simplest useful proxy. More precise proxies, such as HRV, ECG, and sleep stages, require wearable devices and validation. This remains open.
4. **Relation to PD.FORM.038 (Productive State Scale).** The Productive State Scale (0–5) overlaps with the recovery metric (1–5). The original question was whether the recovery metric applies PD.FORM.038 to Physical Condition. **The pack author resolved this on 16 December 2026:** Participants rate their state twice a day. In the morning, they rate their productive state from 0 to 5 to decide what to take on that day (PD.METHOD.022, PD.FORM.038). In the evening, they rate end-of-day energy from 1 to 5 to check whether they recovered during the day (PD.METHOD.088). They enter sleep quality in the morning record for PD.METHOD.080. It does not count as a separate self-assessment of state.

---

## 10. Decision history

- **31 May 2026** — The pilot formulated the initial description. It distinguished the body's capacity to sustain the program from the commitment to invest 10 hours per week.
- **16 December 2026** — The pack author aligned the description with PD.METHOD.088: removed the physical entry condition, distinguished level 0 from stage S0, adopted weekly assessment with a separate one-day signal, removed the reference to *Systems Fitness* as a measurement guide, and resolved questions 9.1 and 9.4.
> 16 December 2026 — The pack author renamed "Physical Layer" to "Physical Condition" and "sublayer" to "indicator," and removed "level 0" from the names.
> 16 December 2026 — The pack author confirmed the revised description.
> 16 December 2026 — The list of methods that Physical Condition supports replaced the reference to Reflection (PD.METHOD.028) with closing the day (PD.METHOD.012).
> 16 December 2026 — Section 7 clarified that the Hygiene Minimum consists of six program outcomes, not six methods. A separate method sustains each outcome, and PD.METHOD.020 checks them.

