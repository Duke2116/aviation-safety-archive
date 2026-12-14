---
title: "ICAO Doc 9868 (PANS-TRG): CBTA(역량기반 훈련·평가) 프레임워크와 Adapted Competency Model"
date: 2026-12-14T06:00:00-05:00
weight: 18
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9868"
  - "PANS-TRG"
  - "CBTA"
  - "Adapted Competency Model"
  - "Observable Behaviours"
  - "조종사 역량"
summary: "ICAO Doc 9868 (PANS-TRG)이 제시하는 역량기반 훈련·평가(CBTA) 철학, 지식·기술·태도(KSA)와 9대 조종사 핵심역량, 관찰가능행동(OB) 기반 Adapted Competency Model(ACM) 설계 및 교관·평가자 역량 체계를 운항 관점에서 정리합니다."
doc_ref: "ICAO Doc 9868 (PANS-TRG)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9868` — 정식 명칭 `Procedures for Air Navigation Services — Training (PANS-TRG)`(제3판, 2020년 개정 반영)는 전통적인 비행시간·반복기동 중심의 조종사 훈련을 역량기반 훈련·평가(Competency-Based Training and Assessment, CBTA)로 전환하기 위한 국제 표준 절차서입니다.

| 항목 | 핵심 내용 |
|---|---|
| 문서 성격 | ICAO PANS(항행업무절차) 등급 문서 — Annex 1(자격증명)과 Annex 6(항공기 운항)의 훈련 요건을 실행 절차로 구체화 |
| 핵심 철학 | 단순 기동 합격(Task Completion)이 아니라 위협·오류관리(TEM) 맥락 속에서 지식·기술·태도(KSA)를 통합 발휘하는 역량(Competency) 검증 |
| 조종사 핵심 프레임워크 | 9대 조종사 핵심역량(KNO, PRO, COM, FPA, FPM, LTW, PSD, SAW, WLM)과 관찰가능행동(Observable Behaviours, OBs) |
| 운항 적용 핵심 도구 | 각 항공사와 승인훈련기관(ATO)의 기종·노선·운항리스크에 맞춰 표준 모델을 재구성하는 적응형 역량모델(Adapted Competency Model, ACM) |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `Doc 9868 (PANS-TRG)`은 시간·항목 채우기식 훈련에서 벗어나, 직무 수행에 필요한 지식·기술·태도(KSA)를 관찰가능행동(OB) 단위로 측정·개발하는 CBTA 국제 표준 절차를 제공합니다.
2. 조종사 훈련(Part II)에서는 `Application of Knowledge(KNO)`를 포함한 9대 핵심역량을 기준으로 정의하고, 항공사가 자체 운항 환경에 맞게 이를 구체화하는 적응형 역량모델(ACM) 구축 절차를 규정합니다.
3. CBTA 데이터의 신뢰성은 평가자·교관의 표준화에 달려 있으므로, PANS-TRG는 훈련생뿐 아니라 교관 및 평가자(Instructor/Evaluator) 자체의 역량 모델과 지속적 자격 유지를 함께 요구합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

국제민간항공기구(ICAO) 체계에서 `Annex 1`(항공종사자 자격증명)과 `Annex 6 Part I`(국제 상업항공운송)은 역량기반 훈련과 EBT 도입의 법적 근거(SARPs)를 부여하며, `Doc 9868 (PANS-TRG)`은 이를 실제 훈련 과정 설계·운영·평가 절차로 연결하는 실행 허브 역할을 합니다. 하위 매뉴얼인 `Doc 9995 (EBT)`, `Doc 9941 (CBTA 방법론)`, `Doc 10011 (UPRT)`은 모두 PANS-TRG의 역량 프레임워크 위에서 작동합니다.

