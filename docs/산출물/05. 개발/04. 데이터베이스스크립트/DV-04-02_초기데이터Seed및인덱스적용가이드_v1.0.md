# 초기 데이터(Seed) 및 인덱스 적용 가이드

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `DV-04-02` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전 / 작성일** | `v1.0` / 2026-12-02 |
| **대상 DB** | PostgreSQL 16 (`ghub_tdms`) |
| **분류** | `05. 개발 > 04. 데이터베이스스크립트` |

---

## 1. PostgreSQL 확장 모듈 및 튜닝 적용

### 1.1 필수 확장 3종 (`0001_extensions.sql`)
| 확장명 | 용도 | 주요 적용 테이블/인덱스 |
|---|---|---|
| `ltree` | EPC 계층 폴더 경로 및 서브트리 고속 조회 | `folders.path` + GiST 인덱스(`ix_folders_path`) |
| `pg_trgm` | 한글·도면번호 부분일치(`ILIKE '%...%'`) 가속 | `documents.search_text`, `mdb_files` GIN 인덱스 |
| `pgcrypto` | UUID/난수·암호화 유틸리티 지원 | 인증·토큰·세션 생성 |

### 1.2 PostgreSQL 운영 튜닝 기준 (`deploy/postgresql.tuning.conf`)
- `jit = off`: 짧은 OLTP 조회 쿼리에서 JIT 컴파일 오버헤드 제거(필수).
- `log_min_duration_statement = 200`: 200ms 이상 슬로우 쿼리 상시 기록.
- `shared_preload_libraries = 'pg_stat_statements'`: 주간 Top 20 쿼리 성능 관측.

---

## 2. 마이그레이션 및 시드 실행 절차

```bash
# 1. 현재 스키마 적용 상태 및 해시 무결성 확인
pnpm db:status

# 2. 미적용 마이그레이션 순차 적용 (0001 ~ 0032)
pnpm db:migrate

# 3. 기본 시드 적재 (그룹·계정·권한·기본 폴더·메뉴·기준정보)
pnpm db:seed

# 4. 시드 계정 Scrypt 비밀번호 해시 적용 (초기: ghub + 아이디)
node db/seed/hash.mjs

# 5. (개발/검증 환경 한정) 샘플 TDB/MDB Blob 파일 생성
node db/tools/seed-files.mjs
node db/tools/seed-mdb.mjs
```

> **주의**: `db/migrate.mjs`는 `schema_migrations`에 저장된 파일별 SHA-256 해시를 검증한다. 이미 적용된 마이그레이션 SQL을 수정하면 배포가 즉시 중단되므로, 스키마 변경은 반드시 새 순번 파일(`0033_...sql`)로 추가한다.

---

## 3. 핵심 성능 인덱스 및 DB 트리거 요약

### 3.1 주요 성능 인덱스 전략
| 인덱스명 | 대상 테이블 | 유형 | 설계 목적 및 실측 효과 |
|---|---|---|---|
| `ix_documents_recent` (`0008`) | `documents` | Partial B-Tree (`updated_at DESC, id DESC`) | Isometric·보관 제외 1페이지 조기 종료 (`51ms → 0.2ms`) |
| `ix_documents_browse` | `documents` | B-Tree (`folder_id, updated_at DESC, id DESC`) | 특정 말단 폴더 내 고속 조회 (`0.54ms`) |
| `ix_folders_path` | `folders` | GiST (`ltree`) | 서브트리 ID 조회 `0.64ms`, 폴더 이동 `8.16ms` |
| `ix_documents_search` / `ix_mdb_files_search` | `documents`, `mdb_files` | GIN (`gin_trgm_ops`) | 한글·도면번호 부분일치 `1.57ms ~ 9.44ms` |
| `ix_jobs_pick` | `jobs` | Partial B-Tree (`state='queued'`) | 워커 `SKIP LOCKED` 즉각 선점 |
| `ix_files_current` (`0021`) | `files` | Partial Unique | 자료별 현재본 세트(DWG+PDF) 정합성 보장 |
| `audit_log` 월 파티션 + BRIN | `audit_log` | Partition + BRIN | 연 50만 건 × 10년 감사 로그 경량 보관 |

### 3.2 핵심 DB 함수·트리거 (`0006`, `0007`)
- `folder_create` / `folder_reparent`: 폴더 생성·이동 시 순환 참조 차단 및 `ltree` 경로 일괄 갱신.
- `trg_document_count` / `trg_mdb_file_count`: 자료 추가·보관·이동 시 폴더별 자료 수 실시간 집계.
- `notify_job_enqueued`: `jobs` INSERT 시 `pg_notify('job_enqueued', ...)` 자동 발행.
- `trg_audit_immutable`: `audit_log`의 `UPDATE` / `DELETE`를 DB 엔진 수준에서 영구 차단.
