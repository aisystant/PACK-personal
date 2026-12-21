---
created: 2026-04-22
id: PD.WP.019
related:
  consumed_by: []
  uses:
  - PD.FORM.003
  - PD.FORM.087
  - PD.FORM.089
  - PD.CAT.003
status: draft
summary: 'Personal guide templates (personal-guide/{user}): 4 stage templates and
  2 domain inserts for bootstrapping with /personal-guide-start'
type: work-product
valid_from: 2026-04-22
---

# Personal Guide Templates

> The `/personal-guide-start` skill assembles the first version of the `personal-guide/{user}` repository from these reusable fragments. The templates are not the final document. The skill adapts them to the learner's RCS profile and domain context, then fills them out in a Claude Code conversation.

## Guide vs Panel — Purpose Contract

> **Blocking distinction.** The pilot established this rule on 30 June 2026. The personal guide consists of two files with DIFFERENT purposes. Confusing them is a fundamental generator error.

| File | What it is | What it contains |
|------|------------|------------------|
| **`guide/<date>.md` — guide** | The **learning text itself**: substantive material on the day's topic that the learner reads and studies, like an adapted chapter. | Knowledge, explanations, and analysis of the topic. Substantive prose. |
| **`panel/<date>.md` — panel** | **A snapshot of the plan and metrics, plus assignments**: what to do, what the metrics show, and the learner's current state. | Mastery stage, bottleneck, RCS metrics, Work Product List, activity, and assignments or items to do today. |

**Content routing test:** “Is this text the person STUDIES, an instruction about what to DO, or a number about their current state?” Study material → `guide/`. Actions, numbers, or planning information → `panel/`.

**Keep out of `guide/`:** assignments (“modelling assignment”, “step 1/2/3”, “release v0.1”, “record it in history”), metrics, activity statistics, program structure, and a separate Work Product List section. All of these belong in `panel/`.

**Length:** The guide needs substantive learning material. Cutting it for the sake of tidiness is a mistake. Remove explanatory prose from the panel, not substance from the guide.

**Source dependency:** The generator can produce actual learning text only when it has access to materials from the Personal Development Program, Professional Development Program, or Research Development Program. Without a source, the generator must not invent content. Connect a source instead.

## Topology: Storage / Assembly / Display (ADR-2026-06-30)

> **Architecture decision (ArchGate PASS).** Full text: `DS-ecosystem-development/.../C2.2.Architecture/ADR-2026-06-30-personal-guide-topology.md`. The summary below covers the parts relevant to this domain.

Keep the **Method** separate from **where it runs and where the data resides**, and from the **display surface**:

| Layer | Where | Rule |
|-------|-------|------|
| **Shared material storage** (universal guides, seeds, Knowledge) | Platform | The Pack is the canonical source. Compiled material lives in one read-only platform store. Everyone reads from the same store, with no per-user copies. |
| **Assembly Method** (Tailor logic) | Platform maintains it and distributes it to clients | Clients receive the same Method through updates. No one copies it by hand, so the copies do not drift. |
| **Execution and personal data** | By trust boundary | Without IWE, the Platform assembles the guide. With IWE, assembly runs locally. Personal data (profile, RCS, context, and reflections) stays local. IWE retrieves only the shared material and the Method. |
| **Display** | Display surface and optional Repository | Everyone has access to the display surface. IWE users connect their own Repository and publish only `guide/` (the finished guide), not the raw data. |

**Key point:** The Method is shared, but where it runs varies. The two execution paths (platform and local) protect privacy without duplicating logic.

## Purpose

- **Input:** The learner's current RCS profile (7 `bh.*` + 13 `cp.*`, PD.FORM.089), the bottleneck or transition blocker, and domain context from projects and the Persona.
- **Output:** Three files in the user's Repository — `profile.md`, `worldview.md`, and `methods.md` (the core layer) — plus the first `weekly/<year-week>.md` and `daily/<date>.md` files.
- **Scope:** The templates capture the mastery stage and domain at bootstrap. Further adaptation happens in a regular Claude Code chat. The pilot requests an update, and Claude Code reads the core layer and history before rewriting the weekly and daily files.

## Structure

| Axis | Files | Data source |
|------|-------|-------------|
| **Mastery stage** | [stage-1-random.md](stage-1-random.md), [stage-2-practicing.md](stage-2-practicing.md), [stage-3-systematic.md](stage-3-systematic.md), [stage-4-disciplined.md](stage-4-disciplined.md) | PD.FORM.003 and the current rules in PD.FORM.089: `min(recommended_stage, core_cp_floor)` for stages 1–4; the full three-part gate for stage 5 |
| **Work domain** | [domain-knowledge-worker.md](domain-knowledge-worker.md), [domain-generic.md](domain-generic.md) | Current projects and the Persona. `cp.knw` and `cp.traj` can support the choice but are not the sole source. |

**Composition rule:** One stage template plus one domain insert forms the Repository's core layer. The mastery stage determines which Methods and worldview shifts to present. The domain determines the language and examples.

## Template Coverage

- **Random (stage 1):** Use the minimal `stage-1-random.md` template: one safe project, the learner's own note as the first piece of their IWE, and a starting rhythm without unnecessary complexity.
- **Proactive (stage 5):** This is an advanced outcome of the Personal Development Program and confirms readiness for the Professional Development Program. It is not an automatic exit from the Personal Development Program. There is no separate template yet. Bootstrap keeps the Personal Development Program guide, displays `rr_readiness_status`, and suggests handling enrollment or the program start separately after rechecking the full gate.

## Placeholders

All templates use the same placeholders. The skill fills them from the RCS profile and the digital twin snapshot:

| Placeholder | Source | Example value |
|-------------|--------|---------------|
| `{RCS.cp.wld}` | FORM.089 §4, worldview | `3 ("I am a system" stage, taking shape)` |
| `{RCS.cp.rhy}` | FORM.089 §4, rhythm | `2 (misses slots 2–3 times a week)` |
| `{RCS.cp.skl}` | FORM.089 §4, self-development Mastery | `3 (has mastered time management and reading)` |
| `{RCS.cp.int}` | FORM.089 §4, Systems Thinking | `2 (recognizes distinctions but does not yet apply them in new contexts)` |
| `{bottleneck}` | FORM.089 §5.3 — lowest current core `cp.*` score for stages 1–3 | `cp.rhy (rhythm)` |
| `{transition_blocker}` | FORM.089 §5.2, preparation for the 4→5 transition | `cp.agt` or a FORM.093 profile component |
| `{dissatisfactions}` | Persona snapshot (digital twin snapshot) | `"I want to spend 10 hours a week, but I only manage 4"` |
| `{phase}` | FORM.087 §5 | `"I am a system"` |
| `{domain.work_type}` | Current projects and the Persona, with `cp.knw` as supporting evidence | `"preparing analytical reports"` |
| `{domain.examples}` | Artifacts from current projects | `"pull request review", "data warehouse query"` |

## Pack Hard Bans

The templates follow the bans in PACK-personal/CLAUDE.md §2:
- No didactic language: do not use “step”, “lesson”, “exercise”, “week 1”, “first/then”, “module”, or “try”.
- Do not substitute a scenario for a Method: every description cites PD.METHOD.NNN / PD.CAT.003.
- Do not invent mastery stages: use the exact terminology in PD.FORM.003.

## Relationships

- **Uses:** PD.FORM.003 (mastery stages), PD.FORM.087 (worldview arc), PD.FORM.089 (RCS), PD.CAT.003 (Methods × mastery level).
- **Used by:** `/personal-guide-start` (skill).
- **Successor:** Tailor (the full agent for automatic weekly and daily generation).

