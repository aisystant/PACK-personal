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
  profile and a recent real-world change at scope level 2 or higher. FORM.089 defines
  the third check, the dual RCS gate (bh + cp). Stage 5 can mark advanced completion
  of the Personal Development Program and readiness for the Professional Development
  Program, but it does not mean that the learner has started the latter.'
trust:
  F: 2
  G: domain
  R: 0.5
type: domain-entity
updated: 2026-11-21
valid_from: 2026-05-04
version: v1.3
---

<!-- index-health: skip -->
<!-- Rationale: This formal catalog contains matrices for eight characteristics, their levers, and their formulas. Long lines are table formulas, not a context dump. -->

# Formalization: Proactive Learner Profile Catalog

## 1. Purpose

**Problem.** The current PD.FORM.003 §5 defines the general boundary between the programs: stage 4 marks basic completion of the Personal Development Program, while stage 5 can mark advanced completion and readiness for the Professional Development Program. The transition from stage 4 to stage 5 needs a reproducible profile. The Diagnostician (MIM.R.009) and the Navigator (MIM.R.007) need to know (a) *what* to measure in a stage 5 candidate, (b) *how* to measure it, and (c) which characteristics block the transition and which only supplement the assessment. Starting the Professional Development Program is a separate event.

**Solution.** The catalog defines eight characteristics with operational formulas and two FORM.093 checks: a metric profile and a real-world change. Together with the dual RCS gate, these make up the full three-part gate in PD.FORM.089 §5.2. Any requirements a specific Professional Development Program sets for working in an AI environment are checked separately at enrollment. They do not add a hidden fourth condition to this gate.

**Three functions of the catalog:**

1. **Proactive Learner profile standard.** Each characteristic has a target baseline index for the 4→5 transition. The Diagnostician compares it with the actual baseline when deciding whether to award stage 5 and confirm readiness for the Professional Development Program.
2. **Routing for Tailor interventions.** If a Proactive Learner profile characteristic falls below target, the lever matrix (§6) points to a FORM.094 learning track (W / M1 / M2 / M4 / resources). These labels are not fields in the current RCS.
3. **Measurement Architecture.** §5 specifies which Activity Hub events and self-report surveys supply values to the calculation engine.

**Does not replace PD.FORM.089 (RCS).** RCS formalizes the behavioral signal `bh` and the diagnostic confirmation `cp`. Catalog 093 formalizes **Proactive Learner profile characteristics**: observable properties of a person at stage 5. These are two views of one measurement system. PD.FORM.089 §5.2 defines how they combine. See §2.

---

## 2. Key Distinction: Characteristic ≠ Lever

> **HD candidate for `.claude/rules/distinctions.md`.** Without this Distinction, the measurement Architecture mixes observable properties such as composure with learning tracks such as M1 self-development methods. This violates FPF Object ≠ Description ≠ Carrier and produces two symptoms: (a) the Tailor receives a recommendation to improve composure but does not know *what to use*; (b) a change in exposure to a learning track is mistaken for growth in `bh.*` or `cp.*`.

| View | What it is | Example | Where it lives in Memory |
|------|------------|---------|--------------------------|
| **Proactive Learner profile characteristic** | An observable property of a person at stage 5 | Composure, clarity, agency, stress resilience | `Memory.Derived.graduate_profile` (the field name stays for compatibility) |
| **Lever** | A mechanism for changing a characteristic (a program Input) | Worldview (W), self-development methods (M1), IWE (M2), Systems Thinking (M4), external resources | The development plan and the Tailor's assignments, not the FORM.089 RCS profile |

**Metaphor (PD.FORM.080 §3.1).** Worldview = machine code, Mastery = runtime, **characteristics = observable behavior of the compiled program.** Changes to the code or runtime change behavior. Measure the *behavior*, but intervene in the *code and runtime*.

**Test:** "Can you observe it *directly* in a person through observation, dialogue, or an Artifact?" If yes, it is a characteristic. "Is it a Method, tool, or belief *through which* something changes?" If yes, it is a lever.

**Antipattern: confusing the two.**
- ❌ "Improve composure through composure" (lever ≡ characteristic, a tautology).
- ❌ "Include M4 in the Proactive Learner profile catalog" (M4 is a lever; the outcome is *the ability to produce systems analyses*, not "M4 itself").
- ✅ "Improve the Proactive Learner's ability to produce by using M1 (composure as a Method) and M4 (systems analysis) as levers."

**Connection to FPF.** This applies Object ≠ Description ≠ Carrier (FPF A.7) to measurements of people. The characteristic is the *Object* (what exists). The scale and formula are the *Description* (how it is described). The data source is the *Carrier* (where it is stored). A lever is an *Object* of a different class (a mechanism), not a *Description* of the characteristic.

---

## 3. Catalog of Eight Characteristics (A1)

### 3.1 Summary Table

| # | Characteristic | Category | Target baseline for 4→5 | Relationship to PD.CHR.001 | Related FORM.089 RCS signals (not substitutes for the index) |
|---|----------------|----------|--------------------------|----------------------------|-------------------------------------------------------------|
| 1 | **Clarity** | gate | ≥4 | New (a superset of CHR.K.002 intellectual development) | `bh.awr`; `cp.wld` + `cp.int` |
| 2 | **Agency** | gate | ≥4 | CHR.K.001 ✅ | `bh.agn`; `cp.agt` |
| 3 | **Composure** | gate | ≥4 | CHR.W.005 (volitional characteristics) | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` |
| 4 | **Regularity** | gate | ≥4 | New (hours and stability of rhythm) | `bh.sys` + `bh.stb`; `cp.rhy` |
| 5 | **Ability to Produce** | gate | ≥4 | New | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` |
| 6 | **Productivity** | supporting | ≥3 | New (golden hour, FORM.038 §4.1) | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) |
| 7 | **Resourcefulness** | supporting | ≥3 | CHR.K.004 ✅ | `cp.env` + `cp.auto` + `cp.exo` (informational views) |
| 8 | **Stress Resilience** | supporting | ≥3 | CHR.K.003 ✅ (= emotional stability in PD.CHR.002) | `bh.stb` + `cp.rhy` (partial proxies for recovery) |

**Categories:**

- **Gate (five characteristics: 1–5)** — each needs a baseline ≥4 for the 4→5 transition, in addition to the PD.FORM.089 §5.2 RCS gate and the real-world change condition (§7.2).
- **Supporting (three characteristics: 6–8)** — a baseline ≥3 is desirable but does not block confirmation of stage 5. A low baseline calls for an individual plan on the advanced Personal Development Program Trajectory or in the Professional Development Program, not an automatic return to stage 4.

**Why these five gate characteristics?** The transition to Proactive Learner checks two objects of development: worldview × Mastery (FORM.001 §5.1). The five gate characteristics are operational manifestations of those two objects:
- Clarity shows a mature worldview and Systems Thinking (`cp.wld` + `cp.int`).
- Agency is a sustained ability to act on one's own initiative. It relates to `bh.agn` + `cp.agt`.
- Composure and Regularity show two aspects of M1 Mastery: staying on the chosen focus (Composure), and putting in enough hours at a sustainable rhythm (Regularity).
- Ability to Produce combines M1+M2+M4: the graduate completes work and produces Artifacts.

**Why these three supporting characteristics?** Productivity, Resourcefulness, and Stress Resilience help *sustain* Mastery but do not define it. The continuum from the Personal Development Program to the Professional Development Program develops them without making them blockers for stage 5. A low baseline stays visible and informs the development plan.

### 3.2 Cards for the Eight Characteristics

#### 1. Clarity (gate)

**Definition.** The ability to see the world as a System: to understand *why*, *what*, *how*, and *when* to learn and act. The point is not to know the answers, but to keep all four questions in view, both inward and outward. See PD.FORM.080 §8.1.

**What we observe in a graduate:**
- Articulates the "why" (mission) and connects it to what matters personally.
- Distinguishes the System of Interest from its creation systems, a Role from its Role Performer, and a Method from a tool.
- Raises all four questions unprompted when starting a new task.
- Makes testable rather than dogmatic Assumptions.

**Relationship to CHR.001:** encompasses CHR.K.002 "Intellectual Development" (CSLC: everyday → systemic transdisciplinary thinking), the `cp.wld`/`cp.int` views, and the `bh.awr` signal in FORM.089. It is not reducible to any one of these. CHR.K.002 is about *methods of inquiry*, and the RCS views cover worldview and Systems Thinking. Clarity integrates them into a **working Artifact of thinking**.

