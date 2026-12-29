---
created: 2026-04-01
id: PD.SOTA.002
last_updated: 2026-04-01
name: Strategy Tools
related:
  see_also:
  - PD.SOTA.001
  supports:
  - PD.METHOD.008
  - PD.METHOD.009
status: current
summary: A comparison of methods and tools for personal strategizing and planning—GTD,
  PARA, Zettelkasten, OKR, and Shape Up—and what IWE adopts from them and why
tags:
- strategy
- planning
- GTD
- PARA
- Zettelkasten
- OKR
- tools
- notes
---

# [PD.SOTA.002] Strategy Tools

---

## Comparing methods: what IWE adopts

### Task and information management methods

| Method | Core idea | Strength | Weakness | What IWE adopts |
|-------|------|-----------------|----------------|-------------|
| **GTD** (David Allen) | Capture → Clarify → Organize → Reflect → Engage | Inbox zero, the two-minute rule, and separate steps for capture and processing | Does not answer "why" or help you choose between projects | The two-minute rule and the "capture first, process later" principle (= Fleeting Notes) |
| **PARA** (Tiago Forte) | Projects / Areas / Resources / Archives | Simple hierarchy for digital artifacts that works with any tool | Does not address tasks or strategy and can easily turn into an archive | The DS repository structure (governance/instrument/surface) and the "one fact, one place" principle |
| **Zettelkasten** (Luhmann) | Atomic notes + bidirectional links = a network of ideas | Builds a body of thought over time and helps you discover connections as you go | High learning curve and more structure than day-to-day planning needs | IWE does NOT use it as an operational method. It applies the atomicity principle in captures.md (one note = one idea) |
| **Second Brain** (BASB) | CODE: Capture → Organize → Distill → Express | Connects reading and note-taking to publishing and uses progressive summarization | Blurs the boundaries between levels and makes it easy to spend too much time organizing | Creative Pipeline: fleeting note → draft → publication (PD.FORM.005) |
| **OKR** | Objective (direction) + Key Results (measurable) + Initiatives | Separates where to go from how to measure progress and keeps the focus on a few priorities | Uses a quarterly cadence by default, which adds an unnecessary layer for personal use | Annual objectives, monthly results as Key Results, and work products as Initiatives. **IWE drops the quarter**: the year and month are enough |
| **Shape Up** (Basecamp) | Appetite → Bet → Scope (six weeks) | Uses time boxes instead of estimates and includes a cooldown after each cycle | Designed for teams, and six weeks does not always fit | Appetite (budget in hours) → Bet (monthly result) → Scope (work products). Cooldown → Strategy Session |
| **TOC** (Goldratt) | Identify the single constraint and focus on it | Explains why spreading effort too thin prevents progress | Requires honest diagnosis, and it is easy to pick the wrong constraint | IWE adopts the method in full: the Monthly Constraint is the one constraint that blocks all monthly results |

### Key distinction between methods

| Question | Method |
|--------|-------|
| **Where do we want to go?** (strategy) | OKR (Objective), JTBD (Job-to-be-Done), DEP (Dissatisfaction–Emotion–Problem) |
| **How do we measure progress?** | OKR (Key Results), RBM (Outputs) |
| **What do we do?** (planning) | GTD, Shape Up (Scope), work products |
| **How do we organize information?** | PARA, Zettelkasten, Second Brain |
| **Where is the bottleneck?** | TOC |

IWE covers all five questions. The mistake is to use a tool for a question it does not answer, such as using Zettelkasten for day-to-day planning.

---

## Tools in 2025–2026: what is happening in the market

| Tool | Approach | Status in 2026 | Fit for IWE |
|-----------|-----------|------------|-------------------|
| **Obsidian** | Local files + a graph of links. "Your notes are your files forever" | Free, including for commercial use since February 2025. Sync costs $4 per month. The AI agent ecosystem is growing quickly | **In use** (DS-my-strategy, Fleeting Notes). Fits IWE because it supports local control, Markdown, and Git |
| **Notion** | Collaborative databases. AI agent (Notion 3.0, September 2025) | Notion 3.0 includes a full-featured AI agent built from scratch. Best for teams | NOT in use. It is more than a personal IWE needs and stores data in Notion's cloud |
| **Roam Research** | Bidirectional linking and block-based notes | $165 per year. It is losing ground because Obsidian handles the same tasks at a lower cost | NOT in use |
| **Logseq** | Outline-first + bidirectional links + local-first | Free and in active development. Combines features of Obsidian and Roam | An alternative to Obsidian, but offers no advantage over the current stack |
| **Claude Code / AI agents** | The agent works directly in the repository or vault | In 2026, AI agents integrate directly with Obsidian vaults. IWE uses Claude Code | **This is how IWE works**. The agent reads and writes Markdown files in a Git repository |

### Tool recommendations

**The current IWE stack is the best fit for 2026:**
- Markdown + Git provide long-term preservation, version control, and local control
- Claude Code lets the AI agent work with the same files without importing or exporting them
- Obsidian is an optional viewer. There is no need for it unless it syncs with the Git repository

**What NOT to change:** A tool does not create a system. Switching to Notion, Roam, or Logseq does not address any of the gaps P1–P8. Those gaps concern routines and routing, not the user interface.

---

## Comparing strategizing cadences

| Approach | Cadence | Practice in 2026 |
|--------|--------|--------------|
| Standard OKR | Year → Quarter → Month | Most companies use this cadence. The quarter is an intermediate level for balancing priorities |
| **IWE (decision on 1 April 2026)** | **Year → Month → Week → Day** | IWE dropped the quarter. The year sets direction, and the month allows for timely adjustments |
| Shape Up | Six weeks + cooldown | Works well for product teams. For personal use, the Strategy Session takes the place of the cooldown |
| GTD | Daily + weekly review | Has no planning horizon beyond the week, so it needs a strategy layer |

**Why personal strategizing does not need a quarterly cadence:**
1. You can adjust a personal system each month without adding overhead.
2. A quarterly cadence adds a delay between noticing a dissatisfaction through DEP and acting on it through a monthly result.
3. Companies use the quarter to coordinate teams. Personal strategizing does not need that coordination.

---

## Revision Criterion

Revise the status if:
- A tool combines local Markdown, Git, an AI agent, and link visualization without additional orchestration.
- Experience shows that skipping the quarterly horizon creates a gap between annual aspirations and monthly results.

