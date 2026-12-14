---
title: "ICAO Doc 9995 (EBT Manual) Part 1: Philosophy of Evidence-Based Training and Baseline EBT Modules"
date: 2026-12-14T06:15:00-05:00
weight: 19
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9995"
  - "EBT"
  - "Baseline EBT"
  - "Resilience"
  - "Aircraft Generations"
  - "Recurrent Training"
summary: "A deep-dive into ICAO Doc 9995 Part I covering the shift to evidence-based recurrent training, aircraft generation classifications, Equivalency of Malfunctions, the three-phase Baseline EBT structure (EVAL, MT, SBT), and resilience training against startle and surprise."
doc_ref: "ICAO Doc 9995 (Part 1)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

`ICAO Doc 9995` — `Manual of Evidence-based Training` (First Edition, 2013) — establishes the international framework for transforming legacy, repetitive maneuver-based recurrent checking into Evidence-Based Training (`EBT`), grounded in modern aircraft operational realities, global accident analysis, and empirical flight data to cultivate pilot competencies and operational resilience.

| Item | Key Details |
|---|---|
| Document Structure | Part I (EBT philosophy, concepts, and module design principles) + Part II (generation-based program implementation, grading, and data matrices) |
| Paradigm Shift | "Memorize every abnormal checklist to pass a one-time check" → "Develop core competencies and resilience driven by accident and operational evidence" |
| Core Structure (Part I) | Three-phase Baseline EBT module: Evaluation (`EVAL`) → Manoeuvres Training (`MT`) → Scenario-Based Training (`SBT`) |
| Fleet Tailoring Principle | Classification across Aircraft Generations 1–4 paired with Equivalency of Malfunctions to cluster representative failures |

{{< callout type="summary" title="3-Line Key Takeaways" >}}
1. `Doc 9995 Part I` demonstrates through global safety data that legacy checkride checklists—designed for Generation 1 and 2 aircraft—fail to address complex automation, mode confusion, and startle-driven accidents in modern Generation 4 fleets.
2. Baseline EBT structures recurrent simulator sessions into three distinct phases—Evaluation (`EVAL`), Manoeuvres Training (`MT`), and Scenario-Based Training (`SBT`)—diagnosing crew strengths and gaps first before delivering targeted training.
3. Rather than attempting to drill hundreds of individual system faults, EBT applies Equivalency of Malfunctions to train representative failure clusters while cultivating resilience under unexpected surprise and startle.
{{< /callout >}}

---

## 2. Regulatory Context and Document Hierarchy

`Doc 9995` operates as an Alternative Means of Compliance supporting recurrent training and proficiency check mandates under `ICAO Annex 6 Part I`, while drawing its nine competencies and Observable Behaviours (OBs) directly from `Doc 9868 (PANS-TRG)`. To sustain and evolve an EBT program, operators feed real operational evidence from `Doc 10000 (FDAP)` and `Doc 9803 (LOSA)` back into scenario design.

```mermaid
flowchart TD
    ANNEX6["ICAO Annex 6 Part I (Recurrent Training and Proficiency Standards)"]
    PANS["ICAO Doc 9868 PANS-TRG (9 Competencies, OB, ACM Framework)"]
    DOC9995_1["Doc 9995 Part I (EBT Philosophy, 3-Phase Modules, Resilience)"]
    DOC9995_2["Doc 9995 Part II (Data, Generation Matrices, Grading)"]
    EVIDENCE["Global Accident DB + Operator FDAP, ASAP, LOSA Evidence"]

    ANNEX6 -->|"EBT Alternative Approval Basis"| DOC9995_1
    PANS -->|"Core Competency Structure"| DOC9995_1
    DOC9995_1 -->|"Implementation Rules and Matrices"| DOC9995_2
    EVIDENCE -->|"Training Topics and Threat Scenarios"| DOC9995_1
    EVIDENCE -->|"Continuous Program Evolution (Mixed/Enhanced EBT)"| DOC9995_2
```

---

## 3. Core Architecture and Deep-Dive Review

### 3.1 Why Transition From Legacy Checking to EBT?

Traditional recurrent checking relied on a predictable sequence—such as a V1 engine cut, one precision approach, and a go-around—repeated identically for decades in a pass/fail atmosphere. Global accident and incident analyses revealed, however, that fatal commercial events rarely stem from scripted single-engine failures crews have rehearsed dozens of times; instead, they arise from compounding surprises, automation mode confusion, unstable approaches, and degraded manual recovery under startle.

| Dimension | Legacy Maneuver & Check Training | Doc 9995 Evidence-Based Training (EBT) |
|---|---|---|
| Topic Selection | Inertia of fixed statutory maneuver lists | Global accident/incident trends + operator FDAP/LOSA/training evidence |
| Simulator Climate | High-stakes testing atmosphere discouraging error disclosure | Safe learning environment outside `EVAL` (`MT` and `SBT`) permitting constructive failure |
| Grading Focus | Meeting narrow maneuver tolerances (e.g., altitude ±100 ft) | Demonstrating the nine competencies, Observable Behaviours, and TEM outcomes |
| Surprise Readiness | Pre-briefed, predictable scripts mastered through repetition | Realistic, unannounced threats designed to build genuine operational resilience |

