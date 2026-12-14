---
title: "[PostgreSQL] 중복 데이터 찾기·삭제 — GROUP BY HAVING, ROW_NUMBER, ctid로 하나만 남기기"
date: '2026-12-14 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', '중복 제거', 'ROW_NUMBER']
description: "PostgreSQL에서 중복 행은 GROUP BY ... HAVING count(*) > 1로 찾고, ROW_NUMBER() OVER (PARTITION BY ...)로 순번을 매긴 뒤 2번 이후를 DELETE해 하나만 남깁니다. 기본 키가 없을 때 ctid 사용, DISTINCT ON 조회, 대용량 삭제 시 주의점과 재발 방지 유니크 인덱스까지 정리합니다."
faq:
  - q: "PostgreSQL에서 중복 데이터는 어떻게 찾나요?"
    a: "SELECT email, count(*) FROM users GROUP BY email HAVING count(*) > 1; 처럼 중복 기준 컬럼으로 GROUP BY하고 HAVING count(*) > 1로 거릅니다. 여러 컬럼 조합이 기준이면 GROUP BY에 모두 적습니다."
  - q: "중복 행 중 하나만 남기고 삭제하려면?"
    a: "ROW_NUMBER() OVER (PARTITION BY 기준컬럼 ORDER BY id)로 그룹마다 순번을 매기고, 순번이 2 이상인 행의 id를 DELETE합니다. 기본 키가 없으면 id 대신 시스템 컬럼 ctid를 씁니다."
  - q: "삭제 후 중복이 다시 생기지 않게 하려면?"
    a: "기준 컬럼에 유니크 인덱스(CREATE UNIQUE INDEX)를 만듭니다. 이후 중복 INSERT는 에러가 나므로, 들어올 때 무시하거나 갱신하려면 INSERT ... ON CONFLICT를 씁니다."
---

**결론부터:** 중복은 `GROUP BY 기준 HAVING count(*) > 1`로 **찾고**, `ROW_NUMBER() OVER (PARTITION BY 기준 ORDER BY id)`로 순번을 매겨 **2번 이후를 삭제**하면 하나만 남습니다.

```sql
-- 찾기
SELECT email, count(*) FROM users GROUP BY email HAVING count(*) > 1;

-- 가장 먼저 들어온 행(id가 가장 작은 것)만 남기고 삭제
DELETE FROM users
WHERE id IN (
  SELECT id FROM (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY id) AS rn
    FROM users
  ) t
  WHERE rn > 1
);
```

## 예제 테이블

```sql
CREATE TABLE users (
  id         bigserial PRIMARY KEY,
  email      text,
  name       text,
  created_at timestamptz DEFAULT now()
);

INSERT INTO users (email, name) VALUES
  ('a@example.com', 'A'), ('a@example.com', 'A2'),
  ('b@example.com', 'B'),
  ('c@example.com', 'C'), ('c@example.com', 'C2'), ('c@example.com', 'C3');
```

## 1. 중복 찾기

### 개수만

```sql
SELECT email, count(*) AS cnt
FROM users
GROUP BY email
HAVING count(*) > 1
ORDER BY cnt DESC;
```

| email | cnt |
|---|---|
| c@example.com | 3 |
| a@example.com | 2 |

여러 컬럼 조합이 기준이면 `GROUP BY email, name`처럼 모두 적습니다. 대소문자·공백 차이까지 같은 값으로 보려면 `GROUP BY lower(trim(email))`로 정규화합니다.

### 중복된 행 전체 보기

```sql
SELECT *
FROM (
  SELECT *, count(*) OVER (PARTITION BY email) AS cnt
  FROM users
) t
WHERE cnt > 1
ORDER BY email, id;
```

윈도우 함수 `count(*) OVER`를 쓰면 행을 줄이지 않고 각 행 옆에 그룹 개수를 붙일 수 있습니다. ([윈도우 함수](/posts/40/)) 중복된 id 목록만 한 줄로 보려면 `STRING_AGG(id::text, ',')`도 편합니다. ([STRING_AGG](/posts/postgresql-string-agg/))

## 2. 하나만 남기고 삭제

어느 행을 남길지 `ORDER BY`로 정합니다.

| 남길 행 | ORDER BY |
|---|---|
| 가장 먼저 들어온 것 | `ORDER BY id` |
| 가장 최근 것 | `ORDER BY created_at DESC` |
| 값이 채워진 것 우선 | `ORDER BY (name IS NULL), id` |

