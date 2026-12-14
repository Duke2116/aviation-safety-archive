---
title: "ICAO Annex 19 (Safety Management): SSP, SMS, 그리고 SDCPS 안전데이터 보호 체계"
date: 2026-12-14T03:45:00-05:00
weight: 9
draft: false
categories:
  - "sms-data"
tags:
  - "ICAO"
  - "Annex 19"
  - "SSP"
  - "SMS"
  - "SDCPS"
  - "Appendix 3"
  - "데이터 보호"
summary: "ICAO Annex 19(제2판)의 장별 구조, 국가안전프로그램(SSP)과 항공사 SMS의 역할 분담, 그리고 Chapter 5 및 Appendix 3의 안전데이터 수집·처리시스템(SDCPS) 보호 원칙을 운항 관점에서 정리합니다."
doc_ref: "ICAO Annex 19"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

국제민간항공기구(ICAO)의 `Annex 19 (Safety Management)`는 과거 Annex 1·6·8·11·13·14에 흩어져 있던 안전관리 관련 국제표준 및 권고사항(SARPs)을 하나의 독립 부속서로 통합한 최상위 안전관리 규범입니다. 특히 Amendment 1이 반영된 제2판(Second Edition)에서는 국가안전프로그램(State Safety Programme, SSP)과 항공사의 안전관리시스템(Safety Management System, SMS) 체계를 정교화했을 뿐 아니라, 안전데이터 수집·처리시스템(Safety Data Collection and Processing Systems, SDCPS)의 보호 원칙을 부록 `Appendix 3`의 정식 표준으로 격상시켰습니다.

| 구성 요소 | Annex 19 내 위치 | 운항 부문 및 안전데이터 관점 핵심 의미 |
|---|---|---|
| 국가안전감독 (SSO) 8대 핵심요소 | Chapter 3 & Appendix 1 | 항공당국의 법령·조직·자격·감시·시정 역량이 국가 안전관리의 기반임을 명시 |
| 국가안전프로그램 (SSP) | Chapter 3 | 국가 차원의 통합 안전관리 체계 구축 및 수용 가능 안전성과 수준(ALoSP) 관리 |
| 서비스제공자 SMS 프레임워크 | Chapter 4 & Appendix 2 | 항공사(AOC 보유자)가 구축해야 할 4대 구성요소와 12개 세부 요소 정의 |
| 안전데이터 수집·처리 (SDCPS) | Chapter 5 & Appendix 3 | 의무·자발적 보고, FDAP(FOQA) 등 안전데이터의 수집·분석·교환 및 법적 오남용 보호 표준 확립 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. `ICAO Annex 19`는 국가(SSP)와 항공사(SMS)가 각자의 안전관리 책임을 수행하면서도 동일한 안전성과지표와 리스크 언어로 소통하도록 설계된 글로벌 헌법 역할을 합니다.
2. 운항사 관점에서 가장 중요한 규범 중 하나는 `Appendix 2`의 4대 SMS 프레임워크(정책·SRM·SA·증진)이며, 이는 각국 법령(예: 미국 `14 CFR Part 5`, 유럽 EASA Part-ORO)으로 이식되어 항공사 인가 요건이 됩니다.
3. 제2판의 핵심 진전인 `Chapter 5`와 `Appendix 3`은 조종사의 자발적 안전보고와 비행자료분석(FDAP) 데이터가 징계·소송 등 비안전 목적으로 오용되지 않도록 보호하는 국제 기준을 정립했습니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

`Annex 19`는 ICAO 시카고 협약(Chicago Convention)의 부속서 중 하나로, 각 체약국이 자국 항공법에 반영해야 하는 구속력 있는 표준(Standards)과 권고(Recommended Practices)를 담고 있습니다. 구체적인 실무 이행 방법론은 `ICAO Doc 9859(Safety Management Manual, SMM)`가 제공하며, 운항 부문 현업에서는 `Annex 6 Part I`(운항 기준 및 FDAP 의무)과 결합해 작동합니다.

