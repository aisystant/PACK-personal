---
created: 2026-03-24
epistemic_stage: hypothesis
id: PD.FORM.080
related:
  consumed_by:
  - MIM.R.009
  - MIM.R.007
  - MIM.SOP.001
  informs:
  - PD.FORM.092
  - PD.FORM.097
  - DP.SC.126
  refines:
  - PD.FORM.003
  uses:
  - PD.FORM.002
  - PD.FORM.038
  - PD.FORM.079
  - PD.FORM.087
  - PD.FORM.088
  - PD.FORM.089
  - PD.FORM.093
  - PD.FORM.094
status: draft
summary: 'Normative State Matrix By Level: 5 stages × 6 directions. Two cross-cutting
  tracks (Worldview × Mastery). M1-M4 are curriculum categories in FORM.094. The bh
  metrics and cp slices are separate behavioral and diagnostic measures in the Learner
  RCS (FORM.089); they are not equivalent to the curriculum categories. The Personal
  Development Program develops thinking Mastery, self-development Mastery, IWE Management,
  and IWE Creation. Professional methods begin only after a separate decision to start
  the Professional Development Program. Two horizons: indicators × potential (FORM.088)'
trust:
  F: 3
  G: domain
  R: 0.6
type: domain-entity
updated: 2026-11-21
---

# Formalization: Normative State Matrix By Level (Stage × Direction Normative Matrix)

## 1. Purpose

The matrix describes a person's **target state** at each learner stage (PD.FORM.003) for each of the six development directions (PD.FORM.002).

> **Boundary between the programs (PD.FORM.003 §5):** Stage 4 is the baseline completion outcome of the Personal Development Program (LR). Participants can continue on the LR trajectory to stage 5. The Proactive stage is both the advanced completion outcome of LR and the readiness and eligibility profile for the Professional Development Program (PR). Stage 5 does not belong exclusively to PR and does not automatically start that program.

The matrix serves three functions:
1. **Norm** — defines what a person should be able to demonstrate at stage N on axis M
2. **Diagnosis** — compares the Digital Twin with the norm to identify the gap
3. **Focus** — uses the leading axes to prioritize program Modules

> **Two views:** §§4–8 describe the norms for the six directions, with PD.FORM.002 as the source of truth. §9 maps these norms to five areas (PD.FORM.081) and separates Worldview from Mastery (PD.FORM.001 §5.1). The Tailor (MIM.SOP.001) uses §9.

## 2. Structure

For each stage and direction, the matrix records:
- **Current state** — the typical profile of a person at this stage
- **Target state** — the norm for moving to the next stage
- **Indicator** — an observable or measurable sign that the person meets the norm
- **Role of the axis** — leading (required for the transition) or supporting

**Indicator types:**
- Numeric (hours/week, days, frequency)
- Qualitative (Assumptions, Distinctions, scope of vision)
- Artifact-based (documents, configured Systems)
- Event-based (acts of transfer, public talks)

## 3. Focus summary

| Stage | Current state | Leading axes | Supporting axes | Shift at transition | Worldview arc |
|---------|-------------------|-------------|----------------|--------------------|------------------------|
| 1 Incidental | Learns under pressure. No rhythm or reason to learn. Typical objection: "I need to sort out the chaos first" (a false opposition — PD.FORM.098) | Worldview + Body | Skills | "I do not see the point" → "This is interesting..." | — (no awareness) |
| 2 Practitioner | Tries when prompted. Has a reason to learn but no process | Skills + Exocortex | Constraints, Body, Environment | "I try it" → "I do it every day" | "I am a System" (composure) |
| 3 Systematic | Has a rhythm but no Trajectory | Worldview + Skills + Constraints | Exocortex, Environment, Body | "I follow a learning process" → "I chart my own path" | "My Environment affects me" |
| 4 Disciplined | Has a Trajectory, builds Mastery, and starts looking outward | The three-part gate in §7.1 governs the formal transition. Worldview and Environment are development priorities, not additional gates | All at the Ability level or higher | "I chart my own path" → "We change the world" | "The world is a System, and I act within it" (§7.1) |
| 5 Proactive | Works autonomously, with a "we and the world" perspective. Passing on the culture can serve as supporting evidence | — (advanced LR profile / readiness for PR) | Ideal full profile: all axes at the Skill level. Only the conditions in §7.1 form the formal gate | Advanced LR completion / eligibility for PR | Systems worldview and agency |

## 4. Stage 1: Incidental learner

> Current state: learns only under pressure and sees no need for systematic development

| # | Direction | Role | Current state | Target state (→ Practitioner) | Indicator |
|---|-------------|------|-------------------|--------------------------|-----------|
| 1 | **Worldview** | **leading** | Meme scripts shape behavior without the learner noticing. "I do not see why I should learn" | Finds a reason to learn: sees that Worldview can change and understands the learner stages | Can explain why they learn and where they are on the map |
| 2 | Skills | supporting | No Practices. Learning means consuming content | Starts at least one Practice (time tracking) | Time tracker is running |
| 3 | Constraints | — | Treats Chaos as normal. Does not distinguish between states | Learns that the states exist | — |
| 4 | Exocortex | — | Disconnected tools and a pile of links | — (not a priority) | — |
| 5 | Environment | — | Leaves the Environment to chance and does not reflect on it | — (not a priority) | — |
| 6 | **Body** | **leading** | Does not track resources. Gets too little sleep and compensates with quick pleasures | Recognizes the link between sleep and productivity. Starts noticing their own state | Starts tracking sleep or energy |

