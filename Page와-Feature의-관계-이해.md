# 📘 학습: React Page와 Feature의 관계

## 📘 개요

이 문서는 React 프로젝트에서 흔히 사용되는 **Page와 Feature의 관계**에 대해 명확히 이해하고,  
설계 및 문서화 시 혼동 없이 구분할 수 있도록 작성되었습니다.

---

## ✅ Page란?

- 라우터(`react-router-dom`)에 연결되는 **최상위 화면 단위**
- UI만 존재하는 것이 아니라, 기능 조합자(Composer)로서의 역할
- `pages/` 디렉토리에 위치

### 역할 요약
| 역할 | 설명 |
|------|------|
| UI 조립자 | 여러 Feature를 포함하고 배치 |
| 상태 주입자 | Context, Provider를 포함하여 상태 범위 결정 |
| 공통 요소 포함 | Header, Footer, Layout 등의 반복 요소 포함 |
| URL 대응 단위 | 라우터에서 직접 연결되는 컴포넌트 (ex. `/calendar`) |

---

## ✅ Feature란?

- 하나의 독립된 **기능 단위 (비즈니스 목적 중심)**  
- 내부에 컴포넌트, 훅, 상태, 유틸 등을 모두 포함 가능
- `features/` 디렉토리 내부에서 구성됨

### 역할 요약
| 역할 | 설명 |
|------|------|
| 기능 중심 단위 | InputBar, Calendar, Graph 등 단일 목적 기능 |
| 내부 응집도 높음 | 상태, 훅, 컴포넌트가 내부적으로 연결됨 |
| 재사용 가능성 고려 | 다른 페이지나 위치에서도 독립적으로 사용 가능 |

---

## 🎯 Page와 Feature의 구조적 관계

- 하나의 Page는 **여러 개의 Feature를 조합**할 수 있다.
- 각 Feature는 Page에 의해 **위치와 역할이 결정**되며, 상태는 Context 또는 props로 전달받는다.

---

## 💡 예시 정리

| Page | 포함 Feature 예시 |
|------|-------------------|
| `MoneyFlowPage` | `InputBar`, `TransactionList` |
| `CalendarPage` | `Calendar`, `MonthlySummary`, `CalendarFooter` |
| `StatsPage` | `SummaryGraph`, `CategorySpending`, `CalendarRangeFilter` |

---

## 📌 결론

> Page는 “사용자 입장에서의 화면 구성 단위”  
> Feature는 “개발자 입장에서의 기능 단위”  

설계자는 이 둘의 경계를 명확히 인식하고,  
문서화 또는 구현 시 Page는 조립자, Feature는 구성요소로 구분하여 설계해야 한다.