```mermaid
flowchart TD
    ANNEX19["ICAO Annex 19 (안전관리 최상위 국제표준 SARPs)"]
    DOC9859["ICAO Doc 9859 SMM (실무 이행 매뉴얼)"]
    ANNEX6["ICAO Annex 6 Part I (국제 상업운항 및 FDAP 기준)"]

    subgraph StateLevel["국가 계층 (체약국 항공당국)"]
        SSO["Appendix 1: 국가안전감독(SSO) 8대 핵심요소"]
        SSP["Chapter 3: 국가안전프로그램 (SSP)"]
    end

    subgraph OperatorLevel["운항사 계층 (AOC 보유 항공사)"]
        SMS["Chapter 4 & Appendix 2: 항공사 SMS (4대 요소 12개 항목)"]
        SDCPS["Chapter 5 & Appendix 3: SDCPS 안전데이터 수집 및 보호"]
    end

    ANNEX19 -->|"법적 프레임워크"| StateLevel
    ANNEX19 -->|"요구사항 부과"| OperatorLevel
    DOC9859 -->|"구축 · 지표 설계 가이드"| SSP
    DOC9859 -->|"SRM · SA · SDCPS 실무 해설"| SMS
    ANNEX6 -->|"운항 적용 · FDAP 연동"| SMS
    SSP <-->|"안전성과 · SDCPS 정보 교류"| SMS
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 Annex 19(제2판) 장별 및 부록별 체계

`Annex 19`는 본문 5개 장(Chapter 1~5)과 3개의 부록(Appendix 1~3)으로 구성됩니다. 제1판 당시 참고 안내(Attachment) 수준이었던 안전정보 보호 지침이 제2판에서는 부록(Appendix 3)의 정식 국제표준으로 편입된 점이 실무적으로 매우 중요합니다.

| 구분 | 명칭 | 핵심 내용 요약 |
|---|---|---|
| Chapter 1 | Definitions | 안전(Safety), 안전데이터(Safety Data), 안전정보(Safety Information), SDCPS, SSP, SMS 등 핵심 용어 정의 |
| Chapter 2 | Applicability | 국가 안전관리 책임과 SMS 적용 대상(운항사, 정비조직, 관제기관, 공항운영자, 설계·제작조직, 승인훈련조직 등) 규정 |
| Chapter 3 | State Safety Management Responsibilities | 국가안전프로그램(SSP) 수립, 국가안전감독(SSO) 8대 핵심요소 이행, 안전정책·위험관리·안전보증·안전증진 책임 |
| Chapter 4 | Safety Management System (SMS) | 서비스제공자의 SMS 수립 의무, 조직 규모·복잡도에 비례한 적용 및 수용 가능 안전성과 수준 조화 |
| Chapter 5 | Safety Data Collection, Analysis and Exchange | 국가·사업자의 SDCPS 구축, 의무·자발적 보고 체계 운영, 안전데이터 분석 및 국가·국제 간 정보 교환 |
| Appendix 1 | State Safety Oversight (SSO) System Critical Elements | 항공기본법(CE-1)부터 안전이슈 해결(CE-8)까지 국가 항공안전 감독의 8대 핵심요소 상세 기준 |
| Appendix 2 | Framework for a Safety Management System (SMS) | 항공사 SMS의 4대 구성요소(Component)와 12개 세부 요소(Element) 청사진 |
| Appendix 3 | Principles for the Protection of Safety Data, Safety Information and Related Sources | 안전데이터·정보 및 출처의 비공개·비징벌 보호 원칙과 예외 기준(고의적 위법·중과실 등) 규정 |

### 3.2 Appendix 2: 항공사 SMS의 4대 구성요소와 12개 세부 요소

운항본부가 구축하는 SMS의 골격은 `Appendix 2`의 4대 영역 12개 세부 항목을 빠짐없이 내재화하는 데 있습니다.

| 4대 구성요소 | 12개 세부 요소 (요약 구조) | 운항본부 실무 적용 핵심 |
|---|---|---|
| 1. 안전정책 및 목표 (Safety Policy and Objectives) | 1) 경영진 헌신 / 2) 안전 책임과 역할 / 3) 핵심 안전인력 임명 / 4) 비상대응계획(ERP) 조정 / 5) SMS 문서화 | 최고책임자(Accountable Executive)의 최종 안전책임 명문화, 운항본부장·안전실장 간 권한 분리, 비상대응훈련 연동 |
| 2. 안전위험관리 (Safety Risk Management) | 6) 위험요인 식별 / 7) 안전위험 평가 및 경감 | 비행자료(FDAP)·조종사 보고·감사 결과를 통한 선제적 위험 식별 및 심각도·발생확률 평가 후 통제수단 도입 |
| 3. 안전보증 (Safety Assurance) | 8) 안전성과 모니터링 및 측정 / 9) 변화관리(Management of Change) / 10) SMS 지속 개선 | SPI/SPT 모니터링으로 통제수단 작동 검증, 신기종·신노선·절차 변경 전 리스크 재평가 |
| 4. 안전증진 (Safety Promotion) | 11) 교육 및 훈련 / 12) 안전 소통 | 조종사·운항관리사 대상 직무 맞춤형 SMS 교육 및 안전 회람·피드백 채널 활성화 |

### 3.3 Chapter 5 & Appendix 3: SDCPS와 안전데이터 보호의 경계

`Annex 19`는 원자료 상태의 측정·관찰 기록인 안전데이터(Safety Data)와, 이를 분석·가공해 의사결정에 쓸 수 있게 만든 안전정보(Safety Information)를 개념적으로 구분합니다. 조종사가 자발적으로 제출한 안전보고나 FDAP 비행데이터가 사법 처리나 인사 징계 도구로 쓰이는 순간 보고 생태계가 무너지기 때문에, `Appendix 3`은 보호 원칙과 예외 경계선을 명확히 요구합니다.

- 자발적 보고 시스템 데이터 보호: 사법·행정·징계 절차에서 부적절한 사용을 제한하여 자발적 보고의 지속 가능성 확보
- 의무적 보고 시스템 보호와의 균형: 법규상 의무 보고 역시 징계 목적이 아닌 안전 개선 목적으로 활용하되, 사법 정의(Administration of Justice)와의 균형을 맞추기 위한 국가 차원의 예외 판정 절차 마련
- 보호의 예외 기준: 고의적 위법 행위(Wilful Misconduct), 중대한 과실(Gross Negligence), 범죄 행위, 알코올·약물 관련 위반 등 공정문화(Just Culture)가 허용하지 않는 명백한 일탈에는 보호가 배제될 수 있음을 명시

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 SSP와 항공사 SMS 간의 데이터·신뢰 순환 구조

항공사 운항본부 입장에서 `Annex 19`의 가치는 사내 데이터를 안전하게 모으고(`SDCPS`), 이를 위험관리(`SRM`)와 성과검증(`SA`)에 쓰는 것은 물론, 항공당국의 `SSP`와 건강한 정보 교류를 이어가는 데 있습니다.

```mermaid
flowchart LR
    OP["조종실 운항 현장 (일상 비행 · 비정상 상황)"]
    COL["사내 SDCPS 수집 (FDAP · 자발적 보고 · LOSA · 내부감사)"]
    PROT["Appendix 3 보호 경계 (비식별화 · 공정문화 검토)"]
    ANA["사내 SMS 분석 (SRM 위험평가 · SA 성과모니터링)"]
    ACT["운항 SOP 개정 · EBT 훈련 반영 · CAPA 이행"]
    SSP_EX["국가 SSP 안전정보 교환 (의무보고 · 안전동향 공유)"]

    OP --> COL --> PROT --> ANA --> ACT --> OP
    ANA -.->|"비식별 · 보호된 안전정보 교환"| SSP_EX
