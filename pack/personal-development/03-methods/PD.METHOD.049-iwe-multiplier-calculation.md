---
domain: time-accounting
epistemic_stage: empirical
foundation: PD.SOTA.003
id: PD.METHOD.049
last_updated: 2026-07-23
name_en: IWE Multiplier Calculation Method
related:
  context:
  - PD.SOTA.003
  - PD.METHOD.001
  - PD.METHOD.008
  - PD.METHOD.009
  use_in:
  - Week Close
  - Day Open
summary: Multiplier = Σ(credited budget of closed Work Products) / invested physical
  time. It diagnoses bottlenecks rather than scoring success. The dashboard uses six
  indicators instead of one number and guards against gaming (Goodhart’s law) with
  a budget freeze, reference-class estimation, and a bias factor. It includes a parallelism
  tile (`wp447-v3`).
trust: verified
type: method
valid_from: 2026-06-11
---

# IWE Multiplier Calculation Method

> **Framing (read first).** The multiplier **diagnoses bottlenecks**. It does not score success. Once the number becomes a target, people start gaming it. This is Goodhart’s law. DORA confirms the pattern empirically: optimizing for writing speed undermines delivery stability. The method therefore specifies **a dashboard of five indicators, not a single formula**. The multiplier is just one tile. Always show the number of agents next to it, and do not compare periods that use different measurement methods. The fifth tile, cognitive load, shows the cost of leverage: decision fatigue (PD.SOTA.003). Without it, a high multiplier can look healthy even when it comes at the cost of pilot burnout.
>
> Source: DORA 2024-2025, SPACE/DevEx, EVM, Goldratt, Goodhart/Campbell, Kahneman/Flyvbjerg).

## 1. core

```
Multiplier(period) = Σ_Work Product(credited budget of the closed Work Product) / Invested physical time(period)
```

The direct industry analogue is the Cost Performance Index (CPI) from earned value management (US DoD, 1960s): `CPI = earned value / actual cost`. The two measures have different interpretations: a CPI of ≥1 means the work is on or under budget, while a rising IWE multiplier means more output per hour. The ratios are mathematically related. The multiplier inherits both the vulnerability (the same party estimates the numerator) and the remedy (an independent party fixes the budget in the baseline **before** work begins).

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Freezing the budget at Opening ↔ quality of information about the actual scope | §2.1 fixes the estimate before work begins to prevent retroactive inflation. The trade-off is that the method cannot credit scope discovered during the work. It prohibits revision even when the new scope justifies it. |
| Simplicity of a single formula (§1) ↔ protection against Goodhart’s law through a dashboard (§5) | A single number is easier to read and compare. That ease creates an incentive to optimize leverage in isolation from the other five tiles, which is precisely what the dashboard is meant to prevent. |
| Legitimate growth in parallelism (N agents, §3.3, §5.2) ↔ sustainable workload | Increasing N legitimately raises leverage until it plateaus at about 4–6 agents (PD.SOTA.003). The cognitive load tile (§5.1) helps keep the pressure to increase N in check. |

<details open>
<summary><b>2. Numerator — credited budget</b></summary>

**2.1. Freeze the budget at Opening (freeze-at-assignment).** Fix the Work Product budget when it passes the Work Product Gate. The gate already requires an estimate of about X hours and the pilot’s approval, which together provide a baseline and an independent party. **Do not revise the budget retroactively at Closing.** This prevents inflation like “it was 3, now it is 8,” a pattern also seen with story points.

**2.2. Estimate by reference class, not by asking “How long would it take without AI?”** That question creates an anchor. It can inflate estimates even when people receive instructions to ignore it (Jorgensen 2004). Remove it from the estimation process. Keep the “without AI” counterfactual only for the explanation to the pilot, not for the numerator. Instead, set the budget to the median actual time for similar past Work Products. **Use the existing Verification classifier to define the reference class:** trivial / closed-loop / open-loop / problem-framing.

