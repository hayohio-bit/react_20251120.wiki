# 자주 겪는 문제와 해결

두 부분으로 나누어 정리합니다. 앞부분은 이 저장소의 코드에서 실제로 확인한 문제이고, 뒷부분은 React 로 개발할 때 일반적으로 겪는 문제입니다.

---

# 1부. 이 저장소의 코드에서 확인한 문제

각 항목은 해당 파일을 직접 읽고 확인한 것입니다. 실행해서 재현한 것과 코드만 읽고 판단한 것을 구분해 표시했습니다.

## util.js 의 `new Data` 오타

**파일**: `project3/src/util.js` | **확인 방법**: 코드 확인

```js
export const getMonthRangeByDate = (date) => {
    const beginTimeStamp = new Data(date.getFullYear(), date.getMonth(), 1).getTime();
    //                        ^^^^ Date 의 오타입니다
    const endTimeStamp = new Date(
        date.getFullYear(), date.getMonth() + 1, 0, 23, 59, 59
    ).getTime();
    return { beginTimeStamp} ///////P.493 부터~~
}
```

`Data` 라는 생성자는 존재하지 않으므로, 이 함수를 호출하면 `ReferenceError: Data is not defined` 가 발생합니다.

현재 이 함수를 호출하는 코드가 저장소에 없어서 문제가 드러나지 않습니다. 실행되지 않는 코드의 오류는 실행할 때까지 발견되지 않는다는 점이, 정적 분석 도구나 테스트가 필요한 이유입니다.

반환문도 `{ beginTimeStamp }` 만 담고 있어 `endTimeStamp` 가 빠져 있습니다. 주석의 "P.493 부터" 는 교재의 이어지는 부분을 표시한 것으로, 작성 중인 코드입니다.

**수정**

```js
export const getMonthRangeByDate = (date) => {
    const beginTimeStamp = new Date(date.getFullYear(), date.getMonth(), 1).getTime();
    const endTimeStamp = new Date(
        date.getFullYear(), date.getMonth() + 1, 0, 23, 59, 59
    ).getTime();
    return { beginTimeStamp, endTimeStamp };
}
```

두 번째 `new Date` 의 세 번째 인자가 `0` 인 것은 의도된 것입니다. 자바스크립트의 `Date` 는 날짜에 0 을 주면 그 전 달의 마지막 날로 해석합니다. 다음 달의 0 일은 곧 이번 달의 마지막 날이며, 월마다 다른 말일을 직접 계산하지 않아도 되는 방법입니다.

## switch 문에서 default 가 중간에 있습니다

**파일**: `project3/src/App.js` | **확인 방법**: 코드 확인

```js
function reducer(state, action) {
  switch (action.type) {
    case "INIT": { return action.data; }
    case "CREATE": { return [action.data, ...state]; }
    default: { return state; }          // 여기에 default 가 있고

    case "UPDATE": { /* ... */ }        // 그 뒤에 case 가 이어집니다
    case "DELETE": { /* ... */ }
  }
}
```

**동작은 정상입니다.** 자바스크립트의 `switch` 는 `default` 의 위치와 무관하게 모든 `case` 를 먼저 확인하고, 일치하는 것이 없을 때만 `default` 로 갑니다. `action.type` 이 `"UPDATE"` 이면 `default` 를 건너뛰고 `case "UPDATE"` 로 이동합니다.

문제는 읽는 사람이 오해하기 쉽다는 것입니다. `default` 를 보면 그 아래는 도달하지 않는 코드라고 생각하게 됩니다. ESLint 의 `default-case-last` 규칙이 이 배치를 지적합니다.

**수정**: `default` 를 맨 아래로 옮깁니다.

```js
function reducer(state, action) {
  switch (action.type) {
    case "INIT":   return action.data;
    case "CREATE": return [action.data, ...state];
    case "UPDATE":
      return state.map((it) =>
        String(it.id) === String(action.data.id) ? { ...action.data } : it
      );
    case "DELETE":
      return state.filter((it) => String(it.id) !== String(action.targetId));
    default:
      return state;
  }
}
```

## 체크박스에 onChange 가 없습니다

**파일**: `project2-2/src/component/TodoItem.jsx` | **확인 방법**: 코드 확인

```jsx
<input type="checkbox" onClick={() => OnUpdate(id)} checked={isDone} />
```

`checked` 로 값을 지정하면 React 는 이 요소를 제어 컴포넌트로 봅니다. 제어 컴포넌트는 값을 바꿀 수단인 `onChange` 를 함께 받아야 하며, 없으면 아래 경고가 콘솔에 출력됩니다.

