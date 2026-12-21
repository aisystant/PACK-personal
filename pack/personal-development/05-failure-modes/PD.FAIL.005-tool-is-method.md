---
category: distinction-confusion
created: 2025-02-04
id: PD.FAIL.005
last_updated: 2025-02-04
name: Tool Confused with Method
related:
  applies_to:
  - PD.METHOD.001
  violates:
  - D.001
severity: critical
status: active
summary: '"The error of treating a tool (an app or device) as equivalent to a method
  (a way of acting)"'
type: ontological
---

# [PD.FAIL.005] Tool Confused with Method

---

## Definition

This failure mode occurs when an agent treats a tool (software, a device, or another artifact) as equivalent to the method it supports. The agent believes that acquiring or using the tool counts as performing the method.

---

## Error Type

**Type**: `ontological` — misidentifying the fundamental type of an entity (tool ≠ method)

---

## Detection Test

**How this error appears in speech or writing:**

| Symptom | Example |
|---------|---------|
| Tool = Method | "I do Toggl" (instead of "I use Toggl for Time Accounting") |
| Switching tools = Changing methods | "I tried Time Accounting but switched to Clockify" |
| No tool = No method | "I cannot do Time Accounting because my app crashed" |
| Feature = Capability | "The app has AI insights, so I do analysis" |
| Purchase = Practice | "I bought the premium version, so I am serious now" |

**Test question**: Can the agent describe the method without naming a tool? Does the description still make sense if you remove the tool name?

---

## Why This Is an Error

| Aspect | Tool | Method |
|--------|------|--------|
| **Ontological type** | Artifact (thing) | Practice (way of acting) |
| **Location** | Exists outside the agent | The agent performs it |
| **Transferability** | You can give it to someone else | Each practitioner must learn and perform it |
| **Sufficiency** | Having the tool is not the same as using it | Performing the method is what counts |

In FPF, tools support methods; they are not methods. A spreadsheet supports Time Accounting, but it is not Time Accounting. Owning a hammer is not carpentry.

---

## Correct Distinction

**Reference**: [D.001 Method vs. Tool](../01-domain-contract/01B-distinctions.md#d001-method-vs-tool)

- **Method**: A repeatable way for an agent to do something
- **Tool**: An artifact that enables or helps an agent perform a method

Test: Can different tools support the same method? (Yes → they are distinct entities)

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Tool dependency** | The agent cannot perform the method without a specific tool |
| **Shopping for tools instead of learning the method** | The agent buys apps instead of developing a practice |
| **Feature creep** | The agent chases tool features instead of focusing on the basics of the method |
| **False start** | The agent mistakes installing a tool for adopting a method |
| **Misplaced blame** | The agent says "The tool does not work" when the agent is not performing the method |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) | Time Accounting is the method the agent confuses with its tools |
| Distinction | [D.001](../01-domain-contract/01B-distinctions.md#d001-method-vs-tool) | The distinction this error ignores |
| Tools Index | [02D](../02-domain-entities/02D-tools-index.md) | Lists tools as secondary to methods |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Tool removal test | Remove the tool name from the description. Can the agent still describe the method? |
| Multi-tool test | Can the agent name three different tools that support the same method? |
| Method definition | Can the agent define the method without referring to a tool? |
| Failure attribution | When something goes wrong, does the agent blame the tool or examine its own practice? |

---

## Generalization

This failure mode applies beyond Time Accounting to any method-tool pair:

| Method | Tools (Examples) |
|--------|------------------|
| Time Accounting | Toggl, spreadsheet, paper log |
| Note-taking | Obsidian, Notion, paper notebook |
| Task management | Todoist, Trello, bullet journal |
| Writing | Word, Scrivener, typewriter |

In each case: Tool ≠ Method.

