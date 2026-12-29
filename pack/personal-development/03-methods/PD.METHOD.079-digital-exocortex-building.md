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
summary: A one-time setup of a digital repository for a person's notes, drafts, and
  work, organized by project and area. Each record has an address for retrieval, and
  a written rule specifies where each kind of record goes. The repository is ready
  once the person uses it for notes and planning every day.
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

> **The author withdrew this method on 16 December 2026. This description does not match the author's account. In that account, an exocortex is not “one digital place” but a set of technologies that can be “spread across several applications” or even maintained on paper. The “projects and areas” structure comes from Tiago Forte's “second brain” framework and does not appear in the author's account. The decision did not call for a rewrite based on the author's text. Related methods still in use: for where to keep fleeting notes, see the Creative Pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)); for where to keep a work plan, see Planning ([PD.METHOD.009](PD.METHOD.009-planning.md)); for which parts of maintaining a knowledge base to delegate to AI, see Using AI as an Exoskeleton ([PD.METHOD.091](PD.METHOD.091-ai-as-exoskeleton.md)).** The text below remains unchanged as a historical record.

> Code in the catalog of methods for living and working in the AI era: **LMS.M.017** “Digital Exocortex Building” (the same method).

## Definition

Digital Exocortex Building is a method for setting up a digital repository once to hold a person's notes, drafts, and work. The person organizes records by project and area, gives each record an address for retrieval, and writes down a rule for where each kind of record goes. The repository is ready once the person uses it for notes and planning every day.

The catalog and its dependency graph hold the details on cadence, requirements, and dependencies. This card does not repeat them.

## Purpose

When records are scattered without a rule, people cannot find them when needed and end up thinking through things they have already worked out. With this method, a person decides once where everything goes. They can then find a record by its address rather than relying on memory, use it in their work, or give it to AI as context.

## Method Steps

| Phase | What happens | Completion criterion |
|---|---|---|
| Choose a repository | Choose one digital place for notes, drafts, and work. | The repository exists and is accessible where the person works. |
| Define the structure | Organize records by the projects and areas the person currently manages, based on how they look for those records in their work. | Every record has a place in the structure. |
| Assign addresses | Give each record an address (a path or link) that the person or AI can use to find it. Write down what personal data the person can share with AI. | Every record opens from its address. |
| Write the placement rule | Specify where each kind of record goes: fleeting note, draft, or work. | The written rule is in the repository. |
| Switch to daily use | Keep notes and the DayPlan in the repository every day. | The person uses the repository daily. |

## When to Apply

- The person does not yet have one place for notes and work, or their records are scattered.
- The structure no longer matches current projects and needs review.

## When Not to Apply

- The task is to manage the IWE environment itself, including opening and closing sessions and managing protocols. That is not the person's exocortex.
- The task is to turn notes into a product. Use the Creative Pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)) for that. This method concerns how the repository is organized, not how to work with its contents.

## Inputs

| Input | Description | Required? |
|---|---|---|
| Current projects and areas | What the person manages now | Yes |
| Existing records | Notes, drafts, and work in different places | No |

## Result and How to Check It

| Output | Description |
|---|---|
| Completed repository | One place organized by project and area, with an address for each record and a written placement rule |

The repository holds Learner Works ([PD.WP.002](../04-work-products/PD.WP.002-learner-works.md)), drafts ([PD.WP.004](../04-work-products/PD.WP.004-draft.md)), and Vanishing Notes ([PD.WP.010](../04-work-products/PD.WP.010-fleeting-notes.md)).

**Result check:** Record the size and contents of the test sample. Include records needed for recent tasks. The person finds every sampled record by its address without having to remember where it is stored. The placement rule is written down, and the person keeps notes and the DayPlan in the repository every day.

## Related Methods

| Method | Relationship |
|---|---|
| [PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md) Checking the Hygiene Minimum | Follows this method: once a week, use the repository records to check the “Exocortex and Modeling” result. That check has no threshold of its own. This method defines the daily-use criterion. |
| [PD.METHOD.087](PD.METHOD.087-retrieval-practice.md) Retrieval Practice before Checking | Related: keep notes and the list of topics with their practice dates in the repository. |
| [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) Creative Pipeline | Related: works with the contents of the completed repository. |

## Key Distinctions

- [D.149](../01-domain-contract/01B-distinctions.md) Exocortex ≠ IWE management: the person builds a repository for their knowledge, not the infrastructure of their work environment.
- Repository ≠ contents: the method specifies where things go, not what to write down.
- Building ≠ maintaining: the method calls for a one-time setup with later review. Daily use shows that the repository is ready.

## Forces

| Force | Tension |
|---|---|
| Structure ↔ speed of capture | A clear structure makes records easier to find. If it is awkward to add a record, the person records it elsewhere. |
| One-time setup ↔ review | The person sets up the structure once, but projects change. Without review, the structure becomes outdated. |

## Distortions

| Distortion | How it plays out |
|---|---|
| Setup instead of work | The person keeps improving the repository structure without using it. |
| Off-the-shelf structure without a check | The person adopts someone else's structure wholesale even though it does not match their projects. |

## Common Failures

- The repository exists, but the person does not use it every day. New records continue to appear elsewhere.

## Support from the Principles

Framework: FPF.

| Pattern | What it supports | Boundary |
|---|---|---|
| KCAE.SOURCE:4.2–4.4 | Each record has an identity and an address for opening it. The test checks whether the person can find and open sampled records. | The pattern concerns engineering document collections. It applies to a personal repository by analogy. |
| KCAE.USE:4.1, :4.3, :8 | The structure reflects how the person actually looks up records. | The principles do not prescribe a “projects and areas” structure. That structure comes from the catalog entry. |
| KCAE.USE:4.2 | The boundary on what data the person shares when giving AI context. | — |
| SYSE.46:4.1 | The review criterion compares the same person's results before and after setup. | — |

## Status

**Status:** `hypothesis`.

**Basis:** The catalog entry comes from the “Method Ladder” post from July 2025. This description defines daily use of notes and the plan as the completion criterion. The earlier reference to a threshold in PD.METHOD.020 was removed on 16 December 2026 because Checking the Hygiene Minimum does not set its own thresholds. The author made no decisions about the method steps. The “projects and areas” structure comes from the catalog entry, and the principles do not support that specific structure.

**Review criterion:** For the same person, measure the share of sampled records they find by address on the first attempt before setting up the repository and again one month later. If the share does not increase, review the method steps.

---

> 16 December 2026 — The update to PD.METHOD.020 removed the reference that pointed to it for a daily-use threshold. This description retains the daily-use criterion. PD.METHOD.020 checks the “Exocortex and Modeling” result weekly.
> 16 December 2026 — The author withdrew the method rather than keeping and rewriting it. The single repository and Forte's organizational structure did not match the author's account. The pack removed links to the method or replaced them with links to PD.METHOD.019, PD.METHOD.009, or PD.METHOD.091.

