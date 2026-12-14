---
title: "ICAO Doc 9995 (EBT Manual) Part 2: Grading Scales, Instructor Standardization, and Data Feedback Loops"
date: 2026-12-14T06:30:00-05:00
weight: 20
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9995"
  - "EBT"
  - "VENN Model"
  - "IRR"
  - "Instructor Standardization"
  - "Data Feedback"
summary: "An in-depth look at ICAO Doc 9995 Part II and EBT assessment governance, covering OB-driven 1-to-5 grading scales, the VENN evaluation dimensions (How well, How many, How often, Outcome), Inter-Rater Reliability (IRR) calibration, and closed-loop SMS/FDAP integration."
doc_ref: "ICAO Doc 9995 (Part 2)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

`ICAO Doc 9995 Part II` and modern EBT assessment governance go beyond building realistic simulator scenarios: they address how instructors measure pilot competencies objectively and consistently on a numerical scale so that training outcomes can drive organization-wide safety and curriculum decisions.

| Item | Key Details |
|---|---|
| Core Focus | EBT implementation matrices, OB-based 1–5 competency grading, instructor standardization, and data quality governance |
| Assessment Logic | Translating Observable Behaviours (OBs) into a 1–5 scale using the four VENN dimensions (How well, How many, How often, Outcome) |
| Data Integrity Gate | Measuring and calibrating Inter-Rater Reliability (IRR) to eliminate hawk-versus-dove grading bias |
| Closed-Loop Architecture | EBT competency data ↔ `FDAP/FOQA` ↔ `ASAP/LOSA` ↔ continuous curriculum and SOP refinement |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. Rather than binary pass/fail judgments, EBT evaluation quantifies Observable Behaviours (OBs) onto a 1–5 competency scale through four VENN dimensions: How well, How many, How often, and Outcome.
2. Because EBT analytics are only as reliable as the underlying grades, routine Inter-Rater Reliability (IRR) calibration and statistical monitoring of instructor grading variance are mandatory quality gates.
3. Aggregated EBT data inform far more than individual remediation—when fused with `FDAP`, `LOSA`, and `SMS` streams, they expose fleet-wide vulnerabilities and SOP weaknesses early.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

While `Doc 9995 Part I` establishes EBT philosophy and the three-phase module structure (`EVAL`/`MT`/`SBT`), `Part II` operationalizes those principles into generation-specific (Gen 1–4) topic matrices, grading rules, and implementation workflows. The resulting training telemetry feeds directly into Safety Assurance under `Doc 9859 (SMM)` and cross-domain analytics under `Doc 10159 (Safety Intelligence)`.

```mermaid
flowchart LR
    P1["Doc 9995 Part I (Module Structure and Resilience)"]
    P2["Doc 9995 Part II (Fleet Matrices, Grading, Data Governance)"]
    CAL["Instructor Standardization and IRR Gate"]
    DB["EBT Competency Database (9 Competencies and OB Tags)"]
    SMS["Flight Ops SMS, FDAP, LOSA Data Lake"]
    ACT["Curriculum Updates, SOP Revisions, Targeted Coaching"]

    P1 --> P2
    P2 --> CAL --> DB
    DB --> SMS
    SMS -->|"Risk Trends and Weak Competency Feedback"| ACT
    ACT -->|"Next-Cycle EBT Scenario Design"| P2
```

---

## 3. Core Architecture and Deep-Dive Review

### 3.1 Part II Operational Implementation Framework

`Doc 9995 Part II` provides the structural blueprint enabling an operator to schedule training topics at appropriate intervals across its specific aircraft generations.

| Part II Core Domain | Key Content | Flight Operations Training Application |
|---|---|---|
| Implementation Roadmap & Approval | Regulatory approval pathway, program manual structure, instructor qualification standards | Basis for compiling national authority EBT authorization packages |
| Generation-Based Matrices | Required competencies, threats, and malfunction cluster frequencies across Gen 1–4 (e.g., over a 3-year cycle) | Blueprint for scheduling annual EBT modules (e.g., Module A/B/C) per fleet |
| Assessment & Grading System | Competency grading rules, 1–5 scale descriptors, and remediation/re-evaluation thresholds | Specification for Electronic Grading Systems (EGS) and automated business rules |
| Data Collection Governance | De-identification, trend analytics, IRR oversight, and continuous improvement processes | Inputs for quarterly and annual Training Effectiveness Reviews (TER) |

