# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of entity kinds, key concepts, and relations for Pack PD.
> Each concept maps to a parent concept in the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Entity Kinds

> This pack uses base kinds from SPF and extended kinds that it defines.
> The required **FPF concept** column identifies the parent concept in the base SPF ontology.

### 1.1. Base Kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is not) |
|------|------|-------------|------------|--------------------|
| `M` | Method | U.Method | Description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work product | U.Work + U.Episteme | Observable result of applying a method, embodied in a carrier | ≠ description (D.005) |
| `FAIL` | Failure mode | — (SPF-specific) | Common misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary that, if crossed, creates confusion that cannot be resolved | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Navigation structure that shows relations between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable dimension for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA annotation | — (SPF-specific) | Status indicating how current a claim is, with a criterion for revisiting it | ≠ literature review |

### 1.2. Extended Kinds (Defined by This Pack)

| Code | Kind | FPF concept | Definition | ≠ (what it is not) |
|------|------|-------------|------------|--------------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architectural description of the creator model, including its layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function that a creator performs in a particular activity context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode in which a creator operates | ≠ characteristic (which is stable), ≠ learning stage |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, development direction, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Category that identifies a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain Glossary

> Key domain concepts. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The required **Parent concept (SPF)** column identifies the universal concept in the base SPF ontology that the domain term maps to.