```sql
-- 최근 행만 남기기
DELETE FROM users
WHERE id IN (
  SELECT id FROM (
    SELECT id, ROW_NUMBER() OVER (PARTITION BY email ORDER BY created_at DESC, id DESC) AS rn
    FROM users
  ) t
  WHERE rn > 1
);
```

`ORDER BY`에 동점이 생길 수 있으면 `id` 같은 유일한 컬럼을 마지막에 붙여야 실행할 때마다 같은 행이 남습니다.

### 셀프 조인으로 (짧게)

```sql
DELETE FROM users a
USING users b
WHERE a.email = b.email
  AND a.id > b.id;      -- 같은 email 중 id가 큰 쪽 삭제 → 가장 작은 id만 남음
```

짧지만 중복이 많은 그룹에서는 조인 조합이 늘어나 느려질 수 있습니다. 큰 테이블은 `ROW_NUMBER` 방식이 예측하기 쉽습니다.

## 3. 기본 키가 없을 때 — ctid

모든 컬럼이 똑같은 완전 중복 행은 id로 구분할 수 없습니다. 이때는 행의 물리적 위치를 나타내는 시스템 컬럼 `ctid`를 씁니다.

```sql
DELETE FROM logs
WHERE ctid IN (
  SELECT ctid FROM (
    SELECT ctid, ROW_NUMBER() OVER (PARTITION BY event_id, created_at ORDER BY ctid) AS rn
    FROM logs
  ) t
  WHERE rn > 1
);
```

`ctid`는 UPDATE나 VACUUM FULL 후 바뀔 수 있으므로 **한 문장 안에서만** 쓰고, 값을 저장해 두었다가 나중에 쓰면 안 됩니다.

## 4. 삭제하지 않고 조회만 중복 없이 — DISTINCT ON

```sql
-- email마다 가장 최근 행 하나
SELECT DISTINCT ON (email) *
FROM users
ORDER BY email, created_at DESC;
```

`DISTINCT ON`은 PostgreSQL 전용 문법으로, 괄호 안 컬럼 기준 그룹마다 `ORDER BY` 첫 행만 돌려줍니다. `ORDER BY`의 앞부분은 `DISTINCT ON` 컬럼과 같아야 합니다.

## 5. 대용량 테이블에서 삭제할 때

- **먼저 SELECT로 개수 확인:** `DELETE`를 `SELECT count(*)`로 바꿔 지울 행 수를 먼저 봅니다. 트랜잭션 안에서 `BEGIN; DELETE ...; SELECT ...; ROLLBACK/COMMIT;`으로 확인하는 것도 안전합니다.
- **나눠서 지우기:** 수백만 행을 한 번에 지우면 잠금이 오래가고 WAL이 크게 쌓입니다. `id` 범위로 나눠 여러 번 실행하세요.
- **삭제 후 VACUUM:** DELETE는 행을 바로 지우지 않고 죽은 튜플로 남깁니다. 많이 지웠다면 `VACUUM (ANALYZE) users;`로 정리하고 통계를 갱신합니다. ([VACUUM 해도 디스크가 안 줄어드는 이유](/posts/postgresql-vacuum-1-disk-not-returned/))

## 6. 재발 방지 — 유니크 인덱스

```sql
CREATE UNIQUE INDEX CONCURRENTLY users_email_uq ON users (lower(email));
```

중복이 남아 있으면 인덱스 생성이 실패하므로 정리를 먼저 합니다. `CONCURRENTLY`는 운영 중 쓰기를 막지 않지만 트랜잭션 블록 안에서는 쓸 수 없습니다.

이후 같은 값이 들어오면 에러 대신 무시하거나 갱신하도록 `INSERT ... ON CONFLICT`를 씁니다. ([UPSERT — ON CONFLICT](/posts/postgresql-upsert-on-conflict/))

## 정리

| 하고 싶은 것 | 쓰는 것 |
|---|---|
| 중복 값·개수 | `GROUP BY ... HAVING count(*) > 1` |
| 중복 행 전체 | `count(*) OVER (PARTITION BY ...)` |
| 하나만 남기고 삭제 | `ROW_NUMBER() ... WHERE rn > 1` → DELETE |
| PK 없는 완전 중복 | `ctid` |
| 조회만 중복 없이 | `DISTINCT ON (...) ... ORDER BY` |
| 재발 방지 | `CREATE UNIQUE INDEX` + `ON CONFLICT` |
