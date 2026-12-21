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
summary: A 14-element structure for a personal guide subsection with `cp_checks` and
  `bh_checks` arrays in the frontmatter
title: Guide Subsection Template v4
type: method
valid_from: 2026-05-17
---

# Method: Guide Subsection Template v4

## 1. Purpose

This 14-element structure gives personal guide subsections a consistent reading experience. It supports automated generation and verification and explicitly references independent `cp.*` and `bh.*` dimensions.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Topic and learning objective | What the subsection should change | Yes |
| Current FORM.089 profile | The 13 allowed `cp.*` codes and 7 allowed `bh.*` codes | Yes for personalization |
| Method and Work Product | A practice and a result the learner can show | Yes |
| Failure mode | A known way to complete the subsection without achieving the intended result | Yes |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Personal guide subsection | [PD.WP.002](../04-work-products/PD.WP.002-learner-works.md) | A learning Artifact with a practice, a check, and references to the profile |

## Forces

_(Optional) The competing pressures the Method balances._

| Force | Tension |
|-------|---------|
| Consistent structure (14 elements) ↔ applicability to different types of concepts | The Template specifies all 14 elements for a consistent reading experience (see Purpose). However, not every concept has a blocking meme for element #4, “Meme to unpack” (see PD.METHOD.033, Unpacking a Meme to Introduce a Concept, which is optional for technical concepts). The push for consistency can lead authors to fill all 14 elements even when they have nothing useful to add. |
| Frontmatter anchors (machine readability) ↔ 14-element content (complete prose) | `cp_checks` and `bh_checks` list the relevant dimensions. They should not reduce multidimensional content to a single “slot.” |
| Fixed element order ↔ the reader's individual Trajectory | In every subsection, #4 comes before #5: the author unpacks the meme before giving the definition. Element #14, “Where to go next,” supports a nonlinear Trajectory between subsections. The order within a subsection is fixed, but the path between subsections can vary. |

## 2. Subsection frontmatter anchors

Each subsection contains these frontmatter fields:
- **`subsection_id`**: a unique ID in the form `S{N}.{NN}` (section number plus sequence number)
- **`cp_checks`**: an array of codes from the full catalog `cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj`; the array can be empty if the subsection is not diagnostic
- **`bh_checks`**: an array of codes from `bh.sys/inv/met/awr/agn/scl/stb`; a reference indicates an expected check but does not write a value directly
- **`bottleneck_hint`**: a hint for a learner who gets stuck, placed directly in the downstream subsection so the learner does not need to ask a Mentor
- **`stage_relevant`**: the Mastery stages (1–5) for which the subsection is most relevant

## 3. The 14-element content structure

| No. | Element | Purpose |
|---|---------|-----------|
| 1 | **Time** | Estimated time to master the material |
| 2 | **In one sentence** | The subsection's key idea |
| 3 | **Concept signature** | The terms and how they relate to one another |
| 4 | **Meme to unpack** | Address the blocking belief before introducing the definition |
| 5 | **Definition from the source** | The canonical definition with a source citation |
| 6 | **Further explanation** | Context, nuances, and implications |
| 7 | **Minimal application of the Method** | A concrete action that takes no more than 30 minutes |
| 8 | **Real-world example** | An illustration from actual practice |
| 9 | **Common mistake** | A frequent failure mode |
| 10 | **Mastery stages** | How stages 1, 3, and 5 differ |
| 11 | **Self-check** | A checklist for self-diagnosis |
| 12 | **In practice** | How to integrate the Method into the Work Rhythm |
| 13 | **See also** | Related subsections and Methods |
| 14 | **Where to go next** | A related subsection along the Trajectory |

## 4. Application

- Use this Template when creating or updating subsections of the personal guide (personal-guide).
- In May 2026, 37 subsections (s6–s10) used this Template.
- Keep the element order fixed: unpack the meme (#4) before giving the definition (#5).
- `bottleneck_hint` (frontmatter field #3) gives the learner the minimum guidance needed to get unstuck without a Mentor.

## Roles Involved

| Role | Responsibility |
|---|---|
| Tailor | Selects the subsection and its profile anchors |
| Guide Author | Defines the content, the Method, and the check |
| Diagnostician | Interprets `cp_checks` and does not infer `cp` values merely because the learner reads the subsection |

## Key Distinctions

- [D.151](../01-domain-contract/01B-distinctions.md#d151-slice-vs-slot): `cp.*` identifies a slice of the current RCS, not a legacy W/M slot.
- [D.152](../01-domain-contract/01B-distinctions.md#d152-node-axis-slice-characteristic): Learning content, `bh.*`, and `cp.*` answer different questions.

## Failure Modes

| Failure mode | Link |
|---|---|
| The author fills all 14 elements, but they do not form a coherent learning Architecture | [PD.FAIL.077: Listing Methods Instead of Presenting an Architecture Concept](../05-failure-modes/PD.FAIL.077-enumeration-not-architecture.md) |

## Bias-Annotation

_(Optional) Where the Practitioner's attention tends to drift. “Failure Modes” describes what goes wrong; this section describes where attention drifts._

| Bias | Direction of distortion |
|------|--------------------------|
| The author treats the element order as a checklist rather than a technique | The author focuses on following the numbering instead of asking WHY the meme must be unpacked (#4) before the definition (#5). The author fills the elements in order without checking whether the blocking meme is resolved before introducing the term. |
| The author selects `cp_checks` tags by similarity rather than by what the content checks | When filling in the frontmatter, the author picks convenient codes instead of asking whether the content gives the Diagnostician evidence for those slices. |

## SoTA Status

**Status:** `current`.

**Basis:** Existing guide sections use this Template. The Migration on 25 August 2026 aligned the anchors with the full FORM.089 catalog.

**Review criterion:** Revise the set of elements if an Audit of at least 20 subsections shows that one or more of the 14 elements are consistently empty or do not help readers apply the Method.

---

> On 23 July 2026, the Method card moved to the expanded format (Forces + Bias-Annotation). Format reference: `pack/_template/03-methods/_method-card-template.md`.

