---
category: tool-use-error
created: 2026-03-09
id: PD.FAIL.045
last_updated: 2026-03-09
name: Affordance Delegation to AI
related:
  applies_to:
  - PD.FORM.019
  - PD.CHR.K.001
  violates:
  - PD.D.107
  - PD.D.108
severity: major
status: active
summary: '''The agent systematically delegates the task of spotting affordances to
  AI. The agent asks "What should I do?" instead of "Here is what I think. What am
  I missing?" Over time, the skill of seeing possibilities in a situation atrophies.'''
type: cognitive-atrophy
---

# [PD.FAIL.045] Affordance Delegation to AI

---

## Definition

The agent systematically asks AI "What should I do?" instead of "Here is what I think. What am I missing?" Over time, the skill of seeing affordances (possibilities in a situation) atrophies. The agent relies more on others to prescribe actions and becomes less able to think independently.

---

## Error Type

**Type**: `cognitive-atrophy` — a gradual loss of cognitive function from disuse, not from a single mistake

---

## Detection Test

| Symptom | Example |
|---------|---------|
| Prescription-seeking | Asks "Tell me what to do next" without first forming a hypothesis |
| Affordance blindness | Cannot list three options in a situation without help |
| Discomfort with ambiguity | Freezes when AI is unavailable |
| Shrinking initiative | Attempts simpler tasks alone over time |
| Exoskeleton → Prosthesis shift | Shifts from "Check my thinking" to "Think for me" |

**Test question**: Can the agent propose an approach **before** consulting AI? If not, this failure mode is active.

---

## Why This Is an Error

| Prosthesis pattern (D.107) | Exoskeleton pattern (D.107) |
|---|---|
| "What should I do?" | "Here is what I think. What am I missing?" |
| AI decides, and the agent acts | The agent decides, and AI checks |
| The agent gets worse at seeing affordances | The agent gets better at seeing affordances |
| Dependency increases over time | Independence increases over time |

Seeing affordances [D.108] is a trainable cognitive skill. Like any skill, it atrophies with disuse. When the agent delegates it to AI, the agent loses the opportunity to practice.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| Convenience | Asking AI is faster than thinking first |
| Learned helplessness | After AI gives the right answer several times, the agent stops trying |
| No gradual withdrawal of support | AI assistance stays constant instead of decreasing over time |
| Lack of metacognition | The agent does not notice the shift from Exoskeleton to Prosthesis |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Cognitive atrophy** | The agent gets worse at seeing affordances, which reduces agency [CHR.K.001] |
| **Dependency** | The agent cannot function without access to AI |
| **Shallow thinking** | The agent accepts the first AI suggestion without evaluating it |
| **Mastery ceiling** | The agent cannot advance beyond level 3 (DS/skills) without reasoning from principles |

---

## Correction

1. **Always form a hypothesis first**: Write down your own analysis before asking AI.
2. **Use AI to check your thinking, not to tell you what to do**: "Here is what I see. What am I missing?"
3. **Gradually withdraw support**: Reduce AI involvement over time in familiar domains.
4. **Track the ratio**: Compare how often you use the Prosthesis pattern with how often you use the Exoskeleton pattern.

---

## Related Items

| Type | Item | Relationship |
|------|------|-------------|
| Distinction | [PD.D.107](../../01-domain-contract/01B-distinctions.md#d107-prosthesis-vs-exoskeleton) | Prosthesis vs Exoskeleton pattern |
| Distinction | [PD.D.108](../../01-domain-contract/01B-distinctions.md#d108-affordances-vs-method) | Affordances vs Method |
| Cross-pack | DP.ARCH.001 #21 | Exoskeleton Principle (Platform Architecture) |

---

*Pack: PD | Kind: FM | SPF.SPEC.001 compliant*

