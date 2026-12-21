---
category: role-confusion
created: 2026-02-19
id: PD.FAIL.034
last_updated: 2026-02-19
name: Acting Without Role Awareness (Unconscious Method)
related:
  applies_to:
  - PD.METHOD.010
  violates:
  - D.076
severity: moderate
status: active
summary: The agent acts without identifying its current Role, the Method it uses,
  or the Work Product it creates. It cannot improve behavior it does not notice.
type: behavioral
---

# [PD.FAIL.034] Acting Without Role Awareness (Unconscious Method)

---

## Definition

This failure mode occurs when the agent acts without identifying its current Role, the Method it uses, or the Work Product it creates. Acting on autopilot saves attention and is useful for routine tasks. It becomes a failure when the agent wants to improve its behavior but cannot identify the Method it needs to change.

---

## Error Type

**Type**: `behavioral` — default S1 operation that prevents deliberate improvement

---

## Detection Test

**How this error shows up in speech or writing:**

| Symptom | Example |
|---------|---------|
| Unnamed Method | "What Method am I using right now?" — no answer |
| Unnamed Role | "What Role am I in?" — confusion |
| Unspecified Work Product | "What Work Product am I creating?" — a vague answer or no answer |
| Habitual work | "I just... work" — no deliberate structure |
| Improvement plateau | "I keep doing the same things, but nothing changes" |

**Test question**: What Role are you in, what Method are you using, and what Work Product are you creating right now? If you cannot name any one of the three, this failure mode is active.

---

## Why This Is an Error

| Aspect | Unconscious Action | Conscious Role Execution |
|--------|-------------------|--------------------------|
| **Method visibility** | Unnamed and hard to track | Named and trackable |
| **Ability to improve** | Cannot adjust what you cannot identify | Can adjust the Method |
| **Energy cost** | Low (S1) | Higher (S2) |
| **When useful** | Routine tasks | When behavior needs to change |

The error matters most when the agent wants to change its behavior. To improve the current Method, first make it visible: name the Role, the Method, and the Work Product.

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Improvement plateau** | The agent cannot improve because it cannot identify its current approach |
| **Role confusion** | The agent switches Roles without noticing and behaves inconsistently |
| **Method drift** | The quality of the Method declines without the agent noticing |
| **Wasted training** | The agent learns a new Method but keeps using the old one without noticing |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Distinction | [D.076](../01-domain-contract/01B-distinctions.md#d076-conscious-role-execution-vs-automatic-behavior) | Defines the Distinction this failure mode overlooks |
| Distinction | [D.069](../01-domain-contract/01B-distinctions.md#d069-stop-moment-vs-automatic-action) | A stop-moment helps the agent switch from automatic action to conscious Role execution |
| Method | [PD.METHOD.010 — Daily Reflective Role-Product Review](../03-methods/PD.METHOD.010-daily-reflective-review.md) | An evening review builds the habit of noticing which Role the agent is in |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Role–Method–Work Product check | At any moment, ask: "What Role? What Method? What Work Product?" A missing answer signals automatic behavior |
| Evening review | List the Roles you performed today. Gaps indicate periods when you acted without Role awareness |
| Stop-moment Practice | Pause regularly to check which Role you are in (D.069) |

