---
title: "IATA IOSA (ORG · FLT): 글로벌 항공사 운항 품질보증(QA) 및 적합성 감사 표준(ISARPs)"
date: 2026-12-14T05:00:00-05:00
weight: 14
draft: false
categories:
  - "qms-quality"
tags:
  - "IATA"
  - "IOSA"
  - "ISM"
  - "ORG"
  - "FLT"
  - "Risk-based IOSA"
  - "운항 품질보증"
summary: "IATA 운항안전감사(IOSA) 표준매뉴얼(ISM) 중 경영·품질 거버넌스(ORG)와 운항본부(FLT) 섹션의 핵심 ISARPs 구조, 그리고 체크리스트 감사에서 Risk-based IOSA 성숙도 평가로의 전환을 정리합니다."
doc_ref: "IATA IOSA (ORG · FLT)"
source_mode: "synthesis"
ShowToc: true
TocOpen: true
---

## 1. Executive Summary (한눈에 보기)

국제항공운송협회(IATA)의 운항안전감사 프로그램(IATA Operational Safety Audit, IOSA)은 전 세계 항공사의 운항 관리 및 통제 시스템을 평가하는 대표적인 글로벌 표준입니다. 그 근간을 이루는 `IOSA Standards Manual(ISM)`은 여러 기능 영역으로 나뉘어 있으며, 이 중 `Section 1: Organization and Management Systems(ORG)`은 항공사 전체의 품질보증(Quality Assurance, QA)과 안전관리시스템(SMS) 뼈대를 규정하고, `Section 2: Flight Operations(FLT)`는 조종사 자격, 훈련, 표준운항절차(SOP), 운항통제 및 비행자료분석 등 운항본부 핵심 프로세스를 다룹니다.

| 구성 요소 | 핵심 기준 및 구조 | 운항 부문 실무 의미 |
|---|---|---|
| 표준 문서 체계 | `IOSA Standards Manual (ISM)` | 항공사 운영 전반을 포괄하는 IOSA 표준 및 권고사항(ISARPs)과 지침 자료(Guidance Material) 제공 |
| 기준 구분 | Standard(`shall`) vs Recommended Practice(`should`) | `shall` 항목 미충족 시 Finding 발행(등록 유지 위해 시정 필수); `should` 항목은 Observation으로 개선 권고 |
| `ORG` 섹션 역할 | 조직 거버넌스 · 품질보증(QA) · SMS | 운항본부 포함 전사 문서통제, 내부 감사 프로그램, 시정조치(CAPA) 추적, 경영검토 및 SMS 작동 검증 |
| `FLT` 섹션 역할 | 조종실 운항 · 훈련 · 안전 프로그램 | 조종사 자격·심사, FTL/피로관리, 운항매뉴얼(OM), 조종실 SOP, 기상·성능 기준 및 FDAP/비행안전 프로그램 검증 |
| 최신 패러다임 | `Risk-based IOSA` | 전 항공사 동일 체크리스트 방식에서 벗어나 항공사별 위험 프로파일 기반 맞춤 범위 선정 및 시스템 성숙도(Maturity) 평가 도입 |

{{< callout type="summary" title="3줄 핵심 요약" >}}
1. IOSA(`ISM`)의 `ORG`와 `FLT`는 운항 품질보증의 양대 축으로, `ORG`가 "내부 감사와 SMS가 제대로 돌아가는 시스템"을 요구한다면 `FLT`는 "조종실 절차, 훈련, 운항 기준이 현장에서 일관되게 이행되는가"를 검증합니다.
2. 모든 IOSA 평가 항목(ISARPs)은 문서화 여부(Documented)와 실제 현장 이행 여부(Implemented)를 동시에 확인하며, 부적합(Finding) 발생 시 근본원인 분석과 CAPA 완료가 필수입니다.
3. 최근 도입된 `Risk-based IOSA`는 단순 규정 적합성(Compliance) 확인을 넘어, 항공사의 고유 운항 위험요인에 집중하고 품질·안전 프로세스의 실질적 성숙도(Maturity)를 평가하는 방향으로 진화하고 있습니다.
{{< /callout >}}

---

## 2. 문서의 위치와 규정 계층 (Regulatory Context)

IOSA는 국가 항공당국(CAA)의 법적 감독이나 `ICAO Annex 6`·`Annex 19` 기준을 대체하는 규제는 아니지만, ICAO 표준과 글로벌 항공사 모범 사례를 감사 가능한 세부 명세(ISARPs)로 구체화한 사실상의 국제 산업 표준입니다. 코드셰어(Codeshare) 파트너십이나 IATA 회원 자격 유지를 위해 항공사가 자발적으로 수감하는 외부 3자 감사이지만, 실제 현장에서는 사내 운항 품질보증(Flight Ops QA)과 내부평가 프로그램(IEP)의 기준점으로 작동합니다.