```

### 4.2 운항 품질경영(QA) 및 훈련(EBT/CBTA) 연계

{{< callout type="insight" title="운항 데이터 기반 의사결정의 전제 조건" >}}
많은 항공사가 SMS 도입 시 보고 건수가 많으면 위험한 회사라고 오해합니다. 그러나 `Annex 19 Chapter 5`의 관점에서는 자발적 보고 활성화 자체가 SDCPS가 건강하게 작동하고 있다는 증거입니다. 오히려 사건이 없는데도 보고가 0건에 가깝다면 `Appendix 3` 수준의 비징벌적 신뢰 보호가 현장에서 작동하지 않고 있음을 의심해야 합니다.
{{< /callout >}}

{{< callout type="qms" title="운항 품질보증(Flight Ops QA)과의 역할 조율" >}}
`Annex 19` 기반의 SMS와 `Annex 6`·`Doc 8335` 기반의 운항 품질시스템(QMS/적합성 모니터링)은 대립하는 체계가 아닙니다. 운항 QA 감사가 SOP와 법규 적합성(Compliance) 데이터를 공급하고, SMS의 `SA(안전성과 모니터링)`는 이 감사 결함과 운항 데이터를 결합해 실제 운항 리스크 경감 효과를 검증합니다. 두 조직이 동일한 SDCPS 분류체계를 공유하면 중복 감사를 줄이고 근본원인 분석의 깊이를 높일 수 있습니다.
{{< /callout >}}

{{< callout type="ebt" title="EBT / CBTA 훈련 체계로의 환류" >}}
조종실 오류 보고서나 FDAP 초과치 데이터를 개인 평가나 인사 고과에 연결하면 `Appendix 3`의 신뢰 기반이 붕괴됩니다. 반면, 비식별·집계된 SDCPS 데이터를 분석해 특정 접근 국면이나 자동화 관리에서 반복되는 역량 취약점을 도출하고 이를 `EBT(Doc 9995)`·`CBTA(Doc 9868)`의 시나리오 설계에 반영하면, 개별 조종사를 처벌하지 않고도 전체 운항 집단의 회복탄력성(Resilience)을 끌어올릴 수 있습니다.
{{< /callout >}}

{{< callout type="warning" title="현업 운영 시 자주 놓치는 2가지 쟁점" >}}
- 공정문화(Just Culture) 기준의 모호성: "정직한 실수"와 "중과실/고의 위반"의 경계를 누가, 어떤 절차로 판정하는지 명문화하지 않으면 사건 발생 시 경영진과 조종사 집단 간 갈등이 폭발합니다. 독립적 검토위원회(예: ERC 모델)의 합의 절차가 필수적입니다.
- 계약·외부 인터페이스 누락: `Chapter 2`와 `Doc 9859`가 강조하듯 지상조업, 위탁 정비, 위탁 훈련기관과의 인터페이스 리스크가 사내 SDCPS에 통합되지 않으면 운항 리스크의 사각지대가 생깁니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | ICAO `Annex 19` (제2판) | FAA `14 CFR Part 5` & `Part 193` | IATA `IOSA` (ORG) |
|---|---|---|---|
| 규범적 지위 | 체약국 법령 이행을 요구하는 국제표준 및 권고(SARPs) | 미국 연방 법규(Part 5 의무 SMS, Part 193 정보 보호) | 항공사 회원 자격 및 글로벌 코드셰어 감사를 위한 산업 표준(ISARPs) |
| SMS 골격 | `Appendix 2`: 4대 구성요소 + 12개 세부 요소 | `Subpart B~E`: 4대 구성요소 + 일반(A)·문서화(F) | `ORG` 섹션 내 SMS 통합 요건으로 Annex 19 4대 요소 반영 |
| 데이터 보호 체계 | `Chapter 5` & `Appendix 3`: SDCPS 보호 원칙을 부록 표준으로 명시 | `14 CFR § 13.401`(FOQA), `AC 120-66C`(ASAP), `Part 193`(FOIA 차단)으로 개별 법제화 | 비징벌적 보고(Non-punitive Reporting) 및 FDAP 데이터 보호 정책 감사 |
| 국가-사업자 연계 | `Chapter 3(SSP)`와 `Chapter 4(SMS)`를 단일 문서에서 양면 설계 | 사업자(`Part 5`)와 FAA 내부(`Order 8000.369C`)로 문서 분리 운영 | 항공사 내부 거버넌스 검증 중심 (국가 SSP는 대상 외) |

---

## 6. 참고 문서 및 안내 (References)

- `ICAO Annex 19` — Safety Management (Second Edition, incorporating Amendment 1)
- `ICAO Doc 9859` — Safety Management Manual (SMM), Fourth Edition
- `ICAO Annex 6 Part I` — Operation of Aircraft — International Commercial Air Transport — Aeroplanes
- `FAA 14 CFR Part 5` — Safety Management Systems / `14 CFR Part 193` — Protection of Voluntarily Submitted Information

> 안내: 본 글은 ICAO Annex 19의 저작권을 준수하여 원문을 전재하지 않고, 공식 구조와 핵심 개념을 운항 부문 및 안전데이터 실무 관점에서 재구성·해설한 학습 요약본입니다. 공식 기준 적용 및 감사 대응 시에는 자국 항공법령 및 최신 ICAO 공식 발간본을 직접 확인하시기 바랍니다.
