# 핵심 모듈: CLI (`@snackcup/meerkit`)

> 프로젝트를 만들고, 한 번에 세팅하고, 서버를 켜고 끄고, 새 기능 뼈대를 만드는 명령줄 도구입니다. 코드는 `packages/`에 있습니다.

## 1. 한 줄 요약

**"`npx create-meerkit` + `npx @snackcup/meerkit setup` 두 줄이면 개발 환경이 완성된다."**

## 2. 패키지 구성

| 패키지 | 위치 | 역할 |
|---|---|---|
| `@snackcup/meerkit` | `packages/meerkit` | 본체. 명령 `meerkit`. `template/`에 프로젝트 템플릿을 함께 넣어 배포 |
| `create-meerkit` | `packages/create-meerkit` | `npx create-meerkit`의 입구. 본체의 `init`을 실행 |

`npx create-xxx`는 이름이 정확히 `create-xxx`인 패키지를 찾기 때문에 두 개가 필요합니다. 요구 환경은 Node.js 20 이상, 외부 의존성 없이 Node 내장 기능으로 만들어졌습니다.

## 3. 명령 전체

| 그룹 | 명령 | 하는 일 |
|---|---|---|
| 시작하기 | `init <폴더>` | 템플릿(frontend, backend, docker-compose.yml)을 펼침. `create-meerkit`과 같음 |
| | `setup` | 환경 점검 → 설치 → `.env`·비밀키 → DB → 마이그레이션 → 관리자 계정 → 서버 시작. 다시 실행해도 안전 |
| 서버 | `start` | 세팅이 끝난 프로젝트의 서버만 켬 (DB 확인 → 백엔드 8000 → 프론트 3000). Ctrl+C로 자식 프로세스까지 정리 |
| | `stop [--db]` | 이 프로젝트의 서버를 끔. 다른 프로그램이 쓰는 포트는 건드리지 않고 알려 줌 (macOS/Linux) |
| 점검 | `status` | 세팅 여부, DB, 마이그레이션 최신 여부, 3000·8000 포트 소유자와 응답. **안 될 때 가장 먼저** |
| | `check` | Node.js 20+, npm, uv, Docker/Compose/Docker Desktop 실행 여부 점검 |
| | `env check [--prod]` | `backend/.env` 점검. 값은 출력하지 않음. `--prod`는 운영 기준(문제 있으면 종료 코드 1) |
| | `logs [-n 줄수] [--path]` | `meerkit-setup.log` 마지막 부분 / 경로 |
| 데이터베이스 | `db migrate` | `alembic upgrade head` |
| | `db seed` | 로컬용 관리자 계정 만들기 |
| | `db reset` | 로컬 DB를 지우고 처음부터. **프로젝트 폴더 이름을 입력해야** 하고 `localhost:5432`가 아닌 DB에서는 실행하지 않음 (`--yes`로 확인 생략) |
| 개발 | `add feature <이름>` | 백엔드 `features/<이름>`, 테스트, 프론트 `(service)/<이름>` 뼈대를 만들고 `api.py`에 등록 (`--dry-run`) |
| | `test [--backend\|--frontend] [--fast]` | 백엔드 ruff·pytest, 프론트 lint·build를 차례로 |
| | `update [--apply] [--force]` | 새 킷 버전의 변경을 가져옴 (아래 5절) |
| | `open [web\|api]` | 브라우저로 열기 (web: 3000, api: 8000/docs) |

명령은 `npx @snackcup/meerkit <명령> --help`로 자세히 볼 수 있습니다. 도움말은 `packages/meerkit/src/help.js`의 `COMMANDS`에서 만들어지므로, **명령을 추가하면 거기에도 적어야** 합니다 (테스트가 일치를 검사).

## 4. `setup`이 하는 일

1. **점검**: Node.js 20+, npm, uv, Docker/Compose/Docker Desktop 실행 여부, 디스크 여유 공간(최소 2GB), 포트. 하나라도 문제면 원인과 설치 링크를 보여 주고 멈춤
2. `npm install`(frontend) → `uv sync`(backend)
3. `backend/.env` 생성과 JWT 비밀키 발급(이미 있는 값은 덮어쓰지 않음), `frontend/.env.local` 생성
4. `docker compose up -d --wait db` (healthcheck가 준비될 때까지 기다림)
5. `alembic upgrade head`, 로컬용 관리자 계정 생성
6. 백엔드와 프론트엔드 시작

설계 원칙: 단계별 로그를 남기고, **실패 시 원인·해결·재실행 명령·로그 위치를 출력**하며, **재실행해도 안전**하고, 비밀번호·키를 로그에 출력하지 않습니다.

## 5. `update`: 새 킷 버전 가져오기