**Antipattern:** Knowing Systems Thinking terminology ≠ Clarity. Clarity means applying Distinctions to a real task, not recalling them from memory.

#### 2. Agency (gate)

**Definition.** The ability to initiate Change, follow through to a result, and act without waiting for permission. It corresponds to CHR.K.001 (PD.CHR.001 §4.1), the `cp.agt` view, and the `bh.agn` behavioral signal in RCS (PD.FORM.089 §§4, 12).

**What we observe in a graduate:**
- Initiates ≥80% of their actions (FORM.089 §4 `cp.agt`, idx 5).
- Runs several independent projects at the same time.
- Acts under uncertainty without losing momentum.
- Sets an agenda for the inner circle, not just for themselves.

**Relationship to CHR.001:** directly corresponds to CHR.K.001. **Relationship to FORM.089:** `bh.agn` supplies a behavioral signal, and `cp.agt` provides diagnostic confirmation of potential. Here, `agency_idx` measures sustained Agency in the transition profile. The scales are related but not interchangeable. See §2.

**Mismatch with the definition (21 November 2026; PD.FORM.089 §13.1.2).** Agency is credited according to the person's share in the decision (PD.FORM.089 §13.1, general rule 1). The profiler's current `agency_idx` combines activity and Regularity, not Agency (§5.2, card 2). The events do not identify the initiator. Setting an agenda for the inner circle is a scope indicator (PD.FORM.089 §13.1, general rule 3).

#### 3. Composure (gate)

**Definition (clarified on 17 November 2026, PD.FORM.145).** How well a person keeps their attention and work on the chosen focus and returns to it after distraction: within a slot, day, week, month, quarter, or year. The point is not to work a lot. It is to stay on the chosen focus, notice a disruption, and return to it. Composure does not measure state management, which belongs to Productive State (FORM.038). Hours belong to Regularity (card 4). Source: PD.FORM.145, PD.FORM.024, PD.FORM.034, FORM.080 §3.1 M1.

**What we observe in a graduate:**
- Stays reliably on the quarterly focus (level ≥3 in the quarter window for two consecutive quarters; PD.FORM.145 §5).
- Protects the daily slot from interruptions.
- Uses deliberate pauses as a Skill rather than through conscious effort.
- Returns to the chosen focus within one day after a disruption (FORM.080 §7).
- Changes the plan for the period deliberately and records the reason.

**Relationship to CHR.001:** corresponds to CHR.W.005 (volitional characteristics: concentrating on the task) and relates to the FORM.089 `cp.rhy`/`cp.skl` views. RCS measures rhythm and self-development Mastery. Composure measures the observable, sustained ability to control attention. Both measurements need to show maturity at the transition gate, but their numerical values do not substitute for each other.

**Note on the two meanings.** The Pack uses "Composure" in two senses: (a) the set of M1 methods (FORM.080 §3.1), assessed through `cp.rhy`/`cp.skl`, covering what a person *does* to manage attention; and (b) the characteristic in this card, the observable *ability* to manage attention. The two can diverge, and the difference must stay visible. Mastering the methods does not guarantee sustained performance in a difficult situation.

#### 4. Regularity (gate)

**Definition.** The ability to sustain a method-based work rhythm over time. It takes a stable pattern of 12+ weeks, not one productive week. See FORM.001 §4.1 ("A development rhythm without heroic effort") and FORM.003 stages 4–5.

**What we observe in a graduate:**
- Sustains ≥10 hours/week for ≥12 weeks (FORM.080 §§7–8).
- Adapts the rhythm to circumstances such as travel, illness, or a crisis without losing it.
- Works autonomously for four weeks without an external assignment (FORM.001 §5.5 C).
- Has no more than one disruption per month and recovers within one day.

**Relationship to CHR.001:** new (no direct counterpart). It derives from M1+M2 in the sense of *stability over time*. Distinction from Composure (clarified on 17 November 2026, PD.FORM.145 §2): Composure means staying on the chosen focus in windows from a slot to a year. It includes consistently setting aside a slot for something new, regardless of its length. Regularity measures hours and the stability of the rhythm over 12+ weeks. The earlier distinction, "Composure = current week; Regularity = 4–12 week baseline," no longer applies. The window does not distinguish the two characteristics: Composure also uses windows longer than a week.

**Antipattern:** "I do it every day" ≠ Regularity if it takes heroic effort. Regularity means the rhythm is built into the Architecture and supported by methods and the Environment.

**Clarification on 21 November 2026.** On 20 November 2026, the pilot decided that only development hours count toward Regularity. These include study and work the person marks as Practice of a Method they are learning, in a development slot. The ≥10 hours/week threshold refers to development hours. Total IWE work time appears alongside it as a separate "time in IWE" indicator. It is not a characteristic and does not count toward the stage or the graduation gate. The scale specification assigns "four weeks of autonomy without an external assignment" to Agency, not Regularity. Disruptions and the number of weeks without a disruption are signals of Composure. The person is the Carrier (PD.FORM.089 §13.1, general rules): parallel agent conversations do not multiply the person's hours.

#### 5. Ability to Produce (gate)

**Definition.** The ability to complete a task and deliver an Artifact (a Work Product). Starting or thinking about the task is not enough. FORM.001 §4.6 and §5.5 A specify "≥1 project completed with a result" and "a peer-reviewed Pack with ≥10 entities."

**What we observe in a graduate:**
- Consistently produces ≥3 Work Products/month (FORM.080 §§7–8).
- Has a Pack of ≥10 entities that passes peer review.
- Has an autonomous IWE with four architectural views: Systems, descriptions, Roles, and Artifacts (FORM.001 §5.5 B).
- Has at least one Artifact that passes an external check or sees reuse in a personal project. Passing something on through mentoring, a post, or a talk can serve as alternative supporting evidence, but it is not a gate requirement.

**Relationship to CHR.001:** new (no direct counterpart). It combines M1+M2+M4: staying focused long enough to finish (M1), using IWE Protocols to document the result (M2), and using systems analysis to improve the quality of the result (M4). It appears partially at stages 1–3 and is basic behavior at stages 4–5.

