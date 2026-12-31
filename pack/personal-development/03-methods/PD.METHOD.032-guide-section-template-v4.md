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
summary: A 14-element structure for personal guide subsections with two frontmatter
  check arrays, cp_checks and bh_checks
title: Guide Subsection Template v4
type: method
valid_from: 2026-05-17
---

# Method: Guide Subsection Template v4

## 1. Purpose

This 14-element structure gives personal guide subsections a consistent reading experience, supports automatic generation and verification, and makes references to independent `cp.*` and `bh.*` entries explicit.

## Inputs

| Input | Description | Required? |
|---|---|:---:|
| Topic and learning objective | What the subsection should change for the reader | Yes |
| Current FORM.089 profile | The 13 allowed `cp.*` entries and 7 allowed `bh.*` entries | Yes, for personalization |
| Method and work product | The practice and a result the reader can show | Yes |
| Failure mode | A known way to go through the motions without getting a result | Yes |

## Outputs (Work Products)

| Output | Link | Description |
|---|---|---|
| Personal guide subsection | [PD.WP.002](../04-work-products/PD.WP.002-learner-works.md) | A learning artifact with a practice, a check, and references to the profile |

## Forces

_(Optional) The competing pressures the method balances._

| Force | Tension |
|-------|---------|
| Consistent structure (14 elements) ↔ fit for different kinds of concepts | The template uses all 14 elements to give readers a consistent experience. But not every concept has a blocking meme for element #4, “Meme to address” (see PD.METHOD.033, Unpacking a Meme to Introduce a Concept, which is optional for technical concepts). The fixed structure can encourage authors to fill every row even when they have nothing useful to add. |
| Frontmatter anchors (machine readability) ↔ 14-element content (completeness in prose) | `cp_checks` and `bh_checks` list the relevant dimensions, but they must not reduce content that spans several dimensions to a single “slot.” |
| Fixed element order ↔ the reader’s individual trajectory | Every subsection addresses the meme (#4) before giving the definition (#5). But element #14, “Where to go next,” lets readers follow a nonlinear path between subsections. The order within a subsection is fixed; the order between subsections can vary. |

## 2. Subsection Frontmatter Anchors

Each subsection includes the following in its frontmatter:
- **`subsection_id`**: a unique ID in the form `S{N}.{NN}` (section number plus sequence number)
- **`cp_checks`**: an array of entries from the full catalog `cp.rhy/wld/skl/iwe/cre/knw/env/int/auto/exo/agt/cult/traj`; the array can be empty if the subsection is not diagnostic
- **`bh_checks`**: an array of entries from `bh.sys/inv/met/awr/agn/scl/stb`; a reference calls for a check but does not write a value directly
- **`bottleneck_hint`**: a hint in the downstream subsection itself that helps a reader get unstuck without asking a mentor
- **`stage_relevant`**: the stages (1–5) for which the subsection is most relevant

## 3. 14-Element Content Structure

| No. | Element | Purpose |
|---|---------|-----------|
| 1 | **Time** | Estimated time to master the material |
| 2 | **In one sentence** | The subsection’s key idea |
| 3 | **Concept signature** | The terms and how they relate |
| 4 | **Meme to address** | Address the blocking belief before introducing the definition |
| 5 | **Definition from the source** | The canonical definition and its source |
| 6 | **Developing the idea** | Context, nuances, and implications |
| 7 | **Minimal application of the method** | A concrete action that takes no more than 30 minutes |
| 8 | **Real-world example** | An illustration from actual practice |
| 9 | **Typical error** | A common failure mode |
| 10 | **Mastery degrees** | How stages 1, 3, and 5 differ |
| 11 | **Self-check** | A checklist for self-diagnosis |
| 12 | **In practice** | How to fit the method into the work rhythm |
| 13 | **See also** | Related subsections and methods |
| 14 | **Where to go next** | A related subsection on the reader’s trajectory |

## 4. Application

- Use this template to create or update subsections of the personal guide (personal-guide).
- In May 2026, 37 subsections (s6–s10) were created using this template.
- Keep the element order fixed: address the meme (#4) before giving the definition (#5).
- In `bottleneck_hint` (#3 in the frontmatter), give readers just enough help to get unstuck on their own, without a mentor.

## Roles Involved

| Role | Responsibility |
|---|---|
| Tailor | Selects the subsection and its profile anchors |
| Guide Author | Defines the content, method, and check |
| Diagnostician | Interprets `cp_checks`; does not infer a `cp` value from the fact that someone read the subsection |

## Key Distinctions

- [D.151](../01-domain-contract/01B-distinctions.md#d151-slice-vs-slot): `cp.*` is a slice of the current RCS, not a legacy W/M slot.
- [D.152](../01-domain-contract/01B-distinctions.md#d152-node-axis-slice-characteristic): Learning content, `bh.*`, and `cp.*` answer different questions.

## Failure Modes

| Failure mode | Link |
|---|---|
| The author fills in all 14 elements, but they do not form a coherent learning architecture | [PD.FAIL.077](../05-failure-modes/PD.FAIL.077-enumeration-not-architecture.md) |

## Bias-Annotation

_(Optional) Where the practitioner’s attention tends to drift. Failure Modes describes what goes wrong; this section describes where attention goes instead._

| Bias | Direction of distortion |
|------|--------------------------|
| The author treats the element order as a checklist rather than a teaching technique | The author focuses on following the numbering instead of asking why the meme (#4) comes before the definition (#5). They fill in the elements in order without checking whether the subsection addresses the blocking belief before introducing the term. |
| The author selects `cp_checks` tags by resemblance rather than by what the subsection checks | When filling in the frontmatter, the author picks convenient codes instead of asking whether the content gives the Diagnostician evidence for those slices. |

## SoTA Status

**Status:** `current`.

**Basis:** Existing guide sections use the template. On 25 August 2026, a migration aligned the anchors with the full FORM.089 catalog.

**Revision criterion:** Revise the template if an audit of at least 20 subsections shows that one or more of the 14 elements are consistently empty or do not help readers apply the method.

---

> Reference template: `pack/_template/03-methods/_method-card-template.md`.

