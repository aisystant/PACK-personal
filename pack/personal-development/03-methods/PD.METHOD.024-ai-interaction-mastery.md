---
catalog_code: LMS.M.018
created: 2026-05-04
epistemic_stage: formed
id: PD.METHOD.024
last_updated: 2026-12-16
name: Addressing AI
name_en: Addressing AI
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
summary: 'One interaction with a language model as a method for a person to use: their
  own request before consulting AI, context, prompt, chosen precision mode, response,
  and their own assessment of what they accept and why'
type: domain-entity
---

# PD.METHOD.024 — Addressing AI

> Relation to the catalog of lifestyle and work methods for the AI era: this card covers only Addressing AI. The main card for catalog method **LMS.M.018**, Using AI as an Exoskeleton, is [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md). Addressing AI is a related method. The catalog itself holds the catalog view: cadence, requirement, and dependency graph.

## Definition

Addressing AI is a method for making one request to a language model so that the response supports the person's thinking rather than replacing it. The interaction has three independent components: **context**, **prompt**, and **request**. The person frames the interaction with two actions: they formulate their own request before consulting AI, and they assess the response themselves before accepting it.

Addressing AI is NOT:
- choosing a tool (which AI is better or which prompt “works”);
- prompt engineering as a technical skill: a prompt expresses thought; it does not replace it (D.168);
- work by autonomous AI agents without human involvement;
- the general boundary between supporting and replacing thought. That boundary belongs to LMS.M.018. See the main card [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) and the distinction [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton).

## Purpose

Without a request of their own before consulting AI and an assessment of their own afterward, the person simply takes the first answer. They get a response, but their understanding does not change (D.107, a prosthesis instead of an exoskeleton). The method provides a repeatable sequence for one interaction and leaves a record of what the person asked, expected, received, and accepted.

## Method Components

### Components of an Interaction

| Component | What it is | What goes wrong without it | What the person does |
|---|---|---|---|
| Request | The specific question or task for this interaction. It is the shortest part and takes the most thought. | The response is vague and does not answer a specific question. | State the question in your own words before consulting AI. Ask: “Can I give a rough answer myself?” If not, the question is not yet clear in your mind. The difficulty is with the thinking, not the wording. |
| Context | Everything the model “sees” when it responds: documents, conversation history, the system prompt, and information about the task and its constraints. | The model answers a generic question rather than addressing your situation. | Describe the situation explicitly. For complex tasks, give the context in parts and check that the model understands each part correctly. For recurring tasks, use stable context such as a system prompt or an instruction file. |
| Prompt | The role, style, format, constraints, and expectations for the response: how to answer, not what to answer. | The model responds as it normally does, not in the format you need. | Specify the role (“act as a critic,” “act as an editor”), format, and constraints (“include only what you can justify”). To check your thinking, ask “What have I missed?” or “Which assumptions are wrong?” |

You can improve each component separately. A prompt does not create understanding where there is none (D.168).

### Request Precision Modes

| Mode | Purpose | What the request and response require |
|---|---|---|
| Exploratory | Broaden the range of hypotheses. | Use broad terms as temporary labels and keep alternatives open. The response flags assumptions and points that need clarification. |
| Precise | Produce a work product or make a decision. | The request identifies the subject, circumstances, expected result, who accepts it, and what work comes next. For each key claim, identify what it refers to and how to check it. Clarify broad terms with the Unpacking a Container Word submethod ([PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md)). |

AI does not silently turn an exploratory response into a precise decision. The person makes that transition: they choose a hypothesis, state when it applies, and run a separate check. After the response is revised to address feedback, the person checks it again. A revision does not count as acceptance.

### Parts of One Interaction

| Part | What happens | How to tell it is complete |
|---|---|---|
| Own request | Before consulting AI, the person writes what they want to get and their own rough answer. If the goal is to understand the subject, they write down their own understanding first, following [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md). | The person has written down the question and their own answer. |
| Mode | The person chooses a precision mode: exploratory or precise. | The person names the mode. |
| Context | The person prepares what the model needs to know to answer accurately. | The person explicitly describes the situation. |
| Prompt | The person specifies the role, format, and constraints for the response. | The person specifies the role and format. |
| Response | The person asks the question and receives a response. | The model provides a response. |
| Own assessment | The person compares the response with their own answer. They identify what is correct and why, what they accept or reject, and what they change in their understanding. | The person records what they accept and why. |

**When the interaction does not work.** Check three things in order: whether you know what you want to get (request), whether you have provided everything the model needs for an accurate response (context), and whether you understand the domain well enough. If the answer to the last question is “no,” the difficulty is not an AI defect (D.195). Develop your understanding, for example through Systematic Slow Reading ([PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md)) or Thinking in Writing ([PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md)).

**The person and the AI environment.** The person formulates the request, chooses the mode, and assesses the response. AI responds in the specified role and format, flags assumptions in exploratory mode, and can look for weak points in the person's answer on request. The AI environment stores stable context and interaction records. Taking the first answer without assessing it yourself is not this method.

## When to Apply

- The person consults AI on a matter of their own, and the response should affect their understanding or decision.
- AI responses repeatedly fall short, and the person needs to identify which component is failing.

## When Not to Apply

