# Threat Hunting Program Maturity Model

> **A diagnostic framework for assessing, building, and scaling threat hunting programs across seven interdependent dimensions.**

**Authors:** Andrew Sharpe & Brittany Sattler
**Version:** 1.0

## Overview

The Threat Hunting Program Maturity Model is a practitioner-built framework for assessing
the maturity of a threat hunting program. Its core thesis is that maturity is not a single scale —
it is the combination of data, tooling, analytics, operations, people, strategy, and outcomes
working together across four program areas. Maturity emerges from the *interaction* of these
dimensions, not from any single capability in isolation.

The model functions as a **diagnostic tool, not just a benchmark**: it shows not only where a program
stands, but what specifically is limiting it and where investment will have the greatest impact.
Each dimension is scored independently from evidence, checked for missing prerequisites, and
validated against the dimensions it depends on. Higher maturity is useful where it addresses a
justified need — reaching Level 5 in every dimension is not the objective.

The model ships as three companion pieces:

- **Framework (PDF)** — the reference: model architecture, the seven dimensions, the full
  scoring methodology, capability mapping, and stage-by-stage progression and investment guidance.
- **Assessment Workbook (PDF)** — print-and-fill: scoring rules, the 63-question
  questionnaire, the eight assessment steps (Steps 0–7), and the gap analysis template.
- **Calculator** — applies the scoring rules to your questionnaire answers to produce the
  profile, flags, interdependency warnings, and summary scores.

## The Problem

- Organizations invest in threat hunting but lack a structured way to measure program maturity,
  identify capability gaps, and prioritize improvements.
- The **Hunting Maturity Model** (Bianco, 2015; extended by Sqrrl, 2016) gave the field its first
  maturity benchmark — a five-level progression (HM0–HM4) based on data, tools, and analyst skill.
  A decade later, the question has shifted: mature teams no longer need to know *what level they
  are at*; they need to know **what is holding them back and where to invest next**.
- An organization at "HM2" might be stuck because of data access, analyst skill gaps, missing
  tooling, absent strategic alignment, or weak governance. Those are different problems with
  different fixes, and a single maturity level cannot tell them apart.
- **PEAK** and **TaHiTI** define sound hunt methodology, but a team can follow a good methodology
  and still stall for program-level reasons those frameworks do not set out to assess.
- **MITRE ATT&CK®** is an adversary behavior taxonomy and coverage framework, not a maturity model.
- Programs improve in one area and plateau; without an explicit model of how capabilities depend
  on each other, the root cause stays invisible and investment justification becomes guesswork.

This model does not replace these frameworks — it builds on them. HMM is extended into independently
assessable dimensions, ATT&CK provides the alignment framework for Detection & Analytics, and
PEAK / TaHiTI inform the hunt lifecycle structure of Operations & Process.

## The Seven Dimensions

Dimensions are grouped into four program areas: **ENABLE** (capabilities that make hunting
possible), **EXECUTE** (how hunts are actually conducted), **SUSTAIN** (what keeps the program
running over time), and **MEASURE** (whether the program produces value).

| Category | Dimension | Measures | Key Question |
|----------|-----------|----------|--------------|
| ENABLE | Visibility & Data | Telemetry coverage, quality, normalization, enrichment, retention, query performance | *Can hunters access the data they need to find adversaries?* |
| ENABLE | Tooling & Automation | Workflow tooling, enrichment automation, query management, system integration | *Is hunting infrastructure operationalized and scalable?* |
| EXECUTE | Detection & Analytics | Analytic development, MITRE ATT&CK® alignment, testing, validation, detection content | *Are analytics behavioral, tested, and aligned to threats?* |
| EXECUTE | Operations & Process | Hunt lifecycle, SOPs, scheduling, backlog and knowledge management, quality assurance | *Are hunts repeatable, documented, and continuously improving?* |
| SUSTAIN | People & Capability | Skills, roles, training, mentorship, career progression, community engagement | *Do hunters have the expertise and support they need?* |
| SUSTAIN | Strategy & Governance | Risk orientation, stakeholder management, executive sponsorship, cross-program governance | *Is hunting aligned with risk and integrated across security?* |
| MEASURE | Outcomes & Impact | Metrics, outcome tracking, detection improvement, feedback loops, ROI | *Does hunting produce measurable security improvements?* |

