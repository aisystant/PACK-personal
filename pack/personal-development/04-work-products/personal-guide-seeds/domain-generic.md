---
created: 2026-04-22
domain: Generic
id: PD.WP.019.domain-generic
related:
  combined_with:
  - PD.WP.019.stage-2
  - PD.WP.019.stage-3
  - PD.WP.019.stage-4
  uses:
  - PD.CAT.003
  - PD.FORM.087
status: draft
summary: Generic domain insert — a fallback when projects and the Persona do not establish
  a clear professional context. It uses universal examples and neutral language.
type: work-product-seed
valid_from: 2026-04-22
---

# Domain insert: generic (universal)

> Use this insert when current projects and the Persona do not clearly indicate the Knowledge Worker domain during bootstrap, when there is not enough information about the learner's professional work, or when the learner has a broad profile. `cp.knw` can inform the choice, but it does not replace project context.

> Skill rule: if you are unsure which domain applies, use generic. In the first conversation with Claude Code, the practitioner clarifies their professional context. The skill then rewrites the core files for a better fit, using either the Knowledge Worker insert or a future domain insert.

---

## Types of work that the methods fit into

| Method | How it fits in the generic case |
|-------|--------------------------------------|
| **METHOD.001** (Time Accounting) | Use the “My Work” project for your main professional activity, whatever it is. Use “Personal Projects” for anything that is neither work nor leisure. “Leisure” is the third layer (see METHOD.006). |
| **METHOD.003** (Systematic Slow Reading) | Focus on one textbook, guide, or book in your field. Use two screens: one to read and one to take notes. Unlike casual reading, you do this at your workspace and take notes rather than reading just out of interest. |
| **METHOD.004** (Thinking in Writing) | Keep a “My Drafts” table and prepare drafts for a community or a personal blog. The genre does not matter. What matters is writing regularly and revising your drafts. |
| **METHOD.005** (Thinking by Speaking) | Use community discussions, meetings with colleagues or clients, or conversations where you explain something to family members. Prepare the concepts you plan to use in advance. |
| **METHOD.006** (Leisure Organization (echeloned leisure)) | Keep a “My Practices” table, follow the seven principles in METHOD.006, and maintain a calendar of leisure activities and a sleep schedule. |
| **METHOD.007** (Environment Formation (conscious shaping of one's social surroundings)) | Your environment includes people (family, colleagues, communities), information streams (feeds, subscriptions, channels), and the physical spaces where you work and live. |
| **METHOD.008** (Strategizing) | Apply strategizing sessions to similar work projects and to personal goals. The six stages provide a universal framework that does not depend on the domain. |
| **METHOD.009** (Planning) | Keep a weekly time budget, a WeekPlan, and a DayPlan. Use any tool, such as Google Calendar, Todoist, or a paper notebook. What matters is planning regularly. |

---

## Examples by stage (universal)

### Stage 2 (Practitioner)

- Rhythm: 3–5 pomodoros per week in the “Learning” project.
- A common bottleneck is `cp.rhy` or `cp.skl`: daily life eats into self-development time, and any outside demand disrupts the rhythm.
- First breakthrough: METHOD.001 shows that “study whenever there is time” results in 0 hours of study per week. “Schedule three 25-minute slots at specific times” results in 1.5 hours. The difference is setting specific times.
- First draft for METHOD.004: write 1–2 paragraphs on “what I am most dissatisfied with right now and what I am trying to do about it.”

### Stage 3 (Systematic)

- Daily practice is part of the routine. The rhythm does not depend on mood.
- First iteration of METHOD.007: the “My Environment” table usually highlights channels that are hard to reconsider, such as family chats, news feeds, and old groups. Rethinking these channels often prompts the first shift toward engaging with the wider world.
- Community publishing: prepare one draft each week for one community. Look for growth in readership or feedback.

### Stage 4 (Disciplined)

- Three active projects on your development trajectory. In the generic case, they often look like this:
  1. **Professional:** a project in your current role with a visible result in three to six months.
  2. **Role development:** learn a new methodology, a new profession, or an adjacent domain.
  3. **Community/contribution:** give talks, publish, mentor, or take part in initiatives.
- Community: methodology clubs, professional groups, or any lasting group of like-minded people with a shared purpose.
- Shift outward: from “I do my job” to “I help work on something bigger than myself.”

---

## How to explain each phase

| Phase of the arc | Universal explanation |
|-----------|--------------------------|
| “I am a system” | “You usually think about yourself in terms of mood, workload, and energy level. These are all states of one system that you can manage. But you cannot manage what you do not observe. Start by using a tracker and paying attention to your sleep and scheduled slots.” |
| “My environment shapes me” | “When people get stuck in their development, the problem is often not the person but an environment that reinforces the same patterns. The people you talk to every day, the channels you read, and the space you work in are part of your system. They are not just the backdrop.” |
| “The world is a system, and I act within it” | “Instead of just letting things happen to you, you start shaping what happens. Your actions do more than respond to circumstances: they help shape the world you will live in tomorrow. That is not a lofty slogan. It is a practical way to approach your work.” |

---

## Common memes in the generic case

- *“Self-development is for people who have time”* — this reverses cause and effect. Time becomes available once you establish a rhythm, not before.
- *“I need to get work under control before I can work on myself”* — this puts self-development off indefinitely. The way forward is to apply METHOD.001 to the work you already do. Start with a “My Work” project in your tracker.
- *“I already know a lot. I have nothing left to learn”* — stage 1 is complete, but stage 2 has not started. METHOD.008 (the Dissatisfaction List) usually provides a reality check. Listing 10 or more dissatisfactions quickly shows what you need to learn.
- *“These methods are only for IT people / young people / gurus / someone else”* — this stops you from getting started. The methods are about paying regular attention to yourself, regardless of your domain.

---

## How the skill adds the insert to the profile

When it assembles `profile.md`, the skill adds this section:

```markdown
## Work context

Use the universal framework for now. Clarify your main domain in your first
conversation with Claude Code:

- Main work: {domain.work_type} (fill this in when you are ready).
- Main development focus: {domain.focus_area} (what you want to learn or improve).

Fit the Self-Development Methods into the work you already do, whatever it is.
Describe your actual work context in the Claude Code chat. The skill then
rewrites the guide's core files to fit that context.
```

---

## When to switch from generic

- If the practitioner describes their work as “development, analytics, architecture, product management, or consulting in IT” → switch to `domain-knowledge-worker.md`.
- If the practitioner describes their work as “management,” “entrepreneurship,” or “methodology” without an IT context → keep generic for now. A specialized domain insert is planned.
- If the practitioner does not answer the domain question and asks to use generic → keep generic. It is a valid choice.

