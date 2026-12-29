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

> The `/personal-guide-start` skill uses these reusable fragments to assemble the first version of the `personal-guide/{user}` repository. The templates are not final documents. The skill adapts them to the learner's RCS profile and domain context, and the learner refines them in conversation with Claude Code.

## Guide vs. Panel — Purpose Contract

> **Blocking distinction.** The personal guide consists of two files with DIFFERENT purposes. Mixing them up is a fundamental generator error.

| File | What it is | What it contains |
|------|------------|------------------|
| **`guide/<date>.md` — guide** | The **text the learner studies**: substantive material on the day's topic, like an adapted chapter. | Knowledge, explanations, and analysis of the topic. Substantive prose. |
| **`panel/<date>.md` — panel** | An **organizational and statistical snapshot with assignments**: what to do, metrics, and current state. | Stage, bottleneck, RCS metrics, work product list, activity, and assignments or actions for today. |

**Content routing test:** “Is this something the learner STUDIES, something they need to DO, or a metric about their current state?” Study material → `guide/`. Actions, metrics, and organizational information → `panel/`.

**Do not put in `guide/`:** assignments (“modeling assignment,” “step 1/2/3,” “release v0.1,” “record it in history”), metrics, activity statistics, program structure, or a separate work product list. Put all of these in `panel/`.

**Length:** The guide needs substantive study material. Do not shorten it for the sake of a cleaner layout. Remove unnecessary prose from the panel, not substance from the guide.

**Source dependency:** The generator can produce genuine study material only when it has access to materials from Personal Development (LR), Work Development (RR), or Research Development (IR). If no source is connected, connect one. The generator must not invent content.

## Topology: Storage / Assembly / Display (ADR-2026-06-30)

> **Architecture decision (ArchGate PASS).** Full text: `DS-ecosystem-development/.../C2.2.Architecture/ADR-2026-06-30-personal-guide-topology.md`. The table summarizes the decision for this domain.

Distinguish **method** ≠ **execution location / data residency** ≠ **surface**:

| Layer | Where | Rule |
|-------|-------|------|
| **Shared storage** (general guides, seed material, knowledge) | Platform | The pack is the canonical source. Compiled content lives in a single read-only platform store. Everyone reads from the same store. There are no per-user copies. |
| **Assembly method** (Tailor logic) | The platform maintains one method and distributes it to clients | Clients receive the same method through updates. No manual copies means no drift. |
| **Execution + personal data** | Within the relevant trust boundary | Without IWE, the platform assembles the guide. With IWE, assembly runs locally. Personal data (profile, RCS, context, and reflections) stays local. IWE retrieves only the shared material and the method. |
| **Display** | Display surface + optional repository | Everyone can use the display surface. IWE users can connect their own repository. They publish only `guide/` (the finished guide), not raw data. |

**Key point:** The method is shared, but the execution location can differ. The platform and local paths protect privacy without duplicating the logic.

## Purpose

- **Input:** The learner's current RCS profile (7 `bh.*` + 13 `cp.*`, PD.FORM.089), a bottleneck or transition blocker, and domain context from current projects and the Persona.
- **Output:** Three files in the user's repository: `profile.md`, `worldview.md`, and `methods.md` (the core layer), plus the first `weekly/<year-week>.md` and `daily/<date>.md` files.
- **Scope:** The templates capture the stage × domain combination at bootstrap. Further adaptation happens in a regular Claude Code chat: the practitioner requests updates, and Claude Code reads the core and history and rewrites the weekly and daily files.

## Structure

| Axis | Files | Data source |
|------|-------|-------------|
| **Stage** | [stage-1-random.md](stage-1-random.md), [stage-2-practicing.md](stage-2-practicing.md), [stage-3-systematic.md](stage-3-systematic.md), [stage-4-disciplined.md](stage-4-disciplined.md) | PD.FORM.003 + the current composition rule in PD.FORM.089: for stages 1–4, `min(recommended_stage, core_cp_floor)`; for stage 5, all three gate conditions |
| **Work domain** | [domain-knowledge-worker.md](domain-knowledge-worker.md), [domain-generic.md](domain-generic.md) | Current projects and the Persona. `cp.knw` and `cp.traj` can inform the choice, but they are not the sole source. |

**Composition rule:** One stage template + one domain insert = the repository's core layer. The stage determines which methods and worldview shifts to present. The domain determines the language and examples.

## Scope of the Template Set

- **Random (stage 1):** Use the minimal template `stage-1-random.md`. It includes one safe project, a note the learner writes as their first piece of IWE, and a routine they can start without unnecessary complexity.
- **Proactive (stage 5):** This stage marks an advanced LR outcome and confirmed readiness for RR. It is not an automatic transition. There is no separate template yet. The bootstrap process retains the LR guide, shows `rr_readiness_status`, and suggests handling enrollment or the start of RR separately after rechecking all gate conditions.

## Placeholders

All templates use the same placeholders. The skill fills them in from the RCS profile and the digital twin snapshot:

| Placeholder | Source | Example value |
|-------------|--------|---------------|
| `{RCS.cp.wld}` | FORM.089 §4, worldview | `3 ("I Am a System" phase, taking shape)` |
| `{RCS.cp.rhy}` | FORM.089 §4, rhythmicity | `2 (misses slots 2–3 times a week)` |
| `{RCS.cp.skl}` | FORM.089 §4, self-development mastery | `3 (has mastered time accounting and reading)` |
| `{RCS.cp.int}` | FORM.089 §4, systems thinking | `2 (recognizes distinctions but does not yet apply them in new contexts)` |
| `{bottleneck}` | FORM.089 §5.3 — lowest current core `cp.*` for stages 1–3 | `cp.rhy (rhythmicity)` |
| `{transition_blocker}` | FORM.089 §5.2, preparation for 4→5 | `cp.agt` or a FORM.093 profile component |
| `{dissatisfactions}` | Persona snapshot (digital twin snapshot) | `"I want 10 hours a week, but I manage 4"` |
| `{phase}` | FORM.087 §5 | `"I Am a System"` |
| `{domain.work_type}` | Current projects + Persona, with `cp.knw` as supporting evidence | `"preparing analytics reports"` |
| `{domain.examples}` | Artifacts from current projects | `"pull request review", "data warehouse query"` |

## Pack Hard Bans

The templates follow the bans in PACK-personal/CLAUDE.md §2:
- No lesson-style wording: do not use “step,” “lesson,” “exercise,” “week 1,” “first/then,” “module,” or “try.”
- Do not substitute a script for a method. Everything the templates describe refers to PD.METHOD.NNN / PD.CAT.003.
- Do not invent stages. Use the exact terminology from PD.FORM.003.

## Relationships

- **Uses:** PD.FORM.003 (stages), PD.FORM.087 (worldview arc), PD.FORM.089 (RCS), PD.CAT.003 (methods × mastery degree).
- **Used by:** The `/personal-guide-start` skill.
- **Successor:** Tailor (the agent that fully automates weekly and daily generation).

