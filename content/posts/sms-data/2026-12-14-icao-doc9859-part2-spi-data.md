---
title: "ICAO Doc 9859 (SMM) 핵심 정리 ②: 안전성과지표(SPI/SPT) 설계와 안전데이터 분석"
date: 2026-12-14T04:15:00-05:00
weight: 11
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Doc 9859"
  - "SPI"
  - "SPT"
  - "Alert Level"
  - "SDCPS"
  - "안전성과관리"
summary: "ICAO Doc 9859(제4판) 제4~7장의 안전성과지표(Lagging vs. Leading SPI), 경보선(Alert Level) 및 목표치(SPT) 설정 원리, 그리고 안전데이터를 안전정보로 전환하는 SDCPS 분석 실무를 정리합니다."
doc_ref: "ICAO Doc 9859 (Part 2)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

`ICAO Doc 9859 (Safety Management Manual, SMM)` 제4판의 제2테마(제4장~제7장: Developing Safety Intelligence)는 "측정하지 않으면 관리할 수 없다"는 데이터 기반 안전관리의 실무 설계도입니다. 제4장(Safety Performance Management)은 안전목표와 이를 추적할 안전성과지표(Safety Performance Indicator, SPI) 및 안전성과목표(Safety Performance Target, SPT) 설계 방법을 다루며, 제5~7장은 안전데이터 수집·처리시스템(SDCPS)을 통해 원자료(Safety Data)를 의사결정용 안전정보(Safety Information)로 가공·분석·보호하는 과정을 체계화합니다.

| 핵심 개념 | Doc 9859(제4판) 위치 | 운항본부 실무 역할 및 핵심 의미 |
|---|---|---|
| 안전성과지표 (SPI) | Chapter 4 | 운항 안전 상태를 정량 추적하는 매개변수 (후행지표 Lagging + 선행지표 Leading 균형 설계) |
| 경보선 (Alert Level) | Chapter 4 | 과거 평균과 표준편차(SD) 등 통계적 변동성을 기준으로 "비정상 이탈(Out-of-Control)"을 알리는 조기 경보 임계치 |
| 안전성과목표 (SPT) | Chapter 4 | 일정 기간(예: 연간/분기) 내에 달성하고자 하는 계획된 개선 목표 수치 및 관리 활동 |
| SDCPS · 안전분석 · 보호 | Chapter 5 · 6 · 7 | 표준 분류체계(Taxonomy) 기반 이종 데이터 통합, 추세·상관분석 및 오남용 방지 보호 원칙 적용 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `Doc 9859` 제4장은 사고·준사고만 세는 후행지표(Lagging SPI)의 한계를 극복하기 위해, 전조 사건·프로세스·예방 활동(FOQA 경미 초과치, 보고율, 훈련·감사 이행률)을 측정하는 선행지표(Leading SPI)의 결합을 강조합니다.
2. 통계적 경보선(Alert Level, 예: 평균 + 1SD / 2SD / 3SD 기반)은 "우연한 계절적 변동"과 "즉각 조사·개입이 필요한 시스템적 이상 추세"를 객관적으로 구분해 주는 실무 장치입니다.
3. 제5~7장은 단순한 수치 나열이 아니라, 원시 안전데이터(Safety Data)를 표준 분류체계로 정제하고 맥락을 결합해 경영진과 운항본부가 행동을 결정할 수 있는 안전정보(Safety Information)로 전환하는 파이프라인을 제시합니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Annex 19`가 국가(SSP)와 항공사(SMS)에 "안전성과 모니터링과 SDCPS 구축"을 의무로 부과했다면, `Doc 9859` 제4~7장은 그 의무를 데이터 엔지니어링과 통계적 성과관리 언어로 구현하는 상세 매뉴얼입니다. 또한 이 장들의 데이터 가공·분석 원리는 이후 심층 다루는 `Doc 10159(Safety Intelligence Manual)`와 `Doc 10000(FDAP)`의 기반이 됩니다.

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 (Ch.3 SSP · Ch.4 SMS · Ch.5 SDCPS)"]
    CH4["Doc 9859 Ch.4: 안전성과관리 (SPI · SPT · Alert Level)"]
    CH5["Doc 9859 Ch.5: 안전데이터 수집 · 처리 (SDCPS · Taxonomy)"]
    CH6["Doc 9859 Ch.6: 안전분석 (추세 · 교차분석 · 안전정보 공유)"]
    CH7["Doc 9859 Ch.7: 안전데이터 · 정보 보호 (신뢰 거버넌스)"]

    OPS["운항본부 의사결정 (SRM 위험재평가 · SOP 개정 · EBT 훈련 반영)"]

    ANNEX19 --> CH4
    ANNEX19 --> CH5
    CH5 -->|"정제된 표준 데이터"| CH6
    CH7 -->|"비식별 · 비징벌 보호 경계"| CH5
    CH7 -->|"안전목적 외 공개 차단"| CH6
    CH6 -->|"분석된 안전정보"| CH4
    CH4 -->|"경보선 초과 · 목표 달성도 판정"| OPS
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 후행지표(Lagging)와 선행지표(Leading) SPI의 운항 포트폴리오

운항안전 현장에서 가장 주의해야 할 점은 지표 구성의 편중입니다. 사고율이 매우 낮은 현대 상업운항에서 사고 건수(High-consequence Lagging)만 보면 그래프가 대부분 0에 머물러 아무런 위험 신호를 주지 못합니다. 따라서 `Doc 9859`는 계층적 지표 조합을 권고합니다.

| 지표 유형 | 세부 성격 | 운항 부문 대표 SPI 예시 (1,000 비행 또는 1,000 착륙당 비율 등 정규화) |
|---|---|---|
| 고결과 후행지표 (High-consequence Lagging) | 이미 발생한 중대 손실·사건 측정 | 활주로 이탈·접촉(Tail Strike) 건수, 중착륙(Hard Landing) 정비 확인 건수, TCAS RA 실제 근접 사건 |
| 저결과·전조 후행지표 (Low-consequence / Precursor) | 사고로 이어질 뻔한 비정상 상태·장벽 작동 측정 | 1,000ft/500ft IMC·VMC 불안정 접근 발생률, 비정상 속도·플랩 초과(FOQA Level 2/3), GPWS/EGPWS 경보 발생률 |
| 선행지표 (Leading SPI) | 사고 이전의 예방 활동·시스템 건전성·역량 측정 | 자발적 안전보고(ASR/ASAP) 적시 제출률, CAPA 기한 내 완료율, SOP 감사 적합률, EBT 취약 역량 보완 이수율 |

### 3.2 Alert Level(경보선)과 SPT(안전성과목표) 설정의 통계적 논리

`Doc 9859` 제4장에서 제시하는 핵심 실무 기법 중 하나는 지표의 정상 변동 범위(Baseline)를 파악해 경보선(Alert Level)을 설정하고, 별도로 개선 목표치(SPT)를 관리하는 것입니다.

- 기준선(Baseline) 산정: 보통 직전 12~24개월 등 충분한 과거 운항 기간의 월별/분기별 지표 평균(Mean)과 표준편차(Standard Deviation, SD)를 계산합니다. 이때 절대 건수가 아닌 비행 횟수(Sector)·비행시간(Flight Hour)당 발생률로 정규화해야 성수기·비수기 증편에 따른 착시를 막을 수 있습니다.
- 경보선(Alert Level) 설정 원리: 통계적 공정관리(SPC) 원리를 응용해 평균 + 1SD / 2SD / 3SD 등의 기준선을 두어, 단기 급등(예: 단일 기간 평균+3SD 초과)이나 연속 상승 추세(예: 연속 3개 기간 평균+1SD 이상 지속) 발생 시 자동으로 원인 조사 트리거가 작동하게 합니다.
- 목표치(SPT) vs. 경보선(Alert Level): 경보선은 "지금 시스템이 평소보다 나빠지고 있는가(현상 유지 및 이상 탐지)"를 감시하는 방어선이고, SPT는 "전년 대비 불안정 접근 비율을 15% 감축한다"처럼 특정 기한까지 도달하려는 지향점입니다.

### 3.3 Safety Data → Safety Information → Action 변환 파이프라인 (Ch.5~7)

1. 수집 및 표준화(Ch.5 SDCPS): FDAP 수치, 조종사 보고서, LOSA 관찰지, 내부감사 지적사항을 공통 분류체계(예: ICAO ADREP/CICTT 기반 이벤트·위험요인 코드)로 태깅합니다.
2. 분석(Ch.6 Safety Analysis): 단일 지표 추세(Trend Analysis)뿐 아니라 교차분석(Cross-tabulation: 예 — 특정 공항 × 특정 활주로 × 야간 × 특정 기종 조합에서의 불안정 접근 집중도)과 상관분석을 통해 근본원인을 도출합니다.
3. 보호(Ch.7 Protection): 제5~6장 분석이 지속되려면 조종사와 보고자가 안심하고 데이터를 제공해야 하므로, Annex 19 Appendix 3 원칙에 따라 비식별 처리 및 접근 권한 통제를 적용합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 데이터에서 운항 의사결정까지의 End-to-End 파이프라인

운항안전 데이터 파이프라인이 단순 보고서 작성으로 끝나지 않으려면, 지표가 경보선을 건드렸을 때 어떤 부서가 무엇을 실행하는지 의사결정 경로가 사전에 연결되어 있어야 합니다.

```mermaid
flowchart LR
    RAW["원시 운항 데이터 (FDAP · ASR · 감사 · 훈련기록)"]
    TAX["표준 분류체계 정제 및 정규화 (1,000 비행당 비율)"]
    SPC["SPI 대시보드 (Baseline · Alert Level · SPT 비교)"]
    TRI{"경보선 이탈 또는 부정적 추세?"}
    NORM_OP["정기 모니터링 유지 및 선행지표 관리"]
    INV["심층 교차분석 (공항 · 기종 · 시간대 · 맥락 결합)"]
    ACT["SRM 재평가 · 운항 QA CAPA · EBT 훈련 주제 반영"]

    RAW --> TAX --> SPC --> TRI
    TRI -->|"정상 변동 범위 내"| NORM_OP
    TRI -->|"경보선 초과 · 연속 상승"| INV --> ACT
```

### 4.2 지표 설계 및 운용 시 운항·품질·훈련 연계 포인트

{{< callout type="insight" title="좋은 운항 SPI를 판별하는 3가지 기준" >}}
1. 행동 유발성(Actionable): 수치가 악화되었을 때 운항본부나 훈련팀이 구체적으로 바꿀 수 있는 대상(예: 특정 접근절차 브리핑, 플랩 전개 고도 SOP)과 연결되어야 합니다.
2. 분모의 적정성(Exposure Normalization): 전체 비행 편수당 "불안정 접근" 비율보다 "실제 해당 공항에 착륙한 편수당" 또는 "특정 접근방식(Non-Precision/Visual) 수행당" 비율을 써야 진짜 리스크 밀도가 보입니다.
3. 지표 수의 절제: 수백 개의 지표를 나열하면 아무것도 보지 못하는 것과 같습니다. 경영진(SRB) 리뷰용 핵심 전략 SPI(10~15개 내외)와 실무팀 추적용 세부 지표를 계층화해야 합니다.
{{< /callout >}}

{{< callout type="qms" title="운항 품질경영(QA · IEP) 지표와의 결합" >}}
운항 QA의 적합성 지표(예: SOP 준수율, EFB/운항문서 최신화율, 시정조치 CAPA 기한 내 종결률)는 SMS 관점에서 매우 우수한 선행지표(Leading SPI)입니다. 예를 들어 특정 기종에서 "안정화 접근 콜아웃 누락(QA/LOSA 지표)"이 먼저 상승하면, 수개월 뒤 실제 "불안정 접근 고도 이탈(FDAP 지표)"과 "중착륙(후행 지표)"이 뒤따라 올라가는 선행 신호를 잡을 수 있습니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT / CBTA 훈련 성과지표와의 연결" >}}
훈련 부서의 EBT/CBTA 평가 데이터(예: 핵심역량별 평균 점수 분포, 특정 역량 하위 등급 비율, 교관 간 평가 일치도 IRR)를 선행 SPI 포트폴리오에 편입할 수 있습니다. 특정 기종 집단에서 Workload Management 또는 Flight Path Management - Automation 역량 점수가 유의미하게 하락한다면, 실제 운항 FDAP 초과치가 폭증하기 전에 다음 주기 EBT 시나리오에 해당 요소를 선제 투입할 근거가 됩니다.
{{< /callout >}}

{{< callout type="warning" title="굿하트의 법칙(Goodhart's Law)과 지표 왜곡 경계" >}}
- 목표 수치의 징벌적 악용 금지: "이번 분기 보고 건수 20% 감축"이나 "FDAP 초과치 0건 달성" 같은 목표(SPT)를 잘못 설정하고 인사 평가와 연동하면, 현장에서는 위험이 사라지는 것이 아니라 보고가 숨겨지고 비정상적인 복행 회피(무리한 착륙 강행)가 발생할 수 있습니다.
- 복행(Go-around) 지표 해석 주의: 복행률은 낮을수록 좋은 지표가 아닙니다. 불안정 접근을 감지하고 안전하게 복행한 비율(Go-around Compliance Rate)은 오히려 안전한 의사결정과 회복탄력성을 보여주는 긍정적 선행지표로 관리해야 합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Doc 9859` (제4판 Ch.4~7) | FAA `14 CFR Part 5` & `AC 120-92D` | IATA `IOSA` · `Safety Intelligence` |
|---|---|---|---|
| 성과지표 방법론 | SPI(Lagging/Leading), SPT, 통계적 Alert Level 설계 방법론을 체계적·수리적으로 제시 | `§ 5.71`·`§ 5.73`에서 성과 모니터링·평가 프로세스를 법제화하되, 구체적 지표·경보선 산식은 사업자 자율 설계 | IOSA `ORG` 감사 시 SPI 모니터링과 SMS 성과검토 실효성 검증, IATA GADM으로 글로벌 비교 지표 제공 |
| 데이터 파이프라인 | Ch.5 SDCPS 수집·분류체계 → Ch.6 안전분석 → 안전정보 변환 강조 | `AC 120-82(FOQA)`, `AC 120-66C(ASAP)`, `AC 120-90(LOSA)` 등 개별 프로그램이 데이터 공급 및 `ASIAS`에서 국가 융합 | `FDX`(비행자료 교환) 및 `IDX`(사건자료 교환)를 통해 다국적 회원사 간 표준화된 안전지표 벤치마킹 |
| 데이터 보호 원칙 | Ch.7에서 안전데이터·출처 보호의 실무 거버넌스 및 예외 기준 해설 | `14 CFR § 13.401`, `Part 193`으로 법적 비공개·집행면제 명시 | 비징벌 보고 문화 및 FDAP 데이터 보호 합의 준수 여부 감사 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 9859` — Safety Management Manual (SMM), Fourth Edition (Chapters 4–7)
- `ICAO Annex 19` — Safety Management, Second Edition (Chapter 5 & Appendix 3)
- `ICAO Doc 10159` — Manual on Safety Intelligence (Doc 9859 Ch.5–6의 심화 발전 매뉴얼)
- `FAA 14 CFR Part 5` (Subpart D §§ 5.71–5.75) & `FAA AC 120-92D`

> 안내: 본 글은 ICAO Doc 9859의 저작권을 준수하여 원문 도표나 문장을 복제하지 않고, 운항안전 지표(SPI/SPT) 설계 및 데이터 분석 실무 관점에서 핵심 원리를 재구성한 학습 요약본입니다. 실제 경보선 산식 및 목표 설정은 각 항공사의 운항 규모와 규제당국 기준에 맞게 검증하여 적용하시기 바랍니다.
