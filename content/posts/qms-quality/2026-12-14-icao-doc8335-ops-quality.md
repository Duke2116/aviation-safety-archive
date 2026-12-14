---
title: "ICAO Doc 8335 & Annex 6 Part I: 운항 품질관리(Flight Ops QA)·운항통제 및 지속적 감독 체계"
date: 2026-12-14T04:30:00-05:00
weight: 12
draft: false
categories:
  - "qms-quality"
tags:
  - "ICAO"
  - "Doc 8335"
  - "Annex 6"
  - "운항 품질관리"
  - "AOC"
  - "운항통제"
  - "적합성 모니터링"
summary: "ICAO Doc 8335(제6판)와 Annex 6 Part I을 중심으로 운항증명(AOC) 보유 항공사의 운항통제(Operational Control), 비행안전문서시스템, 운항 품질시스템(QA)·적합성 모니터링 및 국가 지속적 감독 체계를 정리합니다."
doc_ref: "ICAO Doc 8335 & Annex 6 Part I"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

상업 항공운송 사업자가 안전하게 비행기를 띄우기 위해서는 사후 위험을 관리하는 SMS(`Annex 19`)뿐 아니라, 운항 기준과 표준절차를 정확히 설계·유지·검증하는 운항 품질기반(Quality Foundation)이 먼저 탄탄해야 합니다. 국제민간항공기구(ICAO)의 `Annex 6 Part I (Operation of Aircraft — International Commercial Air Transport — Aeroplanes)`은 국제 상업운항 항공사의 법적·운항적 기준을 규정하며, `ICAO Doc 8335 (Manual of Procedures for Operations Inspection, Certification and Continued Surveillance)` 제6판(2022)은 항공당국이 운항증명(Air Operator Certificate, AOC)을 심사·교부하고 지속적으로 감독하는 절차와, 운항사가 갖추어야 할 조직·운항통제·품질보증(QA)·문서체계 기준을 상세히 제시합니다.

| 핵심 축 | 근거 문서 | 운항 부문(Flight Operations) 핵심 의미 |
|---|---|---|
| AOC 인가 및 지속 감독 | `ICAO Doc 8335` (Parts I–V) | 항공사의 조직·인력·운항매뉴얼·훈련체계·운항통제 능력을 5단계로 심사하고, 교부 후 지속 감시(Surveillance) 수행 |
| 운항통제 (Operational Control) | `Annex 6 Part I Ch.4` & `Doc 8335 Part II` | 비행의 개시·계속·회항·종료에 대한 권한과 책임 체계(운항사 · 기장 PIC · 운항관리사 FOO 협력 구조) |
| 비행안전문서시스템 | `Annex 6 Part I Ch.3` | 운항매뉴얼(OM), MEL, QRH, 노선·공항 브리핑 등 조종실·현장 문서의 일관성, 최신성 및 인적요인 기반 가독성 관리 |
| 운항 품질시스템 (Flight Ops QA) | `Doc 8335` & `Annex 6` 연계 | 운항 절차·법규·매뉴얼 준수 여부(Compliance)를 독립적으로 감사하고 시정조치(CAPA)를 추적하는 내부 통제 체계 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `ICAO Doc 8335`와 `Annex 6 Part I`은 항공사 운항본부의 존재 기반인 운항증명(AOC), 운항통제(Operational Control), 그리고 비행안전문서시스템의 국제 기준을 정의합니다.
2. 운항 품질관리(Flight Ops QA / 적합성 모니터링)는 "정해진 운항매뉴얼과 법규대로 실제로 운항하고 있는가(Conformance)"를 독립 검증하여, 위험관리 중심의 SMS가 흔들리지 않도록 바닥을 받쳐주는 역할을 합니다.
3. AOC는 한 번 취득하면 끝나는 면허가 아니라, 사내 QA 내부감사와 국가 항공당국(CAA)의 지속적 감시(기지검사·램프검사·운항실 점검)를 통해 상시 입증해야 하는 동적 자격입니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Annex 6 Part I`이 "상업운항 항공사가 반드시 충족해야 하는 국제표준(SARPs)"을 선언한다면, `Doc 8335`는 그 표준을 국가 항공당국(CAA)과 항공사가 현장 절차(인가 5단계, 운항본부 조직, 지속 감시 프로그램, 리스·Article 83 bis 협정 등)로 구현하는 구체적인 절차 매뉴얼입니다. 현업 항공사에서는 이 체계가 `IATA IOSA (ORG·FLT)` 감사 표준 및 미국 `FAA AC 120-59B (IEP)` 내부평가 체계와 직접 대응됩니다.

```mermaid
flowchart TD
    ANNEX6["ICAO Annex 6 Part I (국제 상업운항 표준 SARPs)"]
    DOC8335["ICAO Doc 8335 제6판 (운항검사 · AOC 인가 · 지속감독 매뉴얼)"]

    subgraph StateOversight["국가 항공당국 (CAA) 감독 축"]
        CERT["Part III: AOC 5단계 인증 심사"]
        SURV["Part IV: 지속적 안전감시 (기지 · 램프 · 노선점검)"]
        LEASE["Part V: 리스 · 전세 · Article 83 bis 및 외국항공사 감시"]
    end

    subgraph AirlineOps["항공사 운항본부 품질 · 통제 축"]
        OPSCTRL["운항통제 (Operational Control: 운항사 · PIC · FOO)"]
        DOCSYS["비행안전문서시스템 (OM · SOP · MEL · QRH 관리)"]
        OPSQA["운항 품질시스템 (QA · 적합성 모니터링 · CAPA)"]
        SMS["Annex 19 SMS · FDAP 연계"]
    end

    ANNEX6 --> DOC8335
    DOC8335 --> StateOversight
    ANNEX6 --> AirlineOps
    CERT -->|"인가 및 OpSpecs 교부"| OPSCTRL
    SURV -->|"외부 점검 및 시정요구"| OPSQA
    OPSQA <-->|"적합성 감사 vs. 리스크 검증"| SMS
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 ICAO Doc 8335(제6판)의 5부(Parts I–V) 구성

