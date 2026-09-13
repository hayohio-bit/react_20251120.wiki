# react_20251120 위키

이 위키는 저장소 `hayohio-bit/react_20251120` 에서 실제로 사용한 기술 스택을 정리하고, 각 기술을 학습할 때 필요한 배경 지식과 코드 예시를 모아 둔 문서입니다. 저장소의 실습 프로젝트(`chapter4`, `chapter5`, `project1`, `project1-1`, `project2`, `project2-1`, `project2-2`, `project3`, `shop`)에 들어 있는 코드를 근거로 작성했습니다.

## 이 위키와 저장소 README 의 관계

| 문서 | 다루는 내용 |
|------|------------|
| 저장소 루트의 `README.md` | React 문법 전반을 정리한 개념 교재입니다. JSX, 컴포넌트, Hooks, 라우팅 등을 문법 중심으로 설명합니다. |
| 이 위키 | 저장소가 실제로 설치하고 실행한 패키지와 버전을 기준으로, 각 기술이 무엇을 해결하는지와 저장소 코드에서 어떻게 쓰였는지를 설명합니다. |

두 문서는 중복되지 않도록 역할을 나누었습니다. 문법을 처음 익힐 때는 `README.md` 를 보고, 특정 도구나 라이브러리가 왜 필요한지 알고 싶을 때는 이 위키를 봅니다.

## 빠른 요약: 이 저장소의 기술 스택

| 구분 | 사용한 기술 | 버전 | 적용된 프로젝트 |
|------|------------|------|----------------|
| UI 라이브러리 | React, React DOM | 19.2.0 (shop 은 19.2.1) | 전체 |
| 빌드 도구 A | Create React App (`react-scripts`) | 5.0.1 | chapter4, chapter5, project1, project1-1, project3, shop |
| 빌드 도구 B | Vite | 7.2.4 | project2-1, project2-2 |
| 빌드 도구 B' | rolldown-vite (npm 별칭으로 대체 설치) | 7.2.5 | project2 |
| React 플러그인 | `@vitejs/plugin-react` | 5.1.1 | project2, project2-1, project2-2 |
| 정적 검사 | ESLint (플랫 설정), `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` | 9.39.1 / 7.0.1 / 0.4.24 | project2, project2-2 |
| 라우팅 | `react-router-dom` | 7.9.6 (project3), 6.30.2 (shop) | project3, shop |
| HTTP 통신 | `axios` | 1.13.2 | shop |
| UI 프레임워크 | `bootstrap`, `react-bootstrap` | 5.3.8 / 2.10.10 | shop |
| 테스트 | `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/dom`, `@testing-library/user-event` | 16.3.0 / 6.9.1 / 10.4.1 / 13.5.0 | CRA 기반 프로젝트 전체 |
| 성능 측정 | `web-vitals` | 2.1.4 | CRA 기반 프로젝트 전체 |
| 배포 | `gh-pages` 스크립트 + GitHub Pages | 스크립트만 선언됨 | shop |

버전별 상세 내역과 프로젝트별 대응표는 [기술 스택 개요](Tech-Stack-Overview) 에 있습니다.

## 학습 순서

아래 순서대로 읽으면 저장소의 커밋 순서와 같은 흐름으로 학습할 수 있습니다.

1. [기술 스택 개요](Tech-Stack-Overview) — 저장소에 설치된 패키지를 전부 확인합니다.
2. [React 19 핵심 개념](React-19-Core) — 렌더링 진입점, JSX, 컴포넌트, props 와 state 를 다룹니다.
3. [React Hooks 정리](React-Hooks) — `useState` 부터 `useReducer` 까지 저장소 코드로 확인합니다.
4. [상태 관리 패턴의 발전 과정](State-Management) — props 전달에서 Context 까지 이어지는 단계를 설명합니다.
5. [Create React App 과 react-scripts](Create-React-App) — CRA 프로젝트의 구조와 제약을 설명합니다.
6. [Vite 와 Rolldown](Vite-and-Rolldown) — Vite 개발 서버가 빠른 이유와 rolldown-vite 의 위치를 설명합니다.
7. [ESLint 플랫 설정](ESLint-Flat-Config) — `eslint.config.js` 의 각 줄이 무엇을 하는지 설명합니다.
8. [React Router](React-Router) — v6 와 v7 을 함께 다룹니다.
9. [axios 와 데이터 통신](Axios-and-Data-Fetching) — 비동기 요청과 오류 처리 방법을 설명합니다.
10. [Bootstrap 과 스타일링](Bootstrap-and-Styling) — CSS 적용 방식 네 가지를 비교합니다.
11. [테스트 도구](Testing) — Testing Library 와 Jest 의 역할을 구분합니다.
12. [성능 최적화와 web-vitals](Performance-and-Web-Vitals) — 측정 지표와 최적화 Hook 을 연결합니다.
13. [GitHub Pages 배포](Deployment-GitHub-Pages) — 정적 배포 시 라우팅이 깨지는 원인과 대응을 설명합니다.
14. [프로젝트별 학습 노트](Project-Notes) — 각 실습에서 새로 등장한 개념을 정리합니다.
15. [자주 겪는 문제와 해결](Troubleshooting) — 저장소 코드에서 실제로 확인된 오류를 포함합니다.
16. [용어집](Glossary) — 위키 전체에서 쓰는 용어를 정의합니다.
17. [학습 로드맵과 참고 자료](Learning-Roadmap) — 다음 단계로 무엇을 배울지 제시합니다.

## 저장소 실행 방법

프로젝트마다 빌드 도구가 다르므로 실행 명령도 다릅니다.

```bash
# Create React App 기반 (chapter4, chapter5, project1, project1-1, project3, shop)
cd shop
npm install
npm start          # http://localhost:3000

# Vite 기반 (project2, project2-1, project2-2)
cd project2-2
npm install
npm run dev        # http://localhost:5173
```

각 명령이 내부에서 무엇을 실행하는지는 [Create React App 과 react-scripts](Create-React-App) 와 [Vite 와 Rolldown](Vite-and-Rolldown) 에서 설명합니다.
