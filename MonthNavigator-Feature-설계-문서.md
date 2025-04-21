````markdown
# 🧭 MonthNavigator 기능 설계 문서

이 문서는 FSD 구조에 기반한 가계부 프로젝트에서  
**월 변경 기능 (Month Navigation)** 을 담당하는 `features/changeMonth` 모듈의 구조와 역할을 문서화한 것입니다.

---

## 📁 디렉토리 구조

```
features/
└── changeMonth/
    ├── hooks/
    │   └── useChangeMonth.ts       # 월 증감 로직만 담당
    ├── ui/
    │   ├── MonthNavigator.tsx      # 좌우 버튼 + 날짜 표시 UI
    │   └── ArrowButton.tsx         # 공통 버튼 UI 추출
    └── index.ts                    # 외부 노출용 통합 export
```

---

## 🔹 useChangeMonth.ts

**위치**: `features/changeMonth/hooks/useChangeMonth.ts`

```ts
import { useDateParams } from '@/shared/hooks/useDateParams';

export const useChangeMonth = () => {
  const { year, month, setYearMonth } = useDateParams();

  const nextMonth = () => {
    const newMonth = month === 12 ? 1 : month + 1;
    const newYear = month === 12 ? year + 1 : year;
    setYearMonth(newYear, newMonth);
  };

  const prevMonth = () => {
    const newMonth = month === 1 ? 12 : month - 1;
    const newYear = month === 1 ? year - 1 : year;
    setYearMonth(newYear, newMonth);
  };

  return { nextMonth, prevMonth };
};
```

- URL 쿼리 파라미터 기반으로 월 증감 처리
- 상태는 `shared/hooks/useDateParams` 훅에 위임

---

## 🔹 ArrowButton.tsx

**위치**: `features/changeMonth/ui/ArrowButton.tsx`

```ts
import styled from '@emotion/styled';
import { ButtonHTMLAttributes, ReactNode } from 'react';

type ArrowButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  children: ReactNode;
};

export const ArrowButton = ({ children, ...props }: ArrowButtonProps) => {
  return <StyledButton {...props}>{children}</StyledButton>;
};

const StyledButton = styled.button`
  width: 32px;
  height: 32px;
  display: flex;
  justify-content: center;
  align-items: center;
`;
```

- 화살표 버튼을 재사용 가능한 UI 컴포넌트로 분리
- 고정된 크기, 중앙 정렬 스타일 캡슐화

---

## 🔹 MonthNavigator.tsx

**위치**: `features/changeMonth/ui/MonthNavigator.tsx`

```ts
import styled from '@emotion/styled';
import { css, useTheme } from '@emotion/react';
import { useDateParams } from '@/shared/hooks/useDateParams';
import { useChangeMonth } from '../hooks/useChangeMonth';
import ChevronLeft from '@/assets/chevron-left.svg?react';
import ChevronRight from '@/assets/chevron-right.svg?react';
import { ArrowButton } from './ArrowButton';

export const MonthNavigator = () => {
  const theme = useTheme();
  const { nextMonth, prevMonth } = useChangeMonth();
  const { year, month } = useDateParams();

  const engMonth = new Date(year, month - 1).toLocaleString('en-US', { month: 'long' });

  return (
    <Container>
      <ArrowButton onClick={prevMonth} aria-label="이전 달">
        <ChevronLeft />
      </ArrowButton>

      <DateDisplay>
        <YearText theme={theme}>{year}</YearText>
        <MonthText theme={theme}>{month}</MonthText>
        <MonthEngText theme={theme}>{engMonth}</MonthEngText>
      </DateDisplay>

      <ArrowButton onClick={nextMonth} aria-label="다음 달">
        <ChevronRight />
      </ArrowButton>
    </Container>
  );
};
```

- 좌우 월 전환 버튼 + 연월 정보 표시 UI
- 날짜 상태는 `useDateParams`, 버튼 동작은 `useChangeMonth`에 위임

---

## 🔹 index.ts

**위치**: `features/changeMonth/index.ts`

```ts
export * from './hooks/useChangeMonth';
export * from './ui/MonthNavigator';
```

- 외부에서는 단순히 `features/changeMonth`만 import하면 사용 가능

---

## ✅ 역할 요약

| 파일 | 책임 |
|------|------|
| `useChangeMonth.ts` | 연/월 증감 로직 추상화 |
| `ArrowButton.tsx` | 공통 버튼 UI 캡슐화 |
| `MonthNavigator.tsx` | 버튼 + 날짜 UI + 인터랙션 통합 |
| `index.ts` | feature 단위로 export 관리 |

````