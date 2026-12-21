---
domain: strategizing
epistemic_stage: empirical
id: PD.METHOD.055
last_updated: 2026-12-16
name: Reframing Repeated Work Product Deferrals as a Sign of a Correct Dependency
  Chain
related:
  extends: PD.METHOD.008
  see_also:
  - PD.METHOD.008
trust: observed
type: method
valid_from: 2026-06-22
---

# PD.METHOD.055 — Reframing Repeated Work Product Deferrals as a Sign of a Correct Dependency Chain

**Purpose:** Diagnose why a Work Product is repeatedly deferred during a Strategizing session. Distinguish between neglect (the Work Product loses priority and the task drags on) and a correct dependency chain (the Work Product keeps waiting on the same blocking Work Product).

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Anxiety about failure ↔ diagnostic accuracy | The alarming label "emergency" or "failure" triggers the method after at least three consecutive deferrals. But step 1 requires setting that reaction aside and checking why the Work Product was deferred. |
| Simple metric (deferral count) ↔ evidence about the blocker | The method uses the deferral count as a trigger, but steps 1–2 require checking whether the same blocker caused every deferral. The count alone cannot distinguish a correct dependency chain from neglect. |
| Focus on the blocked Work Product ↔ focus on the blocker | Step 3 shifts attention from the blocked Work Product to its blocker. This goes against the usual order of a Strategizing session, where you review active Work Products one at a time. |

**Trigger:** You defer a Work Product at least three times in a row and start to label it an "emergency" or a "failure".

**Algorithm:**

1. **Check why you deferred it each time:** "Did we defer the Work Product each time specifically to wait for the same blocker to clear?"
   - Yes → This signals a correct dependency chain, not a failure.
   - No (the reasons differ) → Check whether the priorities or the Work Product's definition need revision.

2. **Identify the binding constraint:** "Is there a specific blocking Work Product without which this Work Product serves no purpose?"
   - Yes → Mark the Work Product as blocked using `blocked_on: WP-NNN`, downgrade the alert, and continue with other Work Products.
   - No → The Work Product is stalled even though nothing blocks it. Redefine it or put it on hold.

3. **Shift your focus:** "What is the binding constraint this week: the blocked Work Product or its blocker?"
   - Make the blocker your main priority.

**Invariant:** Repeated deferrals due to the same blocker do not indicate inefficiency. They reflect the correct order of work.

**Applicability test:** "Can the blocked Work Product deliver value independently of the blocker?"
- No → The dependency chain is correct. Wait.
- Yes → Reconsider how you break down the work.

**Precedent:** A Work Product was deferred seven times while it waited for a personal guide. It served no purpose without the guide, so waiting was correct. The guide was the binding constraint.

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. This does not duplicate “Failure Modes”: that section covers what can go wrong; this one covers where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Counting instead of diagnosing | During Strategizing, attention drifts toward counting deferrals because the count is simple and visible. You treat the count as a diagnosis instead of asking the question in step 1: "Was it the same blocker each time?" |
| Focusing on the blocked Work Product instead of the blocker | Attention shifts to the blocked Work Product ("Why did we not finish it this time either?") instead of the actual binding constraint: the blocker. Step 3 explicitly warns against this shift. |

**Related methods:**
- **extends:** PD.METHOD.008 (Strategizing) — within stage 2, "Review Active Work Products"
- **see_also:** PD.METHOD.008 (Strategizing), part 4 of the weekly session — select the week's priority projects and tasks using criteria, without diagnosing blockers

---

> 23 July 2026 — The card moved to the expanded format (Forces + Bias-Annotation). Reference template: `pack/_template/03-methods/_method-card-template.md`.

> 16 December 2026 — A reference to PD.METHOD.008 (Strategizing) replaced the reference to the retired PD.METHOD.017 (Work Product Selection).

