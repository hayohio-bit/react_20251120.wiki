# Vite 와 Rolldown

저장소의 `project2`, `project2-1`, `project2-2` 는 Vite 로 만들어졌습니다. `project2-1` 과 `project2-2` 는 Vite 7.2.4 를, `project2` 는 rolldown-vite 7.2.5 를 사용합니다.

## Vite 가 해결한 문제

Webpack 기반 도구(Create React App 포함) 의 개발 서버는 다음 순서로 동작합니다.

1. 진입점 파일에서 시작해 `import` 를 따라가며 프로젝트의 모든 모듈을 찾습니다.
2. 찾은 모든 모듈을 변환하고 하나의 커다란 파일로 묶습니다.
3. 그 결과물을 브라우저에 제공합니다.

프로젝트가 커질수록 1 번과 2 번에 걸리는 시간이 늘어납니다. 화면 하나를 확인하려고 해도 전체를 다 묶어야 서버가 뜹니다.

Vite 는 이 순서를 바꿉니다. 브라우저가 ES 모듈(`import` / `export` 문법) 을 직접 이해한다는 점을 이용해, **요청받은 파일만 그때그때 변환해서 돌려줍니다.**

1. 개발 서버를 즉시 띄웁니다. 번들링을 하지 않습니다.
2. 브라우저가 `index.html` 을 읽고 `<script type="module">` 의 파일을 요청합니다.
3. 그 파일 안의 `import` 를 브라우저가 다시 요청합니다.
4. Vite 는 요청이 들어온 파일만 변환해서 응답합니다.

결과적으로 지금 보고 있는 화면에 필요한 파일만 변환되므로, 프로젝트 크기와 무관하게 서버 시작이 빠릅니다.

### 의존성 사전 번들링

`node_modules` 안의 패키지는 예외로 처리합니다. 라이브러리 하나가 수백 개의 작은 파일로 나뉘어 있는 경우, 그것을 전부 개별 요청으로 가져오면 요청 수가 폭증합니다. 그래서 Vite 는 개발 서버를 처음 띄울 때 `node_modules` 의 의존성만 미리 묶어 둡니다. 이 과정을 의존성 사전 번들링(dependency pre-bundling) 이라고 하며, 결과물은 `node_modules/.vite/` 에 캐시됩니다.

`package.json` 의 의존성이 바뀌면 Vite 가 캐시를 다시 만듭니다. 캐시가 꼬였다고 판단되면 `node_modules/.vite` 를 지우거나 `npm run dev -- --force` 로 강제로 다시 만들 수 있습니다.

## 개발과 빌드에서 서로 다른 도구를 씁니다

| 상황 | 사용하는 도구 | 이유 |
|------|--------------|------|
| 개발 (`npm run dev`) | 네이티브 ES 모듈 + esbuild 변환 | 번들링 없이 즉시 응답하는 것이 빠릅니다 |
| 빌드 (`npm run build`) | Rollup (Vite 7 기준) | 실제 배포에서는 요청 수를 줄여야 하므로 번들링이 필요합니다 |

개발 중에 파일을 개별 요청으로 가져오는 방식은 로컬에서는 빠르지만, 네트워크 지연이 있는 실제 환경에서는 불리합니다. 그래서 프로덕션 빌드는 번들링을 수행합니다.

## HMR: 파일이 바뀌면 화면 일부만 교체합니다

HMR(Hot Module Replacement) 은 파일이 바뀌었을 때 페이지 전체를 새로 고치지 않고 바뀐 모듈만 교체하는 기능입니다. 페이지를 새로 고치면 컴포넌트의 state 가 전부 초기화되지만, HMR 은 state 를 유지한 채 화면만 갱신합니다.

React 에서는 `@vitejs/plugin-react` 가 제공하는 Fast Refresh 가 이 역할을 합니다. 입력 폼에 값을 채워 둔 상태에서 스타일을 고쳐도 입력값이 유지되는 것이 그 효과입니다.

Fast Refresh 가 state 를 유지하려면 파일이 컴포넌트만 내보내야 한다는 제약이 있습니다. 같은 파일에서 컴포넌트와 일반 값을 함께 내보내면 Fast Refresh 가 동작하지 않고 전체 새로 고침으로 넘어갑니다. `eslint-plugin-react-refresh` 가 이 조건을 검사합니다. 자세한 내용은 [ESLint 플랫 설정](ESLint-Flat-Config) 에 있습니다.

