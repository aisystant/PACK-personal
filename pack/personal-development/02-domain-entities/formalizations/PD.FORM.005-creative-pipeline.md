---
created: 2026-02-19
epistemic_stage: formed
id: PD.FORM.005
last_updated: 2026-03-01
related:
  uses:
  - PD.METHOD.003
  - PD.METHOD.004
  - PD.METHOD.008
  work_products:
  - PD.WP.004
  - PD.WP.010
  - PD.WP.011
status: active
summary: 'Formalization of the closed-loop Creative Pipeline: four Artifact stages
  (Note → Draft → Seed → Post), with time-to-live limits (TTL), guards against buildup,
  and a feedback loop from Pack to content'
type: domain-entity
---

# Formalization: Creative Pipeline

## 1. Definition

The **Creative Pipeline** is a closed-loop process that turns thoughts into public texts and formalized Knowledge through a series of stages with time-to-live limits (TTL). The pipeline runs continuously: each Artifact must move forward or close within its TTL. Buildup signals a Problem.

**Key invariant:** Nothing piles up. At every stage, each Artifact MUST follow one of the allowed routes within its TTL or be deliberately archived. There is no “someday.”

## 2. Four Artifact stages

```
Note (≤7d)      → Draft (≤7d)     → Seed (≤14d)     → Post
fleeting-notes    DS-strategy/      Knowledge Index   Published
inbox/            drafts/           status: draft     status: published
                  draft-list.md
```

| Stage | Name | Storage location | TTL | Visibility |
|-------|------|------------------|-----|------------|
| 1 | **Note** | `DS-strategy/inbox/fleeting-notes.md` | ≤7 days | Private |
| 2 | **Draft** | `DS-strategy/drafts/*.md` | ≤7 days | Private (author and AI only) |
| 3 | **Seed** | `DS-Knowledge-Index/docs/` (status: draft) | ≤14 days | Public (visible but not promoted) |
| 4 | **Post** | `DS-Knowledge-Index/docs/` (status: published) | — | Public (promoted) |

### Note routing (7 routes)

Note-Review classifies each Note and assigns it one route. It does not turn a Note directly into a Draft. It only recommends a Draft, and creation requires approval.

| # | Category | Criterion | Destination | Decision maker |
|---|----------|-----------|-------------|----------------|
| 1 | **DEP (Dissatisfaction–Emotion–Problem)** | Dissatisfaction, discomfort, “I want to change this,” Emotion | `Dissatisfactions.md` | Note-Review (automatic) |
| 2 | **Task** | Specific action, “do this tomorrow,” “I need to check this” | WeekPlan / DayPlan | Note-Review (automatic) |
| 3 | **Knowledge** | Pattern, Distinction, Method, rule, insight | `captures.md` → Pack (via KE) | Note-Review (automatic) |
| 4 | **Draft** | Starting point for a post or article, developed thought, Reflection that explores concepts | Recommendation in inbox-triage → `drafts/` | User approves |
| 5 | **Idea** 🔄 | Thought that needs more consideration, with no specific action | Stays in the notes (marked 🔄 for follow-up) | Strategy Session |
| 6 | **Personal data** | Contact, phone number, email address, token, account, account details | `personal/*.md` (contacts / accounts / secrets / reference) | Note-Review (automatic) |
| 7 | **Noise** | Test, duplicate, accidental input, link without context, item already done or resolved | ~~Struck through~~ → archive | Note-Review (automatic) |

### Draft routing (4 routes)

| # | Route | Destination |
|---|-------|-------------|
| 1 | **Pack** | captures.md → Pack (extract the Knowledge) |
| 2 | **Seed** | DS-Knowledge-Index (status: draft) |
| 3 | **Work Product** | WeekPlan (identify a task in the Draft) |
| 4 | **Archive** | `archive/notes/` with a reason |

### Seed routing (2 routes)

