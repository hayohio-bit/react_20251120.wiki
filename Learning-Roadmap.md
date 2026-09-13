# 학습 로드맵과 참고 자료

이 저장소의 실습으로 익힌 범위와, 그다음에 무엇을 배울지 정리합니다.

## 지금까지 익힌 범위

| 영역 | 익힌 것 | 익히지 않은 것 |
|------|---------|---------------|
| React 기본 | 컴포넌트, JSX, props, state, 이벤트 | 에러 경계, Portal, 합성 패턴의 심화 |
| Hooks | `useState`, `useEffect`, `useRef`, `useReducer`, `useContext` | `useMemo`, `useCallback`, `useTransition`, 커스텀 Hook |
| 상태 관리 | 상태 끌어올리기, reducer, Context | 외부 상태 관리 라이브러리, 서버 상태 |
| 라우팅 | 경로 정의, 파라미터, 중첩 라우트, 404 | 보호된 경로, Data 모드의 loader, 지연 로딩 |
| 통신 | axios, async/await, try/catch | 요청 취소, 캐시, 재시도, 로딩 상태 관리 |
| 스타일 | CSS 파일, 인라인 스타일, Bootstrap | CSS Modules, Tailwind, CSS-in-JS |
| 품질 | ESLint 설정 | 테스트 작성, 타입 검사 |
| 배포 | GitHub Pages 수동 배포 | 자동 배포, 환경별 설정 분리 |

## 다음 단계 순서

### 1 단계: 지금 코드를 정리합니다 (가장 효과가 큽니다)

새 기술을 배우기 전에, 이미 만든 코드를 고치면서 배운 것을 확실히 하는 편이 낫습니다. [자주 겪는 문제와 해결](Troubleshooting) 의 1 부에 정리한 항목들이 대상입니다.

| 작업 | 배우는 것 |
|------|----------|
| `shop/src/App.js` 에서 홈 화면을 `Home` 컴포넌트로 분리합니다 | 컴포넌트 분리 기준 |
| `Board.js` 의 boolean 네 개를 상태 하나로 합칩니다 | 상태 설계 |
| `Cart.js` 의 `key={index}` 를 고유 키로 바꿉니다 | 재조정과 key |
| `project3/src/util.js` 의 `getMonthRangeByDate` 를 완성합니다 | 날짜 계산 |
| CRA 기본 테스트를 실제 화면에 맞게 고칩니다 | Testing Library |
| `gh-pages` 를 devDependencies 에 추가합니다 | 의존성 관리 |

### 2 단계: 커스텀 Hook 으로 반복을 줄입니다

같은 패턴이 여러 프로젝트에 반복해서 나타납니다. 추출 대상은 다음과 같습니다.

| 커스텀 Hook | 추출할 코드 |
|------------|------------|
| `useInput` | `chapter5/Body2`, `project2-2/TodoEditor` 의 입력 상태와 핸들러 |
| `useLocalStorage` | `shop/App.js` 의 장바구니 읽기·쓰기 |
| `useFetch` | axios 요청과 로딩·오류 상태 |

구현 예시는 [React Hooks 정리](React-Hooks) 의 "커스텀 Hook" 절에 있습니다.

### 3 단계: TypeScript

이 저장소에서 실제로 발생한 문제들이 TypeScript 로는 컴파일 단계에서 잡힙니다.

| 저장소의 문제 | TypeScript 가 잡는 방식 |
|--------------|----------------------|
| `new Data(...)` 오타 | `Data` 라는 이름을 찾을 수 없다고 보고합니다 |
| `useParams` 의 문자열과 숫자 비교 | `string` 과 `number` 비교를 오류로 표시합니다 |
| id 타입이 문자열과 숫자로 섞임 | 타입을 하나로 정하도록 강제합니다 |
| props 이름 오타 | 정의되지 않은 prop 이라고 보고합니다 |

시작 방법은 새 프로젝트를 TypeScript 템플릿으로 만드는 것입니다.

```bash
npm create vite@latest my-app -- --template react-ts
```

기존 프로젝트를 옮길 때는 파일 하나씩 `.tsx` 로 바꿔 가는 점진적 방식을 쓸 수 있습니다. `@types/react` 와 `@types/react-dom` 은 이 저장소의 Vite 프로젝트에 이미 설치되어 있습니다.

### 4 단계: 서버 상태 관리

`shop` 에서 axios 요청이 늘어나면 아래 코드가 화면마다 반복됩니다.

```jsx
const [data, setData] = useState(null);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
useEffect(() => { /* 요청, 취소, 오류 처리 */ }, []);
```

TanStack Query 를 쓰면 이 반복이 사라지고, 캐시·재시도·자동 갱신이 함께 따라옵니다. 도입을 검토할 시점은 아래 중 하나에 해당할 때입니다.

- 같은 데이터를 두 개 이상의 화면에서 쓰고 있습니다.
- 데이터를 수정한 뒤 목록을 다시 불러오는 코드를 직접 쓰고 있습니다.
- 로딩과 오류 상태를 관리하는 코드가 화면마다 중복됩니다.

### 5 단계: 프레임워크

React 자체는 화면을 그리는 라이브러리이고, 라우팅·데이터 로딩·서버 렌더링·빌드 설정은 직접 조합해야 합니다. 프레임워크는 그 조합을 미리 정해 둔 것입니다.

| 프레임워크 | 특징 |
|-----------|------|
| Next.js | 파일 기반 라우팅, 서버 컴포넌트, 다양한 렌더링 방식을 제공합니다. 사용자가 가장 많습니다. |
| React Router (Framework 모드) | 이 저장소가 이미 쓰는 라우터의 확장입니다. 기존 지식을 이어서 쓸 수 있습니다. |
| Remix | React Router 팀이 만들었으며, 웹 표준에 가깝게 설계되었습니다. |

`shop` 같은 쇼핑몰은 검색 엔진 노출이 중요하므로, 서버 렌더링을 제공하는 프레임워크가 적합해지는 대표적인 예입니다. 현재의 CRA 빌드는 빈 HTML 하나만 응답하고 자바스크립트가 화면을 그리므로, 검색 엔진이 내용을 읽기 어렵습니다.

### 6 단계: 백엔드 연동

지금은 모든 데이터가 소스 코드 안에 하드코딩되어 있거나(`shop/src/db/fruit.js`) 정적 JSON 파일입니다. 실제 서비스로 만들려면 다음이 필요합니다.

| 영역 | 배울 것 |
|------|--------|
| API 설계 | REST 의 자원 표현과 HTTP 메서드 |
| 인증 | 로그인, 토큰 저장 위치, 만료 처리 |
| 데이터베이스 | 스키마 설계, 조회 최적화 |
| 파일 업로드 | 상품 이미지 등록 |

`shop/src/components/Board.js` 의 게시판을 실제 서버와 연결하는 것이 좋은 연습 과제입니다. 목록·읽기·작성·수정 기능이 이미 있으므로, 배열 조작을 HTTP 요청으로 바꾸기만 하면 됩니다. 대응 관계는 [axios 와 데이터 통신](Axios-and-Data-Fetching) 에 정리했습니다.

## 참고 자료

### 공식 문서

| 대상 | 주소 |
|------|------|
| React | https://react.dev |
| React 한국어 문서 | https://ko.react.dev |
| Vite | https://vite.dev |
| React Router | https://reactrouter.com |
| axios | https://axios-http.com |
| Bootstrap | https://getbootstrap.com |
| React Bootstrap | https://react-bootstrap.netlify.app |
| Testing Library | https://testing-library.com |
| ESLint | https://eslint.org |
| MDN (웹 표준 전반) | https://developer.mozilla.org/ko |

공식 문서를 우선 보아야 하는 이유는, 블로그 글이 작성 당시 버전을 기준으로 하기 때문입니다. React 19 에서 `propTypes` 가 제거되고 `ReactDOM.render` 가 사라졌는데, 그 이전에 쓰인 글은 여전히 이전 방식을 설명합니다.

### 이 저장소와 관련된 특정 문서

| 주제 | 주소 |
|------|------|
| React 19 업그레이드 안내 | https://react.dev/blog/2024/12/05/react-19 |
| Create React App 지원 중단 공지 | https://react.dev/blog/2025/02/14/sunsetting-create-react-app |
| 처음부터 React 앱 만들기 | https://react.dev/learn/build-a-react-app-from-scratch |
| Vite 의 Rolldown 통합 안내 | https://v7.vite.dev/guide/rolldown |
| React Router v6 future 플래그 | https://reactrouter.com/6.30.3/upgrading/future |
| React Router v6 에서 v7 로 | https://reactrouter.com/upgrading/v6 |
| web-vitals 저장소 | https://github.com/GoogleChrome/web-vitals |
| Core Web Vitals 설명 | https://web.dev/articles/vitals |
| GitHub Pages 문서 | https://docs.github.com/pages |
| SPA 를 GitHub Pages 에 배포하기 | https://github.com/rafgraph/spa-github-pages |

### 도구

| 도구 | 용도 |
|------|------|
| React Developer Tools (브라우저 확장) | 컴포넌트 트리, props, state 확인과 렌더링 프로파일링 |
| Lighthouse (크롬 개발자 도구 내장) | 성능, 접근성, SEO 점수 측정 |
| Can I use (https://caniuse.com) | 특정 문법이나 API 의 브라우저 지원 확인 |
| Bundlephobia (https://bundlephobia.com) | 패키지를 설치했을 때 늘어나는 번들 크기 확인 |

React Developer Tools 의 Profiler 탭은 [성능 최적화와 web-vitals](Performance-and-Web-Vitals) 에서 설명한 "측정 후 최적화" 순서를 실행하는 도구입니다. 어떤 컴포넌트가 몇 번, 얼마나 오래 렌더링되었는지 보여 줍니다.

## 학습 방법에 대한 제안

**공식 문서의 예제를 그대로 따라 치기보다, 이 저장소의 코드에 적용해 봅니다.** `useMemo` 의 사용법을 문서에서 읽었다면, `shop` 의 검색 필터에 적용하고 Profiler 로 차이를 측정해 봅니다. 차이가 없다면 그것도 결과입니다. 언제 최적화가 필요 없는지 아는 것이 언제 필요한지 아는 것만큼 중요합니다.

**오류 메시지를 끝까지 읽습니다.** React 의 오류 메시지는 대부분 원인과 해결 방법을 함께 알려 줍니다. "Invalid hook call" 은 가능한 원인 세 가지를 나열해 주고, "You provided a `checked` prop without an `onChange` handler" 는 무엇이 빠졌는지 정확히 지목합니다.

**동작하는 코드와 올바른 코드를 구분합니다.** `project2-2` 의 체크박스는 동작하지만 경고를 냅니다. `project3` 의 `switch` 문은 동작하지만 읽기 어렵습니다. 동작 여부만 기준으로 삼으면 이런 것들이 누적되고, 나중에 원인을 찾기 어려운 문제로 돌아옵니다.

**버전을 확인하는 습관을 들입니다.** 이 저장소만 해도 React Router 가 두 가지 버전, Bootstrap 이 두 가지 버전으로 섞여 있습니다. 검색해서 찾은 코드가 동작하지 않는 이유는 대부분 버전 차이입니다. `package.json` 을 먼저 확인하고, 그 버전의 문서를 봅니다.