### 3.2 OB-Driven 1–5 Grading Scale and the VENN Model

To replace subjective gut feelings ("that felt like a 3 today") with repeatable judgments, EBT frameworks across ICAO, IATA, and EASA evaluate Observable Behaviours through the four-dimensional VENN lens—How well, How many, How often, and Outcome—before assigning a 1–5 grade.

| VENN Dimension | Core Question Asked by Evaluator | Operational Meaning |
|---|---|---|
| How well | How accurately and proficiently were the behaviors performed? | Technical and cognitive execution quality across procedures, handling, and communication |
| How many | How many of the relevant OBs within that competency were demonstrated? | Prevents high scores when a pilot excels at one behavior while omitting critical others |
| How often | How consistently did the behaviors appear throughout the session? | Separates isolated slips (Occasionally) from consistent patterns (Regularly/Always) |
| Outcome | Did the behavior enhance, maintain, or erode the operational safety margin? | Judges TEM effectiveness—whether threats/errors were contained or escalated into an Undesired Aircraft State (UAS) |

Combining these four dimensions maps naturally onto the standard 1–5 competency grading scale:

| Grade | Level Descriptor | Frequency & Scope (How often / How many) | Safety Outcome | Follow-Up Action |
|---|---|---|---|---|
| 5 | Exemplary | Always / all relevant OBs | Significantly enhances safety margin, efficiency, and effectiveness | Best-practice benchmark |
| 4 | Effectively | Regularly / all required OBs | Enhances safety margin and operational effectiveness | Proficient standard performance |
| 3 | Adequately | Regularly / most required OBs | Maintains safe operation | Meets recurrent competency standard (coaching optional) |
| 2 | Minimum Acceptable | Occasionally / some OBs missing or weak | Reduces safety margin or operational effectiveness | Targeted reinforcement in training; requires remediation/tracking if in evaluation |
| 1 | Ineffective | Rarely or never / critical OBs absent | Compromises safety margin; unmanaged threats or errors | Unsatisfactory evaluation; requires immediate additional training |

> [!IMPORTANT]
> Under EBT grading, a score of 1 or 2 is not treated as a purely punitive verdict. The goal is to trace the root competency breakdown through facilitative debriefing and restore proficiency via targeted Additional Training.

### 3.3 Managing Inter-Rater Reliability (IRR)

Numeric 1–5 grades lose analytical value if Instructor A awards a 4 for the exact same performance that Instructor B grades as a 2. `Doc 9995`-compliant programs therefore enforce systematic IRR controls:

