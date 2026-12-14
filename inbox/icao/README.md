# 로컬 ICAO PDF 입력 폴더 (`inbox/icao/`)

AV-DATA 등 도서관에서 **본인이 직접 합법적으로 열람·다운로드한 ICAO Annex / Doc PDF**를 이 폴더에 넣어두세요.

## 동작 방식
1. 매주 화·금 오전 9시(`America/New_York`) 자동화 실행 시 이 폴더를 **최우선**으로 확인합니다.
2. 새 PDF가 있으면 내용을 분석하여 저작권을 준수하는 **한국어 요약·체계도·실무 해설 글**로 자동 작성합니다.
3. 처리된 원본 PDF는 `inbox/processed/`로 이동됩니다.
4. **보안·저작권 안전장치**: `.gitignore`에 의해 이 폴더와 `inbox/processed/`의 모든 PDF는 **절대 GitHub에 업로드되지 않습니다**.

## 추천 파일명 예시
- `ICAO_Annex19_Ed2.pdf`
- `ICAO_Doc9859_SMM_Ed4.pdf`
- `ICAO_Doc9995_EBT.pdf`
- `ICAO_Doc9868_PANS-TRG.pdf`
- `ICAO_Doc10000_FDAP.pdf`
- `ICAO_Doc10159_SafetyIntelligence.pdf`