| # | Route | Destination |
|---|-------|-------------|
| 1 | **Post** | status: published (promote the Post) |
| 2 | **Archive** | Deliberately close the Seed and record the reason |

### Indexes and navigation

| Index | Location | What it tracks |
|-------|----------|----------------|
| **Draft List** | `DS-strategy/drafts/draft-list.md` | All Drafts (stage 2), with a subset marked as priorities |
| **Knowledge Index README** | `DS-Knowledge-Index/docs/README.md` | All Seeds and Posts (stages 3–4) |

## 3. Key Distinction: Draft ≠ Seed

> A **Draft** (private draft) is a personal text that the author does not share. It lives in `DS-strategy/drafts/`. Its purpose is to help the author clarify their thinking. It can be rough or unfinished and can contain open questions.
>
> A **Seed** (public draft) is a text with `status: draft` in DS-Knowledge-Index. It is publicly visible, but the author does not actively promote it. Its purpose is to gather feedback and test hypotheses. It must be coherent and clear to readers.
>
> **Test:** Can you show this text to someone else? No → Draft. Yes → Seed.

The stages are deliberately separate. The author can write a rough Draft without fear and has a place to share it before full publication: the Seed stage.

### Distinction: Seed ≠ Post

> A **Seed** (draft) is a text with `status: draft` that appears in the Knowledge Index without promotion. Its purpose is to test the structure and gather feedback. The author can revise it, split it, or merge it with another Seed.
>
> A **Post** (published) is a text with `status: published` that the author actively promotes. Its purpose is to share Knowledge with an audience. It has a specific context, such as a seminar, a discussion, or the topic of the week. The author can revise it, but the published version remains on record.
>
> **Test:** Is the author ready to actively draw attention to this text? No → Seed. Yes → Post.

Three Distinctions form a chain in the pipeline:
- **Draft ≠ Seed** — privacy boundary (can you show it to someone?)
- **Seed ≠ Post** — promotion boundary (are you ready to draw attention to it?)

## 4. Process stages (actions)

The pipeline has four core stages (the core of Thinking in Writing) and three advanced stages:

### 4.1. Core stages (TIW core)

| # | Name | Frequency | What happens | Who |
|---|------|-----------|--------------|-----|
| 1 | **Note-taking** | Daily | Capture observations, thoughts, and takeaways from reading | Person + bot |
| 2 | **Note sorting** (Note-Review) | At least once a week | Classify and route Notes into five categories | Strategist (R1) |
| 3 | **Priority selection** | During a Strategy Session | Select 3–7 priority Drafts | Strategist (R1) |
| 4 | **Writing + publishing** | At least once a week | Draft → Seed → Post | Person + Claude |

### 4.2. Advanced stages (beyond TIW)

| # | Name | Input | Output |
|---|------|-------|--------|
| 5 | **Public formatting** | Seeds | Articles |
| 6 | **Promotion** | Articles | Distributed articles |
| 7 | **Revision** | Feedback | Updated articles |

## 5. Closed loop: Pack ↔ Content

The pipeline runs as a **closed loop**, not a linear sequence. It has two feedback loops:

```
               ┌──────────────────────────────────────┐
               │                                      │
Note → Draft → Seed → Post                            │
  ↑                     │                             │
  │      [feedback]     │                             │
  └─────────────────────┘                             │
                                                      │
         ┌────── Pack (source of truth) ◄─────────────┘
         │        ↑ captures                  captures from Drafts
         │        │
         │   [Pack → Post trigger]
         │   ≥3 entities on one topic
         ↓        → suggest a Draft
    New Draft (sharing Knowledge with the community)
```

### Loop 1: Feedback from Posts
Reader feedback → new Notes → new cycle.

### Loop 2: Pack → Content (sharing Knowledge with the community)
When the Extractor (R2) adds ≥3 entities on the same topic to a Pack, the pipeline automatically suggests a Draft for a Post about the new Knowledge. This ensures that formalized Knowledge does not stay only in the Pack but also reaches the community through publication.

