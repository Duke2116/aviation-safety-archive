---
title: "ICAO Doc 10159 (Safety Intelligence Manual): 데이터에서 안전 인텔리전스로의 전환"
date: 2026-12-14T05:30:00-05:00
weight: 16
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 10159"
  - "Safety Intelligence"
  - "Annex 19"
  - "SDCPS"
  - "데이터 융합"
  - "의사결정"
summary: "ICAO Doc 10159(Safety Intelligence Manual, 2025년 초판)와 Annex 19 Amendment 2를 기반으로, 파편화된 운항 안전데이터를 안전정보를 거쳐 실행 가능한 안전 인텔리전스(Safety Intelligence)로 전환하는 성숙도 모델과 융합 거버넌스를 정리합니다."
doc_ref: "ICAO Doc 10159"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

국제민간항공기구(ICAO)의 `Doc 10159`(Safety Intelligence Manual, 초판 2025년 발간)는 `ICAO Annex 19(안전관리)` 개정 2차(Amendment 2)에서 강화된 안전 인텔리전스 개발(Development of Safety Intelligence) 및 안전데이터 수집·처리시스템(SDCPS) 조항을 실무적으로 지원하기 위해 제정된 최신 핵심 지침입니다. 과거 `Doc 9859(SMM)` 일부 장에 흩어져 있던 데이터 수집·분석 개념을 독립된 전문 매뉴얼로 확장한 이 문서는, 항공당국(SSP)과 항공사(SMS)가 단순히 규정에 맞춰 데이터를 쌓아두는 수준을 넘어 실제 경영진·운항본부의 의사결정을 바꾸는 인텔리전스(Intelligence) 체계로 도약하는 방법을 제시합니다.

| 전환 단계 | 정의 및 상태 | 운항 부문 예시 |
|---|---|---|
| 안전데이터 (Safety Data) | 가공 전 원시 사실, 측정치, 보고 기록 및 관찰 로그 | QAR 비행 파라미터 원시 파일, 조종사 자발보고 원문, LOSA 관찰 체크리스트, IEP 감사 지적서 |
| 안전정보 (Safety Information) | 정제·분류·맥락화되어 의미를 해석할 수 있게 구조화된 데이터 | 공항별 월간 불안정 접근율 통계, 기종별·비행단계별 TEM 위협 빈도표, 초과치-보고서 매핑 요약 |
| 안전 인텔리전스 (Safety Intelligence) | 이종 안전정보를 통합·분석하여 시스템 위험을 예측하고 최적의 의사결정을 이끄는 통찰 | "특정 계절·기상·관제 패턴에서 특정 기종의 복행 지연 위험이 급증하므로 SOP·브리핑·EBT 시나리오를 동시 조정"하는 실행 판단 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `ICAO Doc 10159`는 `Annex 19 Amendment 2`(Chapter 5)를 뒷받침하는 2025년 최신 매뉴얼로, 단순 규정 준수(Compliance) 중심 관리에서 성과·인텔리전스 기반(Performance-based, Intelligence-driven) 안전관리로의 패러다임 전환을 선언합니다.
2. 핵심 메커니즘은 "데이터 → 정보 → 인텔리전스" 파이프라인이며, FDAP·자발보고·LOSA·감사·기상 등 부서별 사일로(Silo) 데이터를 통합해 입체적 위험 그림을 그리는 데 초점을 맞춥니다.
3. 조직의 역량은 보유한 파일의 양이 아니라 데이터 통합 수준, 리더십의 데이터 기반 의사결정 문화, 그리고 시정조치 효과를 추적하는 피드백 루프의 성숙도(Maturity)로 평가됩니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`ICAO Doc 10159`는 `Annex 19`(특히 Chapter 5: Development of Safety Intelligence 및 SDCPS 보호 조항)의 직접적인 이행 지침서입니다. 기존의 `Doc 9859(SMM)`가 SMS 전체 거버넌스와 SRM/SA 절차를 다룬다면, `Doc 10159`는 그 내부 혈관에 해당하는 데이터 파이프라인·융합·시각화·인텔리전스 성숙도를 전담해 깊이를 더합니다.

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 Amendment 2 (Chapter 5: 안전 인텔리전스 · SDCPS)"]
    DOC9859["ICAO Doc 9859 (SMM: SMS 거버넌스 · SRM/SA)"]
    DOC10159["ICAO Doc 10159 (Safety Intelligence Manual, 2025)"]

    subgraph Inputs["운항 이종 안전데이터 원천 (Silo 탈피)"]
        FDAP["Doc 10000 FDAP (정량 비행자료)"]
        LOSA["Doc 9803 LOSA (조종실 TEM 관찰)"]
        REP["자발적 · 의무 안전보고 (ASAP · MOR)"]
        QA["IOSA · IEP 운항 품질감사 · EBT 훈련 데이터"]
    end

    ANNEX19 -->|"법적 근거 · 보호 기준"| DOC10159
    DOC9859 <-->|"상호 보완 (SMS ↔ 데이터 엔진)"| DOC10159
    FDAP --> DOC10159
    LOSA --> DOC10159
    REP --> DOC10159
    QA --> DOC10159
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 Safety Data → Safety Information → Safety Intelligence 변환 파이프라인

데이터가 많아진다고 안전이 자동으로 좋아지지는 않습니다. `Doc 10159`는 데이터가 실질적 안전 행동으로 변환되는 3단계 아키텍처와 각 단계의 거버넌스를 명확히 구분합니다.

```mermaid
flowchart LR
    SD["1. 안전데이터 수집 (SDCPS): FDAP · 보고서 · 감사 · 훈련 · 기상"]
    PROC["정제 · 표준화 · 비식별화 · 공통 분류체계(Taxonomy) 매핑"]
    SI["2. 안전정보 생성: 추세 분석 · 교차 결합 · 맥락 부여"]
    INTEL["3. 안전 인텔리전스 도출: 예측 위험 탐지 · 우선순위 결정 · 대시보드"]
    DEC["리더십 · 운항본부 의사결정 (SOP 개정 · 노선 제한 · EBT 반영)"]
    LOOP["피드백 루프 (조치 후 잔여위험 · 효과성 재측정)"]

    SD --> PROC
    PROC --> SI
    SI --> INTEL
    INTEL --> DEC
    DEC --> LOOP
    LOOP -->|"검증 지표 환류"| SD
```

### 3.2 적합성(Conformity)을 넘어 성숙도(Maturity) 평가로

`Doc 10159`의 가장 중요한 철학적 전환은 "체크박스를 채웠는가(Conformity)"가 아니라 "안전 인텔리전스 체계가 얼마나 성숙하게 작동하는가(Maturity)"를 점검하는 데 있습니다.

| 성숙도 평가 차원 | 초기 / 파편화 단계 (Siloed) | 성숙한 인텔리전스 단계 (Intelligence-Driven) |
|---|---|---|
| 데이터 통합 (Data Integration) | 운항(FDAP), 안전(보고서), 품질(IEP/IOSA), 훈련(EBT)이 각기 다른 엑셀·DB와 서로 다른 용어로 데이터 관리 | 공통 분류체계(Taxonomy)를 갖춘 통합 SDCPS 환경에서 이종 데이터를 비행·공항·위험요인 축으로 자동 교차 결합 |
| 분석 방식 (Analytical Approach) | 과거 사고·초과치 건수를 월말 표로 단순 집계하는 사후(Reactive/Lagging) 보고 | 정상 비행 추세·외부 환경(기상/ATC)·인적요인 맥락을 결합해 위험 전조를 읽는 선제·예측(Proactive/Predictive) 분석 |
| 의사결정 문화 (Decision Culture) | 주요 운항 의사결정이 임원의 경험·직관이나 규제 최소 기준 충족 여부에 의존 | 경영진(SRB)·운항본부가 대시보드와 융합 인텔리전스에 근거해 자원 배분·노선 정책·훈련 예산을 결정 |
| 환류 폐루프 (Feedback Loops) | 시정조치 완료 문서가 제출되면 사안 종결(Close-out) 처리 | 조치 시행 후 수개월간 관련 선행 지표(Leading SPI)와 현장 데이터를 추적해 실제 위험 감소를 입증 |

