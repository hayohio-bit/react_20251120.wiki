# 테스트 도구

CRA 기반 프로젝트에는 Testing Library 계열 패키지가 설치되어 있습니다. `chapter4`, `project1`, `project1-1`, `shop` 네 곳에 `src/App.test.js` 와 `src/setupTests.js` 가 있습니다.

## 설치된 패키지와 각자의 역할

| 패키지 | 버전 | 역할 |
|--------|------|------|
| Jest | `react-scripts` 에 포함 | 테스트 파일을 찾아 실행하고 결과를 집계합니다 |
| `@testing-library/react` | 16.3.0 | React 컴포넌트를 테스트 환경의 DOM 에 렌더링합니다 |
| `@testing-library/dom` | 10.4.1 | 렌더링된 DOM 에서 요소를 찾는 질의 함수를 제공합니다 |
| `@testing-library/jest-dom` | 6.9.1 | `toBeInTheDocument` 같은 DOM 전용 단언문을 추가합니다 |
| `@testing-library/user-event` | 13.5.0 | 실제 사용자의 조작 순서를 모방한 이벤트를 발생시킵니다 |

Jest 는 `package.json` 에 나타나지 않습니다. `react-scripts` 가 내부에 포함하고 있고, `npm test` 가 그것을 실행합니다.

## 실행 방법

```bash
cd shop
npm test                       # 감시 모드로 실행합니다
npm test -- --watchAll=false   # 한 번만 실행하고 종료합니다
npm test -- --coverage         # 커버리지 보고서를 함께 생성합니다
```

감시 모드는 파일을 저장할 때마다 관련 테스트를 다시 실행합니다. 기본적으로는 마지막 커밋 이후 변경된 파일과 관련된 테스트만 고릅니다.

`--` 뒤의 인자는 npm 이 해석하지 않고 `react-scripts test` 에 그대로 전달됩니다. CI 환경에서는 감시 모드가 종료되지 않아 작업이 멈추므로 `--watchAll=false` 가 필요합니다.

Jest 가 테스트 파일로 인식하는 것은 아래 두 가지입니다.

- `__tests__` 디렉터리 안의 모든 `.js` 파일
- 파일명이 `.test.js` 또는 `.spec.js` 로 끝나는 파일

## setupTests.js

```js
// shop/src/setupTests.js
import '@testing-library/jest-dom';
```

이 파일은 각 테스트 파일이 실행되기 전에 자동으로 먼저 실행됩니다. `jest-dom` 을 여기서 한 번만 가져오면, 모든 테스트 파일에서 추가 단언문을 쓸 수 있습니다.

`jest-dom` 이 추가하는 단언문은 DOM 의 상태를 읽기 쉽게 확인하기 위한 것입니다.

| 단언문 | 확인하는 것 |
|--------|------------|
| `toBeInTheDocument()` | 요소가 문서에 존재합니다 |
| `toHaveTextContent(text)` | 요소가 해당 텍스트를 포함합니다 |
| `toBeVisible()` | 요소가 화면에 보입니다 |
| `toBeDisabled()` | 입력 요소가 비활성화되어 있습니다 |
| `toHaveValue(value)` | 입력 요소의 값이 일치합니다 |
| `toHaveClass(name)` | 해당 클래스를 가지고 있습니다 |

이 단언문들이 없다면 `expect(element !== null).toBe(true)` 처럼 써야 하고, 실패했을 때 "true 를 기대했지만 false 였다" 라는 메시지만 나옵니다. `toBeInTheDocument` 를 쓰면 어떤 요소를 찾다가 실패했는지가 메시지에 나타납니다.

## Testing Library 의 원칙

Testing Library 의 핵심 원칙은 **사용자가 화면을 보고 조작하는 방식과 같은 방식으로 요소를 찾는다** 는 것입니다.

컴포넌트의 내부 구조(상태 변수의 이름, 컴포넌트 분리 방식) 를 기준으로 테스트를 작성하면, 기능은 그대로인데 내부 구조만 바꿔도 테스트가 실패합니다. 그런 테스트는 리팩터링을 방해합니다.

### 질의 함수 우선순위

Testing Library 가 권장하는 순서입니다. 위에 있을수록 사용자의 인식에 가깝습니다.

| 순위 | 함수 | 찾는 기준 |
|------|------|----------|
| 1 | `getByRole` | 요소의 역할과 접근성 이름 (`getByRole('button', { name: '추가' })`) |
| 2 | `getByLabelText` | 연결된 `<label>` 의 텍스트 |
| 3 | `getByPlaceholderText` | placeholder 속성 |
| 4 | `getByText` | 화면에 표시되는 텍스트 |
| 5 | `getByDisplayValue` | 입력 요소의 현재 값 |
| 6 | `getByTestId` | `data-testid` 속성 |

`getByTestId` 가 마지막인 이유는, 그 속성이 사용자에게 보이지 않고 오로지 테스트를 위해 존재하기 때문입니다. 다른 방법으로 찾을 수 없을 때만 씁니다.

