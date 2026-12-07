---
title: "[PostgreSQL] date_trunc — 일별·주별·월별 집계, 날짜 자르기와 EXTRACT 차이"
date: '2026-12-07 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', '날짜', '집계 함수']
description: "PostgreSQL date_trunc('month', 컬럼)은 날짜·시간을 지정한 단위의 시작 시각으로 잘라 줍니다. 일별·주별·월별 GROUP BY 집계, 주 시작 요일, 타임존(timestamptz) 주의점, EXTRACT·TO_CHAR와의 차이, 인덱스를 타는 범위 조건 쓰는 법을 예제로 정리합니다."
faq:
  - q: "PostgreSQL에서 월별 집계는 어떻게 하나요?"
    a: "SELECT date_trunc('month', created_at) AS month, count(*) FROM orders GROUP BY 1 ORDER BY 1; 처럼 date_trunc로 월 시작 시각을 만든 뒤 GROUP BY 합니다. 결과는 2026-12-01 00:00:00 같은 timestamp이며, 날짜만 필요하면 ::date로 바꿉니다."
  - q: "date_trunc('week')는 무슨 요일부터 시작하나요?"
    a: "ISO 8601 기준으로 월요일 00:00이 주의 시작입니다. 일요일 시작이 필요하면 date_trunc('week', d + interval '1 day') - interval '1 day'처럼 하루 밀었다가 되돌립니다."
  - q: "date_trunc와 EXTRACT는 무엇이 다른가요?"
    a: "date_trunc는 단위 아래를 버린 날짜·시간 값을 돌려주고, EXTRACT는 특정 부분(월, 요일 등)을 숫자로 꺼냅니다. 2025년 12월과 2026년 12월을 구분해야 하는 시계열 집계는 date_trunc, '연도와 무관하게 12월 전체' 같은 집계는 EXTRACT를 씁니다."
---

**결론부터:** `date_trunc('단위', 값)`은 날짜·시간을 그 단위의 **시작 시각**으로 잘라 줍니다. 일별·주별·월별 통계의 `GROUP BY` 키로 가장 많이 씁니다.

```sql
SELECT date_trunc('month', timestamp '2026-12-07 15:42:10');  -- 2026-12-01 00:00:00
SELECT date_trunc('day',   timestamp '2026-12-07 15:42:10');  -- 2026-12-07 00:00:00
SELECT date_trunc('hour',  timestamp '2026-12-07 15:42:10');  -- 2026-12-07 15:00:00
```

쓸 수 있는 단위: `microseconds`, `milliseconds`, `second`, `minute`, `hour`, `day`, `week`, `month`, `quarter`, `year`, `decade`, `century`, `millennium`.

## 1. 일별·주별·월별 집계

```sql
-- 월별 주문 수·매출
SELECT date_trunc('month', ordered_at)::date AS month,
       count(*)    AS orders,
       sum(amount) AS revenue
FROM orders
WHERE ordered_at >= '2026-01-01' AND ordered_at < '2027-01-01'
GROUP BY 1
ORDER BY 1;
```

| month | orders | revenue |
|---|---|---|
| 2026-01-01 | 1203 | 35,210,000 |
| 2026-02-01 | 1150 | 33,870,000 |

단위만 바꾸면 일별(`'day'`), 주별(`'week'`), 분기별(`'quarter'`), 시간대별(`'hour'`)이 됩니다. `GROUP BY 1`은 SELECT의 첫 번째 식을 뜻합니다.

`date_trunc`는 결과가 `timestamp`라서 `2026-01-01 00:00:00`처럼 시각이 붙습니다. 날짜만 보이려면 `::date`, 화면용 문자열이면 `to_char(..., 'YYYY-MM')`을 씁니다.

## 2. 주 시작 요일

`date_trunc('week', ...)`는 **월요일**을 주의 시작으로 봅니다(ISO 8601).

```sql
SELECT date_trunc('week', date '2026-12-06');   -- 일요일 → 2026-11-30(월)
```

일요일 시작 주가 필요하면 하루 밀었다가 되돌립니다.

```sql
SELECT date_trunc('week', d + interval '1 day') - interval '1 day' AS week_start_sun
FROM (SELECT date '2026-12-06' AS d) t;          -- 2026-12-06(일)
```

## 3. 타임존 — timestamptz는 세션 시간대 기준으로 자른다

`timestamptz` 값을 자르면 **세션 `TimeZone` 설정 기준**으로 하루·한 달의 경계를 정합니다. 서버나 커넥션 풀의 TimeZone이 UTC면 한국 시간 00~09시 데이터가 전날로 집계됩니다.

