---
title: "운항 안전·품질 데이터에서 EBT/AQP 훈련 시나리오로의 자동 연계 및 효과 검증"
date: 2026-12-14T08:00:00-05:00
weight: 26
draft: false
categories:
  - "integration"
tags:
  - "EBT"
  - "CBTA"
  - "AQP"
  - "FOQA"
  - "LOSA"
  - "훈련 피드백 루프"
  - "IRR"
summary: "FOQA·ASAP·LOSA·IEP 감사에서 포착된 운항 취약점을 EBT(Doc 9995)·CBTA(Doc 9868/9941)·AQP(AC 120-54A) 훈련 시나리오로 체계적으로 전환하고, OB 평가·교관 간 신뢰도(IRR)·후속 비행데이터 추세로 통제 유효성을 검증하는 폐루프 환류 체계를 정리합니다."
doc_ref: "Safety/QA Data -> EBT/CBTA/AQP Feedback Loop"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

과거 항공사 조종사 정기훈련은 6개월마다 법정 기동(엔진 고장 이륙, 정밀/비정밀 접근, 복행)을 반복 통과하는 체크 중심(Checking-oriented) 구조였기 때문에, 실제 노선에서 벌어지는 복합적 위협이나 조종실 의사소통·자동화 관리 취약점을 적시에 반영하기 어려웠습니다. 반면 `ICAO Doc 9995`(EBT), `Doc 9868`(PANS-TRG CBTA), `Doc 9941`(ADDIE 기반 설계), `FAA AC 120-54A`(AQP)의 핵심 철학은 "실제 운항 증거(Evidence)로 훈련을 설계하고, 훈련 결과와 후속 운항 데이터로 효과를 입증한다"는 데 있습니다. 본 가이드는 운항 SMS·QA 데이터를 시뮬레이터(FSTD) 시나리오로 전환하는 훈련 요구 분석(Training Needs Analysis, TNA) 파이프라인과, 역량 평가(OB Grading) 및 후속 FOQA 지표를 통해 통제 유효성을 검증하는 폐루프 환류 메커니즘을 다룹니다.

| 환류 단계 | 핵심 입력 데이터 | 변환·실행 메커니즘 | 핵심 출력 및 검증 지표 |
|---|---|---|---|
| 1. 증거 수집 및 TNA (Training Needs Analysis) | FOQA 초과치 추세, ASAP 맥락 보고, LOSA TEM 데이터, IEP SOP 감사 소견 | 기종·비행단계·핵심역량(Competency)별 취약 영역 우선순위화 | 기종별 분기/반기 훈련 중점 과제 목록 (EBT Tailored Priorities) |
| 2. 시나리오 설계 (Scenario Design) | 취약 이벤트의 환경 조건(기상·공항·관제·고장 조합) 및 `Doc 10011` UPRT 요소 | `Doc 9995` EVAL→MT→SBT 모듈 또는 `AQP` LOE/SPOT 시나리오 스크립트화 | 표준화된 FSTD 시나리오 패키지 및 교관 브리핑·관찰 가이드(OB 매핑) |
| 3. 훈련 실행 및 역량 평가 (Delivery & Grading) | 시뮬레이터 비행 중 조종사 관찰가능행동(Observable Behaviors, OBs) | VENN 기준(빈도·일관성·결과) 기반 1~5점 평가 및 `ORAP` 근본원인 태깅 | 개인별·기종별 역량 분포, 교관 간 신뢰도(IRR) 검증 통계 |
| 4. 효과 검증 (Effectiveness Verification) | 훈련 완료 코호트의 전후(Pre/Post) 운항 데이터 | `14 CFR Part 5 § 5.73` SA 평가와 연계해 실제 노선 FOQA·LOSA 추세 비교 | 훈련 전후 동일 초과치 감소율, CAPA 종결 유효성 판정 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. 안전·품질 데이터를 훈련으로 연결한다는 것은 사고 뉴스 한 줄을 시뮬레이터 고장 목록에 추가하는 수준이 아니라, FOQA·ASAP·LOSA·IEP 데이터를 ICAO 핵심역량(Competencies)과 AQP 직무과제(JTA)에 정량 매핑해 훈련 요구 분석(TNA)을 수행하는 프로세스입니다.
2. 훈련 실행 단계에서는 관찰가능행동(OB) 점수와 역량 저하 근본원인(ORAP)을 수집하되, 교관 간 채점 편차를 막는 IRR(Inter-Rater Reliability) 통계 검증이 뒷받침되어야 훈련 데이터를 안전보증(SA) 지표로 신뢰할 수 있습니다.
3. 진짜 폐루프(Closed Loop)는 시뮬레이터 종료 시점이 아니라, 해당 훈련을 이수한 승무원 집단의 이후 3~6개월간 실제 노선 FOQA 초과치와 LOSA TEM 방어율이 유의미하게 개선되었는지를 확인하는 순간 완성됩니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