킷은 **파일을 복사해 주는 템플릿**이라서 새 버전이 나와도 이미 만든 프로젝트는 그대로입니다. `update`는 세 가지를 비교합니다: 처음 받은 파일(`.meerkit/manifest.json`), 지금 내 파일, 새 버전.

| 상황 | 결과 |
|---|---|
| 내가 안 고친 파일 | 새 버전으로 갱신 |
| 내가 고쳤고 킷도 바뀐 파일 | 덮어쓰지 않고 `파일명.meerkit-new`로 옆에 둠 → **직접 합치기** |
| 내가 고쳤고 킷은 그대로 / 내가 지운 파일 | 그대로 둠 |
| 새로 생긴 파일 | 추가 |
| `package-lock.json`, `uv.lock` | 비교하지 않음 (`package.json`·`pyproject.toml`이 바뀌면 `setup`으로 다시 설치) |

- 기본은 **미리보기**이고 `--apply`를 줘야 실제로 씁니다. 항상 최신 템플릿으로 하려면 `npx @snackcup/meerkit@latest update`로 실행하세요.
- 커밋하지 않은 변경이 있으면 막습니다(`--force`로 무시).

## 6. `add feature`: 뼈대 만들기

```bash
npx @snackcup/meerkit add feature meetings --dry-run   # 만들 파일만 확인
npx @snackcup/meerkit add feature meetings
```

- 이름 규칙: 소문자로 시작하는 영문·숫자·`_`, 2~31자. 킷 모듈 이름(`core`, `users`, `auth`, …)과 `features`, `test` 등 **예약어는 사용 불가**.
- 만들어지는 것: `backend/app/features/<이름>/`(`__init__`, `schemas`, `repository`, `service`, `router` …), 테스트, 프론트 `(service)/<이름>` 화면 골격, `api.py` 등록.

## 7. 템플릿이 만들어지는 방식

`packages/meerkit/template/`은 `scripts/sync-template.mjs`가 **git이 추적하는 파일**로 만듭니다(직접 고치지 않음). 배포 직전(`npm pack`/`publish`)에 자동으로 다시 만들어집니다.

- 빼는 것: 팀 문서(`docs/`), `CLAUDE.md`, `.claude/`, `.env`, `node_modules`, 예시 기능의 테스트, `frontend/e2e`, 설명서 코드(`src/meerkit/docs`) 등
- 설명서는 별도 사이트(meerkit.dev)로 배포하고, 앱에는 웰컴 페이지만 남습니다. 웰컴 페이지의 Docs 버튼은 `NEXT_PUBLIC_DOCS_URL`(기본 https://meerkit.dev/)로 연결됩니다.
- 템플릿에 서비스 코드 흔적이나 비밀 파일이 있으면 스크립트가 실패합니다.

## 8. 플랫폼 주의점

| 항목 | 내용 |
|---|---|
| 줄바꿈 | 저장소 루트 `.gitattributes`의 `* text=auto eol=lf`로 **LF 고정**. CRLF 때문에 CI가 실패한 적이 있음 |
| `update` 해시 | 텍스트 파일의 CRLF를 LF로 바꿔 계산 (OS에 따라 다르게 보이는 충돌 방지) |
| Windows | `stop`, 포트 소유자 표시는 `lsof`/`ps`에 기대므로 Windows에서 검증하지 못함. CI의 Windows 러너에는 Docker가 없어 `setup/start/db`는 돌리지 않음(단위 테스트와 `init` 스모크까지) |
| Docker | 타임아웃(무응답)과 미실행을 구분해 안내. 디스크가 가득 차면 켜져 있는 Docker Desktop도 멈춤 |

## 9. 코드 구조 (`packages/meerkit/src`)

| 파일 | 역할 |
|---|---|
| `cli.js`, `help.js`, `ui.js` | 명령 분배, 도움말, 색·출력 |
| `init.js`, `setup.js`, `start.js`, `stop.js`, `status.js`, `open.js` | 시작·서버·상태 |
| `checks.js`, `envcheck.js`, `env.js`, `logs.js` | 점검, `.env` 처리 |
| `db.js`, `dbport.js`, `migrations.js` | DB 명령, 포트 확인, 마이그레이션 상태 |
| `add.js`, `update.js`, `manifest.js` | 기능 뼈대, 업데이트 |
| `paths.js`, `ports.js`, `proc.js`, `run.js`, `explain.js`, `verify.js` | 공용 도우미 |
| `test/cli.test.js` | `node --test` 단위 테스트 (설명서 `cli.tsx`와 `help.js`의 일치도 검사) |

## 관련 문서

[빠른 시작](빠른-시작) · [릴리스 (npm 배포)](협업-릴리스) · [공식 설명서 CLI Overview](https://meerkit.dev/docs/cli-overview)
