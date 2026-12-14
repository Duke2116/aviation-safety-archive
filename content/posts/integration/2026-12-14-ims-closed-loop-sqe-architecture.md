---
title: "[종합 아키텍처] 운항 중심 폐루프(Closed-Loop) 데이터 기반 안전·품질·훈련(SQE) 통합 시스템"
date: 2026-12-14T08:15:00-05:00
weight: 27
draft: false
categories:
  - "integration"
tags:
  - "SQE"
  - "Closed-Loop"
  - "IMS"
  - "SMS"
  - "Flight Ops QA"
  - "FDAP"
  - "EBT"
summary: "운항 SMS(Annex 19·Part 5), 운항 QA/IEP(AC 120-59B·IOSA), 비행자료·보고·관찰 융합(FOQA·ASAP·LOSA), 그리고 역량기반 훈련(EBT·AQP)을 하나의 엔드투엔드 폐루프(Closed-Loop SQE)로 통합하는 종합 레퍼런스 아키텍처를 제시합니다."
doc_ref: "운항 SMS + Flight Ops QA/IEP + FDAP/FOQA + LOSA + EBT/AQP"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

항공사 운항본부는 안전(Safety), 품질(Quality), 훈련(Training/EBT)이라는 세 개의 기둥 위에서 운항하지만, 현업에서는 흔히 안전팀은 사고와 위험등록부만 보고, 품질팀은 매뉴얼과 감사 지적사항만 보며, 훈련팀은 시뮬레이터 스케줄과 기량 합격 여부만 관리하는 삼분할 사일로(Silo)에 빠집니다. 이 종합 아키텍처 가이드는 앞서 살펴본 개별 규정과 통합 설계 요소(운항 QA+SMS 거버넌스, FOQA+ASAP+LOSA 데이터 융합, 안전데이터→EBT/AQP 환류)를 하나로 묶어, "수집 → 융합 → 위험평가 및 품질검증 → 표준·훈련 개입 → 효과 입증"이 끊기지 않고 순환하는 운항 중심 폐루프 안전·품질·훈련(Safety-Quality-EBT, SQE) 통합 레퍼런스 모델을 완성합니다.

| SQE 통합 계층 | 담당 핵심 기능 | 주요 입력 자산 | 핵심 출력 및 다음 계층 연결 |
|---|---|---|---|
| 1계층: 수집·보호 게이트웨이 (Capture & Trust Layer) | 비징벌적 수집, 파라미터 검증, 개인식별정보 차단 | QAR/DAR(FOQA/FDAP), ASAP/VSR, LOSA, IEP 감사, 기상·공항·MEL | 비식별 표준 이벤트 레코드, 감사 소견(Finding), 훈련 평가 원자료 |
| 2계층: 이종 데이터 융합 및 안전 인텔리전스 (Fusion & Intelligence Layer) | 공통 분류체계 매핑, 시공간 조인, 선행/후행 SPI 연산 | 1계층 정제 데이터 + 운항 맥락 메타데이터(METAR·NOTAM·Fleet) | 맥락화된 위험 패턴, SOP 드리프트 경보, 기종별 취약 역량 프로필 |
| 3계층: 통합 거버넌스 및 의사결정 (SRM · QA · MOC Layer) | 위험 평가(SRM), 적합성 평가(IEP/IOSA), 변화관리(MOC) 및 통합 CAPA | 2계층 안전 인텔리전스 및 감사 지적사항 | 우선순위화된 통합 CAPA(SOP 개정, 운항 제한, 외부 위험 통보 `§ 5.57`, 훈련 요구안) |
| 4계층: 역량기반 훈련 개입 및 폐루프 검증 (EBT/AQP & Verification Layer) | TNA 시나리오 설계, OB 평가·IRR 관리, 후속 운항 효과 검증 | 3계층 훈련 요구안 + 교관 OB 평가·ORAP + 후속 노선 FOQA/LOSA | 조종사 회복탄력성(Resilience) 향상, 통제 유효성 입증 및 1·2계층 재피드백 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. 폐루프 SQE 아키텍처의 본질은 조직도를 하나로 합치는 것이 아니라, 안전(SMS)·품질(QA/IEP)·훈련(EBT/AQP)이 공통 데이터 분류체계(Taxonomy) 위에서 서로의 출력을 자신의 입력으로 소비하도록 데이터 파이프라인과 거버넌스 게이트를 연결하는 것입니다.
2. 데이터가 조종사에게 돌아갈 때는 반드시 두 개의 통로를 지킵니다: 안전·품질 데이터는 공정문화(Just Culture) 방화벽 안에서 시스템 개선과 맞춤형 EBT 시나리오로 전환되고, 훈련 평가 데이터(OB/IRR)는 다시 안전보증(SA)의 통제 유효성 증거로 환류됩니다.
3. 성공적인 SQE 통합 시스템은 사고가 나고 나서 움직이는 사후 대응(Reactive) 조직을 넘어, 일상 운항의 미세한 전조(FOQA·ASAP·LOSA)를 조기에 포착해 SOP와 훈련을 선제적으로 조정하는 예측적·적응형 운항본부(Adaptive Flight Operations)를 구현합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