`getByRole` 을 1 순위로 두는 이유는 접근성과 연결되기 때문입니다. 스크린 리더 사용자가 "추가 버튼" 으로 인식하는 요소를 테스트도 같은 이름으로 찾는다면, 테스트가 통과한다는 것은 그 요소에 적절한 역할과 이름이 있다는 뜻이 됩니다.

### get / query / find 의 차이

| 접두사 | 찾지 못했을 때 | 비동기 | 용도 |
|--------|---------------|--------|------|
| `getBy...` | 예외를 던집니다 | 아닙니다 | 있어야 하는 요소를 찾을 때 |
| `queryBy...` | `null` 을 반환합니다 | 아닙니다 | 없어야 하는 것을 확인할 때 |
| `findBy...` | 일정 시간 기다린 뒤 예외를 던집니다 | Promise 를 반환합니다 | 나중에 나타날 요소를 기다릴 때 |

```jsx
// 있어야 합니다
expect(screen.getByText('장바구니')).toBeInTheDocument();

// 없어야 합니다 — getBy 를 쓰면 예외가 던져져 테스트가 실패합니다
expect(screen.queryByText('오류')).not.toBeInTheDocument();

// 요청 응답 후 나타납니다
expect(await screen.findByText('불러오기 완료')).toBeInTheDocument();
```

## 저장소의 테스트 파일 상태

CRA 가 생성한 기본 테스트가 그대로 남아 있습니다.

```js
// shop/src/App.test.js
import { render, screen } from '@testing-library/react';
import App from './App';

test('renders learn react link', () => {
  render(<App />);
  const linkElement = screen.getByText(/learn react/i);
  expect(linkElement).toBeInTheDocument();
});
```

이 테스트는 CRA 의 초기 화면에 있던 "Learn React" 링크를 찾습니다. `shop/src/App.js` 는 그 링크를 지우고 과일 쇼핑몰 화면으로 바꾸었으므로, **이 테스트는 실패합니다.** `chapter4`, `project1`, `project1-1` 도 같은 상태입니다.

추가로 `shop/src/App.js` 는 `useNavigate` 를 호출하는데, `render(<App />)` 은 `BrowserRouter` 없이 렌더링하므로 라우터 컨텍스트를 찾지 못해 오류가 납니다. 라우터를 쓰는 컴포넌트를 테스트하려면 감싸 주어야 합니다.

```jsx
import { MemoryRouter } from 'react-router-dom';

render(
  <MemoryRouter>
    <App />
  </MemoryRouter>
);
```

`MemoryRouter` 는 브라우저 주소창을 쓰지 않고 메모리 안에서만 경로를 관리하는 라우터입니다. 테스트 환경에는 실제 주소창이 없으므로 이것을 씁니다. 초기 경로도 지정할 수 있습니다.

```jsx
<MemoryRouter initialEntries={['/detail/fruit/1']}>
```

## 실제로 써 볼 만한 테스트

이 저장소의 코드로 작성할 수 있는 테스트 예입니다.

### 순수 함수 테스트

가장 쉽게 시작할 수 있는 대상은 React 와 무관한 함수입니다.

```js
// project3/src/util.test.js
import { getFormattedDate } from './util';

test('한 자리 월과 일에 0 을 붙인다', () => {
  expect(getFormattedDate(new Date(2025, 0, 5))).toBe('2025-01-05');
});

test('두 자리 월과 일은 그대로 둔다', () => {
  expect(getFormattedDate(new Date(2025, 11, 25))).toBe('2025-12-25');
});
```

`new Date(2025, 0, 5)` 의 두 번째 인자가 `0` 인 것에 주의하십시오. 자바스크립트의 `Date` 는 월을 0 부터 셉니다. `getFormattedDate` 안에서 `getMonth() + 1` 을 하는 이유가 그것입니다.

### reducer 테스트

`useReducer` 의 `reducer` 도 순수 함수이므로 컴포넌트 없이 직접 테스트할 수 있습니다. `useReducer` 를 쓰는 실질적인 이점 중 하나입니다.

```js
// project2-2 의 reducer 를 별도 파일로 분리했다고 가정합니다
import { reducer } from './reducer';

test('CREATE 는 새 항목을 맨 앞에 추가한다', () => {
  const state = [{ id: 1, content: '기존', isDone: false }];
  const newItem = { id: 2, content: '새 항목', isDone: false };

  const result = reducer(state, { type: 'CREATE', newItem });

  expect(result).toHaveLength(2);
  expect(result[0]).toEqual(newItem);
  expect(state).toHaveLength(1);   // 원본이 바뀌지 않았습니다
});

test('DELETE 는 해당 id 의 항목만 제거한다', () => {
  const state = [{ id: 1 }, { id: 2 }, { id: 3 }];

  const result = reducer(state, { type: 'DELETE', id: 2 });

  expect(result.map(it => it.id)).toEqual([1, 3]);
});
```

마지막에서 두 번째 줄의 `expect(state).toHaveLength(1)` 이 중요합니다. reducer 가 원본 배열을 수정하지 않았는지 확인하는 단언문이며, 상태 불변성을 깨뜨리는 실수를 잡아 줍니다.

