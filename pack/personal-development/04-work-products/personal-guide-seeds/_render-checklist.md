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
> (the render uses every generation input) and format and operations (delivery
> format, the Input–Action–Output Cascade, and processes). Record the results in
> `checks/<date>.md` in the pilot's guide repository. Statuses: ✅ met · 🟡 partly met · ❌ not met ·
> ⏳ approved but not yet implemented · ⬜ not applicable.

<details open>
<summary><b>Part 1. Content — generation inputs</b></summary>

> For each row, verify that the input is available at render time, is up to date,
> and leaves a visible trace in the output (the guide file or the dashboard).

| No. | Input | Producer (source) | Evidence in the output |
|---|------|------------------------|---------------|
| 1.1 | Development Profile: qualification level, Mastery stage (for Learners), and ability breakdowns | Platform database, Diagnostician's assessment | The guide uses the qualification level by name to frame the text. The data matches across all files. |
| 1.2 | Bottleneck (the actual weak slot in the derived profile) | Derived profile | The day's topic or assignment addresses the weak slot. The dashboard explains it. |
| 1.3 | Qualification framework: depth, target length, and weights for the three programs (Personal Development Program, Professional Development Program, and Research Development Program) | Weight table by qualification level | Each program with a positive weight gets its own substantive paragraph that does not repeat another. How closely the share of text matches the weight is a published observation, not an acceptance criterion. |
| 1.4 | Qualification Draft (framework, levers, meme, question of the day) | Pack, personal-guide-seeds | The day's topic draws on the levers. The frontmatter accurately reports the draft status. |
| 1.5 | Stage and Domain Drafts (for the Learner qualification level) | Pack, stage + domain | The language and examples match the stage and domain. |
| 1.6 | Snapshot of universal guides (no more than 48 hours old, with excerpts by program) | Nightly collection from the Platform | The text includes an actual excerpt and a “Read the full guide” link to the source. |
| 1.7 | Monthly Strategy Contract: monthly goals, Dissatisfactions, the week's bottleneck, and links between Work Products and goals | Derived Strategy Contract | The topic reflects the contract. The frontmatter accurately reports `ok`, `stale`, or `missing`. **If the context is `stale`, the guide itself says so before presenting the bottleneck diagnosis.** The guide does not quote Dissatisfactions verbatim. |
| 1.8 | Link between Dissatisfactions and the bottleneck | Dissatisfactions document | The weekly “Why this matters to you now” section paraphrases the connection. |
| 1.9 | Active Work Products and the weekly plan | Active Work Product registry + weekly plan | “In Practice” gives a concrete next step for the priority Work Product. The week's bottleneck, not the budget, determines priority. The dashboard agenda is up to date. |
| 1.10 | Monthly topic | Monthly topic file in the repository | The weekly topic aligns with the monthly topic. |
| 1.11 | Activity over the past 7 days + Environment metrics | Event log | Figures appear only on the dashboard under “Period Statistics.” The guide states the conclusions in words. |
| 1.12 | Pilot Reflections from the past 7 days (what I learned / what I will do tomorrow) | The bot (`history/*-reflection.md`) is active for everyone. Two additional channels are **off by default and require opt-in via `use_ledger_reflections` and `use_pd_metrics_reflections`**: the VS Code session log (ledger `session_reflection`/`preclose_retro`) and the claude.ai “My Day” project (`PD-metrics/reflection/`). Most installations use only the bot channel. The `reflection_sources` frontmatter field records counts by channel. | The pilot's intent sets the day's priority. If none of the enabled channels has Reflections, the guide acknowledges the gap rather than inventing input. |
| 1.13 | Previous day's focus | Previous day's guide file | The topic builds on the previous day's focus without repeating it word for word. |
| 1.14 | Assignment selection: qualification level × bottleneck × domain + gap detector | Assignment Selector | The assignment appears on the dashboard. The frontmatter accurately reports whether it matches the bottleneck. |
| 1.15 | Multi-Program Context (if the pilot enables it) | Workshop context | The guide accounts for it without duplicating the primary program. |
| 1.16 | Development outside explicit Work Products | Reserved (the pilot has yet to decide what to cover) | For now, the guide marks it as “not covered.” |

