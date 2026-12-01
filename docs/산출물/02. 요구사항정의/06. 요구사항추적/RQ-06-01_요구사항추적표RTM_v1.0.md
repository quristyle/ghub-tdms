# 요구사항 추적표 (RTM: Requirements Traceability Matrix)

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `RQ-06-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전** | `v1.0` |
| **작성 기준일** | 2026-12-01 |
| **최종 산출물 형식** | Excel (`.xlsx`) |
| **추적 범위** | 업무 요구사항 32건(`BR-01~32`) · 기능 요구사항 85건(`FR-001~085`) · 비기능 요구사항 36건(`NFR-001~036`) = **총 153건** ↔ 설계(`SD-01~06`) ↔ 화면(23)·모달(11)·API(211)·DB(36테이블)·테스트(29스위트) |
| **분류** | `02. 요구사항정의 > 06. 요구사항추적` |

---

## 1. 전체 요구사항 추적 요약

| 요구사항 분류 | ID 체계 | 총 건수 | 설계 매핑 완료 | 소스 구현 완료 | 검증(테스트/실측) 매핑 | 커버리지 | 비고 |
|---|---|---:|---:|---:|---:|---:|---|
| **업무 요구사항 (BRD)** | `BR-01` ~ `BR-32` | 32 | 32 | 32 | 32 | 100% | 승계 15 · 고도화/신규 8 · 신규(소스/보안/성능) 9 |
| **기능 요구사항 (FRD)** | `FR-001` ~ `FR-085` | 85 | 85 | 85 | 85 | 100% | 12개 기능 영역 · 23화면 · 11모달 · 211 API 대응 |
| **비기능 요구사항 (NFR)** | `NFR-001` ~ `NFR-036` | 36 | 36 | 36 | 36 | 100% | 성능 8 · 보안 11 · 신뢰성 5 · 가용성 4 · 사용성 4 · 유지보수 4 |
| **합계** | **전 계층 추적** | **153** | **153** | **153** | **153** | **100%** | 운영 전환 조건 2건(`quick-login` 차단, `AUTH_TOTP=required`) 별도 체크 |

---

## 2. 업무 요구사항 ↔ 기능/비기능 요구사항 및 고객 출처 추적표 (32건)

| 업무 ID | 도메인 | 업무 요구사항명 | 고객 원천 출처 | 매핑 기능 ID (`FR`) | 매핑 비기능 ID (`NFR`) | 설계 산출물 (`SD`) | 상태 |
|---|---|---|---|---|---|---|:---:|
| `BR-01` | TDB 조회 | EPC 표준 폴더 체계 및 도면번호 보존 | `D-4`, `D-5` | `FR-013`, `FR-020` | `NFR-003`, `NFR-021` | `SD-03-01`, `SD-04-01` | 완료 |
| `BR-02` | TDB 조회 | Isometric 분리 탐색·다조건 검색·3단계 정렬 | `06_요구사항` 3.2 | `FR-014`, `FR-015` | `NFR-001`, `NFR-002` | `SD-03-01`, `SD-04-01` | 완료 |
| `BR-03` | TDB 조회 | DWG-PDF 쌍 및 부분 보유 데이터 수용 | `D-10`, `D-19` | `FR-019`, `FR-039` | `NFR-020` | `SD-03-01`, `SD-04-02` | 완료 |
| `BR-04` | TDB 조회 | 최근 수정본 강조 및 상단 바 공통 현황 배지 | `D-26` | `FR-016` | `NFR-031` | `SD-03-02`, `SD-05-02` | 완료 |
| `BR-05` | TDB 반출 | 사용자별 반출대기함 계층폴더·비동기 Zip·다운로드 | `0029`, `0032`, `1a27634` | `FR-025`, `FR-026`, `FR-027`, `FR-029`, `FR-030`, `FR-031` | `NFR-005`, `NFR-006` | `SD-02-01`, `SD-03-01`, `SD-04-02` | 완료 |
| `BR-06` | TDB 반출 | 반출 목적 구분 및 공사·업체 카탈로그 연동 | `D-21`, `D-23` | `FR-028`, `FR-079` | `NFR-013` | `SD-03-01`, `SD-05-01` | 완료 |
| `BR-07` | TDB 반출 | 중복 반출 경고 안내 및 현황 추적 | `06_요구사항` 3.5 | `FR-028`, `FR-045` | `NFR-022` | `SD-02-01`, `SD-05-02` | 완료 |
| `BR-08` | TDB 반출 | 반출 이력·미입고 관리 및 수정없이 반납 | `D-23`, `06_요구사항` 3.7~3.8 | `FR-023`, `FR-032`~`FR-036` | `NFR-001`, `NFR-013` | `SD-03-01`, `SD-05-01` | 완료 |
| `BR-09` | TDB 반입·검수 | Zip·선택·개별 반입 등록 및 파일 세트 검증 | `D-19`, `D-20`, `D-33` | `FR-037`, `FR-038`, `FR-039` | `NFR-015`, `NFR-020` | `SD-02-01`, `SD-05-01` | 완료 |
| `BR-10` | TDB 반입·검수 | 11종 자동 진단 및 확인 필요 4대 조치 | `D-42`, `D-43`, `D-44` | `FR-040`, `FR-043`, `FR-044`, `FR-046` | `NFR-022`, `NFR-033` | `SD-02-01`, `SD-04-03` | 완료 |
| `BR-11` | TDB 반입·검수 | 리비전 자동 채번 및 승인/반려 규칙 | `D-14` | `FR-022`, `FR-041`, `FR-042` | `NFR-004`, `NFR-022` | `SD-02-01`, `SD-04-01` | 완료 |
| `BR-12` | TDB 반입·검수 | 중복반출 분기 및 사내 CAD 수동 통합 승인 | `01_개요` 5, `D-14` | `FR-042`, `FR-045` | `NFR-022`, `NFR-035` | `SD-02-01`, `SD-04-03` | 완료 |
| `BR-13` | TDB 관리 | CM 폴더·자료 즉시 편집 및 Zip 폴더 업로드 | `D-27`, `D-45` | `FR-047`, `FR-048`, `FR-049`, `FR-050` | `NFR-003`, `NFR-015` | `SD-02-01`, `SD-03-01` | 완료 |
| `BR-14` | TDB 관리 | DWG·PDF 짝 폴더 자동·사후 병합 및 숨김 보기 | `D-34`~`D-41`, `D-46`, `D-47` | `FR-051` | `NFR-020`, `NFR-021` | `SD-02-01`, `SD-03-01` | 완료 |
| `BR-15` | TDB 관리 | 삭제·폐기 보관함 복구 및 ADMIN 완전 삭제 | `D-6`, `D-38` | `FR-018`, `FR-052`, `FR-053`, `FR-054`, `FR-064` | `NFR-020`, `NFR-021` | `SD-02-01`, `SD-04-02` | 완료 |
| `BR-16` | MDB 조회 | MDB 원본+사본 1건 통합 조회 및 다조건·Tag 검색 | `D-28`, `D-40` | `FR-055`~`FR-059` | `NFR-001`, `NFR-006` | `SD-03-01`, `SD-04-02` | 완료 |
| `BR-17` | MDB 관리 | MDB 편집·미분류 정리·짝폴더·3종 기준목록 | `D-28`, `D-31` | `FR-060`~`FR-065` | `NFR-021`, `NFR-035` | `SD-03-01`, `SD-05-02` | 완료 |
| `BR-18` | MDB 관리 | MDB 설비 Tag No 일괄 변경 이력(등록·적용·원복) | `mdb_tag_history` | `FR-066` | `NFR-021` | `SD-03-01`, `SD-04-02` | 완료 |
| `BR-19` | 도면 뷰어 | PDF.js 웹 도면 열람 및 `dms-*.js` 17종 마크업 | `D-1`, `00-시스템개요` 7 | `FR-021`, `FR-067` | `NFR-019`, `NFR-029`, `NFR-030` | `SD-01-01`, `SD-02-02` | 완료 |
| `BR-20` | 도면 뷰어 | 사용자 마크업 보관함 및 도면 스탬프 통합 관리 | `favorites`, `0017` | `FR-010`, `FR-068`, `FR-069` | `NFR-021`, `NFR-031` | `SD-03-01`, `SD-04-02` | 완료 |
| `BR-21` | 도면 뷰어 | DWG/DXF 원본 비동기 PDF 변환 미리보기 | `D-102`, `0020` | `FR-070` | `NFR-006`, `NFR-015`, `NFR-030` | `SD-01-02`, `SD-02-01` | 완료 |
| `BR-22` | 사용자·권한 | 사용자 신원·조직·협력사·재직상태 3단계 관리 | `0014`, `05-인벤토리` 3.8.1 | `FR-073`, `FR-074` | `NFR-017`, `NFR-021` | `SD-03-01`, `SD-04-02` | 완료 |
| `BR-23` | 사용자·권한 | 2계층 권한(그룹+개인 36리프 & 메뉴 C/R/U/D) | `D-29`, `0016`, `0028`~`0031` | `FR-006`, `FR-075`, `FR-076`, `FR-077` | `NFR-013`, `NFR-035` | `SD-04-03`, `SD-06-01` | 완료 |
| `BR-24` | 운영·기준정보 | DB 기반 동적 메뉴 및 공사·업체 통합 관리 | `0015`, `0018`, `0019`, `0024` | `FR-078`, `FR-079` | `NFR-021`, `NFR-033` | `SD-03-02`, `SD-04-03` | 완료 |
| `BR-25` | 공통·개인화 | 마이페이지 및 레이아웃·테마 개인화·도움말 | `0026`, `0027`, `48699e2` | `FR-008`, `FR-009`, `FR-011` | `NFR-031`, `NFR-032` | `SD-02-02`, `SD-03-02` | 완료 |
| `BR-26` | 보안·인증 | 난수비번·잠금·서버세션·TOTP MFA·경계보안 | `S-01`~`S-05`, `S-08`~`S-10` | `FR-001`~`FR-005`, `FR-007` | `NFR-009`~`NFR-012`, `NFR-014`, `NFR-018` | `SD-06-01`, `SD-06-02` | 완료 |
| `BR-27` | 보안·파일 | 선언형 권한·감사 기동검증 및 업로드·Zip 보안 | `S-06`, `S-07`, `S-11`~`S-14` | `FR-071`, `FR-085` | `NFR-013`, `NFR-015`, `NFR-016` | `SD-05-01`, `SD-06-01` | 완료 |
| `BR-28` | 감사·로그 | 월별 파티션 불변 감사 로그 조회·내보내기 | `S-07`, `S-24`, `G-16` | `FR-072` | `NFR-017`, `NFR-028` | `SD-04-01`, `SD-06-01` | 완료 |
| `BR-29` | 백업·복구 | 전체·증분 시스템 백업 생성·다운로드·이력 보존 | `D-105`, `S-18`, `S-19` | `FR-080`, `FR-081` | `NFR-018`, `NFR-027` | `SD-02-01`, `SD-04-02` | 완료 |
| `BR-30` | 성능·아키텍처 | 대용량 고속 조회·폴더 편집 및 4채널 캐시 | `06-성능기준` | `FR-015`, `FR-047`, `FR-084` | `NFR-001`~`NFR-004`, `NFR-007` | `SD-01-01`, `SD-04-01` | 완료 |
| `BR-31` | 성능·아키텍처 | 불변 Blob 제로-카피 및 비동기 작업 큐·SSE | `00-시스템개요` 6 | `FR-017`, `FR-024`, `FR-031`, `FR-059`, `FR-082` | `NFR-005`, `NFR-006`, `NFR-008`, `NFR-020`, `NFR-023` | `SD-01-01`, `SD-02-01` | 완료 |
| `BR-32` | 품질·운영 | 계약 단일화·자동화 테스트·컨테이너 롤백 배포 | `S-15`, `S-20`, `07-운영배포` | `FR-012`, `FR-083` | `NFR-019`, `NFR-024`~`NFR-026`, `NFR-032`~`NFR-036` | `SD-01-02`, `SD-02-03` | 완료 |

---

## 3. 기능 요구사항 전수 추적 매트릭스 (85건: FR-001 ~ FR-085)

| 기능 ID | 업무 ID | 기능명 | 화면 / 모달 | API ID 범위 (`SD-05-02`) | 관련 DB 테이블 (`SD-04-02`) | 소스 모듈 (`SD-02-03`) | 테스트 / 검증 근거 | 상태 |
|---|---|---|---|---|---|---|---|---|
| `FR-001` | `BR-26` | 로그인 및 계정/IP 잠금 | `SCR-01` | `API-004` | `users`, `login_attempts`, `audit_log` | `api/auth`, `core/password.ts` | `password.test.ts`, `login.test.ts` | 완료 |
| `FR-002` | `BR-26` | TOTP 2차 인증 등록·검증 | `SCR-01` | `API-005` | `users`, `login_challenges`, `sessions` | `api/auth`, `core/totp.ts` | `totp.test.ts`, `login.test.ts` | 완료 |
| `FR-003` | `BR-26` | DB 서버 세션 및 로그아웃 | `SCR-01`, `SCR-04` | `API-006`, `API-007` | `sessions`, `users` | `api/auth`, `core/session.ts` | `logout.test.ts`, `api.test.ts` | 완료 |
| `FR-004` | `BR-26` | 초기/임시 비번 변경 및 유예 | `SCR-02` | `API-010`, `API-011` | `users`, `sessions` | `api/auth`, `PasswordChangePage.vue` | `password.test.ts` | 완료 |
| `FR-005` | `BR-26` | 세션 만료 인라인 재인증 | `MOD-02` | `API-004`, `API-005` | `sessions` | `lib/api.ts`, `ReauthenticationModal.vue` | `api.test.ts` | 완료 |
| `FR-006` | `BR-23` | 권한 기반 첫 화면 자동 분기 | `SCR-03` | `API-007` | `menus`, `group_permissions`, `user_permissions` | `web/router.ts`, `NoAccessPage.vue` | `router.test.ts` | 완료 |
| `FR-007` | `BR-26` | 개발용 그룹별 빠른 로그인 | `SCR-01` | `API-002`, `API-003` | `users`, `groups`, `sessions` | `api/auth/routes.ts`, `LoginPage.vue` | `login.test.ts` (운영차단대상) | 완료 |
| `FR-008` | `BR-25` | 마이페이지 프로필·권한·로그아웃 | `SCR-04`, `MOD-05` | `API-007`, `API-008` | `users`, `partner_companies` | `api/auth`, `MyPage.vue` | `myPage.test.ts` | 완료 |
| `FR-009` | `BR-25` | 레이아웃(3종)·테마 개인화 | `SCR-04`, `UI-01` | `API-009` | `users` (`layout_mode`) | `AppShell.vue`, `NavSidebar.vue`, `ThemeToggle.vue` | `theme.test.ts`, `NavSidebar.test.ts` | 완료 |
| `FR-010` | `BR-20` | 내 마크업 보관 요약·바로가기 | `SCR-04`, `MOD-04` | `API-036`, `API-037` | `user_favorites` | `api/favorites`, `FavoritesHost.vue` | `myPage.test.ts` | 완료 |
| `FR-011` | `BR-25` | 내장 사용자 도움말 (15장) | `SCR-05` | - | - | `HelpPage.vue` | 화면 검수 | 완료 |
| `FR-012` | `BR-32` | 글로벌 토스트 및 청크 자동 복구 | `UI-09` | - | - | `lib/toast.ts`, `lib/chunkReload.ts` | `toast.test.ts`, `chunkReload.test.ts` | 완료 |
| `FR-013` | `BR-01` | TDB 지연로딩 폴더 트리 탐색 | `SCR-07` | `API-012`, `API-013` | `folders`, `documents` | `api/folders`, `LazyTree.vue` | `browse.test.ts`, DB 실측 | 완료 |
| `FR-014` | `BR-02` | Isometric 분리·다조건·3단계 정렬 | `SCR-07` | `API-013` | `documents`, `folders` | `api/documents`, `TdbListPage.vue`, `gridSort.ts` | `browse.test.ts`, `gridSort.test.ts` | 완료 |
| `FR-015` | `BR-30` | 가상 스크롤·키셋 페이징·prefetch | `SCR-07` | `API-013`, `API-019` | `documents` | `DataTable.vue`, `TdbListPage.vue` | `DataTable.test.ts`, DB 실측 | 완료 |
| `FR-016` | `BR-04` | 최근 수정본 강조·공통 현황 배지 | `SCR-07`, `UI-17` | `API-017`, `API-018` | `documents`, `distributions` | `api/documents`, `NoticeButtons.vue` | 통합 검증 | 완료 |
| `FR-017` | `BR-31` | TDB 목록 전량 비동기 엑셀 | `SCR-07` | `API-031`~`API-035` | `jobs`, `documents` | `api/jobs`, `worker/handlers/excel.py` | `xlsx.test.ts`, 워커 검증 | 완료 |
| `FR-018` | `BR-15` | TDB 조회 내 폐기 보관함 열람 | `SCR-07` | `API-016` | `documents`, `archive_batches` | `api/documents`, `TdbListPage.vue` | 권한 매트릭스 검증 | 완료 |
| `FR-019` | `BR-03` | 목록 빠른 미리보기·단건 다운로드 | `SCR-07` | `API-025`, `API-028` | `files`, `blobs`, `audit_log` | `api/files`, `core/files.ts` | 기동 감사 검증 | 완료 |
| `FR-020` | `BR-01` | 도면 상세 메타·이전/다음 이동 | `SCR-08` | `API-014`, `API-019`, `API-024` | `documents`, `folders` | `api/documents`, `TdbDetailPage.vue` | `tdbDetail.test.ts` | 완료 |
| `FR-021` | `BR-19` | 인라인 PDF·원본변환·이전 Rev 비교 | `SCR-08` | `API-025`~`API-027` | `files`, `blobs`, `preview_renditions` | `api/files`, `DrawingPreview.vue`, `PdfViewer.vue` | `tdbDetail.test.ts` | 완료 |
| `FR-022` | `BR-11` | Revision 이력 타임라인·비고 작성 | `SCR-08` | `API-020`, `API-021` | `files`, `revision_sets` | `api/documents`, `TdbDetailPage.vue` | `tdbDetail.test.ts` | 완료 |
| `FR-023` | `BR-08` | 도면별 반출 이력·비고 작성 | `SCR-08` | `API-022`, `API-023` | `distributions` | `api/documents`, `TdbDetailPage.vue` | `tdbDetail.test.ts` | 완료 |
| `FR-024` | `BR-31` | 상세 Revision·반출 이력 엑셀 | `SCR-08` | `API-031` | `jobs`, `files`, `distributions` | `api/jobs`, `worker/handlers/excel.py` | 통합 검증 | 완료 |
| `FR-025` | `BR-05` | 사용자별 격리 반출대기함 담기/제외 | `SCR-07`, `MOD-03` | `API-015`, `API-206`~`API-210` | `user_cart_items`, `documents` | `api/cart`, `CartModal.vue` | `cart.test.ts`, `cartUserIsolation.test.ts` | 완료 |
| `FR-026` | `BR-05` | 반출대기함 계층 폴더 CRUD·드래그이동 | `MOD-03` | `API-202`~`API-205`, `API-208` | `user_cart_folders`, `user_cart_items` | `api/cart`, `CartModal.vue` | `CartModalTree.test.ts`, `cart.test.ts` | 완료 |
| `FR-027` | `BR-05` | 반출대기함 목록 엑셀 내보내기 | `MOD-03` | `API-206` | `user_cart_items` | `CartModal.vue`, `lib/xlsx.ts` | `xlsx.test.ts` | 완료 |
| `FR-028` | `BR-06` | 반출 실행 (목적·업체·공사·중복경고) | `SCR-07`, `MOD-03` | `API-093` | `distributions`, `projects`, `vendors`, `jobs` | `api/distributions`, `TdbListPage.vue` | 통합 검증 | 완료 |
| `FR-029` | `BR-05` | 비동기 Zip 압축 반출 (`반출목록.xlsx`) | `MOD-03`, `SCR-12` | `API-211` | `jobs`, `blobs`, `files`, `documents` | `api/cart`, `worker/handlers/zipbuild.py` | 워커 검증 | 완료 |
| `FR-030` | `BR-05` | 반출자료 다운로드 화면 (SSE·취소) | `SCR-12` | `API-030`, `API-032`~`API-034` | `jobs` | `api/jobs`, `ExportDownloadsPage.vue` | 통합 검증 | 완료 |
| `FR-031` | `BR-31` | 반출 Zip 제로-카피 다운로드 | `SCR-12` | `API-035` | `jobs`, `blobs`, `audit_log` | `api/jobs`, `core/files.ts`, Nginx | 기동 감사 검증 | 완료 |
| `FR-032` | `BR-08` | 자료별·Zip별 반출 이력 검색 | `SCR-11` | `API-084`, `API-085`, `API-090` | `distributions`, `users`, `projects`, `vendors` | `api/distributions`, `TdbDistributionsPage.vue` | 권한·통합 검증 | 완료 |
| `FR-033` | `BR-08` | 반출 Zip 상세 현황 및 재다운로드 | `SCR-11`, `MOD-06` | `API-086`, `API-087` | `distributions`, `blobs`, `audit_log` | `api/distributions`, `ZipStatusModal.vue` | 통합 검증 | 완료 |
| `FR-034` | `BR-08` | 미입고 현황 및 반입 대상 목록 | `SCR-11` | `API-088`, `API-089` | `distributions`, `documents` | `api/distributions`, `TdbDistributionsPage.vue` | DB 실측(0.06ms) | 완료 |
| `FR-035` | `BR-08` | 선택 반납 및 수정없이 반납처리 | `SCR-11` | `API-091`, `API-092` | `distributions`, `audit_log` | `api/distributions`, `TdbDistributionsPage.vue` | 권한·통합 검증 | 완료 |
| `FR-036` | `BR-08` | 반출 이력 비고 작성 및 엑셀 내보내기 | `SCR-11` | `API-023`, `API-031` | `distributions`, `jobs` | `api/documents`, `worker/handlers/excel.py` | 통합 검증 | 완료 |
| `FR-037` | `BR-09` | Zip 일괄 반입 업로드 및 보안 검증 | `SCR-09` | `API-046` | `jobs`, `files`, `import_issues`, `blobs` | `api/imports/zip.ts`, `TdbImportPage.vue` | `zip.test.ts` | 완료 |
| `FR-038` | `BR-09` | 반입 자료 선택·개별 단건 반입 | `SCR-09` | `API-045`, `API-047`~`API-049` | `distributions`, `files`, `import_issues` | `api/imports`, `TdbImportPage.vue` | `importMatch.test.ts` | 완료 |
| `FR-039` | `BR-09` | 반입 화면 신규 도면 등록 | `SCR-09` | `API-050` | `documents`, `files`, `blobs` | `api/imports`, `TdbImportPage.vue` | 통합 검증 | 완료 |
| `FR-040` | `BR-10` | 반입 11종 자동 진단 엔진 | `SCR-09` | `API-045`, `API-046`, `API-049` | `import_issues`, `distributions`, `documents` | `contracts/importMatch.ts`, `api/imports/service.ts` | `importMatch.test.ts` | 완료 |
| `FR-041` | `BR-11` | 검수 대기 목록 및 PDF 비교 보기 | `SCR-09` | `API-051`, `API-025` | `files`, `documents` | `api/imports`, `TdbImportPage.vue` | 통합 검증 | 완료 |
| `FR-042` | `BR-11` | 검수 단건/일괄 승인 및 반려 | `SCR-09` | `API-052`, `API-053` | `files`, `documents`, `distributions`, `revision_sets` | `contracts/revision.ts`, `api/imports/service.ts` | `revision.test.ts` | 완료 |
| `FR-043` | `BR-10` | 확인 필요 목록·사유상세·미리보기 | `SCR-09` | `API-054`, `API-055` | `import_issues`, `blobs` | `api/imports`, `TdbImportPage.vue` | 기동 감사 검증 | 완료 |
| `FR-044` | `BR-10` | 확인 필요 4대 조치 (재첨부/재선택/재검수/반려) | `SCR-09` | `API-056`~`API-059` | `import_issues`, `files`, `documents` | `api/imports/service.ts` | `importMatch.test.ts` | 완료 |
| `FR-045` | `BR-12` | 중복반출 현황 및 사내 CAD 통합 병합 승인 | `SCR-09` | `API-060`, `API-061` | `distributions`, `files`, `documents` | `contracts/revision.ts`, `api/imports/service.ts` | `revision.test.ts` | 완료 |
| `FR-046` | `BR-10` | 검수·확인필요·반입대상·중복반출 엑셀 | `SCR-09` | `API-031` | `jobs`, `files`, `import_issues` | `api/jobs`, `worker/handlers/excel.py` | 통합 검증 | 완료 |
| `FR-047` | `BR-13` | TDB 폴더 생성·이름변경·이동 (`ltree`) | `SCR-10` | `API-062`~`API-064` | `folders`, `audit_log` | `api/editor`, `db/0007_folder_functions.sql` | DB 실측(0.89ms) | 완료 |
| `FR-048` | `BR-13` | TDB 자료명 수정·이동·단건/일괄 교체 | `SCR-10` | `API-065`~`API-068` | `documents`, `files`, `blobs` | `api/editor`, `TdbEditorPage.vue` | 통합 검증 | 완료 |
| `FR-049` | `BR-13` | TDB 신규 등록 및 기존 Rev 자동 매칭 | `SCR-10` | `API-069`, `API-070` | `documents`, `files`, `blobs` | `api/editor`, `TdbEditorPage.vue` | 통합 검증 | 완료 |
| `FR-050` | `BR-13` | TDB Zip 폴더 일괄 업로드 (2단계 티켓) | `SCR-10` | `API-071` | `folders`, `documents`, `files`, `blobs`, `jobs` | `api/editor/zipPlan.ts`, `upload.ts` | `zipPlan.test.ts` | 완료 |
| `FR-051` | `BR-14` | DWG·PDF 짝 폴더 탐색·병합·숨김 보기 | `SCR-10` | `API-082`, `API-083` | `folders`, `documents`, `files`, `archive_batches` | `api/editor`, `TdbEditorPage.vue` | 통합 검증 | 완료 |
| `FR-052` | `BR-15` | TDB 삭제 보관함 이동·복구·비고·Zip 다운 | `SCR-10` | `API-072`~`API-074`, `API-076`, `API-077` | `archive_batches`, `documents`, `jobs` | `api/editor`, `api/archive` | 통합 검증 | 완료 |
| `FR-053` | `BR-15` | TDB 삭제 보관함 ADMIN 2단계 완전 삭제 | `SCR-10` | `API-075` | `archive_batches`, `documents`, `files`, `blobs` | `api/archive/service.ts` | 권한·무결성 검증 | 완료 |
| `FR-054` | `BR-15` | TDB 폐기 보관함 이동·복구·비고 (완전삭제 차단) | `SCR-10` | `API-078`~`API-081` | `archive_batches`, `documents` | `api/editor`, `api/archive` | `PURGE_NOT_ALLOWED` 검증 | 완료 |
| `FR-055` | `BR-16` | MDB 폴더 트리·다조건·Tag 자동완성·통합표시 | `SCR-13` | `API-012`, `API-094`~`API-096` | `folders`, `mdb_files`, `mdb_file_tags` | `api/mdb/grouping.ts`, `MdbListPage.vue` | `grouping.test.ts` | 완료 |
| `FR-056` | `BR-16` | MDB 다운대기함 및 폴더 단위 비동기 Zip | `SCR-13` | `API-097`, `API-201` | `mdb_files`, `jobs`, `blobs` | `api/mdb`, `api/mdb_browse`, `worker/zipbuild.py` | 워커 검증 | 완료 |
| `FR-057` | `BR-16` | MDB 자료 상세·순차이동·미리보기·다운로드 | `SCR-14` | `API-029`, `API-098`, `API-196`~`API-200` | `mdb_files`, `mdb_file_tags`, `preview_renditions` | `api/mdb`, `api/mdb_browse`, `MdbDetailPage.vue` | 통합 검증 | 완료 |
| `FR-058` | `BR-16` | MDB 조회 내 폐기 보관함 열람 | `SCR-13` | `API-116` | `mdb_files`, `archive_batches` | `api/mdb`, `MdbListPage.vue` | 권한 검증 | 완료 |
| `FR-059` | `BR-31` | MDB 목록 전량 비동기 엑셀 내보내기 | `SCR-13` | `API-031` | `jobs`, `mdb_files` | `api/jobs`, `worker/handlers/excel.py` | 워커 검증 | 완료 |
| `FR-060` | `BR-17` | MDB 폴더·자료 편집·설비유형 일괄 변경 | `SCR-15`, `MOD-07` | `API-099`~`API-104`, `API-107` | `folders`, `mdb_files`, `mdb_file_tags` | `api/mdb`, `MdbEditorPage.vue` | 통합 검증 | 완료 |
| `FR-061` | `BR-17` | MDB 신규 등록 및 Zip 폴더 일괄 업로드 | `SCR-15` | `API-105`, `API-106` | `mdb_files`, `blobs`, `jobs` | `api/mdb`, `MdbEditorPage.vue` | 통합 검증 | 완료 |
| `FR-062` | `BR-17` | MDB 미분류 자료 조회 및 일괄 정리 | `SCR-15`, `MOD-09` | `API-108` | `mdb_files` | `api/mdb`, `UnclassifiedModal.vue` | 통합 검증 | 완료 |
| `FR-063` | `BR-17` | MDB 원본·사본 짝 폴더 탐색 및 병합 | `SCR-15`, `MOD-10` | `API-109`, `API-110` | `folders`, `mdb_files` | `api/mdb`, `PairMergeModal.vue` | `grouping.test.ts` | 완료 |
| `FR-064` | `BR-15` | MDB 삭제·폐기 보관함 관리 및 완전삭제 | `SCR-15` | `API-111`~`API-120` | `archive_batches`, `mdb_files`, `blobs` | `api/mdb`, `api/archive` | 통합 검증 | 완료 |
| `FR-065` | `BR-17` | 설비유형·자료유형·변경사유 3종 기준목록 CRUD | `SCR-15`, `MOD-08` | `API-130`~`API-147` | `equipment_types`, `mdb_doc_types`, `mdb_tag_change_reasons` | `api/mdb/typeLists.ts`, `TypeListModal.vue` | 통합 검증 | 완료 |
| `FR-066` | `BR-18` | MDB 설비 Tag No 일괄 변경 이력 | `SCR-15`, `MOD-11` | `API-121`~`API-129` | `mdb_tag_histories`, `mdb_tag_history_items`, `mdb_file_tags` | `api/mdb/tagHistory.ts`, `TagHistoryModal.vue` | 통합 검증 | 완료 |
| `FR-067` | `BR-19` | PDF.js 도면 열람 및 `dms-*.js` 17종 마크업 | `SCR-08`, `SCR-14` | `API-025`, `API-196` | `files`, `mdb_files`, `blobs` | `PdfViewer.vue`, `public/pdfjs/web/dms-*.js` | 브라우저 검증 | 완료 |
| `FR-068` | `BR-20` | 사용자 마크업 보관함 저장·복원·관리 | `MOD-04` | `API-036`~`API-044` | `user_favorites` | `api/favorites`, `FavoritesHost.vue` | 통합 검증 | 완료 |
| `FR-069` | `BR-20` | 도면 스탬프 통합 관리 및 뷰어 연동 | `SCR-23` | `API-181`~`API-185` | `stamps` | `api/stamps`, `StampsPage.vue`, `dms-stamp.js` | 통합 검증 | 완료 |
| `FR-070` | `BR-21` | DWG/DXF 원본 비동기 PDF 변환 미리보기 | `SCR-08`, `SCR-14` | `API-026`, `API-027`, `API-197`, `API-198` | `preview_renditions`, `jobs`, `blobs` | `api/files`, `worker/handlers/preview.py` | 워커 검증 | 완료 |
| `FR-071` | `BR-27` | 파일 열람·다운로드 감사 강제·제로카피 직송 | 전 열람/다운로드 | `API-025`, `027`~`029`, `035`, `055`, `087`, `179`, `196`, `198` | `blobs`, `audit_log` | `core/route.ts`, `core/files.ts`, Nginx | 기동 전수 검증 | 완료 |
| `FR-072` | `BR-28` | 시스템 감사 로그 검색 및 전량 엑셀 | `SCR-16` | `API-148`, `API-149`, `API-031` | `audit_log` (월 파티션), `jobs` | `api/admin`, `AuditPage.vue`, `worker/excel.py` | 권한·불변 트리거 검증 | 완료 |
| `FR-073` | `BR-22` | 사용자 계정·신원·조직·재직3단계·초기화 | `SCR-17` | `API-150`, `API-155`~`API-159` | `users`, `login_attempts`, `sessions` | `api/admin`, `UsersPage.vue` | `users.test.ts` | 완료 |
| `FR-074` | `BR-22` | 사용자 소속 협력업체 CRUD 및 인원집계 | `SCR-17` | `API-151`~`API-154` | `partner_companies`, `users` | `api/admin`, `UsersPage.vue` | `users.test.ts` | 완료 |
| `FR-075` | `BR-23` | 권한 그룹 CRUD·36리프 권한 트리 저장 | `SCR-17`, `SCR-18` | `API-160`~`API-167` | `groups`, `group_permissions` | `api/admin`, `PermissionsPage.vue`, `PermissionTree.vue` | `permissions.test.ts` | 완료 |
| `FR-076` | `BR-23` | 사용자 개인 추가 권한 관리 (합집합) | `SCR-18` | `API-170`~`API-172` | `user_permissions`, `group_permissions` | `api/admin`, `PermissionsPage.vue` | `permissions.test.ts` | 완료 |
| `FR-077` | `BR-23` | 그룹별 메뉴 C/R/U/D 버튼 권한 매트릭스 | `SCR-19` | `API-168`, `API-169` | `group_menu_permissions`, `menus` | `api/admin`, `GroupMenuPermissionsPage.vue` | `groupMenuPermissions.test.ts` | 완료 |
| `FR-078` | `BR-24` | DB 기반 동적 메뉴 관리 | `SCR-20` | `API-173`, `API-174` | `menus` | `api/admin`, `MenusPage.vue`, `web/router.ts` | `router.test.ts` | 완료 |
| `FR-079` | `BR-24` | 공사·업체 통합 카탈로그 관리 (숨김전용) | `SCR-22`, `UI-20` | `API-186`~`API-195` | `projects`, `vendors` | `api/catalog`, `CatalogPage.vue`, `ProjectManager.vue` | 통합 검증 | 완료 |
| `FR-080` | `BR-29` | 백업 현황 조회 및 전체/증분 비동기 백업 | `SCR-21` | `API-175`, `API-177` | `backup_runs`, `jobs`, `blobs` | `api/admin`, `BackupPage.vue`, `worker/backup.py` | 워커 검증 | 완료 |
| `FR-081` | `BR-29` | 백업 이력·다운로드·비고·파일삭제(이력보존) | `SCR-21` | `API-176`, `API-178`~`API-180` | `backup_runs`, `audit_log` | `api/admin`, `BackupPage.vue` | 권한·이력 검증 | 완료 |
| `FR-082` | `BR-31` | 비동기 작업 큐 소비·SSE·좀비회수·취소 | `SCR-12`, `UI-10` | `API-030`~`API-035` | `jobs` | `api/jobs`, `tdms_worker/__main__.py` | 워커 통합 검증 | 완료 |
| `FR-083` | `BR-32` | 헬스체크 및 503 점검 화면 전환 | 호스트 Nginx | `API-001` | - | `api/app.ts`, `deploy/nginx/` | 배포·헬스체크 검증 | 완료 |
| `FR-084` | `BR-30` | 4채널 LRU 캐시 및 PG NOTIFY 즉시 무효화 | 전 화면 공통 | 내부 | `groups`, `folders`, `menus`, 기준목록 | `api/core/cache.ts`, `core/db.ts` | 통합 검증 | 완료 |
| `FR-085` | `BR-27` | 선언형 라우트 기동 검증 및 Zod 직렬화 | 전 API 공통 | `API-001`~`API-211` | - | `api/core/route.ts`, `@tdms/contracts` | `contracts.test.ts` + 기동검증 | 완료 |

---

## 4. 비기능 요구사항 추적 매트릭스 (36건: NFR-001 ~ NFR-036)

| NFR ID | 품질 영역 | 요구사항명 | 연관 설계 산출물 | 구현 위치 / 설정 근거 | 검증 수단 / 결과 | 상태 |
|---|---|---|---|---|---|---|
| `NFR-001` | 성능 | TDB 목록·검색 p95 < 150ms | `SD-04-01` | `0008_browse_index_fix.sql`, `pg_trgm` | 52k건 DB 실측 0.07~9.44ms | 완료 |
| `NFR-002` | 성능 | 깊은 페이지 일정 응답 (Keyset) | `SD-04-01`, `SD-05-01` | `documents/queries.ts`, `contracts/common.ts` | 37k번째 2.45ms 실측 | 완료 |
| `NFR-003` | 성능 | 폴더 트리 < 30ms·편집 < 50ms | `SD-04-01` | `folders` `ltree` + `0007_folder_functions.sql` | 트리 0.35ms·변경 0.89ms | 완료 |
| `NFR-004` | 성능 | 리비전 승인 < 30ms·상세 체감 0ms | `SD-01-01`, `SD-02-02` | 불변 `blobs`, `DataTable` 120ms hover prefetch | 통합·UI 검증 | 완료 |
| `NFR-005` | 성능 | 대용량 파일 제로-카피 직송 | `SD-01-01` | `core/files.ts`, `web-nginx.conf` `/_blob/` | `X-Accel-Redirect` 확인 | 완료 |
| `NFR-006` | 성능 | 장시간 배치 비동기 + SSE | `SD-01-01`, `SD-02-01` | `jobs` 테이블, `tdms_worker`, `JobProgress.vue` | `202` + SSE 동작 검증 | 완료 |
| `NFR-007` | 성능 | 번들 < 150KB·메모리 < 250MB | `SD-01-02`, `SD-02-02` | Vite 스플리팅, 무외부 UI키트, `jit=off` | 빌드 산출물 검증 | 완료 |
| `NFR-008` | 확장성 | 2만건/20GB/10년·다중 워커 확장 | `SD-01-01`, `SD-04-01` | `SKIP LOCKED`, 월 파티션, `Pool max=16` | 52k건 적재 검증 | 완료 |
| `NFR-009` | 보안 | 비밀번호 강도·PBKDF2·난수발급 | `SD-06-01`, `SD-06-02` | `core/password.ts`, `auth/service.ts` | `password.test.ts` | 완료 |
| `NFR-010` | 보안 | 계정+IP 브루트포스 다중 차단 | `SD-06-01`, `SD-06-02` | `login_attempts`, `auth/service.ts` `ipFailures` | `login.test.ts` | 완료 |
| `NFR-011` | 보안 | DB 서버 세션 및 즉시 무효화 | `SD-06-01`, `SD-04-02` | `sessions`, `core/session.ts` | 통합 검증 | 완료 |
| `NFR-012` | 보안 | RFC 6238 TOTP MFA (AES-GCM) | `SD-06-01`, `SD-06-02` | `core/totp.ts`, `0025_totp_mfa.sql` | `totp.test.ts` (운영 `required`) | 완료 |
| `NFR-013` | 보안 | 선언형 RBAC 기동 전수 검증 | `SD-05-01`, `SD-06-01` | `core/route.ts` `assertRouteDeclarations` | 기동 시 211 API 전수 통과 | 완료 |
| `NFR-014` | 보안 | TLS·IP 신뢰·CSRF·보안 헤더 | `SD-01-02`, `SD-06-01` | `tdms.jsini.co.kr.conf`, `security-headers.conf`, `app.ts` | 설정·헤더 검증 | 완료 |
| `NFR-015` | 보안 | 업로드·Zip·변환기 입력 보안 | `SD-06-01`, `SD-06-02` | `imports/zip.ts`, `editor/zipPlan.ts`, `preview.py` | `zip.test.ts`, `zipPlan.test.ts` | 완료 |
| `NFR-016` | 보안 | SQL·XSS·엑셀 수식 인젝션 방어 | `SD-06-01`, `SD-06-02` | `$1..$N`, Vue 템플릿, `excel.py` `neutralize()` | 코드 검수·테스트 | 완료 |
| `NFR-017` | 보안 | 감사 로그 전수 기록 및 불변성 | `SD-04-01`, `SD-06-01` | `0006_ops_jobs_audit.sql` `trg_audit_no_update` | 트리거·기동 검증 | 완료 |
| `NFR-018` | 보안 | 시크릿 격리·로그 마스킹·개발차단 | `SD-06-01`, `SD-06-02` | `core/config.ts`, `pino` redact, `backup.py` | `SEC-CHK-01~03` 점검 | 완료 |
| `NFR-019` | 보안 | 의존성 무결성·CVE 점검 체계 | `SD-01-02`, `SD-06-02` | `pnpm-lock.yaml`, `Dockerfile.worker` SHA-256 | 빌드·정기 점검 기준 | 완료 |
| `NFR-020` | 신뢰성 | Blob SHA-256 불변·`refcount` 보호 | `SD-01-01`, `SD-04-01` | `core/blob.ts`, `blobs` 테이블 | 통합 검증 | 완료 |
| `NFR-021` | 신뢰성 | 무삭제 보존 및 트랜잭션 원자성 | `SD-02-01`, `SD-04-01` | `archive_batches`, `PURGE_NOT_ALLOWED` | 통합 검증 | 완료 |
| `NFR-022` | 신뢰성 | 리비전 상태 머신 결정론적 정합 | `SD-02-01` | `contracts/revision.ts` | `revision.test.ts` | 완료 |
| `NFR-023` | 신뢰성 | 비동기 작업 좀비 자동 회수 | `SD-02-01` | `tdms_worker/__main__.py` `revive_zombies()` | 워커 복구 검증 | 완료 |
| `NFR-024` | 신뢰성 | DB 마이그레이션 체크섬 검증 | `SD-04-01`, `SD-06-02` | `db/migrate.mjs`, `schema_migrations` | 배포 시 자동 검증 | 완료 |
| `NFR-025` | 가용성 | Docker 3-컨테이너·Healthcheck | `SD-01-01`, `SD-01-02` | `deploy/docker-compose.yml` | 컨테이너 기동 검증 | 완료 |
| `NFR-026` | 가용성 | Git SHA 롤백·503 점검 화면 | `SD-01-01`, `SD-01-02` | `.github/workflows/deploy.yml`, `/var/www/tdms-down` | 배포 리허설 | 완료 |
| `NFR-027` | 가용성 | 전체/증분 백업 및 복구 기준 | `SD-02-01`, `SD-04-02` | `worker/handlers/backup.py`, `backup_runs` | 백업 실행·다운로드 검증 | 완료 |
| `NFR-028` | 운영성 | 구조화 로깅·요청추적·느린쿼리 | `SD-01-02`, `SD-06-01` | `pino`, `X-Request-Id`, `postgresql.tuning.conf` | 로그·쿼리 점검 | 완료 |
| `NFR-029` | 사용성 | Chrome/Edge 표준 브라우저 호환 | `SD-02-02`, `SD-03-01` | Vue 3.5, PDF.js 6.3 | 브라우저 검증 | 완료 |
| `NFR-030` | 사용성 | 폐쇄망 오프라인 자산 자급 | `SD-01-02`, `SD-03-02` | 시스템 글꼴, 인라인 SVG 12종, `NanumGothic.ttf` | 오프라인 로드 검증 | 완료 |
| `NFR-031` | 사용성 | 디자인 토큰·다크모드·접근성 | `SD-03-02` | `tokens.css`, `Modal.vue`, `ThemeToggle.vue` | `theme.test.ts` | 완료 |
| `NFR-032` | 사용성 | 청크 자동 복구·인라인 재인증 | `SD-02-02`, `SD-03-02` | `chunkReload.ts`, `ReauthenticationModal.vue` | `chunkReload.test.ts`, `api.test.ts` | 완료 |
| `NFR-033` | 유지보수성 | `@tdms/contracts` Zod 단일 계약 | `SD-01-01`, `SD-02-03` | `packages/contracts/src/*` | `contracts.test.ts` | 완료 |
| `NFR-034` | 유지보수성 | 엄격한 TS·3단 모듈 캡슐화 | `SD-02-01`, `SD-02-03` | `tsconfig.base.json`, `routes/service/queries` | `tsc --noEmit` | 완료 |
| `NFR-035` | 유지보수성 | Vitest 29개 자동화 회귀 테스트 | `SD-02-03` | Contracts(5)·API(5)·Web(19) 테스트 파일 | `pnpm -r test` | 완료 |
| `NFR-036` | 유지보수성 | CI 품질·보안 자동 게이트 | `SD-01-02`, `SD-06-02` | `.github/workflows/` | CI 실행 기준 | 완료 |
