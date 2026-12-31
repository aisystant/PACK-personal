# Ontology: Creator Characteristics and States

> Domain ontology based on SPF.SPEC.002.
> Complete registry of entity kinds, key concepts, and relationships for the PD pack.
> Each concept maps to a parent concept in the base SPF ontology (SPF.SPEC.002, section 2).

---

## 1. Entity kinds

> This section lists all kinds used in the pack: base kinds from SPF and extended kinds defined by this pack.
> The required **FPF concept** column gives the parent concept in the base SPF ontology.

### 1.1. Base kinds (from SPF)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `M` | Method | U.Method | Description of a capability to produce a work product | ≠ tool (D.001), ≠ skill (D.007) |
| `WP` | Work product | U.Work + U.Episteme | Observable result of applying a method. It exists on a medium | ≠ description (D.005) |
| `FAIL` | Failure mode | — (SPF-specific) | Typical misinterpretation with observable symptoms | ≠ human error, ≠ opinion |
| `D` | Distinction | A.7 Strict Distinction | Conceptual boundary that, if crossed, creates confusion that cannot be resolved | ≠ fact, ≠ definition |
| `MAP` | Map | U.Episteme | Navigation structure that shows relationships between entities | ≠ content |
| `CHR` | Characteristic | U.Characteristic | Measurable axis for assessing a creator | ≠ indicator (observable sign) |
| `SOTA` | SoTA annotation | — (SPF-specific) | Status of a claim's currency and a criterion for revisiting it | ≠ literature review |

### 1.2. Extended kinds (defined by this pack)

| Code | Kind | FPF concept | Definition | ≠ (what it is NOT) |
|-----|-----|-------------|-------------|-----------------|
| `ARCH` | Architecture | U.System + U.Episteme | Architectural description of the creator model, including layers and levels | ≠ implementation, ≠ methodology |
| `ROLE` | Role | U.RoleAssignment | Function a creator performs in a specific activity context | ≠ job position, ≠ person (D.002) |
| `STATE` | State | U.Flow | Temporary mode in which a creator operates | ≠ stable characteristic, ≠ learning phase |
| `FORM` | Formalization | U.Episteme | Conceptual description of a structure, such as a program, track, or set of levels | ≠ action plan, ≠ course |
| `QUAL` | Qualification | U.Kind | Classification unit for a level of preparation | ≠ assessment, ≠ certificate |

---

## 2. Domain glossary

> Key concepts in the domain. For full definitions, see [01A-bounded-context.md](01A-bounded-context.md).
> The required **Parent concept (SPF)** column shows which universal concept in the base SPF ontology each domain term maps to.

