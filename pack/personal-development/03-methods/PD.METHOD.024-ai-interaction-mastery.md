---
catalog_code: LMS.M.018
created: 2026-05-04
epistemic_stage: formed
id: PD.METHOD.024
last_updated: 2026-12-16
name: Addressing AI
name_en: Addressing AI (context, prompt, request, own evaluation)
related:
  prevents:
  - CAT.001.M-077
  - CAT.001.M-079
  - CAT.001.M-080
  see_also:
  - PD.METHOD.078
  - PD.METHOD.005
  - PD.METHOD.091
  - PD.FORM.089
  - PD.FAIL.045
  - PD.FAIL.067
  - D.195
  - D.207
  uses:
  - D.168
  - D.107
status: active
subtype: method
summary: 'One interaction with a language model as a method: your own request before
  consulting AI, the context, the prompt, the chosen precision mode, the response,
  and your own assessment with a record of what you accept and why'
type: domain-entity
---

# PD.METHOD.024 — Addressing AI

> Relation to the catalog of methods for life and work in the AI era: this card covers only Addressing AI. The main card for the catalog method **LMS.M.018**, Using AI as an Exoskeleton, is [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md). Addressing AI is a related method. The catalog keeps the details on cadence, requirements, and the dependency graph.

## Definition

Addressing AI is a method for a single interaction with a language model in which the response strengthens a person's thinking rather than replacing it. The interaction has three independent components: **context**, **prompt**, and **request**. The person formulates their own request before consulting AI and assesses the response before accepting it.

Addressing AI is NOT:
- tool selection (which AI is better or which prompt "works");
- prompt engineering as a technical skill: a prompt puts a thought into words; it does not replace the thought (D.168);
- autonomous AI agents working without human involvement;
- the general boundary between strengthening and replacing human thinking. That is the scope of LMS.M.018, described in [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md), with the distinction in [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton).

## Purpose

Without a request of their own before consulting AI and an assessment of their own afterward, the person simply accepts the first response. They get an answer, but their understanding does not change (D.107: a prosthesis instead of an exoskeleton). The method provides a repeatable sequence for one interaction and leaves a record of what the person asked, expected, received, and accepted.

## Method Components

### Components of an Interaction

| Component | What it is | What goes wrong without it | What the person does |
|---|---|---|---|
| Request | The specific question or task for this interaction. It is the shortest part and demands the most thinking. | The response is vague and does not answer a specific question. | Formulates the question in their own words before consulting AI. Asks, "Can I give a rough answer myself?" If not, the question is not yet clear. The difficulty lies in the thinking, not the wording. |
| Context | Everything the model can "see" when it responds: documents, conversation history, the system prompt, and information about the task and its constraints. | The model gives a generic answer rather than one that fits the person's situation. | Explicitly describes the situation. For complex tasks, provides context in parts and checks that the model understands each part correctly. For recurring tasks, uses persistent context, such as a system prompt or an instructions file. |
| Prompt | The role, style, format, constraints, and expectations for the response: how to answer, not what to answer. | The model responds as it normally would, rather than in the required format. | Specifies the role ("act as a critic" or "act as an editor"), format, and constraints ("include only claims you can justify"). To check their own thinking, asks, "What have I missed?" or "Which assumptions are wrong?" |

Each component can improve independently. A prompt does not create understanding where there is none (D.168).

### Request Precision Modes

| Mode | Goal | Requirements for the request and response |
|---|---|---|
| Exploratory | Broaden the range of hypotheses. | Broad terms can serve as temporary labels. Keep alternatives open rather than narrowing them down too soon. The response flags assumptions and questions that need clarification. |
| Precise | Produce a work product or make a decision. | The request names who or what it concerns, the circumstances, the expected result, who accepts it, and what work comes next. Each key claim identifies what it refers to and how to check it. Use the Unpacking a Container Word submethod to clarify broad terms ([PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md)). |

