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
summary: A second reviewer checks the finished result against the acceptance criteria
  without seeing how the work was done. The decision rests on the criteria, not on
  who created the result.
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

> Code in the catalog of methods for life and work in the AI era: **LMS.M.020** “Checking a Result with an AI Agent.” The catalog entry covers checks by an AI agent. In this method, the reviewer can also be a person. This description is for program participants. The original description for engineering work is EM.METHOD.008 in the gated engineering management pack. The method author is the pack author. The pack author confirmed the text on 26 December 2026.

## Definition

An independent second check is a method in which someone who did not create the result checks it against acceptance criteria written in advance. The reviewer receives the result and the criteria, but not an account of how the work was done.

This is NOT:
- rereading your own work: you see what you meant to write;
- asking “Do you like it?”: without acceptance criteria, you get an opinion, not a check;
- Mandatory Check before a Risky Action ([PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md)): that method checks the intended action, while this one checks the finished result.

## Purpose

The author misses some errors because they remember what they intended (a hypothesis). A reviewer who does not know that intent has to rely on the result itself. The value comes from a different perspective, not from having a smarter reviewer. A reviewer can spot errors even in the work of a more skilled author.

## Method Steps

| Step | What the person does | How to tell the step is complete |
|---|---|---|
| 1. Write down the acceptance criteria | Before the check, specify 3–5 criteria the result must meet for acceptance. | The criteria are on record |
| 2. Separate the result from the work history | Provide only the result and the criteria. Leave out correspondence and explanations. Remove other people's personal data. | The reviewer can start without an account from the author |
| 3. Hand the result to a second reviewer | Choose another person or use AI in a new conversation that does not contain the work history. | The reviewer checks the result without hints from the author |
| 4. Record the findings | The reviewer lists the findings. When the list is complete, the author labels each finding as an error, a question, or a false alarm and explains why. | The list includes the author's labels and explanations |
| 5. Accept or return the result | Check the result against the criteria and decide whether to accept it, fix it, or return it. After a fix, the second reviewer checks the criteria that the result did not meet and the parts affected by the change. | The decision and its reason are on record |

**How independent is the check?** A second person or a new AI conversation does not guarantee a different perspective. The same model can repeat the same error when it receives the same information. For an important result, use a different source or checking method: redo the calculation another way, consult the original source, or ask someone with relevant expertise.

**When the check costs too much.** Use it only when missing an error would cost more than checking for it.

**Who does what.** The person sets the acceptance criteria and makes the acceptance decision. AI can act as the second reviewer. It receives the result and criteria in a new conversation and returns a list of findings. An AI response of “Everything is correct” does not count as acceptance.

## Examples

**At home.** A family gathers documents for a trip. One person prepares the folder. Another takes the list of requirements and checks each document without asking what the first person already checked. The second person finds that the child's passport is about to expire.

**At work.** An employee used AI to write instructions for new staff. A colleague received only the text and three criteria: the instructions make it clear where to start, explain how to get access, and say whom to contact. The instructions did not meet the second criterion, so the colleague returned them for revision.

## When to Use

- Missing an error costs more than a quick check.
- AI produces a result that looks convincing.
- Other people will see or rely on the result.

## When Not to Use

- The draft is still changing: finish it first.
- An error costs little and is easy to fix: check the result yourself against the completion criterion ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)).

## Place in the Program

Personal Development (LR) program. The main week is S2.5. The S2 defense form includes items S2.C4v and S2.C7. Item S2.C4v covers dialogue between agents. It counts when one AI agent creates the result, another checks it in a separate conversation, and the findings go back for revision. The author accepted this condition on 26 December 2026. Item S2.C7 is repeatable: at the scheduled time, the participant checks the AI agent's work against the acceptance criteria and records what they accept and what they return.

A participant uses this method when they have a finished result, whether they made it themselves or an AI agent made it. In their work, they accept or return the result based on the criteria, not on an impression. They learn to state the acceptance criteria in advance. Their AI environment gains a second reviewer who receives only the result and the criteria.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Finished result | Text, calculation, plan, or configuration | Yes |
| Acceptance criteria | Criteria written down before the check | Yes |
| Second reviewer | A person or AI in a new conversation | Yes |

## Result and How to Check It

| Output | Description |
|---|---|
| List of findings | Errors, questions, and false alarms |
| Acceptance decision | Accept, fix, or return, with a reason. Keep the decision in a note or notebook with the Learner Works ([PD.WP.002](../04-work-products/PD.WP.002-learner-works.md)) |

**How to check the result:** The record shows that the reviewer did not take part in the work and that the decision refers to the acceptance criteria.

**Sign of first use.** A second reviewer checks one of your results against written criteria, and you record the findings and the decision.

## Related Methods

| Method | Relation |
|---|---|
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Before: gives you a result with a completion criterion |
| [PD.METHOD.043](PD.METHOD.043-ai-management-skills.md) Step-by-Step Delegation of a Task to AI | Alongside: state the acceptance criteria when you delegate the task to AI |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton | Supports this method: the person still makes the acceptance decision |
| [PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md) Mandatory Check before a Risky Action | Related: checks the intended action before you take a risk |
| [PD.METHOD.113](PD.METHOD.113-keeping-system-working.md) Keeping Things in Working Order | After: if checks repeatedly find the same kind of error, log it and put a measure in place to prevent it from recurring |

## Key Distinctions

- Prosthesis ≠ exoskeleton ([D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton)): AI finds errors, but the person makes the acceptance decision.
- Approval ≠ reality ([D.135](../01-domain-contract/01B-distinctions.md#d135-approval-vs-reality-orientation)): ask for a check to uncover findings, not to get praise.
- Second reviewer ≠ independent check: what matters is a different source or method, not the number of participants.

## Common Failures

- The author rereads their own work and calls it a second check.
- The author explains their intent first, and the reviewer starts seeing the result through the author's eyes.
- The reviewer accepts the result because of who wrote it, not because it meets the criteria.
- The criteria are written after the check to fit the finished result.

## Basis in the Principles

A review of FPF on 26 December 2026 found no pattern among those reviewed that describes the same method.
- SYSE.44, section 4.3, supports “How independent is the check?”: a second person or a fresh conversation does not by itself make a check independent.
- HCD.24 is related: the reviewer states the criterion, the location, and the grounds for each finding. The author responds to each finding. The goal there is to learn to assess; here it is to decide whether to accept the result.
- C.41.QC supports step 1: each criterion must be checkable.
- A.21 supports step 5: base the decision on the stated checks.

Alignment with these patterns does not prove that the method helps participants.

## Status

**Status:** `hypothesis`. The pack author confirmed the text on 26 December 2026. The method draws on EM.METHOD.008 and comes from engineering work. Its usefulness in everyday life and learning remains a hypothesis. Program participants have not tested it. No verified outcome or example of failure from participants is available yet. The pack author is responsible for the method.

**What the engineering description does not cover:** the recommendation to use 3–5 criteria, everyday examples, or a second check after a fix (step 5). The guidance on how independent a check is draws on the description of how to choose a multi-agent mode (DP.M.644).

**Trigger for review:** Participant records show that the second check does not find errors the author missed.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 26 December 2026 — The pack author confirmed the text and accepted the condition for passing item S2.C4v.

> 26 December 2026 — The pack author confirmed the revisions, including the second check after a fix, the link to PD.METHOD.113, and the method's place in the program.

