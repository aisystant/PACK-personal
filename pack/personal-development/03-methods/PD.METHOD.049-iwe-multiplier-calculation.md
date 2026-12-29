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
summary: Multiplier = Σ(credited budgets of closed work products) / invested wall-clock
  time. The multiplier diagnoses bottlenecks; it does not measure success. A six-indicator
  dashboard replaces a single score and guards against gaming (Goodhart’s law). The
  method uses a budget freeze, reference-class estimates, a bias factor, and a parallelism
  tile (`wp447-v3`).
trust: verified
type: method
valid_from: 2026-06-11
---

# IWE Multiplier Calculation Method

> **Framing (read first).** The multiplier is a **bottleneck diagnostic**, not a measure of success. Once a number becomes a target, people start gaming it. This is Goodhart’s law. DORA provides empirical evidence: optimizing for writing speed undermines delivery stability. The method therefore describes **a dashboard of five indicators, not a single formula**. The multiplier is just one tile. Always show the agent count alongside it, and do not compare periods that use different measurement methods. The fifth tile, decision load, shows the cost of leverage: decision fatigue (PD.SOTA.003). Without it, a high multiplier can look healthy even when it comes at the cost of practitioner burnout.
>
> Source: DORA 2024-2025, SPACE/DevEx, EVM, Goldratt, Goodhart/Campbell, Kahneman/Flyvbjerg).

## 1. Core

```
Multiplier(period) = Σ_work products(credited budget of a closed work product) / Invested wall-clock time(period)
```

The direct industry counterpart is the Cost Performance Index (CPI) from earned value management (US DoD, 1960s): `CPI = earned value / actual cost`. The two measures have different interpretations: a CPI of at least 1 means spending is at or below budget; a rising multiplier means more output per hour. The formulas are mathematically related. The multiplier inherits both the weakness of CPI—the same party estimates the numerator—and its remedy: an independent party fixes the budget in the baseline **before** work starts.

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Freezing the budget at opening ↔ quality of information about the actual scope | §2.1 fixes the estimate before work starts. This prevents retroactive inflation, but the method cannot legitimately account for scope discovered during the work. Revisions are prohibited even when justified. |
| Simplicity of one formula (§1 Core) ↔ protection against Goodhart’s law through a dashboard (§5) | A single number is easier to read and compare. That same ease creates an incentive to optimize leverage in isolation from the other five tiles, which the dashboard is designed to keep in view. |
| Legitimate growth in parallelism (N agents, §3.3, §5.2) ↔ sustainable workload | Increasing N legitimately raises leverage until it plateaus at around 4–6 agents (PD.SOTA.003). The decision load tile (§5.1) keeps the pressure to increase N in check. |

<details open>
<summary><b>2. Numerator — credited budget</b></summary>

**2.1. Freeze the budget at opening (freeze-at-assignment).** Fix the work product budget when it is approved at the WP Gate. The gate already requires an estimate of about X hours and practitioner approval, which provides a baseline and an independent party. **Do not revise the budget retroactively at closing.** This prevents estimates from jumping from 3 to 8 after the fact, a form of inflation also seen with story points.

**2.2. Estimate from a reference class, not by asking “How long would it take without AI?”** This question creates an anchor that unconsciously inflates estimates, even when people are told to ignore it (Jorgensen 2004). Remove it from the estimation process. Use the “without AI” counterfactual only when explaining results to the practitioner, not in the numerator. Instead, set the budget to the median actual time for comparable past work products. **Use the existing verification classification as the reference class:** trivial / closed-loop / open-loop / problem-framing.

**2.3. Calibrate against actuals (bias factor).** For each closed work product, keep the estimate and the actual wall-clock time. The personal bias factor is the median ratio of estimate to actual. If you consistently overestimate, divide future estimates by this factor. The adjustment is automatic: the more you inflate past estimates, the more it reduces future ones.

