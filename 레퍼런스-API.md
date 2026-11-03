# 레퍼런스: API 목록

> 모든 API는 `/api` 아래에 있습니다(예: `/api/auth/login`). 요청·응답의 정확한 모양은 실행 중인 서버의 **Swagger 문서**(`http://localhost:8000/docs`)나 [공식 설명서의 API 페이지](https://meerkit.dev/docs/api-overview)에서 볼 수 있습니다. 이 페이지는 "어떤 API가 있는지" 한눈에 보는 요약입니다.

## 공통

| 항목 | 내용 |
|---|---|
| 인증 | `Authorization: Bearer <액세스 토큰>`. 리프레시 토큰은 httpOnly 쿠키(`meerkit_refresh`, 경로 `/api/auth`)로 자동 전송 |
| 오류 형식 | `{"detail", "code", "request_id"}` (422는 `errors[]` 추가). [오류 처리·로깅](모듈-오류-로깅) |
| 요청 추적 | 응답 헤더 `X-Request-ID` |
| 권한 표기 | 공개 = 로그인 불필요, 로그인 = 로그인 필요, MASTER = 관리자 |
| Swagger | `API_DOCS_ENABLED=false`면 `/docs`, `/redoc`, `/openapi.json` 닫힘 |

## 상태 점검 (`/api` 아님)

| 경로 | 설명 |
|---|---|
| `GET /health` | 살아 있는지 (DB 확인 없음), 배포된 `commit` 포함 |
| `GET /health/ready` | DB 연결까지 확인. 실패 시 `503 DB_UNAVAILABLE` |

## 인증 (`/api/auth`) — [인증과 토큰](모듈-인증)

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| `GET /auth/terms` | 공개 | 가입 때 동의받을 약관 목록 (현재 버전) |
| `GET /auth/check-user-id?user_id=` | 공개 | 아이디 사용 가능 여부 `{available}` |
| `POST /auth/email/send-code` `{email}` | 공개 | 인증번호 발송 → `204` / `409`(가입된 이메일) / `429` |
| `POST /auth/email/verify-code` `{email, code}` | 공개 | 인증 확인 → `{token}` / `400` |
| `POST /auth/signup` | 공개 | `{user_id, email, password, name, agreed_terms, email_verification_token, 선택 항목}` → `201` User |
| `POST /auth/login` `{user_id, password}` | 공개 | `{access_token}` + 리프레시 쿠키 / `401` / `429`(잠김) |
| `POST /auth/refresh` | 쿠키 | 액세스 토큰 재발급(+ 리프레시 회전) |
| `POST /auth/logout` | 쿠키 | 로그아웃(서버에서 토큰 폐기) → `204` |
| `POST /auth/id/forgot` `{email}` | 공개 | 아이디 찾기 메일. 항상 `204` |
| `POST /auth/password/forgot` `{email}` | 공개 | 비밀번호 재설정 메일. 항상 `202` |
| `POST /auth/password/reset` `{token, password}` | 공개 | 비밀번호 재설정 → `204` / `400` |
| `GET /auth/me` | 로그인 | 내 정보 (임시 유지. `GET /users/me` 사용 권장) |

## 소셜 로그인 (`/api/auth`) — [소셜 로그인](모듈-소셜-로그인)

| 메서드 · 경로 | 설명 |
|---|---|
| `GET /auth/{provider}/login[?agreed_terms=terms,privacy]` | 소셜 로그인 시작 → `302` 공급자 화면 / `404`(꺼진 공급자) |
| `GET /auth/{provider}/callback` | 공급자가 호출 → `302` 프론트 `/auth/{provider}/callback[?error=]` + 리프레시 쿠키 |

`provider`는 현재 `google`입니다.

## 내 정보 (`/api/users/me`) — [사용자 관리](모듈-사용자-관리)

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| `GET /users/me` | 로그인 | 내 정보 |
| `PATCH /users/me` | 로그인 | 내 정보 수정(보낸 항목만). 이메일 변경은 새 이메일 인증 증표 필요 |
| `POST /users/me/avatar` | 로그인 | 프로필 이미지 올리기 (2MB, JPG/PNG/WEBP → 512px WEBP) |
| `DELETE /users/me/avatar` | 로그인 | 프로필 이미지 삭제 |
| `PATCH /users/me/password` `{current_password, new_password}` | 로그인 | 비밀번호 변경 → `204` (+ 새 리프레시 쿠키) / `400` |
| `DELETE /users/me` `{password}` | 로그인 | 탈퇴 → `204` |

## 멤버 관리 (`/api/users`) — 관리자

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| `GET /users?q=&role_id=&status=&page=&size=` | MASTER | 멤버 검색 → `{items, total, page, size}`. `status`: `active`/`inactive`/`deleted`, `size` ≤ 100 |
| `GET /users/roles` | 로그인 | 역할 목록 `[{id, name}]` |
| `PUT /users/{id}/roles` `{roles: [코드]}` | MASTER | 역할 변경 (여러 개) |
| `PATCH /users/{id}/active` `{is_active}` | MASTER | 활성/비활성, 잠금 해제, 탈퇴 취소 |
| `DELETE /users/{id}` | MASTER | 탈퇴 처리 (바로 지우지 않음) |

## 공통코드 — [공통코드](모듈-공통코드)

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| `GET /codes?owner=` | 로그인 | 켜진 묶음·값 |
| `GET /codes/{group_code}` | 로그인 | 묶음 하나. 없거나 꺼졌으면 `404 CODE_GROUP_NOT_FOUND` |
| `GET /admin/codes?owner=` | MASTER | 꺼진 것까지 |
| `POST /admin/codes/{group_code}` `{code, label, sort_order}` | MASTER | 값 추가 → `201` / `409 CODE_EXISTS` |
| `PATCH /admin/codes/{group_code}/{code}` `{label?, sort_order?, is_active?}` | MASTER | 이름·순서·켜기/끄기 |

## AI 체험 (예시 기능) — [LLM](모듈-LLM)

| 메서드 · 경로 | 권한 | 설명 |
|---|---|---|
| `POST /llm/chat` | 로그인 | 내 API 키(`X-LLM-API-Key` 헤더)로 AI에게 한 번 묻기 → 답, 모델, 토큰 사용량 |

## 자주 나오는 상태 코드

| 코드 | 의미 |
|---|---|
| 400 | 잘못된 요청 (예: 인증번호 불일치, 현재 비밀번호 불일치, `INVALID_CODE`) |
| 401 | 로그인 필요 / 토큰 만료 / 아이디·비밀번호 불일치 |
| 403 | 권한 없음 |
| 404 | 대상 없음 |
| 409 | 중복 (아이디·이메일·닉네임, 공통코드) |
| 413 / 415 / 422 | 파일 크기 초과 / 지원하지 않는 형식 / 입력 검증 실패 |
| 429 | 요청 제한 (로그인 잠금 `Retry-After`, 메일 발송 제한) |
| 502 / 503 / 504 | 외부(LLM 등) 오류 / 설정 없음·DB 불가 / 시간 초과 |

## 서비스 API 추가하기

새 기능의 라우터는 `backend/app/api.py`에 한 줄로 등록합니다. 순서와 예시는 [개발 가이드](개발-가이드)에 있습니다.
