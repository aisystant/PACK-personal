---
id: PD.METHOD.002
type: method
status: deprecated
summary: 'Learner Method: regular study slots, an exocortex, reflection, and weekly
  contracts'
created: 2026-02-07
last_updated: 2026-12-16
migrated_from: ecosystem-development/A2.2.Architecture/2.2.2.1
trust:
  F: 4
  G: domain
  R: 0.7
epistemic_stage: evidence
depends_on:
- PD.ROLE.001
- FPF-Spec.md#A.3.1
provides_evidence_for:
- PD.WP.002
- PD.ROLE.002
aliases:
- learner's method
- how to learn
related:
  produces:
  - PD.WP.002
  requires_role:
  - PD.ROLE.001
---

# Method: Learner Method

> **The pack author retired this method on 15 December 2026. For Retrieval Practice before Checking, see [PD.METHOD.087](PD.METHOD.087-retrieval-practice.md). For Daily Development Slot Protection, see [PD.METHOD.073](PD.METHOD.073-daily-development-slot-protection.md). For Week Planning and Review, see Strategizing [PD.METHOD.008](PD.METHOD.008-strategizing.md) and Daily Reflective Role-Product Review [PD.METHOD.010](PD.METHOD.010-daily-reflective-review.md). For note storage, see [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md). The weekly contract is a step in the weekly session in [PD.METHOD.008](PD.METHOD.008-strategizing.md).** The text below remains unchanged as a historical record.

## 0. Purpose

This document describes **the method for the learner role**: how a learner masters material and develops skills.

**FPF A.7**: Method ≠ Role ≠ Work
- **Role** → [PD.ROLE.001](../02-domain-entities/roles/PD.ROLE.001-learner.md)
- **Method** (this document) — how the learner learns
- **Work** → [PD.WP.002](../04-work-products/PD.WP.002-learner-works.md)

---

## 1. Definition (FPF A.3.1)

The **Learner Method** is a set of practices and procedures for systematically acquiring knowledge and building self-development skills.

---

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Regular study slots ↔ sustainable pace | The weekly cycle (§3.1) requires fixed slots from Tuesday through Friday, but overly ambitious plans are a common mistake (§6). The more rigid the schedule, the more likely it is to fall apart after a single missed slot. |
| Depth of reflection ↔ time available in the slot | The slot structure (§3.2) allocates five minutes for a note and a brief reflection after 40 minutes of new material. Reflection (§2) needs to be meaningful, but it comes at the end of the slot, when attention is already depleted. |
| Written contract ↔ intrinsic motivation | The weekly contract (§3.3) sets out a reward and consequences as external incentives. The method (§§0–1) aims to build self-development skills and foster intrinsic motivation. The contract balances both forms of motivation. |

---

## 2. Key Principles

| Principle | Description |
|---------|----------|
| **Regularity** | Daily and weekly slots |
| **Reflection** | Make sense of the experience after each slot |
| **Structure** | Maintain an exocortex |
| **Contracting** | Put commitments in writing |
| **Iteration** | Cycle through "plan → act → reflect" |

---

## 3. Procedure

### 3.1. Weekly Cycle

```
Monday: Week Planning and Review, weekly contract
Tuesday–Friday: Study slots (1–2 hours each)
Saturday: Weekly reflection
Sunday: Rest and read for pleasure
```

**Adjust the review interval rather than fixing it permanently (FPF HCD.10:4.4, added on 6 October 2026):** Treat the weekly schedule as a starting hypothesis. Adjust the interval before you next review a topic based on your most recent answer. If you answer accurately and confidently, you can lengthen the interval. If you struggle, answer inaccurately, or need a hint, shorten it. Do not stick to a fixed interval when the results suggest otherwise. Changing the interval does not mean skipping the slot: use the same slot to review a different topic. How often the slot occurs (see Forces above and the fixed slots in §6) is separate from how often you review a particular topic. Changing one does not cancel the other.

### 3.2. Study Slot Structure

```
0–5 min:   Set up (remove distractions)
5–15 min:  Review previous material
15–55 min: Work on new material (read, watch, or practice)
55–60 min: Write a note in the exocortex and reflect briefly
```

