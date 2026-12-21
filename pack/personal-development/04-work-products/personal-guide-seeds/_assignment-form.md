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
summary: 'Canonical Assignment with a Mentor (IWE) form for the personal guide: five
  fields, a Learner stage ≥4 (Disciplined) gate across the Creator Role Trajectory
  Model, and automatic detection of IWE deployment'
type: work-product-seed
valid_from: 2026-06-28
---

# Reference Form: Assignment with a Mentor (IWE)

> **One source for the form (OwnerIntegrity).** This document defines the assignment **form**. Each stage file (`stage-N-*.md`) contains the assignment **content** for that stage's bottleneck. The render skill does not match assignments to stages. It reads the seed, which already contains the completed form.

## Origin

The reference example is assignment 1.1 from the old “firefighting” guide (“Name the System”): describe the system → publish a draft post in the Community of Engineer-Managers club → load the latest version of FPF into a fresh LLM → ask it to check whether you identified the system correctly. The drawback: **you have to load the FPF specification into a fresh LLM every time**.

IWE removes that drawback. The Mentor is persistent, personal, and private, with FPF, the Pack, and your personal Memory already built in. The Mentor remembers you and your project. You can discuss a confidential project with the Mentor instead of sharing it with other people. The personal guide therefore replaces “load FPF into an LLM” with “work with your own IWE.”

## Two Scales: Do Not Confuse Them (ArchGate, 28 June 2026)

Creator maturity has **two distinct axes**. The guide uses qualification as its primary reference:

- **Qualification level** (PD.QUAL.001, EQF L0–L8: First-Year Student → Learner → Worker → Strategist → Specialist → Practitioner → Master → Reformer → Public Figure). Creators earn a level **based on results**, such as the systems they create and their impact on the community. Derived Memory field: `3_8_degree`. **This is the guide's primary reference for mature Creators.**
- **Learner stage** (PD.FORM.003, five stages: Casual → … → Proactive). It measures how consistently someone practices in the Learner role *within* the Personal Development Program. Field: `3_4_qualification.stage`. This is a legacy runtime name that stays until a separate Migration. **This is a secondary signal** that helps the guide spot a gap in Learner practice and suggest a Personal Development Program Method without making it a Requirement.

To tell the two apart, ask: “Is this about my results in the wider world or about how consistently I practice in the Learner role?” The first points to qualification level. The second points to Learner stage.

## Applicability Gate (BLOCKING for the Render Skill)

The render skill inserts the Assignment with a Mentor into the guide **only when both conditions hold**:

1. **The user meets the threshold on either axis:** Learner stage ≥4 (Disciplined) **or** qualification level ≥ Worker (L2). If the user falls below both thresholds, the render skill **does not show the assignment**. It keeps the simpler “question for chat” instead.
2. **The user has deployed IWE** (see “Detecting IWE Deployment” below).

## Canonical Form (5 Fields)

```markdown
### Assignment with a Mentor (IWE)

1. **What you do.** <one concrete action that applies the Method or addresses the stage's bottleneck>
2. **Work with your Mentor.** Ask your own IWE: “<example request>”.
   <!-- The render skill adds a footnote on how to reach the Mentor using the current list of IWE tools and skills. Do not hard-code a tool in the assignment body, so the guide stays current. -->
3. **Record it privately.** Always save the result in the Pack or in the guide's `history/` directory.
4. **Check your work.** Ask the Mentor to look for an error: “Did I <…> correctly?” This is where the AI Mentor equipped with FPF checks your work.
5. **Share it publicly (optional, if it is not confidential).** Publish a v0.1 draft post in the Community of Engineer-Managers club and note that “v0.2 will follow.” If the project is confidential, skip publication and keep the private record from step 3.
```

**Why five fields, not four.** Fields 3 and 5 are separate by design: always record the result privately, and publish only when appropriate. This preserves what the pilot valued about the format: people can work on confidential projects with a private Mentor. It also preserves the club's social benefit: publishing creates an external commitment, and labeling the draft v0.1 helps counter perfectionism.

## Detecting IWE Deployment (for the Render Skill)

Check the facts first and ask only if needed. The IWE rule is to verify what you can rather than ask the user:

1. **Check automatically:** `github_status` checks whether the `personal-guide` Repository is connected. `personal_list_sources` checks whether a personal source is connected through MCP. If both signals are positive, treat IWE as deployed.
2. **If the signals disagree** (the Repository is connected but the source is not, or vice versa), ask the user **one** direct question: “Have you deployed IWE, with a personal exocortex connected to MCP?”
3. **Do not use the access tier** to infer deployment. Mastery stage and exocortex deployment are separate. A mature Learner may still need to connect IWE.

## If the Learner Stage Is ≥4 but IWE Is Not Deployed

Instead of the Assignment with a Mentor, show an **assignment to deploy IWE** using `/personal-guide-start` and `/connect-guide`:

```markdown
### Assignment: Deploy Your Own Mentor (IWE)

You are ready to work with a Mentor, but you have not connected IWE yet. Start by
deploying your personal exocortex: run `/personal-guide-start`, then `/connect-guide`.
Once you connect the Mentor, this assignment gives way to an assignment you do together.
```

Use a fresh LLM with the latest version of FPF only as a **temporary workaround in a footnote** during setup, not as an equivalent permanent option:

```markdown
<!-- Temporary workaround: until you deploy IWE, use any LLM with the latest
     version of FPF loaded (github.com/ailev/FPF). Use this only during setup,
     not as your regular workflow. -->
```

