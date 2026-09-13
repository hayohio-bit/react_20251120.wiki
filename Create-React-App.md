# Create React App 과 react-scripts

저장소의 여섯 개 프로젝트(`chapter4`, `chapter5`, `project1`, `project1-1`, `project3`, `shop`) 는 Create React App 으로 만들어졌고, 모두 `react-scripts` 5.0.1 을 사용합니다.

## Create React App 이 하는 일

React 코드를 브라우저에서 실행하려면 아래 작업이 필요합니다.

1. JSX 를 자바스크립트 함수 호출로 변환합니다.
2. 최신 문법을 대상 브라우저가 이해하는 문법으로 변환합니다.
3. 여러 파일로 나뉜 모듈을 하나 또는 몇 개의 파일로 묶습니다. 이 작업을 번들링이라고 합니다.
4. CSS 와 이미지를 자바스크립트에서 `import` 할 수 있게 처리합니다.
5. 개발 중에는 파일이 바뀔 때마다 위 과정을 다시 수행하고 브라우저를 갱신합니다.

각각을 직접 설정하려면 Webpack, Babel, PostCSS 등의 설정 파일을 여러 개 써야 합니다. Create React App 은 이 설정을 전부 `react-scripts` 라는 패키지 안에 숨겨 두고, 프로젝트에는 설정 파일을 남기지 않습니다.

그래서 `chapter4/package.json` 의 devDependencies 는 비어 있고, `dependencies` 에 `react-scripts` 하나만 들어 있습니다.

```json
{
  "dependencies": {
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-scripts": "5.0.1",
    "web-vitals": "^2.1.4",
    "@testing-library/react": "^16.3.0",
    "@testing-library/jest-dom": "^6.9.1",
    "@testing-library/dom": "^10.4.1",
    "@testing-library/user-event": "^13.5.0"
  }
}
```

## 네 가지 스크립트

```json
{
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  }
}
```

| 명령 | 하는 일 |
|------|--------|
| `npm start` | 개발 서버를 3000 번 포트에 띄우고, 파일이 바뀌면 자동으로 다시 빌드합니다. |
| `npm run build` | 프로덕션용 정적 파일을 `build/` 디렉터리에 생성합니다. 코드를 압축하고 파일명에 해시를 붙입니다. |
| `npm test` | Jest 를 감시 모드로 실행합니다. `*.test.js` 와 `__tests__` 디렉터리의 파일을 찾습니다. |
| `npm run eject` | 숨겨진 설정 파일을 전부 프로젝트로 꺼냅니다. **되돌릴 수 없습니다.** |

`eject` 는 `react-scripts` 안의 Webpack, Babel, ESLint, Jest 설정을 `config/` 와 `scripts/` 디렉터리로 복사해 내고, `package.json` 의 의존성을 그 설정들이 필요로 하는 패키지로 전부 교체합니다. 실행 후에는 `react-scripts` 의 업데이트를 더 이상 받을 수 없고, 모든 설정을 직접 관리해야 합니다. 설정을 조금 바꾸고 싶다는 이유로 실행할 명령이 아닙니다.

## 디렉터리 구조

```
shop/
├── public/              정적 파일. 빌드 시 그대로 복사됩니다.
│   ├── index.html       React 가 주입될 HTML 틀
│   ├── favicon.ico
│   ├── manifest.json    PWA 설치 정보
│   ├── robots.txt       검색 엔진 크롤링 규칙
│   ├── img/             이 저장소가 추가한 상품 이미지
│   └── data/            이 저장소가 추가한 JSON 데이터
├── src/                 소스 코드. 번들링 대상입니다.
│   ├── index.js         진입점
│   ├── App.js           루트 컴포넌트
│   ├── components/      화면 조각
│   ├── db/              하드코딩된 상품 데이터
│   ├── index.css
│   └── reportWebVitals.js
└── package.json
```

### public 과 src 의 차이

두 디렉터리의 차이는 빌드 도구가 파일을 처리하는 방식에 있습니다.