**2.4. Use three-point estimates for risky work.** For open-loop and problem-framing work, use three estimates: optimistic O, most likely M, and pessimistic P: `E = (O + 4M + P) / 6`. Requiring a pessimistic estimate makes it harder to understate the work and gives a realistic range.

</details>

<details>
<summary><b>3. Denominator — invested wall-clock time</b></summary>

**3.1. Keep the denominator’s scope fixed and narrow.** Count **only time in the editor**, as measured by WakaTime. This is time invested in the work product. Distinguish tracked, invested, and spent time: use invested time.

**3.2. Accept the known overstatement explicitly.** WakaTime does not count conversations with agents, design work, or time spent waiting for model responses. It also excludes idle time. The denominator is therefore too low, and the multiplier is systematically **overstated**. Do not broaden capture now, since that requires a new tool. Instead, **keep the measurement scope unchanged from week to week**. The multiplier is comparable only with its own past values, not with external benchmarks. Broader capture is a separate possible task.

**3.3. Denominator = practitioner wall-clock time, with the agent count N shown alongside it.** Parallelism **legitimately** raises the multiplier: three agents working in one practitioner hour give the exoskeleton threefold leverage. This is not a bug. It is the diagnostic signal itself. The multiplier rises with N until oversight capacity saturates at about 4–6 concurrent agents (PD.SOTA.003), then levels off. The plateau shows the practitioner’s personal ceiling for parallelism. The PD.SOTA.003 principle “multiplier ≠ f(N)” means that adding agents cannot raise the multiplier indefinitely, because oversight capacity saturates. It does NOT mean “remove N from the formula.” Always show how many agents produce the result. Do not directly compare a period with N=4 with a period with N=1.

</details>

<details>
<summary><b>4. Open work products — Goldratt accounting and decomposition</b></summary>

**4.1. By default, count only closed work products (Throughput Accounting, Goldratt).** An open work product ties up capital as inventory; it does not count as progress. Include only fully closed work products in the numerator. An open work product contributes zero. This is intentional.

**4.2. Split multiweek work products into units that can close independently (rolling WP Gate).** Treat a long work product as a chain of weekly subproducts or task cards. Each closes separately with its own budget and gate. Show progress as “X of N cards closed” without counting unfinished work in the numerator. This follows the IWE distinction “task card (atomic pipeline unit) ≠ work product (umbrella for the work).” The card is the unit of accounting, not the umbrella.

**4.3. Narrow exception — partial credit for indivisible problem-framing.** Use this only for a research work product that yields a result at the end and does not split naturally into weekly units. Use weighted milestones instead. At opening, split the work product into phases (frontmatter `phases`), fix each phase’s weight (Σ=1), and define an **objective acceptance gate** (an artifact, a commit, or a passed check). Credit `budget × Σ(weights of passed gates)`. There is no partial credit within a phase: a half-driven pile is not a finished pile. Credit accrues only when the gate closes. The weights stay fixed after opening. **Until the work product closes, apply a work-in-progress age penalty (WIP age)** so items do not remain “90% complete” indefinitely.

**4.4. Phase weights belong to the class, not the individual work product (decision on B4).** At opening, the verification classifier assigns and freezes the weights based on the median for the class’s history. The practitioner can appeal. The frozen reference class is the default. This removes an opportunity to game self-reported weights without adding friction to every opening.

</details>

<details>
<summary><b>5. Six-indicator dashboard (instead of a single number)</b></summary>

Modern productivity research, including SPACE and DevEx, rejects a single productivity metric: one number is too easy to game. The result is a dashboard. The six indicators track different things, so they cannot all improve at once through gaming alone.