```
Warning: You provided a `checked` prop to a form field without an `onChange` handler.
This will render a read-only field.
```

`onClick` 으로 상태를 바꾸고 있으므로 실제 동작에는 문제가 없습니다. 다만 키보드로 스페이스바를 눌러 체크하는 경우에는 `click` 이벤트가 발생하므로 동작하지만, 다른 경로로 값이 바뀌는 상황에서는 반응하지 않습니다.

**수정**

```jsx
<input type="checkbox" checked={isDone} onChange={() => OnUpdate(id)} />
```

## keyCode 는 지원 중단된 속성입니다

**파일**: `project2-2/src/component/TodoEditor.jsx` | **확인 방법**: 코드 확인

```jsx
const onKeyDown = (e) => {
    if (e.keyCode === 13) {
        onSubmit();
    }
};
```

`KeyboardEvent.keyCode` 는 표준 명세에서 지원 중단(deprecated) 으로 표시된 속성입니다. 키보드 배열에 따라 값이 달라지고, 조합 문자 입력 중에는 일관되지 않은 값이 나옵니다.

**수정**

```jsx
const onKeyDown = (e) => {
    // 한글 입력 조합 중에 Enter 를 누르면 중복 처리되는 것을 막습니다
    if (e.key === 'Enter' && !e.nativeEvent.isComposing) {
        onSubmit();
    }
};
```

## 장바구니 목록의 key 가 인덱스입니다

**파일**: `shop/src/components/Cart.js` | **확인 방법**: 코드 확인

```jsx
{cartItems.map((item, index) => (
    <div key={index} ...>
```

`cartItems` 는 `Object.values(cart)` 의 결과이며, 항목을 삭제하면 뒤 항목들의 인덱스가 앞으로 당겨집니다. React 는 key 가 같으면 같은 항목으로 보고 DOM 노드를 재사용하므로, 삭제 후 남은 항목에 이전 항목의 내부 상태가 남을 수 있습니다.

**수정**: 장바구니 객체의 키를 그대로 씁니다.

```jsx
{Object.entries(cart).map(([key, item]) => (
    <div key={key} ...>
```

`Object.entries` 는 `[키, 값]` 쌍의 배열을 반환합니다. 키는 `${type}-${id}-${title}` 형식이므로 항목마다 고유합니다.

## 기본 테스트가 실패합니다

**파일**: `shop/src/App.test.js`, `chapter4/src/App.test.js`, `project1/src/App.test.js`, `project1-1/src/App.test.js` | **확인 방법**: 코드 확인 (테스트를 실행해 확인하지는 않았습니다)

```js
test('renders learn react link', () => {
  render(<App />);
  const linkElement = screen.getByText(/learn react/i);
  expect(linkElement).toBeInTheDocument();
});
```

이 테스트는 CRA 초기 화면의 "Learn React" 링크를 찾습니다. 네 프로젝트 모두 `App.js` 를 고쳐 그 링크가 없으므로, `getByText` 가 요소를 찾지 못하고 예외를 던집니다.

`shop` 은 추가로 `useNavigate` 를 호출하는데, `render(<App />)` 에는 `BrowserRouter` 가 없어 라우터 컨텍스트를 찾지 못합니다.

**수정**: 테스트를 지우거나, 실제 화면에 맞게 고칩니다.

```jsx
// shop/src/App.test.js
import { render, screen } from '@testing-library/react';
import { MemoryRouter } from 'react-router-dom';
import App from './App';

test('상단 내비게이션에 상호가 표시된다', () => {
  render(
    <MemoryRouter>
      <App />
    </MemoryRouter>
  );
  expect(screen.getByText('과일농장')).toBeInTheDocument();
});
```

## gh-pages 가 의존성에 선언되어 있지 않습니다

**파일**: `shop/package.json` | **확인 방법**: `package.json` 과 `package-lock.json` 확인

```json
"scripts": {
  "predeploy": "npm run build",
  "deploy": "gh-pages -d build"
}
```

`gh-pages` 명령을 호출하지만 `dependencies` 와 `devDependencies` 어디에도 선언되어 있지 않고, `package-lock.json` 에도 없습니다. 저장소를 새로 복제해 `npm install` 후 `npm run deploy` 를 실행하면 명령을 찾지 못합니다.

**수정**

```bash
cd shop
npm install -D gh-pages
```