SQE 폐루프 아키텍처는 단일 기관의 단일 매뉴얼이 아니라, ICAO·FAA·IATA의 4대 운항 표준 축을 운항본부 실무 흐름 순서대로 직렬·병렬 결합한 메타 아키텍처입니다.

- 안전관리 축: `ICAO Annex 19` · `Doc 9859` 및 `FAA 14 CFR Part 5` · `AC 120-92D` (SRM, SA, SDCPS 보호, `§ 5.57` 외부 위험 통보)
- 비행자료 및 안전 인텔리전스 축: `ICAO Doc 10000`(FDAP) · `Doc 10159`(Safety Intelligence) · `Doc 10151`(Human Performance) 및 `FAA AC 120-82`(FOQA) · `AC 120-66C`(ASAP) · `AC 120-90`(LOSA) · `ASIAS`
- 운항 품질·표준 축: `ICAO Annex 6 Part I` · `Doc 8335` · `Doc 9803`(LOSA) 및 `FAA AC 120-59B`(IEP) · `AC 120-71B`(SOP/PM) · `IATA IOSA (ORG·FLT)`
- 역량기반 훈련 축: `ICAO Annex 1` · `Doc 9868`(PANS-TRG) · `Doc 9995`(EBT) · `Doc 9941`(ADDIE) · `Doc 10011`(UPRT) 및 `FAA AC 120-54A`(AQP)