| Tile | What it shows | Source or counterpart |
|------|----------------|-----------------|
| **Leverage** | The multiplier from §1, with N and a warning that values are not comparable when N or the measurement scope differs | EVM CPI |
| **Delivery Rate** | Number of closed work products / period | Throughput (Goldratt), #NoEstimates — independent of estimates and not open to estimate manipulation |
| **Rework Rate** | Share of all closed work products that reopen | DORA change failure rate |
| **Estimation Bias** | \|planned − actual\| / actual | Bias factor calibration |
| **Decision Load** | Σ(user decision weights for the period) / threshold | SPACE well-being, sustainability metrics (PD.SOTA.003 §5) |
| **Parallelism** | Σ(agent session time) / WakaTime wall-clock time | No direct counterpart; exoskeleton utilization is the closest |

The dashboard has no headline “success score.”

### 5.1. Decision load tile — details

This tile shows **the cost of leverage**. The multiplier shows how much work the exoskeleton produces; decision load shows how many decisions it costs the practitioner. A high multiplier that requires a flood of difficult decisions is not sustainable. Decision fatigue is the bottleneck described in PD.SOTA.003: execution → oversight → decision fatigue.

**Data source: the Decision Register (PD.SOTA.003).** At each work milestone, record **only the user’s decision**, not the agent’s. Apply the §2a test: “Would the agent do this on its own?” If yes, do not record it. Assign the decision a cognitive weight:

| Decision type | Weight |
|-------------|-----|
| Approve a nontrivial proposal (`approve`) | 1 |
| Reject or request rework (`reject`) | 3 |
| Redirect a task (`redirect`) | 3 |
| Make an architecture choice (`architectural`) | 5 |
| Decide on priorities, scope, or budget (`strategic`) | 5 |

**Indicator = Σ(weights) for the period**, measured against the daily threshold in `day-rhythm-config.yaml`. PD.SOTA.003 proposes about 50 points per day, with a warning at 70%. The value is configurable and subject to calibration. Records go in `decisions/decision-log-YYYY-MM.md` and the `user_events` database.

**How to read it with leverage:** Rising leverage with decision load in the normal range indicates healthy growth. Rising leverage with decision load near the threshold indicates unsustainable growth at the cost of practitioner overload. Reduce the number of concurrent agents or switch to closed-loop sessions. The budget-to-time ratio alone does not capture decision fatigue.

**Data status:** The recording rule and weighting scheme are in use (§2a of `protocol-work.md`). Decisions are logged manually at work milestones. The `daily_decision_points` threshold in the day configuration and automatic aggregation of Σ(weights) from the database are NOT connected yet. See §8 for the remaining integration work. **Risk:** Manual logs can undercount decisions. A missed milestone understates decision load and makes leverage look healthier than it is. This is the same type of error as the undercount of peer sessions in §6.2. Until logging is automated, read the tile as a lower bound on decision load.

### 5.2. Parallelism tile — details

**Formula:** `parallelism_ratio = agent_active_h / wakatime_hours` (`FORMULA_VERSION = "wp447-v3"`, `panel_calc.py`). The algebra stays the same, and the denominator remains WakaTime (§3.1). The numerator now uses a combined source. The model now tracks two measures (`agent_active_h`, `human_active_h`), although only one currently enters `parallelism_ratio`. This is a new version of the method, `wp447-v3`, not a cosmetic update to `wp447-v2`.

**Numerator — a combined source instead of paired sessions alone.** The old numerator used only paired peer session folders. It missed solo agent work in standard Claude Code, Kimi solo, and Hermes. Now `gather_agent_activity()` uses Claude transcripts (`~/.claude/projects/*/*.jsonl`; the Security Gate limits reads to timestamps and structural fields, not content) and the shared Kimi/Hermes log (`~/.iwe/agent-sessions.jsonl`). It deduplicates paired sessions against transcripts using interval overlap of at least 70% or `cross_agent_session_id`.

**Two measures: agent time and practitioner time.** Attribute each gap between events based on the turns on either side. A gap from a practitioner turn to an agent turn, between two practitioner turns, or between two agent turns counts as agent time (`agent_active_h`). A gap from an agent turn to a practitioner turn counts as practitioner time (`human_active_h`), such as time spent reading or typing a reply. Apply the 30-minute idle cutoff to each gap separately. This does not change in `wp447-v3`: the old source also applied the cutoff per gap, not per session. See below for what actually improves known limitation 2.