안전·품질 데이터에서 훈련으로 이어지는 환류 체계는 운항 안전 규정(`Annex 19`, `Part 5`), 운항 표준·품질(`Annex 6 Part I`, `AC 120-59B`, `AC 120-71B`), 그리고 역량기반 훈련 규정(`Doc 9868`, `Doc 9995`, `Doc 9941`, `Doc 10011`, `AC 120-54A`)이 맞물리는 교차점입니다.

- 법적 위임 근거: `ICAO Annex 6 Part I`은 체약국 승인을 전제로 전통적 기동 심사 대신 데이터 기반 EBT 프로그램을 운영할 수 있는 근거를 제공하며, `FAA 14 CFR Part 121 Subpart Y` 및 `AC 120-54A`는 AQP를 통한 숙련도 기반 훈련·평가 및 지속적 데이터 수집(PPDB 제출)을 규정합니다.
- 설계·운영 방법론: `Doc 9995`는 글로벌·사내 운항 데이터(Operational Data)와 훈련 데이터(Training Data)를 결합해 Tailored EBT 모듈을 구성하는 원리를 제시하고, `Doc 9941`은 ADDIE(Analyze-Design-Develop-Implement-Evaluate) 확장 모델을 통해 사내 TNA와 과정 개선 절차를 구조화합니다.
- SMS 통제수단 검증 연결: `14 CFR Part 5 Subpart D (§ 5.73)` 및 `ICAO Doc 9859`는 SRM에서 수립한 위험 완화조치(특히 훈련·절차 개선)가 실제 현장에서 의도대로 작동하는지 데이터를 통해 입증할 것을 요구합니다.

