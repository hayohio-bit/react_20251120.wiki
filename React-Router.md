# React Router

저장소에서 라우팅을 쓰는 프로젝트는 두 개이고, 서로 다른 메이저 버전을 사용합니다.

| 프로젝트 | 버전 | 사용한 기능 |
|----------|------|------------|
| `project3` | `react-router-dom` 7.9.6 | `BrowserRouter`, `Routes`, `Route`, `useParams`, `useNavigate` |
| `shop` | `react-router-dom` 6.30.2 | 위 기능에 더해 중첩 라우트, `Outlet`, `Link`, 404 처리, `basename`, future 플래그 |

## 라우팅이 필요한 이유

여러 화면을 가진 웹 애플리케이션은 화면마다 고유한 주소를 가져야 합니다. 주소가 없으면 다음이 불가능합니다.

- 특정 상품 페이지 링크를 다른 사람에게 보낼 수 없습니다.
- 브라우저의 뒤로 가기 버튼이 동작하지 않습니다.
- 새로 고침하면 첫 화면으로 돌아갑니다.

전통적인 방식은 주소가 바뀔 때마다 서버에서 새 HTML 을 받아 오는 것입니다. 이 경우 화면 전체가 다시 그려지고, 이미 받아 둔 자바스크립트와 CSS 도 다시 평가됩니다.

React Router 는 주소 변경을 브라우저의 History API 로 가로채서, 서버 요청 없이 주소만 바꾸고 화면에 그릴 컴포넌트를 교체합니다. 이런 방식의 애플리케이션을 SPA(Single Page Application) 라고 부릅니다.

## 기본 구조

### 1) 라우터로 감쌉니다

```jsx
// project3/src/index.js
import { BrowserRouter } from 'react-router-dom'

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <BrowserRouter>
      <App />
    </BrowserRouter>
);
```

`BrowserRouter` 는 현재 주소를 읽고 그 값을 하위 컴포넌트에 제공합니다. 라우팅 관련 Hook 은 모두 이 컴포넌트 안쪽에서만 동작합니다.

`BrowserRouter` 외에 `HashRouter` 도 있습니다. 주소를 `/detail/3` 대신 `/#/detail/3` 형태로 만드는 라우터인데, 정적 호스팅 환경에서 새로 고침 시 404 가 나는 문제를 피하는 용도로 씁니다. 자세한 내용은 [GitHub Pages 배포](Deployment-GitHub-Pages) 에 있습니다.

### 2) 경로와 컴포넌트를 연결합니다

```jsx
// project3/src/App.js
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/new" element={<New />} />
  <Route path="/diary/:id" element={<Diary />} />
  <Route path="/edit/:id" element={<Edit />} />
</Routes>
```

`Routes` 는 자식 `Route` 들의 `path` 를 현재 주소와 비교해서, 가장 잘 맞는 것 하나를 골라 그 `element` 를 렌더링합니다. "가장 잘 맞는" 기준은 작성 순서가 아니라 구체성입니다. `/diary/:id` 와 `/diary/new` 가 모두 있으면, 주소가 `/diary/new` 일 때 매개변수가 없는 쪽이 선택됩니다.

`:id` 처럼 콜론으로 시작하는 부분은 URL 파라미터입니다. 그 자리에 어떤 값이 와도 매칭되며, 실제 값은 `useParams` 로 읽습니다.

### 3) 파라미터를 읽습니다

```jsx
// project3/src/page/Diary.js
import { useParams } from "react-router-dom";

const Diary = () => {
    const { id } = useParams();
    // ...
};
```

`useParams` 가 반환하는 값은 **항상 문자열**입니다. 주소는 문자열이므로 타입 정보가 없기 때문입니다. 숫자로 비교해야 하면 명시적으로 변환해야 합니다.

```jsx
// shop/src/components/Detail.js
const { type, id } = useParams();
const numericId = Number(id);                     // 문자열 → 숫자
const item = sourceArray.find((f) => f.id === numericId);
```

`f.id === id` 라고 썼다면 숫자 `3` 과 문자열 `"3"` 을 비교하게 되어 항상 `false` 가 됩니다. `project3/src/App.js` 의 `reducer` 는 반대 방향으로 접근해서, 양쪽을 모두 문자열로 바꿔 비교합니다.

