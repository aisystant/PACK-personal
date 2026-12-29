---
created: 2026-05-17
domains:
- personal-guide
- lr-program
- pedagogy
epistemic_stage: formed
id: PD.METHOD.032
last_updated: 2026-12-11
name_en: Guide Subsection Template v4
related:
  fails_with:
  - PD.FAIL.077
  informs:
  - PD.METHOD.027
  - PD.FORM.089
  produces:
  - PD.WP.002
  see_also:
  - PD.FORM.003
  uses:
  - PD.FORM.089
  - PD.WP.002
sota: current
status: active
summary: 14-element structure for a personal guide subsection with two frontmatter
  check arrays, cp_checks and bh_checks
title: Guide Subsection Template v4
type: method
valid_from: 2026-05-17
---

# Method: Guide Subsection Template v4

## 1. Purpose

This 14-element structure makes personal guide subsections consistent and easy to follow. It supports automatic generation and verification and provides explicit references to independent `cp.*` and `bh.*` dimensions.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Topic and learning objective | What the subsection should change | Yes |
| Current FORM.089 profile | The 13 allowed `cp.*` identifiers and 7 allowed `bh.*` identifiers | Yes for personalization |
| Method and work product | A practice and a result the reader can show | Yes |
| Failure mode | A known way to go through the motions without getting a result | Yes |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Personal guide subsection | [PD.WP.002](../04-work-products/PD.WP.002-learner-works.md) | Learning artifact with a practice, a check, and references to the profile |

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Consistent structure (14 elements) ↔ applicability to different kinds of concepts | The template specifies all 14 elements so subsections are easy to follow (see Purpose). But not every concept has a blocking meme to address in element #4, “Meme to Address” (see PD.METHOD.033, Unpacking a Meme to Introduce a Concept, which is optional for technical concepts). A uniform structure can push authors to fill all 14 elements even when there is nothing useful to add. |
| Frontmatter anchors (machine readability) ↔ 14-element content (completeness of the prose) | `cp_checks` and `bh_checks` list related dimensions, but they should not reduce multidimensional content to a single “slot.” |
| Fixed element order ↔ the reader's individual trajectory | In every subsection, the author addresses the meme (#4) before introducing the definition (#5). But element #14, “Where to Go Next,” allows readers to take different paths between subsections. The order within each subsection is fixed; the order between subsections is not. |

## 2. Subsection Frontmatter Anchors

Each subsection contains these frontmatter fields:
- **`subsection_id`**: a unique ID in the form `S{N}.{NN}` (section number + sequential number)
- **`cp_checks`**: an array of entries from the full catalog `cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj`; use an empty array if the subsection does not support diagnosis
- **`bh_checks`**: an array of entries from `bh.sys/inv/met/awr/agn/scl/stb`; a reference indicates that a check is expected, but does not write a value directly
- **`bottleneck_hint`**: a hint for a reader who gets stuck; put it directly in the downstream subsection so the reader does not need to ask a mentor
- **`stage_relevant`**: the stages (1–5) for which the subsection is most relevant

## 3. 14-Element Content Structure

| No. | Element | Purpose |
|---|---------|-----------|
| 1 | **Time** | Estimated time to master the material |
| 2 | **In One Sentence** | The key idea of the subsection |
| 3 | **Concept Signature** | Terms and how they relate to one another |
| 4 | **Meme to Address** | A blocking belief to address before introducing the definition |
| 5 | **Definition from the Source** | The canonical definition and its source |
| 6 | **Developing the Idea** | Context, nuances, and implications |
| 7 | **Minimal Application of the Method** | A concrete action that takes no more than 30 minutes |
| 8 | **Real-Life Example** | An example from actual practice |
| 9 | **Common Error** | A frequent failure mode |
| 10 | **Mastery Degrees** | How stages 1, 3, and 5 differ from one another |
| 11 | **Self-Check** | A checklist for self-diagnosis |
| 12 | **In Practice** | How to integrate the method into the work rhythm |
| 13 | **See Also** | Related subsections and methods |
| 14 | **Where to Go Next** | A related subsection on the reader's trajectory |

## 4. Application

- Use this template to create or update subsections of the personal guide (personal-guide).
- In May 2026, the authors used this template to create 37 subsections (s6–s10).
- Keep the element order fixed: address the meme (#4) before introducing the definition (#5).
- Use `bottleneck_hint` (frontmatter item #3) to give readers just enough help to get unstuck without a mentor.

## Roles Involved

| Role | Responsibility |
|---|---|
| Tailor | Selects the section and profile anchors. |
| Guide Author | Develops the content, specifies the method, and defines the check. |
| Diagnostician | Interprets `cp_checks`. Reading alone does not establish a `cp` value. |

## Key Distinctions

- [D.151](../01-domain-contract/01B-distinctions.md#d151-slice-vs-slot): `cp.*` identifies a slice of the current RCS, not a legacy W/M slot.
- [D.152](../01-domain-contract/01B-distinctions.md#d152-node-axis-slice-characteristic): Learning content, `bh.*`, and `cp.*` answer different questions.

## Failure Modes

| Failure Mode | Link |
|---|---|
| The author fills all 14 elements, but they do not form a learning architecture. | [PD.FAIL.077](../05-failure-modes/PD.FAIL.077-enumeration-not-architecture.md) |

## Bias-Annotation

_(Optional) Where the practitioner's attention tends to drift. “Failure Modes” describes what goes wrong; this section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| Treating the order as a checklist rather than a technique | The author focuses on filling in the numbered elements in order and loses sight of **why** the meme (#4) comes before the definition (#5). The author follows the sequence without checking whether the blocking belief has been addressed before introducing the term. |
| Choosing `cp_checks` tags by resemblance rather than by what the content can verify | When filling in the frontmatter, the author picks codes that look relevant instead of asking whether the content gives the diagnostician evidence for those slices. |

## SoTA Status

**Status:** `current`.

**Basis:** Existing guide sections use the template. On 25 August 2026, a migration aligned the anchors with the full FORM.089 catalog.

**Revision criterion:** Revise the set of elements if an audit of at least 20 subsections shows that one or more of the 14 elements are routinely empty or do not help readers apply the method.

---

> Format reference: `pack/_template/03-methods/_method-card-template.md`.

