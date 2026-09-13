# React Hooks 정리

Hook 은 함수 컴포넌트 안에서 상태를 보관하거나 렌더링 외부의 동작을 연결할 때 호출하는 함수입니다. 이름이 `use` 로 시작하는 것이 공통 규칙입니다.

이 페이지는 저장소에서 실제로 사용한 Hook 을 중심으로 설명하고, 사용하지 않은 Hook 은 목록으로만 정리합니다.

## Hook 호출 규칙

규칙은 두 가지입니다.

1. 컴포넌트 함수의 최상위에서만 호출합니다. 조건문, 반복문, 중첩 함수 안에서 호출하면 안 됩니다.
2. React 함수 컴포넌트나 다른 커스텀 Hook 안에서만 호출합니다.

1 번 규칙이 필요한 이유는 React 가 Hook 을 이름이 아니라 **호출 순서**로 식별하기 때문입니다. React 는 컴포넌트마다 Hook 의 상태를 배열처럼 순서대로 저장해 두고, 렌더링할 때마다 같은 순서로 꺼내 씁니다. 조건문 안에서 Hook 을 호출하면 어떤 렌더링에서는 호출되고 어떤 렌더링에서는 건너뛰게 되어 순서가 어긋나고, 두 번째 Hook 이 첫 번째 Hook 의 값을 받아 가는 상황이 발생합니다.

```jsx
// 잘못된 코드 — 조건에 따라 Hook 호출 여부가 달라집니다
function Component({ isReady }) {
  if (isReady) {
    const [value, setValue] = useState(0);
  }
}

// 올바른 코드 — Hook 은 항상 호출하고, 조건은 그 뒤에서 판단합니다
function Component({ isReady }) {
  const [value, setValue] = useState(0);
  if (isReady) {
    // value 사용
  }
}
```

이 규칙은 `eslint-plugin-react-hooks` 가 자동으로 검사합니다. 설정은 [ESLint 플랫 설정](ESLint-Flat-Config) 을 참고하십시오.

## useState — 상태 보관

```jsx
const [상태값, 상태변경함수] = useState(초기값);
```

`useState` 는 배열 두 칸을 반환합니다. 첫 칸은 현재 상태값이고, 둘째 칸은 그 값을 바꾸는 함수입니다. 상태변경함수를 호출하면 React 가 그 컴포넌트를 리렌더링 대기열에 넣습니다.

```jsx
// project1-1/src/App.js
const [count, setCount] = useState(0);
const [text, setText] = useState("");

const handleSetCount = (value) => {
  setCount(count + value);
};

const handleChangeText = (e) => {
  setText(e.target.value);
};
```

### 함수형 갱신

상태변경함수에 값 대신 함수를 넘기면, React 가 그 함수에 직전 상태를 인자로 넘겨 줍니다.

```jsx
setCount(count + 1);          // 렌더링 시점의 count 값을 사용합니다
setCount(prev => prev + 1);   // React 가 보관한 최신 상태를 사용합니다
```

두 방식이 갈리는 상황은 한 번의 이벤트 처리에서 상태변경함수를 여러 번 호출할 때입니다. React 는 이벤트 하나를 처리하는 동안 발생한 상태 변경들을 모아 두었다가 한 번에 반영하는데, 이 동작을 배치(batching) 라고 부릅니다. 배치가 끝나기 전까지 `count` 변수는 그 렌더링 당시의 값 그대로이므로, `setCount(count + 1)` 을 세 번 호출해도 결과는 1 만 증가합니다.

```jsx
// 결과는 +1 입니다
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);

// 결과는 +3 입니다
setCount(prev => prev + 1);
setCount(prev => prev + 1);
setCount(prev => prev + 1);
```

`shop/src/App.js` 의 장바구니 갱신이 함수형 갱신을 쓰는 이유도 같습니다. 직전 장바구니 객체를 확실하게 받아서 그 위에 수량을 더해야 하기 때문입니다.

