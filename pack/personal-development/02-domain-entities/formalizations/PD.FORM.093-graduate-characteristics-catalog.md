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
summary: 'A catalog of eight Proactive Learner profile characteristics: five mandatory
  and three supporting. FORM.093 defines two checks in the full stage 5 gate: a metric
  profile and a recent real-world change at activity scale 2 or higher. FORM.089 defines
  the third check, the dual bh + cp RCS gate. Stage 5 can mark advanced completion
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

**Problem.** The current PD.FORM.003 §5 defines the boundary between the programs: stage 4 marks basic completion of Personal Development (LR), while stage 5 can mark advanced completion of Personal Development and readiness for Work Development (RR). The 4→5 transition needs a reproducible profile. The Diagnostician (MIM.R.009) and the Navigator (MIM.R.007) need to know (a) *what* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics can block the transition and which provide supporting context. Work Development starts as a separate event.

**Solution.** The catalog specifies eight characteristics with operational formulas and two FORM.093 checks: the metric profile and a real-world change. Together with the dual RCS gate, these checks form the full three-part gate in PD.FORM.089 §5.2. Each Work Development program checks its own requirements for operating in an AI environment at enrollment. Those requirements do not add a hidden fourth condition to this gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the 4→5 transition. The Diagnostician compares it with the actual baseline as part of assessing readiness for stage 5 and Work Development. A human mentor assigns stage 5.
2. **Routing Tailor interventions.** When a Proactive Learner profile characteristic falls below target, the lever matrix (§6) identifies which FORM.094 learning track to use: W / M1 / M2 / M4 / resources. These labels are not fields in the current RCS.
3. **Measurement architecture.** §5 specifies which Activity Hub events and self-report surveys supply the values. These are inputs to the Calc engine.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two different views of the same measurement system. PD.FORM.089 §5.2 specifies how they combine. See §2.

---

## 2. Key distinction: characteristic ≠ lever

> **HD candidate for `.claude/rules/distinctions.md`.** Without this distinction, the measurement architecture puts composure (an observable property) and M1 Self-Development Methods (a learning track used for intervention) in the same table. This violates the FPF distinction Object ≠ Description ≠ Carrier and causes two problems: (a) the Tailor receives the recommendation “improve composure” but does not know *what to use*; (b) a change in exposure to a learning track is mistaken for an increase in `bh.*` or `cp.*`.

| View | What it is | Example | Location in Memory |
|------|------------|---------|--------------------|
| **Proactive Learner profile characteristic** | Observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (the field name stays for compatibility) |
| **Lever** | Intervention mechanism (program input) | Worldview (W), Self-Development Methods (M1), IWE (M2), systems thinking (M4), external resources | Development plan and Tailor assignments, not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes to the code or runtime change behavior. The measurement targets *behavior*, but the intervention targets *code and runtime*.

**Test:** “Can you observe this *directly* in a person through observation, dialogue, or an artifact?” If yes, it is a characteristic. “Is this a method, tool, or belief *through which* something changes?” If yes, it is a lever.

**Antipattern: conflating characteristics and levers.**
- ❌ “Improve composure through composure” (lever ≡ characteristic; a tautology).
- ❌ “Include M4 in the Proactive Learner profile catalog” (M4 is a lever; the outcome is *the capability to produce systems analyses*, not “M4 itself”).
- ✅ “Improve the Proactive Learner profile characteristic ‘production capacity’ through M1 (composure as a method) and M4 (systems analysis).”

**Connection to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to measuring people. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how the object is described). The data source is the *Carrier* (where the description is stored). A lever is an *Object* of a different class (a mechanism), not a *Description* of the characteristic.

---

## 3. Catalog of eight characteristics (A1)

### 3.1 Summary table

