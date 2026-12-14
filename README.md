# Aviation Safety & EBT Archive

ICAO Annex/Doc 및 FAA 규정을 중심으로 **데이터 기반 항공안전관리(SMS · FDAP/FOQA · Safety Intelligence)**와 **EBT/CBTA · AQP** 문서를 체계적으로 정리하고, **GitHub Pages (Hugo + PaperMod)**로 100% 무인 자동 발행하는 로컬 자동화 블로그 프로젝트입니다.

## 주요 구조
- `content/posts/`: 자동 발행되는 블로그 글 (`sms-data`, `ebt-cbta`, `cross-reference`)
- `inbox/icao/`: **[로컬]** 도서관(AV-DATA 등)에서 직접 다운로드한 ICAO PDF를 넣어두는 폴더 (`.gitignore`로 GitHub 업로드 원천 차단)
- **Google Drive (`Aviation-Blog-Inbox`)**: ICAO 외 FAA 문서·논문·메모 등을 올려두면 자동으로 읽어 분석
- `roadmap/master_roadmap.json`: 22편 마스터 커리큘럼 및 발행 상태 추적 DB
- `roadmap/style_guide.md`: 일관된 글 템플릿, 저작권 준수 원칙, Mermaid 다이어그램 규칙
- `AUTOMATION_SPEC.md`: 매주 화·금 오전 9시(`America/New_York`) Antigravity 스케줄 자동화가 실행하는 작업 지침서
- `DASHBOARD.md`: 전체 발행 현황표
- `.github/workflows/hugo.yml`: GitHub 푸시 즉시 Hugo + PaperMod 빌드 및 GitHub Pages 라이브 배포 워크플로우

## 일상 운영 방법 (초간단!)
1. **아무것도 안 넣어도**: 매주 화·금 오전 9시(`America/New_York`)에 마스터 로드맵 순서대로 FAA·공개 ICAO 문서를 자동 분석해 1편씩 작성합니다.
2. **ICAO PDF 정리하고 싶을 때**: PDF 파일을 `inbox/icao/` 폴더에 복사해 두면 다음 실행 때 **최우선**으로 요약·정리 후 `inbox/processed/`로 이동합니다.
3. **FAA 등 기타 자료 정리하고 싶을 때**: Google Drive의 `Aviation-Blog-Inbox` 폴더에 올려두면 자동으로 내려받아 분석합니다.
4. **GitHub Pages 라이브 연결**: GitHub 계정을 만드신 뒤 [`GITHUB_SETUP.md`](./GITHUB_SETUP.md)를 따라 5분 만에 100% 무인 자동 배포로 전환할 수 있습니다.
