# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of entity kinds, key concepts, and relations for Pack PD.
> Each concept maps to a parent concept in the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> All kinds that this Pack uses: base kinds from SPF and extended kinds that this Pack defines.
> **Required column: “FPF concept”** — the parent concept from the base SPF ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `M` | Method | U.Method | Description of a capability to produce a Work Product | ≠ tool (D.001), ≠ Skill (D.007) |
| `WP` | Work Product | U.Work + U.Episteme | Observable result of applying a Method. It exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure Mode | — (SPF-specific) | Common misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary that causes irreducible confusion if crossed | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Structure for navigating relations between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable axis for assessing a Creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA Annotation | — (SPF-specific) | Status of a claim relative to current knowledge, plus a criterion for revisiting it | ≠ literature review |

### 1.2. Extended Kinds (Defined by This Pack)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architectural description of the Creator model: layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function a Creator performs in a given activity context | ≠ job title, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode in which a Creator functions | ≠ stable Characteristic, ≠ learning stage |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, direction, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Classification unit for a level of preparation | ≠ Assessment, ≠ certificate |

---

## 2. Domain Glossary

> Key Domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> **Required column: “Parent concept (SPF)”** — the universal concept in the base SPF ontology to which the Domain term belongs.

| Term | Definition | Parent concept (SPF) | Related to | Status |
|--------|-------------|---------------------------|----------|--------|
| **Creator** | Object of description that carries measurable attributes, such as agency and personal scope. It is an engineering object, not a specific person | U.System | PD.ARCH.001 | formalized |
| **Creator Characteristic** | Stable, measurable attribute of a Creator, such as agency, personal scope, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode in which a Creator functions. The current set of Characteristic values determines it | U.Flow | PD.STATE.001 | formalized |
| **Role in Activity** | Functional Position a Creator takes, such as agent, analyst, Mentor, or architect. One person can perform different Roles | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | An agent's ability to achieve results reliably. It is not information, a description, or a Skill | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of Knowledge: an automated sequence of actions. It is part of Knowledge, not all of it | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's framework for interpretation: Ontology, values, and Methods. It resides in the agent, not in a Repository | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for recording time spent to analyze how a person invests attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or computable sign of a Creator's State. It can be quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, directions, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time Investment** | Directing time toward activity that yields a return, such as growth, Knowledge, or a product. ≠ Time Expenditure (loss without a return), ≠ Time Accounting (recording) | U.Method | PD.METHOD.001 | formalized |
| **Time Expenditure** | Spending time without a measurable return. ≠ Time Investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five Classes of Work** | Classification of work into five categories: ongoing, temporary, important, current, and urgent. ≠ Priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected Slot** | A time block that you skip rather than reschedule. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the week's 168 hours across activity categories. ≠ record of actual time spent, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work with a mandatory break. ≠ timer alone, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | Pomodoro with a reward for completion to reinforce motivation. ≠ standard Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-entry ritual before starting a focused work slot** | Trigger that starts a slot: Role + Method + Work Product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool for automatically tracking time in a development Environment. ≠ manual Time Accounting, ≠ scheduler | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed recall. ≠ Reading for Information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for Information** | Consuming a large volume of text quickly without stopping to think or capture ideas. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Learning Note** | Slow-reading Artifact that captures a thought through Distinctions. ≠ quotation, ≠ summary notes | U.Work | docs 1-2 §3 | formalized |
| **Draft** | Intermediate form of Thinking in Writing, not intended for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause Rule** | Stop after reading to reflect and capture a thought. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection Rule** | Connect new Knowledge to what you already know as you capture it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop Moment** | Point at which you deliberately choose whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo Test** | Retell the material after one or two days to check what you learned. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-Language Check** | Validate Understanding by explaining something in simple words. ≠ retelling, ≠ teaching another person | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active Recovery as a Method for supporting the Creator as a System. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active Recovery** | Recovery through deliberate action, such as walking, exercise, or creative activity. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Layered Leisure** | Recovery System at three scales: micro, meso, and macro. ≠ unplanned rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of doing something.<br>Example: front crawl and breaststroke are swimming Methods. Instead of asking “How do you swim?” we ask “Which Method do you use to swim?”<br>A Professional knows the Methods they use in their work.<br>The Method specifies how. A System in a Role does the work, so do not say “the Method did X.”<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner Culture** | Practices (Methods) that a Learner adopts as norms. They provide access to SoTA: a Protected Slot, a weekly attention budget, rhythms for starting and stopping, recovery, and Work Products as Traces of Thinking (post no. 67). ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery Level** | Classification of attainment: explanation → ability → Skill → Mastery. ≠ Assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::Role** | Role of a part of the organism, brain, or Exocortex that enables work to follow a Method. ≠ Mastery Level (a quality Characteristic rather than a functional Role). In FPF, Mastery can be both a Role and a Characteristic. Distinguish them when modelling | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention Economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck Method** | Focus development on the one Method that limits Progress. ≠ Planning, ≠ Priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | A small, iterative Step instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → reflection → action → Leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Developing Understanding by putting thoughts into text. ≠ recording an already formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | Partly developed text at the stage between Draft and publication. ≠ Draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final Work Product of Thinking in Writing. ≠ note, ≠ Draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Writing without holding back or censoring yourself to get past a block. ≠ Draft, ≠ journal | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Transition from thinking to a Work Product with an Acceptance Criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Developing Understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of Understanding, the opposite of plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environment Agent** | Functional Role in a System of Influences: Amplifier, Brake, or Mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Designing the Environment that influences a Creator by selecting agents, conditions, and tools. ≠ adaptation, ≠ an Environment that forms by chance | U.Method | PD.METHOD.007 | formalized |
| **Environment Audit** | Inventory of how the Environment influences a Creator, organized by agent type. ≠ self-analysis, ≠ Assessment of colleagues | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Artifact from an Environment Audit: a table of agents × influence types. ≠ friends list, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Development direction that follows from values and Dissatisfaction. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction for action that follows from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired States. ≠ shortcoming, ≠ Problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing Headquarters** | Operational System that applies Strategizing (PD.METHOD.008) in IWE. It combines a person who owns the decisions, a configured AI Environment, and an equipped physical workspace. A stable procedure connects them: prepare, approve, and preserve decisions about direction and plans. ≠ Method (the Method describes how; the Headquarters is one implementation), ≠ Strategizing Session (an episode of the Headquarters' work), ≠ records (plans and minutes), ≠ Strategist and Planner Roles (assignments within the Headquarters), ≠ external Services that the Headquarters uses | U.System | PD.METHOD.008 | forming |
| **Between-Session Headquarters Work** | Work that the Strategizing Headquarters performs between two Sessions. It executes the approved plan and prepares facts for the next Session. It continuously gathers facts, the person makes quick decisions within the plan, and overnight preparation supports Closing and Opening. The person changes direction, Priorities, and Strategy only in a Session. ≠ Strategizing Session (a time-bound episode in which the person can change the plan), ≠ ORZ tick (a single, partly automated transition), ≠ plan (the description that the Headquarters executes) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Point of focus for development that limits the System's Progress. ≠ Problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work Stream** | Movement of tasks through the Creator's System. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value Stream** | Movement of meaning and results toward the recipient. ≠ Work Stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Breaking a Strategy down into specific Steps over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | Expectation about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between plan and actual results that informs an adjustment. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Planning Cascade** | Hierarchy of plans from year to day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-Priority Rule** | Limit of three active areas of focus to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal Development Style** | Individual combination of Methods that forms a stable pattern. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development Stage** | Classification of a Creator's personal scope and agency. ≠ age, ≠ job title | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Quick Pleasures** | Antipattern: seeking recovery through an immediate dopamine reward without investment. ≠ Leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 State Scale** | Self-observation tool for measuring Productive State. ≠ medical diagnosis, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Bounce-Back Protocol** | Recovery procedure to use when State drops below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive State** | Target mode in which a Creator functions, measured on a 0–5 scale. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview Arc** | Sequence of five worldviews along the Development Trajectory: “I do not see why” → “I can change” → “I am a System” → “My Environment influences me” → “The world is a System, and I act within it.” ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Worldview Arc Phase** | One of five positions on the arc: the worldview through which a person interprets reality at that point. ≠ learning stage, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systems-Based Self-Development** | A project and Method for developing yourself as a System through Iterations and Increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systems View of the World** | Strategy for seeing the world in terms of Systems: objects, relations, boundaries, and levels. ≠ systematicity, ≠ analytical ability | U.Episteme | PD.FORM.136 | formalized |
| **Breadth of Activity** | Type of breadth that describes the range of activities a person covers. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal Caliber** | Largest scale at which a System that a person creates operates. Five levels: individual → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ activity scope level (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of people with the agency, Mastery, and resources to create Systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Ability and willingness to initiate Change at the scale of a System and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four Bases for Action** | Distinction between four bases for choosing an action, using the wording of the former entry Four Modes of Action (Want To, Can, Need To, Do Out of Habit) — Domain Knowledge for the Navigator (PD.METHOD.066): “want to” — personal comfort and self-satisfaction; “can” — Brownian motion, “wherever it ends up, it ends up”; “need to” — taking aim, making a design decision, and exercising Victorian discipline; “do out of habit” — culture, “one more thing people do in projects.” The speaker presented the Distinction at the Community of Engineer-Managers laboratory on 7 May 2026. It does not map to Development Stages. Do not release it to the Method Library until someone checks the recording. ≠ Method (no Steps), ≠ motivation (the agent's paraphrase, not the speaker's) | U.Episteme | PD.FORM.087 §8(c) (formerly PD.METHOD.066, withdrawn) | forming |
| **Life Mastery** | Set of Methods for managing your life as a System: health, attention, time, relationships, and State. ≠ professional Mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person creates by resolving Dissatisfaction or by being confident they will resolve it soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Great Idea** | Idea of broad scope that sets a long-term development direction. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means an agent can use to reach goals: time, capital, connections, Knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | System model of a person as an agent: their desires, capabilities, and Resources. ≠ person as a biological organism, ≠ functional Role | U.System | PD.FORM.118 | forming |
| **Society** | System level of human organization that encompasses communities, institutions, and Systems. ≠ country (political boundary), ≠ state (governing apparatus) | U.System | PD.FORM.119 | forming |
| **Humanity** | Highest System level: all humans as a species, united by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | Direction an agent consciously creates to guide action and link personal impressions to creating Systems. ≠ destiny, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | Ability to use a Stop Moment to deliberately revise a choice by considering more information. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Applying a Method in real activity, getting feedback, and building a Skill. ≠ theory, ≠ one-off action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberate transfer of a worldview, including metamodels, principles, and values, from one generation to the next. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System that passes on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ living near one another | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people united by interests and activity. It provides an Environment for sharing Knowledge and creating together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal Environment for managing Knowledge: IWE, Packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | Map of 16 Transdisciplines that serves as a Thinking Tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | Discipline that cuts across all Knowledge Domains. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking Tool** | Method or model from a Transdiscipline that applies to any object and produces a new kind of Knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a Status)** | Status of a claim relative to current knowledge, plus a criterion for revisiting it. ≠ literature review, ≠ trend | U.Episteme | SPF-specific | formalized |
| **Dual Gate** | Stage Assessor (bh) + Diagnostician (cp): two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six Elements of Learner Culture** | Classification: slot, Self-Regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. See PD.FORM.147, section 4, for the practices that provide access | deprecated |
| **Gateway to Complexity** | Learner Culture in its gateway Role: the Practices learners need to master complex Methods. Same concept as “Learner Culture.” ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competency Quadrant** | Four stages of attainment: unconscious incompetence → conscious incompetence → conscious competence → unconscious competence. ≠ Skill matrix, ≠ maturity levels | U.Kind | docs (cites Burch) | formalized |
| **Learner Lifestyle** | Self-Development as a norm rather than a project. ≠ daily schedule, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not contain this concept, and the former method 021 was withdrawn | deprecated |
| **Development Slot** | Fixed block of time dedicated to Self-Development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-Regulation** | Skill of noticing your State before it falls below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Disutility of Work** | Explanation of procrastination in terms of expected gains versus costs. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner Culture Audit** | Assessment of the six elements on a 0–10 scale. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Checking the Hygiene Minimum (PD.METHOD.020) provides the weekly baseline check | deprecated |
| **Hygiene Minimum of Development** | Six outcomes of the Personal Development Program (post of 5 December 2025): a development rhythm, acting as your own customer, balance and Resources, getting unstuck, organization and noise reduction, and Exocortex use and modelling. Checking the Hygiene Minimum (PD.METHOD.020) checks these outcomes. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six Outcomes of the Personal Development Program** | Description of the program's six outcomes. Same concept as “Hygiene Minimum of Development” above. Checking the Hygiene Minimum (PD.METHOD.020) checks them. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as Principle** | Invariant of behavior, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching Goal** | Long-term direction that extends beyond what is achievable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian Optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's Principle of Optimism** | “Everything that the laws of physics do not forbid is possible.” ≠ positive thinking, ≠ technocracy | U.Episteme | (cites Deutsch) | formalized |
| **Fast Thinking (S1)** | Intuitive, automatic thinking that uses heuristics. ≠ Emotions, ≠ reflexes | U.Episteme | (cites Kahneman) | formalized |
| **Slow Thinking (S2)** | Analytical, deliberate thinking that takes effort. ≠ deliberation, ≠ philosophy | U.Episteme | (cites Kahneman) | formalized |
| **Memetics** | Discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission, such as an idea, behavior, or style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technology rather than genes. ≠ Progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | Physical extension of a person: clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (Cyberperson) | formalized |
| **Six Cybercharacteristics** | Classification: Agency, intellectual development, stress tolerance, access to Resources, Technology Integration, and Personal Caliber. ≠ soft Skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge Compilation** | Turning Knowledge into worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car Audit** | Assessment of the Race Car's components: the Pilot, the Machine, and their connections. ≠ self-analysis, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Cognitive Resonance** | Sign of productivity: a State of complete immersion in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Concept-Guided Attention** | Using concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three Planes** | Three distinct planes of Self-Development, each with its own object: biological (organism), personal (Personality), and activity (Mastery). They differ by design: they are three planes of work on yourself, not parts of one System. ≠ body, spirit, and soul, ≠ three-level model | U.System | docs (Cyberperson) | formalized |
| **Cybercharacteristic** | One of the Six Cybercharacteristics that a person can measure. ≠ Skill, ≠ personality trait | U.Characteristic | docs | formalized |
| **Two Streams and Energy as a Resource** | The two Streams are Work Products and internal information (learning and memory tracks). Energy supports both Streams, so check it first. Formerly “Three Streams of Personal Life.” ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Check Energy once a week. Find one Bottleneck in one of the two Streams, set one rule, and count accepted results a week later. Formerly “Managing Three Streams.” ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ tidiness | U.Characteristic | docs 1-3 | formalized |
| **Systems Awareness** | Ability to see Systems and their structure. ≠ analytical ability, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual work environment: an Environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five Natures of IWE** | Classification: Workshop, Iron Human, Avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user Roles, ≠ application functions, ≠ five kinds of IWE Architecture (ISO 42010). Order: work → life → learning | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First nature of IWE: an Environment for everyday work. It does not teach; it helps people do the work faster and more accurately. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second nature of IWE: a suit that extends the Pilot. The Pilot and IWE form a new System that amplifies what the Pilot already does. ≠ Avatar (connection to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third nature of IWE: personal IWE as a node that connects the Pilot to something larger, such as a Community's methodology, an organization's Knowledge, or a shared undertaking. ≠ Iron Human (amplification of the Pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth nature of IWE: an Environment that the Pilot cultivates. It does not come ready to use. It grows with the Pilot's investment and deteriorates without care. ≠ Iron Human (amplification), ≠ the Primer from *The Diamond Age* (Development Trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth nature of IWE: the Environment guides the Pilot along a Development Trajectory and adapts to their pace, goals, and Context. The original four-nature model (post club-126) called it “Mentor.” ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a Domain. It bounds the space of concepts. ≠ folder, ≠ Project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses a Pack's concepts without introducing Domain concepts of its own, such as a specific Project, program, bot, or course. The level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as Levels)** | Levels of principles: zeroth — ZP (Zeroth Principles); first — FPF (First Principles Framework); second — Domain principles in a Pack structured according to SPF (Second Principles Framework); third — DS (Downstream System). Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge Hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack Manifest** | Root document of a Pack: boundary, entities, and relations. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack Entity** | Pack entity kinds: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document Family** | Group of documents of the same kind in a Pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Reusable starting point and recipe for creating a Work Product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | Carrier of Knowledge that results from a work action. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an Architecture decision with its Context and consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assessment of an Architecture decision against seven Characteristics. ≠ checklist, ≠ Review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (cites Anthropic) | formalized |
| **Agent Type** | Classification: Script versus Agent. ≠ Role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ Onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent Perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ Role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context Isolation** | Protection against Context Contamination between agents. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton Mode** | AI amplifies the Pilot rather than replacing them. ≠ Autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (Antipattern)** | An LLM acts without the Pilot. The opposite of the Exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Replacement** | Opposite of delegation: AI does the work, and the Pilot loses the Skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive Independence** | Test: “If I remove AI, do I still have the Skill?” ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic Protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Attention Architecture** | System for managing attention: Roles, signals, and Priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Stop Valve** | Pre-action gate: a check before an action. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check of conditions before an action starts. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance Criterion** | Property of a Work Product that determines whether it is ready. ≠ Requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture Knowledge in a Pack at a Work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extracting patterns and principles into a Pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (Pack Entity D)** | Kind of document that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | Recurring regularity that you can identify as a class. ≠ trend, ≠ law | U.Kind | Capture-to-Pack | formalized |
| **Multi-Agent Work** | Using multiple models or agents in parallel. ≠ Multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward Delegation** | Passing a task from a more capable model to a less capable one. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Multi-Session Work** | Running parallel Sessions with different agents. ≠ Multitasking, ≠ switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (Antipattern)** | Chaotic switching without Carry-over. ≠ Multi-Session Work, ≠ Parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time Multiplier** | Sum of completed Work Products divided by WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work Product Budget** | Time allocated to a Work Product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus Work Product** | Kind of Work Product that requires at least one hour of deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular upkeep of IWE using a Pattern Log. ≠ Backup, ≠ Audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern Log** | Maintenance Artifact that records recurring patterns. ≠ log of events, ≠ journal | U.Work | DP.M.008 § 12 | formalized |
| **System Evolution (Four Questions)** | Daily Review: What works? What does not? What is new? What should go? ≠ Retrospective, ≠ Reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop List** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Preparing all materials before work starts. ≠ Planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift-detection** | Check for divergence between Pack and DS. ≠ diff, ≠ Audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through Hooks, such as pre-commit and post-tool. ≠ Script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Machine Feedback** | Signal that actual results differ from expectations. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context Window** | Size of the LLM input in tokens. ≠ Memory, ≠ cache | U.Characteristic | (cites LLM) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cites LLM) | formalized |
| **Context Engineering** | Designing Context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable Creator Characteristic: ability to formulate and decompose a task and keep its Context in view. ≠ erudition, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **AI Delegation Boundary Awareness** | Ability to maintain clear, justified boundaries between what AI handles and what remains a person's responsibility. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four AI Delegation Boundaries** | Four areas where delegation entails significant losses: competence, decisions, public voice, and close relationships. ≠ technical Constraints | U.Episteme | PD.FORM.110 | forming |
| **Five Cultural Shifts of the AI Era** | Shifts in the culture of intellectual work: formalizing intent, orchestrating agents, extracting lessons from Experience, working in parallel, and designing the Environment. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly “Three Skills for Managing AI”) | Applying management Skills to AI: define the task, give Feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A Prompt is an external Artifact that expresses a thought. Thought is the ability to ask a question, break down a task, and keep the Context in view. Develop the thinking, not the Prompt | A.7 Distinction | D.168 | forming |
| **Epistemic Graph** | Knowledge graph with epistemic_status. ≠ mind map, ≠ Ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Status of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems Thinking** | Tool for analyzing Systems through concepts from Transdisciplines. ≠ Systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (Transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System Boundary** | Line that separates a System from its Environment. ≠ perimeter, ≠ Interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System Environment** | Systems outside the System of Interest. ≠ Context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | Appearance of new properties in the whole that the parts do not possess. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System Level** | Level in a hierarchy of Systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional Object** | Object defined by what it does rather than by its structure. ≠ Role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical Object** | Material embodiment of a System. ≠ body, ≠ Thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional Position in a System, defined by what needs to happen. It does not depend on its Role Performer. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job Position** | Organizational unit that ties authority and responsibility to a position in the structure. ≠ Role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role Performer** | Specific person or agent that performs a Role at a given time. The Role Performer changes; the Role remains. ≠ Role, ≠ Job Position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System Function** | Desired action or outcome for which a System exists. It answers “Why?” ≠ System Composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System Composition** | Set of Components and connections. It answers “What is it made of?” and describes how the System delivers the function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional Approach** | Method of analysis and design that defines the function first and uses it to select the System Composition. ≠ structural approach, ≠ Decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System Partitioning** | Decision to decompose a System into parts by function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Element Composition and Proportions** | List of identified parts and their proportions. The proportions determine emergent properties. ≠ list alone, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System Naming** | Giving a System a name that captures its function and separates it from its Environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as Boundary** | Mechanism by which a name distinguishes what belongs to a System from what belongs to its Environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System Embodiment** | Physical existence of a System in space-time. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System Description** | Mental representation of a System. ≠ Model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Record of a possible State of the world. It always describes a specific Material Object. ≠ Model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System Documentation** | Artifact that records a System Description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-Way Distinction** | Separates three ways a System exists or is represented: embodiment (physical), description (mental), and documentation (Artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-Based Description** | Description of a System through its Role in an activity. ≠ job description, ≠ Profile | U.Episteme | FPF A.2 | formalized |
| **Concept of Use** | How people use a System in Context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction Modules** | External Interfaces of a System. ≠ API, ≠ Protocol | U.System | docs | formalized |
| **Subject of Interest** | Area of attention for a Role in a System. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role Interest** | Interest that belongs to the Role, not to the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority of one aspect of a System over another based on a Role. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role that has an interest in an object. The interest affects the System's boundaries and properties. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a System must provide in order to exist. ≠ desire, ≠ Requirement | U.Episteme | docs | formalized |
| **Requirement** | Testable statement about a System property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **System Constraint** | Condition under which a System functions. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Role that identifies Opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Visionary** | Role that formulates a System Description before the System physically exists. ≠ dreamer, ≠ Strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial Hypothesis** | Testable claim about the System of Interest: who it serves, what properties it has, and how to test the claim. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design Role that creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes Resources. ≠ administrator, ≠ leader | U.RoleAssignment | docs | formalized |
| **Enterprise Architect** | Role that designs the organization as a System. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development Director** | Role that manages the evolution of a System. ≠ HR director, ≠ Strategist | U.RoleAssignment | docs | formalized |
| **Organization Designer** | Role that creates organizational structures. ≠ restructuring lead, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result that someone delivers to a recipient. ≠ Project, ≠ Service Offering | U.Work | docs | formalized |
| **Service Offering** | Service contract with Acceptance Criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creating System** | System that creates the System of Interest. ≠ Factory, ≠ Role Performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational Unit** | Structural unit of an organization that performs an Organizational Role. ≠ department, ≠ Job Position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational Role** | Function that an Organizational Unit performs in a Creating System. ≠ job title, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which people create a solution. ≠ Product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project System of Interest (Role)** | Role that a System plays in a specific Project. It is not a distinct subclass of Systems. The same physical System can play different Roles in different Projects: System of Interest, Creating System, or supporting system. ≠ class of Systems, ≠ System subtype. Notation: `physical_system#system_of_interest:project_X` | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-Role** | Functional participation of a System in a given Context. The System-in-Role does the work. The Role sets the Method and expectations but does not do the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ Role, ≠ System as a class | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the System of Interest. ≠ Context, ≠ Environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the System of Interest. ≠ Module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation System** | System that creates the System of Interest. ≠ Factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation Chain** | Pipeline for creating a System, from Need to Operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended Enterprise** | System that includes all participants in the Creation Chain. The Chain sets its boundaries, not a legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem Transition** | Moving up one System Level to resolve a Problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four Questions for System Analysis** | Why, what, how, and when: the structure of System Analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System Map** | Artifact of System Analysis that shows objects, connections, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 Table** | Matrix of Roles × Systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that transforms input into output. ≠ System, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ Operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, Roles, and Flows. ≠ Process, ≠ Project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Step** | Levels of a System's Lifecycle. ≠ Phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key Project Entity whose State determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key Project Entity (Alpha)** | Object whose State indicates Project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work Product** | Observable result of applying a Method. ≠ output, ≠ Artifact | U.Work | SPF (WP) | formalized |
| **Purpose Check** | Validation: does the Product solve the Problem it exists to solve? ≠ testing, ≠ Review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation Check** | Verification: is the Product well made, complete, and free of errors? ≠ Audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Checking against criteria. ≠ testing, ≠ Review | U.Method | docs | formalized |
| **Validation** | “Are we building the right thing?” — checking value. ≠ Verification, ≠ test | U.Method | docs | formalized |
| **Verification** | “Are we building the thing right?” — checking conformance. ≠ Validation, ≠ Audit | U.Method | docs | formalized |
| **Black Box** | External description of a System in terms of inputs and outputs. ≠ abstraction, ≠ Interface | U.Episteme | FPF A.7 | formalized |
| **Transparent Box** | Internal description of a System's structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Description Kinds (Four Types)** | Functional, modular, spatial, and cost descriptions. ≠ model types, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a System for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of Models: a language for description. ≠ framework, ≠ Template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple Models of one System. ≠ collection, ≠ library | U.Episteme | docs | formalized |
| **Integrated Model (Megamodel)** | Combines Models into a single description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between Systems. ≠ boundary, ≠ Protocol | U.Episteme | FPF | formalized |
| **Input and Output** | Information or material Flows into and out of a System. ≠ Interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-Box Function** | Externally visible System behavior: transforming inputs into outputs. ≠ function as a Role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal Structure** | System structure in a Transparent Box view: Subsystems, connections, and Flows. ≠ Architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Breaking a System into Subsystems according to a chosen principle. ≠ Level-by-Level Decomposition (which follows the Levels of Detail in order), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional Description** | Description of a System in terms of what it does. ≠ Modular Description (which uses parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular Description** | Description of a System in terms of its physical or logical Modules. ≠ Functional Description (which uses functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial Description** | Description of a System in terms of arrangement and connections in space, such as a layout or schematic. ≠ Modular Description (which uses parts), ≠ technical drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost Description** | Description of a System in terms of how costs are distributed over Subsystems and Operations. ≠ Functional Description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-Down Modelling** | Building a Model from general to specific: start with a Black Box and add detail in stages. ≠ detailed development, ≠ Decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of Detail** | Resolution of a System Description in a Model. ≠ System Level (a position in the hierarchy of Systems), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-Level Decomposition** | Method that breaks a System into parts in order of increasing detail without skipping levels. ≠ division, ≠ Top-Down Modelling (which specifies the direction) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface Specification** | Artifact that describes the rules for interaction between a System and its Environment, including inputs, outputs, and modes. ≠ Interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation Hiding** | Model organization principle: the Interface does not expose Internal Structure details. ≠ encapsulation (a programming term), ≠ Black Box (a way of viewing a System) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable System attribute, such as an input, output, mode, or State. ≠ Creator Characteristic (specific to the human agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Measure** | Observable value of a System Characteristic at a given moment. ≠ Creator Indicator (specific to the human agent, PD.CHR.001), ≠ Project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management Method based on managing Flow. ≠ Lean, ≠ Kanban | U.Method | (cites Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula alone, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Time for work to move from start to finish. ≠ cycle time, ≠ Wait Time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ downtime | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Share of Flow Time spent as Touch Time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Unfinished work in the System. ≠ Backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC Steps: identify, exploit, subordinate, elevate, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (cites Goldratt) | formalized |
| **Constraint Trichotomy** | Three Constraint types: WF, WP, and WE. ≠ risk classification, ≠ Problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | Accounting based on Throughput: T/I/OE. ≠ financial accounting, ≠ management accounting | U.Method | (cites Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the System. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolving a Conflict by examining Hidden Assumptions. ≠ mediation, ≠ compromise | U.Method | (cites Goldratt) | formalized |
| **Negative Branch Reservation** | Checking a proposed solution for negative consequences. ≠ FMEA, ≠ risk analysis | U.Method | (cites Goldratt) | formalized |
| **Hidden Assumption** | Belief that links opposing positions and underlies a Conflict. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale Independence** | Applicability of the Systems Approach regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-Anthropomorphism** | Describing Systems without treating people as the default model. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems Approach 1.0 / 2.0 / 3.0** | Generations of the Systems Approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | Biological System of a Creator. Its physical carrier is the body, including the brain. Its functions include perception, movement, metabolism, and physical strength. Basic Needs such as sleep and nutrition are conditions for functioning, not parts of its composition. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | Analogy for a Creator as a System: Pilot + Machine, with Mastery as part of the Pilot. ≠ metaphor, ≠ actual racing car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Point of focus for development that limits a System's Progress. ≠ Problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction a Creator takes over time from their current State toward a target State. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of Civilization** | Direction of Technoevolution as the Context for an individual Trajectory. ≠ Progress, ≠ trend | U.Episteme | docs | formalized |
| **Development Gate** | Transition point between Development Stages with a pass criterion. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints (TOC)** | Method for managing Systems by focusing on the Bottleneck. ≠ Optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality Spectrum** | Range from Fast Thinking (S1) to Slow Thinking (S2). ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal Balance** | Stable Characteristic of how well the four basic aspects of Personality fit together. ≠ success, ≠ Happiness | U.Characteristic | docs | formalized |
| **Systems-Based Self-Development Project** | Temporary activity to develop yourself as a System. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage Window** | Period when a person can master a Stage. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values Map** | Artifact that visualizes the Creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role Map** | Artifact that visualizes a Creator's current and target Roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that sets the SoTA and direction of a field. ≠ aristocracy, ≠ ruling establishment | U.Kind | docs | formalized |
| **Self-Development Dashboard** | Artifact for Monitoring the Three Planes and Personal Balance. ≠ report, ≠ journal | U.Work | docs | formalized |
| **Balance Assessment** | Method for assessing the Three Planes and Personality Characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream Blockage** | Disruption in the movement of Work Products, information, or Energy. ≠ Problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology Integration** | Ability to use technology effectively as an extension of yourself. ≠ digital literacy, ≠ being a technology enthusiast | U.Characteristic | docs | formalized |
| **Value** | Invariant of behavior that a person chooses based on their Worldview. Synonym: Value as Principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired States. ≠ shortcoming, ≠ Problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active Leisure** | Recovery through deliberate action. Synonym: Active Recovery. ≠ Passive Rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator Role that treats learning Methods and adopting a culture as a starting position. ≠ student, ≠ novice | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator Role that turns uncertainty into a task through thinking. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator Role that produces a Work Product by applying a Method. ≠ specialist, ≠ Master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator Role that extends the Knowledge Boundary and advances SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator Role that transfers culture and replicates a System. ≠ teacher, ≠ Mentor Coach | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future State of a System. ≠ Intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | An Opportunity that meets preparedness. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Pleasure as Fuel** | Principle: recover through enjoyment rather than duty. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow Hose of Mastery** | Metaphor: one Method that a person has not mastered limits their Progress. ≠ weakness, ≠ Problem | U.Method | docs | formalized |
| **Arm's-Reach Limit** | Metaphor: what a person can reach without changing the System. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding Levels (0–4)** | Scale of depth of Understanding, from familiarity to physical embodiment. ≠ Bloom's Taxonomy, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic Signal** | Observable sign of a System State that requires attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stuck State** | Lack of Progress despite effort. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development Signals** | Observable signs of movement along a Development Trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | State in which the proportions between planes or Characteristics are out of balance. ≠ crisis, ≠ Problem | U.State | docs | formalized |
| **Composure** | Ability to maintain focus and keep Context in view during the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | Low-free-energy State in which a person's model of the world matches reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free Energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between current and desired States that drives movement. ≠ Problem, ≠ Conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | In the Race Car analogy, the part of the Creator that thinks and makes decisions. ≠ Personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater Metaphor** | Analogy for Role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ Job Position** | Distinction: a Role is a function in an activity; a Job Position is a place in an organization. ≠ synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | Point at which to assess Progress along the Trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of Attention Loss** | Classification: distraction, switching, drift, and attentional capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline Stage** | One of the four Phases of the Creative Pipeline. ≠ milestone, ≠ Step | U.Kind | docs | formalized |
| **Execution Environment** | Context in which a System applies a Method: tools, agents, and conditions. ≠ surroundings, ≠ Platform | U.System | docs | formalized |
| **Pilot Blind Spots** | Areas in which a Creator does not recognize their Constraints. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five Roles available at the same time: Learner, Intellectual, Professional, Researcher, and Educator. The share of attention each Role receives changes. ≠ sequence, ≠ career, ≠ Development Trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path of expanding Personal Caliber: integration into Society and career orientation → professional activity → organizational Change → changing the world. ≠ Creator Role Trajectory Model, ≠ Qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System Replication** | Transferring culture and Methods to another agent. ≠ instruction, ≠ copying | U.Method | docs | formalized |
| **Social Stratification** | Differentiation between Creators and Consumers in the Context of Technoevolution. ≠ inequality, ≠ classes | U.Episteme | docs | formalized |
| **Five Roles** | Classification of Creator Roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Role Hygiene** | Method for protecting mental well-being when switching between Roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest attainment in a Method: automatic, adaptive, and transferable. ≠ information, ≠ Experience. ⚠️ Two meanings: (1) degree of attainment, see “Mastery Level”; (2) Role of a part, see “Mastery::Role” (FPF R9, A.2). Distinguish them when modelling | U.Capability | docs, R9:43 | formalized |
| **Passive Rest** | Recovery through quiet and the absence of exertion. ≠ Active Leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red Zone** | State of critical Imbalance that requires immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | In the Race Car analogy, the instrumental part of the Creator: Exobody + Exocortex + AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other Roles. ≠ Personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the results of an action that informs adjustments. ≠ Assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Civilizational Antifragility** | Ability of Society to grow stronger in response to disturbances. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge Boundary** | Line between what a field knows and does not know. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information Hygiene** | Method for protecting attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Worldview Phase Assessment** | Method for identifying the current Phase of the Worldview Arc. ≠ test, ≠ self-analysis | U.Method | PD.FORM.080 | formalized |
| **Concept Grounding** | Connecting an abstract concept to concrete Experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career Orientation** | Method for choosing Roles and a Trajectory based on Dissatisfaction. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive Attention Hour** | Maximum duration of focused work without a drop in quality. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **Single-Focus Rule** | Method: keep one area of focus active at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition Plan** | Artifact that describes the Steps from the current Stage to the next. ≠ action plan, ≠ Roadmap | U.WorkPlan | docs | formalized |
| **Culture Transfer** | Method for replicating Practices and a Worldview in another agent. ≠ instruction, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline Audit** | Method for assessing every Stage of the Creative Pipeline. ≠ check, ≠ Review | U.Method | docs | formalized |
| **Role Selection** | Method for determining which Role to prioritize in the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition Criterion** | Testable condition for passing a Development Gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role–Performer Separation** | Distinction: the Role is a function, and the Role Performer is a person. ≠ Personality, ≠ Job Position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | Distinction: a Problem is uncertain; a task specifies an action. ≠ synonyms | U.Episteme | docs | formalized |
| **Problem** | Uncertainty: an unstructured situation in which you do not know what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | A structured situation with Acceptance Criteria. You know what to do but have not done it yet. ≠ Problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **System Analysis** | Method for turning a Problem into a task through four questions: why, what, how, and when. ≠ analysis in general, ≠ diagnosis | U.Method | docs 1-4 §1.05 | formalized |
| **System Analysis of the Self** | Applying the four questions to the Self as a System: why (goal), what (composition), how (processes), and when (rhythms). ≠ self-analysis, ≠ diagnosis | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Activity that a Role and a Method define. It flows from input through transformation to output. ≠ task, ≠ Project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work Management** | Coordinating a Work Stream with attention to the Bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material Object ≠ Description** | Distinction in 4D Ontology: the object exists in time, while a description is a mental Model. ≠ map–territory Distinction | U.Episteme | docs | formalized |
| **Activity ≠ Product** | Distinction: activity is a Process, and the Product is its result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ Information** | Distinction: Mastery is the ability to do something, while information tells you about it. ≠ Competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a Tool** | Claim: thinking is a Method for working with information, not a property. ≠ ability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = Modelling** | Claim: all thinking involves building and manipulating Models. ≠ imagination, ≠ analysis | U.Episteme | docs | formalized |
| **Method as Runtime** | Metaphor: a Method is a program that the Organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory Project** | Temporary activity to design a personal Trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the Ground** | Method for creating conditions for Luck: Skills, Environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning Uncertainty into a Task** | Intellectual's Method for turning a Problem into a concrete action. ≠ analysis, ≠ diagnosis | U.Method | docs | formalized |
| **Role Object** | Object of activity around which a Role forms. ≠ goal, ≠ Product | U.Episteme | docs | formalized |
| **Race Car Feedback** | Method for assessing the State of the Creator's System using external signals. ≠ Reflection, ≠ Assessment | U.Method | docs | formalized |
| **Attention Scales** | Classification: focus, frame, Context, System, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **SoTA Worship** | State of reverence for the leading edge of a field. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tooling Perimeter** | Set of tools that a Creator uses. ≠ collection, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction Map** | Artifact that visualizes all sources of Dissatisfaction and their Priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering Approach** | Method that combines Systems Thinking, modelling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model Dependence on Its Builder** | Principle: a Model reflects its builder's Worldview, not the object itself. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor Question "Description of What?"** | Method for establishing what a concept means by asking “Description of what?” ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of Stages and the Quadrant** | Principle: Development Stage and Competency Quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as Machine Code** | Metaphor: Worldview determines which thinking operations are available. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: you run your Worldview through action rather than storing it in Memory. ≠ Knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Personality Machine Code** | Deep beliefs that govern perception: Distinctions that operate before conscious awareness. ≠ Worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four Forms of Text** | Classification of text stages: note → Draft → Seed → post. Each form has its own readiness criterion and does not require the previous form's quality standard. ≠ list of document kinds, ≠ Mastery Levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning Method that assigns tasks to fixed time blocks in a calendar. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic Time Accounting** | Tools such as WakaTime track time without manual entry and provide objective data on activity. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror Agent** | Environment Agent that reflects the Pilot's State without judgment and helps them notice Drift. ≠ critic, ≠ Mentor Coach | U.RoleAssignment | docs 1-2 §7 | forming |
| **Brake Agent** | Environment Agent that reduces the intensity or frequency of contact and requires boundary management. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier Agent** | Environment Agent that supports regular, in-depth Practice through questions and Feedback. ≠ Mentor, ≠ controller | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve in a plan, usually 20%, that prevents unexpected events from derailing it. ≠ spare day, ≠ reserve of tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible Thinking** | Turning thinking into material Artifacts, such as notes and Drafts, that others can check and share. ≠ thinking only in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice Note** | Audio recording of a thought as it arises, for later Transcription and Integration into the pipeline. ≠ ordinary audio recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Gateway to Methods** | Minimum set of Practices (the Six Elements of Learner Culture) that a person needs to learn any Method. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. See “Learner Culture” / “Gateway to Complexity,” PD.FORM.147 | deprecated |
| **Leisure Log** | Pack Artifact that records the type and duration of Leisure, enjoyment, and State. ≠ journal, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a Strategy or Method that result from an Iteration. ≠ Change, ≠ Improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a Strategy or Method that include a check of the result. ≠ attempt, ≠ repetition alone | U.Method | docs 1-2 §8 | forming |
| **Iterations and Increments** | Development principle: combine the smallest repeatable Steps into a pipeline for sustained growth. ≠ Planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapting a plan based on the difference between plan and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman Criterion** | If you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly Audit** | Monthly check of the Method System to prevent Drift. ≠ emergency check, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-Leisure** | Brief recovery during the day (5–15 min) to sustain the work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions Aloud** | Saying a Microdecision aloud (“I will do X”) to reduce resistance and initiate action. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimum System** | Basic set of Methods for the current Development Stage. It prevents premature complexity. ≠ basic Skill set, ≠ starter pack | U.System | docs 1-2 §10 | forming |
| **Thinking Aloud** | Using speech to clarify your own thoughts without filtering them for an audience. ≠ Discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signals of a gap between current and desired States that give a person energy to act. ≠ shortcoming, ≠ Problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Speaking to others to reach agreement, adapting what you say to the audience. ≠ Thinking Aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Verbalizing a Decision** | Saying a Microdecision aloud before recording it to test for resistance and clarify it. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Surroundings** | Agents, conditions, and tools that influence a Creator through patterns of interaction. ≠ social circle, ≠ Environment | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive State without exertion or deliberate activity. ≠ Leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision Pipeline** | Sequence of Steps: input (decision) → Process (action) → output (capture) → Feedback (check). ≠ Process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction Reframing** | Changing the Context of interaction with a Brake Agent by changing the subject or format, or by limiting the time. ≠ Conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context Switching** | Moving between Roles or activities. It incurs a cognitive cost, and a ritual helps manage it. ≠ Multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as Capture** | Recording an already formed thought, unlike Thinking in Writing, where the thought forms as you write. ≠ Draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Strategy broken down into specific Steps over time: what to do and when. ≠ Strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan vs. Actual** | Comparing planned and actual results to make Adjustments. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time Stream** | Directing time through Protected Slots and a Time Budget instead of spending it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery Protocol** | Procedure you prepare in advance for when your State drops below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of linking any abstract Description to a concrete physical situation. Ask: “What does this look like in the physical world?” ≠ abstract Systems Thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberperson** | Agent that consists of a biological body and an Exobody. For development tasks, use the operational Projection “biological body ↔ IWE,” with IWE as a Subsystem of the Exobody. ≠ digital twin, ≠ Avatar | U.System | PD.FORM.131 | forming |
| **Material Object** | Object that exists in physical space-time and that you can point to. ≠ Description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking: identify the concrete Material Object behind any Description | U.Method | PD.METHOD.035 | forming |
| **State Scale** | Measurable 0–5 axis for self-assessing a Creator's State | U.Characteristic | PD.METHOD.022 | forming |
| **Culture Audit** | Assessment of the current State of the Six Elements of Learner Culture. It identifies gaps in the infrastructure that supports that culture | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Checking the Hygiene Minimum (PD.METHOD.020) provides the weekly baseline check | deprecated |
| **Work Products as Traces of Thinking** | Material Artifacts that capture the thinking Process and make it visible and verifiable. ≠ final Product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a Thinking Tool** | Using speech to engage cognitive mechanisms that differ from writing: linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking Notes to SoTA** | Connecting Learning Notes to current Knowledge in the Domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **Method System** | Stable combination of Methods that forms a Personal Development Style. A gap in one Method blocks the whole System. ≠ Skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Cross-Modal Audio and Text Search** | Finding a thought in a Pack regardless of whether you capture it in audio or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Converting a Voice Note to text so it can enter the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery Tracking** | Regularly recording Leisure and State data to manage recovery. ≠ self-observation, ≠ Time Accounting | U.Method | docs 1-2 §6 | forming |
| **Work Formulation** | Turning an idea into concrete work by naming it, setting a readiness criterion, and setting a deadline (WP Gate). ≠ task assignment, ≠ Planning | U.Method | docs 1-2 §4 | forming |
| **Focus Cycle** | Specific focused work interval with a clear beginning, middle, end, and break. ≠ slot, ≠ interval alone | U.Method | docs 1-2 §2 | forming |
| **Draft as a Trace** | Intermediate thinking Artifact. It is ready when you can answer “Do I understand what I think?” ≠ Product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for Thinking** | Reading with pauses, capture, and connections to turn what you read into a structure of Knowledge. ≠ Reading for Information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels two Streams: Work Products and internal information. Leisure replenishes Energy, and work consumes it. ≠ Stream, ≠ Strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | Boundary within which the Pilot fully controls IWE data and Processes. ≠ scope, ≠ Role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | BYOB principle for owning IWE Infrastructure: data and Processes remain portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | Infrastructure that carries IWE: devices, Repositories, Packs, Backups, and a development Environment. ≠ IWE (the Environment), ≠ equipment without Processes | U.System | DP.IWE.010 | formalized |
| **Pilot security culture** | System of Practices that a Pilot uses to protect IWE data and Processes from loss and threats. ≠ paranoia, ≠ IT Audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transforming data into a form that someone cannot read without the key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double Check** | Method for verifying a Decision using two checks. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life Strategy** | Development plan that covers all Roles and directions over at least five years. ≠ goal, ≠ Project plan | U.Kind | docs 1-1 | forming |
| **Stuck at a Stage** | State in which a Creator does not advance to the next Learner Stage even when the conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Six measurable Characteristics of a Cyberperson, such as Agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive Leisure** | Consumption without recovery, such as scrolling or watching shows without Reflection. ≠ Active Leisure, ≠ Rest | U.Method | docs 1-1 | forming |
| **Five Roles of the Machine** | Functional Roles of IWE: storage, processing, Planning, communication, and Amplification. ≠ tools, ≠ software functions | U.Kind | docs 1-1 | forming |
| **State of the Art (SoTA)** | Leading edge of Knowledge and Practices in a specific field. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery Pillar** | One of the main elements of a recovery System: sleep, movement, nutrition, or Leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Superobjective** | Ultimate personal aim that gives meaning to all other tasks. ≠ corporate mission, ≠ Goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal Profile** | Description of the desired State in six directions over a 5–10 year horizon. ≠ résumé, ≠ target image | U.Kind | docs 1-1 | forming |
| **Worldview Phase** | One of five positions on the Worldview Arc: “I do not see why” / “I can change” / “I am a System” / “My Environment influences me” / “The world is a System, and I act within it.” ≠ learning stage, ≠ mood | U.State | docs 1-1 | forming |
| **Personality Characteristic** | Measurable parameter of Personality as a System, such as Systems Awareness, Systematicity, Agency, or Personal Caliber. ≠ personality trait, ≠ Competency | U.Characteristic | docs 1-1 | forming |
| **Defense in Depth** | System that protects against Drift using several independent mechanisms at once. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically recording elements of the Surroundings and classifying them by type of influence. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Conditions of interaction that determine an Environment Agent's effect. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small, iterative Steps instead of large leaps. ≠ tasks, ≠ goals | U.Method | docs 1-2 §8 | forming |
| **Influence Minimization** | Managing contact boundaries with a Brake Agent to preserve the effectiveness of Methods. ≠ avoidance, ≠ Conflict | U.Method | docs 1-2 §7 | forming |
| **Method Set** | List of Methods without regard for their relations. ≠ System, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative Feedback** | Influence that weakens the effect of Methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive Feedback** | Influence that strengthens the effect of Methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Recognizing your State and actions through an external mirror. ≠ self-analysis, ≠ deliberation | U.Method | docs 1-2 §7 | forming |
| **Focus Rotation** | Moving to the next Constraint after mastering the current Bottleneck Method. ≠ Multitasking, ≠ switching alone | U.Method | docs 1-2 §10 | forming |
| **System of Influences** | Pattern of interactions that strengthens or weakens a Creator's Methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | Status of a claim relative to current knowledge, plus a criterion for revisiting it. ≠ literature review, ≠ trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence Transformation** | An agent moves from one functional type to another when the Context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | Supporting regular, in-depth Practice through external influence. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological Integrity Checklist** | Check of alignment between the Pack, Methods, and the Pilot's Practice. ≠ Audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method Bottleneck** | Specific Method that limits Progress in mastering a Discipline. ≠ weakness, ≠ Skill | U.Method | docs 1-2 | forming |
| **Semmelweis Effect** | Rejecting new data because it contradicts established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time management Method: 25 minutes of work followed by a five-minute pause. ≠ Time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline Stages** | Sequence of Phases that turn Knowledge into a Work Product. ≠ plan, ≠ Project stages | U.Kind | docs 1-2 | forming |
| **Delayed Recall** | Check that involves retelling material after one or two days without referring to the source. Synonym: Echo Test. ≠ summary notes, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Writing without editing to unblock thinking. ≠ Draft, ≠ journal | U.Method | docs 1-2 | forming |
| **IWE as a Thinking Environment** | IWE function: create conditions for high-quality thinking, including quiet, Context, and agents. ≠ tool, ≠ storage | U.System | docs 1-2 | forming |
| **Checking Understanding through Speech** | Explain something aloud to find gaps in Understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-Righting Toy** | Metaphor for resilience: the System returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE function: visualize environmental influences so the Pilot can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE as a Strategic Assistant** | IWE function: support strategic thinking through agents and Protocols. ≠ task scheduler, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a Planning System** | IWE function: combine Planning Cascades and directions into one Planning System. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Being Stuck as a Diagnostic Signal** | Treat a lack of Progress as a signal to find the Bottleneck, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that influence the quality of thinking and decision-making. ≠ conditions alone, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of Influences** | Set of external factors in the Environment that shape behavior and thinking. ≠ social pressure, ≠ Feedback | U.System | docs 1-2 | forming |
| **Positive Feedback** | Signal from the Environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative Feedback** | Signal from the Environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | Effect of a supportive Environment that multiplies the result. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence Minimization** | Reducing the impact of harmful factors in the Environment. ≠ isolation, ≠ ignoring | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately examining Experience to draw lessons. ≠ self-criticism, ≠ journaling | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic Audit of Methods, habits, and Resources. ≠ Planning, ≠ stocktaking alone | U.Method | docs 1-2 | forming |
| **Influence Transformation** | Turning a neutral factor in the Environment into something that amplifies development. ≠ neutralization, ≠ changing the Environment | U.Method | docs 1-2 | forming |
| **Method Set** | Personal combination of nine Self-Development Methods selected to fit a style. ≠ list of Practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus Rotation** | Switching between development directions in sequence to prevent Imbalance. ≠ Multitasking, ≠ Planning | U.Method | docs 1-2 | forming |
| **Drift Prevention** | Regular checks of a System to keep it aligned with the chosen style. ≠ Audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE Method Amplification Table** | Matrix of Methods × ways IWE amplifies them, such as agents, Templates, and rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological Integrity Checklist** | Checks for consistency between concepts and Methods in a Pack. ≠ code Validation, ≠ Review | U.Kind | docs 1-2 | forming |
| **Reading for Information** | Reading for facts and navigation without deep learning. ≠ slow reading, ≠ instruction | U.Method | docs 1-2 | forming |
| **Question Rule** | Active reading Method: stop and ask a question about what you read. ≠ note-taking, ≠ annotation | U.Method | docs 1-2 | forming |
| **Macro-Leisure** | Recovery through extended time away from work, at least half a day. ≠ vacation, ≠ days off by default | U.Method | docs 1-2 | forming |
| **Meso-Leisure** | Recovery through regular activities of one to three hours outside the work Context. ≠ break, ≠ hobby that feels like work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: Two Wings of Flight** | Metaphor: Planning (tactics) and Strategizing (direction) belong together. ≠ Planning = Strategizing | U.Episteme | docs 1-2 | forming |
| **Domain** | Area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Architecture decision that records the Context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent Role that helps people navigate a complex Knowledge space. ≠ map, ≠ Planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent Role that adapts tools and Methods to the user's Context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent Role that identifies a System's State and its Bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol through which an agent interacts with external tools using a standardized Interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP Server** | Software Module that gives an agent access to an external resource over MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Method for separating agent Contexts to prevent them from contaminating one another. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context Contamination** | Unwanted transfer of Context from one task to another that distorts decisions. ≠ fatigue, ≠ Conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer-review** | Method for checking a result through an independent agent with isolated Context. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Ability to trace a Decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Mode of performing habitual actions without conscious control. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External Infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: a minimal action–result–Closing cycle. ≠ task, ≠ Process | U.Method | docs 1-3 §5.01 | formalized |
| **Open Loop** | An ORZ starts but does not reach a result or Closing. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work Product of weekly Planning: allocates 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Method for immediately recording a thought or observation without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary that causes irreducible confusion if crossed. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Regular Audit and Adjustment of a System. ≠ repair, ≠ one-off check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Working on multiple tasks as if they were simultaneous, with a loss of efficiency on each. ≠ Parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work Product that a person or agent carries from a previous Session to continue working on it. ≠ Backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate Result** | Artifact that records the State of an unfinished ORZ so work can resume. ≠ Draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that determines how many ORZ cycles an agent can run in parallel without a loss of quality. ≠ Skill, ≠ Characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical Time** | Irreversible resource of 168 hours per week that cannot go bankrupt. ≠ attention, ≠ Energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of greatest efficiency under given resource Constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget Exhausted** | State in which further Time Investment in the current ORZ does not pay off. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-Threshold State** | Mode in which the quality of an agent's decisions drops to a critical level. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Running several ORZ cycles at once while preserving quality by keeping their Contexts separate. ≠ Multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context Switching** | Cost of moving between different task Contexts. ≠ break, ≠ change of activity alone | U.Episteme | docs 1-3 §6.06 | formalized |
| **Anti-pattern** | Common solution that seems right but produces predictable Problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive Crash** | Sudden drop in Thinking Quality due to overload or depleted Resources. ≠ error, ≠ malfunction | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Operational work unit with fixed timing and strict boundaries that does not allow interruption. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth nature of IWE: a mode for generating new Knowledge and Products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second nature of IWE: a mode for coordination, Planning, and control. ≠ Creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **M2-to-M5 Transition** | Shifting focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formalized sequence of Steps that produces a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol Testing** | Method for checking that a Protocol works on real data before adoption. ≠ debugging, ≠ Review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP Design** | Designing the Interface through which an agent interacts with external tools over MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call Parameters** | Arguments that a caller passes to an MCP Server to specify the request. ≠ Configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error Handling** | Responding to failures in an agent ecosystem without losing Context or integrity. ≠ ignoring failures | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematic check that the actual State matches the declared State. ≠ control, ≠ Review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift Control** | Method for early detection of deviations from a System's target State. ≠ Monitoring, ≠ alert | U.Method | docs 1-3 §7.05 | formalized |
| **IWE Evolution** | Gradual development of a Creator's Infrastructure through controlled Changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that remains true through any Change to the System. ≠ rule, ≠ Constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberate transformation of a System element that preserves Invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that defines a Development Trajectory through Stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Classification unit for a level of preparation in a development System. ≠ Assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: model of agent behavior in terms of discrete States and Transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change in an agent's State when the conditions for a Transition in the FSM hold. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an Epistemic Graph that represents a concept or statement. ≠ thesis, ≠ fact | U.Kind | docs 1-3 §9.03 | formalized |
| **Edge** | Link between Vertices of an Epistemic Graph that records a dependency. ≠ reference | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records a choice among alternatives and its rationale. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution Economy** | Approach that assesses an agent's contribution based on measurable results rather than time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period for verifying a contribution before recognizing the result and awarding “shares” in the System. ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Method for sending a request to several agents in parallel to collect alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediate agent that routes requests between a user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Method for directing a request to the most suitable agent or tool in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual Boundary** | Line that thinking draws between two concepts, rather than a boundary that exists in nature. Crossing it causes irreducible confusion. ≠ System Boundary, ≠ Interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of Knowledge about how to act in a field: principles, theory, and foundations. ≠ Method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capability, such as a Template, Script, checklist, or program. ≠ Method, ≠ Discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems Approach 1.0** | Classical paradigm: a System is a physical-world object that exists independently of an observer. ≠ Model, ≠ Description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems Approach 2.0** | Stakeholder-centered paradigm: a Stakeholder's interest defines the System. ≠ Model, ≠ Description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems Approach 3.0** | Scale-independent, non-anthropomorphic paradigm: principles apply across scales, and Systems do not resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | Property of a System that makes it more than the sum of its parts. Removing or changing a part changes the whole in unpredictable ways. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | Hierarchical organization in which every System is both a Supersystem for its parts and a Subsystem of a larger System. ≠ hierarchy alone, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal Development Environment** | Creation System around a Creator: space, tools, rituals, and relationships that together support growth. ≠ Surroundings, ≠ Infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-Development** | Changing the structure of the Self as a System by transforming Personality, Mastery, or Environment rather than accumulating elements. ≠ self-education, ≠ Skill building | U.Process | docs 1-4 §9.06 | formalized |
| **Three Streams** | Model of personal life as three interconnected Streams: Work Products, information, and Energy. A blockage in one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | System that sets or accepts goals, plans and performs actions, and draws on Resources. Examples include a person, AI agent, team, and organization. Agency is the assignment of an agent Role to a System, not a separate type. ≠ Role, ≠ Tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Principle for resolving contradictions: if a Pack and a derivative (DS) disagree, the Pack is authoritative, and the derivative needs an update. Synonym: Source-of-Truth | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework, the core of the FPF library: Methods for solving complex tasks, expanding capabilities, and developing further, presented as Patterns. In the IWE source hierarchy it sits above SPF and Packs. ≠ principles for a single Domain (a Pack holds those) | U.Episteme | FPF (Readme); Pack → SPF → FPF source chain (Pack CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the current State of the Machine (Packs, agents, and automation) and the Pilot's Intent. Drift is inevitable because Context changes faster than the Pack. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Intent** | Direction the Pilot sets for the Machine: which Methods to use, standards to follow, and goals to pursue. ≠ Drift (which occurs when Intent stays the same but the Machine changes out of alignment) | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge Base** | Store that archives information but does not transform it during work. ≠ IWE, ≠ Pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological Integrity** | Pack State in which every concept has one definition and one location. Homonyms carry explicit qualifiers, SoT resolves contradictions between sections, every concept has a path to FPF, and the Pack contains no duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Stage Assessor** | Role that computes the Pilot's Stage from events such as commits, completed tasks, logged time, and Pack updates. It calculates behavioral Characteristics without interpreting them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a Note Repository** | Using a Pack Repository to store structured Learning Notes. Place notes in directories and link them to Methods, forms, and the SoTA section. ≠ note archive in an app | U.Method | docs 1-2 §3.07 | formalized |
| **Felt Frictions** | Signals of a gap between current and expected System States, such as frustration, irritation, or fatigue. They are the emotional form of Dissatisfaction. ≠ Problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction→Intention Cycle** | Motivational Subsystem of thinking Mastery. Seven stages run from recording the current State and comparing it with the desired State to checking the action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Lifecycle** | Evolution of a System over time: its sequence of States from inception to disappearance. Lifecycle 1.0 uses a waterfall of linear Phases. Lifecycle 2.0 uses a spiral of feedback cycles. ≠ Project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Change to the structure of the Self as a System: a new program, Roles, boundaries, and Flows. A qualitative leap rather than quantitative growth. ≠ Improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a System** | Person viewed as a System with Subsystems. Each level has its own function, boundary, and connections to other levels. ≠ Personality | U.System | docs 1-4 §6.06 | formalized |
| **Four Description Types** | Classification of System Descriptions by the questions they answer: functional (What does it do?), modular (What is it made of?), spatial (Where is it?), and cost (How much does it cost?). ≠ four kinds of System | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy vs. Resource** | Distinction between Constraints: rules, procedures, or beliefs create a policy Constraint; a shortage of time, people, or money creates a resource Constraint. ≠ “not enough Resources” as a default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict Resolution** | Theory of Constraints (TOC) Method: identify a Hidden Assumption that both sides share to find a solution that satisfies both without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent Model** | Formalization of an agent through functional Decomposition on two axes (biological/external × physical/mental functions) and modular Decomposition (biological body + Exobody). ≠ Role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map (3×2 matrix + base + horizon) that integrates Pack Formalizations to describe how a Creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **Body Support States** | Five States of bodily support: standing, balancing, developing a fall, braking, and landing. Each has background reactions. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relations Between Kinds

| Subject | Relation | Object | Example |
|---------|-----------|--------|--------|
| Method (M) | produces → | Work Product (WP) | PD.METHOD.001 → PD.WP.001 |
| Failure Mode (FAIL) | violates ← | Method (M) | PD.FAIL.001 ← PD.METHOD.001 |
| Characteristic (CHR) | describes → | Role (ROLE) | PD.CHR.001 → PD.ROLE.001 |
| State (STATE) | depends on ← | Characteristic (CHR) | PD.STATE.001 ← PD.CHR.001 |
| Formalization (FORM) | structures → | Role (ROLE) | PD.FORM.001 → PD.ROLE.001 |
| Architecture (ARCH) | contains → | Role (ROLE) | PD.ARCH.001 → PD.ROLE.* |
| Architecture (ARCH) | contains → | Characteristic (CHR) | PD.ARCH.001 → PD.CHR.001 |

---

## 4. Type Hierarchy

```text
Creator (PD.ARCH.001) — object of description
├── Characteristics (CHR) — stable attributes
│   ├── Agency
│   ├── Personal Scope
│   └── Composure
├── States (STATE) — temporary modes
├── Roles (ROLE) — positions in activity
│   ├── Learner (PD.ROLE.001)
│   ├── Intellectual (PD.ROLE.002)
│   ├── Professional (PD.ROLE.003)
│   ├── Researcher (PD.ROLE.004)
│   └── Educator (PD.ROLE.005)
└── Formalizations (FORM) — structures for description
    ├── Development Programs (PD.FORM.001)
    ├── Development Directions (PD.FORM.002)
    ├── Learner Stages (PD.FORM.003)
    └── Cognitive Layers (PD.FORM.004)
```

---

## 5. Cross-Pack Relations

| Concept in This Pack | Related Pack | Concept in the Related Pack |
|--------------------|---------------|-------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — Platform indicators |
| Creator Characteristic | DP (Digital Platform) | DP.CONCEPT.001 — indicators synchronize the digital twin |
| Role in Activity | ECO (Ecosystem) | ECO.* — Roles in the ecosystem Context |
| Development Path | ECO (Ecosystem) | Path through ecosystem Components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author decided to update “Three Streams” and “Managing Three Streams” to reflect two Streams with Energy as a Resource and to adopt the new name for PD.METHOD.023. The pack author also decided to classify “Gateway to Complexity” as a description (U.Episteme, forming); deprecate “Learner Lifestyle,” “Learner Culture Audit,” “Gateway to Methods,” and “Culture Audit”; and merge “Six Outcomes of the Personal Development Program” with “Hygiene Minimum of Development” (description, PD.FORM.001 §3). The wording awaits the pack author's confirmation.

> On 16 December 2026, the Pack added “Four Bases for Action” from the withdrawn PD.METHOD.066. Keep the wording from that entry, including the full phrase “wherever it ends up, it ends up.” The final Distinction in the entry is a paraphrase. Do not release the entry to the Method Library until someone checks the recording. The wording awaits the pack author's confirmation.