```mermaid
flowchart TD
    ANNEX1["ICAO Annex 1 (자격증명 · MPL · CBTA SARPs)"]
    ANNEX6["ICAO Annex 6 Part I (운항사 훈련 · EBT 대안승인)"]
    DOC9868["ICAO Doc 9868 PANS-TRG (CBTA 통합 실행 절차)"]
    DOC9995["ICAO Doc 9995 (EBT 정기훈련 매뉴얼)"]
    DOC9941["ICAO Doc 9941 (CBTA 과정개발 방법론)"]
    DOC10011["ICAO Doc 10011 (UPRT 매뉴얼)"]
    ACM["항공사 · ATO 적응형 역량모델 (ACM)"]

    ANNEX1 -->|"초기 자격 · MPL 기준"| DOC9868
    ANNEX6 -->|"운항사 정기훈련 근거"| DOC9868
    DOC9868 -->|"9대 역량 · OB · ACM 틀 제공"| DOC9995
    DOC9868 -->|"과정 설계 절차 연계"| DOC9941
    DOC9868 -->|"비정상자세 역량 연계"| DOC10011
    DOC9868 -->|"운항환경 맞춤형 변환"| ACM
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 PANS-TRG 전체 구성과 운항 부문 적용 범위

`Doc 9868`은 항공 전 직무의 CBTA를 포괄하도록 Part 단위로 구성되어 있으며, 운항본부와 조종사 훈련 부서는 `Part I`의 공통 원리와 `Part II`의 운항승무원(Flight Crew) 전용 절차를 중심으로 적용합니다.

| 구분 | 다루는 영역 | 운항본부 · 조종사 훈련 핵심 포인트 |
|---|---|---|
| Part I — General | CBTA 기본 원칙, 용어 정의, 과정 설계 워크플로우 | KSA 기반 역량 정의, ACM 설계 5단계 흐름, 평가 계획(Assessment Plan) 수립 기준 |
| Part II — Flight Crew | 조종사 핵심역량 프레임워크, MPL, Type Rating, EBT, UPRT | 9대 핵심역량(KNO 포함)과 OB 구조, 기종전환·정기훈련·비정상자세 훈련 연계 |
| Part III · IV 등 | 항공정비사, 항공교통관제사, 운항관리사 등 타 직무 CBTA | 조종실과 맞닿는 운항관리·정비 인터페이스 이해 시 참조 |

### 3.2 역량(Competency)의 구조: KSA와 관찰가능행동(OBs)

PANS-TRG는 역량을 단순히 "조종을 잘한다"는 추상적 인상으로 보지 않고, 특정 직무 맥락에서 표준을 충족하는 수준으로 업무를 수행하기 위해 통합적으로 발휘되는 지식(Knowledge), 기술(Skills), 태도(Attitudes)의 집합으로 정의합니다.

| 구성 개념 | 역할과 의미 | 조종실 평가 적용 방식 |
|---|---|---|
| Knowledge (지식) | 항공기 시스템, 규정, 기상, 절차, TEM 원리에 대한 이해 | 구두질의·CBT 평가에 머물지 않고 `KNO` 역량으로 실제 운항 적용 여부 관찰 |
| Skills (기술) | 수동·자동 비행경로 제어(FPM/FPA), 절차 수행 등 정신운동·인지 기술 | 모의비행장치(FSTD)와 노선운항(Line Ops)에서 조작 정확도·안정성 평가 |
| Attitudes (태도) | 안전 우선 성향, 자기성찰, 경청, 규범 준수 의지 | 단독 측정이 불가능하므로 협업(LTW), 소통(COM), 절차 준수(PRO) 행동으로 간접 관찰 |
| Observable Behaviours (OBs) | 역량이 발휘되었음을 외부에서 객관적으로 볼 수 있는 구체적 행동 진술 | 교관·평가자가 채점표(Grading Matrix)에서 빈도·수준·결과를 판정하는 직접 근거 |

> [!NOTE]
> `Application of Knowledge (KNO)`가 별도 핵심역량으로 정립된 이유는, 지상학 시험에서 100점을 받은 조종사라도 고부하 비정상 상황에서 관련 시스템 논리나 제한사항을 적시에 떠올려 의사결정에 연결하지 못하는 현업 갭(Gap)을 훈련 데이터로 포착하고 개선하기 위함입니다.

### 3.3 ICAO 조종사 9대 핵심역량 (Pilot Competencies)

`Doc 9868` Part II에서 정립된 조종사 핵심역량 프레임워크는 EBT(`Doc 9995`)와 CBTA 과정 전반에서 공통 언어로 사용됩니다.

| 코드 | 핵심역량 명칭 | 운항 관점 핵심 평가 초점 |
|---|---|---|
| `KNO` | Application of Knowledge (지식 적용) | 시스템·규정·기상·TEM 지식을 실제 운항 맥락에 정확히 호출하고 적용하는 능력 |
| `PRO` | Application of Procedures and Compliance with Regulations (절차 적용 및 규정 준수) | 표준운항절차(SOP), 체크리스트, MEL/제한사항을 적시에 정확히 이행하고 확인하는 능력 |
| `COM` | Communication (의사소통) | 표준용어 사용, 명확한 브리핑·콜아웃, 비언어적 신호 확인 및 오해 해소 능력 |
| `FPA` | Flight Path Management — Automation (비행경로 관리 — 자동화) | FMA 모드 확인, 적절한 자동화 수준(Level of Automation) 선택 및 이탈 감시 능력 |
| `FPM` | Flight Path Management — Manual (비행경로 관리 — 수동조종) | 자동화 해제 상태에서 에너지·자세·추력을 정밀하게 제어하고 이탈을 조기 수정하는 능력 |
| `LTW` | Leadership and Teamwork (리더십 및 팀워크) | 기장의 최종 결단과 부기장의 적극적 조언(Assertiveness), 상호 신뢰·업무 배분 조율 |
| `PSD` | Problem Solving and Decision Making (문제해결 및 의사결정) | 비정상 상황 원인 진단, 대안 비교(예: FOR-DEC/DODAR), 결과 예측 및 재평가 |
| `SAW` | Situation Awareness and Management of Information (상황인식 및 정보관리) | 항공기 에너지·위치·시스템 상태·주변 교통·기상 변화를 입체적으로 예측·감시 |
| `WLM` | Workload Management (업무량 관리) | 우선순위 설정(Aviate-Navigate-Communicate), 시간 관리, 고부하 시 과업 위임 및 회복 |

### 3.4 Adapted Competency Model (ACM) 설계 프로세스

`Doc 9868`의 핵심 기여 중 하나는 ICAO 표준 역량을 모든 항공사에 획일적으로 강요하지 않고, 조직 고유의 적응형 역량모델(ACM)로 변환하도록 설계 절차(Workflow)를 제공한 점입니다.

```mermaid
flowchart LR
    SPEC["1. 훈련 사양 분석 (기종 · 노선 · 운항형태 · 규제)"]
    GENERIC["2. ICAO 표준 9대 역량 프레임워크 참조"]
    TAILOR["3. OB 맞춤형 재정의 (SOP 용어 · 기종 특성 반영)"]
    CRITERIA["4. 최종 역량 기준 및 통과 수준(Final Competency Standard) 설정"]
    ASSESS["5. 평가 계획 · 시나리오 · 채점 루브릭 확정"]

    SPEC --> TAILOR
    GENERIC --> TAILOR
    TAILOR --> CRITERIA --> ASSESS
