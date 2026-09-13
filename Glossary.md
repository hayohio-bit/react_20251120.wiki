# 용어집

이 위키에서 쓰는 용어를 정의합니다. 각 항목은 해당 개념을 자세히 다루는 페이지로 연결됩니다.

## React 관련

**컴포넌트 (component)**
JSX 를 반환하는 함수입니다. 이름을 대문자로 시작해야 JSX 변환기가 HTML 요소가 아닌 컴포넌트로 인식합니다. → [React 19 핵심 개념](React-19-Core)

**JSX (JavaScript XML)**
자바스크립트 안에 HTML 과 비슷한 문법을 쓸 수 있게 하는 문법 확장입니다. 브라우저가 직접 해석하지 못하므로 빌드 도구가 함수 호출로 변환합니다. → [React 19 핵심 개념](React-19-Core)

**props**
부모 컴포넌트가 자식에게 전달하는 값입니다. 자식은 읽을 수만 있고 바꿀 수 없습니다.

**state**
컴포넌트가 스스로 관리하는 값입니다. 바뀌면 리렌더링이 일어납니다.

**리렌더링 (re-rendering)**
상태나 props 가 바뀌어 컴포넌트 함수가 다시 호출되는 것입니다. 함수가 다시 호출된다고 해서 실제 DOM 이 반드시 바뀌는 것은 아닙니다.

**Virtual DOM**
화면 구조를 표현하는 자바스크립트 객체 트리입니다. 실제 DOM 을 직접 다루는 것보다 비교 비용이 낮아서, 무엇이 달라졌는지 판단하는 중간 단계로 씁니다.

**재조정 (reconciliation)**
이전 Virtual DOM 과 새 Virtual DOM 을 비교해서 실제 DOM 의 어느 부분을 고칠지 결정하는 과정입니다.

**key**
목록을 렌더링할 때 각 항목을 식별하는 값입니다. React 는 key 로 이전 목록과 새 목록의 항목을 짝지어, 무엇이 추가·삭제·이동되었는지 판단합니다. 배열 인덱스를 쓰면 항목 추가·삭제 시 문제가 생깁니다. → [자주 겪는 문제와 해결](Troubleshooting)

**불변성 (immutability)**
기존 값을 수정하지 않고 새 값을 만들어 쓰는 원칙입니다. React 는 참조 비교로 변경을 감지하므로, 원본을 수정하면 변경을 감지하지 못합니다.

**Hook**
함수 컴포넌트에서 상태나 생명 주기 기능을 쓸 때 호출하는 함수입니다. 이름이 `use` 로 시작합니다. → [React Hooks 정리](React-Hooks)

**Hook 규칙 (rules of hooks)**
최상위에서만 호출하고, 컴포넌트나 다른 Hook 안에서만 호출한다는 두 가지 규칙입니다. React 가 Hook 을 호출 순서로 식별하기 때문에 필요합니다.

**커스텀 Hook**
여러 Hook 을 조합해 만든 재사용 가능한 함수입니다. 이름을 `use` 로 시작해야 합니다.

**부수 효과 (side effect)**
화면을 그리는 것 외의 동작입니다. 데이터 요청, 이벤트 리스너 등록, 타이머 설정, 브라우저 저장소 기록이 여기에 해당하며, `useEffect` 안에 둡니다.

**정리 함수 (cleanup function)**
`useEffect` 가 반환하는 함수입니다. 컴포넌트가 사라지거나 effect 를 다시 실행하기 직전에 호출됩니다. 등록한 것을 해제하는 데 씁니다.

**의존성 배열 (dependency array)**
`useEffect`, `useMemo`, `useCallback` 의 두 번째 인자입니다. 배열에 담긴 값이 바뀔 때만 다시 실행합니다.

**오래된 클로저 (stale closure)**
effect 나 콜백이 과거 렌더링의 값을 붙잡고 있어 최신 값을 읽지 못하는 상태입니다. 의존성 배열에 값을 빠뜨렸을 때 발생합니다. → [ESLint 플랫 설정](ESLint-Flat-Config)

**배치 (batching)**
한 번의 이벤트 처리에서 발생한 여러 상태 변경을 모아 한 번에 반영하는 동작입니다. 그래서 같은 이벤트 안에서 `setCount(count + 1)` 을 세 번 호출해도 1 만 증가합니다.

**상태 끌어올리기 (lifting state up)**
형제 컴포넌트가 같은 값을 공유해야 할 때, 그 값을 공통 부모로 옮기는 것입니다. → [상태 관리 패턴의 발전 과정](State-Management)

**props 내려꽂기 (prop drilling)**
중간 컴포넌트가 자신은 쓰지 않는 props 를 전달만 하기 위해 받는 상황입니다. Context 로 해결합니다.

**Context API**
컴포넌트 트리의 한 지점에 값을 두고, 그 아래 모든 자손이 중간 단계를 거치지 않고 읽을 수 있게 하는 기능입니다.

**Provider**
Context 의 값을 제공하는 컴포넌트입니다. `<TodoContext.Provider value={...}>` 형태로 씁니다.

**reducer**
`(현재상태, action) => 새상태` 형태의 순수 함수입니다. 상태 변경 규칙을 한곳에 모으는 데 씁니다.

**action**
"무엇을 하고 싶은지" 를 담은 객체입니다. 보통 `type` 필드로 종류를 구분합니다.

**dispatch**
action 을 reducer 에 전달하는 함수입니다.

**순수 함수 (pure function)**
같은 입력에 항상 같은 출력을 내고, 외부 상태를 바꾸지 않는 함수입니다. 테스트하기 쉽다는 것이 실용적인 장점입니다.

**제어 컴포넌트 (controlled component)**
입력 요소의 값을 React state 가 관리하는 방식입니다. `value` 와 `onChange` 를 함께 지정합니다.

**비제어 컴포넌트 (uncontrolled component)**
입력 요소의 값을 DOM 이 직접 관리하고, 필요할 때 `ref` 로 읽는 방식입니다. 파일 입력은 항상 비제어입니다.

**합성 (composition)**
컴포넌트를 props 나 `children` 으로 넘겨 조립하는 방식입니다. 상속 대신 쓰는 React 의 재사용 방법입니다.

**StrictMode**
개발 환경에서만 동작하는 검사용 컴포넌트입니다. 컴포넌트와 effect 를 두 번 실행해 문제를 드러냅니다.

**Fragment**
불필요한 DOM 요소를 만들지 않고 여러 요소를 묶는 장치입니다. `<>...</>` 로 줄여 씁니다.

**forwardRef**
React 18 까지 함수 컴포넌트에 `ref` 를 넘기기 위해 필요했던 함수입니다. React 19 부터는 `ref` 를 일반 prop 으로 받을 수 있어 필요하지 않습니다.

## 빌드 도구 관련

**번들링 (bundling)**
여러 파일로 나뉜 모듈을 하나 또는 몇 개의 파일로 묶는 작업입니다. 브라우저의 요청 수를 줄이기 위해 합니다.

**번들러 (bundler)**
번들링을 수행하는 도구입니다. Webpack, Rollup, Rolldown, esbuild 등이 있습니다.

**트랜스파일 (transpile)**
한 언어를 같은 수준의 다른 언어로 변환하는 것입니다. JSX 를 자바스크립트로, 최신 문법을 구형 문법으로 바꾸는 작업이 여기에 해당합니다. Babel 과 esbuild 가 담당합니다.

**ES 모듈 (ESM)**
`import` 와 `export` 를 쓰는 자바스크립트 표준 모듈 형식입니다. 브라우저가 직접 지원합니다.

**CommonJS**
`require` 와 `module.exports` 를 쓰는 Node.js 의 전통적인 모듈 형식입니다.

**HMR (Hot Module Replacement)**
파일이 바뀌었을 때 페이지 전체를 새로 고치지 않고 바뀐 모듈만 교체하는 기능입니다. → [Vite 와 Rolldown](Vite-and-Rolldown)

**Fast Refresh**
React 전용 HMR 입니다. 컴포넌트의 state 를 유지한 채 화면만 갱신합니다.

**의존성 사전 번들링 (dependency pre-bundling)**
Vite 가 개발 서버를 처음 띄울 때 `node_modules` 의 패키지만 미리 묶어 두는 작업입니다.

**코드 분할 (code splitting)**
번들을 여러 파일로 나누어 필요한 시점에 내려받게 하는 기법입니다. `React.lazy` 와 동적 `import` 로 구현합니다. → [성능 최적화와 web-vitals](Performance-and-Web-Vitals)

**트리 셰이킹 (tree shaking)**
어디서도 쓰이지 않는 코드를 번들에서 제거하는 최적화입니다.

**소스 맵 (source map)**
변환된 코드와 원본 코드의 위치를 연결하는 파일입니다. 개발자 도구에서 원본 기준으로 디버깅할 수 있게 합니다.

**eject**
CRA 가 숨겨 둔 설정 파일을 프로젝트로 꺼내는 명령입니다. 되돌릴 수 없습니다. → [Create React App 과 react-scripts](Create-React-App)

**플랫 설정 (flat config)**
ESLint 9 의 설정 파일 형식입니다. `eslint.config.js` 에 배열을 내보내고, 플러그인을 `import` 한 객체로 전달합니다. → [ESLint 플랫 설정](ESLint-Flat-Config)

**정적 분석 (static analysis)**
코드를 실행하지 않고 읽어서 문제를 찾는 것입니다. ESLint 와 TypeScript 가 이 방식으로 동작합니다.

**peer dependency**
패키지가 "직접 설치하지는 않지만 함께 설치되어 있기를 기대하는" 의존성입니다. 플러그인이 본체 패키지를 이렇게 선언합니다.

**npm 별칭 (alias)**
`"vite": "npm:rolldown-vite@7.2.5"` 처럼 한 이름으로 다른 패키지를 설치하는 문법입니다.

**overrides**
의존성의 의존성까지 특정 버전으로 강제하는 npm 필드입니다.

## 라우팅 관련

**SPA (Single Page Application)**
HTML 문서 하나를 받아 두고, 화면 전환을 자바스크립트가 처리하는 방식의 애플리케이션입니다.

**라우팅 (routing)**
주소에 따라 어떤 화면을 보여 줄지 결정하는 것입니다. → [React Router](React-Router)

**History API**
브라우저가 제공하는, 페이지를 새로 불러오지 않고 주소만 바꾸는 API 입니다. React Router 가 이것을 사용합니다.

**URL 파라미터**
`/detail/:id` 의 `:id` 처럼 경로의 일부가 변수인 부분입니다. `useParams` 로 읽으며, 값은 항상 문자열입니다.

**쿼리 문자열 (query string)**
`?q=사과&sort=low` 처럼 물음표 뒤에 오는 부분입니다. `useSearchParams` 로 다룹니다.

**중첩 라우트 (nested route)**
`Route` 안에 `Route` 를 두어 경로를 이어 붙이는 구조입니다. 자식이 그려질 위치는 `Outlet` 으로 지정합니다.

**splat 경로**
`*` 로 표시하는, 남은 경로 전부에 매칭되는 경로입니다. 404 처리에 씁니다.

**basename**
모든 경로 앞에 붙는 공통 접두사입니다. 하위 경로에 배포할 때 필요합니다.

**future 플래그**
다음 메이저 버전에서 기본이 될 동작을 미리 켜 보는 옵션입니다.

## 통신과 배포 관련

**Promise**
"지금은 결과가 없지만 나중에 채워질 자리" 를 나타내는 객체입니다. pending, fulfilled, rejected 세 상태를 가집니다. → [axios 와 데이터 통신](Axios-and-Data-Fetching)

