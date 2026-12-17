---
title: "[PostgreSQL] pg_stat_statements로 느린 쿼리 찾기 — 설치, 총 실행 시간 TOP 쿼리, 초기화"
date: '2026-12-17 09:00:00'
categories: ['PostgreSQL']
tags: ['PostgreSQL', 'SQL', 'pg_stat_statements', '성능']
description: "pg_stat_statements는 PostgreSQL에서 실행된 쿼리를 형태별로 묶어 호출 수·총 실행 시간·평균 시간을 모아 주는 확장입니다. shared_preload_libraries 설정과 CREATE EXTENSION 설치, 총 시간·평균 시간·호출 수 기준 TOP 쿼리 조회, 버전별 컬럼 이름(total_exec_time), 초기화와 RDS 설정을 정리합니다."
faq:
  - q: "pg_stat_statements는 어떻게 설치하나요?"
    a: "postgresql.conf의 shared_preload_libraries에 'pg_stat_statements'를 추가하고 서버를 재시작한 뒤, 조회할 DB에서 CREATE EXTENSION pg_stat_statements;를 실행합니다. AWS RDS·Aurora는 파라미터 그룹에 기본으로 들어 있는 경우가 많아 CREATE EXTENSION만 하면 됩니다."
  - q: "가장 느린 쿼리는 어떻게 찾나요?"
    a: "SELECT query, calls, total_exec_time, mean_exec_time FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20; 처럼 총 실행 시간 순으로 봅니다. 한 번 느린 쿼리보다 자주 실행돼 전체 시간을 많이 쓰는 쿼리를 먼저 고치는 것이 효과가 큽니다."
  - q: "column total_time does not exist 에러가 나요."
    a: "PostgreSQL 13부터 total_time·mean_time이 total_exec_time·mean_exec_time으로 이름이 바뀌었습니다. 12 이하에서는 total_time, 13 이상에서는 total_exec_time을 씁니다."
---

**결론부터:** `pg_stat_statements`를 켜 두면 실행된 쿼리를 **형태별로 묶어** 호출 수와 실행 시간을 누적해 줍니다. 느린 쿼리는 **총 실행 시간(`total_exec_time`) 순**으로 보는 것이 출발점입니다.

```sql
SELECT round(total_exec_time::numeric, 0) AS total_ms,
       calls,
       round(mean_exec_time::numeric, 2)  AS mean_ms,
       rows,
       left(query, 80)                    AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

## 1. 설치

### 직접 운영하는 서버

```ini
# postgresql.conf
shared_preload_libraries = 'pg_stat_statements'
pg_stat_statements.track = top      # top(기본) | all(함수 안 쿼리까지) | none
pg_stat_statements.max = 5000       # 보관할 쿼리 형태 수
```

`shared_preload_libraries`는 **서버 재시작**이 필요합니다. 재시작 후 조회할 DB에서 확장을 만듭니다.

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
SELECT count(*) FROM pg_stat_statements;   -- 동작 확인
```

설정 없이 `CREATE EXTENSION`만 하면 조회할 때 `pg_stat_statements must be loaded via "shared_preload_libraries"` 에러가 납니다.

### AWS RDS·Aurora

RDS PostgreSQL은 기본 파라미터 그룹의 `shared_preload_libraries`에 대부분 `pg_stat_statements`가 들어 있어 `CREATE EXTENSION`만 하면 됩니다. 빠져 있다면 사용자 지정 파라미터 그룹에서 추가하고 재부팅합니다.

## 2. 무엇을 기준으로 볼까

| 기준 | 정렬 컬럼 | 찾는 것 |
|---|---|---|
| 전체 부하 | `total_exec_time` | 서버 시간을 가장 많이 쓰는 쿼리 (먼저 고칠 대상) |
| 한 번이 느림 | `mean_exec_time` | 화면 응답이 느린 쿼리 |
| 너무 자주 | `calls` | N+1, 캐시하면 되는 쿼리 |
| 디스크 읽기 | `shared_blks_read` | 캐시에 없어 디스크를 많이 읽는 쿼리 |

