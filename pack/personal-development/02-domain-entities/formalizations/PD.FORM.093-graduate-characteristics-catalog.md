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
summary: 'Catalog of eight characteristics in the Proactive Learner profile: five
  required and three supporting. FORM.093 defines two checks in the full stage 5 gate:
  a metric profile and a recent real-world change at scope level ≥2. FORM.089 defines
  the third check, the dual RCS gate (bh + cp). Stage 5 can mark advanced completion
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

**Problem.** The current PD.FORM.003 §5 sets the boundary between the programs: stage 4 marks basic completion of Personal Development (LR), while stage 5 can mark both advanced completion of Personal Development and readiness for Work Development (RR). The transition from stage 4 to stage 5 needs a reproducible profile. The Diagnostician (MIM.R.009) and the Navigator (MIM.R.007) need to know (a) *exactly what* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics block the transition and which only add context. The actual start of Work Development is a separate event.

**Solution.** The catalog defines eight characteristics with operational formulas and two FORM.093 checks: the metric profile and real-world change. Together with the dual RCS gate, these checks form the full three-part gate in PD.FORM.089 §5.2. Each Work Development program checks its own requirements for operational work in the AI environment at enrollment. These requirements do not add a hidden fourth condition to the gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the 4→5 transition. The Diagnostician compares the actual baseline with the target as part of the assessment of readiness for stage 5 and Work Development. A human mentor assigns stage 5.
2. **Routing Tailor interventions.** If a Proactive Learner characteristic falls below target, the lever matrix (§6) shows which FORM.094 learning track to use (W / M1 / M2 / M4 / resources). These labels are not fields in the current RCS.
3. **Measurement architecture.** §5 specifies which Activity Hub events and self-report surveys produce the values. These values feed the Calc engine.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and the diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two views of the same measurement system. PD.FORM.089 §5.2 defines how they fit together. See §2.

---

## 2. Key distinction: characteristic ≠ lever

> **HD candidate for `.claude/rules/distinctions.md`.** Without this distinction, the measurement architecture mixes “composure” (an observable property) with “M1 Self-Development Methods” (a learning track used for intervention). This violates the FPF distinction Object ≠ Description ≠ Carrier and causes two problems: (a) the Tailor receives a recommendation to “improve composure” but does not know *what to use* to improve it; (b) a change in the amount of training is mistaken for an increase in `bh.*` or `cp.*`.

| View | What it is | Example | Where it lives in Memory |
|------|------------|---------|--------------------------|
| **Proactive Learner profile characteristic** | An observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (the field name stays the same for compatibility) |
| **Lever** | An intervention mechanism (a program input) | Worldview (W), Self-Development Methods (M1), IWE (M2), Systems Thinking (M4), external resources | Development plan and Tailor assignments; not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes to the code or runtime change the behavior. We measure the *behavior*, but we intervene in the *code and runtime*.

**Test:** “Can you observe it *directly* in the person, in a conversation, or in an artifact?” If yes, it is a characteristic. “Is it a method, tool, or belief *through which* something changes?” If yes, it is a lever.

**Antipatterns that conflate the two.**
- ❌ “Improve composure through composure” (lever ≡ characteristic, a tautology).
- ❌ “Include M4 in the Proactive Learner profile catalog” (M4 is a lever; the outcome is *the capability to produce systems analyses*, not “M4 itself”).
- ✅ “Improve the ‘production capacity’ characteristic of the Proactive Learner profile through the M1 lever (composure as a method) and the M4 lever (systems analysis).”

**Connection to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to measuring people. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how it is described). The data source is the *Carrier* (where the data is stored). A lever is an *Object* of another class (a mechanism), not a *Description* of the characteristic.

---

## 3. Catalog of eight characteristics (A1)

### 3.1 Summary table

