---
title: "운항 QA(IEP·IOSA) + 운항 SMS 통합경영(IMS) 거버넌스 설계"
date: 2026-12-14T07:30:00-05:00
weight: 24
draft: false
categories:
  - "integration"
tags:
  - "IMS"
  - "Flight Ops QA"
  - "IEP"
  - "IOSA"
  - "SMS"
  - "CAPA"
  - "거버넌스"
summary: "운항표준 적합성(Conformance) 중심의 운항 QA(IEP·IOSA·SOP)와 위험 통제 유효성(Effectiveness) 중심의 운항 SMS(Annex 19·14 CFR Part 5)를 하나의 통합경영시스템(IMS)으로 결합하는 조직·감사·CAPA 거버넌스 설계를 정리합니다."
doc_ref: "Flight Ops QA (IEP·IOSA·SOP) + SMS (Annex 19·Part 5)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

항공사 운항본부(Flight Operations) 현업에서는 법규·매뉴얼 준수 여부를 검증하는 운항 품질보증(Flight Operations Quality Assurance, QA)과, 시스템적 위험요인을 식별·완화하는 안전관리시스템(Safety Management System, SMS)이 별개 조직과 별개 절차로 운영되면서 중복 감사, 시정조치(Corrective and Preventive Action, CAPA) 분산, 책임 경계 모호라는 구조적 비효율이 자주 발생합니다. 본 가이드는 `FAA AC 120-59B`(IEP), `IATA IOSA (ORG·FLT)`, `ICAO Doc 8335` 기반의 운항 QA 체계와 `ICAO Annex 19`·`Doc 9859`, `14 CFR Part 5` 기반의 운항 SMS 체계를 하나의 운항 통합경영시스템(Integrated Management System, IMS)으로 통합하는 거버넌스 설계 원칙을 제시합니다.

| 구분 | 전통적 분리 운영 (Siloed QA & SMS) | 운항 통합경영 (Flight Ops IMS) |
|---|---|---|
| 핵심 질문 | QA는 규정·SOP를 지켰는가(Conformance), SMS는 안전한가(Safety)를 각자 질문 | 규정·SOP가 실제 운항 위험을 통제하고 있는가(Conformance + Effectiveness)를 단일 루프로 검증 |
| 감사·평가 체계 | IOSA·IEP·법정 운항감사와 SMS 안전보증(SA) 평가가 별도 일정·별도 체크리스트로 중복 수행 | 통합 감사 계획 아래 적합성 모니터링(Compliance)과 프로세스 유효성 평가(IEP/SA)를 단일 워크플로우로 통합 |
| CAPA 관리 | 감사 지적사항(Finding)과 안전조사 시정조치가 서로 다른 시스템에 등록되어 근본원인 연결 단절 | 단일 통합 CAPA 레지스트리에서 위험도(Risk Score) 우선순위로 자원을 배분하고 유효성까지 추적 |
| 경영진 보고 | 운항본부장·안전관리실장에게 상충되거나 중복된 지표가 별도 보고됨 | 책임경영자(Accountable Executive) 주관 통합 안전·품질 검토회의(SRB/MRB)에서 단일 대시보드로 의사결정 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. 운항 QA(IEP·IOSA·SOP)는 정해진 운항표준(OM·SOP)이 현장에서 그대로 이행되는지(Conformance)를 확인하고, 운항 SMS는 그 표준이 실제 비행 위험을 허용 수준 이하(ALARP)로 낮추는지(Effectiveness)를 검증합니다.
2. 통합경영(IMS)의 핵심은 두 기능을 물리적으로 합쳐 독립성을 훼손하는 것이 아니라, `14 CFR Part 5 Subpart D (§ 5.71)`의 내부 감사·내부 평가와 `FAA AC 120-59B`의 IEP 데이터를 단일 위험-품질 데이터 모델로 연결하는 데 있습니다.
3. 통합 거버넌스가 작동하려면 단일 위험·부적합 분류체계, 통합 CAPA 우선순위 엔진, 그리고 변화관리(Management of Change, MOC) 단계에서의 사전 QA-SMS 합동 검증 관문이 필수적입니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

운항 통합경영(IMS)은 단일 법조문으로 강제되는 규정이 아니라, 국제민간항공기구(ICAO), 미국 연방항공청(FAA), 국제항공운송협회(IATA)가 각기 발전시켜 온 안전·품질·운항통제 기준을 항공사 운항본부 관점에서 재조립한 실무 아키텍처입니다.

