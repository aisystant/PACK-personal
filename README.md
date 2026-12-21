> **English edition.** Generated from the source by a translation pipeline; this copy is not the source of truth and is not edited by hand. See [TRANSLATION.md](TRANSLATION.md).

# PACK-personal

> **Repository type:** `Pack`

**Pack (domain passport) for the “Creator Characteristics and States” Domain**

---

## What this is

This Repository is the **source of truth** for the “Creator Characteristics and States” Domain.

The Pack contains formalized engineering Knowledge for the Domain: what holds true, how to verify it, and what interpretation errors to avoid.

> **What is a Pack, and how do you create one?** See [SPF — Second Principles Framework](https://github.com/TserenTserenov/SPF)
>
> **FPF/SPF/Pack conceptual model:** See [fpf-spf-pack.md](https://github.com/TserenTserenov/SPF/blob/main/docs/fpf-spf-pack.md)

| A Pack is | A Pack is NOT |
|------------|---------------|
| The source of truth (the engineering core of the Knowledge) | A course or textbook |
| The formalized second principles of the Domain | A development path |
| A Knowledge Artifact | A collection of publications |

---

## Domain

**“Creator Characteristics and States”** describes the Creator as the subject of an engineering Assessment.

**Engineering analogy**: A vehicle has characteristics such as safety and reliability, and engineers use test Methods to check them. A Creator likewise has characteristics and Methods for assessing and verifying them.

### Creator Roles

| Role | Description |
|------|----------|
| Learner | Learns new things |
| Intellectual | Analyzes and reflects |
| Professional | Does productive work |
| Researcher | Seeks new Knowledge |
| Educator | Shares Knowledge |

### Learner States

| State | Description |
|-----------|----------|
| Sporadic | Does not practice regularly |
| Practitioner | Starts to practice regularly |
| Systematic | Has a System and follows it |
| Disciplined | Follows the System consistently |
| Proactive | Anticipates needs and takes initiative |

### Characteristics (catalog)

| Characteristic | Category | Priority |
|----------------|-----------|-----------|
| Agency | Core | High |
| Personal Caliber | Core | High |
| Stress Resilience | Resilience | Medium |

**Bounded Context**: [01A-bounded-context.md](pack/personal-development/01-domain-contract/01A-bounded-context.md)

---

## Repository structure

```
PACK-personal/
├── README.md
├── REPO-TYPE.md
├── CLAUDE.md                 # Instructions for AI
├── fpf/                      # Interface to FPF (external dependency)
└── pack/
    └── personal-development/
        ├── 00-pack-manifest.md           # Metadata and scope
        ├── 01-domain-contract/           # Domain contract
        │   ├── 01A-bounded-context.md    # Domain boundaries
        │   └── 01B-distinctions.md       # 12 Distinctions
        ├── 02-domain-entities/           # Roles and attention objects
        ├── 03-methods/                   # Methods
        ├── 04-work-products/             # Work Products
        ├── 05-failure-modes/             # Common errors
        ├── 06-sota/                      # SoTA annotations
        └── 07-map/                       # Relationship maps
```

**Note**: The folder keeps the name `personal-development` for historical reasons. The Domain name is “Creator Characteristics and States.”

---

## Upstream (dependencies)

| Repository | Type | Role |
|-------------|-----|------|
| [SPF](https://github.com/TserenTserenov/SPF) | Framework | Pack structure and creation process |
| [FPF](https://github.com/ailev/FPF) | Framework | Meta-ontology and basic Distinctions |

---

## Downstream (what uses this Pack)

| Repository | Type | Purpose |
|-------------|-----|------------|
| [DS-twin](https://github.com/aisystant/DS-twin) | instrument | Digital twin MCP Service |
| [DS-aist-bot](https://github.com/aisystant/DS-aist-bot) | instrument | Telegram bot for the Marathon |
| [DS-docs](https://github.com/aisystant/DS-docs) | surface | Courses and documentation |

---

## Relationship to DS-twin

**DS-twin** serves as an external measurement System:
- It provides indicators and their types.
- It calculates derived Assessments (stage/mastery/agency/risk).
- Its generated text and interpretations **are not a source of truth**.

The Pack defines the **Interface contract**: which indicators it uses and how it maps them to characteristics and states.

---

## Common errors (antipatterns)

| Error | How to avoid it |
|--------|--------------|
| The Pack becomes a course | Keep instructional content downstream |
| States become “stages” | Treat states as classes, not as a sequence |
| Tools pass for Methods | Method ≠ tool |
| SoTA becomes a “literature review” | SoTA = status + revision criterion |
| A downstream Repository becomes a source of truth | Keep the Pack as the sole source of truth |

---

## What this Repository is NOT

| Excluded | Where it belongs |
|-----------|-----------------|
| Courses, lessons, Modules | Downstream/surface (docs) |
| Step-by-step scenarios | Downstream/surface |
| “30-day programs” | Downstream/surface |
| Code, MCP, bots | Downstream/instrument |

---

## Current development Phase

| Phase | Status |
|------|--------|
| Phase 0: Infrastructure | Complete |
| Phase 1: Domain Init (MVP) | Complete |
| **Phase A: Domain Contract Stabilization** | In Progress |
| Phase B: Catalog Layer | Not Started |
| Phase C: MVP Characteristics | Not Started |
| Phase D: States Integration | Not Started |
| Phase E: Expansion | Not Started |
| Phase F: Evolution Loop | Ongoing |

**Strategic Map** (Phases and stages): MAPSTRATEGIC.md
**Operational Plan** (deadlines): [WORKPLAN.md](WORKPLAN.md)

---

## Navigation

| Task | Where to go |
|--------|------|
| Understand what a Pack is | [SPF](https://github.com/TserenTserenov/SPF) |
| View the Bounded Context | [01A-bounded-context.md](pack/personal-development/01-domain-contract/01A-bounded-context.md) |
| Study the Distinctions | [01B-distinctions.md](pack/personal-development/01-domain-contract/01B-distinctions.md) |
| Find a Method | [02C-methods-index.md](pack/personal-development/02-domain-entities/02C-methods-index.md) |
| Understand an error | [05-failure-modes/](pack/personal-development/05-failure-modes/) |
| View the map | [Pack Navigation Map](pack/personal-development/07-map/PD.MAP.001.md) |

---

## License

MIT License. See [LICENSE](LICENSE).

## For subscribers (access through the Pack catalog)

The subscription provides **read-only** access to this Pack. Use it without editing it. To get updates, run `git pull`. To adapt material, copy it into your own Pack and credit the source.

This Pack typically serves as a **dependency of PACK-rhetoric**: its technique cards refer to concepts in this Pack, including Creator characteristics, Roles, and states.

**What to look for here (example queries for an agent):**
- “What is Composure? Find the definition in the Pack about the Creator.”
- “Which Creator characteristics does the Pack formalize?”
- “Find common errors in interpreting ‘motivation.’”

**What is not here:** presentation techniques and training programs. See PACK-rhetoric for presentation techniques and the Community of Engineer-Managers pack (not published in English) for training programs.

