---
audience: only-self
level: 1A
realizes: PD.METHOD.018
review_cycle: quarter
scope: lifework
template: lifework-ironman
uses: PD.FORM.090
---

# Iron Human Charter — Template

> **Scope level:** 1. The charter covers the pair of a person and their AI environment (the Iron Human). The `level: 1A` field stores the label for this template.
> **Audience:** Only me. I am the reader in 1–3 years.
> **Review cycle:** Quarterly. The AI environment changes faster than the other things the charters cover.
> **Prerequisite:** The Personal Charter (level 1) has been in use for at least 6 months ([PD.FORM.090 §6.1](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).
> **Readiness to draft:** I have an AI environment and have worked with it regularly for at least 6 months. Occasional AI use does not count.

> **⚠️ This template reflects a single author's setup.** The sections reflect one way of working with an AI environment. A creator with a different setup (one browser-based Assistant, a corporate environment, or local models) may need different sections. See the [template README](README.md).

---

## Boundary with the Personal Charter at scope level 1

| Topic | Personal Charter (person) | Iron Human Charter (pair) |
|---------|--------------------------|----------------------------|
| What it covers | Me: my body, time, resources, methods, memes, and rhythm | Me and my AI environment: Assistants, models, the environment's knowledge and memory, tools, rules, and resources |
| Resources | Sleep, time, attention, personal funds | Spending on models and services, usage limits, computing resources, and the environment's context |
| Methods | Methods I apply to myself | How I divide work between me and the environment, what rules the Assistants follow, and how I check their results |
| Overload signals | Physical and emotional signals | System signals: usage limits, spending, a backlog of unprocessed inputs, and missed or disrupted routines |

To choose the right document, ask: Would this item change if I switched off the AI environment? If yes, it belongs in the Iron Human Charter. Otherwise, it belongs in the Personal Charter.

## Frontmatter (required)

```yaml
---
type: ironman-charter
level: 1A
status: draft | active
version: 0.1
created: YYYY-MM-DD
updated: YYYY-MM-DD
author: <name>
audience: ["me in 1 year", "me in 3 years"]
scope: lifework
review_cycle: quarter
---
```

## Document structure

### 0. What this is and why it exists

In a few lines, describe how I work with my AI environment and explain why that needs a separate charter.

### I. What makes up the pair

Draw on at least 3 months of actual practice:
- Which Assistants (agents) work with me, and what is each one responsible for?
- Which models do they use, and what rule determines which model to use for a task?
- Where do the environment's knowledge and memory live (knowledge bases, repositories, notes)?
- Which machines and applications does the environment run on?

### II. Division of work

- What do I decide on my own (goals, whether to accept changes, who is accountable for the result)?
- What do I delegate entirely to the environment, and what do I check afterward?
- Who checks the Assistants' results, and against what criteria?
- Exoskeleton test: Can I explain the decision without saying, "The AI suggested it"?

### III. Routines for working together

- Which routines do the environment and I carry out together (opening and closing the day, week, and work session)?
- What rules does the environment follow before work begins (agreeing on the task, running checks)?

### IV. Resource invariants for the pair

- How much do I spend on the AI environment each month, and what is my spending cap?
- What do I **not do** with the environment? List 5–10 explicit limits: data I do not share, vendors I do not depend on, and actions the environment does not take without me.
- Which system signals tell me the pair is no longer operating within these limits, and what do I do then?
- In what order do I cut costs when the AI budget is tight? Test this example against my own setup:
  1. Switch to a cheaper model for tasks with a known method.
  2. Use one peer partner instead of several in discussions and checks.
  3. Move background tasks to local models.
  4. Cut work that involves a person last.
- Example warning signs (set my own thresholds): By the 20th of the month, I have spent more than two-thirds of the monthly cap; the main Assistant hits its usage limit two days in a row.
- How do I change the cap? For example, I can raise it only at the month-end review, and I must explain what result the increase will deliver.

### V. Memes of the pair

- What 3–7 beliefs guide how I work with AI?
- Which beliefs about the pair have I replaced (for example, "AI is someone else's product" → "My AI environment extends my thinking"; see distinction D.190 in [01B-distinctions](../../01-domain-contract/01B-distinctions.md))?

### VI. Characteristics of the pair

- Which characteristics tell me the pair is developing? Look at the productivity of the pair, not just my own.
- Which indicators do I use to measure those characteristics? A person's productivity and an Iron Human's productivity require different measures ([PD.FORM.090 §3](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).

### VII. What changes at each review

Keep a short review log: what I added to the pair, what I removed, and why.

---

## Readiness checklist (phase 5 of PD.METHOD.018)

- [ ] The charter reflects at least 6 months of actual practice, not aspirations.
- [ ] Sections I–IV give specifics (Assistant names, amounts, and rules), not generalities.
- [ ] §IV states at least 5 explicit limits and a spending cap for the environment.
- [ ] Every item passes the test "Would it change if I switched off the AI environment?" If not, it belongs in the Personal Charter.
- [ ] I have tested the charter against at least 5 actual decisions about the environment from the past 6 months. None conflict with the charter, or I have revised the decisions that did.
- [ ] I have set the next review date, one quarter from now.

---

## Antipatterns when filling in the template

- **A tool list instead of a description of the pair.** A list of subscriptions without rules or a division of work is a tool catalog. The charter describes who does what and how the person and the environment work together.
- **Passenger instead of pilot.** If §II does not say what I decide on my own, the environment leads and I follow ([PD.FORM.090 §6](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md): see myself as the pilot of the pair, not a passenger).
- **Duplicating the Personal Charter.** Including sleep, the body, or my personal rhythm mixes up what the two charters cover at scope level 1.
- **No budget.** If the charter does not state current spending and a cap, it does not help keep the pair working when money for AI runs short.

