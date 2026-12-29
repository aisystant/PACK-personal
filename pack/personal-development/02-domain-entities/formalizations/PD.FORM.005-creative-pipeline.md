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
summary: 'Formalization of the closed-loop Creative Pipeline: four artifact stages
  (note → draft → seed → post), time-to-live limits, guards against accumulation,
  and feedback from Pack to content'
type: domain-entity
---

# Formalization: Creative Pipeline

## 1. Definition

The **Creative Pipeline** is a closed-loop process that turns thoughts into public texts and formalized knowledge. Each stage has a time-to-live (TTL) limit. The pipeline runs continuously: every artifact must move on or close before its TTL expires. Accumulation signals a problem.

**Key invariant:** Nothing accumulates. At each stage, every artifact MUST follow one of the allowed routes before its TTL expires or be deliberately closed and archived. There is no "someday."

## 2. Four Artifact Stages

```
Note (≤7d)       → Draft (≤7d)      → Seed (≤14d)     → Post
fleeting-notes     DS-strategy/       Knowledge Index   Published
inbox/             drafts/            status: draft     status: published
                   draft-list.md
```

| Stage | Name | Where it lives | TTL | Visibility |
|--------|----------|-------------|-----|-----------|
| 1 | **Note** | `DS-strategy/inbox/fleeting-notes.md` | ≤7 days | Private |
| 2 | **Draft** | `DS-strategy/drafts/*.md` | ≤7 days | Private (author and AI only) |
| 3 | **Seed** | `DS-Knowledge-Index/docs/` (status: draft) | ≤14 days | Public (visible but not promoted) |
| 4 | **Post** | `DS-Knowledge-Index/docs/` (status: published) | — | Public (promoted) |

### Note Routing (7 Routes)

Note-Review classifies each note and selects one route. A note does NOT become a draft directly. Note-Review only recommends a draft, and creation requires approval.

| # | Category | Criterion | Destination | Who decides |
|---|-----------|----------|------|-----------|
| 1 | **DEP (Dissatisfaction–Emotion–Problem)** | Dissatisfaction, discomfort, "I want to change this," or an emotion | `Dissatisfactions.md` | Note-Review automatically |
| 2 | **Task** | A specific action, "do this tomorrow," or "check this" | WeekPlan / DayPlan | Note-Review automatically |
| 3 | **Knowledge** | A pattern, distinction, method, rule, or insight | `captures.md` → Pack (via KE) | Note-Review automatically |
| 4 | **Draft** | A starting point for a post or article, a developed thought, or a reflection that uses concepts | Recommendation in inbox-triage → `drafts/` | The user approves |
| 5 | **Idea** 🔄 | A thought that needs more consideration, with no specific action | Stays in the notes (mark with 🔄 and revisit) | Strategy Session |
| 6 | **Personal data** | Contact details, phone number, email address, token, account, or payment details | `personal/*.md` (contacts / accounts / secrets / reference) | Note-Review automatically |
| 7 | **Noise** | A test, duplicate, accidental press, link without context, or item already done or resolved | ~~strikethrough~~ → archive | Note-Review automatically |

### Draft Routing (4 Routes)

| # | Route | Destination |
|---|-------------|------|
| 1 | **Pack** | captures.md → Pack (extract the knowledge) |
| 2 | **Seed** | DS-Knowledge-Index (status: draft) |
| 3 | **Work product** | WeekPlan (extract a task from the draft) |
| 4 | **Archive** | `archive/notes/` with a reason |

### Seed Routing (2 Routes)

| # | Route | Destination |
|---|-------------|------|
| 1 | **Post** | status: published (promote the post) |
| 2 | **Archive** | Deliberately close the seed and record the reason |

### Indexes and Navigation

| Index | Location | What it tracks |
|--------|-----|-----------------|
| **Draft List** | `DS-strategy/drafts/draft-list.md` | All drafts (stage 2), with a shortlist of priority drafts |
| **Knowledge Index README** | `DS-Knowledge-Index/docs/README.md` | All seeds and posts (stages 3–4) |

## 3. Key Distinction: Draft ≠ Seed

> A **draft** (private draft) is a text the author does not share with other people. It lives in `DS-strategy/drafts/`. Its purpose is to help the author clarify their thinking. It can be rough or unfinished and can contain open questions.
>
> A **seed** (public draft) is a text with `status: draft` in DS-Knowledge-Index. Anyone can read it, but the author does not actively promote it. Its purpose is to gather feedback and test hypotheses. It must be coherent and clear to readers.
>
> **Test:** Can you show this text to someone else? No → draft. Yes → seed.

The pipeline separates these stages on purpose. The author can write a rough draft without worrying about its quality and share a seed before committing to full publication.

### Distinction: Seed ≠ Post

> A **seed** (draft) is a text with `status: draft` in the Knowledge Index. It is publicly visible, but the author does not promote it. Its purpose is to test the structure and gather feedback. The author can revise it, split it, or merge it with another seed.
>
> A **post** (published) is a text with `status: published` that the author actively promotes. Its purpose is to share knowledge with an audience. It ties into a specific context, such as a seminar, discussion, or topic of the week. The published version is fixed, but the author can still revise the text.
>
> **Test:** Is the author ready to actively draw attention to this text? No → seed. Yes → post.

Three distinctions form a chain in the pipeline:
- **Draft ≠ Seed** — privacy boundary (can you share it?)
- **Seed ≠ Post** — promotion boundary (are you ready to draw attention to it?)

## 4. Process Stages (Actions)

The pipeline has four core stages of Thinking in Writing (TIW) and three advanced stages:

### 4.1. Core Stages (TIW)

