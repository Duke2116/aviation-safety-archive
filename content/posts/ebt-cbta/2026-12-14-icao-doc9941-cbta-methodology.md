---
title: "ICAO Doc 9941: CBTA 훈련과정 개발 방법론(ADDIE 확장 모델) 실무 가이드"
date: 2026-12-14T06:45:00-05:00
weight: 21
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Doc 9941"
  - "CBTA"
  - "ADDIE"
  - "TNA"
  - "교수설계"
  - "훈련과정 개발"
summary: "ICAO Doc 9941(Training Development Guide: Competency-based Training Methodology)의 핵심인 ADDIE 기반 3대 단계·7개 절차, 직무분석(Job Analysis)과 훈련요구분석(TNA), 역량 기반 평가도구 설계 및 파일럿 검증 기반 개선 프로세스를 정리합니다."
doc_ref: "ICAO Doc 9941"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9941` — `Training Development Guide: Competency-based Training Methodology`(2011년 초판 발행)은 역량기반 훈련·평가(CBTA) 과정이 교관 개인의 경험적 직관에 의해 주먹구구식으로 만들어지지 않도록, 교수체제설계(Instructional Systems Design, ISD)와 `ADDIE` 모델을 항공 훈련 현장에 맞게 체계화한 공식 방법론 가이드입니다.

| 항목 | 핵심 내용 |
|---|---|
| 문서 목적 | 표준화되고 측정 가능한 역량기반 훈련과정(STP/ITP 및 항공사 맞춤형 과정)을 설계·제작·검증하기 위한 공학적 절차 제시 |
| 방법론 골격 | ADDIE(Analyse-Design-Develop-Implement-Evaluate) 원리를 3대 단계(Analysis · Design and Production · Evaluation)와 7개 순차 스텝으로 구조화 |
| 운항본부 활용 가치 | 신규 기종 도입, 특수공항 취항, SOP 대폭 개정, SMS 시정조치에 따른 신규 훈련과정 신설 시 훈련요구분석(TNA) 및 효과 검증 프레임워크 제공 |
| 산출물 통제 | 각 단계 끝마다 검증 보고서(Stage 1/2/3 Report)와 시험 평가(Developmental Testing & Validation)를 거쳐 과정 품질 보증 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `Doc 9941`은 "무엇을 가르칠지"를 먼저 정하지 않고, 수행 격차(Performance Gap) 분석과 직무분석(Job Analysis)을 통해 훈련이 진짜 해법인지부터 검증하는 ADDIE 확장 방법론입니다.
2. 전체 개발 공정은 Stage 1(분석: 예비연구·직무분석·대상자 분석), Stage 2(설계·제작: 커리큘럼 설계·모듈 설계·교재 제작 및 내부시험), Stage 3(평가: 파일럿 검증 및 개정)의 7단계로 흐릅니다.
3. 특히 운항 현업에서는 `FDAP`·`LOSA`·`IEP` 감사에서 도출된 운항 취약점을 훈련요구분석(TNA) 입력값으로 연결하고, 교육 직후 만족도가 아닌 현업 수행 개선 데이터로 과정을 검증하는 데 핵심 가치가 있습니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Doc 9868 (PANS-TRG)`이 조종사 핵심역량과 CBTA의 규범적 요건("무엇을 갖추어야 하는가")을 규정한다면, `Doc 9941`은 그 과정을 실제로 설계·개발하는 방법론("어떻게 체계적으로 과정을 만드는가")을 제공합니다. 원래 ICAO `TRAINAIR PLUS` 프로그램의 표준훈련패키지(STP) 개발 지침으로 출발했으나, 오늘날에는 항공사와 승인훈련기관(ATO)이 신규 EBT/CBTA 모듈, 특수운항 교육(ETOPS, PBN, RNP AR, 극지/산악 공항 자격 등)을 개발할 때도 그대로 적용됩니다.

