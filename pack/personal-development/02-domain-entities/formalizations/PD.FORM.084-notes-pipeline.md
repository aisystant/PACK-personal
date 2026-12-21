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

> Input → Flow → Output. Bottleneck diagnosis as of April 2026.

---

## VDV Scheme

```
INPUTS                  FLOW                             OUTPUTS
───────────────────────────────────────────────────────────────────────
Telegram bot            Note-Review (23:00)
(`. + text`)      →     - classifies bold notes      →   Dissatisfactions.md
                        - builds a table                 WeekPlan
Manual notes      →     "Note Review"                →   captures.md → Pack
fleeting-notes.md       in DayPlan                   →   drafts/D-XXX.md
                                                     →   personal/ (accounts, contacts)
Capture-to-Pack   →     Extractor (on-demand)        →   Pack (PACK-personal, PACK-*)
(from sessions)         - processes captures.md      →   archive/captures/

WP-context        →     Day-Plan (4:00)              →   DayPlan "Note Review"
(inbox/WP-*.md)          - carries over unreviewed notes  (unfinished items → next day)
                        - builds the day plan
```

---

## Actual State on 1 April 2026

| Node | Size | Growth rate | Bottleneck |
|------|------|-------------|------------|
| `fleeting-notes.md` | 70 lines | ~2–5 notes/day | Bold notes without a TTL linger |
| `captures.md` | 3,601 lines | ~10–20 entries/week | The file is large and needs regular cleanup into `archive/` |
| `drafts/` | 23 drafts (D-001..D-023) | ~1–2/week | No automatic route from note to draft |
| `personal/` | 4 files (accounts, contacts, reference, secrets) | Infrequent | Personal data routing works |
| `Dissatisfactions.md` | 105 lines | ~1–2/week | Works and receives regular updates |

---

## Bottlenecks by Priority

### U1 — Bold Notes Without a TTL (⛔ Critical)

**Symptom:** Bold marks a note as new and unprocessed. Yet `fleeting-notes.md` still contains bold notes from previous weeks.

**Cause:** Note-Review sometimes skips notes. Day-Plan carries over only notes explicitly marked as unreviewed.

**Implemented solution:** Note-Review builds a table in DayPlan, and the user marks reviewed items with ✅. Day-Plan automatically carries over bold notes without a ✅.

**Still needed:** Use the Session-Prep ritual (Monday, 04:00) to clear bold notes older than 7 days. Send notes classified as Task to WeekPlan and notes classified as Noise to the archive.

### U2 — Entries Accumulate in captures.md (⚠️ High)

**Symptom:** The file has 3,601 lines. The Extractor adds entries, and Session-Prep is supposed to clear them. This requires manual user approval.

**Cause:** `captures.md` is a staging area. The Extractor writes entries there. Only entries the user manually approves go into a Pack.

**Solution:** Add an explicit step to Monday Session-Prep: "Review captures.md and approve or reject new entries from the past week." Archive entries after approval.

### U3 — No Automatic Route from Note to Draft (⚠️ Medium)

**Symptom:** There are 23 drafts, but Note-Review did not previously suggest a draft for a bold note.

**Cause:** The previous version of Note-Review did not read `draft-list.md`. The new design calls for reading the draft index.

**Planned solution:** Note-Review reads `drafts/draft-list.md` and suggests a specific draft file when it classifies a note as Draft.

**Needed:** Create `drafts/draft-list.md` with a one-line summary of each draft: its ID and five words describing the topic.

### U4 — No Route from a Reviewed Hypothesis to the Annual Section of Strategy.md (⚠️ Medium)

**Symptom:** The new scheme turns a hypothesis into a Task to think it through. After thinking it through, the user manually moves it to the "Year" section of Strategy.md.

**Cause:** Strategy.md has no dedicated structure for annual wishes and hypotheses.

**Solution:** Add a section titled "2026 — Wishes and Hypotheses" to Strategy.md. The file currently has a "2026: Scaling the Ecosystem" block in an archive-style format.

**Needed:** Replace the "2026: Scaling the Ecosystem" narrative with a structured list of wishes and if–then hypotheses.

---

## Pipeline Cleanup Rituals

| Ritual | Frequency | What it cleans up |
|--------|-----------|-------------------|
| Day-Open | Daily | Carries unreviewed notes from fleeting-notes.md into "Note Review" in DayPlan |
| Day-Close / Note-Review | Daily (23:00) | Puts bold notes into a table of suggestions in DayPlan |
| Strategy Session (Monday) | Weekly | Uses WeekPlan to build the plan; classifies bold notes older than 7 days as Task or Noise |
| Session-Prep (Monday, 04:00) | Weekly | Reviews captures.md for approval, then archives approved entries in archive/; moves completed WP-context files to archive/ |
| Monthly Session | Monthly | Updates the monthly focus in Strategy.md; assesses drafts with no activity for more than 30 days |

---

## What Works Well (Leave It As Is)

- fleeting-notes.md → Note-Review (the basic pipeline works)
- Dissatisfactions.md (has a clear structure and receives regular updates)
- captures.md (the Extractor and user approval make this reliable)
- personal/ (the structure works for accounts, contacts, and secrets)
- WP-context files in inbox/ (stay current through session updates)

---

## Actions to Address the Bottlenecks

| # | Action | Priority | Where |
|---|--------|----------|-------|
| A1 | Create `drafts/draft-list.md`, a draft index with an ID and five words per draft | High | DS-my-strategy/drafts/ |
| A2 | Add a Session-Prep step: "Approve or reject new entries in captures.md" | High | memory/protocol-open.md §Session-Prep |
| A3 | Replace the narrative block in Strategy.md with a section titled "2026 — Wishes and Hypotheses" | Medium | DS-my-strategy/docs/Strategy.md |
| A4 | Add a requirement to Monday Session-Prep: classify bold notes older than 7 days | Medium | day-plan.md or protocol-open.md |