## Maturity Levels

Every question and every dimension is scored on the same 1–5 scale.

| Level | Name | Description |
|-------|------|-------------|
| 1 | Ad Hoc | Required capability is largely missing or unreliable; work is blocked, unsupported, or dependent on improvisation. |
| 2 | Emerging | Useful capability exists, with recurring inconsistencies, material gaps, or person-dependent workarounds. |
| 3 | Defined | Capability meets justified requirements through repeatable, competent practice. |
| 4 | Managed | Continuing performance is checked against explicit expectations and deviations are corrected. |
| 5 | Optimized | Evidence and changing conditions drive validated adaptation. |

Score what can be **demonstrated with evidence today**, not what is planned. When between two
levels, choose the **lower**.

## Scoring

The model produces **three output types**, each for a different purpose:

1. **Profile View** *(primary output)* — the 1–5 score for each of the seven dimensions, best shown
   as a radar chart or a table grouped by category. It reveals the imbalances that matter for
   planning, and it is the authoritative view.
2. **Composite Score** — the unweighted mean of the seven dimension scores, rounded to one decimal
   place, for high-level communication and year-over-year trends. Always present it alongside the
   profile, never on its own.
3. **Weighted Score** — `Σ (Dimension Score × Dimension Weight)` using a weighting profile matched
   to the program's stage.

**Dimension scoring.** Each dimension has 9 questions. The **Base Score** is the **lower median**
of the non-N/A question scores: conservative (an even split resolves to the lower level),
monotonic (improving an answer can never lower the score), and not pulled around by isolated
outliers.

**Foundational Ceiling.** Each dimension has 1–2 **foundational questions** (for example, VD1
Telemetry Coverage, PC2 Protected Hunting Capacity, SG2 Program Mandate & Scope). A dimension
cannot score more than one level above its lowest foundational question:
`Final Dimension Score = min(Base Score, lowest foundational + 1)`. This is the **only** rule that
changes a score.

**Diagnostic flags** are advisory — they tell you how far to trust a score and where to look:

- **Low / high outliers** — individual questions scored 2+ levels below or above the Base Score.
  Low outliers are the most actionable finding in a dimension.
- **Split dimension** — scores are polarized into strong and weak areas rather than one operating level.
- **Low-Confidence / Not Scorable** — 3–4 N/A answers flag a dimension as Low-Confidence; 5+ make it
  Not Scorable, and the composite, weighted score, and Operating Stage are withheld.
- **Interdependency warnings** — a dimension outscores a dimension it depends on (see below).

**Weighting profiles** match the program's stage:

| Dimension | Foundational | Operational | Strategic |
|-----------|-------------:|------------:|----------:|
| Visibility & Data | 0.25 | 0.15 | 0.10 |
| Tooling & Automation | 0.05 | 0.15 | 0.10 |
| Detection & Analytics | 0.10 | 0.20 | 0.20 |
| Operations & Process | 0.10 | 0.20 | 0.10 |
| People & Capability | 0.30 | 0.10 | 0.10 |
| Strategy & Governance | 0.10 | 0.10 | 0.15 |
| Outcomes & Impact | 0.10 | 0.10 | 0.25 |

- **Foundational** — building a new program or a major rebuild (Stage 1: Early).
- **Operational** — an established program focused on consistent execution (Stages 2–3: Mid and Advanced).
- **Strategic** — a mature program that needs to prove value (Stages 3–4: Advanced and Elite).

