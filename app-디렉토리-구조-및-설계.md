# 📦 src/app 디렉토리 구조 및 Provider 설계 가이드

Wise Wallet 프로젝트의 `src/app` 디렉토리는 앱의 진입점, 라우팅 설정, 전역 Provider 구성을 담당합니다.  
FSD 아키텍처 기반으로 UI와 상태 Provider를 분리하고, 재사용성과 유지보수성을 높이는 구조를 따릅니다.

---

## 📁 디렉토리 구조

```plaintext
src/app/
├── main.tsx                # 앱 진입점 (ReactDOM.createRoot)
├── App.tsx                 # 레이아웃 루트 + Router 하위 Outlet
├── router.tsx              # React Router 설정
├── routePaths.ts           # 라우트 경로 상수화
└── providers/
    ├── ThemeProvider.tsx     # Emotion ThemeProvider + GlobalStyle (Router 외부)
    └── AppStateProvider.tsx  # 상태 Provider 묶음 (Router 내부)
```

---

## ✅ 파일별 역할

### `main.tsx`

```tsx
import ReactDOM from 'react-dom/client';
import { RouterProvider } from 'react-router-dom';
import { ThemeProvider } from './providers/ThemeProvider';
import { router } from './router';

const root = ReactDOM.createRoot(document.getElementById('root')!);

root.render(
  <React.StrictMode>
    <ThemeProvider>
      <RouterProvider router={router} />
    </ThemeProvider>
  </React.StrictMode>
);
```

---

### `App.tsx`

```tsx
import { Outlet } from 'react-router-dom';
import Header from '@/widgets/Header';
import { AppStateProvider } from './providers/AppStateProvider';

const App = () => (
  <AppStateProvider>
    <Header />
    <main>
      <Outlet />
    </main>
  </AppStateProvider>
);

export default App;
```

---

### `router.tsx`

```tsx
import { createBrowserRouter } from 'react-router-dom';
import App from './App';
import { ROUTE_PATH } from './routePaths';

import TransactionsPage from '@/pages/TransactionsPage';
import CalendarPage from '@/pages/CalendarPage';
import StatsPage from '@/pages/StatsPage';

export const router = createBrowserRouter([
  {
    path: ROUTE_PATH.HOME,
    element: <App />,
    children: [
      { index: true, element: <TransactionsPage /> },
      { path: ROUTE_PATH.CALENDAR, element: <CalendarPage /> },
      { path: ROUTE_PATH.STATS, element: <StatsPage /> },
    ],
  },
]);
```

---

### `routePaths.ts`

```ts
export const ROUTE_PATH = {
  HOME: '/',
  CALENDAR: 'calendar',
  STATS: 'stats',
} as const;
```

---

### `providers/ThemeProvider.tsx`

```tsx
import { ReactNode } from 'react';
import { ThemeProvider as EmotionThemeProvider } from '@emotion/react';
import GlobalStyle from '@/shared/styles/global';
import theme from '@/shared/styles/theme';

export const ThemeProvider = ({ children }: { children: ReactNode }) => {
  return (
    <EmotionThemeProvider theme={theme}>
      <GlobalStyle />
      {children}
    </EmotionThemeProvider>
  );
};
```

---

### `providers/AppStateProvider.tsx`

```tsx
import { ReactNode } from 'react';
import { DateProvider } from '@/shared/contexts/DateContext';
import { ModalProvider } from '@/shared/contexts/ModalContext';

export const AppStateProvider = ({ children }: { children: ReactNode }) => {
  return (
    <DateProvider>
      <ModalProvider>
        {children}
      </ModalProvider>
    </DateProvider>
  );
};
```

---

## 🧩 Provider 계층 구조 흐름

이 프로젝트에서는 전역 Provider를 기능에 따라 명확히 나누고,  
라우팅 의존성 여부에 따라 **감싸는 순서와 위치**를 다음과 같이 설계했습니다:

```plaintext
main.tsx  
└── ThemeProvider (UI 전역 스타일, Emotion 테마)  
　└── RouterProvider (React Router 컨텍스트)  
　　└── App.tsx (공통 레이아웃 루트)  
　　　└── AppStateProvider (useParams 등 Router 의존 상태 관리)  
　　　　└── DateProvider, ModalProvider ...
```

### 🔍 설계 목적

- **ThemeProvider**: 모든 UI에 테마와 GlobalStyle 주입 → Router 바깥에 위치  
- **RouterProvider**: React Router context 제공 → useParams 등 라우터 훅 사용 가능  
- **AppStateProvider**: `useParams`, `useSearchParams` 등 라우터 훅 의존 가능 → Router 내부에 위치  
- **개별 Context (Date, Modal)**: `shared/contexts/`에 정의, `AppStateProvider`에서 조합

이 구조는 재사용성과 유연성, 테스트 용이성, 라우팅 의존성 분리를 동시에 만족하는 계층 구조입니다.

---

## 🧭 설계 기준 요약

| 구분 | 위치 | 설명 |
|------|------|------|
| UI Provider | `ThemeProvider` (Router 위) | Emotion, GlobalStyle |
| 상태 Provider | `AppStateProvider` (Router 아래) | `useParams`, `useSearchParams` 의존 가능 |
| Context 정의 | `shared/contexts/` | Date, Modal 등 실제 상태 정의 |
| Provider 조립자 | `app/providers/` | 여러 Context 묶어서 구성 |

---

## ✅ 장점

- 상태와 UI 역할을 분리하여 책임 명확
- 테스트, 스토리북에서도 재사용 가능한 순수 Provider 구조
- 라우터 의존성은 `App.tsx` 내부에서만 관리되어 안전함
- FSD 아키텍처와 궁합이 좋고 확장성 뛰어남