# 🧩 Page Tabs Feature

이 문서는 FSD 기반 가계부 프로젝트에서 **탭 메뉴 기능 (features/pageTabs)** 모듈의 전체 구조와 코드 구성을 설명합니다.  
탭 메뉴는 URL path에 따라 아이콘만 표시되며, 활성화된 탭에만 배경이 강조됩니다.

---

## 📁 디렉토리 구조

```
features/
└── pageTabs/
    ├── ui/
    │   ├── TabMenu.tsx        # 탭 영역 컨테이너
    │   └── TabItem.tsx        # 각 탭 항목 (SVG 아이콘 기반)
    ├── hooks/
    │   └── useActiveTab.ts    # URL path로부터 현재 탭 ID를 추출하는 훅 (보조용)
    ├── model/
    │   └── tabModel.ts        # 탭 타입 및 label/path 정의
    ├── lib/
    │   └── getTabFromPath.ts  # 경로를 기반으로 탭 ID를 판단하는 순수 함수
    └── index.ts               # 외부 모듈 export
```

---

## 🔹 TabMenu.tsx

**위치**: `features/pageTabs/ui/TabMenu.tsx`

```ts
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

- 탭 전체를 감싸는 container
- 정렬, gap, 너비 등 레이아웃 지정
- 탭 리스트를 순회하며 TabItem 렌더링

---

## 🔹 TabItem.tsx

**위치**: `features/pageTabs/ui/TabItem.tsx`

```ts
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

export const TabItem = ({ tab }: { tab: TabItemType }) => {
  const Icon = tabIcons[tab.id];

  return (
    <StyledNavLink to={tab.path}>
      <Icon width={24} height={24} />
    </StyledNavLink>
  );
};
```

- 아이콘만 있는 단일 탭 항목 렌더링
- `NavLink`로 라우팅되며 `.active` 상태에 따라 스타일 적용
- 전역 theme에서 활성 배경색 지정

---

## 🔹 tabModel.ts

**위치**: `features/pageTabs/model/tabModel.ts`

```ts
export type TabType = 'transactions' | 'calendar' | 'stats';

export const tabItems: TabItem[] = [
  { id: 'transactions', label: '내역', path: '/' },
  { id: 'calendar', label: '달력', path: '/calendar' },
  { id: 'stats', label: '통계', path: '/stats' },
];
```

- 탭 ID, label, path 정보를 가진 정적 모델 정의
- 반복 렌더링 및 탐색 매핑에 사용됨

---

## 🔹 getTabFromPath.ts

**위치**: `features/pageTabs/lib/getTabFromPath.ts`

```ts
export const getTabFromPath = (path: string): TabType => {
  if (path.startsWith('/calendar')) return 'calendar';
  if (path.startsWith('/stats')) return 'stats';
  return 'transactions';
};
```

- 현재 URL path를 기반으로 탭 타입을 판별
- 탭 활성화 상태 계산 등에 활용됨

---

## 🔹 useActiveTab.ts

**위치**: `features/pageTabs/hooks/useActiveTab.ts`

```ts
export const useActiveTab = () => {
  const { pathname } = useLocation();
  return getTabFromPath(pathname);
};
```

- React Router의 location에서 현재 path 추출
- `getTabFromPath()`와 결합하여 현재 탭 ID를 반환
- 외부에서 탭 상태를 파악할 때 사용

---

## ✅ 요약

- Emotion의 `styled` 사용
- `SVGR` + `?react` 방식으로 아이콘 import
- `NavLink` + `.active` 조합으로 탭 상태 구분
- 전역 theme에서 배경 색상 참조
