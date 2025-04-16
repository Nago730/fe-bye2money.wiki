# 📦 TransactionList 위젯 설계 문서

## 🧭 문서 목적

이 문서는 `TransactionList` 위젯을 기능 기반 아키텍처(FSD)에 따라 설계하기 위한 기준 문서입니다.  
입력, 리스트 렌더링, 필터링, 수정/삭제 기능이 통합된 복합 UI 블록을 하나의 위젯으로 구성합니다.

---

## 🗂 디렉토리 구조

```
src/
├── entities/
│   └── transaction/
│       ├── components/
│       │   ├── TransactionItem.tsx      # 개별 거래 아이템 (카테고리/내용/금액/삭제/수정)
│       │   └── DayGroupHeader.tsx       # 일자별 그룹 헤더 + 수입/지출 합계 표시
│       ├── model.ts                     # 거래 데이터 타입, 유틸, 색상 등의 도메인 정의
│       ├── utils.ts                     # 날짜 정렬, 금액 포맷 등 렌더링 유틸 함수
│       └── index.ts                     # export 집합

├── features/
│   ├── addTransaction/
│   │   ├── components/
│   │   │   └── InputBar.tsx             # 날짜/금액/카테고리/결제수단 입력 UI
│   │   ├── hooks/
│   │   │   └── useTransactionForm.ts    # 입력 상태 로직, 입력값 포맷
│   │   ├── model.ts                     # useReducer 등으로 입력 상태 정의
│   │   └── index.tsx                    # AddTransaction 전체 컴포넌트 export
│
│   ├── changeTransaction/
│   │   ├── hooks/
│   │   │   └── useEditMode.ts           # 수정 중인 아이템 id, 상태 관리
│   │   └── model.ts                     # 수정 모드 진입/해제 이벤트 핸들링
│
│   ├── deleteTransaction/
│   │   ├── components/
│   │   │   └── ConfirmDeleteModal.tsx   # 삭제 확인 모달 컴포넌트
│   │   ├── hooks/
│   │   │   └── useDeleteTransaction.ts  # 삭제 로직 및 상태 관리
│   │   └── index.tsx
│
│   └── filterByCategory/
│       ├── components/
│       │   └── CategoryCheck.tsx        # 수입/지출 필터 토글 UI
│       ├── hooks/
│       │   └── useTransactionFilter.ts  # 필터 상태 로직
│       └── model.ts                     # 필터 관련 enum/type 정의

├── widgets/
│   └── TransactionList/
│       ├── index.tsx                    # 위젯의 통합 렌더링 포인트
│       └── layout.tsx                   # InputBar + Filter + List 구성 레이아웃
```

---

## 🔍 위젯 개요

| 항목 | 설명 |
|------|------|
| 위젯 이름 | `TransactionList` |
| 목적 | 수입/지출 내역을 입력하고 일자별로 정리된 리스트를 보여주는 복합 UI |
| 포함 기능 | 거래 입력, 리스트 출력, 카테고리 필터링, 수정, 삭제 |
| 페이지 위치 | `TransactionsPage` 내에 포함됨 |
| 관련 상태 | 거래 리스트, 필터링 상태, 입력 상태, 수정 모드 상태 등 |

---

## 🧱 포함 기능별 역할

### 1. `entities/transaction`
- 거래 내역 렌더링
- 날짜별 그룹화, 일자 헤더, 일별 총합 표시
- 금액 스타일 (수입: 초록 / 지출: 빨강)
- 정렬: 일자 > 시간 기준 내림차순

### 2. `features/addTransaction`
- 날짜, 금액, 카테고리, 결제수단, 내용 입력
- 수입/지출 전환 버튼 (플러스/마이너스)
- 금액 쉼표 자동 포맷팅
- [확인] 클릭 시 거래 추가

### 3. `features/filterByCategory`
- 수입 / 지출 필터 토글
- 기본: 둘 다 on
- 하나만 on일 경우 해당 내역만 표시

### 4. `features/changeTransaction`
- 리스트 아이템 클릭 시 수정 모드 진입
- 입력 바에 기존 내역 내용 반영
- 수정 후 확인 시 기존 내역 갱신

### 5. `features/deleteTransaction`
- 리스트 아이템 hover 시 삭제 버튼
- 삭제 버튼 클릭 → 확인 모달
- 삭제 시 1초 지연 후 제거

---

## 🌀 상태 흐름

```
사용자 입력 (InputBar)
    ↓
addTransaction → 거래 추가
    ↓
transaction 상태 업데이트
    ↓
TransactionList 재렌더링
    ↓
필터링 적용 (filterByCategory)
    ↓
change/delete 기능 선택 가능
```

---

## 🧩 디자인 참고

- `components.pdf`에서 Button, Input, Modal의 디자인 명세 반영
- `Foundation.pdf`에서 색상 및 폰트 스타일 토큰 적용
- 상태에 따라 버튼 투명도 및 거래 아이템의 컬러 변화 사용

---

## ✅ 구현 체크리스트

- [ ] 입력 바 UI 구성
- [ ] 수입/지출 전환 기능
- [ ] 거래 리스트 그룹화 렌더링
- [ ] 삭제 모달 및 이벤트 구현
- [ ] 수정 상태 관리 및 반영
- [ ] 필터링 상태 반영
- [ ] 금액/날짜 포맷 함수 완성
- [ ] 상태 관리 구조 useReducer 또는 Context API 선택
