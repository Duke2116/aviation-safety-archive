---
title: "ICAO Doc 9995 (EBT Manual) 핵심 정리 ②: 평가 척도(Grading), 교관 표준화, 데이터 피드백 루프"
date: 2026-12-14T06:30:00-05:00
weight: 20
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9995"
  - "EBT"
  - "VENN 모델"
  - "IRR"
  - "교관 표준화"
  - "데이터 피드백"
summary: "ICAO Doc 9995 Part II 및 EBT 평가 실무의 핵심인 관찰가능행동(OB) 기반 1~5점 평가 척도와 VENN 판정 기준(How well·How many·How often·Outcome), 교관 간 신뢰도(IRR) 통계 검증, 그리고 훈련·SMS·FDAP 데이터 피드백 루프를 심층 정리합니다."
doc_ref: "ICAO Doc 9995 (Part 2)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9995 Part II`와 EBT 평가 거버넌스는 "좋은 시뮬레이터 시나리오를 만드는 것"을 넘어, 교관이 조종사의 역량을 얼마나 객관적이고 일관된 숫자로 측정해 조직의 안전·훈련 데이터로 환류할 수 있는가를 다룹니다.

| 항목 | 핵심 내용 |
|---|---|
| 핵심 초점 | EBT 프로그램 이행 매트릭스, OB 기반 1~5점 평가 척도(Grading), 교관 표준화 및 데이터 품질관리 |
| 평가 판정 논리 | VENN 차원(얼마나 잘·얼마나 많이·얼마나 자주·결과는 어떠했는가)으로 관찰가능행동(OB)을 1~5점 척도로 변환 |
| 데이터 신뢰성 보증 | 교관 간 신뢰도(Inter-Rater Reliability, IRR) 측정·교정을 통한 "엄격한 교관 vs 관대한 교관" 편차 제거 |
| 폐루프 통합 | EBT 역량 평가 데이터 ↔ `FDAP/FOQA` ↔ `ASAP/LOSA` ↔ 차기 훈련 커리큘럼 개편으로 이어지는 환류 아키텍처 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. EBT 평가는 단순 합격/불합격이 아니라 관찰가능행동(OB)을 4가지 판정 차원(VENN: How well, How many, How often, Outcome)으로 분석해 1~5점 역량 등급을 부여하는 정량화 과정입니다.
2. 평가 데이터의 가치는 교관 간 신뢰도(IRR)에 비례하므로, 정기적인 교관 칼리브레이션(Calibration)과 채점 편차 통계 감시가 EBT 운영의 필수 품질 조건입니다.
3. 축적된 EBT 평가 데이터는 개인 재훈련 처방에 머무르지 않고, 운항본부 `FDAP`·`LOSA`·`SMS` 데이터와 결합해 부대(Fleet) 단위 위험과 SOP 취약점을 조기에 교정하는 폐루프를 완성합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Doc 9995 Part I`이 EBT의 철학과 3단계 모듈(`EVAL`/`MT`/`SBT`) 구조를 정의했다면, `Part II`는 이를 실제 기종 세대별(Generation 1~4) 훈련 항목 매트릭스, 평가 기준, 이행 절차로 구체화합니다. 이 과정에서 산출되는 훈련 평가 데이터는 `Doc 9859(SMM)`의 안전보증(Safety Assurance) 및 `Doc 10159(Safety Intelligence)`의 핵심 분석 데이터 소스로 편입됩니다.

```mermaid
flowchart LR
    P1["Doc 9995 Part I (모듈 구조 · 회복탄력성 철학)"]
    P2["Doc 9995 Part II (기종별 매트릭스 · 평가 · 데이터 체계)"]
    CAL["교관 표준화 · IRR 검증 (데이터 품질 게이트)"]
    DB["EBT 역량 평가 데이터베이스 (9대 역량 · OB 태그)"]
    SMS["운항 SMS · FDAP · LOSA 데이터 레이크"]
    ACT["훈련 개편 · SOP 개선 · 개인 맞춤 보강"]

    P1 --> P2
    P2 --> CAL --> DB
    DB --> SMS
    SMS -->|"위험 추세 · 취약 역량 피드백"| ACT
    ACT -->|"차기 EBT 시나리오 반영"| P2
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 Part II의 실무 이행 프레임워크 (프로그램 설계 및 매트릭스)

