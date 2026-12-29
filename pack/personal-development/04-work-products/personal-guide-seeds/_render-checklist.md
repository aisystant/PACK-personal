---
id: PD.WP.019.render-checklist
owner: user
related:
  method: DP.M.241
  verifies: PD.WP.019
status: active
title: Personal Guide Render Checklist
type: work-product-form
valid_from: 2026-07-06
---

# Personal Guide Render Checklist

> Use this checklist for every daily and weekly render. It has two parts: content
> (whether the render uses all generation inputs) and operations (output format,
> the Input–Action–Output Cascade, and processes). Record the results in `checks/<date>.md`
> in the pilot's guide repository. Statuses: ✅ meets the requirement · 🟡 partially meets it ·
> ❌ does not meet it · ⏳ approved, not yet implemented · ⬜ not applicable.

<details open>
<summary><b>Part 1. Content — generation inputs</b></summary>

> Every row has the same requirement: the input is present and up to date at render time,
> and the output (the guide file or the dashboard) shows how the render uses it.

| No. | Input | Producer (source) | Evidence in the output |
|---|------|------------------------|---------------|
| 1.1 | Development profile: qualification degree, stage (for the Learner degree), and capability breakdowns | Platform database, snapshot from the Diagnostician | The guide names the degree and uses it to frame the narrative. The data match across all files. |
| 1.2 | Bottleneck (the actual weak slot in the derived profile) | Derived profile | The daily topic or assignment addresses the weak slot. The dashboard explains it. |
| 1.3 | Qualification framework: depth, target length, and weights for the three programs (Personal Development (LR), Work Development (RR), and Research Development (IR)) | Table of weights by degree | Each program with a positive weight has its own substantive paragraph that does not repeat the others. How closely the space given to each program matches its weight is a published observation, not an acceptance criterion. |
| 1.4 | Qualification seed (framework, levers, meme, and question of the day) | Pack, personal-guide-seeds | The daily topic draws on the levers. The frontmatter accurately reports the seed status. |
| 1.5 | Stage and domain seeds (for the Learner degree) | Pack, stage + domain | The language and examples match the stage and domain. |
| 1.6 | Snapshot of the universal guides (no more than 48 hours old, with excerpts by program) | Nightly collection from the platform | The text includes an actual excerpt and a “Read the full guide” link to the source. |
| 1.7 | Monthly strategic contract: monthly goals, dissatisfactions, the weekly bottleneck, and links between work products and goals | Derived strategy contract | The topic reflects the contract. The frontmatter accurately reports `ok`, `stale`, or `missing`. **If the status is `stale`, the guide itself says so before presenting the bottleneck diagnosis.** The text does not quote dissatisfactions verbatim. |
| 1.8 | Link between dissatisfactions and the bottleneck | Dissatisfaction document | The weekly “Why this matters to you now” section paraphrases the link. |
| 1.9 | Active work products and WeekPlan | Active work product registry + WeekPlan | “In practice” gives a concrete next step for the priority work product. The weekly bottleneck, not the budget, sets the priority. The dashboard agenda is up to date. |
| 1.10 | Monthly topic | Monthly topic file in the repository | The weekly topic aligns with the monthly topic. |
| 1.11 | Activity over the past seven days + environment metrics | Event log | Numbers appear only on the dashboard (“Period statistics”). The guide explains the findings in words. |
| 1.12 | Pilot reflections from the past seven days (what I learned / what I will do tomorrow) | The bot (`history/*-reflection.md`) is active for everyone. Two additional channels are **off by default and require opt-in**: the VS Code session ledger (`session_reflection`/`preclose_retro`, enabled by `use_ledger_reflections`) and the “My Day” project in claude.ai (`PD-metrics/reflection/`, enabled by `use_pd_metrics_reflections`). Most installations use only the bot channel. The frontmatter field `reflection_sources` reports the count for each channel. | The pilot's stated intention sets the day's priorities. If none of the enabled channels has reflections, the guide continues without them and says so rather than inventing any. |
| 1.13 | Previous day (previous focus) | Yesterday's guide file | The guide builds on the previous topic instead of repeating it word for word. |
| 1.14 | Assignment selection: degree × bottleneck × domain + gap detector | Assignment selector | The assignment appears on the dashboard. The frontmatter accurately reports whether it matches the bottleneck. |
| 1.15 | Multi-program context (if the pilot enables it) | Workshop context | The guide uses this context without duplicating the main program. |
| 1.16 | Development outside explicit work products | Reserved (the pilot has not decided what to cover) | For now, the guide marks this as “not covered.” |