```mermaid
flowchart TD
    DOC9868["ICAO Doc 9868 PANS-TRG (CBTA 역량 프레임워크 · ACM)"]
    DOC9941["ICAO Doc 9941 (CBTA 훈련과정 개발 방법론)"]
    OPS_NEED["운항본부 훈련 수요 (신기종 도입 · RNP AR · SMS 시정조치)"]
    S1["Stage 1: 분석 (예비연구 · 직무분석 · 대상자 분석)"]
    S2["Stage 2: 설계 및 제작 (커리큘럼 · 모듈 · 교재 · 시험운영)"]
    S3["Stage 3: 평가 및 검증 (파일럿 실시 · 데이터 분석 · 과정 개정)"]

    DOC9868 -->|"역량 및 OB 기준 제공"| DOC9941
    OPS_NEED -->|"훈련요구분석(TNA) 트리거"| S1
    DOC9941 --> S1 --> S2 --> S3
    S3 -.->|"효과성 미달 시 커리큘럼 재설계"| S1
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 ADDIE 모델과 Doc 9941의 3대 단계 · 7개 스텝 매핑

전통적인 `ADDIE`(분석-설계-개발-실행-평가) 5단계는 개념적으로 명확하지만, 항공 안전 훈련에서는 중간 검증 없이 최종 실행 단계로 넘어가면 비용과 안전 리스크가 큽니다. `Doc 9941`은 이를 품질 게이트(Stage Report)가 있는 3대 단계(3 Stages) · 7개 세부 스텝(7 Steps)으로 재편했습니다.

| Doc 9941 단계 | 세부 스텝 | ADDIE 대응 | 핵심 수행 활동 및 산출물 |
|---|---|---|---|
| Stage 1: Analysis (분석) | Step 1. Preliminary Study (예비 연구) | Analyse | 성과 격차 진단, 훈련 외 대안(SOP/장비/인력) 여부 판단, 자원·평가 계획 수립 |
| Stage 1: Analysis (분석) | Step 2. Job Analysis (직무 분석) | Analyse | 현업 직무·과업·하위과업 분해(DACUM 등), 표준 수행 기준 및 조건 도출 |
| Stage 1: Analysis (분석) | Step 3. Population Analysis (대상자 분석) | Analyse | 훈련 대상 조종사의 기존 경력, 기종 배경, 선수 지식, 학습 환경 특성 파악 |
| Stage 2: Design & Production (설계·제작) | Step 4. Curriculum Design (커리큘럼 설계) | Design | 직무 분석 결과를 역량·모듈 구조로 변환, 선수·후수 학습 순서 및 최종 목표(Terminal Objective) 확정 |
| Stage 2: Design & Production (설계·제작) | Step 5. Module Design (모듈 설계) | Design | 모듈별 세부 목표(Enabling Objective), 교수 전략(CBT/강의/FTD/FFS), 평가 도구·채점표 설계 |
| Stage 2: Design & Production (설계·제작) | Step 6. Production & Developmental Testing (제작 및 내부시험) | Develop | 교관 지침서(Instructor Guide), 훈련생 교재, 시뮬레이터 시나리오 작성 및 소수 대상 사전 검증 |
| Stage 3: Evaluation (평가·검증) | Step 7. Validation & Revision (파일럿 검증 및 개정) | Implement · Evaluate | 실제 대상자 파일럿 교육 실시, 시험·수행 데이터 수집, 목표 달성도 분석 후 최종 과정 확정·개정 |

### 3.2 훈련요구분석(TNA)과 "훈련으로 풀 문제인가?" 검증 (Step 1~3)

운항 현장에서 사고나 FOQA 초과치가 발생하면 흔히 "당장 조종사 재교육을 추가하자"는 결론으로 직행하기 쉽습니다. 그러나 `Doc 9941`의 `Stage 1`은 훈련이 만능 해법이 아님을 먼저 점검합니다.

1. 성능 격차(Performance Gap) 원인 분류:
   - 지식·기술 부족(Can't do): 조종사가 절차나 원리를 모르거나 숙련도가 부족한 경우 → 훈련(Training)이 적합한 해법입니다.
   - 시스템·절차·환경 결함(Won't do / System Barrier): FCOM 모순, 조종실 인체공학 오류, 무리한 스케줄·시간 압박 때문에 발생한 경우 → 훈련만 추가해도 현업 이탈이 재발하므로 `SOP` 개정, 장비 개선, 운항관리 조정이 선행되어야 합니다.
2. 직무 분석(Job Analysis):
   - 운항 교관·기장(SME)이 참여해 실제 조종실 과업(Task)과 위험요인(Threats)을 나열하고, 각 과업을 완수하는 데 필요한 지식·기술·태도(KSA)와 관찰가능행동(OB)을 매핑합니다.
3. 대상자 분석(Population Analysis):
   - 동일 기종 전환 훈련이라도 신입 부기장(Ab-initio/MPL 출신)과 타 기종 경력 기장의 진입 수준이 다르므로, 선수 역량 차이를 반영해 모듈 난이도와 시간을 차별화합니다.

### 3.3 역량 기반 모듈 및 평가 도구 설계 (Step 4~6)

```mermaid
flowchart LR
    TNA["직무과업 · KSA · OB 분석 결과"]
    OBJ["학습목표 수립 (Condition · Performance · Standard)"]
    MEDIA["전달 매체 선정 (e-Learning / IPT / FFS / Line)"]
    ASSESS["평가도구 우선 설계 (구술 · 지필 · 시뮬레이터 채점루브릭)"]
    DEV["교안 · 시나리오 · 교관가이드 제작 및 사전테스트"]

    TNA --> OBJ --> ASSESS --> MEDIA --> DEV