AI does not silently turn an exploratory response into a precise decision. The person makes that transition: they choose a hypothesis, specify where it applies, and run a separate check. After revisions, the person checks the final response again. A correction does not count as acceptance.

### Parts of One Interaction

| Part | What happens | How to tell it is complete |
|---|---|---|
| Own request | Before consulting AI, the person writes down what they want and their own rough answer. If the goal is to understand the subject, they record their current understanding before consulting AI, as described in [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md). | The person has written down the question and their own answer. |
| Mode | The person chooses a precision mode: exploratory or precise. | The person names the mode. |
| Context | The person prepares what the model needs to know to answer accurately. | The person explicitly describes the situation. |
| Prompt | The person sets the role, format, and constraints for the response. | The person specifies the role and format. |
| Response | The person asks the question and receives a response. | A response is available. |
| Own assessment | The person compares the response with their own answer. They identify what is correct and why, what they accept or reject, and what changes in their understanding. | The person records what they accept and why. |

**When the interaction does not work.** The person checks three things in order: whether they know what they want (request), whether they provide everything needed for an accurate answer (context), and whether they understand the domain well enough. If the answer to the last question is no, the difficulty lies in the person's understanding (D.195), not in the AI. The person develops their understanding through methods such as Systematic Slow Reading ([PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md)) or Thinking in Writing ([PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md)).

**The person and the AI environment.** The person formulates the request, chooses the mode, and assesses the response. AI answers in the specified role and format, flags assumptions in exploratory mode, and can look for weaknesses in the person's own answer on request. The AI environment stores persistent context and interaction records. Accepting the first response without assessing it does not follow this method.

## When to Use

- The person consults AI about something they are working on, and the response needs to inform their understanding or decision.
- AI responses repeatedly fall short, and the person needs to identify which component is causing the problem.

## When Not to Use

