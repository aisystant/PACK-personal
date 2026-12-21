---
domain: guide-authoring
epistemic_stage: empirical
id: PD.METHOD.045
last_updated: 2026-07-23
name: Body-Template Gate Before Guide N+1
trust: verified
type: method
valid_from: 2026-05-20
---

# PD.METHOD.045 — Body-Template Gate Before Guide N+1

**Purpose:** Check the structural integrity of Guide N BEFORE starting Guide N+1. This gate prevents template drift from carrying over at a larger scale.

## Forces

_(Optional) Competing pressures that the method balances._

| Force | Tension |
|-------|---------|
| Speed of moving to Guide N+1 ↔ risk of carrying over drift at a larger scale | The decision to start Guide N+1 (**Trigger**) competes with the need to check Guide N first. Checking slows the transition, but skipping the check amplifies drift in Guide N+1 (**Why this is a blocker**). |
| A single numerical threshold (5%) ↔ differences in where drift occurs | The formula `drift_count / total_files > 0.05` (**Algorithm**, step 4) gives a simple yes-or-no answer. But the same threshold does not distinguish drift scattered across minor details from drift concentrated in key template blocks. |
| Automated detection ↔ manual follow-up | A grep script detects drift automatically (**Algorithm**, steps 1–3). But someone still has to record and carry out a separate batch-fix phase (step 5), and they can put it off. |

**Trigger:** The decision to start the next guide in the program (Guide N → Guide N+1).

**Algorithm:**
1. Gather all files in Guide N.
2. Use grep to find the marker for the first block:
   ```bash
   # Count files of each type
   h2_count=$(grep -rl "^## " path/to/guide/*.md | wc -l)
   bold_count=$(grep -rl "^\*\*" path/to/guide/*.md | wc -l)
   total=$(ls path/to/guide/*.md | wc -l)
   ```
3. If both types are present and both counts are `> 0`, the check detects structural drift.
4. **Gate:** If `drift_count / total_files > 0.05` (more than 5% drift), do not start Guide N+1.
5. If the gate blocks progress, record a separate template batch-fix phase and complete it before starting Guide N+1.

**Why this is a blocker, not a recommendation:** Follow-on work inherits drift at a larger scale. In Guide 2, 28 of 70 files show drift. At the same 40% rate, Guide 3 would have 39+ files with drift. Fixing drift after the guide is complete costs more than fixing it before the next guide starts.

**Precedent:** After an audit of the body structure, the verdict for Guide 2 changed from “✅ Yes — conditional” to “🟡 No — not recommended yet.”

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. This does not repeat “Failure Modes”: that section describes what can go wrong, while this one describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| A passing linter check is mistaken for sound structure | The grep check (h2_count/bold_count) gives an immediate yes-or-no answer without requiring judgment. Assessing the actual structure of the body text requires reading and judging the prose. Under time pressure, attention shifts to the cheap, deterministic check, even when the practitioner already knows it is not enough (**Precedent**, DP.FM.054). |
| The practitioner judges the scale of drift in Guide N rather than in Guide N+1 | The practitioner judges drift by its scale in the current guide rather than by how much it can grow in the next one (**Precedent**: 28 files with drift in Guide 2 → 39+ in Guide 3). This makes the 5% threshold seem less strict than it is. |

**Links:**
- **fail_mode:** DP.FM.054 (a passing linter check does not prove sound body structure)
- **see_also:** MIM.M.016 (Concept Registry — detects connections and redundancy)
- **see_also:** PD.METHOD.043 (Step-by-Step Delegation of a Task to AI)

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Format template: `pack/_template/03-methods/_method-card-template.md`.

