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
summary: 'Normative state matrix: 5 stages × 6 development directions. Two cross-cutting
  tracks (worldview × mastery). M1-M4 are curriculum categories in FORM.094. The bh
  and cp measures in the RCS (FORM.089) are separate behavioral and diagnostic slices.
  They are not equivalent to the curriculum categories. Personal Development (LR)
  develops thinking mastery, self-development mastery, IWE management, and IWE creation.
  Learners begin mastering professional methods only after a separate start in Work
  Development (RR). Two horizons: indicators × potential (FORM.088)'
trust:
  F: 3
  G: domain
  R: 0.6
type: domain-entity
updated: 2026-11-21
---

# Formalization: Normative State Matrix By Level (Stage × Direction Normative Matrix)

## 1. Purpose

The matrix describes the **target state** for a person at each learner stage (PD.FORM.003) across all 6 development directions (PD.FORM.002).

> **Boundary between the programs (PD.FORM.003 §5):** Stage 4 is the baseline completion outcome for Personal Development (LR). A participant can continue along the LR trajectory to stage 5. Proactive is the advanced LR completion outcome and also serves as the readiness and admission profile for Work Development (RR). Stage 5 does not belong exclusively to RR and does not start RR automatically.

Three functions:
1. **Normative benchmark** — defines the expected state for a person at stage N on axis M
2. **Diagnosis** — compares the digital twin with the benchmark to identify a gap
3. **Focus** — uses the leading axes to prioritize program modules

> **Two views:** §§4-8 define the benchmarks for the 6 directions (PD.FORM.002, the source of truth). §9 maps them onto 5 areas (PD.FORM.081) and separates worldview from mastery (PD.FORM.001 §5.1). The Tailor (MIM.SOP.001) uses §9.

## 2. Structure

For each direction at each stage, the matrix specifies:
- **Current state** — the typical profile of a person at this stage
- **Target state** — the benchmark for moving to the next stage
- **Indicator** — observable or measurable evidence of attainment
- **Axis role** — leading (required for the transition) or supporting

**Indicator types:**
- Quantitative (hours/week, days, frequency)
- Qualitative (assumptions, distinctions, scope of vision)
- Artifact-based (documents, configured systems)
- Event-based (instances of transfer, public talks)

## 3. Focus Summary

| Stage | Current state | Leading axes | Supporting axes | Shift in the transition | Worldview arc |
|-------|---------------|--------------|-----------------|-------------------------|---------------|
| 1 Sporadic | Learns under pressure. Has no rhythm or reason to learn. Typical objection: "I need to get the chaos under control first" (a false dichotomy — PD.FORM.098) | Worldview + body | Skills | "I do not see the point" → "This is interesting..." | — (no awareness yet) |
| 2 Practitioner | Tries things when prompted. Has a reason to learn but no process | Skills + exocortex | Constraints, body, social environment | "I try it" → "I do it every day" | "I am a system" (composure) |
| 3 Systematic | Has a rhythm but no trajectory | Worldview + skills + constraints | Exocortex, social environment, body | "I follow a learning process" → "I chart my own path" | "My social environment affects me" |
| 4 Disciplined | Has a trajectory, builds mastery, and starts to look outward | The three-part gate in §7.1 defines the formal transition. Worldview and social environment guide development but do not add gates | All axes at Ability or above | "I chart my own path" → "We change the world" | "The world is a system, and I act within it" (§7.1) |
| 5 Proactive | Acts autonomously: "we and the world." Passing on the culture can serve as supporting evidence | — (advanced LR profile / readiness for RR) | Ideal full profile: all axes at Skill. Only the mandatory conditions in §7.1 determine the formal gate | Advanced LR completion / admission to RR | Systems worldview and agency |

## 4. Stage 1: Sporadic Learner

> Current state: learns only under pressure and sees no need for systemic development

| # | Direction | Role | Current state | Target state (→ Practitioner) | Indicator |
|---|-----------|------|---------------|-------------------------------|-----------|
| 1 | **Worldview** | **Leading** | Meme scripts guide behavior without the learner noticing. "I do not know why I should learn" | Finds a reason to learn. Sees that worldview can change and understands the learner stages | Can explain why learning matters and where they are on the map |
| 2 | Skills | Supporting | Has no practices. Treats learning as content consumption | Starts at least 1 practice (Time Accounting) | Uses a time tracker |
| 3 | Constraints | — | Treats chaos as normal. Does not distinguish between states | Learns that the states exist | — |
| 4 | Exocortex | — | Uses disconnected tools and has a jumble of links | — (not a focus) | — |
| 5 | Social environment | — | Leaves the social environment to chance and does not reflect on it | — (not a focus) | — |
| 6 | **Body** | **Leading** | Does not track resources. Gets too little sleep and compensates with quick pleasures | Recognizes the link between sleep and productivity. Starts to notice their own state | Starts tracking sleep or energy |

**Why this focus:** Without a reason to learn (worldview) and enough energy (body), the learner cannot establish a rhythm. These are the two levers that help a sporadic learner move forward.

**Typical entry barrier:** "I will sort out my work first, then work on myself" is a false dichotomy (PD.FORM.098 §2). The learner can develop a style using whatever material is available. Disorder at work is just as useful for LR as a personal project. The learner can start wherever they have some room to act.

