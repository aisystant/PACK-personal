# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of kinds, key concepts, and relationships for the PD Pack.
> Each concept has a parent concept in the SPF base ontology (SPF.SPEC.002, section 2).

---

## 1. Kinds

> This Pack uses base kinds from SPF and extended kinds that it defines.
> The required **FPF concept** column gives the parent concept from the SPF base ontology.

### 1.1. Base kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is not) |
|-----|-----|-------------|-------------|-----------------|
| `M` | Method | U.Method | Description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work product | U.Work + U.Episteme | Observable result of applying a method; exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure mode | — (SPF-specific) | Common misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary that, if crossed, creates irresolvable confusion | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Navigation structure that shows relationships between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable axis for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA annotation | — (SPF-specific) | Status that shows whether a claim is current, plus a criterion for revisiting it | ≠ literature review |

### 1.2. Extended kinds (defined by this Pack)

| Code | Kind | FPF concept | Definition | ≠ (what it is not) |
|-----|-----|-------------|-------------|-----------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architectural description of the creator model: layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function a creator performs in an activity within a context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode in which a creator operates | ≠ characteristic (stable), ≠ learning phase |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, direction, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Classification unit for a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain glossary

> Key domain concepts. See [01A-bounded-context.md](01A-bounded-context.md) for full definitions.
> The required **Parent concept (SPF)** column identifies the universal concept in the SPF base ontology to which each domain term belongs.

