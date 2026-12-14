---
title: "ICAO Doc 9941: Practical Guide to CBTA Course Design Methodology (Extended ADDIE Model)"
date: 2026-12-14T06:45:00-05:00
weight: 21
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9941"
  - "CBTA"
  - "ADDIE"
  - "TNA"
  - "Instructional Design"
  - "Course Development"
summary: "A practical guide to ICAO Doc 9941 (Training Development Guide: Competency-based Training Methodology), detailing its 3-stage, 7-step extended ADDIE workflow, Job Analysis and Training Needs Analysis (TNA), criterion-referenced assessment design, and validation-driven revision."
doc_ref: "ICAO Doc 9941"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

`ICAO Doc 9941` — `Training Development Guide: Competency-based Training Methodology` (First Edition, 2011) — adapts Instructional Systems Design (`ISD`) and the `ADDIE` framework into a rigorous engineering methodology for aviation training, ensuring CBTA courses are systematically designed rather than assembled from ad-hoc instructor preferences.

| Item | Key Details |
|---|---|
| Document Purpose | Establish an engineering workflow to design, produce, and validate standardized, measurable CBTA courses (STP/ITP and airline-tailored curricula) |
| Methodological Backbone | Structures ADDIE (Analyse–Design–Develop–Implement–Evaluate) into 3 Stages (Analysis, Design and Production, Evaluation) and 7 sequential Steps |
| Flight Ops Value | Provides structured Training Needs Analysis (TNA) and effectiveness validation for new fleet entry, special airports, major SOP overhauls, or SMS corrective actions |
| Quality Gates | Enforces Stage 1/2/3 validation reports and Developmental Testing prior to fleet-wide deployment |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. Rather than jumping straight to slide decks, `Doc 9941` uses an extended ADDIE workflow to analyze performance gaps and job tasks first, verifying whether training—or an SOP/system fix—is truly required.
2. Course development follows seven disciplined steps across three stages: Analysis (preliminary study, job analysis, population analysis), Design and Production (curriculum, modules, materials and developmental testing), and Evaluation (validation delivery and revision).
3. In airline Flight Operations, `Doc 9941` connects `FDAP`, `LOSA`, and `IEP` audit findings directly to TNA inputs and validates courses against real operational competency attainment rather than post-class satisfaction surveys.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

While `Doc 9868 (PANS-TRG)` defines the normative competencies and standards of CBTA ("what pilots must demonstrate"), `Doc 9941` supplies the instructional engineering process ("how to build the course reliably"). Originally developed for Standardized Training Packages (`STP`) under the ICAO `TRAINAIR PLUS` program, its methodology applies equally when airlines and ATOs build EBT/CBTA modules or special-qualification courses such as ETOPS, PBN, RNP AR, and high-terrain airfield operations.

```mermaid
flowchart TD
    DOC9868["ICAO Doc 9868 PANS-TRG (CBTA Competency Framework and ACM)"]
    DOC9941["ICAO Doc 9941 (CBTA Course Development Methodology)"]
    OPS_NEED["Flight Ops Training Trigger (New Fleet, RNP AR, SMS CAPA)"]
    S1["Stage 1: Analysis (Preliminary Study, Job Analysis, Population Analysis)"]
    S2["Stage 2: Design and Production (Curriculum, Modules, Materials, Testing)"]
    S3["Stage 3: Evaluation (Pilot Validation, Data Review, Revision)"]

    DOC9868 -->|"Competency and OB Standards"| DOC9941
    OPS_NEED -->|"Training Needs Analysis (TNA) Trigger"| S1
    DOC9941 --> S1 --> S2 --> S3
    S3 -.->|"Redesign if Mastery Unmet"| S1
```

---

## 3. Core Architecture and Deep-Dive Review

### 3.1 Mapping ADDIE to Doc 9941's Three Stages and Seven Steps

Although the classic five-phase `ADDIE` model is conceptually clear, deploying aviation safety training without intermediate quality gates carries high cost and operational risk. `Doc 9941` restructures ADDIE into three gated stages and seven concrete steps.

