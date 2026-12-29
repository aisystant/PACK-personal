---
created: 2026-04-01
id: PD.FORM.084
related:
- PD.FORM.083
- PD.METHOD.008
status: active
title: Note Pipeline — VDV Scheme
type: formalization
updated: 2026-04-01
---

# PD.FORM.084 — Note Pipeline — VDV Scheme

> Input → Movement → Output. Bottleneck diagnosis as of April 2026.

---

## VDV scheme

```
INPUTS                  MOVEMENT                           OUTPUTS
──────────────────────────────────────────────────────────────────────────
Telegram bot            Note-Review (11 p.m.)
(`. + text`)      →     - classifies bold notes       →    Dissatisfactions.md
                        - builds a table                   WeekPlan
Manual entries    →     "Note Review"                →    captures.md → Pack
fleeting-notes.md       in DayPlan                   →    drafts/D-XXX.md
                                                     →    personal/ (accounts, contacts)
Capture-to-Pack   →     Extractor (on demand)        →    Pack (PACK-personal, PACK-*)
(from sessions)         - processes captures.md      →    archive/captures/

WP-context        →     Day-Plan (4 a.m.)             →    "Note Review" in DayPlan
(inbox/WP-*.md)         - carries over unreviewed notes     (unfinished items → next day)
                        - builds the DayPlan
```

---

## Status as of 1 April 2026

| Node | Size | Growth rate | Bottleneck |
|------|------|-------------|------------|
| `fleeting-notes.md` | 70 lines | ~2–5 notes per day | Bold notes have no TTL and can sit unreviewed |
| `captures.md` | 3,601 lines | ~10–20 entries per week | The file is large and needs regular archiving to archive/ |
| `drafts/` | 23 drafts (D-001..D-023) | ~1–2 per week | No automatic route from a note to a draft |
| `personal/` | 4 files (accounts, contacts, reference, secrets) | Infrequent | Personal data routing works |
| `Dissatisfactions.md` | 105 lines | ~1–2 entries per week | Works and gets regular updates |

---

## Bottlenecks by priority

### U1 — Bold notes have no TTL (⛔ critical)

**Symptom:** Bold marks a new, unprocessed note. But fleeting-notes.md still contains bold notes from previous weeks.

**Cause:** Note-Review sometimes misses notes. Day-Plan carries over only items explicitly marked as unreviewed.

**Implemented solution:** Note-Review builds a table in DayPlan, and the user marks reviewed items with ✅. Day-Plan automatically carries over bold notes without a ✅.

**Still needed:** Add a step to the Session-Prep ritual (Monday, 4 a.m.) to clear bold notes older than 7 days. Send tasks to WeekPlan and archive noise.

### U2 — Entries accumulate in captures.md (⚠️ high)

**Symptom:** The file contains 3,601 lines. The Extractor adds entries. Session-Prep is meant to clear them, but it needs the user to confirm each entry.

**Cause:** captures.md is a staging area. The Extractor writes an entry, the user approves it, and then it goes into the Pack. Approval is manual.

**Solution:** Add an explicit step to Session-Prep on Mondays: "Review captures.md and approve or reject new entries from the past week." Archive approved entries afterward.

### U3 — No automatic route from a note to a draft (⚠️ medium)

**Symptom:** There are 23 drafts, but the previous workflow did not suggest a draft for a bold note.

**Cause:** The old Note-Review did not read `draft-list.md`. The new architecture calls for reading a draft index.

**Planned solution:** Note-Review reads `drafts/draft-list.md`. When it classifies a note as "Draft," it suggests a specific draft file.

**Needed:** Create `drafts/draft-list.md` with a short summary of each draft. Use one line per draft: its ID and five words about the topic.

### U4 — No route from a reviewed hypothesis to the annual section of Strategy.md (⚠️ medium)

**Symptom:** In the new scheme, a hypothesis becomes a task to think it through. Once the user has done that, they move it to the "Year" section of Strategy.md themselves.

**Cause:** Strategy.md has no structured place for annual aspirations and hypotheses.

**Solution:** Add a "2026 — Aspirations and Hypotheses" section to Strategy.md. The file currently has a "2026: Scaling the Ecosystem" narrative in an archive-style block.

**Needed:** Turn the "2026: Scaling the Ecosystem" narrative into a list of aspirations and if–then hypotheses.

---

## Pipeline cleanup rituals

| Ritual | Frequency | What it handles |
|--------|-----------|-----------------|
| Day-Open | Daily | fleeting-notes.md → "Note Review" in DayPlan (carry over unreviewed notes) |
| Day-Close / Note-Review | Daily (11 p.m.) | Bold notes → table of suggestions in DayPlan |
| Strategy Session (Monday) | Weekly | WeekPlan → plan; classify bold notes older than 7 days as "Task" or "Noise" |
| Session-Prep (Monday, 4 a.m.) | Weekly | captures.md → approval → archive/; move completed WP-context files to archive/ |
| Monthly Session | Monthly | Update the monthly focus in Strategy.md; review drafts with no activity for more than 30 days |

---

## What works well (leave unchanged)

- fleeting-notes.md → Note-Review (the basic pipeline works)
- Dissatisfactions.md (has a clear structure and gets regular updates)
- captures.md (the Extractor and user approval make this step reliable)
- personal/ (the structure for accounts, contacts, and secrets works)
- WP-context files in inbox/ (stay current through session updates)

---

## Actions to remove bottlenecks

| # | Action | Priority | Where |
|---|--------|----------|-------|
| A1 | Create `drafts/draft-list.md`, a draft index with an ID and five words per draft | High | DS-my-strategy/drafts/ |
| A2 | Add a step to Session-Prep: "Approve or reject new entries in captures.md" | High | memory/protocol-open.md §Session-Prep |
| A3 | Add a "2026 — Aspirations and Hypotheses" section to Strategy.md to replace the narrative block | Medium | DS-my-strategy/docs/Strategy.md |
| A4 | Add a step to Session-Prep on Mondays: require classification of bold notes older than 7 days | Medium | day-plan.md or protocol-open.md |

