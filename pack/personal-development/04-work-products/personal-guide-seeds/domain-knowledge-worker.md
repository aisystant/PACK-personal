---
created: 2026-04-22
domain: Knowledge Worker
id: PD.WP.019.domain-kw
related:
  combined_with:
  - PD.WP.019.stage-2
  - PD.WP.019.stage-3
  - PD.WP.019.stage-4
  uses:
  - PD.CAT.003
  - PD.FORM.087
status: draft
summary: 'Domain insert for the Knowledge Worker: developer, analyst, architect, or
  practicing consultant — typical work, examples, and language'
type: work-product-seed
valid_from: 2026-04-22
---

# Domain insert: Knowledge Worker

> This insert applies to learners whose main work is producing and processing knowledge through text, code, models, and decisions: developers, data analysts, architects, systems analysts, practicing consultants, and product engineers.

---

## Types of work that incorporate the methods

| Method | How knowledge workers apply it |
|-------|----------------------------------------|
| **METHOD.001** (Time Accounting) | Use the “My Work” project in the tracker for work tasks: tickets, pull requests, reviews, documentation, and reading specs. Use the “Personal Projects” project for side projects, experiments, and learning. |
| **METHOD.003** (Systematic Slow Reading) | Build it into the work itself: read RFCs, specifications, other people's code and libraries, and articles on the state of the art. Use two screens: read on one and take work notes in the project repository on the other. |
| **METHOD.004** (Thinking in Writing) | Write design docs, ADRs, PR descriptions, technical posts, and notes in the team wiki. Keep Vanishing Notes as code comments or notes in an inbox folder. Share drafts with the team or the professional community. |
| **METHOD.005** (Thinking by Speaking) | Use it in code and design reviews, pair programming, architecture discussions, customer meetings, and Scrum events. Identify concepts as you work through the customer's domain terminology. |
| **METHOD.006** (Leisure Organization (echeloned leisure)) | Treat this as a separate task: knowledge workers often use the same device, such as a laptop, for work and leisure. Physically separate the spaces for work and leisure. |
| **METHOD.007** (Environment Formation (conscious shaping of one's social surroundings)) | Your environment includes your team, tools, and information channels such as Slack, RSS feeds, and subscriptions. Reviewing channels and chats is usually the first visible shift toward shaping your surroundings. |
| **METHOD.008** (Strategizing) | Choose a direction for your development trajectory: go deeper into your current stack, broaden into a new domain, or move into an architect or tech lead role. Ground your strategizing sessions in actual work projects. |
| **METHOD.009** (Planning) | Integrate it with your work calendar and team planning, including sprints and quarterly goals. Keep “my work” distinct from “team tasks.” |

---

## Examples by stage

### Stage 2 (Practitioner) — typical pattern

- Rhythm: 3–5 pomodoros per week in the “Learning” project, usually to read one book or specification.
- The Constraint is often `cp.rhy` or `cp.skl`: the workload eats into self-development time. “I am in the middle of a sprint. I do not have time for courses.”
- First breakthrough: METHOD.001 shows that the actual workload is not 60 hours per week. It is 40 hours of work plus 10 hours of task switching. You can reclaim those 10 hours each week.
- First draft for METHOD.004: write a one- or two-paragraph post in a work chat or personal blog: “How component X works, based on what I found when I looked into it.”

### Stage 3 (Systematic) — typical pattern

- Set aside 60–90 minutes every morning before the workday starts. Pair METHOD.003 with METHOD.004.
- During the workday, use pomodoros for tasks that require focus, not for meetings.
- First iteration of METHOD.007: the “My Environment” table usually includes two or three work chats that are “all noise, no signal,” one or two outdated RSS feeds, and one toxic feedback channel. The chats are usually the first to go.
- Publish to your community: start with internal team posts, such as retrospectives or technical write-ups, then publish externally on Medium, Habr, or Substack.

### Stage 4 (Disciplined) — typical pattern

- The three active projects on the development trajectory often look like this:
  1. **Work:** a major team initiative, such as an architecture migration or product launch.
  2. **Learning:** mastering a new stack or domain, such as LLM infrastructure, systems thinking, or DDD.
  3. **Community:** giving a talk at a meetup or conference, writing a series of posts, or contributing to an open-source project.
- Community: professional channels such as DDD, SRE, and ML guilds, as well as channels about methods, such as systems thinking.
- The outward shift in domain terms: from “I implement a feature” to “I help evolve the system: the code, the team, and the product.”
- Degree 3 in METHOD.005 shows up in architecture reviews: the learner distinguishes types (object / relation / event / invariant) and spots where task descriptions substitute one concept for another.

---

## How to explain each phase

| Phase of the arc | How to explain it to a knowledge worker |
|-----------|--------------------------------|
| “I am a system” | “You already design systems in code. Start by recognizing that you are a system too, with resources, a state, and operating modes. A system without monitoring can fail in production. Likewise, if you do not track your time and sleep, you are guessing about how you operate.” |
| “My environment affects me” | “You are used to thinking that the quality of your work depends on you alone. But your inputs include what comes through your channels, other people's code and libraries, and your team's decisions. Change your feed — change your output.” |
| “The world is a system, and I act within it” | “You move from completing tasks to helping shape how the product or domain evolves. Your decisions in code make ontological claims about the world, and those claims can live on for years.” |

---

## Common memes in the domain

- *“I already learn by reading RFCs and specs”* — confuses reading to complete a current task with slow reading of a textbook on methods. METHOD.003 is about the latter.
- *“Writing about technical topics just duplicates Wikipedia”* — blocks METHOD.004. Get past it by drafting a piece on “how I solved this particular problem.” The value is in how you got there, not in the information itself.
- *“I have no time for the community”* — often masks another meme: “I am not an expert, so I have nothing to share.” Degree 2 in METHOD.005 shows that the value is in the discussion, not in being an expert.
- *“Our stack will die soon, so why invest in it?”* — substitutes switching technologies for deepening your domain understanding. Stage 4 shows that developing in the professional role means deepening your understanding of the domain, not just learning the stack.

---

## How the skill adds this to the profile

When assembling `profile.md`, the skill adds this section:

```markdown
## Work context

You are a knowledge worker. Your domain: {domain.work_type} (for example, back-end development in Go,
data analysis in fintech, or product architecture in SaaS).

Self-Development Methods fit into the work you already do:
- METHOD.003 — reading specs and source code.
- METHOD.004 — writing design docs, ADRs, and PR descriptions.
- METHOD.005 — reviewing code and discussing architecture.

These methods do not add to your workload. They change how you do
the work you already do.
```

The skill then uses examples from “Types of work that incorporate the methods” that fit the learner's current stage.