| # | Characteristic | Category | Target baseline for 4→5 | Relationship to PD.CHR.001 | Related FORM.089 RCS signals (not substitutes for the index) |
|---|----------------|----------|--------------------------|----------------------------|------------------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | new (superset of CHR.K.002 intellectual development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | new (hours and rhythm stability) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Production capacity** | gate | ≥4 | new | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | new (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (work environment context) |
| 8 | **Stress resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (rhythm stability context) |

**Categories:**

- **gate (five characteristics: 1–5)** — the 4→5 transition requires a baseline ≥4 for each characteristic, along with the PD.FORM.089 §5.2 RCS gate and the real-world change condition (§7.2).
- **supporting (three characteristics: 6–8)** — a baseline ≥3 is desirable, but a lower score does not block confirmation of stage 5. A shortfall calls for an individual plan on the advanced Personal Development trajectory or in Work Development, not an automatic return to stage 4.

**Why these five gate characteristics.** The transition to Proactive Learner checks two objects of development (worldview × mastery, FORM.001 §5.1). The five gate characteristics are operational manifestations of these objects:
- Clarity reflects a mature worldview and Systems Thinking (`cp.wld` + `cp.int`).
- Agency reflects a sustained ability to act on one's own initiative, related to `bh.agn` + `cp.agt`.
- Composure and regularity reflect two facets of M1 mastery: maintaining the chosen focus (composure) and sustaining hours and rhythm (regularity).
- Production capacity reflects M1, M2, and M4 together: the graduate brings tasks to completion and produces artifacts.

**Why these three supporting characteristics.** Productivity, resourcefulness, and stress resilience help *sustain* mastery but do not define it. The Personal Development to Work Development continuum develops them without making them prerequisites for stage 5. Shortfalls stay visible and inform the development plan.

### 3.2 Cards for the eight characteristics

#### 1. Clarity (gate)

**Definition.** The capability to see the world as a system: to understand *why*, *what*, *how*, and *when* to learn and act. Clarity means keeping all four questions in view, both inward and outward, not merely knowing the answers. See PD.FORM.080 §8.1.

**What to observe in a graduate:**
- Articulates the “why” (mission) and connects it to what matters personally.
- Distinguishes the system of interest from the systems that create it, the role from the role performer, and the method from the tool.
- Asks all four questions without prompting when faced with a new task.
- Makes testable rather than dogmatic assumptions.

**Relationship to CHR.001:** a superset of CHR.K.002 “Intellectual Development” (CSLC: everyday thinking → systems transdisciplinary thinking), plus the `cp.wld` and `cp.int` slices and the `bh.awr` signal in FORM.089. No single component captures clarity. CHR.K.002 concerns *methods of knowing*. The RCS slices concern worldview and Systems Thinking. Clarity integrates them into **a working artifact of thinking**.

**Antipattern:** Knowing Systems Thinking terminology does not demonstrate clarity. A person with clarity applies distinctions in a real task rather than reciting them from memory.

#### 2. Agency (gate)

**Definition.** The capability to initiate change: start actions, follow through to a result, and act without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` slice, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What to observe in a graduate:**
- Initiates ≥80% of actions independently (FORM.089 §4 `cp.agt`, idx 5).
- Runs several independent projects at the same time.
- Acts under uncertainty without losing momentum.
- Sets an agenda for the close circle, not only for themselves.

**Relationship to CHR.001:** directly corresponds to CHR.K.001. **Relationship to FORM.089:** `bh.agn` provides a behavioral signal and `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures a sustained manifestation of agency in the transition profile. The scales are related but not interchangeable. See §2.

**Mismatch with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency counts the share of decisions the person makes (PD.FORM.089 §13.1, general rule 1). The current Profiler `agency_idx` combines activity and regularity. It does not measure agency (§5.2, card 2), because the events do not identify the initiator. “Sets an agenda for the close circle” indicates scope (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** Composure describes how well a person keeps attention and work on the chosen focus and returns to it after a distraction. It applies across a slot, day, week, month, quarter, and year. It is not about working a lot. It means maintaining the chosen focus, noticing a disruption, and returning to it. Composure does not measure state management, which belongs to productive state (FORM.038), or total hours, which belong to regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What to observe in a graduate:**
- Reliably maintains the quarterly focus (level ≥3 in the quarterly window for two consecutive quarters, PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses stop moments as a skill rather than through conscious effort.
- Returns to the chosen focus within one day of a disruption (FORM.080 §7).
- Changes the plan for the period deliberately and records the reason.

**Relationship to CHR.001:** corresponds to CHR.W.005 (volitional: concentration on the task) and relates to the FORM.089 `cp.rhy` and `cp.skl` slices. RCS measures rhythm and self-development mastery. Composure here measures sustained, observable attention management. Both measurements must show maturity at the transition gate, but their scores are not interchangeable.

**Note on the two meanings.** The pack uses “composure” in two senses: (a) the M1 set of methods (FORM.080 §3.1), assessed through `cp.rhy` and `cp.skl` and describing what a person *does* to manage attention; (b) the characteristic in this card, describing the observable *capability* to manage attention. The two can diverge, and that difference must stay visible. Mastering the methods does not guarantee that a person will maintain composure in a difficult situation.

#### 4. Regularity (gate)

**Definition.** Sustaining a rhythm of working with methods over time. One productive week does not count. Regularity requires a stable pattern for 12 or more weeks. FORM.001 §4.1 (“Development Rhythm Without Heroics”), FORM.003 stages 4–5.

**What to observe in a graduate:**
- Sustains ≥10 hours per week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to travel, illness, or crisis without losing it.
- Works autonomously for four weeks without an external assignment (FORM.001 §5.5 C).
- Has no more than one disruption per month and recovers within one day.

**Relationship to CHR.001:** new, with no direct correspondence. It derives from M1 and M2 as *stability over time*. Distinction from composure (clarified on 17 November 2026, PD.FORM.145 §2): composure means maintaining the chosen focus in windows from a slot to a year. It includes consistently setting aside a slot for something new, regardless of its duration. Regularity concerns hours and rhythm stability over 12 or more weeks. This replaces the earlier distinction between “composure = a current reading (this week)” and “regularity = baseline (4–12 weeks).” Window length does not distinguish the two characteristics. Composure also has windows longer than a week.

**Antipattern:** “I do it every day” does not demonstrate regularity if it takes heroic effort. Regularity means building the rhythm into the way work is organized, with support from methods and the environment.

**Clarification on 21 November 2026.** The decision on 20 November 2026 limited regularity to development hours: learning and work that the person marks as practice of a method they are mastering, in a development slot. The ≥10 hours per week threshold refers to these hours. Total time working in IWE is a separate indicator, “time in IWE.” It is not a characteristic, does not count toward stages or the graduate gate, and appears alongside the profile. In the scale specification, “four weeks of autonomy without an external assignment” indicates agency and does not count toward regularity. Disruptions and the number of weeks without a disruption indicate composure. The carrier is the person (PD.FORM.089 §13.1, general rules). Parallel agent conversations do not multiply the person's hours.

#### 5. Production capacity (gate)

**Definition.** The capability to complete a task and deliver an artifact (a work product). Starting or thinking through a task is not enough. It must end with a result. FORM.001 §4.6 and §5.5 A: “≥1 project completed with a result,” “a pack with ≥10 peer-reviewed entities.”

**What to observe in a graduate:**
- Sustains ≥3 work products per month (FORM.080 §§7–8).
- Produces a pack with ≥10 entities that passes peer review.
- Operates IWE autonomously, with four architectural views: systems, descriptions, roles, and artifacts (FORM.001 §5.5 B).
- Has at least one artifact checked externally or reused in a personal project. Passing an artifact on through mentoring, a post, or a talk can provide alternative supporting evidence, but it is not a gate requirement.

**Relationship to CHR.001:** new, with no direct correspondence. It combines M1, M2, and M4: composure to finish (M1), IWE protocols to document the result (M2), and systems analysis to ensure quality (M4). It appears partially at stages 1–3 and becomes basic behavior at stages 4–5.

**Note.** Do not confuse this with productivity (#6). Production capacity asks *whether the person delivers an artifact at all*. The 0–5 scale runs from “0 work products per month” to “consistently 5 or more work products per month.” Productivity asks *how much value the person produces per unit of time* within a slot.

**Range (21 November 2026; scale model decided on 17 November 2026).** The scale runs from 0 to 5, with a separate “no data” label. The rubric below still uses 1–5, and the gate accepts only integers from 1 to 5. How the 0–5 scale feeds the gate remains a calibration issue. The person is the carrier: they decide whether the result is ready and accept it. The amount completed with the AI environment is an indicator of the “person + AI environment” pair, not the person's level. The carrier has a separate field. The decision on 20 November 2026, item 7a, specified that scope is recorded as an integer from 1 to 6.

#### 6. Productivity (supporting)

**Definition.** The amount of valuable work per unit of time. It relates to productive state (FORM.038) and the golden-hour rule: do important work when your state supports it, not merely when you have time.

**What to observe in a graduate:**
- Deliberately applies the golden-hour rule (FORM.038 §4.1).
- Uses self-observation to distinguish working with enough energy from working while depleted.
- Reserves golden-hour slots for complex work products, such as M4 analyses and original artifacts, rather than leaving them for whatever time remains.
- Can assess whether today's work meets the quality bar, not merely whether it is finished.

**Relationship to CHR.001:** new, with no direct correspondence. CHR.K.002 “Intellectual Development” is related but broader. Productivity draws on M1 (state management) and M4 (fit between the method and the task). It does not block the transition. The supporting target of ≥3 indicates that the person *can* manage productivity, not that they need to maximize it.

**Antipattern:** Many hours in WakaTime do not demonstrate productivity. Productivity measures value per unit of time, not total time.

**Two carriers (21 November 2026).** Productivity has an external sign of value and can apply to both the person and the pair. Measure the two separately. The measures below follow the scale specification and remain subject to revision by the pilot. For the “person + AI environment” pair, record the carrier in a separate field. Measure the share of hours spent on products with an external sign of value: someone accepts, applies, or externally verifies them within the observed 4–8 week period. For the person, use the community's 0–5 productive-state scale (scale specification “b”). PD.FORM.038 currently differs from that scale and needs revision after the pilot's second step. A current rating describes a state; the characteristic describes the person's typical level over 4–8 weeks. The signs above, such as the golden hour and working with enough energy, describe how the person manages productive state. They belong to the management scale, not to a measure of value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The capability to mobilize and reallocate resources such as time, budget, mentors, and communities for tasks. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2, “Mobilization” column. The availability of and access to resources and tools describe resource readiness, not resourcefulness (clarified on 21 November 2026). The earlier reference to the CSLC scale “Scarcity → Surplus and Diversification” in PD.FORM.062 pointed to a scale that the document does not contain.

**What to observe in a graduate.** A task needs a resource, and the person actually secures or reallocates it. Mobilization speed measures the time from the decision to putting the resource to use (PD.CHR.008 §3). Budget, mentors, communities, and available tools describe the conditions in which the person acts.

**Relationship to CHR.001:** directly corresponds to CHR.K.004. The definitions in CHR.K.004 and PD.CHR.008 §1 were aligned around mobilization on 21 November 2026.

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, environment, and geography. The supporting target of ≥3 indicates the capability to mobilize resources, but the absolute level can vary. A score below 3 does not block stage 5. It calls for an explicit plan for working with resources.

#### 8. Stress resilience (supporting) — eighth characteristic

**Definition.** The capability to regain equilibrium after a disruption such as stress, failure, or conflict. See the roly-poly toy model (PD.CHR.002). The measure is how quickly and reliably the person recovers, not whether they react. **Clarified on 21 November 2026.** The decision on 20 November 2026 established recovery time on the PD.CHR.002 scale as the measure. GAD-7 anxiety is an accompanying indicator, not the measure itself. In the scale specification, the disruption is emotional. Recovery from fatigue or a break describes work capacity (PD.CHR.009). Stop moments are a method, not a measure. Maintaining the week's focus despite a disruption describes composure.

**What to observe in a graduate:**
- Recovers from a serious disruption in minutes to an hour (PD.CHR.002 §3, idx 4–5).
- Maintains the week's plans. This describes composure and accompanies the highest level on the PD.CHR.002 scale.
- Uses stop moments. This shows application of the method.
- Does not carry emotions from one role into another (PD.FORM.031).

**Relationship to CHR.001:** directly corresponds to CHR.K.003 (stress resilience) and PD.CHR.002 (emotional stability as its operational manifestation).

**Why it is the eighth characteristic and why it is supporting.** The catalog added stress resilience on 4 May 2026. Personal Development does not train it directly. Mature M1 methods (stop moments and routine), role separation (FORM.031), and a resource base support it. A target of ≥3 means recovery in hours, not days. A score below 3 signals a risk of losing progress and requires an item in the development plan, but does not by itself block the transition.

---

### 3.3 Time horizons for emergence (FPF C.27)

> Added on 11 May 2026 under FPF Temporal Claim Adequacy. Each characteristic emerges on its own timescale. A claim that “the characteristic has emerged” is NOT EQUIVALENT across characteristics. State the time horizon explicitly.

| Characteristic | Typical time horizon for emergence | Note |
|---|---|---|
| 1. Clarity | First weeks to months, in layers: memes → systems explanations → transdisciplinary thinking | The first layer emerges quickly; the third takes longer. |
| 2. Agency | Several months to six months | Requires many completed “initiated → finished” cycles. |
| 3. Composure | 4–12 weeks for slot and day windows; longer for week and longer windows (PD.FORM.145) | Establish M1 methods over a quarter. Maintain the quarterly focus for two consecutive quarters. |
| 4. Regularity | Sustained for 12 or more weeks (one quarter) | By definition, it measures stability over time. |
| 5. Production capacity | Several months to six months | Demonstrated through 3 or more work products per month. |
| 6. Productivity | Six months or more | Requires mature M1 and M4. |
| 7. Resourcefulness | Varies with external factors | The supporting target is ≥3. A shortfall stays visible in the profile and affects recommendations, but does not block stage 5. |
| 8. Stress resilience | One year or more | Requires multiple disruption-and-recovery cycles with measured recovery times. |

**Implications.**

1. **Do not interpret the absence of a characteristic early on as regression.** If production capacity has not appeared by week 8, that is normal for a characteristic that takes months to develop.
2. **Dunning–Kruger effect for calibrated confidence (agency).** Over several months to six months, expect a Dunning–Kruger dip: early confidence (R under B.3) → a dip as clarity grows and the person recognizes how much they do not know → a return to calibrated confidence (F). The dip is an expected stage, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse a stage transition with the time horizon of a characteristic.** The Disciplined → Proactive transition (FORM.080 §7.1) is a specific event. Before it, characteristics grow gradually on different timescales.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|-----------------------------|----------|
| Clarity | superset of CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | new |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | new |
| Production capacity | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | new |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | new |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (work environment context) | existing |
| Stress resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (rhythm stability context) | existing |

The relationships indicate correlation and provide a basis for calibration. They do not make the 093 indices equivalent to the RCS slices.

**Conclusion:** Four characteristics (agency, composure, resourcefulness, and stress resilience) already exist in the pack as cyber characteristics or volitional characteristics. The four new ones (clarity, regularity, production capacity, and productivity) form a Personal Development program view that this document adds.

### 4.2 Where each characteristic lives in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calc engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calc engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calc engine, using M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calc engine, using a rolling 12-week window |
| Production capacity | `Memory.Derived.graduate_profile.production_capacity_idx` | Calc engine, using work product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calc engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | The Profiler writes a technical indicator based on active days. No confirmed source for mobilization observations exists yet (§5.2, card 7). |
| Stress resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | The Profiler leaves the field empty. No source for recovery-time observations exists yet (§5.2, card 8). |

> **Boundary:** Definitions and scales (this document) belong to the **persona**. The methodologist writes them. Index values for a specific person belong to **`Memory.Derived`**. The platform writes them. See distinction HD #27.

---

## 5. Measurement formulas (A2)

> **CSLC principle (FPF A.18).** Each formula includes **C**haracteristic (name), **S**cale (type), **L**evels (rubrics 1–5), and **C**oordinates (anchors). Each baseline formula states the data sources, smoothing window, and rule for converting the result to an index.

### 5.1 General principles

**Two-layer architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automated layer** (continuous, calculated daily from events): Activity Hub, WakaTime, Git, and AI chats.
- **Self-report layer** (periodic, every 2–4 weeks): bot surveys, including self-ratings of clarity and agency. Cards 7 and 8 in §5.2 describe the observation sources for resourcefulness and stress resilience separately.

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# invariant:
auto_weight + self_weight == 1.0
```
- At stages 1–2, `self_weight ≈ 0.7` and `auto_weight ≈ 0.3`, because automated data is sparse.
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3`, because enough artifacts are available.
- The draft retains a self-report weight of `self_weight ≥ 0.5` for productivity. Weights for resourcefulness and stress resilience remain open until the sources are verified (§5.2, cards 7 and 8).

**Baseline window:** a rolling average over 4–8 weeks for composure and productivity, 12 weeks for regularity and production capacity, and 4 weeks for the other characteristics. See the principle in PD.FORM.088 §2.1: current value ≠ baseline.

### 5.2 Formulas by characteristic

#### 1. Clarity (clarity_idx)

**Scale:** ordinal, 1–5.

**Rubrics (CSLC Levels):**

| Idx | Operational baseline indicators (4 or more weeks) |
|-----|---------------------------------------------------|
| 1 | Uses everyday narratives. Does not distinguish system from process or role from role performer. Does not recognize assumptions. |
| 2 | Applies 2–3 basic distinctions (D.139, D.140, D.141) in familiar tasks. Starts to recognize assumptions. |
| 3 | Applies 5–7 distinctions in new contexts. Articulates why a project matters. Notices contradictions in their own assumptions. |
| 4 | Asks four questions (why / what / when / how) both inward and outward for significant tasks. Applies distinctions automatically. |
| 5 | Creates and justifies new distinctions with a distinction, test, and example. Passes systems analysis on to others. |

**Automated composite:**
- Share of work product contexts that explicitly state the “why,” the system of interest, or the roles, out of all work products for the period.
- Application of distinctions in captures, Fleeting Notes, and posts. An NLP classifier uses a list of more than 60 key D.* and FPF.* labels.
- Quality of systems analyses in work product contexts, calibrated against the `cp.int` rubric. Use `bh.awr` as a behavioral proxy, not as a clarity index.

**Self-report composite:** three questions in a periodic survey:
- “Describe your last important task in terms of roles, boundaries, and the system's promise.” Score the answer structure using a 1–5 rubric.
- “What assumption did you reconsider in the last month?”
- “What four questions do you ask before starting a new project?”

**Activity Hub sources (events):**
- `learning.domain_event` types `wp_context_created` and `wp_context_closed`: the payload indicates whether the “why” and “system of interest” sections exist.
- `learning.domain_event` type `capture_created`: language analysis.
- `learning.domain_event` type `survey_response`: self-report.

#### 2. Agency (agency_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.agt` rubrics in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Do not treat them as exact substitutes for `agency_idx`.

**Current calculation.** The current Profiler calculates an activity and regularity index from slot regularity, activity, learning, responses to notifications, and tenure. If no data exists, it writes 1. PD.FORM.089 §13.1.2 describes this calculation separately from the agency measure. The `wp_created` event records the creation of a work product. It does not yet provide a confirmed “who decided” indicator.

**Proposed automated composite:**
- Share of work products the person decided to create independently. Calculation requires evidence of who made the decision. Until an agreed source exists, this indicator is “no data.”
- Share of sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a dissatisfaction in a note to starting a work product that addresses it (timely action).

**Self-report composite:** 1–2 questions in a periodic survey, plus analysis of the bot's FSM state: whether the person responds to a nudge or initiates conversations.

**Activity Hub sources:**
- `wp_created` records that a work product was created. The owner of the related work defines the authorship event schema and coordinates agreement on the “who decided” indicator. The contract needs to distinguish three cases: the person decides independently, accepts an agent's suggestion, or revises an agent's suggestion. Profile data contract v0.4 describes how to store the evidence.
- `session_start` with `entry_point`.
- `notification_responded` (candidate source; its relationship to `bh.agn` needs calibration).

#### 3. Composure (composure_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.rhy` and `cp.skl` rubrics in PD.FORM.089 §4 without substituting them for the separate composure characteristic. The automated layer carries more weight than self-report in the transition profile.

**Target model (hypothesis dated 17 November 2026):** PD.FORM.145 defines a composure level from 0 to 5 for each window from a slot to a year. The following block is a proposed composite pending calibration. In the target model, hours per week measure regularity, not composure (card 4). Day Open and Day Close signals provide context, not a level anchor. The self-report question about planning around one's state concerns productive state (PD.FORM.038).

**Current calculation (checked on 21 December 2026):** `activity-hub/dt_calc.py` computes the indicator from days with practice, not from hours or Day Open events. The list below describes a proposed composite, not the current calculation. The current calculation uses the same input signal as regularity and does not measure the target composure characteristic.

**Proposed automated composite:**
- WakaTime + LMS events: hours per week spent on Self-Development Methods (`marathon_step`, `training_attempt`, focus sessions).
- Regularity of Day Planning: share of days with both an opening (`day_open`) and a closing (`day_close`).
- Recovery after a disruption: time from `streak_broken` to the return of the rhythm, measured as the median of the last three disruptions.

**Self-report composite:** two questions in a periodic survey about using stop moments and planning around one's state.

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed`: hours spent on the methods.
- `day_open`, `day_close`: opening and closing the day. The system records slot time separately (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the person has mastered the IT setup).

#### 4. Regularity (regularity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12 or more weeks) |
|-----|----------------------------------------------------|
| 1 | Chaotic pattern. Bursts of activity last up to one week, followed by long gaps. |
| 2 | Bursts of activity last 2–4 weeks, followed by disruptions of 2–3 weeks. Attempts to recover. |
| 3 | Sustains ≥6 hours per week in at least 8 of 12 weeks. Recovers from a disruption of 1–1.5 weeks after a nudge. |
| 4 | Sustains ≥10 hours per week in 11 of 12 weeks. Disruptions last no more than one week. Adapts to circumstances such as vacation or illness and maintains the minimum. |
| 5 | Sustains ≥10 hours per week in all 12 weeks, with four weeks of autonomy. Adapts to any context without dropping to zero. |

**Mismatch (21 November 2026).** The four weeks of autonomy in index level 5 and in the earlier composite indicate agency. They do not count toward regularity. Only development hours count (card 4, §3.2). The rubric remains until the scale specification replaces it. The current Profiler does not use it: it calculates the share of active days.

**Automated composite (dominant; narrowed by decision R2 on 13 September, `PD.FORM.089 §13.3`; basis clarified on 14 September).** Regularity and composure (#3) used overlapping input signals. As of 21 December 2026, the code calculates composure from days with practice. It reproduces regularity rather than merely using a different aggregation window for hours. The proposed composite is limited to elements that do not belong to composure:
- Sustained rhythm over 12 weeks: proposed indicator based on hours spent on methods and `slot_regularity`, checked against the `bh.sys` and `bh.stb` standards in FORM.089 §12. The current composure calculation uses practice days instead of this signal and therefore reproduces regularity. In the target model (PD.FORM.145), composure measures maintenance of the chosen focus over windows from a slot to a year.
- The earlier “four-week autonomy” rubric now belongs to agency (§5.2, card 2). Observing it requires an agreed “who decided” indicator. Creating a work product does not by itself demonstrate autonomy.

**Self-report composite:** one question in a periodic survey about how the person adapted their rhythm to circumstances in the last month.

**Activity Hub sources:** the proposed design uses hours spent on methods and planning. The current composure calculation uses practice days. The aggregation window alone does not distinguish the characteristics, and the PD.FORM.145 target model does not use it to do so.

**DDL dependency:** the 12-week calculation needs a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` is part of this dependency (see §5.5).

**Not affected by this change:** the `≥4` threshold and the structure of the 4→5 transition gate calculation (§5.4). Decision R2 redefines regularity and its signals, not the thresholds or the transition formula.

#### 5. Production capacity (production_capacity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12 or more weeks) |
|-----|----------------------------------------------------|
| 1 | Produces no artifacts, or produces one low-quality artifact per quarter. Opens work products but does not finish them. |
| 2 | Produces one work product per month at minimum quality. Artifacts are rough and do not undergo peer review. |
| 3 | Produces two work products per month. Starts a pack with ≥3 formalizations. Completes artifacts, but their quality still needs work. |
| 4 | Consistently produces 3 or more work products per month. Has a pack with ≥10 entities. At least one artifact passes an external check or sees reuse in a personal project. Passing an artifact on to others can provide alternative supporting evidence, but is not required. |
| 5 | Produces 3 or more work products per month, has a peer-reviewed pack and autonomous IWE with four architectural views, and completes ≥1 project with an external result. |

**Automated composite (dominant):**
- Work product closure rate: `wp_closed` events per month, measured as the median over three months.
- Pack metrics: number of formalizations, based on pack repository commits and lint status.
- IWE maturity: artifact from `audit-installation` runs, covering Inventory, MCP, and the ritual.
- Git activity in the DS repository: commit quality, checked on a quarterly sample.

**Self-report composite:** two questions in a periodic survey: “Which artifact did you finish?” and “Where did someone check or reuse it?” The survey asks separately about passing an artifact on to others. This is a supporting indicator, and its absence does not lower the required metric.

**Activity Hub sources:**
- `wp_created`, `wp_closed`: work product creation and closure events. Verify the pause and archive event names against the source before using them in the calculation.
- `pack_entity_created`, `pack_entity_peer_reviewed`: pack metrics. These are new event types and do not currently exist.
- `audit_installation_completed`: IWE maturity.

**Dependency:** the system does not currently write `pack_entity_*` events. The Calc engine update requires these event types.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|---------------------------------------------|
| 1 | Schedules complex tasks at any time without managing state. Often forces themselves to work. |
| 2 | Notices the link between state and work. Occasionally moves complex tasks to the golden hour. |
| 3 | Applies the golden-hour rule deliberately. Distinguishes important from urgent tasks with their current state in mind. |
| 4 | Consistently schedules complex work products in the golden hour. Reschedules work rather than working while depleted. |
| 5 | Plans the day's workload to match their state. The DayPlan accounts for expected energy. |

**Mismatch (21 November 2026).** The rubric measures management of productive state, specifically choosing tasks to fit one's state. It measures the management scale rather than the value per unit of time in the definition on card 6. See §3.2, card 6, for how to measure productivity for the two carriers. The rubric remains until the scale specification replaces it. The current Profiler does not use it: it calculates the share of days with a Day Open event.

**Automated composite:**
- Alignment of demanding work products (`wp_class = problem-framing` / `open-loop`) with golden-hour windows (DayPlan markers).
- Share of “productive” days (FORM.038 §3), based on the Day Open self-rating.

**Self-report composite (dominant, 0.6):** two questions in a periodic survey and a daily mood check in Day Open.

**Activity Hub sources:**
- `wp_started_at` with overlap against `golden_hour_window` from day-rhythm-config.
- `day_open_self_rating`: productive state for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Measure and scale.** Resource mobilization on the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18), from 1 to 5. The old rubrics and questions about time, money, mentors, communities, and tools described availability and access. The supporting profile target remains ≥3. The owners of the related work maintain the observation labeling procedure and calibration.

**Current calculation (checked on 22 December 2026).** The Profiler writes a separate technical indicator based on WakaTime activity days. No confirmed relationship between that indicator and the capability to mobilize resources exists yet. PD.FORM.089 §13.2 describes the status of the source for mobilization observations. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1506).

**Proposed evidence collection.** The research scale specification proposes observing cases in which a resource is missing: what was missing, what the person decided, which resource they mobilized or reallocated, and when they did so. Collection, labeling criteria, and use in self-assessment require a trial.

#### 8. Stress resilience (stress_resilience_idx) — supporting

**Measure and scale.** Recovery time after an emotional disruption on the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18), from 1 to 5. The GAD-7 anxiety questionnaire provides an accompanying indicator. Stop moments show application of a method. A return to rhythm after a break indicates work capacity and composure (§3.2, card 8).

**Current calculation (checked on 22 December 2026).** The Profiler leaves the stress resilience field empty (PD.FORM.089 §13.2). The previous weights for surveys and automated indicators belonged to a proposed measure that has no confirmed data source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1516).

**Proposed evidence collection.** The trial needs observations of emotional disruptions and the time it takes to return to a stable working state. Verify source reliability and the labeling procedure separately (§10, item 5).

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
    gate_profile_confidence: low | medium | high,       # five required characteristics only; low if N<2 in any gate slice
    supporting_profile_confidence: low | medium | high  # three supporting characteristics only; diagnostic, does not block the gate
}
```

Calculate confidence separately for the required and supporting profiles. Insufficient evidence for productivity, resourcefulness, or stress resilience cannot lower `gate_profile_confidence` and silently block stage 5.

The Calc engine calculates the profile weekly (Sunday at 11 p.m. MSK) from:
- `learning.domain_event` (Activity Hub)
- `learning.weekly_hypothesis` (new table, see §5.5)
- `learning.daily_plan` (new table, see §5.5)
- self-report survey responses (`survey_response` events)

For the gate, the profile stays fresh for eight days after `computed_at`. The extra day allows for delays in the weekly calculation without allowing indefinite use of a stale profile. An older profile requires recalculation and returns `indeterminate`.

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
)  # deprecated bool alias; the tri-state status is the normative interface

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

`supporting_profile_ok` and `supporting_profile_confidence` appear in the diagnostic report and inform recommendations, but do not contribute to `transition_profile_ready`. `metric_gate_status` distinguishes a missed threshold from an inability to evaluate it. A missing profile, a `NULL` or invalid required metric, confidence outside `medium|high`, or a stale calculation returns `indeterminate`; none of these conditions bypasses the gate. `real_change_gate_status` also has three states. Missing evidence or evidence still being collected (`not_started` or `in_progress`) returns `indeterminate`. Explicitly rejected evidence (`gate_not_passed`) or completed but invalid evidence returns `not_passed`. Only completed, valid evidence with a `gate_passed` decision returns `passed`. A known failure in either check takes precedence over uncertainty in the other. When the result is `indeterminate`, the final Boolean field stays `NULL`. The new `transition_profile_ready` field indicates that the Proactive Learner profile is ready to be used in the stage 5 calculation. It does not mean that the person has entered Work Development. `graduate_ready` remains a deprecated alias until consumers migrate. PD.FORM.089 §5.2 calculates the final stage 5 result by adding the composite RCS gate to this profile.

| Evidence state | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and current | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but scope, confidence, dates, or required text are invalid | `not_passed` |

### 5.5 DDL dependencies (for Calc engine v2.0)

> This section states the pack's *data schema requirements*. The tracking database repository implements the migrations separately in Neon (`learning`).

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: which characteristic in `rcs_profile` or `graduate_profile` the plan aims to improve. This is a source for calibrating formulas and auditing the effects of interventions.

```sql
CREATE TABLE learning.weekly_hypothesis (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    week_start DATE NOT NULL,
    week_iso INT NOT NULL,                  -- W17, W18 ...
    target_lever VARCHAR(16) NOT NULL CHECK (target_lever IN ('W', 'M1', 'M2', 'M4', 'resources')),
    target_characteristic VARCHAR(32) NOT NULL,  -- 'clarity' | 'composure' | 'regularity' | ...
    hypothesis_text TEXT NOT NULL,           -- natural language
    expected_idx_delta SMALLINT,             -- expected increase 0..2
    actual_idx_delta SMALLINT,               -- actual increase (recorded at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** lets the pilot validate the lever matrix (§6) by testing whether intervention with lever L improves characteristic C after N weeks.

#### `learning.daily_plan`

Stores the plan from Day Open and its execution from Day Close. It provides data for measuring regularity and productivity.

```sql
CREATE TABLE learning.daily_plan (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    plan_date DATE NOT NULL,
    is_strategy_day BOOLEAN DEFAULT false,
    open_completed_at TIMESTAMPTZ,
    close_completed_at TIMESTAMPTZ,
    planned_slots_count SMALLINT,            -- number of planned slots
    executed_slots_count SMALLINT,           -- number of closed slots
    self_rating_state SMALLINT,              -- 1-5: productive state in the morning
    self_rating_outcome SMALLINT,            -- 1-5: outcome quality in the evening
    golden_hour_used BOOLEAN,                -- whether the golden hour was used for demanding tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** provides an input stream for composure, regularity, and productivity. `learning.domain_event` already contains some of the data. The table aggregates it for fast baseline calculation.

> Implementation is a separate task: use migrations in `DS-IT-systems/learning-db` or an event-gateway projection. It does not block §6 (the lever matrix), but the formulas in §5.2, items 4 (regularity) and 6 (productivity), depend on it.

---

## 6. Lever matrix (A3)

> **Principle.** The levers do not affect all characteristics equally. The matrix states **a hypothesis about which levers affect which characteristics**. Lab validation is still needed. Influence: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

### 6.1 Lever × characteristic matrix

| Lever \ Characteristic | Clarity | Agency | Composure | Regularity | Production capacity | Productivity | Resourcefulness | Stress resilience |
|------------------------|---------|--------|-----------|------------|---------------------|--------------|-----------------|-------------------|
| **W** Worldview (FORM.080 §3, CAT.001 memes) | 🟢 | 🟢 | ⚪ | ⚪ | 🟡 | ⚪ | ⚪ | 🟡 |
| **M1** Composure (methods, FORM.034) | ⚪ | ⚪ | 🟢 | 🟢 | 🟡 | 🟢 | ⚪ | 🟢 |
| **M2** IWE / Work Rhythm (ORZ) (exocortex) | ⚪ | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 | 🟡 | ⚪ |
| **M3** Professional methods | ⚪ | ⚪ | ⚪ | ⚪ | 🟡 | 🟡 | ⚪ | ⚪ |
| **M4** Systems Thinking | 🟢 | 🟡 | ⚪ | ⚪ | 🟢 | 🟢 | ⚪ | 🟡 |
| **External resources** (budget, environment, agents) | ⚪ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 |

### 6.2 Reading the matrix (for the Tailor)

**If characteristic C is the bottleneck, choose a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (pack formalizations) | M1 (composure methods do not help) |
| Agency | W (the “world as a system, self as an actor” phase) | M2 (an environment that supports initiative), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected Time Budget) | W, M4 |
| Regularity | M1 + resources (protect the Time Budget, shape the environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Production capacity | M2 (IWE pipeline) + M4 (quality of analysis) | M1 (follow-through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (fit of method to task) | M2, resources | W |
| Resourcefulness | External resources (Work Development or Partner Development programs) | M1 (slot protection), M2 (agents) | W, M4 |
| Stress resilience | M1 (stop moments, routine, FORM.024) | W (roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention antipatterns

| Antipattern | Description | Symptom |
|-------------|-------------|---------|
| **“Improve the characteristic directly”** | Treat “improve composure” as an end in itself and offer motivational reading. | The person consumes content but does not change their behavior (PD.FAIL.055). |
| **“Use the wrong lever”** | Aim to improve clarity but assign more M1 composure methods. | Hours increase, but clarity does not. Use W + M4. |
| **“Start everything at once”** | Apply five levers at the same time. | Focus scatters, and no characteristic reaches its baseline target. |
| **“Skip M1 and move to advanced methods”** | Assign M4 (Systems Thinking) while M1 remains below target. | The person sometimes conducts a systems analysis, but it does not become a practice. |

### 6.4 Hypotheses for lab validation

> **Reframed on 11 May 2026 using FPF C.28 CausalUse-CAL.** Each hypothesis H1–H5 is a rung 2 (interventional) formulation. **The initial evidence base** is `observationalAssociation` (rung 1): observations from the pilot cohort. Supported and unsupported uses are explicit to prevent use collapse.

| Hypothesis (rung 2 formulation) | Rung 1 formulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. Exposure to learning track W improves clarity after 4–8 weeks. | `exposure_W` in weekly_hypothesis **correlates** with the `clarity_idx` delta after 4–8 weeks. | observationalAssociation | Plan an experiment. | Promise a causal effect. |
| H2. Exposure to learning track M1 improves composure and regularity. | The time from `exposure_M1` to a delta in `composure_idx` or `regularity_idx` **differs statistically**. | observationalAssociation | Plan an A/B test; calibrate expectations. | Automatically recommend an intervention with a deadline for results. |
| H3. M2 does not improve production capacity without sufficient M1 exposure. | Subgroups defined by preregistered `exposure_M1` doses differ in their `production_capacity_idx` delta after `exposure_M2`. | observationalAssociation | Design an interventional test. | Treat learning exposure as an RCS baseline. |
| H4. Stress resilience relates to M1 and W exposure and to resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | Calibrate the §6.1 matrix. | Make a causal recommendation without an intervention. |
| H5. The effect of W can be nonlinear. | The `clarity_idx` delta differs across preregistered `exposure_W` ranges. | observationalAssociation | Identify a threshold for a future test. | Use `W=3` as an RCS field or causal trigger. |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** State the evidence rung in every result report. Write “H1 is confirmed” only if the evidence supports the rung claimed in the formulation.
2. **Do not collapse evidence types.** Observational data ≠ interventional data. Reaching rung 2 requires an A/B experiment or an identifiable estimate, for example through the front-door criterion. Until then, the result stays at rung 1.
3. **Do not collapse uses.** A result used to calibrate the §6.1 matrix does NOT automatically become a Tailor recommendation. Escalate the use only when interventional evidence supports it.
4. **Preregister.** Record the hypothesis, metric, sample, and observation period before the test. Post hoc analysis does not turn rung 1 into rung 2.

### 6.5 State-of-the-art methods as implementations of levers

> **Status: rung 1 candidates pending lab calibration.** Supported use: suggest a method in a personal guide (“Try method M as an implementation of lever L”). Unsupported use: make a causal promise (“M will improve characteristic C”). See DP.SC.195 for the decision on where these methods belong and how to reference them.

| Characteristic below target | Lever (§§6.1–6.2) | Candidate state-of-the-art methods (rung 1) |
|---|---|---|
| Clarity | W + M4 | Systems analysis of a situation (assemble a system description and a model stack); work with memes (PD.CAT.001). |
| Agency | W | The “world as a system, self as an actor” phase (FORM.080 §3); distinguish the role from the role performer (FORM.031). |
| Composure | M1 | Composure methods (FORM.034); stop moments and routine (FORM.024). |
| Regularity | M1 + resources | **Added on 15 July 2026:** implementation intentions (Gollwitzer, d=0.65); WOOP / mental contrasting (Oettingen); attach actions to events rather than times (Einstein & McDaniel, prospective memory); precommitment with an external witness (Ariely & Wertenbroch 2002); temptation bundling (Milkman); the motivation × ability × prompt model (Fogg); use environmental cues (Wood); self-forgiveness after a lapse (Wohl 2010). Counterpoint memes: SA.CAT.001 M-123–M-127, umbrella P-051. **Antimethod:** willpower / ego depletion. A preregistered replication did not find the effect (Hagger et al. 2016). |
| Production capacity | M2 + M4 | IWE pipeline using Work Rhythm (ORZ); decomposition cascade (VDV); deliberate practice of a domain skill. See FORM.105 §10, family D. |
| Productivity | M1 + M4 | Golden hour (FORM.038); fit of method to task. |
| Resourcefulness | External resources | Work Development or Partner Development programs; slot protection (M1). |
| Stress resilience | M1 + W | Stop moments and routine (FORM.024); use roles to create distance (FORM.031). |

**Separate item: response to a lapse (not a growth characteristic).** FPF check D-063: the “lapse / attribution” nodes (13–14) concern how a person explains a lapse to themselves, not growth in capability. The standards registry (FORM.105 §10) lists this under family A as “response to a lapse.” The distinction “missed session ≠ lapse” and self-forgiveness (Wohl 2010) help the person recover after a missed session. They are not methods for improving a characteristic.

**Practice boundary.** PD.FAIL.079, Practice Without Deliberate Work, describes a plateau where practice stays regular but outcomes do not improve for years. Work on a named weakness and get immediate feedback. For the limits of applicability, see Macnamara 2014: about 12% of the variance in outcomes.

---

## 7. Proactive Learner profile gate: two criteria (A4)

> **Two conditions are required:** the metric gate for five characteristics and confirmed real-world change. Together, they form the two PD.FORM.093 checks within the full 4→5 transition gate (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): metric profile meets baseline targets

All five gate characteristics (clarity, agency, composure, regularity, and production capacity) must have a baseline ≥4. `gate_profile_confidence`, calculated from these five characteristics alone, must be at least `medium`. If `gate_profile_confidence=low`, the result is indeterminate. The gate does not pass until more evidence is available for the required slices. The three supporting characteristics (productivity, resourcefulness, and stress resilience) and their separate `supporting_profile_confidence` appear alongside the gate, but do not block it. Their target baseline is ≥3.

See §5.4 (composition rule). This gate checks **observable Proactive Learner profile characteristics**. It does not replace the composite `bh + cp` RCS gate in PD.FORM.089.

**Relationship to the FORM.089 dual RCS gate:** RCS combines the `bh` behavioral signal and the `cp` confirmation of potential. The 093 gate checks characteristics that the person has demonstrated. The checks complement one another and all contribute to the full 4→5 transition. None replaces another.

### 7.2 Condition (2): a real-world change the person made

**Requirement.** A stage 5 candidate provides ≥1 example of **a real-world change they made at activity scope level 2 or higher** (PD.FORM.090; minimum: Close Circle) in the last three months. The change must be:
- **Concrete** (an artifact, an event, or a change in another person's behavior, not an intention).
- **Made by the person** (not inherited or handed to them).
- **Verifiable** (the person can point to a witness or an artifact in the physical world).

**Scope boundary (PD.FORM.090):**
- Level 1 (Self): a change in daily routine, a method the person mastered, or a habit they restored remains valuable evidence of development, but does not satisfy the 4→5 gate on its own.
- Level 2 (Close Circle): the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples include passing on a method, agreeing on a new way to interact, or resolving a long-running conflict through role analysis. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on culture remain strong supporting profile indicators, but are not separate requirements (PD.FORM.003 §3). Changes at levels 3–6 also satisfy the scope condition.

**Diagnostician procedure (≤3 questions):**

**Q1 (trigger).** “Tell me about one *real* change you made in the last three months that affected at least one other person. Do not tell me what you decided to do. Tell me what you did: what was true before, what changed afterward, who it affected, and who or what artifact can confirm it.”

Listen for specifics such as dates, artifacts, and names. Note whether the answer stays vague.

**Q2 (clarification).** “What exactly did you do? Which action or practice led to the result? Can you apply it with other people, or does it only work in this case?”

Listen for a method the person has mastered and can repeat rather than a lucky one-off.

**Q3 (validation, optional if Q1 and Q2 are inconclusive).** “Who among the people affected can confirm that the change happened? What would they say if someone asked them?”

Listen for an actual witness. Note whether the person cannot answer.

**Diagnostician decision:** Before rating confidence, check two requirements: `scope_level` is an integer from 2 to 6, and the change occurred within the last three months. If either requirement fails, the gate does not pass, regardless of how convincing the account is.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specific answer to Q1 + repeatable method in Q2 + witness in Q3 | Gate (2) passes ✅ |
| **medium** | Specific answer to Q1 + repeatable method in Q2 (Q3 omitted or only weakly corroborated) | Gate (2) passes ✅ (minimum) |
| **low** | Vague answer to Q1, Self scope only, change older than three months, or a one-off indicated by Q2 | Gate (2) **does not pass**. Stage 5 is not confirmed. Historical `attained_stage` stays at least 4, while `current_stage` uses fresh RCS data and can be lower. |

**Write to Memory:**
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

Until the conversation ends, the record is absent or has `collection_status ∈ {not_started, in_progress}` with no final decision. This means evidence collection is incomplete (`indeterminate`), not that the result is negative. When `collection_status = completed`, the Diagnostician must record one of the two explicit decisions. Rejected or invalid completed evidence returns `not_passed`.

### 7.3 Relationship to the three indicators in FORM.080 §7.1

FORM.080 §7.1 already defines three indicators of a shift in worldview: “the world is a system,” agency, and role awareness. Condition (2) **does not duplicate** them. It *checks in practice* that they led to **a change in the physical world** rather than remaining knowledge alone.

| Indicator in FORM.080 §7.1 | 093 gate (1) checks it through | 093 gate (2) checks it through |
|---------------------------|--------------------------------|--------------------------------|
| “The world is a system” | clarity_idx ≥ 4 | Q1: can the person articulate the change in systems terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld` and `cp.agt` separately | Q2: can the person repeat the method, showing that they made the change deliberately? |
| Role awareness | clarity_idx (four questions, inward and outward) | Q3: is there a witness among the people affected, showing that the change went beyond level 1? |

Without condition (2), a person can pass gate (1) by giving the expected answers without making a real-world change. Condition (2) catches that gap.

---

## 8. Use by platform roles

### 8.1 Diagnostician (MIM.R.009)

**Input:** a request to “determine readiness for the 4→5 transition and produce a readiness profile for Work Development.”

**Procedure:**
1. Read `Memory.Derived.graduate_profile`, the current eight-characteristic profile.
2. Evaluate `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the conversation in §7.2 (≤3 questions), maintain `collection_status`, and set `real_change_evidence.confidence`. Do not reuse evidence older than three months. Completed evidence that has expired receives `real_change_gate_status = not_passed`. Then start a new collection with status `in_progress`.
4. If `metric_gate_status = not_passed`, skip the §7.2 questions and report the bottleneck characteristic. If the result is `indeterminate`, do not name a bottleneck based on incomplete data. Request more evidence or a new calculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if known. For `supporting_profile_ok`, return “no data” if any of the three values is missing or invalid, as in the §5.4 formula. The supporting profile does not contribute to the transition gate (clarified on 21 November 2026). PD.FORM.089 §5.2 calculates the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** the §8.1 profile and the bottleneck.

**Procedure:**
1. Look up the bottleneck characteristic in §6.2 and choose a lever.
2. State the quarterly goal using the chosen lever: “raise the `cp.rhy` baseline from 3 to 4,” not merely “improve composure.”
3. Use the narrative arc (`role-prefixes.md`, worldview arc in FORM.080) to explain why.

### 8.3 Tailor (MIM.SOP.001)

**Input:** the lever from the Navigator, the profile, and the channels available to the user.

**Procedure:**
1. Choose content for the lever, not for the characteristic. See the antipattern in §6.3.
2. Choose the channel (bot, VS Code, or Claude Code) using FORM.089 `cp.auto` and the user's explicit choice. `cp.iwe` and `cp.exo` affect the content but do not select the channel.
3. Set the pace using the user's explicit preferences, available time, and recent execution data. Do not infer the pace from a FORM.089 indicator that does not exist.

### 8.4 Orchestrator

**Input:** the profile, WeekPlan, and DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. If the difference is sharp, respond protectively: prioritize recovery rather than adding work.
2. Write `weekly_hypothesis` (§5.5) with the lever for the week and the expected increase.
3. At Week Close, write `actual_idx_delta` to calibrate the lever matrix in §6.

---

## 9. Related documents

| Document | Relationship |
|----------|--------------|
| **PD.FORM.003** | Program boundary: stage 4 marks basic completion of Personal Development. Stage 5 marks advanced completion and readiness for Work Development. The start of Work Development is separate. |
| **PD.FORM.001** | Two objects of development (worldview × mastery) frame the lever matrix in §6. |
| **PD.FORM.029** | Characteristic priorities: the gate and supporting categories in §3 follow the logic of 029. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It has no scales for resourcefulness or stress resilience. The measures in §5.2, items 7 and 8, use PD.CHR.008 and PD.CHR.002 (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix: §7.1 combines the RCS gate and the two checks in this catalog. |
| **PD.FORM.087** | Role trajectory and narrative arc (FORM.080 §3): connection to real-world change at activity scope level 2 or higher. |
| **PD.FORM.088** | Four-level characteristic model (indicator ≠ value ≠ potential), the basis for §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093. Document 089 covers behavior and potential. Document 093 covers demonstrated characteristics and real-world change. |
| **PD.FORM.090** | Activity scope levels 1–6. §7.2 requires scope level 2 or higher. Level 1 provides evidence but does not satisfy the 4→5 gate. |
| **PD.FORM.091** | Creator Growth Map (worldview × caliber), for background. |
| **PD.CHR.001** | Catalog of creator characteristics. Four of the eight are already in the catalog, and four are new. |
| **PD.CHR.002** | Emotional stability is the operational manifestation of CHR.K.003 and provides the measure in §5.2.8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers described in §8. |

---

## 10. Open calibration questions

1. **Automated vs. self-report weights.** The 0.3–0.7 range is a hypothesis. Calibration requires a pilot with a known reference stage.
2. **Baseline window.** Twelve weeks for regularity may be too long for frequent Tailor adjustments. An alternative is a four-week baseline with a 12-week trend.
3. **Confidence threshold N.** Fewer than two artifacts in any of the five required slices produces low `gate_profile_confidence` and keeps the gate closed until more evidence is available. The pilot needs to calibrate N and determine which artifact types provide sufficient evidence. Low confidence in a supporting slice appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable is the person's account of what a witness would say? Can the bot request confirmation from a witness asynchronously? The ethics of doing so remain open.
5. **Recovery evidence.** The trial needs to test how reliably it can record an emotional disruption and a return to a stable working state. The completeness of observations and the need for additional sensors are separate questions.
6. **Productivity vs. production capacity.** Is the boundary clear enough? Distinction tests during the pilot need to determine whether #6 stands alone or reduces to a combination of #5 and resourcefulness.
7. **Relationship to the FORM.029 ranking.** FORM.029 ranks balance fifth, but this catalog does not list it separately. Does it need to be a ninth characteristic, or does the overall profile already cover it (FORM.029 §2, row 5)?
8. **Calibrating gate strictness for the target cohort.** Condition (1), `5×≥4`, has not yet been calibrated against the expected share of people who reach stage 5. In the pilot, what share passes the gate after 12 weeks of autonomy? Analyze the three supporting `≥3` thresholds separately. They can become blocking only when evidence and a separate decision justify the change. Do not add them silently to the formula.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt`/`bh.agn` (FORM.089).** These measures have different meanings: RCS assesses a behavioral signal and agency potential, while `agency_idx` measures sustained agency in the transition profile. Check whether they diverge at stages 3–4 in the pilot. If the correlation exceeds 0.95 over 12 weeks, the field may be redundant. If they diverge, both measures are justified.
10. **Consumer migration.** The Calc engine and stage Assessor still use the old shared confidence value, the old `graduate_ready` field, and a different gate composition. The migration must add `collection_status`, the tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The Boolean compatibility alias must not collapse `indeterminate` into `false`. Until a separate migration and regression tests confirm fail-closed behavior, v1.1 remains a specification, not a claim that automated admission works.

---

## 11. Revision

**Stress resilience.** The catalog added this eighth characteristic on 4 May 2026. It already exists in the pack as CHR.K.003 / PD.CHR.002 and ranks fourth in FORM.029. Without it, the transition profile would not show the risk of losing accumulated progress (FORM.029 §2, row 4), even though the characteristic remains supporting.

**Revision criterion (FPF SoTA):** the document moves to `formed` after the pilot validates at least three 4→5 transitions with a known reference stage. Until then, it remains `hypothesis` / `draft`.

---

*Created: 4 May 2026 (W19). Current version: v1.4 (draft). Calibration takes place in the pilot.*

*Updated: 15 July 2026 — §6.5 adds candidate state-of-the-art methods as implementations of levers (rung 1).*

*Pilot review on 16 July 2026: the pilot accepted §6.5 without changes. Candidates remain at rung 1 pending calibration.*

*Updated: 25 August 2026 — v1.1 aligns the Personal Development to Work Development boundary and gate composition with PD.FORM.003/.080/.089. It separates supporting characteristics from the blocking gate.*

*Updated: 22 December 2026 — v1.4 aligns the resourcefulness and stress resilience descriptions with the adopted measures and current source availability.*

