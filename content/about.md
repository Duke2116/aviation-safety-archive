---
title: "소개 (About)"
layout: "single"
url: "/about/"
summary: "ICAO · FAA · IATA 기반 운항 부문 데이터 안전관리(SMS), 운항 품질경영(Flight Ops QA · IEP · SOP), EBT/CBTA 훈련 체계를 집중 정리하는 파일럿 관점 아카이브 소개"
ShowToc: false
---

{{< callout type="summary" title="Archive Mission — Flight Operations Safety · Quality · Competency" >}}
**Aviation SQE Archive**는 국제민간항공기구(**ICAO**), 미국 연방항공청(**FAA**), 국제항공운송협회(**IATA IOSA**)의 규정을 중심으로 **운항 부문(Flight Operations) 데이터 기반 안전관리(SMS · FDAP/FOQA)**, **운항 품질경영(Flight Ops QA · IEP · SOP)**, 그리고 **역량·증거 기반 조종사 훈련(EBT · CBTA · AQP)**에 집중하는 전문 아카이브입니다. 전사적/타 부문(정비·제작 등) 연계 사항은 운항 안전과 직접 맞닿는 인터페이스 위주로만 간결하게 다룹니다.
{{< /callout >}}

## 4대 핵심 영역 (Core Domain Pillars)

{{< pillar-grid >}}

## 운항 부문 통합경영 (Flight Ops IMS: QA · SMS · EBT) 연결 구조

실제 운항본부에서는 **운항 품질경영(Flight Ops QA: SOP·운항표준 준수와 내부평가 IEP)**, **운항 안전관리(SMS: 위험요인 식별·위험통제·안전보증)**, **조종사 훈련체계(EBT/CBTA: 데이터 기반 역량·회복탄력성 강화)**가 하나의 폐루프(Closed-Loop) 데이터 파이프라인으로 연결되어 움직입니다.

```mermaid
flowchart LR
    subgraph QMS["운항 품질경영 (Flight Ops QA · Compliance)"]
        IEP["내부평가 IEP · 운항감사 (AC 120-59B · IOSA FLT)"]
        SOP["조종실 SOP · 운항표준 (AC 120-71B · Doc 8335)"]
    end

    subgraph SMS["데이터 기반 안전관리 (SMS · Intelligence)"]
        DATA["운항 데이터 (FDAP/FOQA · ASAP · LOSA)"]
        SRM["안전위험관리 SRM & 안전보증 SA (Annex 19 · Part 5)"]
    end

    subgraph EBT["역량 · 증거 기반 훈련 (EBT · CBTA)"]
        TRG["역량 평가 & 시나리오 설계 (Doc 9995 · Doc 9868 · AQP)"]
    end

    SOP -->|"SOP · PM · 안정화 접근 기준"| IEP
    IEP -->|"운항 부적합 · 시정조치(CAPA) 데이터"| SRM
    DATA -->|"비행 초과치 & TEM 데이터"| SRM
    SRM -->|"운항 리스크 기반 훈련 우선순위"| TRG
    TRG -->|"교관 표준화 & OB 평가 결과"| SRM
    TRG -->|"운항 자격 · 절차 적합성 검증"| IEP
```

{{< callout type="warning" title="저작권 및 면책 안내" >}}
본 아카이브의 모든 글은 공개된 공식 FAA 자료와 학습용 ICAO·IATA 문서를 바탕으로 구조화하여 재구성한 2차 요약 해설입니다. 법적·운항·인가 실무에 적용할 때에는 반드시 최신 ICAO·FAA 공식 원문과 관할 항공당국(KOCA·FAA·EASA 등)의 현행 규정을 직접 확인하시기 바랍니다.
{{< /callout >}}