| Term | Definition | Parent concept (SPF) | Related to | Status |
|------|------------|----------------------|------------|--------|
| **Creator** | The object of the description. It has measurable attributes such as agency and personal scope. It is an engineering object, not a particular person. | U.System | PD.ARCH.001 | formalized |
| **Creator characteristic** | Stable, measurable attribute of a creator, such as agency, personal scope, or composure. | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode in which a creator operates, determined by the current set of characteristics. | U.Flow | PD.STATE.001 | formalized |
| **Role in an activity** | Functional position of a creator, such as agent, analyst, mentor, or architect. One person can perform different roles. | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | An agent's capability to achieve results reliably. It is not information, a description, or a skill. | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of knowledge: an automated sequence of actions. It is part of knowledge, not the whole of it. | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | The framework an agent uses to interpret reality. It includes an ontology, values, and methods. It resides in the agent, not in a repository. | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for logging time spent so you can analyze where you invest your attention. | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or computable sign of a creator's state. It can be quantitative or qualitative. | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, development directions, and maturity levels. | U.Episteme | PD.FORM.001–004 | formalized |
| **Time investment** | Putting time into an activity that yields a return, such as growth, knowledge, or a product. ≠ wasting time (no return), ≠ Time Accounting (logging) | U.Method | PD.METHOD.001 | formalized |
| **Wasting time** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five classes of work** | Classification of activities into five categories: ongoing, temporary, important, current, and urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected slot** | A time block with a protection rule: if you cannot use it, you skip it rather than reschedule it. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the week's 168 hours across activity categories. ≠ log of actual time, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work followed by a mandatory break. ≠ timer alone, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | A Pomodoro with a reward for completion to reinforce motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | Trigger that starts a slot by naming the role, method, and work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool that tracks time automatically in a development environment. ≠ manual time accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed retelling. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for information** | Consuming large amounts of text quickly without thinking, pausing, or capturing ideas. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Educational note** | Artifact of slow reading that captures an idea through distinctions. ≠ quotation, ≠ summary | U.Work | docs 1-2 §3 | formalized |
| **Draft** | Intermediate form of Thinking in Writing, not intended for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause rule** | Stop after reading to reflect and capture an idea. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection rule** | Connect new knowledge to what you already know when you capture it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop moment** | Point at which you deliberately choose whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo test** | Retell the material after one or two days to check what you learned. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-language check** | Check understanding by explaining the concept in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery as a method for sustaining the creator system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active recovery** | Recovery through purposeful activity such as walking, sport, or creative work. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned leisure** | A recovery system at three levels: micro, meso, and macro. ≠ incidental rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of carrying out an activity, or how we act.<br>For example, front crawl and breaststroke are swimming methods. Instead of asking "How do you swim?" we ask "What method do you use to swim?"<br>A professional knows the methods they use in their work.<br>A method specifies how to act. A system in a role performs the work, so do not say "the method did X."<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner culture** | Practices (methods) that a learner adopts as norms. They enable access to SoTA: a protected slot, a weekly attention budget, entry and exit rhythms, recovery, and work products as traces of thinking. ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery degree** | Classification of how far someone has mastered a method: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::role** | Role of a part of the organism, brain, or exocortex that enables a system to perform work according to a method. ≠ mastery degree (a quality characteristic rather than a functional role). In FPF, mastery can be both a role and a characteristic. Distinguish the two when modeling. | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck method** | Focus development on the one method that limits progress. ≠ Planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | Small, iterative step instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → reflection → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Process of developing understanding by putting thoughts into text. ≠ recording an already formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | Partially developed text at the stage after a draft and before publication. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final work product of Thinking in Writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Writing without stopping or censoring yourself to overcome a block. ≠ draft, ≠ journal | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Transition from thinking to a work product, with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Process of developing understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of understanding. The opposite of plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environment agent** | Functional role in a system of influences: amplifier, brake, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Design the environment of influences by choosing agents, conditions, and tools. ≠ adaptation, ≠ incidental surroundings | U.Method | PD.METHOD.007 | formalized |
| **Environment audit** | Inventory how the environment influences the creator, by agent type. ≠ introspection, ≠ assessment of colleagues | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Artifact from an environment audit: a table that maps agents to types of influence. ≠ friends list, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Direction of development chosen based on values and dissatisfactions. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction of action derived from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing headquarters** | Operating system that applies the Strategizing method (PD.METHOD.008) in IWE. It includes a person who owns the decisions, a configured AI environment, and a physical workspace set up for use. A stable procedure connects them: prepare, approve, and retain decisions about direction and plans. ≠ method (the method describes how; the headquarters is one implementation), ≠ strategizing session (an episode of its operation), ≠ records (plans and minutes), ≠ strategist and planner roles (assignments within the headquarters), ≠ external services it uses | U.System | PD.METHOD.008 | forming |
| **Between-session work of the strategizing headquarters** | Between sessions, the headquarters carries out the approved plan and gathers facts for the next session. It keeps collecting facts, the person makes quick decisions within the plan, and preparations for Closing and Opening run overnight. The person changes direction, priorities, or strategy only during a session. ≠ strategizing session (a time-boxed episode in which the person can change the plan), ≠ ORZ transition (a single transition that is partly automated), ≠ plan (the description that guides the work) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Constraint on system progress that serves as the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work stream** | Movement of tasks through the creator system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value stream** | Movement of meaning and results to the recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Break a strategy down into concrete steps over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | Estimate of the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between planned and actual results, used to adjust the plan. ≠ failure, ≠ departure from the plan | U.Method | PD.METHOD.009 | formalized |
| **Planning cascade** | Hierarchy of plans from the year down to the day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-priority rule** | Limit active priorities to three to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal self-development style** | Individual combination of methods that forms a stable pattern. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development stage** | Classification of a creator's personal scope and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Instant gratification** | Antipattern: seeking recovery through an immediate dopamine reward without investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 state scale** | Self-observation tool for measuring productive state. ≠ diagnosis of an illness, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Self-righting protocol** | Recovery procedure for when your state falls below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive state** | Target operating mode of a creator, measured on a scale from 0 to 5. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview arc** | Sequence of five worldviews along the development trajectory: "I do not know why" → "I can change" → "I am a system" → "My environment influences me" → "The world is a system, and I act within it." ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Worldview arc phase** | One of five positions on the arc: the worldview through which a person interprets reality at that point. ≠ learning stage, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | A project and method for developing yourself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systemic worldview** | Strategy for seeing the world in terms of systems: objects, relations, boundaries, and levels. ≠ systematicity, ≠ analytical thinking | U.Episteme | PD.FORM.136 | formalized |
| **Activity outlook** | Characteristic that measures the range of activities a person's outlook covers. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal caliber** | Largest scale at which a system a person creates operates. Five scales: individual → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ activity scope (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of people with the agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Capability and readiness to initiate change at system scale and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four modes of action (want to, can, need to, do out of habit)** | Distinction between the grounds for choosing an action (wording from the former PD.METHOD.066): "what you want to do" means personal comfort and satisfying yourself; "what you can do" means Brownian motion, "wherever it goes, it goes"; "what you need to do" means aiming, making a project decision, and exercising Victorian discipline; "what you do out of habit" means culture, "one more thing people do in projects." The distinction comes from a talk at the Community of Engineer-Managers Lab on 7 May 2026. It does not map to stages. Do not release it in the Method Library until the wording has been checked against the recording. ≠ method (it has no steps), ≠ motivation (this comparison is the agent's paraphrase, not the speaker's) | U.Episteme | PD.FORM.087 §8c (formerly PD.METHOD.066, now withdrawn) | forming |
| **Life mastery** | Set of methods for managing your life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person brings about by resolving dissatisfactions or by knowing they will resolve them soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Big idea** | Large-scale idea that sets the direction of development over a long period. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means an agent can use to achieve goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | Systems model of a person as an agent, including their desires, capabilities, and resources. ≠ biological person, ≠ functional role | U.System | PD.FORM.118 | forming |
| **Society** | Scale at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (apparatus of government) | U.System | PD.FORM.119 | forming |
| **Humanity** | Largest system scale: all humans as a species, connected by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | Orientation that an agent deliberately creates to guide action and connect personal experience with creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | An agent's capability to deliberately revise a choice at a stop moment by considering more information. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Apply a method in real activity, get feedback, and develop a skill. ≠ theory, ≠ one-off action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberately pass a worldview, including metamodels, principles, and values, from one generation to the next. ≠ teaching, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System for passing on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ living near one another | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people with shared interests and activities. It provides an environment for sharing knowledge and creating together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal knowledge management environment: IWE, packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | Map of 16 transdisciplines that serves as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs | formalized |
| **Transdiscipline** | Discipline that cuts across all knowledge domains. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking tool** | Method or model drawn from a transdiscipline and applicable to any object to obtain a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a status)** | Status indicating how current a claim is, with a criterion for revisiting it. ≠ literature review, ≠ fashion | U.Episteme | SPF-specific | formalized |
| **Dual gate** | Attestor (bh) and Diagnostician (cp): two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six elements of learner culture** | Classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. See PD.FORM.147, section 4, for the practices that enable access to complexity. | deprecated |
| **Access to complexity** | Learner culture as a gate: practices without which a learner cannot master complex methods. The same concept as "learner culture." ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence quadrant** | Four stages of mastery: unaware and unable → aware and unable → aware and able → unaware and able. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (citing Burch) | formalized |
| **Learner lifestyle** | Self-development as a norm, not a project. ≠ daily routine, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not define this concept, and the former method 021 was withdrawn. | deprecated |
| **Development slot** | Fixed block of time dedicated to self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-regulation** | Skill of noticing your state before it falls below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Negative utility of work** | Explanation of procrastination in terms of gain versus cost. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner culture audit** | Assess the state of the six elements on a scale from 0 to 10. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Use Checking the Hygiene Minimum (PD.METHOD.020) for the weekly baseline check. | deprecated |
| **Hygiene minimum** | Six outcomes of Personal Development (LR): a development rhythm, "I am my own customer," balance and resources, getting unstuck, staying organized and reducing noise, and using an exocortex and modeling. PD.METHOD.020 checks these outcomes. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six outcomes of the Personal Development program** | Description of the six outcomes of Personal Development. The same concept as "hygiene minimum" above. PD.METHOD.020 checks these outcomes. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a principle** | Invariant of behavior, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching goal** | Long-term orientation beyond what is attainable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's principle of optimism** | "Everything that is not forbidden by the laws of physics is possible." ≠ positive thinking, ≠ technocracy | U.Episteme | (citing Deutsch) | formalized |
| **Fast thinking (S1)** | Intuitive, automatic, heuristic thinking. ≠ emotions, ≠ reflexes | U.Episteme | (citing Kahneman) | formalized |
| **Slow thinking (S2)** | Analytical, deliberate, resource-intensive thinking. ≠ reflection, ≠ philosophy | U.Episteme | (citing Kahneman) | formalized |
| **Memetics** | Discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission, such as an idea, behavior, or style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technologies rather than genes. ≠ progress, ≠ technological singularity | U.Episteme | docs | formalized |
| **Exobody** | Physical extension of a person: clothes, tools, and money. ≠ property, ≠ gadgets | U.System | docs (cyberperson) | formalized |
| **Six cybercharacteristics** | Classification: agency, intellectual development, stress resilience, resourcefulness, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge compilation** | Integrate knowledge into a worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race car audit** | Assess the components of the race car analogy: the pilot, the machine, and the links between them. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Thinking resonance** | Sign of productivity: a state of complete immersion in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Concept-guided attention** | Use concepts as lenses to focus on particular aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three self-development domains** | Three domains of self-development, each with a different object: biological (organism), personal (personality), and activity (mastery). The differences are intentional. These are three areas of work on yourself, not parts of one system. ≠ body, spirit, and soul, ≠ three-level model | U.System | docs (cyberperson) | formalized |
| **Cybercharacteristic** | One of the six measurable attributes of a cyberperson. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two streams and energy as a resource** | The two streams are work products and internal information. The information stream has a learning track and a memory track. Energy is a resource for both streams, so check it first. Formerly "Three streams of personal life." ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Once a week, check your energy, identify one bottleneck in either stream, and set one rule. After a week, count the results that meet the acceptance criteria. Formerly "Managing Three Streams." ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ neatness | U.Characteristic | docs 1-3 | formalized |
| **Systemic awareness** | Capability to recognize systems and their structures. ≠ analytical thinking, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment: an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five aspects of IWE** | Classification: workshop, Iron Human, avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ application functions, ≠ five types of IWE architecture (ISO 42010). Order: work → life → learning. | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First aspect of IWE: an environment for getting everyday work done. It does not teach. It helps you work more accurately and quickly. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second aspect of IWE: an augmenting suit. The pilot and IWE form a new system that multiplies what the pilot already does. ≠ avatar (connects the pilot to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third aspect of IWE: personal IWE is a node through which the pilot connects to something larger, such as a community's methodology, an organization's knowledge, or a shared endeavor. ≠ Iron Human (augments the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth aspect of IWE: an environment you cultivate. It does not come ready to use. It grows with the pilot's investment and deteriorates without care. ≠ Iron Human (augmentation), ≠ the Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth aspect of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-aspect model called it "mentor." ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a domain. It defines the boundary of its conceptual space. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses a pack's concepts without introducing domain concepts of its own. Examples include a specific project, program, bot, or course. It operates at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as levels)** | Levels of principles: zeroth principles are ZP (Zeroth Principles); first principles are FPF (First Principles Framework); second principles are domain principles in a pack structured according to SPF (Second Principles Framework); third principles are at the DS (Downstream System) level. Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack manifest** | Root document of a pack. It defines its boundary, entities, and relations. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack entity** | Pack entity kinds: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document family** | Group of documents of the same kind within a pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Reusable pattern for creating a work product. ≠ form, ≠ instructions | U.MethodDescription | SPF | formalized |
| **Artifact** | Carrier of knowledge that results from an action performed during work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an architectural decision, including its context and consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture gate** | Assess an architectural decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (citing Anthropic) | formalized |
| **Agent type** | Classification: script versus agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ Onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context isolation** | Protect agent contexts from contaminating one another. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton mode** | AI augments the pilot rather than replacing them. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (antipattern)** | The LLM acts without the pilot's involvement. The opposite of an exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Substitution** | The opposite of delegation: AI performs the task, and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive independence** | Test: "If I remove AI, do I still have the skill?" ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Attention architecture** | System for managing attention through roles, signals, and priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Emergency brake** | Pre-action gate: a check before acting. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check conditions before starting an action. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance criterion** | Property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture knowledge in a pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extract patterns and principles into a pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (pack entity D)** | Document kind that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | Recurring regularity that can be identified as a class. ≠ trend, ≠ general law | U.Kind | Capture-to-Pack | formalized |
| **Multi-agent operation** | Use multiple models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward delegation** | Pass a task from a more capable model to a less capable one. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Multi-session operation** | Run parallel sessions with different agents. ≠ multitasking, ≠ switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (antipattern)** | Switch chaotically without carry-over. ≠ multi-session operation, ≠ parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time multiplier** | Sum of completed work products divided by WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work product budget** | Time planned for a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus work product** | Kind of work product that takes at least one hour and requires deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular upkeep of IWE using a pattern log. ≠ backup, ≠ audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern log** | Maintenance artifact that records recurring patterns. ≠ system log, ≠ journal | U.Work | DP.M.008 § 12 | formalized |
| **System evolution (four questions)** | Daily review: What works? What does not? What is new? What should we remove? ≠ retrospective, ≠ reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop list** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Prepare all materials before starting work. ≠ Planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift detection** | Check for divergence between a pack and its downstream system. ≠ diff, ≠ audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit and post-tool hooks. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Feedback from the machine** | Signal of a discrepancy between expected and actual results. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context window** | Size of an LLM's input in tokens. ≠ memory, ≠ cache | U.Characteristic | (cited LLM) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cited LLM) | formalized |
| **Context Engineering** | Design the context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable creator characteristic: the capability to formulate a task, break it down, and maintain context. ≠ breadth of knowledge, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **Awareness of AI delegation boundaries** | Capability to maintain clear, justified boundaries between what you delegate to AI and what you remain personally responsible for. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four boundaries of AI delegation** | Four areas where delegation can cause significant losses: competency, decisions, public voice, and close relationships. ≠ technical limitations | U.Episteme | PD.FORM.110 | forming |
| **Five cultural shifts of the AI era** | Shifts in the culture of intellectual work: formalizing intent, orchestrating agents, extracting experience, working in parallel, and designing the environment. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly "three skills for managing AI") | Apply management skills to AI: define the task, give feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ thought** | A prompt is an external artifact that expresses a thought. Thought is the ability to ask questions, break down tasks, and maintain context. Develop the thinking, not the prompt. | A.7 Distinction | D.168 | forming |
| **Epistemic graph** | Knowledge graph with an epistemic_status field. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Status of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems Thinking** | Tool for analyzing systems through concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System boundary** | Line that separates a system from its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System environment** | Systems outside the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | Appearance of new properties in the whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System scale** | Scale within a hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional object** | Object defined by its function rather than its structure. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical object** | Material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional position in a system, defined by what needs to be done. It does not depend on who performs it. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job position** | Organizational unit that assigns authority and responsibility to a position in a structure. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role performer** | Specific person or agent performing a role at a given time. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System function** | Desired action or result that explains why a system exists. ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System composition** | Components and relations that show what a system consists of and how it implements its function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional approach** | Analysis and design method that defines the function first and uses it to choose the components and relations. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System partitioning** | Decision about how to divide a system into parts by function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Composition and proportions of elements** | The parts identified in a system and their relative proportions. Emergent properties depend on those proportions. ≠ list, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System naming** | Assign a name that captures the system's function and distinguishes it from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a boundary** | Mechanism by which a name distinguishes what belongs to the system from what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System embodiment** | Physical existence of a system in space and time. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System description** | Mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Record of a possible state of the world. It always describes a specific material object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System documentation** | Artifact that captures a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-way distinction** | Distinguish three levels of a system's existence: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-based description** | Describe a system through its role in an activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of use** | How people or systems use the system in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction modules** | External interfaces of a system. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Subject of interest** | Area that a role pays attention to in a system. ≠ hobby, ≠ specialization | U.Episteme | docs | formalized |
| **Role interest** | Interest that follows from a role, not a personal interest. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority a role gives one aspect of a system over another. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role with an interest in an object. That interest affects the system's boundaries and properties. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a system must provide in order to exist. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | Verifiable statement about a system property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **System constraint** | Condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Vision role: the person in this role identifies opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Vision creator** | Role that formulates a system description before the system exists physically. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial hypothesis** | Testable statement about a system of interest: who it is for, which properties it has, and how to test it. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design role: the person in this role creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes resources. ≠ administrator, ≠ supervisor | U.RoleAssignment | docs | formalized |
| **Enterprise architect** | Role that designs an organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development director** | Role that manages a system's evolution. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organizational designer** | Role that designs organizational structures. ≠ restructuring specialist, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result that goes to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service** | Service contract with acceptance criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creating system** | System that creates the system of interest. ≠ factory, ≠ performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational unit** | Structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational role** | Function that an organizational unit performs in the creating system. ≠ job position, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which you create a solution. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project system of interest (role)** | Role a system plays in a particular project. It is not a separate subclass of systems. The same physical system can play different roles in different projects: system of interest, creating system, or supporting system. ≠ system class, ≠ system subtype. Notation: `physical_system#system_of_interest:project_X`. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-role** | A system's functional participation in a particular context. The system-in-role does the work. The role specifies the method and expectations, but does not do the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation system** | System that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation chain** | Pipeline for creating a system, from identifying the need to operating the system. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended enterprise** | System that includes every participant in the creation chain. The chain defines its boundaries, not the legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem transition** | Move up one system level to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four analysis questions** | Why, what, how, and when: the structure of a systems analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System map** | Artifact from a system analysis that shows objects, relations, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 table** | Matrix that maps roles to systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that transforms an input into an output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, roles, and flows. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Step** | Levels in a system's life cycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key project entity whose state determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key project entity (alpha)** | Object whose state represents project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work product** | Observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal check** | Validation: does the product solve the problem it was created to solve? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation check** | Verification: does the product meet quality standards, is it complete, and is it free of errors? ≠ audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Check whether the result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | "Are we doing the right thing?" Check the value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | "Are we doing the thing right?" Check conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black box** | External description of a system in terms of its inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **Transparent box** | Description of a system's internal structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Description kinds (four types)** | Functional, modular, spatial, and cost descriptions. ≠ model kinds, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of models: a language for describing them. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of the same system. ≠ collection, ≠ library | U.Episteme | docs | formalized |
| **Integrated model (megamodel)** | Models assembled into a single description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and output** | Information or material flows into and out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-box function** | Externally visible behavior of a system: how it transforms inputs into outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal structure** | Structure of a system viewed as a transparent box: subsystems, relations, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Divide a system into subsystems according to a chosen principle. ≠ level-by-level decomposition (which follows successive levels of detail), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional description** | Describe a system by its functions: what it does. ≠ modular description (which describes its parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular description** | Describe a system by its modules: its physical or logical parts. ≠ functional description (which describes its functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial description** | Describe a system by where its parts are and how they connect in space, such as in a layout or schematic. ≠ modular description (which describes its parts), ≠ technical drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost description** | Describe a system by how costs are distributed across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-down modeling** | Build a model from general to specific. Start with the system as a black box, then add detail in successive steps. ≠ detailed design, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of detail** | Resolution of a system description within a model. ≠ system level (a position in the system hierarchy), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-level decomposition** | Divide a system into parts at successive levels of detail without skipping any. ≠ division, ≠ top-down modeling (which describes direction) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface specification** | Artifact that describes the rules for a system's interaction with its environment, including inputs, outputs, and operating modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation hiding** | Principle for organizing a model: the interface does not expose internal structure. ≠ encapsulation (a programming term), ≠ black box (a way of viewing the system) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable attribute of a system, such as an input, output, mode, or state. ≠ creator characteristic (specific to a person as an agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Measure** | Observable value of a system characteristic at a given time. ≠ creator indicator (specific to a person as an agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management method that manages flow. ≠ Lean, ≠ Kanban | U.Method | (citing Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula alone, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Time for work to move from start to finish. ≠ cycle time, ≠ wait time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ downtime | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Share of flow time spent in touch time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Work in progress in the system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC steps: identify the constraint, exploit it, subordinate other decisions to it, elevate it, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (citing Goldratt) | formalized |
| **Constraint trichotomy** | Three types of constraints: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | Accounting based on throughput: T/I/OE. ≠ bookkeeping, ≠ management accounting | U.Method | (citing Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolve a conflict by uncovering its hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (citing Goldratt) | formalized |
| **Negative Branch Reservation** | Check a solution for chains of negative consequences. ≠ FMEA, ≠ risk analysis | U.Method | (citing Goldratt) | formalized |
| **Hidden assumption** | Belief underlying a conflict that connects its opposing sides. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale independence** | The systems approach applies regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-anthropomorphism** | Describe systems without assuming they are humanlike. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs | formalized |
| **Organism** | Biological system of the creator, embodied in the body, including the brain. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race car** | Analogy for the creator as a system: pilot plus machine. Mastery belongs to the pilot. ≠ metaphor, ≠ actual racing car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Constraint on system progress that serves as the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction of a creator's development over time, from the current state to the desired state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of civilization** | Direction of technoevolution that provides context for an individual's trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development gate** | Transition point between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | Method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality spectrum** | Range from fast (S1) to slow (S2) thinking. ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal balance** | Stable characteristic that captures the balance of four basic aspects of personality. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development project** | Temporary activity in which you develop yourself as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage window** | Period when a person can master a stage. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values map** | Artifact that visualizes the creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role map** | Artifact that visualizes a creator's current and target roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that defines a domain's SoTA and direction of development. ≠ aristocracy, ≠ ruling bureaucracy | U.Kind | docs | formalized |
| **Self-development dashboard** | Artifact for monitoring the state of the three self-development domains and personal balance. ≠ report, ≠ journal | U.Work | docs | formalized |
| **Balance assessment** | Method for assessing the state of the three self-development domains and the characteristics of the person. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream blockage** | Disruption in the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology integration** | Capability to use technology effectively as an extension of yourself. ≠ digital literacy, ≠ being a tech enthusiast | U.Characteristic | docs | formalized |
| **Value** | Behavioral invariant drawn from a worldview. Synonym: value as a principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. The Russian source uses an alternate spelling of the same term. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active leisure** | Recovery through purposeful activity. Synonym: active recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator role whose default stance is to master methods and culture. ≠ student, ≠ beginner | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator role that uses thinking to turn uncertainty into a task. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator role that produces a work product by applying a method. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator role that extends the boundary of knowledge and advances SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator role that passes on culture and replicates a system. ≠ teacher, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | The meeting of preparation and opportunity. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as fuel** | Principle: recover through enjoyment, not through obligation. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow hose of mastery** | Metaphor for progress limited by one method you have not mastered. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-reach limit** | Metaphor for what you can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding levels (0–4)** | Scale of depth of understanding, from initial familiarity to physical embodiment. ≠ Bloom, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic signal** | Observable sign of a system state that needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stagnation** | State in which effort produces no progress. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development signals** | Observable signs of movement along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | State in which the proportions between domains or characteristics are out of balance. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | Capability to maintain focus and context in the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | State of low free energy in which the model of the world matches reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that drives action. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | Analogy for the part of the creator that directs the system through thinking and decisions. ≠ personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater metaphor** | Analogy for role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ job position** | A role is a function in an activity. A job position is a place in an organization. The terms are not synonyms. | U.Episteme | docs | formalized |
| **Checkpoint** | Point at which you check progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of attention loss** | Classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline stage** | One of four phases of the Creative Pipeline. ≠ milestone, ≠ step | U.Kind | docs | formalized |
| **Execution environment** | Context in which a system applies a method: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot blind spots** | Areas in which a creator does not recognize their limits. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five roles that are available at the same time: learner, intellectual, professional, researcher, and educator. What changes is the share of attention each receives. ≠ sequence, ≠ career, ≠ development trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path of increasing caliber: social integration and career orientation → professional activity → organizational change → change in the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System replication** | Pass culture and methods to another agent. ≠ teaching, ≠ copying | U.Method | docs | formalized |
| **Social stratification** | Differentiation of creators and consumers in the context of technoevolution. ≠ inequality, ≠ classes | U.Episteme | docs | formalized |
| **Five roles** | Classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Psychological role hygiene** | Method for protecting mental well-being when switching between roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest degree of command of a method: automatic, adaptive, and transferable. ≠ information, ≠ experience. ⚠️ The term has two meanings: (1) a degree of mastery, as in "mastery degree"; (2) the role of a part, as in "mastery::role" (FPF R9, A.2). Distinguish them when modeling. | U.Capability | docs, R9:43 | formalized |
| **Passive rest** | Recovery through stillness and absence of exertion. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red zone** | State of critical imbalance that requires immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | Analogy for the instrumental part of the creator: exobody, exocortex, and AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other roles. ≠ personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about an action's results that guides adjustments. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of an activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Civilizational antifragility** | Capability of a society to grow stronger through disturbances. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge boundary** | Line between what is known and unknown in a domain. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information hygiene** | Method for protecting attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase diagnosis** | Method for identifying the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connect an abstract concept with concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career orientation** | Method for choosing roles and a trajectory based on dissatisfactions. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive hour of attention** | Maximum duration of focused work without a drop in quality. ≠ stamina, ≠ marathon | U.Characteristic | docs | formalized |
| **Single-focus rule** | Keep one focus active at any given time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition plan** | Artifact that sets out how to move from the current stage to the next. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Cultural transmission** | Method for replicating practices and a worldview in another agent. ≠ teaching, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline audit** | Method for assessing all stages of the Creative Pipeline. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role selection** | Method for choosing the priority role for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition criterion** | Verifiable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role separate from performer** | A role is a function. The role performer is the person performing it. ≠ personality, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ task** | A problem involves uncertainty. A task defines an action. The terms are not synonyms. | U.Episteme | docs | formalized |
| **Problem** | Uncertainty in an unstructured situation where it is not clear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | Defined action in a structured situation with acceptance criteria. You know what to do, but it is not done yet. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems analysis** | Turn a problem into a task by asking four questions: why, what, how, and when. ≠ analysis in general, ≠ diagnosis | U.Method | docs 1-4 §1.05 | formalized |
| **Systems analysis of the self** | Apply the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ diagnosis | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Kind of activity defined by a role and a method. It is a flow with an input, a transformation, and an output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work management** | Coordinate the work stream with attention to the bottleneck and to input and output quality. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material object ≠ description** | In 4D ontology, the object exists over time. The description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ product** | Activity is the process. A product is the result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ information** | Mastery is the capability to do something. Information is knowledge about something. ≠ competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a tool** | Thinking is a method for working with information, not a property. ≠ capability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = modeling** | All thinking consists of building and manipulating models. ≠ imagination, ≠ analysis | U.Episteme | docs | formalized |
| **Method as runtime** | Metaphor: a method is a program that the organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory design project** | Temporary activity to design a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the ground** | Create conditions for luck through skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning uncertainty into a task** | Method of the intellectual role: turn a problem into a concrete action. ≠ analysis, ≠ diagnosis | U.Method | docs | formalized |
| **Object of a role** | Object of activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race car feedback** | Assess the state of the creator system using external signals. ≠ reflection, ≠ assessment | U.Method | docs | formalized |
| **Scales of attention** | Classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **SoTA worship** | Uncritical reverence for the leading edge of a domain. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool perimeter** | The tools a creator uses, considered together. ≠ set, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction map** | Artifact that visualizes all dissatisfactions and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering approach** | Method that combines systems thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model dependence on its builder** | A model reflects its builder's worldview rather than the object itself. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor Question "Description of What?"** | Establish the meaning of a concept by asking what it describes. ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of stages and the competence quadrant** | Development stage and the competence quadrant are independent dimensions. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as machine code** | Metaphor: a worldview determines which thinking operations are available. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Personality machine code** | Deep beliefs that govern perception, including distinctions that operate before you become aware of them. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four text forms** | Classification of text stages: note → draft → seed → post. Each form has its own readiness criterion and does not require the previous form's standard of quality. ≠ list of document types, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning method that assigns tasks to fixed blocks of time in a calendar. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic Time Accounting** | Track time with tools such as WakaTime. The tools provide objective activity data without manual entry. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror agent** | Environment agent that reflects the pilot's state without judgment and helps the pilot notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Brake agent** | Environment agent that reduces the intensity or frequency of contact and calls for boundary management. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier agent** | Environment agent that supports regular, in-depth practice through questions and feedback. ≠ mentor, ≠ supervisor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve in a plan, usually 20%, that keeps unexpected events from derailing it. ≠ backup day, ≠ task reserve | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible thinking** | Turn thinking into material artifacts, such as notes and drafts, that others can check and share. ≠ thinking in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice note** | Audio recording of a thought as it occurs, for later transcription and integration into the pipeline. ≠ generic audio recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Access to methods** | Minimum set of practices (the six elements of learner culture) required to master any method. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. See learner culture / access to complexity in PD.FORM.147. | deprecated |
| **Leisure log** | Artifact in a pack that records leisure type, duration, enjoyment, and state. ≠ journal, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a strategy or method, with a check of the result. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and increments** | Development principle: combine small, repeatable steps into a pipeline for sustained growth. ≠ Planning, ≠ phased implementation | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapt the plan based on the difference between planned and actual results. ≠ failure, ≠ departure from the plan | U.Method | docs 1-2 §9 | forming |
| **Feynman criterion** | If you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly audit** | Check your system of methods monthly to prevent drift. ≠ crisis check, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-leisure** | Short recovery activity of 5–15 minutes during the day to maintain work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions aloud** | State a microdecision aloud ("I will do X") to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimum system** | Basic set of methods needed at the current development stage. It prevents adding complexity too soon. ≠ basic skill set, ≠ starter pack | U.System | docs 1-2 §10 | forming |
| **Thinking aloud** | Use speech to activate thoughts and clarify them for yourself without filtering them for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signal of a gap between the current and desired states that supplies energy for action. ≠ shortcoming, ≠ problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Spoken communication aimed at reaching agreement, with wording adapted to the audience. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Verbalizing a decision** | Say a microdecision aloud before recording it to identify resistance and clarify the decision. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Surroundings** | Agents, conditions, and tools that influence a creator through patterns of interaction. ≠ social circle, ≠ environment in general | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive state without exertion or purposeful activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision pipeline** | Sequence of steps: input (decision) → process (action) → output (capture) → feedback (check). ≠ process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction reframing** | Change the context of interaction with a brake agent by shifting topics, limiting time, or changing the format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context switching** | Transition between roles or activities. It has a cognitive cost, and a ritual helps manage it. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as capture** | Record an already formed thought. In Thinking in Writing, the thought forms during writing. ≠ draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Strategy broken down into concrete steps over time: what to do and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan versus actual** | Compare the planned and actual results to decide what to adjust. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time stream** | Direct time through protected slots and a budget instead of spending it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery protocol** | Procedure prepared in advance for when your state falls below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of connecting any abstract description to a concrete physical situation. Key question: "What does this look like in the physical world?" ≠ abstract systems thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | Agent that consists of a biological body and an exobody. For development tasks, use the operational projection "biological body ↔ IWE," where IWE is a subsystem of the exobody. Synonym: cyberperson. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Material object** | Object that exists in physical spacetime and that you can point to. ≠ description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking. It identifies the specific material object behind a description. | U.Method | PD.METHOD.035 | forming |
| **State scale** | Measurable dimension for creators to assess their own state on a scale from 0 to 5. | U.Characteristic | PD.METHOD.022 | forming |
| **Culture audit** | Assess the current state of the six elements of learner culture to identify gaps in its infrastructure. | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Use Checking the Hygiene Minimum (PD.METHOD.020) for the weekly baseline check. | deprecated |
| **Work products as traces of thinking** | Material artifacts that record thinking and make it visible and verifiable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a thinking tool** | Use speech to activate cognitive mechanisms that differ from writing: linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking notes to SoTA** | Connect educational notes to the current state of knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of methods** | Stable combination of methods that forms a personal self-development style. A gap in one method blocks the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Cross-format audio and text search** | Find a thought in a pack regardless of whether you captured it in audio or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Convert a voice note to text for use in the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery tracking** | Log leisure and state regularly to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work formulation** | Turn an idea into an instance of work by giving it a name, a readiness criterion, and a deadline (WP Gate). ≠ task assignment, ≠ Planning | U.Method | docs 1-2 §4 | forming |
| **Focus cycle** | Specific interval of focused work with a clear beginning, middle, end, and break. ≠ slot, ≠ interval alone | U.Method | docs 1-2 §2 | forming |
| **Draft as a trace** | Intermediate artifact of thinking. Its readiness criterion is "Do I understand what I think?" ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for thinking** | Read with pauses, capture ideas, and connect them to turn what you read into structured knowledge. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels both streams: work products and internal information. Leisure replenishes it and work consumes it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | Boundary within which the pilot has full control over IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | Principle of owning your IWE infrastructure: data and processes are portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | Infrastructure that hosts IWE: devices, repositories, packs, backups, and the development environment. ≠ IWE (the environment), ≠ equipment without processes | U.System | DP.IWE.010 | formalized |
| **Pilot security culture** | System of practices the pilot uses to protect IWE data and processes from loss and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transform data into a form that cannot be read without a key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double check** | Verify a decision by checking it twice. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life strategy** | Long-term development plan with a horizon of at least five years. It covers all roles and development directions. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stage stagnation** | State in which a creator does not advance to the next learner stage even though the necessary conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Six measurable characteristics of a cyberperson, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive leisure** | Consumption without recovery, such as scrolling or watching shows without reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five roles of the machine** | Functional roles of IWE: storage, processing, Planning, communication, and augmentation. ≠ tools, ≠ software functions | U.Kind | docs 1-1 | forming |
| **State of the art (SoTA)** | Leading edge of knowledge and practice in a domain. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery pillar** | One of the key elements of a recovery system: sleep, movement, nutrition, or leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Superobjective** | Ultimate personal aim that gives meaning to all other tasks. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal profile** | Description of the desired state across six directions over a five-to-ten-year horizon. ≠ résumé, ≠ target image | U.Kind | docs 1-1 | forming |
| **Worldview phase** | One of five positions on the worldview arc: "I do not know why" / "I can change" / "I am a system" / "My environment influences me" / "The world is a system, and I act within it." ≠ learning stage, ≠ mood | U.State | docs 1-1 | forming |
| **Personality characteristic** | Measurable attribute of personality as a system: systemic awareness, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in depth** | Protect against drift with several independent mechanisms at the same time. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically record the elements of your surroundings and classify them by type of influence. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Interaction conditions that determine the effect an environment agent has. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small, iterative steps instead of a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 §8 | forming |
| **Influence reduction** | Manage the boundaries of contact with a brake agent to keep your methods effective. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Method set** | List of methods without their interrelations. ≠ system, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative feedback** | Influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive feedback** | Influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Become aware of your state and actions through what others reflect back to you. ≠ introspection, ≠ deliberation | U.Method | docs 1-2 §7 | forming |
| **Focus rotation** | Once you master the bottleneck method, shift focus to the next constraint. ≠ multitasking, ≠ switching | U.Method | docs 1-2 §10 | forming |
| **System of influences** | Pattern of interactions that strengthens or weakens the creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | Status indicating how current a claim is, with a criterion for revisiting it. ≠ literature review, ≠ fashion | U.Episteme | docs 1-2 §8 | forming |
| **Influence transformation** | An agent changes functional type when the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | Use external influence to support regular, in-depth practice. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological integrity checklist** | Check that the pack, the methods, and the pilot's practice align. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method bottleneck** | Specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis effect** | Reject new evidence because it conflicts with established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time-management method: work for 25 minutes, then take a five-minute break. ≠ time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline stages** | Sequence of phases that turn knowledge into a work product. ≠ plan, ≠ project stages | U.Kind | docs 1-2 | forming |
| **Delayed retelling** | Check understanding by reproducing material after one or two days without consulting the source. Synonym: echo test. ≠ summary, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Write without editing to get past a block in thinking. ≠ draft, ≠ journal | U.Method | docs 1-2 | forming |
| **IWE as a thinking environment** | IWE function: provide conditions for high-quality thinking through quiet, context, and agents. ≠ tool, ≠ repository | U.System | docs 1-2 | forming |
| **Checking understanding through speech** | Explain something aloud to reveal gaps in your understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-righting toy** | Metaphor for resilience to disruptions: a system returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE function: visualize environmental influences so you can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE and the strategic Assistant** | IWE function: support strategic thinking through agents and protocols. ≠ task planner, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a planning system** | IWE function: combine planning cascades and directions into one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Stagnation as a diagnostic signal** | Treat lack of progress as a signal to identify the bottleneck, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that influence the quality of thinking and decisions. ≠ conditions, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of influences** | External factors in the surroundings that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive feedback** | Signal from the environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative feedback** | Signal from the environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | Effect of a favorable environment that multiplies results. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence reduction** | Reduce the effects of harmful environmental factors. ≠ isolation, ≠ ignoring them | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately examine experience to draw lessons from it. ≠ self-criticism, ≠ journal | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic audit of methods, habits, and resources. ≠ Planning, ≠ revision | U.Method | docs 1-2 | forming |
| **Influence transformation** | Turn a neutral environmental factor into an amplifier for development. ≠ neutralization, ≠ changing the environment | U.Method | docs 1-2 | forming |
| **Method set** | Personal combination of nine Self-Development Methods selected to fit a style. ≠ list of practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus rotation** | Switch sequentially between development directions to prevent imbalance. ≠ multitasking, ≠ Planning | U.Method | docs 1-2 | forming |
| **Drift prevention** | Check the system regularly to prevent it from drifting away from the chosen style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE method amplification matrix** | Matrix that maps each method to how IWE amplifies it through agents, templates, or rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological integrity checklist** | List of checks for verifying consistency among concepts and methods in a pack. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Informational reading** | Read for facts and orientation without aiming for deep understanding. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question rule** | Active reading method: stop and ask a question about what you just read. ≠ note-taking, ≠ annotation | U.Method | docs 1-2 | forming |
| **Macro-leisure** | Recover by disconnecting from work for at least half a day. ≠ vacation, ≠ weekend by default | U.Method | docs 1-2 | forming |
| **Meso-leisure** | Recover through regular activities outside work that last one to three hours. ≠ break, ≠ hobby treated as work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: two wings of flight** | Metaphor: Planning (tactics) and Strategizing (direction) depend on each other. This does not make them the same. | U.Episteme | docs 1-2 | forming |
| **Domain** | Subject area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Architectural decision that records context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent role that guides users through a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent role that identifies the system's state and bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol that lets an agent interact with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP server** | Software module that gives an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Keep agent contexts separate to prevent them from contaminating one another. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context contamination** | Context from one task leaks into another and distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer review** | Have an independent agent with an isolated context check a result. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Capability to trace a decision back to its original assumptions and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Mode in which you perform habitual actions without deliberate control. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest cycle of action, result, and Closing. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open loop** | An ORZ starts but does not reach a result or Closing. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work product of week planning: an allocation of 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Record a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary that, if crossed, creates confusion that cannot be resolved. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Audit and adjust a system regularly. ≠ repair, ≠ one-off check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Doing several tasks as if they were simultaneous, with a loss of efficiency on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work product brought forward from the previous session so work can continue. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate result** | Artifact that captures the state of an unfinished ORZ so it can resume later. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that determines how many parallel ORZ cycles an agent can manage without a drop in quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical time** | Irreversible resource of 168 hours per week that cannot go bankrupt. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of greatest efficiency under given resource constraints. ≠ maximum without constraints, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget exhausted** | State in which investing more time in the current ORZ is no longer effective. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-threshold state** | Operating mode in which an agent's decision quality falls to a critically low level. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Run multiple ORZ cycles simultaneously without losing quality by keeping their contexts separate. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context-switching cost** | Cost of moving between different task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Antipattern** | Common solution that looks right but produces predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive crash** | Sharp drop in thinking quality due to overload or resource depletion. ≠ error, ≠ malfunction | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Work unit with a fixed time and firm boundaries. It does not allow interruptions. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth aspect of IWE: mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second aspect of IWE: mode for coordination, Planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift the focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formal sequence of steps that produces a reproducible result. ≠ instructions, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol testing** | Check that a protocol works on real data before adopting it. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP design** | Design the interface through which an agent interacts with external tools using MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call parameters** | Arguments a caller passes to an MCP server to specify the request. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error handling** | Respond to failures in an agent ecosystem without losing context or integrity. ≠ ignoring errors | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematically check whether the actual state matches the stated state. ≠ control, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift control** | Detect early deviations from the target system state. ≠ monitoring, ≠ alarm | U.Method | docs 1-3 §7.05 | formalized |
| **IWE evolution** | Gradual development of a creator's infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that holds through every system change. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberate transformation of a system element that preserves invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that defines a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Category that identifies a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: model of agent behavior in terms of discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change in an agent's state when the FSM's transition conditions are met. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an epistemic graph that represents a concept or claim. ≠ thesis, ≠ fact | U.Episteme | docs 1-3 §9.03 | formalized |
| **Edge** | Connection between vertices in an epistemic graph that records a dependency. ≠ reference link | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records a choice among alternatives and the rationale for that choice. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution economy** | Assess an agent's contribution by measurable results rather than time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period for verifying a contribution before the system recognizes the result and awards "shares." ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Send a request to several agents in parallel to gather alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediary agent that routes requests between the user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Direct a request to the most suitable agent or tool in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual boundary** | Line between two concepts drawn by thinking rather than given by nature. Crossing it creates confusion that cannot be resolved. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of knowledge about how to act in a domain, including principles, theory, and foundations. ≠ method, ≠ instructions | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capability, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems approach 1.0** | Classical paradigm: a system is an object in the physical world that exists independently of an observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems approach 2.0** | Stakeholder-centered paradigm: a stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems approach 3.0** | Scale-independent, non-anthropomorphic paradigm: regularities hold across scales, and systems are not humanlike. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | Property of a system that cannot be reduced to the sum of its parts. Removing or changing one part changes the whole in unpredictable ways. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | Hierarchical organization in which each system is both a supersystem for its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal development environment** | Creating system around the creator. Its space, tools, rituals, and relationships together provide conditions for growth. ≠ surroundings, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-development** | Change the structure of the self as a system. Transform personality, mastery, or the environment rather than accumulating elements. ≠ self-education, ≠ skill building | U.Process | docs 1-4 §9.06 | formalized |
| **Three streams** | Model of personal life as three interconnected streams: work products, information, and energy. Blocking one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | Acting system that sets or accepts goals, plans and performs actions, and draws on resources. Examples include a person, AI agent, team, or organization. Agency here means assigning the agent role to a system, not a separate type. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Rule for resolving contradictions: if a pack and a downstream system disagree, the pack is authoritative, and the downstream system needs updating. Synonym: Source-of-Truth. | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework. The core of the FPF library presents methods as patterns for solving complex problems, expanding capabilities, and developing further. In the IWE source chain, FPF sits above SPF and packs. ≠ principles of a single domain (a pack holds those) | U.Episteme | FPF (Readme); Pack → SPF → FPF source chain (the pack's CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the current state of the machine (packs, agents, and automation) and the pilot's intent. Drift is inevitable because the context changes faster than the pack does. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Intent** | Direction the pilot sets for the machine: which methods to use, which standards to follow, and which goals to pursue. ≠ drift (which occurs when intent stays the same but the machine changes without alignment) | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge base** | Repository that archives information without transforming it during work. ≠ IWE, ≠ pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological integrity** | State of a pack in which each concept has one definition and one place. Homonyms have explicit qualifiers. SoT resolves contradictions between sections. Each concept has a path to FPF, and checks identify and remove duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | Role that calculates a stage automatically. It computes the pilot's behavioral characteristics from events such as commits, completed tasks, logged time, and pack updates. It does not interpret them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a note repository** | Store structured educational notes in a pack repository. Organize them in directories and link them to methods, forms, and the SoTA section. ≠ note archive in an app | U.Method | docs 1-2 §3.07 | formalized |
| **Signs of unease** | Signals of a gap between a system's current and expected states, such as frustration, irritation, and fatigue. They are an emotional form of dissatisfaction. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-intention cycle** | Motivational subsystem of thinking mastery. It has seven stages, from recording the current state and comparing it with the desired state to monitoring action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Life cycle** | Evolution of a system over time: a sequence of states from its emergence to its disappearance. Life cycle 1.0 follows a waterfall of linear phases. Life cycle 2.0 follows a spiral of feedback loops. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Change in the structure of the self as a system: a new program, roles, boundaries, and streams. It is a qualitative leap, not quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a system** | A person viewed as a system with subsystems. Each level has its own function, boundary, and relations to other levels. ≠ personality | U.System | docs 1-4 §6.06 | formalized |
| **Four types of description** | Classify system descriptions by the question they answer: functional (what it does), modular (what it consists of), spatial (where it is), and cost (what it costs). ≠ four kinds of system | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy versus resource** | Distinction between constraints. A policy constraint comes from rules, procedures, or beliefs. A resource constraint comes from a shortage of time, people, or money. ≠ "not enough resources" as a default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict resolution** | Theory of Constraints method: identify the hidden assumption both sides share and find a solution that meets both sides' needs without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent model** | Formalization of an agent. Functional decomposition uses two axes: biological versus external, and hardware versus mental functions. Modular decomposition distinguishes the biological body from the exobody. ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map with a 3×2 matrix, a base, and a horizon. It integrates the pack's formalizations to describe how a creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **Body support states** | Five states of bodily support: standing, balancing, entering a fall, slowing the fall, and landing. Each has background responses. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relations Between Kinds

| Subject | Relation | Object | Example |
|---------|----------|--------|---------|
| Method (M) | produces → | Work product (WP) | PD.METHOD.001 → PD.WP.001 |
| Failure mode (FAIL) | disrupts ← | Method (M) | PD.FAIL.001 ← PD.METHOD.001 |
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
│   ├── Personal scope
│   └── Composure
├── States (STATE) — temporary operating modes
├── Roles (ROLE) — functional positions in activities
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

| Concept in this pack | Related pack | Concept in that pack |
|----------------------|--------------|----------------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — indicators synchronize the digital twin |
| Role in an activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | Path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author revised the three-stream terminology to describe two streams with energy as a resource and adopted the name Weekly Identification and Removal of a Stream Bottleneck for PD.METHOD.023. The pack author reclassified access to complexity as a description (U.Episteme, forming), withdrew learner lifestyle, learner culture audit, access to methods, and culture audit, and aligned the six outcomes of Personal Development with the hygiene minimum (description, PD.FORM.001 §3). The wording awaits approval from the pack author.

> On 16 December 2026, the pack added the four modes of action from the withdrawn PD.METHOD.066. The entry retains the original wording of the four modes, includes the full phrase "wherever it goes, it goes," and identifies the comparison marked ≠ as a paraphrase. Do not release the entry in the Method Library until the wording has been checked against the recording. The wording awaits approval from the pack author.

