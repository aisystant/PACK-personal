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
  who produced the result.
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

> Code in the catalog of methods for life and work in the AI era: **LMS.M.020**, “Checking a Result with an AI Agent.” The catalog covers the case where an AI agent performs the check. Here, a person can also be the reviewer. This description is for program participants. The engineering description is EM.METHOD.008 in the gated engineering management pack. The pack author is the method author and confirmed this text on 26 December 2026.

## Definition

An independent second check is a method in which someone who did not produce the result checks it against acceptance criteria written in advance. The reviewer receives the result and the criteria, but not an account of how the work was done.

This is NOT:
- rereading your own work: as the author, you see what you meant to write;
- asking “Do you like it?”: without acceptance criteria, you get an opinion, not a check;
- a Mandatory Check before a Risky Action ([PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md)): that method checks the intent behind a proposed action; this one checks a finished result.

## Purpose

The hypothesis is that authors miss some of their own errors because they remember what they intended. A reviewer who does not know that intent has to rely on the result itself. The value comes from a different perspective, not from greater ability. A reviewer can find errors even in the work of a more skilled author.

## Method Steps

| Step | What the person does | How to tell the step is complete |
|---|---|---|
| 1. Write down the acceptance criteria | Before the check, specify 3–5 criteria for accepting the result. | The criteria are written down. |
| 2. Separate the result from the work history | Provide only the result and the criteria, without messages or explanations. Remove other people's personal data. | The reviewer can start without an explanation from the author. |
| 3. Hand the result to a second reviewer | Choose another person or use AI in a new conversation that contains no record of how the work was done. | The reviewer checks the result without hints from the author. |
| 4. Record the findings | The reviewer lists the findings. Once the list is ready, the author marks each item as an error, a question, or a false alarm and explains why. | The findings list includes the author's classifications and reasons. |
| 5. Accept or return the result | Check the result against the criteria and decide whether to accept it, correct it, or return it. After a correction, the second reviewer rechecks any criteria that were not met and any parts affected by the change. | The decision and its reason are recorded. |

**How independent is the check?** A second person or a new AI conversation does not guarantee a different perspective. The same model with the same information can repeat the same error. For an important result, change the source or the method of checking: recalculate it a different way, consult the original source, or ask someone who knows the subject.

**When the check costs too much.** Use it only when a missed error would cost more than the check.

**Who does what.** The person sets the acceptance criteria and makes the acceptance decision. AI can act as the second reviewer: in a new conversation, it receives the result and criteria and returns a list of findings. An AI response of “Everything is correct” does not count as acceptance.

## Examples

**At home.** A family gathers documents for a trip. One person puts the documents in a folder. Another takes the list of requirements and checks each document without asking what has already been checked. The reviewer finds that a child's passport is about to expire.

**At work.** An employee used AI to write instructions for new hires. A colleague received only the text and three criteria: it is clear where to start, the instructions say how to get access, and they name someone to contact for help. The instructions did not meet the second criterion, so the colleague returned them for revision.

## When to Use

- A missed error costs more than a quick check.
- AI produces a result that looks convincing.
- Other people will see or rely on the result.

## When Not to Use

- The draft is still changing. Finish it first.
- An error costs little and is easy to fix. Check the result yourself against its completion criterion ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)).

## Place in the Program

The method belongs to the Personal Development (LR) program. The main week is S2.5. On the S2 defense form, it applies to items S2.C4v and S2.C7. To earn credit for C4v, which covers dialogue between agents, one AI agent produces the result, another checks it in a separate conversation, and the findings go back for revision. The program author approved this condition on 26 December 2026. C7 is repeatable: at the scheduled time, the participant checks the AI agent's work against the acceptance criteria and records what they accept and what they return.

A participant uses this method when they have a finished result, whether they produced it themselves or an AI agent did. The participant accepts or returns the result based on criteria, not on an impression, and learns to state those criteria in advance. The AI environment gains a second reviewer who receives only the result and the criteria.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Finished result | Text, a calculation, a plan, or a configuration | Yes |
| Acceptance criteria | Written before the check | Yes |
| Second reviewer | A person or AI in a new conversation | Yes |

## Result and How to Check It

| Output | Description |
|---|---|
| Findings list | Errors, questions, and false alarms |
| Acceptance decision | Accept, correct, or return, with a reason. Keep the decision in a note or notebook with the other items in [Learner Works (PD.WP.002)](../04-work-products/PD.WP.002-learner-works.md). |

**How to check the result:** The record shows that the reviewer did not take part in producing the result and that the decision refers to the acceptance criteria.

**Evidence of first use.** A second reviewer checks one of your results against written criteria. You record the findings and the decision.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Before: produces a result with a completion criterion. |
| [PD.METHOD.043](PD.METHOD.043-ai-management-skills.md) Step-by-Step Delegation of a Task to AI | Alongside: state the acceptance criteria when assigning the task to AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton | Supports this method: the person makes the acceptance decision. |
| [PD.METHOD.110](PD.METHOD.110-check-before-risky-action.md) Mandatory Check before a Risky Action | Related: checks the intent before a risky action. |
| [PD.METHOD.113](PD.METHOD.113-keeping-system-working.md) Keeping Things in Working Order | After: if the check finds the same kind of error repeatedly, log it and take steps to prevent it. |

## Key Distinctions

- Prosthesis ≠ exoskeleton ([D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton)): AI finds errors, but the person makes the acceptance decision.
- Approval ≠ reality ([D.135](../01-domain-contract/01B-distinctions.md#d135-approval-vs-reality-orientation)): ask for a check to get findings, not praise.
- Second reviewer ≠ independent check: what matters is a different source or method, not the number of participants.

## Common Failures

- The author rereads their own work and calls it a second check.
- The author explains the intent first, so the reviewer sees the result through the author's eyes.
- The decision rests on the author's name rather than the criteria.
- The criteria are written after the check to fit the finished result.

## Basis in FPF

A comparison with FPF on 26 December 2026 found no pattern among those reviewed that describes the same method.
- SYSE.44, section 4.3, supports “How independent is the check?”: a second person or a fresh conversation does not by itself make the check independent.
- HCD.24 is related: the reviewer states the criterion, the location, and the reason for each finding, and the author responds to each comment. In HCD.24, the goal is to learn how to assess. Here, the goal is to decide whether to accept the result.
- C.41.QC supports step 1: a criterion must be checkable.
- A.21 supports step 5: base the decision on the specified checks.

Agreement with these patterns does not prove that the method helps participants.

## Status

**Status:** `hypothesis`; the pack author confirmed the text on 26 December 2026. The method comes from engineering practice and is based on EM.METHOD.008. Its suitability for everyday life and study remains a hypothesis. No evidence from program participants yet confirms that the method works or shows an example of failure.

**What the source does not specify:** a range of 3–5 criteria, everyday examples, or a repeat check after corrections (step 5). The explanation of how independent the check is draws on DP.M.644, which describes how to choose a multi-agent mode.

**Responsibility.** The pack author is the method author and is responsible for it.

**Review trigger:** Participant records show that the second check does not find errors the author missed.

Pack Navigation Map: [PD.MAP.001](../07-map/PD.MAP.001.md).

> 26 December 2026 — An independent check led to three changes: the author of the result classifies each finding, the criterion for S2.C4v matches the S2.5 assignment, and the instructions call for removing other people's personal data.

> 26 December 2026 — The pack author confirmed the text and set the document status to active. The program author approved the criterion for S2.C4v.

> 26 December 2026 — The pack author confirmed the revisions covering the FPF comparison, the repeat check after corrections, the link to PD.METHOD.113, and the method's place in the program.

