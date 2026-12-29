---
created: 2026-02-24
epistemic_stage: formed
id: PD.FORM.047
related:
  cross_pack:
  - id: MIM.D.007
    pack: Community of Engineer-Managers
  - id: MIM.FM.001
    pack: Community of Engineer-Managers
  - id: B.2.4
    pack: FPF
    relation: Bucket of skills ≠ integrated capability
  - id: MIM.FORM.004
    pack: EDU
  - id: MIM.MAP.001
    pack: EDU
  uses:
  - PD.D.014
  - PD.D.046
  - PD.FORM.019
  - PD.FORM.004
  - PD.FORM.006
status: active
subtype: formalization
summary: 'Generative hierarchy: principles → skills. Why skills are not enough and
  why agents need zero, first, and second principles. Skills belong to Downstream
  (Level 3).'
type: domain-entity
---

# Formalization: Generative Hierarchy — from Principles to Skills

## 1. Definition

The generative hierarchy of principles has four levels. Each level gives rise to the next. Skills sit at the lowest level (Downstream, Level 3). They are **derived from** principles and do not replace them.

```
Level 0: ZP (zero principles)     → how to THINK (thinking infrastructure)
  ↓ discipline
Level 1: FPF (first principles)   → how to DESCRIBE things correctly (framework)
  ↓ constrain
Level 2: Pack (second principles) → WHAT to know in the domain (source of truth)
  ↓ define
Level 3: Downstream (third principles) → WHAT TO DO in practice (skills, programs, tools)
```

Fallback chain: Downstream → Pack → SPF → FPF → ZP.

## 2. Why skills are not enough: four arguments

### 2.1. A skill is procedural, not strategic

A skill is an automated sequence of operations that an agent performs in a given situation [PD.D.014]. A skill answers **"How do I carry out THIS procedure?"** Knowledge answers **"WHICH procedure do I choose?"**

> Training only skills without knowledge produces rigid agents who cannot adapt to new situations. — PD.D.014

An agent with skills but no principles is like a neural network without inductive bias: it can fit curves (Kepler) but cannot derive laws (Newton) [MIM.D.007].

### 2.2. Skills do not transfer across domains

A surgeon's skills do not help with management. A programmer's skills do not help with negotiation. Skills specific to a discipline work only in that discipline's context [PD.D.046].

> Investing only in disciplines creates fragile mastery — inability to handle new, unfamiliar situations. — PD.D.046

Principles, especially zero principles, are transferable by definition. They pass the test: "Does this work in any project and any domain?" [PD.FORM.019: 16 transdisciplines].

### 2.3. A "bucket of skills" ≠ an integrated capability

Individual skills do not add up to mastery [FPF B.2.4]:

> The model cannot distinguish between a "bucket of skills" and a true "integrated capability." A team that can perform tasks A, B, and C independently is modeled identically to a high-performance team that has mastered a new, synergistic workflow combining A, B, and C.

Mastery = skills + coordination + judgment + choice of method. Coordination and judgment are not skills. They are forms of knowledge that principles generate.

### 2.4. Skills without principles do not generate new skills

Principles are generative: agents can derive new methods for new situations from them. Skills let agents carry out procedures, but only in situations they train for.

When the situation changes because of a career change, a technological shift, or a move into a new domain, an agent with principles develops new skills in weeks. An agent with only skills starts from scratch.

## 3. What each level of principles provides

| Level | What it gives the agent | Without it | Source |
|-------|-------------------------|------------|--------|
| **ZP (Level 0)** | A transdisciplinary language: ontology, logic, rationality, and systems thinking. The ability to make sense of ANY domain | Each domain is an island. Switching domains means starting from scratch. Mastery is fragile | PD.FORM.019, PD.D.046 |
| **FPF (Level 1)** | Precise distinctions: role ≠ method ≠ work ≠ capability. Formal patterns for whole–part relationships, trust, and scaling | Everything is a "process" or a "function." The resulting confusion undermines design and leads to ad hoc decisions | FPF A.7, A.15 |
| **Pack (Level 2)** | A source of truth for the domain: distinctions, methods, roles, and failure modes. A standardized language | "Tribal knowledge" stays in people's heads. Others cannot learn or audit it. Every project redefines the terms | SPF, Pack manifest |
| **DS (Level 3)** | Concrete skills, programs, tools, and courses. The execution layer | There is nothing concrete to do. But this level is sufficient only when the higher levels are in place | Downstream repositories |

## 4. Skills as Downstream (Level 3)

Skills are downstream of a pack, just as a specific course is downstream of a teaching method [MIM.MAP.001]:

```
Pack EDU (abstract)                   DS programs (concrete)
  MIM.MAP.001 (cell template)   →      cells/ZP.1@1, ZP.1@2 (completed cells)
  MIM.FORM.007 (program builder) →     programs/ (specific programs)

Pack PD (abstract)                    Downstream (concrete)
  PD.D.014 (Knowledge ≠ Skill)  →      Diagnosis: what the agent lacks
  PD.FORM.019 (Intelligence Stack) →   A specific program in transdisciplines
  PD.FORM.006 (Mastery Degrees)  →     Assessment: the agent's mastery degree
```

**Rule:** Skills belong at a valid and necessary level. Principles generate skills, and skills do not replace principles. Teaching skills without principles is like building without a foundation.

## 5. Three development formats at the Community of Engineer-Managers

The hierarchy of principles determines which format the Community of Engineer-Managers uses at each level:

| Level | What participants master | Community format | Transition (MIM.D.007) |
|-------|--------------------------|------------------|------------------------|
| ZP/FPF | Principles (S2) | Seminar → practicum | Principle (S2) → inductive bias (S1) through deliberate practice |
| Pack | Domain knowledge | Seminar + practicum | Distinctions and methods → automatic pattern recognition |
| DS | Skills (S1) | Practicum → residency | Ability → skill → mastery [PD.FORM.006] |

## 6. Failure mode: teaching only skills

**Symptom:** The agent has a set of skills but cannot adapt to a new situation, explain why it acts as it does, or develop new methods.

**Root cause:** Training skips levels 0–2 of the hierarchy. The agent develops skills without grounding them in principles.

**Signs:**
- The agent changes careers and loses all mastery (no ZP).
- The agent and a colleague from another domain cannot understand each other (no FPF).
- The agent gets stuck on a nonstandard task (no pack from which to derive new methods).

**Remedy:** Go back and master levels 0 → 1 → 2 while continuing to practice at level 3.

## 7. Related documents

- [PD.D.014 Knowledge vs. Skill](../../01-domain-contract/01B-distinctions.md#d014)
- [PD.D.046 Transdiscipline vs. Discipline](../../01-domain-contract/01B-distinctions.md#d046)
- [PD.FORM.004 Agent Cognitive Layers](./PD.FORM.004-agent-cognitive-layers.md)
- [PD.FORM.006 Mastery Degrees](./PD.FORM.006-mastery-degrees.md)
- [PD.FORM.019 Intelligence Stack](./PD.FORM.019-intelligence-stack.md)
- [ZP/hierarchy.md](https://github.com/TserenTserenov/ZP/blob/main/hierarchy.md) — structure of the hierarchy of principles