## bootstrap 패키지가 설치되어 있지만 쓰이지 않습니다

**파일**: `shop/package.json`, `shop/public/index.html` | **확인 방법**: 소스 전체 검색

`package.json` 에 `bootstrap` 5.3.8 이 선언되어 있지만, 소스 어디에서도 `import 'bootstrap/dist/css/bootstrap.min.css'` 를 호출하지 않습니다. 실제로 적용되는 스타일은 `public/index.html` 의 CDN 링크가 가져오는 5.3.5 버전입니다.

**수정**: 둘 중 하나로 통일합니다. 자세한 비교는 [Bootstrap 과 스타일링](Bootstrap-and-Styling) 에 있습니다.

## eslint.config.js 가 없는데 lint 스크립트가 있습니다

**파일**: `project2-1/package.json` | **확인 방법**: 파일 목록 확인

`lint` 스크립트와 ESLint 관련 devDependencies 가 선언되어 있지만 `eslint.config.js` 가 없습니다. `npm run lint` 는 설정 파일을 찾지 못해 실패합니다.

**수정**: `project2` 또는 `project2-2` 의 `eslint.config.js` 를 복사합니다.

## 상태를 직접 수정해 화면이 갱신되지 않습니다

**파일**: `chapter5/src/App.js` | **확인 방법**: 코드 확인

```jsx
const addFront = () => {
  MyData.front.push('ReactJS');
  setMyData(MyData);
};
```

교재가 불변성 규칙을 보여 주기 위해 의도적으로 넣은 예제로 보입니다. 같은 파일의 `addBack` 은 올바른 방식으로 작성되어 있습니다. 자세한 설명은 [프로젝트별 학습 노트](Project-Notes) 의 chapter5 항목에 있습니다.

## reportWebVitals 가 인자 없이 호출됩니다

**파일**: `chapter4/src/index.js` | **확인 방법**: 코드 확인

```js
reportWebVitals();
```

`reportWebVitals` 는 콜백을 받았을 때만 측정을 시작합니다. 인자 없이 호출하면 `if (onPerfEntry && ...)` 조건이 거짓이 되어 아무 일도 하지 않습니다.

`shop` 에는 `reportWebVitals.js` 파일이 있지만 `index.js` 에서 가져오지도 않습니다. 자세한 내용은 [성능 최적화와 web-vitals](Performance-and-Web-Vitals) 에 있습니다.

## `<session>` 이라는 태그가 있습니다

**파일**: `project1/src/App.js` | **확인 방법**: 코드 확인

`<section>` 의 오타입니다. 소문자로 시작하므로 React 는 사용자 정의 HTML 요소로 보고 그대로 DOM 에 만듭니다. 오류는 나지 않지만 의미와 기본 스타일이 달라집니다. `project1-1` 에서는 `<section>` 으로 고쳐져 있습니다.

## 요약표

| 위치 | 문제 | 영향 |
|------|------|------|
| `project3/src/util.js` | `new Data` 오타, 반환값 누락 | 호출 시 `ReferenceError` (현재 호출 지점 없음) |
| `project3/src/App.js` | `default` 가 `case` 사이에 있습니다 | 동작은 정상, 가독성 저하 |
| `project2-2/.../TodoItem.jsx` | `checked` 만 있고 `onChange` 가 없습니다 | 콘솔 경고 |
| `project2-2/.../TodoEditor.jsx` | `e.keyCode` 사용 | 지원 중단 API |
| `shop/src/components/Cart.js` | `key={index}` | 삭제 시 상태가 어긋날 수 있습니다 |
| `shop`, `chapter4`, `project1`, `project1-1` 의 `App.test.js` | CRA 기본 테스트가 그대로 남아 있습니다 | `npm test` 실패 |
| `shop/package.json` | `gh-pages` 미선언 | 새 환경에서 배포 실패 |
| `shop` | bootstrap CDN 과 npm 패키지 중복 | 버전 불일치 (5.3.5 / 5.3.8) |
| `project2-1` | `eslint.config.js` 없음 | `npm run lint` 실패 |
| `project1/src/App.js` | `<session>` 오타 | 의미와 스타일 차이 |

---

# 2부. React 개발에서 일반적으로 겪는 문제

## 화면이 갱신되지 않습니다

### 원인 1: 상태를 직접 수정했습니다

```jsx
// 갱신되지 않습니다
todos.push(newTodo);
setTodos(todos);

user.name = '새 이름';
setUser(user);

// 갱신됩니다
setTodos([...todos, newTodo]);
setUser({ ...user, name: '새 이름' });
```

