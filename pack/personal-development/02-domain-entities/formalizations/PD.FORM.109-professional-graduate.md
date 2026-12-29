---
created: 2026-05-18
domain: personal-development
epistemic_stage: forming
id: PD.FORM.109
name_en: Catalog of Master-Graduate Characteristics
related:
  refines:
  - PD.FORM.093
  related_distinctions:
  - D.031
  - D.118
  - D.160
  - D.162
  see_also:
  - PD.FORM.108
  - MIM.M.004
  - MIM.R.004
  - MIM.WP.002
  specializes:
  - U.Capability
  uses:
  - PD.FORM.087
  - PD.FORM.091
  - PD.FORM.096
  - PD.FORM.105
  - PD.FORM.106
  - PD.FORM.107
schema_version: 1
source: PD.FORM.093, PD.FORM.107
status: draft
subtype: formalization
summary: '"Catalog of Master-Graduate Characteristics for Work Development (RR) at
  the Master qualification degree (School of Systems Management, ShSM, degree 6).
  It describes eight observable characteristics of the Professional at graduation,
  with target baseline indices, data sources, and links to the masterpiece (MIM.WP.002)
  and residency (MIM.FMT.003). Graduation requires passing two gates: meeting the
  metric targets, including presenting a masterpiece, and successfully defending it.
  This catalog is the counterpart to PD.FORM.093 for the Professional role."'
type: domain-entity
valid_from: 2026-05-18
---

# Formalization: Catalog of Master-Graduate Characteristics

## 1. Purpose

**Problem:** The Work Development (RR) program awards the Master qualification (degree 6 on the School of Systems Management (ShSM) scale). For each graduation decision, the mentor must answer: “Is this person ready to graduate from RR as a Master?” Without explicit criteria, the answer is subjective.

**Solution:** A catalog of eight characteristics with target baselines and two graduation gates.

**Three functions of the catalog:**

1. **Graduation standard.** Each characteristic has a target baseline index for the Master qualification degree.
2. **Intervention routing for the Tailor.** When a characteristic falls below its target, the Tailor selects an intervention from the six RR guides.
3. **Measurement architecture.** The catalog identifies data sources: events, artifacts, and reviews.

**Distinction from FORM.093 for Personal Development (LR):**
- FORM.093 describes the Proactive Learner at the end of LR, ready to enter RR.
- FORM.109 describes the Master at the end of RR, ready to enter Research Development (IR) or continue developing in the Professional role.

---

## 2. Catalog principle

All eight characteristics are **externally observable** (Object ≠ Description, FPF A.7). Do not confuse them with levers: RCS in FORM.108 describes levers, while FORM.109 describes characteristics at graduation.

| Characteristic | Category | Target baseline for the Master qualification degree |
|---|---|---|
| 1. **Presents a masterpiece** | gate (binary) | yes |
| 2. **Applied mastery in the domain** | gate | ≥4 |
| 3. **Team uses engineering methods** | gate | ≥4 |
| 4. **Changes own work culture** | gate | ≥4 |
| 5. **Mentors beginners** | gate | ≥1 learner in the Intellectual role has passed their own defense |
| 6. **Systems thinking** | supporting | ≥4 |
| 7. **Operates at company scale** | supporting | ≥4 |
| 8. **Practices regularly** | supporting | ≥3 |

**Categories:**
- **gate (5 characteristics: 1–5)** — required for the Master qualification.
- **supporting (3 characteristics: 6–8)** — desirable. A shortfall calls for a support plan, not a refusal.

---

## 3. Characteristic cards

### 3.1. Presents a masterpiece (gate, binary)

**Definition.** The candidate presents an artifact of exceptional quality (MIM.WP.002) that demonstrates mastery on a real task. Completing a residency is not enough. The candidate **presents a specific artifact**, and a panel accepts it.

**What to observe:**
- The artifact exists and can be handed over or shown.
- The Methods Council of the Community of Engineer-Managers accepts the artifact after a panel review.
- The artifact is a **product** delivered to the supersystem, not just a work product (D.160).

**Data source:** The artifact registered under MIM.WP.002 and the record of the Methods Council review.

### 3.2. Applied mastery in the domain (gate, ≥4)

**Definition.** The candidate can produce work products in a specific domain at a predictable level of quality and pace.

| Idx | Observable indicator |
|---|---|
| 1 | Selects a domain but has not mastered its methods. |
| 2 | Applies methods to routine tasks with guidance. |
| 3 | Applies state-of-the-art (SoTA) methods to familiar tasks and has a draft pack with ≥10 concepts. |
| 4 | Has mastered SoTA methods, consistently completes ≥3 work products per month, and has a peer-reviewed pack. |
| 5 | Creates new methods in the domain and advances the state of the art. |

**Data source:** Work product completion rate (WP context), pack metrics (peer review status), and Git activity across projects.

### 3.3. Team uses engineering methods (gate, ≥4)

**Definition.** A team of up to 10 or more people uses engineering methods in its daily work. These include rational work practices, systems thinking, and a clear division of roles.

| Idx | Observable indicator |
|---|---|
| 1 | The team formally exists but does not use the methods. |
| 2 | The team uses 1–2 methods occasionally. |
| 3 | The team uses ≥3 methods regularly and has observable rituals. |
| 4 | The team follows an engineering process and shows measurable gains in productivity. |
| 5 | The team sets an example for others in the company, and its members mentor others. |

