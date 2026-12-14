---
title: "ICAO Doc 9995 (EBT Manual) 핵심 정리 ①: 증거기반훈련의 철학과 Baseline EBT 모듈 구조"
date: 2026-12-14T06:15:00-05:00
weight: 19
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9995"
  - "EBT"
  - "Baseline EBT"
  - "Resilience"
  - "기종 세대"
  - "정기훈련"
summary: "ICAO Doc 9995 Part I의 핵심 철학인 증거(Evidence) 기반 훈련 전환 배경, 제4세대 항공기 특성과 결함 등가성(Equivalency of Malfunctions), 그리고 Baseline EBT 3단계(EVAL·MT·SBT) 모듈 및 회복탄력성(Resilience) 개발 원리를 정리합니다."
doc_ref: "ICAO Doc 9995 (Part 1)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9995` — `Manual of Evidence-based Training`(2013년 초판 발행)는 현대 항공기의 기술 발전과 실제 운항 사고·데이터 분석 결과를 바탕으로, 기존의 획일적 기동 반복형 정기심사(Checking)를 조종사 역량과 회복탄력성(Resilience)을 기르는 증거기반훈련(Evidence-Based Training, EBT)으로 전환하기 위한 국제 표준 매뉴얼입니다.

| 항목 | 핵심 내용 |
|---|---|
| 문서 구성 | Part I(EBT 철학·개념·모듈 설계 원리) + Part II(기종 세대별 프로그램 이행·데이터·훈련 매트릭스) |
| 패러다임 전환 | "모든 비정상 항목을 암기해 1회 통과하기" → "실제 사고·운항 데이터가 가리키는 핵심 역량과 회복탄력성 배양" |
| 핵심 구조 (Part I) | Baseline EBT 3단계 모듈: 평가(EVAL) → 기동훈련(MT) → 시나리오 기반 훈련(SBT) |
| 기종 맞춤형 원리 | 제1~4세대 항공기 구분과 결함 등가성(Equivalency of Malfunctions) 원리를 통한 대표 결함 클러스터링 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `Doc 9995 Part I`은 과거 1~2세대 구형 항공기 시절 만들어진 고정 체크리스트 심사 방식이 제4세대 현대 항공기(FBW·고도 자동화)의 복합 사고를 예방하는 데 한계가 있음을 데이터로 입증하며 출발합니다.
2. Baseline EBT는 정기훈련 세션을 평가(`EVAL`), 기동훈련(`MT`), 시나리오 기반 훈련(`SBT`)의 3단계로 구조화해, 훈련생의 강·약점을 먼저 진단한 뒤 맞춤형 훈련으로 보완하는 구조를 취합니다.
3. 모든 시스템 결함을 다 훈련하는 대신 결함 등가성(Equivalency of Malfunctions)으로 대표 위협을 선정하고, 예상치 못한 놀람(Startle/Surprise) 상황에서도 회복탄력성(Resilience)을 발휘하도록 설계합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Doc 9995`는 `ICAO Annex 6 Part I`(운항사 정기훈련 및 기량 심사 요건)의 대안적 적합성 입증 수단(Alternative Means of Compliance)으로 작동하며, 역량 정의와 관찰가능행동(OB) 프레임워크는 `Doc 9868 (PANS-TRG)`을 따릅니다. 또한 EBT를 도입하려면 `Doc 10000 (FDAP)`과 `Doc 9803 (LOSA)` 등에서 수집된 실제 운항 데이터가 훈련 설계의 증거(Evidence)로 유입되어야 합니다.

```mermaid
flowchart TD
    ANNEX6["ICAO Annex 6 Part I (정기훈련 및 기량유지 표준)"]
    PANS["ICAO Doc 9868 PANS-TRG (9대 역량 · OB · ACM 기준)"]
    DOC9995_1["Doc 9995 Part I (EBT 철학 · 3단계 모듈 · 회복탄력성)"]
    DOC9995_2["Doc 9995 Part II (데이터 · 세대별 훈련 매트릭스 · 평가)"]
    EVIDENCE["글로벌 사고 DB + 자사 FDAP · ASAP · LOSA 증거 데이터"]

    ANNEX6 -->|"EBT 대안 승인 근거"| DOC9995_1
    PANS -->|"핵심역량 체계 제공"| DOC9995_1
    DOC9995_1 -->|"이행 규칙 · 매트릭스 연결"| DOC9995_2
    EVIDENCE -->|"훈련 주제 · 위협 시나리오 도출"| DOC9995_1
    EVIDENCE -->|"프로그램 지속 개선 (Mixed/Enhanced EBT)"| DOC9995_2
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 왜 전통적 정기심사(Checking)에서 EBT로 전환했는가?

