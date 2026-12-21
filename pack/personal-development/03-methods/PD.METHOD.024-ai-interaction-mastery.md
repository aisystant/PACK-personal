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
summary: 'A method for making a single request to a language model: write your own
  request before consulting AI, provide context and a prompt, choose a precision mode,
  and assess the response yourself. Record what you accept and why.'
type: domain-entity
---

# PD.METHOD.024 — Addressing AI

> Relation to the catalog of methods for life and work in the AI era: this card covers only Addressing AI. The main card for catalog method **LMS.M.018**, Using AI as an Exoskeleton, is [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md). Addressing AI is a neighboring method. The catalog itself defines the method's place in the sequence, why it is needed, and how it fits into the dependency graph.

## Definition

Addressing AI is a method for making a single request to a language model so that the response strengthens the person's thinking rather than replacing it. The interaction has three independent components: **context**, **prompt**, and **request**. Two actions by the person frame the interaction: they formulate their own request before consulting AI and assess the response themselves before accepting it.

Addressing AI is NOT:
- choosing a tool (which AI is better or which prompt “works”);
- prompt engineering as a technical Skill: the prompt expresses thought rather than replacing it (D.168);
- work by autonomous AI agents without human involvement;
- a general method for drawing the line between strengthening and replacing thought. That is LMS.M.018, Using AI as an Exoskeleton, described in [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md), with the Distinction in [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton).

## Purpose

Without their own request before consulting AI and their own Assessment afterward, the person simply accepts the first response. They receive an answer, but their Understanding does not change (D.107, a prosthesis instead of an Exoskeleton). The Method provides a repeatable sequence for one interaction. It leaves a record of what the person asked, expected, received, and accepted.

## Method Components

### Components of the Interaction

| Component | What it is | What goes wrong without it | What the person does |
|---|---|---|---|
| Request | The specific question or task for this interaction. It is the shortest part and requires the most thought. | The response is vague and does not answer a specific question. | Formulates the question in their own words before consulting AI and asks: “Can I give a rough answer myself?” If not, the question has not taken shape. The difficulty is with the thinking, not the wording. |
| Context | Everything the model “sees” when responding: documents, conversation history, the system prompt, and information about the task and its Constraints. | The model answers a generic question instead of addressing the person's situation. | Describes the situation explicitly. For complex tasks, provides Context in parts and checks that the model understands each part correctly. For recurring tasks, uses persistent Context, such as a system prompt or an instruction file. |
| Prompt | The Role, style, format, Constraints, and expectations for the response: how to answer, not what to answer. | The model answers as usual rather than in the required format. | Specifies the Role (“You are a critic,” “You are an editor”), format, and Constraints (“Include only what you can justify”). To check their thinking, asks “What have I overlooked?” or “Which Assumptions are wrong?” |

The person can improve each Component separately. A prompt does not create Understanding where there is none (D.168).

### Request Precision Modes

| Mode | Goal | Requirements for the request and response |
|---|---|---|
| Exploratory | Broaden the range of hypotheses. | Broad terms can serve as temporary labels. Keep alternatives open. The response flags Assumptions and questions that need clarification. |
| Precise | Produce a Work Product or make a decision. | The request names the actor, the circumstances, the expected result, who accepts it, and what work follows. Each key claim identifies what it applies to and how to check it. Use the Unpacking a Container Word submethod to clarify broad terms ([PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md)). |

AI does not silently turn an Exploratory response into a Precise decision. The person makes that transition: they choose a hypothesis, specify the conditions under which it applies, and run a separate check. After revisions, the person checks the final response again. Making the revisions does not mean the response is accepted.

### Parts of a Single Interaction

| Part | What happens | How to tell it is complete |
|---|---|---|
| Own request | Before consulting AI, the person writes down what they want and their own rough answer. If the goal is to understand the subject, they record their own Understanding before consulting AI, as described in [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md). | The person has a written question and their own draft answer. |
| Mode | The person chooses a precision mode: Exploratory or Precise. | The person names the mode. |
| Context | The person prepares what the model needs to know to answer accurately. | The person states the situation explicitly. |
| Prompt | The person specifies the Role, format, and Constraints for the response. | The person specifies the Role and format. |
| Response | The person asks the question and receives a response. | The person has a response. |
| Own Assessment | The person compares the response with their own answer. They decide what is correct and on what grounds, what to accept or reject, and what to change in their Understanding. | The person records what they accept and why. |

