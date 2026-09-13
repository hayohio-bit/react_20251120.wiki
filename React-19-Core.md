# React 19 핵심 개념

이 저장소의 모든 프로젝트는 React 19.2 를 사용합니다. 이 페이지는 React 가 화면을 그리는 과정과, 버전 19 에서 달라진 규칙을 저장소 코드와 함께 정리합니다.

## React 가 화면을 그리는 과정

React 는 "이 상태일 때 화면은 이렇게 생겼다" 를 함수로 선언하면, 상태가 바뀔 때 화면을 그 선언에 맞게 갱신해 주는 라이브러리입니다. 갱신 과정은 아래 순서로 진행됩니다.

1. `useState` 나 `useReducer` 가 관리하는 상태 값이 바뀝니다.
2. 그 상태를 사용하는 컴포넌트 함수가 다시 호출됩니다. 이 호출을 리렌더링이라고 부릅니다.
3. 함수가 반환한 JSX 로부터 화면 구조를 표현하는 자바스크립트 객체 트리가 만들어집니다. 이 트리를 Virtual DOM 이라고 부릅니다.
4. React 는 직전에 만들어 둔 Virtual DOM 과 새 Virtual DOM 을 비교합니다. 이 비교 과정을 재조정(reconciliation) 이라고 합니다.
5. 달라진 부분에 해당하는 실제 DOM 노드만 수정합니다.

3 단계와 4 단계를 거치는 이유는, 실제 DOM 을 조작하는 비용이 자바스크립트 객체를 다루는 비용보다 훨씬 크기 때문입니다. 화면 전체를 다시 만들지 않고 달라진 부분만 고치려면, 무엇이 달라졌는지 먼저 알아야 하고, 그 판단을 값싼 객체 비교로 대신하는 것입니다.

## 애플리케이션 진입점

React 애플리케이션은 HTML 안의 특정 DOM 노드 하나를 차지하고 그 안쪽을 관리합니다. 그 연결을 만드는 코드가 진입점 파일에 있습니다.

### CRA 프로젝트 (`shop/src/index.js`)

```js
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import { BrowserRouter } from 'react-router-dom';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
    <BrowserRouter
      basename={process.env.PUBLIC_URL}
      future={{
      v7_startTransition: true,
      v7_relativeSplatPath: true,
      }}
    >
      <App />
    </BrowserRouter>
);
```

`document.getElementById('root')` 는 `public/index.html` 안의 `<div id="root"></div>` 를 가리킵니다. `createRoot` 는 그 노드를 React 가 관리하는 영역으로 등록하고, `root.render(...)` 가 그 안에 컴포넌트 트리를 그립니다.

React 18 이전에는 `ReactDOM.render(<App />, container)` 를 사용했지만, React 19 에서는 이 함수가 제거되었습니다. 오래된 예제를 참고할 때 이 부분이 자주 문제가 됩니다.

### Vite 프로젝트 (`project2-2/src/main.jsx`)

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

`StrictMode` 는 개발 환경에서만 동작하는 검사용 컴포넌트입니다. 컴포넌트 함수와 `useEffect` 를 의도적으로 두 번 실행해서, 같은 입력에 대해 항상 같은 결과를 내지 않는 코드나 정리(cleanup) 함수를 빠뜨린 코드를 드러냅니다. 프로덕션 빌드에서는 이 중복 실행이 일어나지 않습니다. 개발 중 `console.log` 가 두 번 찍히는 현상의 원인이 대부분 여기에 있습니다.

`shop` 과 `project3` 의 진입점에는 `StrictMode` 가 없고, `project2` 계열에는 있습니다. Vite 의 React 템플릿이 기본으로 넣어 주기 때문입니다.

## JSX 가 실제로 변환되는 모습

JSX 는 자바스크립트 문법이 아니므로 브라우저가 직접 해석하지 못합니다. 빌드 도구가 JSX 를 함수 호출로 변환한 뒤 브라우저에 전달합니다.

```jsx
// 작성한 코드
const element = <h1 className="title">안녕하세요</h1>;
```

```js
// 변환 결과 (React 17 이후의 새 변환 방식)
import { jsx as _jsx } from 'react/jsx-runtime';
const element = _jsx('h1', { className: 'title', children: '안녕하세요' });
```

