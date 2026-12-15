# svc_identity ERD

[전체 ERD 목록](../erd.md)

auth-service에 구현된 스키마만 표시한다. 기준은 [KJH-auth-service](https://github.com/louie-kury/KJH-auth-service)의 Flyway 마이그레이션 `V1`~`V5`(`src/main/resources/db/migration`)다. 테이블 기본 문자셋은 `utf8mb4`, 기본 정렬은 `utf8mb4_0900_bin`이며 엔진은 InnoDB다.

## 테이블 구조

컬럼 타입은 기본 타입으로 표시한다. 길이·NULL 허용·기본값과 복합 인덱스는 아래 상세 표를 따른다. 관계선은 참조 대상이 확인된 외래키이며, 필수 여부와 유일성은 모델의 컬럼과 인덱스를 기준으로 표시한다.

```mermaid
erDiagram
    account {
        BIGINT id PK
        CHAR uuid UK
        VARCHAR status
        VARCHAR profile_setup_status
        VARCHAR name
        VARCHAR phone_number
        VARCHAR gender
        DATE birth_date
        VARCHAR address
        VARCHAR email UK
        TINYINT terms_agreed
        TINYINT withdrawal_cleanup_pending
        DATETIME created_at
        DATETIME updated_at
        DATETIME deleted_at
    }
    login_credential {
        BIGINT id PK
        BIGINT account_id FK, UK
        VARCHAR login_id UK
        VARCHAR password_hash
        DATETIME created_at
        DATETIME updated_at
    }
    social_auth {
        BIGINT id PK
        BIGINT account_id FK
        VARCHAR provider
        VARCHAR provider_id
        DATETIME created_at
    }
    user_profile {
        BIGINT id PK
        BIGINT account_id FK, UK
        VARCHAR nickname
        VARCHAR user_type
        DATETIME created_at
        DATETIME updated_at
    }

    account ||--o| login_credential : "account_id"
    account ||--o{ social_auth : "account_id"
    account ||--o| user_profile : "account_id"
```

#### `svc_identity.account`

계정 기본 정보와 상태

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | 외부 공개 계정 ID |
| `status` | `VARCHAR(20)` | NOT NULL | — | `PENDING`, `ACTIVE`, `WITHDRAWN`, `SUSPENDED` |
| `profile_setup_status` | `VARCHAR(20)` | NOT NULL | `'COMPLETED'` | Member 프로필 생성 상태. `PENDING`, `NICKNAME_CONFLICT`, `REJECTED`, `COMPLETED` (V3) |
| `name` | `VARCHAR(100)` | NOT NULL | — | — |
| `phone_number` | `VARCHAR(30)` | NULL | `NULL` | 소셜 가입 계정은 비어 있을 수 있음 (V5) |
| `gender` | `VARCHAR(20)` | NULL | `NULL` | `MALE`, `FEMALE`, `UNKNOWN` (V5에서 NULL 허용) |
| `birth_date` | `DATE` | NULL | `NULL` | V5에서 NULL 허용 |
| `address` | `VARCHAR(255)` | NULL | `NULL` | V5에서 NULL 허용 |
| `email` | `VARCHAR(254)` | NOT NULL | — | 정렬 `utf8mb4_0900_ai_ci`. 대소문자 구분 없이 유일 (V2) |
| `terms_agreed` | `TINYINT(1)` | NOT NULL | — | — |
| `withdrawal_cleanup_pending` | `TINYINT(1)` | NOT NULL | `0` | 탈퇴 후 Member 정리 대기 여부 (V4) |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `updated_at` | `DATETIME` | NOT NULL | — | — |
| `deleted_at` | `DATETIME` | NULL | `NULL` | 탈퇴 시각 (UTC) |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_account_uuid` | UNIQUE | `uuid` |
| `uk_account_email` | UNIQUE | `email` |
| `idx_account_status_created` | INDEX | `status`, `created_at` |
| `idx_account_phone` | INDEX | `phone_number` |
| `idx_account_profile_setup` | INDEX | `profile_setup_status`, `id` |
| `idx_account_withdrawal_cleanup` | INDEX | `withdrawal_cleanup_pending`, `status`, `id` |

#### `svc_identity.login_credential`

일반 로그인 자격 증명

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `account_id` | `BIGINT` | NOT NULL | — | — |
| `login_id` | `VARCHAR(100)` | NOT NULL | — | 정렬 `utf8mb4_0900_as_ci`. 대소문자 구분 없이 유일 |
| `password_hash` | `VARCHAR(255)` | NULL | `NULL` | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `updated_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_login_account` | UNIQUE | `account_id` |
| `uk_login_id` | UNIQUE | `login_id` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_login_account` | `account_id` | `svc_identity.account` (`id`) | 미지정 / 미지정 | — |

#### `svc_identity.social_auth`

소셜 로그인 연동 정보 (V5)

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `account_id` | `BIGINT` | NOT NULL | — | — |
| `provider` | `VARCHAR(30)` | NOT NULL | — | `KAKAO`, `GOOGLE` |
| `provider_id` | `VARCHAR(191)` | NOT NULL | — | 제공자의 사용자 식별자 |
| `created_at` | `DATETIME` | NOT NULL | `CURRENT_TIMESTAMP` | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_social_provider` | UNIQUE | `provider`, `provider_id` |
| `idx_social_account` | INDEX | `account_id` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_social_account` | `account_id` | `svc_identity.account` (`id`) | 미지정 / 미지정 | — |

#### `svc_identity.user_profile`

가입 시 입력한 닉네임과 사용자 유형. 닉네임 유일성은 Member 서비스가 관리한다 (V3에서 `uk_profile_nickname` 제거).

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `account_id` | `BIGINT` | NOT NULL | — | — |
| `nickname` | `VARCHAR(50)` | NOT NULL | — | 정렬 `utf8mb4_0900_as_ci` |
| `user_type` | `VARCHAR(20)` | NOT NULL | — | `CAREGIVER` |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `updated_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_profile_account` | UNIQUE | `account_id` |
| `idx_profile_type` | INDEX | `user_type`, `nickname` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_profile_account` | `account_id` | `svc_identity.account` (`id`) | 미지정 / 미지정 | — |
