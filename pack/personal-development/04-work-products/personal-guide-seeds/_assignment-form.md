---
created: 2026-06-28
id: PD.WP.019.assignment-form
related:
  uses:
  - PD.FORM.003
  - PD.FORM.087
  - PD.FORM.089
stage: form-template (cross-stage)
status: draft
summary: 'Canonical template for the Mentor Assignment (IWE) in the personal guide:
  5 fields, a stage ≥4 (Disciplined) gate across the entire role trajectory, and automatic
  detection of IWE deployment'
type: work-product-seed
valid_from: 2026-06-28
---

# Canonical Template: Mentor Assignment (IWE)

> **One source for the form (OwnerIntegrity).** This document defines the **form** of the assignment. Each stage seed (`stage-N-*.md`) contains the **content** of the assignment and targets that stage's bottleneck. The render skill does not match assignments to stages. It reads the seed, which already contains the completed form.

## Origins

The template follows assignment 1.1, “Name the System,” from the old “firefighting” guide: describe a system → publish a draft post in the Community of Engineer-Managers club → load the latest version of FPF into a fresh LLM session → ask whether you identified the system correctly. The drawback: **you have to load the FPF specification into a fresh session every time**.

IWE removes that step. The mentor is persistent, personal, and private. It already has FPF, the pack, and your personal memory. The mentor remembers you and your project. You can discuss a confidential project with it instead of sharing the project with others. That is why the personal guide says “work with your IWE” instead of “load FPF into an LLM.”

## Two Scales: Keep Them Separate (ArchGate, 28 June 2026)

Creator maturity is measured on **two separate axes**. The guide uses qualification as its primary reference:

- **Qualification degree** (PD.QUAL.001, EQF L0-L8: First-Year Student → Learner → Worker → Strategist → Specialist → Practitioner → Master → Reformer → Public Figure). You earn a degree **for results**, such as systems you create or your impact on the community. Derived memory field: `3_8_degree`. **This is the guide's primary reference for mature creators.**
- **Learner stage** (PD.FORM.003, 5 stages: Casual → … → Proactive). It measures how consistently you practice in the learner role *within* the Personal Development (LR) program. Field: `3_4_qualification.stage`. This is the legacy runtime name until a separate migration. **This is a secondary signal**. It helps the guide spot a gap in the learner role and suggest an LR method without making it a requirement.

To tell them apart, ask: “Is this about my results in the outside world or about how consistently I practice in the learner role?” The first is about qualification degree. The second is about learner stage.

## Applicability Gate (BLOCKING for the Render Skill)

The render skill inserts the Mentor Assignment **only when both conditions hold**:

1. **The user meets the threshold on at least one axis:** learner stage ≥4 (Disciplined) **OR** qualification degree ≥ Worker (L2). If both axes fall below the threshold, the guide **does not show the assignment** because it is pitched too high. It keeps a simple “question for the chat” instead.
2. **The user actually has IWE deployed** (see “Detecting IWE Deployment” below).

## Canonical Form (5 Fields)

```markdown
### Mentor Assignment (IWE)

1. **What to do.** <one concrete action that applies the stage's method or addresses its bottleneck>
2. **Work with your mentor.** Ask your IWE: “<example request>”.
   <!-- The render skill inserts a footnote on how to reach the mentor using the current list of IWE tools and skills. Do not hard-code a tool in the assignment body, so the guide stays current. -->
3. **Record the result privately.** Save it in the pack or the guide's `history/` directory. Always do this.
4. **Check your work.** Ask the mentor to find a mistake: “Did I <…> correctly?” The mentor serves as the AI trained on FPF.
5. **Share it publicly (optional, if it is not confidential).** Publish a v0.1 draft post in the Community of Engineer-Managers club with the note “v0.2 to follow”. If the project is confidential, skip publication and keep the private record from step 3.
```

**Why 5 fields, not 4.** Fields 3 and 5 are separate on purpose. Always record the result privately. Publish only when appropriate. This preserves both the privacy that makes the mentor useful for confidential projects and the accountability that comes with sharing in the club. Labeling the draft v0.1 also helps counter perfectionism.

## Detecting IWE Deployment (for the Render Skill)

Check the facts first and ask questions second. The IWE rule is to verify a fact when you can, rather than ask about it.

1. **Check automatically:** Use `github_status` to check whether the `personal-guide` repo is connected and `personal_list_sources` to check whether a personal source is connected through MCP. If both checks are positive, treat IWE as deployed.
2. **If the signals are mixed** (the repo is connected but the source is not, or vice versa), ask the user **one** direct question: “Have you deployed IWE (a personal exocortex with MCP connected)?”
3. **Do not use the tier (access level)** as evidence of deployment. Mastery stage and exocortex deployment are separate. A mature learner may not yet have connected IWE.

## If the Learner Stage Is ≥4 but IWE Is Not Deployed

Instead of the Mentor Assignment, show an **assignment to deploy IWE** using `/personal-guide-start` and `/connect-guide`:

```markdown
### Assignment: Deploy Your Mentor (IWE)

You are ready to work with a mentor, but IWE is not yet connected. First,
deploy your personal exocortex: run `/personal-guide-start`, then `/connect-guide`.
Once you connect your mentor, this assignment gives way to one you do with your mentor.
```

A fresh LLM session with the latest version of FPF is acceptable only as a **temporary workaround in a footnote** during setup, not as an equivalent long-term option:

```markdown
<!-- Temporary option: until you deploy IWE, use any LLM with the latest
     version of FPF (github.com/ailev/FPF) loaded. This is a workaround
     for setup, not a permanent option. -->
```