```mermaid
flowchart TD
    ICAO["ICAO Annex 6 (운항) · Annex 19 (SMS) · Doc 8335"]
    ISM["IATA IOSA Standards Manual (ISM: ISARPs)"]
    ORG["ORG (조직 · 경영 · QA · SMS 거버넌스)"]
    FLT["FLT (운항본부 · 조종실 SOP · 훈련 · FDAP)"]
    QA["항공사 사내 운항 QA / IEP (지속적 내부 감사 · CAPA)"]
    RB["Risk-based IOSA 감사 (위험 프로파일 · 성숙도 평가)"]

    ICAO -->|"국제표준(SARPs) 반영"| ISM
    ISM --> ORG
    ISM --> FLT
    ORG -->|"내부 품질감사 · 문서통제 · SMS 기준"| QA
    FLT -->|"운항절차 · 조종사 훈련 · 비행안전 기준"| QA
    QA -->|"내부 적합성 · 성숙도 증빙"| RB
```

---

## 3. 핵심 구조 및 주요 내용 심층 정리

### 3.1 ORG 섹션: 운항 품질보증(QA)과 SMS의 시스템 백본

`ORG` 섹션은 항공사의 최고경영자(Accountable Executive)와 핵심 보직자(Post-holders)의 책임과 권한에서 출발하여, 모든 부문(특히 FLT, DSP, MNT 등)을 관통하는 품질 및 안전 관리 체계를 정의합니다.

| `ORG` 핵심 관리 영역 | 주요 감사 검증 포인트 | 운항본부(Flight Ops) 연계 의미 |
|---|---|---|
| 조직 구조 및 책임(Accountability) | 안전·품질에 대한 최종 책임자 지정, 운항·안전·품질 기능 간 명확한 권한 분리 | 운항본부장(VP Flight Ops)과 독립된 품질·안전 감시 라인의 견제와 균형 확보 |
| 문서 및 기록 관리(Documentation System) | 운항매뉴얼(FOM/OM), SOP, 개정본(Revision)의 적시 배포, 구본 폐기 및 접근성 통제 | 조종사가 EFB나 조종실에서 항상 최신 유효 버전의 절차와 차트를 참조하는지 확인 |
| 품질보증 프로그램(Quality Assurance) | 독립된 내부 감사원이 주기적으로 모든 ISARPs 및 자사 매뉴얼 준수 여부를 점검하고 CAPA 추적 | 운항본부 자체 점검에 그치지 않고 독립 QA 감사로 SOP 이탈·서류 누락을 객관적 적발 |
| 안전관리시스템(Safety Management) | 위험요인 식별(SRM), 안전보증(SA), 안전데이터 분석, 변화관리(MOC), 비상대응계획(ERP) | 운항 변경(신규 기종, 신규 취항지, 절차 개정) 시 사전 위험평가 수행 여부 증빙 |

### 3.2 FLT 섹션: 조종실 중심 운항 표준과 이행 검증

`FLT` 섹션은 운항본부의 전 주기를 다룹니다. 주요 하위 영역은 크게 운항 관리·조직(Management & Control), 승무원 자격 및 훈련(Training & Qualification), 운항 정책·절차(Line Operations / SOPs), 그리고 비행안전·데이터 프로그램(Safety & Equipment/Operations)으로 구조화됩니다.

1. 운항 관리 및 자원 통제
   - 운항본부 보직자의 자격 요건과 임무 정의, 운항 승무원과 운항관리사(Dispatcher) 간 운항통제(Operational Control) 협력 구조, 그리고 충분한 조종사 인력과 피로위험관리(FTL/FRMS) 체계 확보를 요구합니다.
2. 조종사 자격·훈련·심사 표준
   - 초기·전환·정기 훈련(또는 EBT/AQP 승인 프로그램), 시뮬레이터(FSTD) 및 기내 심사(Line Check) 기록 관리, 교관·검열관(Instructor/Evaluator) 자격 유지와 표준화를 검증합니다.
   - 특히 비정상/비상 절차, UPRT(비정상자세 예방·회복), 위험물·보안 등 필수 훈련 과목의 누락 없는 주기적 이수가 핵심 감사 대상입니다.
3. 조종실 표준운항절차(SOP) 및 비행 실행
   - PF(Pilot Flying)와 PM(Pilot Monitoring)의 역할 분담, 브리핑, 체크리스트 사용, 자동화 정책, 연료 관리, 악기상·저시정(LVO)·접근 안정화 기준(Stabilized Approach Criteria) 등 조종실 내 표준 행동 규범이 문서와 실제 비행에서 일치하는지 확인합니다.
4. 운항 안전프로그램 및 데이터 연계
   - 의무 중량 기준 항공기 등을 대상으로 비행자료분석 프로그램(FDAP)의 구축과 비징벌적 운영을 요구하며, 자발적 안전보고 및 필요시 LOSA 등 정상운항 안전진단 도구 활용을 통해 운항 위험을 감시하도록 합니다.

