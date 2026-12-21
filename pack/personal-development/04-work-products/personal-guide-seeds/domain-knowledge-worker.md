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
summary: 'Domain insert for Knowledge Workers such as developers, analysts, architects,
  and practicing consultants: typical work, examples, and language'
type: work-product-seed
valid_from: 2026-04-22
---

# Domain Insert: Knowledge Worker

> This insert applies to learners whose main work is to create and process knowledge through text, code, models, and decisions. Examples include developers, data analysts, architects, systems analysts, practicing consultants, and product engineers.

---

## Types of work that incorporate the methods

| Method | How Knowledge Workers apply it |
|-------|----------------------------------------|
| **METHOD.001** (time tracking) | Use the “My Work” project in the tracker for work tasks: tickets, pull requests, reviews, documentation, and reading specs. Use the “Personal Projects” project for side projects, experiments, and learning. |
| **METHOD.003** (slow reading) | Apply it directly at work when reading RFCs, specifications, other people's code and libraries, and articles on state-of-the-art work in the field. Use two screens: read on one and take work notes in the project repository on the other. |
| **METHOD.004** (writing) | Use design docs, ADRs, pull request descriptions, technical posts, and team wiki notes. Use code comments and notes in an inbox folder for temporary notes. Share Seeds with the team or the professional community. |
| **METHOD.005** (verbalization) | Use code and design reviews, pair programming, architecture discussions, client meetings, and Scrum events. Identify concepts when working through the client's domain terminology. |
| **METHOD.006** (leisure) | Treat this as a separate task. Knowledge Workers often use the same device for work and leisure, such as a laptop. Work and leisure must take place in separate physical spaces. |
| **METHOD.007** (Environment) | The Environment consists of the team, tools, and information channels such as Slack, RSS feeds, and subscriptions. Reviewing channels and chats is usually the first visible step toward engaging with the world outside one's own work. |
| **METHOD.008** (Strategizing) | Choose a personal Trajectory: go deeper into the current stack, branch out into a new Domain, or move into an architect or tech lead role. Base Strategizing sessions on actual work projects. |
| **METHOD.009** (planning) | Integrate personal planning with the work calendar and team planning, including Sprints and quarterly goals. Keep “my work” distinct from “team tasks.” |

---

## Examples by Mastery stage

### Stage 2 (Practitioner) — typical pattern

- Rhythm: 3–5 Pomodoro sessions a week in the “Learning” project, usually to read one book or specification.
- The bottleneck is often `cp.rhy` or `cp.skl`: work crowds out self-development. “I have a Sprint to finish. There is no time for courses.”
- First breakthrough: METHOD.001 shows that the workload is not 60 hours a week. It is 40 hours of work plus 10 hours of context switching. Those 10 hours a week are recoverable.
- First Seed for METHOD.004: write one or two paragraphs for a work chat or personal blog on “how component X works, based on what I found when I looked into it.”

### Stage 3 (Systematic) — typical pattern

- Set aside 60–90 minutes every morning before the workday starts. Use METHOD.003 and METHOD.004 together.
- During the workday, use Pomodoro sessions for focused tasks, not meetings.
- First Iteration of METHOD.007: the “My Environment” table usually lists two or three work chats with more noise than signal, one or two outdated RSS feeds, and one toxic feedback channel. The chats are usually the first to go.
- Share posts with the team first, for example in a retrospective or a technical knowledge-sharing session. Then publish externally on Medium, Habr, or Substack.

### Stage 4 (Disciplined) — typical pattern

- The Trajectory often includes three active projects:
  1. **Work:** a major team initiative, such as an architecture Migration or a product launch.
  2. **Learning:** mastering a new stack or Domain, such as LLM Infrastructure, Systems Thinking, or DDD.
  3. **Community:** a meetup or conference talk, a series of posts, or an open-source contribution.
- Community: professional channels for DDD, SRE, or an ML guild, and channels about methods such as Systems Thinking.
- The outward shift in Domain terms: from “I implement a Feature” to “I help evolve the System: the code, the team, and the product.”
- Level 3 of METHOD.005 shows up in architecture reviews. The learner distinguishes types (object / relationship / event / invariant) and spots when a task description uses one concept in place of another.

---

## Language for each Phase

| Phase of the arc | How to explain it to a Knowledge Worker |
|-----------|--------------------------------|
| “I am a System” | “You already design Systems in code. Start by recognizing that you are a System too, with resources, a state, and operating modes. Running a System in production without Monitoring leaves you flying blind. So does working without tracking your time and sleep.” |
| “My Environment affects me” | “You are used to thinking that the quality of your work is up to you. But your inputs include what comes through your channels, other people's code and libraries, and the team's decisions. Change your feed to change your output.” |
| “The world is a System, and I play an active part in it” | “You go from completing tasks to helping evolve the product or Domain. Your decisions in code are claims about what exists in the world and how those things relate. Those claims can last for years.” |

---

## Common Domain memes

- *“I already learn by reading RFCs and specs”* — confuses reading to complete a current task with slow reading of a textbook on methods. METHOD.003 is about the latter.
- *“Writing about technical topics just duplicates Wikipedia”* — stalls METHOD.004. Start with a Seed about “how I solved my specific problem X.” The value is in how you got there, not in the facts alone.
- *“I do not have time for the community”* — often masks another meme: “I am not an expert, so I have nothing to share.” Level 2 of METHOD.005 shows that the value is in the discussion, not in being an expert.
- *“Our stack will be obsolete soon, so why invest in it?”* — treats switching technologies as a substitute for deepening Domain Understanding. Stage 4 shows that developing as a Professional means understanding the Domain, not just knowing the stack.

---

## How the Skill adds this to the Profile

When building `profile.md`, the Skill adds this section:

```markdown
## Work Context

You are a Knowledge Worker. Your Domain: {domain.work_type} (for example,
backend development in Go, data analysis in fintech, or product architecture in SaaS).

Apply the self-development Methods to work you already do:
- METHOD.003 — reading specs and source code.
- METHOD.004 — writing design docs, ADRs, and pull request descriptions.
- METHOD.005 — taking part in code reviews and architecture discussions.

This does not add to your workload. It changes how you do the work you already do.
```

The Skill then uses examples from the “Types of work” section that fit the learner's current Mastery stage.

