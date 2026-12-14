---
title: "ICAO Doc 9859 (SMM) 핵심 정리 ①: 안전위험관리(SRM)와 안전보증(SA)의 폐루프"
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
summary: "ICAO Doc 9859(제4판) 기반 안전위험관리(SRM)의 위험요인 식별·위험평가·경감 절차와 안전보증(SA)의 통제 유효성 검증, 변화관리(MOC)가 이루는 폐루프 메커니즘을 운항 실무 관점에서 정리합니다."
doc_ref: "ICAO Doc 9859 (Part 1)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9859 (Safety Management Manual, SMM)` 제4판은 `Annex 19`의 추상적인 국제표준을 항공사 및 항공당국 현장에서 실제로 구현할 수 있도록 풀어낸 최상위 실무 매뉴얼입니다. 제4판은 전체 9개 장을 3개 테마(안전관리 기초 / 안전 인텔리전스 개발 / 안전관리 이행)로 구성하고 있으며, 그중 항공사 SMS의 심장 역할을 하는 것이 바로 제2장·제9장에 상세히 담긴 안전위험관리(Safety Risk Management, SRM)와 안전보증(Safety Assurance, SA), 그리고 변화관리(Management of Change, MOC)가 이루는 폐루프(Closed-Loop) 구조입니다.

