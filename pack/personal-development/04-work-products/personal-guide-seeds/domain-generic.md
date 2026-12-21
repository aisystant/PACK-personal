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
summary: 'Generic domain insert: a fallback when projects and the Persona do not provide
  a clear professional context. It uses universal examples and neutral language.'
type: work-product-seed
valid_from: 2026-04-22
---

# Domain insert: generic (universal)

> Use this insert when the current projects and the Persona do not clearly indicate a Knowledge Worker profile during bootstrap, when there is not enough information about the learner's professional work, or when the learner has a broad profile. `cp.knw` can support the choice, but it does not replace the project context.

> Skill rule: if you are unsure which domain fits, use generic. In the first conversation with Claude Code, the pilot clarifies their professional context. Claude Code then rewrites the core files for a more specific domain, using either the Knowledge Worker insert or a future domain template.

---

## Types of work the Methods fit into

| Method | Where it fits in the generic case |
|-------|--------------------------------------|
| **METHOD.001** (Time Tracking) | The "My Work" project covers your main professional activity, whatever it is. The "Personal Projects" project covers anything that is neither work nor leisure. The "Leisure" project is the third layer and connects to METHOD.006. |
| **METHOD.003** (Slow Reading) | Focus on one textbook, guide, or book in your field. Use two screens: one for reading and one for notes. Unlike casual reading, you read at your workspace and take notes rather than reading just out of interest. |
| **METHOD.004** (Writing) | Keep a "My Drafts" table and prepare pieces for a community or a personal blog. The genre does not matter. What matters is writing regularly and revising drafts in iterations. |
| **METHOD.005** (Verbalization) | Use it in community discussions, meetings with colleagues or clients, and conversations where you explain something to family members. Prepare the concepts you plan to use in advance. |
| **METHOD.006** (Leisure) | Use a "My Practices" table, the seven principles (METHOD.006), a calendar of leisure activities, and a sleep schedule. |
| **METHOD.007** (Environment) | Your Environment includes people (family, colleagues, communities), information streams (feeds, subscriptions, channels), and the physical places where you work and live. |
| **METHOD.008** (Strategizing) | Use Strategizing sessions for related work projects and personal goals. The six stages provide a framework that works in any Domain. |
| **METHOD.009** (Planning) | Keep a weekly time budget, a weekly plan, and a daily plan. Use any tool: Google Calendar, Todoist, or a paper notebook. What matters is planning regularly. |

---

## Examples by Mastery stage (universal)

### Stage 2 (Practitioner)

- Rhythm: 3–5 Pomodoro sessions per week in the "Learning" project.
- A common Constraint is `cp.rhy` or `cp.skl`: everyday demands eat into development time, and any extra demand disrupts the rhythm.
- First breakthrough: METHOD.001 shows that trying to "study whenever there is time" yields zero hours of study per week. Scheduling "3 slots × 25 minutes at specific times" yields 1.5 hours. The difference is setting specific times.
- First Seed for METHOD.004: write 1–2 paragraphs on "what I am most dissatisfied with right now and what I am trying to do about it."

### Stage 3 (Systematic)

- Daily Practice is part of the routine. The rhythm does not depend on your mood.
- First iteration of METHOD.007: the "My Environment" table usually reveals channels people are reluctant to reconsider, such as family chats, news feeds, and groups they joined long ago. Revisiting these channels often prompts the first outward shift.
- Community publishing: prepare one Seed per week for a single community. Look for a growing audience or more feedback.

### Stage 4 (Disciplined)

- Keep three active projects in your personal Development Trajectory. In the generic case, they often cover:
  1. **Professional work:** a project in your current Role with a visible result within three to six months.
  2. **Role development:** learn a new area, such as methodology, a new profession, or a related Domain.
  3. **Community and contribution:** give talks, publish, mentor, or take part in initiatives.
- Community: methodology clubs, groups in your field, or any group of like-minded people who meet regularly around a shared purpose.
- Outward shift: from "I do my job" to "I contribute to something bigger than myself."

---

## How to explain each Phase

| Phase of the arc | Universal explanation |
|-----------|--------------------------|
| "I am a System" | "You usually think about yourself in terms of mood, how busy you are, or how much energy you have. These are all states of one System you can manage. But first you need to observe yourself as a System: use a tracker and pay attention to your sleep and time slots. Otherwise, you have nothing to work with." |
| "My Environment affects me" | "When your development stalls, the problem is usually not you. It is the Environment that keeps you in the same patterns. The people you talk to every day, the channels you read, and the space where you work are parts of your System, not just background." |
| "The world is a System, and I act within it" | "You stop being someone things happen to and start doing things that shape the world. Your actions do more than respond to circumstances: they help shape what the world looks like tomorrow. This is not a grand claim. It is a practical mindset." |

---

## Common beliefs in the generic case

- *"Self-development is for people who have time"* — this reverses cause and effect. You make time by establishing a rhythm, not the other way around.
- *"I need to sort out work first, then I can work on myself"* — this puts development off indefinitely. Start with the work you already do: apply METHOD.001 to the "My Work" project in your tracker.
- *"I already know a lot. I have nothing left to learn"* — you have completed Stage 1 but have not started Stage 2. The Dissatisfaction list in METHOD.008 usually brings you back down to earth. Listing 10 or more Dissatisfactions quickly shows you what you still need to learn.
- *"These Methods are for IT people, young people, gurus, or someone else"* — this stops you from starting. The Methods help you pay regular attention to your own development, regardless of your Domain.

---

## How the Skill adds the insert to the Profile

When the Skill assembles `profile.md`, it adds this section:

```markdown
## Work Context

We will clarify your main Domain in your first conversation with Claude Code.
For now, use this general framework:

- Main work: {domain.work_type} (fill this in when you are ready).
- Main development focus: {domain.focus_area} (what you want to learn
  or improve).

Fit the self-development Methods into the work you already do, whatever
it is. Tell Claude Code what your work actually involves, and it will
rewrite the guide's core files to fit that context.
```

---

## When to switch away from generic

- The pilot describes their work as "software development, analytics, architecture, product management, or IT consulting" → switch to `domain-knowledge-worker.md`.
- The pilot describes their work as "management," "entrepreneurship," or "methodology" outside IT → stay with generic for now. A specialized domain template is planned.
- The pilot does not answer the Domain question and asks to use generic → stay with generic. This is a valid choice.

