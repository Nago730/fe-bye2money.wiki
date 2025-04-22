````markdown
# 🧭 MonthNavigator 기능 설계 문서

이 문서는 FSD 구조 기반 가계부 프로젝트에서  
**월 변경 기능 (Month Navigation)** 을 담당하는 `features/changeMonth` 모듈의 구조와 역할을 문서화한 자료입니다.

---

## 📁 디렉토리 구조

```
features/
└── changeMonth/
    ├── hooks/
    │   └── useChangeMonth.ts       # 월 증감 로직 정의
    ├── ui/
    │   ├── MonthNavigator.tsx      # 월 내비게이션 UI 구현
    │   └── ArrowButton.tsx         # 재사용 가능한 버튼 컴포넌트
    └── index.ts                    # 기능 모듈 외부 노출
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

- URL 파라미터 기반으로 월 정보를 증감하는 로직을 포함
- 실제 상태 변경은 `useDateParams` 훅에 위임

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

- Emotion으로 스타일링된 버튼 컴포넌트
- 내부 콘텐츠는 외부에서 `children`으로 주입받으며, `button` 기본 속성을 전개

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
        <SubText>{year}</SubText>
        <MonthText>{month}</MonthText>
        <SubText>{engMonth}</SubText>
      </DateDisplay>

      <ArrowButton onClick={nextMonth} aria-label="다음 달">
        <ChevronRight />
      </ArrowButton>
    </Container>
  );
};

const Container = styled.div`
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 24px;
`;

const DateDisplay = styled.div`
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
`;

const SubText = styled.span`
  ${({ theme }) => {
    const light14 = theme.typography.light14;

    return css`
      font-family: ${light14.fontFamily};
      font-size: ${light14.fontSize};
      line-height: ${light14.lineHeight};
      font-weight: ${light14.fontWeight};
      color: ${theme.nuetral.text.default};
    `;
  }}
`;

const MonthText = styled.span`
  ${({ theme }) => {
    const serif48 = theme.typography.serif48;

    return css`
      font-family: ${serif48.fontFamily};
      font-size: ${serif48.fontSize};
      line-height: ${serif48.lineHeight};
      font-weight: ${serif48.fontWeight};
      color: ${theme.nuetral.text.default};
    `;
  }}
`;

```

- 좌우 화살표 버튼과 현재 연월을 표시하는 UI
- 날짜 계산 및 상태 변경은 각 훅을 통해 연결됨

---

## 🔹 index.ts

**위치**: `features/changeMonth/index.ts`

```ts
export * from './hooks/useChangeMonth';
export * from './ui/MonthNavigator';
```

- 기능을 모듈 단위로 외부에 export
- 다른 레이어에서 `features/changeMonth`만 import하면 사용 가능

---

## ✅ 역할 요약

| 파일 | 역할 |
|------|------|
| `useChangeMonth.ts` | 월 증감 로직 정의 및 상태 변경 호출 |
| `ArrowButton.tsx` | 공통 버튼 컴포넌트 추출 |
| `MonthNavigator.tsx` | 월 내비게이션 UI 조립 |
| `index.ts` | 기능 단위의 외부 진입점 역할 |

````