> **English edition.** Generated from the source by a translation pipeline; this copy is not the source of truth and is not edited by hand. See [TRANSLATION.md](TRANSLATION.md).

# PACK-personal

> **Repository type:** `Pack`

**Pack (domain passport) for the "Creator Characteristics and States" domain**

---

## What this is

This repository is the **source of truth** for the "Creator Characteristics and States" domain.

The Pack contains formalized engineering knowledge about the domain: what is true, how to verify it, and which interpretation errors are common.

> **What is a Pack, and how do you create one?** See [SPF — Second Principles Framework](https://github.com/TserenTserenov/SPF)
>
> **FPF/SPF/Pack conceptual model:** See [fpf-spf-pack.md](https://github.com/TserenTserenov/SPF/blob/main/docs/fpf-spf-pack.md)

| A Pack is | A Pack is NOT |
|-----------|---------------|
| A source of truth (the core body of engineering knowledge) | A course or textbook |
| The domain's formalized second principles | A development path |
| A knowledge artifact | A collection of publications |

---

## Domain

**"Creator Characteristics and States"** describes the creator in engineering terms for assessment.

**Engineering analogy**: An automotive product has characteristics such as safety and reliability, and engineers use testing methods to check them. A creator likewise has characteristics that can be assessed and verified.

### Creator Roles

| Role | Description |
|------|-------------|
| Learner | Masters new things |
| Intellectual | Analyzes and reflects |
| Professional | Carries out productive work |
| Researcher | Seeks new knowledge |
| Educator | Passes on knowledge |

### Learner states

| State | Description |
|-------|-------------|
| Sporadic | Does not practice regularly |
| Practitioner | Starts to practice regularly |
| Systematic | Has a system and follows it |
| Disciplined | Follows the system consistently |
| Proactive | Takes initiative and acts ahead of need |

### Characteristics (catalog)

| Characteristic | Category | Priority |
|----------------|----------|----------|
| Agency | Core | High |
| Personal caliber | Core | High |
| Stress tolerance | Resilience | Medium |

**Bounded context**: [01A-bounded-context.md](pack/personal-development/01-domain-contract/01A-bounded-context.md)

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
        │   └── 01B-distinctions.md       # 12 distinctions
        ├── 02-domain-entities/           # Roles and attention objects
        ├── 03-methods/                   # Methods
        ├── 04-work-products/             # Work products
        ├── 05-failure-modes/             # Common errors
        ├── 06-sota/                      # SoTA annotations
        └── 07-map/                       # Relationship maps
```

**Note**: The folder name `personal-development` is historical. The domain name is "Creator Characteristics and States".

---

## Upstream (dependencies)

| Repository | Type | Role |
|------------|------|------|
| [SPF](https://github.com/TserenTserenov/SPF) | Framework | Defines the Pack format and creation process |
| [FPF](https://github.com/ailev/FPF) | Framework | Provides the meta-ontology and foundational distinctions |

---

## Downstream (what uses this Pack)

| Repository | Type | Purpose |
|------------|------|---------|
| [DS-twin](https://github.com/aisystant/DS-twin) | instrument | Digital twin MCP service |
| [DS-aist-bot](https://github.com/aisystant/DS-aist-bot) | instrument | Telegram bot for the marathon |
| [DS-docs](https://github.com/aisystant/DS-docs) | surface | Courses and documentation |

---

## Relationship to DS-twin

**DS-twin** serves as the external measurement system:
- It provides indicators and their types.
- It calculates derived assessments (stage, mastery, agency, and risk).
- Its generated text and interpretations are **not a source of truth**.

The Pack defines an **interface contract**: which indicators it uses and how those indicators map to characteristics and states.

---

## Common errors (anti-patterns)

| Error | How to avoid it |
|-------|-----------------|
| The Pack becomes training material | Keep teaching material downstream. |
| States become "stages" | Treat states as classes, not as steps in a sequence. |
| Tools are treated as methods | A method is not a tool. |
| SoTA becomes a literature review | Record the status and the criterion for revising it. |
| A downstream repository becomes the source of truth | Keep the Pack as the only source of truth. |

---

## What this repository is NOT

| Excluded | Where it belongs |
|----------|------------------|
| Courses, lessons, and modules | Downstream/surface (docs) |
| Step-by-step scenarios | Downstream/surface |
| "30-day programs" | Downstream/surface |
| Code, MCP, and bots | Downstream/instrument |

---

## Current development phase

| Phase | Status |
|-------|--------|
| Phase 0: Infrastructure | Complete |
| Phase 1: Domain Init (MVP) | Complete |
| **Phase A: Domain Contract Stabilization** | In Progress |
| Phase B: Catalog Layer | Not Started |
| Phase C: MVP Characteristics | Not Started |
| Phase D: States Integration | Not Started |
| Phase E: Expansion | Not Started |
| Phase F: Evolution Loop | Ongoing |

**Strategic map** (phases and stages): MAPSTRATEGIC.md  
**Operational plan** (work products and deadlines): [WORKPLAN.md](WORKPLAN.md)

---

## Navigation

| Task | Where to go |
|------|-------------|
| Understand what a Pack is | [SPF](https://github.com/TserenTserenov/SPF) |
| View the bounded context | [01A-bounded-context.md](pack/personal-development/01-domain-contract/01A-bounded-context.md) |
| Study the distinctions | [01B-distinctions.md](pack/personal-development/01-domain-contract/01B-distinctions.md) |
| Find a method | [02C-methods-index.md](pack/personal-development/02-domain-entities/02C-methods-index.md) |
| Understand a common error | [05-failure-modes/](pack/personal-development/05-failure-modes/) |
| View the Pack Navigation Map | [PD.MAP.001.md](pack/personal-development/07-map/PD.MAP.001.md) |

---

## License

MIT License. See [LICENSE](LICENSE).

## For subscribers (access through the Pack catalog)

The subscription gives you **read-only** access to this Pack. Use it without editing it. Get updates with `git pull`. To adapt material, copy it into your own Pack and credit the source.

This Pack usually serves as a **dependency of PACK-rhetoric**. Its technique cards reference concepts from this Pack: creator characteristics, roles, and states.

**What to look for here (example queries for your agent):**
- "Find the definition of composure as a state in the Pack about the creator."
- "Which creator characteristics does the Pack formalize?"
- "Find common errors in interpreting 'motivation'."

**What you will not find here:** presentation techniques and training programs. See PACK-rhetoric and the Community of Engineer-Managers pack (not published in English).

