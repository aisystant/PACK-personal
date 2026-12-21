---
audience: only-self
level: 1A
realizes: PD.METHOD.018
review_cycle: quarter
scope: lifework
template: lifework-ironman
uses: PD.FORM.090
---

# Iron Human Charter — template (level 1A: Iron Human)

> **Scope level:** 1A (Iron Human: me and my AI environment). Scope size: 1 person + their AI environment.
> **Audience:** Only me (the reader is me in 1–3 years).
> **Review cycle:** Quarterly (the AI environment changes faster than the other levels).
> **Prerequisite:** The Personal Charter (level 1) has been in use for at least 6 months ([PD.FORM.090 §6.1](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).
> **Ready to write when:** A real AI environment is in place. The person has worked with it regularly for at least 6 months, rather than using AI only occasionally.

> **⚠️ This template comes from a single author's Pack.** The sections reflect how that author works with their AI environment. A Creator with a different setup (one browser-based assistant, a corporate environment, or local models) may need different sections. See the [template README](README.md).

---

## Boundary with the Personal Charter (level 1)

| Topic | Level 1 — Personal Charter | Level 1A — this document |
|---------|--------------------------|----------------------------|
| What it covers | Me: my body, time, resources, methods, memes, and rhythm | Me and my AI environment as a unit: assistants, models, the environment's knowledge and memory, tools, rules, and resources |
| Resources | Sleep, time, attention, and personal funds | Spending on models and services, usage limits, computing resources, and the environment's context |
| Methods | Methods I apply to myself | How I divide work between myself and the environment, rules for assistants, and how I check their results |
| Overload signals | Physical and emotional signals | System signals: usage limits, spending, a backlog of unprocessed inputs, and disruptions to the environment's rituals |

Test: "Would this item change if I turned off the AI environment?" No → level 1. Yes → level 1A.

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

In a few lines, describe how you work with your AI environment and why that arrangement belongs in a separate document from the Personal Charter.

### I. What makes up the Iron Human

Draw on at least 3 months of actual practice:
- Which assistants (agents) work with me, and what is each responsible for?
- Which models do they use, and what rule determines which model to use for a task?
- Where does the environment keep its knowledge and memory (knowledge bases, repositories, notes)?
- Which machines and applications does the environment run on?

### II. Division of work

- What do I decide on my own (goals, whether to accept changes, who is accountable for the result)?
- What do I delegate entirely to the environment, and what do I delegate subject to review?
- How do I check the assistants' results (who checks them, and against what criteria)?
- Exoskeleton test: Can I explain the decision without saying "AI suggested it"?

### III. Rituals for working together

- Which rituals do I perform with the environment (opening and closing a day, week, or work session)?
- What rules does the environment follow before work begins (agreeing on the task, running checks)?

### IV. Resource invariants for the Iron Human

- How much do I spend on the AI environment each month, and what spending cap do I maintain?
- What do I **not do** with the environment? List 5–10 explicit limits: data I do not share, vendors I do not depend on, and actions the environment does not take without me.
- Which system signals tell me that these invariants no longer hold, and what do I do then?
- In what order do I cut costs when the AI budget falls short? Example from the author's Pack (check whether it works for your setup):
  1. Use a model one tier cheaper for tasks with a known solution method.
  2. Use one Peer partner instead of several for discussions and checks.
  3. Move background tasks to local models.
  4. Cut work that involves direct collaboration with the person last.
- Warning signs from the author's Pack (set your own thresholds): Spending exceeds two-thirds of the monthly cap by the 20th; the main assistant hits a usage limit two days in a row.
- How do I change the spending cap? Example from the author's Pack: I can raise it only at the end-of-month review, with an explanation of what result the increase will deliver.

### V. Memes of the Iron Human

- List 3–7 beliefs that guide how I work with AI.
- Which beliefs about working with AI have I replaced (for example, "AI is someone else's product" → "My AI environment is an extension of my thinking"; see Distinction D.190 in [01B-distinctions](../../01-domain-contract/01B-distinctions.md))?

### VI. Characteristics of the Iron Human

- Which characteristics show that the Iron Human is developing (the productivity of the person and AI environment together, not just my own)?
- Which indicators do I use to measure them? Human productivity and Iron Human productivity require different measures ([PD.FORM.090 §3](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md)).

### VII. What changes at each review

Keep a short review log: what I added to the setup, what I removed, and why.

---

## Readiness checklist (phase 5 of Composing a Scope-Level Document, PD.METHOD.018)

- [ ] The document draws on at least 6 months of actual practice, not on how I would like to work.
- [ ] Sections I–IV give specifics (assistant names, amounts, and rules), not abstractions.
- [ ] §IV lists at least 5 explicit limits and sets a spending cap for the environment.
- [ ] Every item passes the test "Would it change if I turned off the AI environment?" If not, it belongs in the Personal Charter.
- [ ] I check the document against at least 5 real decisions about the environment from the past 6 months. None conflicts with it, or I revise the decisions that do.
- [ ] I set the next review date (in one quarter).

---

## Antipatterns to avoid when filling out the template

- **A tool list instead of a description of how we work together.** A list of subscriptions without a division of work or rules is a catalog, not a level 1A document.
- **Passenger instead of pilot.** If §II does not say what I alone decide, the environment leads and I follow ([PD.FORM.090 §6](../../02-domain-entities/formalizations/PD.FORM.090-creator-scope-levels.md): see yourself as the pilot, not the passenger).
- **Duplicating the Personal Charter.** If this document covers my sleep, body, or personal rhythm, it mixes levels 1 and 1A.
- **No spending figures.** Without actual spending and a cap, the document does not protect the setup from coming to a halt when the AI budget runs out.