| Term | Definition | Parent concept (SPF) | Related to | Status |
|--------|-------------|---------------------------|----------|--------|
| **Creator** | Object of description with measurable characteristics, such as agency and personal scale. An engineering object, not a specific person | U.System | PD.ARCH.001 | formalized |
| **Creator characteristic** | Stable, measurable attribute of a creator, such as agency, personal scale, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode in which a creator operates. The current set of characteristics determines it | U.Flow | PD.STATE.001 | formalized |
| **Role in an activity** | Functional position a creator occupies: agent, analyst, mentor, or architect. One person can perform different roles | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | Capability of an agent to achieve results reliably. Not information, a description, or a skill | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of knowledge: an automated sequence of actions. It is part of knowledge, not all of it | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's framework for interpreting the world: ontology, values, and methods. It lives in the agent, not in a repository | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for recording time spent to analyze how you invest attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or calculable sign of a creator's state, either quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, directions, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time investment** | Putting time into activity that yields a return: growth, knowledge, or a product. ≠ time waste (no return), ≠ Time Accounting (recording) | U.Method | PD.METHOD.001 | formalized |
| **Time waste** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five classes of work** | Classification of activities into five categories: ongoing, temporary, important, current, and urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected slot** | Time block with a protection rule: skip it rather than reschedule it. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the 168 hours in a week across activity categories. ≠ record of actual time, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | Focused work interval (25 minutes) with a mandatory break. ≠ just a timer, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | Pomodoro with a reward for completion to reinforce motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | Trigger that starts a slot by naming the role, method, and work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool that automatically tracks time in a development environment. ≠ manual Time Accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed retelling. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for information** | Reading quickly and in volume without stopping to think or capture ideas. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Educational Note** | Artifact of slow reading that captures a thought through distinctions. ≠ quotation, ≠ summary notes | U.Work | docs 1-2 §3 | formalized |
| **Draft** | Intermediate form of Thinking in Writing that is not ready for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause rule** | Stop after reading to reflect and capture a thought. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection rule** | Connect new knowledge to what you already know when you capture it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Decision pause** | Point at which you consciously choose whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo test** | Retell material after one or two days to check retention. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-language check** | Check your understanding by explaining something in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery that supports the creator system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active recovery** | Recovery through purposeful action, such as walking, exercise, or creative activity. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned leisure** | Recovery system at three levels: micro, meso, and macro. ≠ incidental rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of carrying out an activity, or how we act.<br>Example: front crawl and breaststroke are methods of swimming. Instead of asking “How do you swim?” we ask “Which method do you use to swim?”<br>A professional knows the methods they use in their work.<br>A method specifies how to act. A system in a role performs the work. Do not say “the method did X.”<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner culture** | Practices a learner treats as the norm and needs to engage with SoTA: a protected slot, a weekly attention budget, rhythms for starting and finishing, recovery, and work products as traces of thinking. ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery degree** | Classification of mastery: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::role** | Role of a part of the organism, brain, or exocortex that enables work according to a method. ≠ mastery degree, which describes quality rather than a functional role. In FPF, mastery can be both a role and a characteristic. Distinguish the two when modeling | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck method** | Focus development on the one method that limits progress. ≠ planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | Small iterative step rather than a large leap. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → Reflection → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Develop understanding by putting thoughts into text. ≠ recording an already formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | Partly developed text between a draft and a published post. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final work product of Thinking in Writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Write without slowing down or censoring yourself to get past a block. ≠ draft, ≠ journal | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Boundary between thinking and producing a work product, with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Develop understanding by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of understanding, the opposite of plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environmental agent** | Functional role in a system of influences: amplifier, brake, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Design the environment of influences by choosing agents, conditions, and tools. ≠ adaptation, ≠ incidental surroundings | U.Method | PD.METHOD.007 | formalized |
| **Environment audit** | Inventory the influences on a creator by agent type. ≠ introspection, ≠ assessment of colleagues | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Artifact of an environment audit: a table of agents × types of influence. ≠ list of friends, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Development direction chosen based on values and dissatisfaction. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction of action derived from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing headquarters** | Operating system that carries out Strategizing in IWE using PD.METHOD.008. It combines a person who owns the decisions, a configured AI environment, and a physical workspace. A stable routine connects them for preparing, approving, and retaining decisions about direction and plans. ≠ method (the headquarters is one implementation), ≠ strategizing session (an episode of its work), ≠ records (plans and minutes), ≠ the strategist and planner roles (assignments within it), ≠ external services it uses | U.System | PD.METHOD.008 | forming |
| **Between-session work of the strategizing headquarters** | The headquarters carries out the approved plan and prepares facts for the next session. It gathers facts continuously, the person makes quick decisions within the plan, and overnight preparation supports Closing and Opening. The person changes direction, priorities, and strategy only in a session. ≠ strategizing session (a time-limited episode when the person can change the plan), ≠ ORZ tick (one transition, partly automated), ≠ plan (the description it follows) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Point that limits system progress and therefore becomes the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work stream** | Movement of tasks through the creator's system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value stream** | Movement of meaning and results to the recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Turn a strategy into specific steps scheduled over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | Expectation about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between plan and actual results that informs an adjustment. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Learner Planning Cascade** | Hierarchy of plans from the year down to the day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-priority rule** | Limit to three active priorities to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal self-development style** | Individual combination of methods that forms a stable pattern. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development stage** | Classification of a creator's personal scale and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Instant gratification** | Anti-pattern: seeking recovery through an immediate dopamine reward without making an investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **State scale (0–5)** | Self-observation tool for measuring productive state. ≠ diagnosis of illness, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Bounce-back protocol** | Recovery procedure for when your state falls below the working threshold. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive state** | Desired operating mode for a creator, measured on a scale from 0 to 5. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview arc** | Five worldviews along the development path: “I do not see why” → “I can change” → “I am a system” → “My environment influences me” → “The world is a system, and I act within it.” ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Phase of the worldview arc** | One of five positions on the arc: the worldview through which a person interprets reality at that point. ≠ learning phase, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | Project and method for developing yourself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systemic view of the world** | Strategy for seeing the world in terms of objects, relationships, boundaries, and levels. ≠ systematicity, ≠ analytical ability | U.Episteme | PD.FORM.136 | formalized |
| **Activity outlook** | Characteristic that describes the range of activities a person is familiar with. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal caliber** | Largest scale at which a system the person creates operates. Five scales: personal → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ activity scope (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of individuals with the agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Ability and willingness to initiate change at the scale of a system and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four grounds for action** | Distinguishes what a choice of action rests on: “what you want to do” — personal comfort and satisfaction; “what you can do” — Brownian motion, “you end up wherever you end up”; “what you need to do” — aiming, making a project decision, and exercising Victorian discipline; “what you do out of habit” — culture, “one more thing people do in projects.” The distinction does not map to stages. Do not release it to the Method Library until it has been checked against the recording of the 7 May 2026 talk at the Community of Engineer-Managers laboratory. ≠ method (there are no steps), ≠ motivation (the agent's paraphrase, not the original wording) | U.Episteme | PD.FORM.087 §8c (formerly PD.METHOD.066, retired) | forming |
| **Life mastery** | Methods for managing your life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person creates by resolving dissatisfaction or being confident that it will soon be resolved. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Grand idea** | Large-scale idea that guides development over a long horizon. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means available to an agent to achieve goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personhood** | System model of a person as an agent: their desires, capabilities, and resources. ≠ biological person, ≠ functional role | U.System | PD.FORM.118 | forming |
| **Society** | System scale at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (apparatus of government) | U.System | PD.FORM.119 | forming |
| **Humanity** | Largest system scale: all humans as a species united by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | Guide an agent deliberately creates to direct action and connect personal experience with creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | Ability to reconsider a choice at a decision pause by taking more information into account. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Apply a method in real activity, get feedback, and develop a skill. ≠ theory, ≠ one-off action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberate transmission of a worldview across generations, including metamodels, principles, and values. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System for passing on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ living next door | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people with shared interests and activities. It provides an environment for sharing knowledge and creating things together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal knowledge management environment: IWE, packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | Map of 16 transdisciplines that serves as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | Discipline that cuts across all knowledge domains. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking tool** | Method or model from a transdiscipline that you can apply to any object to obtain a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a status)** | Status that shows whether a claim is current, plus a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | SPF-specific | formalized |
| **Double gate** | Attestor (bh) and Diagnostician (cp): two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six elements of learner culture** | Classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Retired on 16 December 2026. See PD.FORM.147, section 4, for the readiness practices | deprecated |
| **Readiness for complexity** | Learner culture as a condition for mastering complex methods. The practices are the same as in the “Learner culture” row. ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence quadrant** | Four stages of mastery: unconscious incompetence → conscious incompetence → conscious competence → unconscious competence. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (cited Burch) | formalized |
| **Learner lifestyle** | Self-development as a norm, not a project. ≠ Daily Routine, ≠ discipline | U.Method | Retired on 16 December 2026. PD.FORM.147 does not define this concept, and the former method 021 is retired | deprecated |
| **Self-development slot** | Fixed block of time dedicated to self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-regulation** | Skill of noticing your state before it drops below the working threshold. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Negative utility of work** | Explanation of procrastination in terms of gain versus cost. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner culture audit** | Diagnose the state of the six elements on a scale from 0 to 10. ≠ personality test, ≠ questionnaire | U.Method | Retired on 16 December 2026. The six elements are retired. PD.METHOD.020, Checking the Hygiene Minimum, provides the weekly baseline check | deprecated |
| **Hygiene minimum** | Six outcomes of Personal Development (LR): development rhythm, being your own customer, balance and resources, getting unstuck, organization and noise reduction, and exocortex and modeling. Check them with PD.METHOD.020. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six outcomes of Personal Development (LR)** | Description of the six program outcomes. Same concept as the “Hygiene minimum” above. Check them with PD.METHOD.020. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a principle** | Invariant of behavior, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Higher goal** | Long-term guide that lies beyond what is attainable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's principle of optimism** | “Anything that is not forbidden by the laws of physics is possible.” ≠ positive thinking, ≠ technocracy | U.Episteme | (cited Deutsch) | formalized |
| **Fast thinking (S1)** | Intuitive, automatic thinking that uses heuristics. ≠ emotions, ≠ reflexes | U.Episteme | (cited Kahneman) | formalized |
| **Slow thinking (S2)** | Analytical, deliberate, resource-intensive thinking. ≠ Reflection, ≠ philosophy | U.Episteme | (cited Kahneman) | formalized |
| **Memetics** | Discipline that studies cultural transmission through units of culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission: an idea, behavior, or style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technologies rather than genes. ≠ progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | Physical extension of a person: clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (cyberhuman) | formalized |
| **Six cybercharacteristics** | Classification: agency, intellectual development, stress tolerance, resource capacity, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge compilation** | Incorporate knowledge into a worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car audit** | Diagnose the Race Car's components, the Pilot and the Machine, and the links between them. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Cognitive resonance** | Sign of productivity: a state of being fully immersed in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Concept-guided attention** | Use concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three self-development planes** | Three deliberately different planes of self-development, each with its own object: biological (organism), personal (personhood), and activity (mastery). They are three ways to work on yourself, not components of one system. ≠ body, spirit, and soul; ≠ three-level model | U.System | docs (cyberhuman) | formalized |
| **Cybercharacteristic** | One of six measurable attributes of a cyberhuman. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two streams and energy as a resource** | The two streams are work products and internal information, which has learning and reference tracks. Energy is a resource for both streams. Check it first. Formerly “Three streams of personal life.” ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Each week, check energy, find one blockage in one of the two streams, set one rule, and count accepted results a week later. Formerly “Managing three streams.” ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ tidiness | U.Characteristic | docs 1-3 | formalized |
| **Systemic awareness** | Ability to see systems and their structure. ≠ analytical ability, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment: an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five natures of IWE** | Classification: Workshop, Iron Human, Avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ app functions, ≠ five kinds of IWE architecture (ISO 42010). Order: work → life → learning | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First nature of IWE: an environment for getting everyday work done. It does not teach. It helps you work more accurately and quickly. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second nature of IWE: an augmenting suit. The pilot and IWE form a new system that multiplies what the pilot already does. ≠ Avatar (connection to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third nature of IWE: a personal IWE is a node through which the pilot connects to something larger: community methodology, organizational knowledge, or a shared endeavor. ≠ Iron Human (augmentation of the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth nature of IWE: an environment you cultivate. It does not come ready to use. It grows as the pilot invests in it and degrades without care. ≠ Iron Human (augmentation), ≠ the Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth nature of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-nature model called it “Mentor.” ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a domain: the boundary of its conceptual space. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses Pack concepts without introducing domain concepts of its own. Examples include a project, program, bot, or course. It operates at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as levels)** | Levels of principles: zeroth principles are ZP (Zeroth Principles); first principles are FPF (First Principles Framework); second principles are the domain principles a Pack documents according to SPF (Second Principles Framework); third principles are DS (Downstream System). Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack manifest** | Root document of a Pack: boundary, entities, and relationships. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack entity** | Kinds in a Pack: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document family** | Group of documents of the same kind in a Pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Starting structure and recipe for creating a work product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | Medium that carries knowledge and results from an action performed during work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an architectural decision, its context, and its consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assess an architectural decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (cited Anthropic) | formalized |
| **Agent type** | Classification: script or agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context isolation** | Prevent context contamination between agents. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton mode** | AI augments the pilot rather than replacing them. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (anti-pattern)** | An LLM acts without the pilot's involvement, the opposite of an exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Replacement** | Opposite of delegation: the AI does the work, and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive independence** | Test: “If I take away the AI, do I still have the skill?” ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Attention architecture** | System for managing attention: roles, signals, and priorities. ≠ task manager, ≠ calendar | U.System | DP.M.008 | formalized |
| **Stop lever** | Pre-action gate: a check before acting. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check conditions before starting an action. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance criterion** | Property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture knowledge in a Pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extract patterns and principles into a Pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (Pack entity D)** | Kind of document that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | Recurring regularity that you can identify as a class. ≠ trend, ≠ law | U.Kind | Capture-to-Pack | formalized |
| **Multi-agent operation** | Use multiple models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward delegation** | Hand off a task from a more capable model to a less capable one. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Multi-session operation** | Run parallel sessions with different agents. ≠ multitasking, ≠ switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (anti-pattern)** | Switch chaotically without carry-over. ≠ multi-session operation, ≠ parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time multiplier** | Sum of closed work products divided by WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work product budget** | Time allocated to a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus work product** | Kind of work product that requires at least one hour of deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular IWE servicing using a pattern log. ≠ backup, ≠ audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern log** | Maintenance artifact that records recurring patterns. ≠ log, ≠ journal | U.Work | DP.M.008 § 12 | formalized |
| **System evolution (four questions)** | Daily retrospective: What works? What does not? What is new? What should you remove? ≠ retrospective, ≠ Reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop list** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Prepare all materials before starting work. ≠ planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift-detection** | Check for divergence between a Pack and a DS. ≠ diff, ≠ audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit and post-tool. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Machine feedback** | Signal of a mismatch between expected and actual results. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context window** | Size of an LLM's input in tokens. ≠ memory, ≠ cache | U.Characteristic | (cited LLM) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (cited LLM) | formalized |
| **Context Engineering** | Design context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable creator characteristic: the ability to formulate and decompose a task and retain context. ≠ erudition, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **Awareness of AI delegation boundaries** | Ability to maintain clear, justified boundaries between what you delegate to AI and what remains your responsibility. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four AI delegation boundaries** | Four areas where delegation entails significant losses: competence, decisions, public voice, and close relationships. ≠ technical limits | U.Episteme | PD.FORM.110 | forming |
| **Five cultural shifts of the AI era** | Shifts in intellectual work culture: formalizing intent, orchestrating agents, extracting lessons from experience, working in parallel, and designing the environment. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly “Three skills for managing AI”) | Apply management skills to working with AI: specify the task, give feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A prompt is an artifact that gives a thought external form. Thought is the ability to ask questions, break down tasks, and retain context. Develop your thinking, not the prompt | A.7 Distinction | D.168 | forming |
| **Epistemic graph** | Knowledge graph with epistemic_status. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Status of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems Thinking** | Tool for analyzing systems through concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System boundary** | Dividing line between a system and its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System environment** | Systems external to the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | Appearance of new properties of a whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System scale** | Scale within the hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional object** | Object defined by its function rather than its structure. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical object** | Material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional position in a system, defined by what needs doing and independent of who does it. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job position** | Organizational unit that ties authority and responsibility to a position in the structure. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role performer** | Specific person or agent performing a role at a given time. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System function** | Desired action or result that explains why the system exists. Answers “Why?” ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System composition** | Components and relationships that implement the function. Answers “What is it made of?” ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional approach** | Method of analysis and design: define the function first and use it to choose the composition. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System partitioning** | Decide how to decompose a system into parts by function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Composition and proportions of elements** | Identified parts and their relative proportions. Emergent properties depend on those proportions. ≠ list, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System naming** | Assign a name that captures the system's function and separates it from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a boundary** | A name establishes what belongs to the system and what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System embodiment** | Physical existence of a system in spacetime. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System description** | Mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Record of a possible state of the world. It always describes a specific physical object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System documentation** | Artifact that records a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Triple distinction** | Distinguish three levels of a system's existence: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-based description** | Description of a system through its role in an activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of use** | How people use a system in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction modules** | External interfaces of a system. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Subject of interest** | What a role attends to in a system. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role interest** | Interest that comes from a role, not from the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority of one aspect of a system over another, based on the role. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role with an interest in an object. The system's boundaries and properties depend on that interest. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a system must provide for continued existence. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | Verifiable statement about a system property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **System constraint** | Condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Vision role: the person who sees opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Vision creator** | Role that formulates a system description before the system exists physically. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial hypothesis** | Testable statement about a system of interest: who it is for, what properties it has, and how to test it. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design role: the person who creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes resources. ≠ administrator, ≠ supervisor | U.RoleAssignment | docs | formalized |
| **Enterprise architect** | Role that designs an organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development director** | Role that manages a system's evolution. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organization designer** | Role that creates organizational structures. ≠ reorganizer, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result delivered to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service offering** | Service contract with acceptance criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creating system** | System that creates the system of interest. ≠ factory, ≠ role performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational unit** | Structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational role** | Function an organizational unit performs in the creating system. ≠ job title, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which someone creates a solution. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project system of interest (role)** | Role a system plays in a specific project, not a subclass of systems. The same physical system can play different roles in different projects: system of interest, creating system, or supporting system. ≠ class of systems, ≠ system subtype. Notation: `physical_system#system_of_interest:project_X`. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-role** | Functional participation of a system in a context. A system-in-role performs the work. The role specifies the method and expectations but does not do the work itself. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class. | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation system** | System that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation chain** | Pipeline for creating a system, from need to operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended enterprise** | System that includes all participants in the creation chain. The chain defines the boundary, not the legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem transition** | Move up one system level to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four review questions** | Why, what, how, and when: a structure for system analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System map** | Artifact from a system review that shows objects, relationships, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 table** | Matrix of roles × systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that transforms input into output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, roles, and flows. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Step** | Levels in a system's life cycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key project entity whose state determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key project entity (alpha)** | Object whose state represents project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work product** | Observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal check** | Validation: does the product solve the problem it exists to solve? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation check** | Verification: is the product complete, free of errors, and of sufficient quality? ≠ audit, ≠ control | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Check whether a result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | “Are we making the right thing?” Check the value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | “Are we making the thing right?” Check conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black box** | External description of a system in terms of inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **Transparent box** | Internal description of a system's structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Four kinds of description** | Functional, modular, spatial, and cost descriptions. ≠ kinds of models, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of models: a language for description. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of the same system. ≠ set, ≠ library | U.Episteme | docs | formalized |
| **Integrated (mega-)model** | Assembly of models into a single description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and output** | Information or material flows into and out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-box function** | Externally visible behavior of a system: transformation of inputs into outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal structure** | Structure of a system viewed as a transparent box: subsystems, relationships, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Divide a system into subsystems according to a selected principle. ≠ level-by-level decomposition (successive levels of detail), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional description** | Describe a system by what it does. ≠ modular description (by its parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular description** | Describe a system by its modules: physical or logical parts. ≠ functional description (by its functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial description** | Describe a system by the positions and relationships of its parts in space, such as a layout or schematic. ≠ modular description (by its parts), ≠ technical drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost description** | Describe a system by how costs fall across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-down modeling** | Build a model from general to specific. Start with a black box, then add detail in stages. ≠ detailed design, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of detail** | Resolution of the system description in a model. ≠ system level (in the hierarchy of systems), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-level decomposition** | Divide a system into parts at successive levels of detail without skipping any. ≠ division, ≠ top-down modeling (the direction of modeling) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface specification** | Artifact that describes the rules for interaction between a system and its environment: inputs, outputs, and modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation hiding** | Modeling principle: the interface does not expose details of the internal structure. ≠ encapsulation (a programming term), ≠ black box (a way of viewing the system) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable attribute of a system, such as an input, output, mode, or state. ≠ creator characteristic (specific to a human agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Measure** | Observable value of a system characteristic at a given moment. ≠ creator indicator (specific to a human agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management method based on managing flow. ≠ Lean, ≠ Kanban | U.Method | (cited Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula, ≠ law of nature | U.Episteme | (cited) | formalized |
| **Flow Time / Lead Time** | Time for work to move from start to finish. ≠ cycle time, ≠ wait time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent in a queue. ≠ latency, ≠ idle time | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Ratio of touch time to flow time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Work in progress in a system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC steps: identify, exploit, subordinate, elevate, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (cited Goldratt) | formalized |
| **Constraint trichotomy** | Three types of constraint: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | Accounting based on throughput: T/I/OE. ≠ financial accounting, ≠ management accounting | U.Method | (cited Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolve a conflict by identifying hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (cited Goldratt) | formalized |
| **Negative Branch Reservation** | Check a decision for risks along negative branches. ≠ FMEA, ≠ risk analysis | U.Method | (cited Goldratt) | formalized |
| **Hidden assumption** | Belief that connects opposing positions and underlies a conflict. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale independence** | The systems approach applies regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-anthropomorphism** | Describe systems without treating humans as the default model. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems Approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | Biological system of a creator. Its physical bearer is the body, including the brain. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | Analogy for a creator as a system: Pilot and Machine. The Pilot includes mastery. ≠ metaphor, ≠ actual race car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Point that limits system progress and therefore becomes the focus of development. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction of a creator's development over time, from the current state to the desired state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of civilization** | Direction of technoevolution as the context for an individual trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development gate** | Transition point between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | Method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality spectrum** | Range from fast thinking (S1) to slow thinking (S2). ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal balance** | Stable characteristic that describes how well four basic aspects of personhood fit together. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development project** | Temporary activity in which you develop yourself as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage window** | Period when a stage is open for mastery. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values map** | Artifact that visualizes a creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role map** | Artifact that visualizes a creator's current and intended roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that sets the SoTA and direction of development in a field. ≠ aristocracy, ≠ ruling bureaucracy | U.Kind | docs | formalized |
| **Self-development dashboard** | Artifact for monitoring the state of the three planes and personal balance. ≠ report, ≠ journal | U.Work | docs | formalized |
| **Balance diagnostics** | Assess the state of the three planes and personal characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream blockage** | Disruption in the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology integration** | Ability to use technology effectively as an extension of yourself. ≠ digital literacy, ≠ being a geek | U.Characteristic | docs | formalized |
| **Value** | Behavioral invariant that follows from a worldview. Synonym: value as a principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. The source uses two spellings for this term. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active leisure** | Recovery through purposeful action. Synonym: active recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator role that takes mastering methods and culture as its starting point. ≠ student, ≠ beginner | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator role that uses thinking to turn uncertainty into a task. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator role that produces a work product by applying a method. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator role that extends the knowledge frontier and advances the SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator role that transmits culture and replicates a system. ≠ instructor, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | Coincidence of preparedness and opportunity. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as fuel** | Principle: recover through enjoyment rather than duty. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow hose of mastery** | Metaphor: one method you have not mastered limits your progress. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-reach limit** | Metaphor for the limit of what you can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding levels (0–4)** | Scale of depth of understanding, from initial familiarity to physical embodiment. ≠ Bloom, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic signal** | Observable sign of a system state that needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stalling** | State in which effort does not lead to progress. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development signals** | Observable signs of progress along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | State in which the proportions between planes or characteristics are off. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | Ability to retain focus and context in the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | State of low free energy: the world model matches reality. ≠ enjoyment, ≠ success | U.State | docs | formalized |
| **Free energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that drives action. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | Analogy for the part of a creator that steers through thinking and decisions. ≠ personhood, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater metaphor** | Analogy for role behavior: actor, mask, stage, and audience. ≠ game, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ job position** | Distinction: a role is a function in an activity, while a job position is a place in an organization. ≠ synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | Point for diagnosing progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of attention loss** | Classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline stage** | One of the four phases of the Creative Pipeline. ≠ step, ≠ action | U.Kind | docs | formalized |
| **Execution environment** | Context for implementing a method: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot blind spots** | Areas in which a creator does not recognize their own limitations. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five roles available at the same time: Learner, Intellectual, Professional, Researcher, and Educator. The share of attention each role receives changes. ≠ sequence, ≠ career, ≠ Development Trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path to greater caliber: integration into society and career orientation → professional activity → organizational change → changing the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System replication** | Transmit culture and methods to another agent. ≠ instruction, ≠ copying | U.Method | docs | formalized |
| **Social stratification** | Differentiation of creators and consumers in the context of technoevolution. ≠ inequality, ≠ classes | U.Episteme | docs | formalized |
| **Five roles** | Classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Psychological role hygiene** | Protect your mental well-being when switching between roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest degree of command of a method: automated, adaptive, and transferable. ≠ information, ≠ experience. ⚠️ Two meanings: (1) degree of command, see “Mastery degree”; (2) role of a part, see “Mastery::role” (FPF R9, A.2). Distinguish them when modeling. | U.Capability | docs, R9:43 | formalized |
| **Passive rest** | Recovery through stillness and absence of exertion. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red zone** | State of critical imbalance that requires immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | Analogy for the instrumental part of a creator: exobody, exocortex, and AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other roles. ≠ personhood, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the results of an action that guides adjustment. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of an activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Antifragility of civilization** | Ability of society to grow stronger in response to disruptions. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge frontier** | Boundary between what is known and unknown in a field. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information hygiene** | Protect attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase diagnostics** | Identify the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connect an abstract concept to concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career orientation** | Choose roles and a trajectory based on dissatisfaction. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive hour of attention** | Maximum duration of focused work without a drop in quality. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **One-focus rule** | Keep one active focus at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition plan** | Artifact that lays out the move from the current stage to the next. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Cultural transmission** | Replicate practices and a worldview in another agent. ≠ instruction, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline audit** | Diagnose the state of all stages of the Creative Pipeline. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role selection** | Determine the priority role for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition criterion** | Verifiable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role separate from its performer** | Distinction: the role is the function, and the performer is the person. ≠ personhood, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | Distinction: a problem is uncertain, while a task is a defined action. ≠ synonyms | U.Episteme | docs | formalized |
| **Problem** | Uncertainty: an unstructured situation in which it is not clear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | Defined, structured situation with acceptance criteria. You know what to do but have not done it yet. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems review** | Turn a problem into a task by asking why, what, how, and when. ≠ analysis, ≠ diagnostics | U.Method | docs 1-4 §1.05 | formalized |
| **Systems review of the self** | Apply the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ diagnostics | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Kind of activity defined by a role and a method: a flow with input, transformation, and output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work management** | Coordinate a work stream with attention to the bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Physical object ≠ description** | Distinction in 4D ontology: the object exists in time, while the description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ product** | Distinction: activity is the process, while the product is the result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ information** | Distinction: mastery is knowing how to do something, while information is knowing about it. ≠ competence, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a tool** | Claim: thinking is not a property, but a method for working with information. ≠ capability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = modeling** | Claim: all thinking involves building and manipulating models. ≠ imagination, ≠ analysis | U.Episteme | docs | formalized |
| **Method as runtime** | Metaphor: a method is a program the organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory project** | Temporary activity for designing a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the ground** | Create conditions for luck through skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning uncertainty into a task** | Method the intellectual uses to turn a problem into a concrete action. ≠ analysis, ≠ diagnostics | U.Method | docs | formalized |
| **Role object** | Object of the activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race Car feedback** | Diagnose the state of the creator system from external signals. ≠ Reflection, ≠ assessment | U.Method | docs | formalized |
| **Scales of attention** | Classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **SoTA worship** | State of reverence for the leading edge of a field. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool perimeter** | Tools a creator uses, considered together. ≠ collection, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction map** | Artifact that visualizes all sources of dissatisfaction and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering approach** | Method that combines Systems Thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model dependence on its builder** | Principle: a model reflects its builder's worldview, not the object. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor question** | Establish what a concept means by asking “Description of what?” ≠ definition, ≠ name | U.Method | docs | formalized |
| **Orthogonality of stages and the competence quadrant** | Principle: development stage and competence quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as machine code** | Metaphor: a worldview defines which operations thinking can perform. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Machine code of personhood** | Deep beliefs that govern perception and distinctions that operate before conscious awareness. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four forms of text** | Stages of a text: note → draft → seed → post. Each form has its own readiness criterion and does not require the quality of the previous form. ≠ list of document types, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning method that assigns tasks to fixed calendar blocks. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic Time Accounting** | Track time with tools such as WakaTime to obtain objective activity data without manual entry. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror agent** | Environmental agent that reflects the pilot's state without judgment and helps them notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Brake agent** | Environmental agent that reduces the intensity or frequency of contact and requires boundary management. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier agent** | Environmental agent that supports regular, deep practice through questions and feedback. ≠ mentor, ≠ controller | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve, usually 20%, that keeps a plan from falling apart when unexpected events occur. ≠ spare day, ≠ reserve of tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible thinking** | Turn thinking into physical artifacts such as notes and drafts that you can check and share. ≠ thinking in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice note** | Audio recording of a thought as it occurs, for later transcription and integration into the pipeline. ≠ general audio recording, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Readiness for methods** | Minimum set of practices (the six elements of learner culture) needed to master any method. ≠ preparation, ≠ prerequisite | U.Method | Retired on 16 December 2026. The six elements are retired. See “Learner culture” / “Readiness for complexity,” PD.FORM.147 | deprecated |
| **Leisure log** | Artifact in a Pack that records leisure type, duration, enjoyment, and state. ≠ journal, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a strategy or method that include checking the result. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and increments** | Develop through small, repeatable steps that form a pipeline for sustained growth. ≠ planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapt a plan based on the difference between planned and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman criterion** | If you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly audit** | Monthly check of a system of methods to prevent drift. ≠ crisis check, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-leisure** | Brief recovery (5–15 minutes) during the day to maintain the work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions aloud** | Say a microdecision aloud (“I will do X”) to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimal system** | Basic set of methods for the current development stage that prevents premature complexity. ≠ basic skill set, ≠ starter kit | U.System | docs 1-2 §10 | forming |
| **Thinking aloud** | Use speech to clarify your own thinking without filtering it for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfaction** | Signal of a gap between the current and desired states that supplies energy for action. ≠ shortcoming, ≠ problem | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Speak to reach agreement with others, adapting what you say to the audience. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Voicing a decision** | Say a microdecision aloud before writing it down to check for resistance and make it clearer. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Surroundings** | Agents, conditions, and tools that influence a creator through interaction patterns. ≠ social circle, ≠ environment | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive state without exertion or deliberate activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision pipeline** | Sequence of steps: input (decision) → process (action) → output (capture) → feedback (check). ≠ process, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction reframing** | Change how you interact with a brake agent by shifting topics, limiting time, or changing the format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context switching** | Move between roles or activities at a cognitive cost. A ritual helps manage the transition. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing to capture** | Record a thought that already exists. In Thinking in Writing, the thought takes shape as you write. ≠ draft, ≠ Thinking in Writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Break a strategy down into specific steps: what to do and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan vs. actual** | Compare planned and actual results to make adjustments. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time flow** | Direct time through protected slots and a budget instead of spending it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery protocol** | Prepare a procedure in advance for when your state drops below the working threshold. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of connecting an abstract description with a concrete physical situation. Key question: “What does this look like in the physical world?” ≠ abstract Systems Thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | Agent with a biological body and an exobody. Development tasks use the operational projection “biological body ↔ IWE,” where IWE is a subsystem of the exobody. Synonym: cyberperson. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Physical object** | Object that exists in physical spacetime and that you can point to. ≠ description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking: identify the specific physical object behind a description | U.Method | PD.METHOD.035 | forming |
| **State scale** | Measurable axis for a creator to assess their own state from 0 to 5 | U.Characteristic | PD.METHOD.022 | forming |
| **Culture audit** | Diagnose the current state of the six elements of learner culture to find gaps in the cultural infrastructure | U.Method | Retired on 16 December 2026. The six elements are retired. PD.METHOD.020, Checking the Hygiene Minimum, provides the weekly baseline check | deprecated |
| **Work products as traces of thinking** | Physical artifacts that capture the thinking process and make it visible and verifiable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a thinking tool** | Use speech to engage cognitive mechanisms distinct from writing: linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking notes to SoTA** | Connect educational notes to current knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of methods** | Stable combination of methods that forms a personal self-development style. A break in one method blocks the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Search across audio and text** | Find a thought in a Pack regardless of whether you captured it by voice or in text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Convert a voice note into text for the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery tracking** | Regularly record leisure and state parameters to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work formulation** | Turn an idea into an instance of work by specifying its name, readiness criterion, and deadline (WP Gate). ≠ task specification, ≠ planning | U.Method | docs 1-2 §4 | forming |
| **Focus cycle** | Specific interval of focused work with a clear start, middle, end, and break. ≠ slot, ≠ interval | U.Method | docs 1-2 §2 | forming |
| **Draft as a trace** | Intermediate artifact of thinking. Its readiness criterion is “Do I understand what I think?” ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for thinking** | Read with pauses, capture, and connections to turn the material into a structure of knowledge. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels two streams: work products and internal information. Leisure replenishes it, and work consumes it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | Boundary within which the pilot has full control over IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | IWE infrastructure ownership principle: data and processes are portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | Infrastructure that supports IWE: devices, repositories, packs, backups, and the development environment. ≠ IWE (the environment), ≠ equipment without processes | U.System | DP.IWE.010 | formalized |
| **Pilot security culture** | System of practices the pilot uses to protect IWE data and processes from losses and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Transform data into a format that is inaccessible without a key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double check** | Verify a decision by checking it twice. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life strategy** | Long-term development plan with a horizon of at least five years that covers all roles and directions. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stage stalling** | State in which a creator does not advance to the next learner stage even though the conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Six measurable characteristics of a cyberhuman, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive leisure** | Consumption without recovery, such as scrolling or watching series without Reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five roles of the Machine** | Functional roles of IWE: storage, processing, planning, communication, and augmentation. ≠ tools, ≠ software functions | U.Kind | docs 1-1 | forming |
| **State of the art (SoTA)** | Leading edge of knowledge and practice in a field. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery pillar** | One of the key elements of a recovery system: sleep, movement, nutrition, or leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Overarching aim** | Ultimate personal aim that gives all other tasks meaning. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal profile** | Description of the desired state across six directions over a five- to ten-year horizon. ≠ résumé, ≠ target image | U.Kind | docs 1-1 | forming |
| **Worldview phase** | One of five positions on the worldview arc: “I do not see why” / “I can change” / “I am a system” / “My environment influences me” / “The world is a system, and I act within it.” ≠ learning phase, ≠ mood | U.State | docs 1-1 | forming |
| **Personal characteristic** | Measurable attribute of personhood as a system: systemic awareness, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in depth** | Protect against drift with several independent mechanisms at the same time. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically record elements of the surroundings and classify them by type of influence. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Conditions of an interaction that determine the effect of an environmental agent. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small iterative steps rather than large leaps. ≠ tasks, ≠ goals | U.Method | docs 1-2 §8 | forming |
| **Influence minimization** | Manage contact boundaries with a brake agent to preserve the effectiveness of methods. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Negative feedback** | Influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive feedback** | Influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Recognize your own state and actions through an external perspective. ≠ introspection, ≠ deliberation | U.Method | docs 1-2 §7 | forming |
| **Focus rotation** | Replace the bottleneck method once you master it and move to the next constraint. ≠ multitasking, ≠ switching | U.Method | docs 1-2 §10 | forming |
| **System of influences** | Interaction pattern that strengthens or weakens a creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | Status that shows whether a claim is current, plus a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence transformation** | An agent changes from one functional type to another when the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | External influence that supports regular, deep practice. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological integrity checklist** | Check alignment between the Pack, the methods, and the pilot's practice. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method bottleneck** | Specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis effect** | Reject new evidence because it conflicts with established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time management method: 25 minutes of work followed by a five-minute pause. ≠ time-blocking, ≠ simple timer | U.Method | docs 1-2 | forming |
| **Pipeline stages** | Sequence of phases for turning knowledge into a work product. ≠ plan, ≠ project phases | U.Kind | docs 1-2 | forming |
| **Delayed retelling** | Check retention by recalling material after one or two days without referring to the source. Synonym: echo test. ≠ summary notes, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Write without editing to unblock thinking. ≠ draft, ≠ journal | U.Method | docs 1-2 | forming |
| **IWE as a thinking environment** | IWE function: provide conditions for good thinking, including quiet, context, and agents. ≠ tool, ≠ storage | U.System | docs 1-2 | forming |
| **Checking understanding through speech** | Explain something aloud to reveal gaps in understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-righting toy** | Metaphor for resilience: a system returns to normal after a disturbance. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE function: visualize environmental influences so you can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE as a strategic assistant** | IWE function: support strategic thinking through agents and protocols. ≠ task scheduler, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a planning system** | IWE function: integrate planning cascades and directions into one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Stalling as a diagnostic signal** | Treat a lack of progress as a signal to diagnose a bottleneck, not a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that affect the quality of thinking and decisions. ≠ conditions, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of influences** | External factors in the surroundings that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive feedback** | Signal from the environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative feedback** | Signal from the environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | A favorable environment multiplies the result. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence minimization** | Reduce the impact of harmful environmental factors. ≠ isolation, ≠ ignoring | U.Method | docs 1-2 | forming |
| **Reflection** | Deliberately examine experience for lessons. ≠ self-criticism, ≠ journal | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic audit of methods, habits, and resources. ≠ planning, ≠ revision | U.Method | docs 1-2 | forming |
| **Influence transformation** | Turn a neutral environmental factor into an amplifier of development. ≠ neutralization, ≠ changing the environment | U.Method | docs 1-2 | forming |
| **Set of methods** | Personal combination of nine Self-Development Methods selected to fit a style. ≠ practice list, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus rotation** | Switch between development directions in sequence to prevent imbalance. ≠ multitasking, ≠ planning | U.Method | docs 1-2 | forming |
| **Drift prevention** | Check the system regularly to prevent it from drifting away from the intended style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE: method augmentation matrix** | Matrix of methods × ways IWE augments them through agents, templates, or rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological integrity checklist** | List of checks for verifying consistency between concepts and methods in a Pack. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Reading for information** | Read for facts and orientation without deep understanding. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question rule** | Active reading method: stop and ask a question about what you read. ≠ note-taking, ≠ annotation | U.Method | docs 1-2 | forming |
| **Macro-leisure** | Recover by disconnecting from work for at least half a day. ≠ vacation, ≠ default weekend | U.Method | docs 1-2 | forming |
| **Meso-leisure** | Recover through regular activities of one to three hours outside the work context. ≠ break, ≠ hobby treated as work | U.Method | docs 1-2 | forming |
| **Planning and Strategizing: two wings of flight** | Metaphor: planning supplies tactics and Strategizing supplies direction. You need both. ≠ planning = Strategizing | U.Episteme | docs 1-2 | forming |
| **Domain** | Subject area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Architectural decision that records its context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent role that helps people navigate a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent role that identifies the system's state and bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol for an agent to interact with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP server** | Software module that gives an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Separate agent contexts to prevent them from contaminating one another. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context contamination** | Unwanted transfer of context from one task to another that distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer review** | Check a result through an independent agent with an isolated context. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Ability to trace a decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Mode in which you carry out habitual actions without conscious control. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest cycle of action, result, and closure. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open loop** | An ORZ starts but does not reach a result or closure. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work product of week planning: allocation of 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Record a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary that, if crossed, creates irresolvable confusion. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Regular audit and adjustment of the system. ≠ repair, ≠ one-off check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Perform several tasks as if simultaneously, with a loss of effectiveness on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work product brought forward from the previous session to continue work. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate result** | Artifact that captures the state of an unfinished ORZ so work can resume later. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that indicates how many parallel ORZ cycles an agent can handle without losing quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical time** | Irreversible resource of 168 hours per week that bankruptcy cannot erase. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of greatest efficiency under given resource constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget exhausted** | State in which investing more time in the current ORZ no longer pays off. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-threshold state** | Operating mode in which an agent's decision quality drops to a critical level. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Run multiple ORZ cycles at the same time while preserving quality by keeping their contexts separate. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context switching** | Cost of moving between different task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Anti-pattern** | Common solution that appears sound but leads to predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive crash** | Sharp drop in thinking quality caused by overload or depleted resources. ≠ error, ≠ failure | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Operational work unit with a fixed time and strict boundaries that rule out interruptions. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth nature of IWE: mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second nature of IWE: mode for coordination, planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formal sequence of steps for producing a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol testing** | Check that a protocol works on real data before adopting it. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP design** | Design the interface through which an agent interacts with external tools via MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call parameters** | Arguments passed in a call to an MCP server to specify the request. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error handling** | Respond to failures in an agent ecosystem without losing context or integrity. ≠ ignoring errors | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematic check that the actual state matches the declared state. ≠ control, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift control** | Detect deviations from the desired system state early. ≠ monitoring, ≠ alert | U.Method | docs 1-3 §7.05 | formalized |
| **IWE evolution** | Gradually develop creator infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that must hold through any change to the system. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberate transformation of a system element that preserves invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that defines a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Classification unit for a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: model of an agent's behavior in terms of discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change in an agent's state when the FSM's transition conditions hold. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an epistemic graph that represents a concept or claim. ≠ thesis, ≠ fact | U.Kind | docs 1-3 §9.03 | formalized |
| **Edge** | Connection between vertices in an epistemic graph that records a dependency. ≠ reference | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records a choice among alternatives and its rationale. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution economy** | Assess an agent's contribution by measurable results rather than time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period for checking a contribution before recognizing the result and granting “shares” in the system. ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Send a request to several agents in parallel to collect alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediary agent that routes requests between the user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Direct a request to the most suitable agent or tool in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual boundary** | Dividing line between two concepts that thinking establishes rather than nature. Crossing it creates irresolvable confusion. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of knowledge about how to act in a domain: principles, theory, and foundations. ≠ method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capability, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems Approach 1.0** | Classical paradigm: a system is an object in the physical world that exists independently of the observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems Approach 2.0** | Stakeholder-centered paradigm: the stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems Approach 3.0** | Scale-independent, non-anthropomorphic paradigm: regularities apply regardless of scale, and systems do not resemble people. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | A system is more than the sum of its parts. Removing or changing a part changes the whole in unpredictable ways. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nesting** | Hierarchical organization in which each system is both a supersystem for its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal development environment** | Creation system around a creator: space, tools, rituals, and relationships that together create conditions for growth. ≠ surroundings, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-development** | Change the structure of the self as a system by transforming personhood, mastery, or the environment rather than accumulating elements. ≠ self-education, ≠ skill building | U.Process | docs 1-4 §9.06 | formalized |
| **Three streams** | Model of personal life as three interconnected streams: work products, information, and energy. Blocking one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | Acting system that sets or accepts goals, plans and performs actions, and draws on resources. Examples: person, AI agent, team, or organization. Agency is an assignment of the agent role to a system, not a separate type. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Principle for resolving contradictions: when a Pack and a downstream system disagree, the Pack takes precedence and the downstream system needs updating. Synonym: Source-of-Truth | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework, the core of the FPF library. It describes methods for solving complex tasks, expanding capabilities, and further development as patterns. In the IWE source chain it sits above SPF and packs. ≠ principles of one domain (a Pack holds those) | U.Episteme | FPF (Readme); Pack → SPF → FPF source chain (Pack's CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the Machine's current state (Pack, agents, and automation) and the pilot's intentions. It is inevitable because context changes faster than the Pack updates. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Intent** | Direction the pilot sets for the Machine: which methods to use, standards to follow, and goals to pursue. ≠ drift, which occurs when intent stays the same but the Machine changes without approval | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge base** | Store that archives information but does not transform it during work. ≠ IWE, ≠ Pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological integrity** | Pack state in which every concept has one definition and one place. Homonyms have explicit qualifiers. SoT resolves contradictions between sections. Every concept has a path to FPF, and the Pack contains no duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | Role that automatically calculates a stage. It uses events such as commits, completed tasks, logged time, and Pack updates to calculate the pilot's behavioral characteristics without interpreting them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a note repository** | Store educational notes in a Pack repository. Organize them in directories and link them to methods, forms, and the SoTA section. ≠ note archive in an app | U.Method | docs 1-2 §3.07 | formalized |
| **Signs of unease** | Signals of a gap between the current and expected state of a system, such as frustration, irritation, and fatigue. They are the emotional form of dissatisfaction. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-intention cycle** | Motivational subsystem of thinking mastery: seven phases, from capturing the current state and comparing it with the desired state to monitoring the action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Life cycle** | Evolution of a system over time, from emergence to disappearance. Life cycle 1.0 is a waterfall of linear phases. Life cycle 2.0 is a spiral of feedback cycles. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Structural change to the self as a system: a new program, new roles, boundaries, and flows. A qualitative shift, not quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a system** | Person viewed as a system with subsystems. Each level has its own function, boundary, and links to the other levels. ≠ personhood | U.System | docs 1-4 §6.06 | formalized |
| **Four kinds of description** | Classify system descriptions by the question they answer: functional (what it does), modular (what it consists of), spatial (where it is), and cost (how much it costs). ≠ four kinds of system | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy vs. resource** | Distinction between constraints: a policy constraint comes from rules, procedures, or beliefs; a resource constraint comes from a shortage of time, people, or money. ≠ “we lack resources” as the default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict resolution** | Theory of Constraints method: identify a hidden assumption common to both sides to find a solution that satisfies them without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent model** | Formalization of an agent: functional decomposition along two axes (biological/external × hardware/mental functions) and modular decomposition (biological body and exobody). ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map (3×2 matrix plus a foundation and a horizon) that integrates Pack formalizations to show how a creator grows. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **States of bodily support** | Five states of bodily support: standing, balancing, falling, braking, and landing. Each has background reactions. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relations between kinds

| Subject | Relation | Object | Example |
|---------|-----------|--------|--------|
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
├── Roles (ROLE) — positions in activities
│   ├── Learner (PD.ROLE.001)
│   ├── Intellectual (PD.ROLE.002)
│   ├── Professional (PD.ROLE.003)
│   ├── Researcher (PD.ROLE.004)
│   └── Educator (PD.ROLE.005)
└── Formalizations (FORM) — description structures
    ├── Development programs (PD.FORM.001)
    ├── Development directions (PD.FORM.002)
    ├── Learner stages (PD.FORM.003)
    └── Cognitive layers (PD.FORM.004)
```

---

## 5. Cross-Pack relationships

| Concept in this Pack | Related Pack | Concept in the related Pack |
|--------------------|---------------|-------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — the digital twin uses indicators to stay in sync |
| Role in an activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | Path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author aligned the three-stream model and the former three-stream management method with the two-stream model, in which energy is a resource. The method now uses the name Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023). The pack author reclassified readiness for complexity as a description (U.Episteme, forming); retired learner lifestyle, learner culture audit, readiness for methods, and culture audit; and consolidated the six outcomes of Personal Development (LR) under the hygiene minimum (PD.FORM.001 §3). The pack author has yet to confirm the agent's wording.

> On 16 December 2026, the Pack added “Four grounds for action” using the wording from the retired PD.METHOD.066. The “≠” text identifies the agent's paraphrase. Do not release the entry to the Method Library until it has been checked against the recording of the talk. The pack author has yet to confirm the agent's wording.

