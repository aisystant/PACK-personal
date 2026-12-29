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
summary: 'A method for making a single request to a language model: formulate your
  own request before consulting AI, provide context and a prompt, choose a precision
  mode, and assess the response yourself. Record what you accept and why.'
type: domain-entity
---

# PD.METHOD.024 — Addressing AI

> Relation to the catalog of lifestyle and work methods for the AI era: this card covers only Addressing AI. The main card for catalog method **LMS.M.018**, Using AI as an Exoskeleton, is [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md). Addressing AI is a neighboring method. The catalog keeps its own view of the method, including its cadence, requirement, and dependency graph.

## Definition

Addressing AI is a method for making a single request to a language model so that the response strengthens the person's thinking rather than replacing it. The interaction has three independent components: **context**, **prompt**, and **request**. Two actions frame the interaction: the person formulates their own request before consulting AI and assesses the response themselves before accepting it.

Addressing AI is NOT:
- choosing a tool (which AI is better or which prompt "works");
- prompt engineering as a technical skill: a prompt gives thought an external form. It does not replace thought (D.168);
- autonomous AI agents working without human involvement;
- the general boundary between strengthening and replacing thinking. That boundary belongs to LMS.M.018, described in [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) and captured in distinction [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton).

## Purpose

Without a request of their own before consulting AI and an assessment of their own afterward, the person simply accepts the first response. They get an answer, but their understanding does not change (D.107: a prosthesis instead of an exoskeleton). The method provides a repeatable sequence for one interaction and leaves a record of what the person asked, what they expected, what they received, and what they accepted.

## Method components

### Components of the interaction

| Component | What it is | What goes wrong without it | What the person does |
|---|---|---|---|
| Request | The specific question or task for this interaction. It is the shortest part and requires the most thought. | The response is vague and does not answer a specific question. | Formulate the question in your own words before consulting AI. Ask yourself: "Can I give a rough answer myself?" If not, the question has not taken shape yet. The difficulty is in the thinking, not the wording. |
| Context | Everything the model "sees" when it responds: documents, conversation history, the system prompt, and information about the task and its constraints. | The model answers a generic question rather than addressing the person's situation. | State the situation explicitly. For complex tasks, provide context in parts and check that the model understands each part. For recurring tasks, use stable context, such as a system prompt or an instructions file. |
| Prompt | The role, style, format, constraints, and expectations for the response: how to answer, not what to answer. | The model gives its usual response rather than using the format you need. | Specify a role ("act as a critic" or "act as an editor"), a format, and constraints ("include only what you can justify"). To check your thinking, ask "What did I miss?" or "Which assumptions are wrong?" |

You can improve each component separately. A prompt does not create understanding where there is none (D.168).

### Request precision modes

| Mode | Goal | What the request and response must do |
|---|---|---|
| Exploratory | Broaden the range of hypotheses. | Broad terms can serve as temporary labels. Keep alternatives open instead of narrowing them down too soon. The response flags assumptions and questions that need clarification. |
| Precise | Produce a work product or make a decision. | The request identifies who or what it concerns, the circumstances, the expected result, who accepts it, and what work comes next. Each key claim identifies what it applies to and how to check it. Use the Unpacking a Catch-All Term submethod ([PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md)) to clarify broad terms. |

AI does not silently turn an exploratory response into a precise decision. The person makes that transition: they choose a hypothesis, state the conditions under which it applies, and run a separate check. After the model addresses feedback, the person checks the final response again. A revision does not count as acceptance.

### Parts of a single interaction

| Part | What happens | How to tell it is complete |
|---|---|---|
| Own request | Before consulting AI, the person writes down what they want to get and their own rough answer. If the goal is to understand a subject, they record their current understanding before consulting AI, following [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md). | The person has written down the question and their own answer. |
| Mode | The person chooses a precision mode: exploratory or precise. | The person names the mode. |
| Context | The person prepares the information the model needs to answer accurately. | The person states the situation explicitly. |
| Prompt | The person sets the role, format, and constraints for the response. | The person specifies the role and format. |
| Response | The person asks the question and receives a response. | The person has a response. |
| Own assessment | The person compares the response with their own answer. They identify what is correct and on what grounds, what they accept or reject, and what changes in their understanding. | The person records what they accept and why. |

**When the interaction does not work.** The person checks three things in order: whether they know what they want to get (request), whether they provide everything the model needs to answer accurately (context), and whether they understand the domain well enough themselves. If the answer to the last question is "no," the issue is not a defect in the AI. The person needs to develop their understanding (D.195), for example through reading ([PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md)) or writing ([PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md)).

**The person and the AI environment.** The person formulates the request, chooses the mode, and assesses the response. AI answers in the specified role and format, flags assumptions in exploratory mode, and can look for weak points in the person's answer if asked. The AI environment stores stable context and interaction records. Accepting the first response without assessing it yourself is not this method.

## When to apply

- A person consults AI about something they are working on, and the response needs to inform their understanding or decision.
- AI responses repeatedly fall short, and the person needs to identify which component is failing.

## When not to apply

