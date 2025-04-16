# 📦 Header 위젯 설계 문서

## 🧭 문서 목적

이 문서는 모든 페이지 상단에 공통으로 표시되는 `Header` UI를 기능 기반 아키텍처(FSD)에 따라 설계하기 위한 기준 문서입니다.  
연/월 상태, 로고 클릭 이동, 탭 네비게이션 등의 기능이 포함됩니다.

---

## 🗂 디렉토리 구조 (주석 포함)

```
src/
├── entities/
│   └── date/
│       ├── model.ts                     # 현재 연월 상태 정의 (Context 또는 useReducer 기반)
│       └── utils.ts                     # 연/월 포맷, 증감 로직

├── features/
│   ├── changeMonth/
│   │   ├── components/ArrowButtons.tsx  # 좌우 화살표 버튼 UI
│   │   ├── hooks/useChangeMonth.ts      # 월 이동 이벤트 로직
│   │   └── model.ts                     # 월 증감 상태 관리 로직
│
│   └── changePageTab/
│       ├── components/PageTab.tsx       # 내역/달력/통계 탭 버튼 UI
│       ├── hooks/usePageTab.ts          # 현재 탭 상태 관리 및 라우팅 처리
│       └── model.ts                     # 탭 enum, 초기값, 상태 정의

├── widgets/
│   └── Header/
│       ├── index.tsx                    # 전체 Header 렌더링 포인트
│       └── layout.tsx                   # 로고 + 연월 + 탭 레이아웃 정의
```

---

## 🔍 위젯 개요

| 항목 | 설명 |
|------|------|
| 위젯 이름 | `Header` |
| 목적 | 로고 및 연월 표시, 좌우 월 이동, 페이지 탭 네비게이션 제공 |
| 위치 | 모든 페이지 상단에 공통 포함 (`App.tsx` 또는 `Layout`에서 렌더링) |
| 관련 상태 | 현재 연월, 현재 탭 상태 |

---

## 🧱 포함 기능별 역할

### 1. entities/date
- 현재 연도 및 월 상태 관리
- URL로부터 연/월 파싱하여 초기값 설정
- 월 변경 시 날짜 계산 및 포맷팅 처리

### 2. features/changeMonth
- 좌우 화살표 클릭 시 이전/다음 월로 이동
- 월이 바뀌면 거래 리스트, 달력, 통계 모두 해당 월 기준으로 갱신
- 상태: 내부 전역(DateContext) 또는 useReducer 사용 가능

### 3. features/changePageTab
- 내역 / 달력 / 통계 탭 클릭 → 해당 페이지로 이동
- 탭 상태는 URL 기반으로 동기화 (`/transactions`, `/calendar`, `/stats`)
- 현재 탭에 따라 활성화 상태 및 색상 변경

---

## 🌀 상태 흐름

```
초기 렌더링 → URL에서 연/월 파싱
    ↓
Header 렌더링 (연월 + 탭)
    ↓
좌우 화살표 클릭 → 연월 변경
    ↓
연월 상태 갱신 → 하위 페이지에 전달됨
    ↓
탭 클릭 시 URL 이동 → 현재 탭 상태 변경
```

---

## 🧩 디자인 참고

- `components.pdf`의 Tab/Button 기준으로 탭 스타일 적용
- `Foundation.pdf`의 pastel color 적용 (연월 텍스트, 활성화 탭 등)
- 로고 클릭 시 메인 페이지(`/transactions`)로 이동

---

## ✅ 구현 체크리스트

- [ ] 연/월 상태 모델 정의 및 초기화
- [ ] 좌우 월 이동 기능 구현
- [ ] 내역/달력/통계 탭 UI 구현
- [ ] 현재 페이지 탭 강조 처리
- [ ] URL 기반 상태 동기화
- [ ] 반응형 대응 시 레이아웃 깨지지 않도록 처리