| | `public/` | `src/` |
|---|---|---|
| 처리 방식 | 그대로 복사됩니다 | 번들러가 읽고 변환합니다 |
| 파일명 | 그대로 유지됩니다 | 해시가 붙습니다 (`main.a1b2c3.js`) |
| 참조 방법 | `process.env.PUBLIC_URL` 로 경로를 만듭니다 | `import` 로 가져옵니다 |
| 없는 파일 참조 시 | 실행 중 404 가 납니다 | 빌드가 실패합니다 |

`src/` 의 파일은 `import` 로 참조하므로, 경로가 틀리면 빌드 단계에서 바로 오류가 납니다. 반면 `public/` 의 파일은 빌드 도구가 존재 여부를 확인하지 않으므로, 오타가 있어도 빌드는 성공하고 브라우저에서 이미지가 깨진 채 나타납니다.

`project3/src/util.js` 는 감정 이미지를 `src/img/` 에 두고 `import` 로 가져옵니다.

```js
import emotion1 from "./img/emotion1.png";
```

`shop` 은 상품 이미지를 `public/img/` 에 두고 경로 문자열로 가져옵니다.

```jsx
<img src={process.env.PUBLIC_URL + "/" + imgUrl} alt={title} />
```

이미지가 수십 개이고 데이터에 파일명이 들어 있는 경우에는 `public/` 방식이 편합니다. 반대로 개수가 고정되어 있고 빌드 시점에 존재 여부를 검증받고 싶으면 `src/` 방식이 안전합니다.

## 환경 변수와 process.env

CRA 는 빌드할 때 `process.env.X` 라는 코드를 실제 값 문자열로 바꿔 넣습니다. 브라우저에는 `process` 라는 객체가 없으므로, 실행 시점에 읽는 것이 아니라 빌드 시점에 치환하는 방식입니다.

| 변수 | 값 |
|------|-----|
| `process.env.NODE_ENV` | `npm start` 에서는 `development`, `npm run build` 에서는 `production` |
| `process.env.PUBLIC_URL` | `package.json` 의 `homepage` 값에서 도출된 기준 경로 |
| `process.env.REACT_APP_*` | 사용자가 `.env` 파일에 정의한 값 |

직접 정의한 환경 변수는 반드시 `REACT_APP_` 으로 시작해야 합니다. 그렇지 않으면 CRA 가 무시합니다. 이 제약은 서버 비밀 값이 실수로 브라우저 번들에 섞여 들어가는 것을 막기 위한 장치입니다.

**환경 변수에 비밀 값을 넣지 마십시오.** `REACT_APP_` 변수는 빌드 결과물 안에 평문 문자열로 들어가므로, 브라우저 개발자 도구에서 누구나 읽을 수 있습니다. API 키처럼 감춰야 하는 값은 서버 쪽에 두어야 합니다.

### shop 에서의 PUBLIC_URL

`shop/package.json` 에는 `homepage` 가 지정되어 있습니다.

```json
"homepage": "https://hayohio-bit.github.io/react_20251120"
```

이 값이 있으면 CRA 는 `process.env.PUBLIC_URL` 을 `/react_20251120` 으로 설정하고, 빌드된 HTML 의 스크립트 경로도 그 기준으로 만듭니다. GitHub Pages 처럼 도메인 루트가 아닌 하위 경로에 배포할 때 필요한 설정입니다.

`shop/src/index.js` 는 그 값을 라우터의 `basename` 으로도 넘깁니다.

```jsx
<BrowserRouter basename={process.env.PUBLIC_URL}>
```

자세한 내용은 [GitHub Pages 배포](Deployment-GitHub-Pages) 를 참고하십시오.

## eslintConfig 필드

CRA 프로젝트의 `package.json` 에는 아래 설정이 들어 있습니다.

```json
"eslintConfig": {
  "extends": ["react-app", "react-app/jest"]
}
```

