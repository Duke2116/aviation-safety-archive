---
title: "Automated Feedback from Flight Safety & Quality Data to EBT/AQP Training Scenarios and Effectiveness Verification"
date: 2026-12-14T08:00:00-05:00
weight: 26
draft: false
categories:
  - "integration"
tags:
  - "EBT"
  - "CBTA"
  - "AQP"
  - "FOQA"
  - "LOSA"
  - "Training Feedback Loop"
  - "IRR"
summary: "Outlines a closed-loop feedback system that translates operational vulnerabilities from FOQA, ASAP, LOSA, and IEP audits into EBT (Doc 9995), CBTA (Doc 9868/9941), and AQP (AC 120-54A) training scenarios, and verifies control effectiveness through OB grading, Inter-Rater Reliability (IRR), and post-training line data trends."
doc_ref: "Safety/QA Data -> EBT/CBTA/AQP Feedback Loop"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

Historically, recurrent airline pilot training followed a checking-oriented cycle every six months centered on repetitive statutory maneuvers (engine failure on takeoff, precision/non-precision approaches, go-arounds), making it difficult to reflect complex real-world line threats or emerging flight deck communication and automation management weaknesses in a timely manner. By contrast, the core philosophy of `ICAO Doc 9995` (EBT), `Doc 9868` (PANS-TRG CBTA), `Doc 9941` (ADDIE-based design), and `FAA AC 120-54A` (AQP) is to design training from real operational evidence and prove its effectiveness using both training data and subsequent line flight data. This guide covers the Training Needs Analysis (TNA) pipeline that transforms Flight Ops SMS and QA data into Flight Simulation Training Device (FSTD) scenarios, and the closed-loop verification mechanism that validates control effectiveness via Observable Behavior (OB) grading and post-training FOQA metrics.

| Feedback Stage | Core Input Data | Transformation & Execution Mechanism | Key Outputs & Verification Metrics |
|---|---|---|---|
| 1. Evidence Capture & TNA (Training Needs Analysis) | FOQA exceedance trends, ASAP narrative context, LOSA TEM data, IEP SOP audit findings | Prioritization of vulnerable areas by fleet, phase of flight, and core competency | Quarterly/semi-annual fleet training focus list (EBT Tailored Priorities) |
| 2. Scenario Design | Environmental conditions of vulnerable events (weather, airport, ATC, failure combinations) and `Doc 10011` UPRT elements | Scripting into `Doc 9995` EVAL-MT-SBT modules or `AQP` LOE/SPOT scenarios | Standardized FSTD scenario packages plus instructor briefing and OB observation guides |
| 3. Training Delivery & Competency Grading | Pilot Observable Behaviors (OBs) demonstrated during simulator sessions | 1–5 grading scale using VENN criteria (How Many, How Often, Outcome) plus `ORAP` root-cause tagging | Individual/fleet competency distributions and Inter-Rater Reliability (IRR) validation statistics |
| 4. Effectiveness Verification | Pre- and post-training operational data for trained pilot cohorts | Comparison of real-world line FOQA and LOSA trends linked with `14 CFR Part 5 § 5.73` SA evaluation | Pre/post exceedance reduction rates for the target event and CAPA effectiveness closure determination |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. Connecting safety and quality data to training does not mean slapping a news headline onto a simulator malfunction list; it means quantitatively mapping FOQA, ASAP, LOSA, and IEP signals onto ICAO Core Competencies and AQP Job Task Analyses (JTA) through formal TNA.
2. During delivery, instructors record Observable Behavior (OB) scores and root-cause codes (ORAP), but rigorous Inter-Rater Reliability (IRR) statistical calibration is required before training scores can be trusted as SMS Safety Assurance (SA) metrics.
3. A true closed loop is completed not when the simulator session ends, but when subsequent 3-to-6-month line FOQA exceedance rates and LOSA TEM defense rates for the trained cohort show measurable improvement.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

The feedback loop connecting safety and quality data to flight crew training sits at the intersection of operational safety rules (`Annex 19`, `Part 5`), flight operations quality and standards (`Annex 6 Part I`, `AC 120-59B`, `AC 120-71B`), and competency-based training standards (`Doc 9868`, `Doc 9995`, `Doc 9941`, `Doc 10011`, `AC 120-54A`).