1. Initial Standardization: Newly appointed EBT instructors independently grade reference simulator videos and calibrate discrepancies against a gold-standard consensus panel.
2. Ongoing Calibration: Once or twice annually, all instructors grade a common set of two to three reference scenarios; statistical agreement metrics (such as percent agreement, Fleiss' Kappa, or Intraclass Correlation) are computed to realign standards.
3. Statistical Drift Monitoring: Electronic grading platforms track each instructor's mean score distribution, frequency of 1–2 grades, and competency bias quarterly, triggering targeted coaching for extreme leniency or severity outliers.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA Alignment

### 4.1 Closed-Loop Integration of EBT Data With SMS, FDAP, and LOSA

Preventing EBT metrics from remaining trapped inside the training department requires a three-stage operational data pipeline.

```mermaid
flowchart TD
    FDAP["FDAP / FOQA Exceedances (What Happened on Line Flights)"]
    LOSA["LOSA / ASAP (Normal Ops Context and Voluntary Reports)"]
    EBTDATA["EBT EVAL Scores and Weak OB Tags (Competency Diagnostics)"]
    FUSION["Flight Safety Intelligence Fusion (Common Risk Tag Mapping)"]
    DECISION["Action: Training Module Adjustment, SOP Revision, SRM Controls"]
    VERIFY["Verification: Next-Cycle FDAP Trends and EBT Competency Recovery"]

    FDAP --> FUSION
    LOSA --> FUSION
    EBTDATA --> FUSION
    FUSION --> DECISION --> VERIFY
    VERIFY -.->|"Recalibrate if Unimproved"| FUSION
```

Consider a concrete operational chain: if `FDAP` flags rising high-energy unstable approaches on a fleet, `LOSA` notes post-briefing monitoring lapses, and `EBT EVAL` data show declining average scores in `WLM` and `FPA`, Flight Operations can cross-validate all three streams to mandate late ATC runway/routing-change approaches in the next `SBT` cycle while simplifying approach briefing callouts in the `SOP`.

{{< callout type="insight" title="Data Governance: Separating Individual Coaching From Fleet Analytics" >}}
While the EBT database retains pilot identity for personalized training and qualification tracking, any dataset exported to SMS or Fleet-level Training Effectiveness Reviews must strip names and employee IDs—retaining only fleet, seat position (Captain/First Officer), experience band, and scenario tags—to preserve crew and union trust.
{{< /callout >}}

{{< callout type="qms" title="EBT Data Quality Audits Under Flight Ops QA (IEP)" >}}
Flight Operations QA teams (`AC 120-59B` IEP) should audit two decisive EBT quality indicators: first, whether central tendency (instructors clustering almost all grades at 3 or 4) is eroding diagnostic discrimination; second, whether `1` or `2` evaluation outcomes consistently close within prescribed timelines via documented remedial training and re-assessment (Training CAPA Closure Rate).
{{< /callout >}}

{{< callout type="ebt" title="Using the VENN Model in Line-Oriented Debriefing" >}}
Telling a crew member "you scored a 2 in `SAW`" invites defensiveness. Framing feedback through VENN—"Twice during today's arrival (How often), altitude constraints were missed (How many), leaving the aircraft high on final and compressing our safety margin (Outcome)"—anchors the discussion in objective facts and enables effective self-discovery during facilitative debriefing.
{{< /callout >}}

### 4.2 Bottlenecks in Data Collection and Grading Rollout

{{< callout type="warning" title="Three Bottlenecks That Degrade EBT Assessment Data Quality" >}}
- Bottleneck 1 — Paper grading sheets and delayed transcription: Without a tablet-based electronic grading system, post-session manual entry strips away granular OB tags and instructor commentary, crippling trend analysis.
- Bottleneck 2 — Intuitive grading without VENN discipline: Allowing "overall 3" impressions destroys cross-instructor IRR and fails regulator scrutiny of EBT data validity.
- Bottleneck 3 — Linking EBT grades directly to promotion or discipline: Turning training scores into HR ranking or punitive tools immediately induces instructor grade inflation across the fleet.
{{< /callout >}}

---

## 5. ICAO · FAA · IATA Cross-Reference

| Comparison Item | ICAO `Doc 9995 (Part II)` | FAA `AC 120-54A (AQP)` | IATA `EBT Data & IRR Guidance` |
|---|---|---|---|
| Grading Scale | OB-based 1–5 scale evaluated via VENN dimensions | 1–4 or 1–5 proficiency scales paired with Pass/Fail thresholds | Recommends Doc 9995 1–5 grading standards and VENN matrices |
| Standardization Verification | Requires IRR validation and periodic calibration processes | Mandatory Evaluator/Instructor IRR program for AQP data integrity | Provides global IRR benchmarks to align cross-airline EBT data |
| Data Reporting Scope | Internal safety/training feedback loop and authority program review | Periodic submission of de-identified `PPDB` training data to the FAA | Alignment with IATA global safety/training data sharing (GADM/EBT) |
| Improvement Loop | `EVAL` outcomes → adjustment of `MT`/`SBT` and fleet topic matrices | LOE/MV telemetry → JTA, curriculum, and SOP updates | Progression toward Mixed/Enhanced EBT using operator FDAP and LOSA |

---

## 6. References and Notes

- `ICAO Doc 9995` — Manual of Evidence-based Training, First Edition (2013), Part II
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 10159` — Safety Intelligence Manual / `ICAO Doc 10000` — Manual on Flight Data Analysis Programmes (FDAP)
- `FAA AC 120-54A` — Advanced Qualification Program / `EASA` AMC/GM to ORO.FC.231 (EBT)

> Note: This article is an educational synthesis of `ICAO Doc 9995 (Part II)` and international EBT grading and data governance frameworks from an operational perspective. No copyrighted source text or tables are duplicated verbatim; consult the current official `ICAO Doc 9995` and national regulatory guidance when establishing grading scales or IRR statistical thresholds.