</details>

<details>
<summary><b>Part 2. Format and operations</b></summary>

**A. Delivery format**

| No. | Invariant |
|---|-----------|
| 2.1 | Daily guide: “Today, [date]” at the top, a separate heading for the day's topic, six required sections (In One Sentence / Concepts / Explanation / In Practice / What to Watch For / Reflection Question), and “Recall the Concepts” at the end. |
| 2.2 | Weekly guide: Where You Are Now → Weekly Topic → Reference Material (concepts + links) → Four Masteries in Words → Method of the Week → Your Projects → Weekly Assignment → Rhythm. |
| 2.3 | Dashboard: “Where You Are Now” (qualification level by name + an explanation of the bottleneck) / “Period Statistics” / “Work Agenda” (current Work Products, with full titles) / “Today's Assignment” (one verifiable assignment). |
| 2.4 | Naming: refer to the qualification level and Mastery stage by name only. Do not use the word “stage” for qualification levels above Learner. |
| 2.5 | Length: the guide meets at least 85% of the target stated in the file header. The instructional text is substantive and contains no filler. |
| 2.6 | Style: use plain Russian. Keep English jargon, methodology codes, internal sections, and statistics out of the guide. |
| 2.7 | Assignments and figures appear only on the dashboard. The guide discusses Work Products only in “In Practice,” with brief mentions allowed in “What to Watch For.” |
| 2.8 | All links in the body resolve. Code verifies the links. The model does not invent them. |
| 2.9 | Sensitive information: the public repository contains no verbatim Dissatisfactions or data from the family domain. |

**B. Input–Action–Output Cascade (six principles)**

| No. | Principle | Invariant for the guide |
|---|---------|---------------------------|
| 2.10 | Triad | The daily file has an Input (the source of the topic), an Action (the instructional text), and an Output (the Reflection Question → history/). |
| 2.11 | Continuity | Yesterday's output becomes today's input. The next render incorporates the Reflection. |
| 2.12 | Input invariant | The cascade produces each input, or the guide marks it as external. Strategy comes from the Derived Strategy Contract, not from parsing a monolithic document. |
| 2.13 | Traceability | Each section has a producer and a consumer. Each assignment has a place to record its result. |
| 2.14 | Carry-over | Unread material and unfinished assignments do not silently disappear. Include them in a digest or carry them forward. |
| 2.15 | No filler | Each section traces back to the Personal guide delivery promise. A section without a consumer is a candidate for removal. It is enough that the pilot reads it, follows a link, or sees it again. If the checklist identifies the consumer, do NOT fail this check just because the system does not record whether the pilot reads the section. |

**C. Processes**

| No. | Invariant |
|---|-----------|
| 2.16 | The nightly render completes, with its date, time, and mode recorded. On Monday, it produces both the daily and weekly guides. |
| 2.17 | At the start of a new week, the process archives the previous week in history/. |
| 2.18 | The table of contents (guide.json) is valid. It keeps daily and weekly entries separate and links to existing files. |
| 2.19 | The Post-Build Format and Content Checks pass. The process records their status and findings. |
| 2.20 | The frontmatter quality flags are accurate and complete. They cover the strategy context, qualification level accuracy, draft status, and whether the assignment matches the bottleneck. |
| 2.21 | The Render Configuration Fingerprint is present so the render can be reproduced. |
| 2.22 | The qualification level, Mastery stage, and bottleneck match across the guide, dashboard, profile, README, and table of contents. Exception: the Platform snapshot tile on the dashboard uses a different calculation source. Do not count this known discrepancy as a defect until the calculation sources are unified. |
| 2.23 | The run results and overall verdict are recorded in checks/<date>.md. |

</details>

## Run results format

In the guide repository, `checks/<date>.md` contains frontmatter (date, files
checked, overall verdict in green/yellow/red, and counts by status), tables for
both parts with a status and comment for each row, and a “Findings” section that
lists defects and identifies who fixes each one. The Verifier runs the check and
does not author the render. An agent may run the check if the pilot spot-checks
the results.