`Doc 9995 Part II`는 운항사가 자사 보유 기종 세대에 맞춰 어떤 주제(Training Topics)를 어느 주기로 배치해야 하는지를 구조화합니다.

| Part II 핵심 영역 | 주요 내용 | 운항본부 훈련팀 실무 활용 |
|---|---|---|
| 이행 로드맵 및 승인 요건 | 규제당국 승인 절차, 프로그램 매뉴얼 구성, 교관 자격 기준 | 국토부/규제당국 대상 EBT 프로그램 인가 패키지 작성 근거 |
| 기종 세대별 평가·훈련 매트릭스 | 1~4세대 기종별 필수 역량, 위협, 결함 클러스터 빈도 기준(예: 3년 주기 분포) | 기종별 연간 EBT 커리큘럼 매트릭스(Module A/B/C 등) 편성표 설계 |
| 평가 및 채점 체계 | 역량 기반 채점 원칙, 1~5점 등급 기준, 미달 시 재훈련·보강 절차 | 시뮬레이터 채점 앱(Electronic Grading System) 화면 및 판정 룰셋 구현 |
| 데이터 수집·분석 거버넌스 | 훈련 데이터 익명화·분석 방법, IRR 모니터링, 프로그램 지속 개선 | 분기·연간 Training Effectiveness Review(TER) 리포트 작성 |

### 3.2 OB 기반 1~5점 평가 척도와 VENN 판정 모델

EBT(및 EASA/IATA/ICAO 실무 프레임워크)에서는 교관의 주관적 느낌("오늘 비행은 3점 정도")을 배제하기 위해, 관찰한 행동(OB)을 VENN(또는 4차원 평가 기준: How well, How many, How often, Outcome)으로 검증해 1~5점 척도에 매핑합니다.

| VENN 판정 차원 | 교관이 확인하는 핵심 질문 | 실무 판정 의미 |
|---|---|---|
| How well (수행 품질) | 해당 역량의 행동이 얼마나 정확하고 능숙하게 수행되었는가? | 절차·조작·의사소통의 기술적·인지적 완성도 |
| How many (수행 범위) | 해당 역량에 속한 여러 OB 요소 중 몇 가지를 충족했는가? | 일부 행동만 잘하고 핵심 행동이 빠지지 않았는지 점검 |
| How often (수행 빈도) | 세션 전반에 걸쳐 그 행동이 얼마나 일관되게 나타났는가? | 일시적 실수(Occasionally)인지 반복적 패턴(Regularly/Always)인지 구별 |
| Outcome (안전 결과) | 그 행동의 결과로 안전 여백(Safety Margin)이 향상·유지·저하되었는가? | TEM 관점에서 위협·오류가 통제되었는지, 비정상 상태(UAS)로 악화되었는지 판정 |

위 4가지 차원을 조합한 표준 1~5점 척도는 다음과 같이 해석됩니다.

| 등급 | 역량 수준 정의 | 빈도 · 범위(How often / How many) | 안전 결과 (Outcome) | 후속 조치 의미 |
|---|---|---|---|---|
| 5점 | 모범적 (Exemplary) | 항상(Always) / 관련 모든 OB | 안전 여백, 효율성, 효과성을 현저히 향상 | 우수 사례(Best Practice) 수준 |
| 4점 | 효과적 (Effectively) | 규칙적(Regularly) / 요구되는 모든 OB | 안전 여백과 운항 효과성을 향상 | 숙련된 표준 수행 |
| 3점 | 적정 (Adequately) | 규칙적(Regularly) / 대부분의 요구 OB | 안전한 운항 유지(Safe Operation) | 정기 기량 기준 충족 (코칭은 가능) |
| 2점 | 최소 허용/경계 (Minimum Acceptable) | 간헐적(Occasionally) / 일부 OB 누락·미흡 | 안전 여백 감소 또는 효과성 저하 | 훈련 단계에서는 집중 보강, 평가 시 조건부 추적·재훈련 검토 |
| 1점 | 미흡/불합격 (Ineffective) | 드물거나 없음 / 핵심 OB 심각하게 결여 | 안전 여백 훼손, 미통제 위협·오류 발생 | 즉각적인 추가 훈련 및 평가 불합격(Requires Additional Training) |

