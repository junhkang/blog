---
title: "[PostgreSQL] COALESCE·NULLIF로 NULL 처리 — NVL·IFNULL 대체, 0으로 나누기 방지"
date: '2026-12-10 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', 'NULL', 'COALESCE']
description: "PostgreSQL에서 NULL을 다른 값으로 바꿀 때는 COALESCE(컬럼, 기본값)를 씁니다. Oracle NVL, MySQL IFNULL에 해당하며, NULLIF로 0으로 나누기 에러 막기, IS NULL·IS DISTINCT FROM 비교, 집계·정렬·문자열 연결에서 NULL이 동작하는 방식을 예제로 정리합니다."
faq:
  - q: "PostgreSQL에서 NVL이나 IFNULL은 무엇으로 대체하나요?"
    a: "COALESCE(컬럼, 기본값)를 씁니다. 인자를 여러 개 줄 수 있고 왼쪽부터 처음 만나는 NULL이 아닌 값을 돌려줍니다. 예: COALESCE(nickname, name, '익명')."
  - q: "0으로 나누기 에러(division by zero)를 막으려면?"
    a: "분모를 NULLIF(분모, 0)으로 감쌉니다. 분모가 0이면 NULL이 되어 결과도 NULL이 되고 에러가 나지 않습니다. 0으로 보여야 하면 COALESCE(a / NULLIF(b, 0), 0)처럼 한 번 더 감쌉니다."
  - q: "WHERE col = NULL은 왜 아무 행도 안 나오나요?"
    a: "NULL과의 비교는 참·거짓이 아니라 NULL(알 수 없음)이 되기 때문입니다. NULL 여부는 col IS NULL / IS NOT NULL로 검사하고, NULL까지 같은 값으로 비교하려면 a IS NOT DISTINCT FROM b를 씁니다."
---

**결론부터:** NULL을 다른 값으로 바꾸려면 `COALESCE(값, 대체값)`, 특정 값을 NULL로 바꾸려면 `NULLIF(값, 비교값)`을 씁니다. `COALESCE`는 Oracle `NVL`, MySQL `IFNULL`에 해당합니다.

```sql
SELECT COALESCE(NULL, 'a');            -- 'a'
SELECT COALESCE(NULL, NULL, 'b', 'c'); -- 'b'  (왼쪽부터 첫 번째 NULL 아닌 값)
SELECT NULLIF(0, 0);                   -- NULL
SELECT NULLIF(5, 0);                   -- 5
```

## 1. COALESCE — NULL을 기본값으로

```sql
SELECT name, COALESCE(phone, '미등록') AS phone
FROM users;
```

인자를 여러 개 줄 수 있어 **우선순위 대체**에 편합니다.

```sql
SELECT COALESCE(nickname, name, '익명') AS display_name FROM users;
```

주의할 점:

- **모든 인자의 형이 맞아야 합니다.** `COALESCE(amount, '없음')`처럼 숫자 컬럼에 문자열을 넣으면 `invalid input syntax for type numeric` 에러가 납니다. 화면용이라면 `COALESCE(amount::text, '없음')`으로 형을 맞춥니다.
- **필요한 만큼만 평가합니다.** 앞에서 NULL이 아닌 값을 찾으면 뒤 인자는 계산하지 않습니다.
- `NVL`, `IFNULL`, `ISNULL` 함수는 PostgreSQL에 없습니다(직접 만들지 않는 한 `function nvl does not exist` 에러).

## 2. NULLIF — 0으로 나누기 방지

`NULLIF(a, b)`는 a와 b가 같으면 NULL, 다르면 a를 돌려줍니다. 가장 흔한 용도는 **0으로 나누기 방지**입니다.

```sql
-- ERROR: division by zero
SELECT clicks / impressions FROM stats;

-- 분모가 0이면 NULL
SELECT clicks::numeric / NULLIF(impressions, 0) AS ctr FROM stats;

-- NULL 대신 0으로
SELECT COALESCE(clicks::numeric / NULLIF(impressions, 0), 0) AS ctr FROM stats;
```

빈 문자열을 NULL로 통일할 때도 씁니다: `NULLIF(trim(memo), '')`.

정수끼리 나누면 소수점이 버려지므로(`3 / 4 = 0`) 비율 계산은 한쪽을 `::numeric`으로 바꿉니다.

