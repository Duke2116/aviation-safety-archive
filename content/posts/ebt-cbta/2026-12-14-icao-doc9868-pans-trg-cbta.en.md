---
title: "ICAO Doc 9868 (PANS-TRG): CBTA Framework and the Adapted Competency Model"
date: 2026-12-14T06:00:00-05:00
weight: 18
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9868"
  - "PANS-TRG"
  - "CBTA"
  - "Adapted Competency Model"
  - "Observable Behaviours"
  - "Pilot Competencies"
summary: "An operational synthesis of ICAO Doc 9868 (PANS-TRG) covering Competency-Based Training and Assessment (CBTA), Knowledge-Skills-Attitudes (KSA), the nine pilot core competencies, Observable Behaviours (OBs), Adapted Competency Model (ACM) design, and instructor/evaluator qualification."
doc_ref: "ICAO Doc 9868 (PANS-TRG)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

`ICAO Doc 9868` — officially titled `Procedures for Air Navigation Services — Training (PANS-TRG)` (Third Edition, incorporating 2020 amendments) — serves as the international procedural standard for shifting pilot training away from accumulated flight hours and repetitive maneuver checks toward Competency-Based Training and Assessment (`CBTA`).

| Item | Key Details |
|---|---|
| Document Status | ICAO PANS-level procedural document translating `Annex 1` (Licensing) and `Annex 6` (Operations) training mandates into operational procedures |
| Core Philosophy | Assessing integrated Knowledge, Skills, and Attitudes (KSA) within Threat and Error Management (TEM) context rather than isolated task completion |
| Pilot Core Framework | Nine pilot core competencies (KNO, PRO, COM, FPA, FPM, LTW, PSD, SAW, WLM) paired with Observable Behaviours (OBs) |
| Airline Implementation Tool | Adapted Competency Model (ACM), tailoring the generic framework to an airline's or ATO's specific fleet, routes, and operational risks |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. `Doc 9868 (PANS-TRG)` replaces hour-counting and box-ticking training with a global CBTA procedural standard that measures integrated Knowledge, Skills, and Attitudes (KSA) through Observable Behaviours (OBs).
2. For flight crew training (Part II), it establishes nine core pilot competencies—including `Application of Knowledge (KNO)`—and defines the workflow for building an organization-specific Adapted Competency Model (ACM).
3. Because CBTA data integrity depends on consistent evaluation, PANS-TRG defines dedicated competency models and ongoing standardization requirements for instructors and evaluators alongside trainees.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

Within the ICAO regulatory architecture, `Annex 1` (Personnel Licensing) and `Annex 6 Part I` (International Commercial Air Transport) supply the legal SARPs authority for competency-based training and EBT, while `Doc 9868 (PANS-TRG)` acts as the execution hub connecting those mandates to curriculum design, delivery, and assessment. Companion manuals—including `Doc 9995 (EBT)`, `Doc 9941 (CBTA Methodology)`, and `Doc 10011 (UPRT)`—all operate on top of the PANS-TRG competency architecture.

```mermaid
flowchart TD
    ANNEX1["ICAO Annex 1 (Licensing, MPL, CBTA SARPs)"]
    ANNEX6["ICAO Annex 6 Part I (Operator Training and EBT Alternative Means)"]
    DOC9868["ICAO Doc 9868 PANS-TRG (Integrated CBTA Procedures)"]
    DOC9995["ICAO Doc 9995 (EBT Recurrent Training Manual)"]
    DOC9941["ICAO Doc 9941 (CBTA Course Design Methodology)"]
    DOC10011["ICAO Doc 10011 (UPRT Manual)"]
    ACM["Airline or ATO Adapted Competency Model (ACM)"]

    ANNEX1 -->|"Initial Licensing and MPL Criteria"| DOC9868
    ANNEX6 -->|"Operator Recurrent Training Basis"| DOC9868
    DOC9868 -->|"9 Competencies, OB, ACM Structure"| DOC9995
    DOC9868 -->|"Course Development Alignment"| DOC9941
    DOC9868 -->|"Upset Competency Integration"| DOC10011
    DOC9868 -->|"Operational Tailoring"| ACM
```

---

## 3. Core Architecture and Deep-Dive Review

### 3.1 Structure of PANS-TRG and Flight Operations Scope

`Doc 9868` is organized into Parts covering CBTA across multiple aviation disciplines. Flight Operations and pilot training departments primarily apply `Part I` (common CBTA principles) and `Part II` (Flight Crew training procedures).

| Section | Coverage | Key Focus for Flight Operations & Pilot Training |
|---|---|---|
| Part I — General | CBTA fundamentals, definitions, and course design workflow | KSA-based competency structure, 5-step ACM tailoring flow, and assessment plan criteria |
| Part II — Flight Crew | Pilot competency framework, MPL, Type Rating, EBT, and UPRT | Nine pilot competencies (including KNO) and OB taxonomy across transition, recurrent, and upset training |
| Part III · IV, etc. | CBTA for maintenance personnel, ATC, flight dispatchers, and other roles | Useful reference for flight deck interfaces with dispatch and engineering teams |