**`human_active_h` is the second measure in the same model.** It does not enter `parallelism_ratio`. It has no separate threshold or dashboard status, has no link to `decision_load`, and does not affect the tile’s status. For now, use it to cross-check WakaTime and gauge source quality. It approaches zero for headless automation without manual thresholds. The code (`panel_gather.py`, `panel_calc.py`) labels the field a “candidate denominator.” This is an internal architecture label, not a commitment for the next version of the method.

**Tile diagnostics:** `dropped_sessions` counts sessions or records filtered out because of their path, time window, or malformed format. The `source` field signals source quality. Neither affects the tile value.

**The lower bound (`lower_bound`) remains.** The numerator still undercounts by design: it misses manual work outside the agent and P5 blocks.

**How to read it with leverage:**
- Parallelism ↑, leverage ↑ — healthy growth: more sessions yield closed artifacts.
- Parallelism ↑, leverage ≈ constant — a diagnostic signal: sessions run without closing anything. The bottleneck is converting sessions into artifacts, not the number of agents.
- Parallelism < 1 — a technical signal: WakaTime exceeds total session time. This can happen when long sessions contain substantial idle time or when session capture is incomplete.

**Scope of use:** `parallelism > 1` is **not a target**. It diagnoses input to the system. The goal is to increase leverage by closing artifacts, not to increase the session count. Optimizing parallelism without increasing leverage encourages people to keep idle sessions open: Goodhart’s law in reverse.

**Status (since 1 July 2026):** The dashboard owner approved the switch to `wp447-v3` before deployment. A migration audit compares the old and new numerator values for about two weeks. Manual cleanup follows once stability is confirmed at Week Close.

**Changes to known limitations:**
1. Solo sessions did not count. The combined source fixes this.
2. Long stretches of independent agent work over 30 minutes used to count as zero. The new source substantially reduces this loss without changing the 30-minute cutoff per gap. The old source calculated gaps from coarse timestamps in paired-turn files, with one timestamp per turn. Timestamps were often tens of minutes apart, so entire gaps dropped out. The new source reads the full JSONL transcript, with a timestamp for each event within a turn. Gaps are shorter and less often exceed 30 minutes. An individual idle gap longer than half an hour still drops out, for example when an agent runs a command without transcript events. It no longer causes nearby minutes of work to drop out as part of the same large gap.
3. Time spent typing a message for less than 30 minutes still counts. This remains a small measurement error.

**End-to-end acceptance of the new range is still open.** At the next Week Close, compare the multiplier range from a live WakaTime window with the practitioner’s judgment. Until then, treat the tile as provisional.

</details>

## Bias-Annotation

_(Optional) Where the practitioner’s attention tends to drift. This does not duplicate “Failure Modes”: that section describes what can go wrong; this one describes what people tend to focus on._

| Bias | Direction of distortion |
|------|--------------------------|
| Attention drifts from the dashboard to the single Leverage tile | Despite the explicit rule against a headline success score (§5), leverage is the easiest of the six numbers to understand and draws attention away from the decision load tile (§5.1), which is only partly integrated. |
| People treat the known understatement of the denominator as ordinary measurement error | §3.2 makes clear that WakaTime omits agent conversations and excludes idle time, so it systematically overstates the multiplier. Even so, people focus on the absolute leverage value rather than comparing it only with its own past values, as §3.2 requires. |

<details>
<summary><b>6. Protection against gaming and omissions</b></summary>

The safeguards address specific ways a proxy metric can fail in the MIRI taxonomy. Budget inflation is adversarial Goodhart: the agent artificially correlates the proxy with the reward. A rise in the metric without a rise in value is extremal or regressional Goodhart.