| Term | Definition | Parent concept (SPF) | Related to | Status |
|--------|-------------|---------------------------|----------|--------|
| **Creator** | The object being described. It has measurable attributes, such as agency and personal scope. It is an engineering object, not a specific person | U.System | PD.ARCH.001 | formalized |
| **Creator characteristic** | Stable, measurable attribute of a creator, such as agency, personal scope, or composure | U.Characteristic | PD.CHR.001 | formalized |
| **State** | Temporary mode in which a creator operates. The current set of characteristics determines it | U.Flow | PD.STATE.001 | formalized |
| **Role in activity** | Functional position a creator takes, such as agent, analyst, mentor, or architect. One person can perform different roles | U.RoleAssignment | PD.ROLE.001–005 | formalized |
| **Knowledge** | Capability of an agent to achieve results reliably. ≠ information, ≠ description, ≠ skill | U.Capability | PD.D.013, PD.D.014 | formalized |
| **Skill** | Procedural layer of knowledge: an automatic sequence of actions. It is part of knowledge, not all of it | U.Capability | PD.D.007, PD.D.014 | formalized |
| **Worldview** | An agent's interpretive framework: ontology, values, and methods. It lives in the agent, not in a repository | U.Episteme | PD.D.015 | formalized |
| **Time Accounting** | Method for recording time spent so you can analyze how you invest attention | U.Method | PD.METHOD.001 | formalized |
| **Indicator** | Observable or computable sign of a creator's state. It can be quantitative or qualitative | U.Characteristic | PD.CHR.001 | formalized |
| **Formalization** | Conceptual structure for describing programs, tracks, and maturity levels | U.Episteme | PD.FORM.001–004 | formalized |
| **Time investment** | Putting time into activity that yields a return: growth, knowledge, or a product. ≠ time expenditure (no return), ≠ time accounting (recording) | U.Method | PD.METHOD.001 | formalized |
| **Time expenditure** | Spending time without a measurable return. ≠ time investment, ≠ rest (recovery) | U.Method | docs 1-2 | formalized |
| **Five classes of work** | Classifies activity as ongoing, temporary, important, current, or urgent. ≠ priorities, ≠ tags | U.Kind | docs 1-2 | formalized |
| **Protected slot** | A time block that you skip rather than reschedule if you cannot use it. ≠ ordinary slot, ≠ hard deadline | U.Method | PD.METHOD.073 (applied to the daily development slot) | formalized |
| **Time Budget** | Planned allocation of the week's 168 hours across activity categories. ≠ record of actual time, ≠ goal | U.WorkPlan | docs 1-2 | formalized |
| **Pomodoro** | A 25-minute interval of focused work followed by a mandatory break. ≠ just a timer, ≠ schedule | U.Method | PD.METHOD.001 | formalized |
| **Reward Pomodoro** | A Pomodoro with a reward for completion to reinforce motivation. ≠ ordinary Pomodoro, ≠ game mechanic | U.Method | docs 1-2 | formalized |
| **Role-Entry Ritual** | A trigger that starts a slot: role, method, and work product. ≠ habit, ≠ plan | U.Method | docs 1-2 | formalized |
| **WakaTime** | Tool that automatically tracks time in a development environment. ≠ manual time accounting, ≠ planner | U.Method | PD.METHOD.001 | formalized |
| **Systematic Slow Reading** | Reading to think, with pauses, connections, and delayed recall. ≠ reading for information, ≠ speed reading | U.Method | PD.METHOD.003 | formalized |
| **Reading for information** | Consuming large amounts of text quickly without thinking, pausing, or recording insights. ≠ slow reading, ≠ learning | U.Method | docs 1-2 § 3 | formalized |
| **Educational note** | An artifact of slow reading that captures a thought through distinctions. ≠ quotation, ≠ summary | U.Work | docs 1-2 §3 | formalized |
| **Draft** | An intermediate form of thinking in writing that is not for publication. ≠ post, ≠ note | U.Work | docs 1-2 §4 | formalized |
| **Pause rule** | Stop after reading to reflect and record your thoughts. ≠ break, ≠ procrastination | U.Method | docs 1-2 §3 | formalized |
| **Connection rule** | Connect new knowledge to what you already know when you record it. ≠ tagging, ≠ generalization | U.Method | docs 1-2 §3 | formalized |
| **Stop moment** | A point at which you deliberately choose whether to continue or stop. ≠ deadline, ≠ fatigue | U.Method | PD.FORM.051 | formalized |
| **Echo test** | Retell the material after 1–2 days to check what you have learned. ≠ rereading, ≠ exam | U.Method | docs 1-2 §5 | formalized |
| **Plain-language check** | Check your understanding by explaining it in simple words. ≠ retelling, ≠ teaching someone else | U.Method | docs 1-2 §5 | formalized |
| **Leisure** | Active recovery that supports the creator as a system. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Active recovery** | Recovery through purposeful activity, such as walking, sports, or creative work. ≠ passive rest, ≠ work | U.Method | PD.METHOD.006 | formalized |
| **Echeloned leisure** | Recovery system at three levels: micro, meso, and macro. ≠ incidental rest, ≠ schedule | U.Method | PD.FORM.066 | formalized |
| **Method** | A way of carrying out an activity, or how we act.<br>For example, front crawl and breaststroke are swimming methods. Instead of asking "How do you swim?" we ask "Which swimming method do you use?"<br>A professional knows the methods they use in their work.<br>A method specifies how to act. A system in a role performs the work. Do not say "the method did X."<br>≠ content, ≠ tool, ≠ work (FPF A.15) | U.Method | PD.METHOD.001-009 | formalized |
| **Learner culture** | Practices a learner treats as the norm and that enable work with SoTA: a protected slot, a weekly attention budget, entry and exit rhythms, recovery, and work products as traces of thinking. ≠ motivation, ≠ mindset | U.Episteme | PD.FORM.147 | forming |
| **Mastery degree** | Classification of how well someone masters a method: explanation → ability → skill → mastery. ≠ assessment, ≠ certificate | U.Kind | PD.FORM.006 | formalized |
| **Mastery::role** | Role of a part of the organism, brain, or exocortex that enables it to perform work by a method. ≠ mastery degree, which describes quality rather than function. In FPF, mastery can be both a role and a characteristic. Keep them distinct when modeling | U.RoleAssignment | R9:43, FPF A.2 | formalized |
| **Attention economy** | Approach to allocating attention as a scarce resource. ≠ time management, ≠ motivation | U.Episteme | docs 1-2 | formalized |
| **Bottleneck method** | Focus development on the one method that limits progress. ≠ planning, ≠ priority | U.Method | TOC + PD.FORM.089 | formalized |
| **Microdecision** | A small iterative step instead of a big jump. ≠ task, ≠ goal | U.Method | docs 1-2 | formalized |
| **Creative Pipeline** | Four stages of creation: consumption → reflection → action → leisure. ≠ process, ≠ business pipeline | U.System | PD.METHOD.019 | formalized |
| **Thinking in Writing** | Learning by putting thoughts into text. ≠ recording an already formed thought, ≠ correspondence | U.Method | PD.METHOD.004 | formalized |
| **Seed** | A partially developed text between draft and publication. ≠ draft, ≠ post | U.Work | docs 1-2 §4 | formalized |
| **Post / Publication** | Final work product of thinking in writing. ≠ note, ≠ draft | U.Work | docs 1-2 §4 | formalized |
| **Freewriting** | Writing without stopping or censoring yourself to get past a block. ≠ draft, ≠ diary | U.Method | docs 1-2 §4 | formalized |
| **WP Gate** | Boundary between thinking and producing a work product, with an acceptance criterion. ≠ deadline, ≠ check | U.Method | docs 1-2 §4 | formalized |
| **Thinking by Speaking** | Learning by activating neural connections through speech. ≠ discussion, ≠ lecture | U.Method | PD.METHOD.005 | formalized |
| **Jargon** | Language that masks a lack of understanding, in contrast to plain language. ≠ terminology, ≠ professional language | U.Episteme | docs 1-2 §5 | formalized |
| **Environmental agent** | Functional role in a system of influences: amplifier, inhibitor, or mirror. ≠ friend, ≠ colleague | U.RoleAssignment | PD.METHOD.007 | formalized |
| **Environment Formation** | Design the environment's influences by choosing agents, conditions, and tools. ≠ adaptation, ≠ an environment formed by chance | U.Method | PD.METHOD.007 | formalized |
| **Environment audit** | Inventory the influences of the environment on the creator by agent type. ≠ introspection, ≠ peer assessment | U.Method | PD.METHOD.007 | formalized |
| **Environment Map** | Artifact of an environment audit: a table of agents × influence types. ≠ list of friends, ≠ network diagram | U.Work | PD.METHOD.007 | formalized |
| **Strategy** | Direction for development chosen from values and dissatisfactions. ≠ plan, ≠ goal | U.Episteme | PD.METHOD.008 | formalized |
| **Intention** | Direction of action derived from values. ≠ goal, ≠ desire | U.WorkPlan | PD.METHOD.008 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Strategizing headquarters** | An operating system that applies PD.METHOD.008 in IWE. It consists of a person who owns the decisions, a configured AI environment, and a physical workspace ready for use. A stable routine connects them: prepare, approve, and retain decisions about direction and plans. ≠ method (the method describes how; the headquarters is one implementation), ≠ strategizing session (an episode of its work), ≠ records (plans and minutes), ≠ strategist and planner roles (assignments within it), ≠ external services it calls | U.System | PD.METHOD.008 | forming |
| **Between-session headquarters work** | Between sessions, the strategizing headquarters follows the approved plan and prepares facts for the next session. It gathers facts continuously, the person makes quick decisions within the plan, and overnight preparation supports Closing and Opening. The person changes direction, priorities, and strategy only in a session. ≠ strategizing session (a time-bounded episode in which the person can change the plan), ≠ ORZ transition (a single, partly automated transition), ≠ plan (the description it follows) | U.Work | PD.METHOD.008 | forming |
| **Bottleneck** | Point to focus development on because it limits system progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Work stream** | Movement of tasks through the creator's system. ≠ to-do list, ≠ workload | U.Flow | PD.METHOD.023 | formalized |
| **Value stream** | Movement of meaning and results to the recipient. ≠ work stream, ≠ supply chain | U.Flow | PD.METHOD.023 | formalized |
| **Planning** | Turn a strategy into specific steps scheduled over time. ≠ forecast, ≠ dream | U.Method | PD.METHOD.009 | formalized |
| **Forecast** | An assumption about the future based on current data. ≠ plan, ≠ goal | U.Method | PD.METHOD.009 | formalized |
| **Variance** | Difference between the plan and actual results, used to adjust the plan. ≠ failure, ≠ retreat | U.Method | PD.METHOD.009 | formalized |
| **Learner Planning Cascade** | Hierarchy of plans from year to day. ≠ Gantt chart, ≠ to-do list | U.Method | PD.METHOD.009 | formalized |
| **Three-priority rule** | Limit active priorities to three or fewer to prevent overload. ≠ Eisenhower matrix, ≠ ABC analysis | U.Method | docs 1-2 | formalized |
| **Personal self-development style** | An individual's stable combination of methods. ≠ methodology, ≠ routine | U.Episteme | docs 1-2 | formalized |
| **Development stage** | Classification of a creator's personal scope and agency. ≠ age, ≠ job position | U.Kind | PD.FORM.080, PD.FORM.089 | formalized |
| **Instant gratification** | Antipattern: seeking recovery through an immediate dopamine reward without investment. ≠ leisure, ≠ reward for a result | U.Method | docs 1-2 | formalized |
| **0–5 state scale** | Self-observation tool that measures productive state. ≠ diagnosis of illness, ≠ mood | U.Characteristic | PD.METHOD.022 | formalized |
| **Self-righting protocol** | Recovery procedure for when your state drops below the threshold for work. ≠ break, ≠ vacation | U.Method | docs | formalized |
| **Productive state** | Desired mode of operation for a creator, measured on a 0–5 scale. ≠ good mood, ≠ flow | U.Flow | PD.METHOD.022 | formalized |
| **Worldview arc** | Five worldviews along a development trajectory: "I do not see why" → "I can change" → "I am a system" → "My environment affects me" → "The world is a system, and I act within it." ≠ life path, ≠ career ladder | U.Episteme | PD.FORM.080 § 3 | formalized |
| **Worldview arc phase** | One of five positions on the arc: the worldview through which a person interprets reality at that point. ≠ learning phase, ≠ age-related crisis | U.Kind | PD.FORM.080 | formalized |
| **Systemic Self-Development** | A project and method for developing yourself as a system through iterations and increments. ≠ self-help, ≠ coaching | U.Method | PD.FORM.127 | formalized |
| **Systems perspective** | Strategy for seeing the world in terms of systems: objects, relationships, boundaries, and levels. ≠ systematicity, ≠ analytical ability | U.Episteme | PD.FORM.136 | formalized |
| **Activity outlook** | Characteristic that describes the range of activities a person sees. ≠ intelligence, ≠ education | U.Characteristic | PD.FORM.022 § 6 | formalized |
| **Personal caliber** | Largest scale at which a system a person creates operates. Five scales: personal → group → organization → industry → civilization. ≠ ambition, ≠ status, ≠ activity scope (PD.FORM.090) | U.Characteristic | PD.CHR.007 | formalized |
| **Elite** | Community of people with high agency, mastery, and resources to create systems at the scale of society or humanity. ≠ wealth, ≠ power | U.System | PD.FORM.112 | forming |
| **Agency** | Capability and readiness to initiate change at the scale of a system and take responsibility for it. ≠ ambition, ≠ activity | U.Characteristic | PD.FORM.113 | forming |
| **Four grounds for action** | Distinguishes what drives the choice of action: "what I want to do" means personal comfort and self-gratification; "what I can do" means Brownian motion, or "wherever I end up is where I end up"; "what I need to do" means taking aim, making a design decision, and applying Victorian discipline; "what I do out of habit" means culture, or "one more thing people do in projects." A talk at the Community of Engineer-Managers laboratory on 7 May 2026 presented this distinction. It does not map to stages. Do not release it in the Method Library until someone checks it against the recording. ≠ method (no steps), ≠ motivation (the agent's paraphrase, not the speaker's wording) | U.Episteme | PD.FORM.087 §8c (formerly PD.METHOD.066, withdrawn) | forming |
| **Life mastery** | Set of methods for managing your life as a system: health, attention, time, relationships, and state. ≠ professional mastery | U.Method | PD.FORM.114 | forming |
| **Happiness** | State a person creates by resolving dissatisfactions or by feeling confident that they will resolve them soon. ≠ luck, ≠ comfort | U.Flow | PD.FORM.115 | forming |
| **Grand idea** | An idea of broad scope that sets a long-term development direction. ≠ goal, ≠ plan, ≠ dream | U.Episteme | PD.FORM.116 | forming |
| **Resources** | Means available to an agent to achieve goals: time, capital, connections, knowledge, and technology. ≠ wealth, ≠ power, ≠ consumption | U.Capability | PD.FORM.117 | forming |
| **Personality** | Model of a person as an agent, including desires, capabilities, and resources. ≠ biological person, ≠ functional role | U.System | PD.FORM.118 | forming |
| **Society** | Scale at which people organize into communities, institutions, and systems. ≠ country (political boundary), ≠ state (apparatus of government) | U.System | PD.FORM.119 | forming |
| **Humanity** | Largest system scale: all humans as a species, connected by evolution, culture, and technology. ≠ sum of individuals, ≠ civilization | U.System | PD.FORM.120 | forming |
| **Meaning** | An orientation an agent deliberately creates to guide action and connect personal impressions to creating systems. ≠ calling, ≠ goal | U.Episteme | PD.FORM.121 | forming |
| **Freedom** | An agent's capability to use a stop moment to reconsider a choice in light of more information. ≠ arbitrariness, ≠ absolute autonomy | U.Flow | PD.FORM.122 | forming |
| **Practice** | Apply a method in real activity, receive feedback, and develop skill. ≠ theory, ≠ one-time action | U.Method | PD.FORM.123 | forming |
| **Upbringing** | Deliberate transmission of a worldview, including metamodels, principles, and values, from one generation to the next. ≠ instruction, ≠ morality, ≠ genetics | U.Method | PD.FORM.124 | forming |
| **Family** | System that passes on genetic inheritance, material wealth, and memes (worldview). ≠ romantic relationship, ≠ being neighbors | U.System | PD.FORM.125 | forming |
| **Community** | Group of like-minded people with shared interests and activities. It provides an environment for sharing knowledge and creating together. ≠ crowd, ≠ audience | U.System | PD.FORM.126 | forming |
| **Exocortex** | Personal knowledge management environment: IWE, packs, and agents. ≠ cloud storage, ≠ second brain (metaphor) | U.System | docs 1-1 § 1 | formalized |
| **Intelligence Stack** | Map of 16 transdisciplines that serves as a thinking tool. ≠ curriculum, ≠ bibliography | U.Episteme | docs (Levenchuk) | formalized |
| **Transdiscipline** | Discipline that cuts across all knowledge domains. ≠ interdisciplinarity, ≠ synthesis of sciences | U.Episteme | docs | formalized |
| **Thinking tool** | Method or model from a transdiscipline that applies to any object and yields a new kind of knowledge. ≠ work tool, ≠ technique | U.Method | docs 1-4 §1.03 | formalized |
| **SoTA (as a status)** | Status of a claim's currency and a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | SPF-specific | formalized |
| **Dual gate** | Attestor (bh) and Diagnostician (cp): two independent thresholds to pass. ≠ exam, ≠ self-assessment | U.Method | PD.FORM.089 § 5.2 | formalized |
| **Six elements of learner culture** | Classification: slot, self-regulation, capture, recovery, hygiene, and ritual. ≠ list of habits, ≠ checklist | U.Kind | Withdrawn on 16 December 2026. See the readiness practices in PD.FORM.147, section 4 | deprecated |
| **Readiness for complexity** | Learner culture as a condition for taking on complexity: practices without which learners cannot master complex methods. Same concept as "Learner culture." ≠ preparation, ≠ prerequisite | U.Episteme | PD.FORM.147 | forming |
| **Competence quadrant** | Four stages of mastery: I do not know that I cannot do it → I know that I cannot do it → I know that I can do it → I do it without thinking about it. ≠ skills matrix, ≠ maturity levels | U.Kind | docs (citing Burch) | formalized |
| **Learner lifestyle** | Self-development as the norm, not a project. ≠ daily routine, ≠ discipline | U.Method | Withdrawn on 16 December 2026. PD.FORM.147 does not define this concept, and the former method 021 was withdrawn | deprecated |
| **Development slot** | Fixed time block dedicated to self-development. ≠ free time, ≠ hobby | U.Method | PD.METHOD.073 | formalized |
| **Self-regulation** | Skill of noticing your state before it drops below the threshold for work. ≠ self-control, ≠ willpower | U.Method | PD.METHOD.022 | formalized |
| **Negative utility of work** | Explanation of procrastination based on comparing gains and costs. ≠ laziness, ≠ lack of motivation | U.Episteme | PD.FORM.128 | formalized |
| **Learner culture audit** | Assess six elements on a 0–10 scale. ≠ personality test, ≠ questionnaire | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Checking the Hygiene Minimum (PD.METHOD.020) covers the weekly check of the basics | deprecated |
| **Hygiene minimum** | Six outcomes of Personal Development (LR), described on 5 December 2025: a development rhythm, "I am my own customer," balance and resources, getting unstuck, staying organized and reducing noise, and exocortex and modeling. Checking the Hygiene Minimum (PD.METHOD.020) checks them. ≠ wellness, ≠ healthy lifestyle | U.Episteme | PD.FORM.001 §3 | formalized |
| **Six outcomes of the LR program** | Description of the six outcomes of Personal Development. Same concept as "Hygiene minimum" above. Checking the Hygiene Minimum (PD.METHOD.020) checks them. ≠ program goals, ≠ promises | U.Episteme | PD.FORM.001 §3 | formalized |
| **Value as a principle** | An invariant of behavior, not a goal. ≠ economic value, ≠ morality | U.Commitment | PD.FORM.137 | formalized |
| **Overarching goal** | Long-term orientation beyond what is attainable. ≠ dream, ≠ mission | U.Commitment | PD.FORM.138 | formalized |
| **Active Inference** | Free-energy theory: the brain minimizes surprise. ≠ game theory, ≠ Bayesian optimization | U.Episteme | PD.D.016 (Friston) | formalized |
| **Deutsch's principle of optimism** | "Everything that is not forbidden by the laws of physics is possible." ≠ positive thinking, ≠ technocracy | U.Episteme | (citing Deutsch) | formalized |
| **Fast thinking (S1)** | Intuitive, automatic thinking based on heuristics. ≠ emotions, ≠ reflexes | U.Episteme | (citing Kahneman) | formalized |
| **Slow thinking (S2)** | Deliberate, analytical thinking that takes effort. ≠ reflection, ≠ philosophy | U.Episteme | (citing Kahneman) | formalized |
| **Memetics** | Discipline that studies how units of culture transmit culture. ≠ sociology, ≠ propaganda | U.Episteme | PD.FORM.130 | formalized |
| **Meme** | Unit of cultural transmission: an idea, behavior, or style. ≠ idea virus (metaphor), ≠ trend | U.Kind | PD.FORM.129 | formalized |
| **Technoevolution** | Evolution through the accumulation of technology, not genes. ≠ progress, ≠ technological singularity | U.Episteme | docs (Levenchuk) | formalized |
| **Exobody** | Physical extension of a person: clothing, tools, and money. ≠ property, ≠ gadgets | U.System | docs (cyberperson) | formalized |
| **Six cybercharacteristics** | Classification: agency, intellectual development, resilience under stress, resource capacity, technology integration, and caliber. ≠ soft skills, ≠ IQ | U.Kind | docs | formalized |
| **Knowledge compilation** | Integrate knowledge into a worldview through a cycle: read → apply → reflect → repeat. ≠ learning, ≠ memorization | U.Method | PD.FORM.132 | formalized |
| **Race Car audit** | Diagnose the Race Car's components, the Pilot and the Machine, and the connections between them. ≠ introspection, ≠ 360-degree feedback | U.Method | PD.FORM.133 | formalized |
| **Thinking resonance** | Sign of productivity: complete absorption in thinking. ≠ flow, ≠ concentration | U.Episteme | docs | formalized |
| **Concept-guided attention** | Use concepts as lenses to focus on aspects of an activity. ≠ concentration, ≠ analysis | U.Episteme | docs (methodology) | formalized |
| **Three development planes** | Three different planes of self-development, each with its own object: biological (organism), personal (personality), and activity (mastery). They differ by design. They are three ways of working on yourself, not components of one system. ≠ body, spirit, and soul, ≠ three-level model | U.System | docs (cyberperson) | formalized |
| **Cybercharacteristic** | One of six measurable attributes of a cyberperson. ≠ skill, ≠ character trait | U.Characteristic | docs | formalized |
| **Two streams and energy as a resource** | The two streams are work products and internal information, which has learning and memory tracks. Energy supplies both streams. Check it first. Formerly called "Three streams of personal life." ≠ life balance, ≠ time management | U.Flow | PD.METHOD.023 | formalized |
| **Weekly Identification and Removal of a Stream Bottleneck** | Check energy once a week. Find one bottleneck in one of the two streams and set one rule. After a week, count the instances that meet the acceptance criteria. Formerly called "Managing three streams." ≠ time management, ≠ life balance | U.Method | PD.METHOD.023 | formalized |
| **Systematicity** | Regularity, discipline, and order in action. ≠ punctuality, ≠ neatness | U.Characteristic | docs 1-3 | formalized |
| **Systemic thinking ability** | Ability to see systems and their structure. ≠ analytical ability, ≠ critical thinking | U.Characteristic | docs 1-3 | formalized |
| **IWE** | Intellectual Work Environment (IWE): an environment for thinking and development. ≠ chatbot, ≠ IDE | U.System | DP.IWE.* | formalized |
| **Five natures of IWE** | Classification: workshop, Iron Human, Avatar, Tamagotchi, and the Primer from *The Diamond Age*. ≠ user roles, ≠ application functions, ≠ five kinds of IWE architecture (ISO 42010). Order: work → life → learning | U.Kind | DP.IWE.007 | formalized |
| **Workshop** | First nature of IWE: an environment for doing daily work. It does not teach. It helps you work faster and more accurately. ≠ classroom | U.Kind | DP.IWE.007 §3.1 | formalized |
| **Iron Human** | Second nature of IWE: an augmenting suit. The pilot and IWE form a new system that multiplies what the pilot already does. ≠ Avatar (connection to something larger), ≠ the Primer from *The Diamond Age* (the suit does not teach) | U.Kind | DP.IWE.007 §3.2 | formalized |
| **Avatar** | Third nature of IWE: a personal IWE acts as a node that connects the pilot to something larger, such as community methodology, organizational knowledge, or a shared endeavor. ≠ Iron Human (amplifies the pilot) | U.Kind | DP.IWE.007 §3.3 | formalized |
| **Tamagotchi** | Fourth nature of IWE: an environment the pilot cultivates. It does not come ready-made. It grows with investment and deteriorates without care. ≠ Iron Human (amplification), ≠ the Primer from *The Diamond Age* (development trajectory) | U.Kind | DP.IWE.007 §3.4 | formalized |
| **Primer from *The Diamond Age*** | Fifth nature of IWE: the environment guides the pilot along a development trajectory and adapts to their pace, goals, and context. The original four-nature model called it "Mentor." ≠ Tamagotchi (daily care), ≠ textbook | U.Kind | DP.IWE.007 §3.5 | formalized |
| **Pack** | Semantic framework for a domain. It bounds the domain's conceptual space. ≠ folder, ≠ project | U.BoundedContext | SPF.SPEC.002, DP.D.* | formalized |
| **DS (Downstream System)** | System that uses a pack's concepts without introducing its own domain concepts. Examples include a specific project, program, bot, or course. It operates at the level of third principles. ≠ copy, ≠ fork | U.System | SPF.SPEC.002, ZP hierarchy.md | formalized |
| **ZP / FPF / SPF (as levels)** | Levels of principles: zeroth are ZP (Zeroth Principles); first are FPF (First Principles Framework); second are the domain principles in a pack, structured according to SPF (Second Principles Framework); third are DS (Downstream System). Dependency chain: DS → Pack → SPF → FPF → ZP. ≠ taxonomy, ≠ standard | U.Episteme | ZP hierarchy.md, SPF.SPEC.002 | formalized |
| **Knowledge hierarchy** | ZP→SPF→FPF→Pack→DS. ≠ knowledge pyramid, ≠ access levels | U.Episteme | SPF.SPEC.002 § 1.1 | formalized |
| **Pack manifest** | Root document that defines a pack's boundary, entities, and relationships. ≠ README, ≠ charter | U.Episteme | PACK-template | formalized |
| **Pack entity** | Entity kinds in a pack: M, WP, FAIL, D, R, CHR, SOTA, MAP, SC, FORM, STATE, QUAL. ≠ tags, ≠ data types | U.Kind | SPF.SPEC.002 § 3 | formalized |
| **Document family** | Group of documents of the same kind in a pack. ≠ folder, ≠ category | U.Kind | SPF | formalized |
| **Template** | Starting structure that guides creation of a work product. ≠ form, ≠ instruction | U.MethodDescription | SPF | formalized |
| **Artifact** | A medium that carries knowledge and results from an action at work. ≠ file, ≠ document | U.Work | FPF A.7 | formalized |
| **ADR (Architectural Decision Record)** | Record of an architectural decision, its context, and its consequences. ≠ note, ≠ minutes | U.Work | DP.ARCH.* | formalized |
| **Architecture Gate** | Assessment of an architectural decision against seven characteristics. ≠ checklist, ≠ review | U.Method | DP.M.008 § Architecture Gate | formalized |
| **MCP (Model Context Protocol)** | Protocol for integrating LLM agents with tools. ≠ API, ≠ SDK | U.System | (citing Anthropic) | formalized |
| **Agent type** | Classification: script versus agent. ≠ role, ≠ model | U.Kind | DP.D.048 | formalized |
| **IntegrationGate** | Contract for connecting a new agent to IWE. ≠ onboarding, ≠ registration | U.Method | DP.M.008 § 8 | formalized |
| **Agent perimeter** | Boundary of an agent's responsibility in IWE. ≠ scope, ≠ role | U.BoundedContext | DP.ROLE.* | formalized |
| **Context isolation** | Keep agents' contexts separate to prevent contamination. ≠ sandbox, ≠ firewall | U.Method | DP.M.008 § 10 | formalized |
| **Exoskeleton mode** | AI augments the pilot rather than replacing them. ≠ autopilot, ≠ delegation | U.Episteme | DP.M.008 § 11, DP.D.046 | formalized |
| **Autopilot (antipattern)** | The LLM acts without the pilot. This is the opposite of the exoskeleton. ≠ automation, ≠ assistance | U.Method | DP.D.046 | formalized |
| **Substitution** | The opposite of delegation: AI does the work and the pilot loses the skill. ≠ outsourcing, ≠ delegation | U.Method | DP.D.046 | formalized |
| **Cognitive independence** | Test: "If I remove AI, do I still have the skill?" ≠ autonomy, ≠ self-reliance | U.Characteristic | DP.D.046 | formalized |
| **ORZ (Opening–Work–Closing)** | Basic protocol for working with an agent. ≠ PDCA cycle, ≠ ritual | U.Method | DP.M.008 § 1 | formalized |
| **Emergency stop** | Pre-action gate: a check before action. ≠ pause, ≠ veto | U.Method | DP.M.008 § 8 | formalized |
| **Pre-action gate** | Check conditions before starting an action. ≠ checklist, ≠ trigger | U.Method | DP.M.008 § 8 | formalized |
| **Acceptance criterion** | Property of a work product that determines whether it is ready. ≠ requirement, ≠ goal | U.Episteme | FPF A.10 | formalized |
| **Capture-to-Pack** | Capture knowledge in a pack at a work milestone. ≠ note, ≠ archiving | U.Method | DP.M.008 § 6 | formalized |
| **Knowledge Extraction** | Extract patterns and principles into a pack. ≠ data mining, ≠ analytics | U.Method | DP.AISYS.013 | formalized |
| **Distinction (pack entity D)** | Document kind that records a conceptual boundary. ≠ definition, ≠ fact | U.Kind | SPF.SPEC.002 § 3 (D) | formalized |
| **Pattern** | Recurring regularity that you can identify as a class. ≠ trend, ≠ law | U.Kind | Capture-to-Pack | formalized |
| **Multi-agent operation** | Use multiple models or agents in parallel. ≠ multitasking, ≠ team | U.Method | DP.M.008 § 10 | formalized |
| **Downward delegation** | Pass a task from a more capable model to a less capable one. ≠ outsourcing, ≠ escalation | U.Method | DP.M.008 § 10 | formalized |
| **Multi-session operation** | Run parallel sessions with different agents. ≠ multitasking, ≠ switching | U.Method | DP.M.008 § 9 | formalized |
| **Multitasking (antipattern)** | Haphazard switching without carry-over. ≠ multi-session operation, ≠ parallelism | U.Method | DP.M.008 § 9 | formalized |
| **Time multiplier** | Sum of completed work products divided by WakaTime. ≠ productivity, ≠ efficiency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Work product budget** | Planned time for a work product. ≠ estimate, ≠ deadline | U.WorkPlan | DP.M.008 | formalized |
| **Focus work product** | Kind of work product that requires at least one hour of deep work. ≠ task, ≠ goal | U.Kind | DP.M.008 § 9 | formalized |
| **Coordination cost** | Overhead of running agents in parallel. ≠ communication, ≠ latency | U.Characteristic | DP.M.008 § 9 | formalized |
| **Maintenance** | Regular IWE upkeep using a pattern log. ≠ backup, ≠ audit | U.Method | DP.M.008 § 12 | formalized |
| **Pattern log** | Maintenance artifact that records recurring patterns. ≠ system log, ≠ diary | U.Work | DP.M.008 § 12 | formalized |
| **System evolution (four questions)** | Daily retrospective: What works? What does not? What is new? What should we remove? ≠ retrospective, ≠ reflection | U.Method | DP.M.008 § 14 | formalized |
| **Stop list** | Criteria for interrupting work. ≠ blocklist, ≠ cancellation rules | U.Method | DP.M.008 § 13 | formalized |
| **Full Kitting** | Prepare all materials before starting work. ≠ planning, ≠ assembly | U.Method | Tame Flow / D-004 | formalized |
| **Drift detection** | Check for divergence between a pack and a downstream system. ≠ diff, ≠ audit | U.Method | DP.M.008 § 4 | formalized |
| **Hook (Git/Claude)** | Automation through hooks such as pre-commit and post-tool. ≠ script, ≠ plugin | U.MethodDescription | DP.M.008 | formalized |
| **Alert / Feedback from the Machine** | Signal of a gap between expected and actual behavior. ≠ notification, ≠ error | U.Episteme | DP.M.008 | formalized |
| **Context window** | LLM input size in tokens. ≠ memory, ≠ cache | U.Characteristic | (citing LLM documentation) | formalized |
| **Prompt** | Instruction for an LLM. ≠ command, ≠ request | U.MethodDescription | (citing LLM documentation) | formalized |
| **Context Engineering** | Design context for an LLM. ≠ prompt engineering, ≠ RAG | U.Method | SOTA.002 | formalized |
| **Thinking Quality** | Stable creator characteristic: the capability to formulate a task, break it down, and retain its context. ≠ erudition, ≠ IQ | U.Characteristic | PD.CHR.011 | forming |
| **AI delegation boundary awareness** | Capability to maintain clear, justified boundaries between what you delegate to AI and what you remain responsible for. ≠ technophobia, ≠ digital asceticism | U.Characteristic | PD.CHR.012 | forming |
| **Four boundaries of AI delegation** | Four areas in which delegation comes at a significant cost: competence, decisions, public voice, and close relationships. ≠ technical constraints | U.Episteme | PD.FORM.110 | forming |
| **Five cultural shifts of the AI era** | Changes in the culture of intellectual work: formalizing intent, orchestrating agents, extracting lessons from experience, working in parallel, and designing the environment. ≠ mastering a tool | U.Episteme | PD.FORM.111 | forming |
| **Step-by-Step Delegation of a Task to AI** (formerly "Three skills for managing AI") | Apply management skills to AI: assign a task, give feedback, and keep the goal in view. ≠ prompt engineering | U.Method | PD.METHOD.043 | forming |
| **Prompt ≠ Thought** | A prompt is an external representation of thought in an artifact. Thought is the ability to ask questions, break problems down, and retain context. Develop the thinking, not the prompt | A.7 Distinction | D.168 | forming |
| **Epistemic graph** | Knowledge graph with an epistemic_status field. ≠ mind map, ≠ ontology | U.Episteme | DS-Knowledge-Index | formalized |
| **Epistemic status** | Status of a claim: hypothesis, fact, or analogy. ≠ source, ≠ date | U.Characteristic | DS-Knowledge-Index | formalized |
| **Systems thinking** | Tool for analyzing systems through concepts from transdisciplines. ≠ systematicity, ≠ logic | U.Method | docs 1-3, FPF A.7 | formalized |
| **Distinction (transdisciplinary)** | Basic unit of thinking: a conceptual boundary between concepts. ≠ comparison, ≠ classification | U.Episteme | FPF A.7 | formalized |
| **System boundary** | Dividing line between a system and its environment. ≠ perimeter, ≠ interface | U.Boundary | FPF A.1 / docs 1-4 §2.02 | formalized |
| **System environment** | Systems external to the system of interest. ≠ context, ≠ background | U.System | FPF A.1 | formalized |
| **Emergence** | New properties arise in the whole that its parts do not have. ≠ synergy, ≠ sum | U.Episteme | docs 1-4 §2.01, FPF C.* | formalized |
| **System scale** | Scale in a hierarchy of systems. ≠ layer, ≠ stage | U.Kind | FPF A.9 | formalized |
| **Functional object** | Object defined by function rather than structure. ≠ role, ≠ process | U.Kind | FPF A.7 | formalized |
| **Physical object** | Material embodiment of a system. ≠ body, ≠ thing | U.Kind | FPF A.7 | formalized |
| **Role** | Functional position in a system, defined by what needs doing. It does not depend on who performs it. ≠ job position, ≠ person | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Job position** | Organizational unit that ties authority and responsibility to a place in the structure. ≠ role, ≠ function | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **Role performer** | The person or agent who currently performs a role. The performer can change while the role stays the same. ≠ role, ≠ job position | U.RoleAssignment | docs 1-4 §3.01, PD.FORM.044 | formalized |
| **System function** | Desired action or result for which the system exists. It answers "Why?" ≠ composition, ≠ process | U.Episteme | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System composition** | Components and their connections. It answers "What is it made of?" and describes how the system implements the function. ≠ function, ≠ structure | U.System | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **Functional approach** | Analysis and design method that defines the function first and uses it to choose the composition. ≠ structural approach, ≠ decomposition | U.Method | docs 1-4 §3.04, PD.FORM.027 | formalized |
| **System partitioning** | Decision to decompose a system into parts by function. ≠ organizational structure, ≠ list of elements | U.Method | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **Composition and proportions of elements** | List of the parts and their relative proportions. The proportions affect emergent properties. ≠ list alone, ≠ hierarchy | U.Characteristic | docs 1-4 §3.06, PD.FORM.027 | formalized |
| **System naming** | Assign a name that captures the system's function and separates it from its environment. ≠ label, ≠ tag | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **Name as a boundary** | A name establishes what belongs to the system and what belongs to its environment. ≠ description, ≠ definition | U.Episteme | docs 1-4 §3.07, PD.FORM.027 | formalized |
| **System embodiment** | Physical existence of a system in spacetime. ≠ implementation, ≠ instance | U.System | FPF A.7 | formalized |
| **System description** | Mental representation of a system. ≠ model, ≠ documentation | U.Episteme | FPF A.7 | formalized |
| **Description** | Record of a possible state of the world. It always describes a specific material object. ≠ model, ≠ documentation | U.Episteme | PD.FORM.135 | formalized |
| **System documentation** | Artifact that records a system description. ≠ report, ≠ specification | U.Work | FPF A.7 | formalized |
| **Three-way distinction** | Distinguishes three levels of a system's existence: embodiment (physical), description (mental), and documentation (artifact). ≠ three versions, ≠ three copies | U.Episteme | docs 1-4 §4.04, PD.FORM.027 | formalized |
| **Role-based description** | Description of a system through its role in activity. ≠ job description, ≠ profile | U.Episteme | FPF A.2 | formalized |
| **Concept of use** | How a system is used in context. ≠ use case, ≠ scenario | U.Episteme | docs | formalized |
| **Interaction modules** | External interfaces of a system. ≠ API, ≠ protocol | U.System | docs | formalized |
| **Subject of interest** | What a role attends to in a system. ≠ hobby, ≠ specialization | U.Episteme | docs (Levenchuk) | formalized |
| **Role interest** | Interest associated with a role rather than with the person. ≠ motivation, ≠ goal | U.Episteme | docs 1-4 §2.02 | formalized |
| **Preference** | Priority that a role gives to one aspect of a system over another. ≠ taste, ≠ liking | U.Episteme | docs 1-4 §5.02, PD.FORM.027 | formalized |
| **Stakeholder** | Role with an interest in an object. That interest affects the system's boundaries and properties. ≠ user, ≠ customer | U.Episteme | docs 1-4 §2.02 | formalized |
| **Need** | What a system must provide to sustain existence. ≠ desire, ≠ requirement | U.Episteme | docs | formalized |
| **Requirement** | Verifiable statement about a system property. ≠ wish, ≠ specification | U.Commitment | docs | formalized |
| **Constraint (system)** | Condition under which a system operates. ≠ prohibition, ≠ risk | U.Episteme | docs / Tame Flow | formalized |
| **Entrepreneur** | Role that sees opportunities. ≠ businessperson, ≠ founder | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Vision creator** | Role that formulates a description of a system before it physically exists. ≠ dreamer, ≠ strategist | U.RoleAssignment | docs 1-4 §2.04 | formalized |
| **Entrepreneurial hypothesis** | Testable statement about the system of interest: whom it serves, what properties it has, and how to test the claim. ≠ idea, ≠ plan | U.Episteme | docs 1-4 §2.04 | formalized |
| **Engineer** | Design role that creates solutions. ≠ developer, ≠ technician | U.RoleAssignment | docs | formalized |
| **Manager** | Role that organizes resources. ≠ administrator, ≠ supervisor | U.RoleAssignment | docs | formalized |
| **Enterprise architect** | Role that designs an organization as a system. ≠ CIO, ≠ consultant | U.RoleAssignment | docs | formalized |
| **Development director** | Role that manages the evolution of a system. ≠ HR director, ≠ strategist | U.RoleAssignment | docs | formalized |
| **Organization designer** | Role that creates organizational structures. ≠ reorganizer, ≠ analyst | U.RoleAssignment | docs | formalized |
| **Product** | Result delivered to a recipient. ≠ project, ≠ service | U.Work | docs | formalized |
| **Service** | Service contract with acceptance criteria. ≠ help, ≠ support | U.ServiceClause | SPF | formalized |
| **Creator system** | System that creates the system of interest. ≠ factory, ≠ role performer | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational unit** | Structural unit of an organization that performs an organizational role. ≠ department, ≠ job position | U.System | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **Organizational role** | Function an organizational unit performs in a creator system. ≠ job position, ≠ position | U.RoleAssignment | docs 1-4 §5.07, PD.FORM.027 | formalized |
| **System of Interest** | System for which you create a solution. ≠ product, ≠ customer | U.System | FPF A.1 | formalized |
| **Project system of interest (role)** | Role a system plays in a particular project. It is not a special subclass of systems. The same physical system can play different roles in different projects: system of interest, creator system, or supporting system. ≠ system class, ≠ system subtype. Notation: `physical_system#system_of_interest:project_X` | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **System-in-role** | Functional participation of a system in context. The system-in-role performs the work. The role sets the method and expectations but does not perform the work. Notation: `system#role:context` (Holder#Role:Context in FPF A.2.1). ≠ role, ≠ system as a class | U.RoleAssignment | R5:2761, FPF A.2.1 | formalized |
| **Supersystem** | System that contains the system of interest. ≠ context, ≠ environment | U.System | FPF A.1 / docs 1-4 §2.05 | formalized |
| **Subsystem** | Component of the system of interest. ≠ module, ≠ part | U.System | FPF A.1 | formalized |
| **Creation system** | System that creates the system of interest. ≠ factory, ≠ process | U.System | FPF A.3 / docs 1-4 §2.05 | formalized |
| **Creation chain** | Pipeline for creating a system, from need to operation. ≠ supply chain, ≠ value chain | U.System | FPF / docs 1-4 §2.05 | formalized |
| **Extended enterprise** | System that includes everyone in the creation chain. The chain defines its boundaries, not the legal entity. ≠ holding company, ≠ consortium | U.System | docs 1-4 §2.05 | formalized |
| **Metasystem transition** | Move one system level up to resolve a problem. ≠ abstraction, ≠ generalization | U.Method | docs 1-4 §2.03 | formalized |
| **Four analysis questions** | Why, what, how, and when: the structure of a system analysis. ≠ 5W1H, ≠ SWOT | U.Method | docs | formalized |
| **System map** | Artifact of system analysis showing objects, relationships, and boundaries. ≠ schematic, ≠ diagram | U.Work | docs | formalized |
| **3×3 table** | Matrix of roles × systems for analysis. ≠ responsibility matrix, ≠ RACI | U.Episteme | docs | formalized |
| **Process** | Sequence of actions that transforms an input into an output. ≠ system, ≠ function | U.Method | FPF | formalized |
| **Project** | Temporary activity with a unique result. ≠ program, ≠ operation | U.Work | FPF A.15 | formalized |
| **System** | Stable structure with boundaries, a function, roles, and flows. ≠ process, ≠ project | U.System | docs 1-4 §7.04 | formalized |
| **Stage / Step** | Levels in a system life cycle. ≠ phase, ≠ version | U.Kind | docs | formalized |
| **Alpha** | Key project entity whose state determines maturity. ≠ KPI, ≠ metric | U.Kind | docs 1-4 §7.06 | formalized |
| **Key project entity (alpha)** | Object whose state indicates project maturity. ≠ KPI, ≠ metric | U.Kind | docs (Essence) | formalized |
| **Work product** | Observable result of applying a method. ≠ output, ≠ artifact | U.Work | SPF (WP) | formalized |
| **Goal check** | Validation: Does the product solve the problem it was created to solve? ≠ testing, ≠ review | U.Method | docs 1-4 §7.07 | formalized |
| **Implementation check** | Verification: Is the product complete, of adequate quality, and free of errors? ≠ audit, ≠ oversight | U.Method | docs 1-4 §7.07 | formalized |
| **Acceptance** | Check that the result meets the criteria. ≠ testing, ≠ review | U.Method | docs | formalized |
| **Validation** | "Are we building the right thing?" Check the value. ≠ verification, ≠ test | U.Method | docs | formalized |
| **Verification** | "Are we building the thing right?" Check conformance. ≠ validation, ≠ audit | U.Method | docs | formalized |
| **Black box** | External description of a system through its inputs and outputs. ≠ abstraction, ≠ interface | U.Episteme | FPF A.7 | formalized |
| **White box** | Description of a system's internal structure. ≠ elaboration, ≠ implementation | U.Episteme | FPF A.7 | formalized |
| **Description kinds (four types)** | Functional, modular, spatial, and cost descriptions. ≠ model kinds, ≠ perspectives | U.Episteme | FPF | formalized |
| **Model** | Basic description of a system for analysis. ≠ copy, ≠ prototype | U.Episteme | FPF | formalized |
| **Metamodel** | Model of models: a language for descriptions. ≠ framework, ≠ template | U.Episteme | docs | formalized |
| **Multimodel** | Multiple models of one system. ≠ set, ≠ library | U.Episteme | docs | formalized |
| **Integrated model (megamodel)** | Models assembled into one description. ≠ synthesis, ≠ overview | U.Episteme | docs | formalized |
| **Interface** | Rules for interaction between systems. ≠ boundary, ≠ protocol | U.Episteme | FPF | formalized |
| **Input and output** | Flows of information or materials into and out of a system. ≠ interface (the rules), ≠ channel | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Black-box function** | Externally visible system behavior: converting inputs into outputs. ≠ function as a role, ≠ goal | U.Characteristic | docs 1-4 §8.01 | formalized |
| **Internal structure** | White-box view of a system: subsystems, connections, and flows. ≠ architecture (the principles), ≠ implementation | U.Episteme | docs 1-4 §8.02 | formalized |
| **Decomposition** | Divide a system into subsystems according to a chosen principle. ≠ level-by-level decomposition (proceeds through successive levels of detail), ≠ division | U.Method | docs 1-4 §8.02 | formalized |
| **Functional description** | Describe a system by what it does. ≠ modular description (by parts), ≠ specification | U.Episteme | docs 1-4 §8.03 | formalized |
| **Modular description** | Describe a system by its modules, which are physical or logical parts. ≠ functional description (by functions), ≠ construction | U.Episteme | docs 1-4 §8.03 | formalized |
| **Spatial description** | Describe a system by the arrangement and connections of its parts in space. ≠ modular description (by parts), ≠ technical drawing | U.Episteme | docs 1-4 §8.03 | formalized |
| **Cost description** | Describe a system by how costs are distributed across subsystems and operations. ≠ functional description, ≠ budget | U.Episteme | docs 1-4 §8.03 | formalized |
| **Top-down modeling** | Model from the general to the specific. Start with a black-box view and add detail progressively. ≠ detailed development, ≠ decomposition | U.Method | docs 1-4 §8.05 | formalized |
| **Level of detail** | Resolution of a system description in a model. ≠ system level (a place in the system hierarchy), ≠ depth | U.Characteristic | docs 1-4 §8.05 | formalized |
| **Level-by-level decomposition** | Divide a system into parts through successive levels of detail without skipping any level. ≠ separation, ≠ top-down modeling (the direction of modeling) | U.Method | docs 1-4 §8.05 | formalized |
| **Interface specification** | Artifact that describes the rules for a system's interaction with its environment, including inputs, outputs, and modes. ≠ interface (the rules themselves), ≠ API documentation | U.Work | docs 1-4 §8.06 | formalized |
| **Implementation hiding** | Modeling principle: the interface does not expose details of the internal structure. ≠ encapsulation (a programming term), ≠ black box (a way of viewing a system) | U.Episteme | docs 1-4 §8.06 | formalized |
| **Characteristic** | Measurable attribute of a system, such as an input, output, mode, or state. ≠ creator characteristic (specific to the human agent, PD.CHR.001), ≠ property | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Measure** | Observable value of a system characteristic at a given time. ≠ creator indicator (specific to the human agent, PD.CHR.001), ≠ project metric | U.Characteristic | docs 1-4 §8.07 | formalized |
| **Tame Flow** | Operations management method based on managing flow. ≠ Lean, ≠ Kanban | U.Method | (citing Tendon) | formalized |
| **Little's Law** | WIP = Flow Time × Throughput. ≠ formula alone, ≠ law of nature | U.Episteme | (citation) | formalized |
| **Flow Time / Lead Time** | Time work takes to pass from start to finish. ≠ cycle time, ≠ wait time | U.Characteristic | Tame Flow | formalized |
| **Touch Time** | Time spent actively working on a task. ≠ effort, ≠ duration | U.Characteristic | Tame Flow | formalized |
| **Wait Time** | Time spent waiting in a queue. ≠ latency, ≠ downtime | U.Characteristic | Tame Flow | formalized |
| **Flow Efficiency** | Share of flow time spent as touch time. ≠ utilization, ≠ productivity | U.Characteristic | Tame Flow | formalized |
| **WIP** | Unfinished work in the system. ≠ backlog, ≠ queue | U.Characteristic | Tame Flow | formalized |
| **Five Focusing Steps** | Five TOC steps: identify, exploit, subordinate, elevate, and repeat. ≠ PDCA, ≠ DMAIC | U.Method | (citing Goldratt) | formalized |
| **Constraint trichotomy** | Three constraint types: WF, WP, and WE. ≠ risk classification, ≠ problem types | U.Episteme | Tame Flow | formalized |
| **Throughput Accounting** | Accounting based on throughput: T/I/OE. ≠ bookkeeping, ≠ management accounting | U.Method | (citing Goldratt) | formalized |
| **Inventory (T/I/OE)** | Capital tied up in unfinished work in the system. ≠ stock, ≠ assets | U.Characteristic | Tame Flow | formalized |
| **Evaporating Cloud** | Resolve a conflict by uncovering hidden assumptions. ≠ mediation, ≠ compromise | U.Method | (citing Goldratt) | formalized |
| **Negative Branch Reservation** | Check a solution for adverse consequences along negative branches. ≠ FMEA, ≠ risk analysis | U.Method | (citing Goldratt) | formalized |
| **Hidden assumption** | Belief underlying a conflict that links opposing positions. ≠ premise, ≠ hypothesis | U.Episteme | Goldratt | formalized |
| **Scale independence** | The systems approach applies regardless of scale. ≠ scalability, ≠ fractality | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Non-anthropomorphism** | Describe systems without treating humans as the default model. ≠ objectivity, ≠ scientific rigor | U.Episteme | SST 3.0 / docs 1-4 §2.03 | formalized |
| **Systems approach 1.0 / 2.0 / 3.0** | Generations of the systems approach. ≠ evolution, ≠ versions | U.Episteme | docs (Levenchuk) | formalized |
| **Organism** | Biological system of the creator, embodied by the body, including the brain. Its functions include perception, movement, metabolism, and physical strength. Basic needs such as sleep and nutrition are operating conditions, not components. ≠ biological core (metaphor) | U.System | docs / PD.FORM.018 | formalized |
| **Race Car** | Analogy for the creator as a system: Pilot plus Machine. The Pilot includes mastery. ≠ metaphor, ≠ actual racing car | U.System | docs (analogy) | formalized |
| **Bottleneck** | Point to focus development on because it limits system progress. ≠ problem, ≠ weakness | U.Characteristic | TOC + PD.FORM.089 | formalized |
| **Trajectory** | Direction of a creator's development over time, from the current state to the target state. ≠ plan, ≠ goal | U.Kind | docs | formalized |
| **Course of civilization** | Direction of technoevolution as context for an individual's trajectory. ≠ progress, ≠ trend | U.Episteme | docs | formalized |
| **Development gate** | Transition between development stages with a criterion for passing. ≠ exam, ≠ crisis | U.Method | PD.FORM.089 | formalized |
| **Theory of Constraints** | Method for managing systems by focusing on the bottleneck. ≠ optimization, ≠ Lean | U.Episteme | TOC (Goldratt) | formalized |
| **Formality spectrum** | Range from fast (S1) to slow (S2) thinking. ≠ IQ scale, ≠ thinking styles | U.Episteme | PD.FORM.134 | formalized |
| **Personal balance** | Stable characteristic of harmony among four basic aspects of personality. ≠ success, ≠ happiness | U.Characteristic | docs | formalized |
| **Systemic Self-Development project** | Temporary activity to develop yourself as a system. ≠ self-help, ≠ coaching | U.Work | docs | formalized |
| **Stage window** | Period when a stage is open to mastery. ≠ age, ≠ deadline | U.Kind | docs | formalized |
| **Values map** | Artifact that visualizes a creator's hierarchy of values. ≠ wish list, ≠ mission | U.Work | PD.FORM.140 | formalized |
| **Role map** | Artifact that visualizes a creator's current and target roles. ≠ job description, ≠ résumé | U.Work | docs | formalized |
| **Elite** | Group that defines SoTA and the direction of development in a domain. ≠ aristocracy, ≠ ruling establishment | U.Kind | docs | formalized |
| **Self-development dashboard** | Artifact for monitoring the three development planes and personal balance. ≠ report, ≠ diary | U.Work | docs | formalized |
| **Balance diagnosis** | Method for assessing the three development planes and personal characteristics. ≠ test, ≠ self-assessment | U.Method | docs | formalized |
| **Stream blockage** | Disruption in the movement of work products, information, or energy. ≠ problem, ≠ task | U.Characteristic | docs | formalized |
| **Technology integration** | Capability to use technology effectively as an extension of yourself. ≠ digital literacy, ≠ being a geek | U.Characteristic | docs | formalized |
| **Value** | Invariant of behavior chosen from a worldview. Also called value as a principle. ≠ goal, ≠ desire | U.Commitment | PD.FORM.139 | formalized |
| **Dissatisfaction** | Signal of a gap between the current and desired states. This entry is a spelling variant in the source. ≠ shortcoming, ≠ problem | U.Episteme | PD.METHOD.008 | formalized |
| **Active leisure** | Recovery through purposeful activity. Also called active recovery. ≠ passive rest, ≠ entertainment | U.Method | PD.METHOD.006 | formalized |
| **Learner** | Creator role that makes mastering methods and culture a default stance. ≠ student, ≠ beginner | U.RoleAssignment | PD.ROLE.001 | formalized |
| **Intellectual** | Creator role that turns uncertainty into a task through thinking. ≠ analyst, ≠ scientist | U.RoleAssignment | PD.ROLE.002 | formalized |
| **Professional** | Creator role that produces a work product using a method. ≠ specialist, ≠ master | U.RoleAssignment | PD.ROLE.003 | formalized |
| **Researcher** | Creator role that extends the knowledge frontier and advances SoTA. ≠ scientist, ≠ experimenter | U.RoleAssignment | PD.ROLE.004 | formalized |
| **Educator** | Creator role that passes on culture and replicates a system. ≠ instructor, ≠ mentor | U.RoleAssignment | PD.ROLE.005 | formalized |
| **Goal** | Desired future state of a system. ≠ intention, ≠ task | U.WorkPlan | PD.D.019 | formalized |
| **Luck** | When preparation meets opportunity. ≠ chance, ≠ fortune | U.Characteristic | docs | formalized |
| **Enjoyment as fuel** | Principle: recover through enjoyment rather than duty. ≠ hedonism, ≠ entertainment | U.Episteme | PD.METHOD.022 | formalized |
| **Narrow hose of mastery** | Metaphor: one unmastered method limits progress. ≠ weakness, ≠ problem | U.Method | docs | formalized |
| **Arm's-reach level** | Metaphor: the limit of what you can reach without changing the system. ≠ ambition, ≠ ceiling | U.Characteristic | docs | formalized |
| **Grounding levels (0–4)** | Scale for depth of understanding, from familiarity to physical embodiment. ≠ Bloom, ≠ taxonomy | U.Kind | docs | formalized |
| **Diagnostic signal** | Observable sign that a system's state needs attention. ≠ symptom, ≠ metric | U.Characteristic | docs | formalized |
| **Stuck state** | Lack of progress despite effort. ≠ procrastination, ≠ burnout | U.State | docs | formalized |
| **Development signals** | Observable signs of progress along a development trajectory. ≠ KPIs, ≠ metrics | U.Characteristic | docs | formalized |
| **Imbalance** | Loss of proportion between development planes or characteristics. ≠ crisis, ≠ problem | U.State | docs | formalized |
| **Composure** | Capability to retain focus and context in the current activity. ≠ concentration, ≠ discipline | U.Characteristic | docs | formalized |
| **Happiness** | State of low free energy: the world model aligns with reality. ≠ pleasure, ≠ success | U.State | docs | formalized |
| **Free energy** | Gap between expectations and reality in Active Inference. ≠ entropy, ≠ chaos | U.Episteme | PD.D.017 (Friston) | formalized |
| **Gap** | Tension between the current and desired states that drives action. ≠ problem, ≠ conflict | U.Episteme | PD.D.018 | formalized |
| **Pilot** | Analogy for the part of the creator that directs action through thinking and decisions. ≠ personality, ≠ consciousness | U.System | docs (analogy) | formalized |
| **Theater metaphor** | Analogy for role behavior: actor, mask, stage, and audience. ≠ play, ≠ simulation | U.Episteme | docs | formalized |
| **Role ≠ Job position** | A role is a function in activity. A job position is a place in an organization. They are not synonyms | U.Episteme | docs | formalized |
| **Checkpoint** | Point for checking progress along a trajectory. ≠ deadline, ≠ exam | U.Kind | docs | formalized |
| **Types of attention loss** | Classification: distraction, switching, drift, and capture. ≠ procrastination, ≠ fatigue | U.Kind | docs | formalized |
| **Pipeline stage** | One of the four phases of the creative pipeline. ≠ phase of a larger effort, ≠ step | U.Kind | docs | formalized |
| **Execution environment** | Context in which a system applies a method: tools, agents, and conditions. ≠ surroundings, ≠ platform | U.System | docs | formalized |
| **Pilot blind spots** | Areas in which a creator does not recognize their own constraints. ≠ ignorance, ≠ blindness | U.Characteristic | docs | formalized |
| **Creator Role Trajectory Model** | Pyramid of five roles available at the same time: learner, intellectual, professional, researcher, and educator. The share of attention given to each role changes. ≠ sequence, ≠ career, ≠ development trajectory | U.Kind | PD.FORM.087 | formalized |
| **Development Trajectory** | Path of increasing caliber: social integration and career orientation → professional activity → organizational change → changing the world. ≠ role trajectory, ≠ qualifications, ≠ life stages | U.Kind | PD.CHR.007 §4 | formalized |
| **System replication** | Pass culture and methods to another agent. ≠ instruction, ≠ copying | U.Method | docs | formalized |
| **Social stratification** | Differentiation between creators and consumers in the context of technoevolution. ≠ inequality, ≠ social classes | U.Episteme | docs | formalized |
| **Five roles** | Classification of creator roles. ≠ professions, ≠ statuses | U.Kind | docs | formalized |
| **Psychological role hygiene** | Protect your mental well-being when switching roles. ≠ adaptation, ≠ masking | U.Method | docs | formalized |
| **Mastery** | Highest degree of command of a method: automatic, adaptive, and transferable. ≠ information, ≠ experience. ⚠️ The term has two meanings: (1) a degree of mastery, see "Mastery degree"; (2) a role of a part, see "Mastery::role" (FPF R9, A.2). Distinguish them when modeling | U.Capability | docs, R9:43 | formalized |
| **Passive rest** | Recovery through stillness and the absence of demands. ≠ active leisure, ≠ sleep | U.Method | PD.METHOD.006 | formalized |
| **Red zone** | Critical imbalance that requires immediate intervention. ≠ stress, ≠ crisis | U.Characteristic | docs | formalized |
| **Machine** | Analogy for the part of the creator that provides tools: exobody, exocortex, and AI. ≠ tool, ≠ equipment | U.System | docs (analogy) | formalized |
| **Metarole** | Role that observes and regulates other roles. ≠ personality, ≠ self-awareness | U.RoleAssignment | docs | formalized |
| **Feedback** | Information about the results of an action, used to make adjustments. ≠ assessment, ≠ criticism | U.Method | docs | formalized |
| **Consumer** | Role that uses the results of activity without creating them. ≠ customer, ≠ user | U.RoleAssignment | docs | formalized |
| **Civilizational antifragility** | Capability of society to grow stronger from disruptions. ≠ stability, ≠ resilience | U.Episteme | docs (Taleb) | formalized |
| **Knowledge frontier** | Line between what is known and unknown in a domain. ≠ uncertainty, ≠ risk | U.Episteme | docs | formalized |
| **Information hygiene** | Protect attention from information noise. ≠ censorship, ≠ filtering | U.Method | docs | formalized |
| **Phase diagnosis** | Determine the current phase of the worldview arc. ≠ test, ≠ introspection | U.Method | PD.FORM.080 | formalized |
| **Grounding a Concept** | Connect an abstract concept to concrete experience. ≠ application, ≠ illustration | U.Method | docs | formalized |
| **Career orientation** | Choose roles and a trajectory based on dissatisfactions. ≠ career test, ≠ consultation | U.Method | docs | formalized |
| **Productive hour of attention** | Longest duration of focused work before quality drops. ≠ endurance, ≠ marathon | U.Characteristic | docs | formalized |
| **One-focus rule** | Keep one active focus at a time. ≠ single-tasking, ≠ prohibition | U.Method | docs | formalized |
| **Transition plan** | Artifact that lays out the move from the current stage to the next. ≠ action plan, ≠ roadmap | U.WorkPlan | docs | formalized |
| **Culture transmission** | Replicate practices and a worldview in another agent. ≠ instruction, ≠ propaganda | U.Method | docs | formalized |
| **Pipeline audit** | Diagnose the state of every creative pipeline stage. ≠ check, ≠ review | U.Method | docs | formalized |
| **Role selection** | Determine which role takes priority for the current period. ≠ self-assessment, ≠ test | U.Method | docs | formalized |
| **Transition criterion** | Verifiable condition for passing a development gate. ≠ goal, ≠ task | U.Kind | docs | formalized |
| **Role separate from performer** | A role is a function. A performer is a person. ≠ personality, ≠ job position | U.Episteme | docs | formalized |
| **Problem ≠ Task** | A problem involves uncertainty. A task specifies an action. They are not synonyms | U.Episteme | docs | formalized |
| **Problem** | Unstructured situation in which it is unclear what to do. ≠ task, ≠ crisis | U.Episteme | docs 1-4 §1.05 | formalized |
| **Task** | Structured situation with acceptance criteria. What to do is clear, but the action is not yet complete. ≠ problem, ≠ goal | U.Episteme | docs 1-4 §1.05 | formalized |
| **Systems analysis** | Turn a problem into a task by asking four questions: why, what, how, and when. ≠ analysis in general, ≠ diagnosis | U.Method | docs 1-4 §1.05 | formalized |
| **Systems analysis of the self** | Apply the four questions to the self as a system: why (goal), what (composition), how (processes), and when (rhythms). ≠ introspection, ≠ diagnosis | U.Method | docs 1-4 §9.07 | formalized |
| **Work** | Kind of activity defined by a role and a method: a flow with an input, transformation, and output. ≠ task, ≠ project | U.Kind | docs 1-4 §1.06 | formalized |
| **Work management** | Coordinate the work stream with attention to the bottleneck and the quality of inputs and outputs. ≠ task management, ≠ to-do list | U.Method | docs 1-4 §1.06 | formalized |
| **Material object ≠ Description** | In 4D ontology, an object exists in time and a description is a mental model. ≠ the map–territory distinction | U.Episteme | docs | formalized |
| **Activity ≠ Product** | Activity is a process. A product is a result. ≠ work, ≠ output | U.Episteme | docs | formalized |
| **Mastery ≠ Information** | Mastery is the capability to do something. Information is knowledge about it. ≠ competency, ≠ data | U.Episteme | docs | formalized |
| **Thinking as a tool** | Thinking is a method for working with information, not a property. ≠ capability, ≠ talent | U.Episteme | docs | formalized |
| **Thinking = Modeling** | All thinking involves building and manipulating models. ≠ fantasy, ≠ analysis | U.Episteme | docs | formalized |
| **Method as runtime** | Metaphor: a method is a program that an organism runs. ≠ algorithm, ≠ habit | U.Episteme | docs | formalized |
| **Trajectory design project** | Temporary activity that designs a personal trajectory. ≠ life plan, ≠ goals | U.Work | docs | formalized |
| **Preparing the ground** | Create conditions for luck through skills, environment, and visibility. ≠ waiting, ≠ chance | U.Method | docs | formalized |
| **Turning uncertainty into a task** | Method of the intellectual role: turn a problem into a specific action. ≠ analysis, ≠ diagnosis | U.Method | docs | formalized |
| **Role object** | Object of activity around which a role is organized. ≠ goal, ≠ product | U.Episteme | docs | formalized |
| **Race Car feedback** | Diagnose the state of the creator's system through external signals. ≠ reflection, ≠ assessment | U.Method | docs | formalized |
| **Scales of attention** | Classification: focus, frame, context, system, and metasystem. ≠ levels, ≠ layers | U.Kind | docs | formalized |
| **Cult of SoTA** | Reverence for the leading edge of a domain. ≠ fanaticism, ≠ idolatry | U.Episteme | docs | formalized |
| **Tool perimeter** | Collection of tools a creator uses. ≠ tool set, ≠ arsenal | U.System | docs | formalized |
| **Dissatisfaction map** | Artifact that visualizes all dissatisfactions and their priorities. ≠ list, ≠ diagram | U.Work | PD.FORM.141 | formalized |
| **Engineering approach** | Method that combines systems thinking, modeling, and checking. ≠ scientific method, ≠ creativity | U.Method | PD.METHOD.044 | formalized |
| **Model dependence on its builder** | A model reflects the worldview of the person who builds it, not the object. ≠ subjectivity, ≠ bias | U.Episteme | docs | formalized |
| **Anchor Question "Description of What?"** | Establish what a concept means by asking "Description of what?" ≠ definition, ≠ name | U.Method | docs | formalized |
| **Independence of stages and the competence quadrant** | Development stage and the competence quadrant are independent axes. ≠ correlation, ≠ dependence | U.Episteme | docs | formalized |
| **Worldview as machine code** | Metaphor: a worldview determines which operations thinking allows. ≠ program, ≠ algorithm | U.Episteme | docs | formalized |
| **Worldview as Executable Code** | Metaphor: a worldview runs in action rather than sitting in memory. ≠ knowledge, ≠ theory | U.Episteme | docs | formalized |
| **Machine code of personality** | Deep beliefs that govern perception: distinctions that operate before conscious awareness. ≠ worldview, ≠ program | U.Episteme | docs 1-4 §1.04 | formalized |

| **Four forms of text** | Text stages: note → draft → seed → post. Each form has its own readiness criterion and does not require the quality of the preceding form. ≠ list of document types, ≠ mastery levels | U.Kind | docs 1-2 §4 | forming |
| **Time-blocking** | Planning method that assigns tasks to fixed blocks of calendar time. ≠ to-do list, ≠ default schedule | U.Method | docs 1-2 §2 | forming |
| **Automatic time accounting** | Use tools such as WakaTime to track time without manual entry and obtain objective activity data. ≠ manual timesheet, ≠ screen tracking | U.Method | docs 1-2 §2 | forming |
| **Mirror agent** | Environmental agent that reflects the pilot's state without judgment and helps them notice drift. ≠ critic, ≠ mentor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Inhibitor agent** | Environmental agent that reduces the intensity or frequency of contact and calls for boundary management. ≠ enemy, ≠ toxic person | U.RoleAssignment | docs 1-2 §7 | forming |
| **Amplifier agent** | Environmental agent that supports regular and deep practice through questions and feedback. ≠ mentor, ≠ supervisor | U.RoleAssignment | docs 1-2 §7 | forming |
| **Buffer** | Time reserve, usually 20%, that keeps unexpected events from derailing a plan. ≠ backup day, ≠ reserve of tasks | U.WorkPlan | docs 1-2 §9 | forming |
| **Visible thinking** | Turn thinking into tangible artifacts, such as notes and drafts, that others can check and share. ≠ thinking in your head, ≠ publication | U.Episteme | docs 1-2 §4 | forming |
| **Voice note** | Audio recording of a thought as it occurs, for later transcription and integration into the pipeline. ≠ voice recording in general, ≠ podcast | U.Work | docs 1-2 §5 | forming |
| **Readiness for methods** | Minimum practices considered necessary to master any method: the six elements of learner culture. ≠ preparation, ≠ prerequisite | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. See "Learner culture" / "Readiness for complexity," PD.FORM.147 | deprecated |
| **Leisure log** | Pack artifact that records leisure type, duration, enjoyment, and state. ≠ diary, ≠ report | U.Work | docs 1-2 §6 | forming |
| **Increments** | Small refinements to a strategy or method that result from an iteration. ≠ change, ≠ improvement | U.Kind | docs 1-2 §8 | forming |
| **Iterations** | Repeatable cycles of work on a strategy or method, with a check of the result. ≠ attempt, ≠ repetition | U.Method | docs 1-2 §8 | forming |
| **Iterations and increments** | Develop through small, repeatable steps that form a pipeline for sustained growth. ≠ planning, ≠ phased execution | U.Method | docs 1-2 §1 | forming |
| **Adjustment** | Adapt a plan based on the difference between planned and actual results. ≠ failure, ≠ retreat | U.Method | docs 1-2 §9 | forming |
| **Feynman criterion** | If you cannot explain a concept in plain language, you have memorized it rather than understood it. ≠ knowledge test, ≠ simplification | U.Method | docs 1-2 §5 | forming |
| **Monthly audit** | Check your system of methods each month to prevent drift. ≠ crisis review, ≠ self-assessment | U.Method | docs 1-2 §10 | forming |
| **Micro-leisure** | Brief recovery of 5–15 minutes during the day to sustain the work rhythm. ≠ break, ≠ distraction | U.Method | docs 1-2 §6 | forming |
| **Microdecisions aloud** | Say a microdecision aloud ("I will do X") to reduce resistance and start acting. ≠ self-motivation, ≠ affirmation | U.Method | docs 1-2 §5 | forming |
| **Minimum viable system** | Basic set of methods required for the current development stage. It prevents unnecessary complexity. ≠ basic skill set, ≠ starter kit | U.System | docs 1-2 §10 | forming |
| **Thinking aloud** | Use speech to clarify your own thoughts without filtering them for an audience. ≠ discussion, ≠ monologue | U.Method | docs 1-2 §5 | forming |
| **Dissatisfactions** | Signals of gaps between current and desired states that provide energy to act. ≠ shortcomings, ≠ problems | U.Episteme | docs 1-2 §8 | forming |
| **Discussion** | Speech directed at an audience and adapted to it to reach agreement. ≠ thinking aloud, ≠ debate | U.Method | docs 1-2 §5 | forming |
| **Verbalizing a decision** | Say a microdecision aloud before recording it to detect resistance and make it clearer. ≠ declaration, ≠ promise | U.Method | docs 1-2 §5 | forming |
| **Environment** | Agents, conditions, and tools that influence a creator through patterns of interaction. ≠ social circle, ≠ surroundings in general | U.System | docs 1-2 §7 | forming |
| **Rest** | Passive state without demands or deliberate activity. ≠ leisure, ≠ sleep | U.Method | docs 1-2 §6 | forming |
| **Microdecision pipeline** | Sequence: input (decision) → process (action) → output (record) → feedback (check). ≠ process alone, ≠ algorithm | U.Method | docs 1-2 §1 | forming |
| **Interaction reframing** | Change the context of interaction with an inhibitor agent by shifting topics, limiting time, or changing the format. ≠ conflict, ≠ adaptation | U.Method | docs 1-2 §7 | forming |
| **Context switching** | Move between roles or activities. It takes cognitive effort, and a ritual helps manage it. ≠ multitasking, ≠ break | U.Characteristic | docs 1-2 §2 | forming |
| **Writing as capture** | Record an already formed thought, in contrast to thinking in writing, where the thought takes shape as you write. ≠ draft, ≠ thinking in writing | U.Method | docs 1-2 §4 | forming |
| **Plan** | Specific steps that put a strategy on a timeline: what and when. ≠ strategy, ≠ wish list | U.WorkPlan | docs 1-2 §8 | forming |
| **Plan versus actual** | Compare planned and actual results so you can make adjustments. ≠ reporting, ≠ self-assessment | U.Method | docs 1-2 §9 | forming |
| **Time stream** | Direct time through protected slots and a budget rather than spend it reactively. ≠ time management, ≠ calendar | U.Flow | docs 1-2 §8 | forming |
| **Recovery protocol** | Prepare a procedure in advance for when your state drops below the threshold for work. ≠ intuition, ≠ improvisation | U.Method | docs 1-2 §6 | forming |
| **Grounding** | Skill of linking any abstract description to a specific physical situation. Ask: "What does this look like in the physical world?" ≠ abstract systems thinking, ≠ analogy | U.Method | PD.FORM.101 | forming |
| **Cyberhuman** | Agent made up of a biological body and an exobody. Development tasks use the operational view "biological body ↔ IWE," where IWE is a subsystem of the exobody. Also called cyberperson. ≠ digital twin, ≠ avatar | U.System | PD.FORM.131 | forming |
| **Material object** | Object that exists in physical spacetime and that you can point to. ≠ description (plan, schematic, or document), ≠ abstraction | U.System | PD.FORM.101 | forming |
| **Anchor Question "Description of What?"** | First tool of formal thinking: identify the specific material object behind a description | U.Method | PD.METHOD.035 | forming |
| **State scale** | Measurable axis on which a creator assesses their state from 0 to 5 | U.Characteristic | PD.METHOD.022 | forming |
| **Culture audit** | Assess the current state of the six elements of learner culture to identify gaps in its infrastructure | U.Method | Withdrawn on 16 December 2026. The six elements were withdrawn. Checking the Hygiene Minimum (PD.METHOD.020) covers the weekly check of the basics | deprecated |
| **Work products as traces of thinking** | Material artifacts that record thinking and make it visible and checkable. ≠ final product, ≠ notes | U.Work | docs 1-2 §4 | forming |
| **Speech as a thinking tool** | Use speech to engage cognitive mechanisms different from writing, including linearity, speed, and oral formulation. ≠ communication, ≠ lecture | U.Method | docs 1-2 §5 | forming |
| **Linking notes to SoTA** | Connect educational notes to current knowledge in the domain. ≠ tagging, ≠ cataloging | U.Method | docs 1-2 §3 | forming |
| **System of methods** | Stable combination of methods that forms a personal self-development style. A gap in one method blocks the whole system. ≠ skill set, ≠ methodology | U.System | docs 1-2 §10 | forming |
| **Cross-format audio and text search** | Find a thought in a pack whether it was captured as audio or text. ≠ text-only search, ≠ audio-only search | U.Method | docs 1-2 §5 | forming |
| **Transcription** | Convert a voice note into text so it can enter the text pipeline. ≠ decoding, ≠ translation | U.Method | docs 1-2 §5 | forming |
| **Recovery tracking** | Regularly record leisure and state measures to manage recovery. ≠ self-observation, ≠ time tracking | U.Method | docs 1-2 §6 | forming |
| **Work formulation** | Turn an idea into a concrete instance of work by giving it a name, a readiness criterion, and a deadline (WP Gate). ≠ task assignment, ≠ planning | U.Method | docs 1-2 §4 | forming |
| **Focus cycle** | Specific interval of focused work with a clear start, middle, end, and break. ≠ slot, ≠ interval alone | U.Method | docs 1-2 §2 | forming |
| **Draft as a trace** | Intermediate artifact of thinking. The readiness criterion is "Do I understand what I think?" ≠ product, ≠ note | U.Work | docs 1-2 §4 | forming |
| **Reading for thinking** | Read with pauses, capture insights, and make connections to turn the material into structured knowledge. ≠ reading for information, ≠ speed reading | U.Method | docs 1-2 §3 | forming |
| **Energy** | Creator resource that fuels the work product and internal information streams. Leisure replenishes it, and work uses it. ≠ stream, ≠ strength, ≠ mood | U.Characteristic | docs 1-2 §6 | forming |
| **IWE perimeter** | Boundary within which the pilot has full control over IWE data and processes. ≠ scope, ≠ role | U.BoundedContext | DP.IWE.009 | formalized |
| **BYOB** | Principle of owning IWE infrastructure so data and processes remain portable and do not depend on one provider. ≠ rental, ≠ cloud | U.Method | DP.IWE.008 | formalized |
| **IWE machine** | Infrastructure that supports IWE: devices, repositories, packs, backups, and the development environment. ≠ IWE (the environment), ≠ hardware without processes | U.System | DP.IWE.010 | formalized |
| **Pilot security culture** | System of practices the pilot uses to protect IWE data and processes from loss and threats. ≠ paranoia, ≠ IT audit | U.Method | DP.M.122 | formalized |
| **Backup** | Complete, restorable copy of critical data in independent storage. ≠ synchronization, ≠ export | U.Method | DP.M.123 | formalized |
| **Encryption** | Convert data into a form that cannot be read without a key. ≠ password, ≠ compression | U.Method | DP.M.124 | formalized |
| **Double check** | Verify a decision through two checks. ≠ duplication, ≠ rework | U.Method | docs 1-1 | forming |
| **Life strategy** | Development plan for at least five years that accounts for all roles and tracks. ≠ goal, ≠ project plan | U.Kind | docs 1-1 | forming |
| **Stage stagnation** | State in which a creator does not advance to the next learner stage even though the conditions are in place. ≠ procrastination, ≠ self-sabotage | U.State | docs 1-1 | forming |
| **Cybercharacteristics** | Six measurable characteristics of a cyberperson, including agency and intellectual development. ≠ personal qualities, ≠ KPIs | U.Characteristic | docs 1-1 | forming |
| **Passive leisure** | Consumption without recovery, such as scrolling or watching shows without reflection. ≠ active leisure, ≠ rest | U.Method | docs 1-1 | forming |
| **Five roles of the Machine** | Functional roles of IWE: storage, processing, planning, communication, and amplification. ≠ tools, ≠ software functions | U.Kind | docs 1-1 | forming |
| **State of the art (SoTA)** | Leading edge of knowledge and practice in a domain. ≠ fashion, ≠ past best practices | U.Episteme | docs 1-1 | forming |
| **Recovery pillar** | One key element of the recovery system: sleep, movement, nutrition, or leisure. ≠ habit, ≠ ritual | U.Kind | docs 1-1 | forming |
| **Superobjective** | Ultimate personal aim that gives meaning to all other tasks. ≠ corporate mission, ≠ goal | U.Episteme | PD.FORM.142 | forming |
| **Terminal profile** | Description of a desired state across six tracks over a 5–10-year horizon. ≠ résumé, ≠ vision of a target state | U.Kind | docs 1-1 | forming |
| **Worldview phase** | One of five positions on the worldview arc: "I do not see why" / "I can change" / "I am a system" / "My environment affects me" / "The world is a system, and I act within it." ≠ learning phase, ≠ mood | U.State | docs 1-1 | forming |
| **Personal characteristic** | Measurable parameter of personality as a system: systemic thinking ability, systematicity, agency, or caliber. ≠ character trait, ≠ competency | U.Characteristic | docs 1-1 | forming |
| **Defense in depth** | Protect against drift with several independent mechanisms operating at the same time. ≠ plan B, ≠ fallback | U.Method | docs 1-1 | forming |
| **Inventory** | Systematically record elements of the environment and classify them by influence type. ≠ list, ≠ census | U.Method | docs 1-2 §7 | forming |
| **Context** | Conditions of interaction that determine the effect of an environmental agent. ≠ situation, ≠ circumstance | U.System | docs 1-2 §7 | forming |
| **Microdecisions** | Small iterative steps instead of big jumps. ≠ tasks, ≠ goals | U.Method | docs 1-2 §8 | forming |
| **Influence minimization** | Manage the boundaries of contact with an inhibitor agent to preserve the effectiveness of methods. ≠ avoidance, ≠ conflict | U.Method | docs 1-2 §7 | forming |
| **Set of methods** | List of methods that does not account for their relationships. ≠ system, ≠ style | U.Kind | docs 1-2 §10 | forming |
| **Negative feedback** | Influence that weakens the effect of methods and slows development. ≠ criticism, ≠ condemnation | U.Method | docs 1-2 §7 | forming |
| **Positive feedback** | Influence that strengthens the effect of methods and accelerates development. ≠ compliment, ≠ praise | U.Method | docs 1-2 §7 | forming |
| **Reflection** | Recognize your state and actions through feedback from outside. ≠ introspection, ≠ deliberation | U.Method | docs 1-2 §7 | forming |
| **Focus rotation** | Once you master the bottleneck method, move on to the next constraint. ≠ multitasking, ≠ switching | U.Method | docs 1-2 §10 | forming |
| **System of influences** | Pattern of interactions that strengthens or weakens a creator's methods. ≠ list of people, ≠ social circle | U.System | docs 1-2 §7 | forming |
| **SoTA** | Status of a claim's currency and a criterion for revisiting it. ≠ literature review, ≠ fashionable trend | U.Episteme | docs 1-2 §8 | forming |
| **Influence transformation** | An agent changes functional type as the context changes. ≠ personality change, ≠ manipulation | U.Method | docs 1-2 §7 | forming |
| **Amplification** | External influence supports the regularity and depth of practice. ≠ help, ≠ control | U.Method | docs 1-2 §7 | forming |
| **Ontological integrity checklist** | Check that the pack, the methods, and the pilot's practice align. ≠ audit, ≠ test | U.Method | docs 1-2 §10 | forming |
| **Method bottleneck** | Specific method that limits progress in mastering a discipline. ≠ weakness, ≠ skill | U.Method | docs 1-2 | forming |
| **Semmelweis effect** | Rejecting new evidence because it conflicts with established beliefs. ≠ prejudice, ≠ conservatism | U.Episteme | docs 1-2 | forming |
| **Pomodoro Technique** | Time management method: 25 minutes of work followed by a 5-minute break. ≠ time-blocking, ≠ timer alone | U.Method | docs 1-2 | forming |
| **Pipeline stages** | Sequence of phases that turn knowledge into a work product. ≠ plan, ≠ project phases | U.Kind | docs 1-2 | forming |
| **Delayed recall** | Check what you remember by reproducing material after 1–2 days without consulting the source. Also called echo test. ≠ summary, ≠ immediate retelling | U.Method | docs 1-2 | forming |
| **Freewriting** | Write without editing to get past a thinking block. ≠ draft, ≠ diary | U.Method | docs 1-2 | forming |
| **IWE as a thinking environment** | IWE supports good thinking by providing quiet, context, and agents. ≠ tool, ≠ storage | U.System | docs 1-2 | forming |
| **Checking understanding through speech** | Explain the material aloud to find gaps in understanding. ≠ memorization, ≠ monologue | U.Method | docs 1-2 | forming |
| **Self-righting toy** | Metaphor for resilience: a system returns to normal after a deviation. ≠ antifragility, ≠ adaptability | U.Episteme | docs 1-2 | forming |
| **IWE as an Environment Map** | IWE visualizes environmental influences so you can manage them deliberately. ≠ organizer, ≠ CRM | U.System | docs 1-2 | forming |
| **IWE and the strategic Assistant** | IWE supports strategic thinking through agents and protocols. ≠ task planner, ≠ AI consultant | U.System | docs 1-2 | forming |
| **IWE as a planning system** | IWE integrates planning cascades and directions into one planning system. ≠ CRM, ≠ task manager | U.System | docs 1-2 | forming |
| **Stagnation as a diagnostic signal** | Treat lack of progress as a cue to diagnose the bottleneck, not as a reason for self-criticism. ≠ laziness, ≠ burnout | U.State | docs 1-2 | forming |
| **Context** | Environmental factors that affect the quality of thinking and decisions. ≠ conditions, ≠ circumstances | U.Episteme | docs 1-2 | forming |
| **System of influences** | External environmental factors that shape behavior and thinking. ≠ social pressure, ≠ feedback | U.System | docs 1-2 | forming |
| **Positive feedback** | Signal from the environment that reinforces current behavior. ≠ praise, ≠ reward | U.Method | docs 1-2 | forming |
| **Negative feedback** | Signal from the environment that corrects a deviation from the norm. ≠ criticism, ≠ punishment | U.Method | docs 1-2 | forming |
| **Amplification** | A supportive environment multiplies the result. ≠ motivation, ≠ acceleration | U.Method | docs 1-2 | forming |
| **Influence minimization** | Reduce the impact of harmful environmental factors. ≠ isolation, ≠ ignoring them | U.Method | docs 1-2 | forming |
| **Reflection** | Examine experience deliberately to draw lessons from it. ≠ self-criticism, ≠ diary | U.Method | docs 1-2 | forming |
| **Inventory** | Periodic audit of methods, habits, and resources. ≠ planning, ≠ review | U.Method | docs 1-2 | forming |
| **Influence transformation** | Turn a neutral environmental factor into one that amplifies development. ≠ neutralization, ≠ environmental change | U.Method | docs 1-2 | forming |
| **Set of methods** | Personal combination of nine self-development methods chosen to suit a style. ≠ list of practices, ≠ learning plan | U.Kind | docs 1-2 | forming |
| **Focus rotation** | Switch between development tracks in turn to prevent imbalance. ≠ multitasking, ≠ planning | U.Method | docs 1-2 | forming |
| **Drift prevention** | Check the system regularly to prevent drift from the chosen style. ≠ audit, ≠ habit | U.Method | docs 1-2 | forming |
| **IWE method amplification matrix** | Matrix of methods × ways IWE amplifies them, such as agents, templates, and rituals. ≠ methodology, ≠ tool list | U.Kind | docs 1-2 | forming |
| **Ontological integrity checklist** | List of checks that verify the consistency of concepts and methods in a pack. ≠ code validation, ≠ review | U.Kind | docs 1-2 | forming |
| **Reading for information** | Read for facts or navigation without developing deep understanding. ≠ slow reading, ≠ learning | U.Method | docs 1-2 | forming |
| **Question rule** | In active reading, stop and ask a question about the material. ≠ taking notes, ≠ annotating | U.Method | docs 1-2 | forming |
| **Macro-leisure** | Recover by disconnecting from work for at least half a day. ≠ vacation, ≠ default days off | U.Method | docs 1-2 | forming |
| **Meso-leisure** | Recover through regular activities of 1–3 hours outside the work context. ≠ break, ≠ treating a hobby as work | U.Method | docs 1-2 | forming |
| **Planning and strategizing: two wings of flight** | Metaphor: planning (tactics) and strategizing (direction) are inseparable but are not the same | U.Episteme | docs 1-2 | forming |
| **Domain** | Area of professional or research activity. ≠ topic, ≠ specialty | U.Kind | docs 1-2 | forming |
| **ADR** | Record of an architectural decision, its context, alternatives, and consequences. ≠ checklist, ≠ vote | U.Work | docs 1-3 §3.07 | formalized |
| **Navigator** | Agent role that helps users find their way through a complex knowledge space. ≠ map, ≠ planner | U.Kind | docs 1-3 §4.01 | formalized |
| **Tailor** | Agent role that adapts tools and methods to the user's context. ≠ developer, ≠ consultant | U.Kind | docs 1-3 §4.01 | formalized |
| **Diagnostician** | Agent role that identifies a system's state and its bottlenecks. ≠ tester, ≠ analyst | U.Kind | docs 1-3 §4.01 | formalized |
| **MCP** | Protocol that lets an agent interact with external tools through a standardized interface. ≠ API, ≠ plugin | U.Method | docs 1-3 §4.02 | formalized |
| **MCP server** | Software module that gives an agent access to an external resource through MCP. ≠ microservice, ≠ bot | U.Kind | docs 1-3 §4.02 | formalized |
| **Context isolation** | Separate agents' contexts to prevent cross-contamination. ≠ sandbox, ≠ ACL | U.Method | docs 1-3 §4.04 | formalized |
| **Context contamination** | Context from one task spills into another and distorts decisions. ≠ fatigue, ≠ conflict | U.Episteme | docs 1-3 §4.04 | formalized |
| **Peer review** | Check a result through an independent agent with an isolated context. ≠ self-check, ≠ vote | U.Method | docs 1-3 §4.06 | formalized |
| **Traceability** | Capability to trace a decision back to its premises and rationale. ≠ log, ≠ history | U.Episteme | docs 1-3 §4.06 | formalized |
| **Autopilot** | Perform familiar actions without conscious oversight. ≠ flow, ≠ procrastination | U.Episteme | docs 1-3 §4.07 | formalized |
| **Exoskeleton** | External infrastructure that extends an agent's cognitive capabilities. ≠ tool, ≠ automation | U.Episteme | docs 1-3 §4.07 | formalized |
| **ORZ** | Operational work unit: the smallest cycle of action, result, and closing. ≠ task, ≠ process | U.Method | docs 1-3 §5.01 | formalized |
| **Open loop** | An ORZ cycle has started but has not produced a result or reached closing. ≠ deferred task, ≠ debt | U.Episteme | docs 1-3 §5.01 | formalized |
| **WeekPlan** | Work product of week planning: allocate 168 hours across categories. ≠ to-do list, ≠ schedule | U.Work | docs 1-3 §5.02 | formalized |
| **Capture** | Record a thought or observation immediately without processing it. ≠ note, ≠ task | U.Work | docs 1-3 §5.04 | formalized |
| **Distinction** | Conceptual boundary that, if crossed, creates confusion that cannot be resolved. ≠ fact, ≠ definition | U.Episteme | docs 1-3 §5.04 | formalized |
| **Maintenance** | Audit and adjust a system regularly. ≠ repair, ≠ one-time check | U.Method | docs 1-3 §5.07 | formalized |
| **Multitasking** | Work on several tasks as though they were simultaneous, with lower efficiency on each. ≠ parallelism, ≠ flexibility | U.Episteme | docs 1-3 §6.01 | formalized |
| **Carry-over** | Work product carried from a previous session so work can continue. ≠ backlog, ≠ debt | U.Work | docs 1-3 §6.01 | formalized |
| **Intermediate result** | Artifact that records the state of an unfinished ORZ cycle so work can resume. ≠ draft, ≠ note | U.Work | docs 1-3 §6.02 | formalized |
| **Multiplier** | Factor that determines how many ORZ cycles an agent can run in parallel without losing quality. ≠ skill, ≠ characteristic | U.Episteme | docs 1-3 §6.03 | formalized |
| **Physical time** | Irreversible resource of 168 hours per week that cannot go bankrupt. ≠ attention, ≠ energy | U.Episteme | docs 1-3 §6.03 | formalized |
| **Optimum** | Point of greatest efficiency under given resource constraints. ≠ maximum, ≠ ideal | U.Episteme | docs 1-3 §6.04 | formalized |
| **Budget exhausted** | Further investment of time in the current ORZ cycle is ineffective. ≠ fatigue, ≠ deadline | U.Episteme | docs 1-3 §6.05 | formalized |
| **Below-threshold state** | Operating mode in which an agent's decision quality has dropped to a critical low. ≠ illness, ≠ laziness | U.Episteme | docs 1-3 §6.05 | formalized |
| **Parallelism** | Run several ORZ cycles at the same time and preserve quality by keeping their contexts separate. ≠ multitasking | U.Episteme | docs 1-3 §6.06 | formalized |
| **Context switching cost** | Cost of moving between task contexts. ≠ break, ≠ change of activity | U.Episteme | docs 1-3 §6.06 | formalized |
| **Antipattern** | Common solution that seems right but leads to predictable problems. ≠ error, ≠ exception | U.Episteme | docs 1-3 §6.07 | formalized |
| **Cognitive crash** | Sharp drop in thinking quality due to overload or resource depletion. ≠ error, ≠ malfunction | U.Episteme | docs 1-3 §6.07 | formalized |
| **Strict ORZ** | Operational work unit with fixed timing and firm boundaries. It does not allow interruptions. ≠ ordinary ORZ | U.Method | docs 1-3 §6.07 | formalized |
| **M5 — Creation** | Fifth nature of IWE: mode for generating new knowledge and products. ≠ management, ≠ learning | U.Kind | docs 1-3 §7.01 | formalized |
| **M2 — Management** | Second nature of IWE: mode for coordination, planning, and control. ≠ creation, ≠ execution | U.Kind | docs 1-3 §7.01 | formalized |
| **Transition from M2 to M5** | Shift focus from administration to creating value. ≠ growth, ≠ evolution | U.Episteme | docs 1-3 §7.01 | formalized |
| **Protocol** | Formal sequence of steps for a reproducible result. ≠ instruction, ≠ checklist | U.Method | docs 1-3 §7.02 | formalized |
| **Protocol testing** | Check that a protocol works on real data before adopting it. ≠ debugging, ≠ review | U.Method | docs 1-3 §7.02 | formalized |
| **MCP design** | Design an interface for agents to interact with external tools through MCP. ≠ API design | U.Method | docs 1-3 §7.03 | formalized |
| **Call parameters** | Arguments that specify a request to an MCP server. ≠ configuration, ≠ header | U.Episteme | docs 1-3 §7.03 | formalized |
| **Error handling** | Respond to failures in an agent ecosystem without losing context or integrity. ≠ ignoring errors | U.Method | docs 1-3 §7.03 | formalized |
| **Audit** | Systematically check the actual state against the stated state. ≠ oversight, ≠ review | U.Method | docs 1-3 §7.05 | formalized |
| **Drift control** | Detect deviations from a system's target state early. ≠ monitoring, ≠ alert | U.Method | docs 1-3 §7.05 | formalized |
| **IWE evolution** | Gradually develop the creator's infrastructure through controlled changes. ≠ revolution | U.Episteme | docs 1-3 §7.07 | formalized |
| **Invariant** | Condition that must hold through every system change. ≠ rule, ≠ constraint | U.Episteme | docs 1-3 §7.07 | formalized |
| **Change** | Deliberately modify a system element while preserving invariants. ≠ variability | U.Episteme | docs 1-3 §7.07 | formalized |
| **RouteGuide** | Navigation structure that defines a development trajectory through stages. ≠ map, ≠ plan | U.Kind | docs 1-3 §9.01 | formalized |
| **Stage** | Classification unit for a level of preparation in a development system. ≠ assessment, ≠ certificate | U.Kind | docs 1-3 §9.01 | formalized |
| **FSM** | Finite-state machine: model of agent behavior with discrete states and transitions. ≠ diagram | U.Kind | docs 1-3 §9.02 | formalized |
| **Transition** | Change in an agent's state when the FSM transition conditions hold. ≠ event, ≠ action | U.Episteme | docs 1-3 §9.02 | formalized |
| **Vertex** | Node in an epistemic graph that represents a concept or claim. ≠ thesis, ≠ fact | U.Episteme | docs 1-3 §9.03 | formalized |
| **Edge** | Connection between vertices in an epistemic graph that records a dependency. ≠ link | U.Episteme | docs 1-3 §9.03 | formalized |
| **Decision** | Artifact that records a choice among alternatives and its rationale. ≠ answer, ≠ conclusion | U.Work | docs 1-3 §9.04 | formalized |
| **Contribution economy** | Assess an agent's contribution by measurable results rather than time spent. ≠ timesheet | U.Episteme | docs 1-3 §9.05 | formalized |
| **Proof-of-Impact** | Artifact that records an agent's measurable contribution to a result. ≠ report, ≠ metric | U.Work | docs 1-3 §9.05 | formalized |
| **Vesting** | Period for verifying a contribution before recognizing the result and awarding "shares" in the system. ≠ probation period | U.Episteme | docs 1-3 §9.05 | formalized |
| **Fan-out** | Send a request to several agents in parallel to gather alternative solutions. ≠ broadcast | U.Method | docs 1-3 §9.06 | formalized |
| **LLM Proxy** | Intermediate agent that routes requests between a user and a language model. ≠ gateway | U.Kind | docs 1-3 §9.06 | formalized |
| **Routing** | Send a request to the best agent or tool for it in the ecosystem. ≠ load balancing | U.Method | docs 1-3 §9.06 | formalized |
| **Conceptual boundary** | Line that thought draws between two concepts, rather than one found in nature. Crossing it creates confusion that cannot be resolved. ≠ system boundary, ≠ interface | U.Boundary | docs 1-4 §1.02 | formalized |
| **Discipline** | Body of knowledge about how to act in a domain: principles, theory, and foundations. ≠ method, ≠ instruction | U.Episteme | docs 1-4 §1.07 | formalized |
| **Tool** | Artifact that extends an agent's capability, such as a template, script, checklist, or program. ≠ method, ≠ discipline | U.Method | docs 1-4 §1.07 | formalized |
| **Systems approach 1.0** | Classical paradigm: a system is a physical object that exists independently of the observer. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.01 | formalized |
| **Systems approach 2.0** | Stakeholder-centered paradigm: the stakeholder's interest defines the system. ≠ model, ≠ description | U.Episteme | docs 1-4 §2.02 | formalized |
| **Systems approach 3.0** | Scale-independent, non-anthropomorphic paradigm: regularities hold across scales, and systems need not resemble humans. ≠ objectivity, ≠ scientific rigor | U.Episteme | docs 1-4 §2.03 | formalized |
| **Integrity** | A system cannot be reduced to the sum of its parts. Removing or changing a part changes the whole in ways you cannot predict. ≠ completeness, ≠ completion | U.Characteristic | docs 1-4 §2.01 | formalized |
| **Nestedness** | Hierarchical organization in which each system is a supersystem for its parts and a subsystem of a larger system. ≠ hierarchy, ≠ structure | U.Boundary | docs 1-4 §2.01 | formalized |
| **Personal development environment** | Creation system around the creator: space, tools, rituals, and relationships that together support growth. ≠ surroundings, ≠ infrastructure | U.System | docs 1-4 §9.04 | formalized |
| **Self-development** | Change the structure of the self as a system. Transform personality, mastery, or the environment rather than accumulating elements. ≠ self-education, ≠ improving individual skills | U.Process | docs 1-4 §9.06 | formalized |
| **Three streams** | Model of personal life as three interdependent streams: work products, information, and energy. Blocking one stops the others. ≠ life balance, ≠ time management | U.Model | docs 1-4 §9.05 | formalized |
| **Agent** | Acting system that sets or accepts goals, plans and performs actions, and draws on resources. Examples include a person, AI agent, team, or organization. Agency here is an assignment of the agent role to a system, not a separate type. ≠ role, ≠ tool | U.System | DP.D.023 (PACK-digital-platform) | formalized |
| **SoT** | Principle for resolving contradictions: if a pack and its downstream systems disagree, the pack is the source of truth and the downstream systems need updating. Also called Source-of-Truth | U.Episteme | docs 1-3 §2.02 | formalized |
| **FPF** | First Principles Framework, the core of the FPF library. It presents patterns for solving complex problems, extending capabilities, and developing further. In the IWE source chain, it sits above SPF and packs. ≠ principles of one domain (a pack holds those) | U.Episteme | FPF (Readme); Pack → SPF → FPF (pack CLAUDE.md) | formalized |
| **Drift** | Gradual divergence between the current state of the Machine and the pilot's intentions. The Machine includes the pack, agents, and automation. Drift is inevitable because the context changes faster than the pack. ≠ breakdown | U.Process | docs 1-3 §2.06 | formalized |
| **Intent** | Direction the pilot sets for the Machine: which methods to use, which standards to follow, and which goals to pursue. ≠ drift, which occurs when the intent stays the same but the Machine changes without alignment | U.Episteme | docs 1-3 §2.06 | formalized |
| **Knowledge base** | Repository that archives information without transforming it during work. ≠ IWE, ≠ pack | U.Kind | docs 1-3 §1.07 | formalized |
| **Ontological integrity** | A pack has one definition and one location for each concept. It explicitly qualifies homonyms, resolves contradictions through SoT, traces every concept to FPF, and identifies and removes duplicates. ≠ completeness | U.State | docs 1-3 §3.04 | formalized |
| **Attestor** | Role that calculates the stage automatically. It computes the pilot's behavioral characteristics from events such as commits, completed tasks, logged time, and pack updates, without interpreting them. ≠ Diagnostician | U.RoleAssignment | DP.ROLE.041 (PACK-digital-platform); docs 1-3 §2.05 | formalized |
| **Pack as a note repository** | Store educational notes in a pack repository, organize them in directories, and link them to methods, formalizations, and the SoTA section. ≠ archive of notes in applications | U.Method | docs 1-2 §3.07 | formalized |
| **Signs of friction** | Frustration, irritation, and fatigue signal a gap between the current and expected states of a system. They are the emotional form of dissatisfactions. ≠ problem | U.Episteme | docs 1-4 §2.06 | formalized |
| **Dissatisfaction-to-intention cycle** | Motivational subsystem of thinking mastery. Seven phases run from recording the current state and comparing it with the desired state to checking action. ≠ emotional reaction | U.Method | PD.FORM.052 | formalized |
| **Life cycle** | System evolution over time, as a sequence of states from emergence to disappearance. Life cycle 1.0 is a waterfall of linear phases. Life cycle 2.0 is a spiral of feedback cycles. ≠ project plan | U.Process | docs 1-4 §2.07 | formalized |
| **Transformation** | Change the structure of the self as a system: a new program, new roles, boundaries, and flows. A qualitative leap rather than quantitative growth. ≠ improvement | U.Process | docs 1-4 §9.06 | formalized |
| **Self as a system** | View a person as a system with subsystems. Each level has its own function, boundary, and connections to other levels. ≠ personality | U.System | docs 1-4 §6.06 | formalized |
| **Four types of descriptions** | Classify system descriptions by question: functional (what it does), modular (what it consists of), spatial (where it is), and cost (how much it costs). ≠ four kinds of systems | U.Kind | docs 1-4 §8.03 | formalized |
| **Policy versus resource** | Distinguish two constraints. A policy constraint comes from rules, procedures, or beliefs. A resource constraint comes from a shortage of time, people, or money. ≠ "not enough resources" as the default explanation | U.Episteme | docs 1-4 §10.05 | formalized |
| **Conflict resolution** | Theory of Constraints method: uncover a shared hidden assumption to find a solution that satisfies both sides without compromise. ≠ compromise | U.Method | docs 1-4 §10.06 | formalized |
| **Agent model** | Formalization of an agent. Functional decomposition uses two axes: biological versus exobody, and hardware versus mental functions. Modular decomposition separates the biological body and the exobody. ≠ role | U.Episteme | PD.FORM.018 | formalized |
| **Creator Growth Map** | Conceptual map that combines the pack's formalizations to show how a creator grows. It includes a 3×2 matrix, a foundation, and a horizon. ≠ development plan | U.Episteme | PD.FORM.091 | formalized |
| **Support states** | Five states of bodily support: standing, balancing, falling, braking, and landing. Each has background reactions. ≠ posture | U.Kind | PD.FORM.034 | formalized |
---

## 3. Relationships between kinds

| Subject | Relationship | Object | Example |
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
Creator (PD.ARCH.001) — object being described
├── Characteristics (CHR) — stable attributes
│   ├── Agency
│   ├── Personal scope
│   └── Composure
├── States (STATE) — temporary modes
├── Roles (ROLE) — positions in activity
│   ├── Learner (PD.ROLE.001)
│   ├── Intellectual (PD.ROLE.002)
│   ├── Professional (PD.ROLE.003)
│   ├── Researcher (PD.ROLE.004)
│   └── Educator (PD.ROLE.005)
└── Formalizations (FORM) — structures for description
    ├── Development programs (PD.FORM.001)
    ├── Development tracks (PD.FORM.002)
    ├── Learner stages (PD.FORM.003)
    └── Cognitive layers (PD.FORM.004)
```

---

## 5. Cross-pack relationships

| Concept in this pack | Related pack | Concept in the related pack |
|--------------------|---------------|-------------|
| Indicator (input or derived) | DP (Digital Platform) | DP.D.004, DP.D.005 — platform indicators |
| Creator characteristic | DP (Digital Platform) | DP.CONCEPT.001 — indicators synchronize the digital twin |
| Role in activity | ECO (Ecosystem) | ECO.* — roles in the ecosystem context |
| Development path | ECO (Ecosystem) | Path through ecosystem components |

---

_Ontology based on SPF.SPEC.002. Pack ID: PD_

> On 16 December 2026, the pack author adopted two streams with energy as a resource in place of the three-stream model and renamed PD.METHOD.023 to Weekly Identification and Removal of a Stream Bottleneck. The author reclassified "Readiness for complexity" as a description (U.Episteme, forming), deprecated "Learner lifestyle," "Learner culture audit," "Readiness for methods," and "Culture audit," and aligned "Six outcomes of the LR program" with "Hygiene minimum" (description, PD.FORM.001 §3).

> On 16 December 2026, the pack added "Four grounds for action," a distinction from the withdrawn PD.METHOD.066. Do not release it in the Method Library until someone checks it against the recording of the talk. The entry retains the former method's wording, gives the full phrase "wherever I end up is where I end up," and marks the contrast with motivation as a paraphrase.