- 안전관리 축: `ICAO Annex 19` 및 `Doc 9859`의 4대 SMS 기둥과 `14 CFR Part 5`·`FAA AC 120-92D`의 안전위험관리(SRM)·안전보증(SA) 요건이 위험 기반 의사결정 프레임워크를 제공합니다.
- 운항 품질보증 축: `ICAO Annex 6 Part I`·`Doc 8335`의 운항증명(AOC) 품질시스템 및 운항통제(Operational Control) 요건, `IATA IOSA (ORG·FLT)`의 ISARPs(IOSA Standards and Recommended Practices), `FAA AC 120-59B`의 내부평가 프로그램(Internal Evaluation Program, IEP)이 적합성과 독립 감사 기준을 제공합니다.
- 조종실 표준 축: `FAA AC 120-71B`의 표준운항절차(SOP)와 조종사 모니터링(Pilot Monitoring, PM) 기준이 현업 조종실 실행 표준의 잣대가 됩니다.

```mermaid
flowchart TD
    subgraph SMSAxis["운항 SMS 축 (위험 통제 유효성)"]
        ANNEX19["ICAO Annex 19 · Doc 9859 (SMS 4대 구성요소)"]
        PART5["14 CFR Part 5 · AC 120-92D (SRM 및 Safety Assurance)"]
    end

    subgraph QAAxis["운항 QA 축 (규정·SOP 적합성)"]
        DOC8335["ICAO Annex 6 Part I · Doc 8335 (운항품질 및 AOC 통제)"]
        IOSA["IATA IOSA ORG·FLT (글로벌 적합성 감사 표준)"]
        IEP["FAA AC 120-59B (독립적 내부평가 IEP)"]
        SOP["FAA AC 120-71B (조종실 SOP 및 PM 표준)"]
    end

    IMS["운항 통합경영 거버넌스 (Flight Ops IMS)"]
    SRB["통합 안전·품질 검토위원회 (SRB / Management Review)"]
    CAPA["통합 CAPA 및 변화관리 (MOC) 엔진"]

    ANNEX19 --> IMS
    PART5 --> IMS
    DOC8335 --> IMS
    IOSA --> IMS
    IEP --> IMS
    SOP --> IMS

    IMS --> SRB
    IMS --> CAPA
```

> [!NOTE]
> `IATA IOSA` 역시 기존 체크리스트 일변도의 적합성 감사에서 위험 기반 접근(Risk-Based IOSA)으로 진화하면서, 조직의 품질보증 기능(`ORG`)과 운항 안전보증(`FLT`)이 SMS 위험 프로필과 결합해 작동하는지 여부를 핵심적으로 평가합니다.

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 운항 QA(IEP·IOSA)와 운항 SMS의 역할 경계 및 접점

통합경영을 설계할 때 가장 흔한 오류는 품질팀과 안전팀을 단순히 한 부서로 합친 뒤 감사원이 안전조사까지 겸하게 만들거나, 반대로 안전담당자가 일상적인 매뉴얼 오탈자·절차 누락까지 모두 SRM으로 처리하려 드는 것입니다. 두 기능의 본질적 차이를 유지하면서 출력물을 통합하는 구조가 바람직합니다.

| 비교 영역 | 운항 QA / 적합성 모니터링 (Compliance & IEP) | 운항 SMS (SRM & Safety Assurance) | IMS 통합 접점 (Integration Bridge) |
|---|---|---|---|
| 평가 기준(Benchmark) | 법규, 운항규정(OM), `AC 120-71B` SOP, `IOSA` ISARPs | 위험 허용기준(ALARP), 안전성과목표(SPT), 통제수단 유효성 | "규정을 지켰는데도 사고·초과치가 발생한다"면 SOP 자체의 위험 재평가(SRM) 트리거 |
| 주된 탐지 대상 | 절차 미준수(Non-conformance), 문서 불일치, 훈련·자격 기한 누락 | 잠재 위험요인(Latent Hazard), 시스템 드리프트(Drift), 복합 위협(TEM) | IEP 감사 발견사항 중 시스템적 결함을 SMS 위험등록부(Hazard Registry)로 자동 에스컬레이션 |
| 데이터 성격 | 이진 판정(적합/부적합), 감사 소견(Finding/Observation), 체크리스트 결과 | 확률×심각도 위험등급, 선행/후행 SPI 추세, FOQA·ASAP·LOSA 상관관계 | 감사 빈도를 위험도 기반으로 조정(Risk-Based Audit Scheduling) |
| 독립성 요구 | 피감사 운항라인으로부터의 조직적·직능적 독립(`AC 120-59B` IEP, `IOSA ORG`) | 공정문화(Just Culture) 및 비징벌적 안전보고 독립 채널 보호 | 책임경영자(Accountable Executive) 직속 통합 보증 라인 또는 이중 보고선 유지 |