`react-app` 은 `eslint-config-react-app` 패키지가 제공하는 규칙 모음입니다. Hook 규칙 위반이나 접근성 문제 같은 항목을 검사하며, 개발 서버 실행 중 터미널과 브라우저 화면에 경고로 표시됩니다. `react-app/jest` 는 테스트 파일에서 `describe`, `it` 같은 전역 함수를 허용하는 설정입니다.

이 설정은 ESLint 8 까지의 형식(`eslintrc`) 입니다. Vite 프로젝트가 쓰는 ESLint 9 의 플랫 설정과는 형식이 다릅니다. 비교는 [ESLint 플랫 설정](ESLint-Flat-Config) 에 있습니다.

## browserslist 필드

```json
"browserslist": {
  "production": [">0.2%", "not dead", "not op_mini all"],
  "development": ["last 1 chrome version", "last 1 firefox version", "last 1 safari version"]
}
```

지원할 브라우저 범위를 선언하는 필드입니다. Babel 과 PostCSS 가 이 값을 읽어서 변환 수준을 결정합니다. 개발 중에는 최신 브라우저만 대상으로 하여 변환을 줄이고 빌드를 빠르게 하며, 프로덕션 빌드에서는 점유율 0.2% 이상인 브라우저까지 지원하도록 변환합니다.

## Create React App 의 현재 상태

React 공식 문서는 2025년 2월 14일 글 "Sunsetting Create React App" 에서 Create React App 을 신규 애플리케이션에 대해 더 이상 권장하지 않는다고 밝혔습니다. 밝힌 이유는 두 가지입니다.

1. 고성능 프로덕션 애플리케이션을 만드는 데 필요한 기능이 부족합니다.
2. 활발히 유지보수하는 사람이 없습니다.

기존 프로젝트는 계속 동작하며 React 19 지원도 반영되었지만, 새로 설치할 때는 지원 중단 경고가 표시됩니다. 공식 문서가 제시하는 대안은 Vite, Parcel, RSBuild 같은 빌드 도구이거나 Next.js 같은 프레임워크입니다.

이 저장소가 `project2` 계열에서 Vite 로 옮긴 것이 그 흐름에 해당합니다. 다만 `project3` 과 `shop` 은 다시 CRA 를 사용하는데, 교재의 진행 순서를 따랐기 때문으로 보입니다. 학습 목적으로는 문제가 없지만, 새 프로젝트를 시작한다면 Vite 를 선택하는 것이 현재의 권장 방식입니다.

## CRA 프로젝트를 Vite 로 옮길 때 바뀌는 것

| 항목 | CRA | Vite |
|------|-----|------|
| 진입 HTML | `public/index.html` | 프로젝트 루트의 `index.html` |
| 진입 스크립트 | `src/index.js` (HTML 이 자동 참조) | `index.html` 에 `<script type="module" src="/src/main.jsx">` 직접 작성 |
| 파일 확장자 | `.js` 에도 JSX 허용 | JSX 를 쓰는 파일은 `.jsx` 여야 합니다 |
| 환경 변수 접두사 | `REACT_APP_` | `VITE_` |
| 환경 변수 접근 | `process.env.REACT_APP_X` | `import.meta.env.VITE_X` |
| 정적 파일 경로 | `process.env.PUBLIC_URL` | `import.meta.env.BASE_URL` |
| 개발 서버 포트 | 3000 | 5173 |
| 테스트 실행기 | Jest (내장) | Vitest 를 따로 설치 |

`shop` 을 Vite 로 옮긴다면 `process.env.PUBLIC_URL` 을 쓰는 모든 지점(`App.js`, `Products.js`, `Detail.js`, `ComVeggie.js`) 을 `import.meta.env.BASE_URL` 로 바꾸고, JSX 를 쓰는 `.js` 파일을 전부 `.jsx` 로 바꿔야 합니다.

## 다음에 읽을 페이지

- [Vite 와 Rolldown](Vite-and-Rolldown) — CRA 를 대체하는 빌드 도구의 동작 방식입니다.
- [테스트 도구](Testing) — `npm test` 가 실행하는 Jest 와 Testing Library 를 다룹니다.