React 17 이전에는 `React.createElement('h1', ...)` 로 변환되었기 때문에, JSX 를 쓰는 파일마다 `import React from 'react'` 가 필요했습니다. 현재의 변환 방식에서는 빌드 도구가 `react/jsx-runtime` 을 자동으로 가져오므로 그 import 문이 없어도 동작합니다. 이 저장소에서도 `project2-1/src/App.jsx` 는 `import { useReducer, useRef } from 'react'` 만 적고 `React` 자체는 가져오지 않습니다.

다만 `React.createContext()` 처럼 `React` 라는 이름 자체를 사용해야 하는 파일에서는 여전히 import 가 필요합니다. `project2-2/src/App.jsx` 가 `import React, { useReducer, useRef } from 'react'` 로 시작하는 이유가 그것입니다.

### JSX 작성 규칙 요약

| 규칙 | 이유 | 예 |
|------|------|-----|
| 최상위 요소는 하나여야 합니다 | 함수는 값 하나만 반환할 수 있습니다 | `<>...</>` 또는 `<div>...</div>` 로 감쌉니다 |
| 속성명은 camelCase 로 씁니다 | 변환 결과가 자바스크립트 객체의 키가 되기 때문입니다 | `class` → `className`, `for` → `htmlFor` |
| 모든 태그를 닫아야 합니다 | XML 문법을 따르기 때문입니다 | `<img />`, `<br />` |
| 표현식은 중괄호로 감쌉니다 | 문자열이 아니라 자바스크립트 값을 넣는다는 표시입니다 | `{price.toLocaleString()}원` |
| 인라인 스타일은 객체로 씁니다 | DOM 의 `style` 속성이 객체이기 때문입니다 | `style={{ marginTop: '30px' }}` |

`shop/src/components/Products.js` 는 이 규칙이 모두 나타나는 짧은 예입니다.

```jsx
<div className="col-md-4" style={{ marginBottom: "50px" }}>
    <div onClick={() => navigate(`/detail/fruit/${id}`)}
         style={{ cursor: "pointer", textAlign: "center" }}>
        <img src={process.env.PUBLIC_URL + "/" + imgUrl}
             style={{ width: "100%", maxWidth: "250px", height: "auto" }}
             alt={title} />
        <h5 style={{ marginTop: "10px" }}>{title}</h5>
        <span>{price.toLocaleString()}원</span>
    </div>
</div>
```

## 컴포넌트

컴포넌트는 JSX 를 반환하는 함수입니다. 이름을 대문자로 시작해야 하는데, JSX 변환기가 소문자로 시작하는 태그는 `div` 나 `span` 같은 HTML 기본 요소로, 대문자로 시작하는 태그는 변수에 담긴 컴포넌트로 해석하기 때문입니다.

```jsx
// chapter4/src/App.js — 가장 단순한 형태
import './App.css';

function App() {
  return (
    <div className="App">
      <h2>안녕하세요</h2>
    </div>
  );
}

export default App;
```

클래스 컴포넌트도 아직 동작하지만, 이 저장소는 전부 함수 컴포넌트로 작성되어 있습니다. Hooks 가 도입된 뒤로는 함수 컴포넌트만으로 상태와 생명 주기를 모두 다룰 수 있기 때문입니다.

### export 방식 두 가지

```js
// 기본 내보내기 — 파일당 하나만 가능하고, 가져올 때 이름을 바꿀 수 있습니다
export default App;
import App from './App';

// 이름 붙은 내보내기 — 파일당 여러 개 가능하고, 가져올 때 이름이 같아야 합니다
export const DiaryStateContext = React.createContext();
import { DiaryStateContext } from '../App';
```

`project3/src/App.js` 는 두 방식을 함께 사용합니다. 컴포넌트 `App` 은 기본 내보내기로, Context 객체 두 개는 이름 붙은 내보내기로 내보냅니다.

## props

props 는 부모 컴포넌트가 자식 컴포넌트에 전달하는 값입니다. 자식은 받은 props 를 읽을 수만 있고 바꿀 수 없습니다. 데이터가 위에서 아래로만 흐르게 하여, 어떤 값이 어디서 왔는지 추적할 수 있게 만드는 설계입니다.

```jsx
// project1/src/App.js — 값과 함수를 각각 자식에게 전달합니다
<Viewer count={count} />
<Controller handleSetCount={handleSetCount} />
```

`count` 는 화면에 표시할 값이고, `handleSetCount` 는 자식이 부모의 상태를 바꾸고 싶을 때 호출할 함수입니다. 자식이 부모의 상태를 직접 건드리는 대신 부모가 준 함수를 호출하게 하면, 상태를 바꾸는 코드가 부모 한 곳에만 존재하게 됩니다.

