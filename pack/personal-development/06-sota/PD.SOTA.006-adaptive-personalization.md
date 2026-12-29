---
created: 2026-05-04
id: PD.SOTA.006
last_updated: 2026-08-25
related:
  see_also:
  - PD.FORM.089
  - PD.SOTA.004
  supports:
  - PD.METHOD.025
revision_criterion: An LLM-native replacement for BKT (Large Language Model-based
  Knowledge Tracing) with randomized controlled trial results that show it outperforms
  classical BKT; or a meta-analysis that changes the optimal spacing intervals for
  text-based methods (the current standard is SuperMemo SM-2/SM-18).
status: current
summary: Four key algorithms for adaptive personalization (BKT, IRT, Spaced Repetition,
  and Curriculum Learning) and their application to the Personal Development (LR)
  program. The review shows how the state of the art informs the Learner Planning
  Cascade (PD.METHOD.025), the Tailor's content selection, and the Diagnostician's
  metrics.
tags:
- adaptive-personalization
- BKT
- IRT
- spaced-repetition
- curriculum-learning
- planning-cascade
- navigator
- tailor
type: sota
---

# [PD.SOTA.006] Adaptive Personalization in Learning

---

## 1. Purpose

This review maps state-of-the-art adaptive personalization methods to the Personal Development (LR) program. It is **an application map**, not a literature review. For each method, it explains how the method works, what evidence supports it, and how it informs the Learner Planning Cascade (PD.METHOD.025).

---

## 2. BKT — Bayesian Knowledge Tracing

### How it works

Corbett & Anderson (1994) proposed this probabilistic model of skill mastery. It has four parameters:

| Parameter | Notation | Typical value |
|----------|------------|-------------------|
| Initial probability of mastery | P(L₀) | 0.0 – 0.3 |
| Probability of a correct guess (gets the answer right without mastering the skill) | P(G) | 0.05 – 0.3 |
| Probability of an error despite mastery | P(S) | 0.05 – 0.2 |
| Probability of mastery after one practice opportunity | P(T) | 0.2 – 0.5 |

After each practice opportunity, the model updates P(L) using Bayes' theorem. The model treats the skill as mastered when P(L) ≥ 0.95. This mastery threshold is configurable.

### Evidence base

- **ASSISTments (2004–2023):** 2.7 million learners. Time to mastery falls by about 20% compared with uniform practice (Heffernan & Heffernan, 2014).
- **Intelligent Tutoring Systems:** VanLehn's (2011) meta-analysis reports an effect size of +0.76 SD for intelligent tutoring systems with BKT compared with conventional classroom instruction.
- **Constraint:** BKT assumes skills are independent. Self-development rhythm, working with IWE, and systems thinking are strongly correlated, so pure BKT does not apply directly.

### Application to the LR program

The program does not use pure BKT because LR methods do not reduce to correct or incorrect answers. It does, however, apply the principle of **updating posterior estimates as evidence accumulates**:

- The attestor accumulates evidence across seven behavioral characteristics in `bh.*`. The diagnostician independently checks potential across 13 diagnostic slices in `cp.*`. These are analogous to two different classes of attempts.
- An event updates only the permitted `bh.*` aggregates. An artifact can serve as evidence in a diagnostic dialogue, but it does not write directly to `cp.*`.
- Mastery criterion: advancing to the next stage requires passing both gates in `bh → cp`. Stage 5 adds the checks in FORM.093.

**Key insight for the Learner Planning Cascade:** BKT explains **why the program does not regenerate the plan every day**. A Bayesian estimate is reliable only after several signals accumulate. Daily tactical adjustments put the week's hypothesis into practice rather than re-estimating the model.

---

## 3. IRT — Item Response Theory

### How it works

This psychometric theory (Rasch, 1960; Birnbaum, 1968) models the probability of a correct answer as a function of item difficulty and learner ability.

Three-parameter logistic model (3PL):

```
P(correct answer) = c + (1-c) / (1 + exp(-a(θ - b)))
```