- The person deliberately delegates routine execution to AI, and their own thinking does not form part of the result. For the boundary of that delegation, see LMS.M.018 ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).
- The person does not yet understand the subject well enough to ask a question. See [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| A matter or question of your own | A task that needs an answer | Yes |
| Your own answer | A rough answer you write before consulting AI | Yes |
| Context materials | Documents and information about the task | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Interaction record | Your question and your own answer before consulting AI, the mode you choose, and what you accept or reject after reading the response, with reasons |

**Check the result:** The person writes their own answer before receiving the AI response. Afterward, the record shows what changes in their understanding. Their assessment gives reasons rather than just saying “I agree.”

**First-use indicator.** Before making one request to AI, the person writes down their own question and rough answer. After receiving the response, they record what they accept and why.

## Related Methods

| Method | Relation |
|---|---|
| [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md) 25 + 25: Own Understanding First, Then AI | Before: write down your own understanding of the subject before consulting AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton (LMS.M.018) | Related: “AI supports the thinking; the person decides” is the boundary for any work with AI. |
| [PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md) Thinking by Speaking | In precise mode, use the Unpacking a Container Word submethod. After receiving the response, explain it aloud in your own words to check your understanding. |
| [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading, [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md) Thinking in Writing | Instead: use these when the interaction fails because you do not understand the domain well enough. |

## Key Distinctions

- [D.168](../01-domain-contract/01B-distinctions.md#d168-prompt-vs-thought) Prompt ≠ thought: AI reflects the thinking you bring to it (the “X-ray effect”). If the response is poor, check your understanding of the domain before changing the wording.
- [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton) Prosthesis ≠ exoskeleton: the same tool can support or replace your thinking, depending on how you use it.
- [D.207](../01-domain-contract/01B-distinctions.md#d207-what-ai-equalizes-vs-what-it-does-not) What AI equalizes ≠ what it does not equalize.
- [D.195](../01-domain-contract/01B-distinctions.md#d195-problem-task-formulation-work) Problem ≠ task ≠ work formulation ≠ work: build the request on this distinction.

## Forces

| Force | Tension |
|---|---|
| Response speed ↔ quality of your request | The method calls for writing the question in your own words before consulting the model. Because AI can produce some answer so quickly, it is tempting to skip that step. |
| Easy access to explanations ↔ illusion of understanding | AI provides explanations with little effort on your part. But the feeling that you understand remains untested until you assess the explanation and restate it in your own words (M-080). |

## Distortions

| Distortion | Direction |
|---|---|
| From understanding to wording | You can test a prompt edit immediately by asking AI again. Checking your own understanding of the domain takes independent verification and does not give an immediate result. Under time pressure, attention shifts to wording even when the gap is in your understanding. |
| From “what I think” to “what AI said” | Attention shifts to the wording of the AI response. As the conversation continues, you put off making your own assessment. |

## Typical Failure Modes

| Failure mode | CAT.001 catalog meme | Description |
|---|---|---|
| Taking the first answer | M-077 “AI will do it for me, so I do not need to learn” | The person accepts the response without assessing it and leaves no record of what they accepted or why. |
| Polishing the prompt instead of thinking | M-079 “All I need is to learn how to ask questions correctly” | The person blames the wording even though they have not yet formed the question. |
| Illusion of understanding | M-080 “AI explained it, so I understand it” | The person receives an explanation but does not write down their own answer before or after it. |
| Unnoticed mode switch | — | The person treats an exploratory response as a precise decision without choosing a hypothesis or checking it. |

Related failure modes: [PD.FAIL.045](../05-failure-modes/PD.FAIL.045-affordance-delegation-to-ai.md) Affordance Delegation to AI and [PD.FAIL.067](../05-failure-modes/PD.FAIL.067-five-structural-nodes-of-learning-disruption.md) Five Structural Nodes of Adult Learning Disruption.

## Basis and Status

**Status:** `current`.

**Basis:** Two posts by the program author in 2025: No. 41 (16 July 2025), “Key Elements of Interaction,” identifies context, prompt, and request as three elements of working with a language model. No. 45 (18 August 2025), “Talking with an LLM,” presents ontological clarity as a condition for productive work. Whether the method transfers to participants in the personal development program is a hypothesis to test against their interaction records. No check against the principles has been performed.

**Sources (background, not evidence of an effect):**
- Post No. 50 (2 October 2025), “When AI Stops Being a Tool”: the evolution of AI and the “grammar of freedom” of the person acting.
- Post No. 54 (10 October 2025), “AI Is Eating Professions”: as AI displaces applied professions, transdisciplinary knowledge becomes necessary.
- Post No. 60 (3 November 2025), “Comparing Humans and LLMs”: humans have higher entropy than LLMs; systems literacy helps manage that variety.
- Post No. 68 (15 December 2025), “AI Will Not Save Your Career”: AI as an amplifier or mirror of thought; the learner–professor–team architecture (see the mode ladder in [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md)).
- Andrej Karpathy on “vibe coding” (2025): team mode as the norm for developers and the risk of losing authorship without a human decision gate.
- Simon Willison on “vibe coding vs understanding” (2025): the exoskeleton boundary in writing code.

**Revisit criterion:** Revisit the method if evidence shows that accepting an AI response without writing your own answer first or assessing the response afterward does not reduce your understanding of the domain.

---

> On 23 July 2026, the card gained sections on Forces and Distortions. On 11 December 2026, the card was split and retained only Addressing AI. The exoskeleton boundary moved to EM.METHOD.009 in the engineering management pack. The model as a mirror of worldview moved to D.168, and AI as an equalizer moved to D.207. The learner → professor → team modes and their relation to the stages of Personal Development (LR) moved to [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md). Unpacking a Container Word is now referenced through PD.METHOD.005. The card dropped the unsupported “95% of users” claim, the “result = thinking × AI” formula, and an unlinked reference to Anthropic documentation titled “Claude as exoskeleton.” Memes M-077, M-079, and M-080 stayed in Typical Failure Modes; M-078 moved to D.207 and M-081 to PD.FORM.089 §14.

> On 15 December 2026, the author confirmed the text.

> On 16 December 2026, references to LMS.M.018 changed from EM.METHOD.009 in the engineering management pack to PD.METHOD.091. The confirmed text did not otherwise change.
> On 16 December 2026, the author confirmed the edits.