```jsx
setCart((prevCart) => ({
  ...prevCart,
  [key]: prevCart[key]
    ? { ...prevCart[key], quantity: prevCart[key].quantity + 1 }
    : { ...item, type, quantity: 1 },
}));
```

### 지연 초기화

`useState` 의 인자로 함수를 넘기면, 그 함수는 최초 렌더링에서 한 번만 실행됩니다. 초기값을 구하는 데 비용이 드는 경우에 사용합니다.

```jsx
// shop/src/App.js — 로컬 스토리지에서 장바구니를 복원합니다
const [cart, setCart] = useState(() => {
  try {
    const saved = localStorage.getItem("cart");
    return saved ? JSON.parse(saved) : {};
  } catch (e) {
    console.error("로컬스토리지 cart 파싱 오류:", e);
    return {};
  }
});
```

`useState(localStorage.getItem("cart"))` 라고 썼다면, 리렌더링이 일어날 때마다 `localStorage.getItem` 이 실행됩니다. 반환값은 첫 번째 것만 쓰이므로 결과는 같지만 불필요한 작업이 반복됩니다. 함수를 넘기면 React 가 최초 1 회만 실행합니다.

`JSON.parse` 는 저장된 문자열이 올바른 JSON 이 아니면 예외를 던지므로 `try...catch` 로 감쌌습니다. 사용자가 브라우저 저장소를 직접 수정했거나 이전 버전이 다른 형식으로 저장해 둔 경우를 대비한 처리입니다.

## useEffect — 렌더링 이후의 동작 연결

`useEffect` 는 렌더링이 화면에 반영된 뒤 실행할 코드를 등록합니다. 데이터 요청, 이벤트 리스너 등록, 타이머 설정, 외부 저장소 기록처럼 화면을 그리는 일 자체가 아닌 작업을 여기에 둡니다.

```jsx
useEffect(() => {
  // 실행할 코드
  return () => {
    // 정리 코드 (선택)
  };
}, [의존성배열]);
```

### 의존성 배열이 실행 시점을 결정합니다

| 의존성 배열 | 실행 시점 |
|------------|----------|
| `[]` | 컴포넌트가 처음 화면에 나타날 때 1 회 |
| `[a, b]` | 최초 1 회, 그리고 `a` 나 `b` 의 값이 바뀔 때마다 |
| 생략 | 매 렌더링마다 |

```jsx
// project1-1/src/App.js — 세 가지 형태가 모두 나타납니다
const didMountRef = useRef(false);

// 의존성 배열 없음: 매 렌더링마다 실행됩니다
useEffect(() => {
  if (!didMountRef.current) {
    didMountRef.current = true;
    return;
  } else {
    console.log("컴포넌트 업데이트!");
  }
});

// count 나 text 가 바뀔 때 실행됩니다
useEffect(() => {
  console.log("count update : " + count);
}, [count, text]);
```

첫 번째 `useEffect` 는 "최초 렌더링이 아니라 갱신일 때만" 실행하려는 코드입니다. `useEffect` 자체에는 그런 조건이 없으므로, `useRef` 에 깃발을 하나 두고 최초 실행 때는 깃발만 세우고 빠져나가는 방식으로 구현했습니다.

```jsx
// shop/src/App.js — cart 가 바뀔 때마다 로컬 스토리지에 기록합니다
useEffect(() => {
  try {
    localStorage.setItem("cart", JSON.stringify(cart));
  } catch (e) {
    console.error("로컬스토리지 cart 저장 오류:", e);
  }
}, [cart]);
```

상태를 바꾸는 코드가 여러 곳에 흩어져 있어도, 저장 처리는 이 `useEffect` 한 곳에만 두면 됩니다. 장바구니에 담기, 수량 변경, 삭제 중 무엇이 일어나든 `cart` 가 바뀌면 저장이 따라오기 때문입니다.

### 정리 함수

`useEffect` 가 반환한 함수를 정리 함수라고 부릅니다. React 는 다음 두 시점에 이 함수를 호출합니다.

