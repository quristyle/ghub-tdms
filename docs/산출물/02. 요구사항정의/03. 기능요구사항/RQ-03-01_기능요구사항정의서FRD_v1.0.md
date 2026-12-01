# 기능 요구사항 정의서 (FRD: Functional Requirements Document)

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `RQ-03-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전** | `v1.0` |
| **작성 기준일** | 2026-12-01 |
| **도출 기준** | 고객 원천 요구사항(`05-기능인벤토리.md`, `06_요구사항_정의서.md`, `08_결정사항_이력.md`, `접속권한_화면별_버튼_및_기능_권한_분석서.md`) + 실제 구현 소스(23화면 · 11모달 · 17메뉴 · 36권한리프 · 211 API · 15백엔드모듈 · 4워커핸들러) |
| **분류** | `02. 요구사항정의 > 03. 기능요구사항` |

---

## 1. 기능 아키텍처 및 도출 원칙

### 1.1 도출 원칙
본 기능 요구사항 정의서는 고객사의 기존 레거시 기능(메뉴 9 / 화면 14 / 권한 리프 36 / API 201)을 100% 보존함과 동시에, 실제 재구축 소스(`ghub-tdms` `main` 브랜치)에 구현된 **보안 강화·아키텍처 전환·현업 편의 확장 기능**을 결합하여 **12개 기능 영역 · 총 85개 상세 기능 요구사항(`FR-001`~`FR-085`)**으로 체계화하였다.

### 1.2 기능 영역별 구성 요약

| 영역 코드 | 기능 영역명 | 요구사항 범위 | 건수 | 주요 화면 / 모달 | 주요 백엔드 모듈 |
|---|---|---|---:|---|---|
| **F-01** | 인증·세션·TOTP MFA | `FR-001` ~ `FR-007` | 7 | `SCR-01`, `SCR-02`, `SCR-03`, `MOD-02` | `auth` |
| **F-02** | 마이페이지·개인화·도움말 | `FR-008` ~ `FR-012` | 5 | `SCR-04`, `SCR-05`, `SCR-06`, `MOD-05` | `auth`, `web` |
| **F-03** | TDB 조회·탐색·최근수정본 | `FR-013` ~ `FR-019` | 7 | `SCR-07` | `folders`, `documents`, `jobs` |
| **F-04** | TDB 자료 상세·미리보기·이력 | `FR-020` ~ `FR-024` | 5 | `SCR-08` | `documents`, `files` |
| **F-05** | 반출대기함·비동기 Zip 반출·다운로드 | `FR-025` ~ `FR-031` | 7 | `SCR-07`, `SCR-12`, `MOD-03` | `cart`, `distributions`, `jobs`, `worker/zipbuild` |
| **F-06** | TDB 반출이력·미입고·수동반납 | `FR-032` ~ `FR-036` | 5 | `SCR-11`, `MOD-06` | `distributions`, `jobs` |
| **F-07** | TDB 반입·자동진단·검수·분기병합 | `FR-037` ~ `FR-046` | 10 | `SCR-09` | `imports`, `jobs` |
| **F-08** | TDB 관리·짝폴더병합·보관함 | `FR-047` ~ `FR-054` | 8 | `SCR-10` | `editor`, `archive`, `jobs` |
| **F-09** | MDB 조회·상세·다운로드 | `FR-055` ~ `FR-059` | 5 | `SCR-13`, `SCR-14` | `mdb`, `mdb_browse`, `files`, `jobs` |
| **F-10** | MDB 관리·기준목록·Tag 이력 | `FR-060` ~ `FR-066` | 7 | `SCR-15`, `MOD-07`~`MOD-11` | `mdb`, `archive` |
| **F-11** | PDF 마크업 뷰어·보관함·스탬프·원본변환 | `FR-067` ~ `FR-071` | 5 | `SCR-08`, `SCR-14`, `SCR-23`, `MOD-04` | `favorites`, `stamps`, `files`, `worker/preview` |
| **F-12** | 운영·권한·메뉴·카탈로그·감사·백업·큐 | `FR-072` ~ `FR-085` | 14 | `SCR-16`~`SCR-22` | `admin`, `catalog`, `jobs`, `worker/excel`, `worker/backup` |
| **합계** | **12개 영역** | **`FR-001` ~ `FR-085`** | **85** | **23화면 · 11모달** | **15 API 모듈 · 4 워커 핸들러** |

---

## 2. 영역별 상세 기능 요구사항

### 2.1 [F-01] 인증·세션·TOTP MFA (`FR-001` ~ `FR-007`)
- **`FR-001` 사내 계정 로그인 및 실패 잠금**: 아이디·비밀번호 검증(PBKDF2-HMAC-SHA256 600,000회, 미존재 계정 동일 시간 소모)을 수행하고, 계정 5회 연속 실패 시 15분 잠금(`login_attempts`), 출발지 IP 20회/15분 실패 시 차단한다(`POST /auth/login`).
- **`FR-002` TOTP 2차 인증(MFA) 등록 및 검증 (신규)**: `AUTH_TOTP` 활성화 시 1차 비밀번호 통과 후 `login_challenges`(TTL 등록 15분/검증 5분, 최대 5회 실패 폐기)를 발급한다. 미등록 사용자는 QR 코드(`qrcode`) 스캔으로 Authenticator 등록을 완료하고, 등록 사용자는 6자리 TOTP 코드를 검증(`totp_last_step` 재사용 차단)하여 정식 세션을 획득한다(`POST /auth/mfa`).
- **`FR-003` 서버 측 세션 유지 및 로그아웃**: PostgreSQL `sessions` 테이블에 256-bit 랜덤 세션 ID를 저장하고 `HttpOnly`·`SameSite=Strict`·`Secure` 쿠키(`tdms_sid`, 기본 12시간)로 유지한다. 로그아웃 시 서버 세션을 즉시 삭제하고 클라이언트 캐시를 초기화한다(`POST /auth/logout`, `GET /auth/me`).
- **`FR-004` 최초/임시 비밀번호 변경 및 유예**: 임시 난수 비밀번호 또는 구 초기 비밀번호 감지 시 `/password-change` 화면으로 유도한다. 구 초기 비밀번호는 즉시 변경을 강제(`PASSWORD_CHANGE_REQUIRED`)하며, 일반 변경 시 영문+숫자 8자 이상·아이디 미포함·기존 비밀번호 불일치를 검증하고 성공 시 기존 모든 세션을 즉시 무효화한다(`POST /auth/password`, `POST /auth/password/defer`).
- **`FR-005` 세션 만료 시 인라인 재인증 모달 (신규)**: 작업 중 API가 `401 UNAUTHORIZED`를 반환하면 화면 이동 없이 `ReauthenticationModal(MOD-02)`을 띄워 비밀번호+TOTP 재인증 후 중단된 API 요청을 1회 자동 재시도한다.
- **`FR-006` 권한 기반 첫 화면 자동 분기 및 무권한 안내**: 로그인 성공 또는 루트 접근 시 `/auth/me`가 반환하는 활성 메뉴 목록 순서대로 접근 가능한 첫 화면으로 자동 이동하며, 접근 가능 화면이 0건이면 `/no-access`(`SCR-03`) 안내 화면을 표시한다.
- **`FR-007` 개발·검증용 그룹별 빠른 로그인 (개발 한정)**: 개발/테스트 환경에서 그룹별(미소속 포함) 시험 계정 빠른 전환을 지원하되(`GET /auth/quick-login-users`, `POST /auth/quick-login`), 운영 전환 시 `NODE_ENV=production`에서 비활성화한다.

### 2.2 [F-02] 마이페이지·개인화·도움말 (`FR-008` ~ `FR-012`)
- **`FR-008` 마이페이지 내 정보·비밀번호·권한 조회 (신규)**: 상단 바 사용자명 클릭(`MyPageModal`, `MOD-05`) 또는 `/mypage`(`SCR-04`)에서 본인 신원(사번·부서·직위·소속사·연락처) 확인·수정(`PUT /auth/profile`), 비밀번호 변경, 보유 권한 요약, 로그아웃을 수행한다.
- **`FR-009` 네비게이션 레이아웃 및 다크/라이트 테마 개인화 (신규)**: 메뉴 배치 모드(`both` 상단+사이드바 / `top` 상단만 / `sidebar` 사이드바만)를 DB(`users.layout_mode`, `PUT /auth/layout`)에 저장하고, 테마(`system`/`light`/`dark`) 전환(`ThemeToggle`) 및 4개 카테고리 아코디언·56px 아이콘 레일·핀 고정을 지원한다.
- **`FR-010` 내 보관(즐겨찾기) 목록 바로가기**: 마이페이지 및 상단 바에서 본인 PDF 마크업 보관 목록을 조회·관리하고 대상 도면 뷰어로 즉시 이동한다.
- **`FR-011` 통합 사용자 도움말 (15장)**: `/help`(`SCR-05`)에서 TDB 조회·반출·반입검수·편집·보관함·MDB·마크업 뷰어·권한·백업 등 15장 분량의 내장 가이드를 제공한다.
- **`FR-012` 글로벌 토스트 피드백 및 배포 청크 자동 복구 (신규)**: 전 화면 알림을 중복 제거 토스트(`ToastHost`, `ok`/`info` 3.5초, `warn`/`err` 5초)로 통일하고, 배포 직후 구 JS 청크 로드 실패 시 10초 쿨다운 가드 하에 자동 새로고침(`chunkReload.ts`)한다.

### 2.3 [F-03] TDB 조회·탐색·최근수정본 (`FR-013` ~ `FR-019`)
- **`FR-013` 지연 로딩 폴더 트리 탐색 및 하위폴더 전체보기**: `ltree` 기반 폴더 트리(`GET /folders?docClass=TDB`)를 지연 로딩으로 탐색하고, 선택 폴더 직계 또는 `하위폴더 전체보기` 모드로 도면을 조회하며 트리 패널 폭을 드래그로 조절한다.
- **`FR-014` Isometric 분리 및 다조건 검색·3단계 정렬**: 기본 목록에서 Isometric을 제외하고 `Isometric 보기` 토글로 전환한다. 검색대상·분류·상태(정상/검수/반출/폐기)·보유형식(원본+사본/원본만/사본만)·수정일 구간(30일/90일/이전)·경로·공사·Rev·자료명으로 조합 검색하고, 모든 데이터 그리드 컬럼에 오름차순→내림차순→초기화 3단계 정렬을 제공한다(`GET /documents`).
- **`FR-015` 대용량 가상 스크롤 및 키셋 페이징**: TanStack Virtual 가상 스크롤과 keyset(cursor) 페이징(처음/이전/페이지 직접 이동/다음/끝)으로 수만 건 목록에서도 일정한 속도를 유지하며, 행 120ms hover 시 상세 데이터를 prefetch한다.
- **`FR-016` 최근 수정본 색상 강조 및 상단 바 공통 현황 팝업**: `updated_at != created_at`인 수정 도면의 최종수정일을 30일 이내(진하게)/31~90일(옅게) 강조하며, 상단 바 `[TDB 수정]`·`[TDB 반출]` 배지 클릭 시 최근 수정 목록(`GET /documents/recent-changes`, `/summary`) 및 반출 현황 팝업을 제공한다.
- **`FR-017` TDB 목록 전량 엑셀 내보내기**: 현재 검색·필터 조건 그대로 비동기 작업 큐(`POST /jobs/excel-export`)를 통해 수식 무력화된 `.xlsx` 파일을 생성·다운로드한다.
- **`FR-018` 폐기 보관함 열람**: `screen.tdb_editor.retire` 권한 보유자는 TDB 조회 화면에서 폐기 보관함 목록(`GET /documents/retired`)을 팝업으로 열람한다(조회전용 그룹은 버튼 비활성화).
- **`FR-019` TDB 도면 빠른 미리보기 및 단건 다운로드**: 목록 행에서 돋보기 아이콘으로 PDF.js 미리보기를 실행하거나 DWG·PDF·XLSX·ETC 보유 파일을 즉시 다운로드하며, 모든 열람·다운로드 행위를 감사 로그에 기록한다.

### 2.4 [F-04] TDB 자료 상세·미리보기·이력 (`FR-020` ~ `FR-024`)
- **`FR-020` 도면 속성 조회 및 목록 컨텍스트 순차 이동**: `/documents/:id`(`SCR-08`)에서 도면번호·경로·현재 Rev·상태·보유 형식·수정일 등 전체 속성을 조회하고, 이전 화면 검색 조건을 유지한 채 처음/이전/n·전체/다음/끝 네비게이션(`GET /documents/nav`, `/neighbors`)을 제공한다.
- **`FR-021` 도면 인라인 미리보기 및 이전 Rev 전환 비교**: PDF 보유 시 PDF.js 뷰어로 즉시 열람하고, DWG/DXF 원본 선택 시 워커 변환 미리보기(`/files/:id/rendition`, `/preview`)를 제공한다. 미리보기 탭에서 이전 리비전 선택 드롭다운 및 ◀▶ 버튼으로 과거 Rev 도면을 비교 열람한다.
- **`FR-022` Revision 이력 타임라인 및 비고 작성**: 승인본만 보기 토글을 포함한 전체 리비전·분기·반려 이력(`GET /documents/:id/revisions`)을 표시하고, `common.note_edit.revision` 권한 보유자만 비고(✎)를 작성한다(`POST /documents/:id/revisions/:rev/note`).
- **`FR-023` 도면별 반출 이력 조회 및 비고 작성**: 해당 도면의 전체 반출·반납 이력(`GET /documents/:id/distributions`)을 표시하고 `common.note_edit.distribution` 권한 보유자만 비고를 수정한다(`POST /distributions/:id/note`).
- **`FR-024` 상세 이력 엑셀 내보내기**: 도면 상세의 Revision 이력과 반출 이력을 각각 엑셀 파일로 내보낸다.

### 2.5 [F-05] 반출대기함·비동기 Zip 반출·다운로드 (`FR-025` ~ `FR-031`)
- **`FR-025` 사용자별 격리 반출대기함 담기/빼기 (고도화)**: TDB 조회에서 체크박스 선택 도면 또는 폴더 전체(`GET /documents/by-folder`)를 본인 전용 DB 반출대기함(`user_cart_items`, `POST /cart/items`, `/remove`, `/clear`)에 담고 제거한다. 세션 전환 시 타 사용자 장바구니가 절대 노출되지 않도록 완전 격리한다.
- **`FR-026` 반출대기함 계층 폴더 트리 및 드래그앤드롭 이동 (신규)**: `CartModal(MOD-03)` 내에서 사용자 개인 계층 폴더(`user_cart_folders`)를 트리 구조로 생성(자동 포커스·상위경로 표시)·이름변경·상위 이동(순환 이동 차단 `CIRCULAR_FOLDER_MOVE`)·삭제하며, 담긴 도면을 드래그앤드롭 또는 버튼으로 폴더 간 이동한다(`GET/POST/PATCH/DELETE /cart/folders*`, `POST /cart/items/move`).
- **`FR-027` 반출대기함 목록 엑셀 내보내기**: 대기함에 담긴 전체 또는 선택 폴더 내 도면 목록을 엑셀로 저장한다.
- **`FR-028` 반출 실행 (목적·업체·공사·폴더경로유지·중복경고)**: 대기함에서 반출 모달을 열어 목적(`MODIFY`/`REFERENCE`/`ETC`), 업체, 공사, 폴더 경로 유지 여부, 비고를 입력하고 반출을 실행한다(`POST /distributions`). `MODIFY`는 `screen.tdb_list.distribute.modify` 권한 보유자만 선택 가능하며, 5,000건 상한 제한 없이 대량 반출을 허용하고 타 업체 미반납 도면 포함 시 중복 반출 경고를 표시한다.
- **`FR-029` 비동기 Zip 압축 반출 작업 생성 (신규)**: 반출 실행 또는 대기함 직접 압축(`POST /cart/export-zip`) 시 Python 워커 `zip_build` 작업을 비동기 등록(`202 {jobId}`)하여, 폴더 경로 구조·`pairing_folder` 복원·`반출목록.xlsx` 매니페스트를 포함한 대용량 Zip을 웹 블로킹 없이 생성한다.
- **`FR-030` 반출자료 다운로드 전용 화면 (신규)**: `/export-downloads`(`SCR-12`)에서 본인이 요청한 비동기 반출 Zip 및 대용량 다운로드 작업 목록(`GET /jobs`), 상태(대기/진행중/완료/실패/취소), SSE 실시간 진행률(`GET /jobs/:id/stream`), 작업 취소(`POST /jobs/:id/cancel`)를 관리한다.
- **`FR-031` 반출 Zip 제로-카피 다운로드 및 재다운로드**: 완료된 반출 Zip을 Nginx `X-Accel-Redirect` 직송(`GET /jobs/:id/download`)으로 다운로드하며, 감사 로그에 기록한다.

### 2.6 [F-06] TDB 반출이력·미입고·수동반납 (`FR-032` ~ `FR-036`)
- **`FR-032` 자료별 / Zip별 반출 이력 검색**: `/distributions`(`SCR-11`)에서 자료별(`GET /distributions`) 및 Zip 묶음별(`GET /distributions/zip-exports`) 보기 모드를 전환하며, 기간·업체·공사·목적·상태(반입완료/반입미완료/확인필요/검수대기)·반출자 조건으로 검색한다. 타 사용자 반출자 선택은 `screen.tdb_distributions.viewer.other_user` 권한으로 통제한다.
- **`FR-033` 반출 Zip 상세 현황 조회 및 Zip 재다운로드**: 특정 반출 Zip 행 클릭 시 `ZipStatusModal(MOD-06)`에서 포함된 모든 도면별 반입 진행 상태(`GET /distributions/zip-status`)를 확인하고 반출 Zip 파일을 다시 내려받는다(`GET /distributions/zip-file`).
- **`FR-034` 미입고 현황 및 반입 대상 목록 조회**: 수정용 반출 중 미반납 건만 집계하는 미입고 현황(`GET /distributions/outstanding`, 오래된 순)과 반입 검수 연계용 반입 대상 목록(`GET /distributions/for-import`)을 조회한다.
- **`FR-035` 선택 반납처리 및 수정없이 반납처리**: `screen.tdb_distributions.confirm.manual_return` 권한 보유자가 수정 없이 종결할 반출 건을 개별/일괄(`POST /distributions/return`) 또는 Zip 단위(`POST /distributions/zip-return`)로 수동 반납 처리한다.
- **`FR-036` 반출 이력 비고 작성 및 각종 엑셀 내보내기**: `common.note_edit.distribution` 권한으로 비고를 수정하고, 자료별/Zip별/Zip상세/미입고/반입대상 목록을 각각 엑셀로 내보낸다.

### 2.7 [F-07] TDB 반입·자동진단·검수·분기병합 (`FR-037` ~ `FR-046`)
- **`FR-037` Zip 일괄 반입 등록**: `/import`(`SCR-09`)에서 협력사가 회수한 Zip 파일을 업로드(`POST /imports/zip`)하면 Zip Slip·Zip Bomb(2만건/200배)·암호화 여부를 검증한 뒤 백그라운드 반입 엔진(`jobs`)으로 자동 매칭·진단을 실행한다.
- **`FR-038` 반입 자료 선택 업로드 및 개별 반입**: 미반납 반출 대상 피커(`GET /imports/targets`)에서 대상 도면을 선택해 일괄 반입(`POST /imports/by-selection`)하거나 특정 도면 단건으로 수정본을 업로드(`POST /documents/:id/revisions`)한다.
- **`FR-039` 반입 화면 신규 자료 등록**: 반출 이력이 없는 신규 도면을 폴더·도면번호·원본+PDF 세트(`D-19`)로 반입 화면에서 직접 등록한다(`POST /imports/register-new`).
- **`FR-040` 반입 11종 자동 진단 엔진**: 파일명·경로·DWG/PDF 짝 폴더·표기 Rev(`_RevNN`)·중복 파일·기 반입 여부를 분석하여 11종 사유(`FILENAME_MISMATCH`, `PATH_MISMATCH`, `ORIGINAL_MISSING`, `PDF_MISSING`, `ALREADY_IMPORTED`, `NOT_DISTRIBUTED`, `DUPLICATE_FILE`, `REV_MISMATCH`, `REV_TAG_MISSING`, `REV_TAG_MALFORMED`, `REGISTER_FAILED`)를 판정한다. 다건 반출 폴더에서 이름 불일치 파일은 오배정 방지를 위해 `NOT_DISTRIBUTED`로 보낸다(`D-43`).
- **`FR-041` 검수 대기 목록 조회 및 도면 비교 보기**: 진단을 통과한 반입 건 목록(`GET /revisions/pending-review`)을 조회하고, 이전 승인본 PDF와 이번 반입본 PDF를 나란히 비교 열람한다.
- **`FR-042` 검수 단건/일괄 승인 및 반려**: `screen.tdb_import.review.approve`/`reject` 권한으로 단건(`POST /revisions/:id/review`) 또는 일괄(`POST /revisions/review-bulk`) 승인·반려(반려 사유 필수)를 수행한다. 승인 시 `determineRevBranch`/`approveOutcome` 규칙에 따라 정식 Rev 승격 또는 `MERGE_REQUIRED` 분기 전환을 원자적으로 처리한다.
- **`FR-043` 확인 필요 목록 조회·사유상세·미리보기·비교**: 진단 실패 항목(`GET /import-issues`)의 사유 상세, 첨부 PDF 미리보기(`GET /import-issues/:id/preview`), 기존 승인본과의 비교 보기를 제공한다(`D-42`).
- **`FR-044` 확인 필요 4대 조치 (재첨부·경로재선택·재검수·반려)**: 권한별로 자료 재첨부(`reattach`), 대상 도면/경로 재선택(`resolve`), 재검수(`recheck`, 업체·공사 일치 시 자동 도면 해결 `D-44`, `REV_MISMATCH`는 CM 확인 통과 `D-42`), 반려(`discard`)를 수행한다.
- **`FR-045` 중복반출 현황 조회 및 분기 병합본 첨부 승인**: 중복반출 현황(`GET /documents/:id/duplicate-distributions`)을 확인하고, 전량 회수 완료 후 CM이 CAD로 통합한 `사내` 통합본을 첨부 승인(`POST /documents/:id/branch-merge`)하여 정식 Rev 승격 및 기존 분기본 `MERGED` 종결을 수행한다.
- **`FR-046` 반입·검수 목록 엑셀 내보내기**: 검수 대기, 확인 필요, 반입 대상, 중복반출 현황 목록을 각각 엑셀로 내보낸다.

### 2.8 [F-08] TDB 관리·짝폴더병합·보관함 (`FR-047` ~ `FR-054`)
- **`FR-047` TDB 폴더 생성·이름변경·이동**: `/editor`(`SCR-10`)에서 `screen.tdb_editor.folder` 권한으로 빈 폴더 생성(`POST /editor/folders`), 이름 변경(`PATCH /editor/folders/:id`), 위치 이동(`POST /editor/folders/:id/move`, 순환·도메인 교차 이동 차단)을 `ltree` 트랜잭션으로 즉시 처리한다.
- **`FR-048` TDB 자료 단건/일괄 편집 (이름변경·이동·교체)**: `screen.tdb_editor.document` 권한으로 자료명/속성 수정(`PATCH /editor/documents/:id`), 일괄 이동(`POST /editor/documents/move`), 단건/일괄 파일 교체(`replace`, `replace-bulk`)를 검수 없이 즉시 반영한다.
- **`FR-049` TDB 신규 자료 등록 및 Rev 자동 매칭**: 기존 동일명 자료의 현재 Rev를 사전 조회(`GET /editor/documents/existing-rev`)하여 짝 파일 추가 시 기존 Rev로 자동 고정하고, 신규 자료는 지정 Rev(기본 0)로 등록한다(`POST /editor/documents/register`, `D-45`).
- **`FR-050` TDB Zip 폴더 일괄 업로드 (2단계 확인 티켓)**: `screen.tdb_editor.zip_register` 권한으로 Zip 폴더를 업로드(`POST /editor/zip-register`)한다. 상위 경로(`..`) 포함·반쪽 세트·중복 파일 감지 시 30분 TTL 2단계 확인 티켓을 발급하여 CM 승인 후 안전하게 일괄 등록한다(`D-32`, `D-33`).
- **`FR-051` DWG·PDF 짝 폴더 후보 탐색·사후 병합 및 숨김 보기**: `DWG`·`PDF` 형제 폴더가 모두 존재하는 후보(`GET /editor/pair-folders/candidates`, 대소문자만 다른 건 별도 안내 `D-47`)를 탐색하여 선택 병합(`POST /editor/pair-folders/merge`)한다. `숨김 폴더 보기` 토글 시 실제 `pairing_folder`를 트리에 표시하며, 짝 폴더 편집 시 경고 후 병합을 해제한다(`D-41`).
- **`FR-052` 삭제 보관함(TRASH) 이동·조회·복구·비고·Zip 다운로드**: 폴더/자료를 삭제 보관함으로 묶음 이동(`POST /editor/trash`), 목록·건수 조회(`GET /editor/trash`), 원래 경로 복구(`POST /editor/trash/restore`), 비고 작성(`common.note_edit.tdb_trash`), 묶음 Zip 다운로드(`POST /editor/trash/:id/download`)를 지원한다.
- **`FR-053` 삭제 보관함 ADMIN 2단계 완전 삭제**: `ADMIN` 역할에 한해 삭제 보관함 묶음에 대해 2단계 확인 후 물리 파일(`refcount` 타 참조 보호)과 DB 행을 영구 삭제하고 확보 용량을 안내한다(`POST /editor/trash/purge`, `D-38`, `D-47`).
- **`FR-054` 폐기 보관함(RETIRE) 이동·조회·복구·비고**: `screen.tdb_editor.retire` 권한으로 자료를 폐기 보관함으로 이동(`POST /editor/retired`), 조회, 복구, 비고 작성한다. 폐기 보관함의 완전 삭제는 정책상 원천 차단(`PURGE_NOT_ALLOWED`)한다.

### 2.9 [F-09] MDB 조회·상세·다운로드 (`FR-055` ~ `FR-059`)
- **`FR-055` MDB 폴더 트리 및 다조건·Tag 자동완성 검색**: `/mdb`(`SCR-13`)에서 MDB 폴더 트리(`GET /folders?docClass=MDB`), 설비유형·자료유형·Tag No 자동완성(`GET /mdb/tags/suggest`)·연도·공사·전용/공용/확인필요·원본/사본 보유 필터·자료명으로 검색한다(`GET /mdb`, `/mdb/meta`). 같은 폴더·같은 자료명의 원본과 PDF는 1건 자료로 통합 표시한다(`D-40`).
- **`FR-056` MDB 다운대기함 및 폴더 단위 비동기 Zip 다운로드**: 선택한 MDB 자료 또는 폴더 전체(`GET /mdb/ids-by-folder`)를 다운대기함에 담아 비동기 Zip으로 내려받는다(`POST /mdb/download-zip`).
- **`FR-057` MDB 자료 상세 조회·미리보기·다운로드**: `/mdb/:id`(`SCR-14`)에서 메타데이터·연결 Tag No·원본/사본 소스 목록(`GET /mdb/:id`, `/sources`)을 확인하고, 목록 컨텍스트 순차 이동(`GET /mdb/nav`), PDF/원본 변환 미리보기(`/mdb/files/:id/view|rendition|preview`), 원본/PDF 다운로드(`/mdb/files/:id/download`)를 수행한다.
- **`FR-058` MDB 폐기 보관함 보기**: MDB 조회 화면에서 폐기 보관함 자료를 열람한다(권한 기반 제어).
- **`FR-059` MDB 목록 전량 엑셀 내보내기**: 현재 검색 조건의 MDB 목록을 비동기 작업 큐로 엑셀 내보내기한다.

### 2.10 [F-10] MDB 관리·기준목록·Tag 이력 (`FR-060` ~ `FR-066`)
- **`FR-060` MDB 폴더·자료 편집 및 설비유형 일괄 변경**: `/mdb-editor`(`SCR-15`)에서 폴더 생성·이름변경·이동, `MdbInfoModal(MOD-07)`을 통한 자료 속성(설비유형·자료유형·Tag No·연도·공사·구분) 수정·교체, 다건 이동 및 설비유형 일괄 변경(`POST /mdb-editor/files/equipment-type`)을 수행한다.
- **`FR-061` MDB 신규 등록 및 Zip 폴더 일괄 업로드**: 단건/복수 파일 신규 등록(`POST /mdb-editor/register`) 및 Zip 폴더 일괄 업로드(`POST /mdb-editor/zip-register`)를 지원한다.
- **`FR-062` MDB 미분류 자료 일괄 정리**: `UnclassifiedModal(MOD-09)`에서 설비유형·자료유형·Tag가 누락된 미분류 자료(`GET /mdb-editor/unclassified`)를 조회·보완한다.
- **`FR-063` MDB 원본·사본 짝 폴더 병합**: `PairMergeModal(MOD-10)`에서 `DWG`·`PDF` 짝 폴더 후보 탐색·병합(`GET/POST /mdb-editor/pair-folders/*`) 및 숨김 폴더 보기를 지원한다.
- **`FR-064` MDB 삭제·폐기 보관함 관리**: TDB와 동일한 삭제 보관함(이동·복구·비고·Zip 다운·ADMIN 완전삭제) 및 폐기 보관함(이동·복구·비고, 완전삭제 불가)을 제공한다.
- **`FR-065` MDB 3종 기준목록(설비유형·자료유형·Tag 변경사유) 관리**: `TypeListModal(MOD-08)`에서 `/equipment-types`, `/mdb-doc-types`, `/mdb-tag-reasons` 3개 마스터의 조회·추가·이름변경·숨김·숨김해제·완전삭제(`D-31`)를 관리한다.
- **`FR-066` MDB 설비 Tag No 일괄 변경 이력**: `TagHistoryModal(MOD-11)`에서 변경 전/후 Tag·공사 폴더·변경 사유를 지정해 이력을 등록(`DRAFT`), 대상 파일 미리보기(`/targets`), 수정, 일괄 적용(`APPLIED`), 되돌리기(`REVERTED`)한다(`/mdb-tag-history*`).

### 2.11 [F-11] PDF 마크업 뷰어·보관함·스탬프·원본변환 (`FR-067` ~ `FR-071`)
- **`FR-067` PDF.js 도면 열람 및 17종 마크업 도구**: `PdfViewer.vue` iframe 브리지로 PDF.js 6.3.289 + `dms-*.js` 17종(도구창 고정, 텍스트/마크업 선택, 손 도구/스페이스바, 형광펜/펜/텍스트, 사각형/타원/삼각형/밸브/블라인드/직선/화살표/LOTO 글자도형, 15도 스냅 회전, Ctrl+끌기/Shift 복사, 고무줄 다중선택, 지우개/채우기/링크, Ctrl+Z, 원본/사본 전환)을 제공한다.
- **`FR-068` 사용자 마크업 보관함 (저장·복원·관리)**: `FavoritesHost(MOD-04)` 브리지를 통해 편집한 마크업 JSON을 계정별 보관함(`user_favorites`, 건수·용량 제한 검증)에 저장·다른 이름 저장·설명 수정·삭제·복원·보조 미리보기한다(`/favorites*`).
- **`FR-069` 도면 스탬프 통합 관리 및 뷰어 연동 (신규)**: `/stamps`(`SCR-23`)에서 `screen.users.access` 권한으로 도장·표·서명·기타 분류 스탬프 이미지·크기·활성여부를 등록·수정·삭제하고(`GET/POST/PUT/DELETE /stamps`), PDF 뷰어 `dms-stamp.js`에서 즉시 도면에 배치한다.
- **`FR-070` DWG/DXF 원본 파일 비동기 PDF 변환 미리보기**: PDF 사본이 없는 도면이나 원본 DWG/DXF 확인 요청 시 `preview_renditions` 캐시를 조회하고, 미변환 시 워커 `convert_preview`(ODA/LibreDWG `dwg2dxf`+`dwglayers` → `ezdxf` 한글 글꼴 치환 → `PyMuPDF` 벡터 PDF)가 비동기 변환 후 브라우저에 스트리밍한다. 실패 건은 24시간 재시도 억제 정책을 적용한다.
- **`FR-071` 파일 열람·미리보기·다운로드 감사 강제 및 제로-카피 전송**: 모든 파일 열람(`/view`, `/preview`, `/download`)은 권한 검증과 감사 로그 기록을 통과한 뒤 Nginx `X-Accel-Redirect: /_blob/...`으로 커널 직송한다.

### 2.12 [F-12] 운영·권한·메뉴·카탈로그·감사·백업·큐 (`FR-072` ~ `FR-085`)
- **`FR-072` 시스템 감사 로그 조회 및 전량 엑셀 내보내기**: `/audit`(`SCR-16`)에서 기간·화면·동작·사용자(타 사용자 선택은 `screen.audit.viewer.other_user` 권한)·자료명/파일명으로 월 파티션 `audit_log`를 조회(`GET /audit-log`, `/meta`)하고 비동기 엑셀로 내보낸다.
- **`FR-073` 사용자 계정·신원·조직 관리 (고도화)**: `/users`(`SCR-17`)에서 사용자 목록(재직/퇴직/삭제 3단계 필터, 부서 필터, 통합 검색), 계정 추가·수정(사번·부서·직위·소속구분·협력사·연락처·그룹·역할·활성여부, 마지막 관리자 보호 `LAST_ADMIN`), 비밀번호 초기화(12자 난수), TOTP OTP 초기화(`reset-totp`), 로그인 잠금 해제(`unlock`)를 수행한다.
- **`FR-074` 사용자 소속 협력업체 관리 (신규)**: `/users` 화면 내 소속 협력업체(`partner_companies`, 도면 제작업체 `vendors`와 분리)의 목록 조회(소속 인원수 집계)·추가·수정·삭제를 관리한다.
- **`FR-075` 권한 그룹 관리 및 36리프 권한 트리 설정**: `/users`·`/permissions`(`SCR-18`)에서 권한 그룹 CRUD·구성원 조회·36개 고정 리프 권한 트리(`PermissionTree`, 상위→하위 cascade, 미저장 변경 경고)를 저장한다(`/groups*`). 변경 시 `LISTEN cache_perm`으로 즉시 반영된다.
- **`FR-076` 개인 추가 권한 관리 (신규)**: `/permissions`(`SCR-18`)에서 특정 사용자에게 그룹 권한 외 추가 리프 권한을 합집합으로 부여·해제한다(`GET/PUT /users/:id/permissions`, 그룹 보유 키 중복 등록 차단 `ALREADY_FROM_GROUP`).
- **`FR-077` 그룹별 메뉴 C/R/U/D 버튼 권한 매트릭스 관리 (신규)**: `/group-permissions`(`SCR-19`)에서 사용자 그룹별로 17개 메뉴의 열람(V)·생성(C)·조회(R)·수정(U)·삭제(D) 권한을 일괄 설정(`GET/PUT /groups/:id/menu-permissions`)하여 전 화면 버튼 활성·비활성과 연동한다.
- **`FR-078` DB 기반 동적 메뉴 관리 (신규)**: `/menus`(`SCR-20`)에서 17개 메뉴의 표시명·카테고리·정렬순서·경로·활성여부를 편집·저장(`GET/PUT /menus`)하며, `menus` 관리 화면 자체 비활성화(`MENU_LOCKED`) 및 경로 중복(`DUPLICATE_PATH`)을 차단한다.
- **`FR-079` 공사·업체 통합 카탈로그 관리 (신규)**: `/projects`, `/vendors`(`SCR-22`)에서 도면 반출·반입용 공사 및 제작업체 마스터를 조회·추가·이름변경·숨김·숨김해제(물리 삭제 금지)하며, 반출 팝업 내장 위젯(`ProjectManager`)과 동기화한다.
- **`FR-080` 시스템 백업 상태 조회 및 전체/증분 백업 생성**: `/backup`(`SCR-21`)에서 대상 파일 수·최근 백업 현황(`GET /backup/status`)을 확인하고, `screen.backup.run` 권한으로 전체(`FULL`)/증분(`INCREMENTAL`)·범위(DB/FILES)·압축 여부·저장 위치를 지정해 비동기 백업(`POST /backup/run`)을 실행한다.
- **`FR-081` 백업 이력 관리·다운로드·파일 삭제**: 백업 회차 이력(`GET /backup/runs`), 다운로드 횟수/시각 추적 및 다운로드(`GET /backup/runs/:id/download`), 비고 작성, `screen.backup.delete_file` 권한 전용 물리 파일 삭제(이력 행 `FILE_DELETED` 영구 유지) 및 이력 엑셀 내보내기를 제공한다.
- **`FR-082` 비동기 작업 큐 실행·진행률 스트리밍·취소**: `jobs` 테이블과 Python 워커 4종 핸들러(`excel_export`, `zip_build`, `convert_preview`, `backup`) 및 API 내 백그라운드 반입 작업을 통합 관리하고, SSE 진행률(`GET /jobs/:id/stream`)·상태 조회·취소·결과 다운로드를 제공한다.
- **`FR-083` 시스템 헬스체크 및 운영 상태 감시**: `GET /health`에서 DB 연결(`SELECT 1`)을 검증하여 Docker Healthcheck 및 호스트 Nginx 장애 감지(503 점검 화면 전환)에 연동한다.
- **`FR-084` 인프로세스 4채널 캐시 및 LISTEN/NOTIFY 즉시 무효화**: 권한(`cache_perm`), 폴더 트리(`cache_tree`), 기준목록(`cache_types`), 메뉴(`cache_menu`)를 LRU 캐싱하고, 변경 트랜잭션 커밋 시 PostgreSQL `NOTIFY`로 전 API 인스턴스 캐시를 즉시 무효화한다.
- **`FR-085` 라우트 선언 기동 검증 및 계약 기반 입력·출력 검증**: 서버 기동 시 `assertRouteDeclarations`가 211개 전체 API의 권한·감사·응답 스키마 선언을 전수 검증하고, `@tdms/contracts` Zod 스키마로 요청 검증 및 `fast-json-stringify` 응답 직렬화를 수행한다.
