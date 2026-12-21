# Method Card Template

Copy this file to create a new method card. Replace all `_TBD_` and `DOMAIN.M.XXX` placeholders.

---

## YAML Frontmatter

```yaml
---
id: DOMAIN.M.XXX
name: _Method Name_
status: draft | active | deprecated
sota: current | deprecated-interpretation | hypothesis
created: YYYY-MM-DD
last_updated: YYYY-MM-DD
---
```

---

## [DOMAIN.M.XXX] Method Name

### Definition

_Describe the Method in one to three sentences. Explain what it does, not how to perform it._

### Purpose

_Why does this Method exist? What Problem does it address? What does it enable?_

### Inputs

_What does the Method need before it can start? Consider information, prior Work Products, and conditions._

| Input | Description | Required? |
|-------|-------------|-----------|
| _Input 1_ | _What it is_ | Yes/No |
| _Input 2_ | _What it is_ | Yes/No |

### Outputs (Work Products)

_What does this Method produce?_

| Output | Link | Description |
|--------|------|-------------|
| _Output 1_ | [DOMAIN.WP.XXX](../04-work-products/DOMAIN.WP.XXX.md) | _Brief description_ |

### Roles Involved

| Role | Responsibility in This Method |
|------|------------------------------|
| [DOMAIN.R.XXX](../02-domain-entities/02A-roles.md#r-xxx) | _What the Role Performer does_ |

### Related Methods

| Method | Relationship |
|--------|--------------|
| [DOMAIN.M.YYY](./DOMAIN.M.YYY.md) | _precedes / follows / is an alternative to / is a Component of_ |

### Key Distinctions

_Which Distinctions are essential to performing this Method correctly?_

- [DOMAIN.D.XXX](../01-domain-contract/01B-distinctions.md#d-xxx): _Why it matters here_

### Failure Modes

_What commonly goes wrong when someone performs this Method poorly?_

| Failure Mode | Link |
|--------------|------|
| _Failure 1_ | [DOMAIN.FM.XXX](../05-failure-modes/DOMAIN.FM.XXX.md) |

### Tools Commonly Used

| Tool | How to Use It |
|------|----------|
| _Tool 1_ | _Brief note_ |

### SoTA Status

**Status**: `current` | `deprecated-interpretation` | `hypothesis`

**Basis**: _What evidence or consensus supports this Method?_

**Revision criterion**: _What would change this status?_

---

## Checklist Before Committing

- [ ] The ID follows the pattern `DOMAIN.M.NNN`
- [ ] The definition is declarative (not "Step 1: ...")
- [ ] Outputs link to Work Product cards
- [ ] The card lists failure modes
- [ ] The card specifies the SoTA status and revision criterion
- [ ] `02C-methods-index.md` includes the Method
- [ ] `07-map/` includes the Method