| 핵심 프로세스 | Doc 9859 핵심 질문 | 운항 부문 실무 작동 방식 |
|---|---|---|
| 안전위험관리 (SRM) | "운항 시스템에 어떤 위험요인이 있으며, 어느 수준까지 낮춰야 하는가?" | 위험요인 식별(Reactive·Proactive), 위험도(빈도×심각도) 평가, 허용 가능 수준 결정 및 통제수단 설계 |
| 안전보증 (SA) | "우리가 설계한 운항 통제수단이 현장에서 실제로 작동하고 있는가?" | FDAP·자발적 보고·내부감사(QA)·조사 데이터를 통해 통제수단 유효성 검증 및 신규 위험 탐지 |
| 변화관리 (MOC) | "새로운 변화가 기존 운항 리스크 지형을 어떻게 바꾸는가?" | 신규 기종·신규 노선·SOP 개정·인력/조직 개편·외부 위탁 변경 시 도입 전 SRM 재가동 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `ICAO Doc 9859`는 안전관리의 본질을 정적인 매뉴얼 작성이 아니라, SRM(사전 위험 설계)과 SA(사후·상시 운항 데이터 검증)가 맞물려 돌아가는 동적 폐루프로 정의합니다.
2. 위험요인(Hazard)은 사고 자체나 인간 실수가 아니라 "사고·피해를 유발할 잠재력이 있는 상태나 객체"로 정의하며, 이 구분이 명확해야 조종사 개인 비난이 아닌 시스템 통제수단 설계로 이어집니다.
3. 변화관리(MOC)는 SA 영역에 배치되어 있지만 실제 작동 시 SRM을 다시 호출(Trigger)하는 연결고리이며, 운항 환경·기재·절차 변화가 낳는 숨은 리스크 드리프트(Risk Drift)를 차단합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Doc 9859` 제4판은 법적 구속력을 갖는 `Annex 19`의 하부 지침서(Guidance Material)입니다. 본 연재에서는 `Doc 9859`를 두 편으로 나누어 다루며, 1편에서는 제1테마(Ch.1~3 안전관리 기초·문화)와 제3테마(Ch.8~9 SSP·SMS 구현)의 핵심 엔진인 SRM·SA·MOC 폐루프를 집중 정리하고, 2편에서는 제2테마(Ch.4~7 안전성과지표 SPI/SPT 및 SDCPS 안전데이터 분석·보호)를 심층 분석합니다.

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 (SMS 4대 구성요소 표준)"]
    SMM["ICAO Doc 9859 제4판 (SMM 통합 실무 가이드)"]

    subgraph Theme1["제1테마: 안전관리 기초 (Ch.1 ~ Ch.3)"]
        T1["통합 위험관리 · 인적요인 · 안전문화"]
    end

    subgraph Theme2["제2테마: 안전 인텔리전스 (Ch.4 ~ Ch.7) -> 2편 심층"]
        T2["SPI/SPT · SDCPS · 안전분석 · 데이터 보호"]
    end

    subgraph Theme3["제3테마: 안전관리 이행 (Ch.8 ~ Ch.9)"]
        T3["국가 SSP(Ch.8) 및 항공사 SMS(Ch.9) 운영"]
    end

    ANNEX19 --> SMM
    SMM --> Theme1
    SMM --> Theme2
    SMM --> Theme3
    Theme1 -->|"SRM 위험평가 논리"| Theme3
    Theme2 -->|"SA 모니터링 데이터 공급"| Theme3
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 Hazard vs. Consequence vs. Risk의 엄격한 구분

`Doc 9859` 실무에서 가장 흔한 오류는 위험요인(Hazard)과 결과(Consequence), 그리고 방어벽 실패를 혼동하는 것입니다. 운항 사례로 정확히 구분하면 다음과 같습니다.

| 개념 | Doc 9859 정의 관점 | 운항 부문 구체 사례 (비정밀·복잡 공항 접근) |
|---|---|---|
| 위험요인 (Hazard) | 항공기 손상·인명 피해를 유발하거나 기여할 잠재력이 있는 조건 또는 객체 | 15노트 이상의 돌풍성 배풍, 급경사 강하각 활주로, 모호한 STAR 감속 지시 |
| 잠재적 결과 (Consequence) | 위험요인이 통제되지 않았을 때 발생할 수 있는 원치 않는 결과 | 불안정 접근(Unstabilized Approach) 후 활주로 종단 이탈(Runway Excursion) |
| 안전위험 (Safety Risk) | 결과의 발생 가능성(Likelihood)과 심각도(Severity)의 조합 | 현행 SOP·훈련 하에서 해당 공항 배풍 접근 시 활주로 이탈이 일어날 예상 빈도 및 피해 크기 |

### 3.2 안전위험관리(SRM) 3단계 및 위험도 수용 기준

1. 위험요인 식별(Hazard Identification)
   - 사후적(Reactive) 방법: 사고·준사고(Occurrence) 조사, 의무 보고 분석
   - 선제적(Proactive) 방법: 일상 운항 FDAP/FOQA 추세 감시, 자발적 조종사 보고(ASR/ASAP), 정상운항 안전감사(LOSA), 운항 품질감사(IEP)
   - 특히 `Doc 9859` 제4판은 시스템적·맥락적 관점을 강조하며, 단순 설비 결함뿐 아니라 조직 압력, 스케줄 피로, 외부 인터페이스(지상조업·관제)까지 식별 범위로 둡니다.

2. 안전위험 평가(Safety Risk Assessment)
   - 식별된 각 결과에 대해 심각도(Severity: 예 A~E 또는 5~1)와 발생 가능성(Probability/Likelihood: 예 5~1)을 매트릭스로 평가합니다.
   - 평가 결과는 통상 3개 영역으로 나뉩니다: 수용 불가(Intolerable — 즉시 운항 제한 또는 중단 후 통제 필수), 경감 후 수용 가능(Tolerable — 비용·운영 실현 가능성을 고려해 합리적으로 달성 가능한 최저 수준(ALARP) 또는 수용 가능 수준까지 추가 통제 후 승인), 수용 가능(Acceptable — 현행 통제 유지).

3. 안전위험 경감 및 통제(Safety Risk Mitigation)
   - 위험을 줄이기 위한 방어벽(Defenses)을 세 가지 범주로 설계합니다: 기술·설비적 방어(Technology: 예 EGPWS, ROPS, HUD), 규정·절차적 방어(Regulations/SOP: 예 안정화 접근 고도 기준 강화, 배풍 제한치 하향), 훈련적 방어(Training: 예 시뮬레이터 비정상 접근 복행 훈련).
   - 통제수단 도입 후에는 반드시 잔여 위험(Residual Risk)을 재평가하고, 새로운 통제수단이 또 다른 부차적 위험(Substitute Risk)을 만들지 않는지 확인해야 합니다.

### 3.3 안전보증(SA)과 변화관리(MOC)의 역할

`Doc 9859` 제9장에서 강조하는 안전보증(SA)은 SRM이 종이 위에서 끝나는 것을 막는 검증 장치입니다.

- 안전성과 모니터링 및 측정: 사전에 정의한 안전성과지표(SPI)와 목표(SPT)를 통해 일상 운항에서 위험 통제수단이 효과를 내는지 추적합니다.
- 변화관리(MOC): 기종 추가, 신규 취항지 개설, RNAV/RNP 절차 도입, 정비 외주화, 조종사 훈련 주기 변경, 전자비행정보(EFB) 소프트웨어 개편 등 내외부 변화가 발생하면, 변화가 운항 현장에 적용되기 전에 공식 MOC 프로세스를 가동해 잠재 위험을 식별하고 SRM으로 넘깁니다.
- 지속적 개선: 내부 감사, 경영검토(Safety Review Board), 시정조치(CAPA) 추적 결과를 바탕으로 SMS 프로세스 자체의 성숙도를 높입니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 운항본부 SRM - SA - MOC 폐루프 아키텍처

운항본부에서 신규 노선 취항이나 SOP 개정 같은 변화가 일어날 때 SRM, SA, MOC가 어떻게 데이터를 주고받는지 흐름으로 도식화하면 다음과 같습니다.

```mermaid
flowchart LR
    CHG["운항 변화 발생 (신규 취항 · SOP 개정 · 기종 도입)"]
    MOC["변화관리 (MOC) 영향도 스크리닝"]
    HID["위험요인 식별 (FDAP · 보고 · LOSA · 외부정보)"]
    RISK["위험도 평가 및 통제수단 설계 (기술 · SOP · 훈련)"]
    APP["경영진 · 안전검토위원회 (SRB) 잔여위험 승인"]
    OPS["실제 운항 현업 적용"]
    SA["안전보증 (SA: SPI 모니터링 · 운항QA 감사 · FDAP 검증)"]

    CHG --> MOC --> HID --> RISK --> APP --> OPS --> SA
    SA -->|"통제 유효성 확인됨"| OPS
    SA -->|"통제 실패 또는 리스크 드리프트 발견"| HID