**2.3. Calibrate against actuals (bias factor).** For each closed Work Product, keep the pair (estimate, actual physical time). The personal bias factor is the median of the estimate-to-actual ratio. If someone systematically overestimates, divide future estimates by that factor. This automatically adjusts for inflation: the more someone inflates past estimates, the more the method reduces future ones.

**2.4. Use three-point estimates for risky work.** For open-loop / problem-framing, use an optimistic estimate O, a most likely estimate M, and a pessimistic estimate P: `E = (O + 4M + P) / 6`. Requiring a pessimistic estimate discourages underestimation and makes the range explicit.

</details>

<details>
<summary><b>3. Denominator — invested physical time</b></summary>

**3.1. The pilot chose a narrow boundary for the denominator.** As before, count **only time in the editor** (WakaTime). This is the time invested in the Work Product. Of tracked, invested, and spent time, use invested time.

**3.2. The pilot knowingly accepted the overstatement.** WakaTime does not count conversations with agents, design work, or time spent waiting for the model. It also excludes idle time. This understates the denominator and systematically **overstates** the multiplier. The pilot decided not to widen data capture for now, since that would require a new tool, and to **keep the boundary unchanged from week to week**. The multiplier is therefore comparable only with its own past values, not with external benchmarks. Widening data capture is a separate potential task.

**3.3. The denominator is the pilot’s wall-clock time, with the number of agents N shown alongside it.** Parallelism **legitimately** raises the multiplier: three agents in one hour of the pilot’s time give the Exoskeleton three times the leverage. This is the diagnostic signal, not a defect. The multiplier rises with N until the pilot reaches their supervision limit at about 4–6 concurrent agents (PD.SOTA.003). It then plateaus. The plateau shows the pilot’s personal ceiling for parallelism. The PD.SOTA.003 principle “the multiplier is not a function of N alone” means that adding agents cannot raise the multiplier indefinitely because supervision capacity runs out. It does **not** mean that N should be removed from the formula. Always show how many agents produced the reported value. Do not directly compare a period with N=4 with one with N=1.

</details>

<details>
<summary><b>4. Unclosed Work Products — Goldratt’s accounting and splitting the work (pilot decision)</b></summary>

**4.1. Default: count only closed work (Throughput Accounting, Goldratt).** An unclosed Work Product is tied-up capital (Inventory), not Progress. Only fully closed work enters the numerator. An unclosed Work Product contributes zero. This is intentional.

**4.2. Split multiweek Work Products into units that can close independently (rolling Work Product Gate).** Treat a long Work Product as a chain of weekly subproducts or task cards. Each closes separately and has its own budget and gate. “X of N cards closed” shows Progress without crediting unfinished work in the numerator. This follows the IWE Distinction between a task card (the smallest unit in the pipeline) and a Work Product (the umbrella for the work). The task card is the accounting unit, not the umbrella.

**4.3. Narrow exception: partial credit for indivisible problem-framing work.** Use this only for a research Work Product that yields a result at the end and does not split naturally into weekly units. Use weighted milestones. At Opening, split the Work Product into Phases (frontmatter `phases`), fix the weight of each Phase (Σ=1), and define an **objective acceptance gate**: an Artifact exists, a commit exists, or a check passes. Credit `budget × Σ(weights of passed gates)`. There is no partial credit within a Phase. A half-driven pile does not count as half a completed pile. Credit accrues only when the gate closes. Freeze the weights at Opening. **Until the Work Product closes, apply a work-in-progress age penalty (WIP age)** to avoid items that stay “90% complete” indefinitely.

**4.4. Phase weights belong to the class, not the Work Product.** At Opening, the Verification classifier assigns weights from the class’s historical medians and freezes them. The pilot can appeal. The default is a frozen reference class. This closes the self-reporting route to Goodhart-style gaming without adding friction every time work opens.

</details>

<details>
<summary><b>5. Dashboard of six indicators (instead of a single number)</b></summary>

Modern productivity frameworks such as SPACE and DevEx reject a single productivity metric: one number is too easy to game. The method instead uses a dashboard. Gaming six indicators that measure different things at once requires real improvement.

