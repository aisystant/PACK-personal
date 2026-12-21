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
summary: 'A system of measurable Creator Characteristics: cybercharacteristics and
  physical, cognitive, social, and volitional characteristics'
trust:
  F: 4
  G: domain
  R: 0.7
type: domain-entity
---

# Creator Characteristics

## 1. Concept

The formalization links the elements as follows:

```
Characteristic → Metric → Value → Potential
     (CHR)       (Metric)  (Value)  (Potential)
```

The model follows PD.FORM.088 §2. The pilot made the decision on 20 November 2026 (item 14), and the model was clarified on 21 November 2026. The next section defines State separately.

## 2. Definitions (FPF A.7 Strict Distinction)

| Term | FPF type | Definition |
|--------|---------|-------------|
| **Characteristic** | U.Characteristic | A measurable property of a System (the Creator) |
| **Metric** | U.Measure | A specific measure of a Characteristic |
| **Value** | U.Value | The current Value of a Metric |
| **State** | U.State | The System as it is at a given moment. It has a Value for every Metric. The set of Values describes the State but is not the State itself. This distinction was clarified on 21 November 2026 following the pilot's decision of 20 November 2026 (item 14). Potential is the fourth element of the measurement model (PD.FORM.088 §2). |

## 3. CSLC Standard (FPF A.18)

Use the **CSLC** standard to describe each Characteristic:

| Component | Description | Example |
|-----------|----------|--------|
| **C**haracteristic | Characteristic name | Agency |
| **S**cale | Type of measurement scale | ordinal |
| **L**evels | Levels or gradations | 1-5 |
| **C**oordinates | Scale anchors | "Reactive" → "Proactive" |

## 4. Characteristic Groups

### 4.1. Cybercharacteristics (Core)

**6 key characteristics** for engineering development:

| ID | Characteristic | Description | Scale |
|----|----------------|----------|-------|
| CHR.K.001 | **Agency** | Ability to initiate action | ordinal 1-5 |
| CHR.K.002 | **Intellectual Development** | Engineering of cognition | ordinal 1-5 |
| CHR.K.003 | **Stress Resilience** | Return to a working state after an emotional disruption. The Metric is recovery time (PD.CHR.002). The definition was clarified on 21 November 2026 following the pilot's decision of 20 November 2026 (item 4). | ordinal 1-5 |
| CHR.K.004 | **Resourcefulness** | Ability to mobilize and reallocate time, money, and social capital for tasks. Access to those resources is Resource Availability (PD.CHR.008 §2). The definition was clarified on 21 November 2026 following the pilot's decision of 20 November 2026 (item 11). | ordinal 1-5 |
| CHR.K.005 | **Technology Integration** | Integration with the Exobody, including the Exocortex | ordinal 1-5 |
| CHR.K.006 | **Personal Caliber** | The largest scale at which a System the person has created already operates (PD.CHR.007) | ordinal 1-5 |

**More details:** [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)

### 4.2. Physical Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.P.001 | Endurance | Ability to sustain physical exertion |
| CHR.P.002 | Physical Strength | Muscular Strength |
| CHR.P.003 | Physical Flexibility | Joint mobility |
| CHR.P.004 | Coordination | Precision of movement |
| CHR.P.005 | Health and Immunity | Overall health |

### 4.3. Cognitive Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.C.001 | Learning Ability | How quickly a person learns something new |
| CHR.C.002 | Creativity | Ability to generate something new |
| CHR.C.003 | Rationality | Quality of decision-making |
| CHR.C.004 | Reflectiveness | Ability to examine one's own thoughts and actions |
| CHR.C.005 | Ontological Awareness | Understanding of how the world is organized |

### 4.4. Social Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.S.001 | Communication Ability | Effectiveness of communication |
| CHR.S.002 | Teamwork | Ability to work in a team |
| CHR.S.003 | Leadership | Ability to lead others |
| CHR.S.004 | Empathy | Understanding of others |
| CHR.S.005 | Ethical Conduct | Adherence to ethical standards |

### 4.5. Volitional Characteristics

| ID | Characteristic | Description |
|----|----------------|----------|
| CHR.W.001 | Autonomy | Independence in decision-making |
| CHR.W.002 | Self-Discipline | Ability to exercise self-control |
| CHR.W.003 | Persistence | Ability to keep pursuing goals |
| CHR.W.004 | Decisiveness | Ability to make decisions |
| CHR.W.005 | Focus Stability | Ability to keep attention and work on the chosen focus and return both to it after a distraction. This applies within a slot and across a day, week, month, quarter, or year (PD.FORM.145). The definition was clarified on 21 November 2026 following the pilot's decision of 17 November 2026. |

### 4.6. Overall Characteristics

| ID | Characteristic | Description | Scale |
|----|----------------|----------|-------|
| CHR.I.001 | Potential | Overall capacity for development | ratio 0-100 |
| CHR.I.002 | Antifragility | Ability to grow stronger under stress | ordinal 1-5 |
| CHR.I.003 | Evolvability | Ability to develop | ordinal 1-5 |
| CHR.I.004 | Overall Success | Overall Metric of success | ratio 0-100 |

## 5. CharacteristicSpace (FPF A.19)

The Creator's CharacteristicSpace has multiple dimensions:
- Each Characteristic has its own axis.
- A point in this space describes the Creator's State. Its coordinates are the set of Values that describe the State (see §2).
- Development is the Trajectory the point follows through the space.

## 6. Related Documents

- [PD.FORM.062 Six Cybercharacteristics](../formalizations/PD.FORM.062-six-cybercharacteristics.md)
- [PD.STATE.001 States](../states/PD.STATE.001-states.md)

> 16 December 2026 — The author decided to define Personal Caliber by what the person has actually created (PD.CHR.007). The agent drafted the wording, which awaited the author's confirmation.
> 17 December 2026 — The author confirmed the wording, and the "agent-drafted" notes were removed.

