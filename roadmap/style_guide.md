# 블로그 글 작성 스타일 및 저작권 준수 가이드

## 1. 저작권 및 출처 원칙 (필수)
- **FAA 문서 (14 CFR, AC, Order 등)**: 미국 연방정부 퍼블릭 도메인이므로 공식 기준을 충실히 정리하고 원문 문서 번호·최신 개정판을 명시합니다.
- **ICAO 문서 (Annex, Doc 등)**: 유료 저작물입니다.
  - **절대 금지**: 원문 영어/번역 문장을 장문 그대로 복사·전재하거나, 원본 PDF/도표 이미지를 그대로 첨부하는 행위.
  - **허용 및 권장**: 본인이 열람한 자료를 바탕으로 **구조적 요약, 핵심 개념 재구성, 실무 적용 포인트, 직접 그린 Mermaid 다이어그램, 타 규정과의 교차 비교** 등 2차 학습·해설 콘텐츠로 작성합니다.
  - 글 하단에 반드시 `참고 문서(References)` 섹션을 두고 공식 문서 번호와 제목을 정확히 표기합니다.

## 2. Hugo Frontmatter 규격
모든 글은 `content/posts/<category>/<YYYY-MM-DD>-<slug>.md` 경로에 저장하며, 아래 YAML 프론트매터를 반드시 포함합니다.

```yaml
---
title: "문서번호: 핵심 주제 제목"
date: 2026-12-14T09:00:00-05:00
draft: false
categories:
  - "sms-data" # sms-data | ebt-cbta | cross-reference 중 택 1
tags:
  - "ICAO"     # 또는 "FAA"
  - "SMS"      # 핵심 키워드 4~7개
summary: "검색 결과와 목록 카드에 노출되는 1~2문장 핵심 요약"
doc_ref: "FAA AC 120-92D"
source_mode: "public_official" # local_icao_pdf | gdrive_doc | public_official | synthesis
ShowToc: true
TocOpen: true
---
```

## 3. 표준 본문 구성 (깊이 있는 실무형 아카이브)
1. **Executive Summary (한눈에 보기)**: 이 문서가 왜 중요한지, 핵심 목적·적용 대상·데이터/훈련 관점 핵심 메시지를 표(Table)와 3줄 요약으로 제시.
2. **문서의 위치와 규정 계층 (Regulatory Context)**: 상위 규정(예: Annex 19 ↔ Doc 9859, 14 CFR Part 5 ↔ AC 120-92D) 및 연관 문서와의 관계를 **Mermaid 다이어그램**으로 시각화.
3. **핵심 구조 및 주요 내용 심층 정리**: 장/구성요소별 핵심 메커니즘을 구조화(불릿 + 비교표 활용, 단순 나열 지양).
4. **데이터 기반 안전관리 / EBT·CBTA 관점 실무 인사이트**:
   - 어떤 데이터를 어떻게 수집·가공·보호하는가?
   - 지표(SPI/SPT, Exceedance, OB Grading, IRR 등)를 실제 운항·훈련 의사결정에 어떻게 연결하는가?
   - 현업(항공사 SMS/FOQA/훈련부서) 도입 시 자주 부딪히는 병목과 해결 포인트.
5. **관련 ICAO · FAA 교차 참조 (Cross-Reference)**: 대응되는 타 기관 문서와의 공통점·차이점 요약.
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
