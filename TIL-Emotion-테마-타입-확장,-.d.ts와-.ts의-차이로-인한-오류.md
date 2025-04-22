# 🎯 TIL: Emotion 테마 타입 확장, `.d.ts`와 `.ts`의 차이로 인한 오류

## 🤔 문제 상황

Emotion의 `theme` 객체를 확장했지만 TypeScript에서 계속 오류 발생:

```ts
t.tokens.nuetral.text.default;
// ⛘ Property 'tokens' does not exist on type 'Theme'
```

- `theme.ts`는 `as const` 처리했고
- `theme.d.ts`에서 `Theme` 타입을 확장했으며
- `tsconfig.json`에도 포함시커졌고
- VSCode 타입 서버도 재시작

에러는 사라지지 않았다.

---

## 🔍 원인 분석

### 🔸 `.d.ts` 파일의 한계

```ts
// theme.d.ts
import theme from './theme'; // ❌ import 때문에 이 파일은 "모듈"로 가정됨

declare module '@emotion/react' {
  export interface Theme extends typeof theme {}
}
```

- `.d.ts`는 TypeScript에서 **타입 선언 전용 파일**로 커스팅
- **값을 가지바로는 import는 권한이 없거나 무시됨**
- 따라 `typeof theme`는 타입 밀타에 성공적으로 드림 되지 않을 수 있음

---

## ✅ 해결 방법

### ✔️ 일반 `.ts` 파일로 선언

```ts
// extendTheme.ts
import '@emotion/react';
import theme from './theme';

type ThemeType = typeof theme;

declare module '@emotion/react' {
  export interface Theme extends ThemeType {}
}
```

기본 사이트 `main.tsx`에서 한 줄 추가:

```ts
import './shared/styles/extendTheme';
```

> 이 방식은 **모듈로 인식되며, TypeScript 타입 밀타에 100% 반영됨**  
> VSCode에서도 즉시 오류 사라지고, 자동완성도 정산 되면

---

## 🤑 배우는 점

- `.d.ts`와 `.ts`는 **타입 밀타 처리 방식이 전혀 다른 다름**
- **값을 참조해야 하는 타입 확장**(`typeof theme`)은 `.ts`파일에서만 안전하게 가능
- VSCode 타입 서버는 데이터가 있어도 `.d.ts`까지는 무시할 수 있다
- 이때는 **일반 모듈 파일 `.ts`로 선언**하는 방식이 가장 강력하고 확실하다

---

## ✨ 결론

> 같은 코드라도 `.ts`남 `.d.ts`남에 따라 TypeScript는 전혀 다른 방식으로 동작한다.  
> 특히 Emotion 테마 확장처럼 값 기반 타입이 필요한 경우는 `.ts`로 확장해라.

