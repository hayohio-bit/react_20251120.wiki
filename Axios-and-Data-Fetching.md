# axios 와 데이터 통신

`shop` 은 `axios` 1.13.2 로 원격 JSON 파일을 내려받습니다. 저장소에서 실제 네트워크 요청을 보내는 유일한 코드입니다.

## 저장소의 사용 지점

```jsx
// shop/src/App.js — 채소 목록을 3개씩 추가로 불러옵니다
const handleLoadMoreVeggie = async () => {
    try {
      if (veggieCount === 1) {
        const result = await axios.get(
          "https://raw.githubusercontent.com/hayohio-bit/react_20251120/main/shop/public/data/veggie2.json"
        );
        setVeggie([...veggie, ...result.data]);
        setVeggieCount(2);
      } else if (veggieCount === 2) {
        const result = await axios.get(
          "https://raw.githubusercontent.com/hayohio-bit/react_20251120/main/shop/public/data/veggie3.json"
        );
        setVeggie([...veggie, ...result.data]);
        setVeggieCount(3);
      } else if (veggieCount >= 3) {
        alert("더이상 상품이 없습니다.");
      }
    } catch (err) {
      console.error("데이터 로드 실패:", err);
      alert("데이터를 불러올 수 없습니다.");
    }
};
```

`raw.githubusercontent.com` 은 GitHub 저장소의 파일 원본을 그대로 제공하는 주소입니다. 별도의 서버 없이 JSON 파일을 API 처럼 쓰는 방법이며, 학습용 실습에서 자주 쓰입니다.

`veggieCount` 는 지금까지 몇 번 불러왔는지를 기록하는 상태입니다. 1 이면 아직 추가로 불러온 적이 없는 상태, 2 면 한 번 불러온 상태입니다. 세 번째 클릭부터는 더 불러올 파일이 없으므로 안내 메시지를 표시합니다.

## 비동기 처리의 구조

네트워크 요청은 응답이 언제 올지 알 수 없습니다. 자바스크립트는 단일 스레드로 동작하므로, 응답을 기다리며 멈춰 있으면 그동안 화면이 아무 반응도 하지 못합니다. 그래서 "요청을 보내고 즉시 다음 코드로 넘어간 뒤, 응답이 도착하면 그때 처리한다" 는 방식을 씁니다.

### Promise

`axios.get(url)` 은 응답을 반환하지 않고 Promise 객체를 반환합니다. Promise 는 "지금은 결과가 없지만 나중에 채워질 자리" 를 나타내는 객체이며, 세 가지 상태를 가집니다.

| 상태 | 의미 |
|------|------|
| pending | 아직 결과가 정해지지 않았습니다 |
| fulfilled | 성공했고 결과 값이 있습니다 |
| rejected | 실패했고 오류가 있습니다 |

### async / await

`await` 는 Promise 가 fulfilled 나 rejected 가 될 때까지 그 함수의 실행만 멈추는 문법입니다. 함수 바깥의 코드와 브라우저의 화면 갱신은 계속 진행됩니다.

`await` 를 쓰려면 함수 앞에 `async` 를 붙여야 합니다. `async` 함수는 항상 Promise 를 반환합니다.

```jsx
const handleLoadMoreVeggie = async () => {
  const result = await axios.get(url);   // 응답이 올 때까지 이 함수만 멈춥니다
  setVeggie([...veggie, ...result.data]);
};
```

`await` 없이 쓰면 `result` 에 Promise 객체 자체가 들어가고, `result.data` 는 `undefined` 가 됩니다.

### try / catch

Promise 가 rejected 가 되면 `await` 지점에서 예외가 던져집니다. `try...catch` 로 감싸지 않으면 그 예외가 처리되지 않은 채 남아 콘솔에 오류로 기록되고, 그 뒤의 코드는 실행되지 않습니다.

```jsx
try {
  const result = await axios.get(url);
  setVeggie([...veggie, ...result.data]);
} catch (err) {
  console.error("데이터 로드 실패:", err);
  alert("데이터를 불러올 수 없습니다.");
}
```

네트워크 요청은 실패할 수 있는 것이 정상입니다. 인터넷이 끊기거나, 주소가 바뀌었거나, 서버가 응답하지 않을 수 있습니다. 실패를 예외 상황이 아니라 처리해야 할 경우의 하나로 다루어야 합니다.

## axios 와 fetch 비교

`fetch` 는 브라우저에 내장되어 있어 설치가 필요 없습니다. 같은 요청을 두 방식으로 쓰면 아래와 같습니다.

```js
// axios
const result = await axios.get(url);
console.log(result.data);

// fetch
const response = await fetch(url);
if (!response.ok) {
  throw new Error(`HTTP ${response.status}`);
}
const data = await response.json();
console.log(data);
```

