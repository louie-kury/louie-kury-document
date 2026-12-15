# svc_moderation ERD

[전체 ERD 목록](../erd.md)


## 테이블 구조

컬럼 타입은 기본 타입으로 표시한다. 길이·NULL 허용·기본값과 복합 인덱스는 아래 상세 표를 따른다. 관계선은 참조 대상이 확인된 외래키이며, 필수 여부와 유일성은 모델의 컬럼과 인덱스를 기준으로 표시한다.

```mermaid
erDiagram
    outbox {
        BIGINT id PK
        CHAR event_id
        VARCHAR event_type
        CHAR aggregate_uuid
        JSON payload
        DATETIME occurred_at
        DATETIME published_at
    }
    report {
        BIGINT id PK
        CHAR uuid
        CHAR reporter_uuid
        VARCHAR reporter_type
        CHAR target_uuid
        VARCHAR target_type
        VARCHAR content
        VARCHAR status
        CHAR reviewer_admin_uuid
        VARCHAR resolution_note
        DATETIME created_at
        DATETIME reviewed_at
    }
    report_reason {
        BIGINT id PK
        CHAR uuid
        VARCHAR target_type
        VARCHAR code
        VARCHAR name
        TINYINT active
    }
    report_reason_pick {
        BIGINT id PK
        BIGINT report_id FK
        BIGINT report_reason_id FK
    }
    report_reason ||--o{ report_reason_pick : "report_reason_id"
    report ||--o{ report_reason_pick : "report_id"
```

#### `svc_moderation.outbox`

moderation 트랜잭셔널 아웃박스

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `event_id` | `CHAR(36)` | NOT NULL | — | — |
| `event_type` | `VARCHAR(100)` | NOT NULL | — | — |
| `aggregate_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `payload` | `JSON` | NOT NULL | — | — |
| `occurred_at` | `DATETIME(6)` | NOT NULL | — | — |
| `published_at` | `DATETIME(6)` | NULL | `NULL` | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_outbox_event` | UNIQUE | `event_id` |
| `idx_outbox_unpublished` | INDEX | `published_at`, `id` |

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_moderation.report`

신고. 대상은 type + uuid 이며 FK 없음

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `reporter_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `reporter_type` | `VARCHAR(20)` | NOT NULL | — | — |
| `target_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `target_type` | `VARCHAR(30)` | NOT NULL | — | — |
| `content` | `VARCHAR(2000)` | NOT NULL | — | — |
| `status` | `VARCHAR(20)` | NOT NULL | — | — |
| `reviewer_admin_uuid` | `CHAR(36)` | NULL | `NULL` | — |
| `resolution_note` | `VARCHAR(2000)` | NULL | `NULL` | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `reviewed_at` | `DATETIME` | NULL | `NULL` | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_report_uuid` | UNIQUE | `uuid` |
| `idx_report_status_created` | INDEX | `status`, `created_at` |
| `idx_report_target` | INDEX | `target_type`, `target_uuid` |
| `idx_report_reporter` | INDEX | `reporter_uuid`, `created_at` |

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_moderation.report_reason`

신고 사유 코드

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `target_type` | `VARCHAR(30)` | NOT NULL | — | — |
| `code` | `VARCHAR(50)` | NOT NULL | — | — |
| `name` | `VARCHAR(100)` | NOT NULL | — | — |
| `active` | `TINYINT(1)` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_reason_uuid` | UNIQUE | `uuid` |
| `uk_reason_code` | UNIQUE | `target_type`, `code` |
| `idx_reason_active` | INDEX | `target_type`, `active` |