- The person deliberately delegates routine execution to AI, and their own thinking is not part of the result. LMS.M.018 defines the boundary for this delegation ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).
- The person has not yet formed their own understanding of the subject, so it is too early to ask the question. See [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Own task or question | Something the person needs an answer for. | Yes |
| Own answer | The person's answer, written before consulting AI. | Yes |
| Context materials | Documents and information about the task. | No |

## Result and how to check it

| Output | Description |
|---|---|
| Interaction record | The person's own question and answer from before they consult AI, the mode they choose, and what they accept or reject after seeing the response, with reasons. |

**Result check:** The person records their own answer before AI responds. Afterward, the record shows what changes in their understanding. The assessment gives reasons rather than just saying "I agree."

**Sign of first use.** Before making a single request to AI, the person writes down their own question and rough answer. Afterward, they record what they accept and why.

## Related methods

| Method | Relation |
|---|---|
| [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md) 25 + 25: Own Understanding First, Then AI | Before: record your own understanding of the subject before consulting AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton (LMS.M.018) | Neighboring method: "AI strengthens thinking, the person decides" sets the boundary for any work with AI. |
| [PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md) Thinking by Speaking | Addressing AI uses the Unpacking a Catch-All Term submethod in precise mode. After AI responds, explain the answer aloud in your own words to check your understanding. |
| [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading, [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md) Thinking in Writing | Instead: use these methods when the interaction does not work because you do not understand the domain well enough. |

## Key distinctions

- [D.168](../01-domain-contract/01B-distinctions.md#d168-prompt-vs-thought) Prompt ≠ thought: AI reflects what you bring to it (the "X-ray effect"). If the response is poor, check your understanding of the domain before revising the wording.
- [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton) Prosthesis ≠ exoskeleton: the same tool can strengthen or replace thinking, depending on how the person addresses it.
- [D.207](../01-domain-contract/01B-distinctions.md#d207-what-ai-equalizes-vs-what-it-does-not) What AI equalizes ≠ what it does not equalize.
- [D.195](../01-domain-contract/01B-distinctions.md#d195-problem-task-formulation-work) Problem ≠ task ≠ formulation of work ≠ work: this distinction guides how you formulate the request.

## Forces

| Force | Tension |
|---|---|
| Response speed ↔ quality of your own request | The method requires you to formulate the question in your own words before consulting the model. AI can give you some kind of answer so quickly that it is tempting to skip that step. |
| Easy access to an explanation ↔ illusion of understanding | AI provides an explanation with little effort on your part. But until you assess it and explain it in your own words, you have not checked whether you understand it (M-080). |

## Distortions

| Distortion | Direction |
|---|---|
| From understanding to wording | You can test a prompt revision immediately by getting a new response from AI. Checking your understanding of the domain requires an independent check and takes longer. Under time pressure, attention shifts to wording even when the gap is in understanding. |
| From "what I think" to "what AI said" | The person focuses on the wording of the AI response and keeps the conversation going instead of stopping to assess it. |

## Typical failures

| Failure | CAT.001 catalog meme | Description |
|---|---|---|
| Accepting the first response | M-077 "AI will do it for me, so I do not need to learn" | The person accepts the response without assessing it. There is no record of what they accept and why. |
| Polishing the prompt instead of thinking | M-079 "You just need to learn how to ask questions properly" | The person blames the wording, even though the question has not taken shape yet. |
| Illusion of understanding | M-080 "AI explained it, so I understand it" | The person gets an explanation but does not write down their own answer before or after receiving it. |
| Unnoticed mode switch | — | The person accepts an exploratory response as a precise decision without choosing and checking a hypothesis. |

Related failures: [PD.FAIL.045](../05-failure-modes/PD.FAIL.045-affordance-delegation-to-ai.md) Affordance Delegation to AI, [PD.FAIL.067](../05-failure-modes/PD.FAIL.067-five-structural-nodes-of-learning-disruption.md) Five Structural Nodes of Adult Learning Disruption.

## Basis and status

**Status:** `current`.

**Basis:** Two posts by the program author: No. 41 (16 July 2025), "Key Elements of Interaction," identifies context, prompt, and request as the three elements of working with a language model. No. 45 (18 August 2025), "Talking to an LLM," presents ontological clarity as a condition for productive interaction. Whether the method transfers to participants in the Personal Development (LR) program is a hypothesis to test against interaction records. No check against the principles has been completed.

**Sources (background, not evidence of effectiveness):**
- Post No. 50 (2 October 2025), "When AI Stops Being a Tool": the evolution of AI and the "grammar of freedom" of the person acting.
- Post No. 54 (10 October 2025), "AI Is Eating Professions": AI displaces applied professions, creating a need for transdisciplinary knowledge.
- Post No. 60 (3 November 2025), "Comparing Humans and LLMs": humans have high entropy and LLMs have low entropy. Systems literacy helps manage that variety.
- Post No. 68 (15 December 2025), "AI Will Not Save Your Career": AI as an amplifier and mirror of thinking, and the learner–professor–team architecture (see the ladder of modes in [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)).
- Andrej Karpathy on "vibe coding" (2025): team mode as the norm for developers and the risk of losing authorship without a human decision gate.
- Simon Willison on "vibe coding vs understanding" (2025): the exoskeleton boundary when writing code.

**Revisit criterion:** Revisit this method if evidence shows that accepting an AI response without first writing your own answer and assessing the response afterward does not reduce your understanding of the domain.

---

> 23 July 2026 — The card gained sections on Forces and distortions. On 11 December 2026, the pilot decided to limit this card to Addressing AI. "The Exoskeleton Boundary" moved to EM.METHOD.009. "The Model as a Mirror of Worldview" moved to D.168, and "AI as an Equalizer" moved to D.207. "Three Modes: Learner → Professor → Team" and the material on Personal Development (LR) stages moved to [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md). The card links to PD.METHOD.005 for Unpacking a Catch-All Term. Unsupported claims and an unlinked reference to Anthropic documentation were removed. The typical failures section retains M-077, M-079, and M-080. D.207 covers M-078, and PD.FORM.089 §14 covers M-081.

> 15 December 2026 — The program author confirmed the text.

> 16 December 2026 — References to LMS.M.018 switched from EM.METHOD.009 to PD.METHOD.091. The confirmed text did not change.
> 16 December 2026 — The program author confirmed the edits.

