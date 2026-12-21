---
category: knowledge-management
domain: personal-development
epistemic_stage: candidate
id: PD.METHOD.058
last_updated: 2026-07-23
name: 'Two Author Catalog Entry Patterns: Pointer vs. Full Entry'
tags:
- catalog
- pointer
- sot
- intellectual-contribution
- drift-prevention
trust: provisional
type: method
valid_from: 2026-06-29
---

# PD.METHOD.058: Two Author Catalog Entry Patterns: Pointer vs. Full Entry

## Purpose

Prevent drift in a catalog of an author's concepts when some already have a source-of-truth (SoT) definition in another Pack.

## Forces

_(Optional) The competing pressures this Method balances._

| Force | Tension |
|-------|---------|
| Entry speed ↔ SoT check | Writing a full definition immediately (Pattern B) is faster than first searching other Packs with `grep`. Skipping the check risks the duplication and drift that this Method prevents. |
| Catalog brevity ↔ author context | Pattern A replaces the definition with a link and the author's context. This saves space and prevents drift, but the context can quietly repeat parts of the definition if the author does not keep the two separate. |
| One SoT ↔ multiple Packs | The check (`grep` across `~/IWE/PACK-*/`) assumes each concept has one SoT or none. As the number of Packs grows, it can become harder to tell whether a search result is a genuine match. |

## Patterns

### Pattern A: Pointer + Author Context

**When:** the concept **has** an SoT definition in another Pack.

**Structure:**

```markdown
## {Concept name}

**SoT:** [{ID}](relative/path/to/pack-entity)
**Author context:** how the author uses the concept in public writing or posts.
```

**Do not copy the definition.** Keep only the link and describe how the author applies the concept.

### Pattern B: Full Entry

**When:** no Pack formally defines the concept.

**Structure:** a full definition with frontmatter. PACK-personal is the SoT.

## Check for Pattern A

```bash
grep -r "{concept-name}" ~/IWE/PACK-*/pack/*/01-domain-contract/01B-distinctions.md
```

Match → Pattern A (pointer). No match → Pattern B (full entry).

## Applicability

Use this Method for any author catalog of intellectual contributions, tools, or Methods when some entries have an external SoT. It avoids copying definitions that could drift from their source.

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. Unlike “Failure Modes,” which describes what can go wrong, this section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Writing the definition instead of checking | When adding an entry, the author focuses on writing the definition and defaults to Pattern B. The author treats the `grep` check for Pattern A as optional and skips it. |
| Author context grows into a definition | In Pattern A, the author focuses on the convenience of the link (“SoT: [ID]”). Meanwhile, the author context gradually expands and quietly repeats the definition that the pattern forbids copying. |

