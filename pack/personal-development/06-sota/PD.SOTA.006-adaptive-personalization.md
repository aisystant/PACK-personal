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
  Knowledge Tracing) outperforms classical BKT in randomized controlled trials; or
  a meta-analysis changes the optimal spacing for reviewing text-based methods (the
  current standard is SuperMemo SM-2/SM-18).
status: current
summary: Four key algorithms for Adaptive Personalization (BKT, IRT, Spaced Repetition,
  and Curriculum Learning) and their application to the Personal Development Program
  (LR). The overview shows how state-of-the-art methods inform the Learner Planning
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

This overview maps state-of-the-art methods for Adaptive Personalization **to their uses in the Personal Development Program (LR)**. It is not a literature review. For each method, it explains how the method works, what evidence supports it, and how it informs the Learner Planning Cascade (PD.METHOD.025).

---

## 2. BKT — Bayesian Knowledge Tracing

### How it works

Corbett & Anderson (1994) propose a probabilistic model of skill mastery. It has four parameters:

| Parameter | Notation | Typical value |
|-----------|----------|---------------|
| Initial probability of mastery | P(L₀) | 0.0 – 0.3 |
| Probability of guessing (the learner gives the correct answer without mastering the skill) | P(G) | 0.05 – 0.3 |
| Probability of an error despite mastery | P(S) | 0.05 – 0.2 |
| Probability of mastering the skill after one practice attempt | P(T) | 0.2 – 0.5 |

After each practice attempt, the model updates P(L) using Bayes' theorem. The model treats the skill as mastered when P(L) ≥ 0.95. This mastery threshold is configurable.

### Evidence base

- **ASSISTments (2004–2023):** 2.7 million learners; about 20% less time to mastery than with uniform practice (Heffernan & Heffernan, 2014).
- **Intelligent Tutoring Systems:** VanLehn's (2011) meta-analysis reports an effect size of +0.76 SD for ITS with BKT compared with conventional classroom instruction.
- **Constraint:** BKT assumes that skills are independent. The rhythm of self-development, work with IWE, and Systems Thinking correlate strongly, so standard BKT does not apply directly.

### Application to the Personal Development Program

The program does not use standard BKT because its methods do not reduce to correct or incorrect answers. The principle of **cumulative posterior updating** still applies:

- The Certifier accumulates evidence for 7 behavioral characteristics (`bh.*`), while the Diagnostician independently assesses potential across 13 diagnostic slices (`cp.*`). These are analogous to two distinct classes of attempts.
- An event updates only the permitted `bh.*` aggregates. An artifact can provide evidence for a conversation with the Diagnostician, but it does not write directly to `cp.*`.
- The mastery criterion uses two gates for progression to the next stage: `bh → cp`. Stage 5 adds the checks in FORM.093.

**Key insight for the Learner Planning Cascade:** BKT gives a reason **not to regenerate the plan every day**. A Bayesian estimate needs several signals to become reliable. Daily adjustments put the weekly hypothesis into practice rather than re-estimating the model.

---

## 3. IRT — Item Response Theory

### How it works

This psychometric theory (Rasch, 1960; Birnbaum, 1968) models the probability of a correct answer based on the relationship between item difficulty and learner ability.

Three-parameter logistic model (3PL):

```
P(correct answer) = c + (1-c) / (1 + exp(-a(θ - b)))
```

- θ = learner ability
- b = item difficulty
- a = item discrimination (how clearly the item distinguishes ability levels)
- c = probability of guessing

### Evidence base

- IRT underpins most adaptive tests. The SAT, GRE, and GMAT have used it since the 1990s.
- CAT (Computerized Adaptive Testing) can assess ability with one-half to one-third as many questions while maintaining accuracy (Wainer, 2000).
- Russia's Unified State Exam uses elements of IRT for score scaling.

### Application to the Personal Development Program

IRT informs the diagnostic algorithm (FORM.089 §6.1):

- **The Diagnostician's anchor questions** (Phase 1) are analogous to highly discriminating items (a >> 1). They quickly distinguish stages 2, 3, and 4 without an exhaustive assessment.
- **Follow-up questions** (Phase 2) locate the learner within the key bottleneck slice of `cp.*` (θ ≈ b for the target rubric).
- **≤5 questions** follows the IRT principle behind CAT: well-chosen items suffice to estimate θ with SE < 0.3.

