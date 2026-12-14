---
title: "[Reference Architecture] Flight Operations Closed-Loop Data-Driven Safety, Quality, and Training (SQE) Integrated System"
date: 2026-12-14T08:15:00-05:00
weight: 27
draft: false
categories:
  - "integration"
tags:
  - "SQE"
  - "Closed-Loop"
  - "IMS"
  - "SMS"
  - "Flight Ops QA"
  - "FDAP"
  - "EBT"
summary: "Presents an end-to-end closed-loop reference architecture (Closed-Loop SQE) integrating Flight Ops SMS (Annex 19, Part 5), Flight Ops QA/IEP (AC 120-59B, IOSA), flight data, reporting, and observation fusion (FOQA, ASAP, LOSA), and competency-based training (EBT, AQP)."
doc_ref: "Flight Ops SMS + Flight Ops QA/IEP + FDAP/FOQA + LOSA + EBT/AQP"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

Airline Flight Operations rest on three pillars—Safety, Quality, and Training (EBT)—yet in practice organizations frequently fracture into three silos: safety teams focus exclusively on incidents and hazard registries, quality teams track manuals and audit findings, and training teams manage simulator schedules and checkride pass rates. This reference architecture guide unifies the preceding building blocks (Flight Ops QA + SMS governance, FOQA + ASAP + LOSA data fusion, and Safety Data -> EBT/AQP feedback) into a continuous, flight-operations-centered Closed-Loop Safety-Quality-EBT (SQE) model covering capture, fusion, risk assessment and quality verification, standard/training intervention, and effectiveness proof.

| SQE Integration Layer | Core Function | Primary Input Assets | Core Outputs & Next-Layer Linkage |
|---|---|---|---|
| Layer 1: Capture & Trust Gateway | Non-punitive capture, parameter validation, PII isolation | QAR/DAR (FOQA/FDAP), ASAP/VSR, LOSA, IEP audits, weather/airport/MEL | De-identified standard event records, audit findings, raw training grades |
| Layer 2: Heterogeneous Fusion & Safety Intelligence | Common taxonomy mapping, spatiotemporal joins, leading/lagging SPI computation | Layer 1 cleansed data + operational context metadata (METAR, NOTAM, Fleet) | Contextualized risk patterns, SOP drift alerts, fleet competency vulnerability profiles |
| Layer 3: Integrated Governance & Decision Gate (SRM, QA, MOC) | Risk assessment (SRM), conformance evaluation (IEP/IOSA), Management of Change (MOC), unified CAPA | Layer 2 Safety Intelligence & audit findings | Prioritized integrated CAPAs (SOP revisions, operational restrictions, `§ 5.57` external hazard notices, training requirements) |
| Layer 4: Competency-Based Training & Closed-Loop Verification (EBT/AQP) | TNA scenario design, OB grading & IRR calibration, post-training line verification | Layer 3 training requirements + instructor OB/ORAP scores + post-training line FOQA/LOSA | Enhanced crew resilience, proven control effectiveness, feedback into Layers 1 and 2 |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. The essence of a Closed-Loop SQE architecture is not collapsing organizational charts into a single department, but linking data pipelines and governance gates across a Common Taxonomy so that Safety (SMS), Quality (QA/IEP), and Training (EBT/AQP) consume one another's outputs as inputs.
2. Information returning to flight crews must strictly honor two pathways: operational safety and quality data remain protected inside a Just Culture firewall to drive systemic fixes and tailored EBT scenarios, while training evaluation data (OB/IRR) flow back as Safety Assurance (SA) evidence of control effectiveness.
3. A mature SQE system moves an airline beyond reactive post-accident responses into Adaptive Flight Operations—detecting subtle everyday precursors via FOQA, ASAP, and LOSA to proactively adjust SOPs and training.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

The SQE closed-loop architecture is not derived from a single manual of a single authority; it is a meta-architecture connecting the four international Flight Operations pillars across ICAO, the FAA, and IATA in the sequence of real-world operational flow.

- Safety Management Axis: `ICAO Annex 19`, `Doc 9859`, and `FAA 14 CFR Part 5` / `AC 120-92D` (SRM, SA, SDCPS protection, `§ 5.57` external hazard notification)
- Flight Data & Safety Intelligence Axis: `ICAO Doc 10000` (FDAP), `Doc 10159` (Safety Intelligence), `Doc 10151` (Human Performance), and `FAA AC 120-82` (FOQA), `AC 120-66C` (ASAP), `AC 120-90` (LOSA), `ASIAS`
- Flight Ops Quality & Standards Axis: `ICAO Annex 6 Part I`, `Doc 8335`, `Doc 9803` (LOSA), and `FAA AC 120-59B` (IEP), `AC 120-71B` (SOP/PM), `IATA IOSA (ORG·FLT)`
- Competency-Based Training Axis: `ICAO Annex 1`, `Doc 9868` (PANS-TRG), `Doc 9995` (EBT), `Doc 9941` (ADDIE), `Doc 10011` (UPRT), and `FAA AC 120-54A` (AQP)

```mermaid
flowchart TD
    subgraph L1["Layer 1: Capture and Trust Guardrails"]
        S1["FOQA/FDAP (Gatekeeper)"]
        S2["ASAP/VSR (ERC Protection)"]
        S3["LOSA (Anonymous TEM)"]
        S4["IEP, IOSA, and SOP Audits"]
    end

    subgraph L2["Layer 2: Heterogeneous Data Fusion (Safety Intelligence)"]
        FUS["Common Taxonomy, Spatiotemporal Join, and SPI Alert Engine (Doc 10159)"]
    end

    subgraph L3["Layer 3: Integrated Governance (IMS Decision Gate)"]
        SRM["SMS SRM (Risk Assessment and 5.57 Notification)"]
        QA["Flight Ops QA (SOP Revision, MOC, CAPA)"]
        TNA["Joint Training Needs Analysis (TNA)"]
    end

    subgraph L4["Layer 4: Execution and Verification (EBT/AQP Closed Loop)"]
        EBT["EBT/AQP Scenarios and OB/IRR Grading"]
        VER["SA Effectiveness Verification (Pre/Post Line FOQA and LOSA)"]
    end

    S1 --> FUS
    S2 --> FUS
    S3 --> FUS
    S4 --> FUS

    FUS --> SRM
    FUS --> QA
    SRM --> TNA
    QA --> TNA
    TNA --> EBT --> VER
    VER -->|"Re-evaluate if Control Inadequate"| FUS
    VER -.->|"SOP and Training Effectiveness Report"| L1
```

---

## 3. Core Architecture and Deep Dive

### 3.1 End-to-End Closed-Loop Walkthrough: Tracing a "High-Energy Unstable Approach"

To move beyond abstract theory, trace how organizations and data flow through one complete cycle of the SQE closed loop when an operational vulnerability emerges:

1. Detection & Fusion (Layers 1–2): On B737/A320 fleets, a FOQA SPI for "High Energy at 1,000 ft AGL (airspeed + descent rate exceedance)" breaches its Alert Level. Simultaneously, ASAP reports citing "difficulty managing descent profiles due to sudden ATC straight-in clearances at a specific arrival airport" increase, and recent LOSA observations capture "omitted PM callouts during automation mode changes in high-energy regimes."
2. Integrated Diagnosis (Layer 3 — SRM & QA): The joint analysis team diagnoses this not as individual pilot carelessness, but as a systemic issue viewed through `Doc 10151` Human Performance principles:
   - Flight Ops QA Track: Evaluating against `AC 120-71B`, QA identifies that the airport approach briefing SOP lacks explicit energy-margin gates for accepting short vectors. QA clarifies the SOP and adds it to IEP targeted line-audit items.
   - Flight Ops SMS Track: SMS issues a `§ 5.57` interface hazard notification to the local ATC facility and airport authority to initiate procedural coordination, while logging the mitigation actions in the unified CAPA registry.
3. Training Intervention (Layer 4 — EBT/AQP): The joint TNA board maps the pattern to `FPA` (Flight Path Management - Automation), `SAW` (Situation Awareness), and `PSD` (Go-Around Decision-Making). The next EBT EVAL/SBT module (or AQP LOE) embeds a "gusty crosswind + unannounced ATC short vector + high-energy approach" scenario, preceded by an instructor IRR calibration briefing on grading go-around decision timing and PM callouts against OB standards.
4. Closed-Loop Effectiveness Verification (Layer 4 -> Layer 2): Rather than stopping once simulator OB scores improve, the airline tracks line flight data for the trained pilot cohort over the subsequent 90 to 180 days. Only when FOQA confirms that unstable approaches at the target airport have dropped below the Safety Performance Target (SPT) and Safe Go-Around Compliance has risen is the unified CAPA closed as Effectiveness Verified.

### 3.2 Four Core Design Principles of the SQE Integrated Architecture

| Design Principle | Core Requirement | Typical Failure When Violated |
|---|---|---|
| 1. Single Common Taxonomy | Maintain mapping tables bridging safety (ADREP/CICTT), quality (SOP/IOSA areas), and training (ICAO Competencies/ORAP) codes | Departments classify events differently, making cross-correlation among FOQA, ASAP, and EBT impossible |
| 2. Trust-by-Design Firewalls | Enforce technical and policy separation between non-punitive safety data (FOQA/ASAP/LOSA) and HR, disciplinary, or checking tracks | Chilling effect suppresses pilot reporting and collapses leading-indicator pipelines |
| 3. Unified CAPA & MOC Gate | Manage safety mitigations, quality corrective actions, and curriculum updates under one ticket and risk-priority model | Safety, Quality, and Training issue conflicting or duplicated bulletins for the exact same issue |
| 4. Bi-directional Verification | Verify training (EBT) using line flight data, while feeding training OB/IRR signals into SMS/QA as early warnings | Training ends at simulator pass/fail, while SMS waits passively for line exceedances or incidents |

### 3.3 Maturity Roadmap: From Stage 1 Governance Linkage to Stage 3 Predictive SQE

Not every airline can deploy a fully automated enterprise data lake on day one. Combining the scalability principle of `AC 120-92D` with the `Doc 10159` maturity model yields a practical three-stage implementation path:

```mermaid
flowchart LR
    M1["Stage 1: Governance Linkage (Common Taxonomy, Joint SRB/TNA, Unified CAPA Sheet)"]
    M2["Stage 2: Pipeline Fusion (FOQA+ASAP+LOSA+IEP Anonymous Mart, EBT Cohort Tracking)"]
    M3["Stage 3: Predictive SQE (Leading SPI Auto-Alerts, Pre-MOC Simulation, Dynamic Audit and EBT)"]

    M1 -->|"Standardization Complete"| M2 -->|"Data Accumulation and IRR Validated"| M3
```

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA

### 4.1 Six Integrated SQE KPIs for the Accountable Executive

Moving beyond fragmented metrics like "days without an accident" or "total audits completed," the executive dashboard should track six integrated indicators demonstrating that the closed-loop SQE system is healthy:

1. Leading-to-Lagging Ratio: Proportion of hazards identified and mitigated proactively via ASAP near misses, minor FOQA exceedances, and LOSA threats compared with lagging accidents and serious incidents
2. Triangulation Coverage: Percentage of top FOQA exceedances successfully paired with ASAP narrative context or LOSA observations to explain root cause
3. Verified Effectiveness Rate: Percentage of unified CAPAs whose target risk indicator remains within tolerance six months after corrective action and training deployment
4. SOP Realism Index (Conformance vs. Practical Drift): Divergence between IEP audit conformance rates and LOSA normal-operations SOP compliance rates (a wide gap signals unrealistic manuals)
5. Training Grading Reliability (EBT/AQP IRR Index): Inter-rater scoring agreement across fleet instructor cadres and completion rate of recalibration for outlier graders
6. Evidence-to-Scenario Lead Time: Elapsed days from identifying a new high-risk operational pattern until it is reflected in an active EBT/AQP scenario or SOP revision

{{< callout type="insight" title="Flight Ops Integration Insight: Fewer Charts, Tighter Connections" >}}
Putting dozens of charts on a dashboard changes nothing if each chart remains owned by a separate silo. The strongest executive SQE dashboard focuses one screen on the "Top 3 highest-risk Phase-of-Flight x Threat combinations," displaying FOQA/ASAP/LOSA evidence on the left, active QA SOP revisions and MOC status in the center, and upcoming EBT/AQP scenario integration and cohort verification results on the right.
{{< /callout >}}

{{< callout type="qms" title="Evolution of Flight Ops QA (IEP & IOSA): From Document Audits to Meta-Assurance" >}}
Within a closed-loop SQE architecture, Flight Ops QA is no longer a passive auditor checking manual wording. IEP auditors provide Meta-Assurance across the entire SQE loop by verifying whether EBT instructor IRR calibration follows procedure, whether FOQA Gatekeeper de-identification firewalls are intact, and whether MOC gates properly enforce risk assessments and training updates.
{{< /callout >}}

{{< callout type="ebt" title="Shifting the Pilot Perspective: From Fear of Grading to Data-Driven Competency Partnership" >}}
For an SQE system to succeed on the flight deck, pilots must lose the fear that "data will catch my mistake and punish me." When FOQA illuminates operational risk trends and pilots contribute candid context via ASAP, the airline must respond not with discipline, but with more realistic SOPs (QA) and practical simulator scenarios (EBT)—establishing a virtuous cycle of trust that helps crews fly more safely on the line.
{{< /callout >}}

### 4.2 Key Operational Risks When Maintaining the SQE Architecture

{{< callout type="warning" title="Three Major Risks in Operating an Integrated SQE Architecture" >}}
- Risk 1 — Heavy IT Investment Without Governance: Buying an expensive analytics platform without cross-departmental taxonomy alignment and RACI accountability produces an empty shell. Mitigation: In Stage 1, validate the workflow using shared spreadsheets, a common taxonomy table, and joint governance boards before scaling automation.
- Risk 2 — Inter-Departmental Data Hoarding: Treating ASAP narratives as Safety property, IEP findings as QA property, and EBT grades as Training property breaks the closed loop. Mitigation: Establish a corporate Data Governance Charter making de-identified, aggregated analytics readable across the shared SQE layer.
- Risk 3 — External Interface Blind Spots: Even flawless integration of flight deck data cannot prevent major events if ground handling, maintenance handoffs (MEL/airworthiness), and ATC interface hazards are excluded. Mitigation: Explicitly include external-interface hazard logs and ground/maintenance interface events in Layer 1 inputs in line with `14 CFR Part 5 § 5.57`.
{{< /callout >}}

> [!IMPORTANT]
> The prerequisite overriding every technical integration in SQE is Just Culture, as emphasized by `ICAO Doc 10151` and `Annex 19`. As data pipelines connect more tightly, protective guardrails must be codified and consistently enforced so that line pilots' confidence that "the data protects me" grows alongside analytical capability.

---

## 5. ICAO, FAA, and IATA Cross-Reference

Master international standards mapping across the four domains unified by this reference architecture (SMS, Flight Ops QA, Data Intelligence, and EBT/AQP):

| Integrated Architecture Layer | ICAO Standards | FAA Standards | IATA Standards |
|---|---|---|---|
| Flight Ops SMS & Data Protection (Policy, SRM, SA, SDCPS) | `Annex 19`, `Doc 9859`, `Doc 10151` | `14 CFR Part 5`, `AC 120-92D`, `14 CFR Part 193`, `Order 8000.369C` | `IOSA ORG` (Integrated SMS governance and management review) |
| Flight Data, Reporting & Observation Fusion (FOQA/FDAP, ASAP, LOSA) | `Doc 10000` (FDAP), `Doc 9803` (LOSA), `Doc 10159` (Safety Intelligence) | `AC 120-82` (FOQA), `AC 120-66C` (ASAP), `AC 120-90` (LOSA), `ASIAS` | `IOSA FLT` (FDAP operation, safety reporting, LOSA recommendation, Risk-Based data linkage) |
| Flight Ops QA, SOP & Internal Evaluation (Compliance, IEP, Operational Control) | `Annex 6 Part I`, `Doc 8335` (AOC quality system and operational control) | `AC 120-59B` (IEP), `AC 120-71B` (SOP, Pilot Monitoring) | `IOSA ORG & FLT` (Compliance monitoring, SOP standards, internal audit independence) |
| Competency-Based Pilot Training & Feedback (EBT, CBTA, AQP, UPRT) | `Annex 1`, `Annex 6 Part I`, `Doc 9868`, `Doc 9995`, `Doc 9941`, `Doc 10011` | `AC 120-54A` (AQP), `14 CFR Part 121 Subpart Y` | `IOSA FLT` (EBT/CBTA training programs and instructor standardization verification) |

---

## 6. References and Guidance

- `ICAO Annex 1` (Personnel Licensing), `Annex 6 Part I` (Operation of Aircraft), `Annex 19` (Safety Management)
- `ICAO Doc 8335`, `Doc 9803` (LOSA), `Doc 9859` (SMM), `Doc 9868` (PANS-TRG), `Doc 9941` (CBTA), `Doc 9995` (EBT), `Doc 10000` (FDAP), `Doc 10011` (UPRT), `Doc 10151` (Human Performance), `Doc 10159` (Safety Intelligence)
- `FAA 14 CFR Part 5`, `14 CFR Part 193`, `Order 8000.369C` (ASIAS linkage), `AC 120-54A` (AQP), `AC 120-59B` (IEP), `AC 120-66C` (ASAP), `AC 120-71B` (SOP/PM), `AC 120-82` (FOQA), `AC 120-90` (LOSA), `AC 120-92D` (SMS)
- `IATA IOSA Standards Manual (ISM)` — `ORG` & `FLT`

> Notice: This article synthesizes ICAO, FAA, and IATA standards across flight safety, flight operations quality assurance, flight data analysis, and competency-based pilot training into a closed-loop SQE reference architecture for airline Flight Operations. When building actual airline systems or seeking regulatory approval, always apply the governing regulations and latest official source texts of your Civil Aviation Authority.