**async / await**
Promise 를 동기 코드처럼 읽히게 쓰는 문법입니다. `await` 는 해당 함수의 실행만 멈추고 나머지는 계속 진행됩니다.

**AbortController**
진행 중인 네트워크 요청을 취소하는 표준 API 입니다. 컴포넌트가 사라질 때 요청을 정리하는 데 씁니다.

**CORS (Cross-Origin Resource Sharing)**
다른 출처의 자원에 접근할 수 있게 서버가 허용을 표시하는 구조입니다. 브라우저의 동일 출처 정책을 푸는 방법이며, 서버가 헤더를 응답해야 합니다.

**동일 출처 정책 (same-origin policy)**
프로토콜, 도메인, 포트가 모두 같아야 자원을 읽을 수 있게 하는 브라우저의 보안 규칙입니다.

**프록시 (proxy)**
개발 서버가 요청을 대신 백엔드로 전달해 주는 기능입니다. 개발 중 CORS 오류를 피하는 데 씁니다.

**인터셉터 (interceptor)**
axios 에서 모든 요청이나 응답을 거쳐 가는 처리기입니다. 토큰 부착이나 공통 오류 처리에 씁니다.

**정적 파일 (static file)**
서버에서 실행되지 않고 그대로 전송되는 파일입니다. HTML, CSS, 자바스크립트, 이미지가 해당합니다.

**정적 호스팅 (static hosting)**
정적 파일만 응답하는 호스팅입니다. GitHub Pages 가 여기에 해당합니다. → [GitHub Pages 배포](Deployment-GitHub-Pages)

## 성능 관련

**LCP (Largest Contentful Paint)**
화면에서 가장 큰 콘텐츠 요소가 그려질 때까지의 시간입니다. 2.5 초 이하가 권장 기준입니다.

**CLS (Cumulative Layout Shift)**
이미 표시된 요소가 예고 없이 움직인 정도를 누적한 값입니다. 0.1 이하가 권장 기준입니다.

**INP (Interaction to Next Paint)**
사용자 조작부터 화면이 갱신될 때까지의 시간입니다. FID 를 대체한 지표이며, 200ms 이하가 권장 기준입니다. → [성능 최적화와 web-vitals](Performance-and-Web-Vitals)

**FCP (First Contentful Paint)**
텍스트나 이미지가 처음으로 화면에 나타날 때까지의 시간입니다.

**TTFB (Time to First Byte)**
요청 후 서버 응답의 첫 바이트가 도착할 때까지의 시간입니다.

**메모이제이션 (memoization)**
계산 결과를 보관해 두었다가 같은 입력이 들어오면 다시 계산하지 않고 돌려주는 기법입니다. `useMemo`, `useCallback`, `React.memo` 가 이 방식으로 동작합니다.

**얕은 비교 (shallow comparison)**
객체의 각 속성을 한 단계만 비교하는 것입니다. 중첩된 객체는 참조만 비교하므로, 내용이 같아도 다른 객체면 다르다고 판단합니다.

## 테스트 관련

**단위 테스트 (unit test)**
함수나 컴포넌트 하나를 격리해서 검증하는 테스트입니다.

**단언문 (assertion)**
기대한 결과와 실제 결과가 같은지 확인하는 문장입니다. `expect(...).toBe(...)` 형태입니다. → [테스트 도구](Testing)

**모의 함수 (mock function)**
호출 여부와 인자를 기록하는 가짜 함수입니다. Jest 에서는 `jest.fn()`, Vitest 에서는 `vi.fn()` 입니다.

**질의 함수 (query)**
렌더링된 DOM 에서 요소를 찾는 함수입니다. `getBy`, `queryBy`, `findBy` 세 접두사가 각각 다르게 동작합니다.

**jsdom**
Node.js 환경에서 브라우저의 DOM API 를 흉내 내는 라이브러리입니다. 브라우저 없이 컴포넌트를 렌더링하기 위해 씁니다.
