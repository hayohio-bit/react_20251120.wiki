# Bootstrap 과 스타일링

`shop` 은 Bootstrap 5 와 react-bootstrap 을 사용합니다. 나머지 프로젝트는 일반 CSS 파일만 사용합니다.

## 이 저장소가 쓰는 스타일링 방식

| 방식 | 사용처 | 예 |
|------|--------|-----|
| CSS 파일 import | 전 프로젝트 | `import './App.css'` |
| 인라인 style 속성 | `shop`, `project3` | `style={{ marginTop: "30px" }}` |
| Bootstrap 클래스 | `shop` | `className="col-md-4"` |
| react-bootstrap 컴포넌트 | `shop` | `<Navbar bg="dark" variant="dark">` |

네 가지가 한 파일 안에 섞여 있는 경우도 있습니다. `shop/src/App.js` 가 그 예입니다.

## 1. CSS 파일 import

```jsx
// project2-2/src/component/TodoItem.jsx
import "./TodoItem.css";
```

빌드 도구가 이 `import` 를 보고 CSS 파일을 번들에 포함시킵니다. 자바스크립트에서 CSS 를 가져오는 것은 표준 문법이 아니지만, Webpack 과 Vite 가 이 형태를 지원합니다.

주의할 점은 **스코프가 없다** 는 것입니다. 어느 파일에서 import 하든 규칙은 문서 전체에 적용됩니다. `TodoItem.css` 에 `.title` 이라는 선택자를 쓰고 다른 컴포넌트의 CSS 에도 `.title` 이 있으면, 나중에 로드된 쪽이 이깁니다.

이 저장소는 컴포넌트 이름을 클래스명 접두사로 써서 충돌을 피합니다.

```css
/* TodoItem.css */
.TodoItem { /* ... */ }
.TodoItem .title_col { /* ... */ }
```

이 방식을 규칙으로 굳힌 것이 BEM 같은 명명 규칙이고, 도구로 자동화한 것이 CSS Modules 입니다.

### CSS Modules

파일명을 `Button.module.css` 로 지으면 빌드 도구가 클래스명을 자동으로 고유하게 바꿔 줍니다. CRA 와 Vite 모두 별도 설정 없이 지원합니다.

```css
/* Button.module.css */
.primary { background: #0d6efd; color: white; }
```

```jsx
import styles from './Button.module.css';

<button className={styles.primary}>확인</button>
// 실제 DOM: <button class="Button_primary__x7f2k">확인</button>
```

이름 충돌을 도구가 막아 주므로 접두사를 직접 붙일 필요가 없습니다. 이 저장소에는 아직 적용하지 않았습니다.

## 2. 인라인 style 속성

```jsx
// shop/src/components/Products.js
<img src={...} style={{ width: "100%", maxWidth: "250px", height: "auto" }} alt={title} />
```

중괄호가 두 겹인 이유는 바깥쪽이 JSX 표현식 표시이고 안쪽이 자바스크립트 객체 리터럴이기 때문입니다.

속성명은 camelCase 로 씁니다. `margin-top` 이 아니라 `marginTop` 입니다. 자바스크립트의 식별자에는 하이픈을 쓸 수 없기 때문입니다.

값은 문자열로 씁니다. 숫자만 쓰면 React 가 `px` 를 붙여 주지만, 명시적으로 단위를 적는 편이 읽기 쉽습니다.

```jsx
style={{ width: 250 }}      // width: 250px 로 해석됩니다
style={{ width: "250px" }}  // 의도가 분명합니다
style={{ zIndex: 10 }}      // 단위가 없는 속성은 숫자를 그대로 씁니다
```

### 인라인 스타일의 한계

인라인 스타일로는 표현할 수 없는 것이 있습니다.

- `:hover`, `:focus` 같은 가상 클래스
- `::before`, `::after` 같은 가상 요소
- `@media` 반응형 질의
- `@keyframes` 애니메이션

값이 상태에 따라 달라지는 경우에만 인라인 스타일을 쓰고, 나머지는 CSS 클래스로 두는 것이 원칙입니다.

```jsx
// 상태에 따라 값이 달라지므로 인라인이 적절합니다
<span style={{ textDecoration: todo.done ? 'line-through' : 'none' }}>

// 고정된 값이므로 CSS 클래스가 적절합니다
<div style={{ marginTop: "30px" }}>       // → className="mt-4"
```

`shop/src/App.js` 에는 고정값 인라인 스타일이 많습니다. 입력란 스타일 여덟 줄이 JSX 안에 들어 있어 구조를 읽기 어렵게 만듭니다. 이런 부분은 CSS 클래스나 Bootstrap 유틸리티 클래스로 옮기는 것이 개선 방향입니다.

