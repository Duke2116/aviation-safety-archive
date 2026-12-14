---
title: "ICAO Doc 8335 & Annex 6 Part I: Flight Operations Quality Assurance (QA), Operational Control, and Continued Surveillance"
date: 2026-12-14T04:30:00-05:00
weight: 12
draft: false
categories:
  - "qms-quality"
tags:
  - "ICAO"
  - "Doc 8335"
  - "Annex 6"
  - "Flight Ops QA"
  - "AOC"
  - "Operational Control"
  - "Compliance Monitoring"
summary: "A technical overview of ICAO Doc 8335 (Sixth Edition) and Annex 6 Part I covering Air Operator Certificate (AOC) certification, Operational Control, Flight Safety Documents Systems, Flight Ops Quality Assurance (compliance monitoring), and State continued surveillance."
doc_ref: "ICAO Doc 8335 & Annex 6 Part I"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

To conduct commercial air transport safely, an airline cannot rely solely on forward-looking risk management under an `Annex 19` SMS—it must first maintain a rigorous operational quality foundation that designs, updates, and verifies adherence to standards and procedures. `ICAO Annex 6 Part I` (Operation of Aircraft — International Commercial Air Transport — Aeroplanes) establishes the binding international operational standards for commercial airlines, while `ICAO Doc 8335` (Manual of Procedures for Operations Inspection, Certification and Continued Surveillance, Sixth Edition, 2022) details how States certificate and continuously oversee Air Operator Certificate (`AOC`) holders, as well as the organizational structure, operational control, quality assurance (`QA`), and documentation systems an operator must sustain.

| Core Pillar | Source Reference | Key Meaning for Flight Operations |
|---|---|---|
| AOC Certification and Continued Oversight | `ICAO Doc 8335` (Parts I–V) | Evaluates an airline's organization, staffing, manuals, training, and operational control across a five-phase certification process followed by ongoing surveillance |
| Operational Control | `Annex 6 Part I Ch. 4` & `Doc 8335 Part II` | Defines authority and accountability for initiating, continuing, diverting, or terminating a flight across the operator, Pilot-in-Command (`PIC`), and Flight Operations Officer (`FOO`) |
| Flight Safety Documents System | `Annex 6 Part I Ch. 3` | Ensures `OM`, `MEL`, `QRH`, and route/airport briefings remain consistent, current, and structured around human factors readability |
| Flight Ops Quality System (QA) | `Doc 8335` & `Annex 6` Interface | Independently audits conformance with regulations, manuals, and SOPs, tracking Corrective and Preventive Actions (`CAPA`) to closure |

{{< callout type="summary" title="3-Point Executive Takeaways" >}}
1. `ICAO Doc 8335` and `Annex 6 Part I` define the foundational pillars of airline Flight Operations: Air Operator Certification (`AOC`), Operational Control, and the Flight Safety Documents System.
2. Flight Operations Quality Assurance (Compliance Monitoring) independently verifies that line operations conform to approved manuals and regulations—anchoring the baseline so risk-based SMS processes remain sound.
3. Holding an `AOC` is not a one-time license; it is a dynamic qualification continuously validated through internal `QA` audits and Civil Aviation Authority (`CAA`) surveillance including base, ramp, and en-route inspections.
{{< /callout >}}

---

## 2. Regulatory Context

While `Annex 6 Part I` sets the international `SARPs` that commercial air carriers must satisfy, `Doc 8335` serves as the procedural manual translating those standards into field execution for both `CAA` inspectors and airlines—spanning the five-phase `AOC` process, Flight Operations management structure, surveillance programs, and leasing/`Article 83 bis` oversight. Across industry operations, this framework maps directly to `IATA IOSA` (`ORG` and `FLT`) audit standards and the FAA's Internal Evaluation Program (`IEP`, `AC 120-59B`).

```mermaid
flowchart TD
    ANNEX6["ICAO Annex 6 Part I (Commercial Air Transport SARPs)"]
    DOC8335["ICAO Doc 8335 Sixth Edition (Certification and Surveillance Manual)"]

    subgraph StateOversight["State CAA Oversight Axis"]
        CERT["Part III: Five-Phase AOC Certification"]
        SURV["Part IV: Continued Surveillance (Base, Ramp, En-Route)"]
        LEASE["Part V: Leasing, Charter, Article 83 bis, Foreign Ops"]
    end

    subgraph AirlineOps["Airline Flight Ops Quality and Control Axis"]
        OPSCTRL["Operational Control (Operator, PIC, FOO)"]
        DOCSYS["Flight Safety Documents System (OM, SOP, MEL, QRH)"]
        OPSQA["Flight Ops QA System (Compliance Monitoring and CAPA)"]
        SMS["Annex 19 SMS and FDAP Integration"]
    end

    ANNEX6 --> DOC8335
    DOC8335 --> StateOversight
    ANNEX6 --> AirlineOps
    CERT -->|"AOC and OpSpecs Issuance"| OPSCTRL
    SURV -->|"External Findings and Enforcement"| OPSQA
    OPSQA <-->|"Conformance Audits vs. Risk Validation"| SMS
```

---

## 3. Core Structure and Technical Deep Dive

### 3.1 The Five Parts of ICAO Doc 8335 (Sixth Edition)

| Part | Title | Core Scope and Flight Operations Interface |
|---|---|---|
| Part I | The State Safety Oversight System | State oversight obligations under the Chicago Convention, `CAA` legal/organizational baseline, and Flight Operations Inspector (`FOI`) qualification and training |
| Part II | The Commercial Air Transport Operator | Operator accountability for safety and compliance, key postholders (Accountable Manager, Director of Flight Operations, Chief Pilot), operational control, and internal QA/SMS governance |
| Part III | The Air Operator Certification Process | Five-phase `AOC` certification (1. Pre-application -> 2. Formal application -> 3. Document evaluation -> 4. Demonstration and inspection -> 5. Certification and `OpSpecs` issuance) plus amendment workflows |
| Part IV | Continuing Safety Oversight of the Operator by the State | Post-certification surveillance program (base inspections, ramp checks, flight deck en-route inspections, training organization audits) and corrective/enforcement policies |
| Part V | Lease, Charter and Interchange Operations, and Foreign Operator Surveillance | Division of safety oversight during wet/dry leases, charters, and codeshares; delegation of duties via `Article 83 bis` agreements; ramp surveillance of foreign operators |

### 3.2 Core Quality and Operational Control Provisions in Annex 6 Part I

1. Operational Control (Chapter 4)
   - Authority over the initiation, continuation, diversion, or termination of a flight rests with the operator and is exercised through approved supervision systems involving the Pilot-in-Command (`PIC`) and, where applicable, a licensed Flight Operations Officer/Dispatcher (`FOO`).
   - From a Flight Ops QA perspective, audits must verify that shared responsibility and cross-check handoffs between `PIC` and `FOO` remain unbroken and traceable whenever flight plans, fuel figures, weather, `MEL` items, or `NOTAM`s change.

2. Flight Safety Documents System (Chapter 3)
   - `Annex 6 Part I` Chapter 3 requires operators to maintain an integrated Flight Safety Documents System supporting operational personnel.
   - Beyond passive storage, documentation must apply Human Factors principles so flight crews and dispatchers can locate and apply critical procedures rapidly and accurately (e.g., structured `OM` Parts A/B/C/D, controlled `EFB` revision cycles, and strict synchronization to eliminate conflicts between `OEM` `FCOM` updates and company `OM` text).

3. Coexistence of the Quality System and SMS
   - Traditional Flight Ops Quality Assurance (Compliance Monitoring) asks, "Are we operating 100% in conformance with regulations and approved manuals?" Meanwhile, an `Annex 19` SMS asks, "Even when manuals are followed, do residual operational risks remain adequately controlled?"
   - `Doc 8335` treats an operator's internal capability to audit compliance independently and drive `CAPA` closure as a primary criterion in both initial `AOC` certification and continued oversight.

---

## 4. Operational Insights: Flight Ops SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 Integrating Flight Ops QA, State Surveillance, and SMS

An airline's Flight Ops QA organization acts as the internal first line of defense—detecting non-conformances and correcting systemic root causes before a `CAA` inspector or `IOSA` auditor arrives.

```mermaid
flowchart LR
    STD["Regulations, OpSpecs, and Manuals (OM, SOP)"]
    OPS["Line Flight Ops and Operational Control (PIC, FOO)"]
    QA["Internal Flight Ops QA Audits (Line, Docs, Training, Records)"]
    CAA["State Surveillance (CAA Base, Ramp, En-Route Checks)"]
    FIND["Non-Conformance Finding (Regulatory or Procedural Deviation)"]
    RCA["Root-Cause Analysis (Ambiguous Docs, Bottlenecks, Training Gaps)"]
    CAPA["CAPA Execution (Manual Revision, EBT Update, SRM Input)"]

    STD --> OPS
    OPS --> QA
    OPS -.->|"External Sampling"| CAA
    QA --> FIND
    CAA --> FIND
    FIND --> RCA --> CAPA --> STD
```

### 4.2 Connecting QA Execution with SMS and EBT/CBTA

{{< callout type="qms" title="Four Core Audit Focus Areas for Flight Ops QA" >}}
1. Operational Control Integrity: Verify that preflight briefings, Dispatch Releases, minimum fuel and diversion decisions, and `MEL` applications strictly match `Annex 6` and company `OM` requirements.
2. Document System Synchronization: Confirm that `OEM` `FCOM`/`QRH` revisions, charting provider updates (Jeppesen/LIDO), `EFB` database expiration controls, and internal SOPs stay aligned without conflicting guidance.
3. Crew Qualification and Currency Controls: Audit whether scheduling systems automatically block assignments when type ratings, instrument/night currency, special airport qualifications (`CAT II/III`, `RNP AR`, `ETOPS`), or Flight Time Limitations (`FTL`) lapse.
4. CAPA Effectiveness Verification: Conduct follow-up audits confirming that past findings produced genuine operational corrections on the flight deck and in dispatch rather than superficial paperwork closures.
{{< /callout >}}

{{< callout type="insight" title="Resolving Apparent Friction Between QA (Compliance) and SMS (Risk)" >}}
When QA audits uncover crews repeatedly deviating from a specific SOP, a narrow compliance mindset stops at "non-compliance—issue reminder or retrain." A mature Flight Operations organization instead routes that QA pattern into `SRM` and Human Factors analysis to ask why competent crews struggle to execute the procedure (for example, excessive checklist and radio workload compressed just before the 1,000 ft stabilization gate) and redesigns the SOP itself.
{{< /callout >}}

{{< callout type="ebt" title="Assuring Training Quality in EBT and CBTA Programs" >}}
`Doc 8335` oversight explicitly covers crew training programs, Flight Simulation Training Device (`FSTD`) qualification, and instructor/examiner (`TRI`/`TRE`) standardization. As airlines transition from legacy checking to `EBT` (`Doc 9995`) or `CBTA` (`Doc 9868`), Flight Ops QA performs Training Quality Assurance—independently auditing instructor calibration, training record integrity, and consistent Observable Behavior (`OB`) grading adherence.
{{< /callout >}}

{{< callout type="warning" title="Closing Blind Spots in Leased, Codeshare, and Outsourced Ops" >}}
Aircraft leasing (wet and dry leases) and outsourced functions generate so many operational audit failures that `Doc 8335` devotes Part V exclusively to them. Regardless of whether an `Article 83 bis` transfer agreement is in place, ambiguity over `MEL` standards, cockpit document language, continuing airworthiness interfaces, or operational control authority creates severe safety gaps. Pre-entry Management of Change (`MOC`) and pre-induction `QA` audits are mandatory safeguards.
{{< /callout >}}

---

## 5. ICAO, FAA, and IATA Cross-Reference

| Comparison Dimension | ICAO `Doc 8335` & `Annex 6 Part I` | FAA `14 CFR Part 121` & `AC 120-59B` (`IEP`) | IATA `IOSA` (`ORG` & `FLT`) |
|---|---|---|---|
| Certification and Baseline Rules | `Doc 8335 Part III` (5-phase `AOC`) + `Annex 6 Part I` (operational standards) | `14 CFR Part 119` (certification) + `Part 121` (flag/domestic) + `FAA Order 8900.1` (`FSIMS`) inspector guidance | `IOSA Standards Manual (ISM)`: standardizes global operational and quality audits via `ISARPs` |
| Operational QA Architecture | Quality system and compliance monitoring verifying ongoing regulatory conformance | `FAA AC 120-59B`: Internal Evaluation Program (`IEP`) assessing both regulatory compliance and system effectiveness | Requires `ORG 2`/`ORG 3` quality assurance programs and comprehensive `FLT` conformance auditing |
| Documentation & Operational Control | `Annex 6 Ch. 3` Flight Safety Documents System; `Ch. 4` Operational Control (Operator, `PIC`, `FOO`) | `Part 121` manual requirements and joint `PIC`/Dispatcher responsibility for Dispatch/Flight Release | `FLT 1` operational control/dispatch standards and `FLT 2`/`ORG` document control requirements |
| Surveillance and Renewal | `Doc 8335 Part IV`: State continued surveillance program | Risk-targeted surveillance under FAA Safety Assurance System (`SAS`) | Transitioning from fixed two-year cycles to Risk-Based `IOSA` (`RBI`) |

---

## 6. References

- `ICAO Doc 8335` — Manual of Procedures for Operations Inspection, Certification and Continued Surveillance (Sixth Edition, 2022)
- `ICAO Annex 6 Part I` — Operation of Aircraft — International Commercial Air Transport — Aeroplanes
- `ICAO Annex 19` — Safety Management (SMS integration)
- `FAA AC 120-59B` — Air Carrier Internal Evaluation Programs / `IATA IOSA Standards Manual (ISM)`

> Note: In full compliance with ICAO copyright, this article reproduces no original ICAO text and instead presents an original technical synthesis of `Doc 8335` and `Annex 6 Part I` for Flight Operations QA, operational control, and surveillance study. Consult national civil aviation regulations and official ICAO publications for formal `AOC` certification and audit preparation.
