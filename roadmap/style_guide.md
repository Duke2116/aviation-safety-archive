# 블로그 글 작성 스타일 및 저작권 준수 가이드

## 1. 저작권 및 출처 원칙 (필수)
- **FAA 문서 (14 CFR, AC, Order 등)**: 미국 연방정부 퍼블릭 도메인이므로 공식 기준을 충실히 정리하고 원문 문서 번호·최신 개정판을 명시합니다.
- **ICAO / IAQG 문서 (Annex, Doc, AS9100/AS9110 등)**: 유료 저작물입니다.
  - **절대 금지**: 원문 영어/번역 문장을 장문 그대로 복사·전재하거나, 원본 PDF/도표 이미지를 그대로 첨부하는 행위.
  - **허용 및 권장**: 본인이 열람한 자료를 바탕으로 **구조적 요약, 핵심 개념 재구성, 실무 적용 포인트, 직접 그린 Mermaid 다이어그램, 타 규정과의 교차 비교** 등 2차 학습·해설 콘텐츠로 작성합니다.
  - 글 하단에 반드시 `참고 문서(References)` 섹션을 두고 공식 문서 번호와 제목을 정확히 표기합니다.

## 2. Hugo Frontmatter 규격
모든 글은 `content/posts/<category>/<YYYY-MM-DD>-<slug>.md` 경로에 저장하며, 아래 YAML 프론트매터를 반드시 포함합니다.
- **중요**: `date`는 반드시 **실행 시점의 현재 로컬 시각(또는 과거 시각)**으로 기록하며, 미래 시각을 넣지 않습니다. (예: GitHub Actions UTC 시간차로 글이 누락되지 않도록 주의)

```yaml
---
title: "문서번호: 핵심 주제 제목"
date: 2026-12-14T09:00:00-05:00
draft: false
categories:
  - "sms-data" # sms-data | qms-quality | ebt-cbta | cross-reference 중 택 1
tags:
  - "ICAO"     # 또는 "FAA" / "IAQG"
  - "SMS"      # 핵심 키워드 4~7개
summary: "검색 결과와 목록 카드에 노출되는 1~2문장 핵심 요약"
doc_ref: "FAA AC 120-92D"
source_mode: "public_official" # local_icao_pdf | gdrive_doc | public_official | synthesis
ShowToc: true
TocOpen: true
---
```

## 3. 표준 본문 구성 및 시각적 가독성 규칙 (필수)
흑백 줄글 나열을 피하고 스캔 가독성이 높은 전문 에디토리얼 문서를 만들기 위해, **모든 글에 표(Table) · Mermaid 다이어그램 · `{{</* callout */>}}` 숏코드**를 적극 활용합니다.

1. **Executive Summary (한눈에 보기)**: 핵심 목적·적용 대상·데이터/품질/훈련 관점 메시지를 요약 표(Table) + `{{< callout type="summary" title="3줄 핵심 요약" >}}` 박스로 제시.
2. **문서의 위치와 규정 계층 (Regulatory Context)**: 상위 규정(예: Annex 19 ↔ Doc 9859, Part 5 ↔ AC 120-92D, ISO 9001 ↔ AS9100/AS9110) 및 연관 문서와의 관계를 **Mermaid 다이어그램**으로 시각화.
3. **핵심 구조 및 주요 내용 심층 정리**: 장/구성요소별 핵심 메커니즘을 구조화(비교표 + 핵심 포인트 위주).
4. **SMS · QMS(IEP/AS9100) · EBT/CBTA 관점 실무 인사이트**:
   - 어떤 데이터를 어떻게 수집·가공·보호하는가?
   - 지표(SPI/SPT, Exceedance, 품질 CAPA/OTD, OB Grading, IRR 등)를 실제 운항·정비·훈련 의사결정에 어떻게 연결하는가?
   - `{{< callout type="insight" ... >}}`, `{{< callout type="qms" ... >}}`, `{{< callout type="ebt" ... >}}`, `{{< callout type="warning" ... >}}` 숏코드를 적재적소에 배치해 핵심 인사이트·품질 연계·훈련 연계·현업 병목을 시각적으로 구분합니다.
5. **관련 ICAO · FAA · IAQG 교차 참조 (Cross-Reference)**: 대응되는 타 기관 문서와의 공통점·차이점 요약표.
6. **참고 문서 및 안내 (References)**: 공식 문서명, 문서번호, 본 글이 공식 원문의 학습 요약본임을 명시하는 안내 문구.

## 4. Mermaid 다이어그램 작성 규칙
- 지원 타입만 사용: `flowchart TD`, `flowchart LR`, `sequenceDiagram`, `stateDiagram-v2`
- 괄호 `()` 나 대괄호 `[]` 등 특수문자가 포함된 노드 라벨은 반드시 큰따옴표로 감쌉니다: `A["안전보증 (Safety Assurance)"]`
- HTML 태그(`<br>` 등)는 라벨에 쓰지 않습니다.
- 글 1편당 최소 1개 이상의 고품질 다이어그램을 포함합니다.

## 5. 어조 및 품질 기준
- 전문적이면서도 명쾌한 한국어 기술 블로그 문체 (`~합니다` 체).
- 항공 전문 용어는 처음 등장할 때 **한국어(영문 원어, 약어)** 형식으로 병기 (예: 안전성과지표(Safety Performance Indicator, SPI)).
- 확인되지 않은 조항 번호·수치·연도는 절대 추측해서 쓰지 않습니다.
