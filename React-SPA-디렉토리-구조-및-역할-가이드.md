


# 📁 React SPA 디렉토리 구조 및 역할 가이드

이 문서는 React + Vite + Context + useReducer + Router + Emotion 기반 프로젝트에서  
기능 중심 구조(Feature-Based Architecture) + 공통 레이어 분리 방식을 적용한 디렉토리 설계 가이드입니다.

---

## 🗂️ 전체 구조

```
src/
├── app/
│   ├── App.tsx
│   ├── main.tsx
│   └── router.tsx
│
├── features/
│   ├── transactions/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── reducer.ts
│   │   ├── types.ts
│   │   └── index.tsx
│   ├── calendar/
│   └── stats/
│
├── shared/
│   ├── components/
│   ├── hooks/
│   ├── constants/
│   ├── contexts/
│   ├── styles/
│   ├── types/
│   └── utils/
│
├── pages/
│   ├── HomePage.tsx
│   ├── CalendarPage.tsx
│   └── StatsPage.tsx
│
└── assets/
```

---

## 📌 디렉토리별 역할

### ✅ app/
- 앱 초기화, 라우터, 전역 Provider 설정 등
- `App.tsx`, `main.tsx`, `router.tsx` 등 위치

### ✅ features/
- 기능(도메인) 단위 폴더
- 기능별 상태, UI, 훅, 로직, 타입이 함께 있음

### ✅ shared/
- 프로젝트 전역에서 재사용되는 것들
- 예: 버튼, 모달, 전역 훅, 상수, 스타일, 전역 타입, 유틸 함수 등

### ✅ pages/
- URL 라우트에 직접 대응되는 상위 UI 조합
- 예: `/account/:year/:month` → `HomePage.tsx`

### ✅ assets/
- 이미지, 아이콘, 폰트 등 정적 리소스

---

## 🧩 Emotion 스타일 구성 예시

**`shared/styles/theme.ts`**
```ts
export const theme = {
  colors: { primary: '#FF8A00', gray: '#F4F4F4', text: '#333' },
  font: { base: 'Pretendard, sans-serif' },
};
```

**`shared/styles/global.ts`**
```tsx
import { Global, css } from '@emotion/react';

export const GlobalStyle = (
  <Global styles={css`
    *, *::before, *::after {
      box-sizing: border-box;
    }
    body {
      margin: 0;
      font-family: 'Pretendard', sans-serif;
      background-color: #fff;
      color: #333;
    }
  `} />
);
```

---

## 🧭 라우터 예시 (`app/router.tsx`)

```tsx
import { createBrowserRouter } from 'react-router-dom';
import HomePage from '@/pages/HomePage';
import CalendarPage from '@/pages/CalendarPage';
import StatsPage from '@/pages/StatsPage';

export const router = createBrowserRouter([
  { path: '/', element: <HomePage /> },
  { path: '/calendar/:year/:month', element: <CalendarPage /> },
  { path: '/stats/:year/:month', element: <StatsPage /> },
]);
```

---

## ✅ 정리 요약

| 폴더 | 역할 |
|------|------|
| `app/` | 앱 초기화, 전역 설정, 라우팅 정의 |
| `features/` | 기능 단위 컴포넌트와 상태 관리 |
| `shared/` | 전역 공통 요소 (UI, 훅, 상수 등) |
| `pages/` | 라우트 경로에 대응되는 페이지 단위 UI |
| `assets/` | 이미지, 아이콘 등 정적 리소스 |

---

## 🔧 구조별 보일러플레이트 예시 코드

> 디렉토리마다 초기에 만들어두면 좋은 “기본 틀”입니다.

### `features/transactions/reducer.ts`

```ts
export type Transaction = {
  id: string;
  date: string;
  amount: number;
  category: string;
  payment: string;
};

export type TransactionState = {
  list: Transaction[];
};

export type TransactionAction =
  | { type: 'ADD'; payload: Transaction }
  | { type: 'REMOVE'; payload: string };

export function transactionReducer(state: TransactionState, action: TransactionAction): TransactionState {
  switch (action.type) {
    case 'ADD':
      return { ...state, list: [...state.list, action.payload] };
    case 'REMOVE':
      return { ...state, list: state.list.filter(item => item.id !== action.payload) };
    default:
      return state;
  }
}
```

---

### `features/transactions/index.tsx`

```tsx
function Transactions() {
  return (
    <section>
      <h2>수입/지출 내역</h2>
      {/* 목록, 입력창 등 추가 예정 */}
    </section>
  );
}

export default Transactions;
```

---

> 💡 이 구조와 예시 코드를 템플릿처럼 사용하면 다음 프로젝트마다 훨씬 빠르고 일관성 있게 개발을 시작할 수 있습니다!