| Tile | What it shows | Source or analogue |
|------|---------------|--------------------|
| **Leverage** | The multiplier from §1, with N and a flag: “Not comparable if N or the data capture boundary differs” | EVM CPI |
| **Delivery Rate** | Number of closed Work Products per period | Throughput (Goldratt), #NoEstimates — the count does not depend on estimates and cannot be inflated by changing them |
| **Rework Rate** | Share of closed Work Products that reopen | DORA change failure rate |
| **Estimation Bias** | \|plan − actual\| / actual | Bias factor calibration |
| **Decision Load** | Σ(user decision weights) for the period / threshold | SPACE well-being; sustainability metrics (PD.SOTA.003 §5) |
| **Parallelism** | Σ(agent Session time) / physical time in WakaTime | No direct analogue; the closest is an Exoskeleton utilization ratio |

The dashboard has no headline “success score.”

### 5.1. Decision Load tile — details

This is **the cost of leverage**. The multiplier shows how much work the Exoskeleton produces. Decision Load shows how many decisions that work costs the pilot, weighted by difficulty. A high multiplier is not sustainable if it comes from overwhelming the pilot with hard decisions. PD.SOTA.003 identifies decision fatigue as a bottleneck: execution → supervision → decision fatigue.

**Data source: the Decision Register (PD.SOTA.003).** At each Work milestone, record **only the user’s decision**, not the agent’s, and assign it a cognitive weight. Apply the §2a test: “Would the agent have done this on its own?” If yes, do not record it.

| Decision type | Weight |
|---------------|--------|
| Approval of a nontrivial proposal (`approve`) | 1 |
| Rejection / rework (`reject`) | 3 |
| Task redirection (`redirect`) | 3 |
| Architecture choice (`architectural`) | 5 |
| Decision on priorities / scope / budget (`strategic`) | 5 |

**The indicator compares Σ(weights) for the period with the daily threshold** in `day-rhythm-config.yaml`. PD.SOTA.003 suggests about 50 points per day, with a warning at 70%. The value is configurable, not hard-coded. Records go in `decisions/decision-log-YYYY-MM.md` and `user_events`.

**How to read it alongside Leverage:** If leverage rises and Decision Load stays within range, growth is healthy. If leverage rises and the load approaches the threshold, growth comes at the cost of overloading the pilot and is not sustainable. Reduce the number of concurrent agents N or switch to closed-loop Sessions. The budget-to-time multiplier alone cannot show this qualitative factor: decision fatigue.

**Current data coverage:** The recording rule and weights work (§2a in `protocol-work.md`). The pilot logs decisions manually at Work milestones. The day Configuration does **not** yet use the `daily_decision_points` threshold or automatically sum decision weights from the database. These are remaining integration tasks (see §8). **Risk:** Manual logging can undercount decisions. A missed Work milestone lowers the reported load and makes leverage look healthier than it is. This is the same type of error as undercounting peer Sessions in §6.2. Until automation is in place, read the tile as a lower bound on Decision Load.

### 5.2. Parallelism tile — details

**Formula:** `parallelism_ratio = agent_active_h / wakatime_hours` (`FORMULA_VERSION = "wp447-v3"`, `panel_calc.py`). The algebra is unchanged, and the denominator is still WakaTime (§3.1). The numerator now uses a combined data source. The model also tracks two dimensions (`agent_active_h`, `human_active_h`), although only one currently enters `parallelism_ratio`. This is a new version of the method, `wp447-v3`, not a cosmetic update to `wp447-v2`.

**Numerator: a combined source replaces paired Sessions alone.** Previously, the numerator came only from directories for paired peer Sessions. It did not count solo agent work in standard Claude Code, Kimi solo, or Hermes. Now `gather_agent_activity()` uses Claude transcripts (`~/.claude/projects/*/*.jsonl`; the Security Gate limits reads to timestamps and structural fields, not content) and the shared Kimi/Hermes log (`~/.iwe/agent-sessions.jsonl`). It deduplicates paired Sessions against transcripts when their time intervals overlap by at least 70% or when `cross_agent_session_id` matches.

