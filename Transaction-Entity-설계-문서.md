# 🧱 Transaction Entity 설계 문서

이 문서는 가계부 프로젝트에서 `entities/transaction` 도메인의 구조와 역할을 정의합니다.  
이 엔티티는 거래 데이터(Transaction)의 상태, API, 파생 로직 등을 관리하며, features에서 사용할 수 있도록 순수 로직만을 제공합니다.

---

## 📁 디렉토리 구조

```
src/
└── entities/
    └── transaction/
        ├── model/
        │   └── transactionModel.ts
        ├── api/
        │   ├── fetchTransactions.ts
        │   ├── createTransaction.ts
        │   ├── updateTransaction.ts
        │   └── deleteTransaction.ts
        ├── lib/
        │   ├── sortByDate.ts
        │   └── filterByType.ts
        └── hooks/
            ├── useSortedTransactions.ts
            ├── useFilteredTransactions.ts
            └── useTransactionStore.ts
```

---

## 📦 파일 설명 및 코드

### 📄 src/entities/transaction/model/transactionModel.ts
거래 내역의 타입 정의 (도메인 모델).  
```ts
export interface Transaction {
  id: string;
  date: string; // YYYY-MM-DD
  year: number;
  month: number;
  type: 'income' | 'expense';
  category: string;
  content: string;
  amount: number;
  payment: string;
}
```

---

### 📄 src/entities/transaction/api/fetchTransactions.ts
연도/월 기준으로 거래 목록을 조회하는 API 호출 함수입니다.
```ts
import { Transaction } from '../model/transactionModel';

export const fetchTransactions = async (
  year: number,
  month: number
): Promise<Transaction[]> => {
  const res = await fetch(
    `http://localhost:3001/transactions?year=${year}&month=${month}`
  );
  if (!res.ok) throw new Error('데이터 불러오기 실패');
  return res.json();
};
```

---

### 📄 src/entities/transaction/api/createTransaction.ts
새 거래 데이터를 서버에 POST로 전송합니다.
```ts
import { Transaction } from '../model/transactionModel';

export const createTransaction = async (
  tx: Omit<Transaction, 'id'>
): Promise<Transaction> => {
  const res = await fetch(
    `http://localhost:3001/transactions`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(tx),
    }
  );
  if (!res.ok) throw new Error('추가 실패');
  return res.json();
};
```

---

### 📄 src/entities/transaction/api/updateTransaction.ts
기존 거래 내역을 PUT 요청으로 업데이트합니다.
```ts
import { Transaction } from '../model/transactionModel';

export const updateTransaction = async (
  tx: Transaction
): Promise<Transaction> => {
  const res = await fetch(
    `http://localhost:3001/transactions/${tx.id}`,
    {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(tx),
    }
  );
  if (!res.ok) throw new Error('업데이트 실패');
  return res.json();
};
```

---

### 📄 src/entities/transaction/api/deleteTransaction.ts
거래 항목을 DELETE 요청으로 제거합니다.
```ts
export const deleteTransaction = async (
  id: string
): Promise<void> => {
  const res = await fetch(
    `http://localhost:3001/transactions/${id}`,
    { method: 'DELETE' }
  );
  if (!res.ok) throw new Error('삭제 실패');
};
```

---

### 📄 src/entities/transaction/lib/sortByDate.ts
거래 목록을 날짜 기준으로 정렬하는 유틸 함수입니다.
```ts
import { Transaction } from '../model/transactionModel';

export const sortByDate = (
  transactions: Transaction[]
): Transaction[] =>
  [...transactions].sort(
    (a, b) => new Date(b.date).getTime() - new Date(a.date).getTime()
  );
```

---

### 📄 src/entities/transaction/lib/filterByType.ts
거래 내역을 수입/지출 타입 기준으로 필터링합니다.
```ts
import { Transaction } from '../model/transactionModel';

export const filterByType = (
  transactions: Transaction[],
  filterType: 'income' | 'expense' | null
): Transaction[] => {
  if (!filterType) return transactions;
  return transactions.filter((tx) => tx.type === filterType);
};
```

---

### 📄 src/entities/transaction/hooks/useSortedTransactions.ts
정렬 로직을 적용한 커스텀 훅입니다.
```ts
import { useMemo } from 'react';
import { Transaction } from '../model/transactionModel';
import { sortByDate } from '../lib/sortByDate';

export const useSortedTransactions = (
  transactions: Transaction[]
): Transaction[] =>
  useMemo(() => sortByDate(transactions), [transactions]);
```

---

### 📄 src/entities/transaction/hooks/useFilteredTransactions.ts
필터링 로직을 적용한 커스텀 훅입니다.
```ts
import { useMemo } from 'react';
import { Transaction } from '../model/transactionModel';
import { filterByType } from '../lib/filterByType';

export const useFilteredTransactions = (
  transactions: Transaction[],
  filterType: 'income' | 'expense' | null
): Transaction[] =>
  useMemo(
    () => filterByType(transactions, filterType),
    [transactions, filterType]
  );
```

---

### 📄 src/entities/transaction/hooks/useTransactionStore.ts
전체 거래 상태 관리 및 API 연동을 포함한 핵심 훅입니다.
```ts
import { useEffect, useReducer } from 'react';
import { Transaction } from '../model/transactionModel';
import { fetchTransactions } from '../api/fetchTransactions';

interface TransactionState {
  data: Transaction[];
  loading: boolean;
  error: string | null;
}

type Action =
  | { type: 'FETCH_START' }
  | { type: 'FETCH_SUCCESS'; payload: Transaction[] }
  | { type: 'FETCH_ERROR'; payload: string }
  | { type: 'ADD_TRANSACTION'; payload: Transaction }
  | { type: 'UPDATE_TRANSACTION'; payload: Transaction }
  | { type: 'DELETE_TRANSACTION'; payload: string };

const reducer = (
  state: TransactionState,
  action: Action
): TransactionState => {
  switch (action.type) {
    case 'FETCH_START':
      return { ...state, loading: true, error: null };
    case 'FETCH_SUCCESS':
      return { data: action.payload, loading: false, error: null };
    case 'FETCH_ERROR':
      return { ...state, loading: false, error: action.payload };
    case 'ADD_TRANSACTION':
      return { ...state, data: [...state.data, action.payload] };
    case 'UPDATE_TRANSACTION':
      return {
        ...state,
        data: state.data.map(tx =>
          tx.id === action.payload.id ? action.payload : tx
        ),
      };
    case 'DELETE_TRANSACTION':
      return { ...state, data: state.data.filter(tx => tx.id !== action.payload) };
    default:
      return state;
  }
};

export const useTransactionStore = (
  year: number,
  month: number
) => {
  const [state, dispatch] = useReducer(reducer, {
    data: [],
    loading: true,
    error: null,
  });

  useEffect(() => {
    const load = async () => {
      dispatch({ type: 'FETCH_START' });
      try {
        const result = await fetchTransactions(year, month);
        dispatch({ type: 'FETCH_SUCCESS', payload: result });
      } catch (err: any) {
        dispatch({ type: 'FETCH_ERROR', payload: err.message || '데이터 불러오기 실패' });
      }
    };
    load();
  }, [year, month]);

  return { ...state, dispatch };
};
```