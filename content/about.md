---
title: "소개 (About)"
layout: "single"
url: "/about/"
summary: "ICAO · FAA · IAQG 기반 데이터 중심 항공안전관리(SMS), 품질경영(QMS), EBT/CBTA 훈련 체계를 통합 정리하는 전문 아카이브 소개"
ShowToc: false
---

{{< callout type="summary" title="Archive Mission — Safety · Quality · Competency Integration" >}}
**Aviation SQE Archive**는 국제민간항공기구(**ICAO**), 미국 연방항공청(**FAA**), 국제항공우주품질그룹(**IAQG**)의 핵심 규정을 중심으로 **데이터 기반 항공안전관리(SMS · FDAP/FOQA)**, **항공 품질경영(QMS · IEP · AS9100/9110)**, **역량·증거 기반 훈련(EBT · CBTA · AQP)**을 하나의 통합 경영 시스템으로 분석하는 장기 아카이브입니다.
{{< /callout >}}

## 4대 핵심 영역 (Core Domain Pillars)

{{< pillar-grid >}}

## 통합경영시스템 (IMS: QMS · SMS · EBT) 연결 구조

현업 항공 조직에서는 **품질경영(QMS: 절차·표준 준수와 프로세스 무결성)**, **안전관리(SMS: 위험요인 식별·위험통제·안전보증)**, **훈련체계(EBT/CBTA: 데이터 기반 인적 역량 강화)**가 분리되지 않고 하나의 폐루프(Closed-Loop) 데이터 파이프라인으로 작동합니다.

```mermaid
flowchart LR
    subgraph QMS["품질경영 (QMS · Compliance)"]
        IEP["내부평가 IEP · 감사 (AC 120-59B)"]
        STD["품질시스템 · 감항 (AS9100/9110 · Doc 9760)"]
    end

    subgraph SMS["데이터 기반 안전관리 (SMS · Intelligence)"]
        DATA["운항·정비 데이터 (FDAP/FOQA · ASAP · LOSA)"]
        SRM["안전위험관리 SRM & 안전보증 SA (Annex 19 · Part 5)"]
    end

    subgraph EBT["역량 · 증거 기반 훈련 (EBT · CBTA)"]
        TRG["역량 평가 & 시나리오 설계 (Doc 9995 · Doc 9868 · AQP)"]
    end

    STD -->|"표준 절차 & 적합성 기준"| IEP
    IEP -->|"부적합 · 시정조치(CAPA) 데이터"| SRM
    DATA -->|"정량 초과치 & TEM 데이터"| SRM
    SRM -->|"훈련 요구 & 리스크 우선순위"| TRG
    TRG -->|"교관 표준화 & OB 평가 결과"| SRM
    TRG -->|"훈련 기록 · 자격 적합성 검증"| IEP
```

{{< callout type="warning" title="저작권 및 면책 안내" >}}
본 아카이브의 모든 글은 공개된 공식 FAA·IAQG 자료 및 학습용 ICAO 문서를 바탕으로 구조화하여 재구성한 2차 요약 해설입니다. 법적·운항·정비·인가 실무에 적용할 때에는 반드시 최신 ICAO·FAA·IAQG 공식 원문과 관할 항공당국(KOCA·FAA·EASA 등)의 현행 규정을 직접 확인하시기 바랍니다.
{{< /callout >}}
