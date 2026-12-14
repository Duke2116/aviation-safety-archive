---
title: "IATA IOSA (ORG and FLT): Global Airline Flight Operations Quality Assurance (QA) and Conformity Standards (ISARPs)"
date: 2026-12-14T05:00:00-05:00
weight: 14
draft: false
categories:
  - "qms-quality"
tags:
  - "IATA"
  - "IOSA"
  - "ISM"
  - "ORG"
  - "FLT"
  - "Risk-based IOSA"
  - "Flight Operations QA"
summary: "An overview of the core ISARPs structure within the Organization and Management Systems (ORG) and Flight Operations (FLT) sections of the IATA Operational Safety Audit (IOSA) Standards Manual (ISM), along with the transition from checklist audits to Risk-based IOSA maturity assessments."
doc_ref: "IATA IOSA (ORG · FLT)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

The International Air Transport Association's Operational Safety Audit (IOSA) is the benchmark global standard for evaluating airline operational management and control systems. Its governing reference, the `IOSA Standards Manual (ISM)`, is structured across distinct operational disciplines. Among them, `Section 1: Organization and Management Systems (ORG)` establishes the enterprise-wide Quality Assurance (QA) and Safety Management System (SMS) backbone, while `Section 2: Flight Operations (FLT)` addresses core Flight Operations processes including crew qualification, training, Standard Operating Procedures (SOPs), operational control, and flight data analysis.

| Component | Core Standard / Structure | Practical Meaning for Flight Operations |
|---|---|---|
| Standard Document Framework | `IOSA Standards Manual (ISM)` | Sets out IOSA Standards and Recommended Practices (ISARPs) together with supporting Guidance Material across airline functions |
| Requirement Tiers | Standard (`shall`) vs. Recommended Practice (`should`) | Unmet `shall` provisions trigger formal Findings requiring closure to retain registration; unmet `should` items generate Observations for recommended improvement |
| `ORG` Section Role | Organizational governance, QA, and SMS | Governs document control, internal audit programs, CAPA tracking, management review, and SMS verification across all divisions including Flight Ops |
| `FLT` Section Role | Flight deck operations, training, and safety programs | Audits crew qualification and checking, FTL/fatigue controls, operations manuals (OM), flight deck SOPs, weather/performance limits, and FDAP |
| Modern Paradigm | `Risk-based IOSA` | Shifts away from uniform checklists toward tailored audit scopes driven by carrier risk profiles and organizational system maturity |

{{< callout type="summary" title="3-Point Key Takeaways" >}}
1. Within the `ISM`, `ORG` and `FLT` form the twin pillars of operational quality assurance: `ORG` demands a functioning system of internal audits and SMS governance, whereas `FLT` verifies that flight deck procedures, training, and operating standards are consistently executed on the line.
2. Every ISARP evaluation verifies both documentation ("Documented") and operational execution ("Implemented"); any Finding requires root cause analysis and verified Corrective and Preventive Action (CAPA).
3. The transition to `Risk-based IOSA` moves auditing beyond binary conformity checks, concentrating assessment effort on each operator's specific operational risk profile and the real-world maturity of its safety and quality systems.
{{< /callout >}}

---

## 2. Regulatory Context

While IOSA does not replace statutory oversight by a national Civil Aviation Authority (CAA) or `ICAO Annex 6` and `Annex 19` obligations, it functions as the de facto international industry standard translating ICAO provisions and airline best practices into auditable specifications (ISARPs). Although undergone voluntarily for IATA membership or codeshare eligibility, IOSA routinely serves in practice as the baseline reference for an airline's internal Flight Operations QA and Internal Evaluation Program (IEP).

```mermaid
flowchart TD
    ICAO["ICAO Annex 6 (Operations), Annex 19 (SMS), and Doc 8335"]
    ISM["IATA IOSA Standards Manual (ISM: ISARPs)"]
    ORG["ORG (Organization, Management, QA, and SMS Governance)"]
    FLT["FLT (Flight Operations, Flight Deck SOPs, Training, and FDAP)"]
    QA["Airline Internal Flight Ops QA / IEP (Continuous Auditing and CAPA)"]
    RB["Risk-based IOSA Audit (Risk Profile and Maturity Assessment)"]

    ICAO -->|"Incorporates SARPs"| ISM
    ISM --> ORG
    ISM --> FLT
    ORG -->|"Internal audit, doc control, and SMS standards"| QA
    FLT -->|"Operational procedures, crew training, and safety rules"| QA
    QA -->|"Demonstrates internal conformity and maturity"| RB
```

---

## 3. Deep Dive: Core Structure and Key Provisions

### 3.1 ORG Section: The System Backbone for Flight Ops QA and SMS

The `ORG` section starts with the authority and accountability of the Accountable Executive and designated post-holders, defining quality and safety management obligations that cut across all operational departments (notably FLT, DSP, and MNT).

| `ORG` Core Domain | Key Audit Verification Points | Operational Link to Flight Operations |
|---|---|---|
| Organization and Accountability | Designation of ultimate safety/quality accountability and clear separation between operational execution and oversight roles | Ensures independent checks and balances between the VP Flight Operations and quality/safety assurance functions |
| Documentation and Records Control | Timely distribution of FOM/OM and SOP revisions, removal of obsolete material, and controlled access | Confirms that flight crews access only current, valid procedures and charts on EFBs and in the flight deck |
| Quality Assurance Program | Periodic verification by independent internal auditors against all ISARPs and company manuals, plus rigorous CAPA closure | Detects SOP drift and training record gaps objectively rather than relying solely on self-checks within Flight Ops |
| Safety Management System (SMS) | Hazard identification (SRM), safety assurance (SA), safety data analysis, Management of Change (MOC), and Emergency Response Planning (ERP) | Requires documented pre-implementation risk assessments prior to new fleet introductions, new destinations, or SOP changes |

### 3.2 FLT Section: Flight-Deck-Centered Operating Standards and Verification

The `FLT` section spans the entire operational lifecycle of Flight Operations, structured broadly into management and control, crew qualification and training, line operations and SOPs, and flight safety and equipment programs.

1. Flight Operations Management and Resource Control
   - Requires defined qualifications and duties for Flight Operations post-holders, coordinated Operational Control between flight crews and Flight Dispatchers, adequate pilot staffing, and Flight Time Limitations / Fatigue Risk Management (FTL/FRMS) controls.
2. Crew Qualification, Training, and Checking Standards
   - Audits initial, transition, and recurrent training (or approved EBT/AQP frameworks), simulator (FSTD) and line check documentation, and instructor/evaluator qualification and standardization.
   - Particular scrutiny applies to consistent recurrent completion of abnormal/emergency procedures, Upset Prevention and Recovery Training (UPRT), dangerous goods, and security modules.
3. Flight Deck SOPs and Line Execution
   - Verifies alignment between written manuals and line execution across PF/PM task sharing, briefings, checklist discipline, automation policy, fuel management, adverse weather and Low Visibility Operations (LVO), and Stabilized Approach Criteria.
4. Operational Safety Programs and Data Integration
   - Requires non-punitive Flight Data Analysis Programmes (FDAP) for applicable aircraft weight categories alongside voluntary safety reporting and diagnostic tools such as LOSA where warranted to monitor line risk.

### 3.3 Traditional Checklist IOSA vs. Risk-based IOSA

Historically, IOSA audits checked hundreds of standardized ISARPs uniformly regardless of an airline's fleet size, route network, or operational risk environment. Under `Risk-based IOSA`, the program has shifted toward data-driven, tailored, depth-oriented evaluations.

| Comparison Item | Traditional Checklist IOSA | Risk-based IOSA |
|---|---|---|
| Audit Scope Selection | Applied the identical full pool of ISARPs across every audited carrier | Dynamically tailors priority scope around the carrier's operational profile, regional hazards (such as runway excursions or GPS interference), and prior audit or safety history |
| Assessment Focus | Binary conformity checks centered on documented procedures and sampled compliance records | Evaluates both conformity and system maturity—how effectively core `ORG` and `FLT` processes control real operational risk |
| Auditor Resource Allocation | Distributed audit hours relatively evenly across low-risk and high-risk items | Concentrates auditor time, in-depth interviews, and operational observations (Flight Observation) on high-risk or vulnerable areas |
| Implications for Flight Ops QA | Permitted last-minute document preparation geared toward passing checklists | Cannot be defended without continuous internal data analysis (FDAP, safety reports, internal audits) and a demonstrably active SMS |

---

## 4. Practical Insights: Flight Operations SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 Closing the Gap Between "Documented" and "Implemented"

One of the most frequent audit vulnerabilities in Flight Operations arises when a requirement is thoroughly written in the FOM or Operations Manual ("Documented"), yet evidence of execution breaks down on the line or in training records ("Implemented"). For instance, if the manual prescribes a revised approach briefing sequence but simulator observations or internal audits reveal crews flying legacy habits or carrying unsynchronized EFB revisions, a Finding is triggered immediately.

```mermaid
flowchart LR
    DOC["ISARPs Mapping (Aligning Company Manuals with ORG and FLT)"]
    EXEC["Line and Training Execution (SOPs, Training Records, FDAP)"]
    AUDIT["Internal Flight Ops QA / IEP Audits (Document vs. Reality Cross-Check)"]
    GAP["Finding Identification and Root Cause Analysis (RCA)"]
    CAPA["CAPA Formulation, Implementation, and Effectiveness Verification"]

    DOC --> EXEC
    EXEC --> AUDIT
    AUDIT -->|"Confirmed alignment"| DOC
    AUDIT -->|"Gap detected"| GAP
    GAP --> CAPA
    CAPA -->|"Manual, process, or training revision"| DOC
```