```

실무에서 ACM을 설계할 때는 다음 두 가지 균형이 필수입니다.
1. ICAO 9대 역량 구조는 유지해 글로벌 상호운용성과 데이터 비교 가능성을 확보합니다.
2. 각 역량 하위의 관찰가능행동(OB) 문장은 해당 항공사의 운항매뉴얼(FCOM/FOM), PF/PM 역할 분담, 취항 공항 위협요인(고고도, 급경사 접근, 저시정 등)에 맞는 구체적 행동 언어로 현지화합니다.

### 3.5 교관 및 평가자 역량(Instructor & Evaluator Competencies)

CBTA 체제에서 교관과 평가자는 단순히 "실수를 지적하는 감독관"이 아니라, 관찰가능행동을 객관적으로 포착하고 근본원인을 디브리핑(Debriefing)으로 이끌어내는 촉진자(Facilitator)입니다. `Doc 9868`은 이를 위해 조종사 역량과 별도로 교관·평가자 역량 기준(예: 안전하고 신뢰받는 학습환경 조성, 평가 기준의 일관된 적용, 맞춤형 피드백 제공, 지속적 자기계발)과 초기·정기 표준화(Standardization) 요건을 명시합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 데이터 흐름: OB 관찰 데이터가 훈련·안전 의사결정으로 바뀌는 구조

전통적 심사는 "합격(Satisfactory) / 불합격(Unsatisfactory)"의 이진 결과만 남아 어느 역량이 약한지 추적할 수 없습니다. 반면 PANS-TRG의 CBTA 체계에서는 시뮬레이터 및 노선평가에서 기록된 OB 체크 결과와 9대 역량 점수가 구조화된 데이터로 축적됩니다.

1. 수집 데이터: 세션별 9대 역량 등급, 미흡 판정된 특정 OB 태그, 위협·오류관리(TEM) 맥락 태그.
2. 데이터 보호 원칙: 개인 평가 기록은 자격 유지 및 개인별 맞춤 코칭에 활용하되, 부대(Fleet) 단위 역량 추세 분석에서는 개인 식별 정보를 분리(De-identification)해 공정문화(Just Culture)를 유지합니다.
3. 의사결정 연계: 특정 기종에서 `FPA`(자동화 모드 인식) 또는 `WLM`(접근 중 업무량 배분) OB 저조 현상이 통계적으로 반복되면, 개인 재훈련이 아니라 SOP 개정이나 훈련 커리큘럼 개편 신호로 처리합니다.

{{< callout type="insight" title="운항 데이터 분석 관점 핵심 포인트" >}}
CBTA 데이터에서 가장 가치가 높은 필드는 '총점'이 아니라 '어떤 위협(Threat) 상황에서 어떤 OB가 무너졌는가'입니다. 예를 들어 수동조종(`FPM`) 점수가 낮게 나왔더라도 근본 원인이 자동화 해제 지연(`FPA`)이나 과부하(`WLM`)에 있다면, 해법은 단순 수동조종 반복 연습이 아니라 조기 개입 판단력과 브리핑 절차 보완입니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP · SOP) 및 LOSA와의 연결" >}}
운항 품질보증(Flight Ops QA)의 `SOP` 준수 감시(`FAA AC 120-71B`)와 정상운항 안전감사(`ICAO Doc 9803 LOSA`)는 PANS-TRG의 `PRO`, `COM`, `SAW`, `WLM` 관찰가능행동과 정확히 같은 언어를 씁니다. 항공사 내부에서 LOSA 관찰 항목과 훈련부서의 ACM OB 코드를 매핑해 두면, 실제 노선에서 발견된 SOP 이탈 패턴(예: PM 콜아웃 누락)을 곧바로 시뮬레이터 CBTA 평가 포인트로 동기화할 수 있습니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT(Doc 9995) 및 AQP(AC 120-54A) 실무 확장" >}}
`Doc 9868`의 ACM은 초기 기종전환(Type Rating)이나 MPL뿐 아니라 정기훈련인 `EBT`와 `AQP`의 공통 뼈대입니다. 운항본부는 초기 훈련(ATO 단계)과 입사 후 기종전환·정기 EBT 평가가 서로 다른 역량표를 쓰지 않도록 단일 통합 ACM(Single Airline Competency Framework)을 구축해 조종사 경력 전반의 역량 추이를 연속적으로 관리해야 합니다.
{{< /callout >}}

### 4.2 현업 도입 시 자주 발생하는 병목과 대응 전략

{{< callout type="warning" title="ACM 및 OB 도입 시 현업 3대 함정" >}}
- 함정 1 — OB 개수 과다: 한 역량당 OB를 15~20개씩 과도하게 쪼개면 교관이 시뮬레이터 관찰보다 체크박스 찾기에 매몰됩니다. 해결: 현장에서 실제로 구별·관찰 가능한 핵심 OB 6~10개 수준으로 간결하게 다듬습니다.
- 함정 2 — SOP 문구의 기계적 복붙: FCOM 절차를 그대로 OB로 옮기면 `PRO` 외의 인지·협업 역량(`PSD`, `SAW`, `LTW`)이 평가에서 소외됩니다. 해결: "왜, 언제, 어떤 기준에 맞춰 판단하는가"가 드러나는 행동 동사로 OB를 작성합니다.
- 함정 3 — 교관 세대 간 채점 편차: 기존 기동 합격 기준에 익숙한 교관들이 역량 1~5점 기준을 제각각 해석합니다. 해결: 실제 모의비행 녹화 영상을 활용한 교관 합동 채점 워크숍과 교관 간 신뢰도(IRR) 모니터링을 정례화합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9868 (PANS-TRG)` | FAA `AC 120-54A (AQP)` | IATA `CBTA / EBT Guidance` |
|---|---|---|---|
| 규범적 성격 | 국제 항행업무절차(PANS) — 회원국 이행 기준 | 미국 항공사 자발적 대안 승인 지침(AC) | 글로벌 항공사 실무 표준 가이드라인 |
| 역량 모델 명칭 | ICAO 9대 조종사 역량 + Adapted Competency Model(ACM) | Job Task Analysis(JTA) 기반 숙련도 기준(Qualification Standards) | Doc 9868 기반 항공사 실무 적용 템플릿(Pilot Competencies) |
| 핵심 평가 단위 | 관찰가능행동(OBs)과 KSA 통합 발휘 수준 | SPO/TPO(지원·최종 숙련목표)와 CRM 행동지표 | OB 기반 VENN 평가 및 역량별 등급 |
| 적용 범위 | MPL, Type Rating, UPRT, EBT, 교관/평가자 등 전 생애주기 | 주로 Part 121/135 항공사 기종전환·정기훈련(LOE/SPOT) | 항공사 EBT/CBTA 전환 프로젝트 및 IOSA 연계 |
| 공통 지향점 | 기동 반복 통과 중심 탈피, 데이터 기반 지속적 역량·안전 향상 | 직무 분석 기반 맞춤형 훈련과 평가 데이터 피드백 루프 | 운항 위험과 조종사 수행 데이터를 결합한 과학적 훈련 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG), Third Edition (2020)
- `ICAO Annex 1` — Personnel Licensing / `ICAO Annex 6 Part I` — Operation of Aircraft
- `ICAO Doc 9995` — Manual of Evidence-based Training / `ICAO Doc 9941` — Training Development Guide (Competency-based Training Methodology)
- `FAA AC 120-54A` — Advanced Qualification Program

> 안내: 본 글은 ICAO `Doc 9868 (PANS-TRG)`의 공식 프레임워크와 산업계 적용 지침을 운항본부 및 조종사 훈련 실무 관점에서 재구성·해설한 학습 요약본입니다. 저작권 보호를 위해 원문 문장을 전재하지 않았으며, 실제 훈련 프로그램 승인 신청 및 감사 대응 시에는 반드시 공식 발행된 최신판 `ICAO Doc 9868` 및 자국 항공당국 규정을 직접 확인하시기 바랍니다.