### 3.2 Baseline EBT and Aircraft Generations

To give operators an immediately deployable starting point grounded in worldwide data, `Doc 9995` defines a `Baseline EBT` curriculum while categorizing commercial transport aircraft into four technological generations so training priorities reflect flight deck complexity.

| Generation | Representative Technical Characteristics | EBT Training Emphasis |
|---|---|---|
| Generation 1 | Early jet transports, analog instrumentation, minimal automation | High emphasis on foundational manual handling, navigation, and basic instrument scan |
| Generation 2 | Early autopilots, initial alerting systems, and early flight management | Foundational management of transitions between manual and automated flight |
| Generation 3 | EFIS flight displays, FMS navigation, advanced autoflight systems | FMS management, mode awareness, and multi-system interaction |
| Generation 4 | Fly-by-Wire (FBW), flight envelope protection, integrated ECAM/EICAS | Monitoring high-level automation (`FPA`), manual reversion under degraded laws (`FPM`), and countering cognitive overload or mode confusion |

### 3.3 Equivalency of Malfunctions Principle

Generation 4 aircraft generate hundreds of electronic alerts and abnormal checklists, making it neither feasible nor effective to rehearse every isolated system failure during a standard three-year recurrent cycle. `Doc 9995` Part I introduces Equivalency of Malfunctions to solve this coverage problem.

Instead of teaching malfunctions strictly by ATA chapter, failures are grouped into clusters according to the cognitive and control demands placed on the crew. Mastering a representative scenario within a cluster equips pilots to transfer those same problem-solving and handling competencies to other failures sharing similar operational characteristics.

| Clustering Axis | Crew Response Characteristic Evaluated | Training Effect |
|---|---|---|
| Immediacy | Whether memory items or urgent flight path stabilization are required | Verifies rapid initial safety protection under time pressure (`FPM`/`FPA`, `PRO`) |
| Complexity | Whether multiple checklists, performance recalculations, and fuel/diversion replanning apply | Builds structured decision-making (`PSD`) and task prioritization (`WLM`) |
| Degradation | Whether flight control laws downgrade (e.g., Alternate/Direct Law) or automation is lost | Focuses on adapting to altered handling characteristics and manual recovery (`FPM`) |

### 3.4 Baseline EBT Three-Phase Module Structure (EVAL · MT · SBT)

A standard Baseline EBT session (or paired cycle) is organized into three sequential phases with clearly separated instructional goals.

```mermaid
flowchart LR
    EVAL["Phase 1: Evaluation (EVAL)"]
    DIAG["Instructor Diagnosis: Identify Crew Strengths and Competency Gaps"]
    MT["Phase 2: Manoeuvres Training (MT)"]
    SBT["Phase 3: Scenario-Based Training (SBT)"]

    EVAL -->|"Uninterrupted Line-Oriented Scenario"| DIAG
    DIAG -->|"Manual Handling, UPRT, Psychomotor Drills"| MT
    DIAG -->|"TEM, Decision-Making, Compound Threats"| SBT
    MT --> SBT
```

1. Evaluation Phase (`EVAL`)
   - Purpose: Crews fly a realistic line-oriented scenario without coaching so the instructor can objectively diagnose current competency levels and satisfy regulatory proficiency revalidation requirements.
   - Characteristics: Flown uninterrupted to completion, followed by a facilitative debriefing that pinpoints strengths and specific competency gaps.
2. Manoeuvres Training Phase (`MT`)
   - Purpose: Builds psychomotor precision through focused practice of manual handling, UPRT recoveries, low-visibility takeoffs/landings, and engine-out precision maneuvers.
   - Characteristics: Conducted outside continuous line flow, allowing the instructor to freeze the simulator, demonstrate, coach, and repeat drills until proficiency is consolidated.
3. Scenario-Based Training Phase (`SBT`)
   - Purpose: Integrates gaps identified during `EVAL` with global and operator-specific threats (e.g., deteriorating approach weather paired with gear/flap anomalies and fuel constraints) to strengthen resilience and TEM.
   - Characteristics: Presents realistic dilemmas without a single scripted answer, maximizing learning through active threat management and crew-led reflection.

### 3.5 Core of Resilience Training

In `Doc 9995`, resilience is not the ability to recite a memorized drill verbatim; it is the capacity to overcome cognitive freeze during unexpected surprise and startle, stabilize the flight path, and rebuild safety margins. Accordingly, EBT scenarios deliberately introduce variability and ambiguity while ensuring every training cycle concludes with supportive, structured debriefing.

---

## 4. Practical Insights: Flight Ops SMS, QA (IEP/SOP), and EBT/CBTA Alignment