> [!IMPORTANT]
> EBT 채점에서는 "1~2점 = 무조건 징계 또는 탈락"이라는 이분법이 아니라, 왜 해당 역량이 2점 이하로 떨어졌는지 근본 역량(Root Competency)을 디브리핑으로 규명해 추가 훈련(Additional Training)으로 회복시키는 것이 핵심입니다.

### 3.3 교관 간 신뢰도 (Inter-Rater Reliability, IRR) 관리

모든 EBT 데이터가 1~5점 숫자로 저장되더라도, A교관은 4점을 줄 수행에 B교관이 2점을 준다면 그 데이터는 통계 분석에 쓸 수 없는 노이즈가 됩니다. 따라서 `Doc 9995` 기반 프로그램은 교관 간 신뢰도(IRR) 검증을 시스템적으로 운영합니다.

1. 사전 표준화(Initial Standardization): 신규 EBT 교관 임명 시 모의비행 녹화 영상(Reference Video)을 보고 독립 채점한 뒤, 표준 기준(Gold Standard)과의 오차 원인을 토론합니다.
2. 정례 칼리브레이션(Ongoing Calibration): 연 1~2회 전 교관이 동일 시나리오 영상 2~3건을 채점하고, 통계 지표(예: 일치율, Fleiss' Kappa / Intraclass Correlation 등)를 산출해 채점 기준을 재정렬합니다.
3. 실시간 편차 감시(Statistical Monitoring): 전자 채점 시스템에서 교관별 평균 점수 분포, 1~2점 부여 비율, 특정 역량 편향 여부를 분기별로 모니터링해 극단적 관대화(Leniency) 또는 가혹화(Severity) 경향을 보이는 교관에게 개별 코칭을 제공합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 EBT 평가 데이터와 SMS · FDAP · LOSA의 폐루프 통합

EBT 데이터가 사일로(Silo)에 갇히지 않고 운항본부 전체 안전·품질 의사결정을 움직이려면, 3단계 데이터 파이프라인이 필요합니다.

```mermaid
flowchart TD
    FDAP["FDAP · FOQA 초과치 (비행 중 발생한 사실)"]
    LOSA["LOSA · ASAP (정상운항 맥락 · 자발적 보고)"]
    EBTDATA["EBT EVAL 점수 · OB 미흡 태그 (조종사 역량 진단)"]
    FUSION["운항 안전 인텔리전스 통합 분석 (공통 위험 태그 매핑)"]
    DECISION["의사결정: 훈련 모듈 변경 / SOP 개정 / SRM 위험 통제"]
    VERIFY["후속 검증: 차기 FDAP 추세 + 차기 EBT 역량 점수 개선"]

    FDAP --> FUSION
    LOSA --> FUSION
    EBTDATA --> FUSION
    FUSION --> DECISION --> VERIFY
    VERIFY -.->|"미개선 시 재조정"| FUSION
```

실무 연계 예시를 들면 다음과 같습니다.
- `FDAP`에서 특정 기종의 "고고도 불안정 접근(Unstable Approach)" 빈도가 상승하고, `LOSA`에서 "접근 브리핑 후 감시 누락"이 관찰되며, `EBT EVAL` 데이터에서 `WLM`(업무량 관리)과 `FPA`(자동화 모드 감시) 평균 점수가 하락했다면, 운항본부는 3개 데이터를 교차 검증해 차기 `SBT` 시나리오에 복합 ATC 경로 변경 접근을 필수 배치하고 동시에 `SOP`의 접근 브리핑 콜아웃 절차를 단순화할 수 있습니다.

{{< callout type="insight" title="데이터 거버넌스: 개인 평가와 조직 분석의 분리" >}}
EBT 평가 DB는 개인별 맞춤 훈련(Personalised Training)을 위해 개인 식별이 필요하지만, SMS와 훈련 효과성 분석(Fleet-level Trend Analysis)에 사용할 때는 반드시 개인 성명·사번을 제거하고 기종·직책(기장/부기장)·경력 구간·시나리오 태그만 남겨야 합니다. 그래야 조종사 노조 및 현업과의 신뢰가 유지됩니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP) 관점의 EBT 데이터 품질 감사" >}}
운항 품질보증팀(`AC 120-59B` IEP)은 EBT 운영 시 두 가지 핵심 지표를 감사(Audit)해야 합니다. 첫째, 교관들이 모든 세션에 일률적으로 3점 또는 4점만 찍는 '중심화 경향(Central Tendency)'이 나타나는지(변별력 상실 여부), 둘째, `2점` 또는 `1점` 판정 이후 규정된 기간 내에 맞춤형 보강 훈련과 재평가가 누락 없이 닫혔는지(Training CAPA Closure Rate)를 점검해야 합니다.
{{< /callout >}}

