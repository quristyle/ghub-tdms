# DB DDL 및 마이그레이션 스크립트 목록표

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `DV-04-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전 / 작성일** | `v1.0` / 2026-12-02 |
| **구성 현황** | 마이그레이션 **31건** (`0001`~`0032`, `0022` 결번) · 시드/도구 **16건** |
| **분류** | `05. 개발 > 04. 데이터베이스스크립트` |

---

## 1. 전진 전용 마이그레이션 스크립트 전수 목록 (`db/migrations/`)

| 순번 | 파일명 | 라인 | 주요 변경 목적 | 대상 DB 객체 | 상태 |
|---:|---|---:|---|---|---|
| 01 | `0001_extensions.sql` | 17 | 0001. 확장과 스키마 기본 설정 | `ltree;, pg_trgm;, pgcrypto;, schema_migrations` | 적용완료 |
| 02 | `0002_core_auth.sql` | 65 | 0002. 조직·인증 | `groups, users, ix_users_group, group_permissions, ix_group_permissions_group, sessions, ix_sessions_user, ix_sessions_expires` | 적용완료 |
| 03 | `0003_folders_classification.sql` | 74 | 0003. 폴더 트리와 분류 목록 | `folders, ix_folders_path, ix_folders_parent, ix_folders_class, projects, ix_projects_name_ci, vendors, ix_vendors_name_ci` | 적용완료 |
| 04 | `0004_blobs_tdb.sql` | 189 | 0004. 저장소(blob)와 TDB(도면) | `blobs, ix_blobs_orphan, archive_batches, ix_archive_batches_kind, documents, ix_documents_browse, ix_documents_browse_iso, ix_documents_search` | 적용완료 |
| 05 | `0005_mdb.sql` | 83 | 0005. MDB (설비 데이터북) | `mdb_files, ix_mdb_files_browse, ix_mdb_files_search, ix_mdb_files_equip, ix_mdb_files_type, ix_mdb_files_project, ix_mdb_files_blob, mdb_file_tags` | 적용완료 |
| 06 | `0006_ops_jobs_audit.sql` | 111 | 0006. 운영 — 작업 큐, 감사 로그, 백업 이력 | `jobs, ix_jobs_pick, ix_jobs_zombie, ix_jobs_user, notify_job_enqueued, audit_log, ix_audit_occurred, ix_audit_user` | 적용완료 |
| 07 | `0007_folder_functions.sql` | 150 | 0007. 폴더 보조 함수와 자료 수 집계 트리거 | `folder_create, folder_reparent, bump_folder_count, trg_document_count, trg_mdb_file_count, trg_audit_immutable` | 적용완료 |
| 08 | `0008_browse_index_fix.sql` | 24 | 0008. 목록 1페이지 전용 인덱스 | `ix_documents_recent, ix_documents_recent_iso, ix_mdb_files_recent` | 적용완료 |
| 09 | `0009_session_password_defer.sql` | 10 | 0009. 비밀번호 변경 '미루기' 를 세션에 보관 | `sessions` | 적용완료 |
| 10 | `0010_import_review.sql` | 31 | 0010. 반입·검수에 필요한 상태 보강 | `ix_files_review_pending, ix_dist_returned_file, files, import_issues` | 적용완료 |
| 11 | `0011_file_vendor_name.sql` | 10 | 0011. 반입 당시 업체 이름을 파일에 보존 | `files` | 적용완료 |
| 12 | `0012_archive_boxes.sql` | 39 | 0012. 보관함 2종 — 삭제 보관함과 폐기 보관함 | `ix_folders_archived, ix_archive_batches_list, archive_batches, folders` | 적용완료 |
| 13 | `0013_distribution_snapshot.sql` | 26 | 0013. 반출 기록이 자료보다 오래 살아남게 한다 | `ix_dist_orphan, distributions` | 적용완료 |
| 14 | `0014_user_profile.sql` | 73 | 0014. 사용자 프로필 확장 + 협력업체 | `partner_companies, ix_partner_companies_name_ci, ix_partner_companies_external, ix_users_employee_number, ix_users_external, ix_users_department, ix_users_partner, ix_users_active_list` | 적용완료 |
| 15 | `0015_menus.sql` | 46 | 0015. 상단 메뉴를 DB 로 옮긴다 (메뉴관리 화면) | `menus, ix_menus_sort` | 적용완료 |
| 16 | `0016_user_permissions.sql` | 29 | 0016. 사용자 개인 권한 + 접속권한 관리 화면 | `user_permissions` | 적용완료 |
| 17 | `0017_stamps.sql` | 42 | 0017. 도면 마크업 스탬프(도장/표) 관리 | `stamps, ix_stamps_sort` | 적용완료 |
| 18 | `0018_menu_dynamic_routing.sql` | 40 | 0018. 메뉴 경로 변경 및 동적 라우팅 지원 | `ix_menus_code, ix_menus_path, menus` | 적용완료 |
| 19 | `0019_menu_category.sql` | 18 | 0019. 메뉴 카테고리 및 분류(폴더) 지원 | `menus` | 적용완료 |
| 20 | `0020_preview_renditions.sql` | 20 | 0020. 원본(DWG·DXF) 미리보기 결과 | `preview_renditions` | 적용완료 |
| 21 | `0021_files_current_set.sql` | 11 | 0021. 현재본은 '파일 1개'가 아니라 '세트'다 | `ix_files_current` | 적용완료 |
| 22 | `0023_import_issue_files.sql` | 55 | 0023. 확인 필요 한 건이 여러 파일·여러 사유를 갖게 한다 | `import_issues` | 적용완료 |
| 23 | `0024_catalog_menus.sql` | 18 | 0024. 공사 관리 · 업체 관리를 상단 메뉴에 올린다 | `(데이터/정책 갱신)` | 적용완료 |
| 24 | `0025_totp_mfa.sql` | 34 | 0025. TOTP 2차 인증 (Microsoft Authenticator 등 RFC 6238 인증 앱) | `login_challenges, ix_login_challenges_user, ix_login_challenges_expires, users` | 적용완료 |
| 25 | `0026_mypage_menu.sql` | 10 | 0026. 마이페이지를 상단 메뉴에 등록한다 | `(데이터/정책 갱신)` | 적용완료 |
| 26 | `0027_user_layout_preference.sql` | 15 | 0027. 사용자 화면 레이아웃 및 사이드바 고정 설정 | `users` | 적용완료 |
| 27 | `0028_group_menu_permissions.sql` | 53 | 0028. 사용자 그룹별 메뉴 권한 (열람 및 C/R/U/D 권한 관리) | `group_menu_permissions, ix_group_menu_permissions_group, ix_group_menu_permissions_menu` | 적용완료 |
| 28 | `0029_user_cart_folders.sql` | 40 | 0029. 반출대기함 사용자별 폴더 관리 및 자료 보관 | `user_cart_folders, ix_user_cart_folders_user, ix_user_cart_folders_parent, ix_user_cart_folders_root_name, ix_user_cart_folders_sub_name, user_cart_items, ix_user_cart_items_user_folder, ix_user_cart_items_doc` | 적용완료 |
| 29 | `0030_auto_group_menu_permissions.sql` | 51 | 0030. 그룹 및 메뉴 추가 시 group_menu_permissions 자동 동기화 트리거 | `trg_fn_init_group_menu_permissions, trg_fn_sync_new_menu_permissions` | 적용완료 |
| 30 | `0031_sync_permission_matrix.sql` | 10 | 0031. 접속권한 관리 데이터 동기화 (관리자 전체 리프 보유 및 마이페이지 수정 권한) | `(데이터/정책 갱신)` | 적용완료 |
| 31 | `0032_export_downloads_menu.sql` | 37 | 0032. 반출자료 다운로드 메뉴 추가 및 모든 그룹 권한 부여 | `(데이터/정책 갱신)` | 적용완료 |

---

## 2. 시드 및 DB 운영·검증 도구 목록 (`db/seed/`, `db/tools/`)

| 구분 | 경로 | 라인 | 설명 |
|---|---|---:|---|
| `seed` | `db/seed/0001_base.sql` | 80 | 기본 시드: 관리자 계정, 권한 그룹, 분류 목록, 샘플 폴더·도면. |
| `seed` | `db/seed/0002_sample_tdb.sql` | 75 | 샘플 폴더·도면. 성능 검증용으로 충분한 양을 만든다. |
| `seed` | `db/seed/hash.mjs` | 41 | DB 유틸리티 |
| `tools` | `db/tools/admin-flow-check.mjs` | 295 | 운영 화면 흐름 검증 (실제 API 호출). |
| `tools` | `db/tools/create-users.mjs` | 87 | 아이디 목록으로 계정을 만든다 (운영자 지시로 쓰는 수동 등록 도구). |
| `tools` | `db/tools/distribution-flow-check.mjs` | 204 | 반출이력 흐름 검증 (실제 API 호출). |
| `tools` | `db/tools/editor-flow-check.mjs` | 178 | TDB 관리 흐름 검증 (실제 API 호출). |
| `tools` | `db/tools/import-flow-check.mjs` | 264 | 반입·검수 전체 흐름 검증 (실제 API 호출). |
| `tools` | `db/tools/import-users.mjs` | 181 | G.Hub 포털 사용자 → TDMS users 반영. |
| `tools` | `db/tools/mdb-flow-check.mjs` | 204 | MDB 흐름 검증 (실제 API 호출). |
| `tools` | `db/tools/queue-smoke.mjs` | 136 | 작업 큐 스모크 테스트. |
| `tools` | `db/tools/reset-totp.mjs` | 58 | 인증 앱(OTP) 등록을 지운다 — 화면에서 풀 수 없을 때 쓰는 비상용. |
| `tools` | `db/tools/seed-files.mjs` | 115 | 샘플 파일 적재 — 상세 화면·PDF 뷰어·다운로드 경로를 실제로 돌려 보기 위한 것. |
| `tools` | `db/tools/seed-mdb.mjs` | 64 | DB 유틸리티 |
| `tools` | `db/tools/set-all-passwords.mjs` | 73 | 모든 계정의 비밀번호를 한 값으로 바꾼다 (운영자 지시로 쓰는 일괄 초기화 도구). |
| `tools` | `db/tools/set-role.mjs` | 54 | 아이디 목록의 권한(role)을 바꾼다 (운영자 지시로 쓰는 수동 도구). |
