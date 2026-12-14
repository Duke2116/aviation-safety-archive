---
title: "항공안전 데이터 관리(SMS·FDAP/FOQA)와 EBT/CBTA 마스터 로드맵 소개"
date: 2026-12-14T09:00:00-05:00
draft: false
categories:
  - "cross-reference"
tags:
  - "ICAO"
  - "FAA"
  - "SMS"
  - "EBT"
  - "CBTA"
  - "FOQA"
  - "FDAP"
  - "로드맵"
summary: "ICAO Annex/Doc과 FAA 규정을 관통하는 데이터 기반 안전관리(SMS·FDAP/FOQA)와 EBT/CBTA·AQP 훈련 체계의 전체 지도 및 아카이브 연재 로드맵을 소개합니다."
doc_ref: "Archive Master Roadmap"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary

현대 항공안전의 핵심 패러다임은 **"사고 이후 대응(Reactive)"**에서 **"운항·훈련 데이터 기반의 선제적·예측적 관리(Proactive & Predictive)"**로 완전히 이동했습니다. 이 변화의 양대 축은 다음과 같습니다.

| 축 | 핵심 개념 | ICAO 핵심 문서 | FAA 핵심 문서 |
|---|---|---|---|
| **데이터 기반 안전관리** | SMS, Safety Intelligence, 비행자료·자발적 보고·정상운항 감사 | Annex 19, Doc 9859, Doc 10000, Doc 10159 | 14 CFR Part 5, AC 120-92D, AC 120-82(FOQA), AC 120-66C(ASAP), AC 120-90(LOSA), ASIAS |
| **데이터·역량 기반 훈련** | EBT, CBTA, AQP, 회복탄력성(Resilience) 중심 평가 | Annex 1/6, Doc 9868(PANS-TRG), Doc 9995(EBT), Doc 9941, Doc 10011 | AC 120-54A(AQP) |

---

## 2. 데이터 기반 안전관리와 EBT/CBTA의 통합 구조

안전 데이터(FDAP/FOQA, ASAP, LOSA)와 훈련 평가 데이터(EBT OB Grading, AQP Grade Sheet)는 따로 노는 시스템이 아니라, **하나의 폐루프(Closed-Loop)**로 연결될 때 진가를 발휘합니다.

```mermaid
flowchart LR
    subgraph DataSources["운항 및 안전 데이터 원천"]
        FDAP["FDAP / FOQA (Doc 10000 · AC 120-82)"]
        ASAP["자발적 보고 / ASAP (AC 120-66C)"]
        LOSA["정상운항 감사 / LOSA (AC 120-90)"]
    end

    subgraph SafetyEngine["안전 인텔리전스 및 SMS"]
        SMS["SMS 위험관리 · 안전보증 (Annex 19 · Doc 9859 · Part 5)"]
        SI["Safety Intelligence (Doc 10159 · ASIAS)"]
    end

    subgraph TrainingLoop["데이터·역량 기반 훈련"]
        CBTA["CBTA 역량 프레임워크 (Doc 9868 · Doc 9941)"]
        EBT["EBT / AQP 시나리오 설계 및 평가 (Doc 9995 · AC 120-54A)"]
    end

    FDAP --> SI
    ASAP --> SI
    LOSA --> SI
    SI --> SMS
    SMS -->|"위험 기반 훈련 우선순위 도출"| EBT
    CBTA -->|"핵심역량 · 관찰가능행동(OB)"| EBT
    EBT -->|"훈련 평가 데이터 피드백"| SMS
```

---

## 3. 연재 로드맵 (4단계 22편+)

본 아카이브는 다음 4단계 로드맵을 따라 매주 정기적으로 업데이트됩니다.

1. **Phase 1 — FAA 데이터 기반 SMS & AQP 기반 다지기 (6편)**
   - 14 CFR Part 5 & AC 120-92D, AC 120-82(FOQA), AC 120-54A(AQP), AC 120-66C(ASAP), AC 120-90(LOSA), Order 8000.369C & ASIAS
2. **Phase 2 — ICAO 안전관리 및 안전 인텔리전스 (6편)**
   - Annex 19, Doc 9859(SMM Part 1~2), Doc 10000(FDAP), Doc 10159(Safety Intelligence), Doc 10151(Human Performance)
3. **Phase 3 — ICAO EBT · CBTA · UPRT 훈련 혁신 (6편)**
   - Doc 9868(PANS-TRG), Doc 9995(EBT Part 1~2), Doc 9941(CBTA), Doc 10011(UPRT), Annex 1 & Annex 6 Part I
4. **Phase 4 — ICAO vs FAA 교차 비교 및 통합 아키텍처 (4편)**
   - SMS 비교, FDAP vs FOQA, EBT/CBTA vs AQP, 폐루프 데이터 안전·훈련 시스템 설계

---

## 4. 참고 안내

본 아카이브의 모든 포스팅은 공개된 공식 FAA 자료와 학습용 ICAO 자료를 바탕으로 재구성한 요약·분석 콘텐츠입니다.