전통적 정기훈련·심사는 "이륙 중 엔진 고장(V1 Cut) + 정밀접근 1회 + 실패접근(Go-Around)"처럼 수십 년간 고정된 항목을 사전에 예고된 상태에서 반복 통과(Box-Ticking)하는 구조였습니다. 하지만 글로벌 상업항공 사고·준사고 데이터 분석 결과, 실제 치명적 사고는 조종사가 이미 수백 번 연습한 표준 엔진 고장이 아니라 예상치 못한 복합 상황, 자동화 모드 혼란, 조기 접근 불안정, 놀람(Startle) 속 수동조종 회복 실패에서 발생하고 있었습니다.

| 비교 차원 | 전통적 기동·체크 중심 훈련 | Doc 9995 증거기반훈련 (EBT) |
|---|---|---|
| 주제 선정 근거 | 과거 규제 목록의 관성적 반복 | 글로벌 사고·준사고 + FDAP/LOSA/훈련 데이터(Evidence) |
| 시뮬레이터 분위기 | "실수하면 탈락"하는 평가 위주 긴장 환경 | `EVAL` 외 구간(`MT`/`SBT`)에서 안전한 실패·학습을 허용하는 교육 환경 |
| 평가 초점 | 기동 허용오차(예: 고도 ±100ft) 통과 여부 | 9대 역량과 관찰가능행동(OB) 발휘 및 TEM 결과 |
| 놀람(Surprise) 대비 | 시나리오가 사전 예측 가능해 반복 연습으로 통과 | 예측 불가능한 현실적 위협을 부여해 회복탄력성 훈련 |

### 3.2 Baseline EBT와 항공기 세대 구분 (Generations)

`Doc 9995`는 전 세계 항공기 사고 및 운항 데이터를 분석해 모든 운항사가 즉시 출발점으로 삼을 수 있는 `Baseline EBT` 커리큘럼을 제시하면서, 항공기 기술 수준에 따라 훈련 우선순위가 다름을 반영해 항공기를 4개 세대로 분류합니다.

| 항공기 세대 | 대표 기술 특성 (예시 관점) | EBT 훈련 중점 변화 |
|---|---|---|
| Generation 1 | 초기 제트기, 아날로그 계기, 자동화 미비 | 기본 수동조종·항법 및 기초 계기 스캔 비중 높음 |
| Generation 2 | 초기 자동비행장치, 초기 경고·비행관리 시스템 | 자동화와 수동 전환 간 기초 관리 |
| Generation 3 | EFIS(전자비행계기), FMS, 고도화된 자동조종 | FMS 관리, 모드 인식, 다중 시스템 상호작용 |
| Generation 4 | FBW(Fly-by-Wire), 비행포락선 보호, 통합 ECAM/EICAS | 고도 자동화 감시(`FPA`), 시스템 열화 시 수동 전환(`FPM`), 인지적 과부하·모드 혼란 대응 |

### 3.3 결함 등가성 (Equivalency of Malfunctions) 원리

제4세대 항공기는 수백 가지 이상의 전자 경고 메시지와 비정상 체크리스트를 보유하고 있어, 3년 주기의 정기훈련 기간 동안 모든 개별 결함을 모의비행장치에서 다뤄보는 것은 불가능하며 비효율적입니다. `Doc 9995` Part I(3.8.3절 등)은 이를 해결하기 위해 결함 등가성(Equivalency of Malfunctions) 개념을 도입합니다.

결함 등가성은 개별 결함을 ATA 계통별로 외우게 하지 않고, 조종사에게 요구되는 인지·조작 특성에 따라 결함군(Cluster)으로 묶어 대표 시나리오 1개를 능숙히 관리할 수 있으면 같은 군의 다른 결함에도 역량이 전이된다고 보는 원리입니다.

| 클러스터 분류 축 | 평가하는 조종사 대응 특성 | 훈련 적용 효과 |
|---|---|---|
| 즉시성 (Immediacy) | 기억항목(Memory Items) 또는 즉각적 비행경로 안정화가 필요한가 | 시간 압박 속 초기 안전 확보(`FPM`/`FPA`, `PRO`) 검증 |
| 복잡성 (Complexity) | 다중 체크리스트, 성능 재계산, 연료·공항 재선정이 수반되는가 | 문제해결·의사결정(`PSD`)과 업무배분(`WLM`) 훈련 |
| 성능·조종성 저하 (Degradation) | 비행제어 법칙 변경(Alternate/Direct Law 등), 자동화 상실이 있는가 | 비행 특성 변화 적응 및 수동조종 회복(`FPM`) 집중 연습 |

### 3.4 Baseline EBT 3단계 모듈 구조 (EVAL · MT · SBT)