평균 2초짜리가 하루 10번 도는 것보다, 평균 20ms짜리가 하루 100만 번 도는 쿼리가 서버를 더 씁니다. 그래서 첫 화면은 `total_exec_time`입니다.

### 전체 시간 중 비율

```sql
SELECT round(100 * total_exec_time / sum(total_exec_time) OVER (), 1) AS pct,
       calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       left(query, 80) AS query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

상위 몇 개가 전체의 대부분을 차지하는 경우가 많습니다. ([윈도우 함수 `sum() OVER ()`](/posts/40/))

### 캐시 적중률이 낮은 쿼리

```sql
SELECT left(query, 80) AS query, calls,
       shared_blks_hit, shared_blks_read,
       round(100.0 * shared_blks_hit / NULLIF(shared_blks_hit + shared_blks_read, 0), 1) AS hit_pct
FROM pg_stat_statements
ORDER BY shared_blks_read DESC
LIMIT 10;
```

분모가 0일 수 있어 `NULLIF`로 감쌉니다. ([COALESCE·NULLIF](/posts/postgresql-coalesce-null/))

## 3. 쿼리는 "형태"로 묶인다

`WHERE id = 1`과 `WHERE id = 2`는 `WHERE id = $1`이라는 **한 줄**로 합쳐집니다(`queryid`가 같음). 그래서 실제 파라미터 값은 볼 수 없습니다. 특정 값에서만 느린지 보려면 로그(`log_min_duration_statement`)나 `auto_explain`을 함께 씁니다.

```sql
-- 1초 넘는 쿼리를 실제 값과 함께 로그에 남기기
ALTER SYSTEM SET log_min_duration_statement = '1s';
SELECT pg_reload_conf();
```

## 4. 버전별 컬럼 이름

| 버전 | 총 시간 | 평균 |
|---|---|---|
| 12 이하 | `total_time` | `mean_time` |
| 13 이상 | `total_exec_time` | `mean_exec_time` |

13부터 계획 시간(`total_plan_time`, `pg_stat_statements.track_planning` 켰을 때)과 실행 시간이 나뉘었습니다. 오래된 블로그 쿼리를 복사하면 `column "total_time" does not exist` 에러가 나는 이유입니다. 버전은 `SELECT version();`으로 확인합니다. ([버전 확인 방법](/posts/85/))

## 5. 초기화 — 개선 전후 비교

통계는 서버 시작(또는 마지막 초기화) 이후 누적입니다. 인덱스를 추가한 효과를 보려면 초기화하고 일정 시간 뒤 다시 봅니다.

```sql
SELECT pg_stat_statements_reset();
```

초기화는 기본적으로 superuser(또는 권한을 받은 역할)만 가능합니다. RDS에서는 `rds_superuser`로 실행합니다.

## 6. 찾은 다음엔

1. 상위 쿼리를 `EXPLAIN (ANALYZE, BUFFERS)`로 실행 계획을 봅니다.
2. Seq Scan이 큰 테이블에서 보이면 인덱스가 있는지, 있는데 왜 안 쓰는지 확인합니다. ([인덱스가 있는데 안 쓰는 진짜 이유](/posts/postgresql-planner-3-why-not-index/))
3. 예상 행 수(rows)와 실제가 크게 다르면 통계 문제입니다. ([플래너는 통계를 보고 결정한다](/posts/postgresql-planner-1-statistics/))
4. 고친 뒤 `pg_stat_statements_reset()`으로 초기화하고 전후를 비교합니다.

## 주의점

- **오버헤드:** 실행마다 통계를 갱신하지만 부하는 보통 몇 % 이내라 운영에서도 켜 두는 경우가 일반적입니다.
- **쿼리 원문 노출:** 일반 쿼리의 상수는 `$1`처럼 정규화되지만, DDL 같은 유틸리티 문장은 원문에 가깝게 저장될 수 있습니다. 다른 사용자의 쿼리 문장은 superuser나 `pg_read_all_stats` 역할만 볼 수 있으니 이 권한은 필요한 사람에게만 줍니다.
- **`max`를 넘으면** 적게 실행된 형태부터 버려집니다. `pg_stat_statements_info`(14+)의 `dealloc` 값이 계속 늘면 `max`를 키웁니다.
