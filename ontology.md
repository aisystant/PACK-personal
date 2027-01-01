# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of entity kinds, key concepts, and relations for the PD pack.
> Each concept has a parent concept from the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> The pack uses base kinds from SPF and extended kinds that the pack defines.
> The **FPF Concept** column is required. It gives the parent concept from the base SPF ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF Concept | Definition | ≠ (What It Is Not) |
|-----|-----|-------------|-------------|-----------------|
| `M` | Method | U.Method | A description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work Product | U.Work + U.Episteme | An observable result of applying a method. It exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure Mode | — (SPF-specific) | A common misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | A conceptual boundary. Crossing it creates confusion that cannot be resolved | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | A navigation structure that shows relations between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | A measurable dimension for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA Annotation | — (SPF-specific) | The status of a claim's currency and a criterion for reviewing it | ≠ literature review |

### 1.2. Extended Kinds (Defined by This Pack)

| Code | Kind | FPF Concept | Definition | ≠ (What It Is Not) |
|-----|-----|-------------|-------------|-----------------|
| `ARCH` | Architecture | U.System + U.Episteme | An architectural description of the creator model, including its layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | A function a creator performs in a particular activity context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | A temporary mode in which a creator operates | ≠ characteristic (stable), ≠ learning phase |
| `FORM` | Formalization | U.Episteme | A conceptual description of a structure, such as a program, direction, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | A category that identifies a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain Glossary

> Key domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The **Parent Concept (SPF)** column is required. It gives the universal concept from the base SPF ontology that the domain term falls under.