## 3. NULL 비교 — `= NULL`은 항상 실패

```sql
SELECT * FROM users WHERE phone = NULL;     -- 0행 (항상)
SELECT * FROM users WHERE phone IS NULL;    -- 올바름
SELECT * FROM users WHERE phone IS NOT NULL;
```

NULL은 "알 수 없음"이라 `NULL = NULL`도 참이 아니라 NULL입니다. `<>`도 마찬가지라서 다음 쿼리는 phone이 NULL인 행을 **빠뜨립니다**.

```sql
SELECT * FROM users WHERE phone <> '010-0000-0000';   -- NULL 행 제외됨
```

NULL까지 하나의 값처럼 비교하려면 `IS DISTINCT FROM`을 씁니다.

```sql
SELECT * FROM users WHERE phone IS DISTINCT FROM '010-0000-0000';  -- NULL 행 포함
```

변경 감지(값이 바뀐 행만 UPDATE)에도 유용합니다. ([UPSERT에서 바뀐 값만 갱신하기](/posts/postgresql-upsert-on-conflict/))

`NOT IN` 서브쿼리 결과에 NULL이 하나라도 있으면 결과가 0행이 되는 함정도 같은 이유입니다. 이럴 때는 `NOT EXISTS`를 쓰세요.

## 4. 집계 함수와 NULL

| 식 | NULL 처리 |
|---|---|
| `count(*)` | 모든 행을 셈 |
| `count(col)` | NULL은 세지 않음 |
| `sum`, `avg`, `min`, `max` | NULL은 무시, 전부 NULL이면 결과 NULL |
| `string_agg` | NULL은 건너뜀 |

```sql
-- 전부 NULL이거나 행이 없으면 sum은 0이 아니라 NULL
SELECT COALESCE(sum(amount), 0) FROM orders WHERE user_id = 999;
```

`avg(col)`은 NULL 행을 분모에서 뺍니다. NULL을 0으로 보고 평균을 내야 한다면 `avg(COALESCE(col, 0))`을 씁니다. 결과가 달라지니 의도를 먼저 정하세요.

문자열을 합치는 [STRING_AGG](/posts/postgresql-string-agg/)와 빈 날짜를 0으로 채우는 [generate_series + LEFT JOIN](/posts/postgresql-generate-series/)도 같은 COALESCE 패턴을 씁니다.

## 5. 문자열 연결과 NULL

```sql
SELECT 'a' || NULL;              -- NULL
SELECT concat('a', NULL, 'b');   -- 'ab'   (NULL을 빈 문자열로 취급)
SELECT concat_ws(', ', '서울', NULL, '강남');  -- '서울, 강남'
```

`||`는 하나라도 NULL이면 전체가 NULL입니다. 주소처럼 빈 칸이 있을 수 있는 값을 이어 붙일 때는 `concat_ws`가 편합니다.

## 6. 정렬과 NULL

PostgreSQL은 오름차순에서 NULL을 **마지막**, 내림차순에서 **처음**에 둡니다. 바꾸려면 명시합니다.

```sql
SELECT * FROM products ORDER BY price DESC NULLS LAST;
```

인덱스 정렬 방향과 맞추면 정렬 비용을 줄일 수 있습니다.

## 7. CASE로 더 복잡한 처리

```sql
SELECT CASE WHEN score IS NULL THEN '미응시'
            WHEN score >= 60  THEN '합격'
            ELSE '불합격' END AS result
FROM exams;
```

`COALESCE(a, b)`는 사실 `CASE WHEN a IS NOT NULL THEN a ELSE b END`의 줄임입니다.

## 정리

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| NULL → 기본값 (NVL, IFNULL) | `COALESCE(col, 기본값)` |
| 특정 값 → NULL | `NULLIF(col, 값)` |
| 0으로 나누기 방지 | `a / NULLIF(b, 0)` |
| NULL 검사 | `IS NULL`, `IS NOT NULL` |
| NULL 포함 비교 | `IS [NOT] DISTINCT FROM` |
| 합계가 NULL일 때 0 | `COALESCE(sum(x), 0)` |
| NULL 무시하고 문자열 연결 | `concat`, `concat_ws` |
