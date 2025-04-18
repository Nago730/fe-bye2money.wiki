# 📘 Emotion 테마 타입 확장 (theme.d.ts)

이 문서는 Emotion 기반 프로젝트에서 `theme.ts`로 정의한 테마를  
**TypeScript에서 안전하게 사용하기 위한 타입 확장 방법**을 정리합니다.

---

## ✅ 목적

Emotion의 `ThemeProvider`로 주입된 `theme` 객체는 기본적으로 타입 정보가 없어  
다음과 같은 문제가 발생할 수 있습니다:

```tsx
const Button = styled.button\`
  color: \${(props) => props.theme.colors.primary}; // ❌ 자동완성 안 됨
\`
```

이를 해결하려면 `theme.ts`에서 정의한 객체를 Emotion의 타입 시스템에 **선언 병합(declaration merging)**으로 등록해야 합니다.

---

## ✅ 선언 코드

```ts
// src/shared/styles/theme.d.ts

import '@emotion/react';
import theme from './theme';

type ThemeType = typeof theme;

declare module '@emotion/react' {
  export interface Theme extends ThemeType {}
}
```

---

## ✅ 각 줄 설명

| 코드 | 설명 |
|------|------|
| `import '@emotion/react'` | Emotion의 기존 타입 정의를 확장하기 위해 불러옴 |
| `import theme from './theme'` | 실제 테마 객체를 불러옴 |
| `type ThemeType = typeof theme` | 테마 객체로부터 타입 자동 추출 |
| `declare module` | Emotion 내부 타입에 사용자 타입을 병합하기 위한 선언 |
| `interface Theme extends ThemeType` | 기존 Theme 타입을 override 하지 않고 확장 |

---

## 🧪 적용 결과

이후 `styled`, `css`, `Global`, `useTheme()` 등에서 아래처럼 **타입 안전하게 사용** 가능해집니다:

```tsx
const Button = styled.button\`
  background: \${({ theme }) => theme.colors.brand.text.income}; // ✅ 자동완성됨
\`
```

---

## ✅ 커스텀 훅 예제

Emotion의 `useTheme()` 훅과 타입을 함께 사용하는 예제:

```ts
// src/shared/hooks/useAppTheme.ts

import { useTheme } from '@emotion/react';
import type { Theme } from '@emotion/react';

export const useAppTheme = (): Theme => useTheme();
```

이제 `useAppTheme()`을 사용하면 아래처럼 완벽한 타입 지원을 받을 수 있습니다:

```ts
const { colors } = useAppTheme();
const backgroundColor = colors.grayscale[200];
```

---

## ✅ 결론

이 설정을 통해:

- `props.theme.colors.xxx` 사용 시 자동완성 지원
- `useTheme()`도 타입 추론 가능
- Emotion 스타일 시스템을 안정적이고 타입 안전하게 도입 가능

Emotion + TypeScript 환경에서 필수적인 타입 확장 기법입니다.