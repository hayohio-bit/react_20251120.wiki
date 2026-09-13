# 상태 관리 패턴의 발전 과정

이 저장소는 같은 할 일 목록 애플리케이션을 세 번 다시 만들면서 상태 관리 방식을 단계적으로 바꾸었습니다. `project2`, `project2-1`, `project2-2` 가 그 세 단계입니다. 이 페이지는 각 단계에서 무엇이 문제였고 다음 단계가 그것을 어떻게 해결했는지 설명합니다.

## 1 단계: 컴포넌트 안의 상태 (`chapter5`)

가장 단순한 형태는 상태를 쓰는 컴포넌트가 그 상태를 직접 가지는 것입니다.

```jsx
// chapter5/src/component/Body2.js
const Body2 = () => {
  const [text, setText] = useState("");
  const textRef = useRef();

  const handleOnChange = (e) => setText(e.target.value);

  return <input ref={textRef} value={text} onChange={handleOnChange} />;
};
```

상태를 쓰는 곳과 바꾸는 곳이 한 함수 안에 있으므로 추적이 쉽습니다. 상태가 그 컴포넌트 바깥에서 필요해지기 전까지는 이 방식이 가장 좋습니다.

## 2 단계: 상태 끌어올리기 (`project1`, `project1-1`)

형제 컴포넌트 두 개가 같은 값을 공유해야 하는 상황이 생기면, 그 값을 공통 부모로 옮깁니다. 이 이동을 상태 끌어올리기(lifting state up) 라고 부릅니다.

```jsx
// project1/src/App.js
function App() {
  const [count, setCount] = useState(1000);

  const handleSetCount = (value) => {
    setCount(count + value);
  };

  return (
    <div className="App">
      <Viewer count={count} />
      <Controller handleSetCount={handleSetCount} />
    </div>
  );
}
```

`Viewer` 는 값을 표시하고 `Controller` 는 값을 바꿉니다. 두 컴포넌트는 형제 관계이므로 서로 직접 값을 주고받을 수 없습니다. 그래서 상태를 공통 부모인 `App` 에 두고, 값은 `Viewer` 에게 props 로, 값을 바꾸는 함수는 `Controller` 에게 props 로 내려보냅니다.

데이터는 아래로 흐르고, 변경 요청은 함수 호출을 통해 위로 올라갑니다. 이 구조를 지키면 "이 값을 누가 바꾸는가" 라는 질문의 답이 항상 상태를 선언한 컴포넌트 하나로 고정됩니다.

## 3 단계: props 를 여러 단계 거쳐 내려보내기 (`project2`)

`project2` 는 할 일 목록을 만들면서 상태 끌어올리기를 그대로 확장했습니다.

```jsx
// project2/src/App.jsx
function App() {
  const [todo, setTodo] = useState(mockTodo);
  const idRef = useRef(3);

  const onCreate = (content) => { /* ... */ };
  const onUpdate = (targetId) => { /* ... */ };
  const onDelete = (targetId) => { /* ... */ };

  return (
    <div className="App">
      <Header />
      <TodoEditor onCreate={onCreate} />
      <TodoList todo={todo} onUpdate={onUpdate} onDelete={onDelete} />
    </div>
  );
}
```

여기서 문제가 드러납니다. 실제로 `onUpdate` 와 `onDelete` 를 호출하는 곳은 `TodoList` 가 아니라 그 자식인 `TodoItem` 입니다. `TodoList` 는 두 함수를 쓰지 않으면서도 받아서 자식에게 그대로 넘겨야 합니다.

```
App ──(todo, onUpdate, onDelete)──> TodoList ──(같은 값 그대로)──> TodoItem (여기서 사용)
```

중간 컴포넌트가 자신과 무관한 props 를 전달만 하기 위해 받는 이 상황을 props 내려꽂기(prop drilling) 라고 부릅니다. 단계가 두세 개일 때는 견딜 만하지만, 단계가 늘어나면 다음 문제가 생깁니다.

- `TodoItem` 에 새 기능을 추가하면서 props 가 하나 늘 때마다, 중간의 모든 컴포넌트를 고쳐야 합니다.
- 중간 컴포넌트의 시그니처만 보아서는 그 props 가 실제로 어디서 쓰이는지 알 수 없습니다.

## 4 단계: 변경 로직을 reducer 로 분리 (`project2-1`)

`project2-1` 은 전달 경로 문제를 건드리기 전에, 상태를 바꾸는 코드부터 정리했습니다.

```jsx
// project2-1/src/App.jsx
const [todo, dispatch] = useReducer(reducer, mockTodo)
```

