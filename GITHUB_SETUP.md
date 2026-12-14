# GitHub Pages 100% 무인 자동 발행 연결 가이드 (5분 세팅)

현재 프로젝트는 로컬에서 글이 자동 생성·축적되도록 구성되어 있으며, 아래 5단계만 완료하면 **매주 화·금 오전 9시 글 작성 직후 전 세계에 공개되는 GitHub Pages 블로그로 100% 무인 자동 배포**됩니다.

---

## Step 1. GitHub 계정 및 빈 저장소 생성
1. [github.com](https://github.com)에서 무료 계정을 생성합니다.
2. 우측 상단 `+` → **New repository** 클릭:
   - Repository name: `aviation-safety-archive`
   - Visibility: **Public** (무료 GitHub Pages 사용을 위해 필수)
   - `Add a README` 등은 체크하지 않고 **Create repository** 클릭

## Step 2. PC에 Git 및 GitHub CLI 설치
PowerShell을 열고 아래 두 줄을 실행합니다 (또는 [git-scm.com](https://git-scm.com)에서 설치):

```powershell
winget install --id Git.Git -e --source winget
winget install --id GitHub.cli -e --source winget
```

설치 후 PowerShell을 다시 열고 GitHub 로그인 + Git 이름/이메일 설정:

```powershell
gh auth login
git config --global user.name "YOUR_NAME"
git config --global user.email "YOUR_EMAIL"
```

## Step 3. `hugo.yaml`의 주소 수정 후 첫 푸시
1. `hugo.yaml` 1번째 줄의 `YOUR_GITHUB_USERNAME`을 본인 GitHub 아이디로 바꿉니다.
2. 프로젝트 폴더에서 첫 푸시를 실행합니다:

```powershell
cd C:\Users\songh\.gemini\antigravity\scratch\aviation-safety-archive
git init -b main
git add .
git commit -m "chore: initial aviation safety & EBT archive setup"
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/aviation-safety-archive.git
git push -u origin main
```

> **안전 확인**: `.gitignore`에 `inbox/icao/*.pdf`와 `inbox/processed/`가 등록되어 있으므로 로컬 ICAO PDF 원본은 절대 GitHub에 올라가지 않습니다.

## Step 4. GitHub Pages 활성화 (1회만)
1. GitHub 저장소 페이지 → **Settings** → 좌측 **Pages** 클릭
2. **Build and deployment → Source**를 **GitHub Actions**로 변경
3. 상단 **Actions** 탭에서 `Deploy Hugo site to GitHub Pages` 워크플로우가 초록색 체크가 되면 블로그 완성!
   - 접속 주소: `https://YOUR_GITHUB_USERNAME.github.io/aviation-safety-archive/`

## Step 5. 무인 자동 배포 스위치 켜기
1. `roadmap/config.json`에서 아래 값을 `true`로 변경합니다:
   ```json
   "git_publish_enabled": true
   ```
2. Antigravity 채팅에서 **"GitHub 연동 끝냈어, 자동화 권한에 git push 추가하고 테스트해줘"**라고 말씀하시면, 스케줄 자동화에 `git add`/`git commit`/`git push` 권한까지 깔끔하게 연결해 드립니다!