| Doc 9941 Stage | Step | ADDIE Alignment | Core Activities & Deliverables |
|---|---|---|---|
| Stage 1: Analysis | Step 1. Preliminary Study | Analyse | Diagnose performance gap, filter out non-training issues (SOP/equipment/staffing), plan resources and evaluation |
| Stage 1: Analysis | Step 2. Job Analysis | Analyse | Decompose operational duties, tasks, and subtasks (e.g., via DACUM), defining conditions and performance standards |
| Stage 1: Analysis | Step 3. Population Analysis | Analyse | Profile target trainees' prior experience, fleet background, prerequisites, and learning context |
| Stage 2: Design & Production | Step 4. Curriculum Design | Design | Translate job tasks into competency modules, sequence prerequisites, and define Terminal Objectives |
| Stage 2: Design & Production | Step 5. Module Design | Design | Define Enabling Objectives, select instructional media (CBT/classroom/FTD/FFS), and build assessment rubrics |
| Stage 2: Design & Production | Step 6. Production & Developmental Testing | Develop | Author Instructor Guides, trainee materials, and simulator scripts; trial with a small sample to fix defects |
| Stage 3: Evaluation | Step 7. Validation & Revision | Implement · Evaluate | Conduct pilot validation delivery with representative trainees, analyze objective mastery data, and revise before release |

### 3.2 Training Needs Analysis (TNA): Verifying Whether Training Is the Right Fix (Steps 1–3)

When an incident or FOQA exceedance occurs, organizations frequently default to issuing mandatory pilot retraining. `Doc 9941` Stage 1 explicitly prevents wasted effort by testing whether training actually addresses the root cause:

1. Performance Gap Classification:
   - Knowledge or Skill Deficit (Can't do): Crew members lack procedural understanding or manual/cognitive proficiency → Training is the appropriate intervention.
   - System, Procedure, or Environment Barrier (Won't do / System Barrier): Errors driven by contradictory FCOM phrasing, poor flight deck ergonomics, or unrealistic turnaround schedules → Training alone will fail to stop recurrence; `SOP` revision, engineering updates, or scheduling changes must come first.
2. Job Analysis:
   - Flight Operations SMEs and instructors enumerate actual line tasks and operational threats, mapping each task to required Knowledge, Skills, Attitudes (KSA), and Observable Behaviours (OBs).
3. Population Analysis:
   - Even within the same aircraft transition course, an ab-initio/MPL First Officer and a widebody-experienced Captain start from different baselines; Step 3 calibrates module pacing and entry prerequisites accordingly.

### 3.3 Designing Modules and Assessments Before Courseware (Steps 4–6)

```mermaid
flowchart LR
    TNA["Job Task, KSA, and OB Analysis Outputs"]
    OBJ["Define Objectives (Condition, Performance, Standard)"]
    ASSESS["Design Assessment Tools First (Oral, Written, Sim Rubrics)"]
    MEDIA["Select Delivery Media (e-Learning, IPT, FFS, Line)"]
    DEV["Produce Courseware, Sim Scripts, Instructor Guides and Pre-Test"]

    TNA --> OBJ --> ASSESS --> MEDIA --> DEV
```

A hallmark principle of `Doc 9941` is designing criterion-referenced assessment tools before or alongside instructional content. Writing slide decks first and drafting tests afterward often produces trivia questions disconnected from flight deck performance. Locking down competency standards and grading rubrics upfront keeps lessons and simulator scripts focused strictly on closing operational gaps.

### 3.4 Pilot Validation and Revision Loop (Step 7)

Step 7 (`Validation Delivery`) does not rely on trainee "smile sheets" asking how enjoyable a seminar was. Instead, it measures objective operational outcomes:
- Mastery Attainment Rate: What percentage of pilot-course trainees met every predefined Terminal Objective and competency standard?
- Module Bottleneck Diagnostics: If multiple trainees fail the same OB within a module, the fault lies in unclear instructional explanation, overloaded simulator pacing, or ambiguous grading criteria—triggering immediate courseware revision prior to fleet rollout.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA Alignment

### 4.1 Operational Data-Driven Course Design in Practice

Combining `Doc 9941` with airline safety and quality telemetry ends the reactive habit of pushing hastily built 10-slide CBT bulletins after every safety event.

1. Evidence Trigger: `FDAP` shows rising unstable approaches at a mountain airport, `ASAP` highlights FMS route-modification errors, and `LOSA` notes omitted PM crosswind callouts.
2. `Stage 1` Diagnosis: Flight Operations Standards (`SOP`) and Training Development (`ISD`) jointly determine whether the root cause is an ambiguous SOP (document fix) or missing hands-on practice during recurrent training (training design).
3. `Stage 2` Engineering: Knowledge gaps move into concise micro-learning CBT, while high-workload judgment and handling gaps are built into paired FFS `SBT` scenarios and OB grading rubrics.
4. `Stage 3` Validation: After running two pilot classes, instructors analyze score distributions and debrief feedback to fine-tune scenario pacing before releasing the module fleet-wide.

{{< callout type="insight" title="Applying Doc 9941 to New Fleets and Special Airport Qualifications" >}}
When introducing a new aircraft type or launching RNP AR and high-elevation routes, simply translating standard OEM courseware often clashes with local ATC practices, terrain threats, and carrier SOP philosophy. Investing just two weeks in rigorous `Doc 9941` Step 2 (Job/Gap Analysis) and Step 3 (Population Analysis) eliminates redundant theory hours and produces targeted Differences Training tied directly to line threats.
{{< /callout >}}

{{< callout type="qms" title="Training Quality Management and Flight Ops QA (IEP) Traceability" >}}
A frequent audit finding during Internal Evaluation Program (`IEP`) inspections is the absence of change traceability—no documented evidence showing why, when, or on what data basis a course was modified. Adopting `Doc 9941` Stage 1–3 reports as the internal training development SOP establishes an unbroken audit trail from operational trigger through pilot validation.
{{< /callout >}}

{{< callout type="ebt" title="Competency Pairings for EBT Courseware Developers" >}}
Being an accomplished line Captain or simulator instructor does not automatically make someone an effective CBTA/EBT course developer. High-quality EBT modules emerge when operational SMEs pair with instructional designers fluent in `Doc 9941`, combining authentic flight deck realism with rigorous measurability.
{{< /callout >}}

### 4.2 Three Common Pitfalls in Practice

{{< callout type="warning" title="Three Common Mistakes When Applying Doc 9941" >}}
- Mistake 1 — Skipping Stage 1 analysis to start building slides: Claiming there is "no time" for a preliminary study or job analysis produces bloated systems-memorization courses that miss the real operational threats causing line errors.
- Mistake 2 — Designing to fill statutory hours: Padding curricula with low-value lectures solely to satisfy legacy hour quotas undermines pilot engagement and retention.
- Mistake 3 — Skipping Step 7 pilot validation: Deploying a new curriculum fleet-wide without trialing scenario timing and rater consistency forces disruptive mid-cycle patches and erodes crew confidence.
{{< /callout >}}

---

## 5. ICAO · FAA · IATA Cross-Reference

| Comparison Item | ICAO `Doc 9941` | ICAO `Doc 9868 (PANS-TRG)` | FAA `AC 120-54A (AQP)` |
|---|---|---|---|
| Core Role | Instructional engineering methodology for designing, producing, and validating CBTA courses | Defines normative CBTA procedures plus pilot and instructor competency frameworks | Five-phase approval and operational governance for tailored U.S. airline training (`AQP`) |
| Analysis Techniques | Stage 1 (Preliminary Study + DACUM Job Analysis + Population Analysis) | Part I CBTA Workflow + Adapted Competency Model (ACM) tailoring | Phases I & II (Job Task Analysis and Qualification Standards) |
| Validation Emphasis | Step 6 Developmental Testing + Step 7 Pilot Validation and Revision | Assessment Plan governance and instructor/evaluator competency | Phases III, IV, & V (Trial operations, initial approval, and continuous `PPDB` verification) |
| Shared Principle | Deriving competencies, training, and assessments from real job tasks and refining via empirical validation | Shares the same ISD/ADDIE engineering foundation | Shares the same job-analyzed competency and evidence feedback loop |

---

## 6. References and Notes

- `ICAO Doc 9941` — Training Development Guide: Competency-based Training Methodology, First Edition (2011)
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 9995` — Manual of Evidence-based Training
- `FAA AC 120-54A` — Advanced Qualification Program (AQP)

> Note: This article is an educational synthesis summarizing the CBTA ISD/ADDIE methodology of `ICAO Doc 9941` from an airline flight operations and training development perspective. No copyrighted ICAO text is reproduced verbatim; consult the current official `ICAO Doc 9941` when developing TRAINAIR PLUS Standardized Training Packages (STPs) or regulator-approved curricula.
