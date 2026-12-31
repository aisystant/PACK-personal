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
summary: 'Normative state matrix: 5 stages × 6 directions. Two tracks run across all
  stages (worldview × mastery). M1–M4 are curriculum categories in FORM.094, while
  bh and cp are separate behavioral and diagnostic slices in the Learner RCS in FORM.089.
  They are not equivalent. Personal Development (LR) develops thinking mastery, self-development
  mastery, IWE Management, and IWE Creation. Professional methods begin only after
  a separate decision to start Work Development (RR). Two time horizons: indicators
  × potential (FORM.088)'
trust:
  F: 3
  G: domain
  R: 0.6
type: domain-entity
updated: 2026-11-21
---

# Formalization: Normative State Matrix By Level (Stage × Direction Normative Matrix)

## 1. Purpose

The matrix describes the **target state** of a person at each learner stage (PD.FORM.003) in each of the six development directions (PD.FORM.002).

> **Boundary between the programs (PD.FORM.003 §5):** Stage 4 is the standard completion outcome of Personal Development (LR). A participant can continue on the LR trajectory to stage 5. The proactive stage is both the advanced completion outcome of LR and the readiness and eligibility profile for Work Development (RR). Stage 5 does not belong exclusively to RR and does not start RR automatically.

The matrix serves three purposes:
1. **Set the norm** — describe what a person should be able to demonstrate at stage N on axis M.
2. **Diagnose gaps** — compare the digital twin with the norm to identify the gap.
3. **Set priorities** — use the leading axes to decide which program modules come first.

> **Two views:** §§4–8 describe the norms for the six directions. PD.FORM.002 is the source of truth. §9 maps the norms to five areas (PD.FORM.081) and separates worldview from mastery (PD.FORM.001 §5.1). The Tailor (MIM.SOP.001) uses §9.

## 2. Structure

For each stage and direction, the matrix records:
- **Current state** — the typical profile of a person at this stage.
- **Target state** — the norm for moving to the next stage.
- **Indicator** — an observable or measurable sign of achievement.
- **Role of the axis** — leading (required for the transition) or supporting.

**Indicator types:**
- Quantitative (hours per week, days, frequency).
- Qualitative (assumptions, distinctions, scope of vision).
- Artifact-based (documents, configured systems).
- Event-based (acts of passing on a method or culture, public talks).

## 3. Summary of focus areas

| Stage | Current state | Leading axes | Supporting axes | Shift at the transition | Worldview arc |
|---------|-------------------|-------------|----------------|--------------------|------------------------|
| 1 Incidental | Learns under pressure. Has no rhythm and no reason to learn. A typical objection is “I need to sort out the chaos first” (a false opposition — PD.FORM.098). | Worldview + Body | Skills | “I do not see the point” → “This looks interesting...” | — (no awareness yet) |
| 2 Practitioner | Tries things when prompted. Has a reason to learn but no process. | Skills + Exocortex | Constraints, Body, Environment | “I am trying it” → “I do it every day” | “I am a system” (composure) |
| 3 Systematic | Has a rhythm but no trajectory. | Worldview + Skills + Constraints | Exocortex, Environment, Body | “I follow a learning process” → “I chart my own path” | “My environment influences me” |
| 4 Disciplined | Has a trajectory, builds mastery, and starts looking outward. | The three-part gate in §7.1 governs the formal transition. Worldview and environment are development priorities, not additional gates. | All at Ability level or above | “I chart my own path” → “We change the world” | “The world is a system, and I can act within it” (§7.1) |
| 5 Proactive | Works autonomously and thinks in terms of “us and the world.” Passing on culture can provide supporting evidence. | — (advanced LR profile / readiness for RR) | Ideal full profile: all at Skill level. Only the mandatory conditions in §7.1 determine the formal gate. | Advanced completion of LR / eligibility for RR | Systems worldview and agency |

## 4. Stage 1: Incidental learner

> Current state: learns only under pressure and sees no need for systemic development.

| # | Direction | Role | Current state | Target state (→ Practitioner) | Indicator |
|---|-------------|------|-------------------|--------------------------|-----------|
| 1 | **Worldview** | **leading** | Memes act as scripts without the learner noticing. “I do not know why I should learn.” | Finds a reason to learn: sees that worldview can change and understands the learner stages. | Can explain why they learn and where they are on the map. |
| 2 | Skills | supporting | Has no practices. Learning means consuming content. | Starts at least one practice: time accounting. | A time tracker is in use. |
| 3 | Constraints | — | Treats chaos as normal. Does not distinguish practitioner states. | Learns that the states exist. | — |
| 4 | Exocortex | — | Uses disconnected tools and has a pile of unsorted links. | — (not a priority) | — |
| 5 | Environment | — | Lets the environment take shape by chance and does not reflect on it. | — (not a priority) | — |
| 6 | **Body** | **leading** | Does not track resources. Gets too little sleep and compensates with quick pleasures. | Recognizes how sleep affects productivity. Starts noticing their state. | Starts tracking sleep or energy. |

**Why these axes lead:** Without a reason to learn (worldview) and enough energy (body), the learner cannot establish a rhythm. These are the two levers for helping an incidental learner progress.

