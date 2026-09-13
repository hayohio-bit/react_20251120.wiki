# 기술 스택 개요

이 페이지는 저장소에 커밋된 각 프로젝트의 `package.json` 을 근거로, 설치된 패키지와 버전을 그대로 정리한 문서입니다. 버전은 `package.json` 에 기록된 표기를 그대로 옮겼습니다.

## 프로젝트별 스택 대응표

| 프로젝트 | 빌드 도구 | React | 라우터 | 추가 라이브러리 |
|----------|----------|-------|--------|----------------|
| `chapter4` | react-scripts 5.0.1 | 19.2.0 | 없음 | Testing Library, web-vitals |
| `chapter5` | react-scripts 5.0.1 | 19.2.0 | 없음 | Testing Library, web-vitals |
| `project1` | react-scripts 5.0.1 | 19.2.0 | 없음 | Testing Library, web-vitals |
| `project1-1` | react-scripts 5.0.1 | 19.2.0 | 없음 | Testing Library, web-vitals |
| `project2` | rolldown-vite 7.2.5 (별칭 설치) | 19.2.0 | 없음 | ESLint 9 플랫 설정 |
| `project2-1` | Vite 7.2.4 | 19.2.0 | 없음 | 없음 (ESLint 설정 파일 없음) |
| `project2-2` | Vite 7.2.4 | 19.2.0 | 없음 | ESLint 9 플랫 설정 |
| `project3` | react-scripts 5.0.1 | 19.2.0 | react-router-dom 7.9.6 | Testing Library, web-vitals |
| `shop` | react-scripts 5.0.1 | 19.2.1 | react-router-dom 6.30.2 | axios 1.13.2, bootstrap 5.3.8, react-bootstrap 2.10.10 |

`project2-1` 의 `package.json` 에는 `lint` 스크립트와 ESLint 관련 devDependencies 가 선언되어 있지만, 저장소에 `project2-1/eslint.config.js` 파일이 커밋되어 있지 않습니다. 따라서 `npm run lint` 를 실행하면 설정 파일을 찾지 못해 실패합니다. 자세한 내용은 [자주 겪는 문제와 해결](Troubleshooting) 을 참고하십시오.

## 런타임 의존성

### react / react-dom (19.2.x)

`react` 는 컴포넌트를 정의하고 상태를 관리하는 핵심 패키지이고, `react-dom` 은 그 컴포넌트를 브라우저의 DOM(Document Object Model, 브라우저가 HTML 문서를 트리 구조 객체로 표현한 것) 에 반영하는 패키지입니다. 두 패키지를 나눈 이유는 React 의 렌더링 대상이 브라우저만이 아니기 때문입니다. React Native 는 `react-native` 라는 다른 렌더러를 사용하고, 서버 렌더링은 `react-dom/server` 를 사용합니다.

버전 19 에서 도입된 사항은 [React 19 핵심 개념](React-19-Core) 에서 다룹니다.

### react-router-dom (6.30.2, 7.9.6)

브라우저 주소창의 경로에 따라 다른 컴포넌트를 화면에 그리는 라이브러리입니다. 이 저장소는 두 메이저 버전을 함께 사용하고 있는데, `shop` 은 v6 을, `project3` 은 v7 을 사용합니다. 두 버전의 차이는 [React Router](React-Router) 에서 설명합니다.

### axios (1.13.2)

HTTP 요청을 보내는 라이브러리입니다. 브라우저에 내장된 `fetch` 로도 같은 일을 할 수 있지만, axios 는 JSON 변환과 오류 판정을 자동으로 처리합니다. `shop/src/App.js` 에서 원격 JSON 파일을 내려받는 데 사용했습니다. 자세한 비교는 [axios 와 데이터 통신](Axios-and-Data-Fetching) 에 있습니다.

### bootstrap (5.3.8) / react-bootstrap (2.10.10)

`bootstrap` 은 미리 만들어진 CSS 클래스 모음이고, `react-bootstrap` 은 그 디자인을 React 컴포넌트 형태로 제공하는 패키지입니다. `shop` 은 두 패키지를 함께 사용하여, 그리드 배치는 `className="col-md-4"` 같은 Bootstrap 클래스로 처리하고 내비게이션 바는 `<Navbar>` 컴포넌트로 처리합니다. 자세한 내용은 [Bootstrap 과 스타일링](Bootstrap-and-Styling) 에 있습니다.

### web-vitals (2.1.4)

사용자가 체감하는 성능을 숫자로 측정하는 라이브러리입니다. CRA 가 프로젝트를 생성할 때 `src/reportWebVitals.js` 와 함께 자동으로 설치합니다. 측정 지표의 의미는 [성능 최적화와 web-vitals](Performance-and-Web-Vitals) 에서 설명합니다.

## 개발 의존성

### react-scripts (5.0.1)