### 컴포넌트 상호작용 테스트

```jsx
// project2-2/src/component/TodoEditor.test.jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { TodoContext } from '../App';
import TodoEditor from './TodoEditor';

test('입력 후 추가 버튼을 누르면 onCreate 가 입력값으로 호출된다', async () => {
  const onCreate = jest.fn();

  render(
    <TodoContext.Provider value={{ onCreate }}>
      <TodoEditor />
    </TodoContext.Provider>
  );

  await userEvent.type(screen.getByPlaceholderText('새로운 Todo...'), '운동하기');
  await userEvent.click(screen.getByRole('button', { name: '추가' }));

  expect(onCreate).toHaveBeenCalledWith('운동하기');
});

test('빈 입력으로 추가를 누르면 onCreate 가 호출되지 않는다', async () => {
  const onCreate = jest.fn();

  render(
    <TodoContext.Provider value={{ onCreate }}>
      <TodoEditor />
    </TodoContext.Provider>
  );

  await userEvent.click(screen.getByRole('button', { name: '추가' }));

  expect(onCreate).not.toHaveBeenCalled();
});
```

`jest.fn()` 은 호출 여부와 인자를 기록하는 가짜 함수입니다. 부모가 넘겨주는 콜백을 이것으로 대체하면, 자식 컴포넌트가 그 콜백을 올바르게 호출하는지 확인할 수 있습니다.

Context 를 쓰는 컴포넌트는 테스트에서도 `Provider` 로 감싸야 합니다. 감싸지 않으면 `useContext` 가 `undefined` 를 반환하고, 구조 분해 시점에 오류가 납니다.

## userEvent 와 fireEvent

Testing Library 에는 이벤트를 발생시키는 방법이 두 가지 있습니다.

```jsx
// fireEvent — 이벤트 하나를 직접 발생시킵니다
fireEvent.change(input, { target: { value: '운동하기' } });

// userEvent — 실제 사용자의 조작 순서를 모방합니다
await userEvent.type(input, '운동하기');
```

`userEvent.type` 은 포커스 이동, 키를 누르고 떼는 이벤트, 각 글자마다의 입력 이벤트를 순서대로 발생시킵니다. `fireEvent.change` 는 값이 한 번에 바뀐 것으로 처리합니다.

`project2-2/src/component/TodoEditor.jsx` 는 `onKeyDown` 으로 Enter 키를 처리하는데, 이런 동작은 `fireEvent.change` 로는 검증되지 않습니다. 실제 키 입력을 모방하는 `userEvent` 가 필요합니다.

설치된 버전은 13.5.0 입니다. 14 버전부터는 `userEvent.setup()` 을 먼저 호출하는 방식으로 API 가 바뀌었으므로, 최신 문서의 예제를 그대로 복사하면 동작하지 않을 수 있습니다.

```jsx
// v14 이상의 형태
const user = userEvent.setup();
await user.click(button);

// v13 의 형태 — 이 저장소에 설치된 버전
await userEvent.click(button);
```

## Vite 프로젝트의 테스트

`project2` 계열에는 테스트 설정이 없습니다. Vite 는 Jest 를 포함하지 않으므로 별도로 설치해야 하며, Vite 환경에서는 Vitest 가 권장됩니다.

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom
```

```js
// vite.config.js
export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',      // 브라우저 DOM API 를 Node 에서 흉내 냅니다
    globals: true,             // describe, test, expect 를 import 없이 씁니다
    setupFiles: './src/setupTests.js',
  },
})
```

Vitest 는 Jest 와 API 가 거의 같으므로, 위에 적은 테스트 코드를 대부분 그대로 쓸 수 있습니다. 차이는 `jest.fn()` 이 `vi.fn()` 이 된다는 점 정도입니다. Vite 의 설정과 변환 과정을 그대로 재사용하므로, 별도의 Babel 설정 없이 동작한다는 것이 장점입니다.

## 테스트를 어디부터 작성할지

실습 단계에서 모든 것을 테스트할 필요는 없습니다. 투자 대비 효과가 큰 순서는 다음과 같습니다.

1. **순수 함수** — `getFormattedDate`, `reducer` 처럼 입력과 출력이 분명한 함수. 작성 비용이 가장 낮습니다.
2. **조건 분기가 있는 컴포넌트** — `Detail.js` 의 "잘못된 접근" 과 "존재하지 않는 상품" 분기처럼, 직접 확인하기 번거로운 경로.
3. **사용자 흐름** — 장바구니에 담고 수량을 바꾸고 삭제하는 일련의 과정.

반대로 단순히 props 를 받아 표시만 하는 컴포넌트는 테스트의 효과가 낮습니다. 그런 컴포넌트가 깨지는 경우는 대부분 화면을 열어 보면 바로 보입니다.

## 다음에 읽을 페이지

- [성능 최적화와 web-vitals](Performance-and-Web-Vitals) — 코드 품질을 숫자로 확인하는 다른 방법입니다.
- [자주 겪는 문제와 해결](Troubleshooting) — 기본 테스트가 실패하는 원인을 포함합니다.