## 3.1 Two Tracks Across the Stages (Worldview × Mastery)

> **Relation to PD.FORM.001:** Worldview and mastery are the two objects of development. They track progress across stages. They do not replace the 6 directions (§§4-8), which remain the source of the benchmarks. The tracks help diagnose where the learner is stuck: understanding or application.
>
> **Operational formalization (measurement):** Learner RCS in PD.FORM.089 v5.0.1 uses a two-part gate: **7 bh characteristics** (the Attestor derives them automatically from events) + **13 cp slices** (the Diagnostician assesses them in dialogue). A slice is not a node: cp slices diagnose creator nodes (see FORM.089 §2). The bh characteristics measure behavior: what the learner does and how much. The cp slices assess potential: depth of understanding, thinking quality, and capacity for growth.

**Distinction (key to systems thinking):**
- **Systems view** (I see the world as a system and recognize the systems around me) → **Worldview**
- **Systems analysis** (I analyze a situation in terms of roles, boundaries, and emergence) → **Mastery**

These are two sides of the same move. A systems view without analysis is passive understanding. Analysis without a systems view is technique without the bigger picture.

### Track 1: Worldview (What I Understand About Myself and the World)

| Stage | Worldview | Key idea |
|-------|-----------|----------|
| 1 → 2 | "I do not know why I should learn" → **"I can change"** (notices memes and distinguishes the stages) | Awareness |
| 2 → 3 | → **"I am a system with characteristics and potential"** (composure as a sign of functioning as a system; 5 distinctions in the learner's own domain; system ≠ characteristic; indicator ≠ potential; see FORM.088) | The self as a system that can grow |
| 3 → 4 | → **"My social environment affects me"** (first outward turn, team/project scope of vision, strategy v1) | The environment is part of the system |
| 4 → 5 | → **"The world is a system, and I act within it"** (agency and reflection on roles; a mission, community involvement, and passing on the culture can serve as supporting evidence) | The world as a system, with the learner acting within it |
| 5 | **Systems worldview and agency.** Understands why, what, when, and how, both outwardly and in relation to themselves (see §8). Deliberately expands their own potential | Proactive actor |

### Track 2: Mastery (What I Can Apply)

PD.FORM.094 defines four mastery curriculum categories. The first three cover applied methods, and the fourth covers thinking methods. These categories are not RCS fields.

| Subdirection | What it covers | Where it leads |
|--------------|----------------|----------------|
| **M1. Self-Development and Composure Methods** | Time Accounting, Systematic Slow Reading, Thinking in Writing and Thinking by Speaking, leisure, **productivity state monitoring (FORM.038) + the golden hour rule (planning around one's state)**, personal Strategizing and Planning, Environment Formation, routines, and physical activity | Stages 1→2 and 2→3 (the main axis of LR) |
| **M2. Tool Use Methods** | Exocortex (inbox → note → pack), IWE as an environment, the Open–Work–Close culture (ORZ), and AI agents. The separate RCS in FORM.089 tracks two related but distinct cp slices: cp.iwe (IWE management) and cp.cre (IWE creation). | Stages 2→3 (pipeline setup), 3→4 (assembling IWE), and 4→5 (IWE runs autonomously and the learner reconfigures it deliberately) |
| **M3. Professional Methods** | Methods specific to the user's profession. **LR does not teach these methods. It only points out that learners need to work on them.** They belong to Work Development | After entry into RR. Learners can reach stage 5 within LR, but they begin mastering M3 only in RR |
| **M4. Systems Thinking Techniques** | Systems analysis of situations: roles, boundaries, the system of interest and its creation systems, creation chains, and emergence. Thinking mastery is a distinct kind of mastery | Stages 3→4 (key shift) and 4→5 (consolidation) |

### Summary Grid: Two Tracks × 5 Stages

| Stage | Worldview | Mastery (leading subdirections) |
|-------|-----------|--------------------------------|
| **1** | "I do not know why"; memes remain unnoticed | Starts M1 (a time tracker) and sets up the first piece of IWE on a low-risk personal project: a note of their own, a browser conversation, and initial traces for `cp.iwe/cp.cre` |
| **2** | "I can change" | Builds M1 (4 composure practices) and starts using M2 (inbox). The expected IWE management profile is around `cp.iwe=2`, but the value requires separate confirmation |
| **3** | "I am a system" | Advances M1 from Ability toward Skill. The M2 pipeline runs (≥10 notes/week). The expected value is `cp.iwe≈3`. The learner starts creating IWE systematically and begins M4. The curriculum categories do not determine `cp.iwe/cp.cre` |
| **4** | "My social environment affects me" → "The world is a system" | M1 reaches Skill, and IWE runs autonomously in M2. The learner creates IWE and applies M4 on their own projects. Actual `cp.iwe/cp.cre` values remain independent diagnostic slices |
| **5** | "Systems worldview and agency" | M1+M2+M4 are mature. The learner can deepen cp.cre, while passing on a method remains supporting evidence. This is an advanced LR outcome. **M3 starts after entry into RR**, not automatically when the learner earns stage 5 |

### Mapping the Tracks to the 6 Directions for Routing (§§4-8)

This table links the FORM.094 curriculum categories to the FORM.089 diagnostic observations only to help select an intervention. It does not make M1–M4 RCS fields or allow one value to be derived from the other.

| Track / subdirection | 6 directions (FORM.002) | RCS cp slice (FORM.089) |
|----------------------|-------------------------|-------------------------|
| Worldview | Worldview (directly) + the worldview aspects of skills, constraints, and social environment | cp.wld |
| Mastery M1 (composure) | Skills + body + constraints | cp.rhy + cp.skl |
| Mastery M2 (tools) | Exocortex + social environment (work culture) | **cp.iwe (management) + cp.cre (creation)** — two independent axes since v5.0 |
| Mastery M3 (professional methods) | Outside LR (beyond the directions in §§4-8) | cp.knw (informational) |
| Mastery M4 (systems thinking) | Part of worldview (systems view) + a distinct thinking track (systems analysis) | cp.int |

> **M notation vs. cp notation.** M1-M4 are curriculum categories in PD.FORM.094: what the learner masters. The cp.* values are independent diagnostic slices in PD.FORM.089: what the Diagnostician confirms. They are not synonyms, and neither determines the other. The table only shows how they relate when selecting the next intervention.

**Why two tracks:** Worldview is machine code: what I take to be true about the world. Mastery is runtime: what I can do. Progress requires both. Changing worldview without learning methods leaves me saying, "I understand, but I do not act." Learning methods without changing worldview leaves me saying, "I act, but I do not see why."

### Why These Two Objects: How the Program Works

The two tracks reflect two fundamental dimensions of a person as a system.

**Track 1: Information → Knowledge → Worldview.**
The creator gets information from many sources: concepts, case analyses, experience, and observations from practice. Processing information turns it into knowledge. Practice and reflection test that knowledge, which then compiles into worldview: the machine code that shapes how the creator sees the world. The program provides an information environment with distinctions, models, and analyses that the creator can use to build knowledge.

**Track 2: Methods in Real Life → Mastery.**
Ability develops only through practice: ORZ rituals, Time Accounting, work with packs, and systems analysis of tasks. M1-M4 are curriculum categories in PD.FORM.094. The separate RCS in PD.FORM.089 collects behavioral `bh` signals and diagnostic `cp` slices without computing them from those categories. Mastery spans all domains of application, including developing the body and shaping the social environment. The program provides methods and an environment in which to practice them.

**Practice feeds both axes at the same time.** In practice, the creator both *gains information* that shapes worldview and *practices methods* that build mastery. The distinction is not about the source (theory vs. practice) but about the *dimension*: what changes, the picture of the world or the ability to act?

**Why two rather than more.** The six directions (FORM.002) and four tracks (§3.2) are thematic slices: *where* development is directed. Worldview × mastery are cross-cutting dimensions: *how* development happens in any direction. There is no need to add a body axis or a social environment axis here. Both are already domains where mastery applies.

> **Implication for measurement.** If a creator characteristic declines, ask which axis needs attention. For worldview, build an information environment with distinctions, cases, and reflection. For mastery, provide a method and practice. The mapping matrix in FORM.093 §6 applies this principle.

### Two Horizons for Mastery (Indicators × Potential)

The LR→RR continuum works on two time horizons at once (see FORM.088):

| Horizon | What changes | Means | Leading subdirection |
|---------|--------------|-------|----------------------|
| **Short-term** | Indicators for characteristics such as composure, rhythm, and productive state | Regular practice, methods, and slots | M1/M2 curriculum categories; related but independently assessed slices `cp.rhy`, `cp.skl`, and `cp.iwe` (stages 1→3) |
| **Long-term** | Potential: the scale on which the indicators are measured expands | Foundational development, systems thinking, and the Intelligence Stack | M2/M4 curriculum categories; independently assessed `cp.cre` and `cp.int` at stages 3→4 and along the advanced LR trajectory from 4→5. Attaining stage 5 confirms readiness for a separate decision on RR |

**Why the distinction matters:** Working only on indicators leads to a ceiling. Working only on potential leaves knowledge unapplied. Stages 1→3 emphasize indicators. Stages 3→4 emphasize expanding potential to reach the baseline LR outcome. The learner can continue from 4→5 within LR while also building readiness for RR. This is what the shift from composure to creation means in practice.

### Economics of the LR Program

> Source: PD.FORM.092.

LR operates at scale by combining methodology, platform, and Adaptive Personalization under these economic conditions:

| Parameter | Value | Role in the stage matrix |
|---|---|---|
| **Price** | Up to $10/week in full mode | Target affordable price for the full set of IWE services. Price is not a stage gate (PD.FORM.097 §4; PD.FORM.092 H6) |
| **Time** | 10 hours/week in full mode at stages 4–5 | A product guideline. Entry and growth follow the 2/4/6/10/10-hour progression. FORM.089 defines the full transition criteria |
| **Consent** | Populating the digital twin (T3+, DP.SC.112) | Activates the Derived layer of Memory. The Diagnostician (MIM.R.009) uses the matrix to determine the stage and gap |

**Economics with and without the three elements:** One-to-one mentoring costs O(N) for N participants. With all three elements, the cost is O(1) per participant beyond the baseline infrastructure. This makes a program at scale possible (PD.FORM.092 §2).

**What changes in the stage matrix:** At stages 1-3, the platform takes over all mentoring functions: diagnosis, adaptation, and motivation. It uses the Diagnostician, Tailor, Navigator, and Memory. At stage 4, LR uses a hybrid model. The program at scale covers the basics, but the learner needs a human mentor or a peer community (see PD.FORM.092 §8 H3, H7). The advanced LR trajectory can take a learner to stage 5. A separate decision to start RR changes the program, but not the stage already confirmed. See also §10, "Matrix Consumers."

## 3.2 Four Learner Progress Tracks (Demand-Side View)

> This alternative to §3.1 (worldview × mastery) separates mastery into applied tracks and gives systems thinking its own track.

The learner progresses through the mastery stages along **4 parallel tracks**, each at its own pace:

| # | Track | Content | Mapping to the 6 directions (PD.FORM.002) |
|---|-------|---------|--------------------------------------------|
| 1 | **Worldview and Knowledge** | View of the world, assumptions, scope of vision, and distinctions | Worldview |
| 2 | **Personal Composure Methods** | Organization, rhythm, states, and self-development | Skills + constraints + body |
| 3 | **Tool Use Methods** | Exocortex, IWE, AI agents, and pipeline | Exocortex |
| 4 | **Systems Thinking** | Seeing systems, roles, and points of influence; agency | Worldview + social environment |

**How this differs from the other views:**
- **6 directions** (§§4-8) — supply side: what the development system offers
- **5 areas** (§9, FORM.081) — program side: how LR is organized
- **2 tracks** (§3.1) — runtime side: machine code (worldview) vs. runtime (mastery)
- **4 tracks** (this section) — demand side: the parallel trajectories the learner experiences

**Use:** The Navigator (MIM.R.007) uses the 4 tracks to explain to the learner where they are. This framing is closer to the learner's experience than the 6 directions.

### 3.3 Four Quadrants: {Self | Tool} × {Management | Development} (Alternative View)

> This view complements §3.1 (two tracks) and §3.2 (four demand-side tracks). It does not replace them. It gives people outside LR a way to understand the program through its landing page and introductory materials. Stage calculation still follows PD.FORM.089 §§5.1-5.4.

The view combines two axes.

**Axis 1 — object.** The race car ontology (PD.FORM.089 §1) distinguishes the pilot (person) from the machine (IWE). The pilot develops worldview and mastery. The machine builds the pack, environment, and agents.

**Axis 2 — type of intervention.** Management maintains the current standard: it works within the level already achieved. Development raises the standard: it changes how the system is built and raises its ceiling. See the Tier-B distinction "Maintaining the Standard ≠ Raising the Standard" in `.claude/rules/distinctions.md`.

| | Management (maintain the standard) | Development (raise the standard) |
|---|---|---|
| **Self** (pilot) | Self-management ↔ cp.rhy (Rhythmicity, body node) | Self-development ↔ cp.skl (self-development mastery, M1) |
| **Machine** (IWE) | Tool management ↔ cp.iwe (M2, user axis 1-3) | Tool development ↔ cp.cre (M2, developer axis 1-3) |

The cp.wld and cp.int slices (worldview + systems thinking, M4) do not form a fifth cell. They provide a foundation for all four quadrants (see §3.1: worldview as machine code that applies in any quadrant).

**Order of the cells.** The cp.rhy slice is a prerequisite. Without rhythm (self-management), the other three quadrants have no stable foundation (PD.FORM.089 §2, where cp.rhy is mandatory). The rest follows the sequence in the summary grid in §3.1: cp.skl develops over stages 1→3 (M1 takes shape), cp.iwe over stages 2→3 (the pipeline starts running), and cp.cre from stage 3 onward (the learner starts creating IWE). The quadrants do not introduce a new sequence. They give the existing one simpler labels for outside readers.

**Target states for the quadrants.** Each cell has a learner target state. The pairs follow the same rule on both axes: management realizes current potential, and development increases it.

| Quadrant | Target state | Content |
|---|---|---|
| Self-management | Composed person | Keeps attention on what they choose and realizes their current potential. Practices include a regular sleep rhythm, physical activity, nutrition and recovery, information hygiene, alternating effort and recovery (Pomodoros or slots), productivity state monitoring (PD.FORM.038), planning around one's state (the golden hour, PD.FORM.038 §4.1), and protecting slots. Observing beliefs through a meme audit is an entry point to the cross-cutting cp.wld track |
| Self-development | Person who develops continuously | Systematically increases their potential with methods M001–M008: Time Accounting, the learner method, Systematic Slow Reading, Thinking in Writing, Thinking by Speaking, Leisure Organization (echeloned leisure), Environment Formation, and Strategizing. These methods also apply to the cross-cutting cp.wld track, but they belong to the mastery track (cp.skl), not worldview |
| Tool management | Suit operator | Uses the pilot-and-machine combination skillfully and realizes its current potential. This covers 14 elements of the IWE work culture (DP.M.008). Elements 7 (Architecture Gate) and 14 (System Evolution) are built-in points where the operator can shift into creator mode (the tool development quadrant) |
| Tool development | Master suit builder (with a workshop of their own) | Increases the suit's potential through pack design, skills, MCP tools, protocol extensions, custom agents, and FMT templates |

Self-management practices and self-development methods can address the same subject, such as leisure or planning. The difference is the type of intervention: carrying out a practice maintains the standard, while establishing method M006 raises it. IWE rituals (Day/Week/Month Open/Close) belong to tool management as elements of the culture in DP.M.008, even though they support composure.

**Relation to the 4 general guides** (aisystant/docs `docs/ru/personal-design/`):

| Guide | Quadrant(s) |
|---|---|
| 1. "Systemic Self-Development" | Introduces the race car ontology and the full framework, with a focus on self-management |
| 2. "Self-Development Methods" | Self-development (M1, cp.skl) |
| 3. "IWE: Work and Development" | Tool management (cp.iwe) + tool development (cp.cre). The title reflects both machine quadrants: work corresponds to management, and development corresponds to development |
| 4. "Introduction to Systems Thinking" | Cross-cutting foundation (cp.int + cp.wld), not a separate quadrant |

**Use:** On 2 July 2026, the author decided to use this view to explain LR in external materials, including the program landing page and introductory materials. Stage calculation still follows PD.FORM.089 §§5.1-5.4.

## 5. Stage 2: Practitioner Learner

> Current state: tries things when prompted. Has a reason to learn but no process

| # | Direction | Role | Current state | Target state (→ Systematic) | Indicator |
|---|-----------|------|---------------|-----------------------------|-----------|
| 1 | Worldview | Supporting | Writes down initial assumptions. Understands the stages | Uses distinctions such as description vs. embodiment and role vs. role performer. Reflects on worldview | 5 key distinctions in their own domain |
| 2 | **Skills** | **Leading** | Starts 2 practices (Time Accounting and reading). At the Explanation level | Advances 4 practices from Explanation toward Ability. Uses a daily development slot | ≥6 hours/week; daily slot for 4 weeks |
| 3 | Constraints | Supporting | Knows the states exist | Recognizes Chaos, Ceiling, and Pivot in themselves. Starts trying to pause at the right moment | Starts a state log |
| 4 | **Exocortex** | **Leading** | Has an inbox and initial notes | Configures the exocortex: inbox → note → draft. Runs the pipeline | Completes an audit; ≥10 notes/week |
| 5 | Social environment | Supporting | Does not deliberately shape the environment | Protects slots from interruptions. Puts distractions under control | Protects slots |
| 6 | Body | Supporting | Starts tracking sleep | Keeps a reasonably stable routine and gets physical activity | ≥4 nights with 7+ hours of sleep; physical activity ≥3 days/week |

**Why this focus:** Skills and exocortex provide the process and tools that turn "I try it" into "I do it every day."

## 6. Stage 3: Systematic Learner

> Current state: has a rhythm but no trajectory. Follows a process but does not yet work toward a goal

| # | Direction | Role | Current state | Target state (→ Disciplined) | Indicator |
|---|-----------|------|---------------|-------------------------------|-----------|
| 1 | **Worldview** | **Leading** | Uses distinctions and reflects on worldview | Scope of vision reaches at least the team or project. Deliberately refactors assumptions. Starts to shift from "I" to "we" | Personal strategy v1; documents ≥1 pivot |
| 2 | **Skills** | **Leading** | 4 practices, a daily development slot, and ≥6 hours/week | Advances 8 practices from Ability toward Skill. Invests ≥10 hours/week and produces work products consistently | ≥10 hours/week; ≥2 work products/month; pack draft with ≥10 entities |
| 3 | **Constraints** | **Leading** | Recognizes states and starts trying to pause at the right moment | Recognizes bottlenecks and resolves them systemically. Moves from Pivot toward Growth | Streak of ≥14 productive days; trigger log |
| 4 | Exocortex | Supporting | Runs the pipeline and produces ≥10 notes/week | Assembles IWE and identifies 4 views. Has a pack draft | Pack with ≥10 entities; documents IWE |
| 5 | Social environment | Supporting | Protects slots and limits distractions | Deliberately shapes the social environment. Starts trying to influence it | ≥1 mini-project with an external outcome |
| 6 | Body | Supporting | Has a stable routine and gets physical activity | Has a method ladder with ≥10 steps. Resources do not limit activity | ≥5 nights with 7+ hours of sleep; physical activity ≥4 days/week |

**Why this focus:** Worldview, skills, and constraints are the leading axes. Increasing caliber, mastering methods, and addressing bottlenecks help the learner establish a trajectory.

## 7. Stage 4: Disciplined Learner

> Current state: has a trajectory, builds mastery, and starts to look outward

| # | Direction | Role | Current state | Target state (→ Proactive) | Indicator |
|---|-----------|------|---------------|----------------------------|-----------|
| 1 | **Worldview** | Development focus; supporting, not a gate | Team/project scope of vision. Strategy v1 | Looks outward and can test assumptions. A mission or community-level scope of vision can provide local evidence, but neither is required | Supporting: qualitative rubric for why, what, how, and when; history of pivots |
| 2 | Skills | Supporting | 8 practices from Ability toward Skill; ≥10 hours/week | All 8 reach Skill. Transfers methods across disciplines | Sustains ≥10 hours/week for ≥12 weeks; ≥3 work products/month |
| 3 | Constraints | Supporting | Works on bottlenecks systemically | Disruptions ≤1/month; recovery ≤1 day | Streak of ≥20 productive days |
| 4 | Exocortex | Supporting | Has assembled IWE and drafted a pack | IWE runs autonomously. The pack passes peer review | IWE needs no daily setup; ≥15 notes/week |
| 5 | **Social environment** | Development focus; supporting, not a gate | Starts trying to influence the environment | **"We and the world."** Can shape the environment, pass on the culture, or initiate work in a community | Supporting: instances of transfer and an increase in inbound contacts from existing connections; not a separate gate |
| 6 | Body | Supporting | Method ladder with ≥10 steps | Routines sustain the resource base without conscious effort | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week |

**Why this focus:** Worldview and social environment define what the outward turn involves and guide development recommendations. A mission, community participation, and passing on the culture remain local or supporting evidence. Only §7.1 confirms the transition.

### 7.1 Disciplined → Proactive Transition Criterion: Stage 5 and Readiness for RR

> **Formal 4→5 transition gate (three parts):**
> 1. **Composite RCS gate** — PD.FORM.089 §§5.1–5.2, 12.3: The Attestor confirms the stage 5 behavioral signal from `bh`, including accumulated hours and sustained activity. The Diagnostician confirms scores of 5 on all five slices: `cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, and `cp.agt` (PD.FORM.089 §5.2; the criterion changed from "cp.agt ≥ 4" on 21 November 2026). All required cp assessments must be no more than 6 months old.
> 2. **Transition profile metrics gate** — PD.FORM.093 §§5.4, 7.1: All 5 required characteristics (clarity, agency, composure, regularity, and ability to produce) have a baseline of ≥4. Confidence, calculated only from these five characteristics, is ≥ medium. The profile measures and displays three supporting characteristics and their confidence separately. They do not block the transition.
> 3. **Real change gate** — PD.FORM.093 §7.2: The Diagnostician confirms, in ≤3 questions, ≥1 change the learner brings about at scope level 2 or higher (PD.FORM.090; at least the inner circle), with confidence ≥ medium. The change and the diagnostic session must both be no more than 3 months old.

Benchmarks for hours, regularity, and required characteristics are necessary as part of the full §7.1 gate, but they are **not sufficient** on their own for the transition from Disciplined to Proactive. Instances of transfer and community participation support the evidence of an outward turn but are not separate requirements. Without a confirmed change at scope level ≥2, the learner remains Disciplined even with ideal composure indicators.

**Why three conditions:** The behavioral signal and cp confirmation show stability and potential. The transition profile shows which characteristics the learner demonstrates. None of these alone proves that the learner brings about a change in the physical world (PD.FAIL.055, Knowledge Without Compilation). Condition (3) checks that the shift in worldview leads to change rather than remaining unapplied knowledge. See PD.FORM.093 §7.2.

**Three signs of a shift in worldview:**

| Sign | What to observe | Qualitative indicator |
|------|-----------------|-----------------------|
| **"The world is a system"** | Sees the systems they belong to (family, team, city, industry) and their role in each. Moves from "I improve myself" to "I have an effect" | Can describe ≥2 systems they act in, their role, and where they can have an effect |
| **Agency** | Moves from "I manage myself" to "I initiate change outside myself." Decides what to do without waiting for an assignment | ≥1 self-initiated project, not assigned by someone else, with an external outcome |
| **Role awareness** (PD.FORM.087) | Deliberately performs ≥3 creator roles at once. Knows which role is in focus and why | Can name their active roles (learner + ?) and explain how they allocate their investment |

**Worldview arc as a qualitative interpretation of the evidence:**
- **Stage 1:** "I can change" (a prerequisite; no systems view yet — §3) — PD.FORM.087 §5
- **Stage 2:** "I am a system" (composure, focus on oneself) — PD.FORM.034
- **Stage 3:** "My social environment affects me" (the start of the outward turn) — PD.METHOD.007 (Environment Formation)
- **Stage 4:** "The world is a system, and I act within it" (the outward turn)
- **Stage 5:** "Systems worldview and agency" (full autonomy — §3) — a narrative outcome verified through `cp.wld`/`cp.int`, the FORM.093 profile, and real change; not a fourth gate

**Diagnosis (for the Diagnostician, MIM.R.009):**
When assessing readiness for the 4→5 transition, check all three formal gate conditions:
1. The composite `bh + cp` RCS profile under PD.FORM.089.
2. The five required transition profile characteristics under PD.FORM.093, with a profile `computed_at` timestamp within the last 8 days.
3. A confirmed real change under PD.FORM.093 §7.2.

If any condition fails, do not confirm stage 5. For a candidate with a previously confirmed stage, the historical `attained_stage` remains at least 4. Calculate `current_stage` from a fresh RCS profile; it can be lower. When the core cp profile is fresh, calculate the current assessment using `min(recommended_stage, core_cp_floor, 4)` from PD.FORM.089 §5.2. An expired core profile gives `current_stage = None` and `stage_evaluation_status = indeterminate` without changing the historical `attained_stage`. A low `cp.agt` blocks only the 4→5 transition. Base the recommendation on the unmet condition: restore the behavioral rhythm, improve a core cp slice, agency, or a characteristic, or bring about and confirm a change before confirming stage 5. Make the decision to start RR separately afterward. A specific edition of RR can also check operational readiness for its work environment: starting independently, defining real work, delegating to AI within limits, preserving context, checking the result independently, and presenting it. This is a **program enrollment gate**, not a fourth stage 5 condition. It does not make `cp.iwe` or `cp.cre` a required slice for the stage transition.

## 8. Stage 5: Proactive Learner (Advanced LR Outcome and RR Readiness Profile)

> Current state: acts autonomously, with a focus on "we and the world." The learner can reach this state as an advanced LR outcome. The same profile confirms readiness for Work Development.
>
> **Status of the rows below:** They describe the ideal full profile and guide further development. Only the three-part gate in §7.1 formally confirms stage 5. The program assesses supporting axes, including the ability to sustain physical resources independently, and uses them in recommendations. They do not block the transition.

| # | Direction | Current state | Starting profile in Work Development | Indicator |
|---|-----------|---------------|--------------------------------------|-----------|
| 1 | **Worldview** | Ideal supporting profile: scope of vision can reach the community level, and the learner can articulate a mission. The learner can test assumptions and deliberately refactors their worldview | Ready for organization or industry scope. Has the worldview foundation for the Intellectual and Professional roles | Supporting: rubric for why, what, how, and when; history of pivots; actions at the corresponding scope of vision |
| 2 | **Skills** | All 8 self-development practices reach Skill and become automatic. Transfers methods between disciplines. Produces work products consistently | Ready to master professional methods and do conceptual work at the level of the Intellectual role | Sustains ≥10 hours/week for ≥12 weeks; ≥3 work products/month; peer review; transfer across ≥2 domains |
| 3 | **Constraints** | Growth is the default state. Disruptions ≤1/month; recovery ≤1 day. Resolves bottlenecks systemically | Addresses team and project constraints as well as personal ones | Streak of ≥20 days; ≥1 example of systemically resolving someone else's bottleneck |
| 4 | **Exocortex** | IWE runs autonomously (all 4 architecture views). The exocortex is a working tool. AI agents are configured. The learner takes work all the way from inbox to work product | Uses IWE as a platform for professional activity | IWE requires no setup; ≥15 notes/week; pack with ≥10 entities and peer review; digital twin is up to date |
| 5 | **Social environment** | Ideal supporting profile: sees the systems around them and can shape the environment, pass on the culture, or initiate work in a community | Ready to shape a professional environment and work systems | Supporting: an instance of transfer, a trend in inbound contacts from existing connections, or other observable evidence of influence; not a gate |
| 6 | **Body** | The resource base is stable, and routines sustain it automatically. The method ladder has ≥10 steps. Routine, physical activity, and recovery do not require willpower | Resources do not become a constraint as workload increases | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week; energy is not a constraint for ≥4 weeks |

**Ideal full profile:** All axes reach Skill. No axis leads, and the profile is in balance. This is a benchmark, not an additional condition beyond the formal gate in §7.1.

**Key marker:** The learner sets their own work. They independently decide what to do next for ≥4 weeks while maintaining their rhythm.

### 8.1 Proactive: Four Questions of a Systems Worldview

> The proactive learner understands **why, what, when, and how**, both outwardly and in relation to themselves. This turns "The world is a system, and I act within it" (§7.1) into an operational matrix. The Diagnostician (MIM.R.009) uses it as a qualitative rubric for `cp.wld`/`cp.int` in the cp confirmation.

| Question | Internal dimension (within myself) | External dimension (outward) |
|----------|------------------------------------|------------------------------|
| **Why** | I can state my reason. If I have a mission, it connects to what matters to me. I do not need a mission document. I know my assumptions | I know why I act in the systems I belong to (family, team, community). I see what benefit I create |
| **What** | I know my leading roles, constraints, and bottlenecks. I know my current state | I see systems of interest and their creation systems. I distinguish roles, methods, and work products |
| **When** | Continuously. Development is a way of life, not a campaign. I keep a rhythm without external pressure for ≥4 weeks | When the situation calls for it: when a system of interest requires action or the environment opens an opportunity |
| **How** | I use methods. My self-development methods are at Skill and run automatically, freeing attention for what matters | I use systems thinking techniques (M4): systems analysis, roles, boundaries, and emergence. I apply them to other people's projects, not only my own |

**Key distinction:** At stages 1-4, the learner answers these questions **partly**. For example, the internal "why" appears at stage 2, and the internal "what" at stage 3. At stage 5, **all 8 cells are filled: four questions × two dimensions**.

**Diagnostic sign:** Filling all eight cells without prompting confirms maturity in `cp.wld`/`cp.int`. An empty cell prompts a recheck of those slices. The formal criteria in PD.FORM.089 §§5, 12.3 and the two checks in PD.FORM.093 §7 determine the final stage.

**Work Development entry requirements** use this profile. The learner can develop and confirm it while still on the advanced LR trajectory.

## 9. Mapping the LR→RR Continuum to 5 Areas (PD.FORM.081)

> 6 directions → 5 areas. Stages 1→4 form the main LR trajectory. The 4→5 block describes its advanced extension and the development of readiness for RR. This view leaves out "skills and mastery" as a separate area: method = knowledge + tool. See PD.FORM.081 for details.

For each stage × area, the tables show what changes in **worldview** (machine code) and **mastery** (runtime).

### Stages 1→2: Leading Areas — Knowledge + Body

| Area | Worldview: current → target | Mastery: current → target |
|------|-----------------------------|---------------------------|
| **Knowledge** | "I do not know why I should learn" → "I have a reason and see the stages" | No practices → starts using a time tracker and begins reading |
| Tools | Disconnected tools in a jumble → not a focus | — |
| Constraints | Chaos is normal → learns that the states exist | — |
| Social environment | Leaves the environment to chance → not a focus | — |
| **Body** | Does not track resources → recognizes the link between sleep and productivity | Gets too little sleep → starts tracking sleep or energy |

### Stages 2→3: Leading Areas — Tools + Constraints

| Area | Worldview | Mastery |
|------|-----------|---------|
| Knowledge | Initial assumptions → 5 distinctions in the learner's own domain | 2 practices → 4 practices from Explanation toward Ability |
| **Tools** | "Tools are utilities" → "The exocortex is a pipeline" | Inbox and first notes → runs the pipeline; ≥10 notes/week |
| **Constraints** | Knows the states exist → recognizes Chaos and Ceiling in themselves | — → starts trying to pause at the right moment and begins a log |
| Social environment | Does not shape the environment → protects slots | — → limits distractions |
| Body | Starts tracking their state → keeps a stable routine | — → physical activity ≥3 days/week |

### Stages 3→4: Leading Areas — Knowledge + Constraints + Social Environment

| Area | Worldview | Mastery |
|------|-----------|---------|
| **Knowledge** | Uses distinctions → scope of vision reaches the team and the learner refactors assumptions | Advances from 4 to 8 practices at Ability → Skill; ≥10 hours/week |
| Tools | Runs the pipeline → assembles IWE | Pack draft with ≥10 entities |
| **Constraints** | Recognizes states → resolves bottlenecks systemically | Pauses at the right moment → streak of ≥14 days and a trigger log |
| **Social environment** | Protects slots → starts trying to influence the environment | — → ≥1 mini-project with an external outcome |
| Body | Keeps a stable routine → physical resources do not limit activity | Method ladder with ≥10 steps |

### Stages 4→5: Advanced LR Trajectory and Readiness for RR; Leading Areas — Social Environment + Knowledge

| Area | Worldview | Mastery |
|------|-----------|---------|
| **Knowledge** | Looks outward. Community-level scope of vision and a mission can provide supporting evidence, but are not gates | All 8 practices reach Skill; transfers methods across disciplines |
| Tools | Assembles IWE → IWE runs autonomously | Pack peer review; ≥15 notes/week |
| Constraints | Works systemically → disruptions ≤1/month | Recovery ≤1 day; streak of ≥20 days |
| **Social environment** | First attempts → "We and the world"; shapes the environment | Supporting: passes on the culture or initiates work in a community; not a stage requirement |
| Body | Resources do not limit activity → routines sustain resources automatically | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week |

## 10. Matrix Consumers

| Consumer | Input | Use |
|----------|-------|-----|
| **Diagnostician** (MIM.R.009) | Current state + indicators | Uses the benchmarks as a rubric for cp diagnosis. Calculates the final stage under PD.FORM.089 with the checks in PD.FORM.093 |
| **Tailor** (MIM.SOP.001) | Leading axes + target state | Prioritizes modules that close gaps on the leading axes |
| **Navigator** (MIM.R.007) | Full matrix | "You are here. This is where you are going. Focus on this." |
| **Orchestrator** | Gate indicators | Records stage 5 confirmation and arranges a separate decision on whether to proceed to RR. Does not start the program automatically |
| **DS-principles-curriculum** | Benchmarks → modules | Maps cells and topics to the gaps they close |
| **Digital twin (L3 derived)** | Indicators | Applies formulas: L1+L2 → indicator for an axis → comparison with the benchmark |
| **Work Development program** | Stage 5 profile | Uses the profile for entry requirements |

## 11. Related Documents

- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.FORM.002 Six Directions of Self-Development](PD.FORM.002-development-directions.md)
- [PD.FORM.079 Three Objects of Attention for Beginners](PD.FORM.079-three-attention-objects-beginner.md)
- [PD.FORM.081 Five Application Areas of the LR Program](PD.FORM.081-five-development-areas.md)
- [PD.FORM.087 Creator Role Trajectory Model](PD.FORM.087-creator-role-trajectory.md)
- [PD.ROLE.001 Learner](../roles/PD.ROLE.001-learner.md)

> On 17 December 2026, the author decided to call the worldview parameter "scope of vision" because caliber is measured by what the learner creates. For field of vision, see PD.METHOD.086 (Caliber Lens).

