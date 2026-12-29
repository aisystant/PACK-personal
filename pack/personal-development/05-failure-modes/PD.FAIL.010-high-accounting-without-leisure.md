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
summary: Attempt to reach 30–50 hours of accounted time per week without mastering
  Leisure Organization to at least the Ability level
type: methodological
---

# [PD.FAIL.010] High Time Accounting Without Echeloned Leisure

---

## Definition

The agent attempts to reach 30–50 hours of accounted time per week without mastering Leisure Organization to at least the Skill level. The agent treats productivity and leisure as independent practices. In practice, Time Accounting at this workload is sustainable only when the agent balances it with structured leisure at daily, weekly, monthly, and yearly intervals. Without that balance, the workload can lead to burnout and depression.

---

## Error Type

**Type**: `methodological` — ignoring the interdependence of two methods that the agent needs to practice together

---

## Detection Test

**How this error shows up in speech or writing:**

| Symptom | Example |
|---------|---------|
| High workload, no leisure | "I account for 45 hours per week," but the agent cannot name any leisure practices |
| Constant exhaustion | "I am always tired, but I keep pushing" |
| Worsening sleep | "I sleep 5–6 hours to make more time for productive work" |
| Guilt about rest | "If I rest, I am wasting time" |
| Weekend collapse | "I work all week and collapse on weekends" |

**Test question**: Is the agent at the Skill or Mastery level in Time Accounting but below the Skill level in Leisure Organization? If yes, this failure mode is active and poses a risk.

---

## Why This Is an Error

| Aspect | Accounting Without Leisure | Accounting With Echeloned Leisure |
|--------|---------------------------|-----------------------------------|
| **Sustainability** | Weeks to months before burnout | Years of sustained performance |
| **Recovery** | Passive collapse (unstructured) | Active recovery (structured) |
| **Sleep** | Worsens | Stays protected |
| **Quality of experiences** | Becomes more monotonous | Stays rich and varied across time horizons |
| **Net output** | Declines over time | Stays stable or increases |

The practices depend on each other. Increasing accounted hours without making time for leisure is like accelerating a car without checking the fuel gauge.

---

## Root Causes

| Cause | Description |
|-------|-------------|
| Ignoring interdependence | Treating Time Accounting and Leisure Organization as independent practices |
| Overvaluing productivity | Treating accounted hours as the primary measure of success |
| Not tracking leisure | Failing to treat Leisure Organization as a practice with its own mastery levels |

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Burnout** | Physical and mental exhaustion from an unsustainable workload |
| **Depression** | Too little variety in daily experiences and too little recovery over time |
| **Method abandonment** | "Time Accounting caused my burnout" — the agent misidentifies the cause and abandons the method |
| **Harm to health** | Sleep deprivation and chronic stress have medical consequences |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) | Time Accounting: the agent pushes this method beyond safe limits |
| Method | [PD.METHOD.006](../03-methods/PD.METHOD.006-leisure-organization.md) | Leisure Organization: the missing method that balances the workload |
| Principle | [PD.PRINC.011](../01-domain-contract/01A-bounded-context.md) | The agent violates the principle of echeloned leisure |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Workload and leisure audit | When accounted time exceeds 30 hours per week, check the agent's level in Leisure Organization |
| Sleep quality check | When the agent reports fatigue despite a "productive" schedule |
| Practice balance review | At the quarterly review, check whether both practices are progressing together |