## 3. Bootstrap 클래스

Bootstrap 은 미리 정의된 CSS 클래스 모음입니다. `shop` 이 쓰는 것은 두 종류입니다.

### 그리드 시스템

```jsx
// shop/src/App.js
<div className="container">
  <div className="row">
    <div className="col-md-6">검색 인풋</div>
    <div className="col-md-6">정렬 드롭다운</div>
  </div>
</div>
```

Bootstrap 의 그리드는 가로를 12 칸으로 나눕니다. `col-md-6` 은 "중간 크기 화면 이상에서 6 칸(절반) 을 차지한다" 는 뜻입니다. 그보다 작은 화면에서는 각 칸이 한 줄을 통째로 차지하므로, 모바일에서는 세로로 쌓입니다.

| 클래스 | 적용되는 최소 화면 폭 |
|--------|---------------------|
| `col-` | 모든 화면 |
| `col-sm-` | 576px |
| `col-md-` | 768px |
| `col-lg-` | 992px |
| `col-xl-` | 1200px |

`shop/src/App.js` 의 상품 목록은 `col-md-4` 를 씁니다. 12 ÷ 4 = 3 이므로 한 줄에 상품 세 개가 배치되고, 768px 미만에서는 한 줄에 하나씩 쌓입니다.

`container` → `row` → `col-*` 순서를 지켜야 합니다. `row` 는 좌우에 음수 여백을 주고 `col-*` 은 양수 여백을 주어 서로 상쇄되는 구조라서, 중간 단계를 건너뛰면 정렬이 어긋납니다.

### 유틸리티 클래스

```jsx
<div className='container mt-5'>   // margin-top 을 3rem 만큼 줍니다
<h5 className="pt-5">              // padding-top 을 3rem 만큼 줍니다
```

한 가지 속성만 적용하는 짧은 클래스입니다. 이름 규칙은 `{속성}{방향}-{크기}` 입니다.

| 부분 | 값 |
|------|-----|
| 속성 | `m` (margin), `p` (padding) |
| 방향 | `t` 위, `b` 아래, `s` 왼쪽, `e` 오른쪽, `x` 좌우, `y` 상하, 생략 시 전체 |
| 크기 | `0`, `1`(0.25rem), `2`(0.5rem), `3`(1rem), `4`(1.5rem), `5`(3rem), `auto` |

`shop/src/App.js` 의 `style={{ marginTop: "30px" }}` 는 `className="mt-4"`(1.5rem ≈ 24px) 나 `className="mt-5"`(3rem = 48px) 로 대체할 수 있습니다. 값이 정확히 같지는 않지만, 여백 크기를 일정한 단계로 통일한다는 점이 유틸리티 클래스의 목적입니다.

## 4. react-bootstrap 컴포넌트

`react-bootstrap` 은 Bootstrap 의 디자인과 동작을 React 컴포넌트로 다시 구현한 패키지입니다.

```jsx
// shop/src/App.js
import Container from "react-bootstrap/Container";
import Navbar from "react-bootstrap/Navbar";
import { Button, Nav } from "react-bootstrap";

<Navbar bg="dark" variant="dark">
  <Container>
    <Navbar.Brand onClick={() => navigate("/")}>과일농장</Navbar.Brand>
    <Nav className="me-auto">
      <Nav.Link onClick={() => navigate("/")}>홈으로</Nav.Link>
    </Nav>
  </Container>
</Navbar>
```

### Bootstrap 클래스와 react-bootstrap 컴포넌트의 차이

원래의 Bootstrap 은 드롭다운이나 모달 같은 동작을 jQuery 로 구현했습니다. jQuery 는 DOM 을 직접 조작하는데, React 도 같은 DOM 을 관리하므로 둘이 충돌합니다. React 가 화면을 다시 그리면서 jQuery 가 만든 변경을 지워 버리는 문제가 생깁니다.

`react-bootstrap` 은 그 동작을 React 의 state 로 다시 구현했습니다. 그래서 jQuery 없이 동작하고 React 와 충돌하지 않습니다.

| 항목 | Bootstrap 클래스 | react-bootstrap 컴포넌트 |
|------|-----------------|------------------------|
| 사용 형태 | `className="btn btn-primary"` | `<Button variant="primary">` |
| 정적인 스타일 | 적합합니다 | 적합합니다 |
| 열고 닫는 동작 | jQuery 가 필요합니다 | React state 로 처리합니다 |
| 오타 검출 | 없습니다 (조용히 무시됩니다) | 편집기가 속성명을 검사합니다 |

`shop/src/components/Detail.js` 에는 두 방식이 함께 나타납니다.

