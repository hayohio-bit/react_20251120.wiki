# 프로젝트별 학습 노트

저장소의 아홉 개 프로젝트를 커밋 순서대로 정리합니다. 각 항목은 그 단계에서 처음 등장한 개념과, 코드에서 눈여겨볼 지점을 담았습니다.

## chapter4 — 첫 React 프로젝트

**빌드 도구**: Create React App | **커밋**: `first`, `2025-11-28`

CRA 가 생성한 기본 구조를 그대로 두고 `App.js` 만 고친 단계입니다.

```jsx
// chapter4/src/App.js 전체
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

여기서 확인할 것은 세 가지입니다.

1. 컴포넌트는 JSX 를 반환하는 함수입니다.
2. `export default` 로 내보내야 다른 파일에서 가져올 수 있습니다.
3. `import './App.css'` 로 CSS 를 가져오면 빌드 도구가 번들에 포함시킵니다.

`src/` 에는 `reportWebVitals.js`, `setupTests.js`, `App.test.js`, `logo.svg` 가 함께 생성되어 있습니다. CRA 의 기본 파일이며, 이 단계에서는 사용하지 않습니다.

## chapter5 — 컴포넌트 분리와 상태 불변성

**빌드 도구**: Create React App | **커밋**: `2025-11-28 할일관리 앱 만들기 실습 종료`

화면을 `Header`, `Body2`, `Footer` 로 나누고 `useState` 와 `useRef` 를 처음 사용했습니다.

### 상태 불변성을 직접 확인하는 코드

`chapter5/src/App.js` 에는 같은 일을 하는 두 함수가 있는데, 한쪽만 동작합니다.

```jsx
// 화면이 갱신되지 않습니다
const addFront = () => {
  MyData.front.push('ReactJS');
  setMyData(MyData);
};

// 화면이 갱신됩니다
const addBack = () => {
  const newBack = [...MyData.back, 'NodeJS'];
  const newMyData = { ...MyData, back: newBack };
  setMyData(newMyData);
};
```

`addFront` 는 배열에 값을 넣고 같은 객체를 다시 넣습니다. `MyData` 라는 변수가 가리키는 객체의 주소는 바뀌지 않았으므로, React 는 `Object.is(이전값, 새값)` 비교에서 "같다" 는 결과를 얻고 리렌더링을 건너뜁니다. `console.log` 에는 값이 추가된 것으로 찍히지만 화면은 그대로입니다.

`addBack` 은 새 배열과 새 객체를 만들어 넣으므로 주소가 달라지고, 리렌더링이 일어납니다.

이 두 함수를 나란히 두고 버튼을 눌러 보면 불변성 규칙을 눈으로 확인할 수 있습니다.

### JSX 가 boolean 을 렌더링하지 않는다는 사실

```jsx
// chapter5/src/component/Body.js
<h3>{boolA || boolB}</h3>              {/* 아무것도 나타나지 않습니다 */}
<h2>{String(boolA || boolB)}</h2>      {/* "true" 가 나타납니다 */}
```

React 는 `true`, `false`, `null`, `undefined` 를 화면에 아무것도 그리지 않는 값으로 처리합니다. `{조건 && <컴포넌트 />}` 패턴이 동작하는 이유가 여기에 있습니다. 조건이 거짓이면 `false` 가 반환되고, React 는 그것을 그리지 않습니다.

다만 숫자 `0` 은 예외입니다. 이 동작이 만드는 문제는 [React 19 핵심 개념](React-19-Core) 의 "조건부 렌더링" 에 정리했습니다.

### useRef 로 DOM 제어

```jsx
// chapter5/src/component/Body2.js
const textRef = useRef();

