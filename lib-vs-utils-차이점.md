# 📁 lib vs utils 차이점 정리 (FSD 기준)

이 문서는 Feature-Sliced Design(FSD) 아키텍처 기반 프로젝트에서 `lib/`과 `utils/` 디렉토리의 차이를 명확히 이해하고  
적절한 위치에 로직을 배치하기 위한 기준을 정리합니다.

---

## 🧭 핵심 개념 요약

| 항목 | lib | utils |
|------|-----|--------|
| 위치 | `features/` 또는 `entities/` 내부 | `shared/utils/` |
| 역할 | 특정 기능(feature) 또는 도메인(entity)의 내부에서만 사용되는 순수 로직 | 프로젝트 전역에서 재사용 가능한 범용 유틸리티 |
| 예시 | URL → 탭 ID 변환, 단일 기능 전용 포맷터 | 날짜 포맷 함수, 금액 쉼표 포매터 |
| 상태 접근 | 없음 (순수 함수) | 없음 (순수 함수) |
| 재사용 범위 | 한 feature 또는 entity 내부에서만 사용됨 | 여러 features/entities/widgets 등에서 재사용됨 |

---

## 🔹 lib: 기능 내부 로직 도우미

**lib/**는 UI도 아니고, 상태도 아니고, 훅도 아닌 순수 계산/매핑/처리 로직을 넣는 곳입니다.  
다만 해당 로직이 **특정 기능에만 국한**될 때 사용합니다.

```ts
// features/pageTabs/lib/getTabFromPath.ts
export const getTabFromPath = (path: string): TabType => {
  if (path.startsWith('/calendar')) return 'calendar';
  if (path.startsWith('/stats')) return 'stats';
  return 'transactions';
};
```

- 해당 기능 내에서만 사용하는 도우미 함수
- `model`, `ui`, `hooks`로 분류되지 않는 순수 로직
- 외부에 노출되거나 재사용될 필요 없음

---

## 🔸 utils: 전역 유틸리티 모듈

**utils/**는 프로젝트 전역에서 재사용 가능한 계산, 변환, 포맷 함수 등을 포함합니다.  
**공통성과 재사용성**이 중요합니다.

```ts
// shared/utils/formatDate.ts
export const formatDate = (date: Date) => {
  return date.toISOString().split('T')[0];
};
```

```ts
// shared/utils/formatCurrency.ts
export const formatCurrency = (value: number) => {
  return value.toLocaleString('ko-KR') + '원';
};
```

- 공통 포맷 함수, 디바운스, 타입 체크 등
- UI, 상태, 기능에 의존하지 않는 독립 유틸

---

## 📌 실전 판단 기준

| 질문 | 답 |
|------|----|
| 이 로직이 하나의 기능 안에서만 쓰이나요? | ✅ `lib/`에 |
| 여러 컴포넌트, 기능에서 재사용되나요? | ✅ `utils/`에 |
| 상태나 UI와는 전혀 관련 없고 계산/변환만 하나요? | ✅ 둘 다 해당 가능 → **재사용 범위**로 판단 |

---

## ✅ 요약

- `lib/` = "기능 내부의 도우미 로직"
- `utils/` = "전역 재사용 유틸리티 함수"
- 둘 다 상태나 UI를 포함하지 않고 **순수한 로직**만을 다룸