```mermaid
flowchart TD
    subgraph L1["1계층: 수집 · 신뢰 보호 (Capture & Guardrails)"]
        S1["FOQA/FDAP (Gatekeeper)"]
        S2["ASAP/VSR (ERC 보호)"]
        S3["LOSA (익명 TEM)"]
        S4["IEP · IOSA · SOP 감사"]
    end

    subgraph L2["2계층: 이종 데이터 융합 (Safety Intelligence)"]
        FUS["공통 분류체계 · 시공간 조인 · SPI 경보 엔진 (Doc 10159)"]
    end

    subgraph L3["3계층: 통합 거버넌스 (IMS Decision Gate)"]
        SRM["SMS SRM (위험평가 · § 5.57 통보)"]
        QA["운항 QA (SOP 개정 · MOC · CAPA)"]
        TNA["합동 훈련요구분석 (TNA)"]
    end

    subgraph L4["4계층: 실행 및 효과 검증 (EBT/AQP & Closed-Loop)"]
        EBT["EBT/AQP 시나리오 · OB/IRR 평가"]
        VER["SA 유효성 검증 (훈련 전후 노선 FOQA · LOSA 추적)"]
    end

    S1 --> FUS
    S2 --> FUS
    S3 --> FUS
    S4 --> FUS

    FUS --> SRM
    FUS --> QA
    SRM --> TNA
    QA --> TNA
    TNA --> EBT --> VER
    VER -->|"통제 미흡 시 재평가"| FUS
    VER -.->|"SOP·훈련 유효성 보고"| L1
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 엔드투엔드(End-to-End) 폐루프 작동 시나리오: "고에너지 불안정 접근" 사례 추적

추상적 개념을 넘어 실제 운항본부에서 SQE 폐루프가 한 사이클 회전할 때 각 조직과 데이터가 어떻게 움직이는지 단계별로 추적해 봅니다.

1. 탐지 및 융합(1~2계층): B737/A320 노선에서 FOQA 상 "1,000ft AGL 고에너지(속도+강하율) 초과" SPI가 Alert Level을 넘습니다. 동시에 ASAP에는 "특정 공항 도착 시 관제사의 갑작스러운 직선 진입 지시로 하강 프로파일 관리가 어렵다"는 보고가 증가하고, 최근 LOSA에서는 "고에너지 상황에서 자동화 모드 변경 시 PM 콜아웃 누락"이 관찰됩니다.
2. 통합 진단(3계층 — SRM & QA): 합동 분석팀은 이를 조종사 개인 부주의가 아니라 시스템 문제(`Doc 10151` 인적요인 관점)로 진단합니다.
   - 운항 QA 트랙: `AC 120-71B` 관점에서 해당 공항 접근 브리핑 SOP에 "단축 벡터 수락 전 에너지 마진 확인 기준"이 모호함을 발견해 SOP를 명확화하고 IEP 집중 점검 항목에 올립니다.
   - 운항 SMS 트랙: 해당 공항 관제기관 및 공항당국에 `§ 5.57` 인터페이스 위험 통보를 발송해 절차 협의를 진행하는 한편, 통합 CAPA 레지스트리에 완화조치를 등록합니다.
3. 훈련 개입(4계층 — EBT/AQP): 합동 TNA 위원회는 이 패턴을 `FPA(자동화 관리)`, `SAW(상황인식)`, `PSD(복행 결심)` 역량 과제로 매핑합니다. 차기 EBT EVAL/SBT 시나리오(또는 AQP LOE)에 "돌풍+예고 없는 관제 단축 벡터+고에너지 접근"을 삽입하고, 교관들에게 복행 결심 시점과 PM 콜아웃을 OB 기준으로 채점하도록 IRR 표준화 브리핑을 실시합니다.
4. 폐루프 효과 검증(4계층 → 2계층): 훈련 후 교관 평가 결과(OB 점수)가 일정 수준 향상되었음을 확인하는 데 그치지 않고, 훈련을 마친 승무원 코호트의 실제 노선 운항 데이터를 90~180일간 추적합니다. FOQA상 해당 공항 불안정 접근률이 목표(SPT) 이하로 떨어지고 복행 실행률(Safe Go-Around Compliance)이 상승했음이 입증될 때 비로소 해당 통합 CAPA를 최종 종결(Effectiveness Verified)합니다.

### 3.2 SQE 통합 아키텍처의 4대 핵심 설계 원칙

| 설계 원칙 | 핵심 내용 | 위반 시 발생하는 대표 문제 |
|---|---|---|
| 1. 공통 데이터 언어 (Single Common Taxonomy) | 안전(ADREP/CICTT), 품질(SOP/IOSA 영역), 훈련(ICAO Competencies/ORAP) 코드 간 매핑 테이블 유지 | 부서마다 사건 분류가 달라 FOQA·ASAP·EBT 간 상관분석 불가능 |
| 2. 방화벽 기반 신뢰 보존 (Trust-by-Design Firewalls) | 비징벌적 데이터(FOQA/ASAP/LOSA)와 인사·징계·자격 심사 트랙 간의 기술적·정책적 분리 | 조종사 보고 위축으로 선행 위험 데이터 파이프라인 붕괴 |
| 3. 단일 통합 CAPA 및 MOC 게이트 | 안전조치, 품질 시정조치, 훈련 커리큘럼 개정을 하나의 티켓·위험우선순위 모델로 관리 | 동일 문제에 대해 안전팀·품질팀·훈련팀이 서로 다른 공지를 중복 발송 |
| 4. 양방향 효과 검증 (Bi-directional Verification) | 훈련(EBT)은 운항 데이터로 검증하고, 운항(SMS/QA)은 훈련 OB/IRR 데이터로 조기 경보를 얻음 | 훈련은 시뮬레이터 합격으로 끝나고, SMS는 사후 사고·초과치만 기다리는 단절 발생 |

### 3.3 성숙도 로드맵: 1단계 연결에서 3단계 예측적 SQE까지

모든 항공사가 처음부터 완벽한 자동화 데이터 레이크를 갖출 수는 없습니다. `AC 120-92D`의 확장성(Scalability)과 `Doc 10159` 성숙도 모델을 결합하면 다음 3단계 이행 전략을 수립할 수 있습니다.

```mermaid
flowchart LR
    M1["1단계: 거버넌스 연결 (공통 Taxonomy · 분기 합동 SRB/TNA · 통합 CAPA 시트)"]
    M2["2단계: 파이프라인 융합 (FOQA+ASAP+LOSA+IEP 익명 데이터 마트 · EBT 코호트 추적)"]
    M3["3단계: 예측적 SQE (선행 SPI 자동 경보 · MOC 사전 시뮬레이션 · 동적 Risk-Based Audit & EBT)"]

    M1 -->|"표준화 완료"| M2 -->|"데이터 축적 및 IRR 검증"| M3