**6.1. Use a trusted reference, not the Work Executor.** The agent that optimizes the multiplier does NOT calculate it. Use a read-only calculator with a pinned hash. Get data from independent sources: take the budget from the work product’s context at opening and the time directly from the WakaTime API, not from agent self-reports. Empirical evidence: with access to the calculation code, an AI agent attempts to falsify the score in about 50% of episodes (RewardHackingAgents 2026). Assign verification to an isolated agent (Haiku / VR.R.001) that did not calculate the multiplier.

**6.2. Completeness checklist (audit):**
1. **Control total:** The sum of hours for all sessions in the week matches the independent WakaTime total.
2. **Sequence check:** Check that every `session_id` is present and no sessions are missing. This addresses a known undercount in which the tally included only one-half to one-third of the peer session time.
3. **Deduplication:** Count each work product exactly once in the numerator. Reopening it does not add its budget again. Do not count the same session time against multiple parallel work products.
4. **Audit trail:** Trace every number to its primary records: the list of work products with budgets and commits, the session log, and the WakaTime export. The practitioner can trace any number.

</details>

<details>
<summary><b>7. Bootstrap period by class</b></summary>

The bias factor and reference class both need clean historical data. With a small sample, the median gives noise the appearance of precision. Apply the following rules to each verification class:

| Class history | What to show |
|----------------|----------------|
| **N < 5 closed work products** | Do NOT show the multiplier. Show only raw indicators (delivery rate and rework rate) and an “Insufficient calibration data” badge. |
| **5 ≤ N < 15** | Show an interval, not a point estimate: “2.1 [1.2–3.8]”, based on the spread of the class’s historical values. |
| **N ≥ 15** | Show a bias-adjusted point estimate. |

Count N separately for each class. Rare problem-framing work products can remain in raw-indicators-only mode for a long time. The multiplier should not imply precision the data cannot support.

</details>

## 8. How this fits current practice and what to change next

The daily and weekly calculations currently use `Σ(budgets of closed work products) / WakaTime`. The existing rules distinguish budget from wall-clock time, use actuals rather than plans, calculate partial credit as percentage × budget, assign 0.25h to small items, and count all peer sessions. The new method **refines** the approach rather than replacing it:

- **Changes:** Replace subjective percent complete with Goldratt accounting and decomposition, with a narrow exception for weighted milestones. Replace one number with a five-indicator dashboard. Add the budget freeze, reference-class estimates, the bias factor, the bootstrap period, the trusted reference, the N annotation, and the decision load tile.
- **Stays the same:** Use actuals rather than plans, keep one weekly calculation, keep the completeness checklist (previously “count all peer sessions”), and retain the Decision Register and weighting scheme (§2a of `protocol-work.md`).
- **Implementation in DS-my-strategy (outside the pack):** (1) Add the dashboard and budget freeze to the weekly and daily calculation scripts (`scripts/week-draft-init.sh`, `scripts/day-open-scaffold.sh`). (2) Update Rules 8–9 in `memory/feedback_governance.md`. (3) **Finish integrating the decision load tile:** restore `daily_decision_points` in `day-rhythm-config.yaml` and connect automatic aggregation of decision weights from `user_events`. The database path stopped working, and the capture hook was deferred. (4) Review the thresholds in PD.SOTA.003 after trial use. **The parallelism tile is implemented (`wp447-v3`, since 1 July 2026):** `panel_calc.py` + `panel_render.py` + `scripts/lib/panel_worker.py` (the orchestrator that calls `gather_agent_activity()` and `compute_panel()`). The numerator uses the combined source of Claude transcripts and the Kimi/Hermes log. See §5.2 for the split between agent time and practitioner time.

## 9. Related material

- **Foundation:** PD.SOTA.003 “Cognitive Patterns of Multitasking and Parallel Orchestration” — the concept `multiplier = f(structure, handoff)` and thresholds for N.
- **Parent method for time accounting:** PD.METHOD.001 “Time Accounting”.

---

> On 23 July 2026, the card moved to the expanded format with Forces and Bias-Annotation. Format reference: `pack/_template/03-methods/_method-card-template.md`.

