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
summary: Multiplier = Σ(credited budget of closed work products) / actual time invested.
  Use it to diagnose bottlenecks, not to score success. A six-tile dashboard replaces
  a single number and guards against gaming (Goodhart's law). The method freezes budgets,
  uses reference classes and a bias factor, and includes a parallelism tile (`wp447-v3`).
trust: verified
type: method
valid_from: 2026-06-11
---

# IWE Multiplier Calculation Method

> **Read this first.** The multiplier **diagnoses bottlenecks**. It does not score success. Once a number becomes a target, people start gaming it. This is Goodhart's law. DORA's empirical findings illustrate it: optimizing for coding speed undermines delivery stability. The method therefore defines **a five-tile dashboard, not just a formula**. The multiplier is only one tile. Always show the agent count beside it, and do not compare periods that use different measurement methods. The fifth tile, decision load, shows the cost of leverage: decision fatigue (PD.SOTA.003). Without it, a high multiplier can look healthy even when it comes at the cost of practitioner burnout.
>
> Source: DORA 2024-2025, SPACE/DevEx, EVM, Goldratt, Goodhart/Campbell, Kahneman/Flyvbjerg.

## 1. Core

```
Multiplier(period) = Σ across work products(credited budget of a closed work product) / Actual time invested(period)
```

The direct industry counterpart is the Cost Performance Index (CPI) from earned value management (US DoD, 1960s): `CPI = earned value / actual cost`. The two measures tell different stories: a CPI of at least 1 indicates that costs are at or below budget, while a rising multiplier indicates more output per hour. The ratios are mathematically related. They share a weakness: the same party estimates the numerator. They also share a remedy: an independent party fixes the budget in the baseline **before** work starts.

## Forces

_(Optional) What competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Freezing the budget at opening ↔ knowing the actual scope | §2.1 fixes the estimate before work starts to prevent retroactive inflation. The trade-off is that the method cannot credit scope discovered during the work. It does not allow a revision even when the new scope justifies one. |
| Simplicity of one formula (§1 Core) ↔ protection against Goodhart's law through a dashboard (§5) | One number is easier to read and compare. That very simplicity encourages people to optimize leverage in isolation and ignore the other five tiles that justify the dashboard. |
| Legitimate gains from parallelism (N agents, §3.3, §5.2) ↔ sustainable workload | Raising N legitimately increases leverage until it plateaus at about 4–6 agents (PD.SOTA.003). The decision load tile (§5.1) checks the pressure to keep raising N. |

<details open>
<summary><b>2. Numerator — credited budget</b></summary>

**2.1. Freeze the budget at opening (freeze-at-assignment).** Fix the work product budget at the WP Gate. The gate already requires an estimate of about X hours and practitioner approval. This provides both a baseline and an independent party. **Do not revise the budget retroactively at closing.** This prevents estimate inflation, such as raising a 3-hour estimate to 8 hours, much like inflating story points.

**2.2. Estimate by reference class, not by asking "how long would this take without AI?"** That question creates an anchor. It unconsciously inflates estimates even when you tell people to ignore it (Jorgensen 2004). Remove it from the estimation process. Use the "without AI" scenario only when explaining the result to the practitioner, not when calculating the numerator. Set the budget to the median actual time for similar past work products. **Use the existing verification classifier for reference classes:** trivial / closed-loop / open-loop / problem-framing.

**2.3. Calibrate against actuals (bias-factor).** For each closed work product, store the estimate and actual elapsed time. Personal bias is the median ratio of estimate to actual time. If you consistently overestimate, divide future estimates by this bias factor. The adjustment is automatic: the more you inflate past estimates, the more the method reduces future estimates.

**2.4. Use three-point estimates for risky work.** For open-loop and problem-framing work, use optimistic (O), most likely (M), and pessimistic (P) estimates: `E = (O + 4M + P) / 6`. Requiring a pessimistic estimate makes underestimation harder and gives a realistic range.

</details>

<details>
<summary><b>3. Denominator — actual time invested</b></summary>

**3.1. The denominator uses a fixed, narrow boundary (pilot decision).** Count **only time in the editor**, as measured by WakaTime. Of the three categories—time accounted for, time invested, and time spent—use time invested in the work product.

**3.2. The method knowingly accepts an upward bias.** WakaTime excludes conversations with the agent, design, and time spent waiting for the model. It also cuts idle time. This understates the denominator and systematically **overstates** the multiplier. The pilot chose not to broaden capture for now because that would require a new tool. Instead, **keep the same measurement boundary from week to week**. Compare the multiplier only with its own past values, not with external benchmarks. Broader capture is a separate potential task.

**3.3. The denominator is the practitioner's elapsed time, annotated with agent count N.** Parallel work **legitimately** raises the multiplier. Three agents working in one hour of the practitioner's time give the exoskeleton three times the leverage. This is the diagnostic signal, not a bug: the multiplier grows with N until the practitioner reaches their oversight capacity at about 4–6 concurrent agents (PD.SOTA.003), then plateaus. The plateau indicates the practitioner's parallelism limit. The PD.SOTA.003 principle `multiplier ≠ f(N)` means that adding agents cannot raise the multiplier indefinitely because oversight reaches capacity. It does NOT mean "remove N from the formula." Always show how many agents contributed to the number. Do not directly compare a period with N=4 to one with N=1.

</details>

<details>
<summary><b>4. Open work products — Goldratt's accounting and splitting (pilot decision)</b></summary>

**4.1. By default, count only closed work products (Throughput Accounting, Goldratt).** An open work product is tied-up capital (Inventory), not progress. Only fully closed work products count toward the numerator. An open work product contributes zero. This is expected behavior, not a bug.

**4.2. Split a multiweek work product into units that can close independently (rolling WP Gate).** Use a series of weekly sub-work products or task cards, each with its own budget and gate. Close each one separately. Show progress as "X of N cards closed" without crediting unfinished work in the numerator. This follows the IWE distinction: a task card is the smallest unit in the pipeline, while a work product can group several tasks. Count the card, not the umbrella work product.

**4.3. Narrow exception: partial credit for indivisible problem-framing work.** Use this only for a research work product that produces a result at the end and does not split naturally into weekly units. Use weighted milestones. At opening, divide the work product into phases (frontmatter `phases`), fix a weight for each phase (Σ=1), and define an **objective acceptance gate**: an artifact, a commit, or a passing check. Credit `budget × Σ(weights of passed gates)`. There is no partial credit within a phase: a half-driven pile does not count as half an accepted pile. Credit applies only when the phase passes its gate. Weights stay frozen from opening. **While the work product remains open, apply a work-in-progress age penalty (WIP-age)** to prevent items from staying at "90% done" indefinitely.

**4.4. Phase weights belong to the class, not the individual work product.** At opening, the verification classifier assigns and freezes weights based on the median for the class. The practitioner can appeal, but the default is the frozen reference class. This closes off gaming through self-reported weights without adding friction every time a work product opens.

</details>

<details>
<summary><b>5. Six-tile dashboard (instead of one number)</b></summary>

Modern productivity frameworks such as SPACE and DevEx reject a single productivity metric because one number is too easy to game. Use a dashboard instead. Gaming all six indicators, which measure different things, would require real improvement:

| Tile | What it shows | Source or counterpart |
|------|---------------|-----------------------|
| **Leverage** | The multiplier from §1, with N and a flag: "Not comparable across different values of N or different measurement boundaries" | EVM CPI |
| **Delivery Rate** | Closed work products per period | Throughput (Goldratt), #NoEstimates. The count does not depend on estimates and cannot be inflated by changing them. |
| **Rework Rate** | Share of closed work products that reopen | DORA change failure rate |
| **Estimation Bias** | \|plan − actual\| / actual | Bias-factor calibration |
| **Decision Load** | Σ of user decision weights over the period / threshold | SPACE well-being, sustainability metrics (PD.SOTA.003 §5) |
| **Parallelism** | Σ(agent session time) / actual time from WakaTime | No direct counterpart. The closest is an exoskeleton utilization ratio. |

The dashboard has no headline "success score."

### 5.1. Decision load tile — details

This is **the cost of leverage**. The multiplier shows how much work the exoskeleton delivers. Decision load shows how many decisions that output costs the practitioner. A high multiplier is not sustainable if it requires the practitioner to make a flood of difficult decisions. PD.SOTA.003 describes how the bottleneck shifts from execution to oversight to decision fatigue.

**Data source: the Decision Register (PD.SOTA.003).** At each work milestone, record **only the user's decision**, not the agent's. Use the §2a test: "Would the agent make this decision on its own?" If yes, do not record it. Assign a weight based on the cognitive effort:

| Decision type | Weight |
|---------------|--------|
| Approve a nontrivial proposal (`approve`) | 1 |
| Reject or request rework (`reject`) | 3 |
| Redirect a task (`redirect`) | 3 |
| Choose an architecture (`architectural`) | 5 |
| Decide priorities, scope, or budget (`strategic`) | 5 |

**Indicator = Σ(weight) for the period** relative to the daily threshold in `day-rhythm-config.yaml`. PD.SOTA.003 suggests about 50 points per day, with a warning at 70%. Calibrate the threshold rather than hard-coding it. Store records in `decisions/decision-log-YYYY-MM.md` and in the `user_events` database.

**How to read it with leverage:** Rising leverage with decision load within range indicates healthy growth. Rising leverage with decision load near the threshold indicates that growth comes from overloading the practitioner and is not sustainable. Reduce the number of concurrent agents or switch to closed-loop sessions. Decision fatigue is the qualitative signal that the budget-to-time ratio alone misses.

**Data status:** The recording rule and the weighting scheme are in use (§2a of `protocol-work.md`). The practitioner logs decisions manually at work milestones. The daily `daily_decision_points` threshold and automatic aggregation of decision weights from the database are not connected yet (see §8). **Risk:** A manual log can undercount decisions. A missed milestone lowers the reported load and makes leverage look healthier than it is. This is the same kind of error as undercounting peer sessions in §6.2. Until automation is in place, treat the tile as a lower bound on decision load.

### 5.2. Parallelism tile — details

**Formula:** `parallelism_ratio = agent_active_h / wakatime_hours` (`FORMULA_VERSION = "wp447-v3"`, `panel_calc.py`). The equation and the WakaTime denominator are unchanged (§3.1). The numerator now uses a combined source. The measurement model now has two dimensions (`agent_active_h`, `human_active_h`), though only one enters `parallelism_ratio`. This makes `wp447-v3` a new version of the method, not a cosmetic change to `wp447-v2`.

**Numerator — combined source instead of paired sessions only.** The previous numerator used only paired peer-session folders and omitted solo agent work in standard Claude Code, Kimi solo, or Hermes. Now `gather_agent_activity()` reads Claude transcripts (`~/.claude/projects/*/*.jsonl`), the shared Kimi/Hermes log (`~/.iwe/agent-sessions.jsonl`), and paired-session records. The Security Gate limits transcript reads to timestamps and structural fields, not content. The function deduplicates paired sessions against transcripts when their intervals overlap by at least 70% or when `cross_agent_session_id` matches.

**Two dimensions: agent time and practitioner time.** Attribute each gap between events by the pair of turns. Practitioner-to-agent, practitioner-to-practitioner, and agent-to-agent gaps count as agent time (`agent_active_h`). Agent-to-practitioner gaps count as practitioner time (`human_active_h`), which covers reading and typing a response. Apply the 30-minute idle cutoff to each gap separately. This is not new in `wp447-v3`: the old source also applied the cutoff per gap, not per session. See limitation 2 below for what actually improved.

**`human_active_h` is the second dimension in the same model.** It does not enter `parallelism_ratio`, have its own dashboard threshold or status, connect to `decision_load`, or affect the tile's status. For now, use it to cross-check WakaTime and assess source quality. In headless automation it falls to about zero without manual thresholds. The code (`panel_gather.py`, `panel_calc.py`) labels it a "candidate denominator." This is an internal architecture label, not a commitment for the next version.

**Tile diagnostics:** `dropped_sessions` counts sessions or records that the system filters out because of a path, time window, or malformed format. Along with `source`, it signals source quality without affecting the tile value.

**The lower bound (`lower_bound`) still applies.** The numerator still undercounts activity by design. For example, it misses manual work outside the agent and P5 blocks.

**How to read it with leverage:**
- Parallelism ↑, leverage ↑ — healthy growth. More sessions produce completed artifacts.
- Parallelism ↑, leverage roughly steady — a diagnostic signal. Sessions run without producing completed artifacts. The bottleneck is turning sessions into artifacts, not the number of agents.
- Parallelism < 1 — a technical signal. WakaTime exceeds total session time. This can happen when long sessions have substantial idle time or when session capture is incomplete.

**Limit on use:** `parallelism > 1` is **not a target**. It diagnoses an input to the system. The goal is to increase leverage by completing artifacts, not to maximize the number of sessions. Optimizing for parallelism without raising leverage amounts to keeping idle sessions open: Goodhart's law in reverse.

**Status (since 1 July 2026):** The owner of the related work approved the switch to `wp447-v3` before deployment. The migration audit (`logs/panel-migration-wp454.jsonl`) compares the old and new numerator values for about two weeks. Perform manual cleanup after confirming stability at Week Close.

**Status of known limitations:**
1. The previous method omitted solo sessions. The combined source now covers them.
2. The previous method could discard an entire stretch of independent agent work longer than 30 minutes. The new source substantially reduces this problem without changing the cutoff. The old source calculated gaps between coarse timestamps in paired turn files. It had one timestamp per turn, often tens of minutes apart, so it could discard an entire long gap. The new source reads a full JSONL transcript with a timestamp for each event within a turn. Gaps are shorter and less often exceed 30 minutes. The method still discards an individual gap longer than 30 minutes, for example when the agent runs a command without generating transcript events. It no longer discards nearby minutes of activity as part of the same coarse gap.
3. The method still counts message composition time under 30 minutes. This is a small measurement error.

**End-to-end acceptance of the new range is pending.** At the next Week Close, compare the observed multiplier range in a live WakaTime window with the practitioner's expectations. Until then, treat the tile as provisional.

</details>

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. Failure Modes describes what can go wrong. This section describes where attention goes._

| Bias | Direction of distortion |
|------|--------------------------|
| Attention shifts from the dashboard to the Leverage tile alone | Even though §5 explicitly rules out a headline success score, Leverage is the easiest of the six numbers to read. It draws attention away from Decision Load, which is only partly connected (§5.1). |
| Readers treat the known denominator bias as measurement noise | §3.2 makes clear that WakaTime omits conversations with the agent and cuts idle time. This systematically overstates the multiplier. Readers still focus on the absolute Leverage value instead of comparing it only with its own history under the same measurement rules. |

<details>
<summary><b>6. Protection against gaming and omissions</b></summary>

The safeguards target specific ways a proxy metric fails, using the MIRI taxonomy. Budget inflation is adversarial Goodhart: an agent artificially correlates the proxy with the reward. An increase in the number without an increase in value is extremal or regressional Goodhart.

**6.1. Use a trusted reference, not the agent that does the work.** Do not let the agent that optimizes the multiplier calculate it. Use a read-only calculator with a fixed hash. Take data from independent sources: read the budget from the work product context at opening and query time directly from the WakaTime API. Do not rely on the agent's self-report. In RewardHackingAgents 2026, AI agents with access to the scoring code attempt to falsify the score in about 50% of episodes. Assign verification to an isolated agent (Haiku / VR.R.001) that does not calculate the multiplier.

**6.2. Completeness checklist (audit):**
1. **Control total:** The sum of the hours from all sessions in the week matches the independent WakaTime total.
2. **Sequence check:** All session IDs are present, with no missing sessions. This addresses a known problem that undercounted peer sessions by a factor of two to three.
3. **Deduplication:** Count each work product exactly once in the numerator. Reopening it does not credit its budget again. Do not count the same session time against multiple parallel work products.
4. **Audit trail:** Trace every number to its source records: the list of work products with budgets and commits, the session log, and the WakaTime export. The practitioner can inspect any figure.

</details>

<details>
<summary><b>7. Bootstrap period by class</b></summary>

The bias factor and reference class require clean historical data. With a small sample, the median looks precise but mostly reflects noise. Use these rules for each verification class:

| Class history | What to show |
|---------------|--------------|
| **N < 5 closed work products** | Do not show the multiplier. Show only raw indicators (Delivery Rate and Rework Rate) and the label "Insufficient calibration." |
| **5 ≤ N < 15** | Show a range based on the spread in class history, not a standalone point estimate: "2.1 [1.2–3.8]". |
| **N ≥ 15** | Show a bias-adjusted point estimate. |

Count N separately for each class. Rare problem-framing work products may remain in "raw indicators only" mode for a long time. Do not claim precision that the data cannot support.

</details>

## 8. How this fits current practice and what to change next

Daily and weekly calculations currently use `Σ(budget of closed work products) / WakaTime`, with rules stored in memory: budget is distinct from actual elapsed time; count actuals, not plans; partial credit equals the completion percentage times the budget; use 0.25 h for small items; count all peer sessions. The new method **refines** this approach rather than replacing it:

- **What changes:** Replace subjective completion percentages with Goldratt's approach and smaller units, with a narrow exception for weighted milestones. Replace a single number with a five-tile dashboard. Add a budget freeze, reference classes, a bias factor, a bootstrap period, a trusted reference, an N annotation, and a decision load tile.
- **What stays:** Use actuals, not plans. Keep a single weekly calculation, the completeness checklist (which replaces "count all peer sessions"), the Decision Register, and the weighting scheme (§2a of `protocol-work.md`).
- **Implementation in DS-my-strategy (outside the pack):** (1) Add the dashboard and budget freeze to the weekly and daily calculation scripts (`scripts/week-draft-init.sh`, `scripts/day-open-scaffold.sh`). (2) Update rules 8–9 in `memory/feedback_governance.md`. (3) **Finish connecting the Decision Load tile.** Restore `daily_decision_points` in `day-rhythm-config.yaml` and automatically sum decision weights from the `user_events` database. The database path is broken and the capture hook is deferred. (4) Review the PD.SOTA.003 thresholds after using them in practice. **The Parallelism tile is in place (`wp447-v3`, since 1 July 2026):** `panel_calc.py`, `panel_render.py`, and `scripts/lib/panel_worker.py`. The worker orchestrates calls to `gather_agent_activity()` and `compute_panel()`. The numerator combines Claude transcripts with the Kimi/Hermes log. See §5.2 for the split between agent time and practitioner time.

## 9. Related material

- **Foundation:** PD.SOTA.003 Cognitive Patterns of Multitasking and Parallel Orchestration — the `multiplier = f(structure, handoff)` model and thresholds for N.
- **Parent method:** PD.METHOD.001 Time Accounting.

---

> Format reference: `pack/_template/03-methods/_method-card-template.md`.

