---
title: "ICAO Doc 9859 (SMM) Part 2: Designing Safety Performance Indicators (SPI/SPT) and Safety Data Analytics"
date: 2026-12-14T04:15:00-05:00
weight: 11
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 9859"
  - "SPI"
  - "SPT"
  - "Alert Level"
  - "SDCPS"
  - "Safety Performance"
summary: "Part 2 of our ICAO Doc 9859 (Fourth Edition) operational synthesis: designing lagging and leading Safety Performance Indicators (SPIs), setting statistical Alert Levels and Targets (SPTs), and transforming raw SDCPS safety data into actionable safety intelligence."
doc_ref: "ICAO Doc 9859 (Part 2)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

Theme 2 of `ICAO Doc 9859` Fourth Edition (Chapters 4–7: Developing Safety Intelligence) provides the engineering blueprint for data-driven safety management under the principle that what goes unmeasured cannot be effectively managed. Chapter 4 (Safety Performance Management) details how to construct Safety Performance Indicators (`SPI`) and Safety Performance Targets (`SPT`) tied to safety objectives, while Chapters 5 through 7 formalize the `SDCPS` pipeline that collects, standardizes, analyzes, and protects raw Safety Data on its way to becoming decision-grade Safety Information.

| Core Concept | Location in Doc 9859 (4th Ed.) | Operational Role in Flight Operations |
|---|---|---|
| Safety Performance Indicator (SPI) | Chapter 4 | Quantitative parameter tracking operational safety performance, balancing lagging and leading indicators |
| Alert Level | Chapter 4 | Statistical threshold (derived from historical mean and standard deviation) signaling an out-of-control trend requiring investigation |
| Safety Performance Target (SPT) | Chapter 4 | Planned improvement milestone and supporting action plan targeted over a defined timeframe (e.g., quarterly or annually) |
| SDCPS, Analysis & Protection | Chapters 5, 6, 7 | Multi-source data integration under common taxonomies, trend/correlation analytics, and safeguards against non-safety misuse |

{{< callout type="summary" title="3-Point Executive Takeaways" >}}
1. To overcome the zero-signal limitation of counting rare accidents alone (high-consequence lagging indicators), `Doc 9859` Chapter 4 emphasizes combining precursor metrics with leading `SPI`s such as minor `FOQA` exceedances, reporting engagement, and training/audit completion rates.
2. Statistical Alert Levels (e.g., mean plus 1, 2, or 3 standard deviations) give Flight Operations an objective mechanism to separate normal seasonal noise from systemic shifts demanding immediate intervention.
3. Chapters 5–7 outline an end-to-end intelligence pipeline that normalizes raw Safety Data under common taxonomies and joins operational context so leadership can act on reliable Safety Information.
{{< /callout >}}

---

## 2. Regulatory Context

While `Annex 19` obligates States (`SSP`) and air operators (`SMS`) to monitor safety performance and maintain an `SDCPS`, Chapters 4 through 7 of `Doc 9859` translate those obligations into statistical performance tracking and data-governance workflows. These principles also serve as the foundation for specialized manuals such as `ICAO Doc 10159` (Manual on Safety Intelligence) and `ICAO Doc 10000` (`FDAP`).

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 (Ch. 3 SSP, Ch. 4 SMS, Ch. 5 SDCPS)"]
    CH4["Doc 9859 Ch. 4: Safety Performance Management (SPI, SPT, Alert Level)"]
    CH5["Doc 9859 Ch. 5: Safety Data Collection and Processing (SDCPS, Taxonomy)"]
    CH6["Doc 9859 Ch. 6: Safety Analysis (Trends, Cross-Tabs, Sharing)"]
    CH7["Doc 9859 Ch. 7: Safety Data and Information Protection"]

    OPS["Flight Ops Decisions (SRM Reassessment, SOP Revisions, EBT Updates)"]

    ANNEX19 --> CH4
    ANNEX19 --> CH5
    CH5 -->|"Standardized Clean Data"| CH6
    CH7 -->|"De-Identified Non-Punitive Boundary"| CH5
    CH7 -->|"Blocks Non-Safety Disclosure"| CH6
    CH6 -->|"Actionable Safety Information"| CH4
    CH4 -->|"Alert Breach or Target Evaluation"| OPS