### props 펼치기

객체의 모든 속성을 props 로 한꺼번에 넘길 수 있습니다.

```jsx
// shop/src/App.js
{fruit.map((item) => (
  <Products {...item} key={item.id} />
))}
```

`item` 이 `{ id, title, price, imgUrl, content }` 라면 위 코드는 다섯 개의 props 를 각각 전달한 것과 같습니다. 받는 쪽은 아래와 같이 꺼내 씁니다.

```jsx
function Products(props) {
    const { id, title, price, imgUrl, content } = props;
    // ...
}
```

`key` 를 펼치기 바깥에 따로 적은 점에 주의하십시오. `key` 는 일반 prop 이 아니라 React 가 목록의 각 항목을 식별하는 데 쓰는 특별한 속성이며, 컴포넌트 함수의 `props` 안에는 들어오지 않습니다.

### children

여는 태그와 닫는 태그 사이에 넣은 내용은 `children` 이라는 이름의 prop 으로 전달됩니다.

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h2>{title}</h2>
      <div className="card-body">{children}</div>
    </div>
  );
}

<Card title="공지사항">
  <p>여기에 내용이 들어갑니다.</p>
</Card>
```

## state

state 는 컴포넌트가 스스로 관리하는 값이며, 바뀌면 리렌더링을 일으킵니다.

```jsx
// project1/src/App.js
const [count, setCount] = useState(1000);

const handleSetCount = (value) => {
  setCount(count + value);
};
```

state 를 바꿀 때 지켜야 할 규칙은 하나입니다. **기존 값을 직접 수정하지 말고 새 값을 만들어 넣는다.** React 는 이전 값과 새 값을 `Object.is` 로 비교해서 리렌더링 여부를 결정하는데, 배열이나 객체를 직접 수정하면 참조가 그대로이므로 "바뀌지 않았다" 고 판단합니다.

```jsx
// 잘못된 방법 — 같은 배열을 수정했으므로 화면이 갱신되지 않습니다
fruit.sort((a, b) => a.price - b.price);
setFruit(fruit);

// shop/src/App.js 의 방법 — 복사본을 만들어 정렬한 뒤 넣습니다
const sortByPriceLowToHigh = () => {
  const sortedFruit = [...fruit].sort((a, b) => a.price - b.price);
  setFruit(sortedFruit);
};
```

`Array.prototype.sort` 는 원본 배열을 직접 정렬하는 함수입니다. 그래서 `[...fruit]` 로 얕은 복사본을 먼저 만든 다음 그 복사본을 정렬했습니다.

객체를 수정할 때도 같은 원칙을 적용합니다.

```jsx
// shop/src/App.js — 장바구니에 담기
setCart((prevCart) => ({
  ...prevCart,
  [key]: prevCart[key]
    ? { ...prevCart[key], quantity: prevCart[key].quantity + 1 }
    : { ...item, type, quantity: 1 },
}));
```

기존 장바구니 객체를 펼쳐 복사한 뒤, 해당 키만 새 객체로 덮어씁니다. 이미 담긴 상품이면 수량을 1 늘린 새 객체를, 처음 담는 상품이면 수량 1 짜리 새 객체를 넣습니다.

## React 19 에서 달라진 점

이 저장소가 사용하는 19.2 버전에서 알아 두어야 할 변경은 다음과 같습니다.

### ref 를 일반 prop 으로 전달할 수 있습니다

React 18 까지는 함수 컴포넌트에 `ref` 를 넘기려면 `forwardRef` 로 감싸야 했습니다. React 19 부터는 `ref` 를 다른 props 와 똑같이 받을 수 있습니다.

```jsx
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}

<MyInput ref={inputRef} />
```

### propTypes 와 defaultProps 가 함수 컴포넌트에서 제거되었습니다

`Component.propTypes` 를 지정해도 React 19 는 무시합니다. `Component.defaultProps` 도 함수 컴포넌트에서는 동작하지 않습니다. 기본값은 매개변수 기본값 문법으로 지정해야 합니다.

```jsx
// 더 이상 동작하지 않는 방식
function Button({ text }) { /* ... */ }
Button.defaultProps = { text: '클릭' };

