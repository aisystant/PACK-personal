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
summary: 'A comparison of methods and tools for personal Strategizing and Planning:
  GTD, PARA, Zettelkasten, OKR, and Shape Up. What to adopt in IWE and why.'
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

## Method comparison: what to adopt in IWE

### Methods for managing tasks and information

| Method | Core idea | Strength | Weakness | What IWE adopts |
|-------|------|-----------------|----------------|-------------|
| **GTD** (David Allen) | Capture → Clarify → Organize → Reflect → Engage | Inbox zero; the two-minute rule; separate capture from processing | Does not answer "why" or help you choose between projects | The two-minute rule and "capture first, process later" (Fleeting notes) |
| **PARA** (Tiago Forte) | Projects / Areas / Resources / Archives | A simple hierarchy for digital artifacts that works with any tool | Does not address tasks or strategy; can easily become just an archive | The DS repository structure (governance/instrument/surface) and the "one fact, one place" principle |
| **Zettelkasten** (Luhmann) | Atomic notes + bidirectional links = a network of ideas | Develops ideas over time and helps you discover connections as you work | Steep learning curve; more than operational planning needs | IWE does NOT use it as an operational method. It applies the atomicity principle in captures.md: one note = one idea |
| **Second Brain** (BASB) | CODE: Capture → Organize → Distill → Express | Connects reading and note-taking to publishing; uses progressive summarization | Blurs the boundaries between levels; easy to spend too much time organizing | Creative Pipeline: Fleeting notes → draft → publication (PD.FORM.005) |
| **OKR** | Objective (direction) + Key Results (measurable) + Initiatives | Separates where to go from how to measure progress; focuses on a few priorities | The standard quarterly cadence adds an unnecessary layer for personal use | Year = Objectives, monthly results = Key Results, Work Products = Initiatives. **IWE drops the quarter**: the year and month are enough |
| **Shape Up** (Basecamp) | Appetite → Bet → Scope (6 weeks) | Uses timeboxing instead of estimates; includes a cooldown after each cycle | Designed for teams; six weeks is not always the right time horizon | Appetite (budget in hours) → Bet (monthly results) → Scope (Work Products). Cooldown → Strategy Session |
| **TOC** (Goldratt) | Find the single Constraint and focus on it | Explains why spreading effort too thin stalls Progress | Requires honest diagnosis; easy to pick the wrong Constraint | IWE adopts the approach in full: the Monthly Constraint is the one Constraint that blocks all monthly results |

### Key Distinction between the methods

| Question | Method |
|--------|-------|
| **Where should you go?** (Strategizing) | OKR (Objective), JTBD (Job-to-be-Done), DEP (Dissatisfaction–Emotion–Problem) |
| **How do you measure progress?** | OKR (Key Results), RBM (Outputs) |
| **What should you do?** (Planning) | GTD, Shape Up (Scope), Work Products |
| **How do you organize information?** | PARA, Zettelkasten, Second Brain |
| **Where is the bottleneck?** | TOC |

IWE covers all five questions. Avoid using a tool for a question it does not answer, such as using Zettelkasten for operational planning.

---

## Tools in 2025–2026: what is happening in the market

| Tool | Philosophy | Status in 2026 | Fit for IWE |
|-----------|-----------|------------|-------------------|
| **Obsidian** | Local files and a link graph. "Your notes are your files forever." | Free, including for commercial use since February 2025. Sync costs $4 per month. Its AI agent ecosystem is growing quickly | **IWE uses it** (DS-my-strategy, fleeting-notes). It offers local control, uses Markdown, and works with Git |
| **Notion** | Collaborative databases. AI agent (Notion 3.0, September 2025) | Notion 3.0 offers a full-featured AI agent rebuilt from scratch. Best for teams | IWE does NOT use it. It is more than personal IWE needs, and it stores data in the Notion cloud |
| **Roam Research** | Bidirectional links and block-based editing | $165 per year. It is losing ground because Obsidian handles the same tasks for less | IWE does NOT use it |
| **Logseq** | Outline-first, bidirectional links, and local-first storage | Under active development. A free hybrid of Obsidian and Roam | An alternative to Obsidian, but offers no advantage over the current stack |
| **Claude Code / AI agents** | The agent works directly in the repository or vault | In 2026, AI agents integrate directly with Obsidian vaults. Claude Code is part of the current IWE stack | **This is how IWE works**: the agent reads and writes Markdown files in a Git repository |

### Tool recommendation

**The current IWE stack is the best fit for 2026:**
- Markdown + Git provides long-term preservation, version control, and local control.
- Claude Code lets the AI agent work with the same files without importing or exporting them.
- Obsidian is an optional viewer. There is no need for it if it does not sync with the Git repository.

**What NOT to change:** A tool does not create a System. Switching to Notion, Roam Research, or Logseq does not address any of the R1–R8 gaps. Those gaps concern rituals and routing, not the user interface.

---

## Comparing Strategizing cadences

| Approach | Cadence | Practice in 2026 |
|--------|--------|--------------|
| Standard OKR | Year → Quarter → Month | Most companies use this cadence. The quarter provides an intermediate level for balancing priorities |
| **IWE (decision on 1 April 2026)** | **Year → Month → Week → Day** | IWE dropped the quarter. The year gives direction, and the month allows course corrections |
| Shape Up | 6 weeks + cooldown | Works well for product teams. For personal use, the Strategy Session serves as the cooldown |
| GTD | Daily and weekly Review | Does not look beyond the week, so it needs a separate Strategizing layer |

**Why personal Strategizing does not need a quarter:**
1. A personal System can adjust monthly without extra overhead.
2. A quarterly cadence adds a delay between noticing a signal (DEP) and acting on it (monthly results).
3. Corporate OKRs use the quarter to keep teams aligned. Personal Strategizing does not have that coordination need.

---

## Revision Criterion

Revise the status if:
- A tool combines local Markdown, Git, an AI agent, and link visualization without extra orchestration.
- Practice shows that dropping the quarter creates a gap between annual aspirations and monthly results.