전형적인 Baseline EBT 1회 세션(또는 연속 모듈)은 서로 목적이 명확히 다른 3개의 단계로 구성됩니다.

```mermaid
flowchart LR
    EVAL["1단계: 평가 (EVAL - Evaluation Phase)"]
    DIAG["교관 진단: 개인·승무원 강약점 및 역량 갭 파악"]
    MT["2단계: 기동훈련 (MT - Manoeuvres Training Phase)"]
    SBT["3단계: 시나리오 기반 훈련 (SBT - Scenario-Based Training)"]

    EVAL -->|"현실적 노선 시나리오 수행"| DIAG
    DIAG -->|"수동조종 · 비정상 자세 · 기술 보완"| MT
    DIAG -->|"TEM · 의사결정 · 복합 위협 통합"| SBT
    MT --> SBT
```

1. 평가 단계 (Evaluation Phase, `EVAL`)
   - 목적: 훈련생이 별도 코칭 없이 실제 노선 운항과 유사한 시나리오(LOS/LOE 성격)를 수행하며 현재 보유 역량을 객관적으로 진단하고, 규제상 기량유지(Revalidation) 요건을 충족합니다.
   - 특징: 시나리오 흐름을 끊지 않고 끝까지 진행한 뒤, 디브리핑을 통해 강점과 보완이 필요한 역량을 특정합니다.
2. 기동훈련 단계 (Manoeuvres Training Phase, `MT`)
   - 목적: 특정 수동조종 기법, UPRT 회복 조작, 저시정 이착륙, 엔진 고장 후 정밀 조종 등 정신운동 기술(Psychomotor Skills)을 반복 연습해 숙련도를 끌어올립니다.
   - 특징: 시나리오 맥락에서 벗어나 안전한 공간에서 멈추고(Freeze), 교관 피드백을 받으며 반복 교정할 수 있습니다.
3. 시나리오 기반 훈련 단계 (Scenario-Based Training Phase, `SBT`)
   - 목적: `EVAL`에서 드러난 약점과 글로벌·자사 데이터 기반 핵심 위협(예: 접근 중 기상 악화 + 착륙장치/플랩 비정상 + 연료 압박)을 통합 시나리오로 구현해 회복탄력성(Resilience)과 TEM 역량을 강화합니다.
   - 특징: 정답이 하나가 아닌 복합 상황에서 승무원이 스스로 위험을 식별·완화하는 과정을 통해 학습 효과를 극대화합니다.

### 3.5 회복탄력성(Resilience) 훈련의 핵심

`Doc 9995`가 강조하는 회복탄력성(Resilience)은 훈련된 단일 절차를 그대로 재현하는 능력이 아니라, 예상치 못한 놀람(Surprise)과 경악(Startle) 반응이 발생했을 때 순간적인 인지 마비를 극복하고 상황을 안정화해 안전 여백을 되찾는 역량입니다. 이를 위해 EBT 시나리오는 훈련생이 사전에 예상하기 어려운 변형(Variability)과 모호성(Ambiguity)을 의도적으로 설계하되, 반드시 교관의 지지적 디브리핑을 통해 학습으로 완결합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 Baseline EBT에서 Enhanced/Mixed EBT로의 진화

`Doc 9995`는 처음부터 완벽한 자체 빅데이터를 요구하지 않습니다. 초기 도입 항공사는 ICAO가 글로벌 증거로 미리 구성해 둔 `Baseline EBT` 모듈로 시작하되, 점차 자사의 `FDAP`, `ASAP`, `LOSA`, 그리고 `EVAL` 평가 결과를 결합해 자사 노선·기종 위험에 특화된 시나리오 비율을 높여가는 `Enhanced EBT`로 진화합니다.

1. 입력 데이터: 자사 FOQA/FDAP 초과치 Top 5, 노선별 비정상 보고(ASAP/ASR), LOSA TEM 미해결 위협 유형, 이전 주기 EBT 평가에서 평균 점수가 낮았던 역량.
2. 설계 반영: 다음 주기 `SBT` 시나리오의 핵심 위협(Threat)으로 해당 항목을 삽입하고, `MT` 단계에서 관련 수동조종·절차 회복 연습을 강화합니다.
3. 효과 검증: 훈련 이수 후 6~12개월 동안 자사 FOQA 동일 초과치 추세와 다음 주기 `EVAL` 역량 점수가 실제로 개선되었는지 추적합니다.

{{< callout type="insight" title="운항 데이터 기반 훈련 최적화 포인트" >}}
Baseline EBT의 가장 큰 실무 가치는 '모든 승무원에게 똑같은 교정 훈련을 주지 않는다'는 점입니다. `EVAL` 단계에서 `FPM`은 우수하지만 `WLM`과 `COM`이 흔들린 승무원에게는 `MT`를 최소 필수 항목만 수행하고 `SBT`에서 고부하 의사소통·우선순위 관리 시나리오를 집중 배치하는 유연성이 EBT의 핵심입니다.
{{< /callout >}}

