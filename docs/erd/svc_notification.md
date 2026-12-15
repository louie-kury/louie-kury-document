# svc_notification ERD

[전체 ERD 목록](../erd.md)


## 테이블 구조

컬럼 타입은 기본 타입으로 표시한다. 길이·NULL 허용·기본값과 복합 인덱스는 아래 상세 표를 따른다. 관계선은 참조 대상이 확인된 외래키이며, 필수 여부와 유일성은 모델의 컬럼과 인덱스를 기준으로 표시한다.

```mermaid
erDiagram
    notification {
        BIGINT id PK
        CHAR uuid
        CHAR recipient_uuid
        CHAR actor_uuid
        CHAR event_id
        VARCHAR type
        VARCHAR title
        VARCHAR content
        VARCHAR target_type
        CHAR target_uuid
        DATETIME read_at
        DATETIME created_at
    }
    notification_event_receipt {
        CHAR recipient_uuid PK
        CHAR event_id PK
    }
    outbox {
        BIGINT id PK
        CHAR event_id
        VARCHAR event_type
        CHAR aggregate_uuid
        JSON payload
        DATETIME occurred_at
        DATETIME published_at
    }
```

#### `svc_notification.notification`

알림 수신함. 생산자 테이블 FK 없음. event_id 로 멱등

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `recipient_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `event_id` | `CHAR(36)` | NOT NULL | — | — |
| `type` | `VARCHAR(30)` | NOT NULL | — | — |
| `title` | `VARCHAR(200)` | NOT NULL | — | — |
| `content` | `VARCHAR(500)` | NOT NULL | — | — |
| `target_type` | `VARCHAR(30)` | NULL | — | `target_uuid`와 함께 값이 있거나 함께 NULL |
| `target_uuid` | `CHAR(36)` | NULL | — | `target_type`과 함께 값이 있거나 함께 NULL |
| `read_at` | `DATETIME` | NULL | `NULL` | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_notification_uuid` | UNIQUE | `uuid` |
| `uk_notification_event` | UNIQUE | `recipient_uuid`, `event_id` |
| `idx_notification_inbox` | INDEX | `recipient_uuid`, `read_at`, `created_at` |
| `idx_notification_retention` | INDEX | `read_at`, `id` |

**CHECK 제약**

- `chk_notification_target_pair`는 이동 대상 두 값이 함께 존재하거나 함께 NULL인 경우를 허용합니다.
- 운영 DB의 `chk_notification_type`은 기존 `COMMENT`, `REPLY`, `FOLLOW`, `RESERVATION`, `CONSULTATION`에 `POST_LIKE`, `COMMENT_LIKE`를 추가한 상태를 확인했습니다. 개발 DB는 마지막 확인에서 기존 5종이었고 적용 후 검증은 남아 있습니다. 공용 초기화 SQL과 기존 DB 적용 상태는 환경별로 확인합니다. [운영 적용](https://github.com/louie-kury/KJM-notification-service/issues/54#issuecomment-7697861168) · [개발 DB 확인](https://github.com/louie-kury/KJM-notification-service/issues/54#issuecomment-7698116073) · [공용 SQL 추적](https://github.com/louie-kury/docker-compose/issues/7)

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_notification.notification_event_receipt`

알림 행과 같은 트랜잭션에서 수신자·이벤트 중복 방지 기록을 저장합니다. 알림 정리 후에도 기록을 유지합니다. [서비스 스키마 검사](https://github.com/louie-kury/KJM-notification-service/blob/523df29/src/main/java/com/louiekury/notification/adapter/out/mysql/NotificationSchemaConfiguration.java)

| 컬럼 | 타입 | NULL | 속성 |
| --- | --- | --- | --- |
| `recipient_uuid` | `CHAR(36)` | NOT NULL | 복합 PK 첫 컬럼 |
| `event_id` | `CHAR(36)` | NOT NULL | 복합 PK 두 번째 컬럼 |

#### `svc_notification.outbox`

내부 알림 이벤트를 위한 트랜잭셔널 아웃박스 모델입니다. 발행·재처리는 후속 구현 범위입니다.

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

## API 식별자와 후속 정책

외부 `notificationId`는 `notification.uuid`를 사용합니다. 알림 outbox의 재시도·수동 재처리·보관을 위한 상태 저장 구조는 후속 구현 설계에서 결정합니다.