**Typical entry barrier:** “I will sort out work first, then work on myself.” This is a false opposition (PD.FORM.098 §2). The learner can build a style using whatever material is available. Chaos at work is as useful to LR as a personal project. The learner can start wherever they have some room to act.

## 3.1 Two tracks across the stages (worldview × mastery)

> **Connection to PD.FORM.001:** Worldview and mastery are the two objects of development. The tracks show progress across stages. They do not replace the six directions (§§4–8), which remain the source of the norms. The tracks help diagnose where the learner is stuck: understanding or application.
>
> **How measurement works:** The Learner RCS in PD.FORM.089 v5.0.1 uses a two-part gate: **7 bh characteristics** (the Attestor derives them automatically from events) and **13 cp slices** (the Diagnostician assesses them through dialogue). A slice is not a node: cp slices diagnose creator nodes (see FORM.089 §2). The bh characteristics measure behavior: what the learner does and how much. The cp slices assess potential: depth of understanding, thinking quality, and room for growth.

**Distinction (key to systems thinking):**
- **Systems view** (I see the world as a system and recognize systems around me) → **worldview**
- **Systems analysis** (I analyze the situation in terms of roles, boundaries, and emergence) → **mastery**

These are two sides of the same move. A systems view without analysis stays at passive understanding. Analysis without a systems view is technique without the bigger picture.

### Track 1: Worldview (what I understand about myself and the world)

| Stage | Worldview | Key idea |
|---------|--------------------------|---------------|
| 1 → 2 | “I do not know why I should learn” → **“I can change”** (recognizes memes and can distinguish the stages) | Awareness |
| 2 → 3 | → **“I am a system with characteristics and potential”** (composure shows that I function as a system; five distinctions in my own domain; system ≠ characteristic; indicator ≠ potential; see FORM.088) | I am a system that can grow |
| 3 → 4 | → **“My environment influences me”** (first outward turn, scope of vision reaches the team or project, strategy v1) | The environment is part of the system |
| 4 → 5 | → **“The world is a system, and I can act within it”** (agency and reflection on roles; mission, community, and passing on culture can provide supporting evidence) | The world is a system in which I can act |
| 5 | **Systems worldview and agency.** Understands why and what, both in the world and in themselves, as well as when and how (see §8). Deliberately expands their own potential. | Proactive person who initiates change |

### Track 2: Mastery (what I can apply)

PD.FORM.094 defines four mastery categories for the curriculum. The first three cover applied methods. The fourth covers thinking methods. The categories are not RCS fields.

