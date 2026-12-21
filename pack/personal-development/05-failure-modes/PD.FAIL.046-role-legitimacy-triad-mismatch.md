---
category: role-confusion
created: 2026-03-09
id: PD.FAIL.046
last_updated: 2026-03-09
name: Role Legitimacy Triad Mismatch
related:
  applies_to:
  - PD.ROLE.001
  - PD.STATE.007
  violates:
  - PD.D.098
severity: moderate
status: active
summary: When the three sources of role legitimacy (self-appointment, recognition
  by others, and formal assignment) do not align, the result is conflict, status struggles,
  and ineffective management.
type: structural-error
---

# [PD.FAIL.046] Role Legitimacy Triad Mismatch

---

## Definition

A Role can be active in three ways: an agent claims it, others recognize the agent as its holder, or an organization formally assigns it [D.098]. When an agent fails to distinguish these sources, role management breaks down. Agents make decisions without authority, exercise authority without Competency, or fail to recognize Competency in others.

---

## Error Type

**Type**: `structural-error` — a mismatch among the sources of role legitimacy

---

## Detection Test

| Symptom | Example |
|---------|---------|
| Authority without recognition | The agent says, "I am the leader!" but nobody follows |
| Recognition without formal backing | Others respect the agent, but the hierarchy blocks them from acting |
| Formal assignment without Competency | The title holder cannot deliver Work Products |
| Status struggles | Multiple agents claim the same Role |
| Impostor syndrome | Others recognize the agent and the organization assigns them the Role, but the agent does not accept it |

**Test question**: For a given Role, can the agent name all three sources of legitimacy and say which ones are present? If not, confusion is likely.

---

## The Three Sources

| Source | Basis | Without it |
|--------|-------|-----------|
| **Self-declared** | The agent claims the Role | No ownership or initiative |
| **Recognized** | Others treat the agent as the Role holder | No cooperation or trust |
| **Formally assigned** | An organization or System assigns the Role | No authority or resources |

## Mismatch Patterns

| Pattern | What Happens |
|---------|-------------|
| Self ✓, Others ✗, Formal ✗ | Unsupported claim — the agent acts in a Role nobody accepts |
| Self ✗, Others ✓, Formal ✗ | Reluctant expert — others recognize the agent, but the agent does not claim the Role and has no formal authority |
| Self ✗, Others ✗, Formal ✓ | Paper authority — the agent holds the title but lacks Competency or acceptance |
| Self ✓, Others ✓, Formal ✗ | Informal leader — the agent leads effectively, but their position is fragile |
| Self ✓, Others ✗, Formal ✓ | Resisted authority — the agent accepts the formal assignment, but others do not accept them in the Role |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Conflict** | Competing claims to a Role have no clear path to resolution |
| **Inaction** | Nobody takes on the Role because legitimacy is unclear |
| **Burnout** | The agent performs the Role without recognition or formal support |

---

## Correction

For each important Role, explicitly negotiate who claims it, who recognizes that person as the Role holder, and who formally assigns it. Make the status of all three sources visible.

---

## Related Items

| Type | Item | Relationship |
|------|------|-------------|
| Distinction | [PD.D.098](../../01-domain-contract/01B-distinctions.md#d098) | Self-Declared vs Recognized vs Formally Assigned |
| State | [PD.STATE.007](../../02-domain-entities/states/PD.STATE.007-role-relevant-state.md) | Role-Relevant State |

---

*Pack: PD | Kind: FM | SPF.SPEC.001 compliant*

