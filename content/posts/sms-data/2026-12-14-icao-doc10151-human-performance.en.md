---
title: "ICAO Doc 10151: Human Performance and a Data-Driven System Safety Perspective"
date: 2026-12-14T05:45:00-05:00
weight: 17
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 10151"
  - "Human Performance"
  - "Human Factors"
  - "System Safety"
  - "Just Culture"
  - "Work-as-Done"
summary: "Structured around the five Human Performance (HP) principles of ICAO Doc 10151 (Manual on Human Performance for Regulators, 1st Ed., 2021), this post outlines how flight operations teams can eliminate hindsight bias when interpreting FOQA/FDAP and safety reports and redesign systems around operational reality."
doc_ref: "ICAO Doc 10151"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

ICAO `Doc 10151` (Manual on Human Performance (HP) for Regulators, 1st Edition published in 2021) guides aviation regulators and service providers in integrating Human Performance principles into rulemaking, oversight, and SMS operations. Its central design philosophy is straightforward: engineer aviation systems so operational personnel find it natural and effortless to make the safe choice while avoiding adverse outcomes ("make it easy to do the right thing"). When interpreting flight deck safety data—FDAP, voluntary reports, LOSA, and training metrics—`Doc 10151` replaces the outdated habit of closing investigations at "human error" with a system-oriented lens that treats errors as symptoms revealing deeper structural vulnerabilities.

| Component | Core Philosophy and Principle | Meaning for Flight Data Interpretation |
|---|---|---|
| Fundamental Goal | Human-centered system design | Instead of telling pilots to "be more careful," align procedures, automation, rosters, and displays with human cognitive traits |
| Redefining Human Error | Symptom, not Root Cause | When a FOQA exceedance or SOP omission occurs, ask why that choice made sense in context rather than who failed |
| Five HP Principles | Capabilities/limitations, sense-making, adaptation, trade-offs, interactions | Provides an analytical baseline for reconstructing realistic crew decision context (Work-as-Done) across reports, LOSA, and investigations |
| Just Culture | Learning-centered accountability boundaries | Draws a transparent line between normal cognitive limitations or system-induced errors and reckless, deliberate disregard |

{{< callout type="summary" title="3-Point Key Takeaways" >}}
1. `ICAO Doc 10151` views humans not as the primary hazard in aviation, but as the essential adaptive asset absorbing variability across complex operations—explaining human behavior through five interrelated Human Performance principles.
2. In data-driven safety management (FDAP, reporting, LOSA), failing to strip out hindsight bias locks organizations into repetitive findings of "non-compliance" or "inattention," allowing identical accidents to recur.
3. The essence of an HP-integrated SMS is capturing the gap between `Work-as-Done` in flight operations and `Work-as-Imagined` in manuals through quantitative and qualitative data, then refining SOPs, EBT curricula, and crew schedules accordingly.
{{< /callout >}}

---

## 2. Regulatory Context

Although its title addresses regulators, the principles inside `ICAO Doc 10151` permeate both State Safety Programmes (SSP) and airline operations across SMS (`Doc 9859`), safety intelligence (`Doc 10159`), line observations (`Doc 9803 LOSA`), and competency-based training (`Doc 9868 CBTA` and `Doc 9995 EBT`). In particular, `Doc 10151` functions as the cognitive compass enabling safety analysts to interpret the human context behind raw quantitative numbers.

```mermaid
flowchart TD
    DOC10151["ICAO Doc 10151 (Five HP Principles and System Perspective)"]
    ANNEX19["ICAO Annex 19 and Doc 9859 (SMS Risk Assessment and Just Culture)"]
    SI["ICAO Doc 10159 (Contextual Safety Intelligence Analysis)"]
    LOSA["ICAO Doc 9803 (LOSA Line Adaptation and TEM Observation)"]
    EBT["ICAO Doc 9995 and Doc 9868 (Competency Training and Resilience)"]
    QA["Flight Ops QA and SOP Design (Work-as-Done Procedural Refinement)"]

    DOC10151 -->|"Root cause analytical framework"| ANNEX19
    DOC10151 -->|"Restores context behind metrics"| SI
    DOC10151 -->|"Interprets adaptation and trade-offs"| LOSA
    DOC10151 -->|"Aligns training with human limits"| EBT
    DOC10151 -->|"Guides human-centered SOPs and checklists"| QA
```

---

## 3. Deep Dive: Core Structure and Key Provisions

### 3.1 The Five Human Performance Principles of `ICAO Doc 10151`