- The person deliberately delegates a routine task to AI, and their thinking does not contribute to the result. LMS.M.018 defines the boundary for this kind of delegation ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).
- The person has not yet formed their own understanding of the subject and is not ready to ask a question. See [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Own task or question | A task that needs an answer | Yes |
| Own draft answer | The answer the person writes before consulting AI | Yes |
| Context materials | Documents and information about the task | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Interaction record | The person's own question and answer before consulting AI, the chosen mode, and what they accept or reject after receiving the response, with reasons |

**Result check:** The person records their own answer before AI responds. Afterward, the record shows what changed in their understanding. The assessment gives reasons rather than just saying "I agree."

**Sign of a first application.** Before sending one request to AI, the person writes down their own question and rough answer. After receiving the response, they record what they accept and why.

## Related Methods

| Method | Relation |
|---|---|
| [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md) 25 + 25: Own Understanding First, Then AI | Before: the person records their own understanding of the subject before consulting AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton (LMS.M.018) | Related: establishes the boundary for any work with AI. AI strengthens the person's thinking; the person decides. |
| [PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md) Thinking by Speaking | In precise mode, Addressing AI uses the Unpacking a Container Word submethod. After receiving the AI response, the person checks their understanding by explaining it in their own words. |
| [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading, [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md) Thinking in Writing | Alternatives: use these when the interaction does not work because the person does not understand the domain well enough. |

## Key Distinctions

- [D.168](../01-domain-contract/01B-distinctions.md#d168-prompt-vs-thought) Prompt ≠ thought: AI reflects the thinking the person brings to the interaction (the "X-ray effect"). A poor response is a reason to check their understanding of the domain before revising the wording.
- [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton) Prosthesis ≠ exoskeleton: the same tool can strengthen or replace the person's thinking, depending on how they use it.
- [D.207](../01-domain-contract/01B-distinctions.md#d207-what-ai-equalizes-vs-what-it-does-not) What AI equalizes ≠ what it does not equalize.
- [D.195](../01-domain-contract/01B-distinctions.md#d195-problem-task-formulation-work) Problem ≠ task ≠ work formulation ≠ work: the person builds the request on this distinction.

## Forces

| Force | Tension |
|---|---|
| Response speed ↔ quality of one's own request | The person needs to formulate the question in their own words before consulting the model, but AI can produce an answer so quickly that the person may skip this step. |
| Easy access to explanations ↔ illusion of understanding | AI provides an explanation with little effort, but the person does not know whether they understand it until they assess it and explain it in their own words (M-080). |

## Distortions

| Distortion | Direction |
|---|---|
| From understanding to wording | The person can test a prompt revision immediately by asking AI again. Checking their own understanding of the domain takes an independent check and does not give an immediate result. Under time pressure, attention shifts to wording even when the real gap is in understanding. |
| From "what I think" to "what AI said" | The person focuses on the wording of the AI response and puts off their own assessment as the conversation continues. |

## Typical Failures

| Failure | CAT.001 catalog meme | Description |
|---|---|---|
| Accepting the first response | M-077 "AI will do it for me, so I do not need to learn" | The person accepts the response without assessing it and does not record what they accept or why. |
| Polishing the prompt instead of thinking | M-079 "All I need to learn is how to ask the right questions" | The person blames the wording even though they have not yet formed the question. |
| Illusion of understanding | M-080 "AI explained it, so I understand it" | The person receives an explanation but does not write down their own answer before or after it. |
| Unnoticed mode switch | — | The person accepts an exploratory response as a precise decision without choosing and checking a hypothesis. |

Related failures: [PD.FAIL.045](../05-failure-modes/PD.FAIL.045-affordance-delegation-to-ai.md), Affordance Delegation to AI; [PD.FAIL.067](../05-failure-modes/PD.FAIL.067-five-structural-nodes-of-learning-disruption.md), Five Structural Nodes of Adult Learning Disruption.

## Basis and Status

**Status:** `current`.

**Basis:** Two 2025 posts by the program author: No. 41 (16 July 2025), "Key Elements of Interaction," describes context, prompt, and request as three elements of working with a language model. No. 45 (18 August 2025), "Talking with an LLM," describes ontological clarity as a condition for productive work. Whether the method transfers to participants in the Personal Development (LR) program remains a hypothesis to test against interaction records. The card has not been checked against the principles.

**Sources (not evidence of effectiveness):**
- Post No. 50 (2 October 2025), "When AI Stops Being a Tool": the evolution of AI and the person's "grammar of freedom" when acting.
- Post No. 54 (10 October 2025), "AI Is Eating Professions": AI displaces applied professions, increasing the need for transdisciplinary knowledge.
- Post No. 60 (3 November 2025), "Comparing Humans and LLMs": high human entropy versus low LLM entropy, and how systems literacy helps manage variety.
- Post No. 68 (15 December 2025), "AI Will Not Save Your Career": AI as an amplifier and mirror of thinking, and the learner–professor–team architecture. See [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) for the ladder of modes.
- Andrej Karpathy on "vibe coding" (2025): team mode as a norm for developers, with a risk of losing authorship without a human decision gate.
- Simon Willison on "vibe coding vs understanding" (2025): where the exoskeleton boundary lies when writing code.

**Review criterion:** Revisit the method if evidence shows that accepting an AI response without first forming one's own answer or assessing the response afterward does not reduce the person's understanding of the domain.

---

> 23 July 2026 — The card gained sections on Forces and distortions. On 11 December 2026, the card was narrowed to Addressing AI. The exoskeleton boundary is now in Using AI as an Exoskeleton. The model as a mirror of worldview is covered in D.168, and AI as an equalizer in D.207. The learner → professor → team modes and their links to the Personal Development stages are covered in [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md). Unpacking a Container Word is covered in PD.METHOD.005.

> 15 December 2026 — The author confirmed the text.

> 16 December 2026 — The references for LMS.M.018 changed to PD.METHOD.091. The confirmed text was otherwise unchanged.
> 16 December 2026 — The author confirmed the edits.

