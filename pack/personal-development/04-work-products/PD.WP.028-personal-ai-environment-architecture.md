---
id: PD.WP.028
name: Personal AI Environment Architecture Diagram
aliases:
- Personal AI Environment Architecture
name_en: Personal AI Environment Architecture
type: work-product
status: draft
summary: Describes how your AI environment is organized and where its boundaries lie.
  It shows how assistants, knowledge, memory, and tools connect, what each is responsible
  for, and how the environment changes.
created: 2026-12-16
last_updated: 2026-12-28
source: LR.WPP.03
related:
  see_also:
  - PD.METHOD.091
  - DP.M.005
  - PD.FORM.139
---

# [PD.WP.028] Personal AI Environment Architecture Diagram

## Definition

Describes how your AI environment is organized and where its boundaries lie. It shows how assistants, knowledge, memory, and tools connect, what each is responsible for, and how the environment changes.

## How to create and use it

The pack does not describe a method for creating the diagram. Use [ArchGate (DP.M.005)](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.M.005-archgate.md) to assess decisions about how to organize the environment. Document each decision in an Architecture Decision Record (PD.WP.030). [Using AI as an Exoskeleton (PD.METHOD.091)](../03-methods/PD.METHOD.091-ai-as-exoskeleton.md) provides work scenarios.

Present the diagram when your mastery is assessed against the Personal Development (LR) program model. This card defines how to tell whether the work product is ready. The conditions for awarding a stage are documented separately.

## Readiness criteria

- The diagram shows the environment's boundaries and how its components connect. It shows where inputs, work state, and results are stored.
- For one scenario, the diagram traces the path from the person's intent to the result and its verification. It identifies where the decision is made and under what conditions work can resume.
- For a significant change, the diagram identifies the original constraint, the affected connections, and how to verify the result.

## Related descriptions

- The Personal AI Environment Passport (PD.WP.027) describes how you currently work with the environment and serves as input to the diagram. A separate Architecture Decision Record (PD.WP.030) documents the rationale for the choice.

> On 28 December 2026, the author approved the new name and confirmed that the pack does not describe a method for creating the diagram.

