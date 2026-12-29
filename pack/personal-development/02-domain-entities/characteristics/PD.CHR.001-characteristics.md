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
Characteristic → Indicator → Value → Potential (PD.FORM.088 §2; clarified on 21 November 2026 following the pilot's decision of 20 November 2026, item 14. See below for the separate definition of state.)
     (CHR)        (Metric)   (Value)  (Potential)
```

## 2. Definitions (FPF A.7 Strict Distinction)

| Term | FPF type | Definition |
|--------|---------|-------------|
| **Characteristic** | U.Characteristic | A measurable property of the system (the creator) |
| **Indicator** | U.Measure | A specific metric for measuring a characteristic |
| **Value** | U.Value | The current value of an indicator |
| **State** | U.State | The system as it is at a given moment. Every indicator has a value at that moment. Those values describe the state but do not constitute it. This distinction was clarified on 21 November 2026 following the pilot's decision of 20 November 2026, item 14. The fourth element of the measurement model is potential (PD.FORM.088 §2). |

## 3. CSLC Standard (FPF A.18)

The **CSLC** standard describes each characteristic:

| Component | Description | Example |
|-----------|----------|--------|
| **C**haracteristic | Name of the characteristic | Agency |
| **S**cale | Type of measurement scale | ordinal |
| **L**evels | Levels on the scale | 1-5 |
| **C**oordinates | Scale anchors | "Reactive" → "Proactive" |

## 4. Groups of Characteristics

### 4.1. Core Cybercharacteristics

**6 key characteristics** for engineering a creator's development:

| ID | Characteristic | Description | Scale |
|----|----------------|----------|-------|
| CHR.K.001 | **Agency** | Ability to initiate action | ordinal 1-5 |
| CHR.K.002 | **Intellectual development** | Engineering cognition | ordinal 1-5 |
| CHR.K.003 | **Stress resilience** | Ability to return to a working state after an emotional disruption. The metric is recovery time (PD.CHR.002; clarified on 21 November 2026 following the pilot's decision of 20 November 2026, item 4). | ordinal 1-5 |
| CHR.K.004 | **Resourcefulness** | Ability to mobilize and reallocate time, money, and social capital for tasks. Access to these resources is resource availability (PD.CHR.008 §2; clarified on 21 November 2026 following the pilot's decision of 20 November 2026, item 11). | ordinal 1-5 |
| CHR.K.005 | **Technology integration** | Integration with the exobody, including the exocortex | ordinal 1-5 |
| CHR.K.006 | **Personal caliber** | The highest scale at which a system the person created already operates (PD.CHR.007) | ordinal 1-5 |

**More:** [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)

### 4.2. Physical Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.P.001 | Endurance | Ability to sustain physical exertion |
| CHR.P.002 | Physical strength | Muscular strength |
| CHR.P.003 | Flexibility | Joint mobility |
| CHR.P.004 | Coordination | Precision of movement |
| CHR.P.005 | Health and immunity | Overall health |

### 4.3. Cognitive Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.C.001 | Learning ability | How quickly a person learns something new |
| CHR.C.002 | Creativity | Ability to generate something new |
| CHR.C.003 | Rationality | Quality of decision-making |
| CHR.C.004 | Reflectiveness | Ability to examine one's own thinking and behavior |
| CHR.C.005 | Ontological awareness | Understanding one's model of the world |

### 4.4. Social Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.S.001 | Communication skills | Effectiveness in communication |
| CHR.S.002 | Teamwork | Ability to work in a team |
| CHR.S.003 | Leadership | Ability to lead others |
| CHR.S.004 | Empathy | Understanding of others |
| CHR.S.005 | Ethical conduct | Adherence to ethical standards |

### 4.5. Volitional Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.W.001 | Autonomy | Independence in decision-making |
| CHR.W.002 | Self-discipline | Ability to exercise self-control |
| CHR.W.003 | Persistence | Ability to keep pursuing goals |
| CHR.W.004 | Decisiveness | Ability to make decisions |
| CHR.W.005 | Composure | Ability to keep attention and work on the chosen focus and return to it after a distraction. This applies within a slot and across a day, week, month, quarter, or year (PD.FORM.145; clarified on 21 November 2026 following the pilot's decision of 17 November 2026). |

### 4.6. Aggregate Characteristics

| ID | Characteristic | Description | Scale |
|----|----------------|----------|-------|
| CHR.I.001 | Potential | Overall potential for development | ratio 0-100 |
| CHR.I.002 | Antifragility | Ability to grow stronger under stress | ordinal 1-5 |
| CHR.I.003 | Evolvability | Capacity for development | ordinal 1-5 |
| CHR.I.004 | Overall success | Aggregate measure of success | ratio 0-100 |

## 5. CharacteristicSpace (FPF A.19)

The creator's characteristic space is multidimensional:
- Each characteristic has its own axis.
- A point in this space describes the creator's state. The coordinates are the set of values described in §2.
- Development is the trajectory the point traces through the space.

## 6. Related Documents

- [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)
- [PD.STATE.001 States](../states/PD.STATE.001-states.md)

> 16 December 2026 — The definition of personal caliber changed to reflect what the person actually created, following the author's decision that day (PD.CHR.007).
> 17 December 2026 — The author confirmed the wording.

