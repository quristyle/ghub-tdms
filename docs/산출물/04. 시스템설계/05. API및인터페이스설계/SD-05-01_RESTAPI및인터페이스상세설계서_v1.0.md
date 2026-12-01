# REST API 및 인터페이스 상세 설계서

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `SD-05-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전** | `v1.0` |
| **작성 기준일** | 2026-12-01 |
| **기준 소스** | `packages/contracts/src/*`, `packages/api/src/app.ts`, `modules/*` (211개 런타임 엔드포인트) |
| **분류** | `04. 시스템설계 > 05. API및인터페이스설계` |

---

## 1. REST API 공통 규약

### 1.1 엔드포인트 주소 및 프록시 규칙
- **외부 클라이언트 호출 경로**: `https://<host>/api/<resource>`
- **내부 라우트 경로**: 웹 컨테이너 Nginx(`web-nginx.conf`)가 `/api/` 접두사를 제거하여 `http://tdms_api/`(`api:8080`)로 전달한다. (예: 외부 `GET /api/auth/me` → Fastify `GET /auth/me`)
- **프로토콜 및 인코딩**: JSON (`Content-Type: application/json; charset=utf-8`), 파일 업로드는 `multipart/form-data`(최대 2GB, 최대 50파일), 실시간 진행률은 SSE (`text/event-stream`).

### 1.2 인증·세션·보안 헤더 규약
- **세션 쿠키**: `tdms_sid` (`HttpOnly`, `SameSite=Strict`, 운영 `Secure`, 유효 12시간). 브라우저는 `credentials: 'same-origin'`으로 자동 전송한다.
- **CSRF 보호**: 상태 변경 메서드(`POST`/`PUT`/`PATCH`/`DELETE`)에 `Origin` 헤더가 존재할 경우 `X-Forwarded-Host` 또는 `Host`와 일치해야 하며, 불일치 시 `403 CROSS_ORIGIN_WRITE`를 반환한다.
- **추적 헤더**: 웹 Nginx가 `X-Request-Id`를 생성·전달하며, Fastify 로그(`pino`)와 `audit_log.request_id`에 동일 기록된다.

### 1.3 Keyset 커서 페이징 및 쿼리스트링 규약 (`@tdms/contracts/common.ts`)
- **요청 (`PageQuery`)**: `?cursor=<base64url>&limit=100` (`limit`: 1~2,000, 기본 100). `OFFSET`을 사용하지 않고 `(sortValue, id)` base64url 커서로 전 페이지 일정 응답속도를 보장한다.
- **응답 (`pageResult`)**: `{ "items": [...], "nextCursor": "string|null", "total": "number|null" }` (`total`은 첫 페이지에서만 계산하고 후속 페이지는 `null` 반환).
- **불리언 파라미터 (`BoolParam`)**: `'true'|'1'|'yes'` → `true`, `'false'|'0'|'no'` → `false` 명시 변환 (JS `Boolean("false") === true` 함정 차단).
- **복수 선택 필터**: 배열 파라미터는 동일 키 반복(`?screen=TDB조회&screen=MDB조회`) 형식을 사용한다.

### 1.4 공통 오류 응답 규격 (`ErrorResponse`)

```json
{
  "code": "FORBIDDEN",
  "message": "권한이 없습니다.",
  "requiredPermission": "screen.tdb_editor.document",
  "detail": {}
}
```

| HTTP 상태 | 대표 `code` | 의미 및 클라이언트 처리 |
|:---:|---|---|
| `400` | `VALIDATION_FAILED` | Zod 또는 Fastify 스키마 검증 실패 (`detail.issues` 포함) |
| `401` | `UNAUTHORIZED`, `MFA_EXPIRED` | 미로그인 또는 세션 만료 (`api.ts`가 단일 `ReauthenticationModal` 호출 후 자동 재시도) |
| `403` | `FORBIDDEN`, `PASSWORD_CHANGE_REQUIRED`, `CROSS_ORIGIN_WRITE` | 권한 미보유(`requiredPermission` 포함), 초기 비밀번호 변경 강제, CSRF 출처 위반 |
| `404` | `NOT_FOUND` | 대상 리소스 미존재 |
| `409` | `DUPLICATE`, `FOLDER_NOT_EMPTY`, `ALREADY_REVIEWED`, `MFA_SECRET_UNREADABLE` | 도메인 상태 충돌·중복 |
| `413` / `415` | `PAYLOAD_TOO_LARGE` / `UNSUPPORTED_MEDIA_TYPE` | 2GB 업로드 상한 초과 / 미지원 미디어 타입 |
| `422` | `CONTENT_MISMATCH`, `EMPTY_FILE`, `REV_TAIL`, `MFA_INVALID`, `ZIP_LIMIT` | 형식은 맞으나 업무 규칙 위반 (매직바이트 불일치, 리비전 표기 오류 등) |
| `429` | `ACCOUNT_LOCKED` | 계정 5회 또는 IP 20회 실패로 15분 잠금 |
| `500` / `503` | `INTERNAL_ERROR` / `SERVICE_UNAVAILABLE` | 미처리 내부 오류(스택 미노출) / 배포·점검 중 Nginx `@api_down` 응답 |

---

## 2. 도메인별 API 구성 요약 (총 211개 엔드포인트)

| 모듈 | 건수 | GET | POST | PATCH | PUT | DELETE | 주요 기능 영역 |
|---|---:|---:|---:|---:|---:|---:|---|
| `app` | 1 | 1 | 0 | 0 | 0 | 0 | 헬스체크 (`/health`) |
| `auth` | 10 | 2 | 6 | 0 | 2 | 0 | 로그인, TOTP MFA, 로그아웃, 내 정보/권한/메뉴, 프로필·레이아웃, 비밀번호 변경/미루기 |
| `folders` | 1 | 1 | 0 | 0 | 0 | 0 | TDB/MDB 지연 로딩 폴더 트리 (`/folders`) |
| `documents` | 12 | 9 | 3 | 0 | 0 | 0 | TDB 목록/상세/이력/네비게이션/원본·사본 조회/리비전 비고 |
| `files` | 5 | 5 | 0 | 0 | 0 | 0 | TDB·MDB 파일 다운로드, 인라인 열람, DWG/DXF 렌디션 상태 및 변환 PDF 열람 |
| `imports` | 17 | 6 | 11 | 0 | 0 | 0 | 반입 Zip/선택 반입 실행, 검수 대기 승인/반려, 확인 필요 재첨부/경로재선택/재검수/반려 |
| `editor` | 22 | 5 | 15 | 2 | 0 | 0 | TDB 폴더·자료 CRUD, 단건/일괄 교체, 신규/Zip 등록, 삭제·폐기 보관함, 짝 폴더 병합 |
| `distributions` | 10 | 6 | 4 | 0 | 0 | 0 | 반출 실행(Zip 작업), 반출이력·Zip별·미입고 조회, 수동 반납, 반출 Zip 다운로드, 비고 |
| `mdb` + `mdb_browse` | 60 | 26 | 24 | 7 | 0 | 3 | MDB 조회/상세/미리보기/다운로드Zip, 편집/등록/교체/보관함, Tag이력, 타입목록 3종(18건) |
| `cart` | 10 | 2 | 4 | 2 | 0 | 2 | 반출대기함 계층 폴더 CRUD, 도면 담기/이동/제거 |
| `favorites` | 9 | 4 | 2 | 1 | 0 | 2 | PDF 마크업 보관 저장·목록·상세·수정·삭제·대상 매칭 |
| `stamps` | 5 | 2 | 1 | 0 | 1 | 1 | 도면 마크업 스탬프 조회 및 관리자 등록/수정/삭제 |
| `catalog` | 10 | 2 | 6 | 2 | 0 | 0 | 공사(`/projects`)·업체(`/vendors`) 추가·이름변경·숨김/숨김해제 |
| `jobs` | 6 | 4 | 2 | 0 | 0 | 0 | 전량 엑셀 내보내기 요청, 내 작업 목록/상세/취소, SSE 진행률, 결과 다운로드 |
| `admin` | 33 | 13 | 12 | 2 | 4 | 2 | 감사로그, 사용자·협력사·그룹 CRUD, 36리프/개인/메뉴CRUD 권한, 동적 메뉴, 백업 관리 |
| **합계** | **211** | **88** | **94** | **14** | **7** | **8** | **PUBLIC 6 · AUTH 49 · anyPerm 14 · perm 142** |

---

## 3. 주요 핵심 API 상세 계약

### 3.1 인증 및 2차 인증 (`auth`)
- **`POST /auth/login`** (`PUBLIC`, 감사: 로그인/로그인)
  - 요청: `{ loginId: string, password: string, skipMfa?: boolean }`
  - 응답 (`200 LoginResult` 분기 Union):
    - 세션 즉시 발급: `{ ok: true, mfa: "none", mustChangePassword: boolean }` + `Set-Cookie: tdms_sid`
    - 2차 인증 확인 대기: `{ ok: true, mfa: "verify", challenge: string, expiresInSec: 300 }`
    - 2차 인증 최초 등록: `{ ok: true, mfa: "enroll", challenge: string, expiresInSec: 900, enrollment: { secret, otpauthUrl, qrSvg, issuer, account } }`
- **`POST /auth/mfa`** (`PUBLIC`, 감사: 로그인/2차 인증)
  - 요청: `{ challenge: string, code: string(6자리) }`
  - 응답 (`200`): `{ ok: true, mustChangePassword: boolean, enrolled: boolean }` + `Set-Cookie: tdms_sid`
- **`GET /auth/me`** (`AUTHENTICATED`)
  - 응답 (`200 MeResponse`): 사용자 프로필, `role`, `permissions: string[]`(36리프 중 보유분), `menu`(접근 허용·활성 메뉴 정렬 목록), `menuPermissions: Record<code, {canView, canCreate, canRead, canUpdate, canDelete}>`, `layoutMode`, `sidebarPinned`.

### 3.2 파일 전송 및 DWG 미리보기 렌디션 (`files`)
- **`GET /files/:id/view`** (`TDB_READ`, 감사: 자료 상세/열람) / **`GET /files/:id/download`** (`TDB_READ`, 감사: 자료 상세/다운로드)
  - 응답: 운영 환경 `X-Accel-Redirect: /_blob/{hex[0:2]}/{hex[2:4]}/{hex}` + `Content-Disposition`(inline/attachment, RFC 5987) + `X-Content-Type-Options: nosniff`.
- **`GET /files/:id/rendition`** (`TDB_READ`)
  - 동작: DWG/DXF 원본의 `preview_renditions` 캐시 확인. 미존재 시 `convert_preview` 비동기 작업을 `jobs`에 등록하고 `{ state: "pending", error: null }` 반환. 완료 시 `{ state: "done", error: null }` 반환 → 클라이언트가 `GET /files/:id/preview`를 PDF 뷰어로 로드.

### 3.3 편집기 Zip 2단계 업로드 계약 (`editor`)
- **`POST /editor/zip-register`** (`permission('screen.tdb_editor.zip_register')`, `multipart/form-data`)
  - 1차 호출(파일 포함): 중앙 디렉터리 사전 검증 후 확인 필요 항목(위험 경로·중복·편측) 발견 시 `200 { needsConfirmation: true, token, unsafePaths, duplicates, partial, pairFolders }`.
  - 2차 호출(`token` + `confirm*` 플래그, 파일 재전송 불필요): 티켓 검증(30분 TTL, 요청 사용자 일치) 후 `202 { jobId }` 반환 → 백그라운드 해제·등록 및 SSE 진행률 제공.

---

## 4. 비동기 작업 및 SSE 진행률 인터페이스 (`jobs`)

### 4.1 비동기 요청 → SSE 스트림 → 결과 다운로드 시퀀스
1. **작업 발행 (`202 Accepted`)**: `POST /jobs/excel-export`, `POST /distributions/execute`, `POST /mdb/download-zip`, `POST /backup/run`, `POST /imports/zip` 등 → `{ "jobId": 123 }` 즉시 반환.
2. **SSE 진행률 구독**: `GET /jobs/:id/stream`
   - 응답 헤더: `Content-Type: text/event-stream`, `Cache-Control: no-cache, no-transform`, `Connection: keep-alive`, `X-Accel-Buffering: no`.
   - 이벤트 페이로드 (1초 주기, 종결 상태 `done`|`failed`|`canceled` 도달 시 서버가 스트림 종료):
     ```text
     data: {"id":123,"kind":"excel_export","state":"running","progress":45,"progressNote":"4,000행 기록","error":null,"result":null,"createdAt":"...","finishedAt":null}
     ```
3. **결과 다운로드**: `GET /jobs/:id/download` → `jobs.result.{sha256, filename, byteSize}` 기반으로 `X-Accel-Redirect` 직송. (백업 결과물은 `GET /backup/runs/:id/download`로 `BACKUP_ROOT`에서 별도 제공)

---

## 5. 내부 프로세스 간 인터페이스 계약 (API ↔ PostgreSQL ↔ Python Worker)

| 인터페이스 채널 | 방향 | 메커니즘 | 페이로드 / 계약 |
|---|---|---|---|
| **작업 발행 알림** | API → PG → Worker | `jobs` INSERT 트리거 `trg_jobs_notify` → `NOTIFY job_enqueued` | `job.id` 텍스트. 워커는 `FOR UPDATE SKIP LOCKED`로 `priority, id` 순 원자적 획득 |
| **작업 페이로드** | API → Worker | `jobs.payload` (`jsonb`) | `excel_export`: `{target, filters, filename}` · `convert_preview`: `{sourceSha, ext}` · `zip_build`: `{kind, documentIds\|fileIds\|batchId, zipName, keepPaths, vendorName}` · `backup`: `{runId, kind, scope, storagePath, compressed}` |
| **작업 결과·진행률** | Worker → PG → API | `jobs.progress`, `progress_note`, `heartbeat_at`, `result` (`jsonb`) | `result`: `{filename, sha256, byteSize, ...}` 또는 `{backupFile, byteSize, fileCount, missingCount}` |
| **캐시 무효화 방송** | API → PG → API(다중) | `SELECT pg_notify($1, '')` / `LISTEN` | 4채널: `cache_perm`, `cache_tree`, `cache_types`, `cache_menu` |
| **공유 Blob 저장소** | API ↔ Worker → Web | 호스트 볼륨 `/srv/tdms/blobs/{ab}/{cd}/{sha256}` (UID 1000 공유) | `api`·`worker`가 `.part` 복사+원자적 `rename` 쓰기, `web`은 `:ro` 마운트로 `sendfile` 읽기 전용 |
