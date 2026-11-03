# 협업: AI 작업 규칙 (`CLAUDE.md`와 harness)

> 이 저장소는 Claude Code 같은 AI 도구와 함께 작업하는 것을 전제로 규칙을 정리해 두었습니다. 사람도 같은 규칙을 따릅니다.

## 1. 왜 있나요?

AI 도구는 저장소를 처음 보는 신입처럼 일합니다. 규칙과 과거의 실수를 파일로 남겨 두면, 도구도 사람도 **같은 실수를 반복하지 않습니다.**

| 파일 | 역할 |
|---|---|
| `CLAUDE.md` | AI가 가장 먼저 읽는 규칙 + 상황별로 어떤 harness 문서를 볼지 알려 주는 안내도 |
| `.claude/harness/errors/` | **겪은 문제**와 재발 방지 규칙 |
| `.claude/harness/rules/` | 항상 지킬 규칙 |
| `.claude/harness/workflows/` | 반복 작업의 순서 |
| `frontend/AGENTS.md` | 프론트 작업 전 안내 (Next.js 문서를 먼저 읽기) |

## 2. AI가 일하는 3단계 (`CLAUDE.md`)

```mermaid
flowchart LR
    P1["Phase 1<br/>작업 전 Task Navigation Plan 제시<br/>(목표 · 참조할 harness · 영향 파일 ·<br/>체크포인트 · 리스크)"] --> A["사용자가 '진행해' 승인"]
    A --> P2["Phase 2<br/>상황별 harness 문서 참조<br/>(Context Routing)"]
    P2 --> P3["Phase 3<br/>반복된 문제를 harness 문서로 승격 제안<br/>(승인 후 반영)"]
```

1. **Phase 1**: 복잡한 구현·리팩터링·디버깅은 **코드를 바로 수정하지 않고** 먼저 계획(목표, 참조 문서, 영향 파일, 검증 조건이 있는 체크포인트, 예상 리스크)을 보여 주고 승인을 기다립니다.
2. **Phase 2**: 작업 영역에 맞는 harness 문서를 찾아 읽습니다.
3. **Phase 3**: 같은 곳에서 수정이 2번 이상 번복되거나, 라이브러리 버전 특이성을 만나거나, 다른 세션이 피해야 할 제약을 발견하면 harness 문서 갱신을 **제안**합니다.

## 3. 상황별 참조 맵

| 작업 | 읽을 harness 문서 | 핵심 |
|---|---|---|
| Next.js / 런타임 빌드 | `errors/next-app-router.md` | 클라이언트/서버 컴포넌트 경계, SSR 환경변수, 라우트 그룹은 URL에 안 나타남 |
| DB 접근 / 권한 | `errors/supabase-rls.md` | 서버가 권한 판단, SQL은 repository에만 |
| 스타일링 / CSS | `rules/tailwind-v4.md` | `--mk-*` 토큰, 빌드로 CSS 검증, 움직임 끄기 |
| DB 마이그레이션 / 배포 | `workflows/db-migration.md` | Alembic 순서, 롤백, 무중단 변경 → [DB 마이그레이션 규칙](협업-DB-마이그레이션) |
| pytest 로그 검사 | `errors/pytest-app-logging.md` | `app` 로거 `propagate=False`, `caplog` 켜고 되돌리기 |
| CLI / Docker / 로컬 DB | `errors/cli-docker-db.md` | Docker 무응답 구분, 디스크 확인, healthcheck, 포트 |
| Windows / 줄바꿈 (CLI) | `errors/cli-cross-platform.md` | LF 고정, 해시 정규화, Windows 러너 테스트 |
| 템플릿 동기화 / npm 배포 | `workflows/template-and-release.md` | Fork·템플릿 둘 다 검증, 배포 순서 → [릴리스](협업-릴리스) |
| 문서 작성 / 정확성 | `rules/docs-accuracy.md` | 없는 자동 검사 언급 금지 → [문서 작성 규칙](협업-문서-작성) |
| 서비스 화면 위치 / 로컬 확인 | `rules/service-layout.md` | `(service)`·루트 주소, 내 정보는 `MePage`, 라우트 이동 뒤 서버 재시작 |

## 4. 메타 행동 강령

1. **임의 파일 증식 금지**: 승인 없이 `.claude/harness/` 밖에 가이드 md 파일을 만들지 않습니다. 모든 오류/규칙 문서는 `errors/`, `rules/`, `workflows/` 안에만 둡니다.
2. **트러블슈팅 행 추출**: 에러가 해결되고 승인되면 `docs/troubleshooting.xlsx`에 바로 붙여넣을 수 있게 다음 형식의 표 행을 제공합니다.

```text
| ID | 일자 | 도메인 | 심각도 | 이슈 요약 | 증상 및 에러 로그 | 근본 원인 | 실패했던 시도 | 최종 해결책 | 하네스 반영 파일 |
```

## 5. harness 문서 쓰는 방식

문서마다 `Always:` / `Never:` 규칙과 **(이유: …)** 를 짝으로 적습니다. 이유가 있어야 나중에 규칙을 바꿔도 되는지 판단할 수 있습니다.

> - Never: 서비스 화면을 `(sub)` 같은 별도 라우트 그룹에 둔다. (이유: `/`에 킷 웰컴 페이지가 나와 서비스 첫 화면이 가려졌다)
> - Always: 브라우저 API를 쓰는 파일은 `"use client"`를 맨 위에 둔다. (이유: 서버 렌더링 중에는 `window`가 없다)

새 문제를 겪으면 **harness 문서에 이유와 함께 추가**하고 `troubleshooting.xlsx`에 한 줄 기록합니다. 기록은 [트러블슈팅](트러블슈팅) 페이지에도 옮깁니다.

## 6. 사람이 AI와 일할 때의 요령

- 큰 작업은 AI에게 **계획부터** 요청하고, 계획의 "참조할 harness 문서"와 "영향 파일"이 맞는지 보고 승인합니다.
- AI의 결과물도 사람 PR과 **같은 기준**으로 리뷰합니다 ([PR·리뷰·CI](협업-PR-리뷰-CI)의 체크리스트).
- AI가 만든 문서가 "ESLint가 검사한다" 같은 자동 검사를 언급하면 **설정 파일에 실제로 있는지** 확인합니다 ([문서 작성 규칙](협업-문서-작성)).
- 사용자 대신 `npm login`, `npm publish`, `dist-tag` 같은 외부 공개 작업은 AI가 실행하지 않고 **명령만 안내**하도록 합니다 ([릴리스](협업-릴리스)).