| Subdirection | What it covers | Where it leads |
|----------------|-----------|-------------|
| **M1. Self-Development Methods and composure** | Time accounting, slow reading, thinking in writing and thinking by speaking, leisure, **productive state monitoring (FORM.038) and the golden hour rule (planning around one's state)**, personal strategizing and planning, Environment Formation, daily routine, and physical activity | Stages 1→2 and 2→3 (the main axis of LR) |
| **M2. Methods for using tools** | The exocortex (inbox → note → Pack), IWE as an environment, the culture of Opening–Work–Closing (ORZ), and AI agents. The separate Learner RCS in FORM.089 tracks two related but distinct cp slices: cp.iwe (IWE Management) and cp.cre (IWE Creation). | Stages 2→3 (sets up the pipeline), 3→4 (assembles IWE), and 4→5 (IWE runs autonomously and the learner deliberately reconfigures it) |
| **M3. Professional methods** | Methods specific to the user's profession. **LR does not teach these methods. It only highlights the need to develop them.** They belong to Work Development. | After the transition to RR. A learner can reach stage 5 within LR, but starts learning M3 only in RR. |
| **M4. Systems thinking techniques** | Systems analysis of a situation: roles, boundaries, the system of interest and its creation systems, creation chains, and emergence. Thinking mastery is a distinct kind of mastery. | Stages 3→4 (key step) and 4→5 (consolidation) |

### Summary grid: two tracks × five stages

| Stage | Worldview | Mastery (leading subdirections) |
|---------|---------------|-------------------------------------|
| **1** | “I do not know why”; memes go unnoticed. | The learner starts M1 with a time tracker and sets up a first piece of IWE on a low-risk personal project: a note of their own, a conversation in the browser, and initial evidence for `cp.iwe/cp.cre`. |
| **2** | “I can change.” | The learner builds M1 through four composure practices and starts the first M2 operations with an inbox. The expected IWE Management profile is around `cp.iwe=2`, but the score requires separate confirmation. |
| **3** | “I am a system.” | M1 advances from Ability to Skill. The M2 pipeline runs (≥10 notes/week). The expected score is `cp.iwe≈3`. The learner starts creating IWE systematically and begins M4, but the curriculum categories do not determine `cp.iwe/cp.cre`. |
| **4** | “My environment influences me” → “The world is a system.” | M1 reaches Skill level, and the M2 IWE runs autonomously. The learner applies IWE Creation and M4 in their own projects. Actual `cp.iwe/cp.cre` scores remain independent diagnostic slices. |
| **5** | Systems worldview and agency. | M1, M2, and M4 are mature. The learner can deepen cp.cre, while passing on a method remains supporting evidence. This is the advanced LR outcome. **M3 begins after the transition to RR**, not automatically when the learner attains stage 5. |

### Mapping the tracks to the six directions for routing (§§4–8)

The table links the curriculum categories in FORM.094 to the diagnostic observations in FORM.089 only to help choose the next intervention. It does not turn M1–M4 into RCS fields or allow one value to be inferred from another.

| Track / subdirection | Six directions (FORM.002) | Learner RCS cp slice (FORM.089) |
|------------------------|--------------------------|------------------------|
| Worldview | Worldview (directly) + worldview aspects of Skills, Constraints, and Environment | cp.wld |
| Mastery M1 (composure) | Skills + Body + Constraints | cp.rhy + cp.skl |
| Mastery M2 (tools) | Exocortex + Environment (work culture) | **cp.iwe (Management) + cp.cre (Creation)** — two independent axes since v5.0 |
| Mastery M3 (professional methods) | Outside LR (beyond the directions in §§4–8) | cp.knw (informational) |
| Mastery M4 (systems thinking) | Part of Worldview (systems view) + a separate thinking track (systems analysis) | cp.int |

> **M notation vs. cp notation.** M1–M4 are curriculum categories in PD.FORM.094: what the learner develops. cp.* are independent diagnostic slices in PD.FORM.089: what the Diagnostician confirms. They are not synonyms, and neither set of fields determines the other. The table only shows how they relate when choosing the next intervention.

**Why there are two tracks:** Worldview is machine code: what I believe to be true about the world. Mastery is runtime: what I can do. Progress requires both. Changing only worldview, without methods, leads to “I understand, but I do not act.” Establishing methods without worldview leads to “I act, but I do not see why.”

### Why the program develops exactly two objects

The two tracks reflect two fundamental dimensions of a person as a system.

**Track 1: Information → knowledge → worldview.**
The creator gets information from any source: concepts, case analyses, experience, or observations from practice. Processing information turns it into knowledge. The creator tests knowledge through practice and reflection and compiles it into worldview, the “machine code” that determines how they see the world. The program provides the information environment for this: distinctions, models, and analyses from which the creator builds knowledge.

**Track 2: Methods in real life → mastery.**
Learners develop ability only through practice: ORZ rituals, time accounting, working with a Pack, and analyzing tasks using systems thinking. M1–M4 are curriculum categories in PD.FORM.094. The separate Learner RCS in PD.FORM.089 collects behavioral `bh` signals and diagnostic `cp` slices without deriving them from the curriculum categories. Mastery spans all domains of application, including developing the body and shaping the environment. The program provides methods and an environment in which to practice them.

**Practice feeds both axes at once.** In practice, the creator both *gets information* (which feeds worldview) and *practices methods* (which builds mastery). The distinction is not about the source (theory vs. practice). It is about *what changes*: the person's view of the world or their ability to act.

**Why two and not more.** The six directions (FORM.002) and the four tracks (§3.2) are thematic views: *where* development is directed. Worldview × mastery are dimensions that cut across them: *how* development happens in any direction. Adding a separate body or environment axis here would duplicate domains that already fall under mastery.

> **Implication for measurement.** If a creator's characteristic declines, ask which axis needs attention. For worldview, provide an information environment with distinctions, cases, and reflection. For mastery, provide a method and opportunities to practice. The mapping matrix in FORM.093 §6 applies this principle.

### Two time horizons for mastery (indicators × potential)

The LR→RR continuum works on two time horizons at once (see FORM.088):

| Horizon | What changes | Means | Leading subdirection |
|----------|-------------|---------|------------------------|
| **Short term** | Indicators for characteristics such as composure, rhythm, and productive state | Regular practice, methods, and slots | M1/M2 curriculum categories; related but independently assessed slices `cp.rhy`, `cp.skl`, and `cp.iwe` (stages 1→3) |
| **Long term** | Potential: the scale on which indicators are measured expands | Foundational development, systems thinking, and the Intelligence Stack | M2/M4 curriculum categories; independently assessed `cp.cre` and `cp.int` at stages 3→4 and on the advanced 4→5 trajectory in LR. Attaining stage 5 confirms readiness for a separate decision about RR. |

**Why the distinction matters:** Working only on indicators eventually leads to a ceiling. Working only on potential leads to knowledge without application. Stages 1→3 emphasize indicators. Stages 3→4 expand potential to reach the standard LR outcome. The transition from 4→5 can continue within LR while building readiness for RR. This is what the shift from composure to creation means in practice.

### Economic framework of LR

> Source: PD.FORM.092.

LR operates at scale through three elements: methodology, platform, and Adaptive Personalization. It uses the following economic parameters:

| Parameter | Value | Role in the stage matrix |
|---|---|---|
| **Price** | Up to $10/week in full mode | Target affordable cost for the full set of IWE services. Price is not a stage gate (PD.FORM.097 §4; PD.FORM.092 H6). |
| **Time** | 10 h/week in full mode at stages 4–5 | Product target. The time targets from entry through progression are 2/4/6/10/10 h per week. FORM.089 defines the full transition criteria. |
| **Consent** | Fill in the digital twin (T3+, DP.SC.112) | Activates derived memory. The Diagnostician (MIM.R.009) uses the matrix to identify the stage and the gap. |

**Economics without the three elements:** One-to-one mentoring costs O(N) for N participants. With the three elements, the cost is O(1) per participant beyond the base infrastructure. This is the condition for a program at scale (PD.FORM.092 §2).

**What this changes in the stage matrix:** At stages 1–3, the platform takes over the mentor's functions: diagnosis, adaptation, and motivation. It uses the Diagnostician, Tailor, Navigator, and Memory. At stage 4, LR uses a hybrid approach: the program at scale covers the basics, but the learner needs a human mentor or a peer community (see PD.FORM.092 §8 H3, H7). The advanced LR trajectory can take a person to stage 5. A separate decision to start RR changes the program the person follows, not the stage already confirmed. See also “Matrix consumers” in §10.

## 3.2 Four tracks of learner progress (demand-side projection)

> This view comes from an observation on 16 April 2026. It offers an alternative to the two tracks in §3.1 (worldview × mastery). It separates mastery into applied tracks and gives systems thinking a track of its own.

Mastery progresses along **four parallel tracks**, each at its own pace, rather than on a single scale:

| # | Track | Content | Mapping to the six directions (PD.FORM.002) |
|---|-------|-----------|----------------------------------------|
| 1 | **Worldview and knowledge** | View of the world, assumptions, scope of vision, and distinctions | Worldview |
| 2 | **Personal methods for composure** | Organization, rhythm, practitioner states, and self-development | Skills + Constraints + Body |
| 3 | **Methods for using tools** | Exocortex, IWE, AI agents, and the pipeline | Exocortex |
| 4 | **Systems thinking** | Recognizing systems, roles, influence, and agency | Worldview + Environment |

**How this view differs from the others:**
- **Six directions** (§§4–8) — supply side: what the development system offers.
- **Five areas** (§9, FORM.081) — program side: how LR is organized.
- **Two tracks** (§3.1) — runtime view: machine code (worldview) vs. runtime (mastery).
- **Four tracks** (this section) — demand side: what the learner experiences as parallel trajectories.

**Application:** The Navigator (MIM.R.007) uses the four tracks to explain to learners where they are. This wording is closer to the learner's experience than the six directions.

### 3.3 Four quadrants: {self | tool} × {management | development} (alternative projection)

> This view was added on 1 July 2026. It does not replace the two-track view in §3.1 or the four-track demand-side view in §3.2. It gives external readers a way to understand LR in introductory materials and on the program landing page. PD.FORM.089 §§5.1–5.4 still governs stage calculation.

The projection crosses two axes.

**Axis 1 — object.** The race-car ontology (PD.FORM.089 §1) distinguishes the driver (the person) from the machine (IWE). The driver builds worldview and mastery. The machine builds the Pack, environment, and agents.

**Axis 2 — type of intervention.** Management maintains the norm by working at the level already reached. Development raises the norm by reconfiguring the system and raising its ceiling. See the Tier-B distinction “Maintaining the norm ≠ raising the norm” in `.claude/rules/distinctions.md`, dated 14 June 2026.

| | Management (maintain the norm) | Development (raise the norm) |
|---|---|---|
| **Self** (driver) | Self-management ↔ cp.rhy (Rhythmicity, Body node) | Self-development ↔ cp.skl (self-development mastery, M1) |
| **Machine** (IWE) | Tool management ↔ cp.iwe (M2, User 1–3 axis) | Tool development ↔ cp.cre (M2, Developer 1–3 axis) |

cp.wld and cp.int (worldview + systems thinking, M4) do not form a fifth cell. They are the foundation shared by all four quadrants (see §3.1 on worldview as machine code that applies to every quadrant).

**Order of the cells.** cp.rhy is an entry requirement. Without rhythm (self-management), the learner cannot sustain the other three quadrants (PD.FORM.089 §2, mandatory status of cp.rhy). The remaining sequence follows the summary grid in §3.1: cp.skl takes shape at stages 1→3 as the learner builds M1; cp.iwe takes shape at stages 2→3 as the pipeline starts running; cp.cre takes shape from stage 3 onward as the learner moves into creation. The projection does not introduce a new sequence. It gives the existing one simpler labels for external readers.

**Target states for the quadrants** (added on 2 July 2026). Each cell has a target state for the learner. The pairs follow the same distinction: management realizes current potential fully, while development raises it.

| Quadrant | Target state | Content |
|---|---|---|
| Self-management | A person with composure | Keeps attention on what they choose and realizes their current potential. Practices include a regular sleep schedule, physical activity, nutrition and recovery, information hygiene, alternating effort and recovery (pomodoros or slots), productive state monitoring (PD.FORM.038), planning around one's state (the golden hour, PD.FORM.038 §4.1), and slot protection. Observing beliefs through a meme audit is an entry point to the cp.wld track. |
| Self-development | A person who develops continuously | Systematically increases their potential using methods M001–M008: time accounting, the learner method, systematic slow reading, thinking in writing, thinking by speaking, leisure organization (echeloned leisure), Environment Formation, and strategizing. The learner also applies these methods to the cp.wld track, but the methods themselves belong to mastery (cp.skl), not worldview. |
| Tool management | Suit operator | Skillfully operates the driver–machine pair and realizes its current potential. This quadrant covers the 14 elements of IWE work culture (DP.M.008). Elements 7 (Architecture Gate) and 14 (System Evolution) give the operator built-in points for switching to creation mode (the tool development quadrant). |
| Tool development | Master suit builder (with their own workshop) | Increases the suit's potential through Pack design, skills, MCP tools, protocol extensions, custom agents, and FMT templates. |

Self-management practices and self-development methods can share a subject, such as leisure or planning. The difference is the type of intervention: following a practice maintains the norm, while establishing method M006 raises it. IWE rituals (Day/Week/Month Open/Close) belong to tool management as elements of the culture in DP.M.008, even though they support composure.

**Connection to the four universal guides** (aisystant/docs `docs/ru/personal-design/`):

| Guide | Quadrant(s) |
|---|---|
| 1. *Systemic Self-Development* | Introduces the race-car ontology and the whole framework. Focuses on self-management. |
| 2. *Self-Development Methods* | Self-development (M1, cp.skl) |
| 3. *IWE: Work and Development* | Tool management (cp.iwe) + tool development (cp.cre). The title reflects both machine quadrants: work means management, and development means increasing the tool's potential. |
| 4. *Introduction to Systems Thinking* | Shared foundation (cp.int + cp.wld), not a separate quadrant |

**Application:** The decision on 2 July 2026 established this framework for explaining LR in external materials, including the program landing page and introductory materials. PD.FORM.089 §§5.1–5.4 still governs stage calculation.

## 5. Stage 2: Practitioner learner

> Current state: tries things when prompted. Has a reason to learn but no process.

| # | Direction | Role | Current state | Target state (→ Systematic) | Indicator |
|---|-------------|------|-------------------|-----------------------------|-----------|
| 1 | Worldview | supporting | Writes down their first assumptions and understands the stages. | Applies distinctions such as description vs. embodiment and role vs. role performer. Reflects on their worldview. | Five key distinctions in their own domain. |
| 2 | **Skills** | **leading** | Starts two practices: time accounting and reading. Reaches Explanation level. | Four practices progress from Explanation to Ability. Uses a daily slot. | ≥6 h/week; a daily slot for four weeks. |
| 3 | Constraints | supporting | Knows that practitioner states exist. | Recognizes Chaos, Ceiling, and Pivot in themselves. Tries pausing to take stock. | Starts a state log. |
| 4 | **Exocortex** | **leading** | Has an inbox and initial notes. | Configures the exocortex: inbox → note → draft. Runs the pipeline. | Completes an audit; ≥10 notes/week. |
| 5 | Environment | supporting | Does not shape the environment deliberately. | Protects slots from interruptions and reduces noise. | Slots are protected. |
| 6 | Body | supporting | Starts tracking sleep. | Maintains a reasonably stable routine and gets physical activity. | ≥4 nights with 7+ hours of sleep; physical activity ≥3 days/week. |

**Why these axes lead:** Skills provide the process, and the exocortex provides the tools. Together, they turn “I am trying it” into “I do it every day.”

## 6. Stage 3: Systematic learner

> Current state: has a rhythm but no trajectory. Follows the process but does not yet work toward a clear goal.

| # | Direction | Role | Current state | Target state (→ Disciplined) | Indicator |
|---|-------------|------|-------------------|--------------------------------|-----------|
| 1 | **Worldview** | **leading** | Applies distinctions and reflects on worldview. | Scope of vision reaches at least the team or project. Deliberately refactors assumptions. Starts shifting from “I” to “we.” | Personal strategy v1; documents ≥1 pivot. |
| 2 | **Skills** | **leading** | Four practices, a daily slot, and ≥6 h/week. | Eight practices progress from Ability to Skill. ≥10 h/week. Produces work products consistently. | ≥10 h/week; ≥2 work products/month; Pack draft with ≥10 entities. |
| 3 | **Constraints** | **leading** | Recognizes practitioner states and tries pausing to take stock. | Identifies bottlenecks and removes them systematically. Moves from Pivot to Growth. | A streak of ≥14 productive days; trigger log. |
| 4 | Exocortex | supporting | Pipeline runs; ≥10 notes/week. | Assembles IWE and identifies four views. Has a Pack draft. | Pack contains ≥10 entities; describes IWE. |
| 5 | Environment | supporting | Protects slots and reduces noise. | Shapes the environment deliberately. Makes first attempts to influence it. | ≥1 small project with an external result. |
| 6 | Body | supporting | Maintains a stable routine and gets physical activity. | Uses a ladder of methods with ≥10 rungs. Resources do not limit progress. | ≥5 nights with 7+ hours of sleep; physical activity ≥4 days/week. |

**Why these axes lead:** Worldview, skills, and constraints drive the shift to a trajectory through increased caliber, mastery of methods, and work on bottlenecks.

## 7. Stage 4: Disciplined learner

> Current state: has a trajectory, builds mastery, and starts looking outward.

| # | Direction | Role | Current state | Target state (→ Proactive) | Indicator |
|---|-------------|------|-------------------|-------------------------|-----------|
| 1 | **Worldview** | development priority; supporting, not a gate | Scope of vision reaches the team or project. Has strategy v1. | Turns outward and uses testable assumptions. A mission or a community-wide scope of vision can show this in a particular case, but neither is required. | Supporting evidence: a qualitative rubric for why, what, how, and when, plus a history of pivots. |
| 2 | Skills | supporting | Eight practices at Ability to Skill level; ≥10 h/week. | All eight practices reach Skill level. Transfers methods across disciplines. | Sustains ≥10 h/week for ≥12 weeks; ≥3 work products/month. |
| 3 | Constraints | supporting | Works systematically on bottlenecks. | Setbacks ≤1/month; recovery takes ≤1 day. | A streak of ≥20 productive days. |
| 4 | Exocortex | supporting | Has assembled IWE and has a Pack draft. | IWE runs autonomously. The Pack passes peer review. | IWE needs no daily configuration; ≥15 notes/week. |
| 5 | **Environment** | development priority; supporting, not a gate | Makes first attempts to influence the environment. | **“Us and the world.”** Can shape the environment, pass on culture, or initiate work in a community. | Supporting evidence: acts of passing on culture and an increase in inbound contacts through existing relationships. Not a separate gate. |
| 6 | Body | supporting | Uses a ladder of methods with ≥10 rungs. | Maintains their resource base without conscious effort. | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week. |

**Why these axes matter:** Worldview and environment shape the outward turn and guide development recommendations. A mission, community participation, and passing on culture are evidence in particular cases or supporting evidence. Only §7.1 confirms the transition.

### 7.1 Disciplined → Proactive transition criteria: stage 5 and readiness for RR

> **Formal three-part gate for the 4→5 transition:**
> 1. **Composite Learner RCS gate** — PD.FORM.089 §§5.1–5.2, 12.3: The Attestor confirms the stage 5 behavioral signal from `bh`, including accumulated hours and consistency. The Diagnostician confirms a score of 5 on all five slices: `cp.rhy`, `cp.wld`, `cp.skl`, `cp.int`, and `cp.agt` (PD.FORM.089 §5.2). The criterion changed on 21 November 2026; it previously required `cp.agt ≥ 4`. All cp slices required for the gate must be no more than six months old.
> 2. **Transition profile metrics gate** — PD.FORM.093 §§5.4, 7.1: All five required characteristics (clarity, agency, composure, regularity, and ability to produce) have a baseline ≥ 4. Confidence calculated from these five characteristics alone is ≥ medium. The profile measures and displays the three supporting characteristics and their confidence separately. They do not block the transition.
> 3. **Real change gate** — PD.FORM.093 §7.2: The Diagnostician confirms, in ≤3 questions, that the learner produced ≥1 change at activity scope 2 or higher (PD.FORM.090; at least the Inner Circle), with confidence ≥ medium. The change and the diagnostic session must both be no more than three months old.

The norms for hours, regularity, and required characteristics are necessary as part of the full gate in §7.1. On their own, they are **not sufficient** for the Disciplined → Proactive transition. Passing on culture and participating in a community support the evidence of an outward turn, but are not separate requirements. A person remains at the disciplined stage without a confirmed change at scope ≥2, even if their composure indicators are ideal.

**Why three conditions matter.** The behavioral signal and cp confirmation show consistency and potential. The transition profile shows which characteristics the person demonstrates. None of these alone proves that the person produced a change in the physical world (PD.FAIL.055). Condition (3) checks that the outward shift in worldview produces change rather than remaining knowledge without application. See PD.FORM.093 §7.2.

**Three signs of the outward shift in worldview:**

| Sign | What to observe | Qualitative indicator |
|---------|---------------|--------------------------|
| **“The world is a system”** | Recognizes the systems they are part of, such as a family, team, city, or industry. Sees their role in each. Moves beyond “I am improving” to “I have an influence.” | Can describe ≥2 systems in which they act, their role in each, and where they have influence. |
| **Agency** | Shifts from “I manage myself” to “I initiate change in the world.” Decides what to do rather than waiting for an assignment. | ≥1 project that the learner initiates without an assignment and that produces an external result. |
| **Role awareness** (PD.FORM.087) | Deliberately performs ≥3 creator roles at the same time. Knows which role is in focus and why. | Can name their active roles (learner + ?) and explain how they allocate their investment. |

**Worldview arc as a qualitative interpretation of the evidence:**
- **Stage 1:** “I can change” (a precondition; no systems view yet — §3) — PD.FORM.087 §5.
- **Stage 2:** “I am a system” (composure and focus on self) — PD.FORM.034.
- **Stage 3:** “My environment influences me” (the start of the outward turn) — PD.METHOD.007.
- **Stage 4:** “The world is a system, and I can act within it” (outward turn).
- **Stage 5:** Systems worldview and agency (full autonomy — §3). This narrative outcome is checked through `cp.wld`/`cp.int`, the FORM.093 profile, and real change. It is not a fourth gate.

**Diagnosis (for the Diagnostician, MIM.R.009):**
When assessing readiness for the 4→5 transition, check all three parts of the formal gate:
1. The composite Learner RCS profile `bh + cp` under PD.FORM.089.
2. The five mandatory characteristics in the transition profile under PD.FORM.093, with the profile's `computed_at` within the past eight days.
3. A confirmed real change under PD.FORM.093 §7.2.

If any condition fails, do not confirm stage 5. For a candidate with a previously confirmed stage, the historical `attained_stage` stays at 4 or above. Calculate `current_stage` from a fresh Learner RCS profile; it can be lower. If the core cp profile is fresh, calculate the current stage using `min(recommended_stage, core_cp_floor, 4)` from PD.FORM.089 §5.2. An expired core profile produces `current_stage = None` and `stage_evaluation_status = indeterminate` without changing historical `attained_stage`. A low `cp.agt` blocks only the 4→5 transition. Base the recommendation on the unmet condition: restore behavioral rhythm, improve a core cp slice, agency, or another required characteristic, or produce and confirm a change before confirming stage 5. Make the decision to start RR separately afterward. A particular edition of RR can also check operational readiness for its work environment: entering independently, defining real work, delegating to AI within limits, preserving context, verifying the result independently, and presenting it. This is a **program enrollment gate**, not a fourth condition for stage 5. It does not make `cp.iwe` or `cp.cre` blocking slices.

## 8. Stage 5: Proactive learner (advanced LR outcome and readiness profile for RR)

> Current state: works autonomously and thinks in terms of “us and the world.” A person can reach this state as the advanced outcome of LR. The same profile confirms readiness for Work Development.
>
> **Status of the rows below:** These rows describe the ideal full profile and guide further development. Only the three-part gate in §7.1 formally confirms stage 5. The assessment covers the supporting axes, including the ability to maintain physical resources without conscious effort. They inform recommendations but do not block the transition.

| # | Direction | Current state | Starting profile in Work Development | Indicator |
|---|-------------|-------------------|-------------------------------|-----------|
| 1 | **Worldview** | Ideal supporting profile: scope of vision can reach the community, and the learner can articulate a mission. Uses testable assumptions and refactors their worldview deliberately. | Ready for the organization or industry scope. Has the worldview foundation for the intellectual and professional roles. | Supporting evidence: a rubric for why, what, how, and when; a history of pivots; and actions that demonstrate the corresponding scope of vision. |
| 2 | **Skills** | All eight self-development practices are at Skill level and run automatically. Transfers methods across disciplines. Produces work products consistently. | Ready to learn professional methods. Can work with concepts at the level expected of the intellectual role. | Sustains ≥10 h/week for ≥12 weeks; ≥3 work products/month; peer review; transfer across ≥2 domains. |
| 3 | **Constraints** | Growth is the default state. Setbacks occur ≤1/month and recovery takes ≤1 day. Removes bottlenecks systematically. | Works on constraints for their team or project, not just their own. | A streak of ≥20 days; ≥1 example of systematically removing someone else's bottleneck. |
| 4 | **Exocortex** | IWE runs autonomously across all four architectural views. The exocortex serves as a working tool. AI agents are configured. The pipeline runs from inbox to finished product. | Uses IWE as a platform for professional activity. | IWE needs no configuration; ≥15 notes/week; Pack with ≥10 entities and peer review; current digital twin. |
| 5 | **Environment** | Ideal supporting profile: recognizes systems around them and can shape the environment, pass on culture, or initiate work in a community. | Ready to shape their professional environment and work systems. | Supporting evidence: an act of passing on culture, a change in inbound contacts through existing relationships, or another observable sign of influence. Not a gate. |
| 6 | **Body** | Maintains a stable resource base without conscious effort. Uses a ladder of methods with ≥10 rungs. Routine, physical activity, and recovery do not require willpower. | Physical resources do not limit the learner as workload increases. | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week; energy does not limit progress for ≥4 weeks. |

**Ideal full profile:** All axes are at Skill level and none leads. The profile is in balance. This is a development target, not an additional requirement beyond the formal gate in §7.1.

**Key marker:** The learner defines their own work. They decide what to do next without an assignment and sustain their rhythm for ≥4 weeks.

### 8.1 Proactive learner: four questions of a systems worldview

> The proactive learner understands **why, what, when, and how**, both in themselves and in the world. This matrix turns “The world is a system, and I can act within it” (§7.1) into practical questions. The Diagnostician (MIM.R.009) uses it as a qualitative rubric for `cp.wld`/`cp.int` within cp confirmation.

| Question | Internal dimension | External dimension |
|--------|-------------------------------|------------------------------|
| **Why** | I can state why I act. If I have a mission, it reflects what matters to me. I do not need a written mission. I recognize my assumptions. | I understand why I act for the systems I am part of, such as my family, team, or community. I see the benefit I create. |
| **What** | I know my leading roles, constraints, and bottlenecks. I know my current state. | I see the systems of interest and their creation systems. I distinguish roles, methods, and work products. |
| **When** | Continuously. Development is a way of life, not a campaign. I maintain my rhythm for ≥4 weeks without external pressure. | When the situation calls for it: when the system of interest needs action or the environment opens a window of opportunity. |
| **How** | I use methods. My Self-Development Methods are at Skill level and run automatically, leaving me free to focus on what matters. | I use systems thinking techniques (M4): systems analysis, roles, boundaries, and emergence. I apply them to other people's projects as well as my own. |

**How to read the matrix:** At stages 1–4, the learner answers these questions only **partly**. For example, the internal “why” appears at stage 2 and the internal “what” appears at stage 3. At stage 5, the learner **fills all eight cells: four questions × two dimensions**.

**Diagnostic indicator:** Filling all eight cells without prompting confirms maturity in `cp.wld`/`cp.int`. An empty cell signals that the Diagnostician should recheck those slices. The formal criteria in PD.FORM.089 §§5, 12.3 and the two checks in PD.FORM.093 §7 determine the final stage.

**Work Development entry requirements** = this profile. The learner can develop and confirm the profile on the advanced LR trajectory.

## 9. Mapping the LR→RR continuum to five areas (PD.FORM.081)

> Six directions map to five areas. Stages 1→4 make up the main LR trajectory. The 4→5 transition describes its advanced continuation and builds readiness for RR. This view omits “skills and mastery” as a separate area: method = knowledge + tool. See PD.FORM.081.

For each stage and area, the tables show what changes in **worldview** (machine code) and **mastery** (runtime).

### Stage 1→2: Leading areas — Knowledge + Body

| Area | Worldview: current → target | Mastery: current → target |
|---------|----------------------------------|-------------------------------|
| **Knowledge** | “I do not know why I should learn” → “I have a reason and can see the stages” | No practices → starts a time tracker and begins reading |
| Tools | Disconnected tools and a pile of links → not a priority | — |
| Constraints | Chaos is normal → learns that practitioner states exist | — |
| Environment | The environment takes shape by chance → not a priority | — |
| **Body** | Does not track resources → recognizes that sleep affects productivity | Gets too little sleep → starts tracking sleep or energy |

### Stage 2→3: Leading areas — Tools + Constraints

| Area | Worldview | Mastery |
|---------|--------------|------------|
| Knowledge | Initial assumptions → five distinctions in the learner's own domain | Two practices → four practices at Explanation to Ability level |
| **Tools** | “Tools are utilities” → “The exocortex is a pipeline” | Inbox and initial notes → running pipeline and ≥10 notes/week |
| **Constraints** | Knows about practitioner states → recognizes Chaos and Ceiling in themselves | — → tries pausing to take stock and starts a log |
| Environment | Does not shape the environment → protects slots | — → reduces noise |
| Body | Starts tracking → maintains a stable routine | — → physical activity ≥3 days/week |

### Stage 3→4: Leading areas — Knowledge + Constraints + Environment

| Area | Worldview | Mastery |
|---------|--------------|------------|
| **Knowledge** | Applies distinctions → expands scope of vision to the team and refactors assumptions | Four to eight practices at Ability to Skill level; ≥10 h/week |
| Tools | Pipeline runs → assembles IWE | Pack draft with ≥10 entities |
| **Constraints** | Recognizes practitioner states → removes bottlenecks systematically | Pauses to take stock → streak of ≥14 productive days and a trigger log |
| **Environment** | Protects slots → makes first attempts to influence the environment | — → ≥1 small project with an external result |
| Body | Maintains a stable routine → physical resources no longer limit progress | Ladder of methods with ≥10 rungs |

### Stage 4→5: Advanced LR trajectory and readiness for RR; leading areas — Environment + Knowledge

| Area | Worldview | Mastery |
|---------|--------------|------------|
| **Knowledge** | Turns outward. A community-wide scope of vision and a mission can provide supporting evidence, but neither is a gate. | All eight practices reach Skill level; transfers methods across disciplines |
| Tools | Assembles IWE → runs IWE autonomously | Pack peer review; ≥15 notes/week |
| Constraints | Works on bottlenecks systematically → setbacks ≤1/month | Recovery ≤1 day; streak of ≥20 productive days |
| **Environment** | First attempts at influence → “Us and the world”; shapes the environment | Supporting evidence: passes on culture or initiates work in a community. Not a stage requirement. |
| Body | Physical resources do not limit progress → maintains them without conscious effort | ≥5 nights with 7+ hours of sleep; physical activity ≥5 days/week |

## 10. Matrix consumers

| Consumer | What it takes | How it uses it |
|-------------|-----------|----------------|
| **Diagnostician** (MIM.R.009) | Current state + indicators | Uses the norms as a rubric for cp diagnosis. Calculates the final stage under PD.FORM.089 with checks from PD.FORM.093. |
| **Tailor** (MIM.SOP.001) | Leading axes + target state | Prioritizes modules that close gaps on the leading axes. |
| **Navigator** (MIM.R.007) | Entire matrix | Explains where the learner is, where they are going, and what to focus on. |
| **Orchestrator** | Gate indicators | Records confirmation of stage 5 and arranges a separate decision on entry to RR. Does not start the program automatically. |
| **DS-principles-curriculum** | Norms → modules | Maps cells and topics to the gaps they close. |
| **Digital twin (L3 derived)** | Indicators | Uses formulas: L1 + L2 → indicator for an axis → comparison with the norm. |
| **Work Development program** | Stage 5 profile | Uses the profile as the entry requirements. |

## 11. Related documents

- [PD.FORM.003 Learner Stages](PD.FORM.003-learner-maturity.md)
- [PD.FORM.002 Six Directions of Self-Development](PD.FORM.002-development-directions.md)
- [PD.FORM.079 Three Objects of Attention for a Beginner](PD.FORM.079-three-attention-objects-beginner.md)
- [PD.FORM.081 Five Application Areas of Personal Development](PD.FORM.081-five-development-areas.md)
- [PD.FORM.087 Creator Role Trajectory Model](PD.FORM.087-creator-role-trajectory.md)
- [PD.ROLE.001 Learner](../roles/PD.ROLE.001-learner.md)

> On 17 December 2026, the author decided to use “scope of vision” for the worldview parameter because caliber is measured by what the person creates. For field of vision, see PD.METHOD.086 (Caliber Lens).

