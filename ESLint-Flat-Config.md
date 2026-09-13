# ESLint 플랫 설정

`project2` 와 `project2-2` 에는 `eslint.config.js` 파일이 있습니다. ESLint 9 에서 표준이 된 플랫 설정(flat config) 형식입니다.

## ESLint 가 하는 일

ESLint 는 코드를 실행하지 않고 읽어서 문제를 찾는 정적 분석 도구입니다. 찾는 문제는 두 종류입니다.

1. **오류 가능성**: 선언만 하고 쓰지 않은 변수, 존재하지 않는 변수 참조, Hook 규칙 위반처럼 실행하면 문제가 될 코드
2. **규칙 위반**: 팀이 정한 작성 규칙에서 벗어난 코드

두 번째는 Prettier 같은 포맷터와 역할이 겹치는 부분이 있지만, 둘은 다릅니다. Prettier 는 들여쓰기와 줄바꿈 같은 겉모양만 다루고 코드의 의미는 보지 않습니다. ESLint 는 코드의 구조를 분석합니다.

## 저장소의 설정 파일

```js
// project2/eslint.config.js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{js,jsx}'],
    extends: [
      js.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      ecmaVersion: 2020,
      globals: globals.browser,
      parserOptions: {
        ecmaVersion: 'latest',
        ecmaFeatures: { jsx: true },
        sourceType: 'module',
      },
    },
    rules: {
      'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]' }],
    },
  },
])
```

## 각 줄이 하는 일

### globalIgnores(['dist'])

`dist` 디렉터리를 검사 대상에서 제외합니다. `npm run build` 가 생성한 결과물이며, 압축되고 변환된 코드라서 검사할 의미가 없습니다.

이전 형식에서는 `.eslintignore` 라는 별도 파일로 지정했지만, 플랫 설정에서는 설정 파일 안에서 함께 다룹니다.

### files: ['**/*.{js,jsx}']

아래 설정이 적용될 파일을 지정합니다. `**` 는 모든 하위 디렉터리를, `{js,jsx}` 는 두 확장자를 의미합니다.

플랫 설정에서는 배열의 각 객체가 서로 다른 파일 집합에 적용될 수 있습니다. 예를 들어 테스트 파일에만 다른 규칙을 적용하고 싶으면 `files: ['**/*.test.js']` 인 객체를 하나 더 추가합니다.

### extends 의 세 항목

#### js.configs.recommended

`@eslint/js` 패키지가 제공하는 기본 규칙 모음입니다. 언어 차원에서 거의 확실히 잘못된 코드를 잡습니다.

| 규칙 | 잡는 문제 |
|------|----------|
| `no-undef` | 선언되지 않은 변수를 사용했습니다 |
| `no-unused-vars` | 선언했지만 쓰지 않는 변수가 있습니다 |
| `no-dupe-keys` | 객체 리터럴에 같은 키가 두 번 나옵니다 |
| `no-unreachable` | `return` 뒤에 도달할 수 없는 코드가 있습니다 |
| `no-fallthrough` | `switch` 의 `case` 에 `break` 가 없어 다음 `case` 로 넘어갑니다 |

마지막 `no-fallthrough` 는 이 저장소의 `project3/src/App.js` 와 관련이 있습니다. 그 파일의 `reducer` 는 `default` 갈래 뒤에 `case "UPDATE"` 와 `case "DELETE"` 를 두었는데, 해당 프로젝트는 CRA 기반이라 이 플랫 설정의 적용을 받지 않습니다. 자세한 내용은 [자주 겪는 문제와 해결](Troubleshooting) 에 있습니다.

#### reactHooks.configs.flat.recommended

`eslint-plugin-react-hooks` 가 제공하는 규칙입니다. 두 가지를 검사합니다.

