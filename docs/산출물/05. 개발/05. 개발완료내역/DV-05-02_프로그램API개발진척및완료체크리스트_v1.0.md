# 프로그램·API 개발 진척 및 완료 체크리스트

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `DV-05-02` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **문서 버전 / 작성일** | `v1.0` / 2026-12-02 |
| **분류** | `05. 개발 > 05. 개발완료내역` |

---

## 1. 모듈·화면별 개발 완료 체크리스트

| 번호 | 도메인 / 모듈 | 백엔드 모듈 | 프론트 화면 / UI | API 수 | 타입검사 | 단위테스트 | E2E 흐름검증 | 완료율 | 상태 |
|---:|---|---|---|---:|:---:|:---:|:---:|---:|:---:|
| 01 | 인증·TOTP·세션 | `api/auth`, `core/password`, `core/totp` | `LoginPage`, `PasswordChangePage`, `ReauthenticationModal` | 11 | PASS | 13건 PASS | `admin-flow` | 100% | 완료 |
| 02 | 폴더 트리(`ltree`) | `api/folders`, `0003/0007` | `FolderTreePanel`, `LazyTree`, `TreeNode` | 8 | PASS | 포함 | `editor-flow` | 100% | 완료 |
| 03 | TDB 조회·상세 | `api/documents`, `api/files` | `TdbListPage`, `TdbDetailPage`, `DrawingPreview` | 18 | PASS | 18건 PASS | `import/dist` | 100% | 완료 |
| 04 | PDF 뷰어·마크업·스탬프 | `api/favorites`, `api/stamps` | `PdfViewer`, `FavoritesHost`, `StampsPage`, `dms-*.js`(17) | 12 | PASS | 4건 PASS | 화면 확인 | 100% | 완료 |
| 05 | 반출대기함·다운로드 | `api/cart` | `CartModal`, `ExportDownloadsPage` | 14 | PASS | 21건 PASS | `dist-flow` | 100% | 완료 |
| 06 | TDB 반출이력 | `api/distributions` | `TdbDistributionsPage`, `ZipStatusModal` | 18 | PASS | 포함 | `dist-flow` 26건 | 100% | 완료 |
| 07 | TDB 반입·검수 | `api/imports`, `contracts/revision` | `TdbImportPage` | 19 | PASS | 71건 PASS | `import-flow` 27건 | 100% | 완료 |
| 08 | TDB 관리·보관함 | `api/editor`, `api/archive` | `TdbEditorPage` | 31 | PASS | 11건 PASS | `editor-flow` 24건 | 100% | 완료 |
| 09 | MDB 조회·관리·Tag 이력 | `api/mdb`, `api/archive` | `MdbListPage`, `MdbDetailPage`, `MdbEditorPage` | 36 | PASS | 9건 PASS | `mdb-flow` 34건 | 100% | 완료 |
| 10 | 공사·업체 카탈로그 | `api/catalog` | `CatalogPage`, `ProjectManager` | 12 | PASS | 포함 | `admin-flow` | 100% | 완료 |
| 11 | 사용자·그룹·메뉴 권한 | `api/admin` | `UsersPage`, `PermissionsPage`, `GroupMenuPermissionsPage`, `MenusPage` | 20 | PASS | 37건 PASS | `admin-flow` 27건 | 100% | 완료 |
| 12 | 감사 로그·백업 | `api/admin` | `AuditPage`, `BackupPage` | 8 | PASS | 7건 PASS | `admin-flow` | 100% | 완료 |
| 13 | 비동기 큐·SSE·헬스 | `api/jobs`, `worker/handlers/*` | `JobProgress` | 4 | PASS | 큐 스모크 6건 | `queue-smoke` 6건 | 100% | 완료 |
| 14 | 공통 UI·마이페이지·도움말 | - | `AppShell`, `DataTable`, `MyPage`, `HelpPage`, `NavSidebar`, `ToastHost` | - | PASS | 63건 PASS | 전 화면 확인 | 100% | 완료 |
| **합계** | **14개 영역** | **15 API + Worker** | **23화면 + 24 UI** | **211** | **100%** | **254건 PASS** | **144건 PASS** | **100%** | **완료** |