**Data source:** Interviews with team members and analysis of team artifacts, including plans, retrospectives, and rituals.

### 3.4. Changes own work culture (gate, ≥4)

**Definition.** The candidate's work culture shows a visible change from before the RR program.

| Idx | Observable indicator |
|---|---|
| 1 | Shows no visible change. |
| 2 | Has 1–2 new habits but does not sustain them consistently. |
| 3 | Maintains visible rituals and artifacts for ≥3 months. |
| 4 | Changes work culture systemically: rhythm, methods, artifacts, and mentoring. |
| 5 | Sustains the changes under stress and passes them on to others. |

**Data source:** Before-and-after documentation and testimony from people close to the candidate (D.163: culture is externally observable).

### 3.5. Mentors beginners (gate, binary)

**Definition.** At least one learner in the Intellectual role passes their own defense for the ShSM Specialist or Strategist qualification degree under the Master's mentorship.

**Data source:** Review records and the learners' defense records.

### 3.6. Systems thinking (supporting, ≥4)

**Definition.** The M4 lever (FORM.094) is at the skill level: the candidate applies systems analysis automatically.

### 3.7. Operates at company scale (supporting, ≥4)

**Definition.** The candidate can act across a company of about 100–1,000 people, not just within a team.

| Idx | Observable indicator |
|---|---|
| 1 | Acts only within their own team. |
| 2 | Occasionally initiates cross-team projects. |
| 3 | Regularly influences related teams. |
| 4 | Initiates company-wide organizational development projects. |
| 5 | Gains recognition across the company as an organizational development expert. |

**Data source:** A log of the projects the candidate initiates and the scale of each project.

### 3.8. Practices regularly (supporting, ≥3)

**Definition.** The graduate maintains a steady rhythm of work using the methods they master, even after earning the qualification. This reflects MIM.R.004: “If you do not practice, you are not a master.”

**Data source:** WakaTime or Activity Hub data for the 12 months after the defense, and evidence of consistent production of artifacts.

**Why the target is lower:** The baseline is ≥3, not ≥4. At the Master qualification degree, the team and its culture sustain regular practice. Individual regularity matters but does not block graduation.

---

## 4. Two graduation gates for RR (Master)

```
metric_gate_master = (
    masterpiece_present == True AND
    applied_mastery_idx >= 4 AND
    team_method_adoption_idx >= 4 AND
    culture_change_idx >= 4 AND
    intellectual_student_count >= 1 AND
    systems_thinking_idx >= 4 AND       # supporting but desirable
    company_scale_idx >= 4 AND          # supporting
    practice_regularity_idx >= 3         # supporting
)

formal_defense_gate = (
    residency_completed == True AND      # MIM.FMT.003
    methodological_council_decision == "approved"
)

master_ready = metric_gate_master AND formal_defense_gate
```

**Qualification validity:** Three years. The graduate renews the qualification through another review. If you do not practice, you are not a master (MIM.R.004).

---

## 5. Intervention routing for the Tailor

| Characteristic below target | Main intervention |
|---|---|
| Applied mastery | Study the domain's SoTA methods in more depth and get the pack peer-reviewed. |
| Team uses engineering methods | Use RR Guides 5 and 6 (Personality Engineering and Systems Management) and coach the team. |
| Work culture | Ground the methods in daily life (METHOD.034) and establish an epistemic rhythm. |
| Mentoring | Find a learner in the Intellectual role and hold regular reviews. |
| Systems thinking | Revisit Guide 2 (Systems Thinking) and the Intellectual RCS in FORM.108. |
| Company scale | Start cross-team projects and find an external mentor with company-wide experience. |
| Regular practice | Maintain the Hygiene Minimum of Development from LR and invest time on a regular schedule. |

---

## 6. Related formalizations

- [PD.FORM.093 LR Graduate Characteristics](PD.FORM.093-graduate-characteristics-catalog.md) — the model for this RR catalog
- [PD.FORM.105 ShSM Qualification Scale](PD.FORM.105-msh-qualifications.md) — the Master's place on the scale
- [PD.FORM.106 RR Stages](PD.FORM.106-worker-stages.md) — Master as the program's graduation qualification
- [PD.FORM.107 RR Normative Matrix](PD.FORM.107-worker-stage-matrix.md) — standards for five qualification degrees
- [PD.FORM.108 Intellectual RCS](PD.FORM.108-intellectual-rcs.md) — diagnostic slices
- [PD.ROLE.003 Professional](../roles/PD.ROLE.003-professional.md) — the graduate's role

### External references
- MIM.R.004 Master — a functional role
- MIM.WP.002 Masterpiece
- MIM.FMT.003 Residency
- MIM.M.004 Three-Axis Framework

---

## 7. Open questions

1. **Calibrating gate strictness.** Requiring all five gate characteristics and all three supporting characteristics gives an estimated pass rate of about 5% in a standard RR cycle. If this is too strict and most participants stall at the Practitioner qualification degree, lower the supporting thresholds to ≥2.

2. **Renewing the qualification every three years.** What does the renewal review measure? Does it cover all the same characteristics or only some of them? The renewal procedure needs its own formalization.

3. **Defining company scale** in characteristic 3.7. In small companies of 10–30 people, company scale and team scale are equivalent in headcount. Normalize the measure by organization size.

4. **Relating the masterpiece to its domain.** What counts as a masterpiece in cross-domain work such as organizational development? MIM.WP.002 gives a general definition but does not specify how it applies in particular domains.

