---
id: PD.NAMING.001
status: active
type: convention
valid_from: 2026-05-31
---

# Naming Convention: PD.METHOD vs PD.M

**Canonical form (adopted on 31 May 2026):** `PD.METHOD.NNN` (long form).

## Rationale

The inventory on 31 May 2026 showed that the long form was far more common:

| Where | Form | Count |
|-----|-------|-----------|
| Files in `03-methods/` | `PD.METHOD.NNN-*.md` | 45 |
| Cross-pack references in PACK-personal, the Community of Engineer-Managers pack (not published in English), and PACK-digital-platform | `PD.METHOD.*` | 1011 |
| Cross-pack references in the same packs | `PD.M.*` (short form) | 13 |

The decision minimizes rework and keeps naming consistent:

1. **File renames are costly** — renaming 45 files requires 45 `git mv` operations, frontmatter edits, and updates to all 1011 references. It also risks breaking downstream references.
2. **CLAUDE.md already specifies the canonical form** — §6.1 lists “ID: `<DOMAIN>.METHOD.<NNN>`” and §7 lists “Method: `<DOMAIN>.METHOD.<NNN>[-name].md`”.
3. **The 13 short references are outdated documentation** — they appear as syntax examples, not actual entity references, in `spec/ids-and-references.md` and `spec/ai-view.md`, with one more occurrence in the ontology of the Community of Engineer-Managers pack (not published in English).

Result: `PD.METHOD.NNN` is the canonical form, and the 13 outdated references use the long form.

## Migration

| Action | Files / references |
|----------|-----------------|
| Files renamed | 0 (the canonical form already matches the filenames) |
| Cross-references updated from `PD.M.NNN` to `PD.METHOD.NNN` | 13 |
| Naming convention documents added | 1 (this file) |

Files with edits:

- `PACK-personal/spec/ids-and-references.md` (10 occurrences)
- `PACK-personal/spec/ai-view.md` (4 occurrences)
- The ontology of the Community of Engineer-Managers pack (not published in English) (1 occurrence)

## Usage

When you create a new Method in PACK-personal:

```
/pack/personal-development/03-methods/PD.METHOD.<NNN>-<slug>.md
```

Frontmatter:

```yaml
---
id: PD.METHOD.NNN
...
---
```

References from other Packs:

```markdown
See [Time Accounting (PD.METHOD.001)](path/to/PD.METHOD.001-time-accounting.md).
```

## Aliases (searchable with grep)

`PD.METHOD.NNN` = `PD.M.NNN` — equivalent IDs.

You can still find the historical short form `PD.M.NNN` with grep in archives and session records. Do not normalize it there. Use only the long form `PD.METHOD.NNN` in new references and frontmatter.

## Conventions in other Packs

- The Community of Engineer-Managers pack (not published in English) uses its own short form, `MIM.M.NNN`. This separate domain convention does not conflict with `PD.METHOD`.
- PACK-digital-platform uses `DP.M.NNN` as the short form for Methods in the DP domain.

Only the PD domain requires the long form `METHOD`, as specified in CLAUDE.md §§6.1 and 7. Other domains can use their own short forms.

