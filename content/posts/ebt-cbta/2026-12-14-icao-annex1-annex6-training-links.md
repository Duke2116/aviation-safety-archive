---
title: "ICAO Annex 1 & Annex 6 Part I: CBTA·EBT·FDAP의 국제표준(SARPs) 법적 근거 총정리"
date: 2026-12-14T07:15:00-05:00
weight: 23
draft: false
categories:
  - "ebt-cbta"
tags:
  - "ICAO"
  - "Annex 1"
  - "Annex 6 Part I"
  - "SARPs"
  - "EBT"
  - "FDAP"
  - "MPL"
summary: "ICAO Doc 9868·9995·10000·10011 등 매뉴얼과 절차서의 최상위 국제표준(SARPs) 법적 근거가 되는 ICAO Annex 1(자격증명: MPL·CBTA)과 Annex 6 Part I(운항: Chapter 3 FDAP 의무화 및 Chapter 9 운항승무원 훈련·EBT 대안 승인) 구조를 총정리합니다."
doc_ref: "ICAO Annex 1 & Annex 6 Part I"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

앞선 글들에서 살펴본 `Doc 9868 (CBTA)`, `Doc 9995 (EBT)`, `Doc 10011 (UPRT)`, `Doc 10000 (FDAP)`은 그 자체로 독립된 규칙이 아니라, 최상위 국제민간항공조약 부속서인 `ICAO Annex 1 (항공종사자 자격증명)`과 `ICAO Annex 6 Part I (국제 상업항공운송)`의 표준 및 권고사항(SARPs)으로부터 법적 정당성과 이행 의무를 위임받습니다.

| 항목 | ICAO Annex 1 (Personnel Licensing) | ICAO Annex 6 Part I (Operation of Aircraft) |
|---|---|---|
| 규율 대상 | 개인 자격(조종사 면허·한정, ATO 승인, 교관·평가자 기준) | 상업 항공운송 운항사(AOC 보유자)의 운항통제·안전관리·훈련 프로그램 |
| CBTA · EBT 핵심 근거 | 제2장 `2.5` 다중승무원조종사면허(`MPL`) 및 `Appendix 3` 역량단위(Competency Units) 기반 CBTA 기준 | 제9장 `9.3` 운항승무원 훈련 프로그램(UPRT 포함) 및 `9.4.4` 기량심사 — EBT 대안 적합성 입증 근거 |
| 데이터 · SMS 핵심 근거 | PANS-TRG(`Doc 9868`) 연계 훈련 평가 기록 및 역량 검증 | 제3장 `3.3`(예: `3.3.2` 등) 비행자료분석프로그램(`FDAP`) 의무화(최대이륙중량 27,000 kg 초과 등) 및 Annex 19 SMS 연계 |
| 국가 이행 메커니즘 | 각 체약국 항공당국(국토부·FAA·EASA 등)이 국내 항공법규로 전환해 개인·ATO 인가 | 운항증명(AOC) 감독을 통해 항공사의 정기훈련·EBT·FDAP 운영 승인 및 감사 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `ICAO Annex 1`은 다중승무원조종사면허(MPL)와 승인훈련기관(ATO) 체계를 통해 개인 조종사 자격 취득 단계부터 전통적 비행시간 중심이 아닌 역량기반(CBTA) 표준을 국제법적 틀(SARPs)로 제도화했습니다.
2. `ICAO Annex 6 Part I`은 항공사(AOC)가 운항승무원 훈련 프로그램(Chapter 9, `9.3`)과 정기 기량심사(`9.4.4`)를 유지하도록 의무화하며, 이를 EBT(`Doc 9995`) 방식으로 대체·최적화할 수 있는 국제 표준 근거를 제공합니다.
3. 동시에 `Annex 6 Part I` Chapter 3(`3.3`)은 일정 중량 초과 항공기(전통적으로 27,000 kg 초과)에 `FDAP` 운영을 의무화하고 있어, 운항 데이터 수집(Chapter 3)과 데이터 기반 훈련(Chapter 9)이 하나의 조약 체계 안에서 폐루프로 연결되도록 설계되어 있습니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