**Trigger:** KE Session-Close detects ≥3 captures on the same topic → an entry in `draft-list.md` + a file in `drafts/`.

## 6. Preventing buildup: TTL and guards

### 6.1. TTL (time to live)

Each Artifact MUST follow one of the allowed routes within its TTL:

| Stage | TTL | On expiry |
|-------|-----|-----------|
| Note | ≤7 days | Run Note-Review to route or archive it |
| Draft | ≤7 days | During Strategizing, prioritize it, move it forward, or close it |
| Seed | ≤14 days | Publish it or archive it with a reason |

### 6.2. Guards against Draft buildup

| Threshold | Response | Action |
|-----------|----------|--------|
| **≤5 Drafts** | Normal | Work in Priority order |
| **6–10 Drafts** | **⚠️ Warning** | “Buildup: N Drafts. Prioritize or close Drafts until no more than 5 remain.” |
| **>10 Drafts** | **🛑 Block** | “STOP: More than 10 Drafts. Do not add new ones. Move Drafts forward or close them until no more than 5 remain.” |

**Rule:** Check the guards during every Note-Review and whenever you create a new Draft. Check: `count(drafts/*.md) - 1` (exclude README.md).

### 6.3. Pipeline health check

Run these checks at every Weekly Strategy Session:

1. **Does output roughly match input?** If you create N Notes this week, do you sort about N? If you write M Drafts, do you move about M forward?
2. **Are all items within their TTL?** Are any Notes or Drafts older than 7 days? Are any Seeds older than 14 days?
3. **Is the Draft count within the guard limit?** Are there no more than 5 Drafts?
4. **Does Knowledge move from Pack to Post?** If you record captures, does the pipeline suggest a Draft to share that Knowledge?

If ≥2 answers are “no,” the pipeline has stalled. Raise it during Strategizing.

## 7. Related Methods and Roles

| Method / Role | Connection |
|---------------|------------|
| PD.METHOD.003 Systematic Slow Reading | Input: notes from reading → stage 1 |
| PD.METHOD.004 Thinking in Writing | All of stages 1–4 |
| PD.METHOD.008 Strategizing | Stage 3 (priority selection) + pipeline health check |
| R1 Strategist | Note-Review (sorting), Strategy Session (prioritization) |
| R2 Extractor | Session-Close (captures → Pack, Pack → Post trigger) |

## 8. IWE implementation (exocortex)

| Component | File | Role |
|-----------|------|------|
| Notes (inbox) | `DS-strategy/inbox/fleeting-notes.md` | Pipeline input |
| Drafts | `DS-strategy/drafts/*.md` | Private texts |
| Draft List | `DS-strategy/drafts/draft-list.md` | Navigation and priorities |
| Seeds | `DS-Knowledge-Index/docs/YYYY/*.md` (status: draft) | Public drafts |
| Posts | `DS-Knowledge-Index/docs/YYYY/*.md` (status: published) | Published texts |
| Note sorting Protocol | `roles/strategist/prompts/note-review.md` | Category #4, “Draft” |
| Close Protocol | `memory/protocol-close.md` | Step 9: Draft List check |
| Work Protocol | `memory/protocol-work.md` | Capture-to-Pack + Draft |

## 9. Related documents

- [PD.METHOD.004 Thinking in Writing](../../03-methods/PD.METHOD.004-thinking-in-writing.md)
- [PD.METHOD.003 Systematic Slow Reading](../../03-methods/PD.METHOD.003-systematic-slow-reading.md)
- [PD.METHOD.008 Strategizing](../../03-methods/PD.METHOD.008-strategizing.md)
- [PD.WP.004 Draft](../../04-work-products/PD.WP.004-draft.md)
- [PD.WP.010 Fleeting Notes](../../04-work-products/PD.WP.010-fleeting-notes.md)
- [PD.WP.011 Draft List](../../04-work-products/PD.WP.011-draft-list.md)

