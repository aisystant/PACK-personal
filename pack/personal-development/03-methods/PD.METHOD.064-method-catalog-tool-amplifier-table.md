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

Input: a method catalog and a list of proposed ways to support the methods. Output: a mapping table that shows the operation, specific mechanism, evidence, version, and verified scope for each row. The table distinguishes unknowns from confirmed gaps in support.

## Method

1. For each method, identify the exact operation the tool or agent supports. Naming the tool is not enough.
2. Distinguish three states: proposed, implemented, and verified within a specified scope. Record the evidence and the date or version. The presence of code does not prove that it has the intended effect.
3. Classify each empty cell: no information, not verified, not applicable, or verified absence of support. Do not treat every blank as an implementation gap.
4. Check the scope and numbering of the catalogs before calculating coverage. Decide whether to build missing support separately from filling in the table.

## Historical example

On 19 October 2026, a review found a table in a draft guide that listed nine methods using a reference catalog's numbering. That table did not justify subtracting nine from the 50 methods in a different catalog and concluding that 41 implementations were missing. A follow-up audit on 20 October 2026 checked 48 active codes and recorded 21 as “yes,” 9 as “partial,” and 18 as “no.” This example does not repeat that audit. The nine original rows do not describe current coverage.

## Forces

Specifying the mechanism in each row makes gaps verifiable, but gathering evidence and keeping the table current takes effort. Do not claim an unverified benefit just to fill a cell.

## Bias-Annotation

It is easy to mistake an agent's name for a working implementation or a completed table for proof of effectiveness. An empty cell can prompt unnecessary automation instead of a check for applicability.

## Related methods

PD.METHOD.049 assesses the multiplier in aggregate. PD.METHOD.062 addresses how to keep the set minimal based on triggers. This method verifies the specific support mechanism in each row.

The pilot approved the corrections on 21 October 2026.

