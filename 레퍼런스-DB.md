# 레퍼런스: DB 테이블

> 킷이 만드는 테이블 12개의 구조와 관계입니다. 코드(`models.py`)와 마이그레이션 `d129bc5cc95b`(최신) 기준입니다. 엑셀 명세서는 저장소의 [`docs/MeerKit_테이블명세서.xlsx`](https://github.com/SNACKCUP/meerkit/blob/main/docs/MeerKit_%ED%85%8C%EC%9D%B4%EB%B8%94%EB%AA%85%EC%84%B8%EC%84%9C.xlsx)에 있습니다.

## 1. 관계도

```mermaid
erDiagram
    users ||--o{ user_roles : "역할 보유"
    roles ||--o{ user_roles : ""
    users ||--o{ user_term_agreements : "약관 동의"
    terms ||--o{ user_term_agreements : ""
    users ||--o{ password_reset_tokens : ""
    users ||--o{ auth_refresh_tokens : ""
    users ||--o{ auth_login_id_mails : ""
    users ||--o{ social_accounts : "소셜 연결"
    common_code_groups ||--o{ common_codes : "묶음-값"

    users {
        int id PK
        string login_id UK
        string email UK
        string hashed_password
        bool has_password
        string name
        bool is_active
        datetime deactivated_at
        datetime deleted_at
    }
    roles {
        int id PK
        string code UK
        string name
    }
    terms {
        int id PK
        string code
        int version
        bool is_required
        bool is_active
    }
    social_accounts {
        int id PK
        int user_id FK
        string provider
        string provider_user_id
    }
    auth_refresh_tokens {
        int id PK
        int user_id FK
        string token_hash UK
        string family_id
    }
    common_code_groups {
        string group_code PK
        string owner
        string name
    }
    common_codes {
        string group_code PK
        string code PK
        string label
        int sort_order
    }
```

`email_verifications`는 가입 전 이메일 인증용이라 `users`와 외래키로 연결되지 않습니다(이메일 문자열로만 다룸).

## 2. 테이블 요약

### 회원 (`users` 모듈)

| 테이블 | 내용 | 주요 컬럼 |
|---|---|---|
| **`users`** | 회원 한 명 | `id`, `login_id`(UK, 소문자), `email`(UK), `hashed_password`, `has_password`, `name`, `is_active`, 선택 항목(`nickname`(UK), `phone`, `postcode`, `address`, `address_detail`, `birth_date`, `gender`), `avatar_url`, `avatar_key`, `email_verified_at`, `failed_login_count`, `locked_until`, `last_login_at`, `password_changed_at`, `deactivated_at`, `deleted_at`, `created_at`, `updated_at` |
| **`roles`** | 역할 목록 | `id`, `code`(UK: MASTER/OWNER/VIEWER/WRITER), `name` |
| **`user_roles`** | 회원↔역할 (다대다) | `user_id`+`role_id`(복합 PK, 둘 다 `ON DELETE CASCADE`) |
| **`terms`** | 약관 (버전별 행) | `id`, `code`+`version`(UK), `title`, `is_required`, `is_active`, `created_at`. 문구가 바뀌면 같은 `code`로 `version`을 올려 새 행 추가 |
| **`user_term_agreements`** | 회원이 동의한 약관(버전) | `user_id`+`term_id`(복합 PK), `agreed_at` |

### 인증 (`auth` 모듈)

| 테이블 | 내용 | 주요 컬럼 |
|---|---|---|
| **`email_verifications`** | 가입 전 이메일 인증번호 | `email`, `code_hash`(HMAC 해시), `expires_at`, `attempts`, `verified_at`, `used_at`, `created_at` |
| **`password_reset_tokens`** | 비밀번호 재설정 링크 | `user_id`(FK), `token_hash`(UK), `expires_at`, `used_at`, `created_at` |
| **`auth_login_id_mails`** | 아이디 찾기 메일 발송 시각(횟수 제한용). 아이디·이메일 원문은 저장하지 않음. 하루 뒤 정리 | `user_id`(FK), `created_at` |
| **`auth_refresh_tokens`** | 발급한 리프레시 토큰(해시) | `user_id`(FK), `token_hash`(UK), `family_id`(로그인 한 번 = 한 family), `expires_at`, `revoked_at`, `replaced_by_id`(회전 추적), `created_at` |

### 소셜 로그인 (`social` 모듈)

| 테이블 | 내용 | 주요 컬럼 |
|---|---|---|
| **`social_accounts`** | 회원↔소셜 계정 연결 | `user_id`(FK, CASCADE), `provider`(google/kakao/naver), `provider_user_id`, `email`, `email_verified`, `name`, `profile_image_url`, `last_login_at`. **유일 제약**: `(provider, provider_user_id)`, `(user_id, provider)` |

### 공통코드 (`codes` 모듈)

| 테이블 | 내용 | 주요 컬럼 |
|---|---|---|
| **`common_code_groups`** | 코드 묶음 | `group_code`(PK), `owner`, `name`, `description`, `is_active`. CHECK: `owner`·`group_code` 형식, `group_code`는 `owner_`로 시작 |
| **`common_codes`** | 묶음의 값 | `group_code`+`code`(복합 PK), `label`, `sort_order`, `is_active`. 묶음 삭제 시 값도 CASCADE |

## 3. 삭제 정책 한눈에

| 상황 | 데이터 |
|---|---|
| 회원 탈퇴 | `users.is_active=false`, `deactivated_at` 기록. 행·연결 모두 유지 |
| 보관 기간(365일) 경과 | 아이디·이메일·이름·선택 항목을 지우고 `deleted_at` 기록(행은 남김) → `password_reset_tokens`, 오래된 `email_verifications`, `social_accounts` 정리 |
| 회원 행 자체가 삭제될 때 | `user_roles`, `user_term_agreements`, `password_reset_tokens`, `auth_refresh_tokens`, `auth_login_id_mails`, `social_accounts`가 `ON DELETE CASCADE`로 함께 삭제 |

## 4. 공통 컬럼

`TimestampMixin`(`app/core/models.py`)이 `created_at`, `updated_at`을 제공하며 `users`, `social_accounts`, `common_code_groups`, `common_codes`가 사용합니다.

## 5. 테이블을 추가·변경하려면

[DB 마이그레이션 규칙](협업-DB-마이그레이션)을 따릅니다. 서비스 테이블은 `backend/app/features/<기능>/models.py`에 두고 `alembic/env.py`에 import를 추가합니다.