1. 컴포넌트가 화면에서 사라질 때
2. 의존성이 바뀌어 effect 를 다시 실행하기 직전

```jsx
// shop/src/components/Detail.js — 탭을 바꿀 때마다 페이드 효과를 초기화합니다
useEffect(() => {
    const timer = setTimeout(() => setFade("end"), 500);
    return () => {
      clearTimeout(timer);
      setFade("");
    };
}, [tap]);
```

정리 함수가 없으면 탭을 빠르게 여러 번 바꿀 때 타이머가 여러 개 쌓이고, 이미 사라진 컴포넌트의 상태를 바꾸려는 호출이 남습니다. `clearTimeout` 으로 예약된 타이머를 취소하는 것이 그 대비입니다.

정리 함수가 필요한 대표적인 경우는 아래와 같습니다.

| 등록한 것 | 정리 함수에서 할 일 |
|-----------|-------------------|
| `setTimeout`, `setInterval` | `clearTimeout`, `clearInterval` |
| `addEventListener` | `removeEventListener` |
| 진행 중인 HTTP 요청 | `AbortController.abort()` |
| 구독(subscribe) | 구독 해제 |

### 데이터 요청에서의 주의점

```jsx
// 무한 루프가 발생하는 코드
useEffect(() => {
  setData([...data, newItem]);   // data 가 바뀌면
}, [data]);                       // 이 effect 가 다시 실행되고, 다시 data 를 바꿉니다
```

effect 안에서 의존성 배열에 있는 상태를 바꾸면 실행이 끝없이 반복됩니다. 이 경우 함수형 갱신을 써서 의존성에서 해당 상태를 빼거나, 의존성 배열을 다시 설계해야 합니다.

## useRef — 리렌더링과 무관한 값 보관

`useRef` 는 `{ current: 초기값 }` 형태의 객체를 하나 만들어 두고, 리렌더링이 일어나도 같은 객체를 계속 돌려줍니다. `current` 를 바꿔도 리렌더링은 일어나지 않습니다.

용도는 크게 두 가지입니다.

### 용도 1: DOM 요소에 직접 접근

```jsx
// chapter5/src/component/Body2.js
const textRef = useRef();

const handleOnClick = () => {
  if (text.length < 5) {
    textRef.current.focus();     // 입력란에 커서를 놓습니다
  } else {
    alert(text);
    textRef.current.value = "";
  }
};

return <input ref={textRef} type="text" value={text} onChange={handleOnChange} />;
```

JSX 요소에 `ref` 속성으로 ref 객체를 넘기면, React 가 해당 DOM 노드를 `ref.current` 에 넣어 줍니다. 포커스 이동, 스크롤 위치 조작, 미디어 재생 제어처럼 React 의 선언적 방식으로 표현할 수 없는 동작에 사용합니다.

`project2-2/src/component/TodoEditor.jsx` 도 같은 방식으로 빈 입력을 막습니다.

```jsx
const onSubmit = () => {
    if (!content) {
        inputRef.current.focus();
        return;
    }
    onCreate(content);
    setContent("");
}
```

### 용도 2: 리렌더링 없이 값 유지

```jsx
// project2-2/src/App.jsx — 새 항목의 id 를 만들어 냅니다
const idRef = useRef(3);

const onCreate = (content) => {
  dispatch({
    type: "CREATE",
    newItem: {
      id: idRef.current,
      content: content,
      isDone: false,
      createDate: new Date().getTime()
    }
  })
  idRef.current += 1;
};
```

id 는 화면에 표시되지 않고 목록의 `key` 와 항목 식별에만 쓰입니다. 화면에 나타나지 않는 값을 `useState` 로 관리하면 값이 바뀔 때마다 불필요한 리렌더링이 일어나므로, `useRef` 가 적합합니다.

초기값이 `3` 인 이유는 초기 데이터 `mockTodo` 의 id 가 0, 1, 2 를 이미 사용했기 때문입니다.

### useRef 와 useState 비교

