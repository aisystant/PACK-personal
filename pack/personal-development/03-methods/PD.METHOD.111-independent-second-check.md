---
id: PD.METHOD.111
type: method
domain: personal-development
status: active
epistemic_stage: hypothesis
created: 2026-12-26
valid_from: 2026-12-26
last_updated: 2026-12-28
name: Independent Second Check of a Result
name_en: Independent Second Check of a Result
aliases:
- Second Look
catalog_code: LMS.M.020
summary: A second reviewer checks the completed result using only the result and the
  acceptance criteria, without seeing how the work was done. The decision rests on
  the criteria, not on who produced the result.
related:
  produces:
  - PD.WP.052
  requires_role:
  - PD.ROLE.001
  see_also:
  - PD.METHOD.113
  - PD.METHOD.043
  - PD.METHOD.091
  - PD.METHOD.110
  - PD.METHOD.024
  uses:
  - PD.METHOD.072
tags:
- check
- acceptance
- second look
- AI agent
---

# PD.METHOD.111 — Independent Second Check of a Result

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.020** "Result Review by an Agent." The catalog entry covers review by an AI agent. In this method, a person can also serve as the reviewer. This description is for program participants. The engineering description is EM.METHOD.008 in the gated engineering management pack. The pack author is the method author and confirmed this description on 26 December 2026.

## Definition

In an independent second check, someone who did not produce the result checks it against acceptance criteria set in advance. The reviewer receives the result and the criteria, but not an account of how the work was done.

This is NOT:
- rereading your own work: you tend to see what you meant to write;
- asking "Can you see if you like it?": without acceptance criteria, you get an opinion, not a check;
- the Mandatory Check before a Risky Action ([PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md)): that method checks an intention, while this one checks a completed result.

## Purpose

The author misses some errors because they remember what they intended (a hypothesis). A reviewer who does not know that intent has to rely on the result itself. The value comes from a different perspective, not from the reviewer being smarter. A reviewer can spot errors even when the author has more expertise.

## Method Steps

| Step | What the person does | How to tell the step is complete |
|---|---|---|
| 1. Write down the acceptance criteria | Before the check, specify 3–5 criteria for accepting the result. | The criteria are on record. |
| 2. Separate the result from the work history | Prepare only the result and the criteria, without correspondence or explanations. Remove other people's personal data. | The reviewer can start without an explanation from the author. |
| 3. Hand the result to a second reviewer | Choose another person or use AI in a new conversation with no record of how the work was done. | The reviewer works without hints from the author. |
| 4. Record the findings | The reviewer lists the findings. Once the list is complete, the author labels each finding as an error, a question, or a false alarm and explains why. | The list includes the author's labels and reasons. |
| 5. Accept or send back | Check the result against the criteria and decide whether to accept it, fix it, or send it back. After a fix, the second reviewer rechecks the criteria the result did not meet and the parts affected by the change. | The decision and its reason are on record. |

**How independent is the check?** A second person or a new AI conversation does not guarantee a different perspective. The same model given the same information can repeat the same error. For an important result, change the source or the way you check: redo the calculation another way, consult the original source, or ask someone who knows the subject.

**When the check costs too much.** Use it only when a missed error would cost more than the check.

**Who does what.** The person sets the acceptance criteria and decides whether to accept the result. AI can serve as the second reviewer: it receives the result and the criteria in a new conversation and returns a list of findings. An AI response of "Everything is correct" does not count as acceptance.

## Examples

**At home.** A family prepared documents for a trip. One person put together the folder. Another took the list of requirements and checked each document without asking what had already been checked. The second person found that the child's passport was about to expire.

**At work.** An employee used AI to write instructions for new hires. A colleague received only the text and three criteria: the instructions make clear where to start, explain how to get access, and say whom to contact. The instructions did not meet the second criterion, so the colleague sent them back for revision.

## When to Use It

- A missed error costs more than a quick check.
- AI produced the result, and it looks convincing.
- Other people will see the result or rely on it.

## When Not to Use It

- The draft is still changing: finish it first.
- An error costs little and is easy to fix: check the result against the completion criterion yourself ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)).

## Place in the Program

