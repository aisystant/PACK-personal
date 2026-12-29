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
summary: 'Catalog of eight Proactive Learner profile characteristics: five required
  and three supporting. FORM.093 defines two checks in the full stage 5 gate: a metric
  profile and a recent real-world change at scope level ≥2. FORM.089 defines the third
  check, the dual RCS gate (bh + cp). Stage 5 can mark advanced completion of Personal
  Development (LR) and readiness for Work Development (RR), but it does not mean the
  learner has started RR.'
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

**Problem.** The current PD.FORM.003 §5 defines the boundary between the programs: stage 4 marks basic completion of Personal Development (LR), while stage 5 can mark advanced completion of LR and readiness for Work Development (RR). The 4→5 transition needs a reproducible profile. The Diagnostician (MIM.R.009) and Navigator (MIM.R.007) need to know (a) *what* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics block the transition and which only provide context. The actual start of RR is a separate event.

**Solution.** The catalog defines eight characteristics with operational formulas and two checks under FORM.093: the metric profile and real-world change. Together with the dual RCS gate, they form the full three-part gate in PD.FORM.089 §5.2. Any requirements that a specific RR program sets for working in an AI environment are checked separately at enrollment. They do not add a hidden fourth condition to this gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the 4→5 transition. The Diagnostician compares it with the actual baseline to assess readiness for stage 5 and RR. A human mentor awards stage 5.
2. **Routing the Tailor's interventions.** If a Proactive Learner profile characteristic falls below target, the lever matrix (§6) indicates which FORM.094 learning track to use (W / M1 / M2 / M4 / resources). These labels are not fields in the current RCS.
3. **Measurement architecture.** §5 specifies which Activity Hub events and self-report surveys supply the values. These are inputs to the Calc engine.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two different views of the same measurement system. PD.FORM.089 §5.2 defines how they fit together. See §2.

---

## 2. Key distinction: characteristic ≠ lever

> **Candidate HD for `.claude/rules/distinctions.md`.** Without this distinction, the measurement architecture mixes observable properties such as composure with learning tracks such as M1 Self-Development Methods. This violates the FPF distinction Object ≠ Description ≠ Carrier and creates two problems: (a) the Tailor receives a recommendation to improve composure but does not know *how*; (b) a change in the amount of training is mistaken for an increase in `bh.*` or `cp.*`.

| View | What it is | Example | Where it lives in Memory |
|------|------------|---------|--------------------------|
| **Proactive Learner profile characteristic** | Observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (the field name stays for compatibility) |
| **Lever** | Intervention mechanism (program input) | Worldview (W), Self-Development Methods (M1), IWE (M2), systems thinking (M4), external resources | Development plan and Tailor assignments, not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes in the code or runtime change behavior. But we measure *behavior* and intervene in the *code and runtime*.

**Test:** “Can you see this *directly* in the person through observation, dialogue, or an artifact?” If yes, it is a characteristic. “Is this a method, tool, or belief *through which* something changes?” If yes, it is a lever.

**Conflation anti-pattern.**
- ❌ “Improve composure through composure” (lever ≡ characteristic, a tautology).
- ❌ “Include M4 in the Proactive Learner profile catalog” (M4 is a lever; the output is the *ability to perform systems analyses*, not “M4 itself”).
- ✅ “Improve production capacity in the Proactive Learner profile through the M1 lever (composure as a method) and the M4 lever (systems analysis).”

**Link to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to the measurement of people. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how it is described). The data source is the *Carrier* (where it is stored). A lever is an *Object* of a different class (a mechanism), not the *Description* of a characteristic.

---

## 3. Catalog of eight characteristics (A1)

### 3.1 Summary table

| # | Characteristic | Category | Target baseline for 4→5 | Link to PD.CHR.001 | Related FORM.089 RCS signals (not substitutes for the index) |
|---|----------------|----------|--------------------------|--------------------|---------------------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | new (superset of CHR.K.002 intellectual development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | new (hours and stability of rhythm) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Production capacity** | gate | ≥4 | new | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | new (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (work environment context) |
| 8 | **Stress resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (context for stability of rhythm) |

**Categories:**

- **gate (five characteristics: 1–5)** — each requires a baseline ≥4 for the 4→5 transition, along with the PD.FORM.089 §5.2 RCS gate and the real-world change condition (§7.2).
- **supporting (three characteristics: 6–8)** — a baseline ≥3 is desirable, but lower scores do not block confirmation of stage 5. A low score calls for an individual plan in the advanced LR trajectory or in RR, not an automatic return to stage 4.

**Why these five characteristics are required.** The transition to “Proactive Learner” checks two objects of development (worldview × mastery, FORM.001 §5.1). The five required characteristics are observable manifestations of those objects:
- Clarity = a manifestation of mature worldview and systems thinking (`cp.wld` + `cp.int`).
- Agency = consistently acting on one's own initiative, as reflected in `bh.agn` + `cp.agt`.
- Composure + regularity = two views of M1 mastery: keeping the chosen focus (composure), and putting in enough hours at a stable rhythm (regularity).
- Production capacity = a combined manifestation of M1+M2+M4: the graduate carries tasks through to finished artifacts.

**Why three characteristics are supporting.** Productivity, resourcefulness, and stress resilience are *conditions for sustaining* mastery, not mastery itself. The LR→RR continuum develops them without making them stage 5 requirements. A low score stays visible and informs the development plan.

### 3.2 Characteristic cards

#### 1. Clarity (gate)

**Definition.** The capability to see the world as a system: to understand *why*, *what*, *how*, and *when* to learn and act. The point is not to know the answers, but to keep all four questions in view in both directions (inward and outward). See PD.FORM.080 §8.1.

**What to observe in the graduate:**
- States the “why” (mission) and connects it to what matters personally.
- Distinguishes the system of interest from the systems that create it, the role from the role performer, and the method from the tool.
- Asks all four questions on a new task without prompting.
- Makes assumptions that others can check, rather than treating them as dogma.

**Link to CHR.001:** a superset of CHR.K.002 “Intellectual Development” (CSLC: everyday thinking → transdisciplinary systems thinking), plus the `cp.wld`/`cp.int` views and the `bh.awr` signal in FORM.089. Clarity is not reducible to any one of these. CHR.K.002 covers *methods of inquiry*, and the RCS views cover worldview and systems thinking. Clarity integrates them into a **working artifact of thought**.

**Anti-pattern:** “Knows systems thinking terminology” ≠ clarity. Clarity means applying distinctions in a real task, not recalling them from memory.

#### 2. Agency (gate)

**Definition.** The capability to initiate change, carry actions through to a result, and act without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` view, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What to observe in the graduate:**
- Initiates ≥80% of actions (FORM.089 §4 `cp.agt`, index 5).
- Runs several independent projects at once.
- Acts under uncertainty without losing momentum.
- Sets an agenda for the inner circle, not just for themselves.

**Link to CHR.001:** direct correspondence with CHR.K.001. **Link to FORM.089:** `bh.agn` provides a behavioral signal and `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures how consistently agency shows up in the transition profile. The scales relate to each other but are not interchangeable. See §2.

**Discrepancy with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency is credited according to the person's share in the decision (PD.FORM.089 §13.1, general rule 1). The Profiler's current `agency_idx` combines activity and regularity. It does not measure agency (§5.2, card 2), and the events do not identify who initiated the action. “Sets an agenda for the inner circle” indicates scope (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** A characteristic of a person: how well they keep their attention and work on the chosen focus and return to it after distraction, within a slot and across a day, week, month, quarter, or year. The point is not to work a lot. It is to maintain the chosen focus, notice a disruption, and return to it. Composure does not assess state management, which belongs to productive state (FORM.038). Hours belong to regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What to observe in the graduate:**
- Maintains the quarterly focus reliably (level ≥3 in the quarter window for two consecutive quarters, PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses stop moments as a skill, without deliberate effort.
- Returns to the chosen focus within one day after a disruption (FORM.080 §7).
- Changes the plan for the period deliberately and records the reason.

**Link to CHR.001:** corresponds to CHR.W.005 (volitional: concentration on the task) and relates to the `cp.rhy`/`cp.skl` views in FORM.089. RCS measures rhythm and self-development mastery. Composure here is a stable, observable manifestation of attention control. Both measures need to show maturity at the transition gate, but their scores cannot substitute for one another.

**Note on the two meanings.** The pack uses “composure” in two senses: (a) the set of M1 methods (FORM.080 §3.1), assessed through `cp.rhy`/`cp.skl`, which describes what I *do* to manage attention; (b) the characteristic on this card, the *capability* to manage attention as an observable property. The two can diverge, and the profile must show that. Mastering methods does not guarantee that a person uses them consistently in a difficult situation.

#### 4. Regularity (gate)

**Definition.** Maintaining a rhythm of working with methods over time. This means a stable pattern over 12 or more weeks, not one productive week. See FORM.001 §4.1 (“A development rhythm without heroics”) and FORM.003, stages 4–5.

**What to observe in the graduate:**
- Sustains ≥10 hours per week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to travel, illness, or a crisis without losing it.
- Works independently for four weeks without an external assignment (FORM.001 §5.5 C).
- Has no more than one disruption per month and recovers within one day.

**Link to CHR.001:** new (no direct correspondence). It derives from M1+M2 in the sense of *stability over time*. The distinction from composure was clarified on 17 November 2026 (PD.FORM.145 §2): composure means maintaining a chosen focus in windows from a slot to a year. It includes consistently setting aside a slot for something new, regardless of its duration. Regularity means the number of hours and the stability of the rhythm over 12 or more weeks. The earlier distinction, “composure = current value (this week); regularity = baseline (4–12 weeks),” no longer applies. The window does not separate the two characteristics, since composure also uses windows longer than a week.

**Anti-pattern:** “I do it every day” does not show regularity if it takes heroic effort. Regularity means a rhythm built into the way the person works and supported by methods and the environment.

**Clarification on 21 November 2026.** On 20 November 2026, the pilot decided that only development hours count toward regularity. These include study and work that the person marks as practice of a method they are learning, in a development slot. The ≥10 hours per week threshold refers to development hours. Total work time in IWE appears alongside it as a separate “time in IWE” indicator. It is not a characteristic and does not count toward the stage or graduate gate. Under the scale specification, independently checked on 20 November 2026, “four weeks of autonomy without an external assignment” indicates agency, not regularity. Disruptions and the number of weeks without a lapse indicate composure. The carrier is the person (PD.FORM.089 §13.1, general rules): parallel agent conversations do not multiply the person's hours.

#### 5. Production capacity (gate)

**Definition.** The capability to carry a task through to an artifact (work product). The point is not to start or think about it, but to finish with a result. See FORM.001 §4.6 and §5.5 A: “≥1 project carried through to a result” and “peer-reviewed pack with ≥10 entities.”

**What to observe in the graduate:**
- Consistently delivers ≥3 work products per month (FORM.080 §§7–8).
- Has a pack with ≥10 entities that has passed peer review.
- Operates IWE autonomously (four architectural views: systems, descriptions, roles, and artifacts; FORM.001 §5.5 B).
- Has at least one artifact checked externally or reused in a personal project. Passing something on through mentoring, a post, or a talk can serve as alternative supporting evidence, but is not a gate requirement.

**Link to CHR.001:** new (no direct correspondence). It combines M1+M2+M4: composure to finish the task (M1), IWE protocols to document the result (M2), and systems analysis to ensure the quality of the analysis (M4). It appears in part at stages 1–3 and is standard behavior at stages 4–5.

**Note.** Do not confuse this with productivity (#6). Production capacity asks *whether the person finishes artifacts at all* (a 0–5 scale from “0 work products per month” to “consistently 5 or more per month”). Productivity asks *how much value the person produces per unit of time* (the density of valuable work within a slot).

**Range (21 November 2026; the pilot decided on the scale model on 17 November 2026).** The scale runs from 0 to 5. “No data” is a separate label. The rubric below still uses 1–5, and the gate accepts only integers from 1 to 5. Mapping the 0–5 scale to the gate requires calibration. The person is the carrier: they decide whether the result is ready and accept it. The number of items finished with the AI environment measures the person + AI environment pair, not the person's level. The carrier is a separate field. On 20 November 2026, the pilot decided in item 7a that scope is recorded as an integer from 1 to 6.

#### 6. Productivity (supporting)

**Definition.** The amount of valuable work per unit of time. It relates to productive state (FORM.038) and the golden-hour rule: do important work when your state supports it, not just when you have time.

**What to observe in the graduate:**
- Applies the golden-hour rule deliberately (FORM.038 §4.1).
- Uses self-observation to tell whether they have the energy for the work or are working while exhausted.
- Reserves the golden hour for complex work products (M4 analyses and original artifacts) rather than leaving them for whatever time remains.
- Can assess whether today's result meets the quality standard, not just whether the task is closed.

**Link to CHR.001:** new (no direct correspondence; CHR.K.002 “Intellectual Development” is related but broader). It derives from M1 (state management) and M4 (fit between the method and the task). It does not block the transition. A supporting baseline ≥3 indicates that the person *can* manage productivity without requiring a top score.

**Anti-pattern:** “Many hours in WakaTime” ≠ productivity. Productivity measures value per unit of time, not time spent.

**Two carriers (pilot decision on 20 November 2026; recorded on 21 November 2026).** The pilot said: “An external sign of value. Both I and the pair have productivity. I have a scale from 0 to 5.” Measure productivity separately for each carrier. The measures reflect the current interpretation of the scale specification, and the pilot can revise them. For the person + AI environment pair (with a separate carrier field), measure the share of hours over 4–8 weeks spent on products with an external sign of value: acceptance, use, or external verification. For the person, use the club's 0–5 productive state scale (scale specification “b”). The description in PD.FORM.038 differs from that scale and is to be corrected after the pilot's second step. The “now” rating remains a state; the characteristic is the person's typical rating over 4–8 weeks. The indicators above, such as the golden hour and working when energy is available, describe productive state management. They belong to the management scale, not to the measure of value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The capability to mobilize and reallocate resources such as time, budget, mentors, and community support for tasks. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2 (the “Mobilization” column). Resource and tool availability and access describe how well equipped the person is. The pilot made this distinction on 20 November 2026, and it was clarified on 21 November 2026. The previous reference to the CSLC scale “Scarcity → Surplus and diversification” in PD.FORM.062 pointed to a scale that is not there.

**What to observe in the graduate.** A task requires a resource, and the person actually obtains or reallocates it. Mobilization speed is the time from the decision to putting the resource to use (PD.CHR.008 §3). Budget, mentors, communities, and available tools describe the conditions in which the person acts.

**Link to CHR.001:** direct correspondence with CHR.K.004. On 21 November 2026, the definitions in CHR.K.004 and PD.CHR.008 §1 were aligned with mobilization, following the pilot's decision on 20 November 2026, item 11.

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, environment, and geography. A supporting baseline ≥3 shows that the person can mobilize resources, but the absolute level can vary. A score below 3 does not block stage 5. It calls for an explicit plan for working with resources.

#### 8. Stress resilience (supporting) — the eighth characteristic

**Definition.** The capability to regain equilibrium after an emotional disruption such as stress, a setback, or conflict. See the roly-poly toy model (PD.CHR.002). The measure is not the absence of a reaction but the speed and reliability of recovery. **Clarified on 21 November 2026.** On 20 November 2026, the pilot decided that the measure is recovery time on the PD.CHR.002 scale. GAD-7 anxiety is an accompanying indicator, not a measure. Under the scale specification, independently checked on 20 November 2026, the disruption is emotional. Returning after fatigue or a break is work capacity (PD.CHR.009). Stop moments are a method, not a measure. Keeping the week's focus despite a disruption is composure.

**What to observe in the graduate:**
- Recovers from a serious disruption in minutes to an hour (PD.CHR.002 §3, index 4–5).
- Keeps the week's plans on track. This describes composure and accompanies the top level on the PD.CHR.002 scale.
- Uses stop moments. This shows use of the method.
- Does not carry emotions from one role into another (PD.FORM.031).

**Link to CHR.001:** direct correspondence with CHR.K.003 (stress resilience) and PD.CHR.002 (emotional stability as its operational manifestation).

**Why it is eighth and why it is supporting.** LR does not develop stress resilience *directly*. Mature M1 methods (stop moments and routine), keeping roles separate (FORM.031), and a resource base *support* it. A baseline ≥3 means recovery takes hours, not days. A score below 3 signals a risk of losing progress and requires an item in the development plan, but it does not block the transition on its own.

---

### 3.3 When characteristics emerge (FPF C.27)

> FPF Temporal Claim Adequacy applies: each characteristic has its own timescale. “The characteristic has emerged” does not mean the same thing for every characteristic. State the time horizon explicitly.

| Characteristic | Typical time to emerge | Note |
|---|---|---|
| 1. Clarity | first weeks to months (in layers: memes → systems explanations → transdisciplinary thinking) | the first layer comes quickly; the third takes longer |
| 2. Agency | several months to half a year | requires many completed cycles of initiating and following through |
| 3. Composure | 4–12 weeks for slot and day windows; longer for week and longer windows (PD.FORM.145) | establishes M1 methods in a quarter; maintains quarterly focus for two consecutive quarters |
| 4. Regularity | sustained for 12 or more weeks (one quarter) | stability over time by definition |
| 5. Production capacity | several months to half a year | demonstrated by ≥3 work products per month |
| 6. Productivity | half a year or longer | requires mature M1 and M4 |
| 7. Resourcefulness | varies with external factors | the supporting target is ≥3; a low score appears in the profile and affects recommendations but does not block stage 5 |
| 8. Stress resilience | a year or longer | requires many disruption-and-recovery episodes with measured recovery times |

**Implications.**

1. **Do not interpret the absence of a characteristic at an early stage as regression.** If production capacity has not emerged at week 8, that is normal. It takes months to emerge.
2. **Dunning–Kruger effect for calibrated confidence (agency).** Over several months to half a year, expect a dip: initial confidence (R in B.3) → lower confidence as clarity grows and the person recognizes how much they do not know → a return to calibrated confidence (F). The dip is an expected stage, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse a stage transition with a characteristic's time horizon.** The Disciplined → Proactive transition (FORM.080 §7.1) is a specific event. Before it, the characteristics develop gradually over different time horizons.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|-------------------------------|----------|
| Clarity | superset of CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | new |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | new |
| Production capacity | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | new |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | new |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (work environment context) | existing |
| Stress resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (context for stability of rhythm) | existing |

The links indicate correlation and provide a basis for calibration. They do not make the 093 indices equivalent to the RCS views.

**Conclusion:** Four characteristics (agency, composure, resourcefulness, and stress resilience) already exist in the pack as cybernetic or volitional characteristics. The four new ones (clarity, regularity, production capacity, and productivity) are specific to how LR assesses the profile.

### 4.2 Where each characteristic lives in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calc engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calc engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calc engine, from M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calc engine, 12-week rolling window |
| Production capacity | `Memory.Derived.graduate_profile.production_capacity_idx` | Calc engine, from work product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calc engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | The Profiler writes a technical indicator based on active days. There is no confirmed source of observations about mobilization yet (§5.2, card 7). |
| Stress resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | The Profiler leaves this field blank. There is no source of recovery time observations yet (§5.2, card 8). |

> **Boundary:** definitions and scales (this document) = **Persona** (writer: methodologist). Index values for a specific person = **Memory.Derived** (writer: platform). See distinction HD #27.

---

## 5. Measurement formulas (A2)

> **CSLC principle (FPF A.18).** Each formula includes **C**haracteristic (name) + **S**cale (type) + **L**evels (rubrics from 1 to 5) + **C**oordinates (anchors). Each baseline formula specifies the data sources, smoothing window, and rule for converting the result to an index.

### 5.1 General principles

**Two-layer architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automated layer** (continuous, updated daily from events): Activity Hub, WakaTime, Git, and AI chats.
- **Self-report layer** (periodic, every 2–4 weeks): bot surveys, including self-ratings for clarity and agency. Observation sources for resourcefulness and stress resilience are described separately (§5.2, cards 7 and 8).

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# Invariant:
auto_weight + self_weight == 1.0
```
- At stages 1–2, `self_weight ≈ 0.7` and `auto_weight ≈ 0.3` because little automated data is available.
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3` because enough artifacts are available.
- The draft keeps `self_weight ≥ 0.5` for productivity. The weights for resourcefulness and stress resilience remain open until the sources are verified (§5.2, cards 7 and 8).

**Baseline window:** a rolling average of 4–8 weeks for composure and productivity, 12 weeks for regularity and production capacity, and four weeks for the rest. See PD.FORM.088 §2.1: current value ≠ baseline.

### 5.2 Formulas by characteristic

#### 1. Clarity (clarity_idx)

**Scale:** ordinal, 1–5.

**Rubrics (CSLC Levels):**

| Idx | Operational baseline indicators (4+ weeks) |
|-----|--------------------------------------------|
| 1 | Uses everyday narratives. Does not distinguish system from process or role from role performer. Is unaware of their assumptions. |
| 2 | Applies 2–3 basic distinctions (D.139, D.140, D.141) in familiar tasks. Starts to notice their assumptions. |
| 3 | Applies 5–7 distinctions in new contexts. States the “why” for a project. Notices contradictions in their assumptions. |
| 4 | Asks four questions (why, what, when, how) in both directions for significant tasks. Applies distinctions automatically. |
| 5 | Creates and justifies new distinctions with a distinction, a test, and an example. Teaches others how to perform systems analysis. |

**Automated composite:**
- Share of work product contexts that explicitly state the “why,” system of interest, or roles, out of all work products for the period.
- Use of distinctions in captures, fleeting notes, and posts (NLP classifier based on a list of 60 or more key D.* / FPF.* labels).
- Quality of systems analyses in work product contexts, calibrated against the `cp.int` rubric. Use `bh.awr` as a behavioral proxy, not as a ready-made clarity index.

**Self-report composite:** three questions in the periodic survey:
- “Describe your last important task in terms of roles, boundaries, and the system's promise.” (Score the structure of the response on a 1–5 rubric.)
- “What assumption did you revise in the past month?”
- “What four questions do you ask before starting a new project?”

**Activity Hub sources (events):**
- `learning.domain_event`, types `wp_context_created` and `wp_context_closed`: payload records whether the “why” and “system of interest” sections are present.
- `learning.domain_event`, type `capture_created`: language analysis.
- `learning.domain_event`, type `survey_response`: self-report.

#### 2. Agency (agency_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.agt` rubrics in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Do not treat them as exact substitutes for `agency_idx`.

**What the Profiler calculates now.** The current Profiler computes an activity and regularity index from slot regularity, activity, learning, responses to notifications, and tenure. It writes 1 if there is no data. This calculation is separate from the measurement of agency (PD.FORM.089 §13.1.2). The `wp_created` event records the creation of a work product. It does not yet have a confirmed indicator of who made the decision.

**Proposed automated composite:**
- Share of work products the person decided to create on their own. The calculation requires evidence of who made the decision. Until an agreed source exists, the indicator is “no data.”
- Share of sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a dissatisfaction in a note to starting a work product for it (timely action).

**Self-report composite:** one or two questions in the periodic survey, plus analysis of the bot's FSM state (whether the person responds to a nudge or initiates a conversation).

**Activity Hub sources:**
- `wp_created` records that someone created a work product. The event contract needs a “who decided” indicator that distinguishes three cases: the person decided on their own, accepted the agent's proposal, or revised the agent's proposal. The profile data contract v0.4 describes how to store evidence. The owner of the related work defines the authorship event schema.
- `session_start` with entry_point.
- `notification_responded` (candidate source; the link to `bh.agn` needs calibration).

#### 3. Composure (composure_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.rhy`/`cp.skl` rubrics in PD.FORM.089 §4 without letting them replace the separate composure characteristic. In the transition profile, the automated layer carries more weight than self-report.

**Target model (hypothesis, 17 November 2026):** the PD.FORM.145 composure scale uses levels 0–5 in each window from a slot to a year. The composite below is a draft pending calibration. Under the target model, hours per week measure regularity, not composure (card 4). Day opening and closing signals provide context, not level anchors. The self-report question about planning around one's state belongs to productive state (PD.FORM.038).

**What the Profiler calculates now (checked on 21 December 2026):** `activity-hub/dt_calc.py` calculates the indicator from days with practice, not from hours or day openings. The list below therefore describes a proposed composite, not the live calculation. The current calculation uses the same input signal as regularity and does not measure composure as defined by the target model.

**Proposed automated composite:**
- WakaTime + LMS events: hours per week spent on Self-Development Methods (`marathon_step`, `training_attempt`, focus sessions).
- Regularity of day planning: share of days with an opening (`day_open`) and closing (`day_close`).
- Recovery after a disruption: time from `streak_broken` until the rhythm resumes (median of the last three disruptions).

**Self-report composite:** two questions in the periodic survey (use of stop moments and planning around one's state).

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed`: hours spent using the methods.
- `day_open`, `day_close`: day opening and closing. The slot time record is separate (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the person has mastered their IT setup).

#### 4. Regularity (regularity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Chaotic pattern. Bursts of activity lasting up to a week, followed by long periods of inactivity. |
| 2 | Bursts of activity lasting 2–4 weeks, followed by a 2–3 week lapse. Tries to recover. |
| 3 | Stable pattern of ≥6 hours per week for at least eight of 12 weeks. A lapse lasts 1–1.5 weeks, and a nudge prompts recovery. |
| 4 | ≥10 hours per week in 11 of 12 weeks. A lapse lasts no longer than one week. Adapts to context (vacation or illness) while maintaining the minimum. |
| 5 | ≥10 hours per week in all 12 weeks, plus four weeks of autonomy. Adapts to any context without losing progress. |

**Discrepancy (21 November 2026).** “Four weeks of autonomy” in index 5 and the former “four-week autonomy” component below indicate agency and do not count toward regularity. Only development hours count (card 4, §3.2). The rubric stays until the scale specification replaces it. The code does not use it: the Profiler uses the share of active days.

**Automated composite (dominant; narrowed by decision P2 in `PD.FORM.089 §13.3` on 13 September; an independent check clarified the basis on 14 September).** Regularity and composure (#3) shared some input signals. The code checked on 21 December 2026 shows that composure uses days with practice. It therefore reproduces regularity rather than merely using a different window for hours. The narrower design keeps elements outside the composure definition:
- Stability of rhythm over 12 weeks: a proposed indicator based on hours spent using methods and `slot_regularity`, checked against `bh.sys`/`bh.stb` in FORM.089 §12. The live composure calculation does not use this signal. It uses days with practice, which reproduces regularity. The target model in PD.FORM.145 assesses composure by how well a person keeps the chosen focus in windows from a slot to a year.
- The former “four-week autonomy” rubric now belongs to agency (§5.2, card 2). Observing autonomy requires an agreed “who decided” indicator. The creation of a work product alone does not establish autonomy.

**Self-report composite:** one question in the periodic survey about how the person adapted their rhythm to the previous month's circumstances.

**Activity Hub sources:** the design uses hours spent applying methods and planning data. The current composure calculation uses days with practice. A different aggregation window alone does not distinguish the two characteristics under the PD.FORM.145 target model.

**DDL dependency:** the 12-week window needs a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` covers part of this requirement (see §5.5).

**What this change does not affect:** the `≥4` threshold and the gate calculation for the 4→5 transition (§5.4). Decision P2 redefines regularity and its signals, not the transition thresholds or formula.

#### 5. Production capacity (production_capacity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Produces no artifacts, or one low-quality artifact per quarter. Opens work products but does not finish them. |
| 2 | Produces one work product per month at minimum quality. The artifacts are rough and lack peer review. |
| 3 | Produces two work products per month. Starts a pack (≥3 formalizations). Finishes artifacts, but the quality needs improvement. |
| 4 | Consistently produces three or more work products per month. Has a pack with ≥10 entities. At least one artifact passes an external check or is reused in a personal project. Passing it on to others can serve as alternative supporting evidence but is not required. |
| 5 | Produces three or more work products per month, has a peer-reviewed pack, runs IWE autonomously (four architectural views), and completes ≥1 project with an external result. |

**Automated composite (dominant):**
- Work product closure rate: `wp_closed` events per month (median over three months).
- Pack metrics: number of formalizations (pack repository commits and lint status).
- IWE maturity: artifact from `audit-installation` runs (inventory, MCP, and ritual components).
- Git activity in the System Development (DS) repository: commit quality (sample check once a quarter).

**Self-report composite:** two questions in the periodic survey: Which artifact did you finish? Where did someone verify it, or where did you reuse it? Ask about passing it on separately as a supporting indicator. Its absence does not lower the required metric.

**Activity Hub sources:**
- `wp_created`, `wp_closed`: work product creation and closure events. Check the event names for pausing and archiving against the source before using them in the calculation.
- `pack_entity_created`, `pack_entity_peer_reviewed`: pack metrics (proposed events that do not exist yet).
- `audit_installation_completed`: IWE maturity.

**Dependency:** the system does not yet write `pack_entity_*` events. Calc engine v2 needs these event types.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|--------------------------------------------|
| 1 | Schedules difficult tasks at any time and does not manage their state. Often pushes through when exhausted. |
| 2 | Notices the link between state and work. Occasionally moves difficult tasks to the golden hour. |
| 3 | Applies the golden-hour rule deliberately. Uses their state to decide whether to tackle important or urgent work. |
| 4 | Consistently reserves the golden hour for complex work products. Postpones work rather than working while exhausted. |
| 5 | Plans the day's workload around their state. The day plan accounts for expected energy. |

**Discrepancy (21 November 2026).** The rubric measures productive state management (matching the task to the person's state), not value per unit of time as defined on card 6. For how to measure productivity for the two carriers, see §3.2, card 6. The rubric stays until the scale specification replaces it. The code does not use this rubric: the Profiler uses the share of days with Day Open.

**Automated composite:**
- Overlap between demanding work products (`wp_class = problem-framing` / `open-loop`) and golden-hour windows (DayPlan markers).
- Share of productive days (FORM.038 §3) from self-ratings in Day Open.

**Self-report composite (dominant, 0.6):** two questions in the periodic survey plus a daily mood check in Day Open.

**Activity Hub sources:**
- `wp_started_at` overlapping `golden_hour_window` from day-rhythm-config.
- `day_open_self_rating`: productive state for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Measure and scale.** Resource mobilization on the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18), from 1 to 5. The old rubrics and questions about time, money, mentors, communities, and tools described availability and access. The supporting target remains ≥3. The owners of the related work maintain the observation labeling procedure and calibration.

**What the Profiler calculates now (checked on 22 December 2026).** The Profiler writes a separate technical indicator based on WakaTime activity days. No evidence yet confirms that it measures the capability to mobilize resources. PD.FORM.089 §13.2 describes the status of the mobilization observation source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1506).

**Proposed evidence collection.** Examine cases where someone lacks a resource: what was missing, what the person decided, which resource they used or reallocated, and when. Test evidence collection, labeling criteria, and use in self-assessment in a trial.

#### 8. Stress resilience (stress_resilience_idx) — supporting

**Measure and scale.** Recovery time after an emotional disruption on the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18), from 1 to 5. The GAD-7 anxiety questionnaire provides an accompanying indicator. Stop moments show use of a method. Returning to a rhythm after a break indicates work capacity and composure (§3.2, card 8).

**What the Profiler calculates now (checked on 22 December 2026).** The Profiler leaves the stress resilience field blank (PD.FORM.089 §13.2). The former survey and automated weights belonged to a proposed measure that has no confirmed source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1516).

**Proposed evidence collection.** The trial needs observations of emotional disruptions and the time it takes to return to a working equilibrium. Test source reliability and the labeling procedure separately (§10, item 5).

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
    gate_profile_confidence: low | medium | high,       # only the 5 required characteristics; low if N<2 in any gate dimension
    supporting_profile_confidence: low | medium | high  # only the 3 supporting characteristics; diagnostic, does not block the gate
}
```

Calculate confidence separately for the required and supporting profiles. A lack of evidence for productivity, resourcefulness, or stress resilience cannot lower `gate_profile_confidence` and silently block stage 5.

The Calc engine computes the profile weekly (Sunday at 11 p.m. Moscow time) from:
- `learning.domain_event` (Activity Hub)
- `learning.weekly_hypothesis` (new table, see §5.5)
- `learning.daily_plan` (new table, see §5.5)
- Self-report survey responses (`survey_response` events)

For the gate, the profile stays current for eight days after `computed_at`. The extra day accommodates a delay in the weekly calculation but prevents indefinite reuse of an old profile. An older value gives `indeterminate` and requires a new calculation.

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
)  # deprecated boolean alias; the normative interface is the tri-state status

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

The diagnostic report displays `supporting_profile_ok` and `supporting_profile_confidence`. They affect recommendations but do not contribute to `transition_profile_ready`. `metric_gate_status` distinguishes a threshold failure from an inability to assess the profile. A missing profile, a `NULL` or invalid required metric, confidence outside `medium|high`, or a stale calculation gives `indeterminate`, not a pass. `real_change_gate_status` also has three states: missing evidence or collection still pending (`not_started`/`in_progress`) gives `indeterminate`; explicit rejection (`gate_not_passed`) or completed but invalid evidence gives `not_passed`; only completed, valid evidence with a `gate_passed` decision gives `passed`. A known failure in either part takes precedence over uncertainty in the other. When the result is `indeterminate`, the final boolean stays `NULL`. The new `transition_profile_ready` field indicates that the Proactive Learner profile is ready to be used in the stage 5 decision. It does not indicate an actual transition into RR. The earlier name `graduate_ready` remains a deprecated alias until consumers migrate. PD.FORM.089 §5.2 calculates the final stage 5 result by adding the composite RCS gate to this profile.

| Evidence state | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and current | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but scope, confidence, dates, or required text are invalid | `not_passed` |

### 5.5 DDL dependencies (for Calc engine v2.0)

> This section specifies the pack's *data schema requirements*. The migrations belong in the repository for the tracking database (`learning` on Neon) and are a separate task.

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: which value in rcs_profile or graduate_profile the learner plans to improve. It supplies data for calibrating formulas and auditing interventions.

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
    actual_idx_delta SMALLINT,               -- actual change (filled in at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** supports pilot validation of the lever matrix (§6): does intervening with lever L increase characteristic C after N weeks?

#### `learning.daily_plan`

Stores the Day Open plan and its execution at Day Close. It supplies data for measuring regularity and productivity.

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
    self_rating_outcome SMALLINT,            -- 1-5: quality of the result in the evening
    golden_hour_used BOOLEAN,                -- whether the golden hour was used for demanding tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** provides input for composure, regularity, and productivity. Some data is already available in `learning.domain_event`. The table aggregates it to speed up baseline calculation.

> Implementation is a separate task: migrations in `DS-IT-systems/learning-db` or an event-gateway projection. It does not block the lever matrix in §6, but the formulas in §5.2, items 4 (regularity) and 6 (productivity), need it.

---

## 6. Lever matrix (A3)

> **Principle.** A lever affects different characteristics to different degrees. The matrix records **hypothesized relationships** that need validation. Influence: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

### 6.1 Lever × characteristic matrix

| Lever \ Characteristic | Clarity | Agency | Composure | Regularity | Production capacity | Productivity | Resourcefulness | Stress resilience |
|------------------------|---------|--------|-----------|------------|---------------------|--------------|-----------------|-------------------|
| **W** Worldview (FORM.080 §3, CAT.001 memes) | 🟢 | 🟢 | ⚪ | ⚪ | 🟡 | ⚪ | ⚪ | 🟡 |
| **M1** Composure (methods, FORM.034) | ⚪ | ⚪ | 🟢 | 🟢 | 🟡 | 🟢 | ⚪ | 🟢 |
| **M2** IWE/ORZ (exocortex) | ⚪ | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 | 🟡 | ⚪ |
| **M3** Professional methods | ⚪ | ⚪ | ⚪ | ⚪ | 🟡 | 🟡 | ⚪ | ⚪ |
| **M4** Systems thinking | 🟢 | 🟡 | ⚪ | ⚪ | 🟢 | 🟢 | ⚪ | 🟡 |
| **External resources** (budget, environment, agents) | ⚪ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 |

### 6.2 Reading the matrix (for the Tailor)

**Bottleneck in characteristic C → select a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (pack formalizations) | M1 (composure methods do not help here) |
| Agency | W (“world as a system, self as an actor” phase) | M2 (environment that supports initiation), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected time budget) | W, M4 |
| Regularity | M1 + resources (protect the time budget and shape the environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Production capacity | M2 (IWE pipeline) + M4 (quality of analysis) | M1 (following through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (fit between method and task) | M2, resources | W |
| Resourcefulness | external resources (RR or Partnership Development programs) | M1 (slot protection), M2 (agents) | W, M4 |
| Stress resilience | M1 (stop moments and routine, FORM.024) | W (roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention anti-patterns

| Anti-pattern | Description | Symptom |
|--------------|-------------|---------|
| **“Target the characteristic directly”** | Make “improve composure” a goal in itself and provide motivational texts. | The learner consumes content but does not change behavior (PD.FAIL.055, Knowledge Without Compilation). |
| **“Use the wrong lever”** | Try to improve clarity by assigning more M1 methods for composure. | Hours increase, clarity stays the same: use W+M4. |
| **“Do everything first”** | Intervene with five levers at once. | Focus disperses, and no characteristic reaches the baseline. |
| **“Move to advanced work without M1”** | Assign M4 (systems thinking) when M1 is weak. | The learner performs systems analyses occasionally but does not make them part of practice. |

### 6.4 Hypotheses for validation

> Under FPF C.28 CausalUse-CAL, H1–H5 each use rung-2 (interventional) wording. The **initial evidence** is `observationalAssociation` (rung 1), based on observations in the pilot cohort. The table states what this evidence does and does not support to prevent use collapse.

| Hypothesis (rung-2 formulation) | Rung-1 reformulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. Exposure to learning track W increases clarity after 4–8 weeks. | `exposure_W` in weekly_hypothesis **correlates** with a change in `clarity_idx` after 4–8 weeks. | observationalAssociation | plan an experiment | make a causal promise about the result |
| H2. Exposure to learning track M1 increases composure and regularity. | The time from `exposure_M1` to a change in `composure_idx`/`regularity_idx` **differs statistically**. | observationalAssociation | plan an A/B test; calibrate expectations | automatically recommend an intervention with a deadline for results |
| H3. M2 does not increase production capacity without enough exposure to M1. | Groups defined by a preregistered dose of `exposure_M1` differ in the change in `production_capacity_idx` after `exposure_M2`. | observationalAssociation | design an intervention test | treat learning exposure as an RCS baseline |
| H4. Stress resilience relates to exposure to M1 + W and to resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | calibrate the matrix in §6.1 | make a causal recommendation without interventional evidence |
| H5. The effect of W may be nonlinear. | The change in `clarity_idx` differs across preregistered `exposure_W` ranges. | observationalAssociation | look for a threshold to test later | use `W=3` as an RCS field or a causal trigger |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** Report the rung with every result. “H1 is confirmed” is acceptable only if the evidence matches the rung of the claim.
2. **Do not collapse evidence types.** Observational data ≠ interventional data. Moving to rung 2 requires an A/B experiment or an identifiable estimate (for example, using the front-door criterion). Until then, the result stays at rung 1.
3. **Do not collapse uses.** A result that calibrates the matrix in §6.1 does not automatically become a Tailor recommendation. Interventional evidence is the trigger for expanding its use.
4. **Preregistration.** Record the hypothesis, metric, sample, and observation period before validation. Post hoc analysis does not move a result from rung 1 to rung 2.

### 6.5 State-of-the-art methods that can implement the levers

> **Status: rung-1 candidates, pending calibration.** A personal guide may suggest a candidate (“try method M as a way to apply lever L”). It may not make a causal promise (“M will improve characteristic C”).

| Characteristic below target | Lever (§§6.1–6.2) | Candidate state-of-the-art methods (rung 1) |
|---|---|---|
| Clarity | W + M4 | Systems analysis of the situation (assemble a system description and a model stack); work with memes (PD.CAT.001). |
| Agency | W | The “world as a system, self as an actor” phase (FORM.080 §3); distinguish the role from the role performer (FORM.031). |
| Composure | M1 | Composure methods (FORM.034); stop moments and routine (FORM.024). |
| Regularity | M1 + resources | Implementation intentions (Gollwitzer, d=0.65); WOOP / mental contrasting (Oettingen); use an event rather than a time as a cue for action (Einstein & McDaniel, prospective memory); precommitment with an external witness (Ariely & Wertenbroch 2002); temptation bundling (Milkman); the “motivation × ability × prompt” model (Fogg); link actions to environmental cues (Wood); self-forgiveness after a lapse (Wohl 2010). Counter-memes: SA.CAT.001 M-123–M-127, with P-051 as the umbrella reference. **Anti-method:** “willpower / ego depletion.” A preregistered replication found no effect (Hagger et al. 2016). |
| Production capacity | M2 + M4 | The IWE ORZ pipeline; the decomposition cascade (VDV); deliberate practice of a domain skill. See FORM.105 §10, family D. |
| Productivity | M1 + M4 | Golden hour (FORM.038); match the method to the task. |
| Resourcefulness | external resources | RR or Partnership Development programs; slot protection (M1). |
| Stress resilience | M1 + W | Stop moments and routine (FORM.024); use roles to gain distance (FORM.031). |

**Separate item: response to a lapse (not a growth characteristic).** The “lapse/attribution” nodes describe how a person explains a lapse to themselves, not how a capability grows. In the standards registry (FORM.105 §10), this is the “response to a lapse” entry in family A. “Missing once ≠ a lapse” and self-forgiveness (Wohl 2010) help a person recover after a missed session. They are not methods for improving a characteristic.

**Boundary of practice.** A plateau in regular practice without deliberate work is the PD.FAIL.079 anti-pattern, Practice Without Deliberate Work. Practice stays stable but results do not change for years. Work on a specific weakness and use immediate feedback. For the limits of applicability, see Macnamara 2014: about 12% of the variance in performance.

---

## 7. Proactive Learner profile gate: two criteria (A4)

> **Two conditions are required:** the metric gate for five characteristics and confirmed real-world change. These are the two PD.FORM.093 checks in the full gate for the 4→5 transition (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): metric profile meets the baseline targets

All five required characteristics (clarity, agency, composure, regularity, and production capacity) have a baseline ≥4. `gate_profile_confidence`, calculated only from those five characteristics, must be at least medium. If `gate_profile_confidence=low`, the result is indeterminate: the gate does not pass until the required dimensions have enough evidence. The three supporting characteristics (productivity, resourcefulness, and stress resilience) and their separate `supporting_profile_confidence` appear alongside the gate but do not block it. Their target baseline is ≥3.

See §5.4 for the composition rule. This gate checks **observable characteristics of the Proactive Learner profile**. It does not replace the composite `bh + cp` RCS gate from PD.FORM.089.

**Link to the dual FORM.089 RCS gate:** RCS combines the `bh` behavioral signal with `cp` confirmation of potential. Gate 093 checks observable properties of the person. These checks complement one another and all contribute to the full 4→5 transition decision. None replaces another.

### 7.2 Condition (2): a real-world change the person made

**Requirement.** The stage 5 candidate presents ≥1 example of **a real-world change they made at scope level 2 or higher** (PD.FORM.090; minimum: Inner Circle) in the past three months. The change must be:
- **Concrete** (an artifact, an event, or a change in another person's behavior, not an intention).
- **Brought about by the person** (not inherited or handed to them).
- **Verifiable** (the person can point to a witness or an artifact in the physical world).

**Scope boundary (PD.FORM.090):**
- Level 1 (Self): a change in daily routine, a method the person has mastered, or a habit they have restored. This is still important evidence of development, but it does not satisfy the 4→5 gate on its own.
- Level 2 (Inner Circle): the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples include passing on a method, agreeing on a new way to interact, or resolving a long-running conflict by analyzing roles. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on the culture remain strong supporting indicators, not separate requirements (PD.FORM.003 §3). Changes at levels 3–6 also meet the scope condition.

**Diagnostician procedure (≤3 questions):**

**Q1 (trigger).** “Tell me about one *real* change you made in the past three months that affected at least one other person. Tell me what you did, not what you decided you would do. What was it like before, what changed, whom did it affect, and who or what artifact can confirm it?”

Listen for specifics such as dates, artifacts, and names. Note if the account is vague.

**Q2 (follow-up).** “What exactly did you do? What action or practice produced that result? Could you apply it with other people, or did it only work in this case?”

Listen for evidence of a method the person has mastered and can repeat, rather than a lucky one-off.

**Q3 (validation, optional if Q1 and Q2 leave doubt).** “Which of the people affected would confirm that this change happened? What would they say if we asked?”

Listen for a real witness. Note if the person cannot answer Q3.

**Diagnostician decision:** before rating confidence, check two required indicators: `scope_level` is an integer from 2 to 6, and the change took place in the past three months. If either condition fails, the gate does not pass, regardless of the quality of the account.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specifics in Q1 + repeatability in Q2 + witness in Q3 | gate (2) passes ✅ |
| **medium** | Specifics in Q1 + repeatability in Q2 (Q3 is not asked or gives weak evidence) | gate (2) passes ✅ (minimum) |
| **low** | Q1 is vague, scope is only Self, the change is older than three months, or Q2 indicates a one-off | gate (2) **does not pass**; the Diagnostician does not confirm stage 5. Historical `attained_stage` stays at 4 or above, while `current_stage` uses fresh RCS data and can be lower. |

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

Until the dialogue ends, the record is either absent or has `collection_status ∈ {not_started, in_progress}` and no final decision. This means evidence collection is incomplete (`indeterminate`), not that the result is negative. When `collection_status = completed`, the Diagnostician must record one of the two explicit decisions. Rejected or invalid completed evidence gives `not_passed`.

### 7.3 Link to the three indicators in FORM.080 §7.1

FORM.080 §7.1 already defines three indicators of a shift in worldview: “the world is a system,” agency, and role awareness. Condition (2) **does not duplicate** them. It *checks in practice* that these indicators produced **a change in the physical world** rather than remaining at the level of knowledge.

| FORM.080 §7.1 indicator | 093 gate (1) checks it through | 093 gate (2) checks it through |
|-------------------------|--------------------------------|--------------------------------|
| “The world is a system” | clarity_idx ≥ 4 | Q1: can the person explain the change in system terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld`/`cp.agt` separately | Q2: is the method repeatable, suggesting the person produced the change deliberately? |
| Role awareness | clarity_idx (four questions in both directions) | Q3: is there a witness among the people affected, showing that the change goes beyond level 1? |

Without condition (2), a person can give the “right” answers for gate (1) without making a real change. Condition (2) detects that gap.

---

## 8. How platform roles use the catalog

### 8.1 Diagnostician (MIM.R.009)

**Input:** a request to assess readiness for the 4→5 transition and describe the person's readiness for RR.

**Procedure:**
1. Read `Memory.Derived.graduate_profile` (the current profile of eight characteristics).
2. Apply `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the dialogue in §7.2 (≤3 questions), track `collection_status`, and set `real_change_evidence.confidence`. Do not reuse confirmation older than three months. Completed, stale evidence gets `real_change_gate_status = not_passed`. Then start a new collection with `in_progress` status.
4. If `metric_gate_status = not_passed`, skip the §7.2 questions and report the bottleneck characteristic. If the result is `indeterminate`, do not assign a bottleneck based on incomplete data. Request more evidence or a new calculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if known. `supporting_profile_ok` is “no data” if at least one of the three values is missing or invalid, as in §5.4. The supporting profile does not count toward the transition gate. This was clarified on 21 November 2026 following the pilot's decision on 20 November 2026, item 16. PD.FORM.089 §5.2 calculates the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** the profile from §8.1 and the bottleneck.

**Procedure:**
1. Use the bottleneck characteristic to select a lever from §6.2.
2. State the quarterly goal in terms of the lever: “raise the `cp.rhy` baseline from 3 to 4,” not “improve composure.”
3. Use the narrative arc (role prefixes and the worldview arc in FORM.080) to explain why.

### 8.3 Tailor (MIM.SOP.001)

**Input:** the lever from the Navigator, the profile, and available user channels.

**Procedure:**
1. Select content for the lever, not the characteristic. See the anti-pattern in §6.3.
2. Choose the channel (bot, VS Code, or Claude Code) based on `cp.auto` in FORM.089 and the user's explicit choice. `cp.iwe`/`cp.exo` influence content but do not select a channel on their own.
3. Set the pace from explicit user preferences, available time, and recent execution data. Do not infer it from an indicator that does not exist in FORM.089.

### 8.4 Orchestrator

**Input:** profile + WeekPlan + DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. A sharp deviation calls for a protective response: recovery, not more workload.
2. Write `weekly_hypothesis` (§5.5) with the lever for the week and the expected increase.
3. At Week Close, write `actual_idx_delta` to calibrate the lever matrix in §6.

---

## 9. Related documents

| Document | Link |
|----------|------|
| **PD.FORM.003** | Program boundary: stage 4 = basic completion of LR; stage 5 = advanced completion of LR + readiness for RR. The start of RR is recorded separately. |
| **PD.FORM.001** | Two objects of development (worldview × mastery): the framework for the lever matrix in §6. |
| **PD.FORM.029** | Characteristic priorities: the split between required and supporting characteristics in §3 follows 029. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It does not contain scales for resourcefulness or stress resilience. Measures in §5.2, items 7 and 8, use PD.CHR.008 and PD.CHR.002 (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix: §7.1 combines the RCS gate with this catalog's two checks. |
| **PD.FORM.087** | Role trajectory and narrative arc (FORM.080 §3): link to real-world change at scope level ≥2. |
| **PD.FORM.088** | Four-level model of characteristics (indicator ≠ value ≠ potential): the basis for §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093: 089 covers behavior and potential, while 093 covers observable characteristics and real-world change. |
| **PD.FORM.090** | Scope levels 1–6: §7.2 requires level 2 or above. Level 1 provides evidence but does not open the 4→5 transition. |
| **PD.FORM.091** | Growth map (worldview × caliber): background context. |
| **PD.CHR.001** | Creator characteristic catalog: four of the eight characteristics already appear there, and four are new. |
| **PD.CHR.002** | Emotional stability: an operational manifestation of CHR.K.003, used in §5.2, item 8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers: see §8. |

---

## 10. Open calibration questions

1. **Automated vs. self-report weights.** The 0.3–0.7 range is a hypothesis. Calibration needs a pilot with independently established stages.
2. **Baseline window.** Twelve weeks for regularity may be too long for frequent adjustments by the Tailor. An alternative is a four-week baseline plus a 12-week trend.
3. **Sample size N for confidence.** When any of the five required dimensions has fewer than two artifacts, `gate_profile_confidence` is low and the gate stays closed until more evidence is available. Use the pilot to calibrate the threshold N and determine which kinds of artifacts provide enough evidence. Low confidence in a supporting dimension appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable is the person's report that someone affected can verify the change? Can the system ask a witness to confirm asynchronously through the bot? The ethics of this remain an open question.
5. **Recovery evidence.** Test how reliably the trial can record an emotional disruption and the return to a working equilibrium. Assess observation coverage and the need for additional sensors separately.
6. **Productivity vs. production capacity.** Is the distinction clear enough? Tests in the pilot determine whether #6 needs to remain separate or can be represented by #5 plus resourcefulness.
7. **Relationship to the FORM.029 ranking.** FORM.029 ranks balance fifth, but this catalog does not list it separately. Does balance need to be the ninth characteristic, or does the overall profile cover it (FORM.029 §2, row 5)?
8. **Gate strictness for the target cohort.** Condition (1), `5×≥4`, is not yet calibrated against the expected share of learners who reach stage 5. In the pilot, what share passes the gate after 12 weeks of autonomy? Analyze the three supporting thresholds of `≥3` separately. They can become blocking only after evidence and a separate decision, not by silently adding them to the formula.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt`/`bh.agn` (FORM.089).** These measure different things. RCS assesses a behavioral signal and agency potential. `agency_idx` assesses how consistently agency appears in the transition profile. Check whether they diverge at stages 3–4 in the pilot. If correlation exceeds 0.95 over 12 weeks, the field may be redundant. If they diverge, both measures are justified.
10. **Consumer migration.** The Calc engine and the stage assessor still use a single confidence value, the old `graduate_ready` field, and a different gate composition. The migration must add `collection_status`, tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The boolean compatibility alias must not turn `indeterminate` into `false`. Until a separate migration and regression check confirm fail-closed behavior, v1.1 remains a specification, not a claim that automated admission works.

---

## 11. Revision

**Criterion for revision (FPF SoTA):** the document moves to `formed` after pilot validation against at least three 4→5 transitions with independently established reference stages. Until then, it remains `hypothesis` / `draft`.

---

*Current version: v1.4 (draft). Calibration is planned for the pilot.*

*On 16 July 2026, the pilot accepted §6.5 without changes. The candidates retain their rung status until calibration.*

*Updated on 25 August 2026 — v1.1: aligned the LR→RR boundary and gate composition with PD.FORM.003/.080/.089. Separated the supporting characteristics from the blocking gate.*

*Updated on 22 December 2026 — v1.4: aligned the descriptions of resourcefulness and stress resilience with the accepted measures and the status of the observation sources.*