## 설정 파일

```js
// project2/vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vite.dev/config/
export default defineConfig({
  plugins: [react()],
})
```

`defineConfig` 는 설정 객체를 그대로 반환하는 함수입니다. 이 함수로 감싸는 이유는 편집기가 설정 객체의 타입을 인식해 자동 완성과 오류 표시를 제공하게 하기 위해서입니다.

`react()` 플러그인이 하는 일은 세 가지입니다.

1. `.jsx` 와 `.tsx` 파일의 JSX 문법을 변환합니다.
2. Fast Refresh 를 동작시키는 코드를 주입합니다.
3. 프로덕션 빌드에서 개발용 코드를 제거합니다.

### 자주 쓰는 추가 설정

이 저장소의 설정은 최소 형태이지만, 실제 프로젝트에서 자주 추가하는 항목은 아래와 같습니다.

```js
export default defineConfig({
  plugins: [react()],

  // GitHub Pages 처럼 하위 경로에 배포할 때의 기준 경로
  base: '/react_20251120/',

  server: {
    port: 3000,        // 기본 5173 에서 변경
    open: true,        // 서버 시작 시 브라우저를 자동으로 엽니다

    // 개발 중 /api 로 시작하는 요청을 백엔드로 전달합니다.
    // 브라우저의 동일 출처 정책 때문에 발생하는 CORS 오류를 피하는 방법입니다.
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
      },
    },
  },

  resolve: {
    alias: {
      // '../../components/Button' 대신 '@/components/Button' 로 쓸 수 있게 합니다
      '@': '/src',
    },
  },
})
```

## 프로젝트 구조

```
project2-2/
├── index.html          진입점. 프로젝트 루트에 있습니다.
├── public/             정적 파일. 그대로 복사됩니다.
│   └── vite.svg
├── src/
│   ├── main.jsx        진입 스크립트
│   ├── App.jsx
│   ├── component/
│   ├── assets/         번들링 대상 리소스
│   ├── index.css
│   └── App.css
├── eslint.config.js
├── vite.config.js
└── package.json
```

CRA 와 다른 점은 `index.html` 의 위치입니다. CRA 에서는 `public/index.html` 이 템플릿 역할만 하고 스크립트 태그를 빌드 도구가 주입했지만, Vite 에서는 `index.html` 자체가 진입점이고 스크립트를 직접 적습니다.

```html
<script type="module" src="/src/main.jsx"></script>
```

Vite 는 이 HTML 을 읽고 `type="module"` 스크립트를 따라가면서 모듈 그래프를 구성합니다. HTML 을 소스 파일로 취급하는 설계입니다.

## package.json 의 type: module

```json
{
  "name": "project2-2",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
}
```

`"type": "module"` 은 이 패키지의 `.js` 파일을 Node.js 가 ES 모듈로 해석하게 만드는 설정입니다. 이 선언이 있어야 `vite.config.js` 와 `eslint.config.js` 에서 `require` 대신 `import` 문법을 쓸 수 있습니다.

| 스크립트 | 하는 일 |
|---------|--------|
| `npm run dev` | 개발 서버를 5173 번 포트에 띄웁니다. |
| `npm run build` | `dist/` 에 프로덕션 빌드를 생성합니다. |
| `npm run preview` | 빌드 결과물을 로컬 정적 서버로 띄워 배포 전 확인합니다. |
| `npm run lint` | ESLint 로 프로젝트 전체를 검사합니다. |

`npm run preview` 는 개발 서버와 다릅니다. 개발 서버는 변환하지 않은 소스를 제공하지만, `preview` 는 `dist/` 의 빌드 결과물을 그대로 제공합니다. 개발 중에는 보이지 않던 경로 문제나 환경 변수 문제를 배포 전에 잡는 용도입니다.

## rolldown-vite: project2 의 경우

`project2/package.json` 의 Vite 선언은 다른 두 프로젝트와 다릅니다.