const handleOnClick = () => {
  if (text.length < 5) {
    textRef.current.focus();
  } else {
    alert(text);
    textRef.current.value = "";
  }
};
```

입력이 5 글자 미만이면 입력란으로 커서를 되돌립니다. 포커스 이동은 React 의 선언적 방식으로 표현할 수 없으므로 DOM 을 직접 다룹니다.

마지막 줄의 `textRef.current.value = ""` 는 DOM 의 값을 직접 지우지만 `text` 상태는 그대로 남습니다. 두 값이 어긋나는 상태가 되며, 다음 리렌더링에서 `value={text}` 가 적용되면서 지워진 값이 되살아납니다. `setText("")` 를 함께 호출해야 합니다.

## project1 — 상태 끌어올리기

**빌드 도구**: Create React App | **커밋**: `2025-11-28 project2-1 시작` 이전

카운터를 만들면서 형제 컴포넌트 사이의 데이터 공유를 익힙니다.

```jsx
// project1/src/App.js
const [count, setCount] = useState(1000);
const handleSetCount = (value) => setCount(count + value);

<Viewer count={count} />
<Controller handleSetCount={handleSetCount} />
```

`Viewer` 는 값만 받아 표시하고, `Controller` 는 함수만 받아 호출합니다. 두 컴포넌트는 서로를 모릅니다. 상태와 그것을 바꾸는 로직은 부모에만 있습니다.

`Controller` 에는 이벤트 핸들러를 작성하는 두 가지 방식이 함께 나타납니다.

```jsx
// 방식 1: 이름 붙인 함수를 선언하고 참조를 넘깁니다
const handleClick = () => handleSetCount(-1);
<button onClick={handleClick}>-1</button>

// 방식 2: 인라인 화살표 함수로 감쌉니다
<button onClick={() => handleSetCount(+100)}>+100</button>
```

두 방식 모두 올바릅니다. 인수를 넘겨야 할 때 화살표 함수로 감싸는 이유는, `onClick={handleSetCount(+100)}` 이라고 쓰면 렌더링 시점에 함수가 즉시 실행되고 그 반환값(`undefined`) 이 핸들러로 등록되기 때문입니다.

### 주의: 잘못된 태그 이름

`project1/src/App.js` 에 `<session>` 이라는 태그가 있습니다.

```jsx
<session>
  <Controller handleSetCount={handleSetCount}/>
</session>
```

HTML 에 `session` 이라는 요소는 없습니다. 의도한 것은 `<section>` 입니다. 소문자로 시작하므로 React 는 이것을 사용자 정의 HTML 요소로 보고 그대로 DOM 에 만들며, 브라우저는 알 수 없는 요소를 인라인 요소로 취급합니다. 오류는 나지 않지만 의미와 기본 스타일이 달라집니다. `project1-1` 에서는 `<section>` 으로 고쳐져 있습니다.

## project1-1 — useEffect 와 최초 렌더링 구분

**빌드 도구**: Create React App | **커밋**: `2025-11-28`

`project1` 에 `useEffect` 와 텍스트 입력을 추가한 버전입니다.

```jsx
// project1-1/src/App.js
const didMountRef = useRef(false);

useEffect(() => {
  if (!didMountRef.current) {
    didMountRef.current = true;
    return;
  } else {
    console.log("컴포넌트 업데이트!");
  }
});

useEffect(() => {
  console.log("count update : " + count);
}, [count, text]);
```

첫 번째 `useEffect` 는 의존성 배열이 없으므로 매 렌더링마다 실행됩니다. "최초 렌더링이 아니라 갱신일 때만" 이라는 조건을 표현하기 위해 `useRef` 에 깃발을 두었습니다.

`useRef` 를 쓰는 이유는 이 값이 화면에 나타나지 않기 때문입니다. `useState` 로 관리하면 `didMount` 를 `true` 로 바꾸는 순간 리렌더링이 일어나고, 그 리렌더링이 다시 effect 를 실행시켜 무한히 반복됩니다.

두 번째 `useEffect` 는 의존성 배열에 `count` 와 `text` 를 넣었습니다. 두 값 중 하나라도 바뀌면 실행됩니다. 메시지는 `count` 만 언급하지만 실제로는 텍스트 입력에도 반응합니다.

## project2 — 할 일 목록 (Vite 전환, props 다단계 전달)

**빌드 도구**: rolldown-vite 7.2.5 | **커밋**: `2025-11-28 project2-1 생성` 이전

빌드 도구를 CRA 에서 Vite 로 바꾼 첫 프로젝트입니다. 바뀐 것은 아래와 같습니다.

| 항목 | CRA | 이 프로젝트 |
|------|-----|------------|
| 파일 확장자 | `.js` | `.jsx` |
| 진입 스크립트 | `src/index.js` | `src/main.jsx` |
| 진입 HTML | `public/index.html` | 루트의 `index.html` |
| 실행 명령 | `npm start` | `npm run dev` |
| 포트 | 3000 | 5173 |

`vite` 를 `rolldown-vite` 로 별칭 설치한 이유와 방법은 [Vite 와 Rolldown](Vite-and-Rolldown) 에 정리했습니다.

### 상태 관리 구조

```jsx
<TodoEditor onCreate={onCreate} />
<TodoList todo={todo} onUpdate={onUpdate} onDelete={onDelete} />
```

`onUpdate` 와 `onDelete` 를 실제로 호출하는 곳은 `TodoItem` 인데, `TodoList` 가 받아서 넘겨 주어야 합니다. 이 구조의 문제와 해결 과정은 [상태 관리 패턴의 발전 과정](State-Management) 에 정리했습니다.

### 코드 주석

`project2/src/App.jsx` 에는 각 함수의 동작을 번호 매긴 목록으로 설명하는 주석이 붙어 있습니다.

```jsx
/* 데이타 수정 함수 onUpdate : 체크박스에 틱이 발생했을 때 호출
① 틱이 발생한 아이템을 구별하기 위해 매개변수 targetId로 해당 아이템의 id 저장
② todo 값 업데이트 위해 setTodo 호출
...
*/
```

학습 단계에서 자신의 이해를 기록하는 용도로 유용합니다. 다만 코드가 바뀌면 주석도 함께 고쳐야 하며, 고치지 않으면 틀린 설명이 남습니다. 협업 코드에서는 "무엇을 하는지" 보다 "왜 그렇게 했는지" 를 남기는 편이 유지하기 쉽습니다.

## project2-1 — useReducer 도입

**빌드 도구**: Vite 7.2.4 | **커밋**: `2025-11-28 project2-1 useReducer 종료`

`useState` 를 `useReducer` 로 바꾸어 상태 변경 로직을 한곳에 모았습니다.

```jsx
const [todo, dispatch] = useReducer(reducer, mockTodo)
```

`src/component/TestComp.jsx` 는 `useReducer` 를 가장 단순한 형태로 연습한 파일입니다. 숫자 하나를 증가·감소시키는 예제이며, `App.jsx` 에서 주석 처리되어 있습니다.

```jsx
{/* <TestComp /> */}
```

### ESLint 설정 파일 누락

`package.json` 에 `lint` 스크립트와 ESLint 관련 devDependencies 가 선언되어 있지만, `eslint.config.js` 가 저장소에 없습니다. `npm run lint` 는 실패합니다. `project2` 나 `project2-2` 의 파일을 복사해 오면 해결됩니다.

## project2-2 — Context API 도입

**빌드 도구**: Vite 7.2.4 | **커밋**: `2025-11-28 project2-2 종료`

`useReducer` 를 유지하면서 props 전달을 Context 로 대체했습니다.

```jsx
export const TodoContext = React.createContext();

<TodoContext.Provider value={{ todo, onCreate, OnUpdate, onDelete }}>
  <TodoEditor />
  <TodoList />