```mermaid
flowchart TD
    subgraph OpsEvidence["운항 안전·품질 증거 (Evidence Inputs)"]
        FOQA["FOQA / FDAP (정량 초과치 추세)"]
        ASAP["ASAP · LOSA (TEM 위협·오류 맥락)"]
        IEP["IEP · IOSA (SOP 적합성 감사 소견)"]
    end

    subgraph TrainingDesign["훈련 설계 및 표준화 (Doc 9941 · Doc 9995 · AC 120-54A)"]
        TNA["운항-훈련 합동 TNA (역량 · JTA 매핑)"]
        SCEN["시나리오 설계 (EVAL · MT · SBT / LOE · SPOT · UPRT)"]
    end

    subgraph DeliveryVerify["실행 · 평가 · 효과 검증"]
        GRAD["OB 역량 평가 및 교관 IRR 표준화"]
        SA["SMS 안전보증 검증 (후속 노선 FOQA · LOSA 개선 확인)"]
    end

    FOQA --> TNA
    ASAP --> TNA
    IEP --> TNA
    TNA --> SCEN --> GRAD --> SA
    SA -->|"미흡 시 SOP · 시나리오 재설계"| TNA
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 안전·품질 데이터를 훈련 시나리오로 변환하는 4단계 매핑 테이블

운항 데이터 분석팀의 언어(예: "고속 접근 초과치", "플랩 과속")와 훈련팀의 언어(예: "Workload Management", "Flight Path Management - Automation")가 다르면 연계가 끊깁니다. 이를 잇는 번역 테이블이 TNA 매핑 엔진입니다.

| 운항 데이터 신호 (FOQA · ASAP · LOSA · IEP) | 1차 원인 분류 (TEM / SOP) | 매핑 대상 핵심역량 (ICAO CBTA / EBT) | 훈련 시나리오 변환 설계 (EBT / AQP) |
|---|---|---|---|
| 특정 공항 착륙 전 고에너지 접근(FOQA) + 늦은 ATC 벡터(ASAP) | 외부 위협 관리 지연, 조기 감속 계획 미흡 | Situation Awareness(SAW), Problem Solving & Decision Making(PSD), Application of Procedures(PRO) | EVAL/SBT 시나리오에 예상치 못한 활주로 변경·단축 벡터(Shortcut)를 삽입하고 복행(Go-around) 의사결정 시점 평가 |
| 자동조종 모드 이탈 미인지(FOQA) + FMA 콜아웃 누락(LOSA/IEP) | 조종사 모니터링(PM) 약화, 자동화 Mode Confusion | Flight Path Management - Automation(FPA), Communication(COM) | `AC 120-71B` PM 교차확인 절차를 시험하는 비정상 오토쓰러스트/VNAV 이탈 시나리오(MT/SBT) 구성 |
| 돌풍·윈드시어 복행 중 자세 불안정(FOQA) | 수동 조종 전환 지연, 에너지 관리 미숙 | Flight Path Management - Manual(FPM), Workload Management(WLM) | `Doc 10011` UPRT 예방·회복 요소와 결합한 저고도 수동 조종(Raw Data / No-FD) 복행 훈련(MT) 배정 |
| MEL 적용 후 복합 비정상 상황 처리 혼선(IEP/ASAP) | 브리핑 부실, 역할 분담 모호 | Leadership & Teamwork(LTW), Application of Knowledge(KNO) | 출발 전 MEL 결함 부여 후 비행 중 연관 계통 고장을 추가하는 LOE(Line Operational Evaluation) 시나리오 설계 |

### 3.2 Baseline EBT에서 Enhanced/Tailored EBT(및 AQP)로의 데이터 비율 배분

`ICAO Doc 9995`는 전 세계 사고·운항 데이터를 반영한 기본 커리큘럼(Baseline EBT)에서 출발해, 항공사 자체의 운항 데이터 성숙도가 높아질수록 사내 데이터를 반영한 맞춤형 훈련(Tailored EBT) 비중을 체계적으로 조정하는 구조를 제시합니다.

1. 평가 단계 (Evaluation Phase, EVAL): 조종사의 현재 역량 기준선을 진단하는 단계로, 사내 FOQA/ASAP에서 빈발한 현실적 노선 위협을 포함한 대표 시나리오를 부여해 조종사가 개입 없이 어떻게 문제를 해결하는지 관찰합니다.
2. 기동 훈련 단계 (Manoeuvres Training, MT): 수동 조종 기술, 비정상자세 예방·회복(UPRT), 핵심 계기비행 등 기술적 숙련도가 떨어진 영역을 교관 코칭 하에 집중 반복 숙달합니다.
3. 시나리오 기반 훈련 단계 (Scenario-Based Training, SBT): EVAL에서 드러난 취약 역량과 사내 안전·품질 우선순위 과제를 결합해, 현실과 동일한 시간 압박·관제·기상 조건 속에서 회복탄력성(Resilience)을 훈련합니다.

### 3.3 교관 평가 데이터의 신뢰성 확보: VENN 모델과 IRR

훈련 결과가 다시 SMS의 안전보증(SA) 입력값으로 쓰이려면 교관의 평가 점수가 주관적 감상이 아닌 신뢰할 수 있는 측정 데이터여야 합니다.

- VENN 역량 평가 프레임워크: 교관은 관찰가능행동(OB)을 평가할 때 "얼마나 많은 OBs를 충족했는가(How Many)", "비행 내내 얼마나 일관되게 유지했는가(How Often)", "안전 결과에 어떤 영향을 주었는가(Outcome)"의 3축을 종합해 1~5점 척도를 부여합니다.
- 교관 간 신뢰도(Inter-Rater Reliability, IRR) 관리: 동일 녹화 시뮬레이터 세션(Standardization Video)에 대해 전체 교관단이 채점한 점수의 일치도(예: ICC, Fleiss' Kappa 또는 편차 분포)를 주기적으로 분석합니다. 특정 교관이 유독 후하게(Leniency Bias) 또는 엄격하게(Severity Bias) 채점하면 훈련 데이터의 통계적 타당성이 무너져 SMS 의사결정을 왜곡하기 때문입니다.

> [!NOTE]
> `AQP(AC 120-54A)` 역시 훈련생 합격·불합격 기록뿐 아니라 세부 과목·항목별 성취도(Grade)와 반복 훈련 사유(Reason Codes)를 훈련 데이터베이스(PPDB)에 누적해, 커리큘럼 자체의 결함인지 개별 승무원 보강이 필요한지 구분합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 분기별 운항-품질-훈련 통합 환류 회의(Safety-Training Interface) 운영 모델

많은 항공사에서 안전팀의 월간 보고서와 훈련팀의 반기 커리큘럼 개정은 시간표와 주기가 어긋나 있습니다. 실무에서 가장 효과적인 구조는 분기별 합동 훈련요구분석위원회(Joint Safety-Quality-Training Review Board)입니다.

```mermaid
flowchart LR
    DATA["분기 통합 리포트 (FOQA 상위 5개 초과치 · ASAP · LOSA · IEP)"]
    BOARD["안전·QA·훈련 합동 TNA 위원회 (기종 수석기장 · SMS · IEP · EBT 매니저)"]
    DECIDE{"조치 성격 판정"}
    SOP["SOP 명확화 및 IEP 점검 강화 (QA 트랙)"]
    EBT["차기 EBT / AQP 시나리오 및 교관 브리핑 반영 (훈련 트랙)"]
    CHECK["훈련 후 90~180일 코호트 FOQA 추세 및 OB 점수 추적"]

    DATA --> BOARD --> DECIDE
    DECIDE -->|"절차 모호·현장 괴리"| SOP --> CHECK
    DECIDE -->|"역량·상황인식·수동조종 취약"| EBT --> CHECK
    CHECK -->|"개선 미흡 시"| BOARD
```

{{< callout type="ebt" title="EBT/AQP 실무 포인트: '교관의 편견'이 아니라 '데이터 우선순위'로 시나리오 배정" >}}
시뮬레이터 세션 시간(보통 4시간 내외)은 한정되어 있습니다. 과거처럼 교관이 선호하는 고난도 복합 고장(예: 동시 다발 유압+화재+계기 상실)을 임의로 넣는 대신, 사내 FOQA/ASAP에서 실제 발생 확률이 높거나 사고 전조로 이어진 상위 위험 시나리오에 세션 시간의 우선순위를 배정해야 합니다. 예컨대 조종사 80%가 이미 능숙한 고장은 EVAL에서 빠르게 검증하고, 최근 6개월간 노선에서 증가한 "접근 중 FMA 모드 착오"와 "비정밀 접근 복행 판단 지연"에 SBT 시간을 집중 배치합니다.
{{< /callout >}}

{{< callout type="insight" title="코호트 기반(Pre/Post) 훈련 효과 검증 지표 설계" >}}
단순히 "전사 불안정 접근율이 내려갔다"고 평가하면 계절적 기상 변화와 훈련 효과를 구분하기 어렵습니다. 정확한 효과 검증을 위해서는 해당 신규 EBT/AQP 모듈을 이수한 조종사 그룹(Cohort)의 훈련 전 90일 대비 훈련 후 90일 FOQA 동일 이벤트 발생률 변화, 동일 기간 시뮬레이터 내 관련 역량(예: FPA, SAW) 평균 점수 변화, 그리고 IEP/LOSA 관찰상 SOP 준수율 변화를 함께 비교해야 합니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP) 연계: 훈련은 만능 해결책이 아니다" >}}
데이터에서 문제가 보일 때마다 무조건 "조종사 재훈련(Retraining)"으로 CAPA를 종결하는 것은 대표적 안티패턴입니다. 만약 EBT 평가에서 대다수 조종사가 동일한 지점에서 오류를 범하고 교관들조차 절차를 다르게 해석한다면, 이는 조종사의 역량 부족이 아니라 운항매뉴얼(OM)과 SOP 문구 자체가 모호하다는 QA 결함입니다. 이 경우 훈련 시나리오 추가에 앞서 `AC 120-71B` 기준에 맞춰 SOP를 먼저 명료화해야 합니다.
{{< /callout >}}

### 4.2 환류 루프 구축 시 현업 병목과 해결책

{{< callout type="warning" title="안전데이터 → 훈련 연계 시 자주 발생하는 3가지 실패 패턴" >}}
- 실패 패턴 1 — 징벌적 보강훈련 오인(Punitive Retraining Perception): FOQA/ASAP 데이터 기반 훈련 주제를 발표할 때 특정 비행편이나 집단을 겨냥한 듯한 메시지를 내면, 조종사는 EBT를 비징벌적 성장 도구가 아니라 "사후 보복성 평가"로 인식합니다. → 해결: 훈련 공지 시 개별 비행이 아닌 전사·기종 집계 추세 근거만 제시하고, EVAL/SBT 과정의 비징벌적 코칭 원칙(Safe Learning Environment)을 교관 교육에 못 박아야 합니다.
- 실패 패턴 2 — 시뮬레이터(FSTD) 충실도 한계 간과: `Doc 10011`이 경고하듯 모의비행장치(FSTD)는 극한 자세·공력 경계나 실제 공항 관제 혼잡의 음향·심리적 압박을 100% 재현하지 못합니다. → 해결: FSTD가 잘 모사하는 인지·절차·모드 관리 훈련과, 한계 영역(Envelope)에 대한 오해가 생길 수 있는 부분을 구분해 교관 디브리핑 가이드를 별도 제공합니다.
- 실패 패턴 3 — ORAP(원인 코드) 누락으로 인한 맹목적 반복: 조종사에게 특정 역량 점수 2점(미흡)을 주면서 왜 그 행동이 나왔는지(지식 부족인지, 작업부하 과다인지, 상황인식 상실인지) 기록하지 않으면 다음 훈련 설계에 쓸 수 없습니다. → 해결: 평가 입력 폼에서 3점 미만 평가 시 표준화된 근본원인 태그(ORAP/Competency Root Cause) 입력을 필수화합니다.
{{< /callout >}}

> [!WARNING]
> 교관이 EBT 평가에서 "통과시켜 주려는 관대함"으로 모든 항목에 4점 이상을 주면, 개인은 당장 유리해 보일지 모르나 전사 훈련 데이터상 위험 신호가 사라져 정작 필요한 시뮬레이터 개선과 SOP 개정이 지연되는 치명적 데이터 왜곡이 발생합니다.

---

## 5. 관련 ICAO · FAA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO (`Doc 9995` · `Doc 9868` · `Doc 9941` · `Doc 10011`) | FAA (`AC 120-54A` AQP · `14 CFR Part 5` SA) |
|---|---|---|
| 데이터 기반 훈련 프레임워크 | Baseline EBT → Tailored EBT 구조; 글로벌 증거와 항공사 자체 운항·훈련 데이터를 결합 | 5단계 AQP 프레임워크(JTA → Qualification Standards → Curriculum → Implementation → Continuing Evaluation) |
| 역량 및 평가 단위 | 8~9대 핵심역량(Competencies) + 관찰가능행동(OBs) + VENN 기반 1~5점 평가 | 직무과제분석(JTA) 기반 PO(Enabling/Terminal Proficiency Objectives) + LOE/SPOT 성과 데이터 |
| 훈련 데이터 품질·신뢰성 | `Doc 9995 Part 2`에서 교관 표준화 및 IRR(Inter-Rater Reliability) 통계 관리 강조 | `AC 120-54A`에서 평가자 표준화(Evaluator Calibration) 및 PPDB(Pilot Proficiency Database) 정기 제출·분석 요구 |
| 비정상자세 및 UPRT 통합 | `Doc 10011` UPRT 예방·회복 원리를 EBT MT/SBT 모듈 안에 통합 설계 | AQP 시나리오 및 `14 CFR Part 121` Extended Envelope Training 요건과 연계해 시나리오 반영 |
| SMS / QA와의 연결 | `Annex 6`·`Annex 19`·`Doc 9859`를 통해 훈련 데이터를 안전보증(SA) 성과지표(SPI)로 환류 | `Part 5 § 5.73`에서 AQP 훈련 성과와 FOQA·ASAP·IEP 결과를 결합해 통제 유효성을 검증 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9995` — Manual of Evidence-based Training (Part 1 & Part 2)
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 9941` — Training Development Guide (Competency-based Training Methodology)
- `ICAO Doc 10011` — Manual on Aeroplane Upset Prevention and Recovery Training (UPRT)
- `ICAO Annex 6 Part I` — Operation of Aircraft (Training & FDAP provisions)
- `FAA AC 120-54A` — Advanced Qualification Program (AQP)
- `14 CFR Part 5` — Safety Management Systems & `FAA AC 120-71B` — Standard Operating Procedures and Pilot Monitoring Duties

> 안내: 본 글은 ICAO EBT/CBTA 문서군과 FAA AQP 및 SMS 규정의 핵심 구조를 결합해 항공사 운항본부의 데이터-훈련 환류 아키텍처를 설명한 학습·설계 가이드입니다. 실제 EBT 또는 AQP 프로그램 인가 시에는 관할 당국의 세부 승인 기준 및 최신 개정 원문을 반드시 확인하시기 바랍니다.
