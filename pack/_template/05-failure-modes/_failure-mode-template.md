# Failure Mode Card Template

Copy this file to create a new failure mode card. Replace all `_TBD_` and `DOMAIN.FM.XXX` placeholders.

---

## YAML Frontmatter

```yaml
---
id: DOMAIN.FM.XXX
name: _Failure Mode Name_
category: method-failure | work-product-failure | role-failure | distinction-confusion
severity: critical | major | minor
status: draft | active | deprecated
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```

---

## [DOMAIN.FM.XXX] Failure Mode Name

### Definition

_In one to three sentences, describe what goes wrong._

### Category

| Category | Description |
|----------|-------------|
| `method-failure` | Someone performs a method incorrectly or skips part of it |
| `work-product-failure` | A work product is missing, incomplete, or malformed |
| `role-failure` | A role is missing or unclear, or someone performs it poorly |
| `distinction-confusion` | Someone conflates or misunderstands key concepts |

**This failure mode is**: `_category_`

### Observable Symptoms

_What specific signs tell you that this failure mode is occurring?_

- [ ] _Symptom 1_
- [ ] _Symptom 2_
- [ ] _Symptom 3_

### Root Causes

_What typically causes this failure mode?_

| Cause | Description |
|-------|-------------|
| _Cause 1_ | _Explanation_ |
| _Cause 2_ | _Explanation_ |

### Consequences

_What happens if no one addresses this failure mode?_

- _Consequence 1_
- _Consequence 2_

### Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [DOMAIN.M.XXX](../03-methods/DOMAIN.M.XXX.md) | _fails when..._ |
| Work Product | [DOMAIN.WP.XXX](../04-work-products/DOMAIN.WP.XXX.md) | _missing/malformed_ |
| Distinction | [DOMAIN.D.XXX](../01-domain-contract/01B-distinctions.md#d-xxx) | _confused with..._ |

### Detection Methods

_How can you detect this failure mode early?_

| Detection Method | When to Apply |
|------------------|---------------|
| _Method 1_ | _Trigger condition_ |

### Notes

_Additional context, anonymized examples, or references._

---

## Checklist Before Committing

- [ ] The ID follows the `DOMAIN.FM.NNN` pattern
- [ ] The category is one of: method-failure, work-product-failure, role-failure, distinction-confusion
- [ ] The observable symptoms are specific
- [ ] The card links to related items
- [ ] `07-map/` includes the card