| Term | Definition | Parent Concept (SPF) | Related To | Status |
|--------|-------------|---------------------------|----------|--------|
| **Creator** | The object of description that bears measurable attributes such as agency and personal scale. It is an engineering object, not a specific person | U.System | PD.ARCH.001 | formalized |
| **Creator characteristic** | A stable, measurable attribute of a creator, such as agency, personal scale, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | A temporary mode in which a creator operates. The current set of characteristics determines it | U.Flow | PD.STATE.001 | formalized |
| **Role in activity** | A functional position of a creator, such as agent, analyst, mentor, or architect. One person can perform different roles | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | An agent's capability to achieve results reliably. It is not information, a description, or a skill | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | The procedural layer of knowledge: an automated sequence of actions. It is part of knowledge, not all of it | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's overarching framework for interpretation: ontology, values, and methods. It resides in the agent, not in a repository | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | A method for recording time spent to analyze how the creator invests attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | An observable or calculated sign of a creator's state. It can be quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | A conceptual structure for describing programs, directions, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time investment** | Directing time toward activity that yields a return, such as growth, knowledge, or a product. ≠ time expenditure (loss without a return), ≠ Time Accounting (recording time) | U.Method | PD.METHOD.001 | formalized |
| **Time expenditure** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five classes of work** | A classification of activity into five categories: ongoing, temporary, important, current, and urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected slot** | A time block that the creator skips rather than reschedules. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (application to the daily development slot) | formalized |
| **Time Budget** | A planned allocation of the week's 168 hours across activity categories. ≠ a record of actual time spent, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work followed by a mandatory break. ≠ timer alone, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | A Pomodoro that adds a reward for completion to reinforce motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | A trigger that starts a slot by specifying a role, a method, and a work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | A tool that automatically tracks time in a development environment. ≠ manual time accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed recall. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for information** | Consuming large amounts of text quickly without pausing to think or capture insights. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Educational note** | An artifact from slow reading that captures a thought through distinctions. ≠ quotation, ≠ reading summary | U.Work | docs 1-2 §3 | formalized |
| **Draft** | An intermediate form of Thinking in Writing, not intended for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause rule** | Stop after reading to reflect and capture a thought. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection rule** | Connect new knowledge with existing knowledge when capturing it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop moment** | A point at which the creator deliberately chooses whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo test** | Retell the material after 1–2 days to check how well it has been learned. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-language check** | Validate understanding by explaining the material in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery as a method for sustaining the creator's system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active recovery** | Recovery through intentional activity, such as walking, sports, or creative activity. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned leisure** | A recovery system at three levels: micro, meso, and macro. ≠ occasional rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of acting, or how we do something.<br>For example, freestyle and breaststroke are swimming methods. Instead of asking “How are you swimming?” we ask “Which method are you using to swim?”<br>A Professional knows the methods they use to do their work.<br>A method specifies how to act. A system in a role performs the work. Do not say “the method did X.”<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner culture** | Practices or methods that the learner treats as the norm. They enable access to SoTA: a protected slot, a weekly attention budget, entry and exit rhythms, recovery, and work products as traces of thinking. ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery degree** | A classification of the level of mastery: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::role** | The role of a part of the organism, brain, or exocortex that enables the system to perform work using a method. ≠ mastery degree, which describes quality rather than function. FPF allows mastery to be both a role and a characteristic. Distinguish them when modeling | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention economy** | An approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck method** | Focus development on the one method that limits progress. ≠ Planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | A small iterative step instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → reflection → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | A process of gaining understanding by putting thoughts into writing. ≠ recording an already formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | A partially developed text between the draft and publication stages. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | The final work product of Thinking in Writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Writing without stopping or censoring yourself to overcome a block. ≠ draft, ≠ diary | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | The transition from thinking to a work product, with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | A process of gaining understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks gaps in understanding. It is the opposite of plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environment agent** | A functional role in a system of influences: amplifier, brake, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Designing a setting for influence by choosing agents, conditions, and tools. ≠ adaptation, ≠ an environment formed by chance | U.Method | PD.METHOD.007 | formalized |
| **Environment audit** | An inventory of how the environment influences the creator, organized by agent type. ≠ introspection, ≠ peer assessment | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | An artifact from an environment audit: a table of agents × types of influence. ≠ friend list, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | A direction for development that the creator chooses based on values and dissatisfactions. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | A direction of action that follows from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | A signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing Headquarters** | An operating system that performs Strategizing in IWE using PD.METHOD.008. It combines a person who owns the decisions, a configured AI environment, and a physical workspace ready for use. A stable procedure connects them: prepare, approve, and save decisions about direction and plans. ≠ method (the method describes how; the headquarters is one implementation), ≠ strategizing session (an episode of its work), ≠ records (plans or minutes), ≠ strategist or planner (roles assigned within it), ≠ external services it uses | U.System | PD.METHOD.008 | forming |
| **Between-session headquarters work** | Work that Strategizing Headquarters performs between sessions. It carries out the approved plan and prepares facts for the next session: it collects facts continuously, the person makes quick decisions within the plan, and overnight preparation supports Closing and Opening. The person changes direction, priorities, and strategy only during a session. ≠ strategizing session (a time-bounded episode in which the person can change the plan), ≠ ORZ beat (a single, partly automated transition), ≠ plan (the description that guides execution) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | The point to focus development on because it limits the system's progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work stream** | The movement of tasks through the creator's system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value stream** | The movement of meaning and results to the recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Breaking down a strategy into concrete steps over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | An expectation about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | The difference between planned and actual results that informs adjustments. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Learner Planning Cascade** | A hierarchy of plans from the year down to the day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-priority rule** | Limit active areas of focus to three or fewer to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal self-development style** | A person's combination of methods that forms a stable pattern. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development stage** | A classification of a creator's personal scale and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Quick pleasures** | An anti-pattern: seeking recovery through an immediate dopamine reward without investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 state scale** | A self-observation tool for measuring productive state. ≠ medical diagnosis, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Righting protocol** | A recovery procedure for when the creator's state falls below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive state** | The creator's target operating mode, measured on a 0–5 scale. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview arc** | Five worldviews along the development trajectory: “I do not know why” → “I can change” → “I am a system” → “My environment influences me” → “The world is a system, and I act within it.” ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Worldview arc phase** | One of five positions on the arc: the worldview through which a person interprets reality at that point. ≠ learning phase, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | A project and method for developing oneself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systems view of the world** | A strategy for seeing the world in terms of systems: objects, relations, boundaries, and levels. ≠ systematicity, ≠ analytical ability | U.Episteme | PD.FORM.136 | formalized |
| **Activity outlook** | A characteristic that measures the breadth of activity types a person is familiar with. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal caliber** | The largest scale at which a system the person creates operates. The five scales are personal → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ activity scale (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | A community of people with the agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | The capability and willingness to initiate change at the scale of the system and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four grounds for action** | A distinction about what guides the choice of an action: “want to” — personal comfort and satisfaction; “can” — Brownian motion, “wherever it ends up, it ends up”; “need to” — aiming, a design decision, Victorian discipline; “do out of habit” — culture, “one more thing people do in projects.” The grounds do not map to stages. Do not release this entry to the Method Library until someone checks it against the talk recording. ≠ method (there are no steps), ≠ motivation | U.Episteme | PD.FORM.087 §8c (formerly PD.METHOD.066, withdrawn) | forming |
| **Life mastery** | The methods for managing one's own life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | A state a person creates by resolving dissatisfactions or by being confident that they will resolve them soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Great idea** | An idea on a large scale that sets a direction for long-term development. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means an agent can use to achieve goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | A systems model of a person as an agent: their desires, capabilities, and resources. ≠ person (biological), ≠ role (functional) | U.System | PD.FORM.118 | forming |
| **Society** | A scale at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (apparatus of government) | U.System | PD.FORM.119 | forming |
| **Humanity** | The largest system scale: all humans as a species, connected by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | An orientation that an agent deliberately creates to guide action and connect personal experiences with creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | An agent's capability to use a stop moment to reconsider a choice in light of more information. ≠ arbitrary action, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Apply a method in real activity, get feedback, and develop a skill. ≠ theory, ≠ one-time action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberately pass a worldview, including metamodels, principles, and values, from one generation to the next. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | A system that passes on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ neighbors | U.System | PD.FORM.125 | forming |
| **Community** | A group of like-minded people who share interests and activities. It provides an environment for exchanging knowledge and creating together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | A personal knowledge management environment: IWE, the pack, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | A map of 16 transdisciplines that serves as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | A discipline that cuts across all areas of knowledge. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking tool** | A method or model from a transdiscipline that applies to any object and yields a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a status)** | The status of a claim's currency and a criterion for reviewing it. ≠ literature review, ≠ fashionable trend | U.Episteme | SPF-specific | formalized |
| **Dual gate** | The Attestor (bh) and the Diagnostician (cp) provide two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six elements of learner culture** | A classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. See the entry practices in PD.FORM.147, section 4 | deprecated |
| **Readiness for complexity** | Learner culture as a condition for taking on complexity: practices a learner needs to master complex methods. This is the same concept as “Learner culture.” ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence quadrant** | Four stages of mastery: unaware and unable → aware and unable → aware and able → able without conscious effort. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (citing Burch) | formalized |
| **Learner lifestyle** | Self-development as a norm, not a project. ≠ Daily Routine, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not define this concept, and the former method 021 is withdrawn | deprecated |
| **Development slot** | A fixed block of time dedicated to self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-regulation** | The skill of noticing a change in state before it drops below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Disutility of work** | An explanation of procrastination that compares gain with cost. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner culture audit** | Assess the state of the six elements on a 0–10 scale. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. Use PD.METHOD.020, Checking the Hygiene Minimum, for the weekly baseline check | deprecated |
| **Hygiene minimum** | Six outcomes of Personal Development (LR): a development rhythm, “I am my own customer,” balance and resources, getting unstuck, organization and noise reduction, and the exocortex and modeling. Check them with PD.METHOD.020. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six outcomes of the LR program** | A description of the six Personal Development program outcomes. This is the same concept as “Hygiene minimum” above. Check the outcomes with PD.METHOD.020. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a principle** | An invariant of behavior, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching goal** | A long-term direction beyond what the creator can attain. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | A free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's principle of optimism** | “Everything that is not forbidden by the laws of physics is possible.” ≠ positive thinking, ≠ technocracy | U.Episteme | (citing Deutsch) | formalized |
| **Fast thinking (S1)** | Intuitive, automatic thinking that uses heuristics. ≠ emotions, ≠ reflexes | U.Episteme | (citing Kahneman) | formalized |
| **Slow thinking (S2)** | Analytical, deliberate thinking that requires substantial resources. ≠ reflection, ≠ philosophy | U.Episteme | (citing Kahneman) | formalized |
| **Memetics** | A discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | A unit of cultural transmission: an idea, a behavior, or a style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technologies, not genes. ≠ progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | A physical extension of a person: clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (cyberperson) | formalized |
| **Six cybercharacteristics** | A classification: agency, intellectual development, stress resilience, resource capacity, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge compilation** | Integrate knowledge into a worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car audit** | Diagnose the components of the Race Car: the Pilot, the Machine, and their connections. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Cognitive resonance** | A sign of productivity: a state of full immersion in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Conceptual guidance of attention** | Use concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three self-development domains** | Three distinct areas of self-development, each with its own object: biological (organism), personal (personality), and activity (mastery). They are different by design: they describe three ways to work on oneself, not parts of one system. ≠ body, spirit, and soul, ≠ three-level model | U.System | docs (cyberperson) | formalized |
| **Cybercharacteristic** | One of six measurable attributes of a cyberperson. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two streams and energy as a resource** | The two streams carry work products and internal information, respectively. Internal information has learning and memory tracks. Energy supports both streams, and the creator checks it first. Formerly “Three streams of personal life.” ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Check energy once a week. Then find one bottleneck in one of the two streams and set one rule. A week later, count the results that met the acceptance criteria. Formerly “Managing three streams.” ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ neatness | U.Characteristic | docs 1-3 | formalized |
| **Systems awareness** | The capability to see systems and their structure. ≠ analytical ability, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment (IWE): an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five natures of IWE** | A classification: workshop, Iron Human, avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ application features, ≠ five kinds of IWE architecture (ISO 42010). The order is work → life → learning | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | The first nature of IWE: an environment for getting everyday work done. It does not teach. It helps the person do the work more precisely and quickly. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | The second nature of IWE: an augmenting suit. The pilot and IWE form a new system that greatly amplifies what the pilot already does. ≠ avatar (connection to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | The third nature of IWE: a personal IWE acts as a node that connects the pilot to something larger, such as community methodology, organizational knowledge, or a shared endeavor. ≠ Iron Human (amplification of the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | The fourth nature of IWE: an environment the pilot cultivates. It does not come ready to use. It grows with investment and deteriorates without care. ≠ Iron Human (amplification), ≠ the Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | The fifth nature of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-nature model called it the “Mentor.” ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | A semantic framework that bounds the conceptual space of a domain. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | A downstream system that uses a pack's concepts and introduces no domain concepts of its own. Examples include a specific project, program, bot, or course. It operates at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as levels)** | Levels of principles: zeroth — ZP (Zeroth Principles); first — FPF (First Principles Framework); second — domain principles in a pack, structured according to SPF (Second Principles Framework); third — DS (Downstream System). Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack manifest** | The root document of a pack. It specifies its boundary, entities, and relations. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack entity** | The kinds of pack entities: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, and QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document family** | A group of documents of the same kind in a pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | A reusable pattern for creating a work product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | A medium that carries knowledge and results from an action performed during work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architecture Decision Record)** | A record of an architecture decision, including its context and consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assess an architecture decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | A protocol that integrates LLM agents with tools. ≠ API, ≠ SDK | U.System | (citing Anthropic) | formalized |
| **Agent type** | A classification: script vs. agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | A contract for connecting a new agent to IWE. ≠ onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent perimeter** | The boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context isolation** | Keep agents' contexts separate to prevent contamination. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton mode** | AI amplifies the pilot rather than replacing them. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (anti-pattern)** | The LLM acts without the pilot's involvement. This is the opposite of an exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Substitution** | The opposite of delegation: AI does the work, and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive independence** | A test: “If I remove AI, do I still have the skill?” ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | The basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Attention architecture** | A system for managing attention through roles, signals, and priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Emergency stop** | A pre-action gate: a check before acting. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check conditions before starting an action. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance criterion** | A property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture knowledge in a pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extract patterns and principles into a pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (pack entity D)** | A document kind that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | A recurring regularity that can be identified as a class. ≠ trend, ≠ law | U.Kind | Capture-to-Pack | formalized |
| **Multi-agent operation** | Use several models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward delegation** | Pass a task from a more capable model to a less capable model. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Parallel sessions** | Run sessions with different agents in parallel. ≠ multitasking, ≠ switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (anti-pattern)** | Switch chaotically without carry-over. ≠ parallel sessions, ≠ parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time multiplier** | The sum of closed work products divided by WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work product budget** | The time allocated to a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus work product** | A kind of work product that requires at least one hour of deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | The overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular upkeep of IWE using a pattern journal. ≠ backup, ≠ audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern journal** | A maintenance artifact that records recurring patterns. ≠ log, ≠ diary | U.Work | DP.M.008 § 12 | formalized |
| **System evolution (four questions)** | A daily review: What works? What does not? What is new? What should go? ≠ retrospective, ≠ reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop List** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Prepare all materials before starting work. ≠ Planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift-detection** | Check for divergence between a pack and a DS. ≠ diff, ≠ audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit or post-tool. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Machine feedback** | A signal that the actual result differs from the expected result. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context window** | The size of the LLM input in tokens. ≠ memory, ≠ cache | U.Characteristic | (cited LLM) | formalized |
| **Prompt** | An instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cited LLM) | formalized |
| **Context Engineering** | Design context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | A stable creator characteristic: the capability to formulate a task, break it down, and retain context. ≠ erudition, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **Awareness of AI delegation boundaries** | The capability to maintain clear, justified boundaries between what AI handles and what remains a personal responsibility. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four boundaries of AI delegation** | Four areas where delegation causes significant losses: competence, decisions, public voice, and close relationships. ≠ technical limitations | U.Episteme | PD.FORM.110 | forming |
| **Five cultural shifts of the AI era** | Changes in intellectual work culture: formalize intent, orchestrate agents, extract lessons from experience, work in parallel, and design the environment. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly “Three skills for managing AI”) | Define the task, provide feedback, and keep the goal in view. These management skills also apply to working with AI. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A prompt is an artifact that gives a thought external form. Thinking is the ability to ask a question, break it down, and hold context. Develop the thinking, not the prompt | A.7 Distinction | D.168 | forming |
| **Epistemic graph** | A knowledge graph with epistemic_status. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | The standing of a claim as a hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems Thinking** | A tool for analyzing systems through concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (transdisciplinary)** | A basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System boundary** | The dividing line between a system and its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System environment** | The systems outside the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | The appearance of properties in the whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System scale** | A scale in a hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional object** | An object that its function, rather than its structure, defines. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical object** | The material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | A functional position in a system, defined by what needs to happen. It does not depend on the role performer. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job position** | An organizational unit that ties authority and responsibility to a position in the structure. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role performer** | The specific person or agent that performs a role at a given time. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System function** | The desired action or result that explains why a system exists. It answers “Why?” ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System composition** | The set of components and relations. It answers “What is it made of?” and describes how the system implements its function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional approach** | An analysis and design method that defines the function first and uses it to select the components. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System partitioning** | A decision about how to decompose a system into parts based on function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Element composition and proportions** | The identified parts and their relative proportions. Emergent properties depend on those proportions. ≠ list, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System naming** | Assign a name that identifies the system's function and separates the system from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a boundary** | The mechanism by which a name distinguishes what belongs to the system from what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System embodiment** | The physical existence of a system in space-time. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System description** | A mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | A representation of a possible state of the world. It always describes a specific material object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System documentation** | An artifact that records a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-way distinction** | Distinguish three levels of a system's existence at once: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-based description** | Describe a system through its role in an activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of use** | How a system is used in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction modules** | A system's external interfaces. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Subject of interest** | The part of a system that a role attends to. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role interest** | An interest that follows from the role, not the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority of one system aspect over another based on a role. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | A role with an interest in an object. That interest shapes the boundaries and properties of the system. ≠ user, ≠ client | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a system must provide to sustain existence. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | A verifiable statement about a property of a system. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **System constraint** | A condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | A role that identifies opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Visionary** | A role that formulates the description of a system before it exists physically. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial hypothesis** | A testable statement about a system of interest: who it is for, what properties it has, and how to test it. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | A design role that creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | A role that organizes resources. ≠ administrator, ≠ leader | U.RoleAssignment | docs | formalized |
| **Enterprise architect** | A role that designs an organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development director** | A role that manages the evolution of a system. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organization designer** | A role that creates organizational structures. ≠ reorganizer, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | A result handed over to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service** | A service contract with acceptance criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creator system** | A system that creates the system of interest. ≠ factory, ≠ role performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational unit** | A structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational role** | A function that an organizational unit performs in the creator system. ≠ job position, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | A system for which a solution is created. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project system of interest (role)** | The role a system plays in a specific project. It is not a subclass of systems: the same physical system can play different roles in different projects (system of interest, creator, or support system). ≠ system class, ≠ system subtype. Notation: `physical_system#system_of_interest:project_X`. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-role** | The functional participation of a system in context. The system-in-role performs the work. The role specifies the method and expectations but does not perform the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | A system that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | A component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation system** | A system that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation chain** | A pipeline for creating a system, from need to operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended enterprise** | A system that includes everyone in the creation chain. Its boundaries follow the chain, not a legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem transition** | Move up one system level to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four review questions** | Why, what, how, and when: a structure for systems analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System map** | An artifact of a system review that shows objects, relations, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **Three-by-Three Table** | A matrix of roles × systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | A sequence of actions that transforms an input into an output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | A temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | A stable structure with boundaries, a function, roles, and flows. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Lifecycle step** | Levels in a system's lifecycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | A key project entity whose state determines project maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key project entity (alpha)** | An object whose state indicates project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work product** | An observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal check** | Validation: does the product solve the problem it was created to address? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation check** | Verification: is the product complete, free of errors, and built to the expected quality? ≠ audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Check whether the result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | “Are we building the right thing?” Check the value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | “Are we building the thing right?” Check conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black box** | An external description of a system through its inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **Transparent box** | An internal description of a system's structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Description kinds (four types)** | Functional, modular, spatial, and cost descriptions. ≠ model kinds, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | A basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | A model of models: a language for describing them. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of the same system. ≠ collection, ≠ library | U.Episteme | docs | formalized |
| **Integrated model (megamodel)** | An assembly of models into one description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and output** | Information or material that flows into or out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-box function** | A system's externally visible behavior: turning inputs into outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal structure** | The structure of a system in a transparent-box view: subsystems, connections, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Divide a system into subsystems according to a chosen principle. ≠ level-by-level decomposition (which follows successive levels of detail), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional description** | Describe a system by what it does. ≠ modular description (through its parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular description** | Describe a system through its modules, whether physical or logical. ≠ functional description (through its functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial description** | Describe a system through its arrangement and connections in space, such as a layout or schematic. ≠ modular description (through its parts), ≠ engineering drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost description** | Describe a system through the distribution of cost or expenditure across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-down modeling** | Build a model from general to specific. Start with a black-box view and add detail in successive steps. ≠ detailed design, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of detail** | The resolution of a system description in a model. ≠ system level (a position in the system hierarchy), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-level decomposition** | Break a system into parts at successive levels of detail without skipping any. ≠ separation, ≠ top-down modeling (a direction from general to specific) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface specification** | An artifact that describes the rules for interaction between a system and its environment, including inputs, outputs, and modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation hiding** | A modeling principle: the interface does not reveal the details of the internal structure. ≠ encapsulation (a programming term), ≠ black box (a way of viewing a system) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | A measurable attribute of a system, such as its input, output, mode, or state. ≠ creator characteristic (specific to a person as an agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Indicator value** | The observable value of a system characteristic at a given time. ≠ creator indicator (specific to a person as an agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | An operations management method that manages flow. ≠ Lean, ≠ Kanban | U.Method | (citing Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula alone, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Elapsed time from the start of work to its completion. ≠ cycle time, ≠ wait time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ idle time | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | The share of flow time that is touch time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Unfinished work in the system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | The five TOC steps: identify the constraint, exploit it, subordinate other decisions to it, elevate it, and return to the first step. ≠ PDCA, ≠ DMAIC | U.Method | (citing Goldratt) | formalized |
| **Constraint trichotomy** | Three kinds of constraint: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | T/I/OE: accounting based on throughput. ≠ bookkeeping, ≠ management accounting | U.Method | (citing Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolve a conflict by uncovering its hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (citing Goldratt) | formalized |
| **Negative Branch Reservation** | Check a proposed solution for negative consequences. ≠ FMEA, ≠ risk analysis | U.Method | (citing Goldratt) | formalized |
| **Hidden assumption** | A belief that connects opposing positions and underlies a conflict. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale independence** | The systems approach applies regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-anthropomorphism** | Describe systems without assuming they are human-like. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems Approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | The creator's biological system. Its physical basis is the body, including the brain. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | An analogy for the creator as a system: Pilot + Machine. Mastery is part of the Pilot. ≠ metaphor, ≠ actual racing car | U.System | docs (analogy) | formalized |
| **Bottleneck** | The point to focus development on because it limits the system's progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | A creator's direction of development over time, from the current state to the target state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of civilization** | The direction of technoevolution as context for an individual's trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development gate** | A transition point between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | A method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality spectrum** | The range from fast thinking (S1) to slow thinking (S2). ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal balance** | A stable characteristic that reflects harmony across four basic aspects of personality. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development project** | A temporary activity in which a person develops themselves as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage window** | The period during which a person can master a stage. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values map** | An artifact that visualizes the creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role map** | An artifact that visualizes the creator's current and target roles. ≠ job description, ≠ resume | U.Work | docs | formalized |
| **Elite** | A group that defines SoTA and the direction of development in a field. ≠ aristocracy, ≠ ruling establishment | U.Kind | docs | formalized |
| **Self-development dashboard** | An artifact for monitoring the three self-development domains and personal balance. ≠ report, ≠ diary | U.Work | docs | formalized |
| **Balance diagnosis** | Assess the state of the three self-development domains and the person's characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream blockage** | A disruption in the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology integration** | The capability to use technology effectively as an extension of oneself. ≠ digital literacy, ≠ being a geek | U.Characteristic | docs | formalized |
| **Value** | An invariant of behavior that a person chooses based on their worldview. Synonym: value as a principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | A signal of a gap between the current and desired states. The source language also permits a spelling variant. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active leisure** | Recovery through intentional activity. Synonym: active recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | A creator role that treats mastering methods and culture as a basic stance. ≠ student, ≠ beginner | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | A creator role that uses thinking to turn uncertainty into a task. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | A creator role that uses a method to produce a work product. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | A creator role that extends the frontier of knowledge and SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | A creator role that passes on culture and replicates a system. ≠ teacher, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | A desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | The meeting of preparedness and opportunity. ≠ randomness, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as fuel** | A principle: recover through enjoyment, not obligation. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow hose of mastery** | A metaphor: one method the creator has not mastered restricts progress. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-reach level** | A metaphor: the limit of what the creator can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding levels (0-4)** | A scale for depth of understanding, from familiarity to physical embodiment. ≠ Bloom's taxonomy, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic signal** | An observable sign of a system state that needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stalling** | A state of making no progress despite effort. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development signals** | Observable signs of movement along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | A state in which the proportions between domains or characteristics are out of balance. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | The capability to maintain focus and context during the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | A state of low free energy: the model of the world matches reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free energy** | The gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that drives action. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | An analogy for the part of the creator that controls the system through thinking and decisions. ≠ personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater metaphor** | An analogy for role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ Job position** | A role is a function in an activity. A job position is a place in an organization. ≠ synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | A point for diagnosing progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of attention loss** | A classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline stage** | One of four phases of the Creative Pipeline. ≠ phase in a plan, ≠ step | U.Kind | docs | formalized |
| **Execution environment** | The context in which a system implements a method: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot blind spots** | Areas in which the creator does not recognize their own limitations. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | A pyramid of five roles that are available at the same time: Learner, Intellectual, Professional, Researcher, and Educator. The creator changes how much attention each gets. ≠ sequence, ≠ career, ≠ development trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development trajectory** | A path that expands caliber: social integration and career orientation → professional activity → organizational change → changing the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System replication** | Pass culture and methods to another agent. ≠ instruction, ≠ copying | U.Method | docs | formalized |
| **Social stratification** | The differentiation of creators and consumers in the context of technoevolution. ≠ inequality, ≠ classes | U.Episteme | docs | formalized |
| **Five roles** | A classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Role hygiene** | A method for protecting mental well-being when switching roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | The highest degree of command of a method: automatic, adaptive, and transferable. ≠ information, ≠ experience. ⚠️ Two meanings: (1) a degree of mastery, see “Mastery degree”; (2) the role of a part, see “Mastery::role” (FPF R9, A.2). Distinguish them when modeling. | U.Capability | docs, R9:43 | formalized |
| **Passive rest** | Recovery through rest and absence of exertion. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red zone** | A state of critical imbalance that needs immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | An analogy for the instrumental part of the creator: exobody + exocortex + AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | The role that observes and regulates other roles. ≠ personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the results of an action that informs an adjustment. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | A role that uses the results of an activity without creating them. ≠ client, ≠ user | U.RoleAssignment | docs | formalized |
| **Civilizational antifragility** | The capability of society to grow stronger through disruptions. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge frontier** | The line between what is known and what is unknown in a field. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information hygiene** | A method for protecting attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase diagnosis** | Identify the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connect an abstract concept to concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career orientation** | Choose roles and a trajectory based on dissatisfactions. ≠ career aptitude test, ≠ consultation | U.Method | docs | formalized |
| **Productive attention span** | The maximum duration of focused work without a drop in quality. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **One-focus rule** | Keep one active area of focus at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition plan** | An artifact that lays out how to move from the current stage to the next. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Cultural transmission** | Replicate practices and a worldview in another agent. ≠ instruction, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline audit** | Diagnose the state of every stage in the Creative Pipeline. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role selection** | Identify the priority role for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition criterion** | A verifiable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role is separate from role performer** | A role is a function. The role performer is the person. ≠ personality, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | A problem involves uncertainty. A task specifies an action. ≠ synonyms | U.Episteme | docs | formalized |
| **Problem** | An uncertain, unstructured situation in which it is unclear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | A structured situation with acceptance criteria. The action is clear, but it is not yet complete. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems review** | Turn a problem into a task by asking four questions: why, what, how, and when. ≠ analysis, ≠ diagnosis | U.Method | docs 1-4 §1.05 | formalized |
| **Systems review of the self** | Apply the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ diagnosis | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | A kind of activity that a role and method define. It flows from input through transformation to output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work management** | Coordinate a work stream with attention to the bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material object ≠ Description** | A distinction in 4D ontology: the object exists over time, while the description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ Product** | Activity is a process. A product is a result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ Information** | Mastery is the capability to do something. Information is knowing about it. ≠ competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a tool** | Thinking is a method for working with information, not a property. ≠ capability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = Modeling** | All thinking involves building and manipulating models. ≠ imagination, ≠ analysis | U.Episteme | docs | formalized |
| **Method as runtime** | A metaphor: a method is a program that the organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory design project** | A temporary activity to design a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Laying the groundwork** | Create conditions for luck through skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning uncertainty into a task** | A method of the Intellectual: turn a problem into a concrete action. ≠ analysis, ≠ diagnosis | U.Method | docs | formalized |
| **Object of a role** | The object of activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race Car feedback** | Use external signals to diagnose the state of the creator's system. ≠ reflection, ≠ assessment | U.Method | docs | formalized |
| **Attention scales** | A classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **Cult of SoTA** | A state of reverence for the leading edge of a field. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool perimeter** | The set of tools the creator uses. ≠ toolkit, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction map** | An artifact that visualizes all dissatisfactions and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering approach** | A method that combines Systems Thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model dependence on the modeler** | A principle: a model reflects its creator's worldview, not the object. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor question** | A method for pinning down a concept's meaning by asking “Description of what?” ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of stages and quadrants** | A principle: development stage and competence quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as machine code** | A metaphor: a worldview determines which operations thinking can perform. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | A metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Personal machine code** | Deep beliefs that guide perception: distinctions that operate before conscious awareness. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four forms of text** | Stages of a text: note → draft → seed → post. Each has its own readiness criterion and does not require the previous form's quality. ≠ list of document types, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | A planning method that assigns tasks to fixed time blocks in a calendar. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic time accounting** | Use tools such as WakaTime to track time without manual entry and get objective activity data. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror agent** | An environment agent that reflects the pilot's state without judging it, helping the pilot notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Brake agent** | An environment agent whose contact calls for boundaries that reduce its intensity or frequency. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier agent** | An environment agent that supports regular, in-depth practice through questions and feedback. ≠ mentor, ≠ supervisor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserved in a plan, usually 20%, to keep unexpected events from derailing it. ≠ spare day, ≠ reserve tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible thinking** | Turn thinking into material artifacts, such as notes and drafts, that others can check and receive. ≠ thinking in one's head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice note** | An audio record of a thought as it arises, for later transcription and integration into the pipeline. ≠ general voice recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Readiness for methods** | The minimum set of practices required to learn any method, formerly defined as the six elements of learner culture. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. See “Learner culture” / “Readiness for complexity,” PD.FORM.147 | deprecated |
| **Leisure journal** | An artifact in the pack that records the type and duration of leisure, enjoyment, and state. ≠ diary, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a strategy or method that include a result check. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and increments** | A principle for sustaining growth through small, repeatable steps that form a pipeline. ≠ Planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapt a plan based on the difference between planned and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman criterion** | If someone cannot explain a concept in plain language, they have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly audit** | Check the system of methods each month to prevent drift. ≠ crisis check, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-leisure** | Brief recovery during the day, lasting 5–15 minutes, to sustain the work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions aloud** | Say a microdecision aloud (“I will do X”) to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimum system** | The basic set of methods needed for the current development stage. It prevents premature complexity. ≠ basic skill set, ≠ starter kit | U.System | docs 1-2 §10 | forming |
| **Thinking aloud** | Use speech to clarify thoughts without adapting them for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signs of a gap between the current and desired states that supply energy for action. ≠ shortcoming, ≠ problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Speech directed at reaching agreement with others and adapted to the audience. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Verbalizing a decision** | Say a microdecision aloud before recording it to check for resistance and make the decision clearer. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Environment** | The agents, conditions, and tools that influence a creator through patterns of interaction. ≠ social circle, ≠ setting | U.System | docs 1-2 §7 | forming |
| **Rest** | A passive state without exertion or deliberate activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision pipeline** | A sequence: input (decision) → process (action) → output (capture) → feedback (check). ≠ process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction reframing** | Change how you interact with a brake agent by changing topics, limiting time, or using a different format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context switching** | A transition between roles or activities that carries a cognitive cost and can be managed with a ritual. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as capture** | Record a thought that has already formed, unlike Thinking in Writing, in which the thought forms during writing. ≠ draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | A strategy broken down into concrete steps over time: what to do and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan vs. actual** | Compare planned and actual results to make an adjustment. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time flow** | The deliberate allocation of time through protected slots and a Time Budget, rather than reactive spending. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery protocol** | A procedure prepared in advance for when the creator's state drops below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | The skill of connecting an abstract description to a concrete physical situation. Ask: “What does this look like in the physical world?” ≠ abstract Systems Thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | An agent made up of a biological body and an exobody. Development tasks use the operating view “biological body ↔ IWE,” where IWE is a subsystem of the exobody. Synonym: cyberperson. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Material object** | An object that exists in physical space-time and that one can point to. ≠ description (plan, diagram, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | The first tool of formal thinking: find the specific material object behind any description | U.Method | PD.METHOD.035 | forming |
| **State scale** | A measurable 0–5 scale for creators to assess their own state | U.Characteristic | PD.METHOD.022 | forming |
| **Culture audit** | Diagnose the current state of the six elements of learner culture to identify gaps in the supporting culture | U.Method | Withdrawn on 16 December 2026. The six elements are withdrawn. Use PD.METHOD.020, Checking the Hygiene Minimum, for the weekly baseline check | deprecated |
| **Work products as traces of thinking** | Material artifacts that capture the thinking process and make it visible and verifiable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a thinking tool** | Use speech to engage cognitive mechanisms that differ from writing, including linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking notes to SoTA** | Connect educational notes to the current state of knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of methods** | A stable combination of methods that forms a personal self-development style. A gap in one method blocks the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Cross-channel audio and text search** | Find a thought in the pack regardless of whether the creator captured it as speech or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Convert a voice note into text for the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery tracking** | Record leisure and state regularly to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work formulation** | Turn an idea into a concrete instance of work by giving it a name, a readiness criterion, and a deadline (WP Gate). ≠ task formulation, ≠ Planning | U.Method | docs 1-2 §4 | forming |
| **Focus cycle** | A specific period of focused work with a clear beginning, middle, end, and break. ≠ slot, ≠ interval | U.Method | docs 1-2 §2 | forming |
| **Draft as a trace** | An intermediate artifact of thinking. Its readiness criterion is “Do I understand what I think?” ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for thinking** | Read with pauses, capture thoughts, and make connections to turn what you read into structured knowledge. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | The creator's resource for both streams: work products and internal information. Leisure replenishes it, and work uses it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | The boundary within which the pilot has full control of IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB principle** | Own the IWE infrastructure. Data and processes remain portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | The infrastructure that supports IWE: devices, repositories, packs, backups, and the development environment. ≠ IWE (the environment), ≠ hardware without processes | U.System | DP.IWE.010 | formalized |
| **Pilot security culture** | The pilot's system of practices for protecting IWE data and processes against loss and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | A complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transform data into a form that someone cannot access without the key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double check** | Verify a decision by checking it twice. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life strategy** | A long-term development plan covering all roles and directions over at least five years. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stalling at a stage** | A state in which a creator does not move to the next learner stage even though the necessary conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | A set of six measurable attributes of a cyberperson, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive leisure** | Consumption without recovery, such as scrolling or watching series without reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five roles of the Machine** | Functional roles of IWE: storage, processing, Planning, communication, and amplification. ≠ tools, ≠ software features | U.Kind | docs 1-1 | forming |
| **State of the art (SoTA)** | The leading edge of knowledge and practice in a specific field. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery pillar** | A key element of the recovery system: sleep, movement, nutrition, or leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Supertask** | An ultimate personal goal that gives meaning to all other tasks. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal profile** | A description of the desired state across six directions over a 5- to 10-year horizon. ≠ resume, ≠ target image | U.Kind | docs 1-1 | forming |
| **Worldview phase** | One of five positions on the worldview arc: “I do not know why” / “I can change” / “I am a system” / “My environment influences me” / “The world is a system, and I act within it.” ≠ learning phase, ≠ mood | U.State | docs 1-1 | forming |
| **Personality characteristic** | A measurable attribute of personality as a system: systems awareness, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in depth** | Protect against drift with several independent mechanisms in place at once. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically record elements of the environment and classify them by the type of influence they exert. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | The conditions of an interaction that determine how an environment agent influences the creator. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small iterative steps instead of large leaps. ≠ tasks, ≠ goals | U.Method | docs 1-2 §8 | forming |
| **Influence minimization** | Set boundaries on contact with a brake agent to keep methods effective. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Set of methods** | A list of methods that does not account for the relations between them. ≠ system, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative feedback** | An influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive feedback** | An influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Recognize one's own state and actions through feedback from outside. ≠ introspection, ≠ deliberation | U.Method | docs 1-2 §7 | forming |
| **Focus rotation** | Once the creator masters the bottleneck method, shift focus to the next constraint. ≠ multitasking, ≠ switching | U.Method | docs 1-2 §10 | forming |
| **System of influences** | A pattern of interactions that strengthens or weakens the creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | The status of a claim's currency and a criterion for reviewing it. ≠ literature review, ≠ fashionable trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence transformation** | An agent changes functional type when the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | External influence that supports regular, in-depth practice. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological integrity checklist** | Check that the pack, methods, and the pilot's practice agree. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method bottleneck** | The specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis effect** | Reject new data because it contradicts established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | A time management method: work for 25 minutes, then take a 5-minute break. ≠ time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline stages** | The sequence of phases that turns knowledge into a work product. ≠ plan, ≠ project phases | U.Kind | docs 1-2 | forming |
| **Delayed recall** | A check: reproduce the material after 1–2 days without referring to the source. Synonym: echo test. ≠ reading summary, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Write without editing to unblock thought. ≠ draft, ≠ diary | U.Method | docs 1-2 | forming |
| **IWE as a thinking environment** | An IWE function: create conditions for high-quality thinking, including quiet, context, and agents. ≠ tool, ≠ storage | U.System | docs 1-2 | forming |
| **Checking understanding through speech** | Explain what you know aloud to uncover gaps in understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-righting toy** | A metaphor for resilience to disruption: a system returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | An IWE function: visualize environmental influences so the creator can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE and the strategic assistant** | An IWE function: support strategic thinking through agents and protocols. ≠ task planner, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a planning system** | An IWE function: integrate planning cascades and directions into one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Stalling as a diagnostic signal** | Lack of progress signals a bottleneck to investigate, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | The environmental factors that affect the quality of thinking and decision-making. ≠ conditions, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of influences** | The external factors in the environment that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive feedback** | A signal from the environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative feedback** | A signal from the environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | A favorable environment multiplies the result. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence minimization** | Reduce the effect of harmful factors in the environment. ≠ isolation, ≠ ignoring | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately make sense of experience to draw lessons. ≠ self-criticism, ≠ diary | U.Method | docs 1-2 | forming |
| **Inventory** | A periodic audit of methods, habits, and resources. ≠ Planning, ≠ review | U.Method | docs 1-2 | forming |
| **Influence transformation** | Turn a neutral factor in the environment into one that amplifies development. ≠ neutralization, ≠ environmental change | U.Method | docs 1-2 | forming |
| **Set of methods** | A personal combination of nine self-development methods that fit the creator's style. ≠ list of practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus rotation** | Shift focus between development directions in sequence to prevent imbalance. ≠ multitasking, ≠ Planning | U.Method | docs 1-2 | forming |
| **Drift prevention** | Check the system regularly to keep it from drifting away from the creator's style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE method amplification matrix** | A matrix of methods × ways IWE amplifies them, such as agents, templates, or rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological integrity checklist** | A list of checks for verifying consistency between concepts and methods in a pack. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Informational reading** | Read for facts and navigation without learning the material in depth. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question rule** | An active reading method: stop and ask a question about what you just read. ≠ note-taking, ≠ annotation | U.Method | docs 1-2 | forming |
| **Macro-leisure** | Recovery through extended time away from work, lasting at least half a day. ≠ vacation, ≠ weekends by default | U.Method | docs 1-2 | forming |
| **Meso-leisure** | Recovery through regular activities outside the work context, lasting 1–3 hours. ≠ break, ≠ treating a hobby as work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: two wings of flight** | A metaphor: Planning (tactics) and Strategizing (direction) are inseparable. ≠ Planning is the same as Strategizing | U.Episteme | docs 1-2 | forming |
| **Domain** | A subject area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | An architecture decision with a record of the context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | An agent role that helps the user navigate a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | An agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | An agent role that identifies the state of a system and its bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | A protocol for agent interaction with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP server** | A software module that provides an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Separate agent contexts to prevent them from contaminating one another. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context contamination** | Context from one task enters another where it does not belong and distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer-review** | Have an independent agent with an isolated context check a result. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | The capability to trace a decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Perform habitual actions without conscious control. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that expands an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest cycle of action, result, and closure. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open loop** | A situation in which an ORZ starts but does not reach a result or closure. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | The work product of weekly planning: an allocation of 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Record a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | A conceptual boundary. Crossing it creates confusion that cannot be resolved. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Regularly audit and adjust a system. ≠ repair, ≠ one-time check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Working on several tasks as if they were simultaneous, at the cost of efficiency on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | A work product brought forward from a previous session so work can continue. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate result** | An artifact that captures the state of an unfinished ORZ so it can resume later. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | A factor that determines how many parallel ORZ cycles an agent can handle without a drop in quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical time** | An irreversible resource of 168 hours per week. It is not subject to bankruptcy. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | The point of greatest efficiency under the given resource constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget exhausted** | A state in which investing more time in the current ORZ is ineffective. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-threshold state** | An operating mode in which the agent's decision quality falls to a critical low. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Run several ORZ cycles simultaneously and preserve quality by keeping their contexts separate. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context-switching cost** | The cost of moving between task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Anti-pattern** | A common solution that seems right but leads to predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive crash** | A sharp drop in thinking quality due to overload or depleted resources. ≠ error, ≠ failure | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | An operational work unit with fixed timing and strict boundaries that does not allow interruptions. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | The fifth nature of IWE: a mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | The second nature of IWE: a mode for coordination, Planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | A formalized sequence of steps for achieving a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol testing** | Check that a protocol works with real data before adopting it. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP design** | Design the interface through which an agent interacts with external tools using MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call parameters** | Arguments that specify a request to an MCP server. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error handling** | Respond to failures in the agent ecosystem without losing context or integrity. ≠ ignoring errors | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | A systematic check that the actual state matches the stated state. ≠ control, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift control** | Detect deviations from a system's target state early. ≠ monitoring, ≠ alarm | U.Method | docs 1-3 §7.05 | formalized |
| **IWE evolution** | Gradual development of the creator's infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | A condition that holds through all changes to a system. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberately transform a system element while preserving invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | A navigation structure that defines a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | A category that identifies a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: a model of an agent's behavior in terms of discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | A change in an agent's state when it meets the transition conditions in an FSM. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Node** | A point in an epistemic graph that represents a concept or statement. ≠ thesis, ≠ fact | U.Episteme | docs 1-3 §9.03 | formalized |
| **Edge** | A connection between nodes in an epistemic graph that records a dependency. ≠ link | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | An artifact that records a choice among alternatives and the rationale for that choice. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution economy** | Assess an agent's contribution by its measurable result, not the time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | An artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | The period for verifying a contribution before the system recognizes the result and awards “shares.” ≠ probation | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Send a request to several agents in parallel to collect alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | An intermediary agent that routes requests between a user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Direct a request to the agent or tool best suited to it in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual boundary** | A dividing line that thinking draws between two concepts, rather than one found in nature. Crossing it creates confusion that cannot be resolved. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | A body of knowledge about how to act in a field: principles, theory, and foundations. ≠ method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | An artifact that amplifies an agent's capability, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems Approach 1.0** | The classical paradigm: a system is an object in the physical world that exists independently of the observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems Approach 2.0** | The stakeholder-centered paradigm: a stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems Approach 3.0** | A scale-independent and non-anthropomorphic paradigm. System regularities hold across scales, and systems do not resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | A system property: the system is not reducible to the sum of its parts. Removing or changing a part changes the whole in unpredictable ways. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | A system hierarchy in which each system is both a supersystem for its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal development environment** | A creation system around the creator. Its space, tools, rituals, and relationships together provide conditions for growth. ≠ environment, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-development** | A structural change in the self as a system. It transforms personality, mastery, or the environment rather than accumulating elements. ≠ self-education, ≠ skill building | U.Process | docs 1-4 §9.06 | formalized |
| **Three streams** | A model of personal life as three interconnected streams: work products, information, and energy. A blockage in one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | A system that sets or adopts goals, plans and performs actions, and draws on resources. Examples include a person, AI agent, team, or organization. Agency is a role assignment to a system, not a separate kind. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | A principle for resolving contradictions: when a pack and its derivatives (DS) diverge, the pack is authoritative and the derivatives need updating. Synonym: Source-of-Truth | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework, the core of the FPF library. It describes methods for solving complex problems, expanding capabilities, and supporting further development as patterns. In the IWE source chain, it sits above SPF and the packs. ≠ principles of a single domain (the pack holds those) | U.Episteme | FPF (README); Pack → SPF → FPF (pack CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the current state of the Machine (pack, agents, and automation) and the pilot's intentions. Drift is inevitable because context changes faster than the pack. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Pilot intent** | The direction the pilot sets for the Machine: which methods to use, which standards to follow, and which goals to pursue. ≠ drift, which occurs when the Machine changes out of alignment with unchanged intent | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge base** | A repository that archives information but does not transform it during work. ≠ IWE, ≠ pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological integrity** | A pack state in which each concept has one definition, one location, and a path to FPF. Homonyms require explicit qualifiers, SoT resolves contradictions between sections, and the pack has no duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | A role that calculates the stage automatically. It calculates the pilot's behavioral characteristics from events such as commits, completed tasks, logged time, and pack updates without interpreting them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a note repository** | Use a pack repository to store educational notes in a structured form. Organize them into directories and link them to methods, forms, and the SoTA section. ≠ an archive of notes in an app | U.Method | docs 1-2 §3.07 | formalized |
| **Feelings of unease** | Frustration, irritation, and fatigue signal a gap between a system's current and expected states. They are emotional forms of dissatisfaction. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-intention cycle** | A motivational subsystem of thinking mastery. Seven phases take it from recording the current state and comparing it with the desired state to monitoring action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Lifecycle** | A system's evolution over time, from its emergence to its disappearance. Lifecycle 1.0 uses a waterfall of linear phases; Lifecycle 2.0 uses a spiral of feedback cycles. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | A structural change in the self as a system: a new program, new roles, boundaries, and flows. It is a qualitative leap, not quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a system** | A person viewed as a system with subsystems. Each level has its own function, boundary, and relations to other levels. ≠ personality | U.System | docs 1-4 §6.06 | formalized |
| **Four types of description** | A classification of system descriptions by the question they answer: functional (what it does), modular (what it consists of), spatial (where it is), and cost (how much it costs). ≠ four views of a system | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy vs. resource** | A policy constraint comes from rules, procedures, or beliefs. A resource constraint comes from a shortage of time, people, or money. ≠ “We lack resources” as a default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict resolution** | A Theory of Constraints method: find a solution that satisfies both sides without compromise by identifying a hidden assumption they share. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent model** | A formalization of an agent. Functional decomposition uses two axes (bio/exo × physical/mental functions). Modular decomposition separates the biological body and the exobody. ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | A conceptual map (a 3×2 matrix plus a base and a horizon) that integrates pack formalizations to describe how a creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **Body support states** | Five body support states: standing, balancing, progressing through a fall, braking, and landing. Each has associated background reactions. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relations Between Kinds

| Subject | Relation | Object | Example |
|---------|-----------|--------|--------|
| Method (M) | produces → | Work product (WP) | PD.METHOD.001 → PD.WP.001 |
| Failure Mode (FAIL) | violates ← | Method (M) | PD.FAIL.001 ← PD.METHOD.001 |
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
│   ├── Personal scale
│   └── Composure
├── States (STATE) — temporary operating modes
├── Roles (ROLE) — functional positions in activity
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

## 5. Cross-Pack Relations

| Concept in This Pack | Related Pack | Concept in the Related Pack |
|--------------------|---------------|-------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — the digital twin syncs through indicators |
| Role in activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | A path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author decided to replace the three-stream model in “Three streams” and “Managing three streams” with two streams supported by energy as a resource, and to rename PD.METHOD.023 accordingly. The pack author reclassified “Readiness for complexity” as a description (U.Episteme, forming), deprecated “Learner lifestyle,” “Learner culture audit,” “Readiness for methods,” and “Culture audit,” and consolidated “Six outcomes of the LR program” under “Hygiene minimum” (a description in PD.FORM.001 §3). The pack author has yet to confirm the wording.

> On 16 December 2026, the pack added “Four grounds for action,” a distinction formerly covered by PD.METHOD.066.

> On 16 December 2026, the pack retained the wording from the former PD.METHOD.066 and restored the full phrase “wherever it ends up, it ends up.” The ≠ comparisons are paraphrases. Do not release the entry to the Method Library until someone checks it against the talk recording. The pack author has yet to confirm the wording.