```sql
SHOW TimeZone;  -- UTC 라면 주의

-- 시간대를 명시해서 자르기 (PostgreSQL 12+)
SELECT date_trunc('day', ordered_at, 'Asia/Seoul') FROM orders;

-- 버전과 무관한 방법
SELECT date_trunc('day', ordered_at AT TIME ZONE 'Asia/Seoul') FROM orders;
```

두 번째 방법은 결과가 시간대 없는 `timestamp`(한국 시각)로 나옵니다. 리포트가 "한국 기준 하루"라면 어느 쪽이든 시간대를 명시하는 습관이 안전합니다.

## 4. EXTRACT·TO_CHAR와 차이

| 함수 | 결과 | 예 (`2026-12-07`) | 용도 |
|---|---|---|---|
| `date_trunc('month', d)` | timestamp | `2026-12-01 00:00` | 시계열 집계 (연·월 함께 구분) |
| `EXTRACT(MONTH FROM d)` | 숫자 | `12` | 연도 무관 "12월끼리" 비교, 요일별 집계 |
| `to_char(d, 'YYYY-MM')` | 문자열 | `'2026-12'` | 화면·엑셀 출력 |

`EXTRACT(MONTH ...)`로 GROUP BY하면 2025년 12월과 2026년 12월이 한 그룹으로 합쳐집니다. 월별 추이라면 `date_trunc`가 맞습니다. 요일별 집계는 `EXTRACT(ISODOW FROM d)`(월=1 … 일=7)를 씁니다.

`to_char`로 묶어도 결과는 같지만 문자열이라 정렬·조인·`generate_series` 축과 맞추기가 번거롭습니다. 집계는 `date_trunc`로 하고 표시할 때만 `to_char`를 쓰는 편이 낫습니다.

## 5. WHERE에는 date_trunc 대신 범위 조건

```sql
-- 나쁨: 컬럼에 함수를 씌워 ordered_at 인덱스를 못 탄다
WHERE date_trunc('month', ordered_at) = '2026-12-01'

-- 좋음: 같은 의미의 범위 조건
WHERE ordered_at >= '2026-12-01' AND ordered_at < '2027-01-01'
```

`SELECT`·`GROUP BY`의 `date_trunc`는 문제없지만, **필터 조건**에서 컬럼을 함수로 감싸면 일반 B-tree 인덱스를 쓸 수 없습니다. ([인덱스가 있는데 안 쓰는 진짜 이유](/posts/postgresql-planner-3-why-not-index/)) 꼭 필요하면 표현식 인덱스 `CREATE INDEX ON orders (date_trunc('month', ordered_at));`를 만들 수 있지만, `timestamptz` 컬럼은 결과가 세션 시간대에 따라 달라져 IMMUTABLE이 아니므로 인덱스를 만들 수 없습니다.

## 6. 데이터가 없는 달도 0으로 보여주기

`GROUP BY`만 하면 주문이 없는 달은 행이 빠집니다. [generate_series](/posts/postgresql-generate-series/)로 월 축을 만들고 LEFT JOIN 합니다.

```sql
SELECT m::date AS month, COALESCE(o.cnt, 0) AS cnt
FROM generate_series('2026-01-01'::date, '2026-12-01'::date, interval '1 month') AS m
LEFT JOIN (
  SELECT date_trunc('month', ordered_at) AS month, count(*) AS cnt
  FROM orders
  WHERE ordered_at >= '2026-01-01' AND ordered_at < '2027-01-01'
  GROUP BY 1
) o ON o.month = m
ORDER BY 1;
```

## 7. 15분·5분 단위로 자르기

`date_trunc`에는 15분 같은 단위가 없습니다. PostgreSQL 14부터는 `date_bin`을 씁니다.

```sql
SELECT date_bin('15 minutes', created_at, timestamp '2000-01-01') AS slot, count(*)
FROM events
GROUP BY 1 ORDER BY 1;
```

13 이하 버전이라면 분을 직접 내림합니다.

```sql
SELECT date_trunc('hour', created_at)
       + floor(extract(minute FROM created_at) / 15) * interval '15 min' AS slot
FROM events;
```

## 정리

- 집계 키: `date_trunc('단위', 컬럼)` → 날짜만 필요하면 `::date`
- 주는 월요일 시작, 일요일 시작은 하루 밀고 되돌리기
- `timestamptz`는 세션 TimeZone 기준 — `'Asia/Seoul'`을 명시
- 필터는 함수 대신 `>= 시작 AND < 끝` 범위 조건
- 이동 평균·전월 대비는 [윈도우 함수](/posts/40/)와 함께 씁니다.
