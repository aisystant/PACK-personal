---
created: '2026-10-21'
domain: personal-development
id: PD.METHOD.064
name: Evidence-backed mapping from a method to its support mechanism
name_en: Evidence-backed mapping from a method to its support mechanism
pack: PACK-personal
related:
  see_also:
  - PD.METHOD.049
  - PD.METHOD.062
schema_version: 1
status: draft
summary: Evidence-backed mapping from a method to its support mechanism
trust: observed
type: method
valid_from: 2026-10-19
---

# PD.METHOD.064 — Evidence-backed mapping from a method to its support mechanism

## Inputs and outputs

Input: a catalog of methods and a list of proposed ways to support them. Output: a mapping table that shows the operation, the specific mechanism, the evidence, the version, and the verified scope for each row. The table distinguishes unknown support from confirmed lack of support.

## Method

1. For each method, identify the exact operation that the tool or agent supports. Naming the tool is not enough.
2. Distinguish three statuses: proposed, implemented, and verified within a stated scope. Record the basis for the status and the date or version. The presence of code does not replace checking its effect.
3. Classify each empty cell: no information, not checked, not applicable, or verified lack of support. Do not treat every blank as an implementation gap.
4. Check the scope and numbering of the catalogs before calculating coverage. Decide whether to develop missing support separately from filling in the table.

## Historical example

On 19 October 2026, a guide draft contained a table with nine methods numbered according to a reference guide. The table did not justify subtracting nine from the 50 methods in a different catalog and concluding that 41 implementations were missing. A follow-up review on 20 October 2026 checked 48 active codes: 21 “yes,” 9 “partial,” and 18 “no.” This document does not repeat that audit. The nine historical rows do not describe current coverage.

## Forces

Recording specifics for each row makes gaps verifiable, but gathering evidence and keeping it up to date takes effort. Do not fill a cell by attributing an unverified benefit to a tool.

## Bias-Annotation

Readers may mistake an agent's name for a working implementation or a completed table for proof of effectiveness. A blank cell can prompt unnecessary automation when the first step is to check whether support applies.

## Related methods

PD.METHOD.049 assesses the multiplier in aggregate. PD.METHOD.062 checks whether the set is minimal given its triggers. This method verifies the specific support mechanism for each row.

The pilot approved the corrections on 21 October 2026.

