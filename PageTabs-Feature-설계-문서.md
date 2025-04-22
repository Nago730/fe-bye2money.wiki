# 🧩 Page Tabs Feature

이 문서는 FSD 기반 가계부 프로젝트에서 **탭 메뉴 기능 (features/pageTabs)** 모듈의 전체 코드 구성과 역할을 정리한 문서입니다.  
탭 메뉴는 URL path에 따라 아이콘만 표시되며, 활성화된 탭에만 배경이 강조되는 구조로 구성됩니다.

---

## 📁 디렉토리 구조

```
features/
└── pageTabs/
    ├── ui/
    │   ├── TabMenu.tsx
    │   └── TabItem.tsx
    ├── hooks/
    │   └── useActiveTab.ts
    ├── model/
    │   └── tabModel.ts
    ├── lib/
    │   └── getTabFromPath.ts
    └── index.ts
```

---

## 🔹 TabMenu.tsx

**위치**: `features/pageTabs/ui/TabMenu.tsx`

```ts
import styled from '@emotion/styled';
import { TabItem } from './TabItem';
import { tabItems } from '../model/tabModel';

const Nav = styled.nav`
  display: flex;
  flex-direction: row;
  width: 132px;
  gap: 4px;
`;

export const TabMenu = () => {
  return (
    <Nav>
      {tabItems.map((tab) => (
        <TabItem key={tab.id} tab={tab} />
      ))}
    </Nav>
  );
};
```

- 탭 메뉴 전체를 감싸는 컨테이너 역할
- 각 탭 정보를 순회하며 `<TabItem />`을 렌더링

---

## 🔹 TabItem.tsx

**위치**: `features/pageTabs/ui/TabItem.tsx`

```ts
import styled from '@emotion/styled';
import { NavLink } from 'react-router-dom';
import { TabItem as TabItemType, TabType } from '../model/tabModel';
import DocIcon from '@/assets/doc.svg?react';
import CalendarIcon from '@/assets/calendar.svg?react';
import ChartIcon from '@/assets/chart.svg?react';

const StyledNavLink = styled(NavLink)`
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 8px;
  border-radius: 22px;

  &.active {
    background-color: ${({ theme }) => theme.nuetral.surface.default};
  }
`;

const tabIcons: Record<TabType, React.FC<React.SVGProps<SVGSVGElement>>> = {
  transactions: DocIcon,
  calendar: CalendarIcon,
  stats: ChartIcon,
};

export const TabItem = ({ tab }: { tab: TabItemType }) => {
  const Icon = tabIcons[tab.id];

  return (
    <StyledNavLink to={tab.path}>
      <Icon width={24} height={24} />
    </StyledNavLink>
  );
};
```

- 탭 ID에 따라 동적으로 아이콘을 매핑하여 출력
- 활성화된 경우 테마 색상을 배경으로 사용 (`.active`)

---

## 🔹 useActiveTab.ts

**위치**: `features/pageTabs/hooks/useActiveTab.ts`

```ts
import { useLocation } from 'react-router-dom';
import { getTabFromPath } from '../lib/getTabFromPath';

export const useActiveTab = () => {
  const { pathname } = useLocation();
  return getTabFromPath(pathname);
};
```

- 현재 URL 경로에서 탭 ID를 추출하는 커스텀 훅
- 외부에서 현재 탭 정보를 필요로 할 때 사용할 수 있음

---

## 🔹 tabModel.ts

**위치**: `features/pageTabs/model/tabModel.ts`

```ts
export type TabType = 'transactions' | 'calendar' | 'stats';

export interface TabItem {
  id: TabType;
  label: string;
  path: string;
}

export const tabItems: TabItem[] = [
  { id: 'transactions', label: '내역', path: '/' },
  { id: 'calendar', label: '달력', path: '/calendar' },
  { id: 'stats', label: '통계', path: '/stats' },
];
```

- 탭 ID, 라벨, 라우트 경로 정보를 포함한 모델
- 반복 렌더링 및 라우팅 경로 매핑에 활용

---

## 🔹 getTabFromPath.ts

**위치**: `features/pageTabs/lib/getTabFromPath.ts`

```ts
import { TabType } from '../model/tabModel';

export const getTabFromPath = (path: string): TabType => {
  if (path.startsWith('/calendar')) return 'calendar';
  if (path.startsWith('/stats')) return 'stats';
  return 'transactions';
};
```

- URL 경로 문자열을 기반으로 현재 탭 ID를 추론하는 순수 함수
- `useActiveTab` 훅 또는 기타 UI 활성화 로직에서 사용됨

---

## 🔹 index.ts

**위치**: `features/pageTabs/index.ts`

```ts
export { TabMenu } from './ui/TabMenu';
export * from './model/tabModel';
```

- 외부에서 pageTabs 기능을 import할 수 있도록 entry 역할을 함

---

## ✅ 요약

- Emotion의 `styled`로 UI 스타일을 구성
- `SVGR + ?react` 방식으로 SVG 아이콘을 컴포넌트화
- `NavLink` + `.active`를 이용한 탭 활성화 처리
- 전역 `theme`의 디자인 토큰을 활용한 스타일 일관성 유지
