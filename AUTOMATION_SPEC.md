# Aviation Safety & EBT Archive — 자동화 실행 지침서 (AUTOMATION_SPEC)

이 문서는 Antigravity 스케줄 자동화(**매주 화·금 오전 09:00 `America/New_York`**)가 매 실행마다 읽고 그대로 수행하는 표준 작업 절차(SOP)입니다.

---

## Step 1. 프로젝트 상태 로드
1. 아래 파일들을 읽습니다:
   - `C:/Users/songh/.gemini/antigravity/scratch/aviation-safety-archive/roadmap/config.json`
   - `C:/Users/songh/.gemini/antigravity/scratch/aviation-safety-archive/roadmap/master_roadmap.json`
   - `C:/Users/songh/.gemini/antigravity/scratch/aviation-safety-archive/roadmap/style_guide.md`
2. 한 번의 실행에서 **정확히 1편** (`posts_per_run: 1`)의 고품질 글을 생성합니다.

---

## Step 2. 입력 소스 우선순위 결정 (3단계 큐)

### 우선순위 1 — 로컬 ICAO Inbox (`inbox/icao/`)
- `inbox/icao/` 폴더에 `README.md` 외에 처리되지 않은 파일(`.pdf`, `.txt`, `.md`)이 있는지 확인합니다.
- 새 파일이 있으면:
  1. `read_file`로 문서의 목차·핵심 섹션을 직접 읽습니다. (대용량 PDF는 필요한 구간을 나눠서 핵심 위주로 읽음)
  2. **저작권 준수**: 원문을 그대로 복사·전재하지 않고, `style_guide.md`에 따라 구조화된 한국어 요약·다이어그램·실무 인사이트로 재구성합니다.
  3. `master_roadmap.json`에 대응하는 항목이 있으면 해당 항목을 `local_icao_pdf` 소스로 업그레이드/완료 처리하고, 없으면 새 항목으로 추가합니다.
  4. 발행 글 작성 완료 후, 원본 파일을 `inbox/processed/`로 이동합니다. (단, `.gitignore`에 의해 원본 PDF는 절대 Git에 커밋되지 않습니다.)

### 우선순위 2 — Google Drive Inbox (`Aviation-Blog-Inbox`, ICAO 외 FAA/참고자료)
- `config.json`의 `gdrive_inbox_folder_id` (또는 폴더명 `Aviation-Blog-Inbox` 검색)를 `gdrive readonly ls`로 조회합니다.
- `master_roadmap.json`의 `processed_gdrive_file_ids`에 없는 새 파일이 있으면:
  1. `gdrive readonly download` (또는 Google Docs의 경우 `gdrive readonly export --format md`)로 `cache/gdrive/`에 저장합니다.
  2. 파일을 읽고 핵심 내용을 분석해 `style_guide.md`에 따라 글을 작성합니다.
  3. 처리 완료된 파일 ID를 `master_roadmap.json`의 `processed_gdrive_file_ids`에 기록하고, `cache/gdrive/`의 임시 파일은 삭제합니다.
- *(참고: 만약 `gdrive` CLI가 일시적으로 접근 불가하거나 폴더가 비어 있으면 중단하지 않고 우선순위 3으로 진행합니다.)*

### 우선순위 3 — 마스터 로드맵 자동 진행 (`roadmap/master_roadmap.json`)
- 우선순위 1, 2에 대기 파일이 없으면 `master_roadmap.json`의 `items` 중 `status`가 `"queued"`인 첫 번째 항목을 선택합니다.
- `search_web`으로 공식 FAA(`faa.gov`)·ICAO(`icao.int`) 최신 정보와 정확한 조항·구조·개정 현황을 교차 검증한 뒤 글을 작성합니다.
- 모든 `items`가 `"published"` 상태라면, 최신 항공안전(SMS/FDAP/FOQA/EBT/CBTA) 동향 또는 심층 실무 주제(예: EBT IRR 통계 분석, FOQA 이상탐지 머신러닝 적용 등)를 새 항목으로 로드맵에 추가하고 작성합니다.

---

## Step 3. 포스트 작성 및 검증
1. `roadmap/style_guide.md`의 Frontmatter 및 본문 6단계 구조와 Mermaid 규칙을 100% 준수해 `content/posts/<category>/<YYYY-MM-DD>-<slug>.md`를 생성합니다.
2. 생성된 Markdown 파일의 YAML frontmatter 문법, Mermaid 구문, 저작권 준수 여부를 자체 점검합니다.
3. `roadmap/master_roadmap.json`에서 해당 항목의 `status`를 `"published"`, `published_file`과 `published_at`을 갱신합니다.
4. `DASHBOARD.md` (전체 발행 현황표)를 최신 상태로 업데이트합니다.

---

## Step 4. 자동 배포 (GitHub 연동 여부에 따라 분기)
- `roadmap/config.json`의 `publishing.git_publish_enabled` 값을 확인합니다:
  - **`false` (로컬 준비 모드)**: 로컬 저장소(`content/posts/...`)에 저장 완료 후 요약 로그만 남깁니다.
  - **`true` (GitHub Pages 100% 무인 발행 모드)**:
    1. `git -C C:\Users\songh\.gemini\antigravity\scratch\aviation-safety-archive status`로 `inbox/icao/*.pdf`나 `cache/` 파일이 스테이징되지 않았는지 확인합니다.
    2. `git -C C:\Users\songh\.gemini\antigravity\scratch\aviation-safety-archive add content/ roadmap/master_roadmap.json DASHBOARD.md`
    3. `git -C C:\Users\songh\.gemini\antigravity\scratch\aviation-safety-archive commit -m "post: <doc_ref> <title_ko 요약>"`
    4. `git -C C:\Users\songh\.gemini\antigravity\scratch\aviation-safety-archive push origin main` (네트워크 접근 필요)
    5. Push가 완료되면 GitHub Actions(`.github/workflows/hugo.yml`)가 자동으로 Hugo 빌드 및 GitHub Pages(`https://Duke2116.github.io/aviation-safety-archive/`) 라이브 배포를 완료합니다.

---

## Step 5. 결과 리포트
- 이번 실행에서 처리한 소스(로컬 ICAO / Google Drive / 로드맵), 생성된 파일 경로, 다음 예정 주제, Git 배포 상태를 간결하게 보고합니다.