### 3.3 다차원 데이터 융합과 보호 거버넌스

이종 데이터를 결합할 때 가장 민감한 문제는 비식별화(De-identification) 유지입니다. 예를 들어 FDAP 데이터와 조종사 자발보고서, 그리고 스케줄(피로) 데이터를 합치는 순간, 개별 항목이 비식별 상태라도 조합을 통해 특정 조종사가 역추적(Mosaic Effect)될 위험이 생깁니다. `Doc 10159`는 분석 가치는 극대화하면서도 `Annex 19`의 데이터 보호 및 공정문화(Just Culture) 경계를 침범하지 않도록 역할 기반 접근 통제(RBAC)와 집계 수준 분리를 요구합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 운항본부 "단일 진실의 원천(Single Source of Truth)" 구축

실제 항공사에서는 같은 "불안정 접근" 문제를 두고도 안전팀은 보고 건수를, FDAP팀은 1,000ft 초과율을, 훈련팀은 시뮬레이터 재평가 비율을 각자 다른 보고서로 올리곤 합니다. `Doc 10159`의 접근법을 운항본부에 적용하면, 공항·접근절차·기종·비행단계라는 공통 키(Key)를 중심으로 4대 운항 데이터(FDAP + 자발보고 + LOSA/IEP + EBT)를 하나의 안전 인텔리전스 뷰로 통합할 수 있습니다.

{{< callout type="insight" title="운항 안전 인텔리전스 융합 시나리오 예시" >}}
1. 신호 포착(FDAP): 특정 해외 공항 12번 활주로에서 최근 3개월간 강하율 초과와 플랩 지연 설정 추세 상승.
2. 맥락 복원(자발보고 · LOSA): 해당 공항 관제사의 잦은 직진입(Visual/Short Approach) 인가와 활주로 변경으로 조종실 자동화 재설정 부하가 급증했다는 보고 확인.
3. 품질·훈련 교차 확인(QA · EBT): 운항 품질팀은 해당 공항 브리핑 차트 내 고에너지 접근 경고 문구 누락을 발견하고, 훈련팀은 직전 EBT에서 고고도 단축 접근(Slam Dunk) 시나리오 비중이 낮았음을 확인.
4. 인텔리전스 기반 통합 조치: 공항 브리핑 노트 개정(QA) + 비정밀·시계접근 전환 시 복행 기준 강화(SOP) + 차기 EBT 시나리오 투입(Training) 후, 3개월 뒤 FDAP 추세 하락 확인(Closed-Loop).
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP · IOSA) 및 EBT/CBTA와의 전략적 시너지" >}}
1. Risk-based IOSA 및 IEP 감사 우선순위 최적화: 인텔리전스 대시보드가 가리키는 고위험 노선·기종·절차에 사내 내부평가(IEP) 감사 자원을 집중 배치해 "위험 기반 품질보증"을 실현합니다.
2. EBT Evidence 기반 고도화: `ICAO Doc 9995(EBT)`는 글로벌 사고 데이터를 1차 근거로 삼지만, 항공사 맞춤형(Tailored) EBT로 나아가려면 자사 운항 인텔리전스가 필수입니다. `Doc 10159` 체계가 성숙할수록 사내 EBT 시나리오의 현장 적합성이 비약적으로 높아집니다.
{{< /callout >}}

### 4.2 현업 안전 인텔리전스 도입 시 자주 부딪히는 병목