```jsx
<button className="btn btn-primary" onClick={() => onAddToCart(item, type)}>
  장바구니 담기
</button>

<Link to="/cart">
  <Button variant="outline-success">주문상품 확인하기</Button>
</Link>
```

동작이 같으므로 어느 쪽을 써도 되지만, 한 프로젝트 안에서는 하나로 통일하는 편이 읽기 쉽습니다.

## shop 의 Bootstrap CSS 로드 방식

`shop` 은 Bootstrap 의 CSS 를 npm 패키지가 아니라 CDN 에서 가져옵니다.

```html
<!-- shop/public/index.html -->
<link
  rel="stylesheet"
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.5/dist/css/bootstrap.min.css"
  integrity="sha384-SgOJa3DmI69IUzQ2PVdRZhwQ+dy64/BUtbMJw1MZ8t5HZApcHrRKUc4W0kG879m7"
  crossorigin="anonymous"
/>
```

이 때문에 `package.json` 에 선언된 `bootstrap` 패키지(5.3.8) 는 실제로 쓰이지 않습니다. 소스 어디에서도 `import 'bootstrap/dist/css/bootstrap.min.css'` 를 호출하지 않기 때문입니다. 화면에 적용되는 것은 CDN 의 5.3.5 버전입니다.

두 방식의 차이는 다음과 같습니다.

| 항목 | CDN 링크 | npm 패키지 import |
|------|---------|------------------|
| 네트워크 | 외부 서버에 매번 요청합니다 | 자체 번들에 포함됩니다 |
| 오프라인 | 스타일이 적용되지 않습니다 | 정상 동작합니다 |
| 버전 관리 | HTML 의 문자열로 관리합니다 | `package.json` 과 잠금 파일로 관리합니다 |
| 미사용 CSS 제거 | 불가능합니다 | 빌드 도구가 처리할 수 있습니다 |

`integrity` 속성은 내려받은 파일의 해시를 검증하는 장치입니다. CDN 이 변조된 파일을 응답하면 브라우저가 적용을 거부합니다. CDN 을 쓸 때는 이 속성을 반드시 넣어야 하며, `shop` 은 넣었습니다.

정리하려면 둘 중 하나를 택해야 합니다.

```jsx
// 방법 A: npm 패키지를 사용합니다. index.html 의 link 태그를 지웁니다.
// shop/src/index.js
import 'bootstrap/dist/css/bootstrap.min.css';
```

```
방법 B: CDN 을 유지합니다. package.json 에서 bootstrap 의존성을 제거합니다.
```

권장은 방법 A 입니다. 버전이 `package-lock.json` 으로 고정되고, 외부 서버 장애의 영향을 받지 않습니다.

참고로 `react-bootstrap` 은 CSS 를 포함하지 않습니다. 컴포넌트가 `className="btn btn-primary"` 같은 클래스를 붙여 줄 뿐이고, 그 클래스의 스타일은 Bootstrap CSS 가 제공해야 합니다. 두 패키지를 함께 써야 하는 이유가 이것입니다.

## 다른 스타일링 방식

이 저장소에는 없지만 React 생태계에서 널리 쓰이는 방식입니다.

| 방식 | 특징 | 적합한 상황 |
|------|------|------------|
| CSS Modules | 빌드 도구가 클래스명을 고유하게 만듭니다. 추가 설치가 필요 없습니다. | 일반 CSS 를 쓰되 충돌만 막고 싶을 때 |
| Tailwind CSS | 유틸리티 클래스를 조합해 스타일을 만듭니다. | 디자인 시스템을 클래스 단위로 통일할 때 |
| styled-components / Emotion | 자바스크립트 안에서 CSS 를 작성하고 컴포넌트를 만듭니다. props 로 스타일을 바꿀 수 있습니다. | 상태에 따라 스타일이 크게 달라질 때 |
| MUI, Chakra UI 등 | 완성된 컴포넌트 모음을 제공합니다. | 관리자 화면처럼 빠른 구현이 중요할 때 |

Bootstrap 다음 단계로는 Tailwind CSS 를 익히는 경우가 많습니다. 둘 다 유틸리티 클래스를 쓰지만, Bootstrap 은 완성된 컴포넌트 디자인을 함께 제공하고 Tailwind 는 원자 단위 클래스만 제공한다는 차이가 있습니다.

## 다음에 읽을 페이지

- [프로젝트별 학습 노트](Project-Notes) — `shop` 의 화면 구성을 컴포넌트 단위로 정리했습니다.
- [자주 겪는 문제와 해결](Troubleshooting) — 스타일이 적용되지 않을 때 확인할 항목을 정리했습니다.
