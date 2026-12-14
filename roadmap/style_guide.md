# 블로그 글 작성 스타일 및 저작권 준수 가이드

## 1. 주제 범위 원칙 — 운항 부문 집중 (Flight Operations Scope Rule)
- 이 블로그는 **조종사·운항본부(Flight Operations) 관점**의 데이터 기반 안전·품질·훈련 아카이브입니다.
- **핵심 집중 분야**:
  - **운항 안전관리 (SMS · Safety Intelligence)**: Annex 19, Doc 9859, Doc 10000(FDAP), Doc 10159, Doc 10151, 14 CFR Part 5, AC 120-92D, AC 120-82(FOQA), AC 120-66C(ASAP), AC 120-90(LOSA), ASIAS
  - **운항 품질경영 (Flight Ops QA · IEP · SOP)**: FAA AC 120-59B(운항 IEP), AC 120-71B(조종실 SOP · Pilot Monitoring), ICAO Doc 8335 & Annex 6 Part I, ICAO Doc 9803(LOSA), IATA IOSA(ORG · FLT)
  - **역량·증거 기반 조종사 훈련 (EBT · CBTA · AQP)**: Doc 9995, Doc 9868, Doc 9941, Doc 10011, Annex 1/6, AC 120-54A(AQP)
  - **운항 통합경영 (`integration`)**: 운항 SMS + 운항 QA(IEP·IOSA) + FOQA/ASAP/LOSA 데이터 융합 + EBT/CBTA 폐루프 통합 아키텍처 *(참고: 개별 문서 간 ICAO vs FAA 비교는 독립 탭이 아니라 각 문서 글의 5번 섹션에 직접 수록합니다.)*
- **전사/타 부문 연계 기준**: 정비·제작·공항·객실 등 타 부문 내용은 **운항 안전·조종실 운항품질과 직접 맞닿는 인터페이스**(예: 중착륙 데이터 연동, MEL/감항 상태 확인, `§ 5.57` 외부 위험 통보)에 한해서만 간결하게 언급하고, 제조·MRO 단독 품질표준을 중심 주제로 삼지 않습니다.

## 2. 저작권 및 출처 원칙 (필수)
- **FAA 문서 (14 CFR, AC, Order 등)**: 미국 연방정부 퍼블릭 도메인이므로 공식 기준을 충실히 정리하고 원문 문서 번호·최신 개정판을 명시합니다.
- **ICAO / IATA 문서 (Annex, Doc, IOSA 등)**: 유료·회원 저작물입니다.
  - **절대 금지**: 원문 영어/번역 문장을 장문 그대로 복사·전재하거나, 원본 PDF/도표 이미지를 그대로 첨부하는 행위.
  - **허용 및 권장**: 본인이 열람한 자료를 바탕으로 **구조적 요약, 핵심 개념 재구성, 실무 적용 포인트, 직접 그린 Mermaid 다이어그램, 타 규정과의 교차 비교** 등 2차 학습·해설 콘텐츠로 작성합니다.
  - 글 하단에 반드시 `참고 문서(References)` 섹션을 두고 공식 문서 번호와 제목을 정확히 표기합니다.

## 3. Hugo Frontmatter 규격
모든 글은 `content/posts/<category>/<YYYY-MM-DD>-<slug>.md` 경로에 저장하며, 아래 YAML 프론트매터를 반드시 포함합니다.
- **중요**: `date`는 반드시 **실행 시점의 현재 로컬 시각(또는 과거 시각)**으로 기록하며, 미래 시각을 넣지 않습니다. (GitHub Actions UTC 시간차로 글이 누락되지 않도록 주의)

```yaml
---
title: "문서번호: 핵심 주제 제목"
date: 2026-12-14T02:00:00-05:00
draft: false
categories:
  - "sms-data" # sms-data | qms-quality | ebt-cbta | integration 중 택 1
tags:
  - "ICAO"     # 또는 "FAA" / "IATA"
  - "SMS"      # 핵심 키워드 4~7개
summary: "검색 결과와 목록 카드에 노출되는 1~2문장 핵심 요약"
doc_ref: "FAA AC 120-92D"
source_mode: "public_official" # local_icao_pdf | gdrive_doc | public_official | synthesis
ShowToc: true
TocOpen: true
---
```