This method is part of the Personal Development (LR) program. The main week is S2.5. The S2 defense form includes items S2.C4v and S2.C7. Item S2.C4v, on dialogue between agents, counts when one AI agent produces the result, another reviews it in a separate conversation, and the findings go back for revision. The program author decided on this criterion on 26 December 2026. Item S2.C7 is repeatable: at the scheduled time, the participant checks the AI agent's work against the acceptance criteria and records what they accept and what they send back.

The participant uses the method once they have a completed result, whether they produced it themselves or an AI agent did. The outcome is a decision to accept or send back the result based on criteria, not on an impression. The participant learns to set the acceptance criteria in advance. Their AI environment gains a second reviewer who receives only the result and the criteria.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Completed result | Text, calculation, plan, or configuration | Yes |
| Acceptance criteria | On record before the check | Yes |
| Second reviewer | A person or AI in a new conversation | Yes |

## Result and How to Check It

| Output | Description |
|---|---|
| List of findings | Errors, questions, and false alarms |
| Acceptance decision | Accept, fix, or send back, with a reason. Keep the decision in a note or notebook with the [Learner Works](../04-work-products/PD.WP.002-learner-works.md) (PD.WP.002). |

**How to check the result:** the record shows that the reviewer did not take part in producing the result and that the decision refers to the acceptance criteria.

**Evidence of first use.** A second reviewer checks one of your results against written criteria, and you record the findings and the decision.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Before: it gives you a result with a completion criterion. |
| [PD.METHOD.043](PD.METHOD.043-ai-management-skills.md) Step-by-Step Delegation of a Task to AI | Complementary: set the acceptance criteria when you delegate the task to AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton | Supporting: the person still decides whether to accept the result. |
| [PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md) Mandatory Check before a Risky Action | Related: it checks an intention before a risky action. |
| [PD.METHOD.113](PD.METHOD.113-keeping-system-working.md) Keeping Things in Working Order | After: if the check repeatedly finds the same type of error, log it and take steps to prevent it from recurring. |

## Key Distinctions

- Prosthesis ≠ exoskeleton ([D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton)): AI finds errors, but the person decides whether to accept the result.
- Approval ≠ reality ([D.135](../01-domain-contract/01B-distinctions.md#d135-approval-vs-reality-orientation)): ask for a check to find issues, not to get praise.
- A second reviewer ≠ an independent check: what matters is a different source or way of checking, not the number of people involved.

## Common Failures

- The author rereads their own work and calls it a second check.
- The author explains their intent first, and the reviewer starts to see the result through the author's eyes.
- People accept the result because of who produced it, not because it meets the criteria.
- People write the criteria after the check to fit the completed result.

## Basis in FPF

The comparison with FPF on 26 December 2026 found no pattern among those reviewed that describes the same method.
- SYSE.44, section 4.3, supports "How independent is the check?": a second person or a fresh conversation does not by itself make a check independent.
- HCD.24 is related: the reviewer states the criterion, identifies the location, and explains the reasoning. The author responds to each finding. The goal there is to learn how to assess; here it is to decide whether to accept the result.
- C.41.QC supports step 1: a criterion must be checkable.
- A.21 supports step 5: base the decision on the specified checks.

Agreement with these patterns does not show that the method helps participants.

## Status

**Status:** `hypothesis`. The pack author confirmed the description on 26 December 2026. The method comes from engineering practice and is based on EM.METHOD.008. Whether it works in everyday life and learning remains a hypothesis. No one has yet verified its use by program participants.

**What the source does not specify:** the range of 3–5 criteria, the everyday examples, and the second check after a fix (step 5). The explanation of how independent the check is draws on the description of how to select a multi-agent mode (DP.M.644).

**Responsibility and evidence.** The pack author is responsible for the method. There are no verified outcomes or examples of failure from program participants yet.

**Revisit criterion:** participant records show that the second check does not find errors the author missed.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 26 December 2026 — The pack author decided to base the description on EM.METHOD.008.

> 26 December 2026 — The author confirmed the text, set `status: active`, and accepted the criterion for crediting item S2.C4v.

> 26 December 2026 — The author confirmed the revisions covering the FPF comparison, the second check after a fix, the link to PD.METHOD.113, and the method's place in the program.

