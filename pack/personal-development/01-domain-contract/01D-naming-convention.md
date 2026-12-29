---
id: PD.NAMING.001
status: active
type: convention
valid_from: 2026-05-31
---

# Naming Convention: PD.METHOD vs PD.M

**Canonical form (adopted on 31 May 2026):** `PD.METHOD.NNN` (long form).

## Rationale

The inventory on 31 May 2026 showed that the long form was much more common:

| Where | Form | Count |
|-----|-------|-----------|
| Files in `03-methods/` | `PD.METHOD.NNN-*.md` | 45 |
| Cross-pack references (PACK-personal, the Community of Engineer-Managers pack (not published in English), and PACK-digital-platform) | `PD.METHOD.*` | 1011 |
| Cross-pack references (same packs) | `PD.M.*` (short form) | 13 |

The decision minimizes work and keeps naming consistent:

1. **Renaming files is costly.** Renaming 45 files requires 45 `git mv` operations, frontmatter edits, and updates to all 1011 references. It also risks breaking downstream consumers.
2. **CLAUDE.md already specifies the canonical form.** Section 6.1 specifies “ID: `<DOMAIN>.METHOD.<NNN>`” and section 7 specifies “Method: `<DOMAIN>.METHOD.<NNN>[-name].md`”.
3. **The 13 short references are outdated documentation.** They occur in `spec/ids-and-references.md` and `spec/ai-view.md` as syntax examples, not actual entity references, and on one line in `ontology.md` in the Community of Engineer-Managers pack (not published in English).

Result: `PD.METHOD.NNN` is canonical, and the migration updates the 13 outdated references.

## Migration

| Action | Files / references |
|----------|-----------------|
| Files renamed | 0 (existing file names already use the canonical form) |
| Cross-references updated from `PD.M.NNN` to `PD.METHOD.NNN` | 13 |
| Convention documents added | 1 (this file) |

Files changed:

- `PACK-personal/spec/ids-and-references.md` (10 occurrences)
- `PACK-personal/spec/ai-view.md` (4 occurrences)
- `ontology.md` in the Community of Engineer-Managers pack (not published in English) (1 occurrence)

## Usage

When you create a new method in PACK-personal, use this path:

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

References from other packs:

```markdown
See the [PD.METHOD.001](path/to/PD.METHOD.001-time-accounting.md) method.
```

## Aliases (searchable with grep)

`PD.METHOD.NNN` = `PD.M.NNN` — equivalent IDs.

The historical short form `PD.M.NNN` remains searchable with `grep` for compatibility with archives and session records. Leave it unchanged there. Use only the long form `PD.METHOD.NNN` in new references and frontmatter.

## Relationship to Other Packs

- The Community of Engineer-Managers pack (not published in English) uses its own short form, `MIM.M.NNN`. This separate domain convention does not conflict with `PD.METHOD`.
- PACK-digital-platform uses `DP.M.NNN` for methods, following the DP domain's own short-form convention.

PD is the only domain that specifies the long form `METHOD`, as documented in CLAUDE.md §6.1 and §7. Other domains can use their own short forms.