Custom weights are allowed: each dimension weight must be between **0.05 and 0.40**, all seven
must sum to 1.00, and the rationale must be documented.

## Dimension Interdependencies

The model defines **11 interdependency constraints**: directed relationships in which a dimension should
not outpace a dimension it depends on. A broken constraint produces an **advisory warning**. It
does not change any score, but it signals that the higher score may not be sustainable or fully
realized, and it points to the default next investment.

| # | Dependency | Constraint |
|---|-----------|-----------|
| C1 | Visibility & Data → Detection & Analytics | Detection & Analytics ≤ Visibility & Data + 1 |
| C2 | Visibility & Data → Outcomes & Impact | Outcomes & Impact ≤ Visibility & Data + 2 |
| C3 | People & Capability → Operations & Process | Operations & Process ≤ People & Capability + 1 |
| C4 | People & Capability → Detection & Analytics | Detection & Analytics ≤ People & Capability + 1 |
| C5 | Tooling & Automation → Operations & Process | Operations & Process ≤ Tooling & Automation + 2 |
| C6 | Detection & Analytics → Outcomes & Impact | Outcomes & Impact ≤ Detection & Analytics + 1 |
| C7 | Tooling & Automation → Detection & Analytics | Detection & Analytics ≤ Tooling & Automation + 2 |
| C8 | Outcomes & Impact → Operations & Process | If Operations & Process ≥ 4, then Outcomes & Impact ≥ 2 |
| C9 | Strategy & Governance → Operations & Process | Operations & Process ≤ Strategy & Governance + 2 |
| C10 | Strategy & Governance → People & Capability | People & Capability ≤ Strategy & Governance + 2 |
| C11 | Visibility & Data → Tooling & Automation | Tooling & Automation ≤ Visibility & Data + 2 |

*Example:* Visibility & Data = 1 and Detection & Analytics = 4 triggers C1. The Detection &
Analytics score stays at 4, but the warning makes clear that Visibility & Data investment is needed
for that score to reflect real, sustainable capability.

## How to Use

### Assessment

- Assemble **2–3 assessors** with direct knowledge of hunting operations (a single assessor is
  supported); plan on roughly **100–140 minutes**, or about 70–95 minutes for a single assessor.
- Work through the eight steps in the Workbook: organizational context (Step 0), score the 63
  questions independently and reconcile (Step 1), dimension scores (Step 2), foundational ceiling
  and outliers (Step 3), maturity profile and interdependency check (Step 4), composite (Step 5),
  weighted score (Step 6), and summary and next steps (Step 7).
- Mark a question **N/A** only when it is genuinely inapplicable. A capability that should exist
  but does not is **Level 1**. Foundational questions can never be N/A.
- When assessors cannot agree, use the **lower** score.
- Use a fresh copy of the Workbook for each assessment and keep completed copies so profiles can
  be compared over time.

### Program Building

- Read the profile's **shape** first: *Balanced* (all dimensions within 1 level), *Spiky*
  (2+ level differences), or *Bottlenecked* (one dimension well below the rest).
- When several interdependency warnings point to the same root dimension (often Visibility & Data
  or People & Capability), treat it as a likely foundational bottleneck and invest there first,
  unless a documented, exposure-driven exception applies.
- Turn low outliers and foundational caps into specific, evidence-backed actions using the
  **Gap Analysis Template**.
- Follow the **stage roadmaps** in the Framework: Early (*Build Base*), Mid (*Achieve Consistency*),
  Advanced (*Scale & Integrate*), and Elite (*Optimize & Lead*). Each has target profiles,
  an investment sequence, milestones, and typical durations.
- The roadmap you work next is set by the stage target minimums, not by the composite. A high
  composite can coexist with an early-stage roadmap when prerequisite dimensions lag.

### Communication

- Use the **Profile View** for hunting teams and program managers — it makes imbalances and
  priorities visible at a glance.
