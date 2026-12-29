---
id: PD.SOTA.007
name: Strategy Hierarchy
status: current
summary: 'State-of-the-art foundations for Strategizing: a hierarchy of levels (Mission→Vision→Monthly
  R→WeekPlan→Day→Session), cross-cutting inputs and tools (DEP (Dissatisfaction–Emotion–Problem),
  Caliber, TOC, MAPSTRATEGIC), and a synthesis of five methods (RBM, OKR, TOC, Shape
  Up, JTBD)'
created: 2026-03-30
last_updated: 2026-04-01
related:
  produces: []
  supports:
  - PD.METHOD.008
  - PD.METHOD.009
tags:
- strategy
- hierarchy
- OKR
- RBM
- TOC
- JTBD
- shape-up
- DEP (Dissatisfaction–Emotion–Problem)
---

# [PD.SOTA.007] Strategy Hierarchy

---

## Strategizing hierarchy

Four levels of Strategizing and three operational levels:

```
                    S-DEP (PD.WP.005 Dissatisfaction List)
                    Source of meaning across the hierarchy
                    │
MISSION             ├── S1, S3, S8
                    │
VISION (year)       ├── S1, S2, S6, S11 ◄── Thinking horizon (scope of the vision; caliber is based on what the person has built)
                    │
MONTHLY R           ├── S1, S4...       ◄── TOC (What is the Monthly Constraint?)
                    │
WEEKPLAN            │                  ◄── MAPSTRATEGIC (system phases)
                    │
DAYPLAN             │
                    │
WORK PRODUCT        ├── O1–O4 (WP-NNN)
                    │
SESSION             │
                    │
                    O-DEP (each operational entry creates a work product once, when recorded)
```

> **Decision (1 April 2026):** The quarterly level (quarterly goals) was removed. The horizons are now Year (vision and desired outcomes) → Month (R results) → Week → Day. The quarter added a layer without a clear benefit. A month is short enough to adjust course, and a year is long enough to set direction.

### Level descriptions

| Level | Horizon | Document | When to update |
|---------|----------|----------|-------------|
| Mission | 10+ years | Strategy.md § Mission | Rarely, when the underlying purpose changes |
| Vision / Year | 1–7 years | Strategy.md § Year | Annually (Annual Session) |
| Monthly R | Month | Strategy.md § Monthly Results | At the first Strategy Session of the month |
| WeekPlan | Week | WeekPlan W{N}.md | Every Monday (Strategy Session) |
| DayPlan | Day | DayPlan YYYY-MM-DD.md | Every morning (Day Open) |
| Work product (WP) | Weeks to months | WORKPLAN.md (in each repository) | When the work product is created or closed |
| Session | Hours | WP-context file | Before each work session |

---

## Cross-cutting tools

Three tools span the hierarchy. Each enters at a specific level but is not limited to that level:

| Tool | Entry level | What it does |
|-----------|--------------|-----------|
| **Caliber** (PD.CHR.007) | Vision / Year + Monthly R | Shows the level at which the system the person has built already operates and what it needs to reach the next level. The thinking horizon describes the scope of the vision ([PD.METHOD.086](../03-methods/PD.METHOD.086-calibre-lens.md), Caliber Lens). |
| **Monthly Constraint** | Monthly R | Identifies the single constraint that blocks all results at lower levels. |
| **MAPSTRATEGIC** | WeekPlan | Shows the current phase of each system when the strategist aggregates work products. |

**DEP (Dissatisfaction–Emotion–Problem)** is a source, not a tool. Strategic (S) entries inform the upper levels (Mission → Year). Operational (O) entries create specific work products.

---

## Synthesis of state-of-the-art methods

| Method | What we adopt | Where it fits in the hierarchy |
|-----------|-----------|---------------|
| **RBM** (Results-Based Management) | The chain Impact → Outcomes → Outputs → Activities → Inputs | Across the hierarchy: Mission = Impact, Year = Outcomes, R = Outputs, work products = Activities, hours = Inputs |
| **OKR** | Objective (direction) ≠ Key Result (measurable result) ≠ Initiative (work) | Year = Objectives, R = Key Results, work products = Initiatives |
| **TOC** (Theory of Constraints) | One constraint per level, with a focus on the bottleneck | Monthly Constraint at the R level; Weekly Constraint at the WeekPlan level |
| **Shape Up** | Appetite (budget in hours) → Bet (result) → Scope (work) | Monthly R = Bet with an appetite; work products = Scope |
| **JTBD** | Jobs (why) are separate from Solutions (what to do) | S-DEP = Jobs; Year and R = solutions to those Jobs |

---

## Key distinctions

| Distinction | Why it matters |
|-----------|-------------|
| Strategizing ≠ Planning (D.017) | Strategizing chooses WHAT to do. Planning determines WHEN and HOW to do it. |
| S-DEP ≠ O-DEP | Strategic entries provide a source of meaning and change rarely. Operational entries create specific work products and change often. |
| Year vision (Objectives) ≠ Monthly R (Key Results) | The year sets desired states and direction. R is a measurable result for the month that advances an annual objective. |
| The quarter is not a level in the hierarchy | A quarter adds a layer without a clear benefit. A month is short enough to adjust course, and a year is long enough to set direction. |
| Work product (Initiative) ≠ Task | A work product is an artifact with completion criteria and a budget. A task is an action without a completion criterion. |
| Monthly Constraint ≠ Priority | The constraint blocks EVERYTHING else. A priority indicates importance, all else being equal. |

---

## Links between levels (what to make explicit)

```
Year (desired outcomes) ←── Monthly R (column links to a desired outcome for the year)
Monthly R              ←── DEP (DEP column)
Monthly R              ←── Work product (Work Products → Results table in Strategy.md)
WeekPlan               ←── MAPSTRATEGIC (aggregates system phases)
Work product           ←── O-DEP (specify the operational DEP entry when creating the work product)
```

---

## Revision Criterion

The status changes if:
- A new method integrates all five methods into one formal system and demonstrates its effectiveness for individual strategists.
- Practice shows that one of the five methods conflicts with the others in the IWE context.

> 16 December 2026 — The author decided to distinguish the thinking horizon from caliber in the diagram. Caliber is based on what the person has built (PD.METHOD.086).
> 17 December 2026 — The author confirmed the text and the criterion for caliber.

