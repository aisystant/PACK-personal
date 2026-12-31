---
created: 2026-12-28
id: PD.WP.055
last_updated: 2026-12-28
name: Personal AI Agents Team
name_en: Personal AI Agents Team
related:
  see_also:
  - PD.WP.027
  - PD.WP.028
  - PD.WP.052
  - DP.M.644
status: active
summary: Several operational AI agents with different roles carry out tasks for a
  person and pass results to one another under that person's direction.
type: work-product
---

# [PD.WP.055] Personal AI Agents Team

## Definition

Several operational AI agents with different roles carry out tasks for a person and pass results to one another under that person's direction. The work product is a functioning system. The agent cards and a record of one joint task show that the system works.

## How to set it up and use it

Use the [Multi-Agent Mode Selection (DP.M.644)](https://github.com/aisystant/PACK-digital-platform/blob/main/pack/digital-platform/03-methods/DP.M.644-multi-agent-mode-choice.md) method to choose how the agents work together.

## Agent card fields

| Field | Content |
|---|---|
| Agent role | What the agent is responsible for |
| Assignment | What the agent receives as input and produces as output |
| Permissions | What the agent can read, change, and send |
| Handoff | Who receives the result and in what format |
| Review | Who accepts the result and which decision remains with the person |

## Readiness criteria

- At least two agents complete one real task, and one agent uses another agent's result.
- For each agent, the card identifies its role, its permissions, and who accepts its result.
- The team tests stopping and resuming on a real task: it resumes from the saved point without redoing accepted work.

## Related descriptions

- The Personal AI Environment Architecture Diagram (PD.WP.028) shows how the environment in which the team operates is organized.

