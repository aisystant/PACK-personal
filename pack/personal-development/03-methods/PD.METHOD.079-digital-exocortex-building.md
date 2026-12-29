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
summary: A one-time setup of a digital repository that organizes a person's notes,
  drafts, and work by project and area. Each record has an address, and a written
  rule says where each kind of record goes. The repository is ready when the person
  uses it for notes and planning every day.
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

> **The author decided to retire the method on 16 December 2026. The description does not match the author's account: an exocortex is not "one digital place" but a set of technologies that can be "spread across several applications" or even maintained on paper. The "projects and areas" structure comes from Tiago Forte's "second brain" framework, not from the author's account. The decision did not call for rewriting the description to match the author's text. Related methods still in use: use the Creative Pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)) to find a place for fleeting notes, Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)) to decide where to keep the work plan, and Using AI as an Exoskeleton ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)) to decide which repository tasks to delegate to AI.** The text below is preserved unchanged as a historical record.

> The catalog of lifestyle and work methods for the AI era lists the same method as **LMS.M.017** "Digital Exocortex Building".

## Definition

Digital Exocortex Building is a method for setting up a digital repository once to hold a person's notes, drafts, and work. The repository organizes records by project and area. Each record has an address, and a written rule says where each kind of record goes. The repository is ready when the person uses it for notes and planning every day.

The catalog and its dependency graph document the cadence, requirement, and dependencies. This card does not cover them.

## Purpose

When records are scattered across locations with no rule for where they go, people cannot find them when they need them. They end up thinking through things they have already considered. With this method, the person decides once where each record goes. They can then find it by address instead of relying on memory, use it in their work, or give it to AI as context.

## Method composition

| Phase | What happens | How to tell the phase is complete |
|---|---|---|
| Choose a repository | Choose one digital place for notes, drafts, and work. | The repository exists and is accessible where the person works |
| Define the structure | Organize records by the projects and areas the person currently manages. Use a structure that matches how they look for records in their work. | Every record has a place in the structure |
| Assign addresses | Give each record a path or link that the person or AI can use to find it. Write a rule that specifies which personal data the person can share with AI. | Every record opens at its address |
| Write the filing rule | Specify where each kind of record goes: fleeting note, draft, or work. | The rule is written and stored in the repository |
| Start using the repository daily | Keep notes and the DayPlan in the repository every day. | The person uses the repository daily |

## When to apply

- The person has no single place for notes and work, or records are scattered across locations.
- The structure no longer matches the current projects. Review it.

## When not to apply

- You need to manage the IWE environment itself, including session Opening and Closing and their protocols. That is not the person's exocortex.
- You need to turn notes into a product. Use the Creative Pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)). This method sets up the repository, not how to work with its contents.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Current projects and areas | What the person manages now | Yes |
| Existing records | Notes, drafts, and work kept in different places | No |

## Result and how to check it

| Output | Description |
|---|---|
| A working repository | One place organized by project and area, with an address for every record and a written filing rule |

The repository holds learner artifacts ([PD.WP.002](../04-work-products/PD.WP.002-learner-works.md)), drafts ([PD.WP.004](../04-work-products/PD.WP.004-draft.md)), and Vanishing Notes ([PD.WP.010](../04-work-products/PD.WP.010-fleeting-notes.md)).

**Result check:** Record the size and contents of the test sample. Include records the person needed for recent tasks. The person finds every record in the sample by address, without having to remember where it is stored. The filing rule is written down, and the person keeps notes and the DayPlan in the repository every day.

## Related methods

| Method | Relationship |
|---|---|
| [PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md) Checking the Hygiene Minimum | Follow-up: once a week, use the repository records to check the "Exocortex and Modeling" result. That check has no threshold of its own. This method specifies the daily-use criterion. |
| [PD.METHOD.087](PD.METHOD.087-retrieval-practice.md) Retrieval Practice before Checking | Related: the repository holds notes and a list of topics with review dates. |
| [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) Creative Pipeline | Related: this method works with the repository's contents. |

## Key distinctions

- [D.149](../01-domain-contract/01B-distinctions.md) Exocortex ≠ IWE management: the person builds a repository for their knowledge, not the working environment itself.
- Repository ≠ contents: the method specifies where records go, not what to record.
- Building ≠ maintaining: the method calls for a one-time setup with later review. Daily use shows that the repository is ready.

## Forces

| Force | Tension |
|---|---|
| Structure ↔ speed of capture | A clear structure makes records easier to find. If capture is inconvenient, the person records things elsewhere. |
| One-time setup ↔ review | The person sets up the structure once, but projects change. Without review, the structure becomes outdated. |

## Distortions

| Distortion | What happens |
|---|---|
| Setup instead of work | The person keeps improving the repository structure without using it. |
| Adopting a ready-made structure without checking it | The person adopts someone else's structure wholesale, even though it does not match their projects. |

## Typical failures

- The person builds the repository but does not use it daily. New records continue to appear elsewhere.

## Basis in FPF

| Pattern | What it supports | Limit |
|---|---|---|
| KCAE.SOURCE:4.2–4.4 | Each record has an identity and an address where it can be opened. The check uses a sample to test whether the person can find and open records. | The pattern covers document corpus engineering. It applies to a personal repository by analogy. |
| KCAE.USE:4.1, :4.3, :8 | The structure reflects how the person actually looks up records. | FPF does not specify the "projects and areas" structure. It comes from the catalog entry. |
| KCAE.USE:4.2 | The boundary on what data the person shares with AI as context. | — |
| SYSE.46:4.1 | The review criterion compares the same person's results before and after setup. | — |

## Status

**Status:** `hypothesis`.

**Basis:** The catalog entry comes from the "Method Ladder" post (July 2025). This description specifies daily use of notes and the plan as the criterion. The previous reference to a threshold in PD.METHOD.020 was removed on 16 December 2026 because Checking the Hygiene Minimum has no thresholds of its own. The pilot did not make any separate decisions about the method's composition. The "projects and areas" structure comes from the catalog entry and has no basis in FPF.

**Review criterion:** Before setup and again one month afterward, measure the share of sampled records that the same person finds by address on the first try. If the share does not increase, review the method's composition.

---

> 16 December 2026 — The update to PD.METHOD.020 removed the reference that assigned the daily-use threshold to that method. This description retains the daily-use criterion. PD.METHOD.020 checks the "Exocortex and Modeling" result weekly.

> 16 December 2026 — The author decided to retire the method because the description did not match the author's account: it specified a single location and used Forte's structure. References to the method in the pack were removed or replaced with references to PD.METHOD.019, PD.METHOD.009, or PD.METHOD.091.