시카고 협약(Chicago Convention) 부속서(Annex)의 `SARPs`(Standards and Recommended Practices)는 체약국이 자국 법규로 반드시 이행(Standard)하거나 이행을 권고(Recommended Practice)하는 최상위 기술 표준입니다. `Annex 1`과 `Annex 6 Part I`이 "무엇을 의무화하는가(What)"를 정하면, `PANS-TRG (Doc 9868)`가 "공통 실행 절차(How in general)"를, `Doc 9995`·`Doc 10000`·`Doc 10011`이 "세부 이행 가이던스(Guidance)"를 제공합니다.

```mermaid
flowchart TD
    CONV["시카고 협약 (Chicago Convention)"]
    ANN1["ICAO Annex 1 (자격증명 · Chapter 2 · Appendix 3 MPL/CBTA)"]
    ANN6["ICAO Annex 6 Part I (상업운항 · Ch.3 FDAP · Ch.9 훈련/심사)"]
    ANN19["ICAO Annex 19 (안전관리 · SMS/SDCPS 통합)"]
    DOC9868["ICAO Doc 9868 PANS-TRG (CBTA 통합 절차서)"]
    GUIDES["세부 매뉴얼: Doc 9995 (EBT) · Doc 10011 (UPRT) · Doc 10000 (FDAP)"]
    STATE["체약국 국내법규 및 AOC / ATO 인가 (국토부 · EASA · FAA)"]

    CONV --> ANN1
    CONV --> ANN6
    CONV --> ANN19
    ANN1 --> DOC9868
    ANN6 --> DOC9868
    ANN6 --> GUIDES
    ANN19 --> GUIDES
    DOC9868 --> GUIDES
    GUIDES --> STATE
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 ICAO Annex 1: 자격증명 체계의 CBTA 전환 근거

`Annex 1 (Personnel Licensing)`은 전통적으로 PPL-CPL-ATPL로 이어지는 누적 비행시간(Flight Hours) 기반 면허 체계를 유지해 왔으나, 현대 다중승무원 여객기 운항 환경에 부합하는 역량 중심 자격 경로를 열기 위해 중요한 전환을 단행했습니다.

| Annex 1 핵심 조항 · 부록 | 주요 내용 | 운항본부 · 훈련 관점 의미 |
|---|---|---|
| 제1장 정의 및 일반규정 | 역량(Competency), 위협·오류관리(TEM), 승인훈련기관(ATO) 정의 | 모든 면허·한정 단계에 TEM 및 시스템적 훈련 품질관리 개념 도입 |
| 제2장 `2.5` 다중승무원조종사면허 (MPL) | 부기장(Co-pilot)으로 다중승무원 터빈 여객기를 운항하기 위한 역량기반 면허 규정 | 단순 단독 비행시간 축적 대신 초기 단계부터 FSTD와 멀티크루 CRM/TEM 중심 교육 허용 |
| `Appendix 3` (MPL 발급 요건) | Core · Basic · Intermediate · Advanced 4단계 훈련 구조와 필수 역량단위(Competency Units) 명시 | 조종사가 PF/PM 역할을 모두 수행하며 `Doc 9868`의 역량 기준을 입증하도록 요구 |
| `Appendix 2` (ATO 승인 요건) | 훈련기관의 품질보증시스템(QMS) 및 안전관리(SMS) 요건 | 부속 훈련기관이나 사내 훈련센터의 교육 품질을 문서·데이터 기반으로 감사할 법적 근거 |

### 3.2 ICAO Annex 6 Part I: Chapter 3 (FDAP)과 Chapter 9 (훈련·EBT)의 결합

항공사 운항본부 관점에서 `Annex 6 Part I`은 두 개의 핵심 장(Chapter 3과 Chapter 9)이 만나 데이터 기반 안전·훈련 루프를 형성하는 법적 기반입니다.

| Annex 6 Part I 조항 | 핵심 의무 사항 | EBT · CBTA 및 데이터 연계 메커니즘 |
|---|---|---|
| 제3장 `3.3` 비행자료분석프로그램 (FDAP) | 최대이륙중량(MTOM) `27,000 kg` 초과 항공기 운항사는 SMS의 일부로 비징벌적 `FDAP` 수립·유지 의무 (일부 최신 기준은 20,000 kg 초과 신규 제작기 등으로 확대 권고/적용) | 항공사에 축적되는 정량 운항데이터(초과치·추세)가 EBT 시나리오와 훈련 우선순위 선정의 객관적 증거(Evidence)로 직결 |
| 제9장 `9.3` (`9.3.1` 등) 운항승무원 훈련 프로그램 | 운항당국 승인을 받은 지상·비행 훈련 프로그램 수립·유지 의무 (초기·전환·정기, CRM, 비정상·비상절차, 인적수행, UPRT 포함) | `Doc 9995 (EBT)` 및 `Doc 10011 (UPRT)`이 요구하는 시나리오 기반·역량 기반 훈련을 항공사 정기훈련에 공식 편입하는 근거 |
| 제9장 `9.4.4` 기량심사 (Pilot Proficiency Checks) | 조종사가 직무를 안전하게 수행할 기량이 있음을 입증하기 위한 주기적 기량심사 의무 (일반적으로 12개월 내 2회 등) | 전통적 Check 중심 심사를 EBT 평가(`EVAL`) 중심 체계로 대체 인가받을 때 충족해야 하는 최상위 법적 기준 |

> [!NOTE]
> `Annex 6 Part I`의 안전관리 조항 중 많은 일반 SMS 요건은 `Annex 19 (Safety Management)` 제정과 함께 Annex 19로 이관되었지만, 항공사 운항 특화 안전 프로그램인 `FDAP` 유지 의무와 운항승무원 훈련(`9.3`)·기량심사(`9.4.4`) 의무는 여전히 `Annex 6 Part I`에 남아 운항증명(AOC) 감독의 핵심 축을 이룹니다.

### 3.3 SARPs에서 항공사 EBT 인가까지의 규제 전환 구조

국제표준(SARPs)이 있다고 해서 항공사가 임의로 EBT나 CBTA를 바로 적용할 수 있는 것은 아닙니다. 체약국 항공당국(State of the Operator)이 자국 규정에 대안적 적합성 입증 수단(Alternative Means of Compliance)을 열어두어야 하며, 항공사는 다음 4가지 입증 요소를 갖추어 인가를 받습니다.

```mermaid
flowchart LR
    SARP["ICAO Annex 1 · Annex 6 Part I (SARPs)"]
    NAT["체약국 항공법규 (EASA Part-ORO / FAA AQP / 국토부 운항기술기준)"]
    AOC_PKG["항공사 EBT/CBTA 인가 패키지: ACM(9868) + 모듈(9995) + IRR + FDAP 연계"]
    APPROVAL["당국 승인 (OpSpecs / 훈련교범 인가) 및 지속 감독(Oversight)"]

    SARP --> NAT --> AOC_PKG --> APPROVAL
```

1. 적응형 역량모델(ACM) 및 채점 체계 문서화(`Doc 9868` 기준).
2. 3단계 EBT 모듈 및 기종 세대별 훈련 매트릭스(`Doc 9995` 기준).
3. 교관 자격 기준 및 교관 간 신뢰도(IRR) 칼리브레이션 절차.
4. `FDAP`(`Annex 6 Ch.3`) 및 안전보고 데이터가 차기 EBT 훈련 토픽으로 환류되는 안전·훈련 피드백 프로세스.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 법적 근거가 실무에 던지는 핵심 메시지: "Chapter 3과 Chapter 9을 떼어놓지 말라"

많은 항공사에서 `Annex 6 Chapter 3 (FDAP/SMS)`은 안전보안실이 관리하고, `Annex 6 Chapter 9 (조종사 훈련·심사)`은 운항훈련팀이 별도로 관리합니다. 그러나 ICAO 규정 체계는 처음부터 Chapter 3의 데이터와 Chapter 9의 훈련이 서로를 먹여 살리도록 설계되어 있습니다.

1. FDAP의 비징벌적 보호 원칙(`Annex 6` & `Annex 19 Appendix 3`): 비행자료가 개인 징계에 쓰이지 않도록 보호해야만 데이터 신뢰성과 조종사 수용도가 유지됩니다.
2. EBT의 비징벌적 진단 원칙(`Doc 9995`): `EVAL`이나 훈련 데이터 역시 조종사 개인을 처벌하기 위한 자료가 아니라, 부대 전체의 취약 역량(예: 특정 공항 접근 시 `WLM` 하락)을 조기에 발견해 훈련으로 해결하는 예방 자산이어야 합니다.
3. 통합 활용: 안전팀의 FDAP 월간 트렌드 회의에 훈련팀 EBT 설계 담당자가 필수 위원으로 참여하고, 훈련팀의 분기별 EBT 역량 리포트가 안전팀의 `SA(안전보증)` 대시보드에 정식 지표로 올라가는 구조가 바로 Annex 6가 의도한 완성형 모델입니다.

{{< callout type="insight" title="규제 감사 대응 시 가장 강력한 논리 구조" >}}
체약국 항공당국이나 `IATA IOSA` 감사에서 "왜 기존 기동 반복 심사 대신 EBT를 도입했는가" 또는 "왜 특정 시나리오를 훈련 매트릭스에 넣었는가"라는 질문을 받았을 때, `Annex 6 Ch.9 (9.3/9.4.4)` 근거와 함께 `Annex 6 Ch.3 (FDAP)` 초과치 추세 및 `EBT` 역량 데이터를 연결해 제시하면 가장 완벽한 데이터 기반 적합성 입증이 됩니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(IEP)의 규정 적합성 · 유효성 이중 점검" >}}
운항 QA 부서는 `Annex 6 Part I` 요건을 기준으로 두 층위를 동시에 점검해야 합니다.
- 적합성(Compliance): 모든 운항승무원이 법정 기한 내에 `9.3` 필수 과목(UPRT, CRM, 비상탈출 등)과 `9.4.4` 기량평가를 누락 없이 이수했는가?
- 유효성(Effectiveness): 그 훈련이 `3.3` FDAP에서 나타나는 실제 노선 위험(예: 불안정 접근, 활주로 이탈 위험, 고도 이탈)을 실제로 감소시키고 있는가?
{{< /callout >}}

{{< callout type="ebt" title="초기 자격(Annex 1)과 정기훈련(Annex 6)의 역량 사다리 연결" >}}
최근 `MPL` 또는 `CBTA` 기반으로 교육받은 신입 부기장들은 이미 `Annex 1` 단계에서 9대 역량과 관찰가능행동(OB) 언어에 익숙한 상태로 항공사에 입사합니다. 항공사가 기종전환과 정기훈련(`Annex 6 Ch.9`)에서도 동일한 `Doc 9868` 역량 프레임워크를 유지하면, 신입 조종사의 온보딩 적응 속도와 디브리핑 수용성이 비약적으로 향상됩니다.
{{< /callout >}}

### 4.2 국제표준 이행 시 현업에서 자주 부딪히는 병목

{{< callout type="warning" title="Annex 1 · Annex 6 기반 EBT/CBTA 전환 시 3대 병목" >}}
- 병목 1 — 국내법(운항기술기준)과 ICAO SARPs 간의 시차: ICAO가 EBT와 CBTA를 표준으로 열어도, 개별 국가의 법령·고시가 아직 전통적 시간/항목 체크 위주로 남아 있으면 항공사가 당국과 별도 면제(Exemption) 또는 시범사업 협의를 거쳐야 하는 행정 부담이 큽니다.
- 병목 2 — 다국적 리스·공동운항·자회사 간 기준 차이: EBT 승인을 받은 항공사와 전통적 심사를 유지하는 국가/기관 간 자격 상호인정(Cross-border Validation) 시 기량심사 기록 표기 방식을 사전에 조율해야 합니다.
- 병목 3 — FDAP와 훈련 부서 간 데이터 벽: `Annex 6 Ch.3`의 비식별화 원칙을 "훈련부서에는 아무 통계도 줄 수 없다"로 과잉 해석하면, 정작 `Ch.9` EBT 시나리오가 자사 운항 데이터를 반영하지 못하는 반쪽짜리 EBT가 됩니다. 개인 식별자만 제거한 집계·추세 데이터 공유 협약(MOU)이 해법입니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Annex 1` & `Annex 6 Part I` | FAA `14 CFR Part 61 / Part 121 (Subpart N·O·Y)` | IATA `IOSA ISM (FLT)` |
|---|---|---|---|
| 법적 지위 | 국제민간항공 표준 및 권고사항(SARPs) | 미국 연방 법규(직접적 법적 구속력) | 글로벌 항공사 민간 안전·품질 감사 표준(ISARPs) |
| 초기 역량기반 자격 | `Annex 1` 2.5 및 Appendix 3 (`MPL` / CBTA) | Part 61/141 중심 (시간·기동 기준 중심, 일부 커리큘럼 기반 예외 운영) | 회원사·수감기관의 훈련기관 및 초기 자격 검증 기준 반영 |
| 항공사 정기훈련 · EBT | `Annex 6 Part I` 9.3 · 9.4.4 (EBT 대안 승인 근거) | `14 CFR Part 121 Subpart Y` (`AC 120-54A` AQP 근거) 또는 전통적 Subpart N/O | `FLT 2`에서 전통적 훈련과 EBT/AQP 프로그램 모두 감사 기준 명시 |
| 비행자료분석(FDAP/FOQA) | `Annex 6 Part I` Chapter 3 (`3.3`, >27,000 kg 의무) | `14 CFR Part 13` / `AC 120-82` (FOQA 자발적 프로그램 및 데이터 보호) | `FLT 3` / `ORG`에서 비징벌적 `FDAP` 운영 및 SMS 연계 필수 요구 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Annex 1` — Personnel Licensing (Chapter 2, `2.5` Multi-crew Pilot Licence, Appendix 2 & Appendix 3)
- `ICAO Annex 6 Part I` — Operation of Aircraft — International Commercial Air Transport — Aeroplanes (Chapter 3 Safety Management / FDAP, Chapter 9 Aeroplane Flight Crew)
- `ICAO Doc 9868` — PANS-TRG / `ICAO Doc 9995` — Manual of Evidence-based Training / `ICAO Doc 10011` — UPRT / `ICAO Doc 10000` — FDAP
- `ICAO Annex 19` — Safety Management / `IATA IOSA` Standards Manual (ISM — FLT)

> 안내: 본 글은 `ICAO Annex 1`과 `Annex 6 Part I`의 주요 표준(SARPs) 구조를 운항·훈련·데이터 연계 관점에서 요약한 학습 해설본입니다. 각 체약국(대한민국 국토교통부 운항기술기준, EASA, FAA 등)은 ICAO SARPs를 자국 실정에 맞게 변형 또는 차등(Difference) 통보하여 시행할 수 있으므로, 실제 인가 및 법규 준수 판단 시에는 반드시 최신 공식 ICAO 부속서 원문과 관할 항공당국 법령을 직접 확인하시기 바랍니다.
