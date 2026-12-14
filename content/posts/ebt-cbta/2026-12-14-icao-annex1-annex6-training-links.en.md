---
title: "ICAO Annex 1 & Annex 6 Part I: Legal SARPs Foundation for CBTA, EBT, and FDAP"
date: 2026-12-14T07:15:00-05:00
weight: 23
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Annex 1"
  - "Annex 6 Part I"
  - "SARPs"
  - "EBT"
  - "FDAP"
  - "MPL"
summary: "A comprehensive synthesis of ICAO Annex 1 (Personnel Licensing: MPL and CBTA in Chapter 2 and Appendix 3) and Annex 6 Part I (Operation of Aircraft: Chapter 3 mandatory FDAP and Chapter 9 flight crew training/EBT approval basis), establishing the top-level SARPs foundation for Doc 9868, 9995, 10000, and 10011."
doc_ref: "ICAO Annex 1 & Annex 6 Part I"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

Manuals and procedures such as `Doc 9868 (CBTA)`, `Doc 9995 (EBT)`, `Doc 10011 (UPRT)`, and `Doc 10000 (FDAP)` do not stand as isolated rulebooks; they derive their legal authority and State compliance mandates from the top-level Standards and Recommended Practices (`SARPs`) in `ICAO Annex 1 (Personnel Licensing)` and `ICAO Annex 6 Part I (Operation of Aircraft — International Commercial Air Transport)`.

| Dimension | ICAO Annex 1 (Personnel Licensing) | ICAO Annex 6 Part I (Operation of Aircraft) |
|---|---|---|
| Regulated Entities | Individual licensing (pilot licenses/ratings, ATO approvals, instructor/evaluator standards) | Commercial air transport operators (AOC holders): operational control, safety programs, and crew training |
| CBTA & EBT Basis | Chapter 2 (`2.5`) Multi-crew Pilot Licence (`MPL`) and `Appendix 3` competency-based CBTA criteria | Chapter 9 (`9.3`) Flight Crew Training Programme (including UPRT) and (`9.4.4`) Proficiency Checks — enabling EBT as an alternative means |
| Data & SMS Basis | PANS-TRG (`Doc 9868`) aligned training records and competency verification | Chapter 3 (`3.3`, e.g., `3.3.2`) mandatory Flight Data Analysis Programme (`FDAP`) for aircraft > 27,000 kg MTOM, linked to Annex 19 SMS |
| State Implementation | Contracting States transpose SARPs into national regulations to license pilots and approve ATOs | Civil Aviation Authorities oversee AOC holders' recurrent training, EBT, and FDAP compliance |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. `ICAO Annex 1` codified Competency-Based Training and Assessment (`CBTA`) into international aviation law from the initial licensing stage through the Multi-crew Pilot Licence (`MPL`) and Approved Training Organization (`ATO`) framework.
2. `ICAO Annex 6 Part I` requires AOC operators to maintain flight crew training (`9.3`) and periodic proficiency checks (`9.4.4`), providing the statutory basis to adopt `EBT (Doc 9995)` as an alternative means of compliance.
3. Simultaneously, `Annex 6 Part I` Chapter 3 (`3.3`) mandates a non-punitive `FDAP` for heavy transport aircraft (traditionally > 27,000 kg MTOM), deliberately wiring line safety telemetry (Chapter 3) into evidence-based crew training (Chapter 9) inside one treaty structure.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

Under the Chicago Convention, `SARPs` represent the highest tier of technical standards that Contracting States must implement (Standards) or endeavor to implement (Recommended Practices) within domestic law. While `Annex 1` and `Annex 6 Part I` establish what is mandatory ("What"), `PANS-TRG (Doc 9868)` specifies common execution procedures ("How in general"), and `Doc 9995`, `Doc 10000`, and `Doc 10011` supply specialized implementation guidance.

```mermaid
flowchart TD
    CONV["Chicago Convention"]
    ANN1["ICAO Annex 1 (Licensing, Ch. 2, Appendix 3 MPL/CBTA)"]
    ANN6["ICAO Annex 6 Part I (Commercial Ops, Ch. 3 FDAP, Ch. 9 Training/Checks)"]
    ANN19["ICAO Annex 19 (Safety Management and SDCPS Integration)"]
    DOC9868["ICAO Doc 9868 PANS-TRG (CBTA Procedures)"]
    GUIDES["Guidance Manuals: Doc 9995 (EBT), Doc 10011 (UPRT), Doc 10000 (FDAP)"]
    STATE["National Regulations and AOC / ATO Approvals (MOLIT, EASA, FAA)"]

    CONV --> ANN1
    CONV --> ANN6
    CONV --> ANN19
    ANN1 --> DOC9868
    ANN6 --> DOC9868
    ANN6 --> GUIDES
    ANN19 --> GUIDES
    DOC9868 --> GUIDES
    GUIDES --> STATE
```

---

## 3. Core Architecture and Deep-Dive Review

### 3.1 ICAO Annex 1: Statutory Basis for CBTA Licensing

Although `Annex 1` historically relied on cumulative flight hours across the PPL–CPL–ATPL progression, it introduced a landmark shift to open a competency-driven pathway suited to modern multi-crew airline flight decks.

| Annex 1 Key Provision / Appendix | Core Content | Flight Operations & Training Significance |
|---|---|---|
| Chapter 1 Definitions & General Rules | Defines Competency, Threat and Error Management (TEM), and Approved Training Organization (ATO) | Embeds TEM and systematic quality assurance across all licensing tiers |
| Chapter 2 (`2.5`) Multi-crew Pilot Licence (MPL) | Competency-based license qualifying pilots to serve as co-pilot in multi-crew turbine airliners | Allows structured FSTD and multi-crew CRM/TEM progression instead of raw solo hour accumulation |
| `Appendix 3` (MPL Issue Requirements) | Defines Core, Basic, Intermediate, and Advanced phases plus mandatory Competency Units | Requires demonstration of both PF and PM roles aligned with `Doc 9868` standards |
| `Appendix 2` (ATO Approval) | Mandates Quality Assurance (QMS) and Safety Management (SMS) inside ATOs | Provides legal authority to audit affiliated or in-house training centers on quality and safety data |

### 3.2 ICAO Annex 6 Part I: Coupling Chapter 3 (FDAP) and Chapter 9 (Training & EBT)

For airline Flight Operations, `Annex 6 Part I` forms a closed regulatory safety-and-training loop by pairing two pivotal chapters:

| Annex 6 Part I Provision | Mandatory Requirement | EBT, CBTA, and Data Linkage Mechanism |
|---|---|---|
| Chapter 3 (`3.3`) Flight Data Analysis Programme (FDAP) | Operators of aeroplanes exceeding `27,000 kg` MTOM must maintain a non-punitive `FDAP` within their SMS (with newer provisions extending to > 20,000 kg newly manufactured aircraft) | Quantitative exceedance and trend data feed directly into EBT scenario selection as objective evidence |
| Chapter 9 (`9.3`, e.g., `9.3.1`) Flight Crew Training Programmes | Requires authority-approved ground and flight training covering initial, conversion, recurrent, CRM, abnormal/emergency, human performance, and UPRT | Statutory vehicle incorporating `Doc 9995 (EBT)` and `Doc 10011 (UPRT)` into airline recurrent curricula |
| Chapter 9 (`9.4.4`) Pilot Proficiency Checks | Mandates periodic proficiency verification (typically twice within 12 months) to confirm operational competence | Top-level legal benchmark satisfied when transitioning from legacy checks to EBT `EVAL`-centered programs |

> [!NOTE]
> While broad SMS provisions migrated from `Annex 6` into `Annex 19 (Safety Management)` upon its creation, airline-specific operational safety pillars—specifically `FDAP` (`3.3`), crew training (`9.3`), and proficiency checks (`9.4.4`)—remain anchored in `Annex 6 Part I` as core AOC oversight items.

### 3.3 Regulatory Conversion: From SARPs to Airline EBT Approval

International SARPs alone do not authorize an airline to switch unilaterally to EBT or CBTA. The State of the Operator must incorporate an Alternative Means of Compliance pathway into domestic rules, and the operator must submit four core elements for approval:

```mermaid
flowchart LR
    SARP["ICAO Annex 1 and Annex 6 Part I (SARPs)"]
    NAT["National Aviation Rules (EASA Part-ORO, FAA AQP, National Standards)"]
    AOC_PKG["Airline EBT/CBTA Package: ACM (9868) + Modules (9995) + IRR + FDAP Link"]
    APPROVAL["Authority Approval (OpSpecs / Training Manual) and Ongoing Oversight"]

    SARP --> NAT --> AOC_PKG --> APPROVAL
```

1. Documented Adapted Competency Model (ACM) and grading criteria (`Doc 9868`).
2. Three-phase EBT modules and aircraft-generation topic matrices (`Doc 9995`).
3. Instructor qualification criteria and Inter-Rater Reliability (IRR) calibration governance.
4. Active safety-training feedback workflow channeling `FDAP` (`Annex 6 Ch. 3`) and safety reports into future EBT topics.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA Alignment

### 4.1 Core Operational Takeaway: Never Silo Chapter 3 From Chapter 9

Inside many airlines, Safety manages `Annex 6 Chapter 3 (FDAP/SMS)` while Flight Training separately administers `Annex 6 Chapter 9 (Crew Training and Checks)`. Yet the ICAO framework explicitly relies on Chapter 3 telemetry feeding Chapter 9 instruction:

1. Non-Punitive FDAP Protection (`Annex 6` & `Annex 19 Appendix 3`): Protecting flight data from disciplinary misuse preserves pilot trust and data validity.
2. Non-Punitive EBT Diagnostics (`Doc 9995`): `EVAL` and training scores must likewise serve as preventive assets identifying fleet-wide vulnerabilities (such as `WLM` drops at specific airports) rather than punitive scorecards.
3. Integrated Governance: Seating the EBT curriculum lead on Safety's monthly FDAP trend committee—and surfacing quarterly EBT competency trends on the SMS Safety Assurance dashboard—realizes the full intent of Annex 6.

