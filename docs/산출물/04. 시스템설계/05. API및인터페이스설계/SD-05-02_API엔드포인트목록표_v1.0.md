# API 엔드포인트 목록표

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `SD-05-02` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전** | `v1.0` |
| **작성 기준일** | 2026-12-01 |
| **최종 산출물 형식** | Excel (`.xlsx`) |
| **기준 소스** | `packages/api` 컴파일 런타임 `routeRegistry` 전수 추출 (총 **211개** 엔드포인트) |
| **분류** | `04. 시스템설계 > 05. API및인터페이스설계` |

---

## 1. 모듈별 / HTTP 메서드별 API 현황 요약

| 모듈 | 엔드포인트 수 | GET | POST | PATCH | PUT | DELETE |
|---|---:|---:|---:|---:|---:|---:|
| `app` | 1 | 1 | 0 | 0 | 0 | 0 |
| `auth` | 10 | 2 | 6 | 0 | 2 | 0 |
| `folders` | 1 | 1 | 0 | 0 | 0 | 0 |
| `documents` | 12 | 10 | 2 | 0 | 0 | 0 |
| `files` | 5 | 5 | 0 | 0 | 0 | 0 |
| `imports` | 17 | 6 | 11 | 0 | 0 | 0 |
| `editor` | 22 | 4 | 16 | 2 | 0 | 0 |
| `distributions` | 10 | 7 | 3 | 0 | 0 | 0 |
| `mdb` | 54 | 16 | 29 | 6 | 0 | 3 |
| `mdb_browse` | 6 | 6 | 0 | 0 | 0 | 0 |
| `cart` | 10 | 2 | 6 | 1 | 0 | 1 |
| `favorites` | 9 | 5 | 3 | 0 | 0 | 1 |
| `stamps` | 5 | 2 | 1 | 0 | 1 | 1 |
| `catalog` | 10 | 2 | 6 | 2 | 0 | 0 |
| `jobs` | 6 | 4 | 2 | 0 | 0 | 0 |
| `admin` | 33 | 15 | 9 | 3 | 4 | 2 |
| **합계** | **211** | **88** | **94** | **14** | **7** | **8** |

---

## 2. 전체 API 엔드포인트 목록 (211건 전수)

> 외부 호출 시 모든 URI 앞에 `/api` 접두사가 붙습니다 (웹 컨테이너 Nginx가 `/api/`를 제거 후 Fastify로 프록시).

