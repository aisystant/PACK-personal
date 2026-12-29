# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of entity kinds, key concepts, and relationships for the PD Pack.
> Each concept maps to a parent concept in the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> This section lists all kinds the Pack uses: base kinds from SPF and extended kinds this Pack defines.
> The required **FPF Concept** column gives the parent concept in the base SPF ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF Concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `M` | Method | U.Method | Description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work Product | U.Work + U.Episteme | Observable result of applying a method; exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure Mode | — (SPF-specific) | Typical misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary that, when breached, creates confusion that cannot be resolved | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Navigation structure that shows relationships between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable dimension for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA Annotation | — (SPF-specific) | Status indicating how current a claim is, plus a criterion for revisiting it | ≠ literature review |

### 1.2. Extended Kinds (Defined by This Pack)

| Code | Kind | FPF Concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architecture description of the creator model: layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function a creator performs in a given activity context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode of functioning of a creator | ≠ characteristic (stable), ≠ learning stage |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, a direction, or a set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Classification unit for a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain Glossary

> Key concepts in the domain. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The required **Parent Concept (SPF)** column gives the universal concept in the base SPF ontology to which each domain term maps.

| Term | Definition | Parent Concept (SPF) | Related To | Status |
|--------|-------------|---------------------------|----------|--------|
| **Creator** | Object of description with measurable characteristics such as agency and personal scale. This is an engineering object, not a specific person. | U.System | PD.ARCH.001 | formalized |
| **Creator Characteristic** | Stable, measurable attribute of a creator, such as agency, personal scale, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode of functioning of a creator, determined by the current set of characteristics | U.Flow | PD.STATE.001 | formalized |
| **Role in an Activity** | Functional position a creator takes, such as agent, analyst, mentor, or architect. One person can perform different roles. | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | Capability of an agent to achieve results reliably. Not information, a description, or a skill. | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of knowledge: an automated sequence of actions. It is part of knowledge, not the whole of it. | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's framework for interpretation: ontology, values, and methods. It resides in the agent, not in a repository. | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for recording time spent so that the creator can analyze how they invest attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or computable sign of a creator's state, whether quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, directions, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time Investment** | Devoting time to activity that yields a return: growth, knowledge, or a product. ≠ time expenditure (loss without a return), ≠ Time Accounting (recording) | U.Method | PD.METHOD.001 | formalized |
| **Time Expenditure** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five Classes of Work** | Classification of activity into five categories: ongoing, temporary, important, current, and urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected Slot** | Time block that you skip rather than reschedule. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the week's 168 hours across activity categories. ≠ record of actual time, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work followed by a mandatory break. ≠ timer alone, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | Pomodoro with a reward for completion to strengthen motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | Trigger that starts a slot by identifying the role, method, and work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool that automatically tracks time in a development environment. ≠ manual time accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed recall in your own words. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for Information** | Consuming text without working through it: reading a lot, quickly, without pausing or capturing thoughts. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Educational Note** | Artifact of slow reading that captures a thought through distinctions. ≠ quotation, ≠ reading summary | U.Work | docs 1-2 §3 | formalized |
| **Draft** | Intermediate form of Thinking in Writing, not intended for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause Rule** | Stop after reading to reflect and capture a thought. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection Rule** | Connect new knowledge to what you already know as you capture it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop Moment** | Point at which you deliberately decide whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo Test** | Retell the material in your own words after one or two days to check what you retain. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-Language Check** | Check understanding by explaining something in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery as a method of supporting the creator's system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active Recovery** | Recovery through deliberate activity, such as walking, sport, or creative work. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned Leisure** | Recovery system at three levels: micro, meso, and macro. ≠ incidental rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | Way of carrying out an activity, or how we act.<br>Example: front crawl and breaststroke are swimming methods. Instead of asking “How do you swim?” we ask “What method do you use to swim?”<br>A professional knows their methods: the ways they act in their work.<br>The method specifies how to act. The system in a role performs the work. Do not say “the method did X.”<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner Culture** | Practices the learner adopts as the norm and needs to engage with SoTA: a protected slot, a weekly attention budget, rhythms for starting and stopping, recovery, and work products as traces of thinking (the pack author's post no. 67). ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery Degree** | Classification of levels of mastery: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::Role** | Role of a part of the organism, brain, or exocortex that enables work according to a method. ≠ mastery degree, which is a characteristic of quality, not a functional role. In FPF, mastery can be both a role and a characteristic. Distinguish them when modeling. | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention Economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck Method** | Focus development on the one method that limits progress. ≠ planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Micro-Decision** | Small, iterative step instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → thinking → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Process of developing understanding by putting thoughts into text. ≠ recording a fully formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | Partially developed text between a private draft and a published post. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final work product of Thinking in Writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Write without filtering or holding back to get past a block. ≠ draft, ≠ diary | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Boundary between thinking and producing a work product, with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Process of developing understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of understanding, in contrast to plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environment Agent** | Functional role in a system of influences: amplifier, brake, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Design the environment of influences by choosing agents, conditions, and tools. ≠ adaptation, ≠ incidental surroundings | U.Method | PD.METHOD.007 | formalized |
| **Environment Audit** | Inventory how the environment affects the creator, by agent type. ≠ introspection, ≠ assessment of colleagues | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Environment audit artifact: a table of agents × types of influence. ≠ list of friends, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Development direction chosen on the basis of values and dissatisfactions. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction of action derived from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing Headquarters** | Operating system that applies PD.METHOD.008 in IWE. It combines a person who owns the decisions, a configured AI environment, and a physical workplace set up for use. A stable procedure connects them for preparing, approving, and preserving decisions about direction and plans. ≠ method (the method describes how; headquarters is one implementation), ≠ strategizing session (an episode of headquarters work), ≠ records (plans and minutes), ≠ strategist or planner roles (assignments within headquarters), ≠ external services that headquarters uses | U.System | PD.METHOD.008 | forming |
| **Headquarters Work Between Sessions** | Between strategizing sessions, headquarters carries out the approved plan and prepares facts for the next session. It gathers facts continuously, supports quick human decisions within the plan, and prepares overnight for Closing and Opening. The person changes direction, priorities, and strategy only in a session. ≠ strategizing session (a time-bounded episode in which the person can change the plan), ≠ ORZ transition (an individual, partly automated transition), ≠ plan (the description headquarters follows) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Point of focus for development that limits the system's progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work Stream** | Movement of tasks through the creator's system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value Stream** | Movement of meaning and results to the recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Break down a strategy into concrete steps scheduled over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | Expectation about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between planned and actual results, used to make adjustments. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Learner Planning Cascade** | Hierarchy of plans from year to day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-Priority Rule** | Limit active priorities to three to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal Self-Development Style** | Individual combination of methods that forms a stable pattern. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development Stage** | Classification of a creator's personal scale and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Quick Pleasures** | Anti-pattern: seeking recovery through instant dopamine rewards without investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 State Scale** | Self-observation tool for measuring productive state. ≠ medical diagnosis, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Self-Righting Protocol** | Procedure for recovery when your state falls below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive State** | Desired mode of functioning of a creator, measured on a scale from 0 to 5. ≠ good mood, ≠ flow state | U.Flow | PD.METHOD.022 | formalized |
| **Worldview Arc** | Sequence of five worldviews along the development path: “I do not know why” → “I can change” → “I am a system” → “My environment affects me” → “The world is a system, and I act within it.” ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Worldview Arc Phase** | One of the five positions on the arc: the worldview through which a person interprets reality at that point on the path. ≠ learning stage, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | Project and method for developing oneself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systemic View of the World** | Strategy for seeing the world in terms of systems: objects, relationships, boundaries, and levels. ≠ systematicity, ≠ analytical thinking | U.Episteme | PD.FORM.136 | formalized |
| **Activity Outlook** | Characteristic that describes the range of activities a person is familiar with. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal Caliber** | Largest scale at which a system a person creates operates effectively. Five levels: individual → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ scope level (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of people with the agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Capability and willingness to initiate change at system scale and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four Modes of Action (Want To, Can, Need To, Do Out of Habit) — Domain Knowledge for the Navigator** | Distinguishes the basis for choosing an action: “what you want to do” means personal comfort or satisfaction; “what you can do” means Brownian motion, or “see where it takes you”; “what you need to do” means taking aim, making a project decision, and applying Victorian discipline; “what you do out of habit” means culture, or “one more thing people do in projects.” The distinction does not map to stages. Do not release it in the Method Library until it has been checked against the talk recording. ≠ method (there are no steps), ≠ motivation (the agent's paraphrase, not the author's wording) | U.Episteme | PD.FORM.087 §8b (formerly PD.METHOD.066, now withdrawn) | forming |
| **Life Mastery** | Set of methods for managing one's life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person creates by resolving dissatisfactions or by being confident that they will resolve them soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Great Idea** | Large-scale idea that sets a long-term direction for development. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means available to an agent for achieving goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | Systems model of a person as an agent: their desires, capabilities, and resources. ≠ person (biological), ≠ role (functional) | U.System | PD.FORM.118 | forming |
| **Society** | System level at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (governing apparatus) | U.System | PD.FORM.119 | forming |
| **Humanity** | Highest system level: all people as a species, connected by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | Orientation that an agent deliberately creates to guide action and connect personal experiences with creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | Capability to pause and deliberately adjust a choice by considering more information. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Apply a method in real activity, receive feedback, and develop a skill. ≠ theory, ≠ one-time action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberate transmission of a worldview across generations, including metamodels, principles, and values. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System for passing on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ living near one another | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people with shared interests and activities. It provides an environment for exchanging knowledge and creating things together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal knowledge management environment: IWE, Packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | Map of 16 transdisciplines used as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | Discipline that cuts across all knowledge domains. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking Tool** | Method or model drawn from a transdiscipline that can be applied to any object to obtain a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a Status)** | Status indicating how current a claim is, plus a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | SPF-specific | formalized |
| **Dual Gate** | Two independent thresholds for passing: Attestor (bh) and Diagnostician (cp). ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six Elements of Learner Culture** | Classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. See PD.FORM.147, section 4, for the author's entry practices. | deprecated |
| **Readiness for Complexity** | Learner culture as a condition of entry: practices that make it possible to master complex methods. Same concept as “Learner Culture.” ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence Quadrant** | Four stages of mastery: unaware and unable → aware but unable → aware and able → able without conscious attention. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (cites Burch) | formalized |
| **Learner Lifestyle** | Self-development as the norm, not a project. ≠ Daily Routine, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not define this concept, and the former method is withdrawn. | deprecated |
| **Development Slot** | Fixed block of time set aside for self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-Regulation** | Skill of noticing your state before it falls below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Negative Utility of Work** | Explains procrastination by comparing expected gain with cost. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner Culture Audit** | Diagnosis of the six elements on a scale from 0 to 10. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. PD.METHOD.020 Checking the Hygiene Minimum provides the weekly check of the basics. | deprecated |
| **Hygiene Minimum** | Six outcomes of Personal Development (LR), listed in the pack author's post of 5 December 2025: a development rhythm, “I am my own customer,” balance and resources, getting unstuck, order and noise reduction, and exocortex and modeling. Check them with PD.METHOD.020. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six Outcomes of Personal Development (LR)** | Description of the program's six outcomes. Same concept as “Hygiene Minimum” above. Check them with PD.METHOD.020. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a Principle** | Behavioral invariant, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching Goal** | Long-term orientation beyond what is attainable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's Principle of Optimism** | “Everything that is not forbidden by the laws of physics is possible.” ≠ positive thinking, ≠ technocracy | U.Episteme | (cites Deutsch) | formalized |
| **Fast Thinking (S1)** | Intuitive, automatic, heuristic thinking. ≠ emotions, ≠ reflexes | U.Episteme | (cites Kahneman) | formalized |
| **Slow Thinking (S2)** | Analytical, deliberate, resource-intensive thinking. ≠ reflection, ≠ philosophy | U.Episteme | (cites Kahneman) | formalized |
| **Memetics** | Discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission: an idea, a behavior, or a style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technologies rather than genes. ≠ progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | Physical extension of a person: clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (Cyberperson) | formalized |
| **Six Cybercharacteristics** | Classification: agency, intellectual development, stress tolerance, resourcefulness, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge Compilation** | Turn knowledge into worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car Audit** | Diagnose the components of the race car analogy: Pilot, Machine, and the connections between them. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Thinking Resonance** | Sign of productivity: a state of full immersion in thinking. ≠ flow state, ≠ concentration | U.Episteme | docs | formalized |
| **Conceptual Attention Guidance** | Use concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three Self-Development Dimensions** | Three distinct dimensions of self-development, each with its own object: biological (organism), personal (personality), and activity-based (mastery). The difference is deliberate. They are three ways to work on oneself, not parts of one system. ≠ body, spirit, and soul; ≠ three-level model | U.System | docs (Cyberperson) | formalized |
| **Cybercharacteristic** | One of six measurable attributes of a cyberperson. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two Streams and Energy as a Resource** | The two streams carry work products and internal information. The information stream has a learning track and a memory track. Energy supports both streams; check it first. Former name: “Three Streams of Personal Life.” ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Each week, check energy, find one bottleneck in one of the two streams, and set one rule. A week later, count how many results met the acceptance criteria. Former name: “Managing Three Creator Streams.” ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ neatness | U.Characteristic | docs 1-3 | formalized |
| **Systemic Awareness** | Capability to see systems and their structure. ≠ analytical thinking, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment (IWE): an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five Natures of IWE** | Classification: Workshop, Iron Human, Avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ application functions, ≠ five kinds of IWE architecture (ISO 42010). Order: work → life → learning. | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First nature of IWE: an environment for getting daily work done. It does not teach. It helps you work more accurately and quickly. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second nature of IWE: a suit that extends the pilot's capabilities. The pilot and IWE form a new system that greatly amplifies what the pilot already does. ≠ Avatar (connection to something larger), ≠ Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third nature of IWE: personal IWE as a node through which the pilot connects to something larger, such as the community's methodology, an organization's knowledge, or a shared endeavor. ≠ Iron Human (amplification of the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth nature of IWE: an environment you cultivate. It is not ready out of the box. It grows with the pilot's investment and degrades without care. ≠ Iron Human (amplification), ≠ Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth nature of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-nature model called it “Mentor.” ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a domain that bounds its conceptual space. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses the Pack's concepts without introducing its own domain concepts, such as a specific project, program, bot, or course. It operates at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as Levels)** | Levels of principles: zeroth — ZP (Zeroth Principles); first — FPF (First Principles Framework); second — domain principles in a Pack structured according to SPF (Second Principles Framework); third — DS (Downstream System). Chain of support: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge Hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack Manifest** | Root document of a Pack: boundary, entities, and relationships. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack Entity** | Pack entity kinds: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document Family** | Group of documents of the same kind in a Pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Starting structure and recipe for creating a work product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | Medium that carries knowledge and results from an action performed in work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an architecture decision, including its context and consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assessment of an architecture decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (cites Anthropic) | formalized |
| **Agent Type** | Classification: script versus agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent Perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context Isolation** | Protect agents from contamination across contexts. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton Mode** | AI amplifies the pilot's capabilities instead of replacing the pilot. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (Anti-Pattern)** | The LLM acts without the pilot's involvement. The opposite of exoskeleton mode. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Substitution** | Opposite of delegation: AI does the work and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive Independence** | Test: “If I remove AI, do I still have the skill?” ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Attention Architecture** | System for managing attention: roles, signals, and priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Emergency Brake** | Pre-action gate: check before acting. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check conditions before starting an action. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance Criterion** | Property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture knowledge in a Pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extract patterns and principles for a Pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (Pack Entity D)** | Kind of document that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | Recurring regularity that can be identified as a class. ≠ trend, ≠ lawlike regularity | U.Kind | Capture-to-Pack | formalized |
| **Multi-Agent Operation** | Use several models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward Delegation** | Pass a task from a more capable model to a less capable model. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Parallel Sessions** | Run concurrent sessions with different agents. ≠ multitasking, ≠ context switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (Anti-Pattern)** | Switch haphazardly without carry-over. ≠ parallel sessions, ≠ parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time Multiplier** | Sum for completed work products divided by time recorded in WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work Product Budget** | Planned time for a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus Work Product** | Kind of work product that takes at least one hour and requires deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular IWE upkeep using a pattern log. ≠ backup, ≠ audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern Log** | Maintenance artifact that records recurring patterns. ≠ system log, ≠ diary | U.Work | DP.M.008 § 12 | formalized |
| **System Evolution (Four Questions)** | Daily review: what works, what does not, what is new, and what to remove. ≠ retrospective, ≠ reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop List** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Prepare all materials before starting work. ≠ planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift-detection** | Check for divergence between Pack and DS. ≠ diff, ≠ audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit and post-tool. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Machine Feedback** | Signal that the actual result differs from the expected result. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context Window** | Size of an LLM's input in tokens. ≠ memory, ≠ cache | U.Characteristic | (cited LLM) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cited LLM) | formalized |
| **Context Engineering** | Design context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable creator characteristic: the capability to formulate a task, break it down, and retain context. ≠ breadth of knowledge, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **Awareness of AI Delegation Boundaries** | Capability to maintain clear, justified boundaries between what AI handles and what remains your responsibility. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four Boundaries of AI Delegation** | Four areas where delegation incurs significant losses: competence, decisions, public voice, and close relationships. ≠ technical constraints | U.Episteme | PD.FORM.110 | forming |
| **Five Cultural Shifts in the AI Era** | Shifts in intellectual work culture: formalizing intent, orchestrating agents, distilling experience, working in parallel, and designing environments. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly “Three Skills for Managing AI”) | Apply management skills to AI: define the task, give feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A prompt is an artifact that gives a thought external form. Thought is the ability to ask a question, break it down, and retain context. Develop the thinking, not the prompt. | A.7 Distinction | D.168 | forming |
| **Epistemic Graph** | Knowledge graph with epistemic_status. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Status of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems Thinking** | Tool for analyzing systems using concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (Transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System Boundary** | Line separating a system from its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System Environment** | Systems external to the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | Appearance of properties of the whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System Level** | Level in a hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional Object** | Object defined by its function rather than its structure. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical Object** | Material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional position in a system, defined by what needs to be done rather than by the performer. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job Position** | Organizational unit that ties authority and responsibility to a place in the organization. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role Performer** | Specific person or agent performing a role at a given time. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System Function** | Desired action or result for which the system exists. Answers “Why?” ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System Composition** | Set of components and relationships. Answers “What is it made of?” and describes how the system implements its function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional Approach** | Analysis and design method that defines the function first and uses it to select the composition. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System Partitioning** | Decision to decompose a system into parts according to function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Composition and Proportions of Elements** | Identified parts and their relative proportions. Emergent properties depend on these proportions. ≠ list, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System Naming** | Assign a name that captures the system's function and distinguishes it from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a Boundary** | Mechanism by which a name distinguishes what belongs to the system from what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System Embodiment** | Physical existence of a system in space-time. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System Description** | Mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Representation of a possible state of the world. It always describes a specific material object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System Documentation** | Artifact that records a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-Way Distinction** | Distinguishes three levels at once: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-Based Description** | Description of a system through its role in an activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of Use** | How a system is used in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction Modules** | External interfaces of a system. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Object of Interest** | Area of attention of a role in a system. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role Interest** | Interest that follows from the role, not from the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority a role gives to one aspect of the system over another. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role with an interest in an object. That interest shapes the system's boundaries and properties. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a system must provide to sustain existence. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | Testable statement about a system property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **Constraint (System)** | Condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Role that identifies opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Vision Creator** | Role that formulates a description of a system before the system exists physically. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial Hypothesis** | Testable statement about the system of interest: who it is for, what properties it has, and how to check it. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design role that creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes resources. ≠ administrator, ≠ supervisor | U.RoleAssignment | docs | formalized |
| **Enterprise Architect** | Role that designs the organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development Director** | Role that manages system evolution. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organization Designer** | Role that creates organizational structures. ≠ reorganizer, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result delivered to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service** | Service contract with acceptance criteria. ≠ assistance, ≠ support | U.ServiceClause | SPF | formalized |
| **Creator System** | System that creates the system of interest. ≠ factory, ≠ role performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational Unit** | Structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational Role** | Function an organizational unit performs in the creator system. ≠ job position, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which a solution is created. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project System of Interest (Role)** | Role a system plays in a specific project. It is not a special subclass of systems. The same physical system can play different roles in different projects: system of interest, creator system, or supporting system. ≠ class of systems, ≠ subtype of system. Notation: `physical_system#system_of_interest:project_X`. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-Role** | Functional participation of a system in a context. The system-in-role performs the work. The role specifies the method and expectations, but does not perform the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation System** | System that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation Chain** | Pipeline for creating a system, from need to operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended Enterprise** | System that includes all participants in the creation chain. The chain defines its boundaries, not the legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem Transition** | Move up one system level to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four Review Questions** | Why, what, how, and when: the structure of a systems review. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System Map** | Artifact of a systems review that shows objects, relationships, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 Table** | Role × system matrix used for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that transforms input into output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, roles, and flows. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Step** | Levels of a system's life cycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key project entity whose state determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key Project Entity (Alpha)** | Object whose state determines the project's maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work Product** | Observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal Check** | Validation: does the product solve the problem it was created to solve? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation Check** | Verification: is the product well made, complete, and free of errors? ≠ audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Check whether the result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | “Are we making the right thing?” Check value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | “Are we making the thing right?” Check conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black Box** | External description of a system in terms of its inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **White Box** | Internal description of a system's structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Description Kinds (Four Types)** | Functional, modular, spatial, and cost descriptions. ≠ model kinds, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of models: a language for description. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of one system. ≠ set, ≠ library | U.Episteme | docs | formalized |
| **Integrated Model (Megamodel)** | Combination of models into a single description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and Output** | Information or material flows into and out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-Box Function** | Externally visible system behavior: transformation of inputs into outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal Structure** | Structure of a system in a white-box view: subsystems, relationships, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Divide a system into subsystems according to a selected principle. ≠ level-by-level decomposition (which follows levels of detail in sequence), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional Description** | Description of a system through its functions: what it does. ≠ modular description (through parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular Description** | Description of a system through its modules: its physical or logical parts. ≠ functional description (through functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial Description** | Description of a system through its layout and spatial relationships. ≠ modular description (through parts), ≠ drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost Description** | Description of a system through the allocation of costs across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-Down Modeling** | Build a model from general to specific. Start with the system as a black box, then add detail in sequence. ≠ detailed design, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of Detail** | Resolution at which a model describes a system. ≠ system level (position in a hierarchy of systems), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-Level Decomposition** | Divide a system into parts in order of increasing detail, without skipping levels. ≠ division, ≠ top-down modeling (the direction is from general to specific) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface Specification** | Artifact that describes how a system interacts with its environment: inputs, outputs, and modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation Hiding** | Model design principle: the interface does not expose details of the internal structure. ≠ encapsulation (a programming term), ≠ black box (a way of viewing a system) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable attribute of a system, such as an input, output, mode, or state. ≠ creator characteristic (specifically about a human agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Observed Value** | Observable value of a system characteristic at a given time. ≠ creator indicator (specifically about a human agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management method based on managing flow. ≠ Lean, ≠ Kanban | U.Method | (cites Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula alone, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Time for work to move from start to finish. ≠ cycle time, ≠ waiting time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ downtime | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Share of flow time that is touch time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Work in progress in the system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC steps: identify, exploit, subordinate, elevate, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (cites Goldratt) | formalized |
| **Constraint Trichotomy** | Three kinds of constraint: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | T/I/OE: accounting based on throughput. ≠ bookkeeping, ≠ management accounting | U.Method | (cites Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolve a conflict by uncovering hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (cites Goldratt) | formalized |
| **Negative Branch Reservation** | Check a proposed solution for adverse consequences. ≠ FMEA, ≠ risk analysis | U.Method | (cites Goldratt) | formalized |
| **Hidden Assumption** | Belief that links opposing positions and underlies the conflict. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale Independence** | Applicability of the systems approach at any scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-Anthropomorphism** | Avoid human-centered assumptions when describing systems. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems Approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | Biological system of a creator. The body, including the brain, carries it. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | Analogy for the creator as a system: Pilot + Machine. Mastery belongs to the Pilot. ≠ metaphor, ≠ actual race car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Point of focus for development that limits system progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction of a creator's development over time, from the current state to the desired state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of Civilization** | Direction of technoevolution as the context for an individual trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development Gate** | Transition point between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | Method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality Spectrum** | Range from fast (S1) to slow (S2) thinking. ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal Balance** | Stable characteristic that reflects harmony among four basic aspects of personality. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development Project** | Temporary activity aimed at developing oneself as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage Window** | Period in which a stage is open to mastery. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values Map** | Artifact that visualizes a creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role Map** | Artifact that visualizes a creator's current and intended roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that shapes SoTA and the direction in which a domain develops. ≠ aristocracy, ≠ nomenklatura | U.Kind | docs | formalized |
| **Self-Development Dashboard** | Artifact for monitoring the state of the three self-development dimensions and personal balance. ≠ report, ≠ diary | U.Work | docs | formalized |
| **Balance Diagnosis** | Assess the state of the three self-development dimensions and personal characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream Blockage** | Disruption to the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology Integration** | Capability to use technology effectively as an extension of oneself. ≠ digital literacy, ≠ being a geek | U.Characteristic | docs | formalized |
| **Value** | Behavioral invariant chosen from a worldview. Synonym: Value as a Principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. This row records a spelling variant in the Russian text. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active Leisure** | Recovery through deliberate action. Synonym: Active Recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator role that treats mastering methods and culture as the default stance. ≠ student, ≠ novice | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator role that turns uncertainty into a task through thinking. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator role that produces a work product by applying a method. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator role that extends the boundary of knowledge and advances SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator role that transmits culture and replicates the system. ≠ instructor, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | Meeting of preparedness and opportunity. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as Fuel** | Principle: recover through enjoyment rather than duty. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow Hose of Mastery** | Metaphor: one unmastered method restricts progress. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-Reach Level** | Metaphor: limit of what you can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding Levels (0–4)** | Scale for depth of understanding, from familiarity to physical embodiment. ≠ Bloom, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic Signal** | Observable sign of a system state that needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stuck State** | Lack of progress despite effort. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development Signals** | Observable signs of movement along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | State in which self-development dimensions or characteristics are out of proportion. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | Capability to maintain focus and context in the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | State of low free energy: the model of the world matches reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free Energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that drives action. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | Analogy for the part of the creator that directs action through thinking and decisions. ≠ personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater Metaphor** | Analogy for role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ Job Position** | Distinction: a role is a function in an activity; a job position is a place in an organization. ≠ synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | Point for checking progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Kinds of Attention Loss** | Classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline Stage** | One of the four phases of the creative pipeline. ≠ step, ≠ individual action | U.Kind | docs | formalized |
| **Execution Environment** | Context in which a method runs: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot Blind Spots** | Areas in which a creator does not recognize their own constraints. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five roles available at the same time: learner, intellectual, professional, researcher, and educator. The share of attention each receives changes. ≠ sequence, ≠ career, ≠ development trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path of increasing caliber: integration into society and career orientation → professional activity → organizational change → changing the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System Replication** | Transfer culture and methods to another agent. ≠ training, ≠ copying | U.Method | docs | formalized |
| **Social Stratification** | Differentiation between creators and consumers in the context of technoevolution. ≠ inequality, ≠ social classes | U.Episteme | docs | formalized |
| **Five Roles** | Classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Psychological Hygiene for Roles** | Method for protecting psychological well-being when switching roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest degree of command of a method: automatic, adaptable, and transferable. ≠ information, ≠ experience. ⚠️ Two meanings: (1) degree of mastery, as in “Mastery Degree”; (2) role of a part, as in “Mastery::Role” (FPF R9, A.2). Distinguish them when modeling. | U.Capability | docs, R9:43 | formalized |
| **Passive Rest** | Recovery through stillness and absence of exertion. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red Zone** | State of critical imbalance that requires immediate action. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | Analogy for the instrumental part of the creator: exobody + exocortex + AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other roles. ≠ personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the results of an action, used to adjust it. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of an activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Antifragility of Civilization** | Capability of society to grow stronger under disruption. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge Frontier** | Line between what is known and unknown in a domain. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information Hygiene** | Method for protecting attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase Diagnosis** | Determine the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connect an abstract concept to concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career Orientation** | Choose roles and a trajectory based on dissatisfactions. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive Hour of Attention** | Longest duration of focused work without a drop in quality. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **Single-Focus Rule** | Keep one active focus at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition Plan** | Artifact that describes how to move from the current stage to the next in steps. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Cultural Transmission** | Replicate practices and worldview in another agent. ≠ training, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline Audit** | Diagnose the state of all stages of the creative pipeline. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role Selection** | Identify the priority role for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition Criterion** | Testable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role Separate from Performer** | Distinction: the role is a function; the performer is a person. ≠ personality, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | Distinction: a problem is an uncertainty; a task is a defined action. ≠ synonyms | U.Episteme | docs | formalized |
| **Problem** | Uncertainty: an unstructured situation in which it is not clear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | Defined, structured situation with acceptance criteria. What to do is clear, but it is not yet done. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems Review** | Turn a problem into a task by asking four questions: why, what, how, and when. ≠ analysis, ≠ diagnosis | U.Method | docs 1-4 §1.05 | formalized |
| **Systems Review of the Self** | Apply the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ diagnosis | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Kind of activity defined by a role and a method: a flow with input, transformation, and output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work Management** | Coordinate the work stream with attention to the bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material Object ≠ Description** | Distinction in 4D ontology: the object exists over time; the description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ Product** | Distinction: activity is the process; the product is the result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ Information** | Distinction: mastery is the capability to do something; information is knowledge about it. ≠ competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a Tool** | Claim: thinking is a method for working with information, not a property. ≠ capability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = Modeling** | Claim: all thinking involves building and manipulating models. ≠ fantasy, ≠ analysis | U.Episteme | docs | formalized |
| **Method as Runtime** | Metaphor: a method is a program the organism executes. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory Project** | Temporary activity to design a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the Ground** | Create conditions for luck through skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning Uncertainty into a Task** | Method of the intellectual role: turn a problem into a concrete action. ≠ analysis, ≠ diagnosis | U.Method | docs | formalized |
| **Role Object** | Object of the activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race Car Feedback** | Diagnose the state of the creator system through external signals. ≠ reflection, ≠ assessment | U.Method | docs | formalized |
| **Scales of Attention** | Classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **Cult of SoTA** | Uncritical reverence for the leading edge of a domain. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool Perimeter** | Collection of tools a creator uses. ≠ set, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction Map** | Artifact that visualizes all dissatisfactions and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering Approach** | Method combining systems thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model Dependence on the Modeler** | Principle: a model reflects the modeler's worldview, not the object itself. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor Question** | Establish the meaning of a concept by asking “Description of what?” ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of Stages and the Competence Quadrant** | Principle: development stage and competence quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as Machine Code** | Metaphor: a worldview determines which operations of thought are possible. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Machine Code of Personality** | Deep beliefs that govern perception and distinctions that operate before conscious awareness. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four Forms of Text** | Classification of text stages: note → draft → seed → post. Each form has its own completion criterion and does not require the previous form to meet its quality standard. ≠ list of document kinds, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning method that assigns tasks to fixed calendar blocks. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic Time Accounting** | Track time through tools such as WakaTime without manual input to obtain objective activity data. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror Agent** | Environment agent that reflects the pilot's state without judging it, helping the pilot notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Brake Agent** | Environment agent with whom contact becomes less intense or less frequent and whose interactions require boundary management. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier Agent** | Environment agent that supports regular, in-depth practice through questions and feedback. ≠ mentor, ≠ supervisor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve in a plan, usually 20%, that keeps unforeseen events from derailing it. ≠ spare day, ≠ reserve of tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible Thinking** | Turn thinking into material artifacts, such as notes or drafts, that others can check and use. ≠ thinking only in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice Note** | Audio recording of a thought as it occurs, for later transcription and integration into the pipeline. ≠ generic audio recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Readiness for Methods** | Minimum set of practices, formerly the six elements of learner culture, needed to master any method. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. See “Learner Culture” / “Readiness for Complexity,” PD.FORM.147. | deprecated |
| **Leisure Log** | Artifact in a Pack that tracks the type and duration of leisure, enjoyment, and state. ≠ diary, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a strategy or method that include checking the result. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and Increments** | Development principle: combine small, repeatable steps into a pipeline for sustained growth. ≠ planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapt a plan based on the difference between planned and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman Criterion** | Rule: if you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly Audit** | Check the system of methods every month to prevent drift. ≠ crisis review, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-Leisure** | Short recovery activity of 5–15 minutes during the day to maintain the rhythm of work. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Micro-Decisions Aloud** | Say a micro-decision out loud (“I will do X”) to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimal System** | Basic set of methods necessary for the current development stage. It prevents premature complexity. ≠ basic skill set, ≠ starter pack | U.System | docs 1-2 §10 | forming |
| **Thinking Aloud** | Put thoughts into speech to clarify them without filtering them for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signals of gaps between current and desired states that provide energy to act. ≠ shortcoming, ≠ problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Speak to others to reach agreement, adapting what you say to the audience. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Stating a Decision Aloud** | Say a micro-decision out loud before recording it to detect resistance and make it clearer. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Social Environment** | Agents, conditions, and tools that influence a creator through patterns of interaction. ≠ social circle, ≠ surroundings in general | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive state without exertion or deliberate activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Micro-Decision Pipeline** | Sequence: input (decision) → process (action) → output (record) → feedback (check). ≠ process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Reframing the Interaction** | Change the context of an interaction with a brake agent by shifting topics, limiting time, or changing the format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context Switching** | Move between roles or activities. The switch has a cognitive cost, and a ritual helps manage it. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as Capture** | Write down an already formed thought, unlike Thinking in Writing, where the thought takes shape as you write. ≠ draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Strategy broken down into concrete steps over time: what to do and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Planned vs. Actual** | Compare the planned and actual results to make adjustments. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time Flow** | Direct time through protected slots and a Time Budget instead of spending it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery Protocol** | Procedure prepared in advance for when your state falls below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of connecting any abstract description to a specific physical situation. Key question: “What does this look like in the physical world?” ≠ abstract systems thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | Agent comprising a biological body and an exobody. For development tasks, use the operational projection “biological body ↔ IWE,” with IWE as a subsystem of the exobody. Synonym: Cyberperson. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Material Object** | Object that exists in physical space-time and that you can point to. ≠ description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking: identify the specific material object behind a description. | U.Method | PD.METHOD.035 | forming |
| **State Scale** | Measurable dimension for a creator's self-assessment of state from 0 to 5. | U.Characteristic | PD.METHOD.022 | forming |
| **Culture Audit** | Diagnose the current state of the six elements of learner culture to find gaps in the supporting practices. | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. PD.METHOD.020 Checking the Hygiene Minimum provides the weekly check of the basics. | deprecated |
| **Work Products as Traces of Thinking** | Material artifacts that record the thinking process and make it visible and checkable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a Thinking Tool** | Use speech to engage cognitive mechanisms that differ from writing: linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking Notes to SoTA** | Connect educational notes to the current state of knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of Methods** | Stable combination of methods that forms a personal self-development style. A gap in one method blocks the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Cross-Search Across Audio and Text** | Find a thought in a Pack regardless of whether you captured it in audio or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Convert a voice note into text for the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery Tracking** | Record leisure and state parameters regularly to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work Formulation** | Turn an idea into a concrete instance of work by giving it a name, a completion criterion, and a deadline (WP Gate). ≠ task formulation, ≠ planning | U.Method | docs 1-2 §4 | forming |
| **Focus Cycle** | Specific interval of focused work with a clear beginning, middle, end, and break. ≠ slot, ≠ interval alone | U.Method | docs 1-2 §2 | forming |
| **Draft as a Trace** | Intermediate thinking artifact. Completion criterion: “Do I understand what I think?” ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for Thinking** | Read with pauses, capture thoughts, and make connections to turn what you read into a knowledge structure. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels the work product and internal information streams. Leisure replenishes it, and work consumes it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE Perimeter** | Boundary within which the pilot has full control over IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | Principle of owning IWE infrastructure: data and processes remain portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE Machine** | Infrastructure that hosts IWE: devices, repositories, Packs, backups, and the development environment. ≠ IWE (the environment), ≠ equipment without processes | U.System | DP.IWE.010 | formalized |
| **Security Culture** | System of practices the pilot uses to protect IWE data and processes from loss and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transform data into a format that cannot be read without the key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double Check** | Verify a decision by checking it twice. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life Strategy** | Long-term development plan with a horizon of at least five years that covers all roles and directions. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stuck at a Stage** | The creator does not move to the next learner stage even though the conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Set of six measurable characteristics of a cyberperson, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive Leisure** | Consumption without recovery, such as scrolling or watching series without reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five Machine Roles** | Functional roles of IWE: storage, processing, planning, communication, and amplification. ≠ tools, ≠ software functions | U.Kind | docs 1-1 | forming |
| **State of the Art (SoTA)** | Leading edge of knowledge and practice in a particular domain. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery Pillar** | One of the key elements of the recovery system: sleep, movement, nutrition, and leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Supertask** | Ultimate personal goal that gives meaning to all other tasks. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal Profile** | Description of the desired state across six directions on a 5–10-year horizon. ≠ résumé, ≠ vision of a desired state | U.Kind | docs 1-1 | forming |
| **Worldview Phase** | One of five positions on the worldview arc: “I do not know why” / “I can change” / “I am a system” / “My environment affects me” / “The world is a system, and I act within it.” ≠ learning stage, ≠ mood | U.State | docs 1-1 | forming |
| **Personal Characteristic** | Measurable attribute of personality as a system: systemic awareness, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in Depth** | System for preventing drift through several independent mechanisms operating at once. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically record elements of the environment and classify them by kind of influence. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Conditions of interaction that determine the effect an environment agent has. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Micro-Decisions** | Small, iterative steps instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 §8 | forming |
| **Influence Minimization** | Manage the boundaries of contact with a brake agent so methods remain effective. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Set of Methods** | List of methods that does not account for the relationships between them. ≠ system, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative Feedback** | Influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive Feedback** | Influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Become aware of your state and actions through feedback from outside. ≠ introspection, ≠ thinking | U.Method | docs 1-2 §7 | forming |
| **Focus Rotation** | Once you master a bottleneck method, move to the next constraint. ≠ multitasking, ≠ switching | U.Method | docs 1-2 §10 | forming |
| **System of Influences** | Pattern of interactions that strengthens or weakens a creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | Status indicating how current a claim is, plus a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence Transformation** | An agent shifts from one functional type to another when the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | Support for regular, in-depth practice through external influence. ≠ assistance, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological Integrity Checklist** | Check that the Pack, the methods, and the pilot's practice agree. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method Bottleneck** | Specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis Effect** | Reject new data because it conflicts with established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time management method: 25 minutes of work followed by a 5-minute break. ≠ time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline Stages** | Sequence of phases that turn knowledge into a work product. ≠ plan, ≠ project steps | U.Kind | docs 1-2 | forming |
| **Delayed Retelling** | Check what you retain by reproducing the material after one or two days without consulting the source. Synonym: Echo Test. ≠ reading summary, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Write without editing to get past a block in thinking. ≠ draft, ≠ diary | U.Method | docs 1-2 | forming |
| **IWE as a Thinking Environment** | IWE function that creates conditions for high-quality thinking: quiet, context, and agents. ≠ tool, ≠ repository | U.System | docs 1-2 | forming |
| **Checking Understanding Through Speech** | Explain aloud to find gaps in understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-Righting Toy** | Metaphor for resilience: the system returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE function that visualizes environmental influences so you can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE and the Strategic Assistant** | IWE function that supports strategic thinking through agents and protocols. ≠ task planner, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a Planning System** | IWE function that combines planning cascades and directions into one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Getting Stuck as a Diagnostic Signal** | Lack of progress signals a bottleneck to diagnose, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that affect the quality of thinking and decision-making. ≠ conditions alone, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of Influences** | External factors in the environment that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive Feedback** | Environmental signal that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative Feedback** | Environmental signal that corrects a departure from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | Multiplication of a result through a favorable environment. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence Minimization** | Reduce exposure to harmful environmental factors. ≠ isolation, ≠ ignoring | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately examine experience to learn from it. ≠ self-criticism, ≠ diary | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic audit of methods, habits, and resources. ≠ planning, ≠ revision | U.Method | docs 1-2 | forming |
| **Influence Transformation** | Turn a neutral environmental factor into an amplifier for development. ≠ neutralization, ≠ change of environment | U.Method | docs 1-2 | forming |
| **Set of Methods** | Personal combination of nine self-development methods selected to suit a style. ≠ list of practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus Rotation** | Switch between development directions in sequence to prevent imbalance. ≠ multitasking, ≠ planning | U.Method | docs 1-2 | forming |
| **Drift Prevention** | Check the system regularly to prevent it from drifting away from the chosen style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE Method Amplification Table** | Matrix mapping each method to how IWE amplifies it through agents, templates, or rituals. ≠ methodology, ≠ list of tools | U.Kind | docs 1-2 | forming |
| **Ontological Integrity Checklist** | List of checks for verifying that the concepts and methods in a Pack are consistent. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Informational Reading** | Read for facts and navigation rather than deep understanding. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question Rule** | Active reading method: stop and ask a question about what you read. ≠ taking summary notes, ≠ annotating | U.Method | docs 1-2 | forming |
| **Macro-Leisure** | Recover by stepping away from work for at least half a day. ≠ vacation, ≠ weekend by default | U.Method | docs 1-2 | forming |
| **Meso-Leisure** | Recover through regular activities outside the work context that last one to three hours. ≠ break, ≠ hobby treated as work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: Two Wings of Flight** | Metaphor: planning provides tactics, and strategizing provides direction. They are inseparable but not the same. | U.Episteme | docs 1-2 | forming |
| **Domain** | Subject area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Architecture decision that records context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent role that helps users find their way through a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent role that identifies system state and bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol for an agent to interact with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP Server** | Software module that gives an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Separate contexts across agents to prevent cross-contamination. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context Contamination** | Unwanted spillover from one task's context into another that distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer-review** | Check a result through an independent agent with an isolated context. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Capability to trace a decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Perform familiar actions without conscious control. ≠ flow state, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest cycle of action, result, and closure. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open Loop** | An ORZ cycle starts but does not reach a result or close. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work product of week planning: allocation of 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Record a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary that, when breached, creates confusion that cannot be resolved. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Regular audit and adjustment of the system. ≠ repair, ≠ one-time check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Perform several tasks as if simultaneously, losing efficiency on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work product brought forward from a previous session so work can continue. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate Result** | Artifact that captures the state of an unfinished ORZ cycle so work can resume later. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that determines how many ORZ cycles an agent can run in parallel without losing quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical Time** | Irreversible resource of 168 hours a week that is not subject to bankruptcy. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of maximum efficiency under given resource constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget Exhausted** | State in which investing more time in the current ORZ cycle no longer pays off. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-Threshold State** | Mode of functioning in which an agent's decision quality drops to a critical level. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Run multiple ORZ cycles at the same time while preserving quality by separating their contexts. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context Switching** | Cost of moving between task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Anti-pattern** | Common solution that seems right but leads to predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive Crash** | Sharp drop in thinking quality due to overload or resource depletion. ≠ error, ≠ failure | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Operational work unit with fixed timing and hard boundaries that do not allow interruption. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth nature of IWE: mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second nature of IWE: mode for coordination, planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formalized sequence of steps for producing a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol Testing** | Check that a protocol works with real data before adopting it. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP Design** | Design the interface through which an agent interacts with external tools using MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call Parameters** | Arguments passed to an MCP server to specify the request. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error Handling** | Respond to failures in the agent ecosystem without losing context or compromising integrity. ≠ ignoring failures | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematically check actual state against declared state. ≠ control, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift Control** | Detect early departures from a system's desired state. ≠ monitoring, ≠ alert | U.Method | docs 1-3 §7.05 | formalized |
| **IWE Evolution** | Gradual development of the creator's infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that remains true through any system change. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberate transformation of a system element while preserving invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that specifies a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Classification unit for a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite state machine: model of agent behavior in terms of discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change of agent state when the transition conditions in an FSM are met. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an epistemic graph that represents a concept or claim. ≠ thesis, ≠ fact | U.Episteme | docs 1-3 §9.03 | formalized |
| **Edge** | Connection between vertices in an epistemic graph that records a dependency. ≠ reference | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records a choice among alternatives and its rationale. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution Economy** | Assess agents' contributions by measurable results rather than time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period in which the system checks a contribution before recognizing the result and awarding “shares.” ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Send a request to several agents in parallel to collect alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediary agent that routes requests between the user and the language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Direct a request to the most suitable agent or tool in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual Boundary** | Line that thinking draws between two concepts. It does not occur in nature. Breaching it creates confusion that cannot be resolved. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of knowledge about how to act in a domain: principles, theory, and foundations. ≠ method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capabilities, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems Approach 1.0** | Classical paradigm: the system is an object in the physical world and exists independently of the observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems Approach 2.0** | Stakeholder-interest paradigm: a stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems Approach 3.0** | Scale-independent, non-anthropomorphic paradigm: regularities hold at any scale, and systems do not resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | Property of a system that cannot be reduced to the sum of its parts. Removing or changing a part changes the whole unpredictably. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | Hierarchical organization: each system is a supersystem to its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal Development Environment** | Creation system around a creator: space, tools, rituals, and relationships together create conditions for growth. ≠ surroundings, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-Development** | Change the structure of the self as a system by transforming personality, mastery, or environment rather than accumulating elements. ≠ self-education, ≠ skill building | U.Process | docs 1-4 §9.06 | formalized |
| **Three Streams** | Model of personal life as three interconnected streams: work products, information, and energy. Blocking one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | Acting system that sets or accepts goals, plans and performs actions, and brings in resources. A person, AI agent, team, or organization can act as an agent. Agency is the assignment of an agent role to a system, not a separate type. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Principle for resolving contradictions: if a Pack and its downstream systems diverge, the Pack is authoritative and the downstream systems must be updated. Synonym: Source-of-Truth. | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework, the core of the FPF library. It presents methods for solving complex problems, expanding capabilities, and developing further as patterns. In the IWE source hierarchy, it sits above SPF and Packs. ≠ principles of a single domain (the Pack holds those) | U.Episteme | FPF (Readme); Pack → SPF → FPF (Pack CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the Machine's current state (Pack, agents, and automation) and the pilot's intentions. Drift is inevitable because context changes faster than the Pack is updated. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Pilot Intent** | Direction the pilot sets for the Machine: which methods to use, which standards to follow, and which goals to pursue. ≠ drift (drift occurs when intent stays the same and the Machine changes without alignment) | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge Base** | Repository that archives information but does not transform it during work. ≠ IWE, ≠ Pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological Integrity** | Pack state in which each concept has one definition and one location. Homonyms have explicit qualifiers, contradictions between sections are resolved through SoT, each concept has a path to FPF, and duplicates are found and removed. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | Role that automatically computes a stage. It uses events such as commits, completed tasks, logged time, and Pack updates to calculate the pilot's behavioral characteristics without interpreting them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a Note Repository** | Use the Pack repository to store structured educational notes. Place notes in directories and link them to methods, forms, and the SoTA section. ≠ archive of notes in apps | U.Method | docs 1-2 §3.07 | formalized |
| **Signs of Disquiet** | Signals of a gap between the current and expected states of a system, such as frustration, irritation, or fatigue. They are the emotional form of dissatisfactions. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-Intention Cycle** | Motivational subsystem of thinking mastery: seven steps from recording the current state and comparing it with the desired state to checking the action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Life Cycle** | Evolution of a system over time: a sequence of states from emergence to disappearance. Life Cycle 1.0 is a waterfall of linear phases. Life Cycle 2.0 is a spiral of feedback cycles. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Change in the structure of the self as a system: a new program, roles, boundaries, and streams. A qualitative leap, not quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a System** | Person viewed as a system with subsystems. Each level has its own function, boundary, and relationships to other levels. ≠ personality | U.System | docs 1-4 §6.06 | formalized |
| **Four Types of Description** | Classify system descriptions by the question they answer: functional (what it does), modular (what it consists of), spatial (where it is), and cost (how much it costs). ≠ four kinds of system | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy vs. Resource** | Distinction between constraints: policies arise from rules, procedures, or beliefs; resource constraints arise from shortages of time, people, or money. ≠ “not enough resources” as the default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict Resolution** | Theory of Constraints method: uncover a hidden assumption shared by both sides to find a solution that satisfies both without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent Model** | Formalization of an agent: functional decomposition along two axes (biological/external × physical/mental functions) and modular decomposition (biological body + exobody). ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map (3×2 matrix + foundation + horizon) that integrates Pack formalizations to describe how a creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **States of Bodily Support** | Five states of bodily support: standing, balancing, falling, braking, and landing. Each has background responses. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relationships Between Kinds

| Subject | Relationship | Object | Example |
|---------|-----------|--------|--------|
| Method (M) | produces → | Work Product (WP) | PD.METHOD.001 → PD.WP.001 |
| Failure Mode (FAIL) | disrupts ← | Method (M) | PD.FAIL.001 ← PD.METHOD.001 |
| Characteristic (CHR) | describes → | Role (ROLE) | PD.CHR.001 → PD.ROLE.001 |
| State (STATE) | is determined by ← | Characteristic (CHR) | PD.STATE.001 ← PD.CHR.001 |
| Formalization (FORM) | structures → | Role (ROLE) | PD.FORM.001 → PD.ROLE.001 |
| Architecture (ARCH) | contains → | Role (ROLE) | PD.ARCH.001 → PD.ROLE.* |
| Architecture (ARCH) | contains → | Characteristic (CHR) | PD.ARCH.001 → PD.CHR.001 |

---

## 4. Kind Hierarchy

```
Creator (PD.ARCH.001) — object of description
├── Characteristics (CHR) — stable attributes
│   ├── Agency
│   ├── Personal Scale
│   └── Composure
├── States (STATE) — temporary modes
├── Roles (ROLE) — positions in activities
│   ├── Learner (PD.ROLE.001)
│   ├── Intellectual (PD.ROLE.002)
│   ├── Professional (PD.ROLE.003)
│   ├── Researcher (PD.ROLE.004)
│   └── Educator (PD.ROLE.005)
└── Formalizations (FORM) — descriptive structures
    ├── Development Programs (PD.FORM.001)
    ├── Development Directions (PD.FORM.002)
    ├── Learner Stages (PD.FORM.003)
    └── Cognitive Layers (PD.FORM.004)
```

---

## 5. Cross-Pack Relationships

| Concept in This Pack | Related Pack | Concept in the Related Pack |
|--------------------|---------------|-------------|
| Indicator (input/derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — indicators keep the digital twin in sync |
| Role in an activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | Path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author decided to revise the Three Streams model and rename PD.METHOD.023 to reflect two streams with energy as a resource. Readiness for Complexity became a description (U.Episteme, forming). Learner Lifestyle, Learner Culture Audit, Readiness for Methods, and Culture Audit were marked as withdrawn. The Six Outcomes of Personal Development (LR) were merged with the Hygiene Minimum (description, PD.FORM.001 §3). The pack author has yet to confirm the wording.

> On 16 December 2026, the Pack added the distinction from the withdrawn PD.METHOD.066 as a glossary entry. It is not ready for the Method Library until checked against the talk recording.
> On 16 December 2026, the entry retained the wording from the former PD.METHOD.066, restored the full phrase “see where it takes you,” and labeled the motivation contrast as the agent's paraphrase. The release condition applies to the Method Library. The pack author has yet to confirm the wording.