| 항목 | axios | fetch |
|------|-------|-------|
| 설치 | 별도 설치가 필요합니다 | 브라우저 내장 |
| JSON 변환 | 자동으로 처리하여 `response.data` 에 넣습니다 | `await response.json()` 을 직접 호출합니다 |
| 400·500 응답 | 예외를 던집니다 | 예외를 던지지 않습니다. `response.ok` 를 직접 확인해야 합니다 |
| 요청 취소 | `AbortController` 또는 내장 기능 | `AbortController` |
| 타임아웃 | `timeout` 옵션 | 직접 구현해야 합니다 |
| 공통 설정 | 인스턴스와 인터셉터로 지원합니다 | 직접 감싸는 함수를 만들어야 합니다 |

가장 중요한 차이는 세 번째 줄입니다. `fetch` 는 서버가 404 나 500 을 응답해도 "요청 자체는 성공했다" 고 보아 Promise 를 fulfilled 로 만듭니다. 네트워크 연결 자체가 실패한 경우에만 rejected 가 됩니다.

```js
// fetch 에서 흔히 빠뜨리는 검사
const response = await fetch('/api/users/999');
const data = await response.json();   // 404 응답의 본문을 JSON 으로 파싱하려다 실패합니다
```

axios 는 상태 코드가 2xx 범위를 벗어나면 예외를 던지므로 `try...catch` 하나로 처리할 수 있습니다.

## 컴포넌트가 처음 그려질 때 데이터 가져오기

`shop` 은 버튼 클릭으로만 요청을 보내지만, 대부분의 화면은 처음 나타날 때 데이터를 가져와야 합니다. 그 경우 `useEffect` 를 씁니다.

```jsx
import { useState, useEffect } from 'react';
import axios from 'axios';

function ProductList() {
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    const fetchProducts = async () => {
      try {
        setLoading(true);
        setError(null);
        const result = await axios.get('/api/products', {
          signal: controller.signal,
        });
        setProducts(result.data);
      } catch (err) {
        // 요청을 취소해서 발생한 오류는 사용자에게 보일 오류가 아닙니다
        if (err.name !== 'CanceledError') {
          setError(err);
        }
      } finally {
        setLoading(false);
      }
    };

    fetchProducts();

    // 컴포넌트가 사라지거나 의존성이 바뀌면 진행 중인 요청을 취소합니다
    return () => controller.abort();
  }, []);

  if (loading) return <p>불러오는 중입니다.</p>;
  if (error) return <p>오류가 발생했습니다: {error.message}</p>;

  return (
    <ul>
      {products.map(p => <li key={p.id}>{p.title}</li>)}
    </ul>
  );
}
```

### 상태 세 개가 필요한 이유

데이터를 가져오는 화면은 최소 세 가지 상태를 가집니다.

1. 아직 응답이 오지 않은 상태 — 로딩 표시를 보여 줍니다.
2. 성공한 상태 — 데이터를 보여 줍니다.
3. 실패한 상태 — 오류 메시지와 재시도 수단을 보여 줍니다.

세 가지를 구분하지 않고 `data` 만 관리하면, 로딩 중과 "데이터가 0 건인 성공" 을 구분할 수 없습니다. 두 경우 모두 `data` 가 빈 배열이기 때문입니다.

### AbortController 가 필요한 이유

사용자가 목록 페이지를 열자마자 다른 페이지로 이동하면, 요청은 여전히 진행 중이지만 컴포넌트는 이미 사라진 상태입니다. 응답이 도착해서 `setProducts` 를 호출하면 존재하지 않는 컴포넌트의 상태를 바꾸려는 시도가 됩니다.

`AbortController` 는 진행 중인 요청을 취소하는 표준 API 입니다. `controller.signal` 을 요청에 넘겨 두고 `controller.abort()` 를 호출하면 요청이 중단되며, `await` 지점에서 취소 오류가 던져집니다. 정리 함수에서 호출하면 컴포넌트가 사라질 때 자동으로 취소됩니다.

취소로 인한 오류는 사용자에게 보여 줄 오류가 아니므로, `catch` 안에서 구분해서 걸러 냅니다. axios 는 `CanceledError`, `fetch` 는 `AbortError` 라는 이름으로 구분합니다.

## axios 인스턴스와 인터셉터

같은 서버에 여러 요청을 보낸다면, 공통 설정을 담은 인스턴스를 만들어 두는 것이 좋습니다.

```js
// src/api/client.js
import axios from 'axios';

export const client = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 5000,
  headers: { 'Content-Type': 'application/json' },
});
```

```js
// 사용하는 쪽
import { client } from '../api/client';

const result = await client.get('/products');   // baseURL 이 앞에 붙습니다
```

