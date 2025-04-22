# 🧩 Logo Feature 설계 문서

이 문서는 FSD 기반 가계부 프로젝트에서 **로고 클릭 기능**에 해당하는  
`features/logo` 기능 모듈의 구성과 역할을 정리한 문서입니다.

---

## 📁 디렉토리 구조

```
features/
└── logo/
    ├── hooks/
    │   └── useRefresh.ts       # 홈으로 이동하는 커스텀 훅
    ├── ui/
    │   └── Logo.tsx            # 클릭 가능한 로고 UI
    └── index.ts                # 외부 export 지점
```

---

## 🔹 useRefresh.ts – 새로고침/이동 훅

```ts
import { useNavigate } from 'react-router-dom';

export const useRefresh = () => {
  const navigate = useNavigate();

  const refresh = () => {
    // 방식 A: 상태 초기화 + 홈으로 이동
    navigate('/', { replace: true });

    // 방식 B: 전체 새로고침
    // window.location.reload();
  };

  return { refresh };
};
```

- Router의 `useNavigate()`를 활용해 홈으로 이동
- 필요시 `window.location.reload()`로 전체 새로고침도 가능

---

## 🔹 Logo.tsx – 로고 UI

```ts
import { useRefresh } from '../hooks/useRefresh';
import styled from '@emotion/styled';
import { css, useTheme } from '@emotion/react';

const LogoContainer = styled.div\`
  display: flex;
  flex-direction: row;
  width: 132px;
  gap: 4px;
  cursor: pointer;
\`;

const LogoText = styled.span\`
  \${({ theme }) => {
    const serif = theme.typography.serif48;

    return css\`
      font-family: \${serif.fontFamily};
      font-weight: \${serif.fontWeight};
      font-size: \${serif.fontSize};
      line-height: \${serif.lineHeight};
      color: \${theme.nuetral.text.default};
    \`;
  }}
\`;

export const Logo = () => {
  const { refresh } = useRefresh();

  return (
    <LogoContainer onClick={refresh}>
      <LogoText>Wise</LogoText>
      <LogoText>Wallet</LogoText>
    </LogoContainer>
  );
};
```

- 두 개의 텍스트로 구성된 로고
- Emotion 기반 테마 적용 (`theme.typography.serif48`)
- 클릭 시 `useRefresh()` 훅 실행

---

## 🔹 index.ts – 외부 노출

```ts
export { Logo } from './ui/Logo';
export { useRefresh } from './hooks/useRefresh';
```

- 외부에서는 `features/logo` 폴더만 import하면 사용 가능
  ```ts
  import { Logo } from '@/features/logo';
  ```

---

## ✅ 요약

- 기능 중심 디렉토리 (`features/logo`)
- UI와 로직의 관심사를 분리 (`hooks/`, `ui/`)
- `index.ts`를 통해 내부 캡슐화 + 외부 노출을 동시에 해결
