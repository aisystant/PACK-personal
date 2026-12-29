---
created: 2026-02-07
epistemic_stage: evidence
fpf_patterns:
- A.17 CHR-NORM
- A.18 CSLC-KERNEL
- A.19 CharacteristicSpace
id: PD.CHR.001
migrated_from: ecosystem-development/A2.2.Architecture/2.2.4
status: active
summary: 'A system of measurable creator characteristics: cybercharacteristics, physical,
  cognitive, social, and volitional characteristics'
trust:
  F: 4
  G: domain
  R: 0.7
type: domain-entity
---

# Creator Characteristics

## 1. Concept

The formalization links four elements:

```
Characteristic → Metric → Value → Potential
     (CHR)       (Metric)  (Value)  (Potential)
```

The model follows PD.FORM.088 §2. The pilot made the decision on 20 November 2026 (item 14), and the model was clarified on 21 November 2026. The definition of state appears separately below.

## 2. Definitions (FPF A.7 Strict Distinction)

| Term | FPF Type | Definition |
|------|----------|------------|
| **Characteristic** | U.Characteristic | A measurable property of a system (the creator) |
| **Metric** | U.Measure | A specific measure for a characteristic |
| **Value** | U.Value | The current value of a metric |
| **State** | U.State | The system as it is at a given moment. The full set of metric values describes the state but is not the state itself. This distinction was clarified on 21 November 2026. Potential is the fourth element of the measurement model (PD.FORM.088 §2). |

## 3. CSLC Standard (FPF A.18)

Use the **CSLC** standard to describe each characteristic:

| Component | Description | Example |
|-----------|-------------|---------|
| **C**haracteristic | Name of the characteristic | Agency |
| **S**cale | Type of measurement scale | ordinal (ordered categories) |
| **L**evels | Levels on the scale | 1-5 |
| **C**oordinates | Scale anchors | "Reactive" → "Proactive" |

## 4. Characteristic Groups

### 4.1. Cybercharacteristics (Core)

**6 key characteristics** for engineering a creator's development:

| ID | Characteristic | Description | Scale |
|----|----------------|-------------|-------|
| CHR.K.001 | **Agency** | Ability to initiate action | ordinal 1-5 |
| CHR.K.002 | **Intellectual Development** | Engineering of cognition | ordinal 1-5 |
| CHR.K.003 | **Stress Resilience** | Ability to return to a working state after an emotional disruption. The metric is recovery time (PD.CHR.002; clarified on 21 November 2026). | ordinal 1-5 |
| CHR.K.004 | **Resourcefulness** | Ability to mobilize and reallocate time, money, and social capital to meet task needs. Resource access is distinct from this ability (PD.CHR.008 §2; clarified on 21 November 2026). | ordinal 1-5 |
| CHR.K.005 | **Technology Integration** | Integration with the exobody, including the exocortex | ordinal 1-5 |
| CHR.K.006 | **Personal Caliber** | The largest scale at which a system the person created already operates (PD.CHR.007) | ordinal 1-5 |

**More details:** [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)

### 4.2. Physical Characteristics

| ID | Characteristic | Description |
|----|----------------|-------------|
| CHR.P.001 | Endurance | Ability to withstand physical exertion |
| CHR.P.002 | Physical Strength | Muscle strength |
| CHR.P.003 | Flexibility | Joint mobility |
| CHR.P.004 | Coordination | Precision of movement |
| CHR.P.005 | Health and Immunity | Overall health |

### 4.3. Cognitive Characteristics

| ID | Characteristic | Description |
|----|----------------|-------------|
| CHR.C.001 | Learning Ability | Speed of learning new things |
| CHR.C.002 | Creativity | Ability to produce something new |
| CHR.C.003 | Rationality | Quality of decision-making |
| CHR.C.004 | Reflectiveness | Ability to examine one's own thinking and actions |
| CHR.C.005 | Ontological Understanding | Understanding of how the world is organized |

### 4.4. Social Characteristics

| ID | Characteristic | Description |
|----|----------------|-------------|
| CHR.S.001 | Communication Ability | Effectiveness in communication |
| CHR.S.002 | Teamwork | Ability to work in a team |
| CHR.S.003 | Leadership | Ability to lead others |
| CHR.S.004 | Empathy | Understanding of others |
| CHR.S.005 | Ethical Conduct | Adherence to ethical standards |

### 4.5. Volitional Characteristics

| ID | Characteristic | Description |
|----|----------------|-------------|
| CHR.W.001 | Autonomy | Independence in making decisions |
| CHR.W.002 | Self-Discipline | Ability to exercise self-control |
| CHR.W.003 | Persistence | Perseverance in pursuing goals |
| CHR.W.004 | Decisiveness | Ability to make decisions |
| CHR.W.005 | Composure | Ability to keep attention and work on the chosen focus and return to it after a distraction, within a slot and across a day, week, month, quarter, or year (PD.FORM.145; clarified on 21 November 2026) |

### 4.6. Integral Characteristics

| ID | Characteristic | Description | Scale |
|----|----------------|-------------|-------|
| CHR.I.001 | Potential | Overall capacity for development | ratio 0-100 |
| CHR.I.002 | Antifragility | Ability to grow stronger under stress | ordinal 1-5 |
| CHR.I.003 | Evolvability | Ability to develop | ordinal 1-5 |
| CHR.I.004 | Integral Success | Overall measure of success | ratio 0-100 |

## 5. CharacteristicSpace (FPF A.19)

The creator's characteristic space has multiple dimensions:
- Each characteristic has its own axis.
- A point in this space describes the creator's state. Its coordinates are the values that describe the state (see §2).
- Development is the path the point traces over time.

## 6. Related Documents

- [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)
- [PD.STATE.001 States](../states/PD.STATE.001-states.md)

> 16 December 2026 — The author decided to define personal caliber by what the person has actually created (PD.CHR.007). The revised wording awaited the author's confirmation.
> 17 December 2026 — The author confirmed the revised wording.