// React 19 에서의 방식
function Button({ text = '클릭' }) { /* ... */ }
```

저장소 루트의 `README.md` 5 장에는 `UserCard.propTypes` 와 `UserCard.defaultProps` 예제가 남아 있습니다. React 19 기준으로는 동작하지 않는 코드이므로, 실습할 때는 위의 기본 매개변수 방식을 사용하십시오.

### ReactDOM.render 와 ReactDOM.hydrate 가 제거되었습니다

각각 `createRoot` 와 `hydrateRoot` 로 대체되었습니다. 이 저장소의 진입점 파일들은 모두 `createRoot` 를 사용합니다.

### Actions 와 관련 Hook 이 추가되었습니다

폼 제출처럼 "시작 → 진행 중 → 완료 또는 실패" 흐름을 가진 비동기 작업을 다루기 위한 API 가 추가되었습니다.

| API | 하는 일 |
|-----|--------|
| `useActionState` | 비동기 동작의 결과 상태와 진행 여부(`isPending`) 를 함께 관리합니다. |
| `useOptimistic` | 서버 응답이 오기 전에 예상 결과를 먼저 화면에 표시했다가, 응답이 오면 실제 값으로 맞춥니다. |
| `useFormStatus` | 상위 `<form>` 의 제출 상태를 자식 컴포넌트에서 읽습니다. |
| `use` | Promise 나 Context 를 조건문 안에서도 읽을 수 있게 합니다. |

이 저장소의 실습 코드는 아직 이 API 들을 사용하지 않습니다. `shop` 의 장바구니처럼 서버 저장이 필요한 기능을 만들 때 다음 단계로 익힐 대상입니다. 관련 내용은 [학습 로드맵과 참고 자료](Learning-Roadmap) 에 정리했습니다.

## 조건부 렌더링과 목록 렌더링

### 조건부 렌더링

```jsx
// shop/src/components/Detail.js — 이른 반환으로 방어합니다
if (!sourceArray) {
    return <div className="container mt-5">잘못된 접근입니다.</div>;
}
const item = sourceArray.find((f) => f.id === numericId);
if (!item) {
    return <div className="container mt-5">존재하지 않는 상품입니다.</div>;
}
```

조건이 여러 개일 때는 위처럼 각 조건을 먼저 처리하고 빠져나가는 방식이 중첩된 삼항 연산자보다 읽기 쉽습니다.

`&&` 연산자를 쓸 때는 왼쪽 값이 숫자 `0` 인 경우를 조심해야 합니다. `0 && <span/>` 의 결과는 `0` 이고, React 는 숫자 `0` 을 화면에 그대로 출력합니다.

```jsx
{count && <span>{count}</span>}       // count 가 0 이면 화면에 "0" 이 나타납니다
{count > 0 && <span>{count}</span>}   // 비교 연산으로 boolean 을 만들어 전달합니다
```

`shop/src/components/Detail.js` 의 `{weight && <p>{weight}</p>}` 는 `weight` 가 문자열이므로 이 문제가 없지만, 숫자 필드에 같은 패턴을 쓰면 문제가 생깁니다.

### 목록 렌더링과 key

```jsx
{veggie.map((item) => (
  <ComVeggie {...item} key={item.id} />
))}
```

`key` 는 React 가 재조정 단계에서 "이전 목록의 어느 항목이 이번 목록의 어느 항목과 같은 것인지" 판단하는 기준입니다. key 가 같으면 같은 항목으로 보고 내부 상태를 유지하며, key 가 다르면 다른 항목으로 보고 새로 만듭니다.

배열의 인덱스를 key 로 쓰면 항목을 추가하거나 삭제할 때 문제가 생깁니다. 맨 앞에 항목을 추가하면 기존 항목들의 인덱스가 전부 한 칸씩 밀리므로, React 는 모든 항목이 바뀌었다고 판단합니다. 각 항목의 입력값이나 체크 상태가 엉뚱한 항목으로 옮겨 가는 증상이 여기서 발생합니다.

이 저장소는 데이터마다 고유한 `id` 필드를 두고 그 값을 key 로 사용합니다. `project2-2/src/App.jsx` 의 `idRef` 가 그 id 를 만들어 내는 장치입니다.

## 다음에 읽을 페이지

- [React Hooks 정리](React-Hooks) — 상태와 생명 주기를 다루는 함수들을 저장소 코드로 확인합니다.
- [상태 관리 패턴의 발전 과정](State-Management) — props 전달의 한계와 그 해결책을 단계별로 설명합니다.