`useState` 를 쓸 때는 `onCreate`, `onUpdate`, `onDelete` 가 각각 `setTodo` 를 호출하면서 새 배열을 만드는 코드를 직접 들고 있었습니다. `useReducer` 로 바꾸면 배열을 만드는 코드는 전부 `reducer` 함수 한 곳에 모이고, 컴포넌트 쪽에는 "무엇을 하고 싶은지" 만 남습니다.

```jsx
const onCreate = (content) => {
  dispatch({
    type: "CREATE",
    newItem: { id: idRef.current, content, isDone: false, createDate: new Date().getTime() }
  })
  idRef.current += 1;
};
```

`reducer` 는 React 에 의존하지 않는 순수 함수이므로, 컴포넌트를 렌더링하지 않고도 입력과 출력을 직접 확인할 수 있습니다.

## 5 단계: Context 로 전달 경로 없애기 (`project2-2`)

`project2-2` 는 `useReducer` 를 유지하면서 전달 경로 문제를 Context API 로 해결했습니다.

Context 는 값을 컴포넌트 트리의 어느 지점에 두고, 그 아래의 모든 자손이 중간 단계를 거치지 않고 직접 읽을 수 있게 하는 장치입니다. 사용에는 세 단계가 필요합니다.

### 1) Context 객체를 만듭니다

```jsx
// project2-2/src/App.jsx
export const TodoContext = React.createContext();
```

### 2) Provider 로 감싸고 값을 넣습니다

```jsx
<TodoContext.Provider value={{ todo, onCreate, OnUpdate, onDelete }}>
  <TodoEditor />
  <TodoList />
</TodoContext.Provider>
```

`TodoEditor` 와 `TodoList` 는 이제 props 를 하나도 받지 않습니다.

### 3) 필요한 곳에서 꺼내 씁니다

```jsx
// project2-2/src/component/TodoEditor.jsx — 자신에게 필요한 것만 꺼냅니다
const { onCreate } = useContext(TodoContext);

// project2-2/src/component/TodoList.jsx
const { todo } = useContext(TodoContext);

// project2-2/src/component/TodoItem.jsx — 중간 단계를 건너뛰고 직접 읽습니다
const { OnUpdate, onDelete } = useContext(TodoContext);
```

`TodoList` 는 `todo` 만 받고, `OnUpdate` 와 `onDelete` 는 그것을 실제로 쓰는 `TodoItem` 이 직접 가져갑니다. 중간 전달이 사라졌습니다.

## 6 단계: Context 를 두 개로 나누기 (`project3`)

`project3` 은 Context 를 상태용과 변경 함수용으로 분리했습니다.

```jsx
// project3/src/App.js
export const DiaryStateContext = React.createContext();
export const DiaryDispatchContext = React.createContext();

return (
  <DiaryStateContext.Provider value={data}>
    <DiaryDispatchContext.Provider value={{ onCreate, onUpdate, onDelete }}>
      <div className="App">
        <Routes>{/* ... */}</Routes>
      </div>
    </DiaryDispatchContext.Provider>
  </DiaryStateContext.Provider>
);
```

나누는 이유는 리렌더링 범위 때문입니다. Context 의 `value` 가 바뀌면, 그 Context 를 읽는 모든 컴포넌트가 리렌더링됩니다. 데이터와 함수를 한 객체에 담으면 데이터가 바뀔 때마다 객체 참조가 새로 만들어지므로, 함수만 쓰는 컴포넌트까지 함께 리렌더링됩니다.

`project3` 처럼 나누면 `data` 가 바뀌어도 `DiaryDispatchContext` 의 값은 그대로이므로, 작성 화면처럼 함수만 쓰는 컴포넌트는 영향을 받지 않습니다.

```jsx
// project3/src/page/Home.js — 데이터만 읽습니다
const data = useContext(DiaryStateContext);

// project3/src/component/Editor.js — 함수만 씁니다
```

## 7 단계: 페이지 사이의 상태 공유 (`shop`)

`shop` 은 라우팅이 있는 애플리케이션이라 페이지가 바뀌어도 유지되어야 하는 상태가 생깁니다. 장바구니가 그런 상태입니다.

`shop` 은 Context 를 쓰지 않고, 상태를 `App` 에 두고 `Route` 의 `element` 에 직접 넘기는 방식을 택했습니다.

```jsx
// shop/src/App.js
<Route path="/cart" element={
    <Cart
      cart={cart}
      onRemoveItem={(id, title, type) => { /* ... */ }}
      onUpdateQuantity={(id, title, type, quantity) => { /* ... */ }}
    />
  }
/>
```

