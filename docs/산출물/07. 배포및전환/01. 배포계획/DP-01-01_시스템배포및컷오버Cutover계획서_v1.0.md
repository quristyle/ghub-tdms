# 시스템 배포 및 컷오버(Cut-over) 계획서

| 항목 | 내용 |
|---|---|
| **산출물 ID** | `DP-01-01` |
| **프로젝트명** | SK가스 G.Hub 사업장 기술자료 관리 시스템(TDMS) 재구축 |
| **전환 목표 일정** | 리허설 `2026-12-11` → 섀도 비교 `12/21~01/03` → UAT 승인 `2027-01-08` → 본 전환 `2027-01-11~13` |
| **문서 버전 / 작성일** | `v1.0` / 2026-12-02 |
| **참고 기준** | `docs/07-운영배포.md`, `docs/08-이행계획.md`, `deploy/docker-compose.yml`, `.github/workflows/deploy.yml` |
| **분류** | `07. 배포및전환 > 01. 배포계획` |

---

## 1. 배포 대상 및 아키텍처 범위

| 구성 요소 | 배포 형태 / 이미지 | 호스트 / 포트 | 마운트 / 영속 저장소 |
|---|---|---|---|
| **호스트 리버스 프록시** | Nginx TLS (`tdms.jsini.co.kr.conf`) | `443 (HTTPS)` → `127.0.0.1:5570` | `/etc/nginx/tdms-allow.conf`, SSL 인증서 |
| **웹 컨테이너 (`web`)** | `ghcr.io/quristyle/ghub-tdms-web:<SHA>` | `127.0.0.1:5570 → 8080` | `/srv/tdms/blobs:ro` (`X-Accel-Redirect` 직송) |
| **API 컨테이너 (`api`)** | `ghcr.io/quristyle/ghub-tdms-api:<SHA>` | 내부망 `:8080` (외부 미노출) | `/srv/tdms/{blobs,tmp,backup}`, `/srv/tdms/.env` |
| **변환 워커 (`worker`)** | `ghcr.io/quristyle/ghub-tdms-worker:<SHA>` | 포트 미노출 (`SKIP LOCKED` 큐) | `/srv/tdms/{blobs,tmp,backup}`, LibreDWG/LibreOffice 내장 |
| **데이터베이스 (`PG16`)** | PostgreSQL 16 (`ghub_tdms`) | `127.0.0.1:31015` (컨테이너 `host.docker.internal`) | NVMe 로컬 + pgBackRest/restic 이중 백업 |

---

## 2. 컷오버(Cut-over) 단계별 시나리오 (업무 외 시간 수행)

전환은 현업 도면 조회·반출 업무에 지장이 없도록 **업무 외 시간(금요일 18:00 이후 또는 주말)**에 수행하며, 목표 서비스 중단 시간(Downtime)은 **2시간 이내**로 통제한다.

```text
[T-2일] Go/No-Go 회의: UAT 승인(TS-05-02), 보안 체크(quick-login 차단, TOTP required) 확정
   ▼
[T-0 18:00] 구 시스템(As-Is) 쓰기 동결(Read-Only 안내) 및 최종 증분 백업(pg_dump + 파일 rsync)
   ▼
[T+0:30] To-Be 최종 증분 ETL 적재 + 건수·SHA-256·폴더경로 전수 자동 검증(DP-03-02)
   ▼
[T+1:15] GitHub Actions 배포(또는 TAG 기반 docker compose up) + DB 마이그레이션 확인
   ▼
[T+1:30] 스모크 검증 12항목 (헬스체크, TOTP 로그인, 조회, PDF 열람, DWG 변환, 반출 Zip)
   ▼
[T+1:45] Nginx 라우팅 전환(신규 TDMS 오픈) — 구 시스템은 1주일간 읽기전용 비상 대기 유지
   ▼
[T+2:00 ~ D+5] 초기 안정화 집중 모니터링(일일 점검표 DP-04-02 수행)
```

---

## 3. Go / No-Go 판정 및 롤백 기준

### 3.1 Go(전환 진행) 필수 조건
- UAT 최종 승인서(`TS-05-02`) 서명 완료 및 Critical/High 미결 결함 **0건**.
- 최종 증분 이관 데이터 건수 및 **SHA-256 해시 100.0% 일치**.
- 운영 `.env`에서 `NODE_ENV=production`, `AUTH_TOTP=required`, `TRUST_PROXY=2`, `USE_X_ACCEL=true`, 개발용 `quick-login` 비활성화 확인.

### 3.2 No-Go / 즉시 롤백 발동 기준
- 이관 검증에서 1건이라도 SHA-256 불일치 또는 누락 발생 시 전환 보류.
- 오픈 후 90초 내 `/api/health` 200 미응답 → GitHub Actions 자동 롤백(직전 `TAG` 복원).
- 오픈 당일 치명 장애(로그인 불가, DB 오류, 파일 다운로드 실패)가 30분 내 복구 불가 시 호스트 Nginx를 구 시스템(As-Is)으로 5분 내 원복.