| Part | 제목 | 핵심 내용 및 운항 부문 접점 |
|---|---|---|
| Part I | The State Safety Oversight System | 시카고 협약상 국가의 감독 책임, 항공당국(CAA) 조직·법령 체계, 운항감독관(Flight Operations Inspector)의 자격·훈련 기준 |
| Part II | The Commercial Air Transport Operator | 운항사의 안전·규정준수 최종 책임, 경영진 구조(Accountable Manager, 운항본부장, 수석조종사 등), 운항통제 및 내부 SMS/품질 거버넌스 |
| Part III | The Air Operator Certification Process | AOC 취득을 위한 5단계 심사(1.사전신청 → 2.공식신청 → 3.서류평가 → 4.현장검사·시범비행 → 5.AOC 및 운항기준 OpSpecs 교부) 및 변경·갱신 절차 |
| Part IV | Continuing Safety Oversight of the Operator by the State | AOC 교부 이후 국가의 지속 감시 프로그램(기지검사, 램프검사, 조종실 노선점검, 훈련기관 점검) 및 시정조치·집행 정책 |
| Part V | Lease, Charter and Interchange Operations, and Foreign Operator Surveillance | 임차(Wet/Dry Lease)·전세·공동운항 시 안전감독 책임 구분, 시카고 협약 `Article 83 bis`에 따른 등록국-운항국 간 감독권한 이양, 외국 항공사 램프검사 |

### 3.2 Annex 6 Part I의 운항 품질·통제 핵심 조항

1. 운항통제(Operational Control, Chapter 4)
   - 비행의 시작(Initiation), 계속(Continuation), 회항(Diversion), 종료(Termination)에 대한 통제 권한은 항공사(Operator)에 있으며, 승인된 운항통제 및 감시 방식에 따라 기장(Pilot-in-Command, PIC) 및 해당 시 운항관리사(Flight Operations Officer/Dispatcher)에게 위임·공유됩니다.
   - 운항 품질 관점에서 핵심은 기장과 운항관리사 간 공동 책임(Shared Responsibility) 또는 상호 검증 인터페이스가 비행계획·연료·기상·MEL·NOTAM 변경 시 끊기지 않고 기록·유지되는지 확인하는 것입니다.