라우팅되는 컴포넌트는 `App` 의 직계 자식이므로 전달 단계가 한 단계뿐이고, prop drilling 문제가 없습니다. 컴포넌트 수가 더 늘어나면 `project3` 처럼 Context 로 옮기는 것이 다음 단계입니다.

### 장바구니 자료 구조

`shop` 의 장바구니는 배열이 아니라 객체입니다.

```jsx
const key = `${type}-${item.id}-${item.title}`;
setCart((prevCart) => ({
  ...prevCart,
  [key]: prevCart[key]
    ? { ...prevCart[key], quantity: prevCart[key].quantity + 1 }
    : { ...item, type, quantity: 1 },
}));
```

키를 `과일-3-사과` 같은 문자열로 만들어 쓰는 이유는 두 가지입니다.

1. 과일과 채소의 id 가 각각 1 부터 시작하므로, id 만으로는 서로 구분되지 않습니다. `type` 을 키에 포함시켜 충돌을 막습니다.
2. 같은 상품을 다시 담을 때 배열에서 찾는 과정(`find` 로 순회) 없이 `prevCart[key]` 로 바로 접근할 수 있습니다.

삭제는 객체 복사본에서 키를 지우는 방식으로 처리합니다.

```jsx
setCart((prevCart) => {
  const newCart = { ...prevCart };
  delete newCart[key];
  return newCart;
});
```

`delete prevCart[key]` 로 원본을 직접 지우면 참조가 그대로여서 리렌더링이 일어나지 않습니다. 복사본을 만든 뒤 지워서 새 객체를 반환해야 합니다.

## 지속 저장: localStorage 연동

페이지를 새로 고쳐도 장바구니가 유지되도록, `shop` 은 상태를 브라우저의 로컬 스토리지와 동기화합니다.

```jsx
// 읽기: 최초 렌더링에서 1 회
const [cart, setCart] = useState(() => {
  try {
    const saved = localStorage.getItem("cart");
    return saved ? JSON.parse(saved) : {};
  } catch (e) {
    console.error("로컬스토리지 cart 파싱 오류:", e);
    return {};
  }
});

// 쓰기: cart 가 바뀔 때마다
useEffect(() => {
  try {
    localStorage.setItem("cart", JSON.stringify(cart));
  } catch (e) {
    console.error("로컬스토리지 cart 저장 오류:", e);
  }
}, [cart]);
```

로컬 스토리지는 문자열만 저장할 수 있으므로 `JSON.stringify` 로 직렬화하고, 읽을 때 `JSON.parse` 로 되돌립니다. 저장 용량 한도(브라우저마다 다르며 대략 5MB) 를 넘기면 `setItem` 이 예외를 던지므로 `try...catch` 가 필요합니다.

## 단계별 요약

| 단계 | 프로젝트 | 방식 | 해결한 문제 | 남은 문제 |
|------|---------|------|------------|-----------|
| 1 | chapter5 | 컴포넌트 내부 `useState` | — | 형제와 값을 공유할 수 없습니다 |
| 2 | project1 | 상태 끌어올리기 | 형제 간 공유 | 전달 단계가 깊어집니다 |
| 3 | project2 | props 다단계 전달 | 목록 기능 구현 | prop drilling |
| 4 | project2-1 | `useReducer` | 변경 로직 집중 | prop drilling 은 그대로 |
| 5 | project2-2 | `useReducer` + Context | prop drilling | Context 가 하나라 리렌더링 범위가 넓습니다 |
| 6 | project3 | Context 를 상태용·함수용으로 분리 | 불필요한 리렌더링 | 규모가 커지면 Provider 중첩이 깊어집니다 |
| 7 | shop | `App` 상태 + Route element 전달 + localStorage | 페이지 간 유지, 새로 고침 후 복원 | 컴포넌트가 늘면 Context 전환이 필요합니다 |

## 다음 단계에서 고려할 것

애플리케이션이 더 커지면 아래 도구를 검토하게 됩니다. 이 저장소에는 아직 도입하지 않았습니다.

| 도구 | 적합한 상황 |
|------|------------|
| Zustand | Context 의 Provider 중첩 없이 전역 상태를 쓰고 싶을 때. 학습 비용이 낮습니다. |
| Redux Toolkit | 상태 변경 이력 추적과 미들웨어가 필요한 대규모 애플리케이션 |
| TanStack Query | 상태가 대부분 서버 데이터의 사본일 때. 캐시, 재요청, 로딩 상태를 자동으로 관리합니다. |

특히 `shop` 처럼 서버에서 상품 목록을 받아 오는 애플리케이션은 `useState` + `useEffect` 조합보다 TanStack Query 가 적합해지는 지점이 옵니다. 판단 기준은 [학습 로드맵과 참고 자료](Learning-Roadmap) 에 정리했습니다.
