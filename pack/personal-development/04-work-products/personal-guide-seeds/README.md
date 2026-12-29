---
created: 2026-04-22
id: PD.WP.019
related:
  uses:
  - PD.FORM.003
  - PD.FORM.087
  - PD.FORM.089
  - PD.CAT.003
status: draft
summary: 'Personal guide templates (personal-guide/{user}): 4 stage templates × 2
  domain inserts for bootstrapping with /personal-guide-start'
type: work-product
valid_from: 2026-04-22
---

# Personal Guide Templates

> The `/personal-guide-start` skill assembles the first version of the `personal-guide/{user}` repository from these standard fragments. The templates are not final documents. The skill selects and fills them based on the learner's RCS profile and domain context. The learner and Claude Code then develop the guide further in conversation.

## Guide vs. Panel — Purpose Contract

> **Blocking distinction.** The pilot set this rule on 30 June 2026. The personal guide consists of two files with **different purposes**. Confusing them is a fundamental generator error.

| File | What it is | What it contains |
|------|------------|------------------|
| **`guide/<date>.md` — guide** | The **learning text itself**: substantive material on the day's topic that the learner reads and masters, like a chapter adapted for them. | Knowledge, explanations, and analysis of the topic. Substantive prose. |
| **`panel/<date>.md` — panel** | **An operational and statistical snapshot with assignments**: what to do, key indicators, and current state. | Stage, bottleneck, RCS indicators, work product list, activity, and assignments or “do this today” items. |

**Content routing test:** “Is this something the person studies, an instruction to do something, or a figure about their current state?” Material to study → `guide/`. Actions, figures, or operational information → `panel/`.

**Do not put these in `guide/`:** assignments (“modeling assignment,” “step 1/2/3,” “release v0.1,” “record it in history”), indicators, activity statistics, lists of program components, or a separate work product list section. Put all of these in `panel/`.

**Length:** The guide needs substantive learning material. Do not shorten it for the sake of a cleaner layout. Remove prose from the panel, not substance from the guide.

**Source dependency:** The generator can produce actual learning material only when it has access to program materials from Personal Development (LR), Work Development (RR), or Research Development (IR). If no source is connected, connect one rather than having the generator invent content.

## Topology: Storage / Assembly / Display (ADR-2026-06-30)

> **Architecture decision (ArchGate PASS).** Full text: `DS-ecosystem-development/.../C2.2.Architecture/ADR-2026-06-30-personal-guide-topology.md`. This section summarizes the parts relevant to this domain.

Distinguish **the method** from **where it runs and where data resides** and from **the display surface**:

| Layer | Where | Rule |
|-------|-------|------|
| **Shared storage** (general guides, seed content, knowledge) | Platform | The pack is the canonical source. The platform keeps compiled material in one read-only store. Everyone reads the same material, with no per-user copies. |
| **Assembly method** (Tailor logic) | One platform-managed method, distributed to clients | Clients receive the same method through updates. No one copies it manually, so the implementations do not drift. |
| **Execution + personal data** | Within the applicable trust boundary | Without IWE, assembly runs on the platform. With IWE, assembly runs locally. Personal data (profile, RCS, context, and reflections) stays local. The local system fetches only shared material and the method. |
| **Display** | Web interface + optional repository | Everyone can use the web interface. An IWE user connects their own repository. Only `guide/` (the finished guide) is published, not the raw data. |

**Key point:** The method is shared, not the execution location. The platform and local paths protect privacy without duplicating the logic.

## Purpose

- **Input:** the learner's current RCS profile (7 `bh.*` + 13 `cp.*`, PD.FORM.089), a bottleneck or transition blocker, and domain context from current projects and the Persona.
- **Output:** three files in the user's repository—`profile.md`, `worldview.md`, and `methods.md` (the core layer)—plus the first `weekly/<year-week>.md` and `daily/<date>.md` files.
- **Scope:** the templates capture the stage and domain at bootstrap. Further adaptation happens in a regular Claude Code chat: the user asks for updates, and Claude Code reads the core files and history, then rewrites the weekly and daily files.

## Structure

| Axis | Files | Data source |
|------|-------|-------------|
| **Stage** | [stage-1-random.md](stage-1-random.md), [stage-2-practicing.md](stage-2-practicing.md), [stage-3-systematic.md](stage-3-systematic.md), [stage-4-disciplined.md](stage-4-disciplined.md) | PD.FORM.003 + the current rules in PD.FORM.089: use `min(recommended_stage, core_cp_floor)` for stages 1–4 and the full three-part gate for stage 5. |
| **Work domain** | [domain-knowledge-worker.md](domain-knowledge-worker.md), [domain-generic.md](domain-generic.md) | Current projects and the Persona. `cp.knw` and `cp.traj` can inform the choice, but they are not the only sources. |

**Composition rule:** One stage template + one domain insert = the repository's core layer. The stage determines which methods and worldview shifts to present. The domain determines the language and examples.

## Template Set Boundaries

- **Random (stage 1):** Use the minimal template `stage-1-random.md`: one safe project, the learner's own note as the first piece of their IWE, and a starting rhythm that avoids premature complexity.
- **Proactive (stage 5):** This stage marks an advanced LR outcome and verified readiness for RR, not an automatic transition. There is no separate template yet. Bootstrap keeps the LR guide, displays `rr_readiness_status`, and suggests handling enrollment or the start separately after rechecking all gate criteria.

## Placeholders

All templates use the same placeholders. The skill fills them from the RCS profile and the digital twin snapshot:

| Placeholder | Source | Example value |
|-------------|--------|---------------|
| `{RCS.cp.wld}` | FORM.089 §4, worldview | `3 (the "I Am a System" phase is taking shape)` |
| `{RCS.cp.rhy}` | FORM.089 §4, rhythmicity | `2 (misses slots 2–3 times a week)` |
| `{RCS.cp.skl}` | FORM.089 §4, self-development mastery | `3 (has mastered time accounting and reading)` |
| `{RCS.cp.int}` | FORM.089 §4, systems thinking | `2 (sees distinctions but does not yet apply them in new situations)` |
| `{bottleneck}` | FORM.089 §5.3 — lowest current core `cp.*` score for stages 1–3 | `cp.rhy (rhythmicity)` |
| `{transition_blocker}` | FORM.089 §5.2, preparation for the 4→5 transition | `cp.agt` or a FORM.093 profile component |
| `{dissatisfactions}` | Persona snapshot (digital twin snapshot) | `"I want to spend 10 hours a week, but I manage 4"` |
| `{phase}` | FORM.087 §5 | `"I Am a System"` |
| `{domain.work_type}` | Current projects + Persona, with `cp.knw` as supporting evidence | `"preparing analytics reports"` |
| `{domain.examples}` | Artifacts from current projects | `"pull request review", "data warehouse query"` |

## Pack Hard Bans

The templates follow the prohibitions in PACK-personal/CLAUDE.md §2:
- No lesson-style language: do not use “step,” “lesson,” “exercise,” “week 1,” “first/then,” “module,” or “try.”
- Do not substitute a scenario for a method: every description references PD.METHOD.NNN / PD.CAT.003.
- Do not invent stages: use the exact terminology from PD.FORM.003.

## Relationships

- **Uses:** PD.FORM.003 (stages), PD.FORM.087 (worldview arc), PD.FORM.089 (RCS), and PD.CAT.003 (methods × mastery degree).
- **Used by:** the `/personal-guide-start` skill.
- **Successor:** Tailor, the agent that fully automates weekly and daily file generation.