### 4.1 Evolving From Baseline EBT to Enhanced/Mixed EBT

`Doc 9995` does not demand mature big-data infrastructure on day one. Carriers begin with the globally validated `Baseline EBT` curriculum and progressively transition toward `Enhanced EBT` by blending their own `FDAP`, `ASAP`, `LOSA`, and historical `EVAL` metrics into customized scenario proportions.

1. Evidence Inputs: Top five operator FOQA/FDAP exceedances, route-specific ASAP/ASR reports, unresolved LOSA threats, and fleet-wide lower-scoring competencies from prior `EVAL` cycles.
2. Scenario Integration: Inject those operator-specific threats directly into upcoming `SBT` missions and reinforce associated manual or procedural defenses in `MT`.
3. Effectiveness Verification: Track over the subsequent 6–12 months whether corresponding line FOQA exceedance rates decline and next-cycle `EVAL` competency scores improve.

{{< callout type="insight" title="Operational Value of Adaptive EBT Allocation" >}}
The defining practical advantage of Baseline EBT is avoiding identical remediation for every crew. If an `EVAL` session shows strong `FPM` manual flying but strained `WLM` and `COM`, the instructor can satisfy essential `MT` items efficiently and invest remaining time in high-workload `SBT` communication and prioritization scenarios.
{{< /callout >}}

{{< callout type="qms" title="Interface With Flight Operations QA (IEP)" >}}
Under legacy checking, QA audits merely verified whether mandated maneuvers were completed on schedule. Under EBT, Flight Operations QA and the Internal Evaluation Program (`AC 120-59B`) must audit process effectiveness: verifying that the EBT curriculum evolves alongside `FDAP`/`LOSA` trends and that instructors consistently respect the boundary between `EVAL` (assessment) and `MT`/`SBT` (coaching).
{{< /callout >}}

{{< callout type="ebt" title="Protecting Psychological Safety Inside EBT Modules" >}}
Resilience cannot develop if pilots fly `MT` and `SBT` defensively out of fear of failing a check. Instructors must explicitly frame the boundary during the pre-session briefing: `EVAL` provides a fair baseline diagnosis, whereas `MT` and `SBT` constitute a protected learning space where safe experimentation drives real behavioral growth.
{{< /callout >}}

### 4.2 Three Implementation Bottlenecks to Avoid

{{< callout type="warning" title="Key Operational Bottlenecks When Implementing Doc 9995 Part I" >}}
- Bottleneck 1 — Legacy checking disguised as EBT: Dividing the syllabus into `EVAL`/`MT`/`SBT` blocks on paper while continuing to hunt for checklist errors and threaten failure during `SBT` defeats the entire EBT model.
- Bottleneck 2 — Rigid simulator time allocation: Spending excess `MT` time on repetitive baseline drills even after a crew demonstrated solid handling in `EVAL` starves the high-value `SBT` debriefing window.
- Bottleneck 3 — Misinterpreting Equivalency of Malfunctions: Treating equivalency as an excuse to skip critical failures—such as dual hydraulic loss or flight control law degradation—creates dangerous training blind spots; a balanced matrix of representative cluster scenarios must be enforced.
{{< /callout >}}

---

## 5. ICAO · FAA · IATA Cross-Reference

| Comparison Item | ICAO `Doc 9995 (Part I)` | FAA `AC 120-54A (AQP)` | IATA `EBT Implementation Guide` |
|---|---|---|---|
| Design Origin | Global accident/ops evidence (`Baseline EBT`) + operator data expansion | Carrier-specific Job Task Analysis (JTA) driving customized training | Practical execution handbook translating Doc 9995 for airline deployment |
| Session Structure | Three-phase module: `EVAL` → `MT` → `SBT` | Maneuvers Validation (MV) + Line Operational Evaluation (LOE) + SPOT | Implementation roadmap for Baseline EBT and Mixed EBT transition |
| Malfunction Selection | Equivalency clustering across Aircraft Generations 1–4 | JTA criticality, currency, and frequency analysis | Fleet-specific EBT assessment and training matrix examples |
| Primary Competency Focus | Nine core competencies + resilience under startle and surprise | Task Proficiency Objectives (TPO/SPO) integrated with CRM | Global airline benchmarking across the nine pilot competencies |

---

## 6. References and Notes

- `ICAO Doc 9995` — Manual of Evidence-based Training, First Edition (2013), Part I
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Annex 6 Part I` — Operation of Aircraft (Chapter 9 Flight Crew Training)
- `IATA` — Evidence-Based Training Implementation Guide / `FAA AC 120-54A` (AQP)

> Note: This post is an educational synthesis organizing the philosophy and modular structure of `ICAO Doc 9995 (Part I)` from an airline flight operations and training perspective. No copyrighted ICAO text or tables are reproduced verbatim; when designing an approved EBT program, always consult the current official `ICAO Doc 9995`, `Doc 9868`, and applicable national aviation authority rules.
