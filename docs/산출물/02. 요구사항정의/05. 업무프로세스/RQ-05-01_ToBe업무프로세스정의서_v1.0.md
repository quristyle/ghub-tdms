# To-Be 업무 프로세스 정의서

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `RQ-05-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전** | `v1.0` |
| **작성 기준일** | 2026-12-01 |
| **기준 소스** | `packages/contracts/src/revision.ts`, `packages/api/src/modules/*`, `packages/worker/tdms_worker/*`, `packages/web/src/pages/*` |
| **분류** | `02. 요구사항정의 > 05. 업무프로세스` |

---

## 1. 목적 및 프로세스 체계 개요

본 문서는 GHub TDMS 재구축 시스템에서 현업 사용자(CM·설비기술팀·일반 조회자)와 시스템(Fastify API·PostgreSQL·Python 워커·Nginx)이 협업하여 수행하는 **10대 핵심 To-Be 업무 프로세스(`BP-01`~`BP-10`)**의 단계별 절차, 권한, 예외 처리 및 감사 기록 기준을 정의한다.

| 프로세스 ID | 프로세스명 | 주 수행자 | 핵심 개선점 (As-Is 대비 To-Be) |
|---|---|---|---|
| `BP-01` | 로그인·비밀번호 변경·TOTP 2차 인증 | 전체 사용자 | 서명 쿠키 → DB 서버 세션 + TOTP MFA + 계정/IP 이중 잠금 + 인라인 재인증 |
| `BP-02` | TDB 도면 탐색·반출대기함·비동기 Zip 반출 및 다운로드 | 조회자 / CM | 사용자별 개인 계층 폴더 반출대기함 + 5,000건 제한 해제 + 비동기 Zip + 전용 다운로드 화면 |
| `BP-03` | TDB 협력사 반입·11종 자동 진단·확인 필요 조치 | CM (반입권한) | 11종 진단(표기불일치·오배정 방지 포함) + 재첨부 자동 도면 해결 + 비교 보기 |
| `BP-04` | 검수 승인·반려 및 중복반출 분기 수동 CAD 통합 | CM (승인권한) | 순수 상태 머신(`revision.ts`), 불변 Blob 즉시 승격(디스크 rename 제거), 전량 회수 통제 |
| `BP-05` | TDB/MDB 직접 편집·Zip 폴더 업로드·짝 폴더 병합 | CM (편집권한) | `ltree` 폴더 1ms 변경, 2단계 확인 티켓, DWG·PDF 짝 폴더 자동/사후 병합 및 경고 해제 |
| `BP-06` | 삭제·폐기 보관함 복구 및 ADMIN 완전 삭제 | CM / ADMIN | 묶음 단위 복구·Zip 다운로드, 폐기 완전삭제 차단, `refcount` 참조 보호 기반 2단계 완전삭제 |
| `BP-07` | MDB 설비 Tag No 일괄 변경 이력 관리 | CM (MDB Tag권한) | `DRAFT`→대상 미리보기→`APPLIED`→`REVERTED` 무손실 일괄 적용·원복 |
| `BP-08` | PDF 도면 마크업·스탬프·보관 및 DWG 원본 변환 | 전체 사용자 / 관리자 | `dms-*.js` 17종 마크업 + 스탬프 관리 연동 + LibreDWG/PyMuPDF 비동기 PDF 변환 캐싱 |
| `BP-09` | 사용자·권한(그룹/개인/메뉴 CRUD)·동적 메뉴 관리 | 시스템 관리자 | 신원·조직·협력사 통합 + 그룹∪개인 36리프 + 메뉴 C/R/U/D 매트릭스 + DB 동적 메뉴 즉시 반영 |
| `BP-10` | 시스템 전체/증분 백업 생성·다운로드·파일 삭제 | 백업 권한자 | 비동기 워커 `pg_dump`(해시 치환)+Blob 백업, 다운로드 추적, 파일 삭제 후 이력 영구 보존 |

---

## 2. 핵심 To-Be 업무 프로세스 상세

### 2.1 [BP-01] 사내 인증·비밀번호 변경·TOTP 2차 인증
1. **선행 조건**: 사내 허용 네트워크 경유 HTTPS 접속, 활성 계정(`is_active = true`).
2. **정상 절차**:
   - 사용자가 `/login`에서 아이디·비밀번호 제출 (`POST /auth/login`).
   - API가 IP 실패 횟수(20회/15분) 및 계정 잠금(`login_attempts` 5회/15분)을 확인한 뒤 PBKDF2-SHA256(60만회) 검증(미존재 계정도 동일 시간 연산).
   - `AUTH_TOTP` 활성 시 `login_challenges` 발급 → 미등록자는 QR 스캔으로 등록(`enroll`, 15분 TTL), 등록자는 6자리 OTP 입력(`verify`, 5분 TTL, `POST /auth/mfa`).
   - 인증 완료 시 PostgreSQL `sessions` 행 생성 + `tdms_sid` 보안 쿠키 설정 + `audit_log` 로그인 기록.
   - `GET /auth/me`로 동적 메뉴·36리프 권한·메뉴 C/R/U/D·레이아웃 설정을 로드하고 접근 가능한 첫 화면으로 자동 진입.
3. **예외 처리**:
   - 구 초기 비밀번호 또는 임시 비밀번호 감지 시 `/password-change` 강제 유도(`PASSWORD_CHANGE_REQUIRED`); 변경 성공 시 기존 전 세션 즉시 폐기(`destroyAllSessions`).
   - 작업 중 세션 만료(`401`) 시 화면 이탈 없이 `ReauthenticationModal`에서 재인증 후 중단 API 1회 자동 재시도.
   - 접근 가능 메뉴 0건 시 `/no-access` 안내.

### 2.2 [BP-02] TDB 도면 탐색·반출대기함·비동기 Zip 반출 및 다운로드
1. **선행 조건**: `screen.tdb_list.access` 권한 (수정용 반출은 `screen.tdb_list.distribute.modify` 추가 필요).
2. **정상 절차**:
   - `TDB 조회`(`/`)에서 지연 로딩 폴더 트리(`ltree`)와 다조건 검색(Isometric 기본 숨김 토글, 보유형식, 상태, 수정일 구간, 3단계 정렬)으로 대상 도면 탐색.
   - 체크박스 선택 도면 또는 폴더 전체를 본인 전용 `반출대기함`(`user_cart_items`)에 담기.
   - `CartModal`에서 사용자별 계층 폴더(`user_cart_folders`)를 생성·이름변경·드래그앤드롭하여 반출 패키지를 구성.
   - 반출 실행 모달에서 목적(`MODIFY`/`REFERENCE`/`ETC`), 업체(`vendors`), 공사(`projects`), 폴더 경로 유지, 비고를 지정하고 제출(`POST /distributions` 또는 대기함 직접 `POST /cart/export-zip`).
   - 타 업체 미반납 수정용 반출이 존재하면 **중복 반출 경고 팝업**을 표시(확인 시 진행 허용).
   - 시스템은 `distributions` 이력(자료명/경로 스냅샷 포함)을 기록하고 `jobs` 테이블에 `zip_build` 작업을 등록(`202 {jobId}` 즉시 반환).
   - Python 워커(`zipbuild.py`)가 `pairing_folder` 구조 복원 및 수식 무력화 `반출목록.xlsx`를 포함한 Zip을 빌드하고 SSE로 진행률 송출.
   - 사용자는 `반출자료 다운로드`(`/export-downloads`)에서 완료 상태를 확인하고 Nginx `X-Accel-Redirect` 직송으로 Zip을 내려받아 협력사에 전달.
3. **예외 처리**:
   - 조회전용 사용자가 수정용(`MODIFY`) 선택 시도 시 UI 비활성화 및 API `403 FORBIDDEN` 차단.
   - 작업 중 취소 요청(`POST /jobs/:id/cancel`) 시 `canceled` 전환 및 임시 파일 정리.
   - 수정용 반출 후 실제 수정 없이 종결할 경우 `TDB 반출이력`에서 `manual_return` 권한자가 개별/Zip 단위 [수정없이 반납처리] 수행.

### 2.3 [BP-03] TDB 협력사 반입·11종 자동 진단·확인 필요 조치
1. **선행 조건**: `screen.tdb_import.access` + `screen.tdb_import.register` 권한, 수정용 미반납 반출 건 존재.
2. **정상 절차**:
   - 협력사 회수 파일을 `TDB 반입·검수`(`/import`)에서 **Zip 일괄 반입**(`POST /imports/zip`), **반입 자료 선택 업로드**(`POST /imports/by-selection`), 또는 **개별 반입**(`POST /documents/:id/revisions`)으로 등록.
   - Zip 업로드 시 경로 탈출(`..`)·암호화·항목 2만 건·압축률 200배·실제 해제 크기·CRC32 검증 후 백그라운드 반입 엔진 실행.
   - 반입 엔진(`imports/service.ts`)이 폴더·도면번호·DWG/PDF 짝 폴더·`_RevNN` 표기·파일 세트(PDF 필수 `D-19`)·중복 파일·기 반입 여부를 대조하여 **11종 진단** 수행.
   - 진단 통과 건 → `files` 테이블에 `review_status='PENDING'` 등록 (`검수 대기` 탭 이동).
   - 진단 실패 건 → `import_issues` 테이블에 `state='OPEN'` 및 사유 코드 등록 (`확인 필요` 탭 이동).
3. **확인 필요 4대 조치 및 예외 처리**:
   - **자료 재첨부**(`reattach`): 누락/중복/오타 파일 재업로드. 대상 도면이 비어 있어도 재검수 시 같은 업체·공사의 미반납 도면과 이름이 정확히 일치하면 자동 매칭(`D-44`).
   - **경로 재선택**(`resolve`): 다건 반출 폴더 오배정 방지(`D-43`) 등으로 `NOT_DISTRIBUTED`/`PATH_MISMATCH` 판정된 건의 실제 대상 도면을 CM이 수동 지정.
   - **재검수**(`recheck`): 재진단 수행. `REV_MISMATCH`(표기 불일치 `D-42`)는 CM이 [비교]로 확인 후 [재검수]를 누르면 즉시 검수 대기로 통과.
   - **반려**(`discard`): 사유 입력 후 `DISCARDED` 종결 (이력 보존).

### 2.4 [BP-04] 검수 승인·반려 및 중복반출 분기 수동 CAD 통합
1. **선행 조건**: `screen.tdb_import.review.approve` / `reject` 권한, `files.review_status = 'PENDING'`.
2. **정상 절차 (단독 반입)**:
   - CM이 `검수 대기`에서 기존 승인본 PDF와 반입본 PDF를 [비교] 열람.
   - **[승인]** 시: `approveOutcome()` 판정에 따라 `documents.current_rev = rev`, 기존 현재본 `is_current = false`(구본 보존), 신규 세트 `is_current = true`·`APPROVED`, 해당 반출 건 `returned_at = now()`, `documents.status = 'ACTIVE'`로 원자적 갱신(디스크 rename 0건).
   - **[반려]** 시: 반려 사유 기록, Rev 정수를 올리지 않고 `rejectLetter()`로 `a, b, c...` 분기 문자 부여 + `review_status = 'REJECTED'` 보존.
3. **예외 처리 (중복반출 동시 수정 → 수동 CAD 통합)**:
   - 서로 다른 2개 이상 업체로 미반납 수정용 반출이 존재하거나 대기 중 시도가 겹치면 `determineRevBranch()`가 `RevN-a`, `RevN-b` 분기를 부여(선행 무분기 대기 건은 `'a'`로 소급).
   - 모든 반출 건이 회수되지 않은 상태에서는 `branchApprovalBlocked()`가 분기 승인을 차단.
   - 분기본 승인 시 `is_current`로 승격하지 않고 `documents.status = 'MERGE_REQUIRED'`로 전환.
   - CM이 두 분기본을 다운로드하여 **CAD(캐디안)로 수기 통합**한 뒤 [병합본 첨부 후 승인](`POST /documents/:id/branch-merge`, 업체명=`사내`)을 실행하면, 정식 `RevN`(branch=null)이 `is_current = true`·`ACTIVE`로 승격되고 기존 분기본들은 일괄 `MERGED`로 종결.

### 2.5 [BP-05] TDB/MDB 직접 편집·Zip 폴더 업로드·짝 폴더 병합
1. **선행 조건**: `screen.tdb_editor.*` 또는 `screen.mdb_editor.*` 권한.
2. **정상 절차**:
   - **폴더 편집**: 생성·이름변경·이동 시 `folders` `ltree` 경로와 집계 건수를 단일 트랜잭션으로 갱신(순환 이동·TDB↔MDB 교차 이동 차단).
   - **자료 등록/교체**: 신규 등록 시 `existing-rev` 조회로 기존 동명 자료 존재 시 Rev 자동 고정(`D-45`), 단건/일괄 교체는 검수 없이 즉시 현재본 갱신.
   - **Zip 폴더 업로드**: 1차 분석 시 `..` 경로·반쪽 세트·중복 파일이 발견되면 30분 TTL 2단계 확인 티켓 반환 → CM 승인 후 2차 확정 실행.
   - **DWG·PDF 짝 폴더 관리**: 동일 상위 폴더 직하위에 `DWG`·`PDF`가 모두 존재하고 파일명 대소문자 일치 시 자동 병합(`pairing_folder` 저장, 트리 숨김). 기 분리 폴더는 [DWG·PDF 폴더 병합]으로 사후 병합하며, `숨김 폴더 보기`에서 짝 폴더 편집 시 경고 팝업(`split_count` 안내) 후 병합을 해제하고 원 자료에 이력을 보존(`D-41`).

### 2.6 [BP-06] 삭제·폐기 보관함 복구 및 ADMIN 완전 삭제
1. **삭제/폐기 이동**: 폴더·자료 선택 후 `삭제 보관함`(`TRASH`) 또는 `폐기 보관함`(`RETIRE`)으로 묶음 이동(`archive_batches` 생성, `is_archived=true` 또는 `status='RETIRED'`).
2. **복구 및 조회**: 보관함 팝업에서 비고 작성, 삭제 보관함 묶음 Zip 다운로드, [복구] 실행 시 `original_path`로 원상 복구.
3. **ADMIN 완전 삭제 (삭제 보관함 한정)**: `role=ADMIN`이 2단계 확인("완전삭제" 입력)을 거쳐 실행(`POST /editor/trash/purge`, `/mdb-editor/trash/purge`). 타 활성 자료가 참조하는 Blob(`refcount > 0`)은 보존하고 고아 파일만 정리하며 감사 로그에 기록. **폐기 보관함은 완전 삭제 요청 시 `422 PURGE_NOT_ALLOWED`로 원천 차단**.

### 2.7 [BP-07] MDB 설비 Tag No 일괄 변경 이력
1. CM이 `MDB 관리` > `Tag 이력` 모달에서 공사 폴더·기존 Tag·신규 Tag·변경 사유를 입력해 초안(`DRAFT`) 등록 (`POST /mdb-tag-history`).
2. 대상 자료 미리보기(`GET /mdb-tag-history/:id/targets`)로 영향 받는 MDB 파일 전수 확인.
3. [적용](`POST /mdb-tag-history/:id/apply`) 실행 시 `mdb_file_tags` 일괄 갱신 + `mdb_tag_history_items` 변경 전/후 기록 + 상태 `APPLIED` 전환.
4. 오류 발견 시 [되돌리기](`POST /mdb-tag-history/:id/revert`)로 `mdb_tag_history_items` 기준 원복 + 상태 `REVERTED` 전환.

### 2.8 [BP-08] PDF 도면 마크업·스탬프·보관 및 DWG 원본 변환
1. 도면 상세(`TdbDetailPage`/`MdbDetailPage`) 진입 시 PDF 보유 건은 `PdfViewer.vue` iframe이 `/files/:id/view`를 로드(권한+감사 기록+Nginx 직송)하고 `dms-*.js` 17종 마크업 도구 및 DB 스탬프(`GET /stamps`)를 초기화.
2. 사용자가 도형·텍스트·스탬프를 배치 후 [보관하기] 클릭 시 `FavoritesHost` 브리지를 거쳐 `user_favorites`에 마크업 JSON 저장(건수·용량 상한 검증).
3. PDF가 없거나 원본 DWG/DXF 미리보기 선택 시 `/files/:id/rendition`이 `preview_renditions` 캐시를 확인하고, 미존재 시 `convert_preview` 작업 등록 → 워커가 LibreDWG(`dwg2dxf`/`dwglayers`) → `ezdxf`(한글 폰트 `NanumGothic` 치환) → `PyMuPDF`로 PDF 생성·캐싱 후 즉시 표시(실패 건은 24시간 재시도 억제).

### 2.9 [BP-09] 사용자·권한(그룹/개인/메뉴 CRUD)·동적 메뉴 관리
1. 관리자가 `사용자 관리`에서 소속 협력사(`partner_companies`)·신원·조직·재직상태 3단계(`ACTIVE`/`RETIRED`/`DELETED`)를 관리하고, 퇴직/중지 시 `is_active=false`로 로그인 즉시 차단(마지막 ADMIN 보호 `LAST_ADMIN`).
2. `접속권한 관리`에서 그룹별 36리프 권한 트리 + 사용자별 개인 추가 권한(합집합, 그룹 중복 키 차단 `ALREADY_FROM_GROUP`) 저장.
3. `그룹 메뉴권한 관리`에서 그룹별 17개 메뉴 V/C/R/U/D 버튼 권한 매트릭스 저장.
4. `메뉴 관리`에서 17개 메뉴 표시명·카테고리·순서·경로·활성여부 저장(`menus` 자체 비활성화 `MENU_LOCKED` 차단).
5. 모든 권한·메뉴 저장 커밋 시 `NOTIFY cache_perm` / `cache_menu`가 발생하여 재로그인 없이 전 API 인스턴스 캐시가 즉시 갱신.

### 2.10 [BP-10] 시스템 전체/증분 백업 생성·다운로드·파일 삭제
1. `백업 관리`(`/backup`)에서 `GET /backup/status`로 현재 Blob 파일 수·최근 백업 확인.
2. `screen.backup.run` 권한자가 유형(`FULL`/`INCREMENTAL`)·범위(`DB`/`FILES`)·압축 여부를 선택해 실행(`POST /backup/run`) → `backup_runs(PREPARING)` 생성 및 워커 `backup` 작업 등록.
3. 워커(`handlers/backup.py`)가 `pg_dump`(비밀번호 해시 초기값 치환) + 대상 Blob(증분 시 직전 백업 이후 신규 Blob)을 패키징하여 `BACKUP_ROOT`에 저장하고 `READY` 전환.
4. `screen.backup.run` 권한자가 다운로드 시 `download_count`·`last_download_at` 및 감사 로그 기록.
5. 용량 확보 시 `screen.backup.delete_file` 권한자가 물리 파일 삭제 실행 → 파일만 삭제하고 `backup_runs` 이력 행은 `FILE_DELETED` 상태로 영구 보존.