| API ID | 모듈 | Method | 내부 URI | 접근 권한 | 감사 로그 (화면 / 동작) | 요청 스키마 | 응답 코드 |
|---|---|---|---|---|---|---|---|
| `API-001` | `app` | `GET` | `/health` | PUBLIC (비인증 허용) | - | - | 200 |
| `API-002` | `auth` | `GET` | `/auth/quick-login-users` | PUBLIC (비인증 허용) | - | - | 200 |
| `API-003` | `auth` | `POST` | `/auth/quick-login` | PUBLIC (비인증 허용) | 로그인 / 자동 로그인 | Body | 200, 401 |
| `API-004` | `auth` | `POST` | `/auth/login` | PUBLIC (비인증 허용) | 로그인 / 로그인 | Body | 200, 401, 429 |
| `API-005` | `auth` | `POST` | `/auth/mfa` | PUBLIC (비인증 허용) | 로그인 / 2차 인증 | Body | 200, 401, 409, 422, 429 |
| `API-006` | `auth` | `POST` | `/auth/logout` | PUBLIC (비인증 허용) | 로그인 / 로그아웃 | - | 200 |
| `API-007` | `auth` | `GET` | `/auth/me` | AUTHENTICATED (로그인 필수) | - | - | 200, 401 |
| `API-008` | `auth` | `PUT` | `/auth/profile` | AUTHENTICATED (로그인 필수) | 마이페이지 / 내 정보 수정 | Body | 200, 422 |
| `API-009` | `auth` | `PUT` | `/auth/layout` | AUTHENTICATED (로그인 필수) | 마이페이지 / 화면 레이아웃 설정 | Body | 200, 422 |
| `API-010` | `auth` | `POST` | `/auth/password` | AUTHENTICATED (로그인 필수) | 로그인 / 비밀번호 변경 | Body | 200, 422 |
| `API-011` | `auth` | `POST` | `/auth/password/defer` | AUTHENTICATED (로그인 필수) | 로그인 / 비밀번호 변경 미루기 | - | 200 |
| `API-012` | `folders` | `GET` | `/folders` | AUTHENTICATED (로그인 필수) | - | Query | 200, 401 |
| `API-013` | `documents` | `GET` | `/documents` | TDB_READ (TDB 4화면 중 1개) | - | Query | 200, 401 |
| `API-014` | `documents` | `GET` | `/documents/nav` | TDB_READ (TDB 4화면 중 1개) | - | Query | 200, 404 |
| `API-015` | `documents` | `GET` | `/documents/by-folder` | `screen.tdb_list.access` | - | Query | 200, 403, 404, 422 |
| `API-016` | `documents` | `GET` | `/documents/retired` | `screen.tdb_list.access` | - | - | 200, 403 |
| `API-017` | `documents` | `GET` | `/documents/recent-changes` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-018` | `documents` | `GET` | `/documents/recent-changes/summary` | AUTHENTICATED (로그인 필수) | - | - | 200 |
| `API-019` | `documents` | `GET` | `/documents/:id` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200, 404 |
| `API-020` | `documents` | `GET` | `/documents/:id/revisions` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200, 404 |
| `API-021` | `documents` | `POST` | `/documents/:id/revisions/:rev/note` | `common.note_edit.revision` | 자료 상세 / Revision 비고 작성 | Params+Body | 200, 403 |
| `API-022` | `documents` | `GET` | `/documents/:id/distributions` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200, 404 |
| `API-023` | `documents` | `POST` | `/distributions/:id/note` | `common.note_edit.distribution` | 반출 이력 / 비고 작성 | Params+Body | 200, 403 |
| `API-024` | `documents` | `GET` | `/documents/:id/neighbors` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200 |
| `API-025` | `files` | `GET` | `/files/:id/view` | TDB_READ (TDB 4화면 중 1개) | 자료 상세 / 열람 | Params | 404 |
| `API-026` | `files` | `GET` | `/files/:id/rendition` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200, 404 |
| `API-027` | `files` | `GET` | `/files/:id/preview` | TDB_READ (TDB 4화면 중 1개) | 자료 상세 / 열람 | Params | 404 |
| `API-028` | `files` | `GET` | `/files/:id/download` | TDB_READ (TDB 4화면 중 1개) | 자료 상세 / 다운로드 | Params | 404 |
| `API-029` | `files` | `GET` | `/mdb/files/:id/download` | MDB_READ (MDB 2화면 중 1개) | MDB 상세 / 다운로드 | Params | 404 |
| `API-030` | `jobs` | `GET` | `/jobs/:id/stream` | AUTHENTICATED (SSE 인라인 검증) | - | Params | 200 |
| `API-031` | `jobs` | `POST` | `/jobs/excel-export` | AUTHENTICATED (로그인 필수) | 공통 / 엑셀 내보내기 요청 | Body | 202, 401 |
| `API-032` | `jobs` | `GET` | `/jobs/:id` | AUTHENTICATED (로그인 필수) | - | Params | 200, 403, 404 |
| `API-033` | `jobs` | `GET` | `/jobs` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-034` | `jobs` | `POST` | `/jobs/:id/cancel` | AUTHENTICATED (로그인 필수) | 공통 / 작업 취소 | Params | 200 |
| `API-035` | `jobs` | `GET` | `/jobs/:id/download` | AUTHENTICATED (로그인 필수) | 공통 / 작업 결과 내려받기 | Params | 404 |
| `API-036` | `favorites` | `GET` | `/favorites` | AUTHENTICATED (로그인 필수) | - | - | 200 |
| `API-037` | `favorites` | `GET` | `/favorites/summary` | AUTHENTICATED (로그인 필수) | - | - | 200 |
| `API-038` | `favorites` | `GET` | `/favorites/resolve/target` | AUTHENTICATED (로그인 필수) | - | Query | 200, 404, 422 |
| `API-039` | `favorites` | `GET` | `/favorites/:id` | AUTHENTICATED (로그인 필수) | - | Params | 200, 404 |
| `API-040` | `favorites` | `GET` | `/favorites/:id/markup` | AUTHENTICATED (로그인 필수) | - | Params | 200, 404 |
| `API-041` | `favorites` | `POST` | `/favorites` | AUTHENTICATED (로그인 필수) | 보관 목록 / 보관 | Body | 200, 404, 422 |
| `API-042` | `favorites` | `POST` | `/favorites/:id/note` | AUTHENTICATED (로그인 필수) | 보관 목록 / 설명 수정 | Params+Body | 200, 404 |
| `API-043` | `favorites` | `POST` | `/favorites/delete` | AUTHENTICATED (로그인 필수) | 보관 목록 / 삭제 | Body | 200 |
| `API-044` | `favorites` | `DELETE` | `/favorites/:id` | AUTHENTICATED (로그인 필수) | 보관 목록 / 삭제 | Params | 200, 404 |
| `API-045` | `imports` | `POST` | `/documents/:id/revisions` | `screen.tdb_import.register` | TDB 반입·검수 / 반입등록 (개별 자료) | Params | 200, 403, 413, 422 |
| `API-046` | `imports` | `POST` | `/imports/zip` | `screen.tdb_import.register` | TDB 반입·검수 / 반입등록 (Zip 파일) | - | 202, 403, 422 |
| `API-047` | `imports` | `GET` | `/imports/targets` | `screen.tdb_import.access` | - | Query | 200, 403 |
| `API-048` | `imports` | `GET` | `/imports/options` | `screen.tdb_import.access` | - | - | 200, 403 |
| `API-049` | `imports` | `POST` | `/imports/by-selection` | `screen.tdb_import.register` | TDB 반입·검수 / 반입등록 (반입 자료) | - | 202, 403, 422 |
| `API-050` | `imports` | `POST` | `/imports/register-new` | `screen.tdb_import.register` | TDB 반입·검수 / 신규 자료 등록 | - | 200, 403, 404, 409, 422 |
| `API-051` | `imports` | `GET` | `/revisions/pending-review` | `screen.tdb_import.access` | - | Query | 200, 403 |
| `API-052` | `imports` | `POST` | `/revisions/:id/review` | `screen.tdb_import.access` | TDB 반입·검수 / 검수 처리 | Params+Body | 200, 403, 409, 422 |
| `API-053` | `imports` | `POST` | `/revisions/review-bulk` | `screen.tdb_import.access` | TDB 반입·검수 / 검수 일괄 처리 | Body | 200, 403 |
| `API-054` | `imports` | `GET` | `/import-issues` | `screen.tdb_import.access` | - | - | 200, 403 |
| `API-055` | `imports` | `GET` | `/import-issues/:id/preview` | `screen.tdb_import.access` | TDB 반입·검수 / 확인 필요 — PDF 미리보기 | Params | 404 |
| `API-056` | `imports` | `POST` | `/import-issues/:id/resolve` | `screen.tdb_import.issue.repath` | TDB 반입·검수 / 확인 필요 — 경로 재선택 | Params+Body | 200, 403, 404, 409 |
| `API-057` | `imports` | `POST` | `/import-issues/:id/reattach` | `screen.tdb_import.issue.reattach` | TDB 반입·검수 / 확인 필요 — 자료 재첨부 | Params | 200, 403, 404, 409, 422 |
| `API-058` | `imports` | `POST` | `/import-issues/:id/recheck` | `screen.tdb_import.issue.recheck` | TDB 반입·검수 / 확인 필요 — 재검수 | Params | 200, 403, 404, 409, 422 |
| `API-059` | `imports` | `POST` | `/import-issues/:id/discard` | `screen.tdb_import.issue.reject` | TDB 반입·검수 / 확인 필요 — 반려 | Params+Body | 200, 403, 404, 409 |
| `API-060` | `imports` | `GET` | `/documents/:id/duplicate-distributions` | TDB_READ (TDB 4화면 중 1개) | - | Params | 200, 404 |
| `API-061` | `imports` | `POST` | `/documents/:id/branch-merge` | `screen.tdb_import.review.approve` | TDB 반입·검수 / 병합본 첨부 후 승인 | Params | 200, 403, 409, 422 |
| `API-062` | `editor` | `POST` | `/editor/folders` | `screen.tdb_editor.folder` | TDB 관리 / 폴더 만들기 | Body | 200, 403, 409 |
| `API-063` | `editor` | `PATCH` | `/editor/folders/:id` | `screen.tdb_editor.folder` | TDB 관리 / 폴더 이름 변경 | Params+Body | 200, 403, 409 |
| `API-064` | `editor` | `POST` | `/editor/folders/:id/move` | `screen.tdb_editor.folder` | TDB 관리 / 폴더 이동 | Params+Body | 200, 403, 409, 422 |
| `API-065` | `editor` | `PATCH` | `/editor/documents/:id` | `screen.tdb_editor.document` | TDB 관리 / 자료 수정 | Params+Body | 200, 403, 404, 422 |
| `API-066` | `editor` | `POST` | `/editor/documents/move` | `screen.tdb_editor.document` | TDB 관리 / 자료 이동 | Body | 200, 403, 404 |
| `API-067` | `editor` | `POST` | `/editor/documents/:id/replace` | `screen.tdb_editor.document` | TDB 관리 / 자료 교체 | Params | 200, 403, 404, 422 |
| `API-068` | `editor` | `POST` | `/editor/documents/replace-bulk` | `screen.tdb_editor.document` | TDB 관리 / 일괄 자료 교체 | - | 200, 403, 422 |
| `API-069` | `editor` | `GET` | `/editor/documents/existing-rev` | `screen.tdb_editor.document` | - | Query | 200, 403, 404 |
| `API-070` | `editor` | `POST` | `/editor/documents/register` | `screen.tdb_editor.document` | TDB 관리 / 신규 자료 등록 | - | 200, 403, 404, 422 |
| `API-071` | `editor` | `POST` | `/editor/zip-register` | `screen.tdb_editor.zip_register` | TDB 관리 / Zip 폴더 업로드 | - | 200, 202, 403, 404, 409, 422 |
| `API-072` | `editor` | `POST` | `/editor/trash` | `screen.tdb_editor.restore` | TDB 관리 / 삭제 보관함으로 보내기 | Body | 200, 403, 422 |
| `API-073` | `editor` | `GET` | `/editor/trash` | `screen.tdb_editor.access` | - | - | 200, 403 |
| `API-074` | `editor` | `POST` | `/editor/trash/restore` | `screen.tdb_editor.restore` | TDB 관리 / 삭제 보관함 복구 | Body | 200, 403 |
| `API-075` | `editor` | `POST` | `/editor/trash/purge` | `screen.tdb_editor.restore` | TDB 관리 / 완전 삭제 | Body | 200, 403, 422 |
| `API-076` | `editor` | `POST` | `/editor/trash/:id/note` | `common.note_edit.tdb_trash` | TDB 관리 / 삭제 보관함 비고 작성 | Params+Body | 200, 403 |
| `API-077` | `editor` | `POST` | `/editor/trash/:id/download` | `screen.tdb_editor.access` | TDB 관리 / 삭제 보관함 다운로드 | Params | 202, 403, 404 |
| `API-078` | `editor` | `POST` | `/editor/retired` | `screen.tdb_editor.retire` | TDB 관리 / 폐기 보관함으로 보내기 | Body | 200, 403, 422 |
| `API-079` | `editor` | `GET` | `/editor/retired` | `screen.tdb_editor.access` | - | - | 200, 403 |
| `API-080` | `editor` | `POST` | `/editor/retired/restore` | `screen.tdb_editor.retire` | TDB 관리 / 폐기 보관함 복구 | Body | 200, 403 |
| `API-081` | `editor` | `POST` | `/editor/retired/:id/note` | `screen.tdb_editor.retire` | TDB 관리 / 폐기 보관함 비고 작성 | Params+Body | 200, 403 |
| `API-082` | `editor` | `GET` | `/editor/pair-folders/candidates` | `screen.tdb_editor.access` | - | - | 200, 403 |
| `API-083` | `editor` | `POST` | `/editor/pair-folders/merge` | `screen.tdb_editor.folder` | TDB 관리 / 원본·사본 폴더 병합 | Body | 200, 403, 404 |
| `API-084` | `distributions` | `GET` | `/distributions` | `screen.tdb_distributions.access` | - | Query | 200, 403 |
| `API-085` | `distributions` | `GET` | `/distributions/zip-exports` | `screen.tdb_distributions.access` | - | Query | 200, 403 |
| `API-086` | `distributions` | `GET` | `/distributions/zip-status` | `screen.tdb_distributions.access` | - | Query | 200, 403, 404 |
| `API-087` | `distributions` | `GET` | `/distributions/zip-file` | `screen.tdb_distributions.access` | TDB 반출이력 / Zip 다운로드 | Query | 403, 404 |
| `API-088` | `distributions` | `GET` | `/distributions/outstanding` | `screen.tdb_distributions.access` | - | - | 200, 403 |
| `API-089` | `distributions` | `GET` | `/distributions/for-import` | `screen.tdb_distributions.access` | - | Query | 200, 403 |
| `API-090` | `distributions` | `GET` | `/distributions/filter-options` | AUTHENTICATED (로그인 필수) | - | - | 200, 403 |
| `API-091` | `distributions` | `POST` | `/distributions/return` | `screen.tdb_distributions.access` | TDB 반출이력 / 반납 처리 | Body | 200, 403, 422 |
| `API-092` | `distributions` | `POST` | `/distributions/zip-return` | `screen.tdb_distributions.confirm.manual_return` | TDB 반출이력 / Zip 수정없이 반납 처리 | Body | 200, 403, 422 |
| `API-093` | `distributions` | `POST` | `/distributions` | `screen.tdb_list.access` | TDB 조회 / 반출 실행 | Body | 200, 403, 422 |
| `API-094` | `mdb` | `GET` | `/mdb` | `screen.mdb_list.access` | - | Query | 200, 403 |
| `API-095` | `mdb` | `GET` | `/mdb/meta` | `screen.mdb_list.access` | - | - | 200, 403 |
| `API-096` | `mdb` | `GET` | `/mdb/tags/suggest` | `screen.mdb_list.access` | - | Query | 200, 403 |
| `API-097` | `mdb` | `POST` | `/mdb/download-zip` | `screen.mdb_list.access` | MDB 조회 / 다운로드 Zip 요청 | Body | 202, 403 |
| `API-098` | `mdb` | `GET` | `/mdb/:id` | MDB_READ (MDB 2화면 중 1개) | - | Params | 200, 404 |
| `API-099` | `mdb` | `POST` | `/mdb-editor/folders` | `screen.mdb_editor.tag` | MDB 관리 / 폴더 만들기 | Body | 200, 403, 409 |
| `API-100` | `mdb` | `PATCH` | `/mdb-editor/folders/:id` | `screen.mdb_editor.tag` | MDB 관리 / 폴더 이름 변경 | Params+Body | 200, 403, 409 |
| `API-101` | `mdb` | `POST` | `/mdb-editor/folders/:id/move` | `screen.mdb_editor.tag` | MDB 관리 / 폴더 이동 | Params+Body | 200, 403, 409, 422 |
| `API-102` | `mdb` | `PATCH` | `/mdb-editor/files/:id` | `screen.mdb_editor.document` | MDB 관리 / 자료 수정 | Params+Body | 200, 403, 404 |
| `API-103` | `mdb` | `POST` | `/mdb-editor/files/move` | `screen.mdb_editor.document` | MDB 관리 / 자료 이동 | Body | 200, 403, 404 |
| `API-104` | `mdb` | `POST` | `/mdb-editor/files/equipment-type` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 일괄 변경 | Body | 200, 403 |
| `API-105` | `mdb` | `POST` | `/mdb-editor/register` | `screen.mdb_editor.document` | MDB 관리 / 자료 등록 (신규추가) | - | 200, 403, 404, 413, 422 |
| `API-106` | `mdb` | `POST` | `/mdb-editor/zip-register` | `screen.mdb_editor.zip_register` | MDB 관리 / Zip 폴더 업로드 | - | 200, 202, 403, 404, 413, 422 |
| `API-107` | `mdb` | `POST` | `/mdb-editor/files/:id/replace` | `screen.mdb_editor.document` | MDB 관리 / 자료 교체 | Params | 200, 403, 404, 413, 422 |
| `API-108` | `mdb` | `GET` | `/mdb-editor/unclassified` | `screen.mdb_editor.access` | - | Query | 200, 403 |
| `API-109` | `mdb` | `GET` | `/mdb-editor/pair-folders/candidates` | `screen.mdb_editor.tag` | - | - | 200, 403 |
| `API-110` | `mdb` | `POST` | `/mdb-editor/pair-folders/merge` | `screen.mdb_editor.tag` | MDB 관리 / 원본·사본 폴더 병합 | Body | 200, 403 |
| `API-111` | `mdb` | `POST` | `/mdb-editor/trash` | `screen.mdb_editor.restore` | MDB 관리 / 삭제 보관함으로 보내기 | Body | 200, 403, 422 |
| `API-112` | `mdb` | `GET` | `/mdb-editor/trash` | `screen.mdb_editor.access` | - | - | 200, 403 |
| `API-113` | `mdb` | `POST` | `/mdb-editor/trash/restore` | `screen.mdb_editor.restore` | MDB 관리 / 삭제 보관함 복구 | Body | 200, 403 |
| `API-114` | `mdb` | `POST` | `/mdb-editor/trash/:id/note` | `common.note_edit.mdb_trash` | MDB 관리 / 삭제 보관함 비고 작성 | Params+Body | 200, 403 |
| `API-115` | `mdb` | `POST` | `/mdb-editor/retired` | `screen.mdb_editor.retire` | MDB 관리 / 폐기 보관함으로 보내기 | Body | 200, 403, 422 |
| `API-116` | `mdb` | `GET` | `/mdb-editor/retired` | `screen.mdb_editor.access` | - | - | 200, 403 |
| `API-117` | `mdb` | `POST` | `/mdb-editor/retired/restore` | `screen.mdb_editor.retire` | MDB 관리 / 폐기 보관함 복구 | Body | 200, 403 |
| `API-118` | `mdb` | `POST` | `/mdb-editor/retired/:id/note` | `screen.mdb_editor.retire` | MDB 관리 / 폐기 보관함 비고 작성 | Params+Body | 200, 403 |
| `API-119` | `mdb` | `POST` | `/mdb-editor/trash/purge` | `screen.mdb_editor.restore` | MDB 관리 / 완전 삭제 | Body | 200, 403, 422 |
| `API-120` | `mdb` | `POST` | `/mdb-editor/trash/:id/download-zip` | `screen.mdb_editor.restore` | MDB 관리 / 삭제 보관함 다운로드 요청 | Params | 202, 403 |
| `API-121` | `mdb` | `GET` | `/mdb-tag-history` | `screen.mdb_editor.access` | - | - | 200, 403 |
| `API-122` | `mdb` | `GET` | `/mdb-tag-history/meta` | `screen.mdb_editor.access` | - | - | 200, 403 |
| `API-123` | `mdb` | `GET` | `/mdb-tag-history/project-folders` | `screen.mdb_editor.access` | - | - | 200, 403 |
| `API-124` | `mdb` | `GET` | `/mdb-tag-history/tag-targets` | `screen.mdb_editor.access` | - | Query | 200, 403 |
| `API-125` | `mdb` | `POST` | `/mdb-tag-history` | `screen.mdb_editor.tag` | MDB 관리 / Tag 이력 등록 | Body | 200, 403 |
| `API-126` | `mdb` | `GET` | `/mdb-tag-history/:id/targets` | `screen.mdb_editor.access` | - | Params | 200, 403 |
| `API-127` | `mdb` | `POST` | `/mdb-tag-history/:id/apply` | `screen.mdb_editor.tag` | MDB 관리 / Tag 이력 적용 | Params | 200, 403, 409, 422 |
| `API-128` | `mdb` | `POST` | `/mdb-tag-history/:id/revert` | `screen.mdb_editor.tag` | MDB 관리 / Tag 이력 되돌리기 | Params | 200, 403, 409 |
| `API-129` | `mdb` | `PATCH` | `/mdb-tag-history/:id` | `screen.mdb_editor.tag` | MDB 관리 / Tag 이력 수정 | Params+Body | 200, 403, 404, 422 |
| `API-130` | `mdb` | `GET` | `/equipment-types` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-131` | `mdb` | `POST` | `/equipment-types` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 목록 추가 | Body | 200, 403, 409, 422 |
| `API-132` | `mdb` | `PATCH` | `/equipment-types/:id` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 목록 이름 변경 | Params+Body | 200, 403, 404, 409, 422 |
| `API-133` | `mdb` | `POST` | `/equipment-types/:id/hide` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 목록 숨기기 | Params | 200, 403, 404 |
| `API-134` | `mdb` | `POST` | `/equipment-types/:id/unhide` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 목록 숨김 해제 | Params | 200, 403, 404 |
| `API-135` | `mdb` | `DELETE` | `/equipment-types/:id` | `screen.mdb_editor.document` | MDB 관리 / 설비유형 목록 삭제 | Params | 200, 403, 404 |
| `API-136` | `mdb` | `GET` | `/mdb-doc-types` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-137` | `mdb` | `POST` | `/mdb-doc-types` | `screen.mdb_editor.document` | MDB 관리 / 자료유형 목록 추가 | Body | 200, 403, 409, 422 |
| `API-138` | `mdb` | `PATCH` | `/mdb-doc-types/:id` | `screen.mdb_editor.document` | MDB 관리 / 자료유형 목록 이름 변경 | Params+Body | 200, 403, 404, 409, 422 |
| `API-139` | `mdb` | `POST` | `/mdb-doc-types/:id/hide` | `screen.mdb_editor.document` | MDB 관리 / 자료유형 목록 숨기기 | Params | 200, 403, 404 |
| `API-140` | `mdb` | `POST` | `/mdb-doc-types/:id/unhide` | `screen.mdb_editor.document` | MDB 관리 / 자료유형 목록 숨김 해제 | Params | 200, 403, 404 |
| `API-141` | `mdb` | `DELETE` | `/mdb-doc-types/:id` | `screen.mdb_editor.document` | MDB 관리 / 자료유형 목록 삭제 | Params | 200, 403, 404 |
| `API-142` | `mdb` | `GET` | `/mdb-tag-reasons` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-143` | `mdb` | `POST` | `/mdb-tag-reasons` | `screen.mdb_editor.document` | MDB 관리 / 사유 목록 추가 | Body | 200, 403, 409, 422 |
| `API-144` | `mdb` | `PATCH` | `/mdb-tag-reasons/:id` | `screen.mdb_editor.document` | MDB 관리 / 사유 목록 이름 변경 | Params+Body | 200, 403, 404, 409, 422 |
| `API-145` | `mdb` | `POST` | `/mdb-tag-reasons/:id/hide` | `screen.mdb_editor.document` | MDB 관리 / 사유 목록 숨기기 | Params | 200, 403, 404 |
| `API-146` | `mdb` | `POST` | `/mdb-tag-reasons/:id/unhide` | `screen.mdb_editor.document` | MDB 관리 / 사유 목록 숨김 해제 | Params | 200, 403, 404 |
| `API-147` | `mdb` | `DELETE` | `/mdb-tag-reasons/:id` | `screen.mdb_editor.document` | MDB 관리 / 사유 목록 삭제 | Params | 200, 403, 404 |
| `API-148` | `admin` | `GET` | `/audit-log` | `screen.audit.access` | - | Query | 200, 403 |
| `API-149` | `admin` | `GET` | `/audit-log/meta` | `screen.audit.access` | - | - | 200, 403 |
| `API-150` | `admin` | `GET` | `/users` | `screen.users.access` | - | - | 200, 403 |
| `API-151` | `admin` | `GET` | `/partner-companies` | `screen.users.access` | - | - | 200, 403 |
| `API-152` | `admin` | `POST` | `/partner-companies` | `screen.users.access` | 사용자 관리 / 소속사 추가 | Body | 200, 403, 409 |
| `API-153` | `admin` | `PATCH` | `/partner-companies/:id` | `screen.users.access` | 사용자 관리 / 소속사 수정 | Params+Body | 200, 403, 404, 409 |
| `API-154` | `admin` | `DELETE` | `/partner-companies/:id` | `screen.users.access` | 사용자 관리 / 소속사 삭제 | Params | 200, 403, 404 |
| `API-155` | `admin` | `POST` | `/users` | `screen.users.access` | 사용자 관리 / 사용자 추가 | Body | 200, 403, 409 |
| `API-156` | `admin` | `PATCH` | `/users/:id` | `screen.users.access` | 사용자 관리 / 사용자 수정 | Params+Body | 200, 403, 409 |
| `API-157` | `admin` | `POST` | `/users/:id/reset-password` | `screen.users.access` | 사용자 관리 / 비밀번호 초기화 | Params | 200, 403 |
| `API-158` | `admin` | `POST` | `/users/:id/reset-totp` | `screen.users.access` | 사용자 관리 / OTP 초기화 | Params | 200, 403, 404 |
| `API-159` | `admin` | `POST` | `/users/:id/unlock` | `screen.users.access` | 사용자 관리 / 로그인 잠금 해제 | Params | 200, 403, 404 |
| `API-160` | `admin` | `GET` | `/groups` | `screen.users.access` | - | - | 200, 403 |
| `API-161` | `admin` | `GET` | `/groups/permission-tree` | `screen.users.access` | - | - | 200, 403 |
| `API-162` | `admin` | `POST` | `/groups` | `screen.users.access` | 권한 관리 / 그룹 추가 | Body | 200, 403 |
| `API-163` | `admin` | `PATCH` | `/groups/:id` | `screen.users.access` | 권한 관리 / 그룹 수정 | Params+Body | 200, 403, 404 |
| `API-164` | `admin` | `DELETE` | `/groups/:id` | `screen.users.access` | 사용자 관리 / 그룹 삭제 | Params | 200, 403, 404 |
| `API-165` | `admin` | `GET` | `/groups/:id/members` | `screen.users.access` | - | Params | 200, 403 |
| `API-166` | `admin` | `GET` | `/groups/:id/permissions` | `screen.users.access` | - | Params | 200, 403 |
| `API-167` | `admin` | `PUT` | `/groups/:id/permissions` | `screen.users.access` | 권한 관리 / 권한 저장 | Params+Body | 200, 403, 422 |
| `API-168` | `admin` | `GET` | `/groups/:id/menu-permissions` | `screen.users.access` | - | Params | 200, 403 |
| `API-169` | `admin` | `PUT` | `/groups/:id/menu-permissions` | `screen.users.access` | 그룹 메뉴권한 관리 / 메뉴권한 저장 | Params+Body | 200, 403 |
| `API-170` | `admin` | `GET` | `/users/permission-counts` | `screen.users.access` | - | - | 200, 403 |
| `API-171` | `admin` | `GET` | `/users/:id/permissions` | `screen.users.access` | - | Params | 200, 403, 404 |
| `API-172` | `admin` | `PUT` | `/users/:id/permissions` | `screen.users.access` | 접속권한 관리 / 개인 권한 저장 | Params+Body | 200, 403, 404, 422 |
| `API-173` | `admin` | `GET` | `/menus` | `screen.users.access` | - | - | 200, 403 |
| `API-174` | `admin` | `PUT` | `/menus` | `screen.users.access` | 메뉴 관리 / 메뉴 저장 | Body | 200, 403, 409, 422 |
| `API-175` | `admin` | `GET` | `/backup/status` | `screen.backup.access` | - | - | 200, 403 |
| `API-176` | `admin` | `GET` | `/backup/runs` | `screen.backup.access` | - | - | 200, 403 |
| `API-177` | `admin` | `POST` | `/backup/run` | `screen.backup.run` | 백업 관리 / 백업 만들기 | Body | 200, 403 |
| `API-178` | `admin` | `POST` | `/backup/runs/:id/note` | `screen.backup.run` | 백업 관리 / 백업 비고 작성 | Params+Body | 200, 403 |
| `API-179` | `admin` | `GET` | `/backup/runs/:id/download` | `screen.backup.run` | 백업 관리 / 백업 받기 | Params | 404, 422 |
| `API-180` | `admin` | `POST` | `/backup/runs/:id/delete-file` | `screen.backup.delete_file` | 백업 관리 / 백업 파일 삭제 | Params | 200, 403 |
| `API-181` | `stamps` | `GET` | `/stamps` | AUTHENTICATED (로그인 필수) | - | Query | 200, 401 |
| `API-182` | `stamps` | `GET` | `/stamps/:id` | AUTHENTICATED (로그인 필수) | - | Params | 200, 401, 404 |
| `API-183` | `stamps` | `POST` | `/stamps` | `screen.users.access` | 스탬프 관리 / 스탬프 등록 | Body | 200, 400, 403 |
| `API-184` | `stamps` | `PUT` | `/stamps/:id` | `screen.users.access` | 스탬프 관리 / 스탬프 수정 | Params+Body | 200, 400, 403, 404 |
| `API-185` | `stamps` | `DELETE` | `/stamps/:id` | `screen.users.access` | 스탬프 관리 / 스탬프 삭제 | Params | 200, 403, 404 |
| `API-186` | `catalog` | `GET` | `/projects` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-187` | `catalog` | `POST` | `/projects` | AUTHENTICATED (로그인 필수) | 공사 관리 / 공사 추가 | Body | 200, 409, 422 |
| `API-188` | `catalog` | `PATCH` | `/projects/:id` | AUTHENTICATED (로그인 필수) | 공사 관리 / 공사명 변경 | Params+Body | 200, 404, 409, 422 |
| `API-189` | `catalog` | `POST` | `/projects/:id/hide` | AUTHENTICATED (로그인 필수) | 공사 관리 / 공사 숨김 | Params | 200, 404 |
| `API-190` | `catalog` | `POST` | `/projects/:id/unhide` | AUTHENTICATED (로그인 필수) | 공사 관리 / 공사 숨김 해제 | Params | 200, 404 |
| `API-191` | `catalog` | `GET` | `/vendors` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-192` | `catalog` | `POST` | `/vendors` | AUTHENTICATED (로그인 필수) | 업체 관리 / 업체 추가 | Body | 200, 409, 422 |
| `API-193` | `catalog` | `PATCH` | `/vendors/:id` | AUTHENTICATED (로그인 필수) | 업체 관리 / 업체명 변경 | Params+Body | 200, 404, 409, 422 |
| `API-194` | `catalog` | `POST` | `/vendors/:id/hide` | AUTHENTICATED (로그인 필수) | 업체 관리 / 업체 숨김 | Params | 200, 404 |
| `API-195` | `catalog` | `POST` | `/vendors/:id/unhide` | AUTHENTICATED (로그인 필수) | 업체 관리 / 업체 숨김 해제 | Params | 200, 404 |
| `API-196` | `mdb_browse` | `GET` | `/mdb/files/:id/view` | `screen.mdb_list.access` | MDB 상세 / 열람 | Params | 403, 404 |
| `API-197` | `mdb_browse` | `GET` | `/mdb/files/:id/rendition` | `screen.mdb_list.access` | - | Params | 200, 403, 404 |
| `API-198` | `mdb_browse` | `GET` | `/mdb/files/:id/preview` | `screen.mdb_list.access` | MDB 상세 / 열람 | Params | 403, 404 |
| `API-199` | `mdb_browse` | `GET` | `/mdb/:id/sources` | MDB_READ (MDB 2화면 중 1개) | - | Params | 200, 404 |
| `API-200` | `mdb_browse` | `GET` | `/mdb/nav` | `screen.mdb_list.access` | - | Query | 200, 403 |
| `API-201` | `mdb_browse` | `GET` | `/mdb/ids-by-folder` | `screen.mdb_list.access` | - | Query | 200, 403 |
| `API-202` | `cart` | `GET` | `/cart/folders` | AUTHENTICATED (로그인 필수) | - | - | 200 |
| `API-203` | `cart` | `POST` | `/cart/folders` | AUTHENTICATED (로그인 필수) | 반출대기함 / 폴더 생성 | Body | 200, 400, 409, 422 |
| `API-204` | `cart` | `PATCH` | `/cart/folders/:id` | AUTHENTICATED (로그인 필수) | 반출대기함 / 폴더 수정 | Params+Body | 200, 404, 409, 422 |
| `API-205` | `cart` | `DELETE` | `/cart/folders/:id` | AUTHENTICATED (로그인 필수) | 반출대기함 / 폴더 삭제 | Params | 200, 404 |
| `API-206` | `cart` | `GET` | `/cart/items` | AUTHENTICATED (로그인 필수) | - | Query | 200 |
| `API-207` | `cart` | `POST` | `/cart/items` | AUTHENTICATED (로그인 필수) | 반출대기함 / 자료 추가 | Body | 200, 422 |
| `API-208` | `cart` | `POST` | `/cart/items/move` | AUTHENTICATED (로그인 필수) | 반출대기함 / 자료 이동 | Body | 200, 422 |
| `API-209` | `cart` | `POST` | `/cart/items/remove` | AUTHENTICATED (로그인 필수) | 반출대기함 / 자료 제외 | Body | 200, 422 |
| `API-210` | `cart` | `POST` | `/cart/clear` | AUTHENTICATED (로그인 필수) | 반출대기함 / 대기함 비우기 | Body | 200 |
| `API-211` | `cart` | `POST` | `/cart/export-zip` | AUTHENTICATED (로그인 필수) | 반출대기함 / 반출 자료 Zip 압축 요청 | Body | 202, 400, 401 |

---

## 3. 공통 및 도메인 오류 코드 목록 (73종)

| 오류 코드 | HTTP | 기본 메시지 | 발생 소스 |
|---|:---:|---|---|
| `ACCOUNT_LOCKED` | `429` | 로그인 실패가 반복되어 ${minutes}분간 잠겼습니다. | `packages/api/src/core/errors.ts` |
| `ALREADY_APPLIED` | `409` | 이미 적용된 이력입니다. | `packages/api/src/modules/mdb/tagHistory.ts` |
| `ALREADY_FROM_GROUP` | `422` | 소속 그룹에서 이미 오는 권한입니다: ${dup.join( | `packages/api/src/modules/admin/service.ts` |
| `ALREADY_RESOLVED` | `409` | 이미 처리된 항목입니다. | `packages/api/src/modules/imports/service.ts` |
| `ALREADY_REVIEWED` | `409` | 이미 검수 처리된 건입니다. | `packages/api/src/modules/imports/service.ts` |
| `BACKUP_NOT_READY` | `422` | 받을 수 있는 상태의 백업이 아닙니다. | `packages/api/src/modules/admin/service.ts` |
| `BAD_FIELD` | `422` | ${k} 값이 올바르지 않습니다. | `packages/api/src/modules/editor/routes.ts` |
| `BAD_FOLDER` | `422` | 폴더 번호가 올바르지 않습니다. | `packages/api/src/modules/mdb/routes.ts` |
| `BAD_ORIGIN` | `403` | 출처를 확인할 수 없습니다. | `packages/api/src/app.ts` |
| `BAD_ZIP` | `422` | 올바른 Zip 파일이 아닙니다. | `packages/api/src/modules/editor/upload.ts` |
| `CIRCULAR_FOLDER_MOVE` | `422` | 하위 폴더를 상위 폴더로 지정할 수 없습니다. | `packages/api/src/modules/cart/queries.ts` |
| `CIRCULAR_MOVE` | `422` | 폴더를 자기 하위로 옮길 수 없습니다. | `packages/api/src/modules/editor/service.ts` |
| `CLASS_MISMATCH` | `422` | TDB 와 MDB 사이로는 옮길 수 없습니다. | `packages/api/src/modules/editor/service.ts` |
| `CONTENT_MISMATCH` | `422` | 내용이 .${ext} 형식이 아닙니다: ${filename} | `packages/api/src/modules/editor/upload.ts` |
| `CROSS_ORIGIN_WRITE` | `403` | 다른 사이트에서 온 요청입니다. | `packages/api/src/app.ts` |
| `DRAWING_NO_REQUIRED` | `422` | 자료명(도면번호)을 적어 주세요. | `packages/api/src/modules/imports/service.ts` |
| `DUPLICATE` | `409` | 이미 등록된 ${spec.label}입니다: ${dup} | `packages/api/src/modules/mdb/typeLists.ts` |
| `DUPLICATE_DRAWING_NO` | `409` | 같은 폴더에 | `packages/api/src/modules/imports/service.ts` |
| `DUPLICATE_FILE` | `422` | 같은 형식(${dup.join( | `packages/api/src/modules/imports/service.ts` |
| `DUPLICATE_MENU` | `422` | 같은 메뉴가 두 번 들어 있습니다. | `packages/api/src/modules/admin/service.ts` |
| `DUPLICATE_PATH` | `422` | 중복된 경로가 있습니다. | `packages/api/src/modules/admin/service.ts` |
| `EMPTY_FILE` | `422` | 내용이 비어 있습니다: ${filename} | `packages/api/src/modules/editor/upload.ts` |
| `EMPTY_SET` | `409` | 처리할 파일이 없습니다. | `packages/api/src/modules/imports/service.ts` |
| `EMPTY_ZIP` | `422` | Zip 안에 등록할 파일이 없습니다. | `packages/api/src/modules/mdb/routes.ts` |
| `EXT_NOT_ALLOWED` | `422` | 받을 수 없는 형식입니다: .${ext} | `packages/api/src/modules/editor/routes.ts` |
| `FAVORITE_LIMIT` | `422` | 보관은 ${FAVORITE_LIMIT}개까지 할 수 있습니다(지금 ${used}개). 목록에서 쓰지 않는 것을 지우거나, 덮어쓸 자리를 골라 주세요. | `packages/api/src/modules/favorites/routes.ts` |
| `FOLDER_NAME_DUPLICATE` | `409` | 동일한 위치에 같은 이름의 폴더가 이미 존재합니다. | `packages/api/src/modules/cart/queries.ts` |
| `FOLDER_REQUIRED` | `422` | 등록할 폴더를 골라 주세요. | `packages/api/src/modules/imports/routes.ts` |
| `FORBIDDEN` | `403` | 권한이 없습니다. | `packages/api/src/core/errors.ts` |
| `INTERNAL_ERROR` | `500` | 서버 오류가 발생했습니다. | `packages/api/src/app.ts` |
| `INVALID_PARENT` | `422` | 자기 자신을 상위 폴더로 지정할 수 없습니다. | `packages/api/src/modules/cart/queries.ts` |
| `JOB_NOT_READY` | `422` | 아직 결과가 없습니다. | `packages/api/src/modules/jobs/routes.ts` |
| `LAST_ADMIN` | `409` | 마지막 관리자는 내리거나 중지할 수 없습니다. | `packages/api/src/modules/admin/service.ts` |
| `LOGIN_ID_TAKEN` | `409` | 아이디 | `packages/api/src/modules/admin/service.ts` |
| `MARKUP_TOO_LARGE` | `422` | 편집 내용이 너무 많아 보관할 수 없습니다(최대 ${MAX_MARKUP_BYTES / 1024 / 1024}MB). 표시를 줄이거나, 미리보기에서 [다운로드]로 받아 두세요. | `packages/api/src/modules/favorites/routes.ts` |
| `MENU_LOCKED` | `409` | ${lockedOff.map((m) => m.label).join( | `packages/api/src/modules/admin/service.ts` |
| `MENU_MISSING` | `422` | 빠진 메뉴가 있습니다: ${missing.map((m) => m.label).join( | `packages/api/src/modules/admin/service.ts` |
| `MFA_EXPIRED` | `401` | 인증 시간이 지났거나 너무 많이 틀렸습니다. 처음부터 다시 로그인하세요. | `packages/api/src/modules/auth/service.ts` |
| `MFA_SECRET_UNREADABLE` | `409` | 인증 앱 등록 정보를 읽을 수 없습니다. 관리자에게 OTP 초기화를 요청하세요. | `packages/api/src/modules/auth/service.ts` |
| `NAME_HAS_SEPARATOR` | `422` | ${label}명에는 | `packages/api/src/modules/mdb/typeLists.ts` |
| `NAME_REQUIRED` | `422` | ${label}명을 입력해 주세요. | `packages/api/src/modules/mdb/typeLists.ts` |
| `NAME_TAKEN` | `409` | 이미 등록된 ${LABEL[table]}명입니다: ${dup.name} | `packages/api/src/modules/catalog/service.ts` |
| `NOT_APPLIED` | `409` | 적용된 이력만 되돌릴 수 있습니다. | `packages/api/src/modules/mdb/tagHistory.ts` |
| `NOT_FOUND` | `404` | 대상을 찾을 수 없습니다. | `packages/api/src/core/errors.ts` |
| `NO_DOCUMENTS` | `422` | 압축할 자료가 없습니다. | `packages/api/src/modules/cart/routes.ts` |
| `NO_FILE` | `422` | 올릴 Zip 파일이 없습니다. | `packages/api/src/modules/editor/routes.ts` |
| `NO_FILES` | `422` | 업로드할 파일을 선택해주세요. | `packages/api/src/modules/imports/routes.ts` |
| `NO_FOLDER` | `422` | 등록할 폴더를 골라 주세요. | `packages/api/src/modules/editor/routes.ts` |
| `NO_NEW_TAG` | `422` | 바꿀 Tag 가 비어 있습니다. | `packages/api/src/modules/mdb/tagHistory.ts` |
| `NO_TARGET` | `422` | 보관할 자료를 골라 주세요. | `packages/api/src/modules/archive/service.ts` |
| `ONE_ZIP` | `422` | Zip 파일은 한 번에 하나씩 올려 주세요. | `packages/api/src/modules/editor/routes.ts` |
| `PARTNER_COMPANY_EXISTS` | `409` | 이미 | `packages/api/src/modules/admin/service.ts` |
| `PASSWORD_CHANGE_REQUIRED` | `403` | 비밀번호를 먼저 바꿔야 합니다. | `packages/api/src/core/route.ts` |
| `PASSWORD_MISMATCH` | `422` | 현재 비밀번호가 맞지 않습니다. | `packages/api/src/modules/auth/service.ts` |
| `PASSWORD_SAME` | `422` | 이전과 다른 비밀번호를 쓰세요. | `packages/api/src/modules/auth/service.ts` |
| `PASSWORD_WEAK` | `422` | 아이디가 들어간 비밀번호는 쓸 수 없습니다. | `packages/api/src/modules/auth/service.ts` |
| `PAYLOAD_TOO_LARGE` | `413` | 파일이 너무 큽니다. | `packages/api/src/app.ts` |
| `PDF_REQUIRED` | `422` | 파일 세트에 PDF가 없습니다. 원본과 PDF를 함께 올려야 등록됩니다 (D-19). | `packages/api/src/modules/imports/service.ts` |
| `PURGE_NOT_ALLOWED` | `422` | 폐기 보관함은 완전 삭제할 수 없습니다. 이력을 찾기 위해 남겨 두는 자리입니다. | `packages/api/src/modules/archive/service.ts` |
| `ROUTE_DECLARATION_INVALID` | `500` | 라우트 선언 검증 실패 ${problems.length}건:\n  - ${problems.join( | `packages/api/src/core/route.ts` |
| `SERVICE_UNAVAILABLE` | `503` | 서버가 잠시 응답하지 않습니다. | `deploy/docker/web-nginx.conf` |
| `STEM_MISMATCH` | `422` | 첨부한 파일들의 이름이 서로 다릅니다 (${stems.sort().join( | `packages/api/src/modules/editor/upload.ts` |
| `UNAUTHORIZED` | `401` | 로그인이 필요합니다. | `packages/api/src/core/errors.ts` |
| `UNKNOWN_MENU` | `422` | 없는 메뉴입니다: ${unknown.map((u) => u.item.path).join( | `packages/api/src/modules/admin/service.ts` |
| `UNKNOWN_PERMISSION` | `422` | 권한 트리에 없는 항목입니다: ${unknown.join( | `packages/api/src/modules/admin/service.ts` |
| `UNSUPPORTED_MEDIA_TYPE` | `415` | 받을 수 없는 형식입니다. | `packages/api/src/app.ts` |
| `UNUSABLE_FILE` | `422` | ${bad}: ${part.filename} | `packages/api/src/modules/mdb/routes.ts` |
| `VALIDATION_FAILED` | `400` | 입력값이 올바르지 않습니다. | `packages/api/src/app.ts` |
| `VENDOR_REQUIRED` | `422` | 업체를 지정해 주세요. | `packages/api/src/modules/imports/routes.ts` |
| `ZIP_EMPTY` | `422` | 압축 안에 등록할 수 있는 파일(DWG·PDF 등)이 없습니다. | `packages/api/src/modules/editor/upload.ts` |
| `ZIP_ENCRYPTED` | `422` | 암호가 걸린 Zip 은 받을 수 없습니다. | `packages/api/src/modules/editor/upload.ts` |
| `ZIP_EXPIRED` | `422` | 확인 시간이 지났습니다. Zip 파일을 다시 올려 주세요. | `packages/api/src/modules/editor/upload.ts` |
| `ZIP_NOT_BUILT` | `404` | Zip 파일이 아직 만들어지지 않았습니다. 반출 직후라면 잠시 뒤 다시 받으세요. 계속 안 되면 반출 작업이 실패한 것입니다. | `packages/api/src/modules/distributions/service.ts` |