### 3.2 Anatomy of Competency: KSA and Observable Behaviours (OBs)

PANS-TRG rejects vague impressions of "good flying" and defines competency as the integrated mobilization of Knowledge, Skills, and Attitudes (KSA) required to perform job duties to prescribed standards in an operational context.

| Element | Role & Meaning | Flight Deck Assessment Application |
|---|---|---|
| Knowledge | Understanding of aircraft systems, regulations, meteorology, procedures, and TEM principles | Evaluated not only via ground exams or CBT, but through real-time application under `KNO` |
| Skills | Psychomotor and cognitive execution, including manual and automated flight path control (`FPM`/`FPA`) | Measured in FSTDs and line operations for control precision, stability, and procedural execution |
| Attitudes | Safety-first mindset, self-critique, receptiveness, and compliance discipline | Cannot be measured directly; inferred through observable teamwork (`LTW`), communication (`COM`), and adherence (`PRO`) |
| Observable Behaviours (OBs) | Explicit, externally verifiable behavioral statements demonstrating a competency in action | Direct grading evidence used by instructors and evaluators to judge frequency, quality, and outcome |

> [!NOTE]
> `Application of Knowledge (KNO)` was elevated into a standalone core competency because pilots who score 100% on ground-school written tests can still fail under high-workload abnormal events to retrieve relevant system logic or operational limitations and translate them into sound decisions.

### 3.3 The Nine ICAO Pilot Core Competencies

Established in `Doc 9868` Part II, these nine competencies form the universal common language across `EBT (Doc 9995)` and `CBTA` programs worldwide.

| Code | Competency Name | Primary Flight Deck Assessment Focus |
|---|---|---|
| `KNO` | Application of Knowledge | Accurately recalling and applying systems, regulatory, weather, and TEM knowledge in operational context |
| `PRO` | Application of Procedures and Compliance with Regulations | Executing SOPs, checklists, MEL items, and aircraft limitations accurately and on time |
| `COM` | Communication | Using standard phraseology, clear briefings and callouts, verifying non-verbal cues, and resolving ambiguity |
| `FPA` | Flight Path Management — Automation | Verifying FMA modes, selecting appropriate levels of automation, and detecting automation deviations |
| `FPM` | Flight Path Management — Manual | Precisely controlling energy, attitude, and thrust manually without automation and correcting deviations early |
| `LTW` | Leadership and Teamwork | Balancing Captain authority with First Officer assertiveness, mutual trust, and coordinated task sharing |
| `PSD` | Problem Solving and Decision Making | Diagnosing abnormal causes, evaluating options (e.g., FOR-DEC/DODAR), anticipating outcomes, and reassessing |
| `SAW` | Situation Awareness and Management of Information | Projecting and monitoring aircraft energy, position, system health, traffic, and weather dynamics |
| `WLM` | Workload Management | Prioritizing (Aviate-Navigate-Communicate), managing time, delegating tasks, and recovering from overload |

### 3.4 Adapted Competency Model (ACM) Design Workflow

A major contribution of `Doc 9868` is providing a structured workflow that allows airlines and ATOs to adapt the generic ICAO competency model into an organization-specific Adapted Competency Model (ACM) rather than forcing a rigid one-size-fits-all checklist.

```mermaid
flowchart LR
    SPEC["1. Analyze Training Specification (Fleet, Routes, Ops Type, Regulations)"]
    GENERIC["2. Reference Generic ICAO 9-Competency Framework"]
    TAILOR["3. Tailor OBs (Align With SOP Terminology and Fleet Traits)"]
    CRITERIA["4. Establish Final Competency Standard and Pass Thresholds"]
    ASSESS["5. Finalize Assessment Plan, Scenarios, and Grading Rubrics"]

    SPEC --> TAILOR
    GENERIC --> TAILOR
    TAILOR --> CRITERIA --> ASSESS
```

Two design balances are essential when building an ACM in practice:
1. Preserve the nine-competency structure to maintain global interoperability and cross-fleet data comparability.
2. Localize the underlying Observable Behaviour (OB) statements into the concrete operational vocabulary of the carrier's FCOM/FOM, PF/PM role split, and route threats (such as high-elevation airfields, steep approaches, or low-visibility operations).

### 3.5 Instructor and Evaluator Competencies

Within CBTA, instructors and evaluators are not mere examiners tallying errors; they are facilitators trained to capture observable evidence objectively and guide pilots toward root-cause insights during debriefing. `Doc 9868` therefore pairs pilot competencies with dedicated instructor/evaluator competency standards—covering safe learning environments, consistent standard application, tailored feedback, and continuous self-development—alongside initial and recurrent standardization rules.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA Alignment

### 4.1 Data Flow: Turning OB Observations Into Training and Safety Decisions

Traditional pass/fail checks leave behind only binary outcomes, obscuring which underlying capabilities need attention. Under PANS-TRG CBTA, simulator and line assessments capture structured OB tags and nine-competency ratings.

