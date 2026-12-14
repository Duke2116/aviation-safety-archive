---
title: "FOQA/FDAP + ASAP + LOSA 이종 운항 데이터 융합 파이프라인 설계"
date: 2026-12-14T07:45:00-05:00
weight: 25
draft: false
categories:
  - "integration"
tags:
  - "FOQA"
  - "FDAP"
  - "ASAP"
  - "LOSA"
  - "Safety Intelligence"
  - "SDCPS"
  - "데이터 융합"
summary: "정량 비행자료(FOQA/FDAP)와 맥락·행동 데이터(ASAP·LOSA)를 공통 이벤트 분류체계(Taxonomy)로 결합하면서 비식별·신뢰 거버넌스(SDCPS·Gatekeeper·ERC)를 유지하는 운항 데이터 융합 파이프라인 아키텍처를 정리합니다."
doc_ref: "FOQA/FDAP + ASAP + LOSA + Safety Intelligence"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

항공사 운항본부에는 매일 막대한 양의 비행자료(FOQA/FDAP), 자발적 안전보고서(ASAP/VSR), 정상운항 안전감사 관찰기록(LOSA), 운항통제·기상·정비 지연 데이터가 쌓이지만, 많은 조직이 이를 서로 다른 데이터베이스와 서로 다른 분류 코드로 보관합니다. `FOQA`는 항공기가 무엇을 했는지(What)를 정밀하게 보여주지만 왜 조종사가 그렇게 조작했는지(Why)를 말해주지 못하고, 반대로 `ASAP`와 `LOSA`는 맥락(Context)과 위협·오류 관리(TEM)를 설명하지만 전체 운항 모수 대비 통계적 빈도를 정밀하게 계량하기 어렵습니다. 본 가이드는 `ICAO Doc 10159`(Safety Intelligence), `Doc 10000`(FDAP), `FAA AC 120-82`(FOQA), `AC 120-66C`(ASAP), `AC 120-90`(LOSA)의 원칙을 결합한 이종 운항 데이터 융합 파이프라인 설계 방안을 다룹니다.

| 데이터 원천 | 주요 포착 대상 | 대표 강점 | 단독 사용 시 한계 (Blind Spot) |
|---|---|---|---|
| FOQA / FDAP (`AC 120-82` · `Doc 10000`) | QAR/DAR 연속 비행 파라미터, 초과치(Exceedance), 일상 프로파일 | 전 비행(또는 대다수 비행)에 대한 객관적·정량적·연속 시계열 측정 | 조종실 내 의사소통, 관제 지시 변경, 피로·주의분산 등 상황 맥락 부재 |
| ASAP / 자발적 안전보고 (`AC 120-66C`) | 조종사·운항승무원 경험 기반 보고서, ERC 합의 시정조치 | 초과치 기준에 걸리지 않은 아차사고(Near Miss)와 의사결정 이유 확보 | 보고 편향(Reporting Bias) 존재, 전체 운항 대비 객관적 발생률 산정 곤란 |
| LOSA (`AC 120-90` · `Doc 9803`) | 정상운항 중 관찰된 위협(Threat), 오류(Error), 원치 않는 상태(UAS) | 일상 비행에서 조종사가 실제로 어떻게 SOP를 적용하고 위협을 방어하는지 포착 | 특정 기간 표본 관찰(Snapshot)이므로 상시 연속 추세 감시에는 부적합 |
| 운항 맥락 보조 데이터 (메타데이터) | METAR/TAF 기상, 공항 NOTAM, 관제 절차, MEL, 지연·교체 정보 | 이벤트 발생 당시 외부 환경과 기체 상태의 교차 설명력 제공 | 운항 이벤트와 시간·공항 키로 매핑되지 않으면 단순 참고자료로 고립 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `FOQA/FDAP`(정량), `ASAP`(주관·맥락), `LOSA`(행동·TEM)는 상호 배타적인 프로그램이 아니라, 하나의 운항 현상을 다른 파장으로 비추는 다중 센서(Multi-Sensor) 데이터 소스입니다.
2. 이종 데이터를 융합하려면 수집 직후 각 프로그램의 법적·노사 신뢰 보호 장치(Gatekeeper, ERC, 비식별화)를 먼저 통과시킨 뒤, 공통 분류체계(Common Taxonomy)와 시공간 매칭 키(Flight Leg Metadata)로 정합하는 2단계 파이프라인이 필요합니다.
3. 융합의 최종 목표는 대시보드 그래프가 아니라 `ICAO Doc 10159`가 정의하는 안전 인텔리전스(Safety Intelligence)로서, 숨겨진 전조 패턴을 조기에 탐지해 SRM 재평가와 EBT 훈련 설계로 연결하는 것입니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

이종 운항 데이터 융합 파이프라인은 "데이터를 많이 모으는 기술 프로젝트"이기 전에, 국제표준과 법령이 요구하는 데이터 보호 원칙을 위반하지 않으면서 분석 가치를 극대화하는 거버넌스 아키텍처입니다.

- 데이터 수집·보호의 법적 토대: `ICAO Annex 19` Chapter 5 및 Appendix 3의 안전데이터 수집·처리시스템(SDCPS) 보호 원칙, 미국의 `14 CFR Part 193` 기반 보호 정보 지정, `AC 120-82`(FOQA 비식별 및 Gatekeeper)와 `AC 120-66C`(ASAP Sole-Source 보호 및 ERC 합의)가 융합 파이프라인의 하한선(Guardrail)을 설정합니다.
- 프로그램별 데이터 표준: `ICAO Doc 10000`은 QAR 파라미터 품질관리와 이벤트 탐지 알고리즘 신뢰성을, `ICAO Doc 9803` 및 `FAA AC 120-90`은 TEM 행동 관찰 데이터 코딩을 규정합니다.
- 융합·분석 프레임워크: `ICAO Doc 10159`(Safety Intelligence Manual)와 `FAA ASIAS`(`Order 8000.369C` 연계 생태계)는 원시 데이터(Safety Data)를 맥락화된 정보(Safety Information)로 가공하고, 나아가 예측적 의사결정 자산(Safety Intelligence)으로 전환하는 계층 모델을 제공합니다.

```mermaid
flowchart TD
    subgraph Sources["1계층: 원시 운항 데이터 소스 및 보호 경계"]
        FOQA["FOQA / FDAP (QAR/DAR 비행자료 · Gatekeeper 비식별화)"]
        ASAP["ASAP / 자발적 보고 (ERC 검토 · 개인식별정보 제거)"]
        LOSA["LOSA 관찰 기록 (TEM 코딩 · 완전 익명 표본)"]
        ENV["운항 맥락 데이터 (기상 · 공항 · NOTAM · MEL · 일정)"]
    end

    subgraph Pipeline["2계층: 표준화 및 데이터 융합 레이어"]
        NORM["공통 분류체계 매핑 (CICTT · TEM · SOP 코드 표준화)"]
        LINK["시공간 익명 조인 (공항 · 활주로 · 비행단계 · 기종 · 시간대 키)"]
    end

    subgraph Intel["3계층: 안전 인텔리전스 및 실행 연계 (Doc 10159)"]
        CORR["다차원 상관분석 (Exceedance + 보고 맥락 + 행동지표)"]
        SPI["선행/후행 SPI 경보 및 SRM/EBT 피드백"]
    end

    FOQA --> NORM
    ASAP --> NORM
    LOSA --> NORM
    ENV --> LINK
    NORM --> LINK
    LINK --> CORR --> SPI
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 Safety Data → Safety Information → Safety Intelligence 성숙도 구조

`ICAO Doc 10159` 관점에서 이종 데이터 융합은 3단계 성숙도 전환을 의미합니다.

| 성숙도 단계 | 정의 및 데이터 상태 | 운항 현업 예시 (불안정 접근 사례) |
|---|---|---|
| 1단계: 안전데이터 (Safety Data) | 개별 센서·시스템에 원시 형태로 흩어져 있는 미가공 사실 | FOQA 서버의 "활주로 32L 500ft 강하율 1,250fpm 초과" 1건, ASAP의 조종사 보고서 1건, 기상 DB의 돌풍 METAR |
| 2단계: 안전정보 (Safety Information) | 비식별화·정제·공통 태그 부여 후 시간·공항·비행단계 기준으로 맥락화된 정보 | "특정 활주로 RNAV 접근 중 ATC의 늦은 고도 하강 지시(ASAP)와 배풍 변화(기상)가 겹칠 때 에너지 관리 초과치(FOQA)가 3.2배 급증하며, LOSA상 자동화 모드 확인 누락(TEM)이 동반됨" |
| 3단계: 안전 인텔리전스 (Safety Intelligence) | 향후 위험 추세 예측과 통제수단 우선순위를 결정할 수 있는 실행 가능한 통찰 | "차기 동계 운항 전 해당 공항 접근 브리핑 SOP 개정(QA), 관제 인터페이스 위험 통보(§ 5.57), EBT 시나리오(고에너지 접근 복행 판단) 반영이 가장 비용 대비 효과가 큰 완화책임" |

### 3.2 이종 데이터 융합 파이프라인의 4대 핵심 설계 요소

1. 신뢰 경계(Trust Boundary) 선행 적용 — Pre-Fusion De-identification:
   데이터를 융합 레이크(Data Lake)로 보내기 전에 각 프로그램 고유의 게이트웨이에서 조종사 성명, 사번, 정확히 개인을 역추적할 수 있는 편명·정밀 타임스탬프를 제거하거나 토큰화합니다. 특히 `FOQA`는 Gatekeeper만 재접촉 권한(Contactability)을 보유하고, 분석용 통합 마트에는 비행기종, 공항, 활주로, 접근방식, 시간대 버킷(예: 주간/야간) 등 분석용 속성만 넘깁니다.
2. 공통 분류체계(Common Taxonomy) 및 온톨로지 정렬:
   FOQA 팀은 "High Airspeed on Approach", ASAP 팀은 "ATC Late Descent", LOSA 팀은 "Automation Error"라고 부르면 교차 쿼리가 불가능합니다. 따라서 공통 데이터 모델에는 최소한 다음 4개 축의 표준 코드가 포함되어야 합니다.
   - 비행단계(Phase of Flight): `ICAO ADREP` / `CICTT` 표준 비행단계 코드
   - 이벤트·결과 유형(Event & Outcome): 예: Runway Excursion 전구 이벤트, Unstable Approach, TCAS RA, GPWS/TAWS
   - 위협·오류·UAS 코드(TEM Taxonomy): 외부 위협(기상, ATC, 공항) vs 내부 오류(절차, 조작, 소통) vs 항공기 상태
   - 운항표준(SOP) · 역량 매핑 태그: `AC 120-71B` 조종실 절차 영역 및 ICAO 8대/9대 핵심역량(Competency) 코드
3. 정량-정성 연결 키(Correlation Key) 설계:
   모든 개인식별자를 지웠더라도 데이터를 과학적으로 결합하려면 비식별 조인 키가 필요합니다. 실무에서는 `비행일자(또는 주간 버킷) + 출발/도착 공항 + 사용 활주로 + 기종(Fleet) + 이벤트 시간창(Time Window)` 조합이나, Gatekeeper 내부에서만 1회성 해시 키(Ephemeral Linkage Key)로 FOQA 이벤트와 ASAP 보고서를 매칭한 뒤 해시 키를 파기하고 결합된 익명 레코드만 생성하는 방식을 사용합니다.
4. 데이터 품질 및 편향 보정(Data Quality & Bias Calibration):
   QAR 센서 결함으로 인한 거짓 초과치(False Positive Exceedance)를 걸러내는 알고리즘 검증(`Doc 10000`)과 함께, ASAP 보고 건수 감소가 "안전해져서"인지 "보고 신뢰가 떨어져서"인지를 FOQA 객관 추세와 교차 검증하는 편향 보정 로직을 탑재해야 합니다.

> [!IMPORTANT]
> 안전데이터 융합의 핵심 역설은 "식별성(Identifiability)을 높이면 조인은 쉬워지지만 데이터 공급 자체(ASAP·FOQA)가 마비된다"는 점입니다. 따라서 파이프라인 설계는 항상 Gatekeeper/ERC 내부 매칭 후 익명화 출력을 원칙으로 해야 합니다.

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 3중 교차검증(Triangulation) 의사결정 매트릭스

단일 지표가 보여주는 착시를 제거하고 운항·품질·훈련 의사결정을 내리기 위해 실무에서는 FOQA, ASAP, LOSA 세 신호의 조합 패턴을 다음과 같이 해석합니다.

| FOQA 추세 | ASAP 보고 추세 | LOSA TEM 관찰 | 실무 해석 및 권장 조치 |
|---|---|---|---|
| 상승 (초과치 증가) | 증가 (어려움 호소) | 위협·오류 빈발 | 명백한 시스템적 위험 신호. 즉시 SRM 위험평가 착수 및 SOP·공역·기상 조건 개선 필요 |
| 상승 (초과치 증가) | 무보고 또는 감소 | 일부 SOP 이탈 관찰 | 위험 신호 + 보고 문화 경고등. 조종사가 초과치를 인지하지 못하거나 보고를 꺼리는 상태(Gatekeeper 익명 안전 피드백 및 공정문화 점검 필요) |
| 안정 또는 낮음 | 급증 (아차사고 보고) | 위협 증가·조종사 방어 성공 | 전형적인 선행지표(Leading Indicator) 포착. 사고로 이어지기 전에 조종사의 회복탄력성(Resilience)이 버텨주는 단계이므로 위협 원천 제거 및 모범 사례 공유 |
| 안정 또는 낮음 | 낮음 | 높은 SOP 비준수(Intentional Non-compliance) | 데이터 사각지대. 현재 FOQA 이벤트 임계값(Threshold)이 너무 느슨하거나 조종실 내 비공식 관행(Normalization of Deviance)이 고착화된 상태 |

```mermaid
flowchart LR
    QAR["FOQA 초과치 급증"] --> CHK{"ASAP · LOSA 동반 신호 확인"}
    CHK -->|"ASAP·LOSA 일치"| SRM["SRM 위험 재평가 및 SOP · 공항 절차 개선"]
    CHK -->|"FOQA만 상승, ASAP 침묵"| CULT["보고 피로 · 공정문화 저하 점검 및 Gatekeeper 교육"]
    CHK -->|"ASAP·LOSA만 상승, FOQA 정상"| THRES["FOQA 탐지 로직 · 임계값 보정 및 선행 위험 완화"]
```

{{< callout type="insight" title="Safety Intelligence 실무 팁: 초과치 건수 대신 '맥락 비율' 보기" >}}
FOQA에서 불안정 접근(Unstable Approach) 건수가 월 15건에서 20건으로 늘었다는 수치만으로는 대책을 세울 수 없습니다. 기상 METAR, 접근 방식(ILS vs RNP), ATC 지시 지연(ASAP 태그)을 결합해 "유효시정/배풍 정상 조건의 ILS 접근에서 발생한 순수 조종·모드 오류 비율"과 "ATC 단축 벡터(Short Approach)에 따른 고에너지 비율"을 분리해야 운항 QA와 훈련부서가 정확한 처방을 내릴 수 있습니다.
{{< /callout >}}

{{< callout type="qms" title="운항 QA(SOP · IEP) 연계: 실질적 드리프트 탐지" >}}
운항 QA의 IEP 감사가 특정 시점의 표본 점검에 의존한다면, 융합 파이프라인은 일상 운항에서 SOP가 현실과 얼마나 괴리되고 있는지(Practical Drift)를 상시 알려줍니다. 예컨대 FOQA상 1,000ft 안정화 게이트 통과 직전 플랩 지연 조작이 반복되고 LOSA에서 "체크리스트 지연"이 함께 포착된다면, 이는 개별 조종사의 태만이 아니라 해당 기종의 감속 특성 대비 하강 프로파일 SOP가 비현실적임을 시사하는 QA 개선 입력값입니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT / AQP 시나리오 재료 추출" >}}
단순 FOQA 초과치는 "고도 500ft 속도 초과"라는 현상만 주지만, ASAP와 LOSA가 융합된 파이프라인은 "야간 비정밀 접근 + 활주로 변경 + 자동화 모드 전환 혼선(FMA 확인 누락)"이라는 입체적 시나리오 원형(Scenario Blueprint)을 제공합니다. 이것이 바로 `Doc 9995`가 요구하는 실제 증거 기반 훈련 시나리오의 원재료입니다.
{{< /callout >}}

### 4.2 데이터 융합 파이프라인 운영 시 병목과 해결책

{{< callout type="warning" title="융합 파이프라인 3대 함정과 방어 설계" >}}
- 함정 1 — 재식별 위험(Re-identification Risk): FOQA와 ASAP를 완전히 익명화했더라도, 특수 기종 1대만 취항하는 소수 노선에서 날짜·시간·공항·기상을 모두 결합하면 특정 승무원이 자연스럽게 특정됩니다. → 해결: 소수 운항 노선·특수 이벤트는 최소 K-익명성(K-anonymity) 임계건수 미달 시 세부 속성 마스킹 처리 후 집계 통계만 공개합니다.
- 함정 2 — ERC와 Gatekeeper 권한 충돌: ASAP ERC(노·사·당국 합의체)의 합의 없이 ASAP 원문을 전사 데이터 웨어하우스에 자동 적재하면 프로그램 승인이 위태로워질 수 있습니다. → 해결: 원문 텍스트는 ERC 경계 내부에 남기고, 표준화된 비식별 태그·원인코드·요약 메타데이터만 융합 마트로 내보내는 추출 어댑터를 둡니다.
- 함정 3 — 거짓 경보 피로(Alert Fatigue): 센서 노이즈나 불완전한 조인 로직 때문에 오탐 경보가 쏟아지면 분석팀이 대시보드를 불신하게 됩니다. → 해결: `Doc 10000`에 따른 파라미터 유효성 검증(Data Validation Rules)을 수집 직후 게이트에 배치하고, 3개월 주기로 알고리즘 오탐률을 감사(QA)합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO (`Doc 10159` · `Doc 10000` · `Doc 9803` · `Annex 19`) | FAA (`AC 120-82` · `AC 120-66C` · `AC 120-90` · `ASIAS`) |
|---|---|---|
| 비행자료 프로그램 명칭 | FDAP (`Annex 6 Part I` 및 `Doc 10000`) — 27,000kg 초과 항공기 의무 요건 기반 | FOQA (`AC 120-82`) — 자발적 프로그램 기반이나 `14 CFR Part 5` SA 핵심 수단으로 활용 |
| 국가·산업 데이터 융합 | `Doc 10159`를 통해 개별 항공사부터 지역·국가 단위 안전 인텔리전스 아키텍처 제시 | `ASIAS` (`Order 8000.369C` 연계)를 통해 다수 항공사의 FOQA·ASAP·레이더·날씨 데이터를 통합 분석 |
| 데이터 보호 법제 | `Annex 19 Chapter 5 & Appendix 3`에서 SDCPS의 비징벌적 보호 및 예외 조항 국제 기준 제시 | `14 CFR Part 193` 보호 지정 및 프로그램별 MOU/ERC/Gatekeeper 거버넌스로 보호 |
| 행동·맥락 데이터 통합 | `Doc 9803`(LOSA)의 TEM 프레임워크를 FDAP 및 안전보고와 결합하도록 권장 | `AC 120-90`(LOSA) + `AC 120-66C`(ASAP) + `AC 120-82`(FOQA)의 삼각 융합을 모범 실무로 권고 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Doc 10159` — Manual on Flight Safety Intelligence (Safety Intelligence Manual)
- `ICAO Doc 10000` — Manual on Flight Data Analysis Programmes (FDAP)
- `ICAO Doc 9803` — Line Operations Safety Audit (LOSA)
- `ICAO Annex 19` — Safety Management (Chapter 5 & Appendix 3)
- `FAA AC 120-82` — Flight Operational Quality Assurance (FOQA)
- `FAA AC 120-66C` — Aviation Safety Action Program (ASAP)
- `FAA AC 120-90` — Line Operations Safety Audits (LOSA)
- `FAA Order 8000.369C` — Safety Management System (및 ASIAS 민관 데이터 공유 체계 연계)

> 안내: 본 글은 ICAO 및 FAA의 안전데이터·안전 인텔리전스 관련 공식 문서를 바탕으로 운항본부 실무 환경에서의 이종 데이터 융합 파이프라인 설계 개념을 정리한 학습·아키텍처 안내서입니다. 실제 프로그램 구축 및 데이터 공유 합의(MOU/ERC/FDAP Agreement) 수립 시에는 관련 법규 및 노사·당국 공식 지침을 확인하시기 바랍니다.
