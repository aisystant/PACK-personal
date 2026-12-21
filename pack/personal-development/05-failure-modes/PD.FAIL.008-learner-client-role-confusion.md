---
category: role-failure
created: 2026-02-19
id: PD.FAIL.008
last_updated: 2026-02-19
name: Learner-Client Role Confusion
related:
  applies_to:
  - PD.ROLE.001
  violates:
  - D.022
severity: major
status: active
summary: An agent in the learner role brings client expectations to learning. They
  demand comfort and a pleasant tone and expect the instructor to avoid phrases such
  as "you must" or "you are required to."
type: role-based
---

# [PD.FAIL.008] Learner-Client Role Confusion

---

## Definition

An agent in the learner role brings client expectations to learning. They demand comfort and a pleasant tone and expect the instructor to avoid phrases such as "you must" or "you are required to." As a result, the learner refuses to follow the instructor's guidance and fails to master complex material. The learner treats instruction as a service: they expect the instructor to adapt to their preferences instead of adapting to the discipline's requirements.

---

## Error Type

**Type**: `role-based` — applying the behavioral expectations of one role (client) to another (learner)

---

## Detection Test

**How this error manifests in speech or writing:**

| Symptom | Example |
|---------|---------|
| Reaction to directive language | "The instructor should not say 'you must.'" |
| Expectation of entertainment | "Learning should be fun and engaging." |
| Judging by pleasantness | "The instructor was rude" (after the instructor gives direct corrective feedback). |
| Demand for comfort | "I am paying for this, so I deserve a pleasant experience." |
| Rejection of structure | "I will learn at my own pace. Do not tell me what to do." |

**Test question**: Does the agent resist structured instructions simply because they do not want to follow them? Do they judge the instructor by how pleasant the experience is rather than by the instructor's competence and the learning results?

---

## Why This Is an Error

| Aspect | Client Role | Learner Role |
|--------|------------|--------------|
| **Relationship** | The service provider adapts to the client | The learner adapts to the discipline |
| **Comfort** | The client expects and demands it | Comfort is not a measure of mastery |
| **Directive language** | Inappropriate ("you must buy") | Normal and necessary ("you must practice") |
| **Evaluation criterion** | Client satisfaction | Competence the learner gains |
| **Who sets the requirements** | The client | The instructor |

The client pays the provider to deliver a result. The learner pays for access to a learning process and must put in their own effort. A learner who confuses these roles expects the instructor to deliver mastery without having to follow the instructor's guidance.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| Consumer culture habits | The service economy trains people to expect "the customer is always right" in every context |
| No formal training in the learner role | Schools and universities rarely teach people how to take on the learner role |
| Confusing payment with delivery | The learner mistakes paying for access to learning for paying someone to deliver a result |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Failure to achieve mastery** | The learner fails to master complex subjects that require discipline and a willingness to tolerate discomfort |
| **Conflict with instructors** | The learner judges competent instructors negatively when they demand effort |
| **Rejection of effective methods** | The learner rejects effective teaching methods that feel uncomfortable |
| **Shallow learning** | The learner accepts only material that feels pleasant, such as simplified or entertaining content |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Role | [PD.ROLE.001](../02-domain-entities/roles/PD.ROLE.001-learner.md) | The role the agent performs incorrectly |
| Distinction | [PD.D.022](../01-domain-contract/01B-distinctions.md#d022) | Training vs Cinema — the distinction the agent misses |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Language reaction check | When the agent complains about the instructor's directive language |
| Expectation audit | When the agent judges the learning experience by how comfortable it feels |
| Compliance test | When the agent refuses to follow structured instructions without raising a substantive objection |

