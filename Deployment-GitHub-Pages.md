# GitHub Pages 배포

`shop` 은 GitHub Pages 로 배포되어 있습니다. 저장소의 Pages 설정을 조회한 결과는 다음과 같습니다.

| 항목 | 값 |
|------|-----|
| 공개 주소 | `https://hayohio-bit.github.io/react_20251120/` |
| 배포 소스 브랜치 | `gh-pages` |
| 소스 경로 | `/` (브랜치 루트) |
| 빌드 방식 | legacy (브랜치의 파일을 그대로 게시) |
| HTTPS 강제 | 켜져 있습니다 |
| 상태 | built |

## 정적 배포란 무엇인가

`npm run build` 가 만드는 것은 HTML 한 개와 자바스크립트, CSS, 이미지 파일입니다. 서버에서 실행되는 코드는 없습니다. 이런 결과물을 정적 파일이라고 하고, 파일을 그대로 응답해 주기만 하면 되므로 별도의 애플리케이션 서버 없이 배포할 수 있습니다.

GitHub Pages 는 저장소의 특정 브랜치에 있는 파일을 웹에 그대로 게시하는 서비스입니다.

## 배포 설정

### package.json

```json
{
  "homepage": "https://hayohio-bit.github.io/react_20251120",
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build",
    "build": "react-scripts build"
  }
}
```

`predeploy` 는 npm 의 규칙에 따라 `deploy` 실행 직전에 자동으로 실행됩니다. `pre` 접두사가 붙은 스크립트는 같은 이름의 스크립트 앞에, `post` 접두사는 뒤에 실행됩니다. 따라서 `npm run deploy` 한 번으로 빌드와 배포가 순서대로 진행됩니다.

`gh-pages -d build` 는 `build` 디렉터리의 내용을 `gh-pages` 브랜치에 커밋하고 원격에 올립니다. 이 브랜치는 소스 이력과 무관한 별도의 이력을 가집니다.

### homepage 필드가 하는 일

`homepage` 가 없으면 CRA 는 빌드 결과물의 경로를 `/` 기준으로 만듭니다.

```html
<!-- homepage 가 없을 때 -->
<script src="/static/js/main.a1b2c3.js"></script>
```

이 경로는 `https://hayohio-bit.github.io/static/js/main.a1b2c3.js` 를 가리키는데, 실제 파일은 `/react_20251120/static/js/...` 에 있습니다. 파일을 찾지 못해 빈 화면이 나타납니다.

`homepage` 를 지정하면 CRA 가 `process.env.PUBLIC_URL` 을 `/react_20251120` 으로 설정하고, 경로를 그 기준으로 생성합니다.

```html
<!-- homepage 가 있을 때 -->
<script src="/react_20251120/static/js/main.a1b2c3.js"></script>
```

이 값은 소스 코드에서도 쓰입니다.

```jsx
// shop/src/components/Products.js — 이미지 경로
<img src={process.env.PUBLIC_URL + "/" + imgUrl} alt={title} />

// shop/src/index.js — 라우터의 기준 경로
<BrowserRouter basename={process.env.PUBLIC_URL}>
```

로컬 개발에서는 `homepage` 가 있어도 `PUBLIC_URL` 이 빈 문자열이므로, 같은 코드가 양쪽에서 동작합니다.

## 배포 절차

```bash
cd shop
npm install
npm run deploy     # predeploy(빌드) → deploy(gh-pages 푸시)
```

### gh-pages 패키지가 선언되어 있지 않습니다

`shop/package.json` 의 `deploy` 스크립트는 `gh-pages` 명령을 호출하지만, `gh-pages` 가 dependencies 나 devDependencies 에 선언되어 있지 않습니다. `shop/package-lock.json` 에도 없습니다.

따라서 저장소를 새로 복제한 환경에서 `npm install` 후 `npm run deploy` 를 실행하면 명령을 찾지 못해 실패합니다. 지금까지의 배포는 전역 설치나 `npx` 로 수행된 것으로 보입니다.

해결하려면 의존성으로 선언해야 합니다.

```bash
cd shop
npm install -D gh-pages
```

이렇게 하면 `package.json` 과 `package-lock.json` 에 기록되어, 다른 환경에서도 `npm install` 한 번으로 같은 버전이 설치됩니다.

## 정적 호스팅에서 라우팅이 깨지는 문제

SPA 를 정적 호스팅에 배포할 때 반드시 마주치는 문제입니다.

### 무엇이 일어나는가

애플리케이션 안에서 링크를 눌러 `/react_20251120/cart` 로 이동하는 것은 문제가 없습니다. React Router 가 브라우저의 History API 로 주소만 바꾸고 화면을 교체하기 때문입니다. 서버에 요청이 가지 않습니다.

그런데 그 주소에서 **새로 고침을 하거나, 그 주소를 직접 입력하거나, 북마크로 여는 경우**에는 브라우저가 서버에 `/react_20251120/cart` 를 요청합니다. 서버에는 그런 이름의 파일이 없으므로 404 를 응답합니다.

```
브라우저: GET /react_20251120/cart
GitHub Pages: 그런 파일이 없습니다 → 404
```

애플리케이션이 시작조차 하지 못하므로 React Router 가 개입할 기회가 없습니다.

일반적인 서버에서는 "어떤 경로로 요청이 와도 `index.html` 을 응답하라" 는 규칙을 설정해 해결합니다. GitHub Pages 는 그런 설정을 제공하지 않습니다.

### 해결 방법 1: 404.html 을 두는 방법

GitHub Pages 는 없는 경로를 요청받으면 루트의 `404.html` 을 응답합니다. 이 파일에 "현재 주소를 쿼리 문자열에 담아 `index.html` 로 보내는" 스크립트를 넣고, `index.html` 에서 그 값을 원래 주소로 되돌리는 방식입니다.

`spa-github-pages` 라는 이름으로 널리 쓰이는 방법이며, 두 파일을 짝으로 넣어야 합니다.

```html
<!-- public/404.html -->
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <script>
      // 경로를 쿼리 문자열로 바꿔 index.html 로 보냅니다.
      // pathSegmentsToKeep 는 유지할 경로 구간 수입니다.
      // 프로젝트 페이지(github.io/저장소명) 는 1, 사용자 페이지는 0 입니다.
      var pathSegmentsToKeep = 1;
      var l = window.location;
      l.replace(
        l.protocol + '//' + l.hostname + (l.port ? ':' + l.port : '') +
        l.pathname.split('/').slice(0, 1 + pathSegmentsToKeep).join('/') + '/?/' +
        l.pathname.slice(1).split('/').slice(pathSegmentsToKeep).join('/').replace(/&/g, '~and~') +
        (l.search ? '&' + l.search.slice(1).replace(/&/g, '~and~') : '') +
        l.hash
      );
    </script>
  </head>
  <body></body>
</html>
```

```html
<!-- public/index.html 의 <head> 안, 번들 스크립트보다 앞에 둡니다 -->
<script>
  (function (l) {
    if (l.search[1] === '/') {
      var decoded = l.search.slice(1).split('&').map(function (s) {
        return s.replace(/~and~/g, '&');
      }).join('?');
      window.history.replaceState(null, null, l.pathname.slice(0, -1) + decoded + l.hash);
    }
  })(window.location);
</script>
```

동작 순서는 다음과 같습니다.

1. 사용자가 `/react_20251120/cart` 를 요청합니다.
2. GitHub Pages 가 `404.html` 을 응답합니다.
3. `404.html` 의 스크립트가 주소를 `/react_20251120/?/cart` 로 바꿔 다시 요청합니다.
4. 이 주소는 `/react_20251120/index.html` 로 해석되므로 애플리케이션이 로드됩니다.
5. `index.html` 의 스크립트가 `history.replaceState` 로 주소를 `/react_20251120/cart` 로 되돌립니다.
6. React Router 가 그 주소를 읽고 장바구니 화면을 그립니다.

현재 `gh-pages` 브랜치의 루트에는 `404.html` 이 없습니다. 따라서 `https://hayohio-bit.github.io/react_20251120/cart` 를 직접 입력하면 GitHub 의 기본 404 화면이 나타납니다.

### 해결 방법 2: HashRouter 로 바꾸는 방법

```jsx
// shop/src/index.js
import { HashRouter } from 'react-router-dom';

root.render(
  <HashRouter>
    <App />
  </HashRouter>
);
```

`HashRouter` 는 경로를 `#` 뒤에 둡니다.

```
https://hayohio-bit.github.io/react_20251120/#/cart
```

`#` 뒤의 부분은 프래그먼트라고 하며, 브라우저가 서버로 보내지 않습니다. 서버는 항상 `/react_20251120/` 만 요청받으므로 `index.html` 을 정상적으로 응답합니다.

설정이 필요 없다는 것이 장점이고, 주소가 지저분해지는 것과 검색 엔진이 프래그먼트를 다른 페이지로 인식하지 않는 것이 단점입니다.

### 두 방법의 비교

| 항목 | 404.html 방식 | HashRouter 방식 |
|------|--------------|----------------|
| 주소 형태 | `/cart` | `/#/cart` |
| 추가 설정 | 파일 두 개를 넣어야 합니다 | import 한 줄만 바꿉니다 |
| 새로 고침 | 잠깐 리다이렉트를 거칩니다 | 즉시 동작합니다 |
| 검색 엔진 | 각 경로를 개별 페이지로 인식합니다 | 인식하기 어렵습니다 |
| 다른 호스팅으로 이전 | 그대로 동작합니다 | 주소가 달라집니다 |

학습용 배포에서는 HashRouter 가 간단합니다. 공개 서비스라면 404.html 방식이나, 아래의 다른 호스팅을 검토하는 것이 좋습니다.

## gh-pages 브랜치의 현재 상태

`gh-pages` 브랜치의 루트에는 `shop` 의 빌드 결과물(`index.html`, `static/`, `asset-manifest.json`, `img/`, `data/`) 과 함께, `chapter4`, `chapter5`, `project1`, `project1-1`, `project2`, `project2-2`, `project3`, `shop` 이라는 디렉터리가 함께 들어 있습니다.

`gh-pages -d build` 는 지정한 디렉터리의 내용만 올리므로, 이 디렉터리들은 별도의 배포 작업에서 남은 것으로 보입니다. 게시되는 화면은 루트의 `index.html` 이므로 동작에는 영향이 없지만, 배포 브랜치에 소스가 섞여 있는 상태입니다.

정리하려면 `gh-pages` 브랜치를 비우고 다시 배포하면 됩니다.

```bash
cd shop
npx gh-pages-clean          # 로컬 캐시를 정리합니다
npm run deploy
```

`gh-pages` 패키지는 `node_modules/.cache/gh-pages` 에 작업용 복제본을 캐시해 두는데, 이전 상태가 남아 있으면 예상과 다르게 동작할 수 있습니다.

## 다른 배포 방법

### GitHub Actions 로 자동 배포

`main` 에 푸시할 때마다 자동으로 빌드하고 배포하도록 설정할 수 있습니다. 로컬에서 `npm run deploy` 를 실행할 필요가 없어집니다.

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
          cache-dependency-path: shop/package-lock.json
      - run: npm ci
        working-directory: shop
      - run: npm run build
        working-directory: shop
      - uses: actions/upload-pages-artifact@v3
        with:
          path: shop/build

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v4
```

이 방식을 쓰려면 저장소 설정의 Pages 항목에서 소스를 "GitHub Actions" 로 바꿔야 합니다. 현재는 `gh-pages` 브랜치를 직접 게시하는 legacy 방식으로 설정되어 있습니다.

`npm ci` 는 `npm install` 과 달리 `package-lock.json` 에 적힌 버전을 그대로 설치하고, 잠금 파일과 `package.json` 이 어긋나면 실패합니다. CI 환경에서는 이쪽이 적합합니다.

### 다른 호스팅 서비스

| 서비스 | 특징 |
|--------|------|
| Vercel | 저장소를 연결하면 푸시할 때마다 자동 배포합니다. SPA 경로 문제를 기본으로 처리합니다. |
| Netlify | 위와 비슷하며, `_redirects` 파일로 경로 규칙을 지정합니다. |
| Cloudflare Pages | 위와 비슷하며, 무료 대역폭 제한이 없습니다. |

세 서비스 모두 "모든 경로를 `index.html` 로" 규칙을 기본 제공하거나 한 줄 설정으로 지원하므로, `404.html` 우회가 필요 없습니다.

## 배포 전 확인 사항

```bash
cd shop
npm run build
npx serve -s build          # 빌드 결과물을 로컬에서 확인합니다
```

`npx serve -s build` 의 `-s` 는 SPA 모드로, 없는 경로 요청에 `index.html` 을 응답합니다. 이 상태에서는 잘 동작하다가 GitHub Pages 에서 404 가 나는 경우가 있는데, 위에서 설명한 서버 설정 차이 때문입니다. 배포 전 확인 도구로는 유용하지만, 이 확인이 통과했다고 GitHub Pages 에서도 동작한다고 단정할 수 없습니다.

| 확인 항목 | 방법 |
|-----------|------|
| 자바스크립트와 CSS 가 로드되는가 | 개발자 도구 네트워크 탭에서 404 가 없는지 확인합니다 |
| 이미지 경로가 맞는가 | `process.env.PUBLIC_URL` 을 쓰는 모든 지점을 확인합니다 |
| 깊은 경로 새로 고침이 동작하는가 | `/cart` 에서 새로 고침해 봅니다 |
| 비밀 값이 번들에 섞이지 않았는가 | `build/static/js/*.js` 에서 키 문자열을 검색합니다 |

## 다음에 읽을 페이지

- [React Router](React-Router) — `basename` 과 future 플래그를 다룹니다.
- [Create React App 과 react-scripts](Create-React-App) — `PUBLIC_URL` 과 빌드 과정을 다룹니다.
