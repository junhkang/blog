---
title: "[PostgreSQL] JSONB 조회 방법 — ->, ->> 연산자, @> 포함 검색, 값 수정(jsonb_set)과 인덱스"
date: '2026-12-21 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', 'JSONB']
description: "PostgreSQL JSONB 컬럼은 ->로 JSON 값을, ->>로 텍스트 값을 꺼내고, @>로 포함 여부를 검색합니다. 중첩 경로(#>>), 배열 펼치기(jsonb_array_elements), 키 존재 확인(?), 값 수정(jsonb_set, ||), 키 삭제(-), JSON과 JSONB 차이, GIN 인덱스까지 예제로 정리합니다."
faq:
  - q: "JSONB에서 ->와 ->>의 차이는?"
    a: "->는 결과를 jsonb로, ->>는 text로 돌려줍니다. data->'name'은 \"홍길동\"처럼 따옴표가 붙은 JSON 값, data->>'name'은 홍길동이라는 문자열입니다. WHERE 비교나 화면 출력에는 보통 ->>를 씁니다."
  - q: "JSONB 컬럼에서 특정 값을 가진 행을 빠르게 찾으려면?"
    a: "WHERE data @> '{\"status\":\"paid\"}'처럼 포함 연산자 @>를 쓰고, CREATE INDEX ON orders USING gin (data jsonb_path_ops);로 GIN 인덱스를 만듭니다. 특정 키 하나만 자주 조회한다면 ((data->>'status'))에 B-tree 표현식 인덱스를 만드는 편이 작고 빠릅니다."
  - q: "JSONB 안의 값 하나만 수정하려면?"
    a: "UPDATE t SET data = jsonb_set(data, '{address,city}', '\"부산\"') WHERE id = 1; 처럼 jsonb_set(원본, 경로 배열, 새 값)을 씁니다. 최상위 키 여러 개를 덮어쓸 때는 data || '{\"a\":1}'처럼 || 연산자가 간단합니다."
---

**결론부터:** JSONB에서 값을 꺼낼 때는 `->`(JSON으로)·`->>`(텍스트로), 조건 검색은 `@>`(포함), 수정은 `jsonb_set` 또는 `||`을 씁니다.

```sql
SELECT data->>'name'             AS name,      -- 텍스트
       data->'address'->>'city'  AS city,      -- 중첩
       data#>>'{tags,0}'         AS first_tag  -- 경로로
FROM users
WHERE data @> '{"grade":"vip"}';               -- 포함 검색
```

## 예제 테이블

```sql
CREATE TABLE users (
  id   bigserial PRIMARY KEY,
  data jsonb NOT NULL
);

INSERT INTO users (data) VALUES
 ('{"name":"홍길동","age":32,"grade":"vip","address":{"city":"서울"},"tags":["sql","java"]}'),
 ('{"name":"김영희","age":27,"grade":"basic","address":{"city":"부산"},"tags":["python"]}');
```

## 1. 값 꺼내기 — `->`, `->>`, `#>`, `#>>`

| 연산자 | 결과 형 | 예 | 결과 |
|---|---|---|---|
| `->'키'` | jsonb | `data->'name'` | `"홍길동"` |
| `->>'키'` | text | `data->>'name'` | `홍길동` |
| `->숫자` | jsonb | `data->'tags'->0` | `"sql"` |
| `#>'{경로}'` | jsonb | `data#>'{address,city}'` | `"서울"` |
| `#>>'{경로}'` | text | `data#>>'{address,city}'` | `서울` |

숫자 비교는 텍스트를 형 변환해야 합니다.

```sql
SELECT * FROM users WHERE (data->>'age')::int >= 30;
```

`data->'age' >= 30`처럼 쓰면 `operator does not exist: jsonb >= integer` 에러가 납니다.

## 2. 조건 검색

```sql
-- 포함: 이 키-값을 포함하는가 (GIN 인덱스 사용 가능)
WHERE data @> '{"grade":"vip"}'
WHERE data @> '{"address":{"city":"서울"}}'
WHERE data @> '{"tags":["sql"]}'          -- 배열에 'sql'이 있는가

-- 키 존재
WHERE data ? 'grade'                      -- 키가 있는가
WHERE data ?| array['email','phone']      -- 하나라도
WHERE data ?& array['email','phone']      -- 모두

-- 텍스트 비교 (B-tree 표현식 인덱스 사용 가능)
WHERE data->>'grade' = 'vip'
```

