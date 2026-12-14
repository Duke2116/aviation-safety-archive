---
title: "운항 부문 안전·품질경영(SMS·Flight Ops QA)과 EBT/CBTA 마스터 로드맵 소개"
date: 2026-12-14T01:00:00-05:00
draft: false
categories:
  - "cross-reference"
tags:
  - "ICAO"
  - "FAA"
  - "IATA"
  - "SMS"
  - "Flight Ops QA"
  - "EBT"
  - "CBTA"
  - "로드맵"
summary: "ICAO Annex/Doc, FAA 규정, IATA IOSA를 관통하는 운항 부문 데이터 기반 안전관리(SMS)·운항 품질경영(QA/IEP/SOP)·EBT/CBTA 통합 아카이브의 전체 지도와 28편 연재 로드맵을 소개합니다."
doc_ref: "Archive Master Roadmap"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

현대 항공사 운항본부(Flight Operations)의 운영 거버넌스는 단순히 규정을 지키는 수준을 넘어 **운항 안전관리(SMS)**, **운항 품질경영(Flight Ops QA · IEP · SOP)**, **역량·증거 기반 조종사 훈련(EBT/CBTA)**이 데이터를 매개로 맞물려 돌아가는 **운항 통합경영(Flight Ops IMS)**으로 진화하고 있습니다.

{{< callout type="summary" title="운항 부문 아카이브 3대 핵심 축 (Safety · Quality · Training)" >}}
1. **데이터 기반 운항 안전관리 (SMS · Safety Intelligence)**: 사고·준사고 이후 사후 대응이 아니라 FOQA/FDAP·ASAP·LOSA 데이터를 융합해 운항 위험을 선제적으로 탐지·통제합니다.
2. **운항 품질경영 (Flight Ops QA · IEP · SOP)**: 내부평가(IEP), 조종실 SOP/PM 표준, 적합성 모니터링(Compliance Monitoring)을 통해 운항 절차와 IOSA 기준이 비행 현장에서 일관되게 작동하는지 보증합니다. (정비·전사 부문 연계는 운항 안전과 직접 맞닿는 인터페이스 위주로 다룹니다.)
3. **역량·증거 기반 조종사 훈련 (EBT · CBTA · AQP)**: 운항 안전·품질 데이터에서 도출된 취약 역량을 시뮬레이터 훈련 시나리오로 전환하고, 관찰가능행동(OB) 평가 데이터를 다시 SMS/QA로 환류시킵니다.
{{< /callout >}}

| 축 | 운항 부문 핵심 개념 | ICAO 핵심 문서 | FAA / IATA 핵심 문서 |
|---|---|---|---|
| **데이터 기반 안전관리** | SMS, Safety Intelligence, 비행자료·자발적 보고·정상운항 감사 | Annex 19, Doc 9859, Doc 10000, Doc 10159, Doc 10151 | 14 CFR Part 5, AC 120-92D, AC 120-82(FOQA), AC 120-66C(ASAP), AC 120-90(LOSA), ASIAS |
| **운항 품질경영 (Flight Ops QA)** | 운항 내부평가(IEP), 조종실 SOP/PM, 적합성 모니터링, 운항 감사 | Doc 8335, Doc 9803(LOSA), Annex 6 Part I | FAA AC 120-59B(IEP), AC 120-71B(SOP·PM), IATA IOSA (ORG · FLT) |
| **데이터·역량 기반 훈련** | EBT, CBTA, AQP, 회복탄력성(Resilience) 중심 평가 | Annex 1/6, Doc 9868(PANS-TRG), Doc 9995(EBT), Doc 9941, Doc 10011 | FAA AC 120-54A(AQP) |

---

## 2. 운항 SMS · Flight Ops QA · EBT/CBTA 폐루프 통합 구조

운항 데이터(FDAP/FOQA, ASAP, LOSA), 운항 품질감사 데이터(IEP, IOSA FLT, SOP 적합성), 그리고 조종사 훈련 평가 데이터(EBT OB Grading, AQP Grade Sheet)는 **운항본부 내 단일 폐루프(Closed-Loop)** 안에서 상호 검증과 개선을 수행합니다.

