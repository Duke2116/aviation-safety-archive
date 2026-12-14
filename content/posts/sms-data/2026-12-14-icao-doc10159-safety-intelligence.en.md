---
title: "ICAO Doc 10159 (Safety Intelligence Manual): Transforming Raw Data into Safety Intelligence"
date: 2026-12-14T05:30:00-05:00
weight: 16
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 10159"
  - "Safety Intelligence"
  - "Annex 19"
  - "SDCPS"
  - "Data Fusion"
  - "Decision-Making"
summary: "Based on ICAO Doc 10159 (Safety Intelligence Manual, 1st Ed., 2025) and Annex 19 Amendment 2, this post examines maturity models and fusion governance for converting fragmented flight safety data into safety information and actionable safety intelligence."
doc_ref: "ICAO Doc 10159"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

ICAO `Doc 10159` (Safety Intelligence Manual, 1st Edition published in 2025) is the dedicated guidance manual supporting the enhanced Safety Intelligence and Safety Data Collection and Processing Systems (SDCPS) provisions introduced in `ICAO Annex 19` Amendment 2. Expanding concepts previously dispersed across sections of `Doc 9859` (Safety Management Manual) into a standalone operational reference, `Doc 10159` shows civil aviation authorities (under SSP) and operators (under SMS) how to move beyond passive compliance archiving toward intelligence-driven operational and executive decision-making.

| Progression Stage | Definition and State | Flight Operations Examples |
|---|---|---|
| Safety Data | Unprocessed raw facts, measurements, report records, and observation logs | Raw QAR flight parameter files, unedited pilot safety report narratives, raw LOSA checklists, IEP audit worksheets |
| Safety Information | Cleaned, categorized, and contextualized data structured for interpretation | Monthly unstabilized approach rates by airport, TEM threat frequency tables by fleet and phase, exceedance-to-report mapping summaries |
| Safety Intelligence | Integrated multi-source insights predicting systemic risk and guiding optimal decisions | Actionable judgment adjusting SOPs, airport briefings, and EBT scenarios concurrently after identifying elevated delayed go-around risk under specific seasonal weather and ATC patterns |

{{< callout type="summary" title="3-Point Key Takeaways" >}}
1. Issued in 2025 to support `Annex 19 Amendment 2` (Chapter 5), `ICAO Doc 10159` formalizes the shift from compliance-focused data collection to performance-based, intelligence-driven safety management.
2. Its central engine is the "Safety Data to Safety Information to Safety Intelligence" pipeline, breaking down departmental silos across FDAP, voluntary reporting, LOSA, audits, and weather feeds to build a multi-dimensional risk picture.
3. Organizational capability is judged not by raw data volume, but by integration maturity, leadership commitment to evidence-based decisions, and closed-loop verification of corrective effectiveness.
{{< /callout >}}

---

## 2. Regulatory Context

`ICAO Doc 10159` directly supports `Annex 19` (specifically Chapter 5 on the Development of Safety Intelligence and SDCPS protections). While `Doc 9859 (SMM)` establishes overarching SMS governance and SRM/SA workflows, `Doc 10159` focuses deeply on the analytical bloodstream inside the SMS: data pipelines, multi-source fusion, visualization, and intelligence maturity.

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 Amendment 2 (Chapter 5: Safety Intelligence and SDCPS)"]
    DOC9859["ICAO Doc 9859 (SMM: SMS Governance and SRM/SA)"]
    DOC10159["ICAO Doc 10159 (Safety Intelligence Manual, 2025)"]

    subgraph Inputs["Cross-Domain Operational Data Sources (Breaking Silos)"]
        FDAP["Doc 10000 FDAP (Quantitative Flight Data)"]
        LOSA["Doc 9803 LOSA (Flight Deck TEM Observations)"]
        REP["Voluntary and Mandatory Reports (ASAP and MOR)"]
        QA["IOSA / IEP Flight Ops Audits and EBT Training Data"]
    end

    ANNEX19 -->|"Regulatory mandate and protection rules"| DOC10159
    DOC9859 <-->|"Complementary SMS and data engine"| DOC10159
    FDAP --> DOC10159
    LOSA --> DOC10159
    REP --> DOC10159
    QA --> DOC10159
