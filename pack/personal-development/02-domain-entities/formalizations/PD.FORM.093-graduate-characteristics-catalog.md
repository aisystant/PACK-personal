---
created: 2026-05-04
epistemic_stage: hypothesis
id: PD.FORM.093
related:
  informs:
  - MIM.R.007
  - MIM.R.009
  - MIM.SOP.001
  refines:
  - PD.FORM.029
  - PD.FORM.080
  uses:
  - PD.CHR.001
  - PD.CHR.002
  - PD.CHR.008
  - PD.FORM.001
  - PD.FORM.003
  - PD.FORM.029
  - PD.FORM.062
  - PD.FORM.080
  - PD.FORM.087
  - PD.FORM.088
  - PD.FORM.089
  - PD.FORM.090
  - PD.FORM.091
status: draft
subtype: formalization
summary: 'Catalog of eight characteristics of the Proactive Learner profile: five
  required and three supporting. FORM.093 defines two checks in the full stage 5 gate:
  the metric profile and a recent real-world change at scope level ≥2. FORM.089 defines
  the third check, the dual RCS gate (`bh` + `cp`). Stage 5 can mark advanced completion
  of Personal Development (LR) and readiness for Work Development (RR), but it does
  not mean that Work Development has started.'
trust:
  F: 2
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-12-22
valid_from: 2026-05-04
version: v1.4
---

# Formalization: Proactive Learner Profile Catalog

## 1. Purpose

**Problem.** The current PD.FORM.003 §5 defines the boundary between the programs: stage 4 marks basic completion of Personal Development (LR), while stage 5 can mark both advanced completion of Personal Development and readiness for Work Development (RR). The 4→5 transition needs a reproducible profile. The Diagnostician (MIM.R.009) and Navigator (MIM.R.007) need to know (a) *exactly what* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics block the transition and which only supplement the assessment. The actual start of Work Development is a separate event.

**Solution.** The catalog defines eight characteristics with operational formulas and two FORM.093 checks: a metric profile and a real-world change. Together with the dual RCS gate, these form the full three-part gate in PD.FORM.089 §5.2. A specific Work Development program checks its requirements for operational work in an AI environment separately at enrollment. These requirements do not add a hidden fourth condition to this gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the 4→5 transition. The Diagnostician compares it with the actual baseline when assessing readiness for stage 5 and Work Development. A human mentor awards stage 5.
2. **Routing Tailor interventions.** If a Proactive Learner profile characteristic falls below target, the lever matrix (§6) points to the FORM.094 learning area to use (W / M1 / M2 / M4 / resources). These labels are not fields in the current RCS.
3. **Measurement architecture.** §5 specifies which Activity Hub events and self-report questionnaires produce the values. The Calc engine uses these values as input.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two distinct views of the same measurement system. PD.FORM.089 §5.2 defines how they combine. See §2.

---

## 2. Key distinction: characteristic ≠ lever

> **HD candidate for `.claude/rules/distinctions.md`.** Without this distinction, the measurement architecture conflates composure (an observable property) with M1 Self-Development Methods (a learning area used for intervention). This violates the FPF distinction Object ≠ Description ≠ Carrier and causes two problems: (a) the Tailor gets a recommendation to improve composure but does not know *how* to improve it; (b) a change in exposure to a learning area is mistaken for an increase in `bh.*` or `cp.*`.

| View | What it is | Example | Where it lives in Memory |
|------|------------|---------|--------------------------|
| **Proactive Learner profile characteristic** | Observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (field name retained for compatibility) |
| **Lever** | Intervention mechanism (program input) | Worldview (W), Self-Development Methods (M1), IWE (M2), systems thinking (M4), external resources | The development plan and Tailor assignments, not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes in the code or runtime change the behavior. We measure *behavior* but intervene in the *code and runtime*.

**Test:** “Can you assess this property of the person *directly* through observation, dialogue, or an artifact?” If yes, it is a characteristic. “Is this a method, tool, or belief *through which* something changes?” If yes, it is a lever.

**Conflation antipattern.**
- ❌ “Improve composure through composure” (lever ≡ characteristic; a tautology).
- ❌ “Include M4 in the Proactive Learner profile catalog” (M4 is a lever; the output is the *capability to produce systems analyses*, not M4 itself).
- ✅ “Improve the production capacity characteristic of the Proactive Learner profile through the M1 lever (composure as a method) and the M4 lever (systems analysis).”

**Relation to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to measurements of a person. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how it is described). The data source is the *Carrier* (where the data is stored). A lever is an *Object* of a different class (a mechanism), not a *Description* of the characteristic.

---

## 3. Catalog of eight characteristics (A1)

### 3.1 Summary table