{{< callout type="warning" title="Safety Intelligence 구축의 3대 현업 병목" >}}
- 병목 1 — 부서별 분류체계(Taxonomy) 불일치: FDAP 이벤트명, 안전보고서 원인코드, IOSA 발견사항 코드, EBT 역량(OB) 코드가 서로 연결되지 않아 수작업 엑셀 병합에 시간을 소모합니다. → 해결: ADREP 또는 자사 통합 위험 분류체계를 매핑 테이블(Crosswalk)로 표준화합니다.
- 병목 2 — "예쁜 차트"에 갇힌 대시보드: 화려한 BI 화면을 만들어 놓고도 "그래서 다음 주 운항본부가 무엇을 바꿔야 하는지" 행동 권고가 빠져 있습니다. → 해결: 모든 정기 인텔리전스 브리핑에 의사결정 선택지(SOP/일정/훈련/시설 협의)와 담당 책임자(Action Owner)를 함께 상정합니다.
- 병목 3 — 데이터 결합 과정의 재식별 위험(Mosaic Effect): 데이터 융합 테이블에서 날짜·편명·기체번호가 남으면 노조와 조종사의 신뢰를 잃습니다. → 해결: 융합 분석 레이어에서는 개인·항공편 식별자를 해시 처리하거나 주간/공항/기종 단위 집계(Aggregation)만 허용하고, 원시 조회 권한을 엄격히 격리합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA 교차 참조 (Cross-Reference)

| 비교 항목 | `ICAO Doc 10159` (Safety Intelligence Manual) | `ICAO Doc 9859` (SMM) | `FAA Order 8000.369C` · `ASIAS` · `14 CFR Part 5` |
|---|---|---|---|
| 핵심 초점 | 데이터 → 정보 → 인텔리전스 변환, 이종 데이터 융합, 성숙도 기반 의사결정 | SMS 4대 요소(정책·SRM·SA·증진) 전반 및 SPI/SPT 설계 프레임워크 | FAA 내부 SMS 거버넌스 및 민관 다수 항공사 데이터(FOQA+ASAP+레이더) 국가 통합 융합(`ASIAS`) |
| 규정·문서 위상 | `Annex 19 Amendment 2` Chapter 5를 지원하는 최신 전문 매뉴얼(2025) | SMS 구축·운영의 최상위 총론 매뉴얼 | `Part 5`(항공사 SMS 의무) + 국가 단위 `ASIAS` 실전 분석 생태계 |
| 데이터 보호 철학 | `Annex 19` SDCPS 보호 원칙 유지 하에 다중 소스 융합 거버넌스 제시 | SDCPS 개념 및 데이터 분류·분석 기초 원칙 안내 | `14 CFR Part 193` 기반 FOIA 차단 + 독립 제3자(MITRE 등) 운영을 통한 민관 데이터 신뢰 보호 |
| 운항 실무 기여 | 사내 파편화된 FDAP·보고·감사·훈련 데이터를 통합해 운항 의사결정 고도화 | 사내 SRM/SA 폐루프 프로세스와 안전성과 지표 관리 체계 제공 | 개별 항공사가 볼 수 없는 타사·국가 전체의 숨겨진 위험 패턴(Vulnerability Discovery)까지 비교 탐지 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 10159` — Safety Intelligence Manual (1st Edition, 2025)
- `ICAO Annex 19` — Safety Management (Amendment 2, Chapter 5: Development of Safety Intelligence)
- `ICAO Doc 9859` — Safety Management Manual (SMM)
- `ICAO Doc 10000` — Manual on Flight Data Analysis Programmes (FDAP)
- `FAA Order 8000.369C` — Safety Management System (SMS) & ASIAS Program Framework

> 안내: 본 글은 ICAO Doc 10159 및 관련 국제 안전관리 표준의 핵심 프레임워크를 운항 실무 관점에서 학습용으로 구조화하여 정리한 해설입니다. 실제 기관 또는 항공사의 안전 인텔리전스 거버넌스 수립 및 SDCPS 설계 시에는 반드시 공식 최신판 ICAO Doc 10159와 Annex 19 원문을 직접 확인하시기 바랍니다.
