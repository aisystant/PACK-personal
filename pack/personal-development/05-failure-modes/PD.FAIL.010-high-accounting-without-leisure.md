---
category: method-failure
created: 2026-02-19
id: PD.FAIL.010
last_updated: 2026-02-19
name: High Time Accounting Without Echeloned Leisure
related:
  applies_to:
  - PD.METHOD.001
  - PD.METHOD.006
  violates:
  - PD.PRINC.011
severity: critical
status: active
summary: Attempting to log 30–50 hours per week without reaching at least the "Skill"
  level in Leisure Organization
type: methodological
---

# [PD.FAIL.010] High Time Accounting Without Echeloned Leisure

---

## Definition

This failure mode occurs when an agent attempts to log 30–50 hours per week without reaching at least the "Skill" level in Leisure Organization. The agent treats Time Accounting and Leisure Organization as independent practices. Logging that many hours is sustainable only when the agent also plans leisure on daily, weekly, monthly, and yearly time scales. Without that balance, the risk of burnout and depression increases.

---

## Error Type

**Type**: `methodological` — treating two methods that need to be practiced together as independent

---

## Detection Test

**How this error shows up in speech or writing:**

| Symptom | Example |
|---------|---------|
| High workload, no leisure | "I log 45 hours per week," but the agent cannot name any leisure practices. |
| Constant exhaustion | "I am always tired, but I keep pushing." |
| Worsening sleep | "I sleep 5–6 hours to make more time for productive work." |
| Guilt about rest | "If I rest, I am wasting time." |
| Weekend collapse | "I work all week and collapse on weekends." |

**Test question**: Is the agent at the "Skill" or "Mastery" level in Time Accounting but below the "Skill" level in Leisure Organization? If so, this failure mode is present and poses a risk.

---

## Why This Is an Error

| Aspect | Time Accounting Without Leisure | Time Accounting With Echeloned Leisure |
|--------|--------------------------------|---------------------------------------|
| **Sustainability** | Burnout within weeks or months | Sustained performance over years |
| **Recovery** | Unplanned rest after exhaustion | Planned activities that restore energy |
| **Sleep** | Worsens | Stays protected |
| **Quality of experiences** | Increasingly monotonous | Varied across time scales |
| **Net output** | Declines over time | Holds steady or increases |

The practices depend on each other. Increasing logged hours without planning leisure is like accelerating a car without checking the fuel gauge.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| Overlooking interdependence | Treating Time Accounting and Leisure Organization as independent practices |
| Overvaluing productivity | Using logged hours as the main measure of success |
| Not tracking Leisure Organization | Overlooking that Leisure Organization has its own mastery levels |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Burnout** | Physical and mental exhaustion from an unsustainable workload |
| **Depression** | Increased risk when varied experiences and adequate recovery are missing over time |
| **Method abandonment** | "Time Accounting caused my burnout" — misattributing the cause and abandoning the method |
| **Harm to health** | Health consequences of sleep deprivation and chronic stress |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.001 — Time Accounting](../03-methods/PD.METHOD.001-time-accounting.md) | The agent pushes this method beyond sustainable limits. |
| Method | [PD.METHOD.006 — Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | This method balances the workload but is missing or underdeveloped. |
| Principle | [PD.PRINC.011](../01-domain-contract/01A-bounded-context.md) | The agent does not follow the principle of echeloned leisure. |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Workload and leisure audit | When logged hours exceed 30 per week, check the agent's level in Leisure Organization. |
| Sleep quality check | When the agent reports fatigue despite a "productive" schedule, check sleep quality. |
| Practice balance review | At each quarterly review, check whether both practices are progressing together. |

