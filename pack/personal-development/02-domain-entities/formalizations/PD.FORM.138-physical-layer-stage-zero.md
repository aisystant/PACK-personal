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
summary: 'Physical condition: four indicators, shared minimum thresholds, and responses
  when an indicator falls below baseline. Use PD.METHOD.088 to check physical condition
  in phase S2, topic 5. Physical condition is not a program entry requirement, as
  the author decided on 16 December 2026. "Stage 0" is neither phase S0 nor a learner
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

> **Author's decision on 16 December 2026.** The program has no physical entry requirement. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) is a method for phase S2, topic 5, "Load and Recovery." In phase S0, week 2, "Keeping the Rhythm," participants only log Sleep Regime Keeping (PD.METHOD.080) and Meal Regime Keeping (PD.METHOD.081), without setting baselines or using alerts. PD.METHOD.088 replaces PD.METHOD.046, 047, and 048. In this description, "stage 0" is shorthand for physical condition below mastery stages 1–5. It is neither the program's S0 phase, "Marathon" (phase ≠ stage), nor a learner stage. Passages that previously called physical condition an entry requirement now note the decision. Section 5 on the gate no longer applies.

## 1. Thesis

**Physical condition** is **stage 0 saneness** (sufficiency). Four indicators show whether the body can sustain the starting rhythm of the Personal Development (LR) program and handle gradual increases in load. Physical condition is not a program entry requirement, as the author decided on 16 December 2026. The program starts without a physical condition check, and participants use [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) in phase S2. The full schedule of 10 hours per week (PD.FORM.097 §4) applies only at stages 4–5 and is not an entry requirement. Without sufficient physical condition, even the starting rhythm may be hard to sustain.

**Boundary** (keep these five distinctions clear):

| What physical condition IS | What physical condition IS NOT |
|---|---|
| A check of whether the body can function well enough (a saneness check) | Methods for improving health, treating illness, or doing sports |
| A measure of whether the body functions well enough | A measure of whether the body is in perfect condition or in shape |
| A check that participants carry out with PD.METHOD.088 in phase S2, topic 5 | The first stage of the LR program or an entry requirement, as the author decided on 16 December 2026 |
| The basic physical level that supports development methods | A method of development, such as self-development, learning, or reflection |
| A description of four indicators at baseline | A description of progress in self-development |

**Opposite** (PD.FAIL.021 "Ignoring Sleep and Daily Routine"): moving on to advanced self-development practices when sleep is disrupted and there is no daily routine. This formalization gives that failure mode a counterpart in the ontology.

---

## 2. Four indicators of physical condition

Physical condition has four indicators that participants measure independently. Each has a baseline (a threshold for sufficiency, not an optimum) and a metric for detecting a drop.

| # | Indicator | What it describes | Sufficiency baseline |
|---|---|---|---|
| 1 | **Sleep** | Duration and quality of overnight recovery of the nervous system | At least 8 hours of sleep and a self-rated quality of at least 3 out of 5 |
| 2 | **Movement** | Basic physical activity, such as walking, taking the stairs, and getting around | At least 20 minutes of movement on at least 2 days per week (for example, walking, running, swimming, or cycling), or an average of at least 5,000 steps per day |
| 3 | **Nutrition** | Regularity of meals, not diet quality, which is outside the scope of this check | At least 3 meals per day, with no gap longer than 6 hours during active hours. Three or more missed meals in a week count as a drop. Count every missed meal. |
| 4 | **End-of-day energy** (previously called "recovery") | A self-rating of energy at the end of the day that indicates whether the person recovered during the day. The morning state assessment (PD.METHOD.022) and sleep quality (PD.METHOD.080) are separate records. | A self-rating of at least 3 out of 5 at the end of the day, averaged over the week |

