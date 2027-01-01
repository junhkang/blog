---
title: "[PostgreSQL] CASE WHEN 사용법 — 조건 분기, 조건별 집계(FILTER), 정렬·UPDATE 예제"
date: '2027-01-01 18:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', 'CASE WHEN', '집계 함수']
description: "PostgreSQL에서 조건에 따라 값을 바꿀 때는 CASE WHEN 조건 THEN 값 ... ELSE 값 END를 씁니다. 단순형과 검색형의 차이, 조건별 집계(SUM(CASE WHEN)과 FILTER), ORDER BY 사용자 정렬, UPDATE 한 번에 여러 값 바꾸기, NULL·형 변환 주의점을 예제로 정리합니다."
faq:
  - q: "PostgreSQL CASE WHEN 기본 문법은 무엇인가요?"
    a: "CASE WHEN 조건1 THEN 값1 WHEN 조건2 THEN 값2 ELSE 기본값 END 입니다. 위에서부터 처음 참이 되는 조건의 값을 돌려주고, 맞는 조건이 없고 ELSE도 없으면 NULL이 됩니다."
  - q: "조건별로 개수를 세려면 어떻게 하나요?"
    a: "COUNT(*) FILTER (WHERE status = 'paid') 처럼 FILTER 절을 쓰거나, SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)로 셉니다. PostgreSQL 9.4부터는 FILTER가 더 읽기 쉽습니다."
  - q: "CASE WHEN에서 NULL은 어떻게 비교하나요?"
    a: "CASE col WHEN NULL THEN ... 은 항상 거짓입니다(NULL = NULL은 NULL). CASE WHEN col IS NULL THEN ... 처럼 검색형으로 써야 합니다. 단순히 NULL을 다른 값으로 바꾸는 것이라면 COALESCE가 짧습니다."
---

**결론부터:** PostgreSQL에서 조건에 따라 다른 값을 내려면 `CASE WHEN 조건 THEN 값 ... ELSE 값 END`를 씁니다. 위에서부터 **처음 참인 조건 하나**의 값이 나오고, 맞는 게 없고 `ELSE`도 없으면 `NULL`입니다.

```sql
SELECT id, amount,
       CASE WHEN amount >= 100000 THEN '대'
            WHEN amount >= 10000  THEN '중'
            ELSE '소'
       END AS size
FROM orders;
```

## 예제 테이블

```sql
CREATE TABLE orders (
  id         int,
  status     text,      -- 'paid', 'cancelled', 'pending'
  amount     int,
  ordered_at date
);
```

## 1. 단순형과 검색형

```sql
-- 단순형: 한 값과 같은지 비교
CASE status WHEN 'paid' THEN '결제' WHEN 'cancelled' THEN '취소' ELSE '대기' END

-- 검색형: 아무 조건식
CASE WHEN amount IS NULL THEN '미정' WHEN amount > 0 THEN '정상' ELSE '환불' END
```

단순형은 `=` 비교라서 `CASE status WHEN NULL`은 절대 맞지 않습니다. NULL·범위·여러 컬럼 조건은 검색형으로 씁니다.

## 2. 조건별 집계 — 한 번에 여러 개 세기

행을 한 번만 읽고 상태별 건수와 금액을 가로로 펼칩니다.

```sql
SELECT ordered_at,
       COUNT(*) FILTER (WHERE status = 'paid')      AS paid_cnt,
       COUNT(*) FILTER (WHERE status = 'cancelled') AS cancel_cnt,
       SUM(amount) FILTER (WHERE status = 'paid')   AS paid_amount
FROM orders
GROUP BY ordered_at;
```

`FILTER`는 9.4부터 되며 다른 DB와 맞춰야 하면 `SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END)`로 같은 결과를 냅니다. 조건에 맞는 행이 없으면 `SUM`은 0이 아니라 `NULL`이니 필요하면 [COALESCE](/posts/postgresql-coalesce-null/)로 감쌉니다. 날짜 단위로 묶을 때는 [date_trunc](/posts/postgresql-date-trunc/)를 함께 씁니다.

## 3. ORDER BY 사용자 정렬

알파벳 순서가 아닌 업무 순서로 정렬할 때:

```sql
SELECT * FROM orders
ORDER BY CASE status WHEN 'pending' THEN 1 WHEN 'paid' THEN 2 ELSE 3 END, id;
```

## 4. UPDATE 한 번에 여러 값으로

```sql
UPDATE orders
SET status = CASE id WHEN 1 THEN 'paid' WHEN 2 THEN 'cancelled' END
WHERE id IN (1, 2);
```

`WHERE`를 빼면 나머지 모든 행이 `NULL`로 바뀝니다(맞는 WHEN이 없으니까). 반드시 대상 행을 `WHERE`로 좁히거나 `ELSE status`를 넣습니다.

## 5. WHERE 안에서

```sql
SELECT * FROM orders
WHERE amount > CASE WHEN status = 'paid' THEN 0 ELSE 1000 END;
```

동작은 하지만 인덱스를 쓰기 어렵습니다. 가능하면 `(status = 'paid' AND amount > 0) OR (status <> 'paid' AND amount > 1000)`처럼 풀어 쓰는 편이 플래너에 유리합니다.

## 주의점

- **결과 형은 하나여야 합니다.** `THEN 1 ELSE '없음'`은 `invalid input syntax for type integer` 에러가 납니다. `THEN 1::text`처럼 맞춥니다.
- **평가 순서:** 앞 조건이 참이면 뒤 조건은 보지 않으므로 `WHEN x = 0 THEN 0 ELSE 100 / x END`로 0 나누기를 피할 수 있습니다. 다만 집계 함수나 상수는 먼저 계산될 수 있어 완전한 보장은 아닙니다.
- **간단한 경우는 전용 함수가 짧습니다:** NULL 대체는 `COALESCE`, 같으면 NULL은 `NULLIF(a, b)`, 최대·최소는 `GREATEST`/`LEAST`.