</TodoContext.Provider>
```

자식 컴포넌트는 props 없이 필요한 것만 꺼내 씁니다.

```jsx
const { onCreate } = useContext(TodoContext);          // TodoEditor
const { todo } = useContext(TodoContext);              // TodoList
const { OnUpdate, onDelete } = useContext(TodoContext); // TodoItem
```

### 이 프로젝트에서 확인할 지점 세 가지

**1) 함수 이름의 대소문자**

`OnUpdate` 만 대문자로 시작합니다. 다른 함수는 `onCreate`, `onDelete` 입니다. 동작에는 문제가 없지만, 자바스크립트에서 대문자로 시작하는 이름은 관례상 생성자 함수나 React 컴포넌트를 가리킵니다. `onUpdate` 로 통일하는 편이 읽기 쉽습니다.

**2) 제어 컴포넌트에 onChange 가 없습니다**

```jsx
// project2-2/src/component/TodoItem.jsx
<input type="checkbox" onClick={() => OnUpdate(id)} checked={isDone} />
```

`checked` 속성으로 값을 지정하면서 `onChange` 를 주지 않으면, React 는 "읽기 전용 필드가 되었다" 는 경고를 콘솔에 출력합니다. `onClick` 으로 상태를 바꾸고 있으므로 동작은 하지만, 경고를 없애려면 `onChange` 를 쓰거나 `readOnly` 를 명시해야 합니다.

```jsx
<input type="checkbox" checked={isDone} onChange={() => OnUpdate(id)} />
```

**3) keyCode 는 지원 중단된 속성입니다**

```jsx
// project2-2/src/component/TodoEditor.jsx
const onKeyDown = (e) => {
    if (e.keyCode === 13) {
        onSubmit();
    }
};
```

`KeyboardEvent.keyCode` 는 표준에서 지원 중단으로 표시된 속성입니다. 키보드 배열에 따라 값이 달라질 수 있고, 한글 입력처럼 조합 중인 상태에서는 일관되지 않습니다. `e.key` 를 쓰는 것이 현재의 방식입니다.

```jsx
if (e.key === 'Enter') {
    onSubmit();
}
```

한글 입력에서는 조합이 끝나지 않은 상태로 Enter 를 누르면 처리가 중복될 수 있으므로, `e.nativeEvent.isComposing` 을 함께 확인하기도 합니다.

```jsx
if (e.key === 'Enter' && !e.nativeEvent.isComposing) {
    onSubmit();
}
```

## project3 — 감정 일기장 (라우팅 + Context 분리)

**빌드 도구**: Create React App | **라우터**: react-router-dom 7.9.6 | **커밋**: `2025-12-01` ~ `2025-12-09`

여러 화면을 가진 애플리케이션을 처음 만든 단계입니다.

```jsx
// project3/src/App.js
<Routes>
  <Route path="/" element={<Home />} />
  <Route path="/new" element={<New />} />
  <Route path="/diary/:id" element={<Diary />} />
  <Route path="/edit/:id" element={<Edit />} />
</Routes>
```

### Context 를 두 개로 나눈 이유

```jsx
export const DiaryStateContext = React.createContext();
export const DiaryDispatchContext = React.createContext();
```

데이터와 변경 함수를 한 Context 에 담으면, 데이터가 바뀔 때마다 함수만 쓰는 컴포넌트까지 리렌더링됩니다. 나누면 그 문제가 사라집니다. 자세한 설명은 [상태 관리 패턴의 발전 과정](State-Management) 의 6 단계에 있습니다.

### id 를 문자열로 맞춰 비교합니다

```jsx
case "UPDATE": {
  return state.map((it) =>
    String(it.id) === String(action.data.id) ? { ...action.data } : it
  );
}
```

초기 데이터의 id 는 `"mock1"` 같은 문자열이고, `idRef` 가 만드는 id 는 숫자입니다. `useParams` 가 반환하는 값도 문자열입니다. 세 종류가 섞이므로 양쪽을 `String` 으로 변환해 비교합니다.

근본적인 해결은 id 의 타입을 처음부터 하나로 정하는 것입니다. 숫자로 통일하면 `useParams` 의 결과만 `Number()` 로 변환하면 됩니다.

### 유틸리티 함수 분리

`project3/src/util.js` 에 화면과 무관한 함수를 모았습니다.

| 함수 | 하는 일 |
|------|--------|
| `getEmotionImgById(emotionId)` | 감정 번호에 해당하는 이미지를 반환합니다 |
| `getFormattedDate(targetDate)` | `Date` 를 `2025-12-09` 형식 문자열로 바꿉니다 |
| `emotionList` | 감정 다섯 종류의 id, 이름, 이미지를 담은 배열입니다 |
| `getMonthRangeByDate(date)` | 해당 월의 시작과 끝 타임스탬프를 계산합니다 |

이런 함수는 React 에 의존하지 않으므로 그대로 테스트할 수 있습니다. 예시는 [테스트 도구](Testing) 에 있습니다.

### 작성 중인 코드가 남아 있습니다

`util.js` 의 마지막 함수는 완성되지 않았습니다.

```js
export const getMonthRangeByDate = (date) => {
    const beginTimeStamp = new Data(...).getTime();   // Date 의 오타입니다
    // ...
    return { beginTimeStamp} ///////P.493 부터~~
}
```

`new Data(...)` 는 존재하지 않는 생성자이므로 이 함수를 호출하면 `ReferenceError` 가 발생합니다. 다만 현재 이 함수를 호출하는 코드가 없어서 문제가 드러나지 않습니다. 자세한 내용은 [자주 겪는 문제와 해결](Troubleshooting) 에 있습니다.

`Home.js` 도 작성 중입니다. `pivotDate` 로 월을 이동시키는 핸들러는 만들었지만, `Header` 에 넘기는 제목은 계산한 `headerTitle` 이 아니라 `"2025년 n월"` 이라는 고정 문자열입니다.

### 합성 패턴

```jsx
// project3/src/page/Home.js
<Header
  title={"2025년 n월"}
  leftChild={<Button text={"<"} onClick={onDecreaseMonth} />}
  rightChild={<Button text={">"} onClick={onIncreaseMonth} />}