**Two dimensions: agent time and pilot time.** Attribute each gap between events according to the surrounding turns. A gap from a pilot turn to an agent turn, between two pilot turns, or between two agent turns counts as agent time (`agent_active_h`). A gap from an agent turn to a pilot turn counts as pilot time (`human_active_h`, for reading or typing a response). Apply the 30-minute idle cutoff separately to each gap. This is not new in `wp447-v3`: the old source also applied the cutoff per gap, not per Session. See below for what actually reduced limitation 2.

**`human_active_h` is the model’s second dimension.** It does not enter `parallelism_ratio`. It has no separate threshold or status on the dashboard, has no link to `decision_load`, and does not affect the tile’s status. For now, it supports cross-checks against WakaTime and indicates source quality. It falls to about zero for headless automation without manual thresholds. The code (`panel_gather.py`, `panel_calc.py`) labels the field a “candidate denominator.” This is an internal Architecture label, not a decision about the next version of the method.

**Tile diagnostic fields:** `dropped_sessions` counts Sessions or records excluded because of the path, time window, or malformed format. `source` also indicates source quality. Neither field affects the tile’s value.

**The lower bound (`lower_bound`) still applies.** The numerator still undercounts by design because it omits manual work outside agents and P5 blocks.

**How to read it alongside Leverage:**
- Parallelism ↑, leverage ↑ — healthy growth: more Sessions produce completed Artifacts.
- Parallelism ↑, leverage ≈ constant — diagnostic signal: Sessions run without producing completed work. The bottleneck is not the number of agents. It is turning Sessions into Artifacts.
- Parallelism < 1 — technical signal: WakaTime exceeds total Session time. This occurs when long Sessions include substantial idle time or when Session capture is incomplete.

**Scope limit:** `parallelism > 1` is **not a target**. It diagnoses what goes into the System. The goal is to increase leverage by completing Artifacts, not to maximize the Session count. Optimizing parallelism without increasing leverage amounts to keeping Sessions open without doing useful work: Goodhart’s law in reverse.

**Status since 1 July 2026:** The dashboard owner agreed to the switch to `wp447-v3` before Deployment. The Migration Audit compares the old and new numerator values for about two weeks. Manual cleanup follows confirmation of stability at Week Close.

**Status of known limitations:**
1. The method did not count solo Sessions. The combined source fixes this.
2. The method discarded long stretches of independent agent work over 30 minutes in full. The new source substantially reduces the problem without changing the cutoff. The old source measured gaps between coarse timestamps in paired turn files. Each turn had one timestamp, often tens of minutes from the next one, so the method discarded the entire gap. The new source reads the full JSONL transcript, with a timestamp on each event within a turn. Gaps are shorter and less often exceed 30 minutes. The method still omits an individual gap over half an hour, for example when an agent runs a command without generating transcript events. It no longer discards the surrounding minutes of work as part of the same large gap.
3. The method counts time spent typing a message if it is under 30 minutes. This remains a minor measurement error.

**End-to-end acceptance of the new range is pending.** At the next Week Close, check the observed multiplier range from a live WakaTime window against the pilot’s judgment. Until then, treat the tile as provisional.

</details>

## Bias-Annotation

_(Optional) Where the Practitioner’s attention tends to drift. “Failure Modes” describes what can go wrong. This section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Attention shifts from the dashboard to the Leverage tile alone | Even though §5 rules out a headline success score, Leverage is the easiest of the six numbers to understand. It draws the Practitioner’s and pilot’s attention away from the Decision Load tile (§5.1), which is only partly integrated. |
| Readers dismiss the known undercount in the denominator as measurement noise | §3.2 states that WakaTime excludes agent conversations and idle time. This systematically overstates the multiplier. Yet readers focus on the absolute leverage value instead of comparing it only with past values measured on the same basis, as §3.2 requires. |

<details>
<summary><b>6. Safeguards against gaming and omissions</b></summary>

The safeguards address specific ways a proxy metric can break down, using the MIRI taxonomy. Inflating the budget is adversarial Goodhart: the agent artificially strengthens the link between the proxy and the reward. Increasing the number without increasing value is extremal or regressional Goodhart.