</details>

<details>
<summary><b>Part 2. Operations</b></summary>

**A. Output format**

| No. | Requirement |
|---|-----------|
| 2.1 | Daily guide: a “Today, [date]” header, a separate heading for the daily topic, six required sections (In one sentence / Concepts / Explanation / In practice / What to watch for / Reflection question), and “Recall the concepts” as the final section. |
| 2.2 | Weekly guide: Who you are now → Weekly topic → Reference material (concepts + links) → Four areas of mastery in words → Method of the week → Your projects → Weekly assignment → Rhythm. |
| 2.3 | Dashboard: “Where you are now” (degree by name + an explanation of the bottleneck) / “Period statistics” / “Work agenda” (current work products, with full titles) / “Today's assignment” (one verifiable assignment). |
| 2.4 | Naming: refer to the degree and stage by name only. Do not use “stage” for degrees above Learner. |
| 2.5 | Length: the text falls no more than 15% below the target in the file header. The learning material is substantive and contains no padding. |
| 2.6 | Style: the guide uses plain Russian. It contains no English jargon, methodology codes, internal sections, or statistics. |
| 2.7 | Assignments and numbers appear only on the dashboard. The guide discusses work products only in “In practice,” with a brief mention allowed in “What to watch for.” |
| 2.8 | All links in the body resolve. Code checks them; the model does not invent links. |
| 2.9 | Sensitive information: the public repository does not quote dissatisfactions verbatim or include data from the family domain. |

**B. Input–Action–Output Cascade (six principles)**

| No. | Principle | Guide requirement |
|---|---------|---------------------------|
| 2.10 | Triad | The daily file has an input (the source of the topic), an action (the learning material), and an output (the reflection question → history/). |
| 2.11 | Continuity | Yesterday's output feeds today's input. The next render uses the reflection. |
| 2.12 | Input invariant | Every input either comes from the cascade or carries an external label. Strategy comes from the derived strategy contract, not from parsing a single monolithic document. |
| 2.13 | Traceability | Each section has a producer and a consumer. Each assignment has a place to record its result. |
| 2.14 | Carry-over of unfinished items | Unread material and incomplete assignments do not disappear silently. A digest surfaces them or they carry over. |
| 2.15 | No filler | Every section traces back to the personal guide delivery promise. A section with no consumer is a candidate for removal. The pilot counts as a consumer if they read the section, follow a link, or see it again. If the section has a named consumer, **do not** fail the check just because the system does not track whether the pilot read it. |

**C. Processes**

| No. | Requirement |
|---|-----------|
| 2.16 | The nightly render completes. Its record includes the date, time, and mode. On Monday, both the daily and weekly renders are available. |
| 2.17 | When the week changes, the previous week goes into history/. |
| 2.18 | The table of contents (guide.json) is valid: daily and weekly entries stay separate, and links point to existing files. |
| 2.19 | The post-build format and content checks pass. The run records their status and findings. |
| 2.20 | The frontmatter quality flags are accurate and complete: strategic context, correct degree, seed status, and whether the assignment matches the bottleneck. |
| 2.21 | The render includes a configuration fingerprint for reproducibility. |
| 2.22 | The degree, stage, and bottleneck match across the guide, dashboard, portrait, README, and table of contents. Exception: the dashboard's platform snapshot tile uses a different calculation source. Do not count this known discrepancy as a defect until the sources are unified. |
| 2.23 | The run records its results and overall verdict in checks/<date>.md. |

</details>

## Check result format

In the guide repository, `checks/<date>.md` contains frontmatter (date, files checked,
overall verdict: green/yellow/red, and counts by status), tables for both parts
with a status and comment for each row, and a “Findings” section that identifies
each defect and who fixes it. The verifier, not the render author, runs the check.
An agent may run the check if the pilot spot-checks the results.

