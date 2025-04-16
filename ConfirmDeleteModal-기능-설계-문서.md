# 🗑 ConfirmDeleteModal 기능 설계 문서

## 🧭 문서 목적

이 문서는 거래 내역 삭제 시 확인 절차를 제공하는 `ConfirmDeleteModal` 기능을 기능 단위로 설계한 문서입니다.  
Modal UI 및 삭제 확인 로직을 독립적으로 구성합니다.

---

## 🗂 디렉토리 구조 (주석 포함)

```
src/
├── features/
│   └── deleteTransaction/
│       ├── components/ConfirmDeleteModal.tsx  # 삭제 확인 모달 UI
│       ├── hooks/useDeleteTransaction.ts      # 삭제 로직 및 상태 관리 훅
│       └── index.tsx                          # 외부에서 사용할 수 있는 진입점
```

---

## 🔍 기능 개요

| 항목 | 설명 |
|------|------|
| 기능 이름 | `ConfirmDeleteModal` |
| 목적 | 거래 삭제 전 사용자에게 확인 요청 |
| 위치 | `TransactionItem` hover 상태에서 트리거됨 |
| 관련 상태 | 모달 오픈 여부, 삭제 대상 ID |

---

## 🧱 포함 기능별 역할

### 1. features/deleteTransaction
- 삭제 버튼 클릭 시 모달 오픈
- [취소] 버튼 클릭 → 모달 닫힘
- [삭제] 버튼 클릭 → 해당 거래 삭제 후 모달 닫힘
- 삭제는 1초 지연 후 실행

---

## 🌀 상태 흐름

```
삭제 버튼 클릭 → 모달 open
    ↓
[삭제] 클릭 시 → 1초 뒤 삭제 → 모달 close
    ↓
[취소] 클릭 시 → 모달 close
```

---

## ✅ 구현 체크리스트

- [ ] 모달 UI 구현
- [ ] 삭제 대상 id 전달 구조 설계
- [ ] 삭제 후 상태 업데이트 처리
- [ ] ESC / 외부 클릭 시 모달 닫힘 처리