```

---

## 3. Deep Dive: Core Structure and Key Provisions

### 3.1 The Safety Data → Safety Information → Safety Intelligence Pipeline

Accumulating larger databases does not automatically improve safety. `Doc 10159` defines a three-stage conversion architecture with explicit governance at each transition so raw inputs evolve into decisive operational action.

```mermaid
flowchart LR
    SD["1. Safety Data Capture (SDCPS): FDAP, Reports, Audits, Training, Weather"]
    PROC["Cleansing, Standardization, De-Identification, Common Taxonomy Mapping"]
    SI["2. Safety Information: Trend Analysis, Cross-Referencing, Contextualization"]
    INTEL["3. Safety Intelligence: Predictive Risk Detection, Prioritization, Dashboards"]
    DEC["Leadership and Flight Ops Decisions (SOPs, Route Rules, EBT Updates)"]
    LOOP["Closed-Loop Feedback (Post-Action Residual Risk and Effectiveness Check)"]

    SD --> PROC
    PROC --> SI
    SI --> INTEL
    INTEL --> DEC
    DEC --> LOOP
    LOOP -->|"Validated indicators fed back"| SD
```

### 3.2 Moving Beyond Conformity to Maturity Assessment

The defining philosophical shift in `Doc 10159` is moving evaluation away from "Did the organization tick all regulatory boxes (Conformity)?" toward "How maturely does its safety intelligence engine inform real decisions (Maturity)?"

| Maturity Dimension | Initial / Siloed Stage | Mature / Intelligence-Driven Stage |
|---|---|---|
| Data Integration | Flight Ops (FDAP), Safety (reports), Quality (IEP/IOSA), and Training (EBT) store metrics in separate spreadsheets using incompatible terms | Unified SDCPS environment with a common taxonomy automatically cross-links heterogeneous streams by flight, airport, fleet, and hazard |
| Analytical Approach | Reactive, lagging monthly counts summarizing past incidents and exceedance totals | Proactive and predictive analytics combining normal-flight baselines, environmental context (weather/ATC), and human factors cues |
| Decision Culture | Key operational choices rely primarily on executive intuition or minimum regulatory thresholds | Safety Review Boards (SRB) and Flight Operations allocate resources, route policies, and training budgets using fused intelligence dashboards |
| Feedback Loops | Action items are marked closed as soon as corrective paperwork is filed | Leading Safety Performance Indicators (SPIs) and line data are tracked for months post-action to verify sustained risk reduction |

### 3.3 Multi-Source Data Fusion and Privacy Governance

Combining disparate datasets introduces acute de-identification challenges. Even when individual datasets are stripped of crew names, joining FDAP telemetry with voluntary safety reports and crew rostering (fatigue) schedules can enable indirect re-identification—known as the Mosaic Effect. `Doc 10159` requires strict Role-Based Access Control (RBAC) and aggregation boundaries so analytical insight grows without eroding `Annex 19` data protection or Just Culture boundaries.

---

## 4. Practical Insights: Flight Operations SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 Building a "Single Source of Truth" in Flight Operations

Across many airlines, a single issue such as unstabilized approaches generates disconnected narratives: Safety tracks voluntary report counts, the FDAP team tracks 1,000 ft gate exceedances, and Training tracks simulator re-evaluation rates. Applying `Doc 10159` creates a unified Flight Operations intelligence view anchored on shared operational keys—airport, approach procedure, aircraft type, and flight phase—combining FDAP, voluntary reports, LOSA/IEP, and EBT data.

{{< callout type="insight" title="Illustrative Operational Safety Intelligence Fusion Scenario" >}}
1. Signal detection (FDAP): Over three months, descent-rate exceedances and delayed flap configurations spike on Runway 12 at a specific international destination.
2. Context recovery (Voluntary Reports and LOSA): Pilot reports and LOSA narratives reveal frequent late visual/short-approach clearances and runway swaps by local ATC, driving acute flight deck automation-reprogramming workload.
3. Quality and training cross-check (QA and EBT): Flight Ops QA identifies missing high-energy approach advisories in the airport briefing chart, while Training confirms recent EBT modules under-represented high-altitude "slam dunk" short approaches.
4. Intelligence-driven integrated action: Management updates airport briefing notes (QA), clarifies go-around triggers for late visual transitions (SOP), and inserts targeted EBT scenarios (Training)—then verifies falling FDAP exceedance rates three months later (Closed-Loop).
{{< /callout >}}

{{< callout type="qms" title="Strategic Synergy with Flight Ops QA (IEP/IOSA) and EBT/CBTA" >}}
1. Optimizing Risk-based IOSA and IEP audit targeting: Direct internal IEP audit capacity toward the high-risk routes, fleets, and procedures flagged by the intelligence dashboard, turning quality assurance into genuine risk-based assurance.
2. Advancing tailored EBT evidence: While `ICAO Doc 9995 (EBT)` anchors baseline curricula on global safety data, evolving toward operator-tailored EBT demands reliable internal intelligence. A mature `Doc 10159` framework dramatically sharpens the operational relevance of in-house EBT scenarios.
{{< /callout >}}

### 4.2 Common Operational Bottlenecks in Safety Intelligence Rollout

{{< callout type="warning" title="Three Bottlenecks in Building Safety Intelligence" >}}
- Bottleneck 1 — Mismatched taxonomies across departments: FDAP event labels, safety report cause codes, IOSA finding categories, and EBT Observable Behaviors (OBs) fail to align, trapping analysts in manual spreadsheet reconciliation. Mitigation: Standardize a formal mapping crosswalk built around ADREP or a unified enterprise risk taxonomy.
- Bottleneck 2 — Dashboards trapped in "pretty charts": Visually polished BI screens display historical metrics without recommending concrete operational decisions for the coming week. Mitigation: Require every recurring intelligence briefing to pair analytical findings with actionable decision options (SOP, roster, training, or airport engagement) and named Action Owners.
- Bottleneck 3 — Mosaic Effect re-identification during data fusion: Retaining raw flight numbers, dates, and tail numbers inside combined analytics tables erodes pilot and union trust. Mitigation: Enforce hashed identifiers or weekly/airport/fleet-level aggregation within the fusion analytics layer while isolating raw identifiable records strictly behind Gatekeeper controls.
{{< /callout >}}

---

## 5. Cross-Reference: ICAO and FAA

| Comparison Dimension | `ICAO Doc 10159` (Safety Intelligence Manual) | `ICAO Doc 9859` (SMM) | `FAA Order 8000.369C`, `ASIAS`, and `14 CFR Part 5` |
|---|---|---|---|
| Core Focus | Data-to-information-to-intelligence pipeline, multi-source fusion, and maturity-based decision-making | Four SMS pillars (Policy, SRM, SA, Promotion) and SPI/SPT framework design | Internal FAA SMS governance plus national multi-carrier public-private data fusion (`ASIAS`: FOQA, ASAP, radar) |
| Regulatory Standing | Latest specialized manual (2025) supporting `Annex 19 Amendment 2` Chapter 5 | Overarching foundational manual for SMS implementation | Mandatory airline SMS rule (`Part 5`) paired with the operational `ASIAS` national analytical ecosystem |
| Data Protection Philosophy | Multi-source fusion governance preserving `Annex 19` SDCPS confidentiality safeguards | Foundational SDCPS principles and safety data classification guidance | `14 CFR Part 193` FOIA exemptions combined with independent third-party operation (e.g., MITRE) to safeguard shared carrier data |
| Operational Contribution | Unifies fragmented internal FDAP, reporting, audit, and training data to elevate airline decisions | Provides enterprise SRM/SA closed-loop processes and safety performance governance | Uncovers hidden industry-wide vulnerabilities (Vulnerability Discovery) invisible to any single operator acting alone |

---

## 6. References and Disclaimer

- `ICAO Doc 10159` — Safety Intelligence Manual (1st Edition, 2025)
- `ICAO Annex 19` — Safety Management (Amendment 2, Chapter 5: Development of Safety Intelligence)
- `ICAO Doc 9859` — Safety Management Manual (SMM)
- `ICAO Doc 10000` — Manual on Flight Data Analysis Programmes (FDAP)
- `FAA Order 8000.369C` — Safety Management System (SMS) and ASIAS Program Framework

> Disclaimer: This article is an original educational synthesis structuring core principles from `ICAO Doc 10159` and related international safety standards from a flight operations perspective. When establishing organizational safety intelligence governance or designing an SDCPS, always consult the latest official editions of `ICAO Doc 10159` and `Annex 19` directly.