{{< callout type="insight" title="The Strongest Audit Narrative for Regulators and IOSA" >}}
When national inspectors or `IATA IOSA` auditors ask why an airline replaced legacy maneuver checks with EBT or prioritized a particular simulator scenario, linking `Annex 6 Ch. 9 (9.3/9.4.4)` authority directly with `Annex 6 Ch. 3 (FDAP)` exceedance trends and `EBT` competency metrics delivers an airtight, evidence-based compliance defense.
{{< /callout >}}

{{< callout type="qms" title="Dual Compliance and Effectiveness Audits Under Flight Ops QA (IEP)" >}}
Flight Operations QA should audit `Annex 6 Part I` obligations across two complementary layers:
- Compliance: Did every crew member complete mandated `9.3` topics (UPRT, CRM, emergency evacuation) and `9.4.4` proficiency validations within statutory deadlines?
- Effectiveness: Is that training measurably reducing line risks captured under `3.3` FDAP (unstable approaches, runway excursion precursors, altitude deviations)?
{{< /callout >}}

{{< callout type="ebt" title="Bridging Initial Licensing (Annex 1) and Recurrent Training (Annex 6)" >}}
New First Officers entering airlines from `MPL` or `CBTA` programs (`Annex 1`) are already fluent in the nine pilot competencies and Observable Behaviours. Maintaining that exact `Doc 9868` framework across Type Rating and recurrent EBT (`Annex 6 Ch. 9`) accelerates onboarding and improves debriefing receptiveness.
{{< /callout >}}

### 4.2 Three Regulatory & Operational Bottlenecks During Transition

{{< callout type="warning" title="Three Bottlenecks When Implementing Annex 1 / Annex 6 EBT & CBTA" >}}
- Bottleneck 1 — Regulatory lag between ICAO SARPs and national laws: Even when ICAO endorses EBT and CBTA, outdated domestic regulations tied to legacy hours and maneuver lists force operators into complex exemption or trial-program negotiations.
- Bottleneck 2 — Cross-border validation across wet-leases, codeshares, and subsidiaries: Differences in proficiency check documentation between EBT-approved operators and legacy-check jurisdictions require proactive mutual-recognition agreements.
- Bottleneck 3 — Over-restrictive data walls between FDAP and Training: Misinterpreting `Annex 6 Ch. 3` de-identification rules to block all statistical sharing with Training leaves `Ch. 9` EBT blind to real airline risks. Formal data-sharing protocols stripping personal identifiers resolve the impasse cleanly.
{{< /callout >}}

---

## 5. ICAO · FAA · IATA Cross-Reference

| Comparison Item | ICAO `Annex 1` & `Annex 6 Part I` | FAA `14 CFR Part 61 / Part 121 (Subpart N·O·Y)` | IATA `IOSA ISM (FLT)` |
|---|---|---|---|
| Legal Standing | International Standards and Recommended Practices (SARPs) | Binding U.S. Federal Aviation Regulations | Global airline industry safety and quality audit standards (ISARPs) |
| Initial Competency Licensing | `Annex 1` 2.5 & Appendix 3 (`MPL` / CBTA) | Primarily Part 61/141 hour-and-maneuver based, with select curriculum-based pathways | Verifies training organization approvals and initial crew qualification compliance |
| Airline Recurrent Training & EBT | `Annex 6 Part I` 9.3 & 9.4.4 (basis for EBT approval) | `14 CFR Part 121 Subpart Y` (`AC 120-54A` AQP) or traditional Subpart N/O | `FLT 2` specifies audit standards covering both traditional and EBT/AQP programs |
| Flight Data Analysis (FDAP/FOQA) | `Annex 6 Part I` Chapter 3 (`3.3`, mandatory > 27,000 kg) | `14 CFR Part 13` / `AC 120-82` (voluntary FOQA with statutory data protections) | `FLT 3` / `ORG` mandate non-punitive `FDAP` integrated with SMS |

---

## 6. References and Notes

- `ICAO Annex 1` — Personnel Licensing (Chapter 2, `2.5` Multi-crew Pilot Licence, Appendix 2 & Appendix 3)
- `ICAO Annex 6 Part I` — Operation of Aircraft — International Commercial Air Transport — Aeroplanes (Chapter 3 Safety Management / FDAP, Chapter 9 Aeroplane Flight Crew)
- `ICAO Doc 9868` — PANS-TRG / `ICAO Doc 9995` — Manual of Evidence-based Training / `ICAO Doc 10011` — UPRT / `ICAO Doc 10000` — FDAP
- `ICAO Annex 19` — Safety Management / `IATA IOSA` Standards Manual (ISM — FLT)

> Note: This article is an educational synthesis summarizing the SARPs structure of `ICAO Annex 1` and `Annex 6 Part I` from an operational training and safety-data integration perspective. Because Contracting States may implement ICAO SARPs with notified national differences, always verify compliance against the latest official ICAO Annexes and applicable national aviation authority regulations.
