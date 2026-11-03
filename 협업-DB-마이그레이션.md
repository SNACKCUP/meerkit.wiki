# 협업: DB 마이그레이션 규칙

> DB 테이블 구조를 바꾸는 방법과 지켜야 할 규칙입니다. 팀에서 가장 자주 충돌이 나는 영역이라 별도 페이지로 정리했습니다. (원문: `.claude/harness/workflows/db-migration.md`)

## 1. 기본 원칙

- 테이블 변경은 **반드시 Alembic 마이그레이션**으로 합니다. DB 관리 화면(Studio 등)에서 직접 고치지 않습니다. (운영 Supabase도 `supabase db push`를 쓰지 않음)
- 마이그레이션 파일은 **한 번에 한 사람만** 만듭니다 (충돌 방지).
- 로컬 DB는 `docker-compose.yml`의 PostgreSQL 16(계정 `starter`, 포트 `5432`)입니다.

## 2. 스키마를 바꿀 때 (순서)

```mermaid
flowchart TD
    A["1 models.py 수정"] --> B{"새 모델 파일인가?"}
    B -->|"예"| B2["2 backend/alembic/env.py 에<br/>import app.모듈.models # noqa: F401 추가"]
    B -->|"아니오"| C
    B2 --> C["3 uv run alembic revision --autogenerate -m '설명'"]
    C --> D["4 uv run ruff check --fix .<br/>생성 파일 형식 맞추기"]
    D --> E["5 생성된 파일을 읽고 확인<br/>초기 데이터는 op.bulk_insert 로"]
    E --> F["6 uv run alembic upgrade head → uv run pytest"]
    F --> G["7 모델 변경과 같이 커밋"]
```

- `env.py`에 모델 import가 빠지면 autogenerate가 그 테이블을 **인식하지 못합니다.**
- autogenerate는 데이터를 만들지 않습니다. 초기 데이터(예: 역할 값)가 필요하면 `op.bulk_insert`로 넣습니다.

```bash
cd backend
uv run alembic revision --autogenerate -m "add meetings"
uv run ruff check --fix .
uv run alembic upgrade head
uv run pytest
```

## 3. 규칙

| 규칙 | 이유 |
|---|---|
| **Never**: 이미 `main`에 병합된 마이그레이션 파일을 고치지 않는다. 새 리비전을 추가한다 | 팀원의 DB는 이미 그 버전에 있음 |
| **Always**: 리비전이 두 갈래(`alembic heads`가 둘 이상)가 되면 `uv run alembic merge heads -m "merge"`로 합친다 | 브랜치를 병합할 때 자주 생김 |
| **Always**: 마이그레이션 파일을 모델 변경과 **같은 PR**에 커밋한다 | |
| CI가 마이그레이션을 검증한다 | `backend-ci`는 PostgreSQL 위에서 `alembic upgrade head`를 실행 → 깨지면 CI 실패 |

## 4. 운영 데이터가 생긴 뒤: 롤백과 무중단

| 주제 | 방법 |
|---|---|
| **롤백** | `uv run alembic downgrade -1`. 적용 전에 `downgrade()`가 실제로 되돌려지는지 확인 |
| **컬럼 추가** | NULL 허용으로 먼저 → 값 채우기 → `NOT NULL` 순서로 **나눠 배포** |
| **컬럼·테이블 삭제** | 코드가 더 이상 쓰지 않는 것을 배포한 **다음 릴리스에서** 삭제 |
| **큰 테이블의 인덱스** | `CREATE INDEX CONCURRENTLY`(트랜잭션 밖에서 실행), 적용 전에 백업 |

운영 배포에서는 **마이그레이션이 새 서버보다 먼저 실행**됩니다 (`deploy` 워크플로). 그래서 마이그레이션은 **이전 코드와도 함께 돌아가도록** 만듭니다 (컬럼 추가를 먼저, 삭제는 다음 배포에서).

## 5. 현재 마이그레이션 이력 (`backend/alembic/versions/`)

| 파일(리비전) | 내용 |
|---|---|
| `3c55452e0d8e_create_users_and_roles` | 회원, 역할, 약관 테이블 |
| `5aeec7c9a772_auth_contract_login_id_profile_` | 로그인 아이디, 프로필 항목 등 인증 계약 |
| `72d61ade7e67_auth_login_id_mails` | 아이디 찾기 메일 발송 기록 |
| `b9a062494ca5_auth_refresh_tokens` | 리프레시 토큰 서버 기록 |
| `bba337f809ab_common_codes` | 공통코드 |
| `1b582544577f_add_social_accounts_and_users_has_` | 소셜 계정, `users.has_password` |
| `d129bc5cc95b_users_avatar_key` | 프로필 이미지 key |

최신 기준 테이블 명세는 `docs/MeerKit_테이블명세서.xlsx`에 있고, 마이그레이션을 추가하면 함께 갱신합니다. → [DB 테이블](레퍼런스-DB)

## 6. 서비스 테이블 만들 때 팁

- 서비스 테이블은 `backend/app/features/<기능>/models.py`에 만들고 `alembic/env.py`에 import 한 줄을 추가합니다.
- 회원을 가리키는 컬럼은 `users.id` 외래키로 둡니다.
- 서비스 공통코드 묶음은 자기 마이그레이션에서 넣습니다 ([공통코드](모듈-공통코드)).
- 테스트는 `meerkit_test` DB를 쓰며 처음 실행할 때 자동으로 만들고 마이그레이션합니다 (개발 DB는 건드리지 않음).