React 는 이전 상태와 새 상태를 `Object.is` 로 비교합니다. 같은 객체를 다시 넣으면 참조가 같으므로 "바뀌지 않았다" 고 판단합니다.

원본을 바꾸는 배열 메서드와 새 배열을 반환하는 메서드를 구분해야 합니다.

| 원본을 바꿉니다 | 새 배열을 반환합니다 |
|----------------|---------------------|
| `push`, `pop`, `shift`, `unshift` | `concat`, `slice`, `map`, `filter` |
| `splice`, `sort`, `reverse` | `toSorted`, `toReversed`, `toSpliced` |

`toSorted` 와 `toReversed` 는 비교적 최근에 추가된 메서드로, 복사본을 만들지 않고도 정렬된 새 배열을 얻을 수 있습니다.

```jsx
setFruit(fruit.toSorted((a, b) => a.price - b.price));
```

### 원인 2: 상태 변경이 반영된 값을 즉시 읽으려 합니다

```jsx
const handleClick = () => {
  setCount(count + 1);
  console.log(count);      // 여전히 이전 값입니다
};
```

`setCount` 는 상태를 즉시 바꾸지 않고 리렌더링을 예약합니다. `count` 는 이번 렌더링에서 만들어진 상수이므로 값이 바뀌지 않습니다. 바뀐 값은 다음 렌더링에서 읽힙니다.

바뀐 값을 기준으로 무언가 해야 한다면 `useEffect` 를 씁니다.

```jsx
useEffect(() => {
  console.log(count);
}, [count]);
```

## 무한 루프가 발생합니다

### 원인 1: effect 안에서 의존성에 있는 상태를 바꿉니다

```jsx
useEffect(() => {
  setData([...data, newItem]);
}, [data]);
```

`data` 가 바뀌면 effect 가 실행되고, effect 가 `data` 를 바꾸고, 다시 effect 가 실행됩니다.

### 원인 2: 의존성 배열에 객체나 배열 리터럴을 넣었습니다

```jsx
// 렌더링마다 새 객체가 만들어지므로 항상 다르다고 판단됩니다
useEffect(() => {
  fetchData(options);
}, [{ page: 1 }]);
```

객체를 의존성에 넣어야 한다면, 그 객체를 `useMemo` 로 보관하거나 필요한 원시 값만 의존성에 넣습니다.

```jsx
useEffect(() => {
  fetchData({ page });
}, [page]);
```

### 원인 3: 렌더링 중에 상태를 바꿉니다

```jsx
function Component() {
  const [count, setCount] = useState(0);
  setCount(count + 1);   // 렌더링 → 상태 변경 → 렌더링 → ...
  return <div>{count}</div>;
}
```

상태 변경은 이벤트 핸들러나 effect 안에서만 해야 합니다.

## 콘솔에 같은 로그가 두 번 찍힙니다

개발 환경에서 `StrictMode` 가 켜져 있을 때의 정상 동작입니다. React 는 컴포넌트 함수와 effect 를 의도적으로 두 번 실행해서, 정리 함수를 빠뜨렸거나 같은 입력에 다른 결과를 내는 코드를 드러냅니다.

프로덕션 빌드에서는 한 번만 실행됩니다. `StrictMode` 를 지워서 해결하려 하기보다, 두 번 실행되어도 결과가 같도록 코드를 고치는 것이 올바른 방향입니다.

`project2` 계열의 `main.jsx` 에는 `StrictMode` 가 있고, CRA 프로젝트의 `index.js` 에는 없습니다.

## Hook 호출 오류

```
Error: Invalid hook call. Hooks can only be called inside of the body of a function component.
```

원인은 세 가지 중 하나입니다.

1. 조건문이나 반복문 안에서 Hook 을 호출했습니다.
2. 일반 함수(컴포넌트가 아닌 함수) 안에서 Hook 을 호출했습니다.
3. React 가 두 벌 설치되어 있습니다. `npm ls react` 로 확인할 수 있습니다.

3 번은 모노레포나 `npm link` 를 쓸 때 발생합니다. 두 개의 React 인스턴스가 각자의 Hook 저장소를 가지므로, 한쪽에서 등록한 Hook 을 다른 쪽이 찾지 못합니다.

## 목록의 상태가 엉뚱한 항목으로 옮겨 갑니다

`key` 를 배열 인덱스로 지정했을 때 발생합니다. 항목을 추가하거나 삭제하면 인덱스가 밀리고, React 는 key 가 같은 위치의 DOM 을 재사용합니다.