| 항목 | `useRef` | `useState` |
|------|----------|------------|
| 값 변경 시 리렌더링 | 일어나지 않습니다 | 일어납니다 |
| 접근 방법 | `ref.current` | 변수 직접 사용 |
| 값 변경 방법 | `ref.current = 값` (직접 대입) | `setValue(값)` |
| 적합한 용도 | DOM 참조, 화면과 무관한 값 | 화면에 반영해야 하는 값 |

## useReducer — 상태 변경 규칙을 한곳에 모으기

`useReducer` 는 상태와, 상태를 바꾸는 규칙을 분리합니다.

```jsx
const [상태, dispatch] = useReducer(reducer, 초기상태);
```

`reducer` 는 `(현재상태, action) => 새상태` 형태의 순수 함수입니다. 컴포넌트는 상태를 직접 계산하지 않고, "무엇을 하고 싶은지" 를 담은 `action` 객체를 `dispatch` 로 보냅니다.

```jsx
// project2-1/src/component/TestComp.jsx — 가장 단순한 형태
function reducer(state, action) {
    switch (action.type) {
        case "INCREASE":
            return state + action.data;
        case "DECREASE":
            return state - action.data;
        default:
            return state;
    }
}

const TestComp = () => {
    const [count, dispatch] = useReducer(reducer, 0);

    const ins = () => dispatch({ type: "INCREASE", data: 1 });
    const des = () => dispatch({ type: "DECREASE", data: 1 });

    return (
        <div>
            <div><bold>{count}</bold></div>
            <button onClick={ins}>+</button>
            <button onClick={des}>-</button>
        </div>
    );
};
```

배열 상태를 다루는 실제 예는 `project2-2/src/App.jsx` 에 있습니다.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case "CREATE":
      return [action.newItem, ...state];
    case "UPDATE":
      return state.map((it) => it.id === action.id ? { ...it, isDone: !it.isDone } : it);
    case "DELETE":
      return state.filter(it => it.id !== action.id);
    default:
      return state;
  }
}
```

세 갈래 모두 새 배열을 반환합니다. `[action.newItem, ...state]` 는 앞에 하나를 붙인 새 배열이고, `map` 과 `filter` 는 원래 새 배열을 만들어 반환하는 메서드입니다. 원본을 수정하지 않으므로 상태 불변성 규칙을 지킵니다.

`default` 갈래가 필요한 이유는 알 수 없는 `action.type` 이 들어왔을 때 `undefined` 를 반환해 상태를 날려 버리는 사고를 막기 위해서입니다.

### useState 와 useReducer 선택 기준

| 상황 | 권장 |
|------|------|
| 값 하나를 켜고 끄거나 숫자를 세는 정도 | `useState` |
| 서로 무관한 상태가 여럿 | `useState` 여러 개 |
| 한 덩어리의 데이터에 여러 종류의 변경이 가해짐 | `useReducer` |
| 변경 로직이 길어서 컴포넌트 밖으로 빼고 싶음 | `useReducer` |
| 상태 변경 규칙만 따로 테스트하고 싶음 | `useReducer` |

마지막 항목이 `useReducer` 의 실질적인 장점입니다. `reducer` 는 React 와 무관한 순수 함수이므로, 컴포넌트를 렌더링하지 않고도 `reducer(초기상태, { type: "CREATE", ... })` 를 직접 호출해 결과를 확인할 수 있습니다.

## useContext — 멀리 떨어진 컴포넌트에 값 전달

`useContext` 는 [상태 관리 패턴의 발전 과정](State-Management) 에서 Context API 와 함께 자세히 다룹니다. 여기서는 사용 형태만 정리합니다.

```jsx
// project2-2/src/App.jsx — Context 를 만들고 값을 제공합니다
export const TodoContext = React.createContext();

<TodoContext.Provider value={{ todo, onCreate, OnUpdate, onDelete }}>
  <TodoEditor />
  <TodoList />
