# 성능 최적화와 web-vitals

CRA 프로젝트에는 `web-vitals` 2.1.4 와 `src/reportWebVitals.js` 가 함께 생성됩니다. 이 페이지는 그 지표가 무엇을 재는지와, React 에서 성능을 개선하는 방법을 정리합니다.

## reportWebVitals.js

```js
// shop/src/reportWebVitals.js
const reportWebVitals = onPerfEntry => {
  if (onPerfEntry && onPerfEntry instanceof Function) {
    import('web-vitals').then(({ getCLS, getFID, getFCP, getLCP, getTTFB }) => {
      getCLS(onPerfEntry);
      getFID(onPerfEntry);
      getFCP(onPerfEntry);
      getLCP(onPerfEntry);
      getTTFB(onPerfEntry);
    });
  }
};

export default reportWebVitals;
```

`import('web-vitals')` 는 동적 import 입니다. 파일 상단의 정적 `import` 와 달리, 이 코드가 실행되는 시점에 해당 모듈을 내려받습니다. 빌드 도구는 동적 import 대상을 별도 파일로 분리하므로, 성능 측정을 쓰지 않으면 그 코드는 아예 내려받지 않습니다.

`onPerfEntry` 는 측정 결과를 받을 콜백입니다. 넘기지 않으면 `if` 조건이 거짓이 되어 아무 일도 하지 않습니다.

### 저장소에서의 사용 상태

| 프로젝트 | `reportWebVitals.js` | `index.js` 에서 호출 |
|----------|---------------------|---------------------|
| `chapter4` | 있습니다 | `reportWebVitals()` 를 인자 없이 호출합니다 |
| `shop` | 있습니다 | 호출하지 않습니다 |
| `project3` | 없습니다 | — |

`chapter4` 처럼 인자 없이 호출하면 `onPerfEntry` 가 `undefined` 이므로 측정이 수행되지 않습니다. 실제로 값을 보려면 콜백을 넘겨야 합니다.

```js
// 콘솔에 출력합니다
reportWebVitals(console.log);

// 분석 서버로 보냅니다
reportWebVitals((metric) => {
  navigator.sendBeacon('/analytics', JSON.stringify(metric));
});
```

`navigator.sendBeacon` 은 페이지를 떠나는 순간에도 전송을 보장하는 API 입니다. 성능 지표는 사용자가 페이지를 떠날 때 확정되는 경우가 많아 이 방식을 씁니다.

## 각 지표의 의미

| 약어 | 이름 | 재는 것 |
|------|------|--------|
| TTFB | Time to First Byte | 요청을 보낸 뒤 서버 응답의 첫 바이트가 도착할 때까지의 시간 |
| FCP | First Contentful Paint | 텍스트나 이미지가 처음으로 화면에 나타날 때까지의 시간 |
| LCP | Largest Contentful Paint | 화면에서 가장 큰 콘텐츠 요소가 그려질 때까지의 시간 |
| CLS | Cumulative Layout Shift | 이미 표시된 요소가 예고 없이 움직인 정도를 누적한 값 |
| FID | First Input Delay | 사용자의 첫 조작에 브라우저가 반응을 시작하기까지의 지연 |

### LCP: 화면이 "떴다" 고 느끼는 시점

사용자는 페이지의 모든 요소가 아니라 주요 콘텐츠가 보이는 순간을 기준으로 "로딩이 끝났다" 고 인식합니다. LCP 는 그 순간을 가장 큰 요소가 그려진 시점으로 근사합니다. `shop` 이라면 상단의 슬라이더 이미지가 LCP 요소일 가능성이 높습니다.

권장 기준은 2.5 초 이내이고, 4 초를 넘으면 나쁨으로 분류됩니다.

### CLS: 화면이 갑자기 움직이는 문제

버튼을 누르려는 순간 위쪽에 이미지가 로드되면서 내용이 밀려 내려가면, 의도하지 않은 곳을 누르게 됩니다. CLS 는 이런 이동의 크기와 영향 범위를 곱해 누적한 값입니다.

권장 기준은 0.1 이하이고, 0.25 를 넘으면 나쁨입니다.

가장 흔한 원인은 크기를 지정하지 않은 이미지입니다. 브라우저는 이미지를 다 받기 전에는 크기를 알 수 없으므로 공간을 비워 두지 않고, 로드가 끝나면 그만큼 아래 내용을 밀어냅니다.

```jsx
// shop/src/components/Products.js 의 현재 코드
<img src={...} style={{ width: "100%", maxWidth: "250px", height: "auto" }} alt={title} />
```