Drawing from human factors research and operational experience, `Doc 10151` stresses that these five principles are interdependent—overlapping and interacting continuously to shape human performance on the line.

| No. | Human Performance Principle | Flight Deck and Line Mechanism | Implications for Data Analysis and Quality Management |
|---|---|---|---|
| 1 | Human performance is shaped by capabilities and limitations | Alongside strengths like creativity, adaptability, and crisis judgment, pilots face physiological limits (fatigue, sleep debt, hypoxia) and cognitive limits (working memory capacity, attention bottlenecks) | Audit checklist density, callout timing during high-workload approach phases, and fatigue exposure in long-haul or night rosters (FTL/FRMS) for working-memory overload |
| 2 | People interpret situations differently and act in ways that make sense to them (Sense-making) | Actions that appear irrational under hindsight bias were often reasonable responses given the partial cues, display indications, and time pressure visible to the crew at that moment | Shift safety report and FDAP event reviews from "Why did the crew get it wrong?" to "What cues and information were visible on the flight deck at that instant?" |
| 3 | People adapt to meet the demands of complex, dynamic work environments | Because written manuals (`Work-as-Imagined`) cannot anticipate every operational variable, pilots routinely adjust sequences and apply micro-adaptations (`Work-as-Done`) to keep flights safe and viable | Treat informal practices surfaced in LOSA or audits as signals of manual or operational design flaws demanding adaptation rather than automatic disciplinary targets |
| 4 | People assess risk and make trade-offs between competing goals before deciding | Crews constantly balance competing operational goals—on-time performance, fuel efficiency, passenger comfort, and strict procedural compliance—under finite time and resources | Recurring rushed pre-departure checks or continued unstabilized approaches frequently stem from structural trade-off incentives created by scheduling pressure or organizational culture |
| 5 | Human performance is influenced by interactions with other people, technology, and the environment | Pilot output is never isolated individual skill; it reflects CRM teamwork with the other pilot, cabin crew, and ATC, human-centered automation/display design, and ambient noise or lighting | When automation mode confusion ("automation surprise") recurs, examine FMA annunciation clarity and SOP cross-verification structures alongside individual training |

### 3.2 `Work-as-Imagined` vs. `Work-as-Done` in Data-Driven Safety

Viewing airline data streams through `Doc 10151` reveals how operational telemetry, human observation, and system design interact in a continuous loop.

```mermaid
flowchart LR
    WAI["Prescribed Procedures (Work-as-Imagined: Idealized Operating Assumptions)"]
    ENV["Operational Variability (Weather, ATC Reroutes, Delays, Automation Complexity)"]
    WAD["Actual Flight Deck Execution (Work-as-Done: Adaptation and Trade-Offs)"]
    DATA["Captured Safety Data (FDAP, LOSA, Voluntary Reports)"]
    SYS["System Redesign (Simplified SOPs, Better Briefings, EBT Scenarios, Just Culture)"]

    WAI --> WAD
    ENV -->|"Adds pressure and uncertainty"| WAD
    WAD -->|"Successful adaptation or UAS"| DATA
    DATA -->|"Interpreted via 5 HP Principles"| SYS
    SYS -->|"Realistic procedural updates"| WAI
```

---

## 4. Practical Insights: Flight Operations SMS, Flight Ops QA (IEP/SOP), and EBT/CBTA

### 4.1 Prohibiting Investigation Closure at "Human Error"

A pervasive weakness in legacy safety investigations and audit reports is listing "Pilot Inattention" or "SOP Non-Compliance" as the root cause and closing the file with pilot retraining. `Doc 10151` identifies this as a critical analytical failure: as long as the same cognitive bottlenecks (Principle 1) and environmental pressures (Principles 4 and 5) remain engineered into the operation, another qualified pilot occupying that seat will encounter the exact same trap.

{{< callout type="insight" title="Shifting Analytical Questions During Flight Data Investigations" >}}
- Legacy question: "Why did the pilot violate flap-extension criteria and continue an unstabilized approach?"
- HP-aligned questions (`Doc 10151`):
  1. How did late ATC altitude/speed clearances and runway reassignments elevate flight deck workload? (Principles 1 and 5)
  2. Which instrument cues, time constraints, or fuel considerations made continuing the approach appear more reasonable than executing a go-around? (Principles 2 and 4)
  3. If PM callouts and cross-monitoring broke down, did interface design or procedural sequencing pull both pilots "heads-down" into automation at the same time? (Principles 3 and 5)
{{< /callout >}}