/>
```

컴포넌트를 props 로 넘기는 방식입니다. `Header` 는 좌우에 무엇이 올지 모른 채 자리만 마련하고, 사용하는 쪽이 그 자리에 넣을 것을 결정합니다. 같은 `Header` 를 다른 화면에서 다른 버튼과 함께 재사용할 수 있습니다.

## shop — 과일 농장 쇼핑몰

**빌드 도구**: Create React App | **라우터**: react-router-dom 6.30.2 | **커밋**: `2025-12-09` ~ `2025-12-11 과일농장 완성!`

지금까지 배운 것을 모두 사용한 최종 프로젝트입니다. 배포까지 진행했습니다.

### 화면 구성

| 경로 | 컴포넌트 | 기능 |
|------|---------|------|
| `/` | `App` 안의 인라인 element | 슬라이더, 검색, 정렬, 과일 목록, 채소 목록, 더 보기 |
| `/detail/:type/:id` | `Detail` | 과일과 채소 공용 상세, 탭, 장바구니 담기 |
| `/cart` | `Cart` | 수량 변경, 삭제, 총액 계산 |
| `/about` | `About` | 중첩 라우트의 부모 |
| `/about/member` | `Member` | 중첩 자식 |
| `/about/location` | `Location` | 중첩 자식 |
| `/board` | `Board` | 게시판 (목록, 읽기, 작성, 수정) |
| `*` | `NotFound` | 404 처리 |

### 이 프로젝트에서 새로 등장한 것

**1) 공용 상세 페이지**

`/detail/:type/:id` 에서 `type` 이 `fruit` 인지 `veggie` 인지에 따라 다른 배열에서 상품을 찾습니다.

```jsx
const sourceArray =
    type === "fruit" ? fruit :
    type === "veggie" ? veggie :
    null;
```

컴포넌트를 두 개 만드는 대신 하나로 처리하는 방식입니다. 두 데이터의 필드 구조가 같아야 성립합니다.

**2) 검색과 정렬**

```jsx
{fruit
  .filter((item) => item.title.toLowerCase().includes(input.toLowerCase()))
  .map((item) => <Products {...item} key={item.id} />)}
```

`toLowerCase()` 를 양쪽에 적용해 대소문자를 구분하지 않고 비교합니다.

정렬은 상태 자체를 바꾸는 방식입니다.

```jsx
const sortByPriceLowToHigh = () => {
  const sortedFruit = [...fruit].sort((a, b) => a.price - b.price);
  setFruit(sortedFruit);
};
```

`[...fruit]` 로 복사본을 만드는 이유는 `Array.prototype.sort` 가 원본을 직접 정렬하기 때문입니다.

검색은 원본을 두고 표시할 때만 걸러 내고, 정렬은 원본 자체를 바꿉니다. 두 방식이 섞여 있는데, 정렬도 표시 단계에서 처리하도록 통일하면 원본 순서를 잃지 않습니다.

**3) 추가 데이터 로딩**

`axios` 로 원격 JSON 을 가져와 목록에 이어 붙입니다. 자세한 내용은 [axios 와 데이터 통신](Axios-and-Data-Fetching) 에 있습니다.

**4) 장바구니와 로컬 스토리지**

객체를 키로 관리하는 방식과 로컬 스토리지 동기화는 [상태 관리 패턴의 발전 과정](State-Management) 의 7 단계에 정리했습니다.

**5) 중첩 라우트와 Outlet**

```jsx
<Route path="/about" element={<About />}>
  <Route path="member" element={<Member />} />
  <Route path="location" element={<Location />} />