- θ = learner ability
- b = item difficulty
- a = item discrimination (how clearly the item distinguishes between ability levels)
- c = probability of guessing correctly

### Evidence base

- IRT underpins most adaptive tests. The SAT, GRE, and GMAT have used IRT since the 1990s.
- CAT (Computerized Adaptive Testing) uses one-half to one-third as many questions to estimate an ability level without losing accuracy (Wainer, 2000).
- In Russia, the Unified State Exam uses elements of IRT to scale scores.

### Application to the LR program

IRT informs the diagnostic algorithm (FORM.089 §6.1):

- **The diagnostician's anchor questions** (phase 1) work like highly discriminating items (a >> 1). They quickly distinguish stages 2, 3, and 4 without an exhaustive questionnaire.
- **Follow-up questions** (phase 2) locate the learner within the key bottleneck slice of `cp.*` (θ ≈ b for the target rubric).
- **At most five questions:** the IRT principle behind CAT is that well-chosen items can estimate θ with SE < 0.3 within this limit.

**Key insight for the Learner Planning Cascade:** IRT explains why the program assesses the learner's stage **once a quarter**, not weekly. Five well-targeted questions give a stable estimate of θ. Repeating the assessment more often does not improve precision once the standard error plateaus. It also creates a quantum-like effect (HD #50, DP.SOTA.020): observation changes the state.

---

## 4. Spaced Repetition

### How it works

The spacing effect means learners remember material better when they review it at increasing intervals (Ebbinghaus, 1885; Bahrick et al., 1993).

Algorithms:

| Algorithm | Year | Key rule | Evidence base |
|----------|-----|-----------------|-------------------|
| **SuperMemo SM-2** | 1987 | A correct answer multiplies the interval by the ease factor (EF), which defaults to 2.5 | >1,000 users, Wozniak 1990 |
| **SM-18** | 2020 | A neural network optimizes the ease factor for each user | No publication for SM-18; Anki uses SM-2 (90M+ users) |
| **FSRS** | 2022 | Free Spaced Repetition Scheduler, an open algorithm with four parameters: stability, difficulty, retrievability, and forgetting index | Validation with 20,000+ Anki users; lower RMSE than SM-2 |
| **HLR (Half-Life Regression)** | 2016 | Duolingo estimates memory half-life from response history | Settles & Meeder, NAACL 2016 |

**Forgetting curve:** without review, learners forget about 40% after one day, 65% after one week, and 80% after one month (Ebbinghaus, normalized estimates).

### Application to the LR program

LR methods are not flashcards, but learners can revisit them at spaced intervals:

- **Monthly topic cycle** (cascade: month → 1–3 topics): one encounter with a method does not make it automatic (HD "Automaticity ≠ Attention"). The topic returns after 3–4 weeks in a new context.
- **Weekly growth hypothesis:** learners practice the method at increasing levels of difficulty. As with the ease factor, success in the previous week leads to a harder task.
- **Daily tactical homework:** brief practice sessions (pomodoros) reinforce the week's hypothesis rather than introduce new material.

**Key insight for the Learner Planning Cascade:** Spaced Repetition supports **three planning horizons** (quarter / month / week) instead of starting each weekly plan from scratch. Without a monthly horizon, learners study a method once and do not consolidate it. A quarter gives learners three monthly waves of practice and helps them make the method automatic.

---

## 5. Curriculum Learning — sequencing the material

### How it works

Bengio et al. (2009) proposed training neural networks on data that progress from simple to complex, by analogy with how children learn. Key principles:

1. **Easy-first:** starting with familiar concepts reduces anxiety and gives learners a way to connect new concepts to what they know.
2. **Scaffolding:** hints and simplifications provide temporary support. Remove them as the learner gains mastery (Wood, Bruner & Ross, 1976).
3. **Prerequisite ordering:** dependencies between topics determine the order of instruction.
4. **Self-paced curriculum:** the learner sets the pace (Self-Directed Learning, Knowles, 1975).

### Evidence base

