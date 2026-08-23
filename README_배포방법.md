# 웹교안 배포 방법

이 폴더는 GitHub에 올린 뒤 Vercel로 바로 배포할 수 있는 구조로 구성되어 있다. `index.html`이
`manifest.json`에 등록된 md 파일 목록을 읽어와 화면에 렌더링하는 방식이므로, md 파일을 수정하고
다시 푸시하기만 하면 별도의 빌드 과정 없이 웹 페이지에 바로 반영된다.

## 폴더 구성

- `index.html` : 웹교안 뷰어. md 파일을 불러와 화면에 렌더링하는 역할만 하며, 강의 내용을 직접
  담고 있지 않다.
- `manifest.json` : 사이드바에 표시할 차시 목록과 제목, 순서를 정의하는 파일.
- `01차시_환경구성.md` ~ `12차시_PostgreSQL실습.md` : 실제 교안 원본. 이 파일들을 수정하면
  웹 페이지 내용도 그대로 바뀐다.
- `Cowork업무자동화 설정.md` : Cowork 설정 가이드 문서(부록).
- `images/` : 문서에서 참조하는 이미지 파일.
- `assets/vendor/marked.umd.js` : 마크다운을 HTML로 변환해주는 라이브러리(오프라인 포함, 외부
  CDN에 의존하지 않음).
- `vercel.json` : Vercel 배포 설정 파일. 빌드 과정 없이 폴더 안 파일을 그대로 서비스하도록
  지정한다.
- `.nojekyll` : GitHub Pages로도 배포할 경우를 대비한 파일(Jekyll 가공을 막는다). Vercel
  배포에는 영향을 주지 않는다.

## 1단계. GitHub에 올리기

1. 이 폴더(`교안`)에서 터미널을 열고 아래 명령을 순서대로 실행한다.

```bash
git init
git add .
git commit -m "웹교안 초기 배포"
```

2. GitHub에서 새 저장소를 만든다(예: `ai-fullstack-lecture`). README나 라이선스 파일은
   추가하지 않은 빈 저장소로 만든다.

3. 로컬 폴더와 원격 저장소를 연결하고 업로드한다. `<사용자명>`과 `<저장소명>`은 실제 값으로
   바꾼다.

```bash
git branch -M main
git remote add origin https://github.com/<사용자명>/<저장소명>.git
git push -u origin main
```

## 2단계. Vercel에서 배포하기

1. [vercel.com](https://vercel.com)에 접속해 GitHub 계정으로 로그인한다.
2. 대시보드에서 `Add New...` → `Project`를 선택한다.
3. 방금 올린 GitHub 저장소(`<저장소명>`)를 찾아 `Import`를 클릭한다.
4. `Configure Project` 화면에서 `Framework Preset`을 `Other`로 둔다(빌드 명령이 없는 순수
   정적 사이트이므로 별도 설정을 바꿀 필요가 없다).
5. `Root Directory`는 저장소 루트가 바로 이 폴더이므로 기본값(`./`) 그대로 두고 `Deploy`를
   클릭한다.
6. 배포가 끝나면 `https://<프로젝트명>.vercel.app` 주소가 발급되며, 바로 접속해 웹교안을
   확인할 수 있다.

## 이후 내용을 수정할 때

1. 수정할 차시의 md 파일을 직접 편집한다(제목 구조는 `_템플릿/교안_템플릿.md` 형식을 유지).
2. 새로운 차시를 추가한 경우 `manifest.json`의 `lessons` 배열에 `file`과 `title`을 한 줄
   추가한다.
3. 이미지가 추가된 경우 `images/` 폴더에 파일을 넣고, 문서에서는 `images/파일명.png` 또는
   파일명만으로 참조한다(Obsidian 방식 `![[파일명.png]]` 표기도 그대로 지원된다).
4. 변경 사항을 커밋하고 GitHub에 푸시하면, Vercel이 연결된 저장소의 변경을 감지해 자동으로
   다시 배포한다(별도로 Vercel에서 재배포 버튼을 누를 필요가 없다).

```bash
git add .
git commit -m "교안 수정"
git push
```

## GitHub Pages로도 배포하고 싶다면

Vercel 대신(또는 함께) GitHub Pages를 쓰고 싶다면 저장소 `Settings` → `Pages`에서
`Source`를 `Deploy from a branch`로, `Branch`를 `main`, 폴더를 `/ (root)`로 지정하면 된다.
`.nojekyll` 파일이 이미 포함되어 있어 별도 설정 없이 바로 서비스된다.

## 로컬에서 미리 확인하는 방법

`index.html`을 파일 탐색기에서 더블클릭해 바로 열면 브라우저 보안 정책 때문에 md 파일을
불러오지 못할 수 있다. 아래처럼 간단한 로컬 서버를 띄운 뒤 접속해서 확인한다.

```bash
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`으로 접속하면 실제 배포 환경과 동일하게 확인할 수 있다.
