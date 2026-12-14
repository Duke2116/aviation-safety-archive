---
title: "항공안전·품질경영(SMS·QMS)과 EBT/CBTA 마스터 로드맵 소개"
date: 2026-12-14T01:00:00-05:00
draft: false
categories:
  - "cross-reference"
tags:
  - "ICAO"
  - "FAA"
  - "IAQG"
  - "SMS"
  - "QMS"
  - "EBT"
  - "CBTA"
  - "로드맵"
summary: "ICAO Annex/Doc, FAA 규정, IAQG(AS9100/9110) 표준을 관통하는 데이터 기반 안전관리(SMS)·품질경영(QMS)·EBT/CBTA 통합 아카이브의 전체 지도와 28편 연재 로드맵을 소개합니다."
doc_ref: "Archive Master Roadmap"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

현대 항공산업의 운영 거버넌스는 단순히 규정을 지키는 수준을 넘어 **안전관리(SMS)**, **품질경영(QMS)**, **역량·증거 기반 훈련(EBT/CBTA)**이 데이터를 매개로 맞물려 돌아가는 **통합경영시스템(Integrated Management System, IMS)**으로 진화하고 있습니다.

{{< callout type="summary" title="아카이브 3대 핵심 축 (Safety · Quality · Training)" >}}
1. **데이터 기반 안전관리 (SMS · Safety Intelligence)**: 사고·준사고 이후 사후 대응이 아니라 FOQA/FDAP·ASAP·LOSA 데이터를 융합해 위험을 선제적으로 탐지·통제합니다.
2. **항공 품질경영 (QMS · IEP · AS9100/9110)**: 내부평가(IEP)와 적합성 모니터링(Compliance Monitoring)을 통해 운항·정비·제조 프로세스가 표준과 감항 기준대로 일관되게 작동하는지 보증합니다.
3. **역량·증거 기반 훈련 (EBT · CBTA · AQP)**: 안전·품질 데이터에서 도출된 취약 역량을 훈련 시나리오로 전환하고, 관찰가능행동(OB) 평가 데이터를 다시 SMS/QMS로 환류시킵니다.
{{< /callout >}}

| 축 | 핵심 개념 | ICAO 핵심 문서 | FAA / IAQG 핵심 문서 |
|---|---|---|---|
| **데이터 기반 안전관리** | SMS, Safety Intelligence, 비행자료·자발적 보고·정상운항 감사 | Annex 19, Doc 9859, Doc 10000, Doc 10159, Doc 10151 | 14 CFR Part 5, AC 120-92D, AC 120-82(FOQA), AC 120-66C(ASAP), AC 120-90(LOSA), ASIAS |
| **항공 품질경영 (QMS)** | 내부평가(IEP), 적합성 모니터링, 정비·제조 QMS, CAPA | Doc 9760, Annex 6/8 품질시스템 | FAA AC 120-59B(IEP), AC 145-9A(QCM), IAQG AS9100, AS9110 |
| **데이터·역량 기반 훈련** | EBT, CBTA, AQP, 회복탄력성(Resilience) 중심 평가 | Annex 1/6, Doc 9868(PANS-TRG), Doc 9995(EBT), Doc 9941, Doc 10011 | FAA AC 120-54A(AQP) |

---

## 2. SMS · QMS · EBT/CBTA 폐루프 통합 구조

안전 데이터(FDAP/FOQA, ASAP, LOSA), 품질 감사 데이터(QMS/IEP, CAPA), 그리고 훈련 평가 데이터(EBT OB Grading, AQP Grade Sheet)는 **단일 폐루프(Closed-Loop)** 안에서 상호 검증과 개선을 수행합니다.

```mermaid
flowchart LR
    subgraph DataSources["운항 · 품질 데이터 원천"]
        FDAP["FDAP / FOQA (Doc 10000 · AC 120-82)"]
        ASAP["자발적 보고 / ASAP (AC 120-66C)"]
        LOSA["정상운항 감사 / LOSA (AC 120-90)"]
        QMS["품질경영 QMS · IEP · 감사 (AC 120-59B · AS9100/9110)"]
    end

    subgraph SafetyEngine["안전 인텔리전스 및 SMS · QMS 통합"]
        SI["Safety Intelligence (Doc 10159 · ASIAS)"]
        SMS["SMS 위험관리 · 안전보증 (Annex 19 · Part 5)"]
    end

    subgraph TrainingLoop["데이터·역량 기반 훈련"]
        CBTA["CBTA 역량 프레임워크 (Doc 9868 · Doc 9941)"]
        EBT["EBT / AQP 시나리오 설계 및 평가 (Doc 9995 · AC 120-54A)"]
    end

    FDAP --> SI
    ASAP --> SI
    LOSA --> SI
    QMS -->|"적합성 모니터링 · CAPA 데이터"| SMS
    SI --> SMS
    SMS -->|"위험 기반 훈련 우선순위 도출"| EBT
    CBTA -->|"핵심역량 · 관찰가능행동(OB)"| EBT
    EBT -->|"훈련 평가 데이터 피드백"| SMS
    EBT -->|"자격·표준 적합성 검증"| QMS
```

---

## 3. 연재 로드맵 (4단계 28편+)

본 아카이브는 다음 4단계 로드맵을 따라 매주 정기적으로 업데이트됩니다.

{{< callout type="insight" title="4단계 마스터 로드맵 구성 (총 28편)" >}}
1. **Phase 1 — FAA 데이터 기반 SMS · QMS(IEP) · AQP 기반 다지기 (8편)**
   - 14 CFR Part 5 & AC 120-92D, AC 120-82(FOQA), **AC 120-59B(IEP)**, **AC 145-9A(QCM)**, AC 120-54A(AQP), AC 120-66C(ASAP), AC 120-90(LOSA), Order 8000.369C & ASIAS
2. **Phase 2 — ICAO 안전관리 · 국제 감항/항공 품질경영(AS9100/9110) · 안전 인텔리전스 (9편)**
   - Annex 19, Doc 9859(SMM Part 1~2), **Doc 9760 & Annex 6/8(QMS)**, **IAQG AS9100**, **IAQG AS9110**, Doc 10000(FDAP), Doc 10159(Safety Intelligence), Doc 10151(Human Performance)
3. **Phase 3 — ICAO EBT · CBTA · UPRT 훈련 혁신 (6편)**
   - Doc 9868(PANS-TRG), Doc 9995(EBT Part 1~2), Doc 9941(CBTA), Doc 10011(UPRT), Annex 1 & Annex 6 Part I
4. **Phase 4 — ICAO · FAA · IAQG 교차 비교 및 통합경영(IMS) 아키텍처 (5편)**
   - ICAO SMS vs FAA SMS, **QMS vs SMS 통합경영시스템(IMS)**, FDAP vs FOQA, EBT/CBTA vs AQP, 폐루프 데이터 안전·품질·훈련 시스템 설계
{{< /callout >}}

---

## 4. 참고 안내

본 아카이브의 모든 포스팅은 공개된 공식 FAA·IAQG 자료와 학습용 ICAO 자료를 바탕으로 재구성한 요약·분석 콘텐츠입니다.