**`rules-of-hooks`** — Hook 을 조건문, 반복문, 중첩 함수 안에서 호출했는지 검사합니다. React 가 Hook 을 호출 순서로 식별하기 때문에 필요한 규칙입니다. 자세한 배경은 [React Hooks 정리](React-Hooks) 의 "Hook 호출 규칙" 을 참고하십시오.

**`exhaustive-deps`** — `useEffect`, `useMemo`, `useCallback` 의 의존성 배열에 빠진 값이 있는지 검사합니다.

```jsx
// 경고가 발생하는 코드
useEffect(() => {
  console.log(count);   // count 를 읽는데
}, []);                 // 의존성 배열에 없습니다
```

이 경우 effect 안의 `count` 는 최초 렌더링 당시의 값에 고정됩니다. 이후 `count` 가 바뀌어도 effect 는 다시 실행되지 않고, 실행되더라도 옛 값을 봅니다. 이런 상황을 오래된 클로저(stale closure) 라고 부릅니다.

경고를 없애려면 의존성을 추가하거나, 함수형 갱신을 써서 그 값을 읽지 않도록 코드를 바꿔야 합니다. 주석으로 규칙을 끄는 방식은 원인을 그대로 남겨 두므로 권장하지 않습니다.

#### reactRefresh.configs.vite

`eslint-plugin-react-refresh` 가 제공하는 규칙으로, Fast Refresh 가 동작할 수 있는 조건을 검사합니다.

Fast Refresh 는 파일 하나가 컴포넌트만 내보낼 때 state 를 유지한 채 화면을 갱신할 수 있습니다. 같은 파일에서 컴포넌트와 일반 값을 함께 내보내면, 빌드 도구가 그 값을 쓰는 다른 모듈까지 갱신해야 할지 판단할 수 없어 전체 새로 고침으로 넘어갑니다.

```jsx
// 경고가 발생합니다 — 컴포넌트와 상수를 함께 내보냅니다
export const MAX_COUNT = 10;
export default function Counter() { /* ... */ }
```

`project2-2/src/App.jsx` 는 이 패턴에 해당합니다.

```jsx
export const TodoContext = React.createContext();
// ...
export default App
```

Context 객체와 컴포넌트를 같은 파일에서 내보내고 있습니다. 규칙의 기본 설정에서는 경고가 발생하며, 해결하려면 Context 를 `src/context/TodoContext.js` 같은 별도 파일로 옮깁니다. 실습 규모에서는 무시해도 되지만, 파일이 커질수록 Fast Refresh 가 동작하지 않아 개발 속도가 떨어집니다.

### languageOptions

```js
languageOptions: {
  ecmaVersion: 2020,
  globals: globals.browser,
  parserOptions: {
    ecmaVersion: 'latest',
    ecmaFeatures: { jsx: true },
    sourceType: 'module',
  },
},
```

| 항목 | 의미 |
|------|------|
| `ecmaVersion` | 어느 버전까지의 자바스크립트 문법을 허용할지 지정합니다. |
| `globals: globals.browser` | `window`, `document`, `localStorage` 같은 브라우저 전역을 선언된 변수로 인정합니다. 이 설정이 없으면 `no-undef` 규칙이 전부 오류로 표시합니다. |
| `ecmaFeatures: { jsx: true }` | JSX 문법을 파싱하도록 합니다. |
| `sourceType: 'module'` | `import` 와 `export` 를 쓰는 ES 모듈로 해석합니다. |

`globals` 패키지는 환경별 전역 변수 목록을 모아 둔 데이터 패키지입니다. `globals.node` 로 바꾸면 `process` 와 `__dirname` 이 인정되고, `globals.jest` 를 추가하면 `describe` 와 `it` 이 인정됩니다.

### rules

```js
rules: {
  'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]' }],
},
```

`extends` 로 가져온 규칙 중 하나를 덮어씁니다. 배열의 첫 칸 `'error'` 는 심각도이고, 둘째 칸은 옵션입니다.

심각도는 세 가지입니다.