**When the interaction does not work.** The person checks three things in order: Is it clear what they want (request)? Did they provide everything the model needs for an accurate answer (Context)? Do they understand the Domain well enough? If the answer to the last question is “no,” the difficulty is not a defect in AI (D.195). The person needs to develop their Understanding, for example through [Systematic Slow Reading](PD.METHOD.003-systematic-slow-reading.md) or [Thinking in Writing](PD.METHOD.004-thinking-in-writing.md).

**The person and the AI Environment.** The person formulates the request, chooses the mode, and assesses the response. AI answers in the specified Role and format. In Exploratory mode, it flags Assumptions. It can also look for weak points in the person's own answer if asked. The AI Environment stores persistent Context and Interaction Records. Accepting the first response without assessing it is not part of this Method.

## When to Apply

- The person is working on a matter of their own and needs the AI response to inform their Understanding or a decision.
- AI responses repeatedly fall short, and the person needs to identify which Component is failing.

## When Not to Apply

- The person deliberately delegates routine execution to AI, and the result does not depend on their own thinking. Using AI as an Exoskeleton (LMS.M.018) defines the limits of that delegation ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).
- The person does not yet understand the subject well enough to ask a question. See [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md).

## Inputs

| Input | Description | Required? |
|---|---|---|
| Own matter or question | A task that needs an answer | Yes |
| Own draft answer | The person's answer, written before consulting AI | Yes |
| Context materials | Documents and information about the task | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Interaction Record | The person's own question and draft answer before consulting AI; the chosen mode; and, after the response, what the person accepts, what they reject, and why |

**Checking the result:** The person records their own answer before AI responds. Afterward, the record shows what changes in the person's Understanding. The Assessment gives reasons rather than just saying “I agree.”

**Sign of first use.** Before making one request to AI, the person writes down their own question and rough answer. After receiving the response, they record what they accept and why.

## Related Methods