`height: "auto"` 는 이미지의 원본 비율에 따라 높이가 결정된다는 뜻이므로, 로드 전에는 높이가 0 입니다. `width` 와 `height` 속성을 함께 지정하면 브라우저가 비율을 미리 계산해 공간을 확보합니다.

```jsx
<img src={...} width={250} height={250} style={{ width: "100%", height: "auto" }} alt={title} />
```

### FID 는 INP 로 대체되었습니다

FID 는 첫 조작에 대한 반응 시작까지의 지연만 재기 때문에, 조작 이후 화면이 실제로 갱신되기까지 걸린 시간은 반영하지 못합니다. 그래서 Google 은 INP(Interaction to Next Paint) 를 새 지표로 도입했습니다. INP 는 페이지 전체 수명 동안의 모든 조작을 대상으로, 조작부터 다음 화면 갱신까지의 시간을 측정합니다.

`web-vitals` 라이브러리의 버전별 변화는 아래와 같습니다.

| 버전 | 변화 |
|------|------|
| 2.x | `getCLS`, `getFID`, `getFCP`, `getLCP`, `getTTFB` — 이 저장소가 쓰는 버전입니다 |
| 3.x | `getXXX` 가 `onXXX` 로 바뀌고 `getXXX` 는 지원 중단으로 표시되었습니다. `onINP` 가 추가되었습니다 |
| 4.x | 지원 중단된 `getXXX` 함수들이 제거되었습니다 |
| 5.x | FID 와 `onFID` 가 제거되었습니다 |

최신 버전으로 올린다면 아래 형태가 됩니다.

```js
import { onCLS, onINP, onLCP, onFCP, onTTFB } from 'web-vitals';

const reportWebVitals = (onPerfEntry) => {
  if (typeof onPerfEntry !== 'function') return;
  onCLS(onPerfEntry);
  onINP(onPerfEntry);
  onLCP(onPerfEntry);
  onFCP(onPerfEntry);
  onTTFB(onPerfEntry);
};
```

라이브러리는 기준값도 함께 제공합니다.

```js
import { CLSThresholds, INPThresholds, LCPThresholds } from 'web-vitals';
// CLSThresholds → [0.1, 0.25]
// INPThresholds → [200, 500]   (밀리초)
// LCPThresholds → [2500, 4000] (밀리초)
```

첫 값 이하면 좋음, 두 값 사이면 개선 필요, 두 번째 값을 넘으면 나쁨입니다.

## React 애플리케이션의 성능 개선 방법

성능 문제는 두 종류로 나뉩니다. 처음 화면이 나타나기까지의 문제와, 화면이 나타난 뒤 조작에 반응하는 속도의 문제입니다.

### 초기 로딩 개선: 코드 분할

기본 빌드는 모든 화면의 코드를 하나의 자바스크립트 파일로 묶습니다. 첫 화면만 보려는 사용자도 게시판과 장바구니 코드를 전부 내려받게 됩니다.

`React.lazy` 와 `Suspense` 로 화면 단위로 분리할 수 있습니다.

```jsx
import { lazy, Suspense } from 'react';
import { Routes, Route } from 'react-router-dom';

// 모듈 최상위에서 호출해야 합니다
const Board = lazy(() => import('./components/Board'));
const Cart = lazy(() => import('./components/Cart'));

function App() {
  return (
    <Suspense fallback={<div>불러오는 중입니다.</div>}>
      <Routes>
        <Route path="/board" element={<Board />} />
        <Route path="/cart" element={<Cart />} />
      </Routes>
    </Suspense>
  );
}
```

`lazy` 는 컴포넌트를 즉시 가져오지 않고, 그 컴포넌트가 처음 렌더링될 때 내려받습니다. 내려받는 동안 `Suspense` 의 `fallback` 이 표시됩니다.

`lazy` 호출을 컴포넌트 함수 안에 두면 안 됩니다. 리렌더링될 때마다 새 lazy 컴포넌트가 만들어져 매번 다시 내려받게 되고, `shop` 처럼 `v7_startTransition` 플래그를 켠 경우에는 호환되지 않습니다.

`shop/src/components/Board.js` 는 301 줄이고 첫 화면에서 쓰이지 않으므로 분리 대상으로 적합합니다.

### 리렌더링 줄이기: memo, useMemo, useCallback

부모가 리렌더링되면 자식도 기본적으로 함께 리렌더링됩니다. props 가 바뀌지 않았어도 마찬가지입니다.

`React.memo` 는 props 가 이전과 같으면 리렌더링을 건너뛰게 합니다.

```jsx
import { memo } from 'react';

const Products = memo(function Products({ id, title, price, imgUrl, content }) {
  // ...
});
```