| 값 | 동작 |
|----|------|
| `'off'` 또는 `0` | 검사하지 않습니다. |
| `'warn'` 또는 `1` | 경고만 표시하고 종료 코드는 0 입니다. |
| `'error'` 또는 `2` | 오류로 표시하고 종료 코드가 1 이 됩니다. CI 에서 실패로 처리됩니다. |

`varsIgnorePattern: '^[A-Z_]'` 는 대문자나 밑줄로 시작하는 이름의 변수는 쓰지 않아도 넘어가라는 뜻입니다. 상수나 컴포넌트를 미리 선언해 두는 경우를 허용하기 위한 설정입니다.

## 플랫 설정과 이전 형식의 차이

| 항목 | 이전 형식 (`.eslintrc.*`) | 플랫 설정 (`eslint.config.js`) |
|------|--------------------------|-------------------------------|
| 파일 형식 | JSON, YAML, JS 모두 가능 | 자바스크립트 파일만 |
| 플러그인 지정 | `"plugins": ["react-hooks"]` 문자열 | `import` 한 객체를 직접 전달 |
| 설정 병합 | 디렉터리별 파일을 자동으로 상속·병합 | 배열 순서대로 적용, 자동 상속 없음 |
| 무시 목록 | `.eslintignore` 별도 파일 | 설정 안의 `globalIgnores` |
| 적용 범위 | `overrides` 필드 | 배열 각 객체의 `files` |

플러그인을 문자열이 아니라 `import` 한 객체로 넘기는 것이 가장 큰 변화입니다. 이전 형식에서는 ESLint 가 `"react-hooks"` 라는 문자열을 보고 `eslint-plugin-react-hooks` 를 어떤 경로에서 찾을지 스스로 결정했는데, 그 탐색 규칙이 복잡해서 모노레포나 패키지 매니저에 따라 찾지 못하는 문제가 자주 발생했습니다. 플랫 설정은 자바스크립트의 `import` 해석 규칙을 그대로 쓰므로 이 문제가 없습니다.

`shop` 이나 `project3` 같은 CRA 프로젝트는 `package.json` 의 `eslintConfig` 필드로 이전 형식을 사용합니다.

```json
"eslintConfig": {
  "extends": ["react-app", "react-app/jest"]
}
```

같은 저장소 안에 두 형식이 공존하는 셈인데, 각 프로젝트가 독립된 `node_modules` 와 빌드 도구를 가지므로 서로 간섭하지 않습니다.

## 실행 방법

```bash
cd project2-2
npm run lint             # eslint . 를 실행합니다

npx eslint src           # 특정 디렉터리만 검사합니다
npx eslint . --fix       # 자동으로 고칠 수 있는 항목을 수정합니다
npx eslint . --max-warnings 0   # 경고가 하나라도 있으면 실패로 처리합니다
```

`--fix` 가 고칠 수 있는 것은 의미를 바꾸지 않는 변경뿐입니다. 세미콜론 추가나 따옴표 통일은 자동으로 처리되지만, 빠진 의존성을 추가하는 일은 동작을 바꿀 수 있으므로 자동 수정 대상이 아닙니다.

## project2-1 의 누락

`project2-1/package.json` 에는 `lint` 스크립트와 ESLint 관련 devDependencies 가 모두 선언되어 있지만, 저장소에 `project2-1/eslint.config.js` 파일이 커밋되어 있지 않습니다. 따라서 `npm run lint` 를 실행하면 ESLint 가 설정 파일을 찾지 못해 실패합니다.

`project2` 나 `project2-2` 의 `eslint.config.js` 를 복사해 오면 해결됩니다.

## 다음에 읽을 페이지

- [Vite 와 Rolldown](Vite-and-Rolldown) — 이 설정이 함께 쓰이는 빌드 도구입니다.
- [자주 겪는 문제와 해결](Troubleshooting) — ESLint 경고가 가리키는 실제 버그 사례를 정리했습니다.