```

---

## 3. Core Structure and Technical Deep Dive

### 3.1 Balancing Lagging and Leading SPIs in Flight Operations

One of the most common weaknesses in operational metric design is over-reliance on high-consequence outcomes. In modern commercial airline operations where hull losses and major accidents are exceedingly rare, a dashboard tracking only accidents flatlines at zero and gives zero early warning. `Doc 9859` therefore advocates a tiered indicator portfolio:

| Indicator Tier | Analytical Nature | Representative Flight Ops SPIs (Normalized per 1,000 Flights or Landings) |
|---|---|---|
| High-Consequence Lagging SPI | Measures major losses or severe occurrences already realized | Runway excursions, tail strikes, maintenance-confirmed hard landings, actual `TCAS` RA near-midair events |
| Low-Consequence / Precursor Lagging SPI | Measures degraded margins and barrier activations before an accident | Unstabilized approaches at 1,000 ft IMC / 500 ft VMC, `FOQA` Level 2/3 speed or flap exceedances, `GPWS`/`EGPWS` warning rates |
| Leading SPI | Measures proactive prevention, system health, and workforce capability | Timely `ASR`/`ASAP` submission rates, on-time `CAPA` closure rate, SOP audit conformance rate, `EBT` targeted competency remediation completion |

### 3.2 Statistical Logic of Alert Levels and Safety Performance Targets (SPT)

Chapter 4 of `Doc 9859` introduces a rigorous Statistical Process Control (`SPC`) approach to distinguish baseline variability (Alert Levels) from strategic improvement goals (`SPT`).

- Establishing the Baseline: Compute the historical mean and standard deviation (`SD`) across a representative baseline window (typically 12 to 24 months of monthly or quarterly intervals). Metrics must be normalized by exposure—such as per 1,000 sectors or flight hours—to prevent seasonal schedule expansion from creating false spikes.
- Setting Alert Levels: Applying `SPC` rules—such as setting triggers at Mean + 1SD, + 2SD, and + 3SD—automatically flags both sudden jumps (e.g., a single period exceeding Mean + 3SD) and sustained upward drifts (e.g., three consecutive periods above Mean + 1SD) for targeted investigation.
- Alert Levels vs. `SPT`s: An Alert Level guards the baseline ("is the operation deteriorating beyond normal statistical variation right now?"), whereas an `SPT` defines a forward-looking objective ("reduce unstable approaches by 15% year-over-year by Q4").

### 3.3 The Safety Data -> Safety Information -> Action Pipeline (Chapters 5–7)

1. Collection and Standardization (Ch. 5 `SDCPS`): Tag `FDAP` exceedances, pilot reports, `LOSA` observations, and internal QA findings using a harmonized taxonomy (such as `ICAO ADREP`/`CICTT` event and hazard codes).
2. Safety Analysis (Ch. 6): Move beyond single-variable trend lines to multi-dimensional cross-tabulation (e.g., isolating unstable approach concentrations by specific airport x runway x night arrival x fleet type) and correlation modeling to expose root causes.
3. Protection Governance (Ch. 7): Because Chapters 5 and 6 depend on continuous pilot engagement, enforce `Annex 19 Appendix 3` de-identification and role-based access controls across the analytical environment.

---

## 4. Operational Insights: Flight Ops SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 End-to-End Flight Operations Data-to-Decision Pipeline

To keep safety analytics from ending as passive slide decks, an airline must pre-define which operational owners act—and how—whenever an `SPI` breaches an Alert Level.

```mermaid
flowchart LR
    RAW["Raw Operational Data (FDAP, ASR, QA Audits, Training Records)"]
    TAX["Taxonomy Harmonization and Exposure Normalization (per 1,000 Sectors)"]
    SPC["SPI Dashboard (Baseline, Alert Level, and SPT Comparison)"]
    TRI{"Alert Breach or Adverse Trend?"}
    NORM_OP["Continue Routine Monitoring and Leading SPI Tracking"]
    INV["Deep-Dive Cross-Analysis (Airport, Fleet, Time, Crew Context)"]
    ACT["SRM Reassessment, Flight Ops QA CAPA, EBT Scenario Injection"]

    RAW --> TAX --> SPC --> TRI
    TRI -->|"Within Normal Variation"| NORM_OP
    TRI -->|"Alert Exceeded or Sustained Drift"| INV --> ACT