- Statutory Mandate: `ICAO Annex 6 Part I` enables operators, subject to State approval, to run data-driven EBT programs in place of traditional maneuver-based proficiency checks, while `FAA 14 CFR Part 121 Subpart Y` and `AC 120-54A` establish proficiency-based training, evaluation, and continuous data collection (PPDB submission) under AQP.
- Design & Operating Methodology: `Doc 9995` defines how global and operator-specific operational data and training data combine to shape Tailored EBT modules, while `Doc 9941` structures internal TNA and course revision using an extended ADDIE (Analyze-Design-Develop-Implement-Evaluate) model.
- SMS Control Verification Link: `14 CFR Part 5 Subpart D (§ 5.73)` and `ICAO Doc 9859` require operators to verify with empirical data that risk mitigations established during SRM—particularly training and procedural changes—perform as intended in real operations.

```mermaid
flowchart TD
    subgraph OpsEvidence["Flight Safety and Quality Evidence Inputs"]
        FOQA["FOQA / FDAP (Quantitative Exceedance Trends)"]
        ASAP["ASAP and LOSA (TEM Threat and Error Context)"]
        IEP["IEP and IOSA (SOP Conformance Audit Findings)"]
    end

    subgraph TrainingDesign["Training Design and Standardization (Doc 9941, Doc 9995, AC 120-54A)"]
        TNA["Joint Ops-Training TNA (Competency and JTA Mapping)"]
        SCEN["Scenario Design (EVAL, MT, SBT / LOE, SPOT, UPRT)"]
    end

    subgraph DeliveryVerify["Delivery, Grading, and Effectiveness Verification"]
        GRAD["OB Competency Grading and Instructor IRR Calibration"]
        SA["SMS Safety Assurance Verification (Post-Training Line FOQA and LOSA)"]
    end

    FOQA --> TNA
    ASAP --> TNA
    IEP --> TNA
    TNA --> SCEN --> GRAD --> SA
    SA -->|"Re-design SOP or Scenario if Inadequate"| TNA
```

---

## 3. Core Architecture and Deep Dive

### 3.1 Four-Stage Mapping Table: Translating Safety & Quality Data into Training Scenarios

When the flight data team's vocabulary (e.g., "high-speed approach exceedance," "flap overspeed") differs from the training department's vocabulary (e.g., "Workload Management," "Flight Path Management - Automation"), the feedback loop breaks. The TNA mapping engine bridges that gap:

| Operational Data Signal (FOQA, ASAP, LOSA, IEP) | Primary Causal Category (TEM / SOP) | Target Core Competencies (ICAO CBTA / EBT) | Training Scenario Design (EBT / AQP) |
|---|---|---|---|
| High-energy approach at a specific airport (FOQA) + late ATC vectors (ASAP) | Delayed external threat management, insufficient early deceleration planning | Situation Awareness (SAW), Problem Solving & Decision Making (PSD), Application of Procedures (PRO) | Inject an unexpected runway change and ATC shortcut into an EVAL/SBT scenario and assess go-around decision timing |
| Unrecognized autopilot mode reversion (FOQA) + omitted FMA callouts (LOSA/IEP) | Weakened Pilot Monitoring (PM), automation Mode Confusion | Flight Path Management - Automation (FPA), Communication (COM) | Build an abnormal autothrust/VNAV disengagement scenario (MT/SBT) testing `AC 120-71B` PM cross-check procedures |
| Pitch/bank instability during windshear go-around (FOQA) | Delayed transition to manual flight, poor energy management | Flight Path Management - Manual (FPM), Workload Management (WLM) | Assign low-altitude manual flight (Raw Data / No-FD) go-around training (MT) integrated with `Doc 10011` UPRT prevention and recovery principles |
| Confusion handling compounded MEL + in-flight non-normals (IEP/ASAP) | Inadequate preflight briefing, ambiguous task sharing | Leadership & Teamwork (LTW), Application of Knowledge (KNO) | Design a Line Operational Evaluation (LOE) dispatching with an MEL restriction followed by a related system failure en route |

### 3.2 Data Allocation from Baseline EBT to Enhanced/Tailored EBT (and AQP)

`ICAO Doc 9995` outlines a progression starting from a Baseline EBT curriculum grounded in global accident and operational data, then systematically shifting training time toward Tailored EBT as the airline's internal operational data matures:

