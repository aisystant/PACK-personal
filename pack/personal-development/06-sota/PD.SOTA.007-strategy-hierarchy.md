---
id: PD.SOTA.007
name: Strategy Hierarchy
status: current
summary: 'State-of-the-art basis for Strategizing: the hierarchy of levels (Mission→Vision→Monthly
  R→WeekPlan→Day→Session), cross-cutting elements (DEP, Caliber, TOC, MAPSTRATEGIC),
  and a synthesis of five methods (RBM, OKR, TOC, Shape Up, JTBD)'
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

Four strategizing levels and three operational levels for execution:

```
                    S-DEP (PD.WP.005 Dissatisfaction List)
                    spans the entire hierarchy as a source of meaning
                    │
MISSION             ├── S1, S3, S8
                    │
VISION (year)       ├── S1, S2, S6, S11 ◄── Thinking horizon (scope of the vision; caliber is based on what the person has built)
                    │
MONTHLY R           ├── S1, S4...       ◄── TOC (what is the monthly constraint?)
                    │
WEEKPLAN            │                  ◄── MAPSTRATEGIC (system phases)
                    │
DAYPLAN             │
                    │
WORK PRODUCT (WP-NNN) ├── O1–O4
                    │
SESSION             │
                    │
                    O-DEP (operational; each entry generates a work product only when first recorded)
```

> **Decision (1 April 2026):** The quarterly level (Q-goals) was removed. The horizons are Year (vision + aspirations) → Month (R, or results) → Week → Day. The quarter added a layer without a clear benefit: a month is short enough to make adjustments, and a year is long enough to set direction.

### Levels

| Level | Horizon | Document | When it changes |
|---------|----------|----------|-------------|
| Mission | 10+ years | Strategy.md §Mission | Rarely, when the underlying purpose changes |
| Vision / Year | 1–7 years | Strategy.md §Year | Annually (Annual Session) |
| Monthly R | Month | Strategy.md §Monthly Results | At the first Strategy Session of the month |
| WeekPlan | Week | WeekPlan W{N}.md | Every Monday (Strategy Session) |
| DayPlan | Day | DayPlan YYYY-MM-DD.md | Every morning (Day Open) |
| Work product (WP) | Weeks to months | WORKPLAN.md (in each repository) | At creation and closure |
| Session | Hours | WP-context file | Before each work session |

---

## Cross-cutting tools

These three tools enter the hierarchy at specific levels but apply across levels:

| Tool | Entry level | What it does |
|-----------|--------------|-----------|
| **Caliber** (PD.CHR.007) | Vision / Year + Monthly R | Shows the level at which the person's system already operates and what it needs to reach the next level. The thinking horizon describes the scope of the vision ([PD.METHOD.086](../03-methods/PD.METHOD.086-calibre-lens.md)). |
| **Monthly Constraint** | Monthly R | Identifies the single constraint that blocks all results at lower levels. |
| **MAPSTRATEGIC** | WeekPlan | Shows the current phase of each system when the strategist aggregates work products. |

**DEP (Dissatisfaction–Emotion–Problem)** is a source, not a tool. Strategic entries (S) inform the upper levels (Mission→Year). Operational entries (O) generate specific work products.

---

## Synthesis of state-of-the-art methods

| Method | What it contributes | Where it fits in the hierarchy |
|-----------|-----------|---------------|
| **RBM** (Results-Based Management) | Impact→Outcomes→Outputs→Activities→Inputs | Entire hierarchy: Mission = Impact, Year = Outcomes, R = Outputs, work products = Activities, h = Inputs |
| **OKR** | Objective (direction) ≠ Key Result (measurable result) ≠ Initiative (work) | Year = Objectives, R = Key Results, work products = Initiatives |
| **TOC** (Theory of Constraints) | One constraint per level; focus on the bottleneck | Monthly Constraint at the R level; Weekly Constraint at the WeekPlan level |
| **Shape Up** | Appetite (budget in hours) → Bet (result) → Scope (work) | Monthly R = Bet with an appetite; work products = Scope |
| **JTBD** | Separates Jobs (why) from Solutions (what to do) | S-DEP = Jobs; Year and R = Solutions for those Jobs |

---

## Key distinctions

| Distinction | Why it matters |
|-----------|-------------|
| Strategizing ≠ Planning (D.017) | Strategizing chooses WHAT to do. Planning specifies WHEN and HOW to do it. |
| S-DEP ≠ O-DEP | Strategic entries provide a source of meaning and rarely change. Operational entries generate specific work products and change often. |
| Annual vision (Objectives) ≠ Monthly R (Key Results) | The annual vision sets desired states and direction. Each monthly R is a measurable result for that month that advances the annual objectives. |
| The quarter is not a level in the hierarchy | A quarter adds an unnecessary layer: a month is short enough to make adjustments, and a year is long enough to set direction. |
| Work product (Initiative) ≠ Task | A work product is a verifiable result with completion criteria and a budget. A task is an action without a completion criterion. |
| Monthly Constraint ≠ priority | The Monthly Constraint blocks EVERYTHING else. Priority tells you what matters more, all else being equal. |

---

## Links between levels (what to make explicit)

```
Year (aspirations) ←── Monthly R (column links to an annual aspiration)
Monthly R          ←── DEP (DEP column)
Monthly R          ←── Work product (work product → results table in Strategy.md)
WeekPlan           ←── MAPSTRATEGIC (aggregates system phases)
Work product       ←── O-DEP (record the operational DEP entry when creating the work product)
```

---

## Revision Criterion

Revise the status if either of these conditions holds:
- A method integrates all five methods into a single formal system and demonstrates its effectiveness for people who do their own strategizing.
- Practice shows that one of the five methods conflicts with the others in IWE.

> 16 December 2026 — The author distinguished the thinking horizon from caliber in the diagram and decided to base caliber on what the person has built (PD.METHOD.086). The agent's text still awaited the author's confirmation.
> 17 December 2026 — The author confirmed the text, including the basis for caliber, and the labels marking it as agent-written were removed.