```jsx
case "UPDATE": {
  return state.map((it) =>
    String(it.id) === String(action.data.id) ? { ...action.data } : it
  );
}
```

### 4) 이동시킵니다

```jsx
// project3/src/component/Editor.js
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();
navigate("/");        // 지정한 경로로 이동합니다
navigate(-1);         // 브라우저 뒤로 가기와 같습니다
```

`useNavigate` 는 함수를 반환하고, 그 함수를 호출하면 주소가 바뀝니다. 저장 버튼을 눌러 처리가 끝난 뒤 목록으로 돌아가는 것처럼, 사용자의 클릭이 아니라 코드의 판단으로 이동해야 할 때 씁니다.

```jsx
// shop/src/App.js — 내비게이션 바
<Nav.Link onClick={() => navigate("/")}>홈으로</Nav.Link>
<Nav.Link onClick={() => navigate("/cart")}>장바구니</Nav.Link>
```

## Link 와 useNavigate 의 선택

`shop` 은 두 방식을 함께 씁니다.

```jsx
// Link — 앵커 태그를 생성합니다
<Link to="/cart">
  <Button variant="outline-success">주문상품 확인하기</Button>
</Link>

// useNavigate — 클릭 핸들러에서 호출합니다
<Nav.Link onClick={() => navigate("/cart")}>장바구니</Nav.Link>
```

두 방식은 결과가 같아 보이지만 생성되는 HTML 이 다릅니다.

| | `Link` | `useNavigate` |
|---|--------|---------------|
| 생성되는 태그 | `<a href="/cart">` | 없음 (일반 요소의 이벤트 핸들러) |
| 새 탭에서 열기 | 가운데 버튼 클릭으로 가능합니다 | 불가능합니다 |
| 마우스를 올렸을 때 주소 표시 | 나타납니다 | 나타나지 않습니다 |
| 검색 엔진 인식 | 링크로 인식합니다 | 인식하지 못합니다 |
| 키보드 접근 | Tab 으로 이동, Enter 로 실행됩니다 | 요소에 따라 다릅니다 |

**사용자가 "이동" 이라고 인식하는 동작에는 `Link` 를 쓰는 것이 원칙입니다.** `useNavigate` 는 폼 제출 후 이동, 로그인 성공 후 이동처럼 사용자의 클릭이 곧바로 이동을 의미하지 않는 경우에 씁니다.

`shop` 의 내비게이션 바는 `Link` 로 바꾸는 것이 적절합니다. `react-bootstrap` 의 `Nav.Link` 는 `as` 속성으로 다른 컴포넌트를 지정할 수 있습니다.

```jsx
import { Link } from 'react-router-dom';

<Nav.Link as={Link} to="/cart">장바구니</Nav.Link>
```

## 중첩 라우트와 Outlet

`shop` 의 회사소개 페이지는 하위 페이지 두 개를 가집니다.

```jsx
// shop/src/App.js
<Route path="/about" element={<About />}>
  <Route path="member" element={<Member />} />
  <Route path="location" element={<Location />} />
</Route>
```

`Route` 안에 `Route` 를 넣으면 경로가 이어 붙습니다. `/about/member` 와 `/about/location` 이 만들어집니다. 자식의 `path` 에 슬래시를 붙이지 않은 점에 주의하십시오. `path="/member"` 라고 쓰면 절대 경로로 해석되어 부모와 이어지지 않습니다.

자식이 그려질 위치는 부모가 `Outlet` 으로 지정합니다.

```jsx
// shop/src/components/About.js
import { Link, Outlet } from 'react-router-dom';

const About = () => {
    return (
        <div className='container mt-5'>
            <h2>회사소개</h2>
            <p>과일 농장 소개 페이지</p>

            <div>
                <Link to="member">멤버소개</Link>
                <Link to="location">오시는 길</Link>
            </div>

            {/* 여기에 자식 라우트가 그려집니다 */}
            <Outlet />
        </div>
    )
}
```

`<Link to="member">` 처럼 슬래시 없이 쓰면 현재 경로를 기준으로 한 상대 경로가 됩니다. `/about` 에서 클릭하면 `/about/member` 로 이동합니다.

