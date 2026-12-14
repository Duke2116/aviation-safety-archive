---
title: "ICAO Doc 9859 (SMM) Part 1: The Closed Loop of Safety Risk Management (SRM) and Safety Assurance (SA)"
date: 2026-12-14T04:00:00-05:00
weight: 10
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 9859"
  - "SMM"
  - "SRM"
  - "Safety Assurance"
  - "MOC"
  - "ALARP"
summary: "Part 1 of our ICAO Doc 9859 (Fourth Edition) operational synthesis: how hazard identification, risk assessment, and mitigation in SRM connect with control verification in Safety Assurance (SA) and Management of Change (MOC) to form a dynamic closed loop."
doc_ref: "ICAO Doc 9859 (Part 1)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

The Fourth Edition of `ICAO Doc 9859` (Safety Management Manual, `SMM`) translates the high-level Standards of `Annex 19` into practical implementation methodology for both regulatory authorities and air operators. Structured across nine chapters grouped into three core themes—Safety Management Fundamentals, Developing Safety Intelligence, and Safety Management Implementation—the operational heart of an airline SMS resides in the closed loop uniting Safety Risk Management (`SRM`), Safety Assurance (`SA`), and Management of Change (`MOC`) detailed in Chapters 2 and 9.

| Core Process | Fundamental Question in Doc 9859 | How It Operates in Flight Operations |
|---|---|---|
| Safety Risk Management (SRM) | What hazards exist in our operation, and to what level must risk be reduced? | Identifies hazards reactively and proactively, evaluates likelihood and severity, determines tolerability, and designs risk controls |
| Safety Assurance (SA) | Are our designed operational controls actually working on the line? | Validates control effectiveness and detects emerging hazards through `FDAP`, voluntary reports, internal QA audits, and investigations |
| Management of Change (MOC) | How does an operational change alter our existing risk landscape? | Triggers a fresh `SRM` cycle before implementing new fleets, new routes, SOP revisions, organizational shifts, or outsourced functions |

{{< callout type="summary" title="3-Point Executive Takeaways" >}}
1. `ICAO Doc 9859` defines safety management not as static manual writing, but as a dynamic closed loop pairing `SRM` (proactive risk design) with `SA` (continuous operational data verification).
2. A hazard is defined not as an accident or a human error, but as a condition or object with the potential to cause or contribute to harm—a distinction essential for designing systemic controls rather than blaming flight crews.
3. Although structurally housed under `SA`, Management of Change (`MOC`) acts as the operational trigger that re-invokes `SRM`, preventing subtle risk drift whenever equipment, routes, or procedures evolve.
{{< /callout >}}

---

## 2. Regulatory Context

`Doc 9859` Fourth Edition serves as the authoritative guidance material supporting the binding `SARPs` of `Annex 19`. This two-part series examines `Doc 9859` from a Flight Operations standpoint: Part 1 focuses on the `SRM`–`SA`–`MOC` operational engine spanning Theme 1 (Chapters 1–3: fundamentals, human factors, and safety culture) and Theme 3 (Chapters 8–9: `SSP` and `SMS` implementation), while Part 2 examines Theme 2 (Chapters 4–7: `SPI`/`SPT` design and `SDCPS` safety data analytics and protection).

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 (Four-Component SMS Standards)"]
    SMM["ICAO Doc 9859 Fourth Edition (SMM Operational Guide)"]

    subgraph Theme1["Theme 1: Safety Management Fundamentals (Ch. 1 to Ch. 3)"]
        T1["Integrated Risk Management, Human Factors, Safety Culture"]
    end

    subgraph Theme2["Theme 2: Safety Intelligence (Ch. 4 to Ch. 7, Covered in Part 2)"]
        T2["SPI/SPT, SDCPS, Safety Analysis, Data Protection"]
    end

    subgraph Theme3["Theme 3: Safety Management Implementation (Ch. 8 to Ch. 9)"]
        T3["State SSP (Ch. 8) and Operator SMS Operations (Ch. 9)"]
    end

    ANNEX19 --> SMM
    SMM --> Theme1
    SMM --> Theme2
    SMM --> Theme3
    Theme1 -->|"SRM Risk Evaluation Logic"| Theme3
    Theme2 -->|"SA Monitoring Data Feed"| Theme3