| # | Characteristic | Category | Target baseline for 4→5 | Relation to PD.CHR.001 | Related FORM.089 RCS signals (not substitutes for the index) |
|---|----------------|----------|-------------------------|------------------------|-------------------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | New (superset of CHR.K.002 Intellectual Development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | New (hours and rhythm stability) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Production capacity** | gate | ≥4 | New | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | New (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (work environment context) |
| 8 | **Stress resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (rhythm stability context) |

**Categories:**

- **Gate (five characteristics: 1–5)** — each requires a baseline ≥4 for the 4→5 transition, alongside the RCS gate in PD.FORM.089 §5.2 and the real-world change condition (§7.2).
- **Supporting (three characteristics: 6–8)** — a baseline ≥3 is desirable, but these characteristics do not block stage 5 confirmation. A low score calls for an individual plan in the advanced Personal Development trajectory or in Work Development, not an automatic return to stage 4.

**Why these five gate characteristics.** The transition to Proactive Learner checks two objects of development (worldview × mastery, FORM.001 §5.1). The five gate characteristics are observable manifestations of these two objects:
- Clarity reflects a mature worldview and systems thinking (`cp.wld` + `cp.int`).
- Agency is a sustained ability to initiate and direct action, linked to `bh.agn` + `cp.agt`.
- Composure and regularity reflect two aspects of M1 mastery: maintaining a chosen focus (composure), and putting in enough hours at a stable rhythm (regularity).
- Production capacity reflects M1 + M2 + M4 together: the graduate carries work through to an artifact.

**Why these three supporting characteristics.** Productivity, resourcefulness, and stress resilience help *sustain* mastery; they do not define it. The Personal Development → Work Development continuum develops them without making them stage 5 blockers. Low scores remain visible and inform the development plan.

### 3.2 Cards for the eight characteristics

#### 1. Clarity (gate)

**Definition.** The capability to see the world as a system: to understand *why*, *what*, *how*, and *when* to learn and act. It is not about knowing the answers. It is about keeping all four questions in view, both inward and outward. See PD.FORM.080 §8.1.

**What we observe in a graduate:**
- Articulates the “why” (mission) and connects it to what matters personally.
- Distinguishes the system of interest from the systems that create it, a role from its performer, and a method from a tool.
- Asks the four questions unprompted when facing a new task.
- Makes assumptions that can be tested rather than treating them as dogma.

**Relation to CHR.001:** a superset of CHR.K.002 Intellectual Development (CSLC: everyday thinking → transdisciplinary systems thinking), plus the FORM.089 `cp.wld` and `cp.int` views and the `bh.awr` signal. Clarity is not reducible to any of these. CHR.K.002 concerns *methods of inquiry*, while the RCS views concern worldview and systems thinking. Clarity integrates them into a **working artifact of thinking**.

**Antipattern:** Knowing systems thinking terminology ≠ clarity. Clarity means applying distinctions to an actual task, not reciting them from memory.

#### 2. Agency (gate)

**Definition.** The capability to bring about change: initiate actions, carry them through to a result, and act without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` view, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What we observe in a graduate:**
- Initiates ≥80% of actions (FORM.089 §4 `cp.agt`, idx 5).
- Runs several independent projects at once.
- Acts under uncertainty without losing momentum.
- Sets an agenda for the inner circle, not just for themselves.

**Relation to CHR.001:** direct correspondence with CHR.K.001. **Relation to FORM.089:** `bh.agn` provides a behavioral signal, while `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures sustained agency in the transition profile. The scales are related but not interchangeable. See §2.

**Mismatch with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency counts the share of decisions the person makes (PD.FORM.089 §13.1, general rule 1). The Profiler’s current `agency_idx` combines activity and regularity rather than measuring agency (§5.2, card 2). Events do not identify who initiated the action. Setting an agenda for the inner circle is a sign of scope (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** A characteristic of a person: how well they keep attention and work on a chosen focus and return to it after a distraction. This applies within a slot and across a day, week, month, quarter, or year. Composure is not about working a lot. It is about maintaining a chosen focus, noticing a lapse, and returning to it. Composure does not measure state management, which belongs to productive state (FORM.038), or hours, which belong to regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What we observe in a graduate:**
- Reliably maintains the quarterly focus (level ≥3 in the quarter window for two consecutive quarters; PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses stop moments as a skill, without deliberate effort.
- Returns to the chosen focus within one day of a lapse (FORM.080 §7).
- Changes the plan for the period deliberately and records why.

**Relation to CHR.001:** corresponds to CHR.W.005 (volitional: concentration on the task) and relates to the FORM.089 `cp.rhy` and `cp.skl` views. RCS measures rhythm and self-development mastery. Composure here is the sustained, observable management of attention. Both measures must show maturity at the transition gate, but their scores cannot substitute for each other.

**Two meanings of composure.** The pack uses “composure” for (a) the M1 set of methods (FORM.080 §3.1), assessed through `cp.rhy` and `cp.skl`: what a person *does* to manage attention; and (b) the characteristic in this card: the *capability* to manage attention as an observable property. Any gap must remain visible. Mastering the methods does not guarantee consistent use in a difficult situation.

#### 4. Regularity (gate)

**Definition.** Maintaining a rhythm of working with methods over time. One productive week is not enough: the pattern must hold for 12+ weeks. See FORM.001 §4.1 (“Development rhythm without heroics”) and FORM.003, stages 4–5.

**What we observe in a graduate:**
- Sustains ≥10 hours per week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to travel, illness, or crises without losing it.
- Works autonomously for four weeks without an external assignment (FORM.001 §5.5 C).
- Has ≤1 lapse per month and recovers within one day.

**Relation to CHR.001:** new (no direct correspondence). It derives from M1 + M2 in terms of *stability over time*. Distinction from composure (clarified on 17 November 2026, PD.FORM.145 §2): composure means maintaining the chosen focus across windows from a slot to a year. It includes consistently setting aside a slot for something new, regardless of its duration. Regularity measures hours and rhythm stability across 12+ weeks. The earlier distinction between composure as an immediate measure (the current week) and regularity as a baseline (4–12 weeks) no longer applies. Window length does not separate the two characteristics: composure also uses windows longer than a week.

**Antipattern:** “I do it every day” ≠ regularity if it takes heroics. Regularity is a rhythm built into the way the person works and supported by methods and the environment.

**Clarification on 21 November 2026.** The decision on 20 November 2026 limited regularity hours to development hours: study and work the person marks as practice of a method they are mastering in a development slot. The ≥10 hours per week threshold means development hours. Total time working in IWE is a separate indicator, “time in IWE.” It appears alongside the profile but is not a characteristic and does not count toward the stage or graduate gate. Under the scale specification (Part 8, following an independent check on 20 November 2026), four weeks of autonomy without an external assignment indicates agency and does not count toward regularity. Lapses and the number of weeks without a lapse signal composure. The person is the carrier (PD.FORM.089 §13.1, general rules): parallel agent conversations do not multiply the person’s hours.

#### 5. Production capacity (gate)

**Definition.** The capability to carry a task through to an artifact (work product). Starting or thinking about a task is not enough: the person closes it with a result. FORM.001 §4.6 and §5.5 A: “≥1 project carried through to a result” and “a pack with ≥10 peer-reviewed entities.”

**What we observe in a graduate:**
- Consistently produces ≥3 work products per month (FORM.080 §§7–8).
- Gets a pack with ≥10 entities through peer review.
- Operates IWE autonomously, with four architectural views: systems, descriptions, roles, and artifacts (FORM.001 §5.5 B).
- Has at least one artifact checked externally or reused in a personal project. Passing something on through mentoring, a post, or a talk can serve as alternative supporting evidence, but is not a gate requirement.

**Relation to CHR.001:** new (no direct correspondence). It reflects M1 + M2 + M4 together: the composure to finish (M1), IWE protocols to document the result (M2), and systems analysis to improve its quality (M4). It appears in part at stages 1–3 and is standard behavior at stages 4–5.

**Note.** Do not confuse it with productivity (#6). Production capacity asks *whether the person carries work through to an artifact at all*, on a 0–5 scale from zero work products per month to a sustained five or more. Productivity asks *how much value the person produces per unit of time*: the density of valuable work within a slot.

**Range (21 November 2026; scale model adopted on 17 November 2026).** The scale runs from 0 to 5, with “no data” as a separate label. The rubric below still uses 1–5, and the gate accepts only integers from 1 to 5. Mapping the 0–5 scale to the gate requires calibration. The person is the carrier: they decide whether the result is ready and accept it. The amount completed with the AI environment is a measure of the person–AI environment pair, not the person’s level. The carrier has its own field. Under the decision on 20 November 2026, item 7a, scope is recorded as an integer from 1 to 6.

#### 6. Productivity (supporting)

**Definition.** The density of valuable work per unit of time. It relates to productive state (FORM.038) and the golden-hour rule: do important work when your state supports it, not merely when time is available.

**What we observe in a graduate:**
- Applies the golden-hour rule deliberately (FORM.038 §4.1).
- Uses self-observation to distinguish working with energy from working while depleted.
- Reserves the golden hour for complex work products, such as M4 analyses and original artifacts, instead of leaving them for spare time.
- Asks whether today’s work meets the quality standard, not just whether it is done.

**Relation to CHR.001:** new (no direct correspondence; CHR.K.002 Intellectual Development is related but broader). It derives from M1 (state management) + M4 (fit between method and task). It does not block the transition. The supporting target of ≥3 indicates that the person *can* manage productivity without requiring peak performance.

**Antipattern:** Many hours in WakaTime ≠ productivity. Productivity measures value per unit of time, not the amount of time spent.

**Two carriers (recorded on 21 November 2026).** The pilot noted: “There is an external sign of value. Both I and the pair have productivity. I have a scale from 0 to 5.” The measures are separate. They reflect the current interpretation of the scale specification (Part 9.6), which the pilot can revise. For the person–AI environment pair, the measure is the share of hours spent over 4–8 weeks on products with an external sign of value: someone accepts, applies, or independently verifies them. The carrier has its own field. For the person, the measure uses the community’s 0–5 productive state scale (scale specification B). The description in PD.FORM.038 differs from this scale and needs updating after the pilot’s second step. A rating of “now” remains a state; the characteristic is the person’s typical level over 4–8 weeks. The signs above, such as using the golden hour and working when energy is available, describe management of productive state (scale specification, Part 10), not value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The capability to mobilize and reallocate resources such as time, budget, mentors, and communities to meet the needs of a task. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2 (the “Mobilization” column). Having resources and tools available and being able to access them is resource availability (clarified on 21 November 2026). The former reference to the CSLC “Scarcity → Abundance and Diversification” scale in PD.FORM.062 pointed to a scale that the document does not contain.

**What we observe in a graduate.** An instance of work needs a resource, and the person actually secures or reallocates it. Mobilization speed measures the time from the decision to actual use of the resource (PD.CHR.008 §3). The budget, mentors, communities, and available tools describe the conditions in which the person acts.

**Relation to CHR.001:** direct correspondence with CHR.K.004. On 21 November 2026, the definitions in CHR.K.004 and PD.CHR.008 §1 were aligned around mobilization.

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, environment, and geography. The supporting target of ≥3 indicates the capability to mobilize resources, but the absolute level can vary. A score below 3 does not block stage 5. It calls for an explicit plan for working with resources.

#### 8. Stress resilience (supporting) — added as the eighth characteristic

**Definition.** The capability to return to equilibrium after a disruption such as stress, failure, or conflict. See the self-righting toy model (PD.CHR.002). The measure is not the absence of a reaction, but the speed and reliability of recovery. **Clarified on 21 November 2026.** The decision on 20 November 2026 set recovery time on the PD.CHR.002 scale as the measure. GAD-7 anxiety is an accompanying indicator, not the measure. Under the scale specification (Part 9.1, following an independent check on 20 November 2026), the disruption is emotional. Recovery after fatigue or a break concerns work capacity (PD.CHR.009). Stop moments are a method, not a measure. Maintaining the weekly focus despite a disruption concerns composure.

**What we observe in a graduate:**
- Recovers from a serious disruption in minutes to an hour (PD.CHR.002 §3, idx 4–5).
- Stays with the week’s plans. This describes composure and accompanies the highest level on the PD.CHR.002 scale.
- Uses stop moments. This indicates use of a method.
- Does not carry emotions from one role into another (PD.FORM.031).

**Relation to CHR.001:** direct correspondence with CHR.K.003 (stress resilience) and PD.CHR.002 (emotional stability as its observable manifestation).

**Why it is eighth and why it is supporting.** The catalog added stress resilience on 4 May 2026. Personal Development does not develop it directly. Mature M1 methods (stop moments and routine), separation of roles (FORM.031), and a resource base support it. A score of ≥3 means recovery takes hours rather than days. A score below 3 signals a risk of losing prior gains and requires a plan item, but does not by itself block the transition.

---

### 3.3 Time horizons for emergence (FPF C.27)

> Added on 11 May 2026 under FPF Temporal Claim Adequacy: each characteristic develops on its own time scale. Saying “the characteristic has emerged” does not mean the same thing for every characteristic. State the time horizon explicitly.

| Characteristic | Typical time horizon for emergence | Note |
|---|---|---|
| 1. Clarity | From the first weeks to months (by layer: memes → systems explanations → transdisciplinary thinking) | The first layer develops quickly; the third takes longer. |
| 2. Agency | Several months to half a year | Requires many completed cycles of initiating and following through. |
| 3. Composure | 4–12 weeks for slot and day windows; longer for week and longer windows (PD.FORM.145) | Establish M1 methods within a quarter; maintain quarterly focus for two consecutive quarters. |
| 4. Regularity | Sustained for 12+ weeks (one quarter) | Stability over time is part of the definition. |
| 5. Production capacity | Several months to half a year | Demonstrated through 3+ work products per month. |
| 6. Productivity | Half a year or more | Requires mature M1 and M4. |
| 7. Resourcefulness | Varies with external factors | Supporting target ≥3. A low score is visible in the profile and affects recommendations, but does not block stage 5. |
| 8. Stress resilience | One year or more | Requires many disruption → recovery episodes with measured recovery times. |

**Implications.**

1. **Do not interpret the absence of a characteristic early on as regression.** If production capacity has not emerged by week 8, that is expected. Its horizon is months.
2. **Dunning–Kruger effect for calibrated confidence (agency).** Over several months to half a year, expect a Dunning–Kruger dip: early confidence (R in B.3) → a dip as clarity improves and the person sees how much they do not know → a return to calibrated confidence (F). The dip is an expected part of the trajectory, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse the stage transition with the characteristic’s time horizon.** The Disciplined → Proactive transition (FORM.080 §7.1) is a specific event. The characteristics develop gradually beforehand on different time scales.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|------------------------------|----------|
| Clarity | Superset of CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | New |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | Existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | Existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | New |
| Production capacity | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | New |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | New |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (work environment context) | Existing |
| Stress resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (rhythm stability context) | Existing |

A relationship indicates correlation and a source for calibration. It does not make the 093 indexes equivalent to the RCS views.

**Conclusion:** four characteristics (agency, composure, resourcefulness, and stress resilience) already exist in the pack as cyber or volitional characteristics. This document adds four Personal Development program characteristics: clarity, regularity, production capacity, and productivity.

### 4.2 Where each characteristic lives in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calc engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calc engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calc engine, using M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calc engine, using a rolling 12-week window |
| Production capacity | `Memory.Derived.graduate_profile.production_capacity_idx` | Calc engine, using work product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calc engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | The Profiler writes a technical measure of active days. No confirmed source of mobilization observations exists yet (§5.2, card 7). |
| Stress resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | The Profiler leaves the field empty. No source of recovery-time observations exists yet (§5.2, card 8). |

> **Boundary:** definitions and scales (this document) belong to **Persona** (writer: the methodologist). Index values for a specific person belong to **Memory.Derived** (writer: the platform). See distinction HD #27.

---

## 5. Measurement formulas (A2)

> **CSLC principle (FPF A.18).** Each formula contains **C**haracteristic (name) + **S**cale (type) + **L**evels (rubrics 1–5) + **C**oordinates (anchors). Each baseline formula specifies its data sources, smoothing window, and rule for converting the result to an index.

### 5.1 General principles

**Two-layer architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automatic layer** (continuous, calculated daily from events) — Activity Hub, WakaTime, Git, and AI chats.
- **Self-report layer** (periodic, every 2–4 weeks) — surveys in the bot, including self-assessments of clarity and agency. The sources for resourcefulness and stress resilience are described separately (§5.2, cards 7 and 8).

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# invariant:
auto_weight + self_weight == 1.0
```
- At stages 1–2, `self_weight ≈ 0.7` and `auto_weight ≈ 0.3` because little automatic data is available.
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3` because enough artifacts are available.
- The draft keeps the self-assessment weight for productivity at `self_weight ≥ 0.5`. The weights for resourcefulness and stress resilience remain open until the sources are verified (§5.2, cards 7 and 8).

**Baseline window:** rolling average over 4–8 weeks for composure and productivity, 12 weeks for regularity and production capacity, and four weeks for the remaining characteristics. See PD.FORM.088 §2.1: current value ≠ baseline.

### 5.2 Formulas by characteristic

#### 1. Clarity (clarity_idx)

**Scale:** ordinal, 1–5.

**Rubrics (CSLC Levels):**

| Idx | Operational baseline indicators (4+ weeks) |
|-----|--------------------------------------------|
| 1 | Uses everyday narratives. Does not distinguish a system from a process or a role from its performer. Does not recognize their assumptions. |
| 2 | Applies 2–3 basic distinctions (D.139, D.140, D.141) to familiar tasks. Begins to recognize assumptions. |
| 3 | Uses 5–7 distinctions in new contexts. Articulates why a project matters. Notices contradictions in their own assumptions. |
| 4 | Asks four questions (why, what, when, and how) in both directions for significant tasks. Applies distinctions automatically. |
| 5 | Creates and justifies new distinctions with a distinction, test, and example. Teaches others to perform systems analysis. |

**Automatic composite:**
- Share of work product contexts that explicitly state the “why,” system of interest, or roles, out of all work products for the period.
- Use of distinctions in captures, fleeting notes, and posts (an NLP classifier uses a list of 60+ key D.* and FPF.* labels).
- Quality of systems analyses in work product contexts, calibrated against the `cp.int` rubric. `bh.awr` acts as a behavioral proxy, not a ready-made clarity index.

**Self-report composite:** three questions in a periodic survey:
- “Describe your latest important task in terms of roles, boundaries, and the system’s promise.” (Score the structure of the response using a 1–5 rubric.)
- “Which assumption did you revise in the past month?”
- “Which four questions do you ask before starting a new project?”

**Activity Hub sources (events):**
- `learning.domain_event` events of type `wp_context_created` or `wp_context_closed` — the payload indicates whether the “why” and “system of interest” sections are present.
- `learning.domain_event` events of type `capture_created` — language analysis.
- `learning.domain_event` events of type `survey_response` — self-report.

#### 2. Agency (agency_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.agt` rubrics in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Neither is an exact substitute for `agency_idx`.

**Current calculation.** The current Profiler calculates an activity and regularity index from slot regularity, activity, learning, responses to notifications, and length of participation. If there is no data, it writes 1. The calculation is separate from the agency measure (PD.FORM.089 §13.1.2). The `wp_created` event records the creation of a work product. It does not yet have a confirmed indicator of who made the decision.

**Proposed automatic composite:**
- Share of work products the person decides to create on their own. The calculation requires evidence of who made the decision. Until there is an agreed source, the value is “no data.”
- Share of sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a dissatisfaction in a note to starting a work product in response (timely action).

**Self-report composite:** one or two questions in a periodic survey, plus analysis of the bot’s FSM state: whether the person responds to a nudge and whether they initiate conversations.

**Activity Hub sources:**
- `wp_created` — records that a work product was created. The contract must distinguish three cases: the person decides independently, accepts an agent’s proposal, or revises the agent’s proposal. The profile data contract v0.4 describes how to store evidence. The owner of the related work defines the authorship event schema.
- `session_start` with `entry_point`.
- `notification_responded` (candidate source; its relationship to `bh.agn` requires calibration).

#### 3. Composure (composure_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.rhy` and `cp.skl` rubrics in PD.FORM.089 §4 without using them in place of the separate composure characteristic. In the transition profile, the automatic layer carries more weight than self-report.

**Target model (hypothesis, 17 November 2026):** PD.FORM.145 defines a composure scale of 0–5 for each window from a slot to a year. The following composite is a proposal pending calibration. Under the target model, weekly hours measure regularity, not composure (card 4). Day Open and Day Close signals provide context, not level anchors. The self-report question about planning around one’s state concerns productive state (PD.FORM.038).

**Current calculation (checked on 21 December 2026):** `activity-hub/dt_calc.py` calculates the indicator from days with practice, not from hours or Day Open events. The list below describes the proposed composite, not the live calculation. The live calculation uses the same input signal as regularity and does not measure composure as defined in the target model.

**Proposed automatic composite:**
- WakaTime + LMS events: hours per week spent on Self-Development Methods (`marathon_step`, `training_attempt`, and focus sessions).
- Regularity of Day Planning: share of days with a Day Open (`day_open`) and a Day Close (`day_close`).
- Recovery after a lapse: time from `streak_broken` to resuming the rhythm (median of the last three lapses).

**Self-report composite:** two questions in a periodic survey about using stop moments and planning around one’s state.

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed` — hours spent on methods.
- `day_open`, `day_close` — Day Open and Day Close. Slot time entries are stored separately (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the person masters the technical setup).

#### 4. Regularity (regularity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Chaotic pattern. Up to one week of activity at a time, followed by a long stretch of inactivity. |
| 2 | Two to four weeks of activity at a time, followed by a two- to three-week lapse. Tries to recover. |
| 3 | Sustains ≥6 hours per week in at least 8 of 12 weeks. A lapse lasts 1–1.5 weeks; a nudge prompts recovery. |
| 4 | Logs ≥10 hours per week in 11 of 12 weeks. A lapse lasts ≤1 week. Adapts to circumstances such as vacations or illness while maintaining the minimum. |
| 5 | Logs ≥10 hours per week in all 12 weeks, plus four weeks of autonomy. Adapts to any circumstances without losing all progress. |

**Mismatch (21 November 2026).** The four weeks of autonomy in index 5 and the four-week autonomy item below indicate agency and do not count toward regularity. Only development hours count (card 4, §3.2). The rubric remains until it is replaced in accordance with the scale specification (Part 8). The code does not use the rubric; the Profiler uses the share of active days.

**Automatic composite (dominant; narrowed by decision R2, `PD.FORM.089 §13.3`, on 13 September 2026; an independent check on 14 September 2026 clarified the basis).** Regularity and composure (#3) used overlapping input signals. As of the 21 December 2026 code check, the composure calculation uses days with practice, duplicating regularity rather than merely using a different window for hours. The narrowed composite keeps elements that do not belong to composure:
- 12-week rhythm stability: proposed measure based on hours spent on methods and `slot_regularity`, with `bh.sys` and `bh.stb` as reference standards (FORM.089 §12). The current composure calculation does not use this signal. It uses days with practice and therefore duplicates regularity. The target model (PD.FORM.145) assesses composure by whether the person maintains a chosen focus across windows from a slot to a year.
- The former four-week autonomy criterion now belongs to agency (§5.2, card 2). Observing it requires an agreed indicator of who decided. Creation of a work product alone does not establish autonomy.

**Self-report composite:** one question in a periodic survey about how the person adapted their rhythm to circumstances in the past month.

**Activity Hub sources:** the proposal uses hours spent on methods and planning data. The current composure calculation uses days with practice. The aggregation window alone does not distinguish the two characteristics in the PD.FORM.145 target model.

**DDL dependency:** the 12-week calculation requires a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` is part of this (see §5.5).

**Unchanged by this revision:** the `≥4` threshold and the structure of the 4→5 transition calculation (§5.4). Decision R2 redefines regularity and its signals, not the thresholds or the transition formula.

#### 5. Production capacity (production_capacity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Produces no artifacts, or one low-quality artifact per quarter. Opens work products and leaves them unfinished. |
| 2 | Produces one work product per month at minimal quality. Artifacts are rough and do not undergo peer review. |
| 3 | Produces two work products per month. Starts a pack with ≥3 formalizations. Completes artifacts, but their quality requires revisions. |
| 4 | Consistently produces 3+ work products per month. Has a pack with ≥10 entities. At least one artifact passes an external check or is reused in a personal project. Passing it on to others can serve as alternative supporting evidence but is not required. |
| 5 | Produces 3+ work products per month, has a peer-reviewed pack, operates IWE autonomously (four architectural views), and completes ≥1 project with an external result. |

**Automatic composite (dominant):**
- Work product closure rate: `wp_closed` events per month (three-month median).
- Pack metrics: number of formalizations (pack repository commits and lint status).
- IWE maturity: artifacts from `audit-installation` runs (inventory, MCP, and ritual components).
- Git activity in DS repositories: commit quality (sample check once per quarter).

**Self-report composite:** two questions in a periodic survey: Which artifact did you finish? Where did someone check or reuse it? Passing the artifact on is a separate supporting indicator. Its absence does not lower the required metric.

**Activity Hub sources:**
- `wp_created` and `wp_closed` — work product creation and closure events. Verify the names of pause and archive events against the source before adding them to the calculation.
- `pack_entity_created` and `pack_entity_peer_reviewed` — pack metrics (proposed events that do not yet exist).
- `audit_installation_completed` — IWE maturity.

**Dependency:** the system does not yet write `pack_entity_*` events. Adding these event types is part of Calc engine v2.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|---------------------------------------------|
| 1 | Schedules complex tasks at any time without managing their state. Often forces themselves to work. |
| 2 | Notices the link between state and work. Occasionally moves complex tasks to the golden hour. |
| 3 | Applies the golden-hour rule deliberately. Uses their state to distinguish between important and urgent work. |
| 4 | Consistently schedules complex work products for the golden hour. Reschedules work instead of working while depleted. |
| 5 | Plans the day’s workload to match their state. Day Planning accounts for expected energy levels. |

**Mismatch (21 November 2026).** The rubric measures how the person manages productive state by matching tasks to it. It does not measure value per unit of time as defined in card 6. See §3.2, card 6, for the measures for the two carriers. The rubric remains until it is replaced in accordance with the scale specification (Part 9). The code does not use the rubric; the Profiler uses the share of days with a Day Open.

**Automatic composite:**
- Alignment of demanding work products (`wp_class = problem-framing` / `open-loop`) with golden-hour windows (DayPlan markers).
- Share of productive days (FORM.038 §3), based on Day Open self-assessments.

**Self-report composite (dominant, 0.6):** two questions in a periodic survey and a daily mood check at Day Open.

**Activity Hub sources:**
- `wp_started_at` within `golden_hour_window` from the day rhythm configuration.
- `day_open_self_rating` — productive state for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Measure and scale.** Resource mobilization on the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18), from 1 to 5. The old rubrics and questions about time, money, mentors, communities, and tools described availability and access. The supporting profile target remains ≥3. The owners of the related work maintain the observation labeling procedure and calibration.

**Current calculation (checked on 22 December 2026).** The Profiler writes a separate technical indicator based on active days in WakaTime. Its relationship to the capability to mobilize resources remains unconfirmed. PD.FORM.089 §13.2 describes the status of the source for resource mobilization observations. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1506).

**Proposed evidence collection.** The research scale specification §9.3 proposes examining cases of resource shortages: what was missing, what the person decided, what resource they activated or reallocated, and when. Evidence collection, labeling criteria, and use in self-assessment require a trial.

#### 8. Stress resilience (stress_resilience_idx) — supporting

**Measure and scale.** Time to recover from an emotional disruption on the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18), from 1 to 5. The GAD-7 anxiety questionnaire supplies an accompanying indicator. Stop moments indicate use of a method. Signals of a return to rhythm after a break indicate work capacity and composure (§3.2, card 8).

**Current calculation (checked on 22 December 2026).** The Profiler leaves the stress resilience field empty (PD.FORM.089 §13.2). The former weights for survey and automatic indicators belonged to a proposed measure with no confirmed source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1516).

**Proposed evidence collection.** The trial needs observations of emotional disruptions and the time it takes to return to a state in which the person can work. Check the reliability of the source and the labeling procedure separately (§10, item 5).

### 5.3 Proactive Learner profile composite formula

```
graduate_profile = {
    clarity_idx: <int 1-5>,
    agency_idx: <int 1-5>,             # complements FORM.089 cp.agt / bh.agn
    composure_idx: <int 1-5>,           # complements FORM.089 cp.rhy / cp.skl
    regularity_idx: <int 1-5>,
    production_capacity_idx: <int 1-5>,
    productivity_idx: <int 1-5>,
    resourcefulness_idx: <int 1-5>,
    stress_resilience_idx: <int 1-5>,
    computed_at: timestamp,
    gate_profile_confidence: low | medium | high,       # five required characteristics only; low if N<2 in any gate characteristic
    supporting_profile_confidence: low | medium | high  # three supporting characteristics only; diagnostic, does not block the gate
}
```

The calculation assesses confidence in the required and supporting profiles separately. A lack of evidence for productivity, resourcefulness, or stress resilience cannot lower `gate_profile_confidence` and silently block stage 5.

The Calc engine calculates the profile weekly (Sunday at 11 p.m. MSK) from:
- `learning.domain_event` (Activity Hub).
- `learning.weekly_hypothesis` (new table, see §5.5).
- `learning.daily_plan` (new table, see §5.5).
- Self-report survey responses (`survey_response` events).

For the gate, the profile remains fresh for eight days after `computed_at`. The extra day allows for a delay in the weekly calculation without allowing indefinite use of an old profile. An older value requires recalculation and yields `indeterminate`.

### 5.4 Proactive Learner profile gate calculation (composition rule)

```
profile_present = graduate_profile IS NOT NULL
profile_is_fresh = (
    profile_present AND
    graduate_profile.computed_at IS NOT NULL AND
    graduate_profile.computed_at >= now() - interval '8 days' AND
    graduate_profile.computed_at <= now()
) IS TRUE

GATE_METRICS = (
    (
        graduate_profile.clarity_idx,
        graduate_profile.agency_idx,
        graduate_profile.composure_idx,
        graduate_profile.regularity_idx,
        graduate_profile.production_capacity_idx,
    )
    if profile_present else ()
)
metric_values_valid = all(
    type(value) is int and 1 <= value <= 5
    for value in GATE_METRICS
) and len(GATE_METRICS) == 5
metric_profile_evaluable = (
    profile_is_fresh and
    graduate_profile.gate_profile_confidence in ('medium', 'high') and
    metric_values_valid
) IS TRUE

metric_thresholds_passed = (
    all(value >= 4 for value in GATE_METRICS)
    if metric_profile_evaluable else False
)

metric_gate_status = (
    'indeterminate'
    if NOT metric_profile_evaluable
    else 'passed' if metric_thresholds_passed
    else 'not_passed'
)
metric_gate_passed = metric_gate_status = 'passed'

SUPPORTING_METRICS = (
    (
        graduate_profile.productivity_idx,
        graduate_profile.resourcefulness_idx,
        graduate_profile.stress_resilience_idx,
    )
    if profile_present else ()
)
supporting_values_valid = all(
    type(value) is int and 1 <= value <= 5
    for value in SUPPORTING_METRICS
) and len(SUPPORTING_METRICS) == 3
supporting_profile_ok = (
    all(value >= 3 for value in SUPPORTING_METRICS)
    if supporting_values_valid else NULL
)
supporting_profile_confidence = (
    graduate_profile.supporting_profile_confidence
    if profile_present and
       graduate_profile.supporting_profile_confidence in ('low', 'medium', 'high')
    else NULL
)

is_nonempty_text(value) = (
    type(value) is str and len(trim(value)) > 0
)
real_change_evidence = diagnostic_session?.real_change_evidence
real_change_collection_pending = (
    real_change_evidence IS NULL OR
    real_change_evidence.collection_status IN ('not_started', 'in_progress')
) IS TRUE
real_change_evidence_valid = (
    real_change_evidence IS NOT NULL AND
    real_change_evidence.collection_status = 'completed' AND
    is_nonempty_text(real_change_evidence.q1_response) AND
    is_nonempty_text(real_change_evidence.q2_response) AND
    is_nonempty_text(real_change_evidence.decided_by) AND
    type(real_change_evidence.scope_level) is int AND
    2 <= real_change_evidence.scope_level <= 6 AND
    real_change_evidence.confidence IN ('medium', 'high') AND
    real_change_evidence.change_occurred_at >= now() - interval '3 months' AND
    real_change_evidence.change_occurred_at <= now() AND
    real_change_evidence.asked_at >= now() - interval '3 months' AND
    real_change_evidence.asked_at <= now() AND
    real_change_evidence.change_occurred_at <= real_change_evidence.asked_at
) IS TRUE
real_change_gate_status = (
    'indeterminate'
    if real_change_collection_pending
    else 'passed'
    if real_change_evidence.decision = 'gate_passed'
       and real_change_evidence_valid
    else 'not_passed'
)
real_change_gate_passed = (
    NULL if real_change_gate_status = 'indeterminate'
    else real_change_gate_status = 'passed'
)  # deprecated Boolean alias; the normative interface is the tri-state status

transition_profile_status = (
    'not_passed'
    if metric_gate_status = 'not_passed'
       or real_change_gate_status = 'not_passed'
    else 'indeterminate'
    if metric_gate_status = 'indeterminate'
       or real_change_gate_status = 'indeterminate'
    else 'passed'
)
transition_profile_ready = (
    NULL if transition_profile_status = 'indeterminate'
    else transition_profile_status = 'passed'
)
graduate_ready = transition_profile_ready  # deprecated compatibility alias
```

The diagnostic report includes `supporting_profile_ok` and `supporting_profile_confidence`. They affect recommendations but do not contribute to `transition_profile_ready`. `metric_gate_status` distinguishes an unmet threshold from an inability to evaluate the profile. A missing profile, a `NULL` or invalid required metric, confidence outside `medium|high`, or a stale calculation yields `indeterminate`. None of these cases skips the gate. `real_change_gate_status` also has three states. Missing evidence or evidence collection that is not complete (`not_started` or `in_progress`) yields `indeterminate`. Explicitly rejected evidence (`gate_not_passed`) or completed but invalid evidence yields `not_passed`. Only completed, valid evidence with a `gate_passed` decision yields `passed`. A known failure in either part takes precedence over uncertainty in the other. When the status is `indeterminate`, the resulting Boolean field remains `NULL`. The new `transition_profile_ready` field means that the Proactive Learner profile is ready to be included in the stage 5 calculation. It does not indicate an actual transition to Work Development. The old `graduate_ready` name remains a deprecated alias until consumers migrate. PD.FORM.089 §5.2 calculates the final stage 5 result by adding the composite RCS gate to this profile.

| Evidence state | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and fresh | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but the scope, confidence, dates, or required text are invalid | `not_passed` |

### 5.5 DDL dependencies (for Calc engine v2.0)

> This section specifies the pack’s *data schema requirements*. Implement the migrations separately in the tracking database repository (`learning` on Neon).

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: which aspect of `rcs_profile` or `graduate_profile` the plan targets for improvement. This supports formula calibration and auditing of lever interventions.

```sql
CREATE TABLE learning.weekly_hypothesis (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    week_start DATE NOT NULL,
    week_iso INT NOT NULL,                  -- W17, W18 ...
    target_lever VARCHAR(16) NOT NULL CHECK (target_lever IN ('W', 'M1', 'M2', 'M4', 'resources')),
    target_characteristic VARCHAR(32) NOT NULL,  -- 'clarity' | 'composure' | 'regularity' | ...
    hypothesis_text TEXT NOT NULL,           -- natural language
    expected_idx_delta SMALLINT,             -- expected increase of 0..2
    actual_idx_delta SMALLINT,               -- actual change (recorded at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** supports pilot validation of the lever matrix (§6): does an intervention using lever L improve characteristic C after N weeks?

#### `learning.daily_plan`

Stores the daily plan from Day Open and its execution at Day Close. This provides input for measuring regularity and productivity.

```sql
CREATE TABLE learning.daily_plan (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    plan_date DATE NOT NULL,
    is_strategy_day BOOLEAN DEFAULT false,
    open_completed_at TIMESTAMPTZ,
    close_completed_at TIMESTAMPTZ,
    planned_slots_count SMALLINT,            -- number of slots planned
    executed_slots_count SMALLINT,           -- number of slots completed
    self_rating_state SMALLINT,              -- 1-5: productive state in the morning
    self_rating_outcome SMALLINT,            -- 1-5: outcome quality in the evening
    golden_hour_used BOOLEAN,                -- whether the golden hour was used for demanding tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** provides an input stream for composure, regularity, and productivity. `learning.domain_event` currently holds some of the data. This table aggregates the data for fast baseline calculation.

> Implementation is a separate task: use migrations in `DS-IT-systems/learning-db` or an event gateway projection. It does not block §6 (the lever matrix), but the formulas in §5.2, items 4 (regularity) and 6 (productivity), require it.

---

## 6. Lever matrix (A3)

> **Principle.** Levers affect characteristics differently. The matrix records **hypothesized relationships** that require validation. Influence: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

### 6.1 Lever × characteristic matrix

| Lever \ Characteristic | Clarity | Agency | Composure | Regularity | Production capacity | Productivity | Resourcefulness | Stress resilience |
|------------------------|---------|--------|-----------|------------|---------------------|--------------|-----------------|-------------------|
| **W** Worldview (FORM.080 §3, CAT.001 memes) | 🟢 | 🟢 | ⚪ | ⚪ | 🟡 | ⚪ | ⚪ | 🟡 |
| **M1** Composure (methods, FORM.034) | ⚪ | ⚪ | 🟢 | 🟢 | 🟡 | 🟢 | ⚪ | 🟢 |
| **M2** IWE / Work Rhythm (ORZ) (exocortex) | ⚪ | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 | 🟡 | ⚪ |
| **M3** Professional methods | ⚪ | ⚪ | ⚪ | ⚪ | 🟡 | 🟡 | ⚪ | ⚪ |
| **M4** Systems thinking | 🟢 | 🟡 | ⚪ | ⚪ | 🟢 | 🟢 | ⚪ | 🟡 |
| **External resources** (budget, environment, agents) | ⚪ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 |

### 6.2 Reading the matrix (for the Tailor)

**Bottleneck in characteristic C → select a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (pack formalizations) | M1 (composure methods do not address this) |
| Agency | W (the “the world is a system and I can act in it” phase) | M2 (an environment that supports initiation), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected time budget) | W, M4 |
| Regularity | M1 + resources (time budget protection, environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Production capacity | M2 (IWE pipeline) + M4 (quality of analysis) | M1 (following through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (fit between method and task) | M2, resources | W |
| Resourcefulness | External resources (Work Development or Partnership Development programs) | M1 (slot protection), M2 (agents) | W, M4 |
| Stress resilience | M1 (stop moments, routine, FORM.024) | W (roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention antipatterns

| Antipattern | Description | Symptom |
|-------------|-------------|---------|
| **“Target the characteristic directly”** | Treat improving composure as an end in itself and provide motivational texts. | The person consumes content, but behavior does not change (PD.FAIL.055). |
| **“Use the wrong lever”** | Try to improve clarity by assigning more M1 composure methods. | Hours increase, but clarity does not. The person needs W + M4. |
| **“Start with everything”** | Use five levers at once. | Focus is diluted and no characteristic reaches its target baseline. |
| **“Skip M1 and move to advanced work”** | Assign M4 systems thinking when M1 is below target. | The person performs systems analyses occasionally but does not make them part of their practice. |

### 6.4 Hypotheses for validation

> **Reformulated on 11 May 2026 using FPF C.28 CausalUse-CAL.** H1–H5 use rung-2 (interventional) formulations. The **initial evidence basis** is `observationalAssociation` (rung 1): observations from the pilot cohort. The table spells out supported and unsupported uses to prevent use collapse.

| Hypothesis (rung-2 formulation) | Rung-1 formulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. An intervention in learning area W improves clarity after 4–8 weeks. | `exposure_W` in `weekly_hypothesis` **correlates** with the change in `clarity_idx` after 4–8 weeks. | observationalAssociation | Experiment planning | A causal promise of improvement |
| H2. An intervention in learning area M1 improves composure and regularity. | The time from `exposure_M1` to a change in `composure_idx` or `regularity_idx` **differs statistically**. | observationalAssociation | A/B test planning; expectation calibration | An automatic recommendation with a deadline for results |
| H3. M2 does not improve production capacity without enough M1 exposure. | Subgroups with preregistered levels of `exposure_M1` differ in their change in `production_capacity_idx` after `exposure_M2`. | observationalAssociation | Designing an intervention study | Treating learning exposure as an RCS baseline |
| H4. Stress resilience is linked to M1 and W exposure and resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | Calibrating the matrix in §6.1 | A causal recommendation without an intervention |
| H5. The effect of W may be nonlinear. | The change in `clarity_idx` differs across preregistered ranges of `exposure_W`. | observationalAssociation | Finding a threshold for a future test | Using `W=3` as an RCS field or a causal trigger |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** Always identify the rung when reporting a result. Say “H1 is supported” only when the evidence matches the rung of the claim.
2. **Do not conflate evidence bases.** Observational data ≠ interventional data. Moving to rung 2 requires an A/B experiment or an identifiable estimate, for example through the front-door criterion. Until then, the claim stays on rung 1.
3. **Do not extend use without evidence.** A result used to calibrate the matrix in §6.1 does NOT automatically become a Tailor recommendation. Extending its use requires interventional evidence.
4. **Preregister.** Record the hypothesis, metric, sample, and observation period before validation. A post-hoc analysis does not turn rung 1 into rung 2.

### 6.5 State-of-the-art methods for applying levers

> **Status: rung-1 candidates pending calibration.** A personal guide can suggest “Try method M to apply lever L.” It cannot make a causal promise such as “M will improve characteristic C.” See DP.SC.195 for where these methods belong and how to reference them.

| Characteristic below target | Lever (§§6.1–6.2) | Candidate state-of-the-art methods (rung 1) |
|---|---|---|
| Clarity | W + M4 | Analyze the situation as a system (assemble a system description and stack models); work with memes (PD.CAT.001). |
| Agency | W | The “the world is a system and I can act in it” phase (FORM.080 §3); distinguish the role from the role performer (FORM.031). |
| Composure | M1 | Composure methods (FORM.034); stop moments and routine (FORM.024). |
| Regularity | M1 + resources | **Added on 15 July 2026:** implementation intentions (Gollwitzer, d=0.65); WOOP / mental contrasting (Oettingen); cueing an action with an event rather than a time (Einstein & McDaniel, prospective memory); precommitment with an external witness (Ariely & Wertenbroch 2002); temptation bundling (Milkman); the motivation × ability × prompt model (Fogg); environmental cues (Wood); and self-forgiveness after a lapse (Wohl 2010). Counterpoint memes: SA.CAT.001 M-123–M-127, under P-051. **Antimethod:** willpower / ego depletion. A preregistered replication did not find the effect (Hagger et al. 2016). |
| Production capacity | M2 + M4 | IWE Work Rhythm (ORZ) pipeline; decomposition cascade; deliberate practice of a domain skill (see FORM.105 §10, family D). |
| Productivity | M1 + M4 | Golden hour (FORM.038); matching the method to the task. |
| Resourcefulness | External resources | Work Development and Partnership Development programs; slot protection (M1). |
| Stress resilience | M1 + W | Stop moments and routine (FORM.024); using roles to create distance (FORM.031). |

**Separate entry: response to a lapse (not a growth characteristic).** FPF check D-063: the lapse and attribution nodes (13–14) concern how the person explains a lapse to themselves, not growth in capability. In the standards registry (FORM.105 §10), this is the “response to a lapse” entry in family A. The distinction “a missed instance ≠ a lapse” and self-forgiveness (Wohl 2010) support recovery after a missed instance. They are not methods for improving a characteristic.

**Practice boundary.** A plateau during regular practice without deliberate work is PD.FAIL.079, Practice Without Deliberate Work. Practice stays consistent, but the result does not change for years. Deliberate work targets a named weakness and provides immediate feedback. For the limits of what it explains, see Macnamara 2014: approximately 12% of performance variance.

---

## 7. Proactive Learner profile gate: two criteria (A4)

> **Two conditions are required:** the metric gate for five characteristics and a confirmed real-world change. They are the two PD.FORM.093 checks within the full 4→5 transition gate (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): metric profile meets the baseline threshold

All five gate characteristics (clarity, agency, composure, regularity, and production capacity) have a baseline ≥4. `gate_profile_confidence`, calculated only from those five characteristics, is at least medium. If `gate_profile_confidence=low`, the result is indeterminate. The gate does not pass until enough evidence is available for the required characteristics. The three supporting characteristics (productivity, resourcefulness, and stress resilience) and their separate `supporting_profile_confidence` appear alongside the gate but do not block it. Their target baseline is ≥3.

See §5.4 (composition rule). This gate checks **observable characteristics of the Proactive Learner profile**. It does not replace the composite `bh + cp` RCS gate in PD.FORM.089.

**Relation to the FORM.089 dual RCS gate:** RCS combines the behavioral signal `bh` with confirmation of potential `cp`. Gate 093 checks properties a person demonstrably exhibits. These checks complement each other. All are part of the full 4→5 transition, and none can replace another.

### 7.2 Condition (2): a real-world change the person brought about

**Requirement.** A candidate for stage 5 presents ≥1 example of a **real-world change they brought about at activity scope level 2 or higher** (PD.FORM.090; at least the inner circle) within the last three months. The change must be:
- **Concrete**: an artifact, an event, or a change in another person’s behavior, not an intention.
- **Brought about by the person**: not inherited or handed to them from outside.
- **Verifiable**: a witness or an artifact in the physical world can confirm it.

**Scope boundary (PD.FORM.090):**
- Level 1 (Self) — a change in routine, a method mastered, or a habit restored remains important evidence of development. It does not pass the 4→5 gate on its own.
- Level 2 (Inner Circle) — the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples include teaching someone a method, agreeing on a new way to interact, or resolving a longstanding conflict through role analysis. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on a culture of practice remain strong supporting indicators, not separate mandatory conditions (PD.FORM.003 §3). Changes at levels 3–6 also meet the scope condition.

**Diagnostician procedure (≤3 questions):**

**Q1 (opening question).** “Tell me about one *real* change you made in the last three months that affected at least one other person. Describe what you actually did, not what you decided to do. What was it like before? What changed? Who did it affect, and who or what artifact can confirm it?”

Listen for specifics such as dates, artifacts, and names. Note vague answers.

**Q2 (clarification).** “What exactly did you do? Which action or practice led to that result? Could you apply it with other people, or did it only work in this case?”

Listen for evidence of a repeatable method rather than a one-off result.

**Q3 (validation — optional if Q1 and Q2 leave the result unclear).** “Who among the people affected can confirm that the change happened? What would they say if you asked them?”

Listen for a real witness. Note whether the person cannot answer.

**Diagnostician decision:** before assessing confidence, check two required facts: `scope_level` is an integer from 2 to 6, and the change took place within the last three months. If either condition fails, the gate does not pass, regardless of the quality of the account.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specifics in Q1, repeatability in Q2, and a witness in Q3 | Pass gate (2) ✅ |
| **medium** | Specifics in Q1 and repeatability in Q2 (Q3 is skipped or provides weak confirmation) | Pass gate (2) ✅ (minimum) |
| **low** | Q1 is vague, scope is limited to Self, the change is more than three months old, or Q2 points to a one-off result | Gate (2) **does not pass**. Stage 5 is not confirmed. The historical `attained_stage` remains at least 4, while `current_stage` uses fresh RCS data and can be lower. |

**Record in Memory:**
```
Memory.Derived.diagnostic_session.real_change_evidence = {
    collection_status: 'not_started' | 'in_progress' | 'completed',
    asked_at: ts,
    change_occurred_at: date,
    scope_level: <int 1-6> | null,
    q1_response: text,
    q2_response: text,
    q3_response: text | null,
    confidence: 'low' | 'medium' | 'high',
    decision: 'gate_passed' | 'gate_not_passed',
    decided_by: 'MIM.R.009 instance id'
}
```

Before the dialogue ends, the record is either absent or has `collection_status ∈ {not_started, in_progress}` and no final decision. This means the evidence has not yet been collected (`indeterminate`), not that the result is negative. When `collection_status = completed`, the Diagnostician must record one of the two explicit decisions. Rejected or invalid completed evidence yields `not_passed`.

### 7.3 Relation to the three signs in FORM.080 §7.1

FORM.080 §7.1 already identifies three signs of a shift in worldview: seeing the world as a system, agency, and role awareness. Condition (2) **does not duplicate** them. It checks whether they led to a **change in the physical world** rather than remaining knowledge alone.

| Sign in FORM.080 §7.1 | Gate 093 condition (1) checks it through | Gate 093 condition (2) checks it through |
|----------------------|------------------------------------------|------------------------------------------|
| “The world is a system” | clarity_idx ≥ 4 | Q1 — Can the person describe the change in systems terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld` and `cp.agt` separately | Q2 — Is the method repeatable, indicating that the person brought about the change deliberately? |
| Role awareness | clarity_idx (four questions in both directions) | Q3 — Is there a witness among the people affected, indicating that the change went beyond level 1? |

Without condition (2), a person can give the “right” answers for condition (1) without bringing about any change. Condition (2) detects that gap.

---

## 8. Use by platform roles

### 8.1 Diagnostician (MIM.R.009)

**Input:** a request to determine readiness for the 4→5 transition and assess the readiness profile for Work Development.

**Procedure:**
1. Read `Memory.Derived.graduate_profile` (the current profile of eight characteristics).
2. Evaluate `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the dialogue in §7.2 (≤3 questions), update `collection_status`, and set `real_change_evidence.confidence`. Do not reuse confirmation older than three months. Completed, stale evidence yields `real_change_gate_status = not_passed`. Then start a new collection with `in_progress`.
4. If `metric_gate_status = not_passed`, skip the dialogue in §7.2 and report the bottleneck characteristic. If the status is `indeterminate`, do not identify a bottleneck from incomplete data. Request more evidence or a recalculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if known. As specified in §5.4, the supporting profile shows “no data” if any of its three values is missing or invalid. It does not count toward the transition gate (clarified on 21 November 2026). PD.FORM.089 §5.2 calculates the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** the profile from §8.1 and the bottleneck.

**Procedure:**
1. Use the bottleneck characteristic to select a lever from §6.2.
2. Set a quarterly target in terms of the lever, such as “raise the `cp.rhy` baseline from 3 to 4,” not “improve composure.”
3. Use the narrative arc (`role-prefixes.md`, FORM.080 worldview arc) to explain why.

### 8.3 Tailor (MIM.SOP.001)

**Input:** the lever from the Navigator, the profile, and the channels available to the user.

**Procedure:**
1. Select content for the lever, not the characteristic. See the antipattern in §6.3.
2. Select the channel (bot, VS Code, or Claude Code) using `cp.auto` from FORM.089 and the user’s explicit choice. `cp.iwe` and `cp.exo` affect the content but do not determine the channel.
3. Set the pace from the user’s explicit preferences, available time, and recent execution data. Do not infer it from an indicator that does not exist in FORM.089.

### 8.4 Orchestrator

**Input:** the profile, WeekPlan, and DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. If it deviates sharply, prioritize recovery rather than increasing the workload.
2. Write `weekly_hypothesis` (§5.5) with the lever for the week and the expected improvement.
3. At Week Close, write `actual_idx_delta` and use it to calibrate the lever matrix in §6.

---

## 9. Related documents

| Document | Relationship |
|----------|--------------|
| **PD.FORM.003** | Program boundary: stage 4 = basic completion of Personal Development; stage 5 = advanced completion of Personal Development + readiness for Work Development. Record the start of Work Development separately. |
| **PD.FORM.001** | Two objects of development (worldview × mastery) provide the framework for the §6 lever matrix. |
| **PD.FORM.029** | Characteristic priorities inform the gate and supporting categories in §3. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It does not contain scales for resourcefulness or stress resilience. The measures in §5.2, items 7 and 8, use PD.CHR.008 and PD.CHR.002 (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix: §7.1 combines the RCS gate with the two checks in this catalog. |
| **PD.FORM.087** | Role trajectory and narrative arc (FORM.080 §3) connect to real-world change at activity scope level 2 or higher. |
| **PD.FORM.088** | Four-level model of characteristics (indicator ≠ value ≠ potential), the foundation for §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093: 089 measures behavior and potential; 093 measures observable characteristics and real-world change. |
| **PD.FORM.090** | Activity scope levels 1–6. §7.2 requires at least level 2. Level 1 provides evidence, but does not pass the 4→5 gate. |
| **PD.FORM.091** | Creator Growth Map (worldview × caliber) provides background context. |
| **PD.CHR.001** | Catalog of creator characteristics. Four of the eight already exist there; the other four are new. |
| **PD.CHR.002** | Emotional stability is the observable manifestation of CHR.K.003. See §5.2, card 8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers of the profile (§8). |

---

## 10. Open questions for calibration

1. **Automatic vs. self-report weights.** The 0.3–0.7 range is a hypothesis. Calibration requires a pilot with independently established stages.
2. **Baseline window.** Twelve weeks for regularity may be too long for frequent adjustments by the Tailor. One alternative is a four-week baseline plus a 12-week trend.
3. **Confidence threshold N.** Fewer than two artifacts for any of the five required characteristics yields low `gate_profile_confidence` and blocks the gate until more evidence is available. The pilot needs to calibrate N and establish which types of artifacts provide sufficient evidence. Low confidence in a supporting characteristic appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable is self-report about a witness among the people affected? Is asynchronous confirmation possible, with the bot asking the witness directly? The ethics of that approach remain an open question.
5. **Evidence of recovery.** Test how to record an emotional disruption and a return to a state in which the person can work. Separately assess whether the observations are complete and whether additional sensors are necessary.
6. **Productivity vs. production capacity.** Is the boundary clear enough? Distinction tests in the pilot will determine whether #6 needs to stand on its own or whether #5 and resourcefulness together cover it.
7. **Relation to the FORM.029 ranking.** FORM.029 ranks balance fifth, but this catalog does not list it separately. Should balance be a ninth characteristic, or does the overall profile already cover it (FORM.029 §2, row 5)?
8. **Gate strictness for the target cohort.** Condition (1), `5×≥4`, has not been calibrated against the expected share of learners who reach stage 5. In the pilot, what share passes the gate after 12 weeks of autonomy? Analyze the three supporting `≥3` thresholds separately. They can become gate requirements only after collecting evidence and making an explicit decision, not by quietly adding them to the formula.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt` / `bh.agn` (FORM.089).** They measure different things: RCS assesses the behavioral signal and agency potential, while `agency_idx` assesses sustained agency in the transition profile. Check whether they diverge at stages 3–4. A correlation >0.95 over 12 weeks may indicate that the field is redundant. If they diverge, keep both measures.
10. **Consumer migration.** The Calc engine and stage assessor still use the previous unified confidence value, the old `graduate_ready` field, and a different gate composition. The migration must add `collection_status`, the tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The Boolean compatibility alias must not collapse `indeterminate` into `false`. Until the migration and regression checks confirm fail-closed behavior, v1.1 remains a specification, not a claim that automated admission is operational.

---

## 11. Revision

**Revision criterion (FPF SoTA):** the document moves to `formed` after pilot validation on 3+ transitions from stage 4 to stage 5 with independently established reference stages. Until then, it remains `hypothesis` / `draft`.

*Created: 4 May 2026 (W19). Current version: v1.4 (draft). Calibration is planned for the pilot.*

*Updated: 15 July 2026 — added §6.5 on state-of-the-art methods for applying levers (rung-1 candidates).*

*Pilot review on 16 July 2026: the pilot accepted §6.5 without changes. The candidates retain their rung until calibration.*

*Updated: 25 August 2026 — v1.1: aligned the Personal Development → Work Development boundary and gate composition with PD.FORM.003, PD.FORM.080, and PD.FORM.089. Separated the supporting characteristics from the required gate.*

*Updated: 22 December 2026 — v1.4: aligned the resourcefulness and stress resilience descriptions with the accepted measures and the current state of their sources.*