| Method | Relation |
|---|---|
| [PD.METHOD.078](PD.METHOD.078-own-understanding-before-ai.md) 25 + 25: Own Understanding First, Then AI | Before: record your own Understanding of the subject before consulting AI. |
| [PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md) Using AI as an Exoskeleton (LMS.M.018) | Neighboring: defines the boundary for any work with AI: AI strengthens thinking, but the person decides. |
| [PD.METHOD.005](PD.METHOD.005-thinking-by-speaking.md) Thinking by Speaking | Precise mode uses the Unpacking a Container Word submethod. After AI responds, speaking serves as a check: “Explain it in your own words.” |
| [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading, [PD.METHOD.004](PD.METHOD.004-thinking-in-writing.md) Thinking in Writing | Instead: use these when the interaction fails because the person does not understand the Domain well enough. |

## Key Distinctions

- [D.168](../01-domain-contract/01B-distinctions.md#d168-prompt-vs-thought) Prompt ≠ thought: AI reflects what the person brings to it (the “X-ray effect”). A poor response is a reason to examine the person's Understanding of the Domain before revising the wording.
- [D.107](../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton) Prosthesis ≠ Exoskeleton: the same tool can strengthen or replace thinking, depending on how the person uses it.
- [D.207](../01-domain-contract/01B-distinctions.md#d207-what-ai-equalizes-vs-what-it-does-not) What AI equalizes ≠ what it does not equalize.
- [D.195](../01-domain-contract/01B-distinctions.md#d195-problem-task-formulation-work) Problem ≠ task ≠ work formulation ≠ work: the person builds the request on this Distinction.

## Strengths

| Strength | Tension |
|---|---|
| Response speed ↔ quality of the person's own request | The person needs to put the question in their own words before consulting the model. Because AI can produce an answer so quickly, it is tempting to skip that step. |
| Ease of getting an explanation ↔ illusion of Understanding | AI gives an explanation with little effort from the person. But “I understand” remains untested until the person assesses the explanation and restates it in their own words (M-080). |

## Distortions

| Distortion | Direction |
|---|---|
| From Understanding to wording | The person can revise a prompt and immediately get another response. Checking their own Understanding of the Domain requires an independent check and takes longer. Under time pressure, they focus on wording even when the real gap is in Understanding. |
| From “what I think” to “what AI said” | The person focuses on how AI phrases its response and keeps the conversation going instead of assessing the answer. |

## Typical Failures

| Failure | Meme in catalog CAT.001 | Description |
|---|---|---|
| Accepting the first response | M-077 “AI will do it for me, so I do not need to learn” | The person accepts the response without assessing it and leaves no record of what they accept or why. |
| Polishing the prompt instead of thinking | M-079 “All I need to learn is how to ask questions properly” | The person blames the wording even though the question itself has not taken shape. |
| Illusion of Understanding | M-080 “AI explained it, so I understand it” | The person receives an explanation but writes down no answer of their own, either before or after. |
| Switching modes without noticing | — | The person accepts an Exploratory response as a Precise decision without choosing and testing a hypothesis. |

Related failures: [PD.FAIL.045](../05-failure-modes/PD.FAIL.045-affordance-delegation-to-ai.md) Affordance Delegation to AI, [PD.FAIL.067](../05-failure-modes/PD.FAIL.067-five-structural-nodes-of-learning-disruption.md) Five Structural Nodes of Adult Learning Disruption.

## Basis and Status

**Status:** `current`.

**Basis:** Two 2025 posts by the program author: no. 41 (16 July 2025), “Key Elements of Interaction,” presents Context, prompt, and request as the three elements of working with a language model. No. 45 (18 August 2025), “Talking to an LLM,” describes ontological clarity as a condition for productive interaction. Whether the Method transfers to participants in the Personal Development Program is a hypothesis to check against Interaction Records. No check against the Intelligence Development Ecosystem Principles has been made.

**Sources (references, not evidence of effectiveness):**
- Post no. 50 (2 October 2025), “When AI Stops Being a Tool,” on the evolution of AI and the “grammar of freedom” for the person acting.
- Post no. 54 (10 October 2025), “AI Eats Professions,” argues that AI displaces applied professions, creating a need for transdisciplinary skills.
- Post no. 60 (3 November 2025), “Comparing Humans and LLMs,” contrasts high human entropy with low LLM entropy and discusses managing variety through systems literacy.
- Post no. 68 (15 December 2025), “AI Will Not Save Your Career,” describes AI as an amplifier and mirror of thinking and presents the Learner–Professor–Team architecture. See [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md) for the progression of modes.
- Andrej Karpathy on “vibe coding” (2025): Team mode as the norm for developers and the risk of losing authorship without a human decision gate.
- Simon Willison on “vibe coding vs understanding” (2025): the boundary of the Exoskeleton when writing code.

**Revisit criterion:** Evidence shows that accepting an AI response without writing one's own answer first or assessing the response afterward does not reduce the person's Understanding of the Domain.

---

> On 23 July 2026, the card format gained Strengths and Distortions. On 11 December 2026, pilot decision no. 8 limited this card to Addressing AI. The material on Exoskeleton boundaries moved to EM.METHOD.009 in PACK-engineering-management. This includes signs that distinguish an Exoskeleton from a prosthesis, why the boundary does not prohibit delegation, how to maintain the boundary, and the tension between Team mode autonomy and maintaining the boundary. “The Model as a Mirror of the Worldview” moved to D.168, and “AI as an Equalizer” moved to D.207. “Three Modes: Learner → Professor → Team” and the material linking the modes to Personal Development Program stages moved to [PD.FORM.089 §14](../02-domain-entities/formalizations/PD.FORM.089-learner-rcs.md), including the stage table, transitions 2→3 and 3→4, meme M-081, and post no. 68. The card now refers to PD.METHOD.005 for Unpacking a Container Word. The unsupported “95% of users…” claim, the formula “result = thinking × AI,” and the reference to Anthropic documentation titled “Claude as exoskeleton” without a link were removed. Memes M-077, M-079, and M-080 remain under “Typical Failures.” M-078 is in D.207, and M-081 is in PD.FORM.089 §14.

> On 15 December 2026, the author confirmed the text.

> On 16 December 2026, references to LMS.M.018 changed from EM.METHOD.009 to PD.METHOD.091. The confirmed text did not otherwise change.
> On 16 December 2026, the author confirmed the edits.