- Use the **Composite Score** for executive briefings and trend reporting, always with the profile
  or a caveat that it masks dimensional detail.
- Use the **Weighted Score** for strategic planning and investment decisions, and document the
  profile or custom weights chosen.
- Tie each warning or gap to a concrete resource or process request rather than presenting level
  numbers on their own.
- Treat cross-organization comparisons of composite scores as approximate and directional only;
  scoring rigor and organizational context vary.

## Who This Is For

| Role | Primary Use |
|------|-------------|
| Hunting Team Lead / Manager | Diagnose what is limiting the program and build a sequenced improvement roadmap. |
| Security Leadership (SOC Director / CISO) | Evaluate program maturity, set investment priorities, and track progress over time. |
| Detection Engineer | See which supporting dimensions limit analytic quality and the hunt-to-detection pipeline. |
| Security Architect | Align telemetry, platform, and infrastructure investments to hunting dependencies. |
| Consultants / MDR Providers | Assess client or delivered hunting capability, including outsourced and hybrid delivery models. |

## Scope

This model measures the maturity of a **threat hunting program**. It does not measure detection
engineering, SOC operations, or incident response; use complementary frameworks such as SOC-CMM,
the Detection Engineering Maturity Matrix, and MaGMa UCF for those functions. The model is
tool-agnostic, and it produces **advisory diagnostics, not a certification**.

This framework provides a structured diagnostic, but results depend on each organization's
environment, telemetry, operating model, and assessment scope.

## Document Structure

| Document | Chapter | Content |
|----------|---------|---------|
| Framework | Introduction | The problem, core thesis, positioning against existing frameworks, and hunting in context. |
| Framework | Model Architecture | Four categories, seven dimensions, maturity levels, interdependencies, and design principles. |
| Framework | Dimension Chapters (×7) | One chapter per dimension with level definitions and evidence criteria. |
| Framework | Scoring Methodology | Profile, composite, and weighted scores; dimension scoring; validation rules and their rationale. |
| Framework | Capability Mapping | How dimension scores map to hunting capabilities and readiness. |
| Framework | Progression and Investment | Stage roadmaps, target profiles, investment sequences, and milestones. |
| Framework | References | Primary influences, adjacent frameworks, and maturity model theory. |
| Workbook | How to Use This Workbook | Who should assess, what to have on hand, and how to score honestly. |
| Workbook | Scoring Rules | The practical rules for turning answers into scores, flags, and warnings. |
| Workbook | Assessment Questionnaire | 63 questions — 9 per dimension. |
| Workbook | Running the Assessment | The eight steps (Steps 0–7) with forms to fill in. |
| Workbook | Interpreting and Planning | Reading the profile, the gap analysis template, and next steps. |

## Quick Reference

| Concept | Definition |
|---------|------------|
| Profile View | 1–5 score for each of the 7 dimensions; the primary assessment output. |
| Composite Score | Unweighted mean of the 7 dimension scores; always reported with the profile. |
| Weighted Score | Stage-matched aggregate using the Foundational, Operational, or Strategic profile (or custom weights of 5–40%). |
| Base Score | Lower median of a dimension's non-N/A question scores. |
| Foundational Ceiling | Dimension score ≤ lowest foundational question + 1; the only rule that changes a score. |
| Outlier | A question scored 2+ levels below (low) or above (high) its dimension's Base Score. |
| Interdependency warning | One of 11 advisory constraints (C1–C11) flagging a dimension that outpaces a dependency. |
| Not Scorable | 5+ N/A answers in a dimension; the composite, weighted score, and Operating Stage are withheld. |

## How to Cite

If you use or adapt this model, please cite it as:

> Sharpe, A., & Sattler, B. (2026). *Threat Hunting Program Maturity Model* (Version 1.0).

---

*Threat Hunting Program Maturity Model v1.0 — Andrew Sharpe & Brittany Sattler*
*Contributions and feedback welcome via the project repository.*
