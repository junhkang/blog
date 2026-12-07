---
title: "[PostgreSQL] generate_series — 날짜·숫자 연속 데이터 만들기, 빈 날짜 0으로 채우기"
date: '2026-12-03 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', 'generate_series', '날짜', '집계 함수']
description: "PostgreSQL generate_series(시작, 끝, 간격)는 숫자나 날짜를 연속된 행으로 만들어 줍니다. 일별 통계에서 데이터가 없는 날을 0으로 채우는 LEFT JOIN 패턴, 월별·시간별 간격, 테스트 데이터 대량 생성, 타임존 주의점을 예제로 정리합니다."
faq:
  - q: "generate_series로 날짜 목록은 어떻게 만드나요?"
    a: "SELECT generate_series('2026-12-01'::date, '2026-12-31'::date, interval '1 day')::date; 처럼 시작·끝·간격을 주면 됩니다. 결과는 timestamp로 나오므로 날짜만 필요하면 ::date로 형 변환합니다."
  - q: "일별 집계에서 데이터가 없는 날을 0으로 표시하려면?"
    a: "generate_series로 날짜 목록을 만든 뒤 실제 집계 결과를 LEFT JOIN하고, COALESCE(cnt, 0)으로 빈 값을 0으로 바꿉니다. GROUP BY만 쓰면 데이터가 없는 날은 행 자체가 나오지 않습니다."
  - q: "generate_series로 테스트 데이터를 만들 수 있나요?"
    a: "INSERT INTO t SELECT i, md5(i::text) FROM generate_series(1, 1000000) AS i; 처럼 쓰면 100만 행을 한 문장으로 넣을 수 있습니다. random()과 섞으면 분포가 있는 테스트 데이터도 만들 수 있습니다."
---

**결론부터:** `generate_series(시작, 끝[, 간격])`은 숫자나 날짜를 **연속된 행**으로 만들어 주는 함수입니다. 실무에서는 주로 두 가지에 씁니다.

1. 일별·월별 통계에서 **데이터가 없는 날도 0으로 채워 보여주기**
2. 성능 테스트용 **대량 데이터 만들기**

```sql
SELECT generate_series(1, 5);              -- 1,2,3,4,5
SELECT generate_series(0, 10, 5);          -- 0,5,10
SELECT generate_series('2026-12-01'::date, '2026-12-03'::date, interval '1 day')::date;
-- 2026-12-01, 2026-12-02, 2026-12-03
```

## 1. 숫자

```sql
SELECT * FROM generate_series(1, 10, 3);   -- 1, 4, 7, 10
SELECT * FROM generate_series(5, 1, -2);   -- 5, 3, 1  (감소)
SELECT * FROM generate_series(1, 0);       -- 0행 (시작 > 끝이고 간격이 양수)
```

간격(step)이 0이면 에러가 납니다.

## 2. 날짜·시간

```sql
-- 월별
SELECT generate_series('2026-01-01'::date, '2026-12-01'::date, interval '1 month')::date AS month;

-- 1시간 간격
SELECT generate_series('2026-12-03 00:00'::timestamp,
                       '2026-12-03 23:00'::timestamp,
                       interval '1 hour') AS hour;
```

`date`를 넣어도 결과는 `timestamp`(또는 `timestamptz`)로 나오므로 날짜만 필요하면 `::date`로 바꿉니다.

**월말 주의:** `'2026-01-31'`부터 `interval '1 month'`로 늘리면 2월은 28일, 3월부터는 28일로 고정됩니다. 월말 기준이 필요하면 월초로 만들고 `+ interval '1 month' - interval '1 day'`로 계산하세요.

## 3. 빈 날짜를 0으로 채우기 — 가장 많이 쓰는 패턴

주문 테이블에서 일별 주문 수를 뽑으면, 주문이 없는 날은 행 자체가 빠집니다.

```sql
SELECT ordered_at::date AS day, count(*) AS cnt
FROM orders
WHERE ordered_at >= '2026-12-01' AND ordered_at < '2026-12-08'
GROUP BY 1;
-- 12-01 3, 12-02 5, 12-05 2   ← 03, 04, 06, 07이 없음
```

차트나 리포트에서는 빈 날이 0으로 나와야 합니다. 날짜 축을 `generate_series`로 만들고 `LEFT JOIN` 합니다.

```sql
SELECT d::date AS day, COALESCE(o.cnt, 0) AS cnt
FROM generate_series('2026-12-01'::date, '2026-12-07'::date, interval '1 day') AS d
LEFT JOIN (
  SELECT ordered_at::date AS day, count(*) AS cnt
  FROM orders
  WHERE ordered_at >= '2026-12-01' AND ordered_at < '2026-12-08'
  GROUP BY 1
) o ON o.day = d::date
ORDER BY 1;
```

포인트:
- 집계는 서브쿼리에서 먼저 하고 날짜 축과 붙입니다. `orders`를 바로 LEFT JOIN한 뒤 `count(*)`를 쓰면 빈 날이 0이 아니라 1로 나옵니다(`count(o.id)`처럼 컬럼을 세야 합니다).
- 원본 테이블의 범위 조건은 `>= 시작 AND < 끝+1일`로 둬야 `ordered_at` 인덱스를 탈 수 있습니다. ([인덱스가 있는데 안 쓰는 진짜 이유](/posts/postgresql-planner-3-why-not-index/))
- 월별·시간별도 똑같습니다. 축은 `generate_series(..., interval '1 month')`, 원본은 `date_trunc('month', ordered_at)`으로 맞춥니다. ([date_trunc 날짜 집계](/posts/postgresql-date-trunc/))

## 4. 테스트 데이터 대량 생성

```sql
CREATE TABLE test_orders AS
SELECT i AS id,
       (random() * 1000)::int AS user_id,
       now() - (random() * interval '365 days') AS ordered_at,
       md5(i::text) AS memo
FROM generate_series(1, 1000000) AS i;
```

100만 행이 몇 초 안에 만들어집니다. 실행계획을 실험할 때는 만든 뒤 `ANALYZE test_orders;`로 통계를 갱신해야 플래너가 실제 크기를 압니다. ([플래너는 통계를 보고 결정한다](/posts/postgresql-planner-1-statistics/))

## 5. 그 밖의 쓰임

```sql
-- 번호 붙이기 (WITH ORDINALITY)
SELECT * FROM unnest(ARRAY['a','b','c']) WITH ORDINALITY AS t(val, n);

-- 배열 인덱스 순회
SELECT arr[i] FROM (SELECT ARRAY[10,20,30] AS arr) s, generate_series(1, 3) AS i;

-- 시간대별 슬롯 만들기 (30분 단위 예약표)
SELECT generate_series('2026-12-03 09:00'::timestamp, '2026-12-03 18:00', interval '30 min');
```

## 주의점

- **timestamptz와 타임존:** `timestamptz` 값으로 하루 간격을 만들면 세션 `TimeZone` 기준으로 계산됩니다. 서머타임이 있는 지역이면 하루가 23·25시간인 날이 생깁니다. 한국 시간만 다룬다면 `date`나 `timestamp`로 만드는 편이 단순합니다.
- **너무 큰 범위:** 결과는 실제 행이므로 `generate_series(1, 10억)`은 그대로 10억 행을 만듭니다. 조인 축으로 쓸 때는 범위를 꼭 좁히세요.
- 여러 행을 문자열 하나로 합쳐야 한다면 [STRING_AGG](/posts/postgresql-string-agg/)를 함께 쓰면 됩니다.