```jsx
// 문제가 되는 코드
{items.map((item, index) => <Item key={index} {...item} />)}

// 고유한 값을 씁니다
{items.map((item) => <Item key={item.id} {...item} />)}
```

목록의 순서가 절대 바뀌지 않고 추가·삭제도 없다면 인덱스를 써도 되지만, 대부분의 목록은 그렇지 않습니다.

## Cannot read properties of undefined

데이터가 도착하기 전에 렌더링이 먼저 일어나면 발생합니다.

```jsx
const [user, setUser] = useState(null);
return <div>{user.name}</div>;      // user 가 null 인 시점에 접근합니다
```

해결 방법은 세 가지입니다.

```jsx
// 1. 이른 반환
if (!user) return <div>불러오는 중입니다.</div>;

// 2. 옵셔널 체이닝
return <div>{user?.name}</div>;

// 3. 초기값을 빈 객체나 빈 배열로 둡니다
const [users, setUsers] = useState([]);
```

배열의 경우 초기값을 `[]` 로 두면 `users.map` 이 안전하게 동작하므로 3 번이 간단합니다.

## 이벤트 핸들러가 즉시 실행됩니다

```jsx
<button onClick={handleClick()}>클릭</button>     // 렌더링 시점에 실행됩니다
<button onClick={handleClick}>클릭</button>       // 클릭했을 때 실행됩니다
<button onClick={() => handleClick(id)}>클릭</button>  // 인수를 넘길 때
```

`onClick` 에는 함수 자체를 넘겨야 합니다. `handleClick()` 은 함수를 실행한 결과값을 넘기는 것입니다.

## CSS 가 적용되지 않습니다

확인할 항목은 다음과 같습니다.

| 확인 | 방법 |
|------|------|
| `className` 대신 `class` 를 썼는가 | JSX 에서는 `className` 입니다 |
| CSS 파일을 import 했는가 | `import './Component.css'` |
| 다른 CSS 가 덮어쓰는가 | 개발자 도구에서 취소선이 그어진 규칙을 확인합니다 |
| 선택자 우선순위가 낮은가 | 클래스 하나보다 `.parent .child` 가 우선합니다 |
| Bootstrap CSS 가 로드되었는가 | 네트워크 탭에서 CDN 요청 상태를 확인합니다 |

## 배포한 화면이 비어 있습니다

개발자 도구의 콘솔과 네트워크 탭을 먼저 확인합니다.

| 증상 | 원인 | 해결 |
|------|------|------|
| 자바스크립트 파일이 404 | 경로 기준이 맞지 않습니다 | `homepage` 또는 Vite 의 `base` 를 설정합니다 |
| 화면은 뜨는데 라우팅이 안 됩니다 | `basename` 이 없습니다 | `<BrowserRouter basename={...}>` |
| 새로 고침하면 404 | 정적 호스팅의 경로 처리 문제입니다 | `404.html` 또는 `HashRouter` |
| 이미지만 깨집니다 | `public/` 경로 기준이 틀렸습니다 | `process.env.PUBLIC_URL` 을 앞에 붙입니다 |

자세한 내용은 [GitHub Pages 배포](Deployment-GitHub-Pages) 에 있습니다.

## npm install 이 실패합니다

```bash
# 의존성 버전 충돌
npm install --legacy-peer-deps

# 캐시 문제
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

`--legacy-peer-deps` 는 peer dependency 충돌을 무시하고 설치하는 옵션입니다. 문제를 덮는 방식이므로, 먼저 어떤 패키지가 어떤 버전을 요구하는지 오류 메시지를 읽어야 합니다.

`package-lock.json` 을 지우고 다시 설치하면 버전이 달라질 수 있습니다. CI 환경에서는 `npm ci` 를 써서 잠금 파일의 버전을 그대로 설치하는 것이 안전합니다.

## 포트가 이미 사용 중입니다

```bash
# Windows: 3000 번 포트를 쓰는 프로세스를 찾습니다
netstat -ano | findstr :3000
taskkill /PID <번호> /F

# 다른 포트로 실행합니다
# CRA
set PORT=3001 && npm start
# Vite
npm run dev -- --port 3001
```

## 다음에 읽을 페이지

- [프로젝트별 학습 노트](Project-Notes) — 각 문제가 발생한 코드의 맥락을 설명합니다.
- [용어집](Glossary) — 오류 메시지에 나오는 용어를 정리했습니다.