**Why this focus:** Without a reason to learn (Worldview) and the energy to act (Body), the learner cannot establish a rhythm. These are the two levers for helping an Incidental learner advance.

**Typical entry blocker:** "I will sort out work first, then focus on myself" is a false opposition (PD.FORM.098 §2). Learners can develop their Style using whatever material they have at hand. Chaos at work is as useful for LR as a personal project. Start wherever there is room to act.

## 3.1 Two tracks across the stages (Worldview × Mastery)

> **Link to PD.FORM.001:** Worldview and Mastery are the two objects of development. They track Progress across stages without replacing the six directions (§§4–8), which remain the source of the norms. The tracks form a diagnostic grid: is the learner stuck on Understanding or on application?
>
> **Operational measurement:** In PD.FORM.089 v5.0.1, the Learner RCS uses a two-part gate: **7 bh characteristics**, which the Assessor derives automatically from events, and **13 cp slices**, which the Diagnostician assesses through dialogue. A slice is not a node: cp slices assess Creator nodes (see FORM.089 §2). The bh characteristics measure behavior (what the learner does and how much). The cp slices assess potential (depth of Understanding, quality of thinking, and capacity for growth).

**Distinction (key to Systems Thinking):**
- **Systems view** (I see the world as a System and recognize Systems around me) → **Worldview**
- **Systems analysis** (I break down a situation in terms of Roles, boundaries, and emergence) → **Mastery**

These are two sides of the same move. A Systems view without analysis is passive "Understanding." Analysis without a Systems view is technique without the big picture.

### Track 1: Worldview (what I understand about myself and the world)