### 3.3 기존 체크리스트 IOSA vs. Risk-based IOSA 비교

과거 IOSA는 항공사의 규모나 노선 특성과 무관하게 동일한 수백 개의 ISARPs 문항을 기계적으로 대조하는 방식이었습니다. 그러나 최신 `Risk-based IOSA` 체계는 데이터 기반의 맞춤형 심층 감사로 전환되었습니다.

| 비교 항목 | 기존 IOSA (Checklist-based) | Risk-based IOSA |
|---|---|---|
| 감사 범위 선정 | 모든 수감 항공사에 동일한 전체 ISARPs 풀 일괄 적용 | 항공사의 운항 프로파일, 지역 위험요인(예: 활주로 이탈, GPS 간섭 등), 과거 감사·사고 이력을 반영해 중점 감사 범위 동적 조정 |
| 평가 초점 | 절차 문서 존재 및 표본 이행 기록 중심의 이분법적 적합성(Conformity) 판정 | 핵심 안전·품질 시스템(ORG·FLT 등)이 실제 위험을 얼마나 효과적으로 통제하는지 시스템 성숙도(Maturity)까지 평가 |
| 감사 자원 배분 | 저위험 일반 항목과 고위험 운항 항목에 유사한 감사 시간 소모 | 고위험·취약 영역에 감사원 시간과 심층 인터뷰·현장 관찰(Flight Observation)을 집중 투입 |
| 운항 QA에 주는 시사점 | "감사 대비 서류 정비" 위주의 대응 가능 | 일상적인 사내 데이터 분석(FDAP·보고서·내부감사)과 성숙한 SMS 작동이 없으면 외부 감사 방어가 불가능 |

---

## 4. 운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트

### 4.1 문서(Documented)와 이행(Implemented)의 간극 메우기

IOSA 감사에서 가장 빈번하게 운항본부가 고전하는 지점은 "매뉴얼(FOM/OM)에는 완벽하게 적혀 있지만(Documented), 현장 조종실이나 훈련 기록에서 이행 증빙(Implemented)이 깨지는 경우"입니다. 예를 들어 운항매뉴얼에는 모든 조종사가 특정 접근 브리핑 절차를 따르도록 명시해 두고도, 내부 감사나 시뮬레이터 관찰에서는 구형 절차로 비행하거나 EFB 개정본 동기화가 누락되어 있다면 즉시 Finding 사유가 됩니다.

```mermaid
flowchart LR
    DOC["ISARPs 요건 매핑 (ORG · FLT 기준 자사 매뉴얼 반영)"]
    EXEC["조종실 · 훈련 현장 이행 (SOP · 훈련 기록 · FDAP)"]
    AUDIT["사내 운항 QA / IEP 내부감사 (문서-현장 교차 검증)"]
    GAP["부적합(Finding) 식별 및 근본원인(RCA) 분석"]
    CAPA["CAPA 시정조치 수립 · 이행 · 효과성 검증"]

    DOC --> EXEC
    EXEC --> AUDIT
    AUDIT -->|"일치"| DOC
    AUDIT -->|"격차 발생"| GAP
    GAP --> CAPA
    CAPA -->|"프로세스 · 매뉴얼 · 훈련 개정"| DOC
```

{{< callout type="qms" title="운항 QA(IEP) 조직의 IOSA 상시 대비 전략" >}}
1. 감사 직전 일회성 문서 점검(Cramming) 탈피: `ORG`가 요구하는 내부 품질보증 프로그램은 연중 상시 순환해야 합니다. 최소 2년 또는 1년 주기 감사 계획 속에서 `FLT` 핵심 항목(자격 만료, 노선심사 주기, 안정화 접근 준수, EFB 개정 관리)을 분기별 표본 추출로 상시 검증해야 합니다.
2. CAPA의 근본원인(Root Cause) 깊이 확보: 단순 "담당자 주의 촉구"나 "재교육 완료" 식의 피상적 시정조치는 `Risk-based IOSA`의 성숙도 평가에서 낮은 점수를 받습니다. 왜 절차가 누락되었는지 시스템·일정·도구 결함을 찾아 프로세스를 재설계해야 합니다.
{{< /callout >}}

{{< callout type="ebt" title="FLT 훈련 요건과 EBT/CBTA의 조화" >}}
IOSA `FLT` 섹션은 전통적인 주기별 기동 심사뿐 아니라 국가 항공당국이 승인한 EBT(Evidence-Based Training) 또는 AQP 체계를 정식 훈련 표준으로 수용합니다. 운항본부는 `FLT`가 요구하는 필수 과목 이수 추적(Compliance Tracking)을 유지하면서도, `Doc 9995(EBT)` 기반의 역량 평가 데이터와 `FDAP` 초과치 추세를 훈련 커리큘럼 개정 회의록에 연결해 두면 IOSA 감사 시 "데이터 기반 훈련 효과성(Effectiveness)"을 가장 설득력 있게 입증할 수 있습니다.
{{< /callout >}}