Create React App 이 사용하는 실행 도구입니다. 내부에 Webpack(모듈 번들러), Babel(최신 문법을 구형 브라우저용으로 변환하는 도구), ESLint, Jest 설정을 모두 담고 있어서, 프로젝트 쪽에는 설정 파일이 거의 남지 않습니다. 구조와 제약은 [Create React App 과 react-scripts](Create-React-App) 에서 다룹니다.

### vite (7.2.4) / rolldown-vite (7.2.5)

Vite 는 개발 서버와 프로덕션 빌드를 담당하는 도구입니다. `project2/package.json` 은 아래와 같이 `vite` 라는 이름에 `rolldown-vite` 패키지를 연결해 설치했습니다.

```json
{
  "devDependencies": {
    "vite": "npm:rolldown-vite@7.2.5"
  },
  "overrides": {
    "vite": "npm:rolldown-vite@7.2.5"
  }
}
```

이 표기법은 Vite 공식 문서가 안내하는 rolldown-vite 시험 사용 방법과 동일합니다. 동작 원리는 [Vite 와 Rolldown](Vite-and-Rolldown) 에서 설명합니다.

### @vitejs/plugin-react (5.1.1)

Vite 가 JSX 를 변환하고 개발 중 컴포넌트 상태를 유지한 채 화면만 갱신하는 Fast Refresh 를 제공하도록 하는 플러그인입니다. `vite.config.js` 에서 아래와 같이 등록합니다.

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})
```

### ESLint 계열 (eslint 9.39.1, @eslint/js, globals 16.5.0, eslint-plugin-react-hooks 7.0.1, eslint-plugin-react-refresh 0.4.24)

코드를 실행하지 않고 읽어서 오류 가능성과 규칙 위반을 찾아내는 정적 분석 도구와 그 플러그인입니다. ESLint 9 부터는 설정 파일 형식이 `eslint.config.js` 로 바뀌었는데, 이 형식을 플랫 설정(flat config) 이라고 부릅니다. 각 줄의 의미는 [ESLint 플랫 설정](ESLint-Flat-Config) 에서 설명합니다.

### @types/react, @types/react-dom (19.2.x)

TypeScript 타입 정의 파일입니다. 이 저장소의 Vite 프로젝트들은 `.jsx` 로 작성되어 있어 TypeScript 컴파일을 하지 않지만, 편집기가 자동 완성과 타입 힌트를 제공할 때 이 정의 파일을 읽습니다. Vite 의 React 템플릿이 기본으로 포함시키는 패키지입니다.

### Testing Library 계열

| 패키지 | 버전 | 역할 |
|--------|------|------|
| `@testing-library/react` | 16.3.0 | React 컴포넌트를 테스트 환경에서 렌더링합니다. |
| `@testing-library/dom` | 10.4.1 | 렌더링된 DOM 에서 요소를 찾는 질의 함수를 제공합니다. |
| `@testing-library/jest-dom` | 6.9.1 | `toBeInTheDocument` 같은 DOM 전용 단언문을 추가합니다. |
| `@testing-library/user-event` | 13.5.0 | 실제 사용자의 입력 순서를 모방한 이벤트를 발생시킵니다. |

테스트 실행기인 Jest 는 별도로 설치하지 않았습니다. `react-scripts` 안에 포함되어 있고 `npm test` 가 그것을 실행합니다. 자세한 내용은 [테스트 도구](Testing) 에 있습니다.

## 저장소에 포함된 보조 스크립트

저장소 루트에 `react.sh` 파일이 있습니다.

```bash
git add .
git commit -m "$(date '+%Y-%m-%d')"
git push
```

세 명령을 이어 실행하여 변경 내용을 그날 날짜를 메시지로 삼아 커밋하고 원격에 올립니다. `git add .` 는 작업 트리의 모든 변경을 한 번에 스테이지에 올리므로, 의도하지 않은 파일까지 커밋될 수 있습니다. 실습 저장소에서는 편리하지만, 협업 저장소에서는 변경한 경로를 직접 지정하는 방식을 권장합니다.

## 스택 선택의 배경

이 저장소는 학습 진행에 따라 도구를 바꾸어 가며 실습했습니다. 커밋 이력과 각 프로젝트의 설정을 보면 아래 순서를 따릅니다.

1. `chapter4`, `chapter5` 에서 CRA 로 React 문법의 최소 단위를 익힙니다.
2. `project1`, `project1-1` 에서 state 끌어올리기와 `useEffect` 를 익힙니다.
3. `project2` 계열에서 빌드 도구를 Vite 로 바꾸고 `useReducer` 와 Context 를 익힙니다.
4. `project3` 에서 다시 CRA 를 쓰면서 React Router 를 추가합니다.
5. `shop` 에서 라우팅, HTTP 통신, UI 프레임워크, 배포까지 묶어 하나의 애플리케이션을 만듭니다.

각 단계에서 새로 등장한 개념은 [프로젝트별 학습 노트](Project-Notes) 에 정리했습니다.
