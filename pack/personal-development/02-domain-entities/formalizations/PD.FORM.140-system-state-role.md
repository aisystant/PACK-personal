---
created: 2026-06-30
epistemic_stage: formed
id: PD.FORM.140
related:
  see_also:
  - PD.FORM.023
  - PD.FORM.139
  - PD.D.048
  specializes:
  - PD.D.084
status: active
subtype: formalization
summary: System state is a dynamic snapshot. It shows whether the system performs
  its role function and whether it is ready to work. A method moves the system from
  one state to another. A state snapshot supports diagnosis, not assessment.
type: domain-entity
valid_from: 2026-06-30
---

# Formalization: System State (Role State, Productive State, and Transitions)

## 1. Definition

**System state** -- a dynamic snapshot of an agent in a role at a specific moment. It describes the system's actual condition, not its potential or a characteristic.

Three aspects of state matter to the Creator:

| Aspect | Working | Not working | Diagnostic question |
|--------|---------|-------------|---------------------|
| **Role state** | The role function runs: the agent produces the promised Work Product | A blocker prevents the role function from running: the role is occupied, a resource is missing, or there is a conflict | Is the agent producing what the role promises right now? |
| **Productive state** | The agent works in S2 mode and deliberately chooses a method | The agent operates in S1 mode and acts out of habit rather than following a method | Am I following a method or acting out of habit? |
| **Energy state** | The agent has the focus, attention, and physical capacity to work | Fatigue, distraction, or stress depletes the agent's resources | Do I have the resources to use the chosen method right now? |

## 2. State Snapshot

**A state snapshot** -- a record of the current state that you can compare with an earlier state. It supports diagnosis, not assessment. It does not say "this is bad"; it says "this is how things stand right now."

When to take a snapshot:
- Before a work session: What state am I starting in? This helps me choose a method that fits my state.
- After an event: How does my state differ from before? This creates a feedback loop.
- When I hit a blocker: Which state am I stuck in: role state or productive state?

## 3. Transition Through a Method

A state does not change on its own. A method is an operation that moves the system from one state to another.

Examples of transitions:
- Automatic behavior (S1) → deliberate choice (S2): pause and ask, "What am I doing right now?"
- Blocked role → active role: remove the blocker by securing a resource, reaching an agreement, or getting a tool.
- Depletion → recovery: take time for leisure or switch contexts.

**Boundary:** A method changes a state, but it does not directly change a characteristic. A characteristic (PD.D.084) is a stable property that results from many states over time.

## 4. Relationships

| Related entity | Relationship |
|----------------|--------------|
| PD.D.084 (Productive State vs Characteristic) | Parent distinction: a state is dynamic; a characteristic is stable |
| PD.FORM.139 (2x2 Mastery Matrix) | Self-management methods (top-left cell) are methods for managing state |
| PD.D.048 (Characteristic vs State) | General version of the distinction; PD.FORM.140 applies it to the role context |