</Route>
```

**6) 게시판의 화면 전환 방식**

`shop/src/components/Board.js` 는 화면 상태를 boolean 네 개로 관리합니다.

```jsx
const [listOk, setListOk] = useState(true);
const [readOk, setReadOk] = useState(false);
const [writeOk, setWriteOk] = useState(false);
const [editOk, setEditOk] = useState(false);
```

네 값 중 하나만 참이어야 하는데, 그 제약이 코드로 표현되어 있지 않습니다. 전환할 때마다 나머지 셋을 거짓으로 만드는 코드를 반복해야 하고, 하나라도 빠뜨리면 두 화면이 동시에 나타납니다.

상태 하나로 표현하면 그런 실수가 불가능해집니다.

```jsx
const [view, setView] = useState('list');   // 'list' | 'read' | 'write' | 'edit'

{view === 'list' && <BoardList />}
{view === 'read' && <BoardRead />}
```

여러 boolean 이 서로 배타적인 관계라면 하나의 상태로 합칠 수 있는지 먼저 검토하는 것이 원칙입니다.

**7) 배포**

`gh-pages` 로 `gh-pages` 브랜치에 빌드 결과물을 올리고 GitHub Pages 로 게시했습니다. 자세한 내용은 [GitHub Pages 배포](Deployment-GitHub-Pages) 에 있습니다.

### 개선할 지점

| 항목 | 현재 | 개선 방향 |
|------|------|----------|
| `Cart` 목록의 key | `key={index}` | 장바구니 객체의 키(`${type}-${id}-${title}`) 를 사용합니다 |
| 내비게이션 바 | `onClick={() => navigate(...)}` | `<Nav.Link as={Link} to="...">` 로 앵커 태그를 만듭니다 |
| 인라인 스타일 | JSX 안에 여덟 줄짜리 style 객체 | CSS 클래스나 Bootstrap 유틸리티 클래스로 옮깁니다 |
| Bootstrap CSS | CDN 과 npm 패키지가 중복 선언되어 있습니다 | 한쪽으로 통일합니다 |
| `App.js` | 284 줄. 홈 화면 JSX 가 `Route` 안에 인라인으로 들어 있습니다 | 홈 화면을 `Home` 컴포넌트로 분리합니다 |
| `Board.js` | 301 줄, boolean 네 개로 화면 전환 | 상태 하나로 합치고 코드 분할 대상으로 삼습니다 |

`Cart` 의 `key={index}` 는 실제로 문제를 일으킬 수 있습니다. 첫 번째 상품을 삭제하면 두 번째 상품의 인덱스가 0 이 되는데, React 는 key 가 같으므로 같은 항목으로 보고 DOM 을 재사용합니다. 수량 입력란 같은 내부 상태가 있으면 엉뚱한 상품에 남습니다.

## 전체 학습 흐름 요약

| 프로젝트 | 새로 배운 것 |
|----------|-------------|
| chapter4 | 컴포넌트, JSX, export/import |
| chapter5 | 컴포넌트 분리, `useState`, `useRef`, 상태 불변성 |
| project1 | props, 상태 끌어올리기, 이벤트 핸들러 |
| project1-1 | `useEffect`, 의존성 배열, 최초 렌더링 구분 |
| project2 | Vite, 목록 CRUD, props 다단계 전달 |
| project2-1 | `useReducer`, action 과 dispatch |
| project2-2 | Context API, `useContext` |
| project3 | React Router, URL 파라미터, Context 분리, 유틸리티 함수 |
| shop | 중첩 라우트, axios, Bootstrap, 로컬 스토리지, 배포 |
