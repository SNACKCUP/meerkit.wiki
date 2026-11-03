# 협업: PR · 리뷰 · CI

## 1. PR 규칙

- **PR은 작게** 만듭니다. 하루 1~2개, 변경 파일 10개 안팎이 적당합니다.
- PR 설명에 **무엇을 바꿨는지**, **어떻게 확인했는지**를 적습니다.
- **CI(`backend-ci`, `frontend-ci`)가 초록불**이어야 합칩니다.
- 리뷰 순서: **주니어끼리 먼저 리뷰 → 시니어 최종 승인.**

### PR 템플릿 (`.github/pull_request_template.md`)

```markdown
## 무엇을 바꿨나요

## 어떻게 확인했나요
- [ ] backend: `uv run ruff check .`, `uv run pytest`
- [ ] frontend: `npm run lint`, `npm run build`

## 관련 이슈
Closes #
```

### PR 올리기 전 확인

```bash
# backend (DB가 켜져 있어야 함)
cd backend
uv run ruff check .
uv run alembic upgrade head
uv run pytest

# frontend
cd frontend
npm run lint
npm run build
```

한 번에 돌리려면 `npx @snackcup/meerkit test` (`--backend`, `--frontend`, `--fast`로 줄일 수 있음).

Alembic이 자동 생성한 마이그레이션 파일은 `uv run ruff check --fix .`로 형식을 맞춘 뒤 커밋합니다.

## 2. 충돌이 잘 나는 곳

아래 파일은 여러 사람이 동시에 고치기 쉬우니, **수정 전에 팀 채팅에 먼저 말합니다.**

| 파일 | 이유 |
|---|---|
| `backend/app/api.py` | 모든 라우터 등록 |
| `backend/alembic/env.py` | 모든 모델 import |
| `frontend/src/app/layout.tsx` | 공통 레이아웃 |
| `frontend/src/meerkit/index.ts` | 킷 공개 API |
| `backend/pyproject.toml`, `frontend/package.json` | 의존성 추가 |

**마이그레이션 파일(`alembic/versions/`)은 한 번에 한 사람만 생성합니다.** 자세한 규칙은 [DB 마이그레이션 규칙](협업-DB-마이그레이션)을 보세요.

## 3. 의존성 추가

```bash
# 백엔드
cd backend && uv add 패키지명          # 개발용은 uv add --dev
# 프론트엔드
cd frontend && npm install 패키지명
```

`uv.lock`, `package-lock.json`도 **함께 커밋**합니다.

## 4. CI/CD 워크플로 6종

```mermaid
flowchart LR
    PR["PR / main push"] --> BCI["backend-ci"]
    PR --> FCI["frontend-ci"]
    PR -->|"packages/** 변경 시"| CCI["cli-ci"]
    BCI -->|"main push 성공"| DEP["deploy<br/>(승인 후 운영 배포)"]
    SCH["매일 03:00 KST"] --> PUR["account-purge"]
    MAN["수동 실행"] --> SEED["seed-admin"]
```

| 워크플로 | 언제 실행 | 하는 일 |
|---|---|---|
| **backend-ci** | PR, main push | PostgreSQL 17을 띄우고 `uv sync --locked` → `ruff check` → `alembic upgrade head` → `pytest` |
| **frontend-ci** | PR, main push | Node 22, `npm ci` → `npm run lint` → `npm run build` |
| **cli-ci** | `packages/**` 변경 PR/푸시 | Ubuntu·**Windows**에서 `npm test`, 템플릿 생성, `--version`/`--help`/`init` 스모크. (Windows 러너에는 Docker가 없어 `setup/start/db`는 돌리지 않음) |
| **deploy** | `backend-ci`가 main에서 성공하면 / 수동 | `production` 환경 **승인 대기** → 운영 DB `alembic upgrade head` → Render 배포 훅 호출 → `/health`의 `commit`이 새 커밋이 될 때까지 확인 |
| **account-purge** | 매일 03:00(KST) / 수동(`dry_run`) | 탈퇴 후 보관 기간이 지난 계정의 개인정보 파기 + 인증/소셜 기록 정리 |
| **seed-admin** | 수동 | 운영 DB에 첫 관리자(MASTER) 계정을 한 번 만듦 (이미 있으면 건너뜀) |

- `deploy`·`seed-admin`·`account-purge`는 필요한 Secret이 없으면 **아무것도 하지 않고 성공으로 끝납니다.** 준비 전에 병합해도 안전합니다.
- 배포 워크플로 설정 방법은 [배포·운영](배포-운영)을 보세요.

## 5. 리뷰할 때 확인할 것 (체크리스트)

| 항목 | 질문 |
|---|---|
| 위치 | 킷 코드가 `meerkit/`·킷 모듈에, 서비스 코드가 `features/`·`(service)`에 있나? |
| 의존 | 킷이 서비스를 import 하지 않나? 층 표(`ALLOWED_KIT_IMPORTS`)를 어기지 않나? |
| 계층 | `router → service → repository` 방향인가? SQL이 repository에만 있나? |
| 오류 | service가 `AppError` 하위 예외를 던지고 router에 try/except가 없나? |
| 보안 | 비밀번호/토큰/키가 로그·응답·커밋에 없나? 권한은 서버에서 검사하나? |
| DB | 마이그레이션이 모델 변경과 함께 있나? 이미 병합된 마이그레이션을 고치지 않았나? |
| 설정 | 새 환경 변수가 `.env.example`과 문서에 반영되었나? |
| 테스트 | 새 동작에 테스트가 있나? CI가 통과하나? |
| 문서 | 문서가 실제 동작과 맞나? ([문서 작성 규칙](협업-문서-작성)) |
| 범위 | 이번 범위 밖(사용량 기록 등)을 만들지 않았나? |

## 6. 병합 이후

- 이슈가 자동으로 닫혔는지 확인합니다.
- 백엔드 변경이면 `deploy` 워크플로가 **승인 대기** 상태가 됩니다. 승인자는 Actions 화면의 Review deployments에서 승인합니다.
- 프론트는 Vercel이 `main`을 보고 자동 배포합니다.

## 다음에 읽을 페이지

[코드 규칙](협업-코드-규칙)
