# 🎯 TIL: Emotion 테마 타입 확장, `.d.ts`와 `.ts`의 차이로 인한 오류

## 🤔 문제 상황

Emotion의 `theme` 객체를 확장했지만 TypeScript에서 계속 에러 발생:

```ts
t.tokens.nuetral.text.default;
// ⛔ Property 'tokens' does not exist on type 'Theme'
```

- `theme.ts`는 `as const` 처리했고
- `theme.d.ts`에서 `Theme` 타입을 확장했으며
- `tsconfig.json`에도 포함시켰고
- VSCode 타입 서버도 재시작했지만…

에러는 사라지지 않았다.

---

## 🔍 원인 분석

### 🔸 `.d.ts` 파일의 한계

```ts
// theme.d.ts
import theme from './theme'; // ❌ import 때문에 이 파일은 "모듈"로 간주됨

declare module '@emotion/react' {
  export interface Theme extends typeof theme {}
}
```

- `.d.ts`는 TypeScript에서 **타입 선언 전용 파일**로 취급
- **값을 가져오는 import는 금지되거나 무시**됨
- 따라서 `typeof theme`는 타입 병합에 실패하거나 무시될 수 있음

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

그리고 **main.tsx에서 한 줄 추가**:

```ts
import './shared/styles/extendTheme';
```

> 이 방식은 **모듈로 인식**되며, TypeScript 타입 병합이 100% 반영됨  
> VSCode에서도 즉시 오류 사라짐, 자동완성도 정상 작동

---

## 🧠 배운 점

- `.d.ts`와 `.ts`는 **타입 병합 처리 방식이 완전히 다르다**
- **값을 참조해야 하는 타입 확장**(`typeof theme`)은 `.ts` 파일에서만 안정적으로 가능하다
- VSCode 타입 서버는 때로 `.d.ts` 기반 확장을 무시하거나 캐싱해 오류를 유발한다
- 이럴 땐 **일반 모듈 파일로 선언하는 방식이 가장 강력하고 확실**하다

---

## ✨ 결론

> 같은 코드라도 `.ts`냐 `.d.ts`냐에 따라 TypeScript는 전혀 다른 방식으로 동작한다.  
> 특히 Emotion 테마 확장처럼 값 기반 타입을 써야 할 때는 `.ts`로 확장하라.