```

---

## 3. Core Structure and Technical Deep Dive

### 3.1 Separating Hazard, Consequence, and Safety Risk

A frequent analytical error in operational SMS practice is conflating a hazard with its potential consequence or with a failed defense. Applying `Doc 9859` terminology precisely to a complex approach scenario clarifies the distinction:

| Concept | Doc 9859 Conceptual Meaning | Flight Operations Example (Complex Non-Precision Approach) |
|---|---|---|
| Hazard | A condition or object with the potential to cause or contribute to aircraft damage or injury | Gusting 15-knot tailwind, steep glidepath runway geometry, or an ambiguous `STAR` deceleration restriction |
| Consequence | An undesired outcome that may occur if the hazard is not adequately controlled | An unstabilized approach resulting in a runway excursion |
| Safety Risk | The predicted probability (likelihood) and severity of the consequence occurring | Expected frequency and impact severity of a runway excursion during tailwind approaches at that airport under current SOPs and training |

### 3.2 The Three Stages of SRM and Risk Tolerability

1. Hazard Identification
   - Reactive methods: Occurrence, incident, and accident investigations; mandatory safety reporting analysis.
   - Proactive methods: Line `FDAP`/`FOQA` trend monitoring, voluntary pilot reports (`ASR`/`ASAP`), Line Operations Safety Audits (`LOSA`), and internal operational quality audits (`IEP`).
   - `Doc 9859` Fourth Edition emphasizes a systemic, contextual lens encompassing not just technical malfunctions, but also operational pressure, schedule fatigue, and external interfaces such as ground handling and ATC.

2. Safety Risk Assessment
   - Each identified consequence is scored using a risk matrix combining Severity (commonly scaled A–E or 5–1) and Likelihood/Probability (commonly scaled 5–1).
   - Outcomes fall into three tolerability bands: Intolerable (operations must be restricted or halted immediately until risk is reduced), Tolerable (acceptable only after mitigation reduces risk to As Low As Reasonably Practicable, `ALARP`, balancing cost and operational feasibility), and Acceptable (existing controls remain sufficient).

3. Safety Risk Mitigation and Controls
   - Defenses are typically engineered across three categories: Technology/Equipment (e.g., `EGPWS`, `ROPS`, `HUD`), Regulations/SOPs (e.g., stricter stabilized approach gates, reduced tailwind limits), and Training (e.g., simulator non-normal go-around drills).
   - After designing mitigations, teams must reassess Residual Risk and verify that new controls do not introduce unintended Substitute Risks elsewhere in the operation.

### 3.3 The Role of Safety Assurance (SA) and Management of Change (MOC)

Highlighted in Chapter 9 of `Doc 9859`, Safety Assurance (`SA`) prevents `SRM` from degenerating into a paper-only exercise.

- Safety Performance Monitoring and Measurement: Tracks predefined Safety Performance Indicators (`SPI`) and Targets (`SPT`) to confirm whether risk controls remain effective during daily line flying.
- Management of Change (`MOC`): Whenever internal or external changes occur—adding a fleet type, opening a new destination, introducing `RNAV`/`RNP` procedures, outsourcing line maintenance, modifying recurrent training intervals, or deploying new `EFB` software—a formal `MOC` screening must trigger `SRM` before operational cutover.
- Continuous Improvement: Feeds internal audit findings, Safety Review Board (`SRB`) decisions, and Corrective and Preventive Action (`CAPA`) closure rates back into SMS maturity upgrades.

---

## 4. Operational Insights: Flight Ops SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 Flight Operations SRM–SA–MOC Closed-Loop Architecture

The workflow below illustrates how operational changes—such as launching a new route or revising a line SOP—circulate between `MOC`, `SRM`, and `SA` in Flight Operations.

```mermaid
flowchart LR
    CHG["Operational Change (New Route, SOP Revision, Fleet Entry)"]
    MOC["Management of Change (MOC Impact Screening)"]
    HID["Hazard Identification (FDAP, Reports, LOSA, External Intel)"]
    RISK["Risk Assessment and Control Design (Tech, SOP, Training)"]
    APP["Accountable Executive or SRB Residual Risk Sign-Off"]
    OPS["Line Flight Operations Execution"]
    SA["Safety Assurance (SPI Tracking, Flight Ops QA, FDAP Verification)"]

    CHG --> MOC --> HID --> RISK --> APP --> OPS --> SA
    SA -->|"Controls Verified Effective"| OPS
    SA -->|"Control Failure or Risk Drift Detected"| HID