```

`Doc 9941`에서 특히 강조하는 설계 원칙은 "평가 도구를 교재보다 먼저 또는 동시에 설계하는 것(Criterion-Referenced Assessment)"입니다. 교안을 먼저 다 써놓고 나중에 시험 문제를 만들면, 실제 직무 역량과 무관한 암기식 지엽적 문제만 평가하게 됩니다. 반면 역량 기준 평가(Standard)를 먼저 확정하면 교안과 시뮬레이터 시나리오는 오직 그 역량을 도달시키기 위한 최적의 연습 경로로 군더더기 없이 설계됩니다.

### 3.4 파일럿 검증(Validation)과 과정 개선 루프 (Step 7)

Step 7의 `Validation Delivery`는 단순히 교육생에게 "오늘 강의가 유익했습니까(1~5점)"를 묻는 만족도 조사가 아닙니다.
- 사전·사후 역량 달성률: 파일럿 입과자 중 몇 %가 사전 설정한 최종 역량 기준(Mastery Level)에 도달했는가?
- 모듈별 병목 지점: 특정 모듈에서 다수 훈련생이 같은 OB 오류를 반복한다면, 훈련생 탓이 아니라 교안 설명 부족, 시뮬레이터 시나리오 과부하, 또는 평가 문항 모호성으로 진단하고 교재를 즉시 개정합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 운항 데이터에서 출발하는 CBTA 과정 설계 실무

`Doc 9941` 방법론을 항공사의 실제 운항안전·품질 데이터와 결합하면 "사건 발생 → 급조된 CBT 슬라이드 10장 배포"라는 비효율적 관행을 끊을 수 있습니다.

1. 입력 데이터 수집: `FDAP` 특정 공항 불안정 접근 증가, `ASAP` FMS 경로 입력 오류 보고, `LOSA` 강풍 측풍 착륙 시 PM 콜아웃 누락.
2. `Stage 1` 적용: 운항기술팀(SOP)과 훈련개발팀(ISD)이 합동으로 "SOP 자체가 모호한가(문서 수정), 아니면 교대 훈련에서 시연·실습이 빠졌는가(훈련 설계)"를 분리 진단합니다.
3. `Stage 2` 적용: 지식이 부족하면 CBT 마이크로러닝으로 배치하고, 고부하 상황판단과 조종 조작이 문제라면 FFS `SBT` 시나리오 모듈과 OB 채점표를 세트로 설계합니다.
4. `Stage 3` 적용: 첫 2개 기수 파일럿 운영 후 평가 점수와 디브리핑 피드백을 분석해 시나리오 난이도를 보정한 뒤 전 부대에 정규 편성합니다.

{{< callout type="insight" title="신규 기종 · 특수 노선 취항 시 Doc 9941 활용법" >}}
신기종 도입이나 RNP AR·고고도 공항 신규 취항 시, 제작사(OEM)가 제공하는 표준 교재를 그대로 번역해 쓰면 자사 운항환경(공항 지형, ATC 관행, 자사 SOP 철학)과 충돌하는 경우가 많습니다. 이때 `Doc 9941`의 Step 2(직무·격차 분석)와 Step 3(대상자 분석)만 2주간 철저히 수행해도, 불필요한 이론 시간을 줄이고 현업 위험에 직결된 맞춤형 차이점 훈련(Differences Training)을 설계할 수 있습니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP) · 훈련 품질관리 연계" >}}
운항 품질보증(`IEP`) 관점에서 훈련부서의 가장 흔한 부적합 사항은 "훈련과정이 언제, 어떤 데이터 근거로 개정되었는지 변경 이력(Change Traceability)이 없다"는 점입니다. `Doc 9941`의 Stage 1~3 보고서 체계를 사내 훈련과정 개발 표준 절차(SOP)로 채택하면, 신규 과정 개설부터 파일럿 검증·개정 근거까지 완벽한 품질 감사 추적성(Audit Trail)을 확보할 수 있습니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT 시나리오 개발팀(Courseware Developers)의 역량 표준" >}}
훌륭한 기장이나 우수 교관이라고 해서 자동으로 좋은 CBTA/EBT 시나리오를 설계할 수 있는 것은 아닙니다. 조종실 현장 전문성을 가진 운항 SME와 `Doc 9941` 교수설계(ISD) 방법론을 이해한 훈련설계자가 페어(Pair)로 협업할 때, 현실성(Operational Realism)과 측정 가능성(Assessability)을 모두 갖춘 고품질 EBT 모듈이 탄생합니다.
{{< /callout >}}

### 4.2 현업 도입 시 주의할 병목

{{< callout type="warning" title="Doc 9941 적용 시 현업 3대 실수" >}}
- 실수 1 — 분석(Stage 1) 생략 후 바로 슬라이드 제작: "시간이 없다"며 예비연구와 직무분석을 건너뛰면, 실제로는 불필요한 시스템 암기 내용만 잔뜩 들어가고 정작 현업에서 틀리는 위협 상황 연습이 빠집니다.
- 실수 2 — '수업 시간 채우기' 중심 설계: 규제당국 승인 시간을 맞추기 위해 역량 달성에 불필요한 강의를 끼워 넣으면 훈련 집중도가 급감합니다.
- 실수 3 — 파일럿 검증(Step 7) 없는 전사 배포: 한두 번 시범 운영하며 시간 초과 여부·평가자 채점 일관성을 검증하지 않고 전 조종사에게 배포하면, 운영 중 잦은 땜질 수정으로 훈련 품질 신뢰를 잃습니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9941` | ICAO `Doc 9868 (PANS-TRG)` | FAA `AC 120-54A (AQP)` |
|---|---|---|---|
| 핵심 역할 | CBTA 훈련과정 자체를 설계·개발·검증하는 교수설계 방법론 | CBTA의 규범적 절차와 조종사·교관 역량 프레임워크 정의 | 미국 항공사 맞춤형 훈련 프로그램(AQP) 인가·운영 5단계 절차 |
| 분석 기법 | Stage 1 (예비연구 + DACUM 직무분석 + 대상자 분석) | Part I CBTA Workflow + 적응형 역량모델(ACM) 설계 | Phase I·II (직무과업분석 JTA 및 숙련도 기준 수립) |
| 평가·검증 강조점 | Step 6 내부시험 + Step 7 파일럿 검증(Validation) 및 개정 | 평가 계획(Assessment Plan)과 교관/평가자 역량 기준 | Phase III·IV·V (소규모 시범 운영, 초기 인가, 지속적 데이터 검증) |
| 공통 원리 | 현장 직무 요구에서 역량·교육·평가 도구를 도출하고 실증 데이터로 과정을 지속 개선 | 동일한 ISD/ADDIE 철학 공유 | 동일한 직무 기반 역량·증거 피드백 루프 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9941` — Training Development Guide: Competency-based Training Methodology, First Edition (2011)
- `ICAO Doc 9868` — Procedures for Air Navigation Services — Training (PANS-TRG)
- `ICAO Doc 9995` — Manual of Evidence-based Training
- `FAA AC 120-54A` — Advanced Qualification Program (AQP)

> 안내: 본 글은 `ICAO Doc 9941`의 CBTA 교수체제설계(ISD/ADDIE) 방법론을 항공사 운항본부 및 훈련과정 개발 실무 관점에서 요약·재구성한 학습 자료입니다. 공식 원문의 저작물을 복제하지 않았으며, TRAINAIR PLUS 표준훈련패키지(STP) 인증 또는 규제당국 승인 과정 개발 시에는 반드시 공식 `ICAO Doc 9941` 최신 지침을 참조하시기 바랍니다.
