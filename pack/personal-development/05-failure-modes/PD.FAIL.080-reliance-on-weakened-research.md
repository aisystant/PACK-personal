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
summary: When a key claim relies on a study whose authors later publicly qualify their
  findings, do not use that study as the main evidence.
trust: confirmed
type: structural
---

# [PD.FAIL.080] Relying on a Study Whose Own Authors Weaken Its Conclusions

---

## Identifying Sign

A claim relies on a single study as its main evidence, even though the authors later publicly qualify their findings in a correction, an updated article, or an interview.

**Concrete case:** Do not rely on the METR finding that “AI slows developers down by 19%.” METR qualified that finding on 24 February 2026, citing methodological limitations.

## When It Occurs

- You cite a study when it comes out but do not track later clarifications from the authors.
- You build an argument on a single study without ranking sources by reliability.
- You treat a source with a conflict of interest as neutral evidence.

## Symptoms

- “The study found X,” with no publication year or current status.
- Only one study supports the claim.
- When someone asks for the original study, the link leads to a secondary source, such as an article about the study.

## Detection Test

Before using a study as the main evidence for a claim:
1. Check its current status. Have the authors qualified the findings, or has the study been retracted?
2. Classify the source: randomized controlled trial (RCT), observational study, or vendor self-report with a conflict of interest.
3. If it is your only source, ask whether you need independent corroboration.

## Source Reliability Hierarchy

| Level | Type | Can serve as main evidence? |
|-------|------|-----------------------------|
| High | Preregistered RCT, independent replication | Yes |
| Medium | Observational study, correlation | Yes, with a caveat |
| Low | Vendor report or self-report | Only if labeled “vendor claim” |
| Prohibited | Findings qualified or retracted by the authors | No |