팀 DB의 문자셋은 `utf8mb4`, 정렬 규칙은 `utf8mb4_0900_ai_ci`다. `uk_reason_code`는 같은 `target_type`에서 `SPAM`과 `spam`을 같은 코드로 판정한다.

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_moderation.report_reason_pick`

신고-사유 N:M

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `report_id` | `BIGINT` | NOT NULL | — | — |
| `report_reason_id` | `BIGINT` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_report_reason_pick` | UNIQUE | `report_id`, `report_reason_id` |
| `idx_report_reason_pick_reason` | INDEX | `report_reason_id` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_pick_reason` | `report_reason_id` | `svc_moderation.report_reason` (`id`) | 미지정 / 미지정 | — |
| `fk_pick_report` | `report_id` | `svc_moderation.report` (`id`) | 미지정 / 미지정 | — |

## 신고 접수 구현에서 추가한 스키마

위 표는 팀 원본 모델을 기록한다. 아래 차이는 신고 서비스 `main@1c4fbcf`의 SQL과 테스트 스키마를 기준으로 한다. 운영 DB의 전체 정의와 적용 상태는 확인이 필요하다. [회원 신고 SQL](https://github.com/louie-kury/KJM-moderation-service/blob/1c4fbcf/docs/sql/member-report-upgrade.sql) · [댓글 신고 SQL](https://github.com/louie-kury/KJM-moderation-service/blob/1c4fbcf/docs/sql/comment-report-upgrade.sql) · [테스트 스키마](https://github.com/louie-kury/KJM-moderation-service/blob/1c4fbcf/src/test/resources/db/moderation-test-schema.sql)

| 테이블 | 추가 구조 | 동작 |
| --- | --- | --- |
| `report` | `context_post_uuid CHAR(36) NULL` | COMMENT는 서버가 확인한 원글을 필수로 저장한다. MEMBER는 근거 글이 있을 때 저장한다. POST는 NULL이다. |
| `report` | `reported_post_uuid` 생성 열, `uk_report_post_once (reporter_uuid, reported_post_uuid)` | POST에서 대상 UUID를 사용해 신고자별 중복을 제한한다. |
| `report` | `reported_comment_uuid` STORED 생성 열, `uk_report_comment_once (reporter_uuid, reported_comment_uuid)`, `chk_report_comment_context` | COMMENT에서 대상 UUID로 중복을 제한하고 `context_post_uuid IS NOT NULL`을 검사한다. |
| `report` | `reported_member_uuid`, `member_context_key` STORED 생성 열, `uk_report_member_once (reporter_uuid, reported_member_uuid, member_context_key)` | `CAREGIVER`·`VETERINARIAN`의 대상 UUID와 근거 글 UUID를 사용한다. 근거 글 NULL은 빈 문자열로 정규화한다. |
| `report_reason_pick` | `uk_pick_report (report_id)` | 한 신고에 사유가 두 번 연결되지 않도록 제한한다. 서비스는 접수 시 활성 사유 하나를 저장한다. |

외부 `reportId`는 `report.uuid`다. 공개 `MEMBER` 신규 신고는 현재 `report.target_type=CAREGIVER`로 저장하고 `report_reason.target_type=MEMBER`에서 사유를 찾는다. 상태 코드는 API와 DB가 모두 `RECEIVED`, `IN_PROGRESS`, `COMPLETED`를 사용한다. 운영자 조치 결과와 검토 완료 알림의 저장·전달 구조는 후속 범위다. [PRD](../prd.md#67-커뮤니티--com) · [커뮤니티 API](../api/community.md)

#### `svc_moderation.report_submission_key`

| 컬럼 | 타입 | NULL | 역할 |
| --- | --- | --- | --- |
| `reporter_uuid` | `CHAR(36)` | NOT NULL | 신고자 |
| `key_digest` | `BINARY(32)` | NOT NULL | 요청 키 해시 |
| `input_digest` | `BINARY(32)` | NOT NULL | 제출 입력 해시 |
| `report_id` | `BIGINT` | NULL | 접수 결과 FK |
| `expires_at` | `DATETIME(6)` | NULL | 재시도 만료 시각 |

기본 키는 `(reporter_uuid, key_digest)`이고 `idx_submission_expiry`는 `expires_at`을 인덱싱한다. `fk_submission_report`의 참조 대상은 `report.id`다. 접수 성공 시 신고·사유 연결·멱등 결과를 한 트랜잭션으로 저장한다.
