# SoTA Annotation Template

Use this template for standalone SoTA annotations. Alternatively, record SoTA status directly in Method or Distinction cards.

---

## YAML Frontmatter

```yaml
---
id: DOMAIN.SOTA.XXX
target_type: method | distinction | claim | work-product
target_id: DOMAIN.M.XXX (or D.XXX, WP.XXX, etc.)
status: current | deprecated-interpretation | hypothesis
created: YYYY-MM-DD
last_reviewed: YYYY-MM-DD
---
```

---

## [DOMAIN.SOTA.XXX] SoTA Annotation for [Target Name]

### Target

**Type**: method | distinction | claim | work-product

**ID**: [DOMAIN.M.XXX](link-to-target)

**Specific claim being annotated**: _Quote or paraphrase the claim._

### Status

| Status | Meaning |
|--------|---------|
| `current` | Reflects the best available understanding, based on evidence or consensus |
| `deprecated-interpretation` | A newer understanding supersedes this previously accepted interpretation |
| `hypothesis` | Plausible but not yet validated |

**Annotation status**: `_status_`

### Evidence Basis

_What supports this status assessment?_

| Evidence Type | Description |
|---------------|-------------|
| Research | _Citation or summary_ |
| Practice consensus | _Where or how practitioners reached consensus_ |
| Theoretical derivation | _Principles that support the claim_ |

### Revision Criterion

_What evidence or development would change this status?_

- If `current`: _What would supersede the current understanding?_
- If `hypothesis`: _What would confirm or refute the hypothesis?_
- If `deprecated-interpretation`: _What would justify accepting the interpretation again?_

**Specific criterion**: _TBD_

### Review Schedule

| Field | Value |
|-------|-------|
| Last reviewed | YYYY-MM-DD |
| Next review | YYYY-MM-DD |
| Review trigger | _Event or date_ |

### Change History

| Date | Change | Rationale |
|------|--------|-----------|
| YYYY-MM-DD | Initial status: _status_ | _Why_ |

---

## Checklist Before Committing

- [ ] The ID follows the pattern `DOMAIN.SOTA.NNN`.
- [ ] The annotation clearly identifies and links to the target.
- [ ] The status is one of: current, deprecated-interpretation, hypothesis.
- [ ] The revision criterion is specific and actionable.
- [ ] The annotation documents the supporting evidence.
- [ ] If the annotation is significant, add it to `07-map/`.