| Stage | Worldview content | Key idea |
|---------|--------------------------|---------------|
| 1 → 2 | "I do not see why I should learn" → **"I can change"** (can spot memes and distinguish the stages) | Awareness |
| 2 → 3 | → **"I am a System with characteristics and potential"** (composure as a sign of functioning as a System; five Distinctions in the learner's own Domain; System ≠ characteristic; indicator ≠ potential; see FORM.088) | The self as a System that can expand |
| 3 → 4 | → **"My Environment affects me"** (first outward turn, team/project scope of vision, strategy v1) | The Environment is part of the System |
| 4 → 5 | → **"The world is a System, and I act within it"** (agency and Reflection on Roles; mission, community, and transfer can serve as supporting evidence) | The world as a System and the self as an actor |
| 5 | **Systems worldview and agency.** Understands why, what, when, and how, both in their own development and in the Systems around them (see §8). Deliberately expands their own potential | Proactive actor |

### Track 2: Mastery (what I can apply)

PD.FORM.094 defines four Mastery curriculum categories. The first three cover applied Methods, and the fourth covers thinking techniques. The categories are not RCS fields.

| Subdirection | What it includes | Where it leads |
|----------------|-----------|-------------|
| **M1. Self-development and composure Methods** | Time tracking, slow reading, thinking through writing and verbalization, leisure, **productive-state Monitoring (FORM.038) + the golden-hour rule (planning around one's state)**, personal Strategizing and planning, Environment Formation, daily routines, and physical activity | Stages 1→2 and 2→3 (the main axis of LR) |
| **M2. Methods for using tools** | Exocortex (inbox → note → Pack), IWE as an Environment, ORZ culture (Opening–Work–Closing), and AI agents. The separate RCS in FORM.089 tracks two related but distinct cp slices: cp.iwe (IWE Management) and cp.cre (IWE Creation). | Stages 2→3 (set up the pipeline), 3→4 (assemble IWE), and 4→5 (IWE runs autonomously and the learner reconfigures it deliberately) |
| **M3. Professional Methods** | Methods specific to the user's profession. **LR points out the need to develop these Methods but does not teach them.** The Professional Development Program covers them | After entry into PR. A learner can reach stage 5 within LR, but M3 begins only in PR |
| **M4. Systems Thinking techniques** | Systems analysis of a situation: Roles, boundaries, the System of Interest and its creation Systems, creation chains, and emergence. Thinking Mastery is a distinct kind of Mastery | Stages 3→4 (key move) and 4→5 (consolidation) |

### Summary grid: two tracks × five stages

| Stage | Worldview | Mastery (leading subdirections) |
|---------|---------------|-------------------------------------|
| **1** | "I do not see why," and memes remain hidden | Starts M1 (time tracking) and builds the first piece of IWE in a safe personal project: a note of their own, a browser conversation, and initial records relevant to `cp.iwe/cp.cre` |
| **2** | "I can change" | Builds M1 (four composure Practices) and starts using M2 (inbox). The expected IWE Management profile is around `cp.iwe=2`, but the Diagnostician confirms the value separately |
| **3** | "I am a System" | Moves M1 from Ability toward Skill and runs the M2 pipeline (≥10 notes/week). The expected profile is `cp.iwe≈3`. Begins systematic IWE Creation and starts M4, but the curriculum categories do not determine `cp.iwe/cp.cre` |
| **4** | "My Environment affects me" → "The world is a System" | M1 reaches Skill level and M2 IWE runs autonomously. Applies IWE Creation and M4 to personal projects. Actual `cp.iwe/cp.cre` values remain independent diagnostic slices |
| **5** | "Systems worldview and agency" | M1+M2+M4 are mature. cp.cre can deepen, and passing on a Method remains supporting evidence. This is an advanced LR outcome. **M3 starts after entry into PR**, not automatically when the learner reaches stage 5 |

### Mapping the tracks to the six directions for routing (§§4–8)

The table links curriculum categories in FORM.094 to diagnostic observations in FORM.089 solely to help select the next intervention. It does not turn M1–M4 into RCS fields or let readers derive one value from another.

| Track / subdirection | Six directions (FORM.002) | RCS cp slice (FORM.089) |
|------------------------|--------------------------|------------------------|
| Worldview | Worldview (directly) + the Worldview aspects of Skills, Constraints, and Environment | cp.wld |
| Mastery M1 (composure) | Skills + Body + Constraints | cp.rhy + cp.skl |
| Mastery M2 (tools) | Exocortex + Environment (work culture) | **cp.iwe (Management) + cp.cre (Creation)** — two independent axes since v5.0 |
| Mastery M3 (professional Methods) | Outside LR (beyond the scope of the directions in §§4–8) | cp.knw (informational) |
| Mastery M4 (Systems Thinking) | A subset of Worldview (Systems view) + a distinct thinking track (Systems analysis) | cp.int |

> **M notation vs. cp notation.** M1-M4 are the curriculum categories in PD.FORM.094 (what the learner develops). cp.* are the independent diagnostic slices in PD.FORM.089 (what the Diagnostician confirms). They are not synonyms, and neither set of fields determines the other. The table only shows links for choosing the next intervention.

**How the two tracks work:** Worldview is the machine code (what I take to be true about the world). Mastery is the runtime (what I can do). Progress requires both. Changing only the Worldview without learning Methods leads to "I understand, but I do not act." Learning only the Methods without changing the Worldview leads to "I act, but I do not see why."

### Why the program develops exactly two objects

The two tracks reflect two fundamental dimensions of a person as a System.

**Track 1: Information → Knowledge → Worldview.**  
The Creator gets information from many sources: concepts, Case Reviews, Experience, and observations from Practice. The Creator processes information into Knowledge. Knowledge tested through Practice and Reflection compiles into a Worldview: the "machine code" that determines how the Creator sees the world. The program provides an information Environment with Distinctions, models, and Case Reviews from which the Creator builds Knowledge.

**Track 2: Methods in real life → Mastery.**  
Learners develop Ability only through Practice: ORZ rituals, time tracking, Pack work, and Systems analysis of tasks. M1-M4 are the curriculum categories in PD.FORM.094. The separate RCS in PD.FORM.089 collects behavioral `bh` signals and diagnostic `cp` slices without deriving them from those categories. Mastery spans all Domains of application, including developing the Body and shaping the Environment. The program provides the Methods and an Environment in which to practice them.

**Practice feeds both axes at once.** The Creator *gains information* that informs Worldview and *practices Methods* that build Mastery. The Distinction is not about the source (theory vs. Practice). It is about *what changes*: the picture of the world or the ability to act.

**Why two, rather than more.** The six directions (FORM.002) and four tracks (§3.2) are thematic views: they show *where* development is directed. Worldview × Mastery are cross-cutting dimensions: they show *how* development happens in any direction. A separate Body or Environment axis would duplicate Domains already covered by Mastery.

> **Implication for measurement.** If a Creator characteristic declines, identify the axis. For Worldview, build an information Environment with Distinctions, cases, and Reflection. For Mastery, provide a Method and Practice. The mapping matrix in FORM.093 §6 applies this principle.

### Two horizons for the Mastery track (indicators × potential)

The LR→PR continuum works on two time horizons at once (see FORM.088):

| Horizon | What changes | Means | Leading subdirection |
|----------|-------------|---------|------------------------|
| **Short term** | Indicators for characteristics such as composure, rhythm, and productive state | Regular Practice, Methods, and focused slots | Curriculum categories M1/M2; related but independently assessed slices `cp.rhy`, `cp.skl`, and `cp.iwe` (stages 1→3) |
| **Long term** | Potential: the scale on which the program measures indicators expands | Foundational development, Systems Thinking, and the Intelligence Stack | Curriculum categories M2/M4; independently assessed `cp.cre` and `cp.int` for stages 3→4 and the advanced 4→5 trajectory within LR. Stage 5 confirms readiness for a separate decision about PR |

**Why the Distinction matters:** Working only on indicators leads to a ceiling. Working only on potential leads to Knowledge without application. Stages 1→3 emphasize indicators. Stages 3→4 expand potential up to the baseline LR outcome. The 4→5 transition can take place within LR while also building readiness for PR. This is what the shift "from composure to creation" means in practice.

### LR program economics

> Source: PD.FORM.092.

LR operates as a mass-market product through three elements: methodology, Platform, and Adaptive Personalization. It assumes the following economic conditions:

| Parameter | Value | Role in the stage matrix |
|---|---|---|
| **Price** | Up to $10/week for the full offering | Target affordable price for the full set of IWE Services. Price is not a stage gate (PD.FORM.097 §4; PD.FORM.092 H6) |
| **Time** | 10 h/week for full participation at stages 4–5 | Product planning target. Entry and growth follow the 2/4/6/10/10 h progression; FORM.089 governs the full transition |
| **Consent** | Populating the Digital Twin (T3+, DP.SC.112) | Activates the Derived layer of Memory so the Diagnostician (MIM.R.009) can determine the stage and identify the gap against the matrix |

**Economics without the three elements:** One-to-one mentoring costs O(N) for N participants. With all three elements, the cost is O(1) per participant beyond the base Infrastructure. This makes a mass program possible (PD.FORM.092 §2).

**Implications for the stage matrix:** At stages 1–3, the Platform takes over the Mentor's functions of diagnosis, adaptation, and motivation (Diagnostician + Tailor + Navigator + Memory). At stage 4, LR uses a hybrid approach. The mass program covers the basics, but the learner needs a human Mentor or peer community (see PD.FORM.092 §8 H3, H7). The advanced LR trajectory can take a learner to stage 5. A separate decision to start PR changes the program, not the stage already confirmed. See also "Matrix consumers" in §10.

## 3.2 Four learner Progress tracks (demand-side view)

> This view supplements §3.1 (the Worldview × Mastery tracks). It separates applied Mastery into its own strands and treats Systems Thinking as a distinct track.

Learners advance through the Mastery stages along **four parallel tracks**, each with its own pace:

| # | Track | Content | Mapping to the six directions (PD.FORM.002) |
|---|-------|-----------|----------------------------------------|
| 1 | **Worldview and Knowledge** | Picture of the world, Assumptions, scope of vision, Distinctions | Worldview |
| 2 | **Personal composure Methods** | Organization, rhythm, states, and self-development | Skills + Constraints + Body |
| 3 | **Methods for using tools** | Exocortex, IWE, AI agents, and pipeline | Exocortex |
| 4 | **Systems Thinking** | Seeing Systems, Roles, influence, and agency | Worldview + Environment |

**How this view differs from the others:**
- **Six directions** (§§4–8) — supply-side: what the development System offers
- **Five areas** (§9, FORM.081) — program-side: how LR is organized
- **Two tracks** (§3.1) — runtime-side: machine code (Worldview) vs. runtime (Mastery)
- **Four tracks** (this section) — demand-side: what the learner experiences as parallel Trajectories

**Use:** The Navigator (MIM.R.007) uses the four tracks to explain where the learner is. These tracks are closer to the learner's experience than the six directions are.

### 3.3 Four quadrants: {self | tool} × {management | development} (alternative view)

> This third view complements §3.1 (two tracks) and §3.2 (four demand-side tracks). It gives external LR readers a framework for understanding the program on its landing page and in introductory materials. PD.FORM.089 §§5.1–5.4 still governs stage calculation.

The view crosses two axes.

**Axis 1 — object.** Race-car ontology (PD.FORM.089 §1): Pilot (person) vs. Machine (IWE). The Pilot builds Worldview and Mastery. The Machine builds Packs, the Environment, and agents.

**Axis 2 — type of intervention.** Management maintains the norm (operates at the level already reached). Development raises the norm (changes how the System is organized and raises its ceiling). See the Tier-B Distinction "Maintaining the norm ≠ raising the norm" in `.claude/rules/distinctions.md`.

| | Management (maintain the norm) | Development (raise the norm) |
|---|---|---|
| **Self** (Pilot) | Self-management ↔ cp.rhy (Rhythm, Body node) | Self-development ↔ cp.skl (Self-Development Mastery, M1) |
| **Machine** (IWE) | Tool Management ↔ cp.iwe (M2, User 1–3 axis) | Tool Development ↔ cp.cre (M2, Developer 1–3 axis) |

cp.wld and cp.int (Worldview + Systems Thinking, M4) do not form a fifth cell. They provide the foundation for all four quadrants. See §3.1 on Worldview as machine code that applies to every quadrant.

**Order of the cells.** cp.rhy is the entry requirement. Without rhythm (self-management), the learner cannot sustain the other three quadrants (PD.FORM.089 §2, which makes cp.rhy mandatory). After that, the sequence follows the summary grid in §3.1: cp.skl develops at stages 1→3 (building M1), cp.iwe at stages 2→3 (launching the pipeline), and cp.cre at stage 3 and above (moving into Creation). This view gives external readers simpler names for the existing sequence. It does not introduce a new one.

**Quadrant target states.** Each cell defines a target state for the learner. Management means making full use of current potential. Development means increasing that potential.

| Quadrant | Target state | Content |
|---|---|---|
| Self-management | Composed person | Keeps attention on the chosen focus and makes full use of current potential. Practices include regular sleep, physical activity, nutrition and recovery, information hygiene, alternating exertion and recovery (Pomodoro sessions or focused slots), productive-state Monitoring (PD.FORM.038), planning around one's state (the "golden hour," PD.FORM.038 §4.1), and protecting slots. Observing beliefs through a meme audit is an entry point to the cross-cutting cp.wld track |
| Self-development | Person who develops continuously | Systematically increases potential through Methods M001–M008 (time tracking, the learner Method, slow reading, thinking through writing, thinking through verbalization, organizing leisure, Environment Formation, and Strategizing). Learners also apply these Methods to the cross-cutting cp.wld track, but the Methods themselves belong to Mastery (cp.skl), not Worldview |
| Tool Management | Suit Operator | Uses the Pilot–Machine combination skillfully and realizes its current potential. Covers the 14 elements of the IWE work culture (DP.M.008). Elements 7 (Architecture Gate) and 14 (System Evolution) give the operator built-in ways to move into Creator mode (the Tool Development quadrant) |
| Tool Development | Master Suit Builder (own workshop) | Increases the suit's potential through Pack design, Skills, MCP tools, Protocol extensions, custom agents, and FMT Templates |

Self-management Practices and self-development Methods can address the same subject, such as leisure or planning. The Distinction is the type of intervention: carrying out a Practice maintains the norm; establishing Method M006 raises it. IWE rituals (Day/Week/Month Open/Close) belong to Tool Management as part of the culture in DP.M.008, even though they support composure.

**Link to the four universal guides** (aisystant/docs `docs/ru/personal-design/`):

| Guide | Quadrant(s) |
|---|---|
| 1. "Systematic Self-Development" | Introduces the race-car ontology and the full framework. Focuses on self-management |
| 2. "Self-Development Methods" | Self-development (M1, cp.skl) |
| 3. "IWE: Work and Development" | Tool Management (cp.iwe) + Tool Development (cp.cre). The title reflects both Machine quadrants: "work" means management, and "development" means development |
| 4. "Introduction to Systems Thinking" | The cross-cutting foundation (cp.int + cp.wld), not a separate quadrant |

**Use:** On 2 July 2026, the decision was made to use this framework to explain LR in external materials, including the landing page and introductory materials. PD.FORM.089 §§5.1–5.4 still governs stage calculation.

## 5. Stage 2: Practitioner learner

> Current state: tries when prompted. Has a reason to learn but no process

| # | Direction | Role | Current state | Target state (→ Systematic) | Indicator |
|---|-------------|------|-------------------|-----------------------------|-----------|
| 1 | Worldview | supporting | Writes initial Assumptions. Understands the stages | Applies Distinctions such as description vs. embodiment and Role vs. Role Performer. Reflects on Worldview | Five key Distinctions in their own Domain |
| 2 | **Skills** | **leading** | Starts two Practices (time tracking and reading). At Explanation level | Four Practices at Explanation → Ability level. Daily slot | ≥6 h/week; daily slot for four weeks |
| 3 | Constraints | supporting | Knows the states exist | Recognizes Chaos, Ceiling, and Pivot in themselves. At the pause point, says "I am trying it" | Starts a state log |
| 4 | **Exocortex** | **leading** | Has an inbox and initial notes | Configures the Exocortex: inbox → note → draft. Runs the pipeline | Completes an Audit; ≥10 notes/week |
| 5 | Environment | supporting | Does not shape the Environment deliberately | Protects slots from interruptions. Sets up ways to reduce distractions | Protects slots |
| 6 | Body | supporting | Starts tracking sleep | Maintains a reasonably stable routine and gets regular physical activity | ≥4 nights with 7+ h of sleep; physical activity ≥3 days/week |

**Why this focus:** Skills provide the process, and the Exocortex provides the tools. Together they turn "I try it" into "I do it every day."

## 6. Stage 3: Systematic learner

> Current state: has a rhythm but no Trajectory. Follows a process rather than pursuing a goal

| # | Direction | Role | Current state | Target state (→ Disciplined) | Indicator |
|---|-------------|------|-------------------|--------------------------------|-----------|
| 1 | **Worldview** | **leading** | Applies Distinctions and reflects on Worldview | Scope of vision reaches at least team/project level. Deliberately refactors Assumptions. Starts shifting from "I" to "we" | Personal strategy v1; documents ≥1 Pivot |
| 2 | **Skills** | **leading** | Four Practices, a daily slot, and ≥6 h/week | Eight Practices at Ability → Skill level. ≥10 h/week. Consistent Work Products | ≥10 h/week; ≥2 Work Products/month; Pack draft with ≥10 entities |
| 3 | **Constraints** | **leading** | Recognizes the states. At the pause point, says "I am trying it" | Identifies bottlenecks and addresses them systematically. Moves from Pivot to Growth | Streak of ≥14 productive days; trigger log |
| 4 | Exocortex | supporting | Pipeline runs, with ≥10 notes/week | IWE assembly is underway, with four views identified. Pack is a draft | Pack has ≥10 entities; describes IWE |
| 5 | Environment | supporting | Protects slots and reduces distractions | Shapes the Environment deliberately. Starts trying to influence it | ≥1 mini-project with an external result |
| 6 | Body | supporting | Maintains a stable routine and gets regular physical activity | Method ladder has ≥10 rungs. Resources no longer constrain Progress | ≥5 nights with 7+ h of sleep; physical activity ≥4 days/week |

**Why this focus:** Worldview, Skills, and Constraints support the move to a Development Trajectory. The three drivers are broader scope, Mastery of Methods, and systematic work on bottlenecks.

## 7. Stage 4: Disciplined learner

> Current state: has a Trajectory, builds Mastery, and starts looking outward

| # | Direction | Role | Current state | Target state (→ Proactive) | Indicator |
|---|-------------|------|-------------------|-------------------------|-----------|
| 1 | **Worldview** | development focus; supporting, not a gate | Team/project scope of vision. Strategy v1 | Looks outward and states testable Assumptions. A mission or a community-level scope of vision can be a local sign of Progress, but neither is mandatory | Supporting: qualitative "why, what, how, and when" rubric and history of Pivots |
| 2 | Skills | supporting | Eight Practices at Ability → Skill level, ≥10 h/week | All eight Practices at Skill level. Transfers Methods across disciplines | Sustains ≥10 h/week for ≥12 weeks; ≥3 Work Products/month |
| 3 | Constraints | supporting | Addresses bottlenecks systematically | Setbacks ≤1/month; recovery ≤1 day | Streak of ≥20 productive days |
| 4 | Exocortex | supporting | IWE assembled; Pack draft | IWE runs autonomously. Pack passes peer review | IWE needs no daily setup; ≥15 notes/week |
| 5 | **Environment** | development focus; supporting, not a gate | Starts trying to influence the Environment | **"We and the world."** Can shape the Environment, pass on the culture, or initiate work in a community | Supporting: acts of transfer and an increase in warm inbound contacts; not a separate gate |
| 6 | Body | supporting | Method ladder with ≥10 rungs | Maintains their resource base on autopilot | ≥5 nights with 7+ h of sleep; physical activity ≥5 days/week |

**Why this focus:** Worldview and Environment guide the outward turn and inform development recommendations. A mission, community participation, and cultural transfer remain local or supporting evidence. Only §7.1 confirms the transition.

### 7.1 Disciplined → Proactive transition criterion: stage 5 and readiness for PR

> **Formal gate for the 4→5 transition (three parts):**
> 1. **Composite RCS gate** — PD.FORM.089 §§5.1–5.2, 12.3: The Assessor confirms the stage 5 behavioral signal from `bh`, including accumulated hours and consistency. The Diagnostician confirms a score of 5 in each of the five slices: `cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, and `cp.agt`. The pilot made this decision on 20 October (PD.FORM.089 §5.2). On 21 November 2026, the requirement replaced the previous wording, "`cp.agt ≥ 4`." All blocking cp assessments must be no more than six months old.
> 2. **Transition profile metrics gate** — PD.FORM.093 §§5.4, 7.1: All five required characteristics (clarity, agency, composure, regularity, and ability to produce) have a baseline ≥ 4. Confidence based only on those five characteristics is ≥ medium. The program measures and displays the three supporting characteristics and their confidence separately. They do not block the transition.
> 3. **Real-world Change gate** — PD.FORM.093 §7.2: In no more than three questions, the Diagnostician confirms at least one Change the learner produced at scope level 2 or higher (PD.FORM.090; at least the Close Circle), with confidence ≥ medium. The Change and the diagnostic Session must be no more than three months old.

The required hours, regularity, and mandatory characteristic metrics are necessary as part of the full gate in §7.1. They are **not sufficient** on their own for the Disciplined → Proactive transition. Acts of transfer and community participation support the evidence of an outward turn, but they are not separate requirements. Without a confirmed Change at scope level ≥2, the person remains Disciplined even with ideal composure metrics.

**Why three conditions:** The behavioral signal and cp confirmation show consistency and potential. The transition profile shows which characteristics the learner demonstrates. Neither establishes on its own that the learner made a Change in the physical world (PD.FAIL.055, Knowledge Without Compilation). Condition (3) checks that the change in Worldview led to action rather than remaining Knowledge. See PD.FORM.093 §7.2.

**Three signs of an outward shift in Worldview:**

| Sign | What to observe | Qualitative indicator |
|---------|---------------|--------------------------|
| **"The world is a System"** | Sees the Systems they belong to (family, team, city, industry) and their own Role in them. Moves from "I improve" to "I have an effect" | Can describe ≥2 Systems in which they act, their Role in each, and where they can make a difference |
| **Agency** | Shifts from "I manage myself" to "I initiate Changes around me." Decides what to do without waiting for an assignment | ≥1 self-initiated project with an external result |
| **Role awareness** (PD.FORM.087) | Deliberately performs ≥3 Creator Roles at once. Understands which Role is in focus and why | Can name their active Roles (Learner + ?) and explain how they allocate their investments |

**Worldview arc as a qualitative interpretation of evidence:**
- **Stage 1:** "I can change" (prerequisite; no Systems view yet — §3) — PD.FORM.087 §5
- **Stage 2:** "I am a System" (composure, focus on self) — PD.FORM.034
- **Stage 3:** "My Environment affects me" (start of the outward turn) — PD.METHOD.007, Environment Formation
- **Stage 4:** "The world is a System, and I act within it" (outward turn)
- **Stage 5:** "Systems worldview and agency" (full autonomy — §3) — a narrative outcome checked through `cp.wld`/`cp.int`, the FORM.093 profile, and a real-world Change. It is not a fourth gate

**Diagnosis (for the Diagnostician, MIM.R.009):**  
When assessing readiness for the 4→5 transition, check all three conditions of the formal gate:
1. the composite RCS profile `bh + cp` under PD.FORM.089;
2. the five mandatory transition-profile characteristics under PD.FORM.093, with a profile `computed_at` timestamp within the past eight days;
3. a confirmed real-world Change under PD.FORM.093 §7.2.

If any condition fails, do not confirm stage 5. For a candidate with a previously confirmed stage, the historical `attained_stage` remains at least 4. Calculate `current_stage` from the latest RCS profile; it can be lower. If the core cp profile is current, calculate the current stage using `min(recommended_stage, core_cp_floor, 4)` from PD.FORM.089 §5.2. An expired core profile yields `current_stage = None` and `stage_evaluation_status = indeterminate` without changing the historical `attained_stage`. A low `cp.agt` blocks only the 4→5 transition. Base the recommendation on the condition that failed: restore the behavioral rhythm, improve the relevant core cp slice, agency, or characteristic, or make and confirm a Change before confirming stage 5. Make the decision to start PR separately. A particular version of PR may also check operational readiness for its work Environment: joining independently, framing real work, delegating within limits to AI, preserving Context, verifying independently, and presenting the result. This is a **program admission gate**, not a fourth condition for stage 5. It does not make `cp.iwe` or `cp.cre` blocking slices.

## 8. Stage 5: Proactive learner (advanced LR outcome and PR readiness profile)

> Current state: works autonomously with a "we and the world" perspective. A person can reach this state as an advanced LR outcome. The same profile confirms readiness for the Professional Development Program.
>
> **Status of the rows below:** They describe the ideal full profile and provide guidance for further development. Only the three-part gate in §7.1 formally confirms stage 5. The Diagnostician assesses the supporting axes, including whether the learner maintains their physical resources independently. These axes inform recommendations but do not block the transition.

| # | Direction | Current state | Entry profile for the Professional Development Program | Indicator |
|---|-------------|-------------------|-------------------------------|-----------|
| 1 | **Worldview** | Ideal supporting profile: the scope of vision can reach community level, and the learner may state a mission. Assumptions are testable. The learner deliberately refactors their Worldview | Ready for organization- or industry-level work. Has the Worldview foundation for the Intellectual and Professional Roles | Supporting: "why, what, how, and when" rubric, history of Pivots, and actions at the relevant scope of vision |
| 2 | **Skills** | All eight self-development Practices at Skill level (automatic). Transfers Methods across disciplines. Produces consistent Work Products | Ready to learn professional Methods. Performs Conceptual Work at the level of the Intellectual Role | Sustains ≥10 h/week for ≥12 weeks; ≥3 Work Products/month; peer review; transfer in ≥2 Domains |
| 3 | **Constraints** | Growth is the default state. Setbacks ≤1/month; recovery ≤1 day. Addresses bottlenecks systematically | Addresses team and project Constraints as well as personal ones | Streak of ≥20 days; ≥1 example of systematically removing someone else's bottleneck |
| 4 | **Exocortex** | IWE runs autonomously (all four Architecture views). Uses the Exocortex as a working tool. Configures AI agents. Takes work all the way from inbox to product | Uses IWE as a Platform for professional activity | IWE runs without setup; ≥15 notes/week; Pack with ≥10 entities and peer review; current Digital Twin |
| 5 | **Environment** | Ideal supporting profile: sees surrounding Systems and can shape the Environment, pass on the culture, or initiate work in a community | Ready to shape a professional Environment and work Systems | Supporting: an act of transfer, a change in warm inbound contacts, or another observable sign of influence; not a gate |
| 6 | **Body** | Resource base is stable and runs on autopilot. Method ladder with ≥10 rungs. Routine, physical activity, and recovery do not require willpower | Resources do not become a Constraint as workload rises | ≥5 nights with 7+ h of sleep; physical activity ≥5 days/week; energy is not a Constraint for ≥4 weeks |

**Ideal full profile:** All axes are at Skill level, and none take priority. The profile is balanced. This is a development target, not an extra condition beyond the formal gate in §7.1.

**Key marker:** Sets their own work agenda. Decides what to do next for ≥4 weeks while maintaining their rhythm.

### 8.1 Proactive: four questions for a Systems worldview

> A Proactive learner understands **why, what, when, and how**, both internally and externally. This matrix makes the outward turn in §7.1 ("The world is a System, and I act within it") concrete. The Diagnostician (MIM.R.009) uses it as a qualitative rubric for `cp.wld`/`cp.int` during cp confirmation.

| Question | Internal dimension | External dimension |
|--------|-------------------------------|------------------------------|
| **Why** | I can state my own reason. If I have a mission, it reflects what matters to me. I do not need a mission document. I recognize my Assumptions | I can explain what I contribute to the Systems in which I act (family, team, community) |
| **What** | I know my leading Roles, Constraints, and bottlenecks. I know my current state | I see the Systems of Interest and their creation Systems. I distinguish Roles, Methods, and Work Products |
| **When** | Continuously. Development is a way of life, not a campaign. I maintain my rhythm without external pressure for ≥4 weeks | As the situation requires, when the System of Interest needs action or the Environment opens a window |
| **How** | I follow Methods. Self-development Methods run automatically at Skill level, freeing my attention for what matters | I use Systems Thinking techniques (M4): Systems analysis, Roles, boundaries, and emergence. I apply them to other people's projects as well as my own |

**Key point:** At stages 1–4, learners answer these questions **partially**. For example, the internal "why" emerges at stage 2 and the internal "what" at stage 3. At stage 5, they **answer all four questions in both dimensions, filling all eight cells**.

**Diagnostic sign:** If the learner fills all eight cells without prompting, this supports the maturity of `cp.wld`/`cp.int`. An empty cell is a signal to recheck those slices. The final stage follows the formal criteria in PD.FORM.089 §§5, 12.3 and the two checks in PD.FORM.093 §7.

**Entry requirements for the Professional Development Program:** This profile. A learner can develop and confirm it while still on the advanced LR trajectory.

## 9. Mapping the LR→PR continuum to five areas (PD.FORM.081)

> Six directions → five areas. Stages 1→4 form the main LR trajectory. The 4→5 block describes its advanced continuation and how it builds readiness for PR. This view excludes "Skills and Mastery" as a separate area because a Method combines Knowledge and a tool. See PD.FORM.081 for details.

For each stage and area, the tables show what changes in **Worldview** (machine code) and **Mastery** (runtime).

### Stage 1→2: Leading areas — Knowledge + Body

| Area | Worldview: current → target | Mastery: current → target |
|---------|----------------------------------|-------------------------------|
| **Knowledge** | "I do not see why I should learn" → "I have a reason and can see the stages" | No Practices → starts time tracking and reading |
| Tools | Disconnected tools in a pile → not a priority | — |
| Constraints | Chaos is normal → knows the states exist | — |
| Environment | Leaves the Environment to chance → not a priority | — |
| **Body** | Does not track resources → sees the link between sleep and productivity | Gets too little sleep → starts tracking sleep or energy |

### Stage 2→3: Leading areas — Tools + Constraints

| Area | Worldview | Mastery |
|---------|--------------|------------|
| Knowledge | Initial Assumptions → five Distinctions in their own Domain | Two Practices → four Practices at Explanation → Ability level |
| **Tools** | "Tools are utilities" → "The Exocortex is a pipeline" | Inbox and first notes → pipeline running, ≥10 notes/week |
| **Constraints** | Knows about the states → recognizes Chaos and Ceiling in themselves | — → pauses to say "I am trying it" and starts a log |
| Environment | Does not shape the Environment → protects slots | — → sets up ways to reduce distractions |
| Body | Starts tracking their state → keeps a stable routine | — → physical activity ≥3 days/week |

### Stage 3→4: Leading areas — Knowledge + Constraints + Environment

| Area | Worldview | Mastery |
|---------|--------------|------------|
| **Knowledge** | Applies Distinctions → reaches team-level scope of vision and refactors Assumptions | Four → eight Practices at Ability → Skill level, ≥10 h/week |
| Tools | Pipeline works → "IWE assembly is underway" | Pack draft with ≥10 entities |
| **Constraints** | Recognizes the states → addresses bottlenecks systematically | Pause point → streak of ≥14 days and a trigger log |
| **Environment** | Protects slots → starts trying to influence the Environment | — → ≥1 mini-project with an external result |
| Body | Maintains a stable routine → resources no longer constrain Progress | Method ladder with ≥10 rungs |

### Stage 4→5: Advanced LR trajectory and readiness for PR; leading areas — Environment + Knowledge

| Area | Worldview | Mastery |
|---------|--------------|------------|
| **Knowledge** | Looks outward. Community-level scope of vision and a mission are possible supporting signs, not a gate | All eight Practices at Skill level; transfers them across disciplines |
| Tools | IWE assembly is underway → IWE runs autonomously | Pack peer review, ≥15 notes/week |
| Constraints | Addresses Constraints systematically → setbacks ≤1/month | Recovery ≤1 day, streak of ≥20 days |
| **Environment** | Starts trying to influence the Environment → "We and the world"; shapes the Environment | Supporting: passes on the culture or starts a community initiative; not a stage requirement |
| Body | Resources do not constrain Progress → maintains them on autopilot | ≥5 nights with 7+ h of sleep; physical activity ≥5 days/week |

## 10. Matrix consumers

| Consumer | What it takes | How it uses it |
|-------------|-----------|----------------|
| **Diagnostician** (MIM.R.009) | Current state + indicators | Uses the norms as the cp diagnostic rubric. Calculates the final stage under PD.FORM.089, with checks under PD.FORM.093 |
| **Tailor** (MIM.SOP.001) | Leading axes + target state | Prioritizes Modules that close the gaps on the leading axes |
| **Navigator** (MIM.R.007) | Full matrix | "You are here. This is your next step. Focus on this." |
| **Orchestrator** | Gate indicators | Records stage 5 confirmation and coordinates a separate decision about routing to PR. Does not start the program automatically |
| **DS-principles-curriculum** | Norms → Modules | Identifies which cells and topics close each gap |
| **Digital Twin (L3 derived)** | Indicators | Uses formulas: L1+L2 → indicator for the axis → comparison with the norm |
| **Professional Development Program** | Stage 5 profile | Defines the entry requirements |

## 11. Related documents

- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.FORM.002 Six Directions of Self-Development](PD.FORM.002-development-directions.md)
- [PD.FORM.079 Three Attention Objects for Beginners](PD.FORM.079-three-attention-objects-beginner.md)
- [PD.FORM.081 Five Application Areas of the Personal Development Program](PD.FORM.081-five-development-areas.md)
- [PD.FORM.087 Creator Role Trajectory Model](PD.FORM.087-creator-role-trajectory.md)
- [PD.ROLE.001 Learner](../roles/PD.ROLE.001-learner.md)

> On 17 December 2026, the author chose "scope of vision" as the name of the Worldview parameter because caliber is assessed by what the Creator has built. See Caliber Lens (PD.METHOD.086) for the field of vision.