이 구조의 장점은 공통 부분이 유지된다는 것입니다. 하위 페이지를 오가도 "회사소개" 제목과 서브 메뉴는 다시 그려지지 않고, `Outlet` 자리만 교체됩니다.

## 404 처리

```jsx
// shop/src/App.js — Routes 의 마지막에 둡니다
<Route path="*" element={<NotFound />} />
```

`*` 는 다른 어떤 `Route` 와도 맞지 않는 모든 주소에 매칭됩니다. 이것을 splat 경로 또는 catch-all 경로라고 부릅니다. 이 경로가 없으면 잘못된 주소로 들어왔을 때 `Routes` 가 아무것도 렌더링하지 않아서, 헤더와 푸터만 있는 빈 화면이 나타납니다.

## basename: 하위 경로에 배포할 때

```jsx
// shop/src/index.js
<BrowserRouter basename={process.env.PUBLIC_URL}>
```

`basename` 은 모든 경로 앞에 붙는 공통 접두사입니다. `shop` 은 `https://hayohio-bit.github.io/react_20251120` 에 배포되므로, 실제 주소는 아래와 같이 대응됩니다.

| `Route` 의 `path` | 실제 URL |
|-------------------|----------|
| `/` | `https://hayohio-bit.github.io/react_20251120/` |
| `/cart` | `https://hayohio-bit.github.io/react_20251120/cart` |

`basename` 없이 배포하면 `Routes` 가 주소의 `/react_20251120` 부분까지 경로로 보기 때문에 어떤 `Route` 와도 맞지 않고, 404 페이지만 나타납니다.

`process.env.PUBLIC_URL` 을 쓰면 이 값이 `package.json` 의 `homepage` 에서 자동으로 도출되므로, 로컬 개발(빈 문자열) 과 배포(`/react_20251120`) 를 같은 코드로 처리할 수 있습니다.

## future 플래그: v6 에서 v7 준비하기

```jsx
// shop/src/index.js
<BrowserRouter
  basename={process.env.PUBLIC_URL}
  future={{
    v7_startTransition: true,
    v7_relativeSplatPath: true,
  }}
>
```

`future` 플래그는 다음 메이저 버전에서 기본이 될 동작을 미리 켜 보는 장치입니다. v6 을 쓰면서 플래그를 하나씩 켜고 문제를 해결해 두면, v7 로 올릴 때 한꺼번에 깨지는 상황을 피할 수 있습니다.

### v7_startTransition

라우터의 상태 갱신을 `React.useTransition` 으로 감쌉니다. 화면 전환 중에도 입력 반응이 멈추지 않게 하는 효과가 있습니다.

공식 문서가 밝힌 제약이 하나 있습니다. `React.lazy` 를 컴포넌트 함수 안에서 호출하면 이 플래그와 호환되지 않습니다. `React.lazy` 는 모듈 최상위에서 호출해야 합니다.

```jsx
// 올바른 위치 — 모듈 최상위
const Detail = React.lazy(() => import('./components/Detail'));

function App() { /* ... */ }
```

### v7_relativeSplatPath

`dashboard/*` 처럼 여러 구간을 가진 splat 경로 안에서 상대 경로가 해석되는 방식을 바꿉니다. 이런 경로를 쓰고 그 안에서 상대 링크를 사용한다면, 플래그를 켠 뒤 링크 대상이 달라지는지 확인해야 합니다.

`shop` 의 splat 경로는 404 처리용 `path="*"` 하나뿐이고 그 안에 상대 링크가 없으므로, 이 플래그를 켜도 동작이 달라지지 않습니다.

## v6 과 v7 의 차이

`project3` 이 쓰는 v7 과 `shop` 이 쓰는 v6 의 주요 차이는 다음과 같습니다.

### 패키지 구조 통합

v7 에서 `react-router-dom`, `@remix-run/react`, `@remix-run/router` 등이 `react-router` 패키지 하나로 통합되었습니다. `react-router-dom` 은 `react-router` 를 다시 내보내는 형태로 계속 배포되므로, 기존 코드는 그대로 동작합니다.

v7 프로젝트를 새로 작성한다면 `react-router` 에서 직접 가져오는 것이 권장 형태입니다.

```jsx
// v7 의 권장 형태
import { BrowserRouter, Routes, Route } from "react-router";

// project3 이 쓰는 형태 — 여전히 동작합니다
import { Route, Routes } from 'react-router-dom';
```

### 요구 사항 상향

v7 은 Node 20 이상, React 18 이상, react-dom 18 이상을 요구합니다. 이 저장소는 React 19 를 쓰므로 조건을 충족합니다.

### 마이그레이션 부담

공식 문서는 v6 에서 future 플래그를 모두 켜 둔 상태라면 v7 로 올릴 때 깨지는 변경이 없다고 밝히고 있습니다. `shop` 이 플래그 두 개를 켜 둔 것이 이 준비 작업에 해당합니다.

### 세 가지 사용 모드

v7 은 세 가지 모드를 제공합니다.

| 모드 | 설명 | 이 저장소의 사용 |
|------|------|----------------|
| Declarative | `BrowserRouter` + `Routes` + `Route`. v6 과 같은 방식입니다. | `project3` 이 사용합니다 |
| Data | `createBrowserRouter` 로 라우트를 객체 배열로 정의하고, loader 와 action 으로 데이터 로딩을 라우터에 맡깁니다. | 사용하지 않습니다 |
| Framework | Vite 플러그인과 함께 쓰며 파일 기반 라우팅, 서버 렌더링, 타입 생성을 제공합니다. | 사용하지 않습니다 |

Data 모드의 `loader` 는 컴포넌트가 렌더링되기 **전에** 데이터를 가져옵니다. `useEffect` 안에서 데이터를 요청하는 방식은 "컴포넌트 렌더링 → effect 실행 → 요청 → 응답 → 리렌더링" 순서라서 로딩 화면이 반드시 한 번 나타나지만, `loader` 는 그 단계를 앞당깁니다.

## 자주 쓰는 Hook 과 컴포넌트 정리

| 이름 | 종류 | 용도 | 저장소 사용 |
|------|------|------|------------|
| `BrowserRouter` | 컴포넌트 | 라우팅 기능을 하위에 제공합니다 | project3, shop |
| `Routes` | 컴포넌트 | 자식 `Route` 중 하나를 선택합니다 | project3, shop |
| `Route` | 컴포넌트 | 경로와 컴포넌트를 연결합니다 | project3, shop |
| `Link` | 컴포넌트 | 앵커 태그로 이동합니다 | shop |
| `NavLink` | 컴포넌트 | `Link` 에 현재 경로 여부를 추가로 제공합니다 | 사용하지 않습니다 |
| `Outlet` | 컴포넌트 | 자식 라우트가 그려질 자리를 지정합니다 | shop |
| `Navigate` | 컴포넌트 | 렌더링되는 순간 다른 경로로 보냅니다 | 사용하지 않습니다 |
| `useNavigate` | Hook | 코드로 이동시킵니다 | project3, shop |
| `useParams` | Hook | URL 파라미터를 읽습니다 | project3, shop |
| `useLocation` | Hook | 현재 경로, 쿼리 문자열, state 를 읽습니다 | 사용하지 않습니다 |
| `useSearchParams` | Hook | 쿼리 문자열을 읽고 씁니다 | 사용하지 않습니다 |

### useSearchParams 가 유용해지는 지점

`shop` 의 검색어와 정렬 기준은 현재 `useState` 로 관리합니다.

```jsx
const [input, setInput] = useState("");
```

이 방식에서는 "사과를 검색한 결과 화면" 의 링크를 다른 사람에게 보낼 수 없습니다. 주소에 검색어가 담겨 있지 않기 때문입니다. `useSearchParams` 로 옮기면 `?q=사과&sort=low` 같은 주소가 만들어지고, 그 주소를 공유하거나 북마크할 수 있습니다.

```jsx
import { useSearchParams } from 'react-router-dom';

const [searchParams, setSearchParams] = useSearchParams();
const keyword = searchParams.get('q') ?? '';

<input value={keyword}
       onChange={(e) => setSearchParams({ q: e.target.value })} />
```

## 다음에 읽을 페이지

- [GitHub Pages 배포](Deployment-GitHub-Pages) — 정적 호스팅에서 새로 고침 시 404 가 나는 원인과 해결 방법입니다.
- [axios 와 데이터 통신](Axios-and-Data-Fetching) — 라우팅된 페이지에서 데이터를 가져오는 방법입니다.
