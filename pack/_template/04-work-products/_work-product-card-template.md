# Work Product Card Template

Copy this file to create a new Work Product card. Replace all `_TBD_` and `DOMAIN.WP.XXX` placeholders.

---

## YAML Frontmatter

```yaml
---
id: DOMAIN.WP.XXX
name: _Work Product Name_
status: draft | active | deprecated
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```

---

## [DOMAIN.WP.XXX] Work Product Name

### Definition

_Describe the Work Product in one to three sentences. A Work Product is an observable, verifiable output of a Method._

### Purpose

_Why is this Work Product valuable? What decisions or actions does it enable?_

### Produced By

| Method | Notes |
|--------|-------|
| [DOMAIN.M.XXX](../03-methods/DOMAIN.M.XXX.md) | _Primary Method_ |
| [DOMAIN.M.YYY](../03-methods/DOMAIN.M.YYY.md) | _Alternative Method_ |

### Consumed By

_Which Methods or Roles use this Work Product as input?_

| Consumer | How They Use It |
|----------|-----------------|
| [DOMAIN.M.ZZZ](../03-methods/DOMAIN.M.ZZZ.md) | _As input for..._ |
| [DOMAIN.R.XXX](../02-domain-entities/02A-roles.md#r-xxx) | _To decide..._ |

### Observability Criteria

_How do you verify that the Work Product exists and meets the quality criteria? Be specific._

**Existence check**:
- [ ] _Observable indicator that the Work Product exists_

**Quality criteria**:
- [ ] _Criterion 1 for adequacy_
- [ ] _Criterion 2 for adequacy_
- [ ] _Criterion 3 for adequacy_

### Typical Form

_What form does this Work Product usually take? (Document, Artifact, state, etc.)_

| Form | Description |
|------|-------------|
| _Form 1_ | _e.g., "Written document with sections X, Y, Z"_ |
| _Form 2_ | _e.g., "Diagram showing..."_ |

### Anti-Patterns

_What does a poor version of this Work Product look like?_

| Anti-Pattern | Why It Causes Problems |
|--------------|------------------------|
| _Anti-pattern 1_ | _Consequence_ |
| _Anti-pattern 2_ | _Consequence_ |

### Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [DOMAIN.WP.YYY](./DOMAIN.WP.YYY.md) | _precedes / follows / is a Component of_ |

### Failure Modes

_What can go wrong with this Work Product?_

| Failure Mode | Link |
|--------------|------|
| _Failure 1_ | [DOMAIN.FM.XXX](../05-failure-modes/DOMAIN.FM.XXX.md) |

---

## Checklist Before Committing

- [ ] Check that the ID follows the pattern `DOMAIN.WP.NNN`
- [ ] Write the definition as declarative statements
- [ ] Make the observability criteria specific and checkable
- [ ] Link to the Methods that produce the Work Product
- [ ] Describe the anti-patterns
- [ ] Add the Work Product to the relevant Method cards
- [ ] Add the Work Product to `07-map/`