**Personal baseline (author's decision on 16 December 2026).** The table gives shared minimum thresholds. For sleep, steps, and energy, calculate a personal baseline by subtracting a margin from the average. Use whichever is higher: the personal baseline or the shared threshold. For nutrition and the number of days with movement, use only the shared threshold. Using the higher value avoids treating a condition such as chronic sleep deprivation as normal simply because the personal baseline is lower. For the calculation, see [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md). The author set the thresholds on 31 May 2026 as a hypothesis. They remain untested in people.

**"Baseline, not optimum" criterion:** The sufficiency baseline is the threshold below which the body can no longer reliably sustain the LR program. It does not describe ideal sleep (8.5 hours plus REM sleep), ideal movement (10,000 steps plus strength training), or ideal nutrition (macronutrients plus micronutrients). It means the body functions well enough to keep up with the program's rhythm.

**Independence of indicators:** Other indicators do not make up for a drop in one indicator. Ideal sleep does not make up for a lack of movement. Eating plenty does not make up for too little sleep.

---

## 3. Sufficiency metrics and data sources

The metrics use tools available to the practitioner and require no new pack infrastructure.

| Indicator | Metric | Data source |
|---|---|---|
| Sleep | Hours of overnight sleep; self-rated quality (1–5) | Pillow (an iOS sleep tracking app): log actual duration and give a morning rating |
| Movement | At least 20 minutes of movement (yes/no); steps per day | Day Close entry; Health on iPhone (step count) |
| Nutrition | Meals per day; longest gap between meals | Free-text entry in Day Close |
| End-of-day energy | Self-rated energy at the end of the day (1–5) | Day Close (new "energy" field, 1–5) |

**Recording principle:** Record facts without interpreting them. [PD.METHOD.088 Physical Condition Check](../../03-methods/PD.METHOD.088-physical-layer-check.md) explains how to log observations, calculate the baseline, and compare observations with it. Use the sleep record from PD.METHOD.080 and the meal records from PD.METHOD.081. Pillow, a phone step counter, and a Day Close field are examples, not requirements.

---

## 4. Trigger for resuming the program after a drop

Respond when **any one of the four indicators** drops below baseline. Assess drops by week, with a separate single-day alert, as the author decided on 16 December 2026. A single day of self-ratings is noisy, and the baselines for movement and energy already use weekly values.

| Observation | Response |
|---|---|
| One day below baseline | Monitor without pausing. Check again the next day. |
| One week below baseline (the indicator's weekly value is below baseline) or a single-day alert (end-of-day energy rated 1) | Pause development slots for no more than one day. Prioritize the indicator that dropped on the next day. |
| The drop continues for a second consecutive week | Switch to a lighter schedule with small steps until recovery. If there are signs of illness or the drop lasts more than 7 days, treat it as outside the program's scope and consult a specialist. |
| No records or too few records for the week | Collect more records. Do not conclude that the indicator meets baseline for that week. |

A brief drop does not retroactively invalidate physical sufficiency. It signals a need to act early to support recovery. The former "gate status" column no longer applies: the program has no entry requirement (see section 5).

**"Pause fully for only one day" principle:** A long stop can lead to dropout (PD.FAIL.069 "Fragility Under Learning Difficulty"). If the drop persists after a one-day pause, do not resume the usual load. Instead, take safe, small steps until recovery. Keep the return to the program brief and focused.

**What it means to prioritize recovery:**
- Sleep drops (one week below baseline) → go to bed early the next evening and skip evening slots.
- Movement drops (fewer than two days with movement and steps below the personal baseline) → on the next day, prioritize a walk or at least 20 minutes of other movement over a development slot.
- Nutrition drops (three or more missed meals in a week or days below the shared threshold) → on the next day, prioritize a clear meal schedule over a development slot.
- End-of-day energy drops (one week below baseline or a rating of 1 on a single day) → on the next day, prioritize leisure over a development slot (PD.METHOD.006 "Leisure Organization").

---

## 5. Gate for the transition from stage 0 to stage 1

> **This section no longer applies, as the author decided on 16 December 2026.** The program has no physical entry requirement, does not require 14 days of records before starting, and has no `open | closed | indeterminate` gate. A drop calls for the response in section 4, not for closing a gate. The text below describes the former design.

The gate has three states, not two: `open | closed | indeterminate`. The person responsible for diagnosis (MIM.R.009, see PD.ROLE.006) checks a rolling 14-day window for all four indicators.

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

- `open` — the window is complete and no indicator falls below baseline for 3 or more consecutive days. A drop of one or two days still shows up and triggers the response in §4, but it does not close the gate.
- `closed` — valid records show that at least one indicator falls below baseline for 3 or more consecutive days. Complete records for the other indicators do not override a confirmed drop.
- `indeterminate` — the window is incomplete or the values are invalid, and the records do not confirm a three-day drop. This is neither `open` nor `closed`.

When the gate is `closed`, the LR program runs in a lighter mode: take small steps, keep the load minimal, and do not assume a stable rhythm. When the gate is `indeterminate`, take only safe introductory steps and collect the missing data. Do not confirm that the protective condition is met. Both modes are valid for PD.METHOD.015 "First Development Slot," but neither confirms the transition from stage 0 to stage 1. The Learner RCS gate in FORM.089 separately determines the transition from Casual to Practitioner.

**Relation to the Learner RCS gate from stage 1 to stage 2 (PD.FORM.089; PD.FORM.061):** The stage 0 → stage 1 transition has a protective precondition (saneness). The stage 1 → stage 2 transition uses a separate two-part gate, `bh → cp`. FORM.097 §4 describes the full program schedule of 10 hours and $10 per week. It does not set a requirement for entry or for the transition from stage 1 to stage 2.

---

## 6. Boundary with PACK-personal / personal-development

Physical condition is not a development method. It does not teach people to work, learn, reflect, or strategize. Methods such as Time Accounting (PD.METHOD.001), learning methods (PD.METHOD.003-005, PD.METHOD.087), Day Rhythm for closing the day (PD.METHOD.012), and Strategizing (PD.METHOD.008) build on it. Participants use Physical Condition Check (PD.METHOD.088) within the program, in phase S2, topic 5, as the author decided on 16 December 2026.

**What the physical condition description does not do:**

- It does not prescribe a diet. That is the dietitian's responsibility, outside the pack.
- It does not prescribe a training plan. That is the trainer's responsibility, outside the pack.
- It does not prescribe medical interventions. That is the physician's responsibility, outside the pack.
- It does not describe methods for improving health, such as yoga, biohacking, or fasting. These belong to a separate knowledge domain outside the focus of PACK-personal.

**What the physical condition description defines:** four indicators, shared minimum thresholds, and responses to drops below baseline. With PD.METHOD.088, participants use these to check whether their body functions well enough to sustain the program and to spot drops. The program has no entry gate, as the author decided on 16 December 2026.

**Analogy with the PACK-personal state-of-the-art boundary:** The [pack manifest](../../00-pack-manifest.md) (§ "Out of Scope") states that the pack does not cover therapy or clinical practice. Physical condition is an engineering-level sufficiency check. Therapy, medical treatment, and high-performance sports belong to separate domains.

---

## 7. Relation to existing formalizations

| Formalization | Relation |
|---|---|
| PD.FORM.080 (Stage-Direction Matrix) | Physical condition is a level below stages 1–5, but it is not a stage or an entry requirement for stage 1, "Casual," as the author decided on 16 December 2026. It does not change stages 1–5. |
| PD.METHOD.088 (Physical Condition Check) | Participants use this method to record the four indicators, calculate baselines, and respond to drops. It replaced PD.METHOD.046, 047, and 048. |
| PD.FORM.020 (Dissatisfaction Levels) | A drop in physical condition is a dissatisfaction at the scale of the body, the lowest system scale for dissatisfactions. |
| PD.METHOD.020 (Checking the Hygiene Minimum) | The hygiene minimum consists of six outcomes of the LR program (PD.FORM.001 §3). A separate method sustains each outcome. PD.METHOD.020 checks once a week whether each outcome still holds. Physical condition is one level below this: the body must function well enough to apply those methods. Records from PD.METHOD.088 help verify the "Balance and Resources" outcome. |
| PD.FAIL.021 (Ignoring Sleep and Daily Routine) | This failure mode describes what happens when physical condition is insufficient. The formalization defines what sufficient physical condition looks like. |
| PD.FORM.097 (Worldview as Executable Code) §4 | The full program schedule is 10 hours and $10 per week. It is not an entry gate. Sufficient physical condition supports a safe start and a gradual increase toward that schedule. |
| PD.PRINC.034 (Evening Alarm) | The principle that "the daily routine starts with falling asleep" follows from the priority of sleep in stage 0 physical condition. |

*Systemic Fitness* describes practices for working with the body. It does not explain how to measure sleep, movement, nutrition, or energy.

---

## 8. Antipatterns in use

| Antipattern | Description | Consequence |
|---|---|---|
| **Physical condition as the first stage of the program** | Treating stage 0 as the LR program's "zero stage" | The LR program drifts into health improvement. |
| **Substituting health improvement methods** | Using PD.FORM.138 to justify recommendations on yoga, diet, or training | The pack duplicates the work of trainers, dietitians, or physicians. |
| **Sufficiency perfectionism** | Reading the baseline as an optimum: "8.5 hours of sleep plus REM sleep" | Every week looks like a drop below baseline. The person stays on a lighter schedule instead of following the program's usual rhythm. |
| **Averaging across indicators** | "Sleep is poor, but movement is excellent, so overall sufficiency is fine." | A drop stays hidden, and the 10-hour weekly rhythm breaks down for no apparent reason. |
| **Taking a long break after a drop** | "An indicator dropped, so I will take a week off from the program." | The person drops out instead of resuming the program (PD.FAIL.069 "Fragility Under Learning Difficulty"). |

---

## 9. Open questions for later phases

1. **Calibrating the baseline to the individual.** The shared baselines are universal, including 8 hours of sleep, as the author decided on 16 December 2026, and 2 days with movement per week. Individual norms can vary with chronotype, age, and occupation (see PD.FORM.073 "Chronotype Synchrony Effect"). **The author resolved this on 16 December 2026:** for sleep, steps, and energy, subtract a margin from the average to get the personal baseline. Use the higher of that value and the shared threshold. For nutrition and days with movement, use only the shared threshold. See [PD.METHOD.088](../../03-methods/PD.METHOD.088-physical-layer-check.md) for the calculation.
2. **Integrating Pillow through MCP.** Participants currently read their sleep data in Pillow and record it manually in Day Close. Automatically transferring data from Pillow to the Digital Twin through MCP is a System Development (DS) task outside the pack.
3. **Expanding the recovery metric.** A self-rated energy score from 1 to 5 is a minimal viable proxy. More precise proxies, such as HRV, ECG, and sleep stages, require wearables and validation. This question remains open.
4. **Relation to PD.FORM.038 (Productive State Scale).** The productive state scale (0–5) overlaps with the recovery metric (1–5). The question was whether the recovery metric could apply the PD.FORM.038 scale to physical condition. **The author resolved this on 16 December 2026:** participants rate their state twice a day. In the morning, they rate their productive state from 0 to 5 to decide what to take on that day (PD.METHOD.022, PD.FORM.038). In the evening, they rate their end-of-day energy from 1 to 5 to check whether they recovered during the day (PD.METHOD.088). They record sleep quality in the morning sleep entry under PD.METHOD.080. It does not count as a separate state rating.

---

## 10. History

- **31 May 2026** — The author set the initial thresholds as a hypothesis. The formalization addresses a gap: a commitment of 10 hours per week makes no claim about whether the body can sustain it.
- **16 December 2026** — The author aligned the description with PD.METHOD.088. The program has no physical entry requirement, so section 5 no longer applies. Stage 0 and phase S0 are distinct. The check assesses drops by week and also uses a single-day alert. The author removed the reference to *Systemic Fitness* as a measurement guide and resolved questions 9.1 and 9.4.
- **16 December 2026** — The description limited personal baselines to sleep, steps, and energy. Nutrition and days with movement use shared thresholds. The revision specified three or more missed meals as the weekly signal for a nutrition drop, clarified the movement and end-of-day energy metrics in section 3, and removed remaining wording that implied an entry gate.
> 16 December 2026 — The author renamed "physical layer" to "physical condition" and "sublayer" to "indicator," and removed "stage 0" from the titles.
> 16 December 2026 — The author approved the text.
> 16 December 2026 — The list of methods that build on physical condition replaced the reference to reflection methods (PD.METHOD.028) with Day Rhythm for closing the day (PD.METHOD.012). PD.METHOD.028 was retired.
> 16 December 2026 — Section 7 clarified that the hygiene minimum consists of six LR program outcomes, each sustained by its own method. PD.METHOD.020 checks those outcomes.

