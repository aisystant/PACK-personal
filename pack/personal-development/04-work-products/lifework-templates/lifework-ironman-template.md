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

> **Activity scope:** 1. The charter covers the pair: a person and their AI environment (an Iron Human). The `level: 1A` field stores the label for this template.
> **Audience:** Only me, 1–3 years from now.
> **Review cycle:** Quarterly. The AI environment changes faster than the other subjects in the set of charters.
> **Prerequisite:** The Personal Charter (scope 1) has been in use for at least 6 months ([PD.FORM.090 §6.1](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).
> **Readiness to draft:** The AI environment is already in use. The person has worked with it regularly for at least 6 months, not just used AI occasionally.

> **⚠️ This template reflects one way of working with an AI environment.** If your setup differs—for example, you use one browser-based Assistant, a corporate environment, or local models—you may need different sections. See the [template README](README.md).

---

## How this differs from the Personal Charter at scope 1

| Topic | Personal Charter (person) | Iron Human Charter (pair) |
|---------|--------------------------|----------------------------|
| Subject | Me: my body, time, resources, methods, memes, and rhythm | Me and my AI environment: Assistants, models, the environment's knowledge and memory, tools, rules, and resources |
| Resources | Sleep, time, attention, and personal funds | Spending on models and services, usage limits, compute resources, and the environment's context |
| Methods | Methods I apply to myself | How I divide work between myself and the environment, what rules the Assistants follow, and how I check their results |
| Overload signals | Physical and emotional | System-level: usage limits, spending, a backlog of unprocessed inputs, and breakdowns in the environment's routines |

To choose the right charter, ask: Would this item change if I turned off the AI environment? If yes, it belongs in the Iron Human Charter. If not, it belongs in the Personal Charter.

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

In a few lines, describe how you work with your AI environment and explain why that arrangement belongs in a separate charter.

### I. What makes up the pair

Draw on at least the last 3 months of actual practice:
- Which Assistants (agents) work with me, and what is each responsible for?
- Which models do they use, and what rule determines which model to use for a task?
- Where does the environment keep its knowledge and memory (knowledge bases, repositories, notes)?
- Which machines and applications does the environment run on?

### II. Division of work

- Which decisions do I make on my own (setting goals, accepting changes, taking responsibility for the result)?
- What do I delegate entirely to the environment, and what do I delegate subject to review?
- How do I check the Assistants' results? Who checks them, and against what criteria?
- Exoskeleton test: Can I explain the decision without saying, “AI suggested it”?

### III. Routines for working together

- Which routines do the environment and I follow together (opening and closing the day, week, and work session)?
- Which rules does the environment follow before starting work (agreeing on the task, running checks)?

### IV. Resource limits for the pair

- How much do I spend on the AI environment each month, and what cap do I set?
- What do I **not do** with the environment? List 5–10 explicit boundaries: data I do not share, vendors I do not depend on, and actions the environment does not take without me.
- Which system-level signals tell me that the pair is operating outside its limits, and how do I respond?
- In what order do I cut costs when the AI budget falls short? Test this example against your own setup:
  1. Use a model one price tier lower for tasks with a known solution method.
  2. Use one peer partner instead of several for discussions and checks.
  3. Move background tasks to local models.
  4. Cut work the AI does alongside me last.
- Example warning signals (set your own thresholds): Spending exceeds two-thirds of the monthly cap by the 20th; the primary Assistant hits its usage limit two days in a row.
- How do I change the cap? For example, I can raise it only at the month-end review, and I must explain what result the increase will deliver.

### V. Memes that guide the pair

- List 3–7 beliefs that guide how I work with AI.
- Which beliefs about the pair have I replaced? For example, “AI is someone else's product” → “My AI environment extends my thinking.” See distinction D.190 in [01B-distinctions](../../01-domain-contract/01B-distinctions.md).

### VI. Characteristics of the pair

- Which characteristics show that the pair is developing? Consider how productive we are together, not just how productive I am.
- Which indicators do I use to measure these characteristics? A person's productivity and an Iron Human's productivity require different measures ([PD.FORM.090 §3](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).

### VII. What changes at each review

Keep a short review log: What did I add to the setup, what did I remove, and why?

---

## Readiness checklist (phase 5 of PD.METHOD.018)

- [ ] The charter draws on at least 6 months of actual practice, not on how I wish I worked.
- [ ] Sections I–IV give specifics (Assistant names, amounts, rules), not abstractions.
- [ ] Section IV lists at least 5 explicit boundaries and sets a spending cap for the environment.
- [ ] Every item passes the test: “Would this change if I turned off the AI environment?” If not, it belongs in the Personal Charter.
- [ ] I checked the charter against at least 5 actual decisions about the environment from the past 6 months. None conflicts with the charter, or I revised the decisions that did.
- [ ] I set the next review date for one quarter from now.

---

## Common mistakes when filling in the template

- **Listing tools instead of describing the pair.** A list of subscriptions without a division of work or rules is a tool catalog. The charter explains who does what and how the person and the environment work together.
- **Being a passenger instead of a pilot.** If section II does not say which decisions I make on my own, the environment leads and I follow ([PD.FORM.090 §6](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md): see yourself as the pilot of the pair, not a passenger).
- **Duplicating the Personal Charter.** Sleep, the body, and personal rhythm belong in the Personal Charter. Including them here blurs the distinction between the person and the pair at scope 1.
- **Leaving out the budget.** Without a spending amount and a cap, the charter does not help keep the pair working when funds for AI run short.

