---
category: reasoning-quality
created: 2026-07-03
id: PD.FAIL.080
last_updated: 2026-07-03
name: Relying on a Study Whose Own Authors Weaken Its Conclusions
related:
  applies_to: []
  violates: []
severity: major
source: METR study retraction context
status: active
summary: A key claim relies on a study whose authors later publicly qualify their
  findings. The study can no longer serve as the main evidence for the claim.
trust: confirmed
type: structural
---

# [PD.FAIL.080] Relying on a Study Whose Own Authors Weaken Its Conclusions

---

## What to look for

A claim relies on a single study as its main evidence (load-bearing evidence), even though the study's authors later publicly qualify their findings in a correction, an updated paper, or an interview.

**Specific case:** Do not rely on the METR study's finding that “AI slows developers down by 19%.” METR qualified that finding on 24 February 2026, citing methodological limitations.

## When it occurs

- You cite a study when it comes out but do not check for later clarifications from the authors.
- You build an argument on a single study without assessing the relative reliability of sources.
- You treat a source with a conflict of interest as neutral evidence.

## Symptoms

- “The study found X,” with no publication year or current status.
- No other source supports the claim (“only one study confirms it”).
- When asked for the original study, you provide a link to a secondary source, such as an article about the study.

## Detection Test

Before using a study as load-bearing evidence:
1. Check its current status. Confirm that the authors have not retracted the study or qualified the finding.
2. Classify the source: RCT, observational study, or vendor self-report with a conflict of interest.
3. If it is the only source, ask whether you need independent replication.

## Source reliability hierarchy

| Level | Type | Can it serve as load-bearing evidence? |
|-------|------|----------------------------------------|
| High | Preregistered RCT, independent replication | Yes |
| Medium | Observational or correlational evidence | Yes, with a caveat |
| Low | Vendor report or self-report | Only if labeled “vendor claim” |
| Prohibited | Finding the authors qualify or retract | No |

