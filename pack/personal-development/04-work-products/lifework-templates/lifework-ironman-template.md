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

> **Activity scale:** 1. The charter covers the pair: a person and their AI environment (an Iron Human). The `level: 1A` field stores the label for this template.
> **Audience:** Only me, 1–3 years from now.
> **Review cycle:** Quarterly. The AI environment changes faster than the other things the charters describe.
> **Prerequisite:** The Personal Charter (scale 1) has been in use for at least 6 months ([PD.FORM.090 §6.1](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).
> **Readiness criterion:** I have an AI environment that I have worked with regularly for at least 6 months. Occasional use of AI does not count.

> **⚠️ Adapt the sections to your AI environment.** A single browser-based Assistant, a corporate environment, and a setup with local models may call for different sections. See the [templates README](README.md).

---

## How this differs from the Personal Charter at scale 1

| Topic | Personal Charter (person) | Iron Human Charter (pair) |
|---------|--------------------------|----------------------------|
| What it covers | Me: my body, time, resources, methods, memes, and rhythm | Me and my AI environment: Assistants, models, the environment's knowledge and memory, tools, rules, and resources |
| Resources | Sleep, time, attention, and personal funds | Spending on models and services, usage limits, computing resources, and the environment's context |
| Methods | Methods I apply to myself | How I divide work between myself and the environment, what rules my Assistants follow, and how I check their results |
| Overload signals | Physical and emotional signals | System signals: usage limits, spending, a backlog of unprocessed items, and disruptions to the environment's routines |

To choose the right document, ask: Would this item change if I turned off the AI environment? If yes, it belongs in the Iron Human Charter. If not, it belongs in the Personal Charter.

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

### 0. What this charter covers and why

In a few lines, describe how I work with my AI environment and why that arrangement needs a charter separate from the Personal Charter.

### I. What makes up the pair

Use examples from at least the last 3 months of actual practice:
- Which Assistants (agents) work with me, and what does each one handle?
- Which models do they use, and what rule determines the model for each task?
- Where does the environment keep its knowledge and memory (knowledge bases, repositories, notes)?
- Which machines and applications run the environment?

### II. Division of work

- What do I decide or handle myself (setting goals, accepting changes, taking responsibility for results)?
- What do I delegate entirely to the environment, and what do I delegate subject to review?
- Who checks the Assistants' results, and against what criteria?
- Exoskeleton test: Can I explain the decision without saying, “AI suggested it”?

### III. Routines for working together

- What routines do I follow with the environment (opening and closing the day, the week, or a work session)?
- What rules does the environment follow before it starts work (confirming the task, running checks)?

### IV. Resource limits for the pair

- How much do I spend on the AI environment each month, and what cap do I set?
- What do I **not do** with the environment? List 5–10 explicit boundaries: data I do not share, vendors I do not depend on, and actions the environment does not take without me.
- What system signals show that the pair is exceeding these limits or crossing these boundaries, and how do I respond?
- In what order do I cut spending when the AI budget falls short? Test this example against my own setup:
  1. Switch to a cheaper model for tasks with a known solution method.
  2. Use one peer partner instead of several for discussions and checks.
  3. Move background tasks to local models.
  4. Cut work that the environment does with me only as a last resort.
- Example warning signs (set my own thresholds): Spending exceeds two-thirds of the monthly cap by the 20th, or the main Assistant hits its usage limit two days in a row.
- How do I change the cap? For example, I can raise it only at the month-end review, and I must explain what result the increase will deliver.

### V. Memes for working as a pair

- List 3–7 beliefs that guide how I work with AI.
- Which beliefs about the pair have I replaced? For example, “AI is someone else's product” → “My AI environment is an extension of my thinking.” See distinction D.190 in [01B-distinctions](../../01-domain-contract/01B-distinctions.md).

### VI. Characteristics of the pair

- Which characteristics show that the pair is developing? Consider the productivity of the pair, not just my own.
- Which indicators do I use to measure these characteristics? Human productivity and Iron Human productivity require different measures ([PD.FORM.090 §3](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).

### VII. What changes at each review

Keep a short review log: What did I add to the pair, what did I remove, and why?

---

## Readiness checklist (phase 5 of PD.METHOD.018)

- [ ] The charter draws on at least 6 months of actual practice, not on what I hope to do.
- [ ] Sections I–IV give specifics: Assistant names, amounts, and rules.
- [ ] §IV lists at least 5 explicit boundaries and sets a spending cap for the environment.
- [ ] Every item passes the test: “Would it change if I turned off the AI environment?” If not, it belongs in the Personal Charter.
- [ ] I have tested the charter against at least 5 actual decisions about the environment from the past 6 months. None conflicts with the charter, or I have revised the conflicting decisions.
- [ ] I have set the next review date for one quarter from now.

---

## Common mistakes when filling out the charter

- **Listing tools instead of describing the pair.** A list of subscriptions without rules or a division of work is a tool catalog. The charter describes who does what and how the pair works together.
- **Being a passenger instead of a pilot.** If §II does not state what I decide myself, the environment leads and I follow. See [PD.FORM.090 §6](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md) on seeing myself as the pilot of the pair, not a passenger.
- **Duplicating the Personal Charter.** Including sleep, my body, or my personal rhythm in this document mixes up the two subjects at scale 1.
- **Leaving out the budget.** Without a spending amount and a cap, the charter does not protect the pair from having to stop when the AI budget runs out.