### 3.2 통합 조직 거버넌스 3계층 모델 (Three Lines of Defense)

운항본부가 거버넌스를 설계할 때는 내부통제 모델인 3방어선(Three Lines Model)을 항공 운항 환경에 맞게 적용합니다.

1. 제1방어선 — 운항 현업(Flight Operations Line Management & Crew): 기장·부기장, 운항관리사(Dispatcher), 기종별 수석기장(Chief Pilot) 및 운항표준팀이 일상 운항에서 `OM`과 `SOP`를 준수하고 자체 점검을 수행합니다.
2. 제2방어선 — 운항 SMS 및 운항표준 모니터링(Safety Risk Management & Operational Monitoring): 안전관리 조직이 FOQA/FDAP, ASAP, LOSA 데이터를 융합해 위험을 평가하고 변화관리(MOC)를 주관하며, 운항 QA 팀과 함께 안전성과지표(SPI)를 감시합니다.
3. 제3방어선 — 독립적 내부평가(IEP · Compliance Audit): `FAA AC 120-59B`가 요구하는 독립성을 갖춘 평가조직이 제1·2방어선 전체(운항 현업뿐 아니라 SMS 작동성 자체)의 적합성과 프로세스 유효성을 객관적으로 검증해 책임경영자에게 직접 보고합니다.

> [!IMPORTANT]
> 제3방어선인 IEP 감사원은 운항규정 위반을 찾아내는 역할뿐 아니라, SMS의 SRM과 SA 프로세스 자체가 설계대로 작동하고 있는지(예: 변화관리 누락 여부, CAPA 마감 후 재발 방지 실효성)를 독립적으로 감사해야 합니다.

### 3.3 통합 프로세스 루프: 감사·모니터링에서 변화관리(MOC)까지

운항 IMS에서는 감사(Audit), 안전조사(Investigation), 일상 데이터 모니터링이 별도 트랙으로 돌지 않고 5단계 표준 거버넌스 루프를 공유합니다.

```mermaid
flowchart LR
    DETECT["1. 통합 탐지 (IEP 감사 · IOSA · FOQA · ASAP · LOSA)"]
    TRIAGE["2. 공통 분류 및 트리아지 (적합성 결함 vs 시스템 위험)"]
    ANALYZE["3. 근본원인 및 위험평가 (CAPA 분석 · SRM 5x5 매트릭스)"]
    ACTION["4. 통합 실행 및 변화관리 (SOP 개정 · MOC · EBT/AQP 연계)"]
    VERIFY["5. 효과 검증 (후속 IEP 표본감사 · SPI/FOQA 추세 확인)"]

    DETECT --> TRIAGE
    TRIAGE -->|"단순 절차 이탈"| ANALYZE
    TRIAGE -->|"시스템 취약점·신규 위험"| ANALYZE
    ANALYZE --> ACTION
    ACTION --> VERIFY
    VERIFY -->|"미흡·재발 시 재진입"| TRIAGE
```

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 감사 소견(Finding)과 위험요인(Hazard)의 단일 데이터 연계

현업에서 QA 부서와 SMS 부서가 가장 자주 충돌하는 지점은 "감사로 적발한 사항을 위험등록부에 어떻게 반영할 것인가"입니다. 이를 해결하려면 트리아지(Triage) 단계에서 다음 세 가지 판정 규칙을 적용합니다.

