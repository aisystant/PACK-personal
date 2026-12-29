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
summary: 'Catalog of 8 characteristics in the Proactive Learner profile: 5 required
  and 3 supporting. FORM.093 defines two checks in the full stage 5 gate: a metric
  profile and a recent real-world change at scope level ≥2. FORM.089 defines the third
  check, the dual RCS gate (bh + cp). Stage 5 can mark advanced completion of Personal
  Development (LR) and readiness for Work Development (RR), but it does not mean that
  Work Development has started.'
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

**Problem.** The current PD.FORM.003 §5 defines the boundary between the programs: stage 4 marks basic completion of Personal Development (LR), while stage 5 can mark advanced completion of LR and readiness for Work Development (RR). The transition from stage 4 to 5 needs a reproducible profile. The Diagnostician (MIM.R.009) and the Navigator (MIM.R.007) need to know (a) *what exactly* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics block the transition and which only provide context. The actual start of RR is a separate event.

**Solution.** The catalog defines 8 characteristics with operational formulas and two FORM.093 checks: the metric profile and the real-world change. Together with the dual RCS gate, they form the full three-part gate in PD.FORM.089 §5.2. A specific RR program checks its requirements for operational work in an AI environment separately at enrollment. These requirements do not add a hidden fourth condition to the gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the transition from stage 4 to 5. The Diagnostician compares the target with the actual baseline when assessing readiness for stage 5 and RR. A human mentor awards stage 5.
2. **Routing interventions for the Tailor.** If a characteristic in the Proactive Learner profile falls below target, the lever matrix (§6) shows which FORM.094 learning track to use (W / M1 / M2 / M4 / resources). These labels are not fields in the current RCS.
3. **Measurement architecture.** §5 specifies which Activity Hub events and self-report surveys supply the values. These values feed the Calc engine.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two different views of the same measurement system. PD.FORM.089 §5.2 defines how they fit together. See §2.

---

## 2. Key Distinction: Characteristic ≠ Lever

> **HD candidate for `.claude/rules/distinctions.md`.** Without this distinction, the measurement architecture puts “composure” (an observable property) and “M1 self-development methods” (a learning track used for intervention) in the same table as if they were the same kind of thing. This violates FPF Object ≠ Description ≠ Carrier and causes two problems: (a) the Tailor receives a recommendation to “improve composure” but does not know *what to use*; (b) a change in the amount of training is mistaken for an increase in `bh.*` or `cp.*`.

| View | What it is | Example | Where it lives in Memory |
|------|------------|---------|--------------------------|
| **Proactive Learner profile characteristic** | Observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (field name retained for compatibility) |
| **Lever** | Intervention mechanism (program input) | Worldview (W), self-development methods (M1), IWE (M2), systems thinking (M4), external resources | The development plan and the Tailor's assignments, not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes to the code or runtime change the behavior. But we measure *behavior* and intervene in the *code and runtime*.

**Test:** “Can you observe it *directly* in the person through observation, dialogue, or an artifact?” Yes → characteristic. “Is it a method, tool, or belief *through which* something changes?” Yes → lever.

**Antipattern: conflating characteristics and levers.**
- ❌ “Improve composure through composure” (lever ≡ characteristic, a tautology).
- ❌ “Include M4 in the Proactive Learner profile catalog” (M4 is a lever. The output is the *ability to conduct systems analyses*, not “M4 itself”).
- ✅ “Improve the Proactive Learner profile characteristic ‘production capacity’ through lever M1 (composure as a method) and lever M4 (systems analysis).”

**Relationship to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to the measurement of a person. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how it is described). The data source is the *Carrier* (where it is stored). A lever is an *Object* of a different class (a mechanism), not a *Description* of the characteristic.

---

## 3. Catalog of 8 Characteristics (A1)

### 3.1 Summary Table