```

### 4.2 Designing High-Value Flight Ops, QA, and Training Indicators

{{< callout type="insight" title="Three Tests of a High-Value Operational SPI" >}}
1. Actionability: When an indicator worsens, it must point clearly to levers Flight Operations or Training can actually adjust—such as a specific approach briefing, flap extension gate, or descent profile SOP.
2. Exposure-Accurate Denominators: Measuring unstable approaches against total system flights dilutes localized risk. Normalizing against actual landings at the target airport—or specifically against non-precision/visual approaches conducted—exposes true operational risk density.
3. Metric Discipline: Tracking hundreds of unfocused metrics guarantees that none receive attention. Separate 10–15 strategic executive `SPI`s for the Safety Review Board (`SRB`) from granular working-level diagnostic indicators tracked by operational specialists.
{{< /callout >}}

{{< callout type="qms" title="Integrating Flight Ops QA (IEP) Metrics as Leading SPIs" >}}
Flight Ops QA conformance metrics—such as SOP compliance rates, `EFB` and operational manual currency rates, and on-time `CAPA` closure—function as high-value Leading `SPI`s inside the SMS. For instance, an upward creep in omitted stabilized approach callouts observed during QA/`LOSA` checks often precedes by months an observable rise in `FDAP` path deviations and hard landings.
{{< /callout >}}

{{< callout type="ebt" title="Connecting EBT/CBTA Competency Data to Safety Performance" >}}
Training analytics from `EBT`/`CBTA` programs—such as average Observable Behavior (`OB`) scores by competency, rates of below-standard grading in specific competencies, and instructor Inter-Rater Reliability (`IRR`)—can be integrated directly into the leading `SPI` portfolio. A statistically significant dip in Workload Management or Flight Path Management - Automation scores within a fleet provides early justification to inject targeted scenarios into the next `EBT` cycle before line `FDAP` exceedances spike.
{{< /callout >}}

{{< callout type="warning" title="Guarding Against Goodhart's Law and Metric Distortion" >}}
- Never Weaponize Targets in HR Appraisals: Setting punitive `SPT`s such as "reduce safety reports by 20%" or "achieve zero `FDAP` exceedances" and tying them to individual evaluations does not eliminate risk—it suppresses reporting and drives dangerous reluctance to execute go-arounds.
- Interpret Go-Around Rates Correctly: A lower go-around rate is not inherently safer. The percentage of unstabilized approaches in which crews properly execute a go-around (Go-Around Compliance Rate) should be managed as a positive leading indicator of sound flight deck decision-making and operational resilience.
{{< /callout >}}

---

## 5. ICAO, FAA, and IATA Cross-Reference

| Comparison Dimension | ICAO `Doc 9859` (4th Ed., Ch. 4–7) | FAA `14 CFR Part 5` & `AC 120-92D` | IATA `IOSA` & `Safety Intelligence` |
|---|---|---|---|
| Performance Metric Methodology | Provides systematic mathematical frameworks for lagging/leading `SPI`s, `SPT`s, and statistical Alert Levels | `§ 5.71` and `§ 5.73` mandate performance monitoring and evaluation while leaving specific `SPI` formulas to the operator | `IOSA` `ORG` audits verify `SPI` monitoring and SMS review effectiveness; `IATA GADM` supplies global peer benchmarks |
| Data Pipeline | Emphasizes Ch. 5 `SDCPS` taxonomy standardization -> Ch. 6 safety analysis -> Safety Information | Individual programs (`AC 120-82` `FOQA`, `AC 120-66C` `ASAP`, `AC 120-90` `LOSA`) feed internal analytics and national `ASIAS` fusion | `FDX` (Flight Data eXchange) and `IDX` (Incident Data eXchange) standardize multi-carrier benchmarking |
| Data Protection Principles | Ch. 7 outlines operational governance and exception criteria for protecting safety data and sources | Statutory non-disclosure and enforcement protections under `14 CFR § 13.401` and `Part 193` | Audits adherence to non-punitive reporting culture and `FDAP` data protection agreements |

---

## 6. References

- `ICAO Doc 9859` — Safety Management Manual (`SMM`), Fourth Edition (Chapters 4–7)
- `ICAO Annex 19` — Safety Management, Second Edition (Chapter 5 & Appendix 3)
- `ICAO Doc 10159` — Manual on Safety Intelligence (expanding on `Doc 9859` Chapters 5–6)
- `FAA 14 CFR Part 5` (Subpart D §§ 5.71–5.75) & `FAA AC 120-92D`

> Note: In full compliance with ICAO copyright, this article reproduces no original Doc 9859 figures or text, providing an original technical synthesis of `SPI`/`SPT` design and safety data analytics for Flight Operations study. Validate specific Alert Level formulas and targets against your organization's operational scale and national regulatory requirements.
