---
id: PD.METHOD.079
type: method
domain: personal-development
status: deprecated
trust: provisional
epistemic_stage: hypothesis
created: 2026-11-27
valid_from: 2026-10-13
last_updated: 2026-12-28
name: Digital Exocortex Building
name_en: Digital Exocortex Building
summary: A one-time setup for a digital repository that organizes a person's notes,
  drafts, and work by project and area. Each record has an address, and a written
  rule specifies where each kind of record goes. The repository is complete when the
  person uses it daily for notes and planning.
catalog_code: LMS.M.017
related:
  follows: []
  precedes: []
  produces:
  - PD.WP.054
  see_also:
  - PD.METHOD.020
  - PD.METHOD.087
  - PD.METHOD.019
  uses:
  - D.149
  - PD.WP.002
  - PD.WP.004
  - PD.WP.010
tags:
- exocortex
- storage
- notes
- addressability
- structure
---

# PD.METHOD.079 — Digital Exocortex Building

> **The author retired this method on 16 December 2026 because the description did not reflect the author's approach. The author describes an exocortex not as "one digital location" but as a set of technologies that can be "spread across several applications" or even used on paper. The "projects and areas" structure comes from Tiago Forte's "second brain" framework, not from the author. The decision did not call for a rewrite. Related methods still in use: use the creative pipeline for fleeting notes ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)), use Planning to keep a work plan ([PD.METHOD.009](PD.METHOD.009-planning.md)), and use Using AI as an Exoskeleton to decide which repository maintenance tasks to delegate to AI ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).** The text below remains unchanged as a historical record.

> Code in the catalog of lifestyle and work methods for the AI era: **LMS.M.017** "Digital Exocortex Building" (the same method).

## Definition

Digital Exocortex Building is a method for setting up a digital repository once to hold a person's notes, drafts, and work. The repository organizes records by project and area. Each record has an address that lets the person find it, and a written rule specifies where each kind of record goes. The repository is complete when the person uses it daily for notes and planning.

The catalog and its dependency graph, not this card, show the method's cadence, requirement, and dependencies.

## Purpose

When people scatter records across locations without a rule, they cannot find them when they need them and end up thinking through the same things again. With this method, the person decides once where each kind of record goes. They can then find a record by its address instead of relying on memory, use it in their work, or give it to AI as context.

## Method Steps

| Phase | What happens | Completion criterion |
|---|---|---|
| Choose a repository | The person chooses one digital location for notes, drafts, and work. | The repository exists and is accessible where the person works |
| Define the structure | The person groups records by the projects and areas they currently manage, based on how they look for records during work. | Every record has a place in the structure |
| Assign addresses | Each record gets an address (a path or link) that the person or AI can use to find it. The person writes down which personal data they can share with AI. | Any record opens from its address |
| Write the placement rule | The person writes down where each kind of record goes (fleeting note, draft, or instance of work). | The rule is in writing and stored in the repository |
| Start using the repository daily | The person keeps notes and the DayPlan in the repository every day. | The person uses the repository daily |

## When to Use

- The person has no single place for notes and work, or their records are scattered.
- The structure no longer fits current projects and needs review.

## When Not to Use

- To manage IWE itself, such as opening and closing sessions or managing protocols. That is not the purpose of the person's exocortex.
- To turn notes into a product. Use the creative pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)). This method sets up the repository rather than processing its contents.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Current projects and areas | What the person manages now | Yes |
| Existing records | Notes, drafts, and work stored in different places | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Completed repository | One location organized by project and area, with addressable records and a written placement rule |

The repository holds learner artifacts ([PD.WP.002](../04-work-products/PD.WP.002-learner-works.md)), the Draft work product ([PD.WP.004](../04-work-products/PD.WP.004-draft.md)), and Vanishing Notes ([PD.WP.010](../04-work-products/PD.WP.010-fleeting-notes.md)).

**Outcome check:** The person documents which records are in the test sample and how many it contains. The sample includes records the person needed for recent tasks. The person finds every sampled record by its address without having to remember where it is stored. The placement rule is in writing, and the person keeps notes and the DayPlan in the repository every day.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md) Checking the Hygiene Minimum | Follow-up: once a week, the person uses repository records to check the "Exocortex and Modeling" outcome. The check has no threshold of its own. This description defines the daily-use criterion |
| [PD.METHOD.087](PD.METHOD.087-retrieval-practice.md) Retrieval Practice before Checking | Related: the repository holds the notes and the list of topics with review dates |
| [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) Creative Pipeline | Related: this method uses the contents of the completed repository |

## Key Distinctions

- [D.149](../01-domain-contract/01B-distinctions.md) Exocortex ≠ IWE management: the person builds a repository for their knowledge rather than configuring the work environment.
- Repository ≠ contents: the method defines where records go, not what to record.
- Building ≠ maintaining: the person sets up the repository once and revises the structure as needed. Daily maintenance shows that the repository is complete.

## Forces

| Force | Tension |
|---|---|
| Structure ↔ speed of capture | A clear structure makes records easier to find. If capture is inconvenient, the person records things elsewhere. |
| One-time setup ↔ revision | The person sets up the structure once, but projects change. Without review, the structure becomes outdated. |

## Distortions

| Distortion | What it looks like |
|---|---|
| Setup instead of work | The person keeps refining the repository structure without using it. |
| Adopting a ready-made structure without checking it | The person adopts someone else's structure wholesale even though it does not fit their projects. |

## Common Failures

- The person finishes setting up the repository but does not use it daily. Records continue to accumulate elsewhere.

## Basis in the Principles

The description was checked against FPF on 27 November 2026.

| Pattern | What it supports | Limits |
|---|---|---|
| KCAE.SOURCE:4.2–4.4 | Each record has an identity and an address that lets the person open it. The person checks that they can find and open a sample of records | The pattern applies to document corpus engineering. Its use for a personal repository is by analogy |
| KCAE.USE:4.1, :4.3, :8 | The structure reflects how the person actually retrieves records | The principles do not specify a "projects and areas" structure. That structure comes from the catalog entry |
| KCAE.USE:4.2 | The boundary for sharing data when providing context to AI | — |
| SYSE.46:4.1 | Revision criterion: compare the same person's results before and after setup | — |

## Status

**Status:** `hypothesis`.

**Basis:** The catalog entry comes from the "Method Ladder" (July 2025 post). This description sets the daily-use criterion for notes and planning. The previous reference to a threshold in PD.METHOD.020 was removed on 16 December 2026 because Checking the Hygiene Minimum sets no thresholds of its own. The author did not specify the method's steps. The "projects and areas" structure comes from the catalog entry and has no basis in the principles.

**Revision criterion:** Before setting up the repository and again one month after setup, measure the share of sampled records that the same person finds by address on the first try. If the share does not increase, revise the method's steps.

---

> 16 December 2026 — The update to PD.METHOD.020 removed the reference to it as the source of the daily-use threshold. This description retains the daily-use criterion. PD.METHOD.020 remains the weekly check of the "Exocortex and Modeling" outcome.
> 16 December 2026 — The author retired the method because the description did not reflect the author's approach: it prescribed one location and used Forte's structure. References to the method in the pack were removed or replaced with references to PD.METHOD.019, PD.METHOD.009, or PD.METHOD.091.

