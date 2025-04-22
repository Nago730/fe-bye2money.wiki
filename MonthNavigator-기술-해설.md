# 📘 MonthNavigator 기술 해설 (핵심 구현 포인트)

이 문서는 `features/changeMonth`의 `MonthNavigator` 구현에서 사용된  
**중요한 코드 패턴과 설계적 결정**들을 설명하고 정리한 문서입니다.

---

## 📌 1. 영어 월 이름 변환 (`engMonth` 생성)

```ts
const engMonth = new Date(year, month - 1).toLocaleString('en-US', { month: 'long' });
```

### 🔍 설명

- `Date(year, month - 1)`: 자바스크립트의 월은 **0부터 시작**하므로 -1 필요
- `.toLocaleString('en-US', { month: 'long' })`: 해당 월의 **영문 이름** 반환

| 입력 | 출력 |
|------|------|
| 1 | January |
| 8 | August |
| 12 | December |

### 💡 활용 이유

- 숫자형 월(`4`)을 사용자 친화적인 텍스트(`April`)로 보여주기 위함
- i18n 다국어 대응도 쉽게 확장 가능 (`'ko-KR'`, `'fr-FR'` 등)

---

## 📌 2. ArrowButton 타입 정의 및 전개 방식

```ts
type ArrowButtonProps = ButtonHTMLAttributes<HTMLButtonElement> & {
  children: ReactNode;
};
```

### 🔍 설명

- `ButtonHTMLAttributes<HTMLButtonElement>`:
  - HTML `<button>` 요소의 모든 속성 (`onClick`, `disabled`, `aria-*`, `type` 등)을 포함하는 타입
- `& { children: ReactNode }`:
  - 내부에 SVG, 텍스트 등 어떤 요소든 받을 수 있도록 `children` 명시

---

## 📌 3. 기본 태그를 타입으로 넣는 방식의 장점

### 예: `<button>` 기반으로 타입 제한

```ts
ButtonHTMLAttributes<HTMLButtonElement>
```

### ✅ 장점

| 항목 | 설명 |
|------|------|
| 🔐 타입 안정성 | 지원되지 않는 속성 전달 시 TypeScript가 에러를 잡아줌 |
| 📚 자동 완성 | VSCode 등 IDE에서 `onClick`, `aria-label` 등 자동 완성 가능 |
| 🔄 확장성 | 필요 시 `a`, `input` 등으로 쉽게 변경 가능 (`AnchorHTMLAttributes`, `InputHTMLAttributes`) |

---

## 📌 4. ...props와 children을 조합한 구조

```tsx
export const ArrowButton = ({ children, ...props }: ArrowButtonProps) => {
  return <StyledButton {...props}>{children}</StyledButton>;
};
```

### 🔍 설명

- `children`: 버튼 내부에 들어갈 내용 (예: `<ChevronLeft />`)
- `...props`: `onClick`, `aria-label`, `type` 등 기타 속성들을 **전달(pass-through)**

### ✅ 장점

| 항목 | 설명 |
|------|------|
| 🧱 역할 분리 | 스타일은 `ArrowButton`이, 콘텐츠는 `children`이 담당 |
| 🔄 유연성 | 다양한 아이콘, 텍스트, 조합을 외부에서 주입 가능 |
| ♻️ 재사용성 | 디자인 시스템 구성 요소로 활용 가능 (내부 고정 X) |

---

## ✅ 결론

- `engMonth`는 사용자 친화적 UI를 위한 Date → 문자열 처리
- `ArrowButton`은 **스타일 캡슐화 + 유연한 콘텐츠 조립**이라는 FSD의 의도에 부합하는 설계
- `props` 전개와 `children` 전달은 UI 컴포넌트 설계의 핵심 패턴