```json
{
  "devDependencies": {
    "vite": "npm:rolldown-vite@7.2.5"
  },
  "overrides": {
    "vite": "npm:rolldown-vite@7.2.5"
  }
}
```

### npm 별칭 문법

`"vite": "npm:rolldown-vite@7.2.5"` 는 npm 의 별칭(alias) 문법입니다. "`vite` 라는 이름으로 설치하되, 실제로 받아 올 패키지는 `rolldown-vite` 7.2.5 다" 라는 뜻입니다.

이렇게 하면 `node_modules/vite` 디렉터리 안에 `rolldown-vite` 의 내용이 들어가므로, `import ... from 'vite'` 나 `vite build` 같은 기존 코드를 한 글자도 고치지 않고 다른 구현체로 바꿔 끼울 수 있습니다.

### overrides 필드

`overrides` 는 직접 설치한 패키지가 아니라, **의존성의 의존성**까지 지정한 버전으로 강제하는 npm 필드입니다.

`@vitejs/plugin-react` 는 `vite` 를 peer dependency(함께 설치되어 있기를 기대하는 의존성) 로 선언합니다. 별칭만 지정하면 플러그인이 자기 나름의 `vite` 를 따로 설치해 버려서, 프로젝트 안에 두 개의 Vite 가 공존할 수 있습니다. `overrides` 는 트리 전체에서 `vite` 라는 이름을 rolldown-vite 로 통일시킵니다.

이 두 줄을 함께 쓰는 방식은 Vite 공식 문서의 rolldown 안내 문서가 제시하는 형태와 같습니다.

### Rolldown 이 무엇인가

Rolldown 은 Rust 로 작성된 번들러이며, Rollup 과 호환되는 API 를 목표로 합니다. Vite 는 현재 프로덕션 빌드에 Rollup 을 쓰는데, Rollup 은 자바스크립트로 작성되어 있어서 프로젝트가 커질수록 빌드 시간이 늘어납니다. Rolldown 은 같은 일을 네이티브 코드로 수행해 빌드 시간을 줄이는 것을 목표로 합니다.

`rolldown-vite` 는 Vite 의 번들러를 Rollup 대신 Rolldown 으로 교체한 실험용 배포판입니다. Vite 공식 문서는 이것을 "실험적(experimental)" 이라고 표시하며, 사용해 보고 피드백을 달라는 목적으로 안내합니다. 최종적으로는 Vite 본체에 통합될 예정입니다.

### 실습 저장소에서의 판단

`project2` 는 할 일 목록 애플리케이션이므로 빌드 시간이 문제가 될 규모가 아닙니다. rolldown-vite 를 쓴 것은 새 도구를 시험해 본 것으로 보이며, 학습 목적에서는 문제가 없습니다.

다만 업무 프로젝트에 적용할 때는 아래를 고려해야 합니다.

- 실험적 배포판이므로 일부 Rollup 플러그인이 동작하지 않을 수 있습니다.
- 문제가 생겼을 때 `"vite": "^7.2.4"` 로 되돌리고 `overrides` 를 지우면 원래 Vite 로 복귀합니다. 되돌리기가 쉽다는 점은 장점입니다.

## Vite 와 CRA 비교

| 항목 | Vite 7 | CRA (react-scripts 5) |
|------|--------|----------------------|
| 개발 서버 시작 | 번들링 없이 즉시 | 전체 번들링 후 시작 |
| 변경 반영 | 바뀐 모듈만 교체 | 관련 범위를 다시 번들링 |
| 프로덕션 번들러 | Rollup (rolldown-vite 는 Rolldown) | Webpack 5 |
| 문법 변환 | esbuild | Babel |
| 설정 파일 | `vite.config.js` (프로젝트에 노출) | 숨겨져 있음 (`eject` 필요) |
| 유지보수 상태 | 활발합니다 | 신규 사용 비권장 |
| 테스트 도구 | Vitest 를 별도 설치 | Jest 내장 |

## 다음에 읽을 페이지

- [ESLint 플랫 설정](ESLint-Flat-Config) — Vite 프로젝트에 함께 설치된 정적 분석 설정입니다.
- [Create React App 과 react-scripts](Create-React-App) — 비교 대상인 다른 빌드 도구입니다.