**Keep the independent attempt separate from checking (FPF HCD.9:4.2/4.4, added on 6 October 2026):** When reviewing previous material, first try to recall or apply it without looking at the note. Then check your attempt against the note. If you keep the note open while trying to recall the material, you can mistake recognition for recall. You cannot tell what you remembered from what you read.

### 3.3. Weekly Contract (Template)

```markdown
# Learner's Weekly Contract

Week: [start date - end date]

## Commitments:
- [ ] Complete N study slots
- [ ] Write M notes in the exocortex
- [ ] Complete a practice assignment on topic X
- [ ] Complete the weekly reflection

## Reward for meeting the commitments:
[what I get if I meet them]

## Consequences of not meeting the commitments:
[what happens if I do not meet them]

Signature: _______________
```

---

## 4. Tools

| Tool | Purpose | Examples |
|------------|------------|---------|
| **Calendar** | Schedule slots | Google Calendar, Notion |
| **Exocortex** | Structure knowledge | Obsidian, Notion, Roam |
| **Habit tracker** | Track regularity | Habitica, Notion |
| **Reflection journal** | Record insights | Markdown file |

**Important**: Tool ≠ Method (FPF distinction). You can use different tools to follow the same method.

---

## 5. Success Metrics

| Metric | Target | How to Measure |
|---------|------------------|--------------|
| Percentage of slots completed | ≥80% | Habit tracker |
| Notes in the exocortex | ≥5 per week | Count the notes |
| Weekly reflections completed | 100% | Checklist |
| Weekly contract commitments met | ≥80% | Self-assessment |
| Transfer to a new task (FPF HCD.12) | Periodically, not in every slot | Use a task under changed conditions that differs meaningfully from a familiar one. Do not simply rename the same task. |
| Independence from a hint or tool (FPF HCD.13:4.3) | Check SEPARATELY from transfer | Compare the result with and without the usual aid, such as a note or AI. Transfer and independence answer different questions and need separate tests. |

---

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. Failure Modes describes what goes wrong. This section describes where attention goes instead._

| Bias | Direction of distortion |
|------|--------------------------|
| Tracking the metric instead of learning | It is easy to measure whether you complete at least 80% of the slots (§5), but harder to measure the depth of reflection (§2). Attention shifts to checking off the slot rather than checking whether you learned the material. |
| Treating the contract as a signing ritual | Attention shifts to wording the commitments when you sign the contract (§3.3). This can feel like an accomplishment before you have completed any of the slots. |

---

## 6. Common Mistakes (Failure Modes)

| Mistake | Consequence | Solution |
|--------|-------------|---------|
| Irregular practice | Skills fade and the routine breaks down | Set fixed slots in the calendar |
| No reflection | The material does not stick | Write a note after every slot |
| Overly ambitious plans | Burnout and disrupted practice | Start with a minimum of two slots per week |
| No exocortex | Knowledge gets lost | Set up a simple note-taking system |
| Confusing the tool with the method | Practice breaks down when you change tools | Focus on the method, not the tool |

---

## 7. Related Documents

- [PD.ROLE.001 Learner](../02-domain-entities/roles/PD.ROLE.001-learner.md)
- [PD.WP.002 Learner Works](../04-work-products/PD.WP.002-learner-works.md)

---

> 23 July 2026 — The card moved to the expanded format with Forces and Bias-Annotation. Format reference: `pack/_template/03-methods/_method-card-template.md`.
>
> 6 October 2026 — A review against FPF HUMAN-CAPABILITY-DEVELOPMENT-PRINCIPLES-FRAMEWORK.md separated the first attempt from feedback (HCD.9) in §3.2, replaced the fixed review interval with one based on results (HCD.10:4.4) in §3.1, and added separate metrics for transfer to a new task and independence from a hint or tool (HCD.12/HCD.13:4.3) in §5.
>
> 15 December 2026 — The pack author retired the method. Retrieval Practice before Checking moved to PD.METHOD.087, regular study slots to Daily Development Slot Protection (PD.METHOD.073), Week Planning and Review to Strategizing (PD.METHOD.008) and Daily Reflective Role-Product Review (PD.METHOD.010), and note storage to Digital Exocortex Building (PD.METHOD.079). The weekly contract remained a step in the weekly session in PD.METHOD.008, without rewards or consequences.

