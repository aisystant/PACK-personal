---
created: 2026-03-30
id: PD.SOTA.007
last_updated: 2026-04-01
name: Strategy Hierarchy
related:
  produces: []
  supports:
  - PD.METHOD.008
  - PD.METHOD.009
status: current
summary: 'State-of-the-art basis for Strategizing: a hierarchy of levels (Mission
  → Vision → Monthly R → WeekPlan → DayPlan → Session), cross-level instruments (DEP,
  Caliber, TOC, MAPSTRATEGIC), and a synthesis of five methods (RBM, OKR, TOC, Shape
  Up, JTBD)'
tags:
- strategy
- hierarchy
- OKR
- RBM
- TOC
- JTBD
- shape-up
---

# [PD.SOTA.007] Strategy Hierarchy

---

## Hierarchy of Strategizing Levels

Four levels of Strategizing and three operational levels of execution:

```text
                    S-DEP (PD.WP.005 Dissatisfaction List)
                    Source of meaning across the hierarchy
                    │
MISSION             ├── S1, S3, S8
                    │
VISION (YEAR)       ├── S1, S2, S6, S11 ◄── Thinking Horizon (scope of the vision; Caliber reflects what the person has built)
                    │
MONTHLY R           ├── S1, S4...       ◄── TOC (what is the Monthly Constraint?)
                    │
WEEKPLAN            │                  ◄── MAPSTRATEGIC (system phases)
                    │
DAYPLAN             │
                    │
WORK PRODUCT        ├── O1–O4
                    │
SESSION             │
                    │
                    O-DEP (each entry creates a Work Product once, when recorded)
```

> **Decision (1 April 2026):** The quarterly level (quarterly goals) was removed. The planning horizons are Year (Vision + desired outcomes) → Month (Monthly R) → Week → Day. The quarter added a layer with no tangible benefit. A month is short enough to adjust course, and a year is long enough to set direction.

### Level Descriptions

| Level | Horizon | Document | When It Changes |
|---------|----------|----------|-------------|
| Mission | 10+ years | Strategy.md §Mission | Rarely, when the underlying purpose changes |
| Vision / Year | 1–7 years | Strategy.md §Year | Annually (Annual Session) |
| Monthly R | One month | Strategy.md §Monthly Results | At the first Strategy Session of the month |
| WeekPlan | One week | WeekPlan W{N}.md | Every Monday (Strategy Session) |
| DayPlan | One day | DayPlan YYYY-MM-DD.md | Every morning (Day Open) |
| Work Product (WP) | Weeks to months | WORKPLAN.md (in each Repository) | At creation and completion |
| Session | Hours | WP-context file | Before each work Session |

---

## Cross-Level Tools

Three tools work across the hierarchy rather than at just one level:

| Tool | Entry Level | What It Does |
|-----------|--------------|-----------|
| **Caliber** (PD.CHR.007) | Vision / Year + Monthly R | Shows the level at which the System the person has built already operates and what it needs to reach the next level. The Thinking Horizon describes the scope of the Vision ([Caliber Lens (PD.METHOD.086)](../03-methods/PD.METHOD.086-calibre-lens.md)). |
| **Monthly Constraint** | Monthly R | Identifies the single Constraint that blocks all results at lower levels. |
| **MAPSTRATEGIC** | WeekPlan | Shows the current phase of each System when the Strategist brings the Work Products together. |

**DEP (Dissatisfaction–Emotion–Problem)** is a source, not a tool. Strategic entries (S) inform the upper levels (Mission → Year). Operational entries (O) create specific Work Products.

---

## Synthesis of State-of-the-Art Methods

| Method | What It Contributes | Where It Fits in the Hierarchy |
|-----------|-----------|---------------|
| **RBM** (Results-Based Management) | The chain Impact → Outcomes → Outputs → Activities → Inputs | Entire hierarchy: Mission = Impact, Year = Outcomes, Monthly R = Outputs, Work Products = Activities, h = Inputs |
| **OKR** | Objective (direction) ≠ Key Result (measurable result) ≠ Initiative (work) | Year = Objectives, Monthly R = Key Results, Work Products = Initiatives |
| **TOC** (Theory of Constraints) | One Constraint per level; focus on the bottleneck | Monthly Constraint at the Monthly R level; Weekly Constraint at the WeekPlan level |
| **Shape Up** | Appetite (time budget in hours) → Bet (result) → Scope (work) | Monthly R = Bet with an Appetite; Work Products = Scope |
| **JTBD** | Jobs (why) are distinct from Solutions (what to do) | S-DEP = Jobs; Year and Monthly R = Solutions for those Jobs |

---

## Key Distinctions

| Distinction | Why It Matters |
|-----------|-------------|
| Strategizing ≠ Planning (D.017) | Strategizing decides WHAT to do. Planning determines WHEN and HOW to do it. |
| S-DEP ≠ O-DEP | Strategic entries provide a source of meaning and rarely change. Operational entries create specific Work Products and change often. |
| Year Vision (Objectives) ≠ Monthly R (Key Results) | The Year sets desired states and direction. Monthly R defines a measurable result for the month that moves the Year forward. |
| The quarter is not a level in the hierarchy | A quarter adds a layer without adding value. A month is short enough to adjust course, and a year is long enough to set direction. |
| Work Product (Initiative) ≠ Task | A Work Product is an Artifact with completion criteria and a budget. A Task is an action without a completion criterion. |
| Monthly Constraint ≠ Priority | The Constraint blocks EVERYTHING else. Priority reflects importance, all else being equal. |

---

## Links Between Levels (What to Make Explicit)

```text
Year (desired outcomes) ←── Monthly R (column links to a desired outcome for the Year)
Monthly R               ←── DEP (DEP column)
Monthly R               ←── Work Products (Work Products → Results table in Strategy.md)
WeekPlan                ←── MAPSTRATEGIC (rollup of system phases)
Work Product            ←── O-DEP (record the operational DEP entry when creating the Work Product)
```

---

## Revision Criterion

The status changes if:
- A method integrates all five methods into one formal system and demonstrates its effectiveness for individual strategists.
- Practice shows that one of the five methods conflicts with the others in IWE.

> 16 December 2026 — The author decided to distinguish the Thinking Horizon from Caliber in the diagram. Caliber reflects what the person has built (PD.METHOD.086).
> 17 December 2026 — The author confirmed the wording.