1. Evaluation Phase (EVAL): Establishes a baseline diagnosis of crew competencies by presenting representative scenarios populated with realistic line threats drawn from internal FOQA/ASAP trends, observing how crews manage the flight without instructor intervention.
2. Manoeuvres Training (MT): Provides focused, instructor-coached repetition to rebuild degraded technical proficiency in manual flying skills, Upset Prevention and Recovery Training (UPRT), and core instrument flying.
3. Scenario-Based Training (SBT): Combines competency gaps exposed in EVAL with internal safety and quality priorities to build crew resilience under realistic time pressure, ATC complexity, and weather conditions.

### 3.3 Ensuring Reliability of Instructor Grading Data: VENN Model and IRR

For training outcomes to serve as valid inputs to SMS Safety Assurance (SA), instructor grades must be reliable measurement data rather than subjective impressions.

- VENN Competency Grading Framework: When grading Observable Behaviors (OBs), instructors synthesize three dimensions—How Many OBs were demonstrated, How Often they were sustained across the flight, and the Safety Outcome—to assign a 1–5 rating.
- Inter-Rater Reliability (IRR) Management: The training organization periodically evaluates scoring agreement (such as ICC, Fleiss' Kappa, or deviation spread) across the instructor cadre using standardized recorded simulator sessions (Standardization Videos). If individual instructors exhibit persistent leniency bias or severity bias, the statistical validity of training data collapses and distorts SMS decision-making.

> [!NOTE]
> `AQP (AC 120-54A)` similarly requires logging not merely pass/fail outcomes, but granular task grades and repeat-training Reason Codes into the Pilot Proficiency Database (PPDB) to distinguish curriculum flaws from individual remediation needs.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA

### 4.1 Quarterly Joint Safety-Quality-Training Review Board Model

In many airlines, the safety team's monthly reports and the training department's semi-annual curriculum revisions run on mismatched calendars. The most effective practical structure is a quarterly Joint Safety-Quality-Training Review Board (Safety-Training Interface):

```mermaid
flowchart LR
    DATA["Quarterly Integrated Report (Top 5 FOQA Exceedances, ASAP, LOSA, IEP)"]
    BOARD["Joint Safety-QA-Training TNA Board (Chief Pilots, SMS, IEP, EBT Managers)"]
    DECIDE{"Determine Action Type"}
    SOP["Clarify SOP and Strengthen IEP Checks (QA Track)"]
    EBT["Update Next EBT / AQP Scenarios and Instructor Briefings (Training Track)"]
    CHECK["Track 90-180 Day Post-Training Cohort FOQA Trends and OB Scores"]

    DATA --> BOARD --> DECIDE
    DECIDE -->|"Ambiguous Procedure or Line Drift"| SOP --> CHECK
    DECIDE -->|"Competency, SAW, or Manual Flying Gap"| EBT --> CHECK
    CHECK -->|"Inadequate Improvement"| BOARD
```

{{< callout type="ebt" title="EBT/AQP Practice Point: Allocate Simulator Time by Data Priority, Not Instructor Bias" >}}
A simulator session window (typically around four hours) is strictly finite. Rather than filling sessions with an instructor's favorite extreme compound failures (such as simultaneous dual hydraulic failure, fire, and total instrument loss), simulator time must be prioritized toward high-probability risks and accident precursors appearing in internal FOQA and ASAP data. Failures that 80% of crews already handle proficiently can be verified briskly in EVAL, dedicating SBT time to rising line threats such as "approach FMA mode confusion" and "delayed go-around decisions on non-precision approaches."
{{< /callout >}}

{{< callout type="insight" title="Designing Cohort-Based (Pre/Post) Training Effectiveness Metrics" >}}
Simply noting that "system-wide unstable approach rates went down" cannot separate seasonal weather shifts from genuine training impact. Accurate effectiveness verification requires tracking the specific pilot cohort that completed the new EBT/AQP module across three synchronized metrics: (1) change in the target FOQA exceedance rate 90 days post-training versus 90 days pre-training, (2) shift in mean simulator competency scores (e.g., FPA, SAW) over the cycle, and (3) SOP compliance trends observed in IEP and LOSA checks.
{{< /callout >}}

{{< callout type="qms" title="Flight Ops QA (IEP) Linkage: Training Is Not a Cure-All" >}}
Closing every CAPA triggered by data anomalies with "pilot retraining" is a classic anti-pattern. If EBT evaluations show that a majority of crews stumble at the exact same procedural step—and even instructors interpret the rule differently—the root cause is not a pilot competency deficit, but a QA flaw in ambiguous Operations Manual (OM) or SOP wording. In such cases, the SOP must be clarified to `AC 120-71B` standards before adding training scenarios.
{{< /callout >}}

### 4.2 Operational Bottlenecks and Solutions in Building the Feedback Loop

{{< callout type="warning" title="Three Common Failure Patterns in Safety-Data-to-Training Linkage" >}}
- Failure Pattern 1 — Perceived Punitive Retraining: If training announcements referencing FOQA/ASAP trends appear to target specific flights or crew groups, pilots perceive EBT as retroactive punishment rather than non-punitive development. Solution: Cite only fleet-wide or system-level aggregated trends when announcing training focus areas, and hardwire Safe Learning Environment coaching standards into instructor indoctrination.
- Failure Pattern 2 — Overlooking FSTD Fidelity Limits: As `Doc 10011` warns, Flight Simulation Training Devices cannot perfectly replicate extreme aerodynamic envelopes or the acoustic and psychological stress of congested real-world ATC environments. Solution: Distinguish cognitive, procedural, and mode-management tasks well-replicated by FSTDs from envelope-boundary limitations, and provide dedicated instructor debriefing guides for the latter.
- Failure Pattern 3 — Blind Repetition Caused by Missing ORAP Root-Cause Codes: Assigning a competency score of 2 (unsatisfactory) without recording why the behavior occurred (knowledge deficit, excessive workload, or loss of situational awareness) leaves curriculum designers flying blind. Solution: Make standardized root-cause tagging (ORAP / Competency Root Cause) mandatory in the grading form whenever any score below 3 is entered.
{{< /callout >}}

> [!WARNING]
> If instructors grade all competencies 4 or above out of misplaced leniency ("just wanting to pass the crew"), individual pilots may appear protected in the short term, but system-wide training data loses all diagnostic risk signals—fatally delaying necessary simulator upgrades and SOP revisions.

---

## 5. ICAO and FAA Cross-Reference

| Comparison Item | ICAO (`Doc 9995`, `Doc 9868`, `Doc 9941`, `Doc 10011`) | FAA (`AC 120-54A` AQP, `14 CFR Part 5` SA) |
|---|---|---|
| Data-Driven Training Framework | Baseline EBT to Tailored EBT progression; combines global safety evidence with operator flight and training data | Five-phase AQP framework (JTA -> Qualification Standards -> Curriculum -> Implementation -> Continuing Evaluation) |
| Competency & Evaluation Units | 8–9 Core Competencies + Observable Behaviors (OBs) + VENN-based 1–5 grading scale | Job Task Analysis (JTA)-derived Enabling/Terminal Proficiency Objectives (PO) + LOE/SPOT performance data |
| Training Data Quality & Reliability | `Doc 9995 Part 2` emphasizes instructor standardization and statistical Inter-Rater Reliability (IRR) governance | `AC 120-54A` mandates Evaluator Calibration and periodic submission/analysis of the Pilot Proficiency Database (PPDB) |
| Upset & Extended Envelope Integration | Integrates `Doc 10011` UPRT prevention and recovery principles directly inside EBT MT and SBT modules | Embeds scenarios aligned with AQP objectives and `14 CFR Part 121` Extended Envelope Training requirements |
| SMS / QA Connection | Links training data back into SMS Safety Assurance (SA) SPIs via `Annex 6`, `Annex 19`, and `Doc 9859` | Combines AQP proficiency outcomes with FOQA, ASAP, and IEP results under `Part 5 § 5.73` to verify control effectiveness |

---

## 6. References and Guidance

- `ICAO Doc 9995` — Manual of Evidence-based Training (Part 1 & Part 2)
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 9941` — Training Development Guide (Competency-based Training Methodology)
- `ICAO Doc 10011` — Manual on Aeroplane Upset Prevention and Recovery Training (UPRT)
- `ICAO Annex 6 Part I` — Operation of Aircraft (Training & FDAP provisions)
- `FAA AC 120-54A` — Advanced Qualification Program (AQP)
- `14 CFR Part 5` — Safety Management Systems & `FAA AC 120-71B` — Standard Operating Procedures and Pilot Monitoring Duties

> Notice: This article synthesizes core structures from ICAO EBT/CBTA guidance alongside FAA AQP and SMS regulations to explain a flight operations data-to-training feedback architecture. For formal EBT or AQP program approval, always verify your Civil Aviation Authority's specific approval criteria and latest official publications.