1. 단순 행정·기록 누락(Isolated Administrative Non-conformance): 예컨대 특정 매뉴얼 서명 누락이나 단일 문서 버전 표기 오류는 QA CAPA 트랙에서 즉시 시정하되, 90일 내 동일 유형이 반복되면 시스템적 통제 실패로 전환합니다.
2. 운항표준(SOP) 실행 괴리(Practical Drift): IEP 현장 점검이나 LOSA 관찰에서 조종사 다수가 특정 절차(예: 접근 중 체크리스트 시점, 자동화 모드 호출)를 매뉴얼과 다르게 수행하는 패턴이 보이면, 조종사 개인 지적으로 끝내지 않고 SMS의 SRM 프로세스로 넘겨 "SOP 설계가 조종실 작업부하(Workload)와 충돌하는지"를 재평가합니다.
3. 중대 위험 통제 실패(Critical Control Failure): ETOPS 운항통제, 중량·평형(Weight & Balance), MEL 적용 오류 등 항공기 감항·운항 안전 장벽을 직접 약화시키는 감사 소견은 즉시 SMS 고위험 안건으로 분류해 안전검토위원회(SRB)에 상정합니다.

{{< callout type="qms" title="운항 품질경영(QA · IEP · IOSA) 실무 포인트: Risk-Based Audit" >}}
모든 운항 항목을 매년 동일한 비중으로 감사하면 정작 위험이 커지는 신규 취항지, 기종 전환 구간, 계절성 기상 위험 노선에 감사 역량이 부족해집니다. `14 CFR Part 5 (§ 5.71)`의 모니터링 결과(FOQA 불안정 접근 상승 공항, ASAP 보고 집중 구간)를 `AC 120-59B` IEP 감사 계획 수립 입력값으로 연결하면, 고위험 운항 영역에 집중 표본감사를 배치하는 위험 기반 품질보증(Risk-Based QA)이 가능해집니다.
{{< /callout >}}

{{< callout type="insight" title="통합 CAPA 우선순위와 책임경영자 대시보드 설계" >}}
통합 IMS에서는 QA의 부적합 시정조치(CAR/CAPA)와 SMS의 위험 완화조치(Mitigation Action)가 동일한 티켓 ID 체계를 사용합니다. 이때 마감 기한은 "지적된 지 몇 일 지났는가"가 아니라, 잔여 위험도(Residual Risk)와 예상 노출 빈도에 따라 결정되어야 합니다. 책임경영자(Accountable Executive) 월간 회의에서는 총 CAPA 건수 대신, 고위험 미결 CAPA 비율, 기한 초과율, 그리고 조치 완료 후 6개월 뒤 동일 지표 재발률(Recurrence Rate)을 핵심 KPI로 보고해야 합니다.
{{< /callout >}}

{{< callout type="ebt" title="QA · SMS 통합 출력물의 EBT / AQP 훈련 연결" >}}
운항 QA가 "조종실 SOP 미준수 증가"를 발견하고 SMS가 "접근 단계 PM 모니터링 약화"를 원인으로 진단했다면, 통합 CAPA의 최종 실행 수단은 단순 운항공지(Bulletin) 발송이 아니라 훈련부서의 `EBT(Doc 9995)` 또는 `AQP(AC 120-54A)` 시나리오 개정이어야 합니다. 거꾸로 훈련부서의 정기 심사에서 특정 핵심역량(예: Application of Procedures, Workload Management) 점수가 하향 추세를 보이면, 그 자체가 운항 QA의 차기 IEP 집중 점검 항목이 됩니다.
{{< /callout >}}

### 4.2 통합거버넌스 도입 시 현업 병목과 해결책

{{< callout type="warning" title="IMS 통합 시 반드시 피해야 할 3가지 함정" >}}
- 함정 1 — 비징벌적 데이터(FOQA/ASAP)의 QA 징계 감사 유입: 안전보증을 위해 수집한 자발적 보고(ASAP)나 비식별 비행자료(FOQA) 원시 데이터를 개인별 규정 위반 적발(QA Enforcement)에 사용하면 안전보고 문화가 즉각 붕괴합니다. 통합 거버넌스에서도 비식별 데이터 파이프라인과 개인 자격·기록 감사는 엄격한 방화벽(Data Firewall)으로 분리해야 합니다.
- 함정 2 — 문서·폼만 합친 형식적 통합: QA 부서와 SMS 부서의 보고서 양식만 합치고, 실제 데이터 분류체계(Taxonomy)와 회의체 의사결정이 따로 놀면 실무자 업무만 두 배로 늘어납니다. 공통 이벤트·원인 코드 테이블 정비가 선행되어야 합니다.
- 함정 3 — 변화관리(MOC)에서의 QA-SMS 단절: 신규 기종 도입이나 SOP 대폭 개정 시, SMS 팀이 위험평가를 마친 뒤 QA 팀이 매뉴얼 적합성·IOSA 정합성을 뒤늦게 검토하면 취항 직전 재작업이 발생합니다. MOC 게이트 단계에 SMS 위험승인과 QA 표준적합성 승인을 병렬 필수 조건으로 배치해야 합니다.
{{< /callout >}}

> [!WARNING]
> 운항 품질감사 결과와 안전보고 데이터를 단일 플랫폼에 저장하더라도, `ICAO Annex 19 Appendix 3` 및 `FAA AC 120-66C`/`AC 120-82`에 따른 안전데이터 접근권한(Role-Based Access Control)은 QA 감사원에게도 무제한 허용되지 않아야 합니다. QA 부서가 활용하는 것은 비식별·집계된 위험 추세와 시스템적 결함 정보여야 합니다.

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

운항 QA와 SMS의 통합은 기관마다 강조하는 용어와 제도적 출발점이 다르므로, 국제 운항사는 아래 세 기준의 교집합을 기준으로 사내 IMS 매뉴얼을 설계해야 합니다.

| 비교 항목 | ICAO (`Annex 19` · `Doc 9859` · `Doc 8335` · `Annex 6`) | FAA (`14 CFR Part 5` · `AC 120-92D` · `AC 120-59B`) | IATA (`IOSA ISM ORG · FLT`) |
|---|---|---|---|
| 품질과 안전의 관계 | `Annex 6`·`Doc 8335`의 AOC 품질시스템(Compliance)과 `Annex 19` SMS의 상호 보완적 통합 권장 | `Part 5 § 5.71` 안전보증(SA) 안에 내부 감사·내부 평가(IEP)를 법적 하위 메커니즘으로 직접 편입 | `ORG` 섹션에서 품질보증(Quality Assurance)과 SMS 거버넌스의 통합 운영 및 경영진 검토를 표준(ISARP)으로 검증 |
| 독립성 기준 | 품질·안전 관리 조직이 피평가 운항 부문과 분리되어 객관성을 확보하도록 요구 | `AC 120-59B`에서 IEP 평가팀이 일상 운항 라인 지휘계통으로부터 독립적으로 보고할 것을 강조 | `ORG` 감사 프로그램의 독립성과 감사원 자격·이해상충 배제 요건을 엄격히 점검 |
| 운항표준(SOP) 연계 | `Annex 6` 운항매뉴얼(OM) 유지 의무 및 `Doc 9803`(LOSA)을 통한 조종실 절차 현실성 검증 | `AC 120-71B`를 통해 SOP·PM·안정화 접근 기준을 제시하고 IEP·FOQA와 연결 | `FLT` 섹션에서 SOP 일관성, 브리핑, 자동화 정책, FDAP·LOSA 운영 여부를 포괄적으로 심사 |
| 통합 시 실무 핵심 | SSP/SMS 보고체계와 AOC 지속적 감항·운항 적합성 유지 기록의 일원화 | `§ 5.71`~`§ 5.75` SA 폐루프 안에 IEP 감사와 시정조치(CAPA) 추적을 완전히 결합 | Risk-Based IOSA 대응을 위해 사내 위험 프로필과 연간 내부감사 주기를 동적으로 연동 |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Annex 19` — Safety Management
- `ICAO Doc 9859` — Safety Management Manual (SMM)
- `ICAO Annex 6 Part I` — Operation of Aircraft (International Commercial Air Transport — Aeroplanes) & `ICAO Doc 8335` — Manual of Procedures for Operations Inspection, Certification and Continued Surveillance
- `14 CFR Part 5` — Safety Management Systems & `FAA AC 120-92D` — Safety Management Systems for Aviation Service Providers
- `FAA AC 120-59B` — Internal Evaluation Programs (IEP)
- `FAA AC 120-71B` — Standard Operating Procedures and Pilot Monitoring Duties for Flight Deck Crewmembers
- `IATA IOSA Standards Manual (ISM)` — Organization and Management System (`ORG`) & Flight Operations (`FLT`)

> 안내: 본 글은 ICAO·FAA·IATA의 공식 안전관리 및 운항 품질보증 기준을 바탕으로 항공사 운항본부(Flight Operations) 차원의 통합경영(IMS) 거버넌스 설계 원리를 재구성한 종합 학습·설계 가이드입니다. 실제 인가·감사 대응 시에는 소속 국가 항공당국 규정 및 최신 공식 표준 원문을 기준으로 확인하시기 바랍니다.