{{< callout type="qms" title="Embedding HP Principles into Flight Ops QA (SOPs) and EBT" >}}
1. Designing error-tolerant SOPs: When reviewing `FAA AC 120-71B` standards or internal SOPs, Flight Ops QA should replace fragile procedures that stay safe only if no one ever slips with error-tolerant workflows where PM cross-checks or system alerts naturally trap an initial error.
2. Connecting adaptation to EBT resilience: Principle 3 (adaptation) aligns directly with resilience training under `ICAO Doc 9995 (EBT)`. Scenario training builds the capacity to manage compound non-normal situations not explicitly scripted in checklists while preserving safety margins and re-prioritizing workload.
{{< /callout >}}

### 4.2 Operational Bottlenecks in Embedding Human Performance

{{< callout type="warning" title="Three Common Pitfalls When Operationalizing Human Performance" >}}
- Bottleneck 1 — Misconstruing Just Culture as zero accountability: Teams frequently swing between dismissing HP as a "no-accountability culture" and imposing Outcome Bias—punishing crews strictly based on event severity. Mitigation: Apply a structured Just Culture decision tree that separates honest human error, at-risk behavior, and reckless conduct consistently.
- Bottleneck 2 — Overusing "retraining and safety bulletins" as CAPA: Issuing a general Safety Bulletin or scheduling refresher sim time is administratively faster than fixing awkward SOPs or tight turnarounds, delaying genuine systemic repair. Mitigation: Empower the Safety Review Board (SRB) to reject CAPA submissions that rely solely on warnings or retraining for human error, requiring procedural, scheduling, or equipment mitigations.
- Bottleneck 3 — Safety report forms lacking fatigue and context fields: When voluntary reporting templates capture only physical event descriptions without recording sleep history, duty sequence, workload peaks, or automation surprises, HP analysis stalls. Mitigation: Embed structured context prompts aligned with the five `Doc 10151` principles directly into voluntary reporting and investigation forms.
{{< /callout >}}

---

## 5. Cross-Reference: ICAO and FAA

| Comparison Dimension | `ICAO Doc 10151` (HP Manual) | `ICAO Doc 9803` (LOSA) and `Doc 9995` (EBT) | `FAA AC 120-66C` (ASAP), `AC 120-90` (LOSA), and HFACS |
|---|---|---|---|
| Core Perspective | Five Human Performance principles and system-design philosophy spanning regulation, oversight, and SMS | Operationalizes HP on the flight deck through normal-operations TEM (`Doc 9803`) and competency training (`Doc 9995`) | Non-punitive ERC resolution for voluntary reports (`AC 120-66C`), line TEM (`AC 120-90`), and structured human factors taxonomy (HFACS) |
| View of Error | Errors are symptoms of system design vulnerabilities; eliminates hindsight bias by reconstructing sense-making | Tracks how threats and errors evolve into UAS alongside crew recovery and resilience behaviors | Shields unintentional errors via sole-source protections while analyzing organizational and supervisory latent factors |
| Purpose of Safety Data | Redesigning rules, SOPs, and work environments to narrow the `Work-as-Imagined` vs. `Work-as-Done` gap | Diagnosing real-world line adaptation patterns and validating training scenarios and Observable Behaviors (OBs) | Formulating Event Review Committee (ERC) corrective actions and surfacing systemic risks across national `ASIAS` data |
| Just Culture Linkage | Grounds accountability boundaries in systems engineered to make safe choices easy | Sustains pilot trust and open data collection through the Ten Operating Characteristics of non-punitive observation | Anchors voluntary safety reporting in `14 CFR Part 193` legal protections and tripartite union-carrier-FAA agreements |

---

## 6. References and Disclaimer

- `ICAO Doc 10151` — Manual on Human Performance (HP) for Regulators (1st Edition, 2021)
- `ICAO Doc 9859` — Safety Management Manual (SMM)
- `ICAO Doc 9803` — Line Operations Safety Audit (LOSA)
- `ICAO Doc 10159` — Safety Intelligence Manual (1st Edition, 2025)
- `FAA AC 120-66C` — Aviation Safety Action Program (ASAP) and `AC 120-90` — Line Operations Safety Audits

> Disclaimer: This article is an original synthesis adapting the five Human Performance principles and system safety philosophy of `ICAO Doc 10151` for flight operations data analysis, quality assurance, and training design. For formal regulatory implementation or State program development, always consult the latest official edition of `ICAO Doc 10151` directly.
