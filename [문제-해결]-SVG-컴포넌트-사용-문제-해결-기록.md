# 🛠️ SVG 컴포넌트 사용 문제 해결 기록

이 문서는 `vite-plugin-svgr` 및 SVG 관련 오류를 해결한 과정을 정리한 위키 문서입니다. React + Vite + TypeScript 환경에서 SVG를 컴포넌트로 사용하는 중 발생한 문제와 그 해결 방법을 단계별로 기록합니다.

---

## 1. ❗ InvalidCharacterError: SVG가 문자열로 인식됨

### 🔍 문제 상황
```text
InvalidCharacterError: Failed to execute 'createElement' on 'Document':
The tag name provided ('/src/assets/chart.svg?react') is not a valid name.
```

### 🔎 원인
- `vite-plugin-svgr`가 정상적으로 작동하지 않아 SVG import가 문자열로 처리됨
- `<ChartIcon />`으로 렌더링 시 `createElement('/src/…')`로 오작동

### ✅ 해결 방법
- `vite-plugin-svgr`를 **최신 버전(4.3.0)** 으로 업그레이드
- `vite`도 **호환되는 최신 버전(6.2.3)** 으로 업그레이드
- SVG import 확인용 콘솔 로그로 타입 확인:

```tsx
console.log(ChartIcon); // → 문자열이면 실패, 함수면 성공
```

---

## 2. ❗ npm install 시 의존성 충돌 (`ERESOLVE`)

### 🔍 문제 상황
```text
npm ERR! ERESOLVE unable to resolve dependency tree
vite-plugin-svgr@3.x requires vite@^2 || ^3 || ^4
```

### 🔎 원인
- `vite@5+` 이상에서는 `vite-plugin-svgr@3.x`와 peer dependency 충돌 발생

### ✅ 해결 방법
- `vite-plugin-svgr`를 `^4.3.0`으로 업그레이드
- `vite`를 `^6.2.3`으로 통일하여 호환성 확보
- 설치 전 기존 의존성 제거:

```bash
# PowerShell 기준
Remove-Item -Recurse -Force node_modules, dist
Remove-Item -Force package-lock.json
npm install
```

---

## 3. ❗ SVG가 문자열로 출력됨 (import 오작동)

### 🔍 문제 상황
```tsx
import ChartIcon from '@/assets/chart.svg?react';
console.log(ChartIcon); // → '/src/assets/chart.svg?react'
```

### 🔎 원인
- SVGR 설정이 `vite.config.ts`에 누락되었거나 제대로 적용되지 않음
- 타입 선언(`.d.ts`)이 잘못된 위치에 있어 무시됨

### ✅ 해결 방법
#### 1. `vite.config.ts`에 플러그인 추가
```ts
import svgr from 'vite-plugin-svgr';

export default defineConfig({
  plugins: [react(), svgr()],
});
```

#### 2. 타입 선언 추가
```ts
// src/types/svg.d.ts

declare module '*.svg?react' {
  import * as React from 'react';
  const ReactComponent: React.FC<React.SVGProps<SVGSVGElement>>;
  export default ReactComponent;
}
```

#### 3. 타입 경로 인식시키기 (필요 시)
```json
// tsconfig.json
{
  "compilerOptions": {
    "typeRoots": ["src/types", "node_modules/@types"]
  }
}
```

#### 4. 캐시 초기화 후 재설치
```bash
npm install
npm run dev
```

---

이후 `<ChartIcon />` 형태로 SVG를 정상적으로 컴포넌트처럼 사용할 수 있게 됨.

---

📌 관련 기술 스택: Vite, React, TypeScript, vite-plugin-svgr, Emotion