```

### 4.2 Hierarchy of Controls and Alignment with QA and Training

{{< callout type="insight" title="Hierarchy of Controls: Pilot Reminders Are the Weakest Defense" >}}
If risk assessments repeatedly conclude with "issue a Flight Crew Safety Bulletin (Read & Sign)" or "remind crews to exercise caution," the SMS is unlikely to protect line operations. Memos and advisories degrade rapidly under workload and human error. Effective mitigation follows a strict hierarchy: engineering or system barriers first (aircraft alerting, avionics/chart database updates), followed by operational limits and SOP structure (explicit cross-check gates), scenario-based training (`EBT`/`AQP`), and finally written notices only as a secondary supplement.
{{< /callout >}}

{{< callout type="qms" title="Integrating Flight Ops QA (IEP and SOP Conformance)" >}}
A core check for Flight Ops QA (Compliance Monitoring) is verifying whether a new SOP introduced through `MOC` is actually followed on the flight deck. If QA audits and `LOSA` observations reveal crews systematically creating workarounds around the new procedure, the root issue is rarely crew attitude—it signals a flawed control design during `SRM` that misjudged flight deck workload or operational constraints. That signal must flow immediately from `SA` back into `SRM` reassessment.
{{< /callout >}}

{{< callout type="ebt" title="Verifying Training Controls Through EBT and CBTA Data" >}}
When a non-normal simulator maneuver is added as a risk mitigation, `SA` cannot declare the control effective solely because 100% of crews completed attendance. Closing the `Doc 9859` safety assurance loop requires cross-checking `EBT` competency assessment trends (Observable Behavior ratings) alongside post-training line `FDAP` exceedance reductions.
{{< /callout >}}

{{< callout type="warning" title="Common Traps in Risk Matrix Governance" >}}
- Subjective Score Engineering: Teams sometimes subtly downgrade severity or likelihood scores to avoid costly controls or accelerate approvals. Likelihood tiers must be anchored to quantitative thresholds backed by historical `FDAP` rates, report frequencies, and industry fleet statistics.
- Unclear Residual Risk Acceptance Authority: High-risk items must never be signed off at the working-analyst level. An airline must explicitly map risk matrix tiers to approval authority (Flight Operations Director vs. Safety Review Board vs. Accountable Executive).
{{< /callout >}}

---

## 5. ICAO, FAA, and IATA Cross-Reference

| Comparison Dimension | ICAO `Doc 9859` (4th Ed., Ch. 2, 8, 9) | FAA `14 CFR Part 5` & `AC 120-92D` | IATA `IOSA` (`ORG` & `FLT`) |
|---|---|---|---|
| SRM Process | Hazard identification -> Risk assessment (likelihood x severity) -> Mitigation -> Residual risk acceptance | `Subpart C (§§ 5.51–5.57)`: emphasizes upfront system analysis and external interface notification (`§ 5.57`) | Audits corporate and flight operations risk assessment and mitigation processes (`ORG` / `FLT`) |
| SA Process | Safety performance monitoring (`SPI`/`SPT`) + `MOC` + continuous improvement | `Subpart D (§§ 5.71–5.75)`: mandates 7 monitoring channels, performance evaluation, and corrective action | Verifies integration of internal quality audits and compliance monitoring (`QA`) with SMS |
| Management of Change (`MOC`) | Positioned as a core `SA` element that dynamically triggers `SRM` | Codified under `§ 5.51` as a mandatory trigger requiring `SRM` before operational or system changes | Audits whether formal risk assessments precede major operational, organizational, or fleet changes |
| Human Factors & Culture | Dedicated Chapter 3 on Safety Culture emphasizing Just Culture and operational context | `Subparts B & E` mandate non-punitive reporting protections and enterprise safety communication | Audits executive safety policy, non-punitive reporting, and human factors integration |

---

## 6. References

- `ICAO Doc 9859` — Safety Management Manual (`SMM`), Fourth Edition
- `ICAO Annex 19` — Safety Management, Second Edition
- `FAA 14 CFR Part 5` — Safety Management Systems / `FAA AC 120-92D`
- `IATA IOSA Standards Manual (ISM)` — `ORG` & `FLT` Sections

> Note: In full compliance with ICAO copyright, this guide reproduces no original Doc 9859 diagrams or text, offering instead an original technical synthesis of `SRM`, `SA`, and `MOC` for Flight Operations application. Consult official ICAO publications and national civil aviation authority guidance when drafting formal SMS manuals.