**Note.** Do not confuse this with Productivity (#6). Ability to Produce asks *whether the person produces an Artifact at all*. Its 0–5 scale ranges from "0 Work Products/month" to "consistently 5+ Work Products/month." Productivity asks *how much value the person produces per unit of time*, or how much valuable work fits in a slot.

**Range (21 November 2026; scale model decided by the pilot on 17 November 2026).** The scale runs from 0 to 5, with a separate "no data" flag. The rubric below still uses 1–5, and the gate check only accepts integers from 1 to 5. Mapping the 0–5 scale to the gate requires calibration. The person is the Carrier: they decide whether the result is ready and accept it. The amount completed with the AI environment measures the person–AI environment pair, not the person's level. The Carrier is a separate field. On 20 November 2026, the pilot decided that scope is recorded as an integer from 1 to 6 (item 7a).

#### 6. Productivity (supporting)

**Definition.** The amount of valuable work per unit of time. It relates to Productive State (FORM.038) and the Golden Hour Rule: do important work when your state supports it, not just when time is available.

**What we observe in a graduate:**
- Applies the Golden Hour Rule deliberately (FORM.038 §4.1).
- Uses self-observation to distinguish working with sufficient energy from working while depleted.
- Schedules difficult Work Products (M4 analyses, original Artifacts) for the golden hour rather than for leftover time.
- Can assess whether today's work meets the quality standard, not just whether it is done.

**Relationship to CHR.001:** new (no direct counterpart; CHR.K.002 "Intellectual Development" is related but broader). It derives from M1 (state management) and M4 (matching the Method to the task). It does not block the transition. The supporting target of ≥3 indicates that the person *can* manage Productivity without having to demonstrate the highest level.

**Antipattern:** Many hours in WakaTime ≠ Productivity. Productivity is value per unit of time, not time spent.

**Two Carriers (the pilot decided on 20 November 2026; recorded on 21 November 2026).** The pilot stated: "There is an external sign of value. Both I and the pair have Productivity. I have a scale from 0 to 5." Measure the two separately. The measures below interpret the scale specification and remain subject to correction by the pilot. For the person–AI environment pair (Carrier is a separate field), measure the share of hours over 4–8 weeks spent on Work Products with an external sign of value: someone accepts, applies, or independently checks them. For the person, use the club's 0–5 Productive State scale (scale specification "b"). The description in PD.FORM.038 differs and needs revision after the pilot's step 2. The "now" rating remains a state; the characteristic is the person's usual level over 4–8 weeks. The signs above, such as the golden hour and working with sufficient energy, describe Productive State management. They belong on the management scale, not on a scale of value per unit of time.

#### 7. Resourcefulness (supporting)

**Definition.** The ability to mobilize and reallocate resources (time, budget, Mentors, community) to serve tasks. It corresponds to CHR.K.004 (PD.CHR.001 §4.1) and the 1–5 scale in `PD.CHR.008` §2 ("Mobilization" column). Having resources and tools available and accessible is Resource Readiness (the pilot decided this on 20 November 2026; clarified on 21 November 2026). The earlier reference to a CSLC "Scarcity → Surplus and Diversification" scale in PD.FORM.062 pointed to a scale that is not there.

**What we observe in a graduate:**
- Protects a time budget (takes 10 hours/week *from* the working day; PD.D.101).
- Has ≥1 Mentor or Peer partner to check their work with.
- Has a community (peer group) that helps maintain momentum.
- Has a working set of tools (IWE, agents, Exocortex). This is Resource Readiness, not Resourcefulness; the pilot decided this on 20 November 2026 (item 11). The indicator stays here for historical context.

**Relationship to CHR.001:** directly corresponds to CHR.K.004. On 21 November 2026, the definitions in CHR.K.004 and PD.CHR.008 §1 were aligned with mobilization, following the pilot's decision of 20 November 2026 (item 11).

**Note.** Resourcefulness is the only characteristic that depends substantially on external factors such as income, Environment, and geography. The supporting target of ≥3 indicates the ability to mobilize resources, but the absolute level can vary. A baseline below 3 does not block stage 5. It requires an explicit plan for working with resources.

#### 8. Stress Resilience (supporting) — added as the eighth characteristic

**Definition.** The ability to regain equilibrium after a disruption such as stress, failure, or Conflict. See the roly-poly model in PD.CHR.002. What matters is not the absence of a reaction but how quickly and reliably the person recovers. **Clarified on 21 November 2026.** On 20 November 2026, the pilot decided to measure recovery time on the PD.CHR.002 scale. GAD-7 anxiety is an accompanying indicator, not the measure. The scale specification applies this to emotional disruptions. Returning after fatigue or a break measures Work Capacity (PD.CHR.009). Deliberate pauses are a Method, not a measure. Staying on the week's focus despite a disruption is Composure.

**What we observe in a graduate:**
- Recovers from a serious disruption in minutes to an hour (PD.CHR.002 §3, idx 4–5).
- Keeps the week's plans on track despite the disruption.
- Uses deliberate pauses automatically rather than through willpower.
- Does not carry Emotion from one Role into another (PD.FORM.031).

**Relationship to CHR.001:** directly corresponds to CHR.K.003 (Stress Resilience) and PD.CHR.002 (Emotional Stability as its operational manifestation).

**Why it is the eighth characteristic and why it is supporting.** The catalog added Stress Resilience on 4 May 2026. The Personal Development Program does not develop it directly. Mature M1 methods (deliberate pauses and routines), Role separation (FORM.031), and a resource base support it. A target of ≥3 means recovery in hours rather than days. A baseline below 3 indicates a risk of losing the gains already made and must appear in the plan, but it does not independently block the transition.

---

### 3.3 Time Horizons for Emergence (FPF C.27)

> Added on 11 May 2026 based on FPF Temporal Claim Adequacy. Each characteristic emerges on its own timescale. The statement "the characteristic has emerged" does not mean the same thing for every characteristic. State the time horizon explicitly.

| Characteristic | Typical time to emerge | Note |
|---|---|---|
| 1. Clarity | First weeks to months (in layers: memes → systems explanations → transdisciplines) | The first layer emerges quickly; the third takes longer. |
| 2. Agency | Several months to half a year | Requires many completed cycles of initiation and follow-through. |
| 3. Composure | 4–12 weeks for slot and day windows; longer for week and longer windows (PD.FORM.145) | Establish M1 methods over a quarter; maintain the quarterly focus for two consecutive quarters. |
| 4. Regularity | A sustained pattern for 12+ weeks (a quarter) | By definition, it measures stability over time. |
| 5. Ability to Produce | Several months to half a year | Demonstrated through 3+ Work Products/month. |
| 6. Productivity | Half a year or longer | Requires mature M1 and M4. |
| 7. Resourcefulness | Varies with external factors | Supporting target ≥3. A low baseline shows in the profile and affects recommendations, but does not block stage 5. |
| 8. Stress Resilience | One year or longer | Requires many disruption-recovery cycles with measured recovery times. |

**Implications.**

1. **Do not treat the absence of a characteristic early on as regression.** If Ability to Produce is not evident in week eight, that is normal. It takes months to emerge.
2. **Dunning–Kruger effect for calibrated confidence (Agency).** Expect a Dunning–Kruger dip over several months to half a year: early confidence (R in B.3) → a dip as Clarity grows and the learner sees how much they do not know → a return to calibrated confidence (F). The dip is a structural stage, not regression. See PD.FORM.099 §3.2 #3.
3. **Do not confuse a stage transition with a characteristic's time horizon.** The Disciplined → Proactive transition (FORM.080 §7.1) is a specific event. The characteristics develop gradually before it at different rates.

---

## 4. Mapping to PD.CHR.001 and PD.FORM.089

### 4.1 Overlap Map

| Characteristic in 093 | PD.CHR.001 | Related FORM.089 RCS signals | Coverage |
|-----------------------|------------|-----------------------------|----------|
| Clarity | Superset of CHR.K.002 | `bh.awr`; `cp.wld` + `cp.int` | New |
| Agency | CHR.K.001 | `bh.agn`; `cp.agt` | Existing |
| Composure | CHR.W.005 | `bh.sys` + `bh.stb`; `cp.rhy` + `cp.skl` | Existing |
| Regularity | — | `bh.sys` + `bh.stb`; `cp.rhy` | New |
| Ability to Produce | — | `bh.inv` + `bh.met` + `bh.scl`; `cp.skl` + `cp.traj` | New |
| Productivity | — | `bh.inv` + `bh.met`; `cp.skl` (partial proxies) | New |
| Resourcefulness | CHR.K.004 | `cp.env` + `cp.auto` + `cp.exo` (informational views) | Existing |
| Stress Resilience | CHR.K.003 ≡ PD.CHR.002 | `bh.stb` + `cp.rhy` (partial proxies for recovery) | Existing |

A link indicates correlation and a possible source for calibration, not equality between the 093 indexes and the RCS views.

**Conclusion:** Four characteristics already appear in the Pack as cyber-characteristics or volitional characteristics: Agency, Composure, Resourcefulness, and Stress Resilience. This document adds four specific to the Personal Development Program: Clarity, Regularity, Ability to Produce, and Productivity.

### 4.2 Where Each Characteristic Lives in Memory

| Characteristic | Source in Memory | Writer |
|----------------|------------------|--------|
| Clarity | `Memory.Derived.graduate_profile.clarity_idx` | Calculation engine |
| Agency | `Memory.Derived.graduate_profile.agency_idx` | Calculation engine + self-report |
| Composure | `Memory.Derived.graduate_profile.composure_idx` | Calculation engine, from M1 data |
| Regularity | `Memory.Derived.graduate_profile.regularity_idx` | Calculation engine, 12-week rolling window |
| Ability to Produce | `Memory.Derived.graduate_profile.production_capacity_idx` | Calculation engine, from Work Product data |
| Productivity | `Memory.Derived.graduate_profile.productivity_idx` | Calculation engine + self-report |
| Resourcefulness | `Memory.Derived.graduate_profile.resourcefulness_idx` | Survey self-report |
| Stress Resilience | `Memory.Derived.graduate_profile.stress_resilience_idx` | Self-report (GAD-7) + recovery events |

> **Boundary:** Definitions and scales (this document) belong to **Persona** (writer = methodologist). Index values for a specific person belong to **Memory.Derived** (writer = Platform). Distinction HD #27.

---

## 5. Measurement Formulas (A2)

> **CSLC principle (FPF A.18).** Each formula includes **C**haracteristic (name), **S**cale (type), **L**evels (1–5 rubric), and **C**oordinates (anchors). Each baseline formula specifies data sources, a smoothing window, and a rule for converting the measurement to an index.

### 5.1 General Principles

**Two-layer Architecture (FORM.080 §3.1, FORM.089 §3):**
- **Automated layer** (continuous; updates daily from events) — Activity Hub, WakaTime, Git, AI chats.
- **Self-report layer** (periodic; every 2–4 weeks) — bot surveys: GAD-7 and self-assessments of Clarity, Agency, and Resourcefulness.

**General index formula:**
```
characteristic_idx = round(
    auto_weight × auto_composite_1to5
  + self_weight × self_composite_1to5
)
# Invariant:
auto_weight + self_weight == 1.0
```
- At early stages (1–2), `self_weight ≈ 0.7` and `auto_weight ≈ 0.3` because little automated data is available.
- At stages 3–5, `auto_weight ≈ 0.7` and `self_weight ≈ 0.3` because enough Artifacts are available.
- For the three supporting characteristics (Productivity, Resourcefulness, and Stress Resilience), `self_weight ≥ 0.5` at all stages because automated metrics do not cover them fully.

**Baseline window:** Use a rolling average of 4–8 weeks for Composure and Productivity, 12 weeks for Regularity and Ability to Produce, and four weeks for the others. See PD.FORM.088 §2.1: current value ≠ baseline.

### 5.2 Formulas by Characteristic

#### 1. Clarity (clarity_idx)

**Scale:** ordinal, 1–5.

**Rubric (CSLC Levels):**

| Idx | Operational baseline indicators (4+ weeks) |
|-----|--------------------------------------------|
| 1 | Uses everyday narratives. Does not distinguish System from process or Role from Role Performer. Does not recognize Assumptions. |
| 2 | Applies 2–3 basic Distinctions (D.139, D.140, D.141) to familiar tasks. Starts to recognize Assumptions. |
| 3 | Applies 5–7 Distinctions in new contexts. Articulates the "why" for a project. Notices contradictions in their own Assumptions. |
| 4 | Asks the four questions (why/what/when/how) in both directions for important tasks. Applies Distinctions automatically. |
| 5 | Creates new Distinctions and justifies them with a Distinction, test, and example. Teaches others to do systems analysis. |

**Automated composite:**
- Share of Work Product contexts with an explicit "why," "System of Interest," or "Roles" section, out of all Work Products in the period.
- Use of Distinctions in captures, Fleeting notes, and posts (NLP classifier with 60+ `D.*` / `FPF.*` keyword labels).
- Quality of systems analyses in Work Product contexts, calibrated against the `cp.int` rubric. Use `bh.awr` as a behavioral proxy, not as a ready-made Clarity index.

**Self-report composite:** three questions in the periodic survey:
- "Describe your last important task in terms of Roles, boundaries, and the System's promise" (a 1–5 rubric based on the structure of the answer).
- "Which Assumption did you revise in the last month?"
- "Which four questions do you ask before starting a new project?"

**Activity Hub sources (events):**
- `learning.domain_event` types `wp_context_created` and `wp_context_closed` — the payload indicates whether the "why" and "System of Interest" sections are present.
- `learning.domain_event` type `capture_created` — language analysis.
- `learning.domain_event` type `survey_response` — self-report.

#### 2. Agency (agency_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.agt` rubric in FORM.089 §4 and the `bh.agn` behavioral signal in §12. Do not treat either as a direct substitute for `agency_idx`.

**What the system calculates now.** The current profiler calculates a combined activity and Regularity index based on slot Regularity, activity, learning, responses to Notifications, and length of participation. If data is missing, it records 1. PD.FORM.089 §13.1.2 describes this calculation separately from the Agency measurement. The `wp_created` event records creation of a Work Product. It does not yet contain a verified "who decided" indicator.

**Proposed automated composite:**
- Share of Work Products the person decided to create on their own. The calculation needs evidence of who made the decision. Until there is an agreed source, this indicator returns "no data."
- Share of Sessions the user starts without a reminder (`session_start.entry_point` ≠ reminder).
- Time from recording a Dissatisfaction in a note to starting a Work Product to address it (timely action).

**Self-report composite:** one or two questions in the periodic survey, plus analysis of the bot's FSM state (whether the person responds to Nudges or initiates conversations).

**Activity Hub sources:**
- `wp_created` — records Work Product creation. The "who decided" indicator requires agreement with the owner of the related work. The contract needs to distinguish three cases: the person decided independently, accepted an agent's proposal, or modified an agent's proposal. The v0.4 profile data contract describes how to store evidence. The owner of the related work defines the authorship event schema.
- `session_start` with `entry_point`.
- `notification_responded` (candidate source; its link to `bh.agn` requires calibration).

#### 3. Composure (composure_idx)

**Scale:** ordinal, 1–5. Calibrate against the `cp.rhy`/`cp.skl` rubrics in PD.FORM.089 §4 without substituting them for the separate Composure characteristic. The automated layer carries more weight than self-report in the transition profile.

**Target model (hypothesis as of 17 November 2026):** PD.FORM.145 defines a Composure level from 0 to 5 for each window, from a slot to a year. The automated composite below is the current calculation pending calibration. The target model treats weekly hours as Regularity, not Composure (card 4). Day Open and Day Close signals provide context, not level anchors. The self-report question about planning around one's state belongs to Productive State (PD.FORM.038).

**Automated composite:**
- WakaTime + LMS events: weekly hours spent on self-development methods (`marathon_step`, `training_attempt`, focus Sessions).
- Day Planning Regularity: share of days with an Opening (`day_open`) and a Closing (`day_close`).
- Recovery after a disruption: time from `streak_broken` to restoration of the rhythm (median of the last three disruptions).

**Self-report composite:** two questions in the periodic survey (use of deliberate pauses; planning around one's state).

**Activity Hub sources:**
- `marathon_step`, `training_attempt`, `feed_completed` — hours spent on methods.
- `day_open`, `day_close` — Day Open and Day Close. The system stores time logged in a slot separately (`slot_logged`).
- WakaTime → `coding_hours` (proxy for M2 work once the IT setup is in use).

#### 4. Regularity (regularity_idx)

**Scale:** ordinal, 1–5.

**Rubric:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|----------------------------------------------|
| 1 | Chaotic pattern. Bursts of activity lasting up to one week, followed by long inactivity. |
| 2 | Bursts of activity lasting 2–4 weeks, followed by disruptions of 2–3 weeks. Attempts to recover. |
| 3 | A stable pattern of ≥6 hours/week in at least 8 of 12 weeks. A disruption lasts 1–1.5 weeks, with recovery after a Nudge. |
| 4 | ≥10 hours/week in 11 of 12 weeks. A disruption lasts ≤1 week. The person maintains the minimum when adapting to vacation or illness. |
| 5 | ≥10 hours/week in 12 of 12 weeks, plus four weeks of autonomy. The person adapts to any circumstances without losing the rhythm entirely. |

**Mismatch (21 November 2026).** The "four weeks of autonomy" in level 5 and the "four-week autonomy" item below indicate Agency. They do not count toward Regularity. Only development hours count (card 4, §3.2). The rubric stays until the scale specification replaces it. The profiler does not use this rubric; it uses the share of active days.

**Automated composite (dominant; narrowed by decision R2 on 13 September, `PD.FORM.089 §13.3`; rationale clarified on 14 September).** Regularity and Composure (#3) used the same Input signal (hours spent on methods and slot planning) and differed only by the observation window. This duplicated the measurement rather than defining a separate characteristic. The scope now focuses on what is distinct from Composure:
- **Stability of rhythm over 12 weeks.** This is the trend in the SAME signal used for Composure (hours spent on methods + `slot_regularity`, with a reference check against `bh.sys`/`bh.stb` in FORM.089 §12). Aggregate it over 12 weeks; it is not a separate data source. Regularity measures trend stability and total hours over a longer period. The current Composure calculation reads the same observation over a shorter window, but the target model (PD.FORM.145) measures how well the person stays on the chosen focus in windows from a slot to a year.
- The former "four-week autonomy" rubric belongs to Agency (§5.2, card 2). Observing autonomy requires an agreed "who decided" indicator. The fact that a Work Product was created does not establish autonomy.

**Self-report composite:** one question in the periodic survey about how the person adapted their rhythm to circumstances in the past month.

**Activity Hub sources:** same sources as Composure (see #3). In the current calculation, the only difference is the aggregation window (12 weeks versus 4–8), not the sources. In the PD.FORM.145 target model, the window does not distinguish the characteristics.

**DDL dependency:** the 12-week calculation needs a table or materialized view that aggregates `engagement` by week. `learning.weekly_hypothesis` provides part of this (see §5.5).

**Unchanged by this revision:** the `≥4` threshold and the 4→5 gate calculation (§5.4). Decision R2 redefines Regularity and its signals, not the thresholds or the transition formula.

#### 5. Ability to Produce (production_capacity_idx)

**Scale:** ordinal, 1–5.

**Rubric:**

| Idx | Operational baseline indicators (12+ weeks) |
|-----|----------------------------------------------|
| 1 | Produces no Artifacts, or one low-quality Artifact per quarter. Opens Work Products and leaves them unfinished. |
| 2 | Produces one Work Product/month at minimum quality. Artifacts are rough and do not undergo peer review. |
| 3 | Produces two Work Products/month. Starts a Pack (≥3 formalizations). Completes Artifacts, but their quality needs improvement. |
| 4 | Consistently produces 3+ Work Products/month. Has a Pack with ≥10 entities. At least one Artifact passes an external check or sees reuse in a personal project. Passing something on to others can serve as alternative supporting evidence, but is optional. |
| 5 | Produces 3+ Work Products/month, has a peer-reviewed Pack and an autonomous IWE (four architectural views), and completes ≥1 project with an external result. |

**Automated composite (dominant):**
- Work Product completion rate: `wp_closed` events per month (median over three months).
- Pack metrics: number of formalizations (Pack Repository commits + lint status).
- IWE maturity: Artifact from `audit-installation` runs (Inventory, MCP, and ritual components).
- Git activity in the DS Repository: commit quality (quarterly sample check).

**Self-report composite:** two questions in the periodic survey: Which Artifact did you finish? Where did it pass a check or see reuse? Ask about transfer to others separately as a supporting indicator. Its absence does not lower the required metric.

**Activity Hub sources:**
- `wp_created`, `wp_closed` — Work Product creation and completion events. Verify the names of pause and archive events at the source before using them in the calculation.
- `pack_entity_created`, `pack_entity_peer_reviewed` — Pack metrics (new event types that do not yet exist).
- `audit_installation_completed` — IWE maturity.

**Dependency:** the system does not currently write `pack_entity_*` events. The calculation engine update needs to add these event types.

#### 6. Productivity (productivity_idx) — supporting

**Scale:** ordinal, 1–5.

**Rubric:**

| Idx | Operational baseline indicators (4–8 weeks) |
|-----|---------------------------------------------|
| 1 | Schedules difficult tasks at any time and does not manage their state. Often pushes through by force. |
| 2 | Notices the link between state and work. Occasionally moves difficult tasks to the golden hour. |
| 3 | Applies the Golden Hour Rule deliberately. Distinguishes important from urgent tasks based on their state. |
| 4 | Consistently schedules difficult Work Products for the golden hour. Reschedules work rather than doing it while depleted. |
| 5 | Matches the day's planned workload to their state. Day Planning takes expected energy into account. |

**Mismatch (21 November 2026).** The rubric measures Productive State management (choosing tasks to suit one's state), not the value per unit of time in card 6. See §3.2, card 6, for how to measure Productivity for both Carriers. The rubric stays until the scale specification replaces it. The profiler does not use this rubric; it uses the share of days with a Day Open.

**Automated composite:**
- Overlap between demanding Work Products (`wp_class = problem-framing` / `open-loop`) and golden-hour windows (DayPlan markers).
- Share of "productive" days (FORM.038 §3), based on self-assessment in Day Open.

**Self-report composite (dominant, 0.6):** two questions in the periodic survey, plus a daily mood check in Day Open.

**Activity Hub sources:**
- `wp_started_at` overlapping `golden_hour_window` from `day-rhythm-config`.
- `day_open_self_rating` — Productive State for the day.

#### 7. Resourcefulness (resourcefulness_idx) — supporting

**Scale:** ordinal, 1–5. **Measure mobilization on the 1–5 scale in `PD.CHR.008` §2** ("Mobilization" column). The pilot changed the reference on 20 November 2026, and the change was recorded on 21 November 2026. PD.FORM.062 does not contain the CSLC "Scarcity → Surplus" scale. See the scale specification and the related calibration work for thresholds and calibration. **Mismatch:** the rubric below describes availability and access (time, relationships, tools, a working IWE, and a multi-agent Environment). That is Resource Readiness. Resourcefulness measures how quickly and reliably the person mobilizes resources. The rubric stays until the scale specification and calibration work replace it. The profiler does not use this rubric; it uses the share of days with WakaTime data.

**Rubric:**

| Idx | Baseline indicators |
|-----|---------------------|
| 1 | Scarce time, no peer connections, disconnected tools. |
| 2 | Makes time through heroic effort. One peer connection. Basic tools. |
| 3 | Protects the time budget (10 hours/week), has 2–3 peer connections and a working IWE. |
| 4 | Has varied resources: time, budget, a Mentor, a community, and agents. |
| 5 | Has a surplus of resources: time is not a Constraint, the community provides ongoing support, and a multi-agent Environment is in place. |

**Automated composite (low weight, ~0.3):**
- WakaTime: stability of the weekly time budget (variance over 4–8 weeks).
- Git/Linear: peer metrics (comments, peer reviews, shared projects).

**Self-report composite (dominant, 0.7):** five questions in the periodic survey every four weeks:
- Time budget (is it protected?)
- Financial budget (is there a reserve?)
- Mentors (≥1?)
- Community (a peer group?)
- Tools (is the setup working?)

**Sources:** mainly self-report surveys. Links to the Professional Development Program.

#### 8. Stress Resilience (stress_resilience_idx) — supporting

**Scale:** ordinal, 1–5. **Use the scale in PD.CHR.002 §3** (recovery time: days → minutes).

**Rubric:** from PD.CHR.002 §3 (idx 1–5 = recovery time from days to minutes).

**Automated composite (low weight, ~0.3):**
- Time from `streak_broken` / `wp_paused_due_to_overload` to restoration of the rhythm.
- No disruptions longer than N days.

**Self-report composite (dominant, 0.7):** GAD-7 (validated anxiety scale, Spitzer 2006) plus two or three questions:
- Sleep quality over the last four weeks.
- Recovery time after the most recent serious disruption.
- Use of deliberate pauses in the moment.

**Activity Hub sources:**
- `streak_broken`, `wp_paused`, `survey_gad7_response`.
- Optional wearable Integration: Oura/Apple Health (outside the MVP).

### 5.3 Proactive Learner Composite Profile Formula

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
    gate_profile_confidence: low | medium | high,       # five required characteristics only; low if N<2 for any gate characteristic
    supporting_profile_confidence: low | medium | high  # three supporting characteristics only; diagnostic, does not block the gate
}
```

The calculation engine computes confidence separately for the required and supporting profiles. A lack of evidence for Productivity, Resourcefulness, or Stress Resilience cannot lower `gate_profile_confidence` and silently block stage 5.

The calculation engine updates the profile weekly (Sunday at 23:00 MSK) from:
- `learning.domain_event` (Activity Hub)
- `learning.weekly_hypothesis` (new table, see §5.5)
- `learning.daily_plan` (new table, see §5.5)
- Self-report survey responses (`survey_response` events)

For the gate, the profile stays fresh for eight days after `computed_at`. This allows a one-day delay in the weekly calculation without allowing indefinite use of an old profile. An older value requires recalculation and gives `indeterminate`.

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

The diagnostic report displays `supporting_profile_ok` and `supporting_profile_confidence`. They inform recommendations but do not affect `transition_profile_ready`. `metric_gate_status` distinguishes a missed threshold from an inability to assess the profile. A missing profile, a `NULL` or invalid required metric, a confidence value other than `medium|high`, or a stale calculation gives `indeterminate`, not a gate pass. `real_change_gate_status` also has three states: missing evidence or evidence still being gathered (`not_started`/`in_progress`) gives `indeterminate`; explicitly rejected evidence (`gate_not_passed`) or completed but invalid evidence gives `not_passed`; only completed, valid evidence with a `gate_passed` decision gives `passed`. A known failure in either check takes precedence over uncertainty in the other. If the result is `indeterminate`, the final Boolean field stays `NULL`. The new `transition_profile_ready` field means the Proactive Learner profile is ready to count toward stage 5. It does not indicate an actual transition to the Professional Development Program. The old name `graduate_ready` stays as a deprecated alias until consumers migrate. PD.FORM.089 §5.2 determines the final stage 5 result by combining this profile with the composite RCS gate.

| Evidence state | `real_change_gate_status` |
|---|---|
| No record; collection has not started | `indeterminate` |
| `collection_status ∈ {not_started, in_progress}` | `indeterminate` |
| `completed + gate_passed` and all fields are valid and fresh | `passed` |
| `completed + gate_not_passed` | `not_passed` |
| `completed + gate_passed`, but scope, confidence, dates, or required text is invalid | `not_passed` |

### 5.5 DDL Dependencies (for calculation engine v2.0)

> This section specifies the Pack's *data schema Requirements*. A separate task implements the Migrations in the tracking database Repository (`learning` on Neon).

#### `learning.weekly_hypothesis`

Stores the weekly WeekPlan hypothesis: what to improve in `rcs_profile` or `graduate_profile`. It provides data for formula calibration and Audit of lever effects.

```sql
CREATE TABLE learning.weekly_hypothesis (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    week_start DATE NOT NULL,
    week_iso INT NOT NULL,                  -- W17, W18 ...
    target_lever VARCHAR(16) NOT NULL CHECK (target_lever IN ('W', 'M1', 'M2', 'M4', 'resources')),
    target_characteristic VARCHAR(32) NOT NULL,  -- 'clarity' | 'composure' | 'regularity' | ...
    hypothesis_text TEXT NOT NULL,           -- natural language
    expected_idx_delta SMALLINT,             -- expected gain, 0..2
    actual_idx_delta SMALLINT,               -- actual gain (filled in at WeekClose)
    closed_at TIMESTAMPTZ,
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, week_start)
);
CREATE INDEX idx_wh_user_week ON learning.weekly_hypothesis (user_id, week_start);
```

**Purpose:** supports validation of the lever matrix (§6) in the pilot. Does applying lever L improve characteristic C after N weeks?

#### `learning.daily_plan`

Stores the Day Open plan and its execution at Day Close. It provides data for measuring Regularity and Productivity.

```sql
CREATE TABLE learning.daily_plan (
    id BIGSERIAL PRIMARY KEY,
    user_id UUID NOT NULL,
    plan_date DATE NOT NULL,
    is_strategy_day BOOLEAN DEFAULT false,
    open_completed_at TIMESTAMPTZ,
    close_completed_at TIMESTAMPTZ,
    planned_slots_count SMALLINT,            -- number of planned slots
    executed_slots_count SMALLINT,           -- number of completed slots
    self_rating_state SMALLINT,              -- 1-5: Productive State in the morning
    self_rating_outcome SMALLINT,            -- 1-5: outcome quality in the evening
    golden_hour_used BOOLEAN,                -- whether the golden hour was used for difficult tasks
    created_at TIMESTAMPTZ DEFAULT now(),
    UNIQUE (user_id, plan_date)
);
CREATE INDEX idx_dp_user_date ON learning.daily_plan (user_id, plan_date);
```

**Purpose:** Input stream for Composure, Regularity, and Productivity. `learning.domain_event` already contains some of the data. This table aggregates it for faster baseline calculations.

> Implementation is a separate task: Migrations in `DS-IT-systems/learning-db` or an event gateway Projection. This does not block the lever matrix in §6, but the formulas for Regularity and Productivity (§5.2, items 4 and 6) need it.

---

## 6. Lever Matrix (A3)

> **Principle.** Levers do not affect all characteristics equally. The matrix records **hypothesized links** that the Lab needs to validate. Strength of influence: 🟢 primary, 🟡 supporting, ⚪ weak or indirect.

### 6.1 Lever × Characteristic Matrix

| Lever \ Characteristic | Clarity | Agency | Composure | Regularity | Ability to Produce | Productivity | Resourcefulness | Stress Resilience |
|------------------------|---------|--------|-----------|------------|--------------------|--------------|-----------------|-------------------|
| **W** Worldview (FORM.080 §3, CAT.001 memes) | 🟢 | 🟢 | ⚪ | ⚪ | 🟡 | ⚪ | ⚪ | 🟡 |
| **M1** Composure (methods, FORM.034) | ⚪ | ⚪ | 🟢 | 🟢 | 🟡 | 🟢 | ⚪ | 🟢 |
| **M2** IWE/ORZ (Exocortex) | ⚪ | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 | 🟡 | ⚪ |
| **M3** Professional methods | ⚪ | ⚪ | ⚪ | ⚪ | 🟡 | 🟡 | ⚪ | ⚪ |
| **M4** Systems Thinking | 🟢 | 🟡 | ⚪ | ⚪ | 🟢 | 🟢 | ⚪ | 🟡 |
| **External resources** (budget, Environment, agents) | ⚪ | 🟡 | 🟡 | 🟡 | 🟡 | 🟡 | 🟢 | 🟡 |

### 6.2 Reading the Matrix (for the Tailor)

**Bottleneck in characteristic C → choose a lever:**

| Characteristic below target | Primary lever | Supporting lever | Do not prioritize |
|-----------------------------|---------------|------------------|-------------------|
| Clarity | W (worldview) + M4 (systems analysis) | M2 (Pack formalizations) | M1 (Composure methods do not help) |
| Agency | W (the "world as System, self as actor" Phase) | M2 (an Environment that supports initiative), resources | M1, M3 |
| Composure | M1 (methods) | M2 (IWE as support), resources (protected time budget) | W, M4 |
| Regularity | M1 + resources (protect the time budget; arrange the Environment) | M2 (Day Open and Day Close rituals) | W, M4 |
| Ability to Produce | M2 (IWE pipeline) + M4 (analysis quality) | M1 (following through), resources | W (indirect) |
| Productivity | M1 (golden hour, FORM.038) + M4 (fit of the Method) | M2, resources | W |
| Resourcefulness | External resources (Professional Development Program or Partner Development Program) | M1 (slot protection), M2 (agents) | W, M4 |
| Stress Resilience | M1 (deliberate pauses and routines, FORM.024) | W (Roles, FORM.031), resources | M3, M4 (indirect) |

### 6.3 Intervention Antipatterns

| Antipattern | Description | Symptom |
|-------------|-------------|---------|
| **"Target the characteristic directly"** | Treat improving Composure as a goal in itself and assign motivational reading. | The learner consumes content but does not change behavior (PD.FAIL.055). |
| **"Use the wrong lever"** | Try to improve Clarity by assigning more M1 Composure methods. | Hours increase, but Clarity stays flat. Use W+M4. |
| **"Start with everything"** | Apply five levers at once. | Focus disperses, and no characteristic reaches its baseline. |
| **"Move on without M1"** | Introduce M4 (Systems Thinking) when M1 is below target. | The learner does systems analyses occasionally, but they never become part of Practice. |

### 6.4 Hypotheses for Validation in the Lab

> **Reformulated on 11 May 2026 using FPF C.28 CausalUse-CAL.** H1–H5 each state a rung-2 (interventional) hypothesis. The **initial evidence** is `observationalAssociation` (rung 1), based on observations of the pilot cohort. The table states supported and unsupported uses explicitly to prevent use collapse.

| Hypothesis (rung 2) | Rung-1 reformulation | Basis | Supported use | Unsupported use |
|---|---|---|---|---|
| H1. Exposure to learning track W improves Clarity after 4–8 weeks. | `exposure_W` in `weekly_hypothesis` **correlates** with the change in `clarity_idx` after 4–8 weeks. | observationalAssociation | Plan a Lab experiment. | Promise a causal outcome. |
| H2. Exposure to learning track M1 improves Composure and Regularity. | The time from `exposure_M1` to a change in `composure_idx`/`regularity_idx` **differs statistically**. | observationalAssociation | Plan an A/B test and calibrate expectations. | Automatically recommend a lever with a deadline for results. |
| H3. M2 does not improve Ability to Produce without enough M1 exposure. | Subgroups based on a preregistered `exposure_M1` dose differ in their change in `production_capacity_idx` after `exposure_M2`. | observationalAssociation | Design an interventional test. | Treat exposure to a learning track as an RCS baseline. |
| H4. Stress Resilience relates to exposure to M1 and W and to resources. | The regression `stress_resilience ~ exposure_M1 + exposure_W + resources` estimates associations. | observationalAssociation | Calibrate the matrix in §6.1. | Make a causal recommendation without an intervention. |
| H5. W may have a nonlinear effect. | The change in `clarity_idx` differs across preregistered `exposure_W` ranges. | observationalAssociation | Look for a threshold for a future test. | Use `W=3` as an RCS field or a causal trigger. |

**General C.28 rules for H1–H5:**

1. **Do not collapse rungs.** Reports always state the rung of the result. State "H1 is supported" only if the evidence matches the rung of the claim.
2. **Do not collapse evidence types.** Observational data ≠ interventional data. Moving to rung 2 requires an A/B experiment or an identifiable estimate, for example through the front-door criterion. Until then, the evidence stays at rung 1.
3. **Do not collapse uses.** A result obtained to calibrate the matrix in §6.1 does not automatically become a Tailor recommendation. Escalating its use requires interventional evidence.
4. **Preregister.** Record the hypothesis, metric, sample, and observation period before the Lab validation. Post hoc analysis does not turn rung 1 into rung 2.

### 6.5 SOTA Methods as Lever Implementations (15 July 2026)

> **Status: rung-1 candidates pending Lab calibration.** A personal guide can suggest a Method as a way to use a lever ("try Method M as an implementation of lever L"). It cannot promise a causal result ("M will improve characteristic C").

| Characteristic below target | Lever (§§6.1–6.2) | SOTA candidate methods (rung 1) |
|---|---|---|
| Clarity | W + M4 | Systems analysis of a situation (assemble a System description and a model stack); work with memes (PD.CAT.001). |
| Agency | W | The "world as System, self as actor" Phase (FORM.080 §3); distinguish the Role from the Role Performer (FORM.031). |
| Composure | M1 | Composure methods (FORM.034); deliberate pauses and routines (FORM.024). |
| Regularity | M1 + resources | **Added on 15 July 2026:** implementation intentions (Gollwitzer, d=0.65), WOOP / mental contrasting (Oettingen), event-based rather than time-based cues (Einstein & McDaniel, prospective memory), precommitment with an external witness (Ariely & Wertenbroch 2002), temptation bundling (Milkman), the "motivation × ability × prompt" model (Fogg), context cues (Wood), and self-forgiveness after a lapse (Wohl 2010). Counter-memes: SA.CAT.001 M-123–M-127, umbrella P-051. **Antimethod:** "willpower / ego depletion." A preregistered replication did not find the effect (Hagger et al. 2016). |
| Ability to Produce | M2 + M4 | IWE Work Rhythm (ORZ) pipeline; Decomposition Cascade (VDV); deliberate Practice of a domain Skill. See FORM.105 §10, family D. |
| Productivity | M1 + M4 | Golden hour (FORM.038); fit of the Method to the task. |
| Resourcefulness | External resources | Professional Development Program or Partner Development Program; slot protection (M1). |
| Stress Resilience | M1 + W | Deliberate pauses and routines (FORM.024); using Roles to create distance (FORM.031). |

**Separate item: response to a lapse (not a growth characteristic).** The FPF check for D-063 distinguishes the "lapse/attribution" nodes (13–14), which concern how a person explains a lapse to themselves, from Capability growth. In the standards Registry (FORM.105 §10), this appears in family A as "response to a lapse." The rule "a missed session ≠ a breakdown" and self-forgiveness (Wohl 2010) support recovery after a missed session. They are not methods for improving the characteristic.

**Boundary of Practice.** A plateau in regular Practice without deliberate work is the antipattern Practice Without Deliberate Work (PD.FAIL.079). Practice stays consistent, but results do not change for years. Work on a specific weakness and get immediate feedback. For the limits of applicability, see Macnamara 2014: deliberate Practice explains about 12% of variance in performance.

---

## 7. Proactive Learner Profile Gate: Two Criteria (A4)

> **Two conditions are required:** the metric gate for five characteristics and confirmation of a real-world change. They form the two PD.FORM.093 checks in the full 4→5 transition gate (PD.FORM.080 §7.1; PD.FORM.089 §5.2).

### 7.1 Condition (1): Metric Profile Meets the Baseline

All five gate characteristics (Clarity, Agency, Composure, Regularity, and Ability to Produce) need a baseline ≥4. The `gate_profile_confidence` derived from those five characteristics alone must be at least `medium`. If `gate_profile_confidence=low`, the result is indeterminate. The gate does not pass until enough evidence is available for the required characteristics. The three supporting characteristics (Productivity, Resourcefulness, and Stress Resilience) and their separate `supporting_profile_confidence` appear alongside the gate but do not block it. Their target baseline is ≥3.

See §5.4 (composition rule). This gate checks **characteristics that the Proactive Learner exhibits**. It does not replace the composite `bh + cp` RCS gate in PD.FORM.089.

**Relationship to the dual FORM.089 RCS gate:** RCS combines behavioral signal `bh` with confirmation of potential `cp`. The 093 gate checks observable properties of the person. All checks complement one another and form part of the full 4→5 gate. None substitutes for another.

### 7.2 Condition (2): Real-World Change the Candidate Produced

**Requirement.** The stage 5 candidate presents at least one **real-world change they produced at scope level 2 or higher** (PD.FORM.090; minimum: Inner Circle) in the last three months. The change must be:
- **Concrete:** an Artifact, an event, or a change in another person's behavior, not an intention.
- **Produced by the person:** not inherited or handed to them by someone else.
- **Verifiable:** the person can point to a witness or an Artifact in the physical world.

**Scope boundary (PD.FORM.090):**
- Level 1 (Self) includes a lifestyle change, a Method the person mastered, or a habit they restored. This is important evidence of development, but does not satisfy the 4→5 gate on its own.
- Level 2 (Inner Circle) means the change affects at least one other person in a family, partnership, or group of friends (≤15 people). Examples include passing on a Method, agreeing on a new way to interact, or resolving a long-standing Conflict by analyzing Roles. This is the minimum formal scope for the Proactive Learner gate. Community participation and passing on the culture remain strong supporting signs, not separate requirements (PD.FORM.003 §3). Changes at levels 3–6 also satisfy the scope condition.

**Diagnostician's procedure (≤3 questions):**

**Q1 (opening question).** "Tell me about one *real* change you made in the last three months that affected at least one other person. It needs to be something you did, not something you decided to do. What was it like before? What changed? Who did it affect, and who or what can confirm it?"

Listen for concrete details such as dates, Artifacts, and names rather than a vague description.

**Q2 (follow-up).** "What exactly did you do? Which action or Practice produced this result? Can you apply it with other people, or does it only work in this case?"

Listen for a Method the person has mastered and can repeat, rather than a lucky coincidence.

**Q3 (validation — optional if Q1 and Q2 are ambiguous).** "Who among the people affected can confirm that this change happened? What would they say if asked?"

Listen for a real witness. Note whether the person cannot answer.

**Diagnostician's decision:** before assessing confidence, verify two required conditions: `scope_level` is an integer from 2 to 6, and the change occurred in the last three months. If either condition fails, the gate does not pass, regardless of the quality of the account.

| Confidence | Indicators | Action |
|------------|------------|--------|
| **high** | Specific answer to Q1 + repeatability in Q2 + witness in Q3 | Gate (2) passes ✅ |
| **medium** | Specific answer to Q1 + repeatability in Q2 (Q3 is not asked or provides weak evidence) | Gate (2) passes ✅ (minimum) |
| **low** | Q1 is vague, scope is Self only, the change is older than three months, or Q2 points to a one-off | Gate (2) **does not pass**, and stage 5 is not confirmed. Historical `attained_stage` stays at least 4. Fresh RCS data determines `current_stage`, which can be lower. |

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

Until the dialogue ends, the record is either absent or has `collection_status ∈ {not_started, in_progress}` with no final decision. This means "evidence not yet collected" (`indeterminate`), not a negative result. When `collection_status = completed`, the Diagnostician must record one of two explicit decisions. Completed evidence that is rejected or invalid gives `not_passed`.

### 7.3 Relationship to the Three Indicators in FORM.080 §7.1

FORM.080 §7.1 defines three signs of a worldview shift: seeing the world as a System, Agency, and Role awareness. Condition (2) **does not duplicate** them. It provides an *operational check* that these indicators produced a **change in the physical world** rather than remaining Knowledge. The checks relate as follows:

| FORM.080 §7.1 indicator | How 093 gate (1) checks it | How 093 gate (2) checks it |
|------------------------|---------------------------|---------------------------|
| "The world is a System" | clarity_idx ≥ 4 | Q1 — can the person articulate the change in systems terms? |
| Agency | agency_idx ≥ 4; the RCS gate checks `cp.wld`/`cp.agt` separately | Q2 — can the person repeat the Method, indicating that they produced the result deliberately? |
| Role awareness | clarity_idx (the four questions in both directions) | Q3 — can someone affected confirm the change, indicating that it goes beyond level 1? |

Without condition (2), a candidate can perform well on gate (1) by giving the "right" answers without producing a real change. Condition (2) checks for that gap.

---

## 8. Use by Platform Roles

### 8.1 Diagnostician (MIM.R.009)

**Input:** a request to assess readiness for the 4→5 transition and the candidate's readiness profile for the Professional Development Program.

**Procedure:**
1. Read `Memory.Derived.graduate_profile` (current profile of the eight characteristics).
2. Evaluate `metric_gate_status` (§5.4).
3. If `metric_gate_status = passed`, conduct the dialogue in §7.2 (≤3 questions), track `collection_status`, and set `real_change_evidence.confidence`. Do not reuse evidence older than three months. Completed but expired evidence gives `real_change_gate_status = not_passed`. Then start collecting new evidence with status `in_progress`.
4. If `metric_gate_status = not_passed`, skip the §7.2 questions and report the bottleneck characteristic. If the status is `indeterminate`, do not assign a bottleneck based on incomplete data. Request additional evidence or a fresh calculation.
5. Return `metric_gate_status`, `real_change_gate_status`, `transition_profile_status`, `transition_profile_ready: bool | null`, `supporting_profile_ok: bool | null`, the profile, and the bottleneck if available. Return "no data" for the supporting profile if any of its three values is missing or invalid, as specified in §5.4. The supporting profile does not count toward the transition gate, as clarified on 21 November 2026 following the pilot's decision on 20 November 2026 (item 16). PD.FORM.089 §5.2 determines the final stage.

### 8.2 Navigator (MIM.R.007)

**Input:** the profile from §8.1 and the bottleneck.

**Procedure:**
1. Look up the bottleneck characteristic in §6.2 and choose a lever.
2. State the quarterly goal in terms of the lever: "raise the `cp.rhy` baseline from 3 to 4," not "improve Composure."
3. Use the narrative arc (the Role prefix guide and the worldview arc in FORM.080) to explain why.

### 8.3 Tailor (MIM.SOP.001)

**Input:** the lever from the Navigator, the profile, and the channels available to the user.

**Procedure:**
1. Select content for the lever, not the characteristic. See the antipattern in §6.3.
2. Select the channel (bot / VS Code / Claude Code) based on `cp.auto` in FORM.089 and the user's explicit choice. `cp.iwe` and `cp.exo` influence content but do not determine the channel.
3. Set the pace based on explicit user preferences, available time, and recent execution data. Do not infer it from a nonexistent FORM.089 indicator.

### 8.4 Orchestrator

**Input:** the profile, WeekPlan, and DayPlan.

**Procedure:**
1. Compare `value-now` with `baseline` for each characteristic. A sharp deviation calls for recovery, not increased workload.
2. Write `weekly_hypothesis` (§5.5) with the lever for the week and the expected gain.
3. At Week Close, write `actual_idx_delta` and use it to calibrate the lever matrix in §6.

---

## 9. Related Documents

| Document | Relationship |
|----------|--------------|
| **PD.FORM.003** | General program boundary: stage 4 marks basic completion of the Personal Development Program. Stage 5 marks advanced completion and readiness for the Professional Development Program, which starts separately. |
| **PD.FORM.001** | Two objects of development (worldview × Mastery) frame the lever matrix in §6. |
| **PD.FORM.029** | Characteristic priorities inform the gate versus supporting categories in §3. |
| **PD.FORM.062** | CSLC definitions for CHR.K.*. It does not define scales for Resourcefulness or Stress Resilience. The measures in §5.2, items 7 and 8, use PD.CHR.008 and PD.CHR.002 instead (clarified on 21 November 2026). |
| **PD.FORM.080** | Stage matrix. §7.1 combines the RCS gate with the two checks in this catalog. |
| **PD.FORM.087** | Role Trajectory and narrative arc (FORM.080 §3), linked to real-world change at scope level 2 or higher. |
| **PD.FORM.088** | Four-level model of characteristics (indicator ≠ value ≠ potential), which underlies §3.1. |
| **PD.FORM.089** | Learner RCS (`bh + cp`) complements 093. The former measures behavior and potential; the latter checks observable characteristics and real-world change. |
| **PD.FORM.090** | Scope levels 1–6. §7.2 requires level 2 or higher. Level 1 provides evidence but does not satisfy the 4→5 gate. |
| **PD.FORM.091** | Growth Map (worldview × caliber), for background. |
| **PD.CHR.001** | Creator characteristic catalog. Four of the eight characteristics already appear there, and four are new. |
| **PD.CHR.002** | Emotional Stability as an operational manifestation of CHR.K.003, used in §5.2.8. |
| **MIM.R.009 / MIM.R.007 / MIM.SOP.001** | Consumers, described in §8. |

---

## 10. Open Questions for Calibration

1. **Automated versus self-report weights.** The 0.3–0.7 range is a hypothesis. Calibration requires a pilot with independently established stages.
2. **Baseline window.** Twelve weeks for Regularity may be too long for frequent Tailor adjustments. An alternative is a four-week baseline plus a 12-week trend.
3. **N threshold for confidence.** Fewer than two Artifacts in any of the five required views gives low `gate_profile_confidence`. The gate cannot pass until enough evidence is available. The pilot needs to calibrate the N threshold and determine which types of Artifacts provide enough evidence. Low confidence in a supporting view appears separately and does not block the transition.
4. **Q3 in §7.2.** How reliable is the candidate's account of what a witness would say? Can the bot ask a witness for asynchronous confirmation? The ethics of doing so remain an open question.
5. **Stress Resilience without wearables.** The automated metrics are weak. Is GAD-7 plus self-report enough, or should the pilot require wearables?
6. **Productivity versus Ability to Produce.** Is the boundary clear enough? Test the Distinction in the pilot to determine whether #6 needs to stand alone or whether #5 and Resourcefulness cover it together.
7. **Relationship to the FORM.029 ranking.** FORM.029 ranks balance fifth. This catalog does not list it separately. Does balance need to be a ninth characteristic, or does the combined profile cover it (FORM.029 §2, row 5)?
8. **Calibrating gate strictness against the target cohort.** Condition (1), `5×≥4`, still needs calibration against the expected share of people who reach stage 5. In the pilot, what share passes the gate after 12 weeks of autonomy? Analyze the three supporting thresholds (`≥3`) separately. They can become blocking only after data is available and a separate decision is made, not through an unannounced formula change.
9. **Overlap between `agency_idx` (FORM.093) and `cp.agt`/`bh.agn` (FORM.089).** These represent different views: RCS assesses a behavioral signal and Agency potential, while `agency_idx` measures sustained Agency in the transition profile. Check whether they diverge at stages 3–4 in the pilot. If the correlation exceeds 0.95 over 12 weeks, the field may be redundant. If they diverge, both measurements are justified.
10. **Consumer Migration.** The calculation engine and stage evaluator still use the old combined confidence, the old `graduate_ready` field, and a different gate composition. Migration must add `collection_status`, the tri-state `real_change_gate_status`, and the cases `missing/in_progress → indeterminate` and `completed invalid/rejected → not_passed`. The Boolean compatibility alias must not collapse `indeterminate` into `false`. Until the separate Migration and regression check of fail-closed behavior, v1.1 remains a specification, not a claim that automated admission works.

---

## 11. Revision Criteria

**Revision criteria (FPF SoTA):** the document moves to `formed` after pilot validation on at least three 4→5 transitions with an independently established reference stage. Until then, it stays `hypothesis` / `draft`.

---

*Created on 4 May 2026. Current version: v1.1 (draft). Calibration takes place in the Lab pilot.*  
*Updated on 15 July 2026: §6.5 adds SOTA methods as rung-1 candidate implementations of the levers.*  
*On 16 July 2026, the pilot accepted §6.5 without changes. The candidates retain rung-1 status until calibration.*  
*Updated on 25 August 2026: v1.1 aligns the boundary between the Personal Development Program and the Professional Development Program, and the gate composition, with PD.FORM.003, PD.FORM.080, and PD.FORM.089. Supporting characteristics no longer count toward the blocking gate.*