- Studying material in order of increasing difficulty improves retention: Kornell & Bjork's (2008) meta-analysis reports an effect size of +0.28 compared with random order.
- **Desirable Difficulties** (Bjork, 1994): deliberately making learning harder through interleaving or testing before instruction reduces short-term performance but improves long-term retention.
- **Worked examples → problem solving:** learners move gradually from worked examples to independent problem solving (Kalyuga et al., 2003, expertise reversal effect).

### Application to the LR program

- **Stages 1–5 as a curriculum:** the program develops a self-development rhythm, proficiency with IWE, and systems thinking in the order set by the dependencies in FORM.080. The M1–M4 labels identify learning tracks, not fields in the current RCS.
- **Worldview arc as scaffolding:** "I can change" → "I am a system" → "The world is a system." The navigator's narrative gradually removes support (role-prefixes.md).
- **Variant B of the weekly hypothesis:** daily tactics support the week's hypothesis through hints, review, and adjustments. They do not form a separate plan.

**Key insight for the Learner Planning Cascade:** Curriculum Learning explains **why the program horizon is fixed**. Reordering the stages at a learner's request breaks prerequisite ordering. The quarterly and monthly horizons adapt what learners study and how. The program fixes the sequence.

---

## 6. Key insights for the LR program

### How the state of the art informs the Learner Planning Cascade (PD.METHOD.025)

| Horizon | Algorithm | Insight |
|----------|----------|--------|
| **Program (fixed)** | Curriculum Learning | Keep the stages in prerequisite order |
| **Quarter** | IRT | Assess the learner's stage with at most five questions, no more than once a quarter |
| **Month** | Spaced Repetition | 1–3 topics × 3–4 weeks = one wave of practice to consolidate the method |
| **Week** | BKT + SR | The growth hypothesis is a weekly attempt guided by the Bayesian estimate of the bottleneck |
| **Day** | Curriculum (scaffolding) | Daily tactics support the week's hypothesis rather than form a separate plan |

### What does NOT apply directly

- **Pure BKT:** it requires binary correct or incorrect signals. For LR methods, use only an approximation based on separate `bh.*` time series and recent `cp.*` diagnostic assessments.
- **Anki-style flashcards for Self-Development Methods and systems thinking:** learners master methods through practice, not recall. Flashcards help with terminology, not skills.
- **Real-time CAT:** updating θ after every question creates a quantum-like effect in LR (HD #50). Frequent measurement distorts behavior. Use occasional baseline checks at Month Close instead.

### Variant B as a state-of-the-art solution

Variant B (weekly growth hypothesis → daily tactics) aligns with all four algorithms:

- BKT: signals accumulate over the week rather than triggering an immediate Bayesian update.
- IRT: daily estimates are too unstable because the standard error is high, but weekly estimates are sufficiently stable.
- SR: brief daily practice on the week's topic provides optimal spacing.
- CL: scaffolding the week's hypothesis creates desirable difficulty without overloading the learner.

---

## 7. Sources

| # | Source | Year | Method |
|---|---------|-----|-------|
| 1 | Corbett & Anderson, "Knowledge Tracing" | 1994 | BKT |
| 2 | Rasch, *Probabilistic Models for Intelligence Tests* | 1960 | IRT |
| 3 | Wozniak, SuperMemo SM-2 | 1987 | Spaced Repetition |
| 4 | Bengio et al., "Curriculum Learning" (ICML) | 2009 | Curriculum Learning |
| 5 | VanLehn, "The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems" | 2011 | BKT meta-analysis |
| 6 | Settles & Meeder, "A Trainable Spaced Repetition Model" (Duolingo/HLR) | 2016 | HLR |
| 7 | Heffernan & Heffernan, "The ASSISTments Ecosystem" | 2014 | Applied BKT |
| 8 | Bjork, "Memory and Metamemory Considerations" | 1994 | Desirable Difficulties |
| 9 | Ebbinghaus, *Über das Gedächtnis* | 1885 | Forgetting Curve |
| 10 | Open-spaced-repetition / FSRS algorithm | 2022 | FSRS |