인터셉터는 모든 요청이나 응답을 거쳐 가는 처리기입니다.

```js
// 요청마다 인증 토큰을 붙입니다
client.interceptors.request.use((config) => {
  const token = localStorage.getItem('token');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 401 응답이 오면 로그인 화면으로 보냅니다
client.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      window.location.href = '/login';
    }
    return Promise.reject(error);
  }
);
```

`error.response?.status` 의 물음표는 옵셔널 체이닝입니다. 네트워크 자체가 실패하면 `error.response` 가 없으므로, 그 경우 `undefined` 를 반환하고 넘어가게 합니다.

## HTTP 메서드

| 메서드 | 용도 | axios 호출 |
|--------|------|-----------|
| GET | 조회 | `axios.get(url)` |
| POST | 생성 | `axios.post(url, data)` |
| PUT | 전체 교체 | `axios.put(url, data)` |
| PATCH | 일부 수정 | `axios.patch(url, data)` |
| DELETE | 삭제 | `axios.delete(url)` |

`shop/src/components/Board.js` 의 게시판은 현재 `useState` 배열만 조작하고 서버에 요청을 보내지 않습니다. 실제 서버를 붙인다면 아래와 같이 대응됩니다.

| 현재 동작 | 서버 연동 시 |
|-----------|-------------|
| 목록 표시 (`boardList`) | `GET /api/posts` |
| 글 작성 | `POST /api/posts` |
| 글 수정 | `PATCH /api/posts/:no` |
| 글 삭제 | `DELETE /api/posts/:no` |

## CORS 오류

브라우저는 보안을 위해 동일 출처 정책(same-origin policy) 을 적용합니다. `http://localhost:3000` 에서 실행 중인 자바스크립트가 `http://localhost:8080` 으로 요청을 보내면, 포트가 다르므로 다른 출처로 판단하여 응답을 읽지 못하게 막습니다.

이 제한을 푸는 방법은 **서버가 응답에 허용 헤더를 담는 것**입니다.

```
Access-Control-Allow-Origin: http://localhost:3000
```

프런트엔드 코드로는 해결할 수 없습니다. axios 옵션을 바꿔도 브라우저의 판단은 달라지지 않습니다.

서버를 고칠 수 없는 개발 단계에서는 개발 서버의 프록시 기능으로 우회합니다. 브라우저는 같은 출처인 개발 서버에 요청하고, 개발 서버가 대신 백엔드에 요청을 전달하는 방식입니다. 서버 사이의 통신에는 동일 출처 정책이 적용되지 않습니다.

```js
// Vite: vite.config.js
export default defineConfig({
  server: {
    proxy: { '/api': { target: 'http://localhost:8080', changeOrigin: true } },
  },
});
```

```json
// CRA: package.json
"proxy": "http://localhost:8080"
```

이 설정은 개발 서버에만 적용됩니다. 배포 환경에서는 서버가 허용 헤더를 응답하거나, 같은 도메인 아래에 함께 배포해야 합니다.

`shop` 이 `raw.githubusercontent.com` 에 요청할 수 있는 이유는 그 서버가 모든 출처를 허용하는 헤더를 응답하기 때문입니다.

## 다음 단계: 서버 상태 라이브러리

`useState` 세 개와 `useEffect` 로 데이터를 가져오는 코드는 화면마다 반복됩니다. 여기에 더해 아래 요구가 생기면 직접 구현하기 어려워집니다.

- 같은 데이터를 두 화면에서 쓸 때 요청을 한 번만 보내기
- 탭을 다시 열었을 때 자동으로 최신 데이터 받기
- 실패한 요청을 자동으로 다시 시도하기
- 데이터를 수정한 뒤 관련 목록을 자동으로 갱신하기

TanStack Query 같은 라이브러리가 이 기능들을 제공합니다. 같은 코드가 아래로 줄어듭니다.

```jsx
import { useQuery } from '@tanstack/react-query';

function ProductList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ['products'],
    queryFn: () => client.get('/products').then(r => r.data),
  });

  if (isLoading) return <p>불러오는 중입니다.</p>;
  if (error) return <p>오류가 발생했습니다.</p>;
  return <ul>{data.map(p => <li key={p.id}>{p.title}</li>)}</ul>;
}
```

이 저장소에는 아직 도입하지 않았습니다. 도입 판단 기준은 [학습 로드맵과 참고 자료](Learning-Roadmap) 에 정리했습니다.

## 다음에 읽을 페이지

- [React Hooks 정리](React-Hooks) — `useEffect` 의 정리 함수와 의존성 배열을 자세히 다룹니다.
- [상태 관리 패턴의 발전 과정](State-Management) — 받아 온 데이터를 어디에 둘지 판단하는 기준입니다.
