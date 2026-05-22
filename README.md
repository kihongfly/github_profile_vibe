# GitHub Pages 개발자 포트폴리오

빌드 도구 없이 GitHub Pages에 바로 배포할 수 있는 정적 개발자 포트폴리오입니다. 한국어
placeholder 콘텐츠가 들어 있으며, 이름과 프로젝트 정보만 바꾸면 개인 포트폴리오로 사용할 수
있습니다.

## 파일 구성

- `index.html`: 사이트 구조와 포트폴리오 콘텐츠
- `styles.css`: 반응형 레이아웃과 시각 스타일
- `script.js`: 모바일 메뉴, 현재 섹션 하이라이트, 연도 표시
- `assets/`: Hero와 프로젝트 썸네일 이미지

## 로컬 미리보기

브라우저에서 `index.html`을 직접 열면 됩니다. 로컬 서버로 확인하고 싶다면 아래 명령을 사용할 수
있습니다.

```powershell
python -m http.server 8080
```

그 다음 `http://localhost:8080`으로 접속합니다.

## 실제 정보로 교체할 값

`index.html`에서 아래 placeholder를 검색해 실제 정보로 바꾸세요.

- `이름을 입력하세요`
- `hello@example.com`
- `https://github.com/username`
- `https://www.linkedin.com/in/username`
- `Resume` 링크의 `href="#"`
- 프로젝트명, 설명, 성과, 저장소 링크, 데모 링크

## GitHub Pages 배포

프로젝트 사이트 배포 기준입니다.

1. GitHub에서 새 저장소를 만듭니다.
2. 이 폴더를 저장소에 push합니다.
3. GitHub 저장소의 `Settings` → `Pages`로 이동합니다.
4. `Build and deployment`의 `Source`를 `GitHub Actions`로 선택합니다.
5. `Actions` 탭에서 `Deploy to GitHub Pages` workflow를 실행하거나 `main` 브랜치에 push합니다.
6. 배포가 끝나면 `https://username.github.io/repo-name/` 주소로 접속합니다.

정적 상대 경로를 사용하므로 프로젝트 사이트 경로에서도 CSS, JavaScript, 이미지가 정상 로드됩니다.