1. Captured Data: Per-session ratings across all nine competencies, tagged weak OBs, and Threat and Error Management (TEM) context markers.
2. Data Protection Governance: Individual records support personal qualification tracking and tailored coaching, whereas fleet-level trend analysis strips personally identifiable information to uphold a Just Culture.
3. Decision Linkage: When a fleet repeatedly shows degraded `FPA` (automation mode awareness) or `WLM` (approach workload distribution) OBs, the organization treats the signal as an SOP or curriculum trigger rather than an individual disciplinary issue.

{{< callout type="insight" title="Key Principle for Flight Training Data Analysis" >}}
The highest-value field in a CBTA dataset is not the aggregate score—it is which OB broke down under which specific threat. Even when `FPM` (manual control) scores low, if the root breakdown stemmed from delayed automation disconnection (`FPA`) or task saturation (`WLM`), the effective remedy is earlier intervention decision-making and refined briefing protocols rather than repetitive manual-handling drills.
{{< /callout >}}

{{< callout type="qms" title="Connecting Flight Ops QA (IEP & SOP) With LOSA" >}}
Flight Operations QA compliance monitoring under `FAA AC 120-71B` (SOPs) and `ICAO Doc 9803` (LOSA) speaks the exact same behavioral language as PANS-TRG's `PRO`, `COM`, `SAW`, and `WLM` indicators. Mapping internal LOSA observation codes directly to the training department's ACM OB codes allows line SOP drift—such as omitted PM callouts—to flow seamlessly into targeted simulator CBTA focus areas.
{{< /callout >}}

{{< callout type="ebt" title="Extending the ACM Across EBT (Doc 9995) and AQP (AC 120-54A)" >}}
The `Doc 9868` ACM serves as the shared backbone not just for MPL and initial Type Ratings, but also for recurrent `EBT` and `AQP` programs. Flight Operations should maintain a single unified airline competency framework across ab-initio/ATO onboarding, conversion, and recurrent EBT so a pilot's competency trajectory remains continuous throughout their career.
{{< /callout >}}

### 4.2 Three Common Pitfalls During Implementation

{{< callout type="warning" title="Three Real-World Pitfalls When Deploying ACM and OBs" >}}
- Pitfall 1 — OB inflation: Splitting a single competency into 15–20 micro-OBs forces instructors to hunt through checkboxes instead of observing flight deck dynamics. Mitigation: Consolidate each competency into 6–10 distinct, genuinely observable behaviors.
- Pitfall 2 — Mechanical copy-pasting of FCOM steps: Copying procedural steps verbatim into OBs overweights `PRO` while starving cognitive and teamwork competencies (`PSD`, `SAW`, `LTW`). Mitigation: Phrase OBs using behavioral verbs that reveal why, when, and against what operational criteria a pilot acts.
- Pitfall 3 — Cross-generation rater drift: Instructors accustomed to legacy maneuver tolerances interpret a 1–5 competency scale inconsistently. Mitigation: Institutionalize joint video-grading calibration workshops and ongoing Inter-Rater Reliability (IRR) tracking.
{{< /callout >}}

---

## 5. ICAO · FAA · IATA Cross-Reference

| Comparison Item | ICAO `Doc 9868 (PANS-TRG)` | FAA `AC 120-54A (AQP)` | IATA `CBTA / EBT Guidance` |
|---|---|---|---|
| Normative Role | Procedures for Air Navigation Services (PANS) — global implementation baseline | Voluntary U.S. air carrier alternative approval guidance (AC) | Industry practical implementation guidelines for global airlines |
| Competency Model Name | Nine ICAO pilot competencies + Adapted Competency Model (ACM) | Job Task Analysis (JTA)-based Qualification Standards | Doc 9868-aligned airline pilot competency templates |
| Primary Grading Unit | Observable Behaviours (OBs) and integrated KSA performance | Supporting/Terminal Proficiency Objectives (SPO/TPO) with embedded CRM | OB-driven VENN evaluation and per-competency ratings |
| Scope of Application | Full pilot lifecycle: MPL, Type Rating, UPRT, EBT, and Instructor/Evaluator | Primarily Part 121/135 airline qualification and recurrent training (LOE/SPOT) | Airline EBT/CBTA transition projects and IOSA alignment |
| Shared Objective | Moving past repetitive maneuver checks toward data-driven competency and safety | Job-analyzed customized training with closed-loop performance feedback | Scientific training combining operational risk and crew performance data |

---

## 6. References and Notes

- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG), Third Edition (2020)
- `ICAO Annex 1` — Personnel Licensing / `ICAO Annex 6 Part I` — Operation of Aircraft
- `ICAO Doc 9995` — Manual of Evidence-based Training / `ICAO Doc 9941` — Training Development Guide (Competency-based Training Methodology)
- `FAA AC 120-54A` — Advanced Qualification Program

> Note: This article is an educational synthesis restructuring the official framework of ICAO `Doc 9868 (PANS-TRG)` and industry implementation guidance from a Flight Operations and pilot training perspective. No copyrighted source text has been reproduced verbatim; always consult the latest official `ICAO Doc 9868` and national aviation authority regulations when seeking formal training program approvals or preparing for audits.