`@>`와 `->>` 비교는 결과가 같아 보여도 쓸 수 있는 인덱스가 다릅니다(아래 6장).

### JSONPath (PostgreSQL 12+)

```sql
SELECT * FROM users WHERE data @? '$.tags[*] ? (@ == "java")';
SELECT jsonb_path_query(data, '$.address.city') FROM users;
```

## 3. 배열·객체 펼치기

```sql
-- 배열 원소를 행으로
SELECT u.id, t.tag
FROM users u, jsonb_array_elements_text(u.data->'tags') AS t(tag);

-- 객체의 키-값을 행으로
SELECT key, value FROM users, jsonb_each_text(data) WHERE id = 1;

-- 배열 길이
SELECT jsonb_array_length(data->'tags') FROM users;
```

반대로 행을 JSON으로 묶을 때는 `jsonb_agg`, `jsonb_build_object`를 씁니다.

```sql
SELECT data->>'grade' AS grade,
       jsonb_agg(data->>'name') AS names
FROM users GROUP BY 1;
```

문자열로 이어 붙이는 [STRING_AGG](/posts/postgresql-string-agg/)와 같은 자리에서 쓰는 집계 함수입니다.

## 4. 값 수정·추가·삭제

```sql
-- 중첩 값 하나 바꾸기 (경로가 없으면 기본적으로 추가)
UPDATE users SET data = jsonb_set(data, '{address,city}', '"대구"') WHERE id = 1;

-- 최상위 키 덮어쓰기·추가
UPDATE users SET data = data || '{"grade":"gold","email":"a@example.com"}' WHERE id = 1;

-- 키 삭제
UPDATE users SET data = data - 'email' WHERE id = 1;
UPDATE users SET data = data #- '{address,city}' WHERE id = 1;   -- 중첩 키 삭제
```

`jsonb_set`의 새 값은 **JSON 형식**이어야 하므로 문자열은 `'"대구"'`처럼 큰따옴표를 넣습니다. 컬럼 값을 넣을 때는 `to_jsonb(컬럼)`으로 감쌉니다.

`||`는 **최상위만** 합칩니다. `data || '{"address":{"zip":"123"}}'`는 address 객체 전체를 바꿔 city가 사라집니다. 중첩 키는 `jsonb_set`을 쓰세요.

값이 NULL인 키를 다룰 때 `->>` 결과가 SQL NULL이 되는 점은 [COALESCE](/posts/postgresql-coalesce-null/)로 처리합니다.

## 5. JSON vs JSONB

| | json | jsonb |
|---|---|---|
| 저장 | 입력 문자열 그대로 | 파싱된 바이너리 |
| 키 순서·공백·중복 키 | 보존 | 정리됨(마지막 중복 키만 남음) |
| 조회 속도 | 매번 파싱 | 빠름 |
| 인덱스(GIN) | 불가 | 가능 |
| `@>`, `?` 연산자 | 없음 | 있음 |

원문을 그대로 보관해야 하는 로그가 아니라면 **jsonb**를 씁니다.

## 6. 인덱스

```sql
-- @>, ?, ?|, ?& 전부 지원
CREATE INDEX ON users USING gin (data);

-- @> 만 쓴다면 더 작고 빠름
CREATE INDEX ON users USING gin (data jsonb_path_ops);

-- 특정 키 하나를 = / 범위로 자주 조회
CREATE INDEX ON users ((data->>'grade'));
```

GIN은 `data->>'grade' = 'vip'` 같은 텍스트 비교에는 쓰이지 않습니다. 조회 패턴에 맞춰 `@>` + GIN, 또는 표현식 B-tree를 고릅니다. GIN 구조는 [GIN 인덱스란](/posts/10/)에 정리했습니다.

## 주의점

- **자주 조회·조인하는 값은 컬럼으로:** JSONB 안의 값은 통계가 부족해 플래너가 행 수를 잘못 추정하기 쉽습니다. 검색·정렬·조인 기준이 되는 값은 일반 컬럼으로 빼는 편이 낫습니다. ([플래너는 통계를 보고 결정한다](/posts/postgresql-planner-1-statistics/))
- **큰 문서 일부 수정도 전체를 다시 씀:** `jsonb_set`으로 한 키만 바꿔도 행 전체가 새 버전으로 기록됩니다. 자주 바뀌는 카운터 같은 값은 JSONB에 두지 마세요.