### 4.2 현업 IOSA 대응 시 자주 부딪히는 병목

{{< callout type="warning" title="운항 품질 · 감사 현장의 3대 실무 병목" >}}
- 병목 1 — 부서 간 사일로(ORG-FLT-DSP-MNT 단절): `ORG`의 품질팀은 표준 문구를 관리하고, `FLT`는 운항매뉴얼을, `DSP`는 비행계획 절차를 각자 개정하다 보면 동일 사안(예: 연료 정책, MEL 제한 반영)에 대해 매뉴얼 간 모순이 발생합니다. → 해결: 교차 부문 규정 일치성 검증(Cross-manual Consistency Check)을 변경관리(MOC) 체크리스트에 의무화합니다.
- 병목 2 — 외주 훈련기관 및 코드셰어/리스(Wet Lease) 관리 공백: 자사 시뮬레이터가 아닌 외부 훈련센터(ATO) 위탁 시 교관 자격 표준화와 훈련 기록 무결성 증빙이 누락되기 쉽습니다. → 해결: `ORG` 외주 공급자 관리(External Service Provider Monitoring) 절차에 따라 ATO 현장 품질감사를 정례화합니다.
- 병목 3 — Risk-based IOSA 전환에 대한 준비 부족: 서류만 갖추면 통과하던 과거 관성 때문에, 조종실 관찰(Flight Observation)이나 성숙도 인터뷰에서 현장 조종사가 자사 SMS 위험요인이나 보고 피드백을 설명하지 못하는 사례가 발생합니다. → 해결: 주요 운항 위험과 CAPA 개선 결과를 조종사 브리핑·뉴스레터로 상시 공유해 현장 인식을 동기화합니다.
{{< /callout >}}

---

## 5. 관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)

| 비교 항목 | `IATA IOSA` (`ORG` · `FLT`) | `ICAO Annex 6 Part I` · `Doc 8335` | `FAA AC 120-59B` (IEP) · `AC 120-71B` (SOP) |
|---|---|---|---|
| 규범적 성격 | 글로벌 항공산업 표준 감사(회원사·제휴사 상호 인정 체계) | 국가 간 법적 구속력을 갖는 국제표준(SARPs) 및 당국 감독 지침 | 미국 연방항공청(FAA)의 운항사 내부평가(IEP) 및 조종실 SOP/PM 공식 지침 |
| 품질·안전 통합 구조 | `ORG`에서 QA(적합성 감사)와 SMS(위험관리)를 동일 경영 프레임으로 통합 요구 | `Annex 6`의 품질시스템과 `Annex 19`의 SMS를 국가 감독(`Doc 8335`)을 통해 점검 | `AC 120-59B`의 독립 내부평가(IEP) 데이터를 `14 CFR Part 5` SMS 안전보증(§ 5.71)에 투입 |
| 운항 현장 검증 | `FLT` ISARPs 기반 문서·기록 검증 + 조종실/현장 관찰(특히 Risk-based IOSA) | 운항증명(AOC) 발급·유지 심사 및 정기 노선·기지 검사 | `AC 120-71B` 기반 PF/PM 교차확인, 체크리스트, 안정화 접근 절차 표준 검증 |
| 진화 방향 | 체크리스트 적합성 확인 → 위험 기반(Risk-based) 성숙도 평가 | 규정 준수(Compliance-based) → 성과 기반 감독(Performance-based Oversight) | 사후 적발 감사 → 데이터 기반 지속적 안전보증(SA) 및 자발적 개선 생태계 |

---

## 6. 참고 문서 및 안내 (References)

- `IATA IOSA Standards Manual (ISM)` — Section 1: Organization and Management Systems (ORG) & Section 2: Flight Operations (FLT)
- `IATA` — Risk-Based IOSA Program Documentation & Guidance
- `ICAO Annex 6 Part I` — Operation of Aircraft: International Commercial Air Transport — Aeroplanes
- `ICAO Doc 8335` — Manual of Procedures for Operations Inspection, Certification and Continued Surveillance
- `FAA AC 120-59B` — Internal Evaluation Programs

> 안내: 본 글은 IATA IOSA 공개 구조와 운항 품질경영 원칙을 바탕으로 작성된 학습·실무 해설 요약본입니다. 실제 IOSA 수감 및 적합성 매핑(Checklist Preparation) 시에는 반드시 해당 감사 주기에 유효한 공식 최신판 IATA IOSA Standards Manual(ISM) 원문과 개정부록을 확인하시기 바랍니다.
