---
title: "About"
layout: "single"
summary: "Complete 27-guide digital reference archive covering ICAO, FAA, and IATA IOSA standards across Flight Ops SMS, Flight Ops Quality Management (IEP · SOP), EBT/CBTA, and Integrated Management Systems (IMS)."
ShowToc: false
---

{{< callout type="summary" title="Archive Mission — Complete Flight Ops Safety, Quality &amp; EBT (SQE) Reference" >}}
Aviation SQE Archive is a 27-guide digital reference systematically organized from the Flight Operations perspective across core documents of the International Civil Aviation Organization (ICAO), the U.S. Federal Aviation Administration (FAA), and the International Air Transport Association (IATA IOSA). It is structured so aspiring airline pilots, active flight crew, and flight operations safety, quality, and training practitioners can search and apply every framework immediately.
{{< /callout >}}

## Four Core Domain Pillars

{{< pillar-grid >}}

## Recommended Reading Paths by Role

{{< callout type="insight" title="Tailored Reading Tracks" >}}
1. Track for Aspiring Pilots &amp; Flight Students: Read FAA AC 120-71B (Cockpit SOP &amp; Pilot Monitoring) → AC 120-90 / ICAO Doc 9803 (LOSA &amp; TEM) → ICAO Doc 9868 (PANS-TRG CBTA) → Doc 9995 (EBT Part 1 &amp; 2) → Doc 10011 (UPRT) in sequence to build a clear operational picture of airline cockpit competencies and safety culture.
2. Track for Flight Ops Safety, Quality &amp; Training Practitioners: Read 14 CFR Part 5 &amp; AC 120-92D / ICAO Annex 19 · Doc 9859 (SPI/SPT) → AC 120-82 (FOQA) · Doc 10000 (FDAP) · Doc 10159 (Safety Intelligence) → AC 120-59B (IEP) · IOSA (ORG/FLT) → Flight Ops IMS 4-Part Series directly as an architectural blueprint for operational data pipelines.
{{< /callout >}}

## Integrated Flight Operations Management (Flight Ops IMS: QA · SMS · EBT)

In real-world airline Flight Operations, Quality Assurance (compliance with Flight Ops SOPs, Flight Operations standards, and Internal Evaluation Programs), Safety Management (hazard identification, risk control, and safety assurance), and Pilot Training (EBT/CBTA data-driven competency and resilience building) operate as a single closed-loop data pipeline.

```mermaid
flowchart LR
    subgraph QMS["Flight Ops Quality Management (QA · Compliance)"]
        IEP["Internal Evaluation IEP &amp; Ops Audit (AC 120-59B · IOSA FLT)"]
        SOP["Cockpit SOP &amp; Ops Standards (AC 120-71B · Doc 8335)"]
    end

    subgraph SMS["Data-Driven Safety Management (SMS · Intelligence)"]
        DATA["Flight Ops Data (FDAP/FOQA · ASAP · LOSA)"]
        SRM["Safety Risk Management SRM &amp; Assurance SA (Annex 19 · Part 5)"]
    end

    subgraph EBT["Evidence- &amp; Competency-Based Training (EBT · CBTA)"]
        TRG["Competency Assessment &amp; Scenario Design (Doc 9995 · Doc 9868 · AQP)"]
    end

    SOP -->|"SOP · PM · Stabilized Approach Criteria"| IEP
    IEP -->|"Ops Non-Compliance &amp; CAPA Findings"| SRM
    DATA -->|"Exceedance Trends &amp; TEM Observations"| SRM
    SRM -->|"Risk-Driven Training Priorities"| TRG
    TRG -->|"Instructor Standardization &amp; OB Grades"| SRM
    TRG -->|"Crew Qualification &amp; Procedural Compliance"| IEP
```

## Complete Reference Structure (27 Guides Across 4 Pillars)

Each individual regulatory guide includes direct FAA–ICAO cross-comparison, while the fourth pillar (Ops IMS) integrates all operational governance, data fusion, and training feedback loops into one closed-loop architecture.

| Pillar | Flight Operations Core Focus | Primary ICAO Documents | Primary FAA / IATA Documents |
|---|---|---|---|
| Data-Driven Safety Management | SMS, Safety Intelligence, flight data, voluntary reporting, normal ops audits | Annex 19, Doc 9859, Doc 10000, Doc 10159, Doc 10151 | 14 CFR Part 5, AC 120-92D, AC 120-82 (FOQA), AC 120-66C (ASAP), AC 120-90 (LOSA), ASIAS |
| Flight Ops Quality Management | Flight Ops IEP, cockpit SOP/PM, compliance monitoring, operational auditing | Doc 8335, Doc 9803 (LOSA), Annex 6 Part I | FAA AC 120-59B (IEP), AC 120-71B (SOP·PM), IATA IOSA (ORG · FLT) |
| Data- &amp; Competency-Based Training | EBT, CBTA, AQP, resilience-focused pilot assessment | Annex 1/6, Doc 9868 (PANS-TRG), Doc 9995 (EBT), Doc 9941, Doc 10011 | FAA AC 120-54A (AQP) |
| Flight Ops Integration (IMS) | Unified QA+SMS governance, heterogeneous data fusion, training feedback loops | Integrated SMS + QA/IEP + FDAP/FOQA + LOSA + EBT/AQP model | Airline Flight Ops Data Pipeline &amp; SQE Architecture |

{{< callout type="warning" title="Copyright &amp; Regulatory Disclaimer" >}}
All guides in this archive are original secondary structural syntheses and educational commentaries developed from publicly available FAA publications and reference ICAO/IATA frameworks. Before applying any criteria to regulatory compliance, certification, or operational decision-making, always verify the latest official texts issued by ICAO, the FAA, and your national Civil Aviation Authority.
{{< /callout >}}