| # | Characteristic | Category | Target baseline for 4→5 | Relationship to PD.CHR.001 | Related FORM.089 RCS signals (do not replace the index) |
|---|----------------|----------|--------------------------|----------------------------|--------------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | new (broader than CHR.K.002, intellectual development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional characteristics) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | new (hours and stability of rhythm) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Production capacity** | gate | ≥4 | new | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | new (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (work environment context) |
| 8 | **Stress resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (context for stability of rhythm) |

**Categories:**

- **gate (5 characteristics: 1–5)** — each requires a baseline ≥4 for the transition from stage 4 to 5. The transition also requires the RCS gate in PD.FORM.089 §5.2 and the real-world change condition (§7.2).
- **supporting (3 characteristics: 6–8)** — the target baseline is ≥3, but these characteristics do not block confirmation of stage 5. A low score calls for an individual plan in the advanced LR trajectory or in RR, not an automatic return to stage 4.

**Why these 5 characteristics are required.** The transition to Proactive Learner tests two objects of development (worldview × mastery, FORM.001 §5.1). The five gate characteristics are observable manifestations of those two objects:
- Clarity manifests a mature worldview and systems thinking (`cp.wld` + `cp.int`).
- Agency manifests a sustained ability to act on one's own initiative, linked to `bh.agn` + `cp.agt`.
- Composure and regularity manifest M1 mastery in two ways: maintaining the chosen focus (composure), and putting in the hours while sustaining the rhythm (regularity).
- Production capacity combines M1 + M2 + M4: the graduate follows through until the work yields artifacts.

**Why the other 3 characteristics are supporting.** Productivity, resourcefulness, and stress resilience *help sustain* mastery but do not define it. The LR-to-RR trajectory develops them without making them prerequisites for stage 5. A low score remains visible and leads to a development plan.

### 3.2 Characteristic Cards

#### 1. Clarity (gate)

**Definition.** The ability to see the world as a system: to understand *why*, *what*, *how*, and *when* to learn and act. The point is not to “know the answers,” but to keep all four questions in view, looking both inward and outward. See PD.FORM.080 §8.1.

**What we observe in the graduate:**
- Explains the “why” (mission) and connects it to what matters personally.
- Distinguishes a system of interest from the systems that create it, a role from its performer, and a method from a tool.
- Asks the four questions without prompting when faced with a new task.
- Makes assumptions that can be tested rather than treating them as dogma.

**Relationship to CHR.001:** Clarity encompasses CHR.K.002 “Intellectual Development” (CSLC: everyday thinking → transdisciplinary systems thinking), the `cp.wld`/`cp.int` slices, and the `bh.awr` signal in FORM.089. None of these alone captures clarity. CHR.K.002 concerns *methods of inquiry*, while the RCS slices concern worldview and systems thinking. Clarity brings them together in a **working artifact of thinking**.

**Antipattern:** “Knows systems thinking terminology” ≠ clarity. Clarity means applying distinctions to a real task, not reciting them from memory.

#### 2. Agency (gate)

**Definition.** The ability to bring about change: to initiate action and follow through to a result without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` slice, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What we observe in the graduate:**
- Initiates ≥80% of their actions (FORM.089 §4 `cp.agt`, idx 5).
- Runs several independent projects at the same time.
- Acts under uncertainty without losing momentum.
- Shapes the agenda for their close circle, not just for themselves.

**Relationship to CHR.001:** Direct correspondence with CHR.K.001. **Relationship to FORM.089:** `bh.agn` provides a behavioral signal, and `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures how consistently agency appears in the transition profile. The scales are related but not interchangeable. See §2.

**Mismatch with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency is assessed by the person's share in the decision (PD.FORM.089 §13.1, general rule 1). The Profiler's current `agency_idx` combines activity and regularity. It does not measure agency (§5.2, card 2), because the events do not identify who initiated the action. “Shapes the agenda for their close circle” is a scope indicator (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** How well a person keeps attention and work on a chosen focus and returns to it after a distraction, within a slot or over a day, week, month, quarter, or year. The point is not “I work a lot,” but “I stay with my chosen focus, notice a lapse, and return.” Composure does not assess state management, which belongs to productive state (FORM.038), or hours, which belong to regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What we observe in the graduate:**
- Maintains the quarterly focus reliably (level ≥3 in the quarterly window for two consecutive quarters — PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses stop moments as a skill rather than through conscious effort.
- Returns to the chosen focus within 1 day of a lapse (FORM.080 §7).
- Changes the plan for the period deliberately and records the reason.

**Relationship to CHR.001:** Composure corresponds to CHR.W.005 (volitional characteristics: concentration on the task) and relates to the `cp.rhy`/`cp.skl` slices in FORM.089. RCS measures rhythm and self-development mastery. Here, composure is the stable, observable ability to manage attention. Both measures need to show maturity at the transition gate, but their scores do not substitute for each other.

**Note on the two meanings.** The pack uses “composure” in two senses: (a) the set of M1 methods (FORM.080 §3.1), assessed through `cp.rhy`/`cp.skl`: what I *do* to manage attention; (b) the characteristic in this card: the *ability* to manage attention as an observable property. The two can diverge, and the profile needs to show that. Mastering the methods does not guarantee that a person applies them consistently in a difficult situation.

#### 4. Regularity (gate)

**Definition.** The ability to sustain a rhythm of working with methods over time. The criterion is not one productive week, but a stable pattern over 12+ weeks. See FORM.001 §4.1 (“Development Rhythm Without Heroics”) and FORM.003, stages 4–5.

**What we observe in the graduate:**
- Sustains ≥10 hours per week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to travel, illness, or a crisis without losing it.
- Works autonomously for 4 weeks without external assignments (FORM.001 §5.5 C).
- Has no more than 1 lapse per month and recovers within 1 day.

**Relationship to CHR.001:** New, with no direct correspondence. It derives from M1 + M2 in the sense of *stability over time*. The distinction from composure was clarified on 17 November 2026 (PD.FORM.145 §2). Composure means maintaining a chosen focus across windows from a slot to a year. It includes consistently setting aside a slot for something new, regardless of how many hours go into it. Regularity measures hours and the stability of the rhythm over 12+ weeks. The old distinction, “composure = current snapshot (this week); regularity = baseline (4–12 weeks),” no longer applies. The time window does not distinguish the two: composure also uses windows longer than a week.

**Antipattern:** “I do it every day” ≠ regularity if it takes heroic effort. Regularity is a rhythm built into the way the person works and supported by methods and the environment.

**Clarification on 21 November 2026.** The decision on 20 November 2026 counted only development hours toward regularity: study and work that the person marks as practice of a method they are learning, within a development slot. The ≥10 hours per week threshold refers to development hours. Total time spent working in IWE is a separate indicator, “time in IWE.” It appears alongside regularity but is not a characteristic and does not count toward a stage or the graduate gate. The scale specification, independently checked on 20 November 2026, treats “4 weeks of autonomy without external assignments” as an agency indicator, not a regularity measure. Lapses and the number of weeks without a lapse are composure signals. The carrier is the person (PD.FORM.089 §13.1, general rules): parallel agent conversations do not multiply the person's hours.

#### 5. Production Capacity (gate)

**Definition.** The ability to take a task through to an artifact (a work product). The criterion is not starting or thinking about the task, but closing it with a result. FORM.001 §4.6 and §5.5 A: “≥1 project brought to a result” and “a peer-reviewed pack with ≥10 entities.”

**What we observe in the graduate:**
- Sustains ≥3 work products per month (FORM.080 §§7–8).
- Completes peer review of a pack with ≥10 entities.
- Operates IWE autonomously across 4 architectural views: systems, descriptions, roles, and artifacts (FORM.001 §5.5 B).
- Has at least one artifact checked externally or reused in a personal project. Passing something on to others through mentoring, a post, or a talk can serve as alternative supporting evidence, but it is not required by the gate.

**Relationship to CHR.001:** New, with no direct correspondence. It combines M1 + M2 + M4: the composure to follow through (M1), IWE protocols to document the result (M2), and systems analysis to improve the quality of the work (M4). It appears in part at stages 1–3 and is expected behavior at stages 4–5.

**Note.** Do not confuse it with productivity (#6). Production capacity asks *whether the person gets to an artifact at all* (the 0–5 scale ranges from “0 work products per month” to “5+ work products per month consistently”). Productivity asks *how much value the person produces per unit of time* (the density of valuable work within the slot).

**Range (21 November 2026; scale model decided on 17 November 2026).** The scale runs from 0 to 5, with a separate “no data” flag. The rubric below still runs from 1 to 5, and the gate check accepts only integers from 1 to 5. Mapping the 0–5 scale to the gate requires calibration. The carrier is the person: they decide whether the work is ready and accept it. The amount completed with the AI environment is an indicator for the person–AI environment pair, not the person's level. The carrier has a separate field. The decision on 20 November 2026, item 7a, specified that scope is recorded as an integer from 1 to 6.

#### 6. Productivity (supporting)

**Definition.** The amount of valuable work per unit of time. It relates to productive state (FORM.038) and the golden-hour rule: do important work when your state supports it, not just when you have time.

**What we observe in the graduate:**
- Applies the golden-hour rule deliberately (FORM.038 §4.1).
- Uses self-observation to tell when they are working with energy and when they are working through exhaustion.
- Uses the golden hour for complex work products, such as M4 analyses and original artifacts, rather than leaving them for whatever time remains.
- Can ask, “Did I finish today's work to a good standard?” rather than just “Did I finish?”

**Relationship to CHR.001:** New, with no direct correspondence. CHR.K.002 “Intellectual Development” is related but broader. Productivity derives from M1 (state management) and M4 (choosing a method suited to the task). It does not block the transition. The supporting target of ≥3 shows that the person *can* manage their productivity, not that they must achieve the highest score.

**Antipattern:** “A lot of hours in WakaTime” ≠ productivity. Productivity is value per unit of time, not hours logged.

**Two carriers (21 November 2026).** Productivity is measured separately for the person and for the person–AI environment pair. An external sign of value matters, and the person's scale runs from 0 to 5. The measures below interpret the scale specification (part 9.6) and remain subject to the pilot's review. For the pair, the measure is the share of hours spent over 4–8 weeks on products with an external sign of value: someone accepted, used, or externally checked them. The carrier has a separate field. For the person, use the community's 0–5 productive-state scale (scale specification “b”). PD.FORM.038 describes a different scale and needs revision after the pilot's second step. A “now” rating remains a state; the characteristic is the typical level over 4–8 weeks. The indicators above, such as the golden hour and working when rested, describe management of the productive state (part 10 of the scale specification), not value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The ability to mobilize and reallocate resources (time, budget, mentors, community) for tasks. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2 (the “Mobilization” column). Resource availability and access to resources and tools describe how well equipped someone is, not their resourcefulness (clarified on 21 November 2026). The previous reference to a “Scarcity → Abundance and Diversification” CSLC scale in PD.FORM.062 pointed to a scale that the document does not contain.

**What we observe in the graduate.** The person needed a resource for a task and actually secured or reallocated it. Mobilization speed is the time from the decision to putting the resource to use (PD.CHR.008 §3). Budget, mentors, communities, and available tools describe the conditions the person acts in.

**Relationship to CHR.001:** Direct correspondence with CHR.K.004. On 21 November 2026, the definitions in CHR.K.004 and PD.CHR.008 §1 were aligned around mobilization.

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, environment, and geography. The supporting target of ≥3 indicates the ability to mobilize resources, but the absolute level can vary. A score below 3 does not block stage 5. It calls for an explicit plan for securing and using resources.

#### 8. Stress Resilience (supporting) — Eighth Characteristic

**Definition.** The ability to regain equilibrium after a disruption such as stress, failure, or conflict. See the self-righting toy model (PD.CHR.002). The criterion is not the absence of a reaction, but the speed and reliability of recovery. **Clarified on 21 November 2026.** The decision on 20 November 2026 set recovery time on the PD.CHR.002 scale as the measure. GAD-7 anxiety is an accompanying indicator, not the measure. The scale specification, independently checked on 20 November 2026, distinguishes emotional disruption from recovery after fatigue or a break, which concerns capacity for work (PD.CHR.009). Stop moments are a method, not a measure. Maintaining the weekly focus despite a disruption is composure.

**What we observe in the graduate:**
- Recovers from a serious disruption in minutes to an hour (PD.CHR.002 §3, idx 4–5).
- Sticks to the week's plans. This describes composure and accompanies the highest level on the PD.CHR.002 scale.
- Uses stop moments. This describes use of a method.
- Keeps emotions from one role from spilling over into another (PD.FORM.031).

**Relationship to CHR.001:** Direct correspondence with CHR.K.003 (stress resilience) and PD.CHR.002 (emotional stability as its operational manifestation).

**Why it is eighth and why it is supporting.** The catalog added stress resilience on 4 May 2026. LR does not develop it directly. Mature M1 methods (stop moments and routine), separation of roles (FORM.031), and a base of resources *support* it. The target of ≥3 means recovery in hours rather than days. A score below 3 signals a risk of losing previous gains and requires an action in the plan, but it does not independently block the transition.

---

### 3.3 Typical Time to Emerge (FPF C.27)

> Added on 11 May 2026 in line with FPF Temporal Claim Adequacy: each characteristic emerges on its own timescale. The claim “the characteristic has emerged” does not mean the same thing for every characteristic. State the time horizon explicitly.

| Characteristic | Typical time to emerge | Note |
|---|---|---|
| 1. Clarity | From the first weeks to several months (in layers: memes → systemic explanations → transdisciplinary thinking) | The first layer emerges quickly; the third takes longer. |
| 2. Agency | Several months to half a year | Requires many completed cycles of initiating and following through. |
| 3. Composure | 4–12 weeks for the slot and day windows; longer for the week and longer windows (PD.FORM.145) | M1 methods take a quarter to establish; maintaining a quarterly focus takes two consecutive quarters. |
| 4. Regularity | Sustained over 12+ weeks (a quarter) | By definition, it requires stability over time. |
| 5. Production capacity | Several months to half a year | Evident in 3+ work products per month. |
| 6. Productivity | Half a year or more | Requires mature M1 and M4. |
| 7. Resourcefulness | Varies with external factors | The supporting target is ≥3. A low score remains visible and affects recommendations, but does not block stage 5. |
| 8. Stress resilience | A year or more | Requires many disruption–recovery cycles with measured recovery times. |

**Implications.**

1. **Do not interpret the early absence of a characteristic as regression.** If production capacity has not emerged by week 8 and the expected horizon is several months, that is normal, not a warning.
2. **Dunning–Kruger effect and calibrated confidence (agency).** Expect a Dunning–Kruger dip over several months to half a year: early confidence (R in B.3) → a dip as clarity grows and the person recognizes how much they do not know → a return to calibrated confidence (F). The dip is an expected part of development, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse the stage transition with the characteristic's time horizon.** The transition from Disciplined to Proactive (FORM.080 §7.1) is a specific event. The characteristics develop gradually before it, each on its own timescale.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap Map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|------------------------------|----------|
| Clarity | broader than CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | new |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | new |
| Production capacity | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | new |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | new |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (work environment context) | existing |
| Stress resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (context for stability of rhythm) | existing |

These links indicate correlations and sources for calibration. They do not make the indices in 093 equivalent to the RCS slices.

**Conclusion:** The pack already includes 4 characteristics (agency, composure, resourcefulness, and stress resilience) as cyber or volitional characteristics. This document adds 4 characteristics specific to the LR program profile: clarity, regularity, production capacity, and productivity.

### 4.2 Where Each Characteristic Lives in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calc engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calc engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calc engine, from M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calc engine, rolling 12-week window |
| Production capacity | `Memory.Derived.graduate_profile.production_capacity_idx` | Calc engine, from work product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calc engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | The Profiler writes a technical indicator based on active days. No confirmed source of observations about mobilization exists yet (§5.2, card 7). |
| Stress resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | The Profiler leaves the field empty. No source of recovery time observations exists yet (§5.2, card 8). |

> **Boundary:** Definitions and scales (this document) = **Persona** (writer = methodologist). Index values for a particular person = **Memory.Derived** (writer = platform). See distinction HD #27.

---

## 5. Measurement Formulas (A2)

> **CSLC principle (FPF A.18).** Each formula contains a **C**haracteristic (name), **S**cale (type), **L**evels (rubrics 1–5), and **C**oordinates (anchors). Each baseline formula specifies data sources, a smoothing window, and a rule for converting the result into an index.

### 5.1 General Principles

**Two-layer architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automated layer** (continuous, sourced daily from events) — Activity Hub, WakaTime, Git, and AI chats.
- **Self-report layer** (periodic, every 2–4 weeks) — surveys in the bot, including self-assessments of clarity and agency. §5.2, cards 7 and 8, describe observation sources for resourcefulness and stress resilience separately.

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# invariant:
auto_weight + self_weight == 1.0
```
- At early stages (1–2), `self_weight ≈ 0.7` and `auto_weight ≈ 0.3` (little automated data).
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3` (enough artifacts).
- For productivity, the draft retains a self-assessment weight of `self_weight ≥ 0.5`. Weights for resourcefulness and stress resilience remain open until their sources are verified (§5.2, cards 7 and 8).

**Baseline window:** A rolling average of 4–8 weeks for composure and productivity, 12 weeks for regularity and production capacity, and 4 weeks for the others. See PD.FORM.088 §2.1 (current value ≠ baseline).

### 5.2 Formulas by Characteristic

#### 1. Clarity (clarity_idx)

**Scale:** ordinal, 1–5.

**Rubrics (CSLC Levels):**

| Idx | Operational baseline indicators (4+ weeks) |
|-----|--------------------------------------------|
| 1 | Relies on everyday narratives. Does not distinguish system from process or role from performer. Is unaware of assumptions. |
| 2 | Applies 2–3 basic distinctions (D.139, D.140, D.141) to familiar tasks. Starts to notice assumptions. |
| 3 | Applies 5–7 distinctions in new contexts. Explains why a project matters. Notices contradictions in personal assumptions. |
| 4 | Asks the 4 questions (why/what/when/how) in both directions for significant tasks. Applies distinctions automatically. |
| 5 | Creates and substantiates new distinctions with a distinction, a test, and an example. Teaches systems analysis to others. |

**Automated composite:**
- Share of work product contexts that explicitly state the “why,” the “system of interest,” and the “roles,” out of all work products for the period.
- Use of distinctions in captures, fleeting notes, and posts (an NLP classifier uses a list of 60+ D.* / FPF.* labels).
- Quality of systems analyses in work product contexts, calibrated against the `cp.int` rubric. `bh.awr` serves as a behavioral proxy, not a ready-made clarity index.

**Self-report composite:** 3 questions in the periodic survey:
- “Describe your most recent important task in terms of roles, boundaries, and the system's promise.” (Score the structure of the answer on a 1–5 rubric.)
- “What assumption did you reconsider in the past month?”
- “What 4 questions do you ask before starting a new project?”

**Activity Hub sources (events):**
- `learning.domain_event` types `wp_context_created` and `wp_context_closed` — the payload indicates whether the “why” and “system of interest” sections are present.
- `learning.domain_event` type `capture_created` — language analysis.
- `learning.domain_event` type `survey_response` — self-report.

#### 2. Agency (agency_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.agt` rubrics in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Do not treat them as exact substitutes for `agency_idx`.

**Current calculation.** The Profiler calculates an activity and regularity index from slot regularity, activity, learning, responses to notifications, and length of participation. It writes 1 when no data is available. PD.FORM.089 §13.1.2 describes this calculation separately from agency measurement. The `wp_created` event records work product creation. It does not yet have a confirmed indicator of who made the decision.

**Proposed automated composite:**
- Share of work products the person decided to create on their own. The calculation requires evidence of who made the decision. Until there is an agreed source, the indicator reads “no data.”
- Share of sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a dissatisfaction (note) to starting a work product that addresses it (timely action).

**Self-report composite:** 1–2 questions in the periodic survey, plus analysis of the bot's FSM state (whether the person responds to a nudge or initiates a conversation).

**Activity Hub sources:**
- `wp_created` — records the creation of a work product. The indicator of who decided still needs agreement. The contract needs to distinguish three cases: the person decided independently, the person accepted an agent's proposal, and the person amended an agent's proposal. The profile data contract v0.4 describes how to store the evidence. The owner of the related work defines the authorship event schema.
- `session_start` with entry_point.
- `notification_responded` (candidate source; its relationship to `bh.agn` needs calibration).

#### 3. Composure (composure_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.rhy`/`cp.skl` rubrics in PD.FORM.089 §4 without using them in place of the separate composure characteristic. The automated layer carries more weight than self-report in the transition profile.

**Target model (17 November 2026, hypothesis):** The PD.FORM.145 scale assesses composure at levels 0–5 in each window from a slot to a year. The following composite is a proposal pending calibration. The target model does not count weekly hours as composure (they belong to regularity, card 4). Day Open and Day Close signals provide context, not level anchors. The self-report question about planning around one's state belongs to productive state (PD.FORM.038).

**Current calculation (checked on 21 December 2026):** `activity-hub/dt_calc.py` calculates the indicator from days with practice, not hours or Day Open events. The list below describes the proposed composite, not the live calculation. The live calculation uses the same input as regularity and does not measure composure as defined in the target model.

**Proposed automated composite:**
- WakaTime + LMS events: hours per week spent on self-development methods (`marathon_step`, `training_attempt`, focus sessions).
- Regularity of day planning: share of days with Day Open (`day_open`) and Day Close (`day_close`).
- Recovery after a lapse: time from `streak_broken` to return to the rhythm (median of the last 3 lapses).

**Self-report composite:** 2 questions in the periodic survey (use of stop moments and planning around one's state).

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed` — hours spent on methods.
- `day_open`, `day_close` — Day Open and Day Close. Slot time is stored separately (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the person knows how to use the IT setup).

#### 4. Regularity (regularity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Chaotic pattern. Bursts of activity last up to 1 week, followed by long periods of inactivity. |
| 2 | Bursts of activity last 2–4 weeks, followed by a lapse of 2–3 weeks. The person tries to recover. |
| 3 | Sustains ≥6 hours per week for at least 8 out of 12 weeks. Lapses last 1–1.5 weeks, with recovery after a nudge. |
| 4 | Sustains ≥10 hours per week for 11 out of 12 weeks. Lapses last ≤1 week. Adapts to changes in context, such as vacation or illness, while maintaining a minimum. |
| 5 | Sustains ≥10 hours per week for 12 out of 12 weeks, plus 4 weeks of autonomy. Adapts to any context without dropping to zero. |

**Mismatch (21 November 2026).** “4 weeks of autonomy” at index 5, and the corresponding item below, indicate agency and do not count toward regularity. Only development hours count (card 4, §3.2). The rubric stays until a replacement based on the scale specification (part 8) is ready. The code does not use it: the Profiler uses the share of active days.

**Automated composite (dominant; narrowed by decision R2, `PD.FORM.089 §13.3`, on 13 September, with the underlying reason clarified by an independent check on 14 September).** Regularity and composure (#3) used overlapping inputs. The code as of 21 December 2026 calculates composure from days with practice, so it reproduces regularity rather than merely using a different window for aggregating hours. The proposal retains only elements not covered by composure:
- Stability of rhythm over 12 weeks: proposed indicator based on hours spent on methods and `slot_regularity`, checked against `bh.sys`/`bh.stb` in FORM.089 §12. The live composure calculation instead uses days with practice and therefore reproduces regularity. In the target model (PD.FORM.145), composure measures how well the person maintains a chosen focus across windows from a slot to a year.
- The former “4 weeks of autonomy” criterion belongs to agency (§5.2, card 2). Observing it requires an agreed indicator of who made the decision. The creation of a work product alone does not establish autonomy.

**Self-report composite:** 1 question in the periodic survey about how the person adapted their rhythm to the circumstances of the past month.

**Activity Hub sources:** The proposal uses hours spent on methods and planning data. The live composure calculation uses days with practice. A difference in aggregation windows alone does not distinguish the characteristics, and the target model in PD.FORM.145 does not use the window to separate them.

**DDL dependency:** The 12-week calculation requires a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` is part of this work (see §5.5).

**Unaffected by this change:** The `≥4` threshold and the structure of the stage 4→5 gate calculation (§5.4). Decision R2 redefines regularity and its inputs, not the thresholds or the transition formula.

#### 5. Production Capacity (production_capacity_idx)

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|---------------------------------------------|
| 1 | Produces no artifacts, or one low-quality artifact per quarter. Work products open and stall. |
| 2 | Completes 1 work product per month at minimum quality. Artifacts are rough and do not undergo peer review. |
| 3 | Completes 2 work products per month. Starts a pack (≥3 formalizations). Completes artifacts, but they still need quality improvements. |
| 4 | Sustains 3+ work products per month. Has a pack with ≥10 entities. At least one artifact passes an external check or is reused in a personal project. Passing something on to others can serve as alternative supporting evidence but is not required. |
| 5 | Completes 3+ work products per month, has a peer-reviewed pack, operates IWE autonomously across 4 architectural views, and completes ≥1 project with an external result. |

**Automated composite (dominant):**
- Work product closure rate: `wp_closed` events per month (median over 3 months).
- Pack metrics: number of formalizations (pack repository commits + lint status).
- IWE maturity: artifacts from `audit-installation` runs (Inventory, MCP, and ritual components).
- Git activity in DS repositories: commit quality (sample check once a quarter).

**Self-report composite:** 2 questions in the periodic survey: “What artifact did you complete?” and “Where did someone check it, or where did you reuse it?” Ask separately whether the person passed something on to others. This is a supporting indicator, and its absence does not lower the required metric.

**Activity Hub sources:**
- `wp_created`, `wp_closed` — work product creation and closure events. Verify the pause and archive event names against the source before using them in the calculation.
- `pack_entity_created`, `pack_entity_peer_reviewed` — pack metrics. These events do not exist yet.
- `audit_installation_completed` — IWE maturity.

**Dependency:** The platform does not yet write `pack_entity_*` events. The Calc engine update includes adding these event types.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|---------------------------------------------|
| 1 | Schedules difficult tasks at any time without managing their state. Often forces themselves to work. |
| 2 | Notices how their state affects their work. Occasionally moves difficult tasks to the golden hour. |
| 3 | Applies the golden-hour rule deliberately. Distinguishes important from urgent work in light of their current state. |
| 4 | Consistently schedules difficult work products for the golden hour. Reschedules work rather than doing it while exhausted. |
| 5 | Plans the day's workload around their state. Day planning accounts for expected energy. |

**Mismatch (21 November 2026).** The rubric measures management of the productive state, meaning the choice of tasks to suit one's state. It is a management scale, not a measure of the value per unit of time defined in card 6. See §3.2, card 6, for measuring productivity separately for each carrier. The rubric remains until a replacement based on the scale specification (part 9) is ready. The code does not use it: the Profiler uses the share of days with Day Open events.

**Automated composite:**
- Overlap between demanding work products (`wp_class = problem-framing` / `open-loop`) and golden-hour windows (DayPlan markers).
- Share of “productive” days (FORM.038 §3) based on self-assessment at Day Open.

**Self-report composite (dominant, 0.6):** 2 questions in the periodic survey, plus a daily mood check at Day Open.

**Activity Hub sources:**
- `wp_started_at` overlapping with `golden_hour_window` from day-rhythm-config.
- `day_open_self_rating` — productive state for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Measure and scale.** Mobilization of resources on the 1–5 [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18). The old rubrics and questions about time, money, mentors, communities, and tools described availability and access. The supporting profile target remains ≥3. The owners of the related work maintain the observation-labeling procedure and calibration.

**Current calculation (verified on 22 December 2026).** The Profiler writes a separate technical indicator based on WakaTime active days. Its relationship to the ability to mobilize resources remains unconfirmed. PD.FORM.089 §13.2 describes the status of the source for observations of mobilization. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1506).

**Proposed evidence collection.** The research scale specification (§9.3) proposes looking at cases where a person lacks a resource: what was missing, what the person decided, what resource they used or reallocated, and when this happened. The trial needs to test collection, labeling criteria, and use in self-assessment.

#### 8. Stress Resilience (stress_resilience_idx) — supporting

**Measure and scale.** Recovery time after an emotional disruption, measured on the 1–5 [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18). The GAD-7 anxiety questionnaire supplies an accompanying indicator. Stop moments describe use of a method. Signals of a return to rhythm after a break describe capacity for work and composure (§3.2, card 8).

**Current calculation (verified on 22 December 2026).** The Profiler leaves the stress resilience field empty (PD.FORM.089 §13.2). The previous weights for survey and automated indicators belonged to a proposed measure that has no confirmed source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1516).

**Proposed evidence collection.** The trial needs observations of emotional disruption and how long it takes to regain working equilibrium. Test source reliability and the labeling procedure separately (§10, item 5).

### 5.3 Proactive Learner Profile Composite Formula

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
    gate_profile_confidence: low | medium | high,       # only the 5 required characteristics; low if N<2 for any gate characteristic
    supporting_profile_confidence: low | medium | high  # only the 3 supporting characteristics; diagnostic only, does not block the gate
}
```

The system calculates confidence separately for the required and supporting profiles. A lack of evidence for productivity, resourcefulness, or stress resilience cannot lower `gate_profile_confidence` and silently block stage 5.

The Calc engine computes the profile weekly (Sunday at 11 p.m. Moscow time) from:
- `learning.domain_event` (Activity Hub)
- `learning.weekly_hypothesis` (new table, see §5.5)
- `learning.daily_plan` (new table, see §5.5)
- Self-report survey responses (`survey_response` events)

For the gate, the profile remains fresh for 8 days after `computed_at`. The extra day accommodates delays in the weekly calculation without allowing indefinite reuse of an old profile. An older profile requires recalculation and returns `indeterminate`.

### 5.4 Proactive Learner Profile Gate Calculation (Composition Rule)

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
)  # deprecated bool alias; the normative interface is the tri-state status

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

The diagnostic report shows `supporting_profile_ok` and `supporting_profile_confidence`. They affect recommendations but do not enter into `transition_profile_ready`. `metric_gate_status` distinguishes unmet thresholds from cases where the profile cannot be evaluated. A missing profile, a `NULL` or invalid required metric, confidence outside `medium|high`, or a stale calculation returns `indeterminate`; none bypasses the gate. `real_change_gate_status` also has three states. Missing evidence or evidence still being collected (`not_started`/`in_progress`) returns `indeterminate`. An explicit rejection (`gate_not_passed`) or completed but invalid evidence returns `not_passed`. Only completed, valid evidence with a `gate_passed` decision returns `passed`. A known failure in either part takes precedence over uncertainty in the other. When the result is `indeterminate`, the final Boolean field remains `NULL`. The new `transition_profile_ready` field means that the Proactive Learner profile is ready for use in the stage 5 calculation, not that the person actually starts RR. The old name `graduate_ready` remains as a deprecated alias until consumers migrate. PD.FORM.089 §5.2 determines the final stage 5 result by combining this profile with the composite RCS gate.

| Evidence state | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and fresh | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but scope, confidence, dates, or required text are invalid | `not_passed` |

### 5.5 DDL Dependencies for Calc Engine v2.0

> This section specifies the pack's *data schema requirements*. A separate task implements the migrations in the tracking database repository (`learning` on Neon).

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: which characteristic in rcs_profile or graduate_profile the person plans to improve. This supplies data for calibrating the formulas and auditing the effects of levers.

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
    actual_idx_delta SMALLINT,               -- observed value (filled in at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** Supports validation of the lever matrix (§6) in the pilot: does applying lever L improve characteristic C after N weeks?

#### `learning.daily_plan`

Stores the daily plan from Day Open and its execution from Day Close. Supplies data for measuring regularity and productivity.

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
    self_rating_state SMALLINT,              -- 1-5: morning productive state
    self_rating_outcome SMALLINT,            -- 1-5: evening outcome quality
    golden_hour_used BOOLEAN,                -- golden hour used for demanding tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** Supplies an input stream for composure, regularity, and productivity. Some data already exists in `learning.domain_event`. The table aggregates it for faster baseline calculations.

> Implementation is a separate task: migrations in `DS-IT-systems/learning-db` or an event-gateway projection. It does not block §6 (the lever matrix), but §5.2 items 4 (regularity) and 6 (productivity) need it for their formulas.

---

## 6. Lever Matrix (A3)

> **Principle.** Levers affect different characteristics to different degrees. The matrix records **hypotheses about which levers support which characteristics**. These hypotheses need validation. Strength of effect: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

### 6.1 Lever × Characteristic Matrix

| Lever \ Characteristic | Clarity | Agency | Composure | Regularity | Production capacity | Productivity | Resourcefulness | Stress resilience |
|------------------------|---------|--------|-----------|------------|---------------------|--------------|-----------------|-------------------|
| **W** Worldview (FORM.080 §3, CAT.001 memes) | 🟢 | 🟢 | ⚪ | ⚪ | 🟡 | ⚪ | ⚪ | 🟡 |
| **M1** Composure (methods, FORM.034) | ⚪ | ⚪ | 🟢 | 🟢 | 🟡 | 🟢 | ⚪ | 🟢 |
| **M2** IWE / Work Rhythm (ORZ) (exocortex) | ⚪ | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 | 🟡 | ⚪ |
| **M3** Professional methods | ⚪ | ⚪ | ⚪ | ⚪ | 🟡 | 🟡 | ⚪ | ⚪ |
| **M4** Systems thinking | 🟢 | 🟡 | ⚪ | ⚪ | 🟢 | 🟢 | ⚪ | 🟡 |
| **External resources** (budget, environment, agents) | ⚪ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 |

### 6.2 Reading the Matrix (for the Tailor)

**Bottleneck in characteristic C → select a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (pack formalizations) | M1 (composure methods do not help here) |
| Agency | W (the “world as a system, self as an actor” phase) | M2 (environment that supports initiative), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected time budget) | W, M4 |
| Regularity | M1 + resources (protected time budget, environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Production capacity | M2 (IWE pipeline) + M4 (quality of analysis) | M1 (following through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (method suited to the task) | M2, resources | W |
| Resourcefulness | External resources (RR or Partner Development programs) | M1 (protecting slots), M2 (agents) | W, M4 |
| Stress resilience | M1 (stop moments, routine, FORM.024) | W (roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention Antipatterns

| Antipattern | Description | Symptom |
|-------------|-------------|---------|
| **“Target the characteristic directly”** | Treat “improve composure” as an end in itself and give the learner motivational texts. | The person consumes the content, but their behavior does not change (PD.FAIL.055). |
| **“Use the wrong lever”** | Try to improve clarity by assigning more M1 methods for composure. | Hours increase, but clarity does not. Use W + M4. |
| **“Start with everything”** | Apply 5 levers at once. | Focus is spread too thin, and no characteristic reaches its baseline target. |
| **“Move to advanced work without M1”** | Assign M4 (systems thinking) when M1 is below target. | The person conducts systems analyses occasionally but does not make them part of their practice. |

### 6.4 Hypotheses for Validation

> **Reformulated on 11 May 2026 using FPF C.28 CausalUse-CAL.** Each hypothesis H1–H5 has a rung-2 (interventional) formulation. The **initial evidence base** is `observationalAssociation` (rung 1): observations of the pilot cohort. The table states supported and unsupported uses explicitly to avoid use collapse.

| Hypothesis (rung-2 formulation) | Rung-1 reformulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. Exposure to learning track W improves clarity after 4–8 weeks. | `exposure_W` in weekly_hypothesis **correlates** with the change in `clarity_idx` after 4–8 weeks. | observationalAssociation | Planning an experiment | Promising a causal effect |
| H2. Exposure to learning track M1 improves composure and regularity. | The time from `exposure_M1` to a change in `composure_idx`/`regularity_idx` **differs statistically**. | observationalAssociation | Planning an A/B test; calibrating expectations | Automatically recommending an intervention with a deadline for results |
| H3. M2 without sufficient M1 exposure does not increase production capacity. | Subgroups based on preregistered `exposure_M1` doses differ in their change in `production_capacity_idx` after `exposure_M2`. | observationalAssociation | Designing an intervention test | Treating exposure to a learning track as an RCS baseline |
| H4. Stress resilience relates to M1 and W exposure and to resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | Calibrating the §6.1 matrix | Making a causal recommendation without an intervention |
| H5. The effect of W may be nonlinear. | Changes in `clarity_idx` differ across preregistered `exposure_W` ranges. | observationalAssociation | Looking for a threshold for a future test | Using `W=3` as an RCS field or a causal trigger |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** Always state the rung when reporting a result. State “H1 is confirmed” only if the evidence supports the rung claimed in the formulation.
2. **Do not treat different kinds of evidence as equivalent.** Observational data ≠ interventional data. Moving to rung 2 requires an A/B experiment or an identifiable estimate, for example through the front-door criterion. Until then, the result remains on rung 1.
3. **Do not extend a result to a new use automatically.** A result obtained to calibrate the §6.1 matrix does not automatically become a Tailor recommendation. Interventional evidence is the trigger for expanding its use.
4. **Preregister.** Record the hypothesis, metric, sample, and observation period before validation. Post-hoc analysis does not turn rung 1 into rung 2.

### 6.5 State-of-the-Art Methods as Implementations of Levers

> **Status: rung-1 candidates pending calibration.** A personal guide can suggest trying a method as an implementation of a lever (“try method M for lever L”). It cannot promise a causal result (“M will improve characteristic C”). See DP.SC.195 for where to maintain these methods and how to cite them.

| Characteristic below target | Lever (§§6.1–6.2) | State-of-the-art method candidates (rung 1) |
|---|---|---|
| Clarity | W + M4 | Systems analysis of a situation (assemble a system description and a model stack); work with memes (PD.CAT.001). |
| Agency | W | The “world as a system, self as an actor” phase (FORM.080 §3); the distinction between role and performer (FORM.031). |
| Composure | M1 | Composure methods (FORM.034); stop moments and routine (FORM.024). |
| Regularity | M1 + resources | Implementation intentions (Gollwitzer, d=0.65); WOOP / mental contrasting (Oettingen); linking an action to an event rather than a time (Einstein & McDaniel, prospective memory); precommitment with an external witness (Ariely & Wertenbroch 2002); temptation bundling (Milkman); the motivation × ability × prompt model (Fogg); tying action to the environment (Wood); self-forgiveness after a lapse (Wohl 2010). Counterpoint memes: SA.CAT.001 M-123–M-127, under P-051. **Anti-method:** “willpower / ego depletion” — a preregistered replication did not find the effect (Hagger et al. 2016). |
| Production capacity | M2 + M4 | IWE open–work–close pipeline; decomposition cascade (VDV); deliberate practice of a domain skill. See FORM.105 §10, family D. |
| Productivity | M1 + M4 | Golden hour (FORM.038); choosing a method suited to the task. |
| Resourcefulness | External resources | RR or Partner Development programs; slot protection (M1). |
| Stress resilience | M1 + W | Stop moments and routine (FORM.024); using roles to create distance (FORM.031). |

**Separate entry: response to a lapse (not a growth characteristic).** In the FPF check of D-063, the “lapse/attribution” nodes (13–14) concern how a person explains a lapse to themselves, not growth in capability. The standards registry (FORM.105 §10) lists this under family A, “response to a lapse.” The distinction “a missed session ≠ a lapse” and self-forgiveness (Wohl 2010) apply to recovery after a missed session, not to developing a characteristic.

**Limits of regular practice.** Practice Without Deliberate Work (PD.FAIL.079) is the plateau where practice stays regular but outcomes do not change for years. Work on a specific weakness and get immediate feedback. For the limits of this approach, see Macnamara 2014: deliberate practice accounts for about 12% of the variance in outcomes.

---

## 7. Proactive Learner Profile Gate: Two Criteria (A4)

> **The profile gate has two required conditions:** the metric gate for five characteristics and a verified real-world change. Together, they form the two PD.FORM.093 checks within the full stage 4→5 gate (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): Metric Profile Meets the Baseline Thresholds

All 5 gate characteristics (clarity, agency, composure, regularity, and production capacity) have a baseline ≥4, and `gate_profile_confidence`, calculated from only these five characteristics, is at least `medium`. If `gate_profile_confidence=low`, the result is indeterminate. The gate does not pass until there is more evidence for the required characteristics. The three supporting characteristics (productivity, resourcefulness, and stress resilience) and their separate `supporting_profile_confidence` appear alongside the gate but do not block it. Their target baseline is ≥3.

See §5.4 (composition rule). This gate checks **characteristics that the person demonstrates in the Proactive Learner profile**. It does not replace the composite `bh + cp` RCS gate in PD.FORM.089.

**Relationship to the dual FORM.089 RCS gate:** RCS combines the behavioral signal `bh` with confirmation of potential `cp`. The 093 gate checks properties the person demonstrates. These checks complement each other and all contribute to the full stage 4→5 gate. None substitutes for another.

### 7.2 Condition (2): Real-World Change the Person Brought About

**Criterion.** The stage 5 candidate presents at least one example of **a change they brought about in the real world at scope level 2 or higher** (PD.FORM.090; the close circle is the minimum) in the past 3 months. The change must be:
- **Concrete** (an artifact, an event, or a change in another person's behavior, not an intention).
- **Brought about by the person** (not inherited or handed to them).
- **Verifiable** (the person can point to a witness or a real-world artifact).

**Scope boundary (PD.FORM.090):**
- Level 1 (self) — a change in daily routine, a method the person has mastered, or a habit they have recovered is still valuable evidence of development. On its own, it does not satisfy the stage 4→5 gate.
- Level 2 (close circle) — the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples include passing on a method, agreeing on a new way to work together, or resolving a long-running conflict by analyzing the roles involved. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on a culture remain strong supporting indicators but are not separate requirements (PD.FORM.003 §3). Changes at levels 3–6 also meet the scope condition.

**Diagnostician's procedure (≤3 questions):**

**Q1 (opening question).** “Tell me about one *real* change you brought about in the past 3 months that affected at least one person besides you. Tell me what you did, not what you decided to do. What was it like before, what was it like afterward, who did it affect, and who or what artifact can confirm it?”

Listen for specifics: dates, artifacts, and names rather than vague claims.

**Q2 (clarification).** “What exactly did you do? What action or practice produced the result? Could it work with other people, or was it specific to this case?”

Listen for evidence of a method the person has mastered and can repeat, rather than a lucky one-off.

**Q3 (validation — optional if Q1 and Q2 are inconclusive).** “Who among the people affected would confirm that the change happened? What would they say if asked?”

Listen for whether the person can name a real witness.

**Diagnostician's decision:** Before assessing confidence, check two required conditions: `scope_level` is an integer from 2 to 6, and the change took place in the past 3 months. If either condition fails, the gate does not pass, regardless of how convincing the account is.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specifics in Q1 + a repeatable method in Q2 + a witness in Q3 | Gate (2) passes ✅ |
| **medium** | Specifics in Q1 + a repeatable method in Q2 (Q3 is not asked or yields weak evidence) | Gate (2) passes ✅ (minimum) |
| **low** | Q1 is vague, scope is limited to the self, the change is more than 3 months old, or Q2 points to a one-off | Gate (2) **does not pass**. Stage 5 is not confirmed. Historical `attained_stage` remains at least 4, while `current_stage` uses fresh RCS data and can be lower. |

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

Until the dialogue ends, the record is either absent or has `collection_status ∈ {not_started, in_progress}` and no final decision. This means “evidence not yet collected” (`indeterminate`), not a negative result. When `collection_status = completed`, the Diagnostician must record one of the two explicit decisions. Rejected or invalid completed evidence returns `not_passed`.

### 7.3 Relationship to the Three Indicators in FORM.080 §7.1

FORM.080 §7.1 already identifies three signs of a shift in worldview: seeing the world as a system, agency, and role awareness. Condition (2) **does not duplicate** them. It *checks in practice* whether these signs produced a **change in the physical world** rather than remaining knowledge alone.

| FORM.080 §7.1 indicator | 093 gate (1) checks via | 093 gate (2) checks via |
|------------------------|------------------------|------------------------|
| “The world is a system” | clarity_idx ≥ 4 | Q1 — Can the person describe the change in systems terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld`/`cp.agt` separately | Q2 — Is the method repeatable, indicating that the person brought about the change deliberately? |
| Role awareness | clarity_idx (the 4 questions in both directions) | Q3 — Is there a witness among those affected, indicating that the change went beyond scope level 1? |

Without condition (2), a candidate can pass gate (1) by giving the “right” answers in conversation without bringing about a real change. Condition (2) checks for that gap.

---

## 8. Use by Platform Roles

### 8.1 Diagnostician (MIM.R.009)

**Input:** A request to “determine readiness for the stage 4→5 transition and produce a readiness profile for RR.”

**Procedure:**
1. Read `Memory.Derived.graduate_profile` (the current 8-characteristic profile).
2. Evaluate `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the dialogue in §7.2 (≤3 questions), update `collection_status`, and record `real_change_evidence.confidence`. Do not reuse evidence older than 3 months. Completed but stale evidence returns `real_change_gate_status = not_passed`. Then start collecting new evidence with status `in_progress`.
4. If `metric_gate_status = not_passed`, skip the questions in §7.2 and report the bottleneck characteristic. If it is `indeterminate`, do not infer a bottleneck from incomplete data. Request more evidence or a fresh calculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if known. For `supporting_profile_ok`, report “no data” if any of the three values is missing or invalid, as in §5.4. The supporting profile does not count toward the transition gate (clarified on 21 November 2026). PD.FORM.089 §5.2 determines the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** Profile from §8.1 and the bottleneck.

**Procedure:**
1. Use the bottleneck characteristic to select a lever in §6.2.
2. Frame the quarterly goal in terms of the lever: “raise the `cp.rhy` baseline from 3 to 4,” not “improve composure.”
3. Use the narrative arc (`role-prefixes.md`, and the worldview arc in FORM.080) to explain why the goal matters.

### 8.3 Tailor (MIM.SOP.001)

**Input:** Lever from the Navigator, the profile, and available user channels.

**Procedure:**
1. Select content for the lever, not the characteristic. See the antipattern in §6.3.
2. Select the channel (bot / VS Code / Claude Code) based on `cp.auto` in FORM.089 and the user's explicit choice. `cp.iwe`/`cp.exo` affect content; they do not select a channel on their own.
3. Set the pace based on the user's explicit preferences, available time, and recent execution data. Do not infer it from an indicator that FORM.089 does not define.

### 8.4 Orchestrator

**Input:** Profile, WeekPlan, and DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. A sharp deviation calls for a protective response: recovery, not increased workload.
2. Write `weekly_hypothesis` (§5.5): the lever for the week and the expected improvement.
3. At Week Close, record `actual_idx_delta` to calibrate the lever matrix in §6.

---

## 9. Related Documents

| Document | Relationship |
|----------|--------------|
| **PD.FORM.003** | Program boundary: stage 4 marks basic completion of LR; stage 5 marks advanced completion of LR and readiness for RR. The start of RR is recorded separately. |
| **PD.FORM.001** | Two objects of development (worldview × mastery) provide the framework for the lever matrix in §6. |
| **PD.FORM.029** | Characteristic priorities. The distinction between gate and supporting characteristics in §3 follows 029. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It has no scales for resourcefulness or stress resilience. The measures in §5.2 items 7 and 8 use PD.CHR.008 and PD.CHR.002 (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix. §7.1 combines the RCS gate with the two checks in this catalog. |
| **PD.FORM.087** | Role trajectory and narrative arc (FORM.080 §3). Relates to real-world change at scope level 2 or higher. |
| **PD.FORM.088** | Four-level model of characteristics (indicator ≠ value ≠ potential). Provides the basis for §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093. FORM.089 covers behavior and potential; 093 covers demonstrated characteristics and real-world change. |
| **PD.FORM.090** | Scope levels 1–6. §7.2 requires level 2 or higher. Level 1 supplies evidence but does not open the stage 4→5 gate. |
| **PD.FORM.091** | Growth map (worldview × caliber). Provides background context. |
| **PD.CHR.001** | Catalog of creator characteristics. It already covers 4 of the 8; the other 4 are new. |
| **PD.CHR.002** | Emotional stability as an operational manifestation of CHR.K.003. Used in §5.2.8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers. See §8. |

---

## 10. Open Calibration Questions

1. **Automated vs. self-report weights.** The 0.3–0.7 range is a hypothesis. Calibration requires a pilot with independently established stages.
2. **Baseline window.** A 12-week window for regularity may be too long for frequent adjustments by the Tailor. An alternative is a 4-week baseline and a 12-week trend.
3. **Confidence threshold N.** Fewer than 2 artifacts for any of the five required characteristics means low `gate_profile_confidence`. The gate remains closed until more evidence is available. Use the pilot to calibrate N and determine which artifact types provide sufficient evidence. Low confidence in a supporting characteristic appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable are reports from witnesses affected by the change? Could the bot request confirmation from a witness asynchronously? Whether this is ethical remains an open question.
5. **Evidence of recovery.** The trial needs to test how to record emotional disruption and return to working equilibrium reliably. Observation coverage and the need for additional sensors are separate questions.
6. **Productivity vs. production capacity.** Is the distinction clear enough? Use tests in the pilot to determine whether #6 needs to remain separate or whether #5 and resourcefulness together cover it.
7. **Relationship to the FORM.029 ranking.** FORM.029 ranks balance fifth. This catalog does not list it separately. Does balance need to be a ninth characteristic, or does the combined profile already cover it (FORM.029 §2, row 5)?
8. **Gate strictness for the target cohort.** Condition (1), `5×≥4`, has not yet been calibrated against the expected share of people who reach stage 5. In the pilot, what share passes the gate after 12 weeks of autonomy? Analyze the three supporting thresholds of `≥3` separately. They can become blocking only after evidence and a separate decision, not through silent inclusion in the formula.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt`/`bh.agn` (FORM.089).** These represent different views: RCS assesses a behavioral signal and agency potential, while `agency_idx` measures how consistently agency appears in the transition profile. Check in the pilot whether they diverge at stages 3–4. If the correlation exceeds 0.95 over 12 weeks, the field may be redundant. If the measures diverge, both are justified.
10. **Consumer migration.** The Calc engine and stage assessor still use the previous single confidence field, the old `graduate_ready` field, and a different gate composition. The migration must add `collection_status`, the tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The Boolean compatibility alias must not collapse `indeterminate` into `false`. Until a separate migration and regression testing confirm fail-closed behavior, v1.1 remains a specification, not a claim that automatic admission is operational.

---

## 11. Revision

**Eighth characteristic.** The catalog added stress resilience on 4 May 2026. The pack already defines it as CHR.K.003 / PD.CHR.002, and FORM.029 ranks it fourth. Without it, the transition profile does not show the risk of losing previous gains (FORM.029 §2, row 4), even though the characteristic remains supporting.

**Revision criterion (FPF SoTA):** The document moves to `formed` after validation in the pilot on at least 3 stage 4→5 transitions with independently established reference stages. Until then, it remains `hypothesis` / `draft`.

---

*Created: 4 May 2026 (W19). Current version: v1.4 (draft). Calibration is planned for the pilot.*  
*Updated: 15 July 2026 — §6.5 adds state-of-the-art methods as candidate implementations of the levers (rung 1).*  
*Pilot review on 16 July 2026: the pilot accepted §6.5 without changes. The candidates retain their rung status until calibration.*  
*Updated: 25 August 2026 — v1.1 aligns the LR-to-RR boundary and gate composition with PD.FORM.003/.080/.089 and separates supporting characteristics from the blocking gate.*

*Updated: 22 December 2026 — v1.4 aligns the descriptions of resourcefulness and stress resilience with the accepted measures and the status of their data sources.*