</TodoContext.Provider>
```

```jsx
// project2-2/src/component/TodoItem.jsx — 값을 꺼내 씁니다
const { OnUpdate, onDelete } = useContext(TodoContext);
```

## useMemo 와 useCallback — 다시 계산하지 않게 하기

두 Hook 모두 "의존성이 바뀌지 않았으면 이전 결과를 그대로 쓴다" 는 동작을 합니다. `useMemo` 는 계산 결과를, `useCallback` 은 함수 자체를 보관합니다.

```jsx
// 계산 결과를 보관합니다
const filtered = useMemo(() => {
  return products.filter(p => p.name.includes(keyword));
}, [products, keyword]);

// 함수를 보관합니다
const handleClick = useCallback(() => {
  setCount(prev => prev + 1);
}, []);
```

`useCallback` 이 필요한 이유는 자바스크립트에서 함수도 객체이기 때문입니다. 컴포넌트가 리렌더링될 때마다 함수 선언문이 다시 실행되어 새 함수 객체가 만들어지고, 그 함수를 props 로 받은 자식은 "props 가 바뀌었다" 고 판단합니다. `React.memo` 로 감싼 자식이 리렌더링을 건너뛰게 하려면 함수 참조가 유지되어야 합니다.

이 저장소는 아직 두 Hook 을 사용하지 않습니다. 목록 규모가 작아 최적화가 필요하지 않기 때문입니다. 적용 판단 기준은 [성능 최적화와 web-vitals](Performance-and-Web-Vitals) 에 정리했습니다.

## 저장소에서 아직 쓰지 않은 Hook

| Hook | 용도 |
|------|------|
| `useLayoutEffect` | 화면에 그려지기 직전에 동기적으로 실행합니다. DOM 크기를 재서 위치를 보정할 때 사용합니다. |
| `useId` | 서버 렌더링과 클라이언트에서 일치하는 고유 id 를 만듭니다. `label` 과 `input` 을 연결할 때 사용합니다. |
| `useTransition` | 급하지 않은 상태 변경을 표시해서, 입력 반응이 밀리지 않게 합니다. |
| `useDeferredValue` | 값의 반영을 뒤로 미뤄 무거운 목록 갱신이 입력을 막지 않게 합니다. |
| `useSyncExternalStore` | React 외부 저장소의 값을 안전하게 구독합니다. |
| `useActionState`, `useOptimistic`, `useFormStatus` | React 19 에서 추가된 폼과 비동기 동작용 Hook 입니다. |

## 커스텀 Hook

반복되는 Hook 조합을 함수로 묶으면 커스텀 Hook 이 됩니다. 이름을 `use` 로 시작해야 ESLint 가 Hook 규칙을 적용하고, React 도 Hook 으로 인식합니다.

이 저장소에는 아직 커스텀 Hook 이 없지만, 아래 두 패턴은 여러 프로젝트에 반복해서 나타나므로 추출 대상입니다.

```js
// 입력 상태와 변경 핸들러를 묶습니다
// chapter5/Body2, project2-2/TodoEditor 등에 같은 구조가 반복됩니다
import { useState } from 'react';

export function useInput(initialValue = '') {
  const [value, setValue] = useState(initialValue);
  const onChange = (e) => setValue(e.target.value);
  const reset = () => setValue(initialValue);
  return { value, onChange, reset };
}
```

```js
// 상태를 로컬 스토리지와 동기화합니다
// shop/src/App.js 의 cart 처리와 같은 구조입니다
import { useState, useEffect } from 'react';

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = window.localStorage.getItem(key);
      return saved ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch (e) {
      console.error(e);
    }
  }, [key, value]);

  return [value, setValue];
}
```

## 다음에 읽을 페이지

- [상태 관리 패턴의 발전 과정](State-Management) — 이 Hook 들을 언제 어떻게 조합하는지 설명합니다.
- [자주 겪는 문제와 해결](Troubleshooting) — Hook 을 잘못 썼을 때 나타나는 증상을 정리했습니다.