2. 비행안전문서시스템(Flight Safety Documents System, Chapter 3)
   - `Annex 6 Part I` Chapter 3는 항공사가 운항 인력의 실무 안내를 위해 통합된 비행안전문서시스템을 구축하도록 요구합니다.
   - 단순한 문서 보관이 아니라, 인적요인(Human Factors) 원칙을 반영해 조종실과 운항통제실에서 정보를 빠르고 오류 없이 찾고 적용할 수 있도록 구성해야 하며(예: OM Part A/B/C/D 체계, EFB 배포 통제, 개정 이력 및 유효성 검증), 외부 규정 변경이나 사내 SOP 수정 시 문서 간 불일치(예: FCOM과 사내 OM 불일치)를 막는 품질 관리가 핵심입니다.

3. 운항 품질시스템(Quality System)과 SMS의 공존
   - 전통적인 운항 품질시스템(Compliance Monitoring / Flight Ops QA)은 "규정과 승인된 매뉴얼에 100% 부합하는가"를 검증하고, `Annex 19`의 SMS는 "그 규정과 매뉴얼을 지키는 상태에서 남아 있는 운항 위험은 안전한가"를 관리합니다.
   - `Doc 8335`는 항공사가 조직 내부에서 스스로 규정 적합성과 운항 표준을 감시하고 부적합(Findings)을 시정(CAPA)할 수 있는 내부 역량을 갖추었는지를 AOC 심사 및 지속 감시의 핵심 기준으로 봅니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 운항 QA(적합성 모니터링) - 국가 감시 - SMS의 통합 루프

항공사의 운항 품질팀(Flight Ops QA)은 외부 감독관(CAA)이나 IOSA 감사관이 지적하기 전에 사내 운항 부적합을 먼저 발견하고 근본원인을 고치는 1차 방어선입니다.

```mermaid
flowchart LR
    STD["규정 · OpSpecs · 운항매뉴얼 (OM · SOP)"]
    OPS["일상 비행운항 · 운항통제 (PIC · FOO)"]
    QA["사내 운항 QA 감사 (노선 · 문서 · 훈련 · 기록 점검)"]
    CAA["국가 지속감시 (CAA 기지 · 램프 · 노선검사)"]
    FIND["부적합 발견 (Finding: 규정 · 절차 이탈)"]
    RCA["근본원인 분석 (문서 모호성 · 시스템 병목 · 훈련 부족)"]
    CAPA["시정 및 예방조치 (CAPA: 매뉴얼 개정 · EBT 반영 · SRM 연계)"]

    STD --> OPS
    OPS --> QA
    OPS -.->|"외부 표본 감시"| CAA
    QA --> FIND
    CAA --> FIND
    FIND --> RCA --> CAPA --> STD
```

### 4.2 운항 품질 실무, SMS 및 EBT/CBTA 연계 포인트

{{< callout type="qms" title="운항 품질감사(Flight Ops QA)의 4대 핵심 점검 대상" >}}
1. 운항통제 기록 및 의사결정 무결성: 비행전 브리핑·Dispatch Release·최저연료/회항 의사결정·MEL 적용 절차가 `Annex 6` 및 사내 OM 기준과 일치하는가.
2. 비행안전문서시스템 동기화: 항공기 제작사(OEM) FCOM/QRH 개정, 공항 차트(Jeppesen/LIDO) 변경, EFB 데이터베이스 유효기간과 사내 OM/SOP가 충돌 없이 적시에 배포되는가.
3. 승무원 자격 및 최신화(Currency) 통제: 기종한정, 계기·야간·특수공항(CAT II/III, RNP AR, ETOPS) 자격, 조종사 휴식·비행시간 제한(FTL)이 스케줄 배정 시점에서 시스템적으로 차단·검증되는가.
4. 시정조치(CAPA) 실효성 검증: 과거 감사에서 지적된 사항이 단순 서류 답변으로 종결되지 않고, 실제 조종실·운항통제 현장에서 재발하지 않는지 추적 검증(Follow-up Audit)하는가.
{{< /callout >}}