```

### 4.2 통제수단 계층과 운항 품질·훈련 연계

{{< callout type="insight" title="통제수단 위계: '조종사 주의 당부'는 가장 약한 방어벽입니다" >}}
위험평가 후 수립되는 시정조치나 통제수단이 매번 "조종사 안전 공지 발송(Read & Sign)"이나 "주의 촉구"에 머무른다면, 그 SMS는 현장에서 작동하지 않을 가능성이 높습니다. 공지나 단순 지침은 인적 오류 앞에서 쉽게 무력화됩니다. 우선순위는 공학적·시스템적 차단(예: 항공기 경보/차트 DB 업데이트) → 운항 제한·SOP 구조 개선(예: 교차확인 절차 명문화) → 시나리오 기반 훈련(EBT/AQP) → 마지막 보조 수단으로서의 공지 순으로 설계해야 합니다.
{{< /callout >}}

{{< callout type="qms" title="운항 품질보증(IEP · SOP)과의 통합 운영" >}}
운항 QA(적합성 모니터링)가 정기적으로 확인하는 항목 중 하나는 "MOC를 통해 도입된 새 SOP가 실제로 조종실에서 준수되고 있는가"입니다. 만약 QA 감사와 `LOSA` 관찰에서 조종사들이 새 절차를 일관되게 우회(Workaround)하고 있다면, 그것은 조종사의 태도 문제가 아니라 SRM 단계에서 현장 작업부하나 현실 제약을 잘못 평가한 통제수단 설계 실패를 의미합니다. 이 신호가 즉시 SA를 통해 SRM 재평가로 올라가야 합니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT / CBTA 훈련을 통한 통제수단 효과 입증" >}}
신규 위험 통제수단으로 특정 비정상 절차 훈련을 추가했다면, `SA` 단계에서는 "훈련을 100% 이수했다"는 출석 기록만으로 통제 유효성을 선언해서는 안 됩니다. `EBT` 평가 데이터(예: 관련 핵심역량 OB 점수 변화)와 이후 실제 운항 `FDAP` 초과치 감소 추세를 함께 검증해야 비로소 Doc 9859가 요구하는 안전보증 폐루프가 완성됩니다.
{{< /callout >}}

{{< callout type="warning" title="위험평가 매트릭스 운용 시 흔한 함정" >}}
- 주관적 숫자 끼워맞추기: 통제수단 도입을 회피하거나 반대로 빠르게 통과시키기 위해 심각도와 빈도를 자의적으로 낮춰 잡는 경향이 있습니다. 과거 사내 FDAP 빈도, 보고 건수, 유사 기종 글로벌 통계를 근거로 빈도 등급(Likelihood)의 정량 기준을 사전에 정의해야 합니다.
- 잔여위험(Residual Risk) 승인 책임 불명확: 고위험 사안을 실무 안전담당자 선에서 승인 처리하면 안 됩니다. 위험 등급별로 승인이 가능한 의사결정 계층(운항본부장 vs. 안전검토위원회 SRB vs. 최고책임자)을 명확히 매핑해야 합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9859` (제4판 Ch.2·8·9) | FAA `14 CFR Part 5` & `AC 120-92D` | IATA `IOSA` (ORG · FLT) |
|---|---|---|---|
| SRM 구조 | Hazard 식별 → Risk 평가(빈도×심각도) → 경감(통제) → 잔여위험 수용 | `Subpart C (§§ 5.51–5.57)`: 시스템 분석 선행 강조, 외부 연계 주체 통보(`§ 5.57`) 법제화 | 전사 및 운항 부문 위험평가·완화 프로세스 유지 감사(`ORG` / `FLT`) |
| SA 구조 | 안전성과 모니터링(SPI/SPT) + 변화관리(MOC) + 지속 개선 | `Subpart D (§§ 5.71–5.75)`: 7대 모니터링 채널, 성과 평가 및 시정조치 의무화 | 내부 품질감사·적합성 모니터링(QA) 결과의 SMS 연계 검증 |
| 변화관리 (MOC) | SMS 안전보증(SA)의 핵심 하위 요소로 배치하며 SRM과 연동 | `§ 5.51`에서 시스템/운영 환경 변화 시 SRM 프로세스를 의무 발동하는 트리거로 명시 | 운항·조직·기재 주요 변경 시 공식 위험평가 수행 여부 감사 |
| 인적요인·안전문화 | 제3장(Safety Culture)을 독립 장으로 두어 공정문화와 맥락 이해 강조 | `Subpart B·E`에서 비징벌적 보고 환경 및 전사 안전 소통 의무화 | 경영진 안전 정책, 비징벌 보고, 인적요인 고려 감사 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9859` — Safety Management Manual (SMM), Fourth Edition
- `ICAO Annex 19` — Safety Management, Second Edition
- `FAA 14 CFR Part 5` — Safety Management Systems / `FAA AC 120-92D`
- `IATA IOSA Standards Manual (ISM)` — ORG & FLT Sections

> 안내: 본 글은 ICAO Doc 9859의 저작권을 준수하여 원문 도표나 문장을 복제하지 않고, 운항 부문 SRM·SA·MOC 실무 적용 관점에서 구조를 재해석·요약한 학습 안내서입니다. 실제 규정 적용 및 SMS 매뉴얼 작성 시에는 공식 발간본과 관할 항공당국의 지침을 확인하시기 바랍니다.