{{< callout type="qms" title="운항 품질보증(QA · IEP)과의 접점" >}}
전통적 심사(Checking) 기반에서는 교관도 "규정 항목을 시간 내에 다 체크했는가"만 확인했지만, EBT 체제에서는 운항 QA와 IEP(`AC 120-59B`)가 "EBT 커리큘럼이 실제 자사 운항 위험(FDAP/LOSA)을 반영해 갱신되고 있는가", "평가(`EVAL`)와 훈련(`MT`/`SBT`)의 경계가 교관 현장에서 지켜지고 있는가"를 프로세스 유효성 관점에서 감사해야 합니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT 모듈 운영 시 조종사 심리적 안전(Psychological Safety)" >}}
`MT`와 `SBT` 단계에서 조종사가 평가 감점 공포 때문에 안전한 도전을 피하고 방어적으로만 움직이면 회복탄력성은 절대 자라지 않습니다. 브리핑 단계부터 "`EVAL`은 공정한 역량 진단, `MT`와 `SBT`는 안전한 실패와 성장을 위한 훈련 구간"임을 명확히 선언해야 조종사의 실질적 행동 변화가 일어납니다.
{{< /callout >}}

### 4.2 현업 도입 시 주의할 3가지 병목

{{< callout type="warning" title="Doc 9995 Part I 현업 적용 시 주요 병목" >}}
- 병목 1 — 'EBT 이름만 붙인 기존 체크': 3단계 모듈(`EVAL`/`MT`/`SBT`)을 시간표에만 나누어 놓고, 실제로는 `SBT`에서도 과거처럼 교관이 체크리스트 실수를 적발해 탈락 압박을 주면 EBT가 실패합니다.
- 병목 2 — 시뮬레이터 시간 배분 경직성: `EVAL`에서 승무원 역량이 충분히 검증되었는데도 교관 관성으로 `MT` 시간을 단순 기동 반복으로 소진하면 정작 필요한 `SBT` 디브리핑 시간이 부족해집니다.
- 병목 3 — 결함 등가성 오해: "비슷한 결함을 안 해도 된다"로 잘못 해석하면, 실제로 훈련해야 할 치명적 고장(예: 이중 유압 상실, 비행제어 법칙 강등)까지 누락할 위험이 있습니다. 반드시 대표 클러스터별 필수 핵심 시나리오 매트릭스를 유지해야 합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9995 (Part I)` | FAA `AC 120-54A (AQP)` | IATA `EBT Implementation Guide` |
|---|---|---|---|
| 출발 철학 | 글로벌 사고·운항 증거 기반 Baseline EBT + 자사 데이터 확장 | 자사 직무분석(JTA) 기반 맞춤형 훈련·평가(AQP) | Doc 9995를 항공사 실무로 구현하기 위한 세부 실행 가이드 |
| 훈련 세션 구조 | 3단계 모듈: `EVAL` → `MT` → `SBT` | Maneuvers Validation(MV) + Line Oriented Evaluation(LOE) + SPOT | Baseline EBT 3단계 및 Mixed EBT 전환 로드맵 제공 |
| 고장/비정상 선정 | 항공기 세대(Gen 1~4)별 결함 등가성(Equivalency) 클러스터링 | JTA 기반 중요도·빈도·난이도(Criticality/Currency) 분석 | 기종별 EBT 평가·훈련 매트릭스 실무 사례 제공 |
| 핵심 지향 역량 | 9대 역량 + 놀람·예기치 못한 상황에서의 회복탄력성(Resilience) | 기술적 숙련 목표(TPO/SPO) + CRM 통합 평가 | 9대 역량 기반 전 세계 항공사 EBT 벤치마킹 지원 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9995` — Manual of Evidence-based Training, First Edition (2013), Part I
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Annex 6 Part I` — Operation of Aircraft (Chapter 9 Flight Crew Training)
- `IATA` — Evidence-Based Training Implementation Guide / `FAA AC 120-54A` (AQP)

> 안내: 본 글은 `ICAO Doc 9995 (Part I)`의 핵심 철학과 모듈 구조를 운항·훈련 실무 관점에서 이해하기 쉽게 재구성한 학습 요약본입니다. 공식 원문의 문구나 도표를 그대로 전재하지 않았으며, 실제 EBT 인가 프로그램 설계 시에는 반드시 공식 최신판 `ICAO Doc 9995`, `Doc 9868`, 그리고 관할 항공당국(국토교통부·EASA 등)의 세부 이행 규정을 확인하시기 바랍니다.
