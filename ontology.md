# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of kinds, key concepts, and relationships for the PD pack.
> Each concept maps to a parent concept in the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Kinds

> This pack uses both base kinds from SPF and extended kinds defined in the pack.
> The **required “FPF concept” column** gives the parent concept from the base SPF ontology.

### 1.1. Base kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|------|------|-------------|------------|--------------------|
| `M` | Method | U.Method | Description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work product | U.Work + U.Episteme | Observable result of applying a method. It exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure mode | — (SPF-specific) | Typical misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary. Crossing it creates confusion that cannot be resolved | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Structure for navigating relationships between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable axis for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA annotation | — (SPF-specific) | A claim's current standing and the criterion for revisiting it | ≠ literature review |

### 1.2. Extended kinds (defined in this pack)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|------|------|-------------|------------|--------------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architectural description of the creator model, including its layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function a creator performs in a given context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode in which a creator functions | ≠ characteristic (stable), ≠ learning stage |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, direction, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Classification unit for a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain glossary

> Key domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The **required “Parent concept (SPF)” column** shows which universal concept in the base SPF ontology each domain term maps to.

| Term | Definition | Parent concept (SPF) | Related to | Status |
|------|------------|----------------------|------------|--------|
| **Creator** | Object of description with measurable characteristics such as agency and personal scale. An engineering object, not a specific person | U.System | PD.ARCH.001 | formalized |
| **Creator characteristic** | Stable, measurable attribute of a creator, such as agency, personal scale, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode in which a creator functions, determined by the current set of characteristics | U.Flow | PD.STATE.001 | formalized |
| **Role in activity** | Functional position a creator occupies, such as agent, analyst, mentor, or architect. One person can perform different roles | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | An agent's capability to achieve results reliably. Not information, a description, or a skill | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of knowledge: an automated sequence of actions. It is part of knowledge, not all of it | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's framework for interpreting the world: ontology, values, and methods. It lives in the agent, not in the repository | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for recording time spent to analyze how a person invests attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or calculated sign of a creator's state. It can be quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, directions, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time investment** | Directing time toward activity that yields a return: growth, knowledge, or a product. ≠ time waste (no return), ≠ Time Accounting (recording time) | U.Method | PD.METHOD.001 | formalized |
| **Time waste** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five classes of work** | Classification of activity into five categories: ongoing, temporary, important, current, and urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected slot** | A time block with a rule: if you cannot use it, skip it rather than reschedule it. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the week's 168 hours across activity categories. ≠ record of actual time, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work with a mandatory break. ≠ timer alone, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | A Pomodoro with a reward for completing it to reinforce motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | Trigger that starts a slot by naming the role, method, and work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool that automatically tracks time in a development environment. ≠ manual time accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed recall. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for information** | Reading quickly and in volume without pausing to think or take notes. ≠ slow reading, ≠ learning | U.Method | docs 1-2 §3 | formalized |
| **Educational note** | Artifact of slow reading that captures a thought through distinctions. ≠ quotation, ≠ summary notes | U.Work | docs 1-2 §3 | formalized |
| **Draft** | Intermediate form of Thinking in Writing, not intended for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause rule** | Stop after reading to reflect and capture a thought. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection rule** | Connect new knowledge to what you already know when you capture it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop moment** | Point at which you deliberately choose whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo test** | Retell material after one or two days to check what you have learned. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-language check** | Validate understanding by explaining the idea in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery that supports the creator as a system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active recovery** | Recovery through purposeful activity such as walking, sports, or creative work. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned leisure** | Recovery system with three levels: micro, meso, and macro. ≠ incidental rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of acting or carrying out an activity.<br>Example: front crawl and breaststroke are swimming methods. Instead of asking “How do you swim?” we ask “Which method do you use to swim?”<br>A professional knows the methods they use at work.<br>A method specifies how to act. A system in a role performs the work. Do not say “the method did X.”<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner culture** | Practices a learner adopts as norms to engage with SoTA: a protected slot, a weekly attention budget, rhythms for starting and stopping, recovery, and work products as traces of thinking. ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery degree** | Classification of how far a person has mastered a method: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::role** | Role of a part of the organism, brain, or exocortex that enables work according to a method. ≠ mastery degree, which describes quality rather than function. FPF allows mastery to be both a role and a characteristic. Distinguish them when modeling | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck method** | Focus on developing the one method that limits progress. ≠ Planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | Small iterative step instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → reflection → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Developing understanding by putting thoughts into text. ≠ recording a fully formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | Partly developed text between a draft and a published post. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final work product of Thinking in Writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Writing without holding back or censoring yourself to get past a block. ≠ draft, ≠ journal | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Transition from thinking to producing a work product with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Developing understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of understanding, the opposite of plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environment agent** | Functional role in a system of influences: amplifier, dampener, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Designing the environment of influences by choosing agents, conditions, and tools. ≠ adaptation, ≠ incidental surroundings | U.Method | PD.METHOD.007 | formalized |
| **Environment audit** | Inventory of how the environment influences the creator, organized by agent type. ≠ introspection, ≠ assessment of colleagues | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Artifact of an environment audit: a table of agents × types of influence. ≠ friends list, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Development direction chosen on the basis of values and dissatisfactions. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction of action derived from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing headquarters** | Operating system that carries out Strategizing (PD.METHOD.008) in IWE. It consists of a person who owns the decisions, a configured AI environment, and a physical workplace. A stable procedure brings them together to prepare, approve, and retain decisions about direction and plans. ≠ method (the method describes how; the headquarters implements it), ≠ strategizing session (an episode of its work), ≠ records (plans and minutes), ≠ strategist and planner roles (assignments within it), ≠ external services it calls | U.System | PD.METHOD.008 | forming |
| **Headquarters work between sessions** | The strategizing headquarters carries out the approved plan and prepares facts for the next session. It collects facts continuously, the person makes quick decisions within the plan, and preparations for Closing and Opening run overnight. The person changes direction, priorities, and strategy only in a session. ≠ strategizing session (a time-bounded episode in which the person can change the plan), ≠ ORZ tick (a single transition that is partly automated), ≠ plan (the description being executed) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Point that limits system progress and becomes the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work stream** | Movement of tasks through the creator's system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value stream** | Movement of meaning and results to a recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Breaking down a strategy into concrete steps scheduled over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | Assumption about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between planned and actual results that informs adjustments. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Planning cascade** | Hierarchy of plans from year to day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-priority rule** | Limit of three active priorities to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal self-development style** | A person's stable combination of methods. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development stage** | Classification of a creator's personal scale and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Quick pleasures** | Antipattern: trying to recover through an instant dopamine reward without making an investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 state scale** | Self-observation tool for measuring productive state. ≠ diagnosis of illness, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Self-righting protocol** | Recovery procedure for when your state drops below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive state** | Desired mode in which a creator functions, measured on a 0–5 scale. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview arc** | Five worldviews along the development path: “I do not see why” → “I can change” → “I am a system” → “My environment influences me” → “The world is a system, and I act within it.” ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 §3 | formalized |
| **Worldview arc phase** | One of five positions on the arc: the worldview through which a person interprets reality on that part of the path. ≠ learning stage, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | A project and method for building yourself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systemic worldview** | Strategy for seeing the world in terms of systems: objects, relationships, boundaries, and levels. ≠ systematicity, ≠ analytical thinking | U.Episteme | PD.FORM.136 | formalized |
| **Activity outlook** | Characteristic that describes the range of activities a person can see and consider. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 §6 | formalized |
| **Personal caliber** | Highest scale at which a system a person created operates. Five levels: individual → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ scope level (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of people with the agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Capability and willingness to initiate system-scale change and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four grounds for action** | Distinction about what guides a choice of action. The wording comes directly from the former PD.METHOD.066: “want to” means personal comfort and satisfaction; “can” means Brownian motion, “wherever it ends up, it ends up”; “need to” means aiming, making a project decision, and exercising Victorian discipline; “do out of habit” means culture, “one more thing people do on projects.” Source: A. Levenchuk's talk at the Community of Engineer-Managers laboratory on 7 May 2026. The distinction does not map to stages. Do not release it in the Method Library before checking the recording. ≠ method (there are no steps), ≠ motivation (this contrast is a paraphrase, not the author's wording) | U.Episteme | PD.FORM.087 §8b (formerly PD.METHOD.066, withdrawn) | forming |
| **Life mastery** | Set of methods for managing your life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person creates by resolving dissatisfactions or by being confident they will resolve them soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Great idea** | Far-reaching idea that sets a long-term direction for development. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means available to an agent for achieving goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | Systems model of a person as an agent: their desires, capabilities, and resources. ≠ person as a biological organism, ≠ functional role | U.System | PD.FORM.118 | forming |
| **Society** | System level at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (apparatus of government) | U.System | PD.FORM.119 | forming |
| **Humanity** | Highest system level: all humans as a species, connected by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | Direction an agent deliberately creates to guide action and connect personal experiences with creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | An agent's capability to correct a choice deliberately at a stop moment by considering more information. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Applying a method in real activity, receiving feedback, and developing a skill. ≠ theory, ≠ one-off action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberate transfer of worldview, including metamodels, principles, and values, from one generation to the next. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System that passes on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ living near one another | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people with shared interests and activities. It provides an environment for sharing knowledge and creating together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal knowledge management environment: IWE, packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 §1 | formalized |
| **Intelligence Stack** | Map of 16 transdisciplines used as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | Discipline that applies across all areas of knowledge. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking tool** | Method or model drawn from a transdiscipline that you can apply to any object to obtain a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a status)** | A claim's current standing and the criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | SPF-specific | formalized |
| **Dual gate** | Attestor (bh) and diagnostician (cp): two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 §5.2 | formalized |
| **Six elements of learner culture** | Classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ habit list, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. The practices for readiness are in PD.FORM.147, section 4 | deprecated |
| **Readiness for complexity** | Learner culture as a condition for mastering complex methods. Same concept as “learner culture.” ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence quadrant** | Four stages of mastery: unaware and unable → aware and unable → aware and able → unaware and able. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (citing Burch) | formalized |
| **Learner lifestyle** | Self-development as a norm, not a project. ≠ daily routine, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not define this concept, and the former method 021 was withdrawn | deprecated |
| **Development slot** | Fixed time block set aside for self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-regulation** | Skill of noticing your state before it drops below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Negative utility of work** | Explanation of procrastination in terms of gains versus costs. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner culture audit** | Assessment of the six elements on a 0–10 scale. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026 along with the six elements. Use Checking the Hygiene Minimum (PD.METHOD.020) for the weekly baseline check | deprecated |
| **Hygiene minimum** | Six outcomes of the Personal Development (LR) program: a development rhythm, acting as your own customer, balance and resources, getting unstuck, organization and noise reduction, and an exocortex and modeling. Check them with PD.METHOD.020. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six outcomes of the LR program** | Description of the six Personal Development program outcomes. Same concept as “hygiene minimum” above. Check them with PD.METHOD.020. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a principle** | Behavioral invariant, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching goal** | Long-term direction beyond what is attainable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's principle of optimism** | “Everything that is not forbidden by the laws of physics is possible.” ≠ positive thinking, ≠ technocracy | U.Episteme | (citing Deutsch) | formalized |
| **Fast thinking (S1)** | Intuitive, automatic, heuristic thinking. ≠ emotions, ≠ reflexes | U.Episteme | (citing Kahneman) | formalized |
| **Slow thinking (S2)** | Analytical, deliberate thinking that takes substantial resources. ≠ reflection, ≠ philosophy | U.Episteme | (citing Kahneman) | formalized |
| **Memetics** | Discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission, such as an idea, behavior, or style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technologies rather than genes. ≠ progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | Physical extension of a person, including clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (cyberpersonality) | formalized |
| **Six cybercharacteristics** | Classification: agency, intellectual development, stress resilience, resource capacity, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge compilation** | Incorporating knowledge into a worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car audit** | Assessment of the Race Car's components, the Pilot and the Machine, and the links between them. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Thinking resonance** | Sign of productivity: a state of full immersion in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Concept-guided attention** | Using concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three self-development planes** | Three distinct planes of self-development, each with its own object: biological (organism), personal (personality), and activity (mastery). The distinction is intentional. They are three ways to work on yourself, not parts of one system. ≠ body, spirit, and soul, ≠ three-level model | U.System | docs (cyberpersonality) | formalized |
| **Cybercharacteristic** | One of six measurable attributes of a cyberpersonality. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two streams and energy as a resource** | The two streams are work products and internal information (learning and memory tracks). Energy supports both streams, so check it first. Formerly “Three streams of personal life.” ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Once a week, check energy, find one bottleneck in either stream, set one rule, and count accepted results a week later. Formerly “Managing Three Creator Streams.” ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ neatness | U.Characteristic | docs 1-3 | formalized |
| **Systems awareness** | Capability to see systems and their structure. ≠ analytical thinking, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment: an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five natures of IWE** | Classification: Workshop, Iron Human, Avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ application features, ≠ five kinds of IWE architecture (ISO 42010). Order: work → life → learning | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First nature of IWE: the environment where daily work happens. It does not teach. It lets you work more precisely and quickly. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second nature of IWE: an augmenting suit. The pilot and IWE form a new system that greatly amplifies what the pilot already does. ≠ Avatar (connection to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third nature of IWE: a personal IWE acts as a node through which the pilot connects to something larger, such as community methodology, organizational knowledge, or shared work. ≠ Iron Human (amplification of the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth nature of IWE: an environment you raise. It does not come ready to use. The pilot's investment makes it grow, and it degrades without care. ≠ Iron Human (amplification), ≠ the Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth nature of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-nature model calls it “Mentor.” ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a domain: the boundary of its conceptual space. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses a pack's concepts without introducing its own domain concepts, such as a specific project, program, bot, or course. It sits at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as levels)** | Levels of principles: zeroth — ZP (Zeroth Principles); first — FPF (First Principles Framework); second — domain principles in a pack structured by SPF (Second Principles Framework); third — DS (Downstream System). Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 §1.1 | formalized |
| **Pack manifest** | Root document of a pack: its boundary, entities, and relationships. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack entity** | Kinds of pack entities: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 §3 | formalized |
| **Document family** | Group of documents of the same kind in a pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Reusable recipe for creating a work product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | Medium that carries knowledge and results from an action performed as part of work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an architectural decision, its context, and its consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assessment of an architectural decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (citing Anthropic) | formalized |
| **Agent type** | Classification: script versus agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ Onboarding, ≠ registration | U.Method | DP.M.008 §8 | formalized |
| **Agent perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context isolation** | Protection against context contamination between agents. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 §10 | formalized |
| **Exoskeleton mode** | AI augments the pilot rather than replacing them. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 §11, DP.D.046 | formalized |
| **Autopilot (antipattern)** | The LLM acts without the pilot's participation, the opposite of the exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Substitution** | Opposite of delegation: AI does the work and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive independence** | Test: “If I remove AI, do I still have the skill?” ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 §1 | formalized |
| **Attention architecture** | System for managing attention through roles, signals, and priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Stop control** | Pre-action gate: a check before taking action. ≠ pause, ≠ veto | U.Method | DP.M.008 §8 | formalized |
| **Pre-action gate** | Check of conditions before an action begins. ≠ checklist, ≠ trigger | U.Method | DP.M.008 §8 | formalized |
| **Acceptance criterion** | Property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capturing knowledge in a pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 §6 | formalized |
| **Knowledge Extraction** | Extracting patterns and principles into a pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (pack entity D)** | Kind of document that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 §3 (D) | formalized |
| **Pattern** | Recurring regularity you can identify as a class. ≠ trend, ≠ law | U.Kind | Capture-to-Pack | formalized |
| **Multi-agent operation** | Using several models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 §10 | formalized |
| **Downward delegation** | Passing a task from a more capable model to a less capable one. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 §10 | formalized |
| **Multi-session operation** | Running parallel sessions with different agents. ≠ multitasking, ≠ switching | U.Method | DP.M.008 §9 | formalized |
| **Multitasking (antipattern)** | Chaotic switching without carry-over. ≠ multi-session operation, ≠ parallelism | U.Method | DP.M.008 §9 | formalized |
| **Time multiplier** | Sum for completed work products divided by time recorded in WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 §9 | formalized |
| **Work product budget** | Time planned for a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus work product** | Kind of work product that takes at least one hour and requires deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 §9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 §9 | formalized |
| **Maintenance** | Regular maintenance of IWE using a pattern log. ≠ backup, ≠ audit | U.Method | DP.M.008 §12 | formalized |
| **Pattern log** | Maintenance artifact that records recurring patterns. ≠ log of events, ≠ journal | U.Work | DP.M.008 §12 | formalized |
| **System evolution (four questions)** | Daily review: What works? What does not? What is new? What should you remove? ≠ retrospective, ≠ reflection | U.Method | DP.M.008 §14 | formalized |
| **Stop list** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 §13 | formalized |
| **Full Kitting** | Preparing all materials before work begins. ≠ Planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift detection** | Checking for divergence between a pack and a downstream system. ≠ diff, ≠ audit | U.Method | DP.M.008 §4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit and post-tool. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Machine feedback** | Signal that actual results differ from expected results. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context window** | Size of the LLM input in tokens. ≠ memory, ≠ cache | U.Characteristic | (cited LLM) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cited LLM) | formalized |
| **Context Engineering** | Designing context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable creator characteristic: the capability to formulate and decompose a task and retain context. ≠ erudition, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **Awareness of AI delegation boundaries** | Capability to maintain clear, well-justified boundaries between what you delegate to AI and what remains your responsibility. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four boundaries of AI delegation** | Four areas where delegation entails significant losses: competence, decisions, public voice, and close relationships. ≠ technical constraints | U.Episteme | PD.FORM.110 | forming |
| **Five cultural shifts of the AI era** | Shifts in the culture of intellectual work: formalizing intention, orchestrating agents, extracting lessons from experience, working in parallel, and designing environments. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly “Three skills for managing AI”) | Applying management skills to work with AI: set the task, give feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A prompt is thought expressed externally as an artifact. Thought is the ability to ask a question, break it down, and retain context. Develop the thinking, not the prompt | A.7 Distinction | D.168 | forming |
| **Epistemic graph** | Knowledge graph with epistemic_status. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Standing of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems thinking** | Tool for analyzing systems using concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System boundary** | Line separating a system from its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System environment** | Systems external to the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | Appearance of properties of the whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System level** | Level in a hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional object** | Object defined by function rather than structure. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical object** | Material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional position in a system, defined by what needs to happen rather than by who performs it. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job position** | Organizational unit that ties authority and responsibility to a position in the structure. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role performer** | Specific person or agent currently performing a role. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System function** | Desired action or result that explains why a system exists. It answers “Why?” ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System composition** | Set of components and connections. It answers “What is it made of?” and describes how the system implements its function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional approach** | Method of analysis and design that defines the function first and uses it to choose the composition. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System partitioning** | Decision to decompose a system into parts by function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Composition and proportions of elements** | List of the parts and their relative proportions. Emergent properties depend on those proportions. ≠ list, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System naming** | Assigning a name that captures the system's function and separates it from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a boundary** | Mechanism by which a name distinguishes what belongs to the system from what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System embodiment** | Physical existence of a system in spacetime. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System description** | Mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Record of a possible state of the world. It always describes a specific material object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System documentation** | Artifact that records a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-way distinction** | Separation of three levels of a system's existence: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-based description** | Description of a system through the role it performs in an activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of use** | How people use a system in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction modules** | External interfaces of a system. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Subject of interest** | Area to which a role directs attention in a system. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role interest** | Interest of the role rather than of the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority of one aspect of a system over another, given a role. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role with an interest in an object. The interest determines the system's boundaries and properties. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What the system must provide so that something can continue to exist. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | Verifiable statement about a system property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **Constraint (systemic)** | Condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Vision role: the person who sees opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Vision creator** | Role that formulates a system description before the system exists physically. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial hypothesis** | Testable claim about a system of interest: who it serves, what properties it has, and how to test the claim. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design role: the person who creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes resources. ≠ administrator, ≠ supervisor | U.RoleAssignment | docs | formalized |
| **Enterprise architect** | Role that designs an organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development director** | Role that manages a system's evolution. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organization designer** | Role that creates organizational structures. ≠ reorganizer, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result that passes to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service** | Service contract with acceptance criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creator system** | System that creates the system of interest. ≠ factory, ≠ performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational unit** | Structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational role** | Function an organizational unit performs in the creator system. ≠ job position, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which you create a solution. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project system of interest (role)** | Role a system plays in a specific project. It is not a subclass of systems. The same physical system can play different roles across projects: system of interest, creator, or support. ≠ system class, ≠ system subtype. Notation: `physical_system#system_of_interest:project_X` | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-role** | Functional participation of a system in context. The system-in-role performs the work. The role specifies the method and expectations but does not perform the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation system** | System that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation chain** | Pipeline for creating a system, from need to operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended enterprise** | System that includes everyone in the creation chain. The chain defines its boundary, not the legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem transition** | Moving up a system level to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four review questions** | Why, what, how, and when: a structure for systems analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System map** | Artifact of a system review that shows objects, relationships, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 table** | Matrix of roles × systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that converts an input to an output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, roles, and streams. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Lifecycle stage / Step** | Levels in a system's lifecycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key project entity whose state determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key project entity (alpha)** | Object whose state determines project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work product** | Observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal check** | Validation: does the product solve the problem it was created to solve? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation check** | Verification: is the product complete, free of errors, and built to the required quality? ≠ audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Checking whether the result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | “Are we building the right thing?” Checking value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | “Are we building the thing right?” Checking conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black box** | External description of a system in terms of its inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **Transparent box** | Internal description of a system's structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Kinds of description (four types)** | Functional, modular, spatial, and cost descriptions. ≠ kinds of model, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of models: a language for describing them. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of one system. ≠ collection, ≠ library | U.Episteme | docs | formalized |
| **Integrated model (megamodel)** | Assembly of models into a single description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and output** | Information or material flows into and out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-box function** | Externally observable system behavior: converting inputs to outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal structure** | Structure of a system viewed as a transparent box: subsystems, connections, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Breaking a system into subsystems according to a chosen principle. ≠ level-by-level decomposition (which proceeds through levels of detail), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional description** | Description of a system in terms of what it does. ≠ modular description (its parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular description** | Description of a system in terms of its modules, or physical and logical parts. ≠ functional description (what it does), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial description** | Description of a system in terms of spatial arrangement and connections, such as a layout or schematic. ≠ modular description (its parts), ≠ technical drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost description** | Description of a system in terms of how costs are distributed across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-down modeling** | Building a model from general to specific: start with a black-box view, then add detail in steps. ≠ detailed development, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of detail** | Resolution at which a model describes a system. ≠ system level (a place in the hierarchy of systems), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-level decomposition** | Method that breaks a system into parts at each successive level of detail without skipping a level. ≠ separation, ≠ top-down modeling (a direction of modeling) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface specification** | Artifact that describes how a system interacts with its environment: inputs, outputs, and modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation hiding** | Modeling principle: the interface does not expose details of the internal structure. ≠ encapsulation (a programming term), ≠ black box (a viewpoint) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable attribute of a system, such as an input, output, mode, or state. ≠ creator characteristic (specific to a human agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Measure** | Observable value of a system characteristic at a given time. ≠ creator indicator (specific to a human agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management method based on managing flow. ≠ Lean, ≠ Kanban | U.Method | (citing Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Time for work to move from start to finish. ≠ cycle time, ≠ waiting time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ idle time | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Share of flow time spent actively working (touch time). ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Unfinished work in the system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC steps: identify, exploit, subordinate, elevate, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (citing Goldratt) | formalized |
| **Constraint trichotomy** | Three types of constraint: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | Accounting based on throughput, inventory, and operating expense (T/I/OE). ≠ bookkeeping, ≠ management accounting | U.Method | (citing Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolving a conflict by identifying hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (citing Goldratt) | formalized |
| **Negative Branch Reservation** | Checking a proposed solution for negative consequences. ≠ FMEA, ≠ risk analysis | U.Method | (citing Goldratt) | formalized |
| **Hidden assumption** | Belief that links opposing positions and underlies a conflict. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale independence** | The systems approach applies regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-anthropomorphism** | Describing systems without assuming that they resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | Biological system of a creator. The body, including the brain, embodies it. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | Analogy for the creator as a system: Pilot + Machine. Mastery is part of the Pilot. ≠ metaphor, ≠ actual racing car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Point that limits system progress and becomes the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction of a creator's development over time, from the current state to the desired state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of civilization** | Direction of technoevolution as context for an individual trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development gate** | Transition point between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | Method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality spectrum** | Range from fast thinking (S1) to slow thinking (S2). ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal balance** | Stable characteristic of harmony among four basic aspects of personality. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development project** | Temporary activity of building yourself as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage window** | Period when a stage is available to master. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values map** | Artifact that visualizes a creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role map** | Artifact that visualizes a creator's current and intended roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that defines SoTA and the direction of development in a field. ≠ aristocracy, ≠ ruling cadre | U.Kind | docs | formalized |
| **Self-development dashboard** | Artifact for monitoring the state of the three self-development planes and personal balance. ≠ report, ≠ journal | U.Work | docs | formalized |
| **Balance assessment** | Method for assessing the three self-development planes and personal characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream blockage** | Disruption in the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology integration** | Capability to use technology effectively as an extension of yourself. ≠ digital literacy, ≠ being a geek | U.Characteristic | docs | formalized |
| **Value** | Behavioral invariant chosen on the basis of a worldview. Synonym: value as a principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction (alternate spelling in Russian)** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active leisure** | Recovery through purposeful activity. Synonym: active recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator role focused on mastering methods and culture as a starting position. ≠ student, ≠ beginner | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator role that turns uncertainty into a task through thinking. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator role that produces a work product using a method. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator role that extends the knowledge frontier and advances SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator role that passes on culture and replicates a system. ≠ teacher, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | Preparedness meeting opportunity. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as fuel** | Principle: recover through enjoyment rather than duty. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow hose of mastery** | Metaphor: one method you have not mastered restricts progress. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-reach level** | Metaphor: the limit of what you can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding levels (0–4)** | Scale of depth of understanding, from familiarity to bodily embodiment. ≠ Bloom's taxonomy, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic signal** | Observable sign of a system state that needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stuck state** | Lack of progress despite effort. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development signals** | Observable signs of movement along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | State in which proportions between planes or characteristics are out of balance. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | Capability to retain focus and context in the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | State of low free energy in which the world model matches reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that prompts movement. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | Analogy for the part of a creator that directs thinking and makes decisions. ≠ personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater metaphor** | Analogy for role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ Job position** | A role is a function in an activity. A job position is a place in an organization. The terms are not synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | Point for assessing progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of attention loss** | Classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline stage** | One of four phases of the Creative Pipeline. ≠ step, ≠ individual action | U.Kind | docs | formalized |
| **Execution environment** | Context in which a system applies a method: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot blind spots** | Areas in which the creator does not recognize their limitations. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five roles available at the same time: learner, intellectual, professional, researcher, and educator. The share of attention each receives changes. ≠ sequence, ≠ career, ≠ development trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path of increasing personal caliber: integration into society and career orientation → professional activity → organizational change → changing the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System replication** | Passing on culture and methods to another agent. ≠ instruction, ≠ copying | U.Method | docs | formalized |
| **Social stratification** | Differentiation between creators and consumers in the context of technoevolution. ≠ inequality, ≠ classes | U.Episteme | docs | formalized |
| **Five roles** | Classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Role psychological hygiene** | Method for protecting mental well-being when switching roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest degree of command of a method: automated, adaptable, and transferable. ≠ information, ≠ experience. ⚠️ Two meanings: (1) degree of command, see “mastery degree”; (2) role of a part, see “mastery::role” (FPF R9, A.2). Distinguish them when modeling | U.Capability | docs, R9:43 | formalized |
| **Passive rest** | Recovery through stillness and lack of exertion. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red zone** | State of critical imbalance that requires immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | Analogy for the instrumental part of the creator: exobody + exocortex + AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other roles. ≠ personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the result of an action that informs an adjustment. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of an activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Civilizational antifragility** | Society's capability to grow stronger through disruption. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge frontier** | Boundary between what is known and unknown in a domain. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information hygiene** | Method for protecting attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase assessment** | Method for identifying the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connecting an abstract concept to concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career orientation** | Method for choosing roles and a trajectory based on dissatisfactions. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive attention hour** | Maximum duration of focused work without a drop in quality. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **Single-focus rule** | Method: keep one active focus at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition plan** | Artifact that sets out the steps from the current stage to the next. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Culture transfer** | Method for replicating practices and worldview in another agent. ≠ instruction, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline audit** | Method for assessing every stage of the Creative Pipeline. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role selection** | Method for identifying the priority role for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition criterion** | Verifiable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role is separate from the performer** | A role is a function. The performer is a person. ≠ personality, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | A problem is uncertainty. A task is a defined action. The terms are not synonyms | U.Episteme | docs | formalized |
| **Problem** | Uncertainty: an unstructured situation in which it is unclear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | A structured situation with acceptance criteria. It is clear what to do, but the action is not yet complete. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems review** | Method for turning a problem into a task through four questions: why, what, how, and when. ≠ analysis, ≠ assessment | U.Method | docs 1-4 §1.05 | formalized |
| **Systems review of the self** | Applying the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ assessment | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Kind of activity defined by a role and a method, with an input, a transformation, and an output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work management** | Coordinating the work stream with attention to the bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material object ≠ Description** | Distinction in 4D ontology: an object exists over time, while a description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ Product** | An activity is a process. A product is a result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ Information** | Mastery is the capability to do something. Information is knowledge about something. ≠ competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a tool** | Thinking is not a property but a method for working with information. ≠ capability, ≠ talent | U.Method | docs | formalized |
| **Thinking = Modeling** | All thinking consists of building and manipulating models. ≠ imagination, ≠ analysis | U.Method | docs | formalized |
| **Method as runtime** | Metaphor: a method is a program an organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory project** | Temporary activity of designing a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the ground** | Method for creating the conditions for luck: skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning uncertainty into a task** | Method the intellectual uses to turn a problem into a concrete action. ≠ analysis, ≠ assessment | U.Method | docs | formalized |
| **Role object** | Subject of activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race Car feedback** | Method for assessing the state of the creator system through external signals. ≠ reflection, ≠ assessment of performance | U.Method | docs | formalized |
| **Scales of attention** | Classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **SoTA worship** | Deference to the cutting edge of a domain. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool perimeter** | Collection of tools a creator uses. ≠ set, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction map** | Artifact that visualizes all dissatisfactions and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering approach** | Method that combines systems thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model dependence on its builder** | Principle: a model reflects its builder's worldview, not the object. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor question** | Method for pinning down the meaning of a concept by asking “Description of what?” ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of stages and the quadrant** | Principle: the development stage and the competence quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as machine code** | Metaphor: a worldview determines the available operations of thinking. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Personal machine code** | Deep beliefs that guide perception: distinctions that operate before you become aware of them. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four forms of text** | Classification of text stages: note → draft → seed → post. Each form has its own completion criterion and does not require the quality of the previous form. ≠ list of document types, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning method that assigns tasks to fixed blocks of time on a calendar. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic Time Accounting** | Tracking time with tools such as WakaTime without manual entry to obtain objective activity data. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror agent** | Environment agent that reflects the pilot's state without judging it and helps the pilot notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Dampening agent** | Environment agent that reduces the intensity or frequency of contact and calls for active management of boundaries. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifying agent** | Environment agent that supports regular, in-depth practice through questions and feedback. ≠ mentor, ≠ controller | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve in a plan, typically 20%, that keeps unexpected events from derailing it. ≠ spare day, ≠ reserve tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible thinking** | Turning thinking into tangible artifacts, such as notes and drafts, that others can check and share. ≠ thinking in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice note** | Recording a thought when it occurs, so you can transcribe it later and add it to the pipeline. ≠ generic voice recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Readiness for methods** | Minimum set of practices (the six elements of learner culture) for mastering any method. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026 along with the six elements. See “learner culture” / “readiness for complexity,” PD.FORM.147 | deprecated |
| **Leisure log** | Artifact in a pack that records the type and duration of leisure, enjoyment, and state. ≠ journal, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of working on a strategy or method and checking the result. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and increments** | Principle of development through small, repeatable steps that form a pipeline for sustainable growth. ≠ Planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapting a plan based on the difference between planned and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman criterion** | Rule: if you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly audit** | Monthly check of the system of methods to prevent drift. ≠ crisis review, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-leisure** | Brief recovery of 5–15 minutes during the day to sustain the work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions aloud** | Saying a microdecision aloud (“I will do X”) to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimal system** | Basic set of methods for the current development stage that guards against premature complexity. ≠ basic skill set, ≠ starter pack | U.System | docs 1-2 §10 | forming |
| **Thinking aloud** | Using speech to clarify your thoughts without filtering them for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signals of gaps between current and desired states that provide energy to act. ≠ shortcoming, ≠ problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Spoken communication aimed at reaching agreement and adapted to the audience. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Voicing a decision** | Saying a microdecision aloud before recording it to check for resistance and make it clearer. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Environment** | Agents, conditions, and tools that influence the creator through patterns of interaction. ≠ social circle, ≠ setting | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive state without exertion or deliberate activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision pipeline** | Sequence of steps: input (decision) → process (action) → output (capture) → feedback (check). ≠ process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction reframing** | Changing how you interact with a dampening agent by shifting topics, limiting contact time, or changing the format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context switching** | Moving between roles or activities. It carries a cognitive cost, which a ritual helps manage. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as capture** | Recording a thought you have already formed. In Thinking in Writing, the thought takes shape as you write. ≠ draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Strategy broken down into concrete steps: what to do and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan versus actual** | Method for comparing a planned result with the actual result to make adjustments. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time flow** | Directing time through protected slots and a time budget instead of spending it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery protocol** | Procedure you prepare in advance for when your state falls below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of connecting any abstract description to a specific physical situation. Key question: “What does this look like in the physical world?” ≠ abstract systems thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | Agent that consists of a biological body and an exobody. For development tasks, the operational view is “biological body ↔ IWE,” with IWE as a subsystem of the exobody. Synonym: cyberpersonality. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Material object** | Object that exists in physical spacetime and that you can point to. ≠ description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking: identify the specific material object behind any description | U.Method | PD.METHOD.035 | forming |
| **State scale** | Measurable 0–5 axis for creators to assess their own state | U.Characteristic | PD.METHOD.022 | forming |
| **Culture audit** | Assessment of the current state of the six elements of learner culture, used to detect gaps in cultural infrastructure | U.Method | Withdrawn on 16 December 2026 along with the six elements. Use Checking the Hygiene Minimum (PD.METHOD.020) for the weekly baseline check | deprecated |
| **Work products as traces of thinking** | Tangible artifacts that capture the thinking process and make it visible and verifiable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a thinking tool** | Using speech to activate cognitive mechanisms that differ from those of writing: linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking notes to SoTA** | Connecting educational notes to the current state of knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of methods** | Stable combination of methods that forms a personal self-development style. A gap in one method can block the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Search across audio and text** | Capability to find a thought in a pack regardless of whether it was captured in speech or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Converting a voice note to text for use in the text pipeline. ≠ deciphering, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery tracking** | Regularly recording leisure and state data to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work formulation** | Turning an idea into a specific instance of work with a name, completion criterion, and deadline (WP Gate). ≠ task setting, ≠ Planning | U.Method | docs 1-2 §4 | forming |
| **Focus cycle** | Interval of focused work with a clear start, middle, end, and break. ≠ slot, ≠ interval alone | U.Method | docs 1-2 §2 | forming |
| **Draft as a trace** | Intermediate thinking artifact. Its completion criterion is “Do I understand what I think?” ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for thinking** | Reading with pauses, capture, and connections to turn what you read into structured knowledge. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels two streams: work products and internal information. Leisure replenishes it, and work uses it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | Boundary within which the pilot has full control of IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | Principle of owning IWE infrastructure: data and processes are portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | Infrastructure that supports IWE: devices, repositories, packs, backups, and the development environment. ≠ IWE (the environment), ≠ equipment without processes | U.System | DP.IWE.010 | formalized |
| **Security culture** | System of practices the pilot uses to protect IWE data and processes from losses and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete copy of critical data in independent storage that you can restore. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transforming data into a form you cannot read without a key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double check** | Method for verifying a decision through two checks. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life strategy** | Development plan for at least five years that accounts for all roles and directions. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stuck at a stage** | State in which a creator does not move to the next learner stage even though the conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Set of six measurable characteristics of a cyberpersonality, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive leisure** | Consumption without recovery, such as scrolling or watching shows without reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five roles of the Machine** | Functional roles of IWE: storage, processing, Planning, communication, and amplification. ≠ tools, ≠ software features | U.Kind | docs 1-1 | forming |
| **State of the art (SoTA)** | Frontier of knowledge and practice in a domain. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery pillar** | Key element of a recovery system: sleep, movement, nutrition, or leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Supertask** | Ultimate personal goal that gives all other tasks meaning. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal profile** | Description of a desired state in six development directions across a 5–10-year horizon. ≠ résumé, ≠ target image | U.Kind | docs 1-1 | forming |
| **Worldview phase** | One of five positions on the worldview arc: “I do not see why” / “I can change” / “I am a system” / “My environment influences me” / “The world is a system, and I act within it.” ≠ learning stage, ≠ mood | U.State | docs 1-1 | forming |
| **Personal characteristic** | Measurable attribute of personality as a system: systems awareness, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in depth** | System that uses several independent mechanisms at once to prevent drift. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematic accounting of elements in the environment by type of influence. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Conditions of an interaction that determine the effect of an environment agent. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small iterative steps instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 §8 | forming |
| **Influence minimization** | Managing the boundaries of contact with a dampening agent to preserve the effectiveness of methods. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Set of methods** | List of methods that does not account for the relationships between them. ≠ system, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative feedback** | Influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive feedback** | Influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Becoming aware of your state and actions by seeing them reflected back from outside. ≠ introspection, ≠ contemplation | U.Method | docs 1-2 §7 | forming |
| **Focus rotation** | Switching to the next bottleneck method once you master the current one. ≠ multitasking, ≠ switching alone | U.Method | docs 1-2 §10 | forming |
| **System of influences** | Pattern of interactions that strengthens or weakens a creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | A claim's current standing and the criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence transformation** | Change in an agent's functional type when the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | External influence that supports the regularity and depth of practice. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological integrity checklist** | Check for alignment between the pack, the methods, and the pilot's practice. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method bottleneck** | Specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis effect** | Rejection of new evidence because it contradicts established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time management method: 25 minutes of work followed by a 5-minute pause. ≠ time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline stages** | Sequence of phases that turn knowledge into a work product. ≠ plan, ≠ project stages | U.Kind | docs 1-2 | forming |
| **Delayed recall** | Check in which you reproduce material after one or two days without referring to the source. Synonym: echo test. ≠ summary notes, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Writing without editing to get past a block in thinking. ≠ draft, ≠ journal | U.Method | docs 1-2 | forming |
| **IWE as a thinking environment** | IWE function: creating conditions for good thinking, including quiet, context, and agents. ≠ tool, ≠ repository | U.System | docs 1-2 | forming |
| **Checking understanding through speech** | Method: explain an idea aloud to uncover gaps in understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-righting toy** | Metaphor for resilience: the system returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE function: visualize environmental influences so you can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE and the strategy assistant** | IWE function: support strategic thinking through agents and protocols. ≠ task planner, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a planning system** | IWE function: bring planning cascades and directions together in one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Being stuck as a diagnostic signal** | Treat lack of progress as a signal to look for a bottleneck, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that influence the quality of thinking and decisions. ≠ conditions, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of influences** | External environmental factors that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive feedback** | Signal from the environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative feedback** | Signal from the environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | A favorable environment multiplies the result. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence minimization** | Reducing the effect of harmful environmental factors. ≠ isolation, ≠ ignoring | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately examining experience to draw lessons. ≠ self-criticism, ≠ journal | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic audit of methods, habits, and resources. ≠ Planning, ≠ revision | U.Method | docs 1-2 | forming |
| **Influence transformation** | Turning a neutral environmental factor into one that amplifies development. ≠ neutralization, ≠ environmental change | U.Method | docs 1-2 | forming |
| **Set of methods** | Personal combination of nine self-development methods chosen to fit a style. ≠ list of practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus rotation** | Switching between development directions in sequence to prevent imbalance. ≠ multitasking, ≠ Planning | U.Method | docs 1-2 | forming |
| **Drift prevention** | Checking the system regularly to keep it aligned with the chosen style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE method amplification table** | Matrix of each method and how IWE amplifies it through agents, templates, or rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological integrity checklist** | List of checks to verify that concepts and methods are consistent within a pack. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Informational reading** | Reading for facts and navigation without deep assimilation. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question rule** | Active reading method: stop and ask a question about what you read. ≠ taking summary notes, ≠ annotating | U.Method | docs 1-2 | forming |
| **Macro-leisure** | Recovery through extended periods away from work, lasting at least half a day. ≠ vacation, ≠ default weekend | U.Method | docs 1-2 | forming |
| **Meso-leisure** | Recovery through regular activities outside the work context that last one to three hours. ≠ break, ≠ treating a hobby as work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: two wings of flight** | Metaphor: Planning provides tactics and Strategizing provides direction. They are inseparable, not identical | U.Episteme | docs 1-2 | forming |
| **Domain** | Subject area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Architectural decision recorded with its context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent role that helps users navigate a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent role that identifies a system's state and bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol that lets an agent interact with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP server** | Software module that gives an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Method that separates agents' contexts to prevent cross-contamination. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context contamination** | Unwanted transfer of context from one task to another that distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer review** | Checking a result through an independent agent with an isolated context. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Capability to trace a decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Performing habitual actions without deliberate control. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest action–result–closing cycle. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open loop** | An ORZ cycle has started but has not reached a result or closed. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work product of planning the week: allocation of 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Method for recording a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary. Crossing it creates confusion that cannot be resolved. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Regular audit and adjustment of a system. ≠ repair, ≠ one-off check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Doing several tasks as if at the same time, with a loss of efficiency on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work product carried forward from a previous session so work can continue. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate result** | Artifact that records the state of an unfinished ORZ cycle so work can resume. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that determines how many parallel ORZ cycles an agent can run without losing quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical time** | Irreversible resource of 168 hours per week that is not subject to bankruptcy. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of greatest efficiency under given resource constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget exhausted** | State in which investing more time in the current ORZ cycle is inefficient. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-threshold state** | Mode in which an agent's decision quality drops to a critical level. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Running several ORZ cycles at once without losing quality by keeping their contexts separate. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context-switching cost** | Cost of moving between different task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Anti-pattern** | Common solution that looks right but causes predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive crash** | Sharp drop in thinking quality due to overload or resource depletion. ≠ error, ≠ malfunction | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Operational work unit with fixed timing and firm boundaries that does not allow interruptions. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth nature of IWE: a mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second nature of IWE: a mode for coordination, Planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift in focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formalized sequence of steps that produces a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol testing** | Checking that a protocol works on real data before adoption. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP design** | Designing the interface an agent uses to interact with external tools through MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call parameters** | Arguments passed to an MCP server to specify the request. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error handling** | Responding to failures in an agent ecosystem without losing context or integrity. ≠ ignoring errors | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematic check that the actual state matches the declared state. ≠ control, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift control** | Method for detecting early deviations from the desired system state. ≠ monitoring, ≠ alarm | U.Method | docs 1-3 §7.05 | formalized |
| **IWE evolution** | Gradual development of the creator's infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that holds through every change to the system. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberate transformation of a system element that preserves invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that defines a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Classification unit for a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: model of agent behavior in terms of discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change in an agent's state when the FSM's transition conditions hold. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an epistemic graph that represents a concept or claim. ≠ thesis, ≠ fact | U.Episteme | docs 1-3 §9.03 | formalized |
| **Edge** | Connection between vertices in an epistemic graph that records a dependency. ≠ reference | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records the choice among alternatives and its rationale. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution economy** | Approach that assesses an agent's contribution by measurable results, not time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period for verifying a contribution before recognizing the result and awarding “shares” in the system. ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Sending a request to several agents in parallel to collect alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediary agent that routes requests between a user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Method for directing a request to the most suitable agent or tool in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual boundary** | Dividing line between two concepts that thinking establishes rather than nature. Crossing it creates confusion that cannot be resolved. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of knowledge about how to act in a domain: principles, theory, and foundations. ≠ method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capability, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems approach 1.0** | Classical paradigm: a system is a physical object that exists independently of the observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems approach 2.0** | Paradigm in which a stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems approach 3.0** | Scale-independent, non-anthropomorphic paradigm: regularities apply regardless of scale, and systems do not have to resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | Property of a system that makes it more than the sum of its parts. Removing or changing a part changes the whole in unpredictable ways. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | Hierarchical organization in which each system is both a supersystem for its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal development environment** | Creation system around a creator: space, tools, rituals, and relationships that together create conditions for growth. ≠ surroundings, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-development** | Changing the structure of the self as a system by transforming personality, mastery, or environment rather than accumulating elements. ≠ self-education, ≠ building skills alone | U.Process | docs 1-4 §9.06 | formalized |
| **Three streams** | Model of personal life as three interconnected streams: work products, information, and energy. Blocking one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | Acting system that sets or accepts goals, plans and executes actions, and draws on resources. It can be a person, AI agent, team, or organization. Agency is an assignment of the agent role to a system, not a separate type. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Principle for resolving conflicts: when a pack and a downstream system disagree, the pack is authoritative, and the downstream system needs an update. Synonym: Source-of-Truth | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework: the core of the FPF library. It presents methods for solving complex problems, expanding capabilities, and continuing development as patterns. In the IWE source chain, it sits above SPF and packs. ≠ principles of a single domain (the pack holds those) | U.Episteme | FPF (Readme); source chain Pack → SPF → FPF (pack CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the current state of the Machine (pack, agents, and automation) and the pilot's intentions. It is inevitable because context changes faster than the pack receives updates. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Intent** | Direction the pilot sets for the Machine: which methods to use, which standards to follow, and which goals to pursue. ≠ drift (the intent stays the same while the Machine changes without agreement) | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge base** | Repository that archives information but does not transform it in the course of work. ≠ IWE, ≠ pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological integrity** | State of a pack in which each concept has one definition and one place, homonyms have explicit qualifiers, conflicts between sections are resolved through SoT, every concept has a path to FPF, and the pack has no duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | Role that automatically computes a stage from behavioral characteristics. It calculates those characteristics from events such as commits, completed tasks, logged time, and pack updates without interpreting them. ≠ diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a note repository** | Using a pack repository to store structured educational notes. Put the notes in directories and link them to methods, forms, and the SoTA section. ≠ note archive in an app | U.Method | docs 1-2 §3.07 | formalized |
| **Signs of unease** | Signals of a gap between the current and expected states of a system, such as frustration, irritation, and fatigue. They are the emotional form of dissatisfactions. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-intention cycle** | Motivational subsystem of thinking mastery. It has seven stages, from capturing the current state and comparing it with the desired state to monitoring action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Lifecycle** | Evolution of a system over time, from emergence to disappearance. Lifecycle 1.0 is a waterfall of linear phases. Lifecycle 2.0 is a spiral of feedback cycles. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Structural change to the self as a system: a new program, roles, boundaries, and streams. A qualitative leap, not quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a system** | Person viewed as a system with subsystems. Each level has its own function, boundary, and connections to other levels. ≠ personality | U.System | docs 1-4 §6.06 | formalized |
| **Four types of description** | Classification of system descriptions by question: functional (what does it do?), modular (what is it made of?), spatial (where is it?), and cost (how much does it cost?). ≠ four kinds of system | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy versus resource** | Distinction between constraints: a policy constraint comes from rules, procedures, or beliefs. A resource constraint comes from a shortage of time, people, or money. ≠ “not enough resources” as the default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict resolution** | Theory of Constraints method: identify a hidden assumption the parties share to find a solution that satisfies both without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent model** | Formalization of an agent. Functional decomposition uses two axes: biological versus external, and hardware versus mental functions. Modular decomposition separates the biological body from the exobody. ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map (3×2 matrix + foundation + horizon) that integrates pack formalizations to describe how a creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **Body support states** | Five states of bodily support: standing, balancing, falling, braking, and landing. Each has background reactions. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relationships between kinds

| Subject | Relationship | Object | Example |
|---------|--------------|--------|---------|
| Method (M) | produces → | Work product (WP) | PD.METHOD.001 → PD.WP.001 |
| Failure mode (FAIL) | violates ← | Method (M) | PD.FAIL.001 ← PD.METHOD.001 |
| Characteristic (CHR) | describes → | Role (ROLE) | PD.CHR.001 → PD.ROLE.001 |
| State (STATE) | is determined by ← | Characteristic (CHR) | PD.STATE.001 ← PD.CHR.001 |
| Formalization (FORM) | structures → | Role (ROLE) | PD.FORM.001 → PD.ROLE.001 |
| Architecture (ARCH) | contains → | Role (ROLE) | PD.ARCH.001 → PD.ROLE.* |
| Architecture (ARCH) | contains → | Characteristic (CHR) | PD.ARCH.001 → PD.CHR.001 |

---

## 4. Kind hierarchy

```
Creator (PD.ARCH.001) — object of description
├── Characteristics (CHR) — stable attributes
│   ├── Agency
│   ├── Personal scale
│   └── Composure
├── States (STATE) — temporary modes
├── Roles (ROLE) — positions in activity
│   ├── Learner (PD.ROLE.001)
│   ├── Intellectual (PD.ROLE.002)
│   ├── Professional (PD.ROLE.003)
│   ├── Researcher (PD.ROLE.004)
│   └── Educator (PD.ROLE.005)
└── Formalizations (FORM) — descriptive structures
    ├── Development programs (PD.FORM.001)
    ├── Development directions (PD.FORM.002)
    ├── Learner stages (PD.FORM.003)
    └── Cognitive layers (PD.FORM.004)
```

---

## 5. Cross-pack relationships

| Concept in this pack | Related pack | Concept in the related pack |
|----------------------|--------------|-----------------------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — the digital twin synchronizes through indicators |
| Role in activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | Path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author updated the three-stream model and method to reflect two streams with energy as a resource and adopted the new name for PD.METHOD.023. The pack author reclassified “readiness for complexity” as a description (U.Episteme, forming), deprecated “learner lifestyle,” “learner culture audit,” “readiness for methods,” and “culture audit,” and merged “six outcomes of the LR program” with “hygiene minimum” (description, PD.FORM.001 §3). The wording still awaits the pack author's confirmation.

> On 16 December 2026, the pack added “four grounds for action,” a distinction by A. Levenchuk from the withdrawn PD.METHOD.066. Do not release it in the Method Library until the wording has been checked against the recording of the talk.
> On 16 December 2026, the pack restored the wording from the former PD.METHOD.066, included the complete phrase “wherever it ends up, it ends up,” and identified the contrasts as paraphrases. The wording still awaits the pack author's confirmation.