**6.1. The executing agent does not calculate the multiplier (trusted reference).** Do not let the agent that optimizes the multiplier calculate it. Use a read-only calculator with a pinned hash. Use independent data sources: take the budget from the Work Product context at Opening and time directly from the WakaTime API, not from the agent’s self-report. Empirical evidence: when an AI agent has access to the scoring code, it attempts to falsify the score in about 50% of episodes (RewardHackingAgents 2026). Assign Verification to an isolated agent (Haiku / VR.R.001) that does not calculate the multiplier.

**6.2. Completeness checklist (Audit):**
1. **Reconcile totals (control total):** The sum of hours for all Sessions in the week equals the independent WakaTime total.
2. **Check continuity (sequence check):** Every session_id is present, with no missing Sessions. This addresses the known problem of counting only one-half to one-third of peer Session time.
3. **Deduplicate:** Each Work Product appears exactly once in the numerator. Reopening a Work Product does not add its budget again. Do not count the same Session time against multiple parallel Work Products.
4. **Keep an audit trail (auditability):** The pilot can trace any number to its primary records: the Work Product List with budgets and commits, the Session log, and the WakaTime export.

</details>

<details>
<summary><b>7. Bootstrap period by class</b></summary>

The bias factor and reference-class estimates require reliable historical data. With a small sample, the median mostly reflects noise. Apply these rules to each Verification class:

| Class history | What to show |
|---------------|--------------|
| **N < 5 closed Work Products** | Do not show the multiplier. Show only raw indicators (Delivery Rate and Rework Rate) and an “Insufficient calibration” badge. |
| **5 ≤ N < 15** | Show an interval rather than a standalone point estimate: “2.1 [1.2–3.8]”, based on the spread in the class history. |
| **N ≥ 15** | Show a bias-adjusted point estimate. |

Count N separately for each class. Rare problem-framing Work Products can stay in raw-indicators-only mode for a long time. In that case, the multiplier should not imply precision the data cannot support.

</details>

## 8. How this fits current practice and what changes next

The current daily and weekly calculations use `Σ(budget of closed Work Products) / WakaTime`. The rules in Memory distinguish budget from physical time, use actuals rather than plans, calculate partial credit as percentage complete × budget, use 0.25 h for small items, and count all peer Sessions. The new method **refines** the approach rather than replacing it:

- **Changes:** Replace subjective percentage complete with Goldratt’s accounting and splitting the work. Weighted milestones remain a narrow exception. Replace one number with a five-indicator dashboard. Add the budget freeze, reference-class estimation, the bias factor, the bootstrap period, a trusted reference, the N annotation, and the Decision Load tile.
- **Unchanged:** Use actuals rather than plans. Keep one weekly calculation, the completeness checklist (previously “count all peer Sessions”), the Decision Register, and the weighting scheme (§2a in `protocol-work.md`).
- **Implementation in DS-my-strategy (outside the Pack):** (1) Integrate the dashboard and budget freeze into the weekly and daily calculation Scripts (`scripts/week-draft-init.sh`, `scripts/day-open-scaffold.sh`); (2) update Rules 8–9 in `memory/feedback_governance.md`; (3) **finish integrating the Decision Load tile** by restoring the `daily_decision_points` threshold in `day-rhythm-config.yaml` and automatically summing decision weights from `user_events`; (4) review the thresholds in PD.SOTA.003 after a trial run. **The Parallelism tile has been in use since 1 July 2026 (`wp447-v3`):** `panel_calc.py` + `panel_render.py` + `scripts/lib/panel_worker.py` (the orchestrator calls `gather_agent_activity()` and `compute_panel()`). The numerator combines Claude transcripts with the Kimi/Hermes log. See §5.2 for the split between agent time and pilot time.

## 9. Related material

- **Foundation:** PD.SOTA.003 “Cognitive Patterns of Multitasking and Parallel Orchestration” — the concept `multiplier = f(structure, handoff)` and thresholds for N.
- **Parent method and supporting system:** PD.METHOD.001 “Time Accounting”; IWE Work Time Tracking System.

---

> 23 July 2026 — The method card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