{{< callout type="ebt" title="VENN 모델의 현업 디브리핑 활용 팁" >}}
교관이 시뮬레이터 종료 후 "당신은 `SAW`가 2점입니다"라고 통보하면 조종사는 방어적이 됩니다. 대신 VENN 모델을 활용해 "오늘 접근 구간에서 두 차례(How often) 고도 제한 변경을 놓쳐(How many) 최종 접근 경로가 높아졌고 안전 여백이 줄었습니다(Outcome)"라고 구체적 사실만 짚어준 뒤, 조종사 스스로 원인을 찾도록 질문(Facilitated Debriefing)하면 수용도가 크게 올라갑니다.
{{< /callout >}}

### 4.2 데이터 수집 및 채점 시스템 도입 시 현업 병목

{{< callout type="warning" title="EBT 평가 데이터 품질을 무너뜨리는 3대 병목" >}}
- 병목 1 — 종이 채점표와 사후 입력: 태블릿 기반 전자 채점 도구가 없고 종이에 적었다가 사후 입력하면, OB 누락 태그와 교관 코멘트 정밀도가 급감해 데이터 분석이 불가능해집니다.
- 병목 2 — VENN 없이 '감'으로 채점: "전반적으로 괜찮아서 3점" 식으로 채점하면 교관 간 IRR이 붕괴되고, 규제당국 감사에서 EBT 데이터 신뢰성을 인정받지 못합니다.
- 병목 3 — EBT 점수와 인사·진급의 부적절한 연동: EBT 훈련 점수를 단순 서열화해 진급 탈락이나 징계 수단으로 사용하면, 교관들이 부담을 느껴 모두에게 4점 이상을 주는 점수 인플레이션(Grade Inflation)이 즉시 발생합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9995 (Part II)` | FAA `AC 120-54A (AQP)` | IATA `EBT Data & IRR Guidance` |
|---|---|---|---|
| 평가 척도 | OB 기반 1~5점 척도 및 VENN 차원 판정 | 1~4점 또는 1~5점 숙련도 척도(Pass/Fail 기준과 병행) | Doc 9995 기반 1~5점 표준 등급 및 VENN 매트릭스 권장 |
| 교관 표준화 검증 | IRR 검증 및 정기 칼리브레이션 프로세스 요구 | Evaluator/Instructor IRR 측정 프로그램(AQP 데이터 감사 필수 요건) | 전 세계 항공사 EBT 데이터의 일관성을 위한 IRR 벤치마크 제시 |
| 데이터 보고 의무 | 운항사 내부 안전·훈련 폐루프 및 규제당국 프로그램 검토 | FAA로 비식별화된 AQP 평가 데이터(PPDB 등) 정기 제출 | IATA 글로벌 안전·훈련 데이터 공유(GADM/EBT) 연계 |
| 훈련 개선 루프 | `EVAL` 결과 → 차기 `MT`/`SBT` 및 기종 매트릭스 조정 | LOE/MV 데이터 → JTA/커리큘럼/SOP 개정 | 자사 FDAP·LOSA와 결합한 Mixed/Enhanced EBT 진화 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9995` — Manual of Evidence-based Training, First Edition (2013), Part II
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 10159` — Safety Intelligence Manual / `ICAO Doc 10000` — Manual on Flight Data Analysis Programmes (FDAP)
- `FAA AC 120-54A` — Advanced Qualification Program / `EASA` AMC/GM to ORO.FC.231 (EBT)

> 안내: 본 글은 `ICAO Doc 9995 (Part II)` 및 국제 EBT 평가·데이터 관리 프레임워크를 운항 실무 관점에서 정리한 학습 요약본입니다. 공식 원문의 텍스트·표를 그대로 복제하지 않았으며, 실제 항공사의 채점 체계 설계 및 교관 IRR 통계 기준 수립 시에는 반드시 최신 `ICAO Doc 9995` 원문과 관할 항공당국 인가 지침을 직접 확인하시기 바랍니다.