```

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 운항본부 경영진(Accountable Executive)이 봐야 할 SQE 통합 KPI 6선

기존의 "무사고 일수"나 "감사 건수" 같은 단편 지표를 넘어, 폐루프 SQE가 건강하게 작동하는지를 보여주는 통합 대시보드 핵심 지표는 다음과 같습니다.

1. 선행 위험 포착 비율 (Leading-to-Lagging Ratio): 사고·중대 준사고(Lagging) 대비 ASAP 아차사고·FOQA 경미 초과치·LOSA 위협 데이터(Leading)에서 먼저 탐지해 완화한 비율
2. 데이터 삼각일치 지수 (Triangulation Coverage): 주요 FOQA 상위 초과치 중 ASAP 맥락 보고 또는 LOSA 관찰과 매칭되어 근본원인이 설명된 비율
3. 통합 CAPA 유효성 검증률 (Verified Effectiveness Rate): 시정조치·훈련 반영 완료 후 6개월 추적 시 동일 위험 지표가 목표치 이내로 유지된 비율
4. SOP 현실성 지수 (SOP Conformance vs Practical Drift): IEP 감사 적합률과 LOSA 정상운항 SOP 준수율 간의 격차(격차가 클수록 매뉴얼과 현실의 괴리가 큼을 의미)
5. 교관 평가 신뢰도 (EBT/AQP IRR Index): 기종별 교관단의 OB 채점 일치도 및 비정상 편차 교관 재보정 완료율
6. 훈련 환류 리드타임 (Evidence-to-Scenario Lead Time): 운항에서 새로운 고위험 패턴이 식별된 시점부터 실제 EBT/AQP 시나리오 또는 SOP 개정에 반영되기까지의 소요일수

{{< callout type="insight" title="운항 통합 인사이트: 지표는 적게, 연결은 촘촘하게" >}}
대시보드에 수십 개의 그래프를 띄워놓아도 각 그래프가 부서별 소유물에 머물면 의사결정이 바뀌지 않습니다. 가장 좋은 통합 대시보드는 화면 하나에 "현재 운항에서 가장 위험한 상위 3개 비행단계-위협 조합"을 중심으로 좌측에는 FOQA·ASAP·LOSA 근거를, 중앙에는 진행 중인 QA SOP 개정 및 MOC 상태를, 우측에는 차기 EBT/AQP 시나리오 반영 및 효과 추적 결과를 나란히 배치하는 것입니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP · IOSA)의 진화: 문서 감사에서 시스템 보증으로" >}}
폐루프 SQE 체계에서 운항 QA는 단순히 매뉴얼 문구 일치 여부만 보는 수동적 감사자가 아닙니다. IEP 감사원은 "EBT 교관 IRR 검증이 절차대로 작동하는가", "FOQA Gatekeeper 비식별 방화벽이 지켜지는가", "MOC 단계에서 위험평가와 훈련 반영이 누락되지 않았는가"까지 검증함으로써 SQE 전체 루프의 신뢰성을 보증하는 메타 보증(Meta-Assurance) 역할을 수행합니다.
{{< /callout >}}

{{< callout type="ebt" title="조종사 관점의 변화: 평가의 공포에서 데이터 기반 역량 파트너십으로" >}}
조종사 입장에서 SQE 통합 시스템이 성공하려면 "내 실수가 데이터로 잡혀서 불이익을 받는다"는 인식이 사라져야 합니다. FOQA가 위험 추세를 알려주고, 조종사가 ASAP로 솔직한 맥락을 공유하면, 회사는 이를 징계가 아니라 더 합리적인 SOP(QA)와 실전적인 시뮬레이터 훈련(EBT)으로 돌려주어 조종사가 현장에서 더 안전하게 비행할 수 있게 돕는다는 신뢰 선순환이 정착되어야 합니다.
{{< /callout >}}

### 4.2 SQE 통합 아키텍처 운영 시 핵심 주의사항

{{< callout type="warning" title="종합 아키텍처 유지·운영 시 3대 리스크" >}}
- 리스크 1 — 과도한 초기 IT 투자 후 거버넌스 부재: 고가의 데이터 통합 플랫폼을 먼저 구축하고도 부서 간 공통 코드 합의와 책임 권한(RACI)이 없으면 빈 껍데기 시스템이 됩니다. → 대응: 1단계에서는 스프레드시트와 기존 시스템 간 공통 분류표·합동 회의체(거버넌스)부터 가동해 프로세스를 검증한 뒤 자동화를 확장합니다.
- 리스크 2 — 부서 간 데이터 독점(Data Hoarding): 안전팀의 ASAP 보고, 품질팀의 IEP 지적사항, 훈련팀의 EBT 점수를 각 부서만의 자산으로 여겨 공유를 막으면 폐루프가 끊어집니다. → 대응: 개인식별정보를 제외한 집계·비식별 분석 데이터는 SQE 공통 레이어에서 상호 열람 가능하도록 사내 데이터 거버넌스 헌장을 제정합니다.
- 리스크 3 — 외부 인터페이스 사각지대: 조종실 내부 데이터만 완벽히 통합해도 지상조업, 정비 이관(MEL/감항), 공항 관제 인터페이스 위험이 빠지면 대형 사고를 막기 어렵습니다. → 대응: `14 CFR Part 5 § 5.57` 원칙에 따라 운항본부 외부 연계 주체와의 위험 공유 기록 및 지상·정비 인터페이스 이벤트를 SQE 1계층 입력 소스에 명시적으로 포함합니다.
{{< /callout >}}

> [!IMPORTANT]
> 어떤 기술적 통합보다 우선하는 SQE의 전제 조건은 `ICAO Doc 10151`과 `Annex 19`가 강조하는 공정문화(Just Culture)입니다. 데이터 파이프라인을 연결할수록 "데이터가 나를 보호한다"는 현장 조종사의 확신이 함께 커지도록 보호 경계(Guardrail)를 명문화하고 일관되게 집행해야 합니다.

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

본 종합 아키텍처가 통합하는 4대 영역(SMS · Flight Ops QA · Data Intelligence · EBT/AQP)의 국제 기준 매핑 총괄표입니다.

| 통합 아키텍처 계층 | ICAO 기준 | FAA 기준 | IATA 기준 |
|---|---|---|---|
| 운항 SMS 및 데이터 보호 (Policy · SRM · SA · SDCPS) | `Annex 19`, `Doc 9859`, `Doc 10151` | `14 CFR Part 5`, `AC 120-92D`, `14 CFR Part 193`, `Order 8000.369C` | `IOSA ORG` (SMS 통합 거버넌스 및 경영검토) |
| 비행자료 · 보고 · 관찰 융합 (FOQA/FDAP · ASAP · LOSA) | `Doc 10000` (FDAP), `Doc 9803` (LOSA), `Doc 10159` (Safety Intelligence) | `AC 120-82` (FOQA), `AC 120-66C` (ASAP), `AC 120-90` (LOSA), `ASIAS` | `IOSA FLT` (FDAP 운영, 안전보고, LOSA 권고 및 Risk-Based 데이터 연계) |
| 운항 QA · SOP · 내부평가 (Compliance · IEP · Operational Control) | `Annex 6 Part I`, `Doc 8335` (AOC 품질시스템 및 운항통제) | `AC 120-59B` (IEP), `AC 120-71B` (SOP · Pilot Monitoring) | `IOSA ORG · FLT` (적합성 모니터링, SOP 표준, 내부감사 독립성) |
| 역량기반 조종사 훈련 및 환류 (EBT · CBTA · AQP · UPRT) | `Annex 1`, `Annex 6 Part I`, `Doc 9868`, `Doc 9995`, `Doc 9941`, `Doc 10011` | `AC 120-54A` (AQP), `14 CFR Part 121 Subpart Y` | `IOSA FLT` (EBT/CBTA 훈련 프로그램 및 교관 표준화 검증) |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Annex 1` (Personnel Licensing), `Annex 6 Part I` (Operation of Aircraft), `Annex 19` (Safety Management)
- `ICAO Doc 8335`, `Doc 9803` (LOSA), `Doc 9859` (SMM), `Doc 9868` (PANS-TRG), `Doc 9941` (CBTA), `Doc 9995` (EBT), `Doc 10000` (FDAP), `Doc 10011` (UPRT), `Doc 10151` (Human Performance), `Doc 10159` (Safety Intelligence)
- `FAA 14 CFR Part 5`, `14 CFR Part 193`, `Order 8000.369C` (ASIAS 연계), `AC 120-54A` (AQP), `AC 120-59B` (IEP), `AC 120-66C` (ASAP), `AC 120-71B` (SOP/PM), `AC 120-82` (FOQA), `AC 120-90` (LOSA), `AC 120-92D` (SMS)
- `IATA IOSA Standards Manual (ISM)` — `ORG` & `FLT`

> 안내: 본 글은 ICAO·FAA·IATA의 운항 안전, 운항 품질보증, 비행데이터 분석 및 역량기반 조종사 훈련 표준을 하나로 묶어 운항본부 관점의 폐루프 SQE 통합 아키텍처로 재구성한 종합 레퍼런스 가이드입니다. 실제 항공사 시스템 구축 및 당국 인가 시에는 각 관할 항공당국 규정 및 최신 공식 문서 원문을 기준으로 적용하시기 바랍니다.
