# DINGCLE

DINGCLE의 모빌리티·항법 소프트웨어, 클라우드 플랫폼 및 소프트웨어 개발 사업 소개 사이트입니다.

`public/index.html`을 브라우저에서 열면 로컬에서 볼 수 있습니다. 별도 설치나 빌드는 필요하지 않습니다.

## Vercel 배포

1. 이 폴더의 파일을 GitHub 저장소의 루트에 올립니다. `vercel.json`과 `public`이 같은 위치에 있어야 합니다.
2. Vercel 대시보드의 **Add New → Project**에서 해당 저장소를 가져옵니다.
3. 프로젝트의 루트 디렉터리는 저장소 루트로 둡니다. `vercel.json`의 설정에 따라 별도 빌드 없이 `public` 폴더가 배포됩니다. [Vercel 빌드 설정 문서](https://vercel.com/docs/builds/configure-a-build)

## 파일 수정

사업 분야 문구와 운영자 정보는 `public/index.html`, 디자인은 `public/styles.css`에 있습니다. 로고는 `public/assets`에 있습니다.

첫 화면의 경로 지도는 `index.html` 안의 SVG로 그렸습니다. 지도 위 정류장 라벨의 위치는 각 `.stop` 링크의 `--x`, `--y` 값(지도 기준 %)으로 맞춥니다.

글꼴은 Pretendard(SIL Open Font License)를 페이지에 쓰는 글자만 남겨 `public/assets/fonts`에 넣었습니다.