| # | Name | Frequency | What happens | Who |
|---|----------|---------|---------------|-----|
| 1 | **Note-taking** | Daily | Record observations, thoughts, and what you read | Person + bot |
| 2 | **Note sorting (Note-Review)** | At least once a week | Classify notes and route them to one of five categories | Strategist (R1) |
| 3 | **Priority selection** | During a Strategy Session | Select 3–7 priority drafts | Strategist (R1) |
| 4 | **Writing + publishing** | At least once a week | Draft → seed → post | Person + Claude |

### 4.2. Advanced Stages (Beyond TIW)

| # | Name | Input | Output |
|---|----------|------|-------|
| 5 | **Public formatting** | Seeds | Articles |
| 6 | **Promotion** | Articles | Distributed articles |
| 7 | **Revision** | Feedback | Updated articles |

## 5. Closed Loop: Pack ↔ Content

The pipeline runs as a **closed loop** with two feedback loops:

```
                  ┌─────────────────────────────────┐
                  │                                 │
Note → Draft → Seed → Post                          │
  ↑                     │                           │
  │    [feedback]       │                           │
  └─────────────────────┘                           │
                                                    │
              ┌────── Pack (source-of-truth) ◄──────┘
              │        ↑ captures                captures
              │        │                          from drafts
              │   [Pack → post trigger]
              │   ≥3 entities on one topic
              ↓        → suggest a draft
         New draft (for a wider audience)
```

### Loop 1: Feedback from Posts
Reader feedback → new notes → a new cycle.

### Loop 2: Pack → Content (Sharing Knowledge with a Wider Audience)
When the extractor (R2) adds at least three entities on one topic to a Pack, the pipeline automatically suggests a draft for a post about the new knowledge. This gives the community access to the formalized knowledge instead of leaving it only in the Pack.

**Trigger:** KE Session-Close detects at least three captures on one topic → add a line to `draft-list.md` and a file to `drafts/`.

## 6. Preventing Accumulation: TTL and Guards

### 6.1. TTL (Time to Live)

Every artifact MUST follow one of the allowed routes before its TTL expires:

| Stage | TTL | On expiry |
|--------|-----|---------------|
| Note | ≤7 days | Note-Review → route or archive |
| Draft | ≤7 days | During Strategizing: prioritize, advance, or close |
| Seed | ≤14 days | Publish or archive with a reason |

### 6.2. Guards Against Draft Accumulation

| Threshold | Response | Action |
|-------|---------|----------|
| **≤5 drafts** | Normal | Work through drafts in priority order |
| **6–10 drafts** | **⚠️ Warning** | "Accumulation: N drafts. Prioritize them or close enough to bring the count down to 5 or fewer." |
| **>10 drafts** | **🛑 Block** | "STOP: more than 10 drafts. You cannot add new drafts. Advance or close existing drafts until 5 or fewer remain." |

**Rule:** Check the guards during every Note-Review and whenever you create a draft. Check: `count(drafts/*.md) - 1` (exclude README.md).

### 6.3. Pipeline Health Check

At each Weekly Strategy Session, check:

1. **Does input roughly match output?** If you create N notes during the week, do you sort about N? If you write M drafts, do you advance about M?
2. **Are all artifacts within their TTL?** Are any notes or drafts older than 7 days, or any seeds older than 14 days?
3. **Is the draft count within the guard limit?** Are there 5 or fewer drafts?
4. **Does Pack feed into posts?** If there are captures, does the pipeline suggest a draft to share them with a wider audience?

If two or more answers are "no," the pipeline has stalled. Raise the issue during Strategizing.

## 7. Related Methods and Roles

| Method / Role | Connection |
|-------------|-------|
| PD.METHOD.003 Systematic Slow Reading | Input: reading notes feed into stage 1 |
| PD.METHOD.004 Thinking in Writing | Covers stages 1–4 in full |
| PD.METHOD.008 Strategizing | Stage 3 (priority selection) and the pipeline health check |
| R1 Strategist | Note-Review (sorting) and Strategy Session (prioritization) |
| R2 Extractor | Session-Close (captures → Pack and the Pack → post trigger) |

## 8. IWE Implementation (Exocortex)

| Component | File | Role |
|-----------|------|------|
| Notes (inbox) | `DS-strategy/inbox/fleeting-notes.md` | Pipeline input |
| Drafts | `DS-strategy/drafts/*.md` | Private texts |
| Draft List | `DS-strategy/drafts/draft-list.md` | Navigation and priorities |
| Seeds | `DS-Knowledge-Index/docs/YYYY/*.md` (status: draft) | Public drafts |
| Posts | `DS-Knowledge-Index/docs/YYYY/*.md` (status: published) | Published texts |
| Note-Review protocol | `roles/strategist/prompts/note-review.md` | Category #4, "Draft" |
| Close protocol | `memory/protocol-close.md` | Step 9: check the Draft List |
| Work protocol | `memory/protocol-work.md` | Capture-to-Pack + Draft |

## 9. Related Documents

- [PD.METHOD.004 Thinking in Writing](../../03-methods/PD.METHOD.004-thinking-in-writing.md)
- [PD.METHOD.003 Systematic Slow Reading](../../03-methods/PD.METHOD.003-systematic-slow-reading.md)
- [PD.METHOD.008 Strategizing](../../03-methods/PD.METHOD.008-strategizing.md)
- [PD.WP.004 Draft](../../04-work-products/PD.WP.004-draft.md)
- [PD.WP.010 Vanishing Notes](../../04-work-products/PD.WP.010-fleeting-notes.md)
- [PD.WP.011 Draft List](../../04-work-products/PD.WP.011-draft-list.md)