## 4. 표준 본문 구성 및 시각적 가독성 규칙 (필수)
흑백 줄글 나열을 피하고 스캔 가독성이 높은 전문 에디토리얼 문서를 만들기 위해, **모든 글에 표(Table) · Mermaid 다이어그램 · 콜아웃 블록**을 적극 활용합니다.
- `> [!NOTE]` (파란색 참고), `> [!IMPORTANT]` (초록/네이비 핵심 요약), `> [!WARNING]` (호박색 주의·예외 조항) 또는 `{{</* callout */>}}` 숏코드를 적재적소에 사용합니다.
- 일반 인용구(`> 원문 발췌`)는 FAA/ICAO 공식 조항 원문을 인용할 때 사용합니다.

1. **Executive Summary (한눈에 보기)**: 핵심 목적·운항 적용 대상·데이터/품질/훈련 관점 메시지를 요약 표(Table) + `{{< callout type="summary" title="3줄 핵심 요약" >}}` 박스로 제시.
2. **문서의 위치와 규정 계층 (Regulatory Context)**: 상위 규정(예: Annex 19 ↔ Doc 9859, Part 5 ↔ AC 120-92D, Annex 6 ↔ Doc 8335/IOSA FLT) 및 연관 문서와의 관계를 **Mermaid 다이어그램**으로 시각화.
3. **핵심 구조 및 주요 내용 심층 정리**: 장/구성요소별 핵심 메커니즘을 구조화(비교표 + 핵심 포인트 위주).
4. **운항 SMS · 운항 QA(IEP/SOP) · EBT/CBTA 관점 실무 인사이트**:
   - 어떤 운항 데이터를 어떻게 수집·가공·보호하는가?
   - 지표(SPI/SPT, Exceedance, SOP 준수율, CAPA, OB Grading, IRR 등)를 실제 운항·훈련 의사결정에 어떻게 연결하는가?
   - `{{< callout type="insight" ... >}}`, `{{< callout type="qms" ... >}}`, `{{< callout type="ebt" ... >}}`, `{{< callout type="warning" ... >}}` 숏코드를 적재적소에 배치해 핵심 인사이트·운항 품질 연계·훈련 연계·현업 병목을 시각적으로 구분합니다.
5. **관련 ICAO · FAA · IATA 교차 참조 (Cross-Reference)**: 대응되는 타 기관 문서와의 공통점·차이점 요약표를 **각 개별 문서 글 안에서 직접 제공**합니다. (독립 비교 전용 글이 아니라 해당 문서를 읽는 즉시 상호 대조할 수 있게 구성)
6. **참고 문서 및 안내 (References)**: 공식 문서명, 문서번호, 본 글이 공식 원문의 학습 요약본임을 명시하는 안내 문구.

## 5. Mermaid 다이어그램 작성 규칙
- 지원 타입만 사용: `flowchart TD`, `flowchart LR`, `sequenceDiagram`, `stateDiagram-v2`
- 괄호 `()` 나 대괄호 `[]` 등 특수문자가 포함된 노드 라벨은 반드시 큰따옴표로 감쌉니다: `A["안전보증 (Safety Assurance)"]`
- HTML 태그(`<br>` 등)는 라벨에 쓰지 않습니다.
- 글 1편당 최소 1개 이상의 고품질 다이어그램을 포함합니다.

## 6. 어조 및 강조 표시 금지 규칙 (필수)
- 전문적이면서도 명쾌한 한국어 기술 블로그 문체 (`~합니다` 체).
- **본문 내 `**...**` 강조 표시 사용 금지**:
  - 한국어 조사와 괄호가 섞인 `**...)**에`, `**...)**가`, `**...)**는` 패턴은 CommonMark/Goldmark 마크다운 파서가 닫힘 기호로 인식하지 못해 블로그 본문에 `**` 문자가 그대로 노출되는 문제를 일으키며, 중간중간 굵은 글씨가 많으면 가독성도 떨어집니다.
  - 따라서 글 본문, 목록, 표 셀, `callout` 내부에서 `**` 마크다운 강조 표시를 일절 쓰지 않습니다. 시각적 구분이 필요할 때는 제목(`##`, `###`), 표(Table), `callout` 박스, 인라인 코드(`` `14 CFR Part 5` ``), 그리고 Mermaid 다이어그램을 사용합니다.
- 항공 전문 용어는 처음 등장할 때 한국어(영문 원어, 약어) 형식으로 병기 (예: 안전성과지표(Safety Performance Indicator, SPI)).
- 확인되지 않은 조항 번호·수치·연도는 절대 추측해서 쓰지 않습니다.
