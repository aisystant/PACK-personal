---
category: conceptual-confusion
created: 2026-05-21
id: PD.FAIL.077
last_updated: 2026-05-21
name: Listing Methods Instead of Presenting an Architecture Concept
related:
  applies_to:
  - concept-lr-architecture.md
  violates: []
severity: major
status: active
summary: An architecture concept document lists components instead of explaining the
  principles that shape its structure.
trust: confirmed
type: structural
---

# [PD.FAIL.077] Listing Methods Instead of Presenting an Architecture Concept

---

## Sign

An architecture concept document (concept-*.md) lists components (methods, elements, or modules) instead of describing the structure and its principles.

**Example:** Section 5, “Eight Methods,” in concept-lr-architecture.md listed M001–M008. PACK-personal already defines these methods under PD.METHOD.*. The section duplicated the Pack instead of explaining the architecture.

## When It Occurs

The author starts with what the program contains rather than why it is organized this way. The author knows the components and lists them. This looks like an architecture description, but it does not explain the architecture.

## Symptoms

- The section is titled “Methods,” “Elements,” “Components,” or “List of...”
- The section contains a bulleted or numbered list of artifacts.
- The section does not answer: “Why this structure?”, “What principle guides it?”, or “What gap does it address?”
- Removing the section does not change the reader’s understanding of the architecture concept.

## Detection Test

Ask: “What does this section tell me about the architecture that I would not learn from the list of components in the Pack?”

If the answer is “nothing,” this is PD.FAIL.077.

## Correction

An architecture concept answers two questions:
- **“Why this structure?”** → Explain the principles, gaps, and interfaces.
- **“What does it contain?”** → Provide a one-line link to the Pack.

Keep component details in the Pack (OwnerIntegrity: one fact, one place).

- **Related:** DP.FM.NNN (anti-scope patterns in PACK-digital-platform)