비교는 얕은 비교(shallow comparison) 입니다. 각 prop 을 `Object.is` 로 하나씩 비교하며, 객체나 배열은 내용이 같아도 참조가 다르면 다른 값으로 봅니다.

여기서 문제가 생깁니다. 부모가 렌더링될 때마다 인라인 함수와 객체 리터럴이 새로 만들어지므로, `memo` 를 씌워도 매번 다른 props 로 판정됩니다.

```jsx
// memo 가 무력화되는 경우 — 렌더링마다 새 함수가 만들어집니다
<Products onClick={() => handleClick(id)} />

// useCallback 으로 참조를 유지합니다
const handleClick = useCallback((id) => { /* ... */ }, []);
<Products onClick={handleClick} />
```

`useMemo` 는 계산 결과를 보관합니다.

```jsx
// shop/src/App.js 의 검색 필터에 적용한다면
const filteredFruit = useMemo(
  () => fruit.filter((item) => item.title.toLowerCase().includes(input.toLowerCase())),
  [fruit, input]
);
```

### 최적화를 언제 적용할지

세 Hook 모두 비용이 있습니다. 이전 값을 보관할 메모리를 쓰고, 의존성을 비교하는 연산이 매 렌더링마다 추가됩니다. 목록이 열 개뿐인 화면에서는 최적화 비용이 절약하는 비용보다 큽니다.

적용 순서는 다음과 같습니다.

1. React DevTools Profiler 로 어느 컴포넌트가 얼마나 자주, 얼마나 오래 렌더링되는지 측정합니다.
2. 문제가 되는 컴포넌트를 특정합니다.
3. 그 컴포넌트에만 최적화를 적용합니다.
4. 다시 측정해서 개선되었는지 확인합니다.

측정 없이 모든 컴포넌트에 `memo` 를 씌우는 것은 코드만 복잡해지고 효과는 없는 경우가 많습니다.

이 저장소의 현재 규모에서는 최적화가 필요한 지점이 없습니다. `shop` 의 과일 목록은 아홉 개, 채소는 최대 아홉 개입니다.

### React Compiler

React 19 와 함께 개발 중인 컴파일러는 `useMemo` 와 `useCallback` 을 직접 쓰지 않아도 빌드 단계에서 같은 최적화를 자동으로 적용하는 것을 목표로 합니다. 도입되면 위 최적화의 상당 부분을 손으로 작성할 필요가 없어집니다. 이 저장소에는 적용하지 않았습니다.

## 이미지와 정적 자산

`shop/public/img/` 에는 상품 이미지가 20 개 이상 있습니다. 이미지는 대개 자바스크립트 번들보다 용량이 크므로, LCP 개선에서 가장 효과가 큰 대상입니다.

| 방법 | 효과 |
|------|------|
| WebP 나 AVIF 형식으로 변환 | 같은 화질에서 JPEG 보다 용량이 작습니다 |
| 실제 표시 크기에 맞게 축소 | `maxWidth: 250px` 로 표시하는데 원본이 2000px 이면 낭비입니다 |
| `loading="lazy"` 속성 | 화면 밖의 이미지를 스크롤 전까지 내려받지 않습니다 |
| `width` 와 `height` 지정 | CLS 를 줄입니다 |

```jsx
<img src={...} width={250} height={250} loading="lazy" alt={title} />
```

첫 화면에 바로 보이는 이미지에는 `loading="lazy"` 를 쓰지 않아야 합니다. 지연 로딩이 적용되면 LCP 가 오히려 늦어집니다.

## 번들 크기 확인

빌드 결과에 무엇이 얼마나 들어 있는지 확인하면 개선 지점을 찾을 수 있습니다.

```bash
# CRA: 빌드 후 출력되는 파일 크기 목록을 확인합니다
npm run build

# Vite: 시각화 플러그인을 설치해 구성 비율을 봅니다
npm install -D rollup-plugin-visualizer
```

`shop` 의 경우 Bootstrap CSS 를 CDN 으로 불러오므로 번들에 포함되지 않습니다. 대신 외부 요청이 하나 늘어나 TTFB 와 FCP 에 영향을 줍니다. 두 방식의 비교는 [Bootstrap 과 스타일링](Bootstrap-and-Styling) 에 있습니다.

## 다음에 읽을 페이지

- [GitHub Pages 배포](Deployment-GitHub-Pages) — 빌드 결과물을 실제로 배포하는 과정입니다.
- [React Hooks 정리](React-Hooks) — `useMemo` 와 `useCallback` 의 기본 사용법입니다.