```mermaid
flowchart LR
    subgraph DataSources["운항 · 품질 데이터 원천"]
        FDAP["FDAP / FOQA (Doc 10000 · AC 120-82)"]
        ASAP["자발적 보고 / ASAP (AC 120-66C)"]
        LOSA["정상운항 감사 / LOSA (Doc 9803 · AC 120-90)"]
        QMS["운항 품질경영 QA · IEP · SOP (AC 120-59B · AC 120-71B · IOSA FLT)"]
    end

    subgraph SafetyEngine["운항 안전 인텔리전스 및 SMS · QA 통합"]
        SI["Safety Intelligence (Doc 10159 · ASIAS)"]
        SMS["운항 SMS 위험관리 · 안전보증 (Annex 19 · Part 5)"]
    end

    subgraph TrainingLoop["역량 · 증거 기반 조종사 훈련"]
        CBTA["CBTA 역량 프레임워크 (Doc 9868 · Doc 9941)"]
        EBT["EBT / AQP 시나리오 설계 및 평가 (Doc 9995 · AC 120-54A)"]
    end

    FDAP --> SI
    ASAP --> SI
    LOSA --> SI
    QMS -->|"운항 적합성 · CAPA 데이터"| SMS
    SI --> SMS
    SMS -->|"운항 리스크 기반 훈련 우선순위"| EBT
    CBTA -->|"핵심역량 · 관찰가능행동(OB)"| EBT
    EBT -->|"훈련 평가 데이터 피드백"| SMS
    EBT -->|"자격 · SOP 적합성 검증"| QMS
```

---

## 3. 연재 로드맵 (4단계 28편+)

본 아카이브는 파일럿·운항본부 관점의 4단계 로드맵을 따라 매주 정기적으로 업데이트됩니다.

{{< callout type="insight" title="운항 중심 4단계 마스터 로드맵 구성 (총 28편)" >}}
1. **Phase 1 — FAA 운항 SMS · 운항 QA(IEP·SOP) · AQP 기반 다지기 (8편)**
   - 14 CFR Part 5 & AC 120-92D, AC 120-82(FOQA), **AC 120-59B(IEP)**, **AC 120-71B(SOP·PM)**, AC 120-54A(AQP), AC 120-66C(ASAP), AC 120-90(LOSA), Order 8000.369C & ASIAS
2. **Phase 2 — ICAO 운항 안전관리 · 운항 품질경영(Doc 8335·LOSA·IOSA) · 안전 인텔리전스 (9편)**
   - Annex 19, Doc 9859(SMM Part 1~2), **Doc 8335 & Annex 6 Part I(운항 QA)**, **Doc 9803(LOSA)**, **IATA IOSA(ORG · FLT)**, Doc 10000(FDAP), Doc 10159(Safety Intelligence), Doc 10151(Human Performance)
3. **Phase 3 — ICAO EBT · CBTA · UPRT 조종사 훈련 혁신 (6편)**
   - Doc 9868(PANS-TRG), Doc 9995(EBT Part 1~2), Doc 9941(CBTA), Doc 10011(UPRT), Annex 1 & Annex 6 Part I
4. **Phase 4 — ICAO · FAA · IATA 교차 비교 및 운항 통합경영(IMS) 아키텍처 (5편)**
   - ICAO SMS vs FAA SMS, **운항 QA vs 운항 SMS 통합 운영 모델**, FDAP vs FOQA, EBT/CBTA vs AQP, 운항 중심 폐루프 데이터 안전·품질·훈련 시스템 설계
{{< /callout >}}

---

## 4. 참고 안내

본 아카이브의 모든 포스팅은 공개된 공식 FAA 자료와 학습용 ICAO·IATA 자료를 바탕으로 운항 부문 관점에서 재구성한 요약·분석 콘텐츠입니다.