{{< callout type="qms" title="Continuous IOSA Readiness Strategies for Flight Ops QA (IEP)" >}}
1. Replace pre-audit cramming with year-round surveillance: Under `ORG`, the internal QA cycle must run continuously. Within an annual or biennial audit schedule, verify high-exposure `FLT` controls quarterly via operational sampling—including qualification expirations, line check currency, stabilized approach compliance, and EFB revision synchronization.
2. Achieve genuine root cause depth in CAPA: Superficial corrective actions such as "reminded personnel" or "issued briefing bulletin" score poorly in `Risk-based IOSA` maturity evaluations. Effective CAPA isolates system, scheduling, or tooling defects behind procedural omissions and redesigns the underlying workflow.
{{< /callout >}}

{{< callout type="ebt" title="Harmonizing FLT Training Mandates with EBT and CBTA" >}}
The IOSA `FLT` section accommodates both traditional maneuver-based recurrent checking and CAA-approved Evidence-Based Training (EBT) or Advanced Qualification Programs (AQP). By maintaining compliance tracking for mandatory `FLT` modules while linking `Doc 9995 (EBT)` competency ratings and `FDAP` exceedance trends directly to curriculum review minutes, Flight Operations provides compelling proof of data-driven training effectiveness during an audit.
{{< /callout >}}

### 4.2 Common Operational Bottlenecks in IOSA Compliance

{{< callout type="warning" title="Three Common Operational Bottlenecks in Flight Ops Quality and Auditing" >}}
- Bottleneck 1 — Departmental silos across ORG, FLT, DSP, and MNT: When quality teams update policy wording, Flight Ops revises the OM, and Dispatch adjusts flight-planning rules independently, contradictions inevitably surface around shared topics such as fuel policy or MEL restrictions. Mitigation: Mandate a cross-manual consistency check inside every Management of Change (MOC) checklist.
- Bottleneck 2 — Oversight gaps with external Approved Training Organizations (ATOs) and wet-lease partners: Airlines using third-party simulator centers often struggle to prove instructor standardization and end-to-end training record integrity. Mitigation: Schedule recurring on-site ATO quality audits under `ORG` External Service Provider Monitoring rules.
- Bottleneck 3 — Unpreparedness for Risk-based IOSA maturity interviews: Carriers accustomed to paper-only readiness are caught off guard when auditors conducting Flight Observations ask line pilots about top company SMS hazards or safety reporting feedback and receive blank looks. Mitigation: Continuously circulate key operational hazards and closed CAPA outcomes through crew briefings and safety newsletters to keep line awareness aligned.
{{< /callout >}}

---

## 5. Cross-Reference: ICAO, FAA, and IATA

| Comparison Dimension | `IATA IOSA` (`ORG` and `FLT`) | `ICAO Annex 6 Part I` and `Doc 8335` | `FAA AC 120-59B` (IEP) and `AC 120-71B` (SOP) |
|---|---|---|---|
| Normative Standing | Global airline industry audit standard supporting membership and mutual recognition | Binding international Standards and Recommended Practices (SARPs) and State oversight manual | Official FAA guidance for carrier Internal Evaluation Programs (IEP) and flight deck SOP/PM duties |
| Quality and Safety Integration | Integrates QA (conformity auditing) and SMS (risk management) under one `ORG` governance framework | Pairs `Annex 6` quality controls with `Annex 19` SMS under State oversight (`Doc 8335`) | Feeds independent `AC 120-59B` IEP findings into `14 CFR Part 5` SMS Safety Assurance (§ 5.71) |
| Field Verification Method | `FLT` ISARPs document/record audit plus operational and flight deck observations (especially Risk-based IOSA) | AOC certification, renewal, and routine base/line surveillance inspections | Verification of PF/PM cross-monitoring, checklist discipline, and stabilized approach SOPs under `AC 120-71B` |
| Evolution Trajectory | Checklist conformity verification moving toward risk-based system maturity assessment | Compliance-based inspection moving toward performance-based State oversight | Reactive compliance checks moving toward data-driven continuous Safety Assurance and voluntary improvement |

---

## 6. References and Disclaimer

- `IATA IOSA Standards Manual (ISM)` — Section 1: Organization and Management Systems (ORG) and Section 2: Flight Operations (FLT)
- `IATA` — Risk-Based IOSA Program Documentation and Guidance
- `ICAO Annex 6 Part I` — Operation of Aircraft: International Commercial Air Transport — Aeroplanes
- `ICAO Doc 8335` — Manual of Procedures for Operations Inspection, Certification and Continued Surveillance
- `FAA AC 120-59B` — Internal Evaluation Programs

> Disclaimer: This article is an original training and operational reference synthesized from publicly available IATA IOSA structural concepts and aviation quality management principles. For formal audit preparation and ISARPs conformity mapping, always consult the current effective edition of the official `IATA IOSA Standards Manual (ISM)` and applicable revision bulletins.