**Key insight for the Learner Planning Cascade:** IRT supports assessing the stage **once a quarter** rather than weekly. Five targeted questions give a stable estimate of θ. Frequent reassessment does not improve precision once the standard error plateaus, but it can produce a quantum-like effect (HD #50, DP.SOTA.020): observation changes the state.

---

## 4. Spaced Repetition

### How it works

The spacing effect means that learners retain material better when they review it at increasing intervals (Ebbinghaus, 1885; Bahrick et al., 1993).

Algorithms:

| Algorithm | Year | Key rule | Evidence base |
|-----------|------|----------|---------------|
| **SuperMemo SM-2** | 1987 | A correct answer multiplies the interval by EF (2.5 by default) | >1,000 users, Wozniak 1990 |
| **SM-18** | 2020 | A neural network optimizes EF for each user | No publication; Anki uses SM-2 (90 million+ users) |
| **FSRS** | 2022 | Free Spaced Repetition Scheduler, an open scheduler with 4 parameters (stability, difficulty, retrievability, forgetting index) | Validation on 20,000+ Anki users, with lower RMSE than SM-2 |
| **HLR (Half-Life Regression)** | 2016 | Duolingo estimates half-life from answer history | Settles & Meeder, NAACL 2016 |

**Forgetting curve:** Without review, learners forget about 40% after one day, 65% after one week, and 80% after one month (Ebbinghaus, normalized estimates).

### Application to the Personal Development Program

The program does not teach methods with flashcards, but it uses the principle of revisiting them at intervals:

- **Monthly topic cycle** (cascade: month → 1–3 topics): one exposure to a method does not make it automatic (HD “Automaticity ≠ Attention”). The learner revisits the topic after 3–4 weeks in a new context.
- **Weekly growth hypothesis:** The learner practices a method at increasing levels of difficulty. As with EF, difficulty increases if the previous week goes well.
- **Daily tactical homework:** Short practice sessions (Pomodoros) reinforce the weekly hypothesis rather than introduce new material.

**Key insight for the Learner Planning Cascade:** Spaced Repetition supports **three levels** (quarter / month / week) rather than starting with a weekly plan. Without a monthly horizon, the learner studies the method once and does not consolidate it. A quarter provides three monthly rounds of practice, helping the learner use the method automatically and reliably.

---

## 5. Curriculum Learning — sequencing material

### How it works

Bengio et al. (2009) propose training neural networks on examples that progress from simple to complex, drawing an analogy with how children learn. Key principles:

1. **Easy-first:** Starting with familiar concepts reduces anxiety and gives learners a basis for connecting new ideas.
2. **Scaffolding:** As learners gain mastery, they need fewer hints and simplifications (Wood, Bruner & Ross, 1976).
3. **Prerequisite ordering:** Dependencies between topics determine the order in which learners study them.
4. **Self-paced curriculum:** Learners set their own pace (Self-Directed Learning, Knowles, 1975).

### Evidence base

- Studying material in order of increasing difficulty improves retention. Kornell & Bjork's (2008) meta-analysis reports an effect size of +0.28 compared with a random order.
- **Desirable Difficulties** (Bjork, 1994): Deliberate challenges such as interleaving and testing before instruction lower short-term performance but improve long-term retention.
- **Worked examples → problem solving:** Learners gradually move from studying examples to solving problems on their own (Kalyuga et al., 2003, expertise reversal effect).

### Application to the Personal Development Program

- **Stages 1–5 as a curriculum:** The program develops the learner's rhythm of self-development, work with IWE, and Systems Thinking according to the dependencies in FORM.080. The M1–M4 labels remain learning tracks, not fields in the current RCS.
- **Worldview arc as scaffolding:** “I can change” → “I am a system” → “The world is a system.” The Navigator gradually removes support as the narrative progresses (role-prefixes.md).
- **Variant B of the weekly hypothesis:** Daily tactics provide scaffolding for the weekly hypothesis through hints, Case Review, and adjustments. They do not form a separate plan.

**Key insight for the Learner Planning Cascade:** Curriculum Learning supports a **fixed program horizon**. Reordering stages at the learner's request would break prerequisite ordering. The quarterly and monthly horizons adapt what the learner studies and how. The program horizon fixes the order of the stages.

---

## 6. Key insights for the Personal Development Program

### How state-of-the-art methods inform the Learner Planning Cascade (PD.METHOD.025)

| Horizon | Algorithm | Insight |
|---------|-----------|---------|
| **Program (fixed)** | Curriculum Learning | Preserve the prerequisite order of the stages |
| **Quarter** | IRT | Assess the learner's stage with ≤5 questions, no more than once a quarter |
| **Month** | Spaced Repetition | Cover 1–3 topics over 3–4 weeks in one round of practice to consolidate the method |
| **Week** | BKT + SR | Use the growth hypothesis as a week-long attempt based on a Bayesian estimate of the bottleneck |
| **Day** | Curriculum (scaffolding) | Use daily tactics to support the weekly hypothesis, not as a separate plan |

### What does NOT apply directly

- **Standard BKT:** It requires binary correct/incorrect signals. The program can only approximate it using separate `bh.*` time series and up-to-date `cp.*` diagnostic assessments.
- **Anki-style flashcards for self-development methods and Systems Thinking:** Learners master methods through practice, not recall. Flashcards suit terminology, not skills.
- **Real-time CAT:** CAT updates θ after every question. In the program, this creates a quantum-like effect (HD #50): frequent measurements distort behavior. Use infrequent baseline checks at Month Close instead.

### Variant B as a state-of-the-art solution

Variant B (weekly growth hypothesis → daily tactics) aligns with all four algorithms:

- BKT: Signals accumulate over the week. The Bayesian update waits for several signals.
- IRT: A daily estimate is too unstable (high SE), while a weekly estimate is sufficient.
- SR: Brief daily practice on the weekly topic provides optimal spacing.
- CL: Scaffolding for the weekly hypothesis creates desirable difficulty without overload.

---

## 7. Sources

| # | Source | Year | Method |
|---|--------|------|--------|
| 1 | Corbett & Anderson, “Knowledge Tracing” | 1994 | BKT |
| 2 | Rasch, “Probabilistic Models for Intelligence Tests” | 1960 | IRT |
| 3 | Wozniak, SuperMemo SM-2 | 1987 | Spaced Repetition |
| 4 | Bengio et al., “Curriculum Learning” (ICML) | 2009 | Curriculum Learning |
| 5 | VanLehn, “The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems” | 2011 | BKT meta-analysis |
| 6 | Settles & Meeder, “A Trainable Spaced Repetition Model” (Duolingo/HLR) | 2016 | HLR |
| 7 | Heffernan & Heffernan, “The ASSISTments Ecosystem” | 2014 | Applied BKT |
| 8 | Bjork, “Memory and Metamemory Considerations” | 1994 | Desirable Difficulties |
| 9 | Ebbinghaus, “Über das Gedächtnis” | 1885 | Forgetting Curve |
| 10 | Open-spaced-repetition / FSRS algorithm | 2022 | FSRS |