| # | Characteristic | Category | Target baseline for 4→5 | Relationship to PD.CHR.001 | Related FORM.089 RCS signals (not index substitutes) |
|---|----------------|----------|-------------------------|-----------------------------|-----------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | New (broader than CHR.K.002 intellectual development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | New (number of hours and stability of rhythm) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Production capacity** | gate | ≥4 | New | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | New (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (work environment context) |
| 8 | **Stress resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (rhythm stability context) |

**Categories:**

- **Gate (five characteristics: 1–5)** — each requires a baseline of ≥4 for the 4→5 transition, alongside the PD.FORM.089 §5.2 RCS gate and the real-world change condition (§7.2).
- **Supporting (three characteristics: 6–8)** — a baseline of ≥3 is desirable, but a lower score does not block stage 5 confirmation. A shortfall calls for an individual plan in the advanced Personal Development trajectory or in Work Development, not an automatic return to stage 4.

**Why these five gate characteristics?** The transition to Proactive Learner checks two objects of development: worldview × mastery (FORM.001 §5.1). The five gate characteristics are observable manifestations of these two objects:
- Clarity manifests a mature worldview and systems thinking (`cp.wld` + `cp.int`).
- Agency is a sustained manifestation of acting on one's own decisions. It relates to `bh.agn` + `cp.agt`.
- Composure and regularity manifest M1 mastery in different ways: maintaining the chosen focus (composure) and sustaining a rhythm with enough hours (regularity).
- Production capacity combines M1, M2, and M4: the graduate carries work through to finished artifacts.

**Why these three supporting characteristics?** Productivity, resourcefulness, and stress resilience are *conditions for sustaining mastery*, not mastery itself. The LR→RR continuum develops them without making them stage 5 blockers. Shortfalls remain visible and inform the development plan.

### 3.2 Cards for the eight characteristics

#### 1. Clarity (gate)

**Definition.** The capability to see the world as a system: to understand *why*, *what*, *how*, and *when* to learn and act. The point is not to “know the answers,” but to keep all four questions in view in both directions, inward and outward. See PD.FORM.080 §8.1.

**What to observe in a graduate:**
- Articulates the “why” (mission) and connects it to what matters personally.
- Distinguishes the system of interest from the systems that create it, the role from the role performer, and the method from the tool.
- Asks all four questions without prompting when faced with a new task.
- Makes testable assumptions rather than treating them as dogma.

**Relationship to CHR.001:** Clarity covers CHR.K.002 “Intellectual Development” (CSLC: everyday → systemic transdisciplinary thinking), the `cp.wld` and `cp.int` views, and the FORM.089 `bh.awr` signal. It is not reducible to any one of them. CHR.K.002 concerns *methods of inquiry*, and the RCS views concern worldview and systems thinking. Clarity integrates them into a **usable artifact of thinking**.

**Antipattern:** “Knows systems thinking terminology” ≠ clarity. Clarity means applying distinctions to a real task, not reciting them from memory.

#### 2. Agency (gate)

**Definition.** The capability to be a source of change: to initiate action, follow through to a result, and act without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` view, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What to observe in a graduate:**
- Initiates ≥80% of actions independently (FORM.089 §4 `cp.agt`, idx 5).
- Runs several independent projects at once.
- Maintains pace while acting under uncertainty.
- Shapes the agenda for the inner circle, not just for themselves.

**Relationship to CHR.001:** Direct correspondence to CHR.K.001. **Relationship to FORM.089:** `bh.agn` provides a behavioral signal and `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures sustained agency in the transition profile. The scales are related but not interchangeable. See §2.

**Mismatch with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency is credited according to the person's share in the decision (PD.FORM.089 §13.1, general rule 1). The Profiler's current `agency_idx` is a composite of activity and regularity, not a measure of agency (§5.2, card 2). Events do not identify the initiator. “Shapes the agenda for the inner circle” describes scope (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** How well a person keeps attention and work on the chosen focus and returns to it after a distraction. This applies within a slot and across a day, week, month, quarter, and year. The point is not “I work a lot,” but “I keep my focus, notice when I lose it, and return to it.” Composure does not measure state management, which belongs to productive state (FORM.038), or hours, which belong to regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What to observe in a graduate:**
- Reliably maintains the quarterly focus (level ≥3 in the quarter window for two consecutive quarters, PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses stop moments as a skill rather than as a conscious effort.
- Returns to the chosen focus within one day of a disruption (FORM.080 §7).
- Changes the plan for the period deliberately and records why.

**Relationship to CHR.001:** Corresponds to CHR.W.005 (volitional: focus on the task) and relates to the FORM.089 `cp.rhy` and `cp.skl` views. RCS measures rhythm and self-development mastery. Composure here is a sustained, observable manifestation of attention control. The transition gate requires maturity in both measures, but the scores do not substitute for each other.

**Note on the two meanings.** The pack uses “composure” for (a) the M1 set of methods (FORM.080 §3.1), diagnosed through `cp.rhy` and `cp.skl`, which describe what I *do* to manage attention; and (b) the characteristic in this card, the observable *capability* to manage attention. The two can diverge, and the profile must show that divergence. Mastering the methods does not guarantee that someone applies them reliably in a difficult situation.

#### 4. Regularity (gate)

**Definition.** Sustaining a rhythm of method-based work. One productive week is not enough: the pattern must hold for 12+ weeks. See FORM.001 §4.1 (“Development rhythm without heroics”) and FORM.003, stages 4–5.

**What to observe in a graduate:**
- Sustains ≥10 hours per week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to travel, illness, or a crisis without losing it.
- Works independently for four weeks without an external assignment (FORM.001 §5.5 C).
- Has at most one disruption per month and recovers within one day.

**Relationship to CHR.001:** New, with no direct correspondence. It derives from M1 and M2 in that it measures *stability over time*. The distinction from composure was clarified on 17 November 2026 (PD.FORM.145 §2). Composure means maintaining the chosen focus in windows from a slot to a year. It includes consistently making a slot for something new, regardless of the number of hours. Regularity measures the hours and stability of the rhythm over 12+ weeks. This replaces the earlier distinction between “composure = immediate (current week)” and “regularity = baseline (4–12 weeks).” The window does not distinguish them: composure also has windows longer than a week.

**Antipattern:** “I do it every day” ≠ regularity if it takes heroics. Regularity means building the rhythm into the way work is organized, with support from methods and the environment.

**Clarification on 21 November 2026.** The decision on 20 November 2026 counted only development hours toward regularity: study and work that the person marks as practice of a method they are mastering, within a development slot. The ≥10 hours per week threshold applies to development hours. “Time in IWE” is a separate indicator for all work time in IWE. It appears alongside the profile but is not a characteristic and does not count toward the stage or the graduate gate. The scale specification (Part 8, following the independent check on 20 November 2026) classifies “four weeks of autonomy without an external assignment” as a sign of agency, not regularity. Disruptions and the number of weeks without them signal composure. The carrier is the person (PD.FORM.089 §13.1, general rules): parallel agent conversations do not multiply the person's hours.

#### 5. Production capacity (gate)

**Definition.** The capability to carry a task through to an artifact (work product). The point is to close the task with a result, not just start it or think about it. FORM.001 §4.6 and §5.5 A: “≥1 project completed with a result,” “pack with ≥10 peer-reviewed entities.”

**What to observe in a graduate:**
- Sustains ≥3 work products per month (FORM.080 §§7–8).
- Has a peer-reviewed pack with ≥10 entities.
- Operates an autonomous IWE with four architectural views: systems, descriptions, roles, and artifacts (FORM.001 §5.5 B).
- Has at least one artifact checked externally or reused in a personal project. Sharing an artifact through mentoring, a post, or a talk can provide alternative supporting evidence, but it is not mandatory for the gate.

**Relationship to CHR.001:** New, with no direct correspondence. This characteristic combines M1, M2, and M4: composure to follow through (M1), IWE protocols to document the result (M2), and systems analysis to improve the quality of the analysis (M4). At stages 1–3 it appears only in part. At stages 4–5 it is standard behavior.

**Note.** Do not confuse this with productivity (#6). Production capacity asks *whether the person finishes artifacts at all* (a 0–5 range from “0 work products per month” to “5+ work products per month consistently”). Productivity asks *how much value the person produces per unit of time* (the density of valuable work within a slot).

**Range (21 November 2026; scale model decided on 17 November 2026).** The scale runs from 0 to 5, and “no data” is a separate label. The rubric below still uses 1–5, and the gate check accepts only integers from 1 to 5. How the 0–5 scale maps to the gate still requires calibration. The carrier is the person: they decide whether something is ready and accept the result. How much they complete with their AI environment is an indicator for the person + AI environment pair, not the person's level. The carrier has its own field. The decision on 20 November 2026 (item 7a) specified that scope is recorded as an integer from 1 to 6.

#### 6. Productivity (supporting)

**Definition.** The amount of valuable work per unit of time. This relates to productive state (FORM.038) and the golden-hour rule: do important work when your state supports it, not just “when there is time.”

**What to observe in a graduate:**
- Uses the golden-hour rule deliberately (FORM.038 §4.1).
- Uses self-observation to distinguish working with sufficient energy from working while depleted.
- Schedules complex work products (M4 analyses, original artifacts) for the golden hour rather than leftover time.
- Can ask “Did I finish today's work to a good standard?” rather than just “Did I finish?”

**Relationship to CHR.001:** New, with no direct correspondence. CHR.K.002 “Intellectual Development” is related but broader. Productivity derives from M1 (state management) and M4 (fitness of the method for the task). It does not block the transition. A supporting profile target of ≥3 shows that the person *can* manage productivity without having to demonstrate the maximum.

**Antipattern:** “Many hours in WakaTime” ≠ productivity. Productivity is value per unit of time, not hours worked.

**Two carriers (recorded on 21 November 2026).** The pilot distinguished productivity for the person from productivity for the pair, identified an external sign of value, and specified a personal scale of 0–5. The two measures are separate. The following interpretation of the scale specification (Part 9.6) is subject to the pilot's revision. For the person + AI environment pair (the carrier has its own field), measure the share of hours spent over 4–8 weeks on products with an external sign of value: acceptance, use, or external checking. For the person, use the club's 0–5 productive state scale (scale specification, entry B). PD.FORM.038 currently describes it differently; update that description after the pilot's step 2. A “now” rating remains a state; the characteristic is the person's typical level over 4–8 weeks. The signs above (golden hour, working with sufficient energy) describe management of productive state and belong to the management scale (scale specification, Part 10), not to value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The capability to mobilize and reallocate resources such as time, budget, mentors, and community for specific tasks. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2 (“Mobilization” column). The availability of and access to resources and tools describe how well equipped the person is (clarified on 21 November 2026). The earlier reference to a CSLC scale from “Scarcity” to “Surplus and diversification” in PD.FORM.062 pointed to a scale that does not exist there.

**What to observe in a graduate.** A task requires a resource, and the person actually secures or reallocates it. Mobilization speed measures the time from the decision to the actual use of the resource (PD.CHR.008 §3). Budget, mentors, communities, and available tools describe the conditions in which the person acts.

**Relationship to CHR.001:** Direct correspondence to CHR.K.004. On 21 November 2026, the definitions in CHR.K.004 and PD.CHR.008 §1 were aligned around mobilization.

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, environment, and geography. The supporting profile target of ≥3 shows that a person can mobilize resources, but the absolute level can vary. A score below 3 does not block stage 5, but it requires an explicit plan for working with resources.

#### 8. Stress resilience (supporting) — added as the eighth characteristic

**Definition.** The capability to regain equilibrium after a disruption such as stress, failure, or conflict. See the roly-poly toy model (PD.CHR.002). The measure is not the absence of a reaction, but the speed and reliability of recovery. **Clarified on 21 November 2026.** The decision on 20 November 2026 specified recovery time on the PD.CHR.002 scale as the measure. GAD-7 anxiety is an accompanying indicator, not the measure. The scale specification (Part 9.1, following the independent check on 20 November 2026) distinguishes an emotional disruption from returning after fatigue or a break, which reflects work capacity (PD.CHR.009). Stop moments are a method, not a measure. Keeping the week's focus despite a disruption is composure.

**What to observe in a graduate:**
- Recovers from a serious disruption within minutes to an hour (PD.CHR.002 §3, idx 4–5).
- Keeps the week's plans on track. This describes composure and accompanies the highest level on the PD.CHR.002 scale.
- Uses stop moments. This shows use of the method.
- Does not carry emotions from one role into another (PD.FORM.031).

**Relationship to CHR.001:** Direct correspondence to CHR.K.003 (stress resilience) and PD.CHR.002 (emotional stability as its operational manifestation).

**Why it is eighth and why it is supporting.** Stress resilience became the eighth characteristic on 4 May 2026. Personal Development does not *produce* stress resilience directly. Mature M1 methods (stop moments and routine), separation of roles (FORM.031), and a resource base *support* it. The target of ≥3 means recovery in hours, not days. A shortfall below 3 carries a risk of losing progress and must appear in the development plan, but it does not block the transition on its own.

---

### 3.3 Time horizons for emergence (FPF C.27)

> Added on 11 May 2026 in line with FPF Temporal Claim Adequacy. Each characteristic develops on its own timescale. A claim that “the characteristic has emerged” does not mean the same thing across characteristics. State the time horizon explicitly.

| Characteristic | Typical time to emerge | Note |
|---|---|---|
| 1. Clarity | First weeks to months (layers: memes → systems explanations → transdisciplinary thinking) | The first layer develops quickly; the third takes longer. |
| 2. Agency | Several months to six months | Requires many completed cycles of “initiate → follow through.” |
| 3. Composure | 4–12 weeks for slot and day windows; longer for windows of a week or more (PD.FORM.145) | Establish M1 methods within a quarter; maintain quarterly focus for two consecutive quarters. |
| 4. Regularity | Sustained over 12+ weeks (a quarter) | By definition, it measures stability over time. |
| 5. Production capacity | Several months to six months | Demonstrated by 3+ work products per month. |
| 6. Productivity | Six months or more | Requires mature M1 and M4. |
| 7. Resourcefulness | Varies with external factors | Supporting target ≥3. A shortfall appears in the profile and affects recommendations but does not block stage 5. |
| 8. Stress resilience | A year or more | Requires repeated disruption → recovery cycles with measured recovery times. |

**Implications.**

1. **Do not interpret the early absence of a characteristic as regression.** If production capacity has not emerged by week 8 and normally takes months, that is expected, not a warning sign.
2. **Dunning–Kruger effect on calibrated confidence (agency).** From several months to six months, expect a Dunning–Kruger dip: early confidence (R in B.3) → a drop as clarity grows and the person realizes how much they do not know → a return to calibrated confidence (F). The dip is a structural phase, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse a stage transition with a characteristic's time horizon.** The move from Disciplined to Proactive (FORM.080 §7.1) is a specific event. Before it, the characteristics develop gradually on different timescales.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|------------------------------|----------|
| Clarity | Broader than CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | New |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | Existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | Existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | New |
| Production capacity | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | New |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | New |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (work environment context) | Existing |
| Stress resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (rhythm stability context) | Existing |

A relationship indicates correlation and a source for calibration. It does not mean that a 093 index equals an RCS measure.

**Conclusion:** Four characteristics (agency, composure, resourcefulness, and stress resilience) already exist in the pack as cyber characteristics or volitional characteristics. This document adds four Personal Development program characteristics: clarity, regularity, production capacity, and productivity.

### 4.2 Location of each characteristic in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calc engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calc engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calc engine, using M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calc engine, using a 12-week rolling window |
| Production capacity | `Memory.Derived.graduate_profile.production_capacity_idx` | Calc engine, using work product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calc engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | The Profiler writes a technical indicator of active days. There is no confirmed source of mobilization observations yet (§5.2, card 7). |
| Stress resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | The Profiler leaves the field empty. There is no source of recovery time observations yet (§5.2, card 8). |

> **Boundary:** Definitions and scales (this document) belong to **Persona** (writer: the methodologist). Index values for a specific person belong to **Memory.Derived** (writer: the platform). Distinction HD #27.

---

## 5. Measurement formulas (A2)

> **CSLC principle (FPF A.18).** Each formula specifies a **C**haracteristic (name), a **S**cale (type), **L**evels (rubrics 1–5), and **C**oordinates (anchors). Each baseline formula specifies its data sources, smoothing window, and rule for converting the result to an index.

### 5.1 General principles

**Two-layer architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automatic layer** (continuous, daily from events) — Activity Hub, WakaTime, Git, AI chats.
- **Self-report layer** (periodic, every 2–4 weeks) — bot surveys, including self-assessments of clarity and agency. The observation sources for resourcefulness and stress resilience are described separately (§5.2, cards 7 and 8).

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# Invariant:
auto_weight + self_weight == 1.0
```
- At early stages (1–2), `self_weight ≈ 0.7` and `auto_weight ≈ 0.3` because automatic data is sparse.
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3` because there are enough artifacts.
- The proposed productivity measure retains a self-report weight of `self_weight ≥ 0.5`. Weights for resourcefulness and stress resilience remain open until their sources are checked (§5.2, cards 7 and 8).

**Baseline window:** Use a rolling average of 4–8 weeks for composure and productivity, 12 weeks for regularity and production capacity, and four weeks for the remaining characteristics. See PD.FORM.088 §2.1 (current value ≠ baseline).

### 5.2 Formulas by characteristic

#### 1. Clarity (clarity_idx)

**Scale:** Ordinal, 1–5.

**Rubrics (CSLC Levels):**

| Idx | Operational baseline indicators (4+ weeks) |
|-----|---------------------------------------------|
| 1 | Uses everyday narratives. Does not distinguish system from process or role from role performer. Does not recognize their assumptions. |
| 2 | Applies 2–3 basic distinctions (D.139, D.140, D.141) to familiar tasks. Starts to notice their assumptions. |
| 3 | Applies 5–7 distinctions in new contexts. Articulates the “why” for a project. Notices contradictions in their assumptions. |
| 4 | Asks four questions (why/what/when/how) in both directions for significant tasks. Applies distinctions automatically. |
| 5 | Creates new distinctions and justifies them with a distinction, test, and example. Teaches others to carry out systems analysis. |

**Automatic composite:**
- Share of work product contexts that explicitly state the “why,” the system of interest, or the roles, out of all work products for the period.
- Use of distinctions in captures, Fleeting Notes, and posts (NLP classifier based on 60+ D.* / FPF.* labels).
- Quality of systems analyses in work product contexts, calibrated against the `cp.int` rubric. Use `bh.awr` as a behavioral proxy, not as a ready-made clarity index.

**Self-report composite:** Three questions in the periodic survey:
- “Describe your last important task in terms of roles, boundaries, and the system's promise” (score the structure of the answer from 1 to 5).
- “What assumption did you revise in the past month?”
- “What four questions do you ask before starting a new project?”

**Activity Hub sources (events):**
- `learning.domain_event` types `wp_context_created` and `wp_context_closed` — the payload indicates whether the “why” and “system of interest” sections are present.
- `learning.domain_event` type `capture_created` — language analysis.
- `learning.domain_event` type `survey_response` — self-report.

#### 2. Agency (agency_idx)

**Scale:** Ordinal, 1–5. Calibrate against the `cp.agt` rubrics in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Do not use them as exact substitutes for `agency_idx`.

**Current calculation.** The Profiler calculates an activity and regularity index from slot regularity, activity, learning, responses to notifications, and length of participation. If no data is available, it writes 1. PD.FORM.089 §13.1.2 describes this calculation separately from the agency measure. The `wp_created` event records work product creation. It does not yet have a confirmed “who decided” attribute.

**Proposed automatic composite:**
- Share of work products the person independently decided to create. This requires evidence of who made the decision. Until an agreed source exists, the indicator is “no data.”
- Share of sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a dissatisfaction in a note to starting a work product that addresses it (timely action).

**Self-report composite:** One or two questions in the periodic survey plus analysis of the bot's FSM state (whether the person responds to nudges or starts conversations).

**Activity Hub sources:**
- `wp_created` — records work product creation. The owner of the related work defines and coordinates the decision authorship event schema. The contract needs to distinguish three cases: the person decided independently, accepted an agent's suggestion, or revised an agent's suggestion. The profile data contract v0.4 describes evidence storage.
- `session_start` with `entry_point`.
- `notification_responded` (candidate source; its relationship to `bh.agn` requires calibration).

#### 3. Composure (composure_idx)

**Scale:** Ordinal, 1–5. Calibrate against the `cp.rhy` and `cp.skl` rubrics in PD.FORM.089 §4 without substituting them for the separate composure characteristic. The automatic layer carries more weight than self-report in the transition profile.

**Target model (hypothesis dated 17 November 2026):** PD.FORM.145 specifies a composure level of 0–5 in each window, from a slot to a year. The composite below is a proposal pending calibration. Under the target model, weekly hours measure regularity, not composure (card 4). Day Open and Day Close signals provide context rather than a level anchor. The self-report question about planning for one's state belongs to productive state (PD.FORM.038).

**Current calculation (checked on 21 December 2026):** `activity-hub/dt_calc.py` calculates the indicator from days with practice, not hours or Day Open events. The list below describes the proposed composite, not the actual calculation. The current input signal matches regularity and does not measure the target composure characteristic.

**Proposed automatic composite:**
- WakaTime + LMS events: hours per week spent on Self-Development Methods (`marathon_step`, `training_attempt`, focus sessions).
- Regularity of Day Planning: share of days with Day Open (`day_open`) and Day Close (`day_close`).
- Recovery after a disruption: time from a `streak_broken` event to resuming the rhythm (median of the last three disruptions).

**Self-report composite:** Two questions in the periodic survey (use of stop moments and planning for one's state).

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed` — hours spent using methods.
- `day_open`, `day_close` — Day Open and Day Close. The slot time record is separate (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the person has mastered their IT setup).

#### 4. Regularity (regularity_idx)

**Scale:** Ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|----------------------------------------------|
| 1 | Chaotic pattern. Bursts of activity of up to a week, followed by a long gap. |
| 2 | Bursts of activity of 2–4 weeks, then a disruption of 2–3 weeks. Tries to recover. |
| 3 | Sustains ≥6 hours per week for 8+ weeks out of 12. A disruption lasts 1–1.5 weeks; recovery follows a nudge. |
| 4 | ≥10 hours per week in 11 of 12 weeks. Disruption lasts ≤1 week. Adapts to circumstances such as vacation or illness while maintaining a minimum. |
| 5 | ≥10 hours per week in all 12 weeks, plus four weeks of autonomy. Adapts to any context without losing the rhythm entirely. |

**Mismatch (21 November 2026).** “Four weeks of autonomy” at index 5 and the “four-week autonomy” item below are signs of agency, not regularity. Only development hours count (card 4, §3.2). The rubric remains until it is replaced in line with the scale specification (Part 8). The code does not use it: the Profiler uses the share of active days.

**Automatic composite (dominant; narrowed by decision R2 in `PD.FORM.089 §13.3` on 13 September; an independent check clarified the basis on 14 September).** Regularity and composure (#3) used overlapping inputs. As of 21 December 2026, the code calculates composure from days with practice. It therefore reproduces regularity rather than merely using a different window for hours. The narrower proposal includes only elements not covered by composure:
- 12-week rhythm stability: a proposed indicator based on hours spent using methods and `slot_regularity`, checked against the FORM.089 §12 `bh.sys` and `bh.stb` standards. The current composure calculation uses days with practice rather than this signal and therefore reproduces regularity. In the target model (PD.FORM.145), composure measures whether a person maintains the chosen focus across windows from a slot to a year.
- The former “four-week autonomy” rubric belongs to agency (§5.2, card 2). Observing it requires an agreed “who decided” attribute. The fact that a work product was created does not establish autonomy on its own.

**Self-report composite:** One question in the periodic survey about how the person adapted their rhythm to circumstances in the past month.

**Activity Hub sources:** The proposal uses hours spent using methods and planning data. The current composure calculation uses days with practice. The aggregation window alone does not distinguish the characteristics in the PD.FORM.145 target model.

**DDL dependency:** The 12-week calculation needs a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` is part of this (§5.5).

**Unaffected by this revision:** The `≥4` threshold and the structure of the 4→5 gate calculation (§5.4). Decision R2 redefines regularity and its input signals, not the thresholds or the transition formula.

#### 5. Production capacity (production_capacity_idx)

**Scale:** Ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|----------------------------------------------|
| 1 | Produces no artifacts or one low-quality artifact in a quarter. Starts work products but leaves them unfinished. |
| 2 | One work product per month at minimum quality. Artifacts are rough and have not undergone peer review. |
| 3 | Two work products per month. Starts a pack (≥3 formalizations). Finishes artifacts, but their quality needs improvement. |
| 4 | Sustains 3+ work products per month. The pack has ≥10 entities. At least one artifact passes an external check or is reused in a personal project. Sharing with others can provide alternative supporting evidence but is not mandatory. |
| 5 | 3+ work products per month, a peer-reviewed pack, autonomous IWE (four architectural views), and ≥1 project completed with an external result. |

**Automatic composite (dominant):**
- Work product closure rate: `wp_closed` events per month (median over three months).
- Pack metrics: number of formalizations (pack repository commits + lint status).
- IWE maturity: artifact from `audit-installation` runs (Inventory, MCP, and ritual components).
- Git activity in DS repositories: commit quality (check a sample once per quarter).

**Self-report composite:** Two questions in the periodic survey: What artifact did you finish? Where did someone check it, or where did you reuse it? Ask about sharing separately as a supporting sign. Its absence does not lower the mandatory metric.

**Activity Hub sources:**
- `wp_created`, `wp_closed` — work product creation and closure events. Verify the source names for pause and archive events before adding them to the calculation.
- `pack_entity_created`, `pack_entity_peer_reviewed` — pack metrics (new events that do not yet exist).
- `audit_installation_completed` — IWE maturity.

**Dependency:** The system does not yet write `pack_entity_*` events. Add these event types for the Calc engine.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** Ordinal, 1–5.

**Rubrics:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|---------------------------------------------|
| 1 | Schedules complex tasks at any time and does not manage their state. Often forces themselves to work. |
| 2 | Notices the link between state and work. Occasionally moves complex tasks to the golden hour. |
| 3 | Uses the golden-hour rule deliberately. Takes their state into account when distinguishing important work from urgent work. |
| 4 | Consistently handles complex work products during the golden hour. Reschedules work rather than doing it while depleted. |
| 5 | Plans the day's workload to match their state. The DayPlan accounts for expected energy levels. |

**Mismatch (21 November 2026).** The rubric measures management of productive state (matching the task to one's state). It belongs to the management scale and does not measure value per unit of time as defined in card 6. For the two productivity measures, see §3.2, card 6. The rubric remains until it is replaced in line with the scale specification (Part 9). The code does not use it: the Profiler uses the share of days with Day Open.

**Automatic composite:**
- Alignment of demanding work products (`wp_class = problem-framing` / `open-loop`) with golden-hour windows (DayPlan markers).
- Share of “productive” days (FORM.038 §3), based on Day Open self-assessments.

**Self-report composite (dominant, 0.6):** Two questions in the periodic survey plus a daily mood check in Day Open.

**Activity Hub sources:**
- `wp_started_at` matched against `golden_hour_window` from `day-rhythm-config`.
- `day_open_self_rating` — productive state for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Measure and scale.** Resource mobilization on the [PD.CHR.008 §2 scale](../characteristics/PD.CHR.008-resourcefulness.md#2-cslc-description-fpf-a18), from 1 to 5. The old rubrics and questions about time, money, mentors, communities, and tools described availability and access. The supporting profile target remains ≥3. The owners of the related work maintain the observation labeling procedure and calibration.

**Current calculation (checked on 22 December 2026).** The Profiler records a separate technical indicator based on WakaTime active days. Its relationship to the capability to mobilize resources is not yet confirmed. PD.FORM.089 §13.2 describes the status of the observation source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1506).

**Proposed evidence collection.** The research scale specification (§9.3) proposes observing instances of resource shortages: what the person lacked, what they decided, which resource they used or reallocated, and when. Test collection, labeling criteria, and use in self-assessment in a trial.

#### 8. Stress resilience (stress_resilience_idx) — supporting

**Measure and scale.** Recovery time after an emotional disruption on the [PD.CHR.002 §3 scale](../characteristics/PD.CHR.002-emotional-stability.md#3-cslc-description-fpf-a18), from 1 to 5. The GAD-7 anxiety questionnaire provides an accompanying indicator. Stop moments indicate use of a method. Signs of returning to a rhythm after a break describe work capacity and composure (§3.2, card 8).

**Current calculation (checked on 22 December 2026).** The Profiler leaves the stress resilience field empty (PD.FORM.089 §13.2). The old weights for the survey and automatic indicators belong to a proposed measure with no confirmed source. [Current calculation](https://github.com/aisystant/activity-hub/blob/79bd1489059c045cc7892b377bcf8cac1a518205/activity_hub/profiler/dt_calc.py#L1516).

**Proposed evidence collection.** The trial needs observations of emotional disruption and the time it takes to regain working equilibrium. Check source reliability and the labeling procedure separately (§10, item 5).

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
    gate_profile_confidence: low | medium | high,       # Only the 5 mandatory characteristics; low if N<2 in any gate dimension
    supporting_profile_confidence: low | medium | high  # Only the 3 supporting characteristics; diagnostic, does not block the gate
}
```

Calculate confidence separately for the mandatory and supporting profiles. A lack of evidence for productivity, resourcefulness, or stress resilience cannot lower `gate_profile_confidence` and thereby block stage 5.

The Calc engine calculates the profile weekly (Sunday at 11 p.m. Moscow time) from:
- `learning.domain_event` (Activity Hub)
- `learning.weekly_hypothesis` (new table, see §5.5)
- `learning.daily_plan` (new table, see §5.5)
- Self-report survey responses (`survey_response` events)

For the gate, the profile is fresh for eight days after `computed_at`. The extra day allows for a delay in the weekly calculation without allowing indefinite use of an old profile. An older value requires recalculation and gives `indeterminate`.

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
)  # Deprecated Boolean alias; the tri-state status is the normative interface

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

`supporting_profile_ok` and `supporting_profile_confidence` appear in the diagnostic report and inform recommendations. They do not contribute to `transition_profile_ready`. `metric_gate_status` distinguishes an unmet threshold from an inability to assess the profile. A missing profile, a `NULL` or invalid mandatory metric, confidence outside `medium|high`, or an outdated calculation gives `indeterminate`, not a pass. `real_change_gate_status` also has three states. Missing evidence or collection still pending (`not_started`/`in_progress`) gives `indeterminate`. Explicit rejection (`gate_not_passed`) or invalid evidence from completed collection gives `not_passed`. Only completed, valid evidence with a `gate_passed` decision gives `passed`. A known failure in either check takes precedence over uncertainty in the other. If the result is `indeterminate`, the final Boolean field remains `NULL`. The new `transition_profile_ready` field indicates that the Proactive Learner profile is ready for use in the combined stage 5 gate. It does not indicate an actual transition to Work Development. The old `graduate_ready` name remains as a deprecated alias until consumers migrate. PD.FORM.089 §5.2 determines the final stage 5 result by adding the combined RCS gate to this profile.

| Evidence status | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and fresh | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but the scope, confidence, dates, or required text are invalid | `not_passed` |

### 5.5 DDL dependencies (for Calc engine v2.0)

> This section specifies the pack's *data schema requirements*. A separate task covers migration implementation in the tracking database repository (Neon `learning`).

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: which value in the RCS profile or graduate profile the user plans to improve. It provides data for calibrating formulas and auditing the effects of levers.

```sql
CREATE TABLE learning.weekly_hypothesis (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    week_start DATE NOT NULL,
    week_iso INT NOT NULL,                  -- W17, W18 ...
    target_lever VARCHAR(16) NOT NULL CHECK (target_lever IN ('W', 'M1', 'M2', 'M4', 'resources')),
    target_characteristic VARCHAR(32) NOT NULL,  -- 'clarity' | 'composure' | 'regularity' | ...
    hypothesis_text TEXT NOT NULL,           -- Natural language
    expected_idx_delta SMALLINT,             -- Expected increase, 0..2
    actual_idx_delta SMALLINT,               -- Actual increase (recorded at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** Supports pilot validation of the lever matrix (§6): does applying lever L actually improve characteristic C after N weeks?

#### `learning.daily_plan`

Stores the Day Open plan and the record of its execution at Day Close. It provides data for measuring regularity and productivity.

```sql
CREATE TABLE learning.daily_plan (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    plan_date DATE NOT NULL,
    is_strategy_day BOOLEAN DEFAULT false,
    open_completed_at TIMESTAMPTZ,
    close_completed_at TIMESTAMPTZ,
    planned_slots_count SMALLINT,            -- Number of planned slots
    executed_slots_count SMALLINT,           -- Number of closed slots
    self_rating_state SMALLINT,              -- 1-5: productive state in the morning
    self_rating_outcome SMALLINT,            -- 1-5: quality of the result in the evening
    golden_hour_used BOOLEAN,                -- Whether the golden hour was used for demanding tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** Provides input for composure, regularity, and productivity. Some of the data already exists in `learning.domain_event`. This table aggregates it for fast baseline calculation.

> Implementation is a separate task: migrations in `DS-IT-systems/learning-db` or an event-gateway projection. It does not block the lever matrix (§6), but the regularity and productivity formulas in §5.2, items 4 and 6, need it.

---

## 6. Lever matrix (A3)

> **Principle.** Levers do not affect all characteristics equally. The matrix records **hypothesized links between levers and characteristics** that need validation. Impact: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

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

**A bottleneck in characteristic C → choose a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (pack formalizations) | M1 (composure methods do not help here) |
| Agency | W (“world as a system, self as an actor” phase) | M2 (environment that supports initiation), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected Time Budget) | W, M4 |
| Regularity | M1 + resources (Time Budget protection, environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Production capacity | M2 (IWE pipeline) + M4 (quality of analysis) | M1 (follow-through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (fitness of the method) | M2, resources | W |
| Resourcefulness | External resources (Work Development / Partnership Development programs) | M1 (slot protection), M2 (agents) | W, M4 |
| Stress resilience | M1 (stop moments, routine, FORM.024) | W (roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention antipatterns

| Antipattern | Description | Symptom |
|-------------|-------------|---------|
| **“Target the characteristic directly”** | Treat “improve composure” as a goal in itself and provide motivational reading. | The learner consumes content, but behavior does not change (PD.FAIL.055, Knowledge Without Compilation). |
| **“Use the wrong lever”** | Try to improve clarity by assigning more M1 composure methods. | Hours increase, but clarity does not. The learner needs W + M4. |
| **“Start with everything”** | Apply five levers at once. | Focus is spread too thin, and nothing reaches its target baseline. |
| **“Move on without M1”** | Assign M4 (systems thinking) when M1 is below target. | Systems analyses happen occasionally and do not become part of regular practice. |

### 6.4 Hypotheses for validation

> **Reformulated on 11 May 2026 using FPF C.28 CausalUse-CAL.** Each hypothesis H1–H5 has a rung-2 (interventional) formulation. **The initial evidence basis** is `observationalAssociation` (rung 1): observations from the pilot cohort. Supported and unsupported uses are explicit to prevent use collapse.

| Hypothesis (rung-2 formulation) | Rung-1 formulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. Exposure to the W learning track improves clarity after 4–8 weeks. | `exposure_W` in `weekly_hypothesis` **correlates** with the change in `clarity_idx` after 4–8 weeks. | observationalAssociation | Plan an experiment. | Make a causal promise about the result. |
| H2. Exposure to the M1 learning track improves composure and regularity. | The time from `exposure_M1` to a change in `composure_idx` or `regularity_idx` **differs statistically**. | observationalAssociation | Plan an A/B test and calibrate expectations. | Automatically recommend an intervention with a deadline for results. |
| H3. M2 does not improve production capacity without sufficient M1 exposure. | Subgroups with preregistered `exposure_M1` doses differ in their `production_capacity_idx` change after `exposure_M2`. | observationalAssociation | Design an interventional test. | Treat learning exposure as an RCS baseline. |
| H4. Stress resilience is related to M1 and W exposure and to resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | Calibrate the §6.1 matrix. | Make a causal recommendation without an intervention. |
| H5. The effect of W may be nonlinear. | The change in `clarity_idx` differs across preregistered ranges of `exposure_W`. | observationalAssociation | Look for a threshold for a future test. | Use `W=3` as an RCS field or a causal trigger. |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** Always state the rung when reporting a result. “H1 is confirmed” is acceptable only if the evidence matches the rung of the claim.
2. **Do not conflate evidence types.** Observational data is not interventional data. Moving to rung 2 requires an A/B experiment or an identifiable estimate (for example, using the front-door criterion). Until then, the claim stays at rung 1.
3. **Do not extend the use of a result without evidence.** A result used to calibrate the §6.1 matrix does not automatically become a Tailor recommendation. Interventional evidence is required to expand its use.
4. **Preregister the test.** Record the hypothesis, metric, sample, and observation period before testing. Post-hoc analysis does not turn rung 1 into rung 2.

### 6.5 State-of-the-art methods that implement levers

> **Status: rung-1 candidates pending calibration.** Supported use: suggest a method in a personal guide (“Try method M as a way to apply lever L”). Unsupported use: make a causal promise (“M will improve characteristic C”). See DP.SC.195 for where to maintain the methods and how to reference them.

| Characteristic below target | Lever (§§6.1–6.2) | Candidate state-of-the-art methods (rung 1) |
|---|---|---|
| Clarity | W + M4 | Systems analysis of the situation (assemble a system description and a stack of models); work with memes (PD.CAT.001) |
| Agency | W | “World as a system, self as an actor” phase (FORM.080 §3); distinguishing a role from its role performer (FORM.031) |
| Composure | M1 | Composure methods (FORM.034); stop moments and routine (FORM.024) |
| Regularity | M1 + resources | **Added on 15 July 2026:** implementation intentions (Gollwitzer, d=0.65); WOOP / mental contrasting (Oettingen); event-based rather than time-based cues (Einstein & McDaniel, prospective memory); precommitment with an external witness (Ariely & Wertenbroch 2002); temptation bundling (Milkman); the “motivation × ability × prompt” model (Fogg); environmental cues (Wood); self-forgiveness after a lapse (Wohl 2010). Counter-memes: SA.CAT.001 M-123–M-127, umbrella P-051. **Antimethod:** “willpower / ego depletion.” A preregistered replication did not find the effect (Hagger et al. 2016). |
| Production capacity | M2 + M4 | IWE Work Rhythm (ORZ) pipeline; decomposition cascade; deliberate practice of a domain skill (see FORM.105 §10, family D) |
| Productivity | M1 + M4 | Golden hour (FORM.038); fitness of the method for the task |
| Resourcefulness | External resources | Work Development / Partnership Development programs; slot protection (M1) |
| Stress resilience | M1 + W | Stop moments and routine (FORM.024); using roles to create distance (FORM.031) |

**Separate entry: response to a lapse (not a growth characteristic).** The FPF check of D-063 distinguishes the lapse and attribution nodes (13–14): they concern how a person explains a lapse to themselves, not how a capability grows. In the standards registry (FORM.105 §10), this is the family A entry “response to a lapse.” Treating a missed instance as distinct from a lapse, and practicing self-forgiveness (Wohl 2010), help the person resume after a missed instance. They do not directly improve a profile characteristic.

**Boundary of practice.** A plateau in regular practice without deliberate work is the Practice Without Deliberate Work antipattern (PD.FAIL.079). The practice is stable, but the result does not change for years. Work on a specific weakness and get immediate feedback. For the limits of applicability, see Macnamara 2014: approximately 12% of the variance in performance.

---

## 7. Proactive Learner profile gate: two criteria (A4)

> **Two conditions are mandatory:** the metric gate for five characteristics and a confirmed real-world change. These are the two PD.FORM.093 checks within the full 4→5 transition gate (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): metric profile meets the baseline thresholds

All five gate characteristics (clarity, agency, composure, regularity, and production capacity) must have a baseline of ≥4. `gate_profile_confidence`, calculated from these five alone, must be at least medium. With `gate_profile_confidence=low`, the result is indeterminate. The gate does not pass until enough evidence is available for the mandatory characteristics. The three supporting characteristics (productivity, resourcefulness, and stress resilience) and their separate `supporting_profile_confidence` appear alongside the gate but do not block it. Their baseline target is ≥3.

See §5.4 (composition rule). This gate checks **observable Proactive Learner profile characteristics**. It does not replace the combined `bh + cp` RCS gate in PD.FORM.089.

**Relationship to the dual FORM.089 RCS gate:** RCS combines the `bh` behavioral signal and the `cp` confirmation of potential. Gate 093 checks the characteristics the person demonstrates. These complementary checks all contribute to the complete 4→5 transition gate. None replaces another.

### 7.2 Condition (2): the candidate produced a real-world change

**Requirement.** The stage 5 candidate presents at least one example of **a real-world change they produced at activity scale 2 or higher** (PD.FORM.090; the minimum is the Inner Circle) in the past three months. The change must be:
- **Concrete** (an artifact, an event, or a change in another person's behavior, not an intention).
- **Produced by the person** (not inherited or handed over from elsewhere).
- **Verifiable** (the person can point to a witness or an artifact in the physical world).

**Activity scale boundary (PD.FORM.090):**
- Level 1 (Self) — a change in daily routine, a mastered method, or a restored habit remains important evidence of development, but it does not pass the 4→5 gate on its own.
- Scale 2 (Inner Circle) — the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples: teaching someone a method, agreeing on a new way to interact, or resolving a longstanding conflict by analyzing the roles. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on the culture remain strong supporting signs, not separate mandatory conditions (PD.FORM.003 §3). Changes at scales 3–6 also meet the scope condition.

**Diagnostician procedure (≤3 questions):**

**Q1 (opening question).** “Tell me about one *real* change you made in the past three months that affected at least one person besides you. Not something you decided to do, but something you actually did. What was it like before, what changed, who did it affect, and who or what artifact can confirm it?”

Listen for specifics such as dates, artifacts, and names rather than vague claims.

**Q2 (follow-up).** “What exactly did you do? Which action or practice produced that result? Can you apply it with other people, or does it only work in this particular case?”

Listen for a mastered method that can be repeated rather than a lucky one-off.

**Q3 (validation, optional if Q1 and Q2 are ambiguous).** “Who among the people affected can confirm that the change happened? What would they say if asked?”

Listen for a real witness. Note if the person cannot identify one when asked.

**Diagnostician decision:** Before assessing confidence, check two mandatory conditions: `scope_level` is an integer from 2 to 6, and the change occurred within the past three months. If either condition fails, the gate does not pass, regardless of how convincing the account is.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specifics in Q1 + repeatability in Q2 + a witness in Q3 | Gate (2) passes ✅ |
| **medium** | Specifics in Q1 + repeatability in Q2 (Q3 is not asked or gives limited confirmation) | Gate (2) passes ✅ (minimum) |
| **low** | Q1 is vague, scope is Self only, the change is more than three months old, or Q2 indicates a one-off | Gate (2) **does not pass**. Stage 5 remains unconfirmed. Historical `attained_stage` remains at least 4, while `current_stage` uses fresh RCS data and can be lower. |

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

Until the dialogue is complete, the record is absent or has `collection_status ∈ {not_started, in_progress}` with no final decision. This means “evidence not yet collected” (`indeterminate`), not a negative result. With `collection_status = completed`, the Diagnostician must record one of the two explicit decisions. Rejected or invalid evidence from completed collection gives `not_passed`.

### 7.3 Relationship to the three FORM.080 §7.1 signs

FORM.080 §7.1 already defines three signs of a shift in worldview: seeing the world as a system, agency, and role awareness. Condition (2) **does not duplicate** them. It *checks operationally* that these signs produced **a change in the physical world** instead of remaining knowledge alone.

| FORM.080 §7.1 sign | How 093 gate (1) checks it | How 093 gate (2) checks it |
|--------------------|---------------------------|---------------------------|
| “The world is a system” | clarity_idx ≥ 4 | Q1 — can the person explain the change in systems terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld` and `cp.agt` separately | Q2 — repeatability of the method (= the person produced the change intentionally) |
| Role awareness | clarity_idx (four questions in both directions) | Q3 — is there a witness among those affected (= the change goes beyond level 1)? |

Without condition (2), a candidate can pass gate (1) by giving the “right” answers in a dialogue without producing any actual change. Condition (2) catches that gap.

---

## 8. Use by platform roles

### 8.1 Diagnostician (MIM.R.009)

**Input:** A request to determine readiness for the 4→5 transition and produce a Work Development readiness profile.

**Procedure:**
1. Read `Memory.Derived.graduate_profile` (the current eight-characteristic profile).
2. Apply `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the §7.2 dialogue (≤3 questions), track `collection_status`, and record `real_change_evidence.confidence`. Do not reuse confirmation older than three months. Stale completed evidence gives `real_change_gate_status = not_passed`. Then start a new collection with status `in_progress`.
4. If `metric_gate_status = not_passed`, skip the §7.2 questions and report the bottleneck characteristic. If the result is `indeterminate`, do not identify a bottleneck from incomplete data. Request more evidence or a new calculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if present. The supporting profile shows “no data” if any of its three values are missing or invalid, as specified in §5.4. It does not count toward the transition gate (clarified on 21 November 2026). PD.FORM.089 §5.2 calculates the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** The profile from §8.1 and the bottleneck.

**Procedure:**
1. Use the bottleneck characteristic to choose a lever in §6.2.
2. Formulate a quarterly goal through the lever: “Raise the `cp.rhy` baseline from 3 to 4” rather than “Improve composure.”
3. Use the narrative arc (`roli-prefixes.md`, FORM.080 worldview arc) to explain why.

### 8.3 Tailor (MIM.SOP.001)

**Input:** The lever from the Navigator, the profile, and the channels available to the user.

**Procedure:**
1. Select content for the lever, not for the characteristic. See the antipattern in §6.3.
2. Choose the channel (bot / VS Code / Claude Code) based on FORM.089 `cp.auto` and the user's explicit choice. `cp.iwe` and `cp.exo` inform the content; they do not assign the channel.
3. Set the pace according to the user's explicit preferences, available time, and recent execution data. Do not infer it from a nonexistent FORM.089 indicator.

### 8.4 Orchestrator

**Input:** The profile, WeekPlan, and DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. A sharp deviation calls for a protective response: recovery, not more work.
2. Write `weekly_hypothesis` (§5.5): the lever for the week and the expected improvement.
3. At Week Close, record `actual_idx_delta` and use it to calibrate the lever matrix in §6.

---

## 9. Related documents

| Document | Relationship |
|----------|--------------|
| **PD.FORM.003** | Program boundary: stage 4 = basic completion of Personal Development; stage 5 = advanced completion of Personal Development and readiness for Work Development. Record the start of Work Development separately. |
| **PD.FORM.001** | Two objects of development (worldview × mastery) provide the framework for the §6 lever matrix. |
| **PD.FORM.029** | Characteristic priorities. The gate vs. supporting categories in §3 follow the logic of 029. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It does not provide scales for resourcefulness or stress resilience. The measures in §5.2, items 7 and 8, use PD.CHR.008 and PD.CHR.002 (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix. Its §7.1 combines the RCS gate with the two checks in this catalog. |
| **PD.FORM.087** | Role trajectory and narrative arc (FORM.080 §3), related to the real-world change at activity scale 2 or higher. |
| **PD.FORM.088** | Four-level model of characteristics (indicator ≠ value ≠ potential), the basis for §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093: 089 checks behavior and potential, while 093 checks observable characteristics and real-world change. |
| **PD.FORM.090** | Activity scales 1–6. §7.2 requires scale 2 or higher. Scale 1 provides evidence but does not open the 4→5 transition. |
| **PD.FORM.091** | Creator Growth Map (worldview × caliber), for background. |
| **PD.CHR.001** | Catalog of creator characteristics. Four of the eight already appear there; four are new. |
| **PD.CHR.002** | Emotional stability, the operational manifestation of CHR.K.003 used in §5.2.8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers described in §8. |

---

## 10. Open questions for calibration

1. **Automatic vs. self-report weights.** The range of 0.3–0.7 is a hypothesis. Calibration requires a pilot with a known reference stage.
2. **Baseline window.** A 12-week regularity window may be too long for frequent Tailor adjustments. An alternative is a four-week baseline and a 12-week trend.
3. **N threshold for confidence.** Fewer than two artifacts for any of the five mandatory characteristics gives low `gate_profile_confidence`. The gate stays closed until more evidence is available. Use the pilot to calibrate N and determine which artifact types provide sufficient evidence. Low confidence for a supporting characteristic appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable is the candidate's self-report about a witness affected by the change? Can witnesses confirm asynchronously, for example in response to a bot request? The ethics remain an open question.
5. **Evidence of recovery.** Use a trial to test how reliably observers can record an emotional disruption and a return to working equilibrium. Separately, determine whether the observations are complete and whether additional sensors are necessary.
6. **Productivity vs. production capacity.** Is the boundary clear enough? Test the distinction in the pilot to determine whether #6 needs to be separate or whether #5 and resourcefulness together cover it.
7. **Relationship to the FORM.029 ranking.** FORM.029 ranks balance fifth, but this catalog does not list balance separately. Does it need to be a ninth characteristic, or does the combined profile cover it (FORM.029 §2, row 5)?
8. **Gate strictness for the target cohort.** Condition (1), `5×≥4`, is not yet calibrated against the expected share of learners who reach stage 5. What share of the pilot cohort passes the gate after 12 weeks of autonomy? Analyze the three supporting thresholds of `≥3` separately. They can become mandatory only with evidence and an explicit decision, not by quietly adding them to the formula.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt`/`bh.agn` (FORM.089).** The semantics differ: RCS assesses the behavioral signal and potential for agency, while `agency_idx` measures sustained agency in the transition profile. Check whether they diverge at stages 3–4 in the pilot. A correlation >0.95 over 12 weeks may make the field redundant. If the measures diverge, retain both.
10. **Consumer migration.** The Calc engine and stage Assessor still use the single confidence measure, the old `graduate_ready` field, and a different gate composition. The migration must add `collection_status`, the tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The Boolean compatibility alias must not collapse `indeterminate` into `false`. Until the migration is complete and regression checks confirm fail-closed behavior, v1.1 remains a specification, not a claim that automatic admission works.

---

## 11. Revision

**Revision criterion (FPF SoTA):** The document moves to `formed` after pilot validation on at least three 4→5 transitions with a known reference stage. Until then, it remains `hypothesis` / `draft`.

---

*Created: 4 May 2026 (W19). Current version: v1.4 (draft). Calibration is planned for the pilot.*  
*Updated: 15 July 2026 — §6.5 adds state-of-the-art methods that implement the levers (rung-1 candidates).*  
*On 16 July 2026, the pilot accepted §6.5 without changes. The candidates retain their rung status until calibration.*  
*Updated: 25 August 2026 — v1.1 aligns the LR→RR boundary and gate composition with PD.FORM.003, PD.FORM.080, and PD.FORM.089, and separates supporting characteristics from the mandatory gate.*  
*Updated: 22 December 2026 — v1.4 aligns the descriptions of resourcefulness and stress resilience with the accepted measures and the status of their data sources.*