{{< callout type="insight" title="운항 QA(적합성)와 운항 SMS(리스크)가 충돌할 때의 해법" >}}
조종실 현장에서 특정 SOP를 조종사들이 반복적으로 위반하는 사례가 QA 감사에서 적발되었을 때, 단순 QA 관점은 "절차 미준수이므로 재교육 또는 주의"로 끝내기 쉽습니다. 반면 성숙한 운항본부는 해당 QA 지적 데이터를 SMS의 위험관리(SRM) 및 인적요인 분석으로 넘겨 "왜 유능한 조종사들이 그 절차를 지키기 어려웠는가(예: 접근 고도 1,000ft 직전 과도한 체크리스트·라디오 작업부하 집중)"를 진단하고 SOP 자체를 재설계합니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT / CBTA 훈련 품질과의 연결" >}}
`Doc 8335`의 AOC 인가 및 지속 감시 범위에는 승무원 훈련 프로그램과 모의비행장치(FSTD) 적합성, 교관·평가관(TRE/TRI) 자격 관리가 포함됩니다. 항공사가 전통적 체크 방식에서 `EBT(Doc 9995)` 또는 `CBTA(Doc 9868)`로 전환할 때, 운항 QA는 교관의 평가 표준화 유지, 훈련 기록의 무결성, 평가 기준(OB Grading) 준수 여부를 독립적으로 감사하여 교육품질 보증(Training QA)을 수행합니다.
{{< /callout >}}

{{< callout type="warning" title="리스(Lease) · 공동운항 · 위탁 운항 시 품질 사각지대 주의" >}}
`Doc 8335 Part V`가 별도 파트로 다룰 만큼 실무 사고·감사 결함이 잦은 영역이 바로 항공기 임차(Wet/Dry Lease)와 외부 위탁입니다. `Article 83 bis` 협정 여부와 관계없이, 임차 기재의 MEL 기준·문서 언어·정비감항 인터페이스·운항통제 책임 소재가 불명확하면 운항 품질과 안전관리에 치명적 공백이 생깁니다. 도입 전 MOC(변화관리)와 사전 QA 심사가 반드시 병행되어야 합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 8335` & `Annex 6 Part I` | FAA `14 CFR Part 121` & `AC 120-59B (IEP)` | IATA `IOSA (ORG · FLT)` |
|---|---|---|---|
| 운항 인가 및 기준 | `Doc 8335 Part III`(AOC 5단계 인증) + `Annex 6 Part I`(운항 표준) | `14 CFR Part 119`(운항증명) + `Part 121`(정기운송) + FAA Order 8900.1(FSIMS) 감독 지침 | `IOSA Standards Manual(ISM)`: 항공사의 운항·품질 시스템을 ISARPs 기준으로 글로벌 표준화 감사 |
| 운항 품질보증 체계 | 운항 품질시스템 및 적합성 모니터링을 통한 지속적 규정 준수 검증 | `FAA AC 120-59B`: 항공사 내부의 독립적 평가 프로그램(IEP)으로 규정 적합성과 시스템 유효성 동시 점검 | `ORG 2`/`ORG 3` 품질보증 프로그램과 `FLT` 전 영역 적합성 감사 요구 |
| 문서 및 운항통제 | `Annex 6 Ch.3` 비행안전문서시스템, `Ch.4` 운항통제(Operator·PIC·FOO) | `Part 121` Manual Requirements 및 Dispatch/Flight Release 공동책임(`Operational Control`) | `FLT 1` 운항관리·운항통제 및 `FLT 2`/`ORG` 문서 통제 기준 |
| 감시 및 갱신 방식 | `Doc 8335 Part IV`: 항공당국의 지속 감시(Surveillance) 프로그램 | FAA SAS(Safety Assurance System) 기반 리스크 맞춤형 지속 감시 | 2년 주기 정기 감사에서 Risk-based IOSA(RBI) 체계로 진화 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 8335` — Manual of Procedures for Operations Inspection, Certification and Continued Surveillance (Sixth Edition, 2022)
- `ICAO Annex 6 Part I` — Operation of Aircraft — International Commercial Air Transport — Aeroplanes
- `ICAO Annex 19` — Safety Management (SMS와의 연계)
- `FAA AC 120-59B` — Air Carrier Internal Evaluation Programs / `IATA IOSA Standards Manual (ISM)`

> 안내: 본 글은 ICAO Doc 8335 및 Annex 6 Part I의 저작권을 준수하여 원문을 전재하지 않고, 항공사 운항 품질관리(Flight Ops QA)·운항통제·지속적 감독 실무 관점에서 핵심 구조를 요약·재구성한 학습 안내서입니다. 실제 AOC 인가 및 감사 대응 시에는 관할 항공당국 규정과 공식 ICAO 발간본을 직접 확인하시기 바랍니다.
