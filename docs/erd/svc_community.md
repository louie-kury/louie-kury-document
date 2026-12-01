# svc_community ERD

[전체 ERD 목록](../erd.md)


## 테이블 구조

컬럼 타입은 기본 타입으로 표시한다. 길이·NULL 허용·기본값과 복합 인덱스는 아래 상세 표를 따른다. 관계선은 참조 대상이 확인된 외래키이며, 필수 여부와 유일성은 모델의 컬럼과 인덱스를 기준으로 표시한다.

```mermaid
erDiagram
    board {
        BIGINT id PK
        CHAR uuid
        VARCHAR name
    }
    category {
        BIGINT id PK
        CHAR uuid
        VARCHAR name
    }
    comment_like {
        BIGINT id PK
        BIGINT comment_id
        CHAR actor_uuid
        VARCHAR actor_role
        DATETIME created_at
    }
    follow {
        CHAR follower_uuid PK
        CHAR following_uuid PK
        DATETIME created_at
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
    post {
        BIGINT id PK
        CHAR uuid
        BIGINT board_id FK
        BIGINT category_id FK
        CHAR author_uuid
        VARCHAR title
        TEXT content
        DATETIME created_at
        DATETIME updated_at
        DATETIME deleted_at
    }
    post_comment {
        BIGINT id PK
        CHAR uuid
        BIGINT post_id FK
        BIGINT parent_comment_id FK
        CHAR author_uuid
        TINYINT depth
        VARCHAR content
        DATETIME created_at
        DATETIME updated_at
        DATETIME deleted_at
    }
    post_like {
        BIGINT id PK
        BIGINT post_id FK
        CHAR actor_uuid
        VARCHAR actor_role
        DATETIME created_at
    }
    board ||--o{ post : "board_id"
    category ||--o{ post : "category_id"
    post_comment o|--o{ post_comment : "parent_comment_id"
    post ||--o{ post_comment : "post_id"
    post ||--o{ post_like : "post_id"
```

#### `svc_community.board`

게시판

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `name` | `VARCHAR(100)` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_board_uuid` | UNIQUE | `uuid` |
| `uk_board_name` | UNIQUE | `name` |

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_community.category`

글 카테고리

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `name` | `VARCHAR(100)` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_category_uuid` | UNIQUE | `uuid` |
| `uk_category_name` | UNIQUE | `name` |

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_community.comment_like`

댓글 좋아요 중계

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `comment_id` | `BIGINT` | NOT NULL | — | — |
| `actor_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_role` | `VARCHAR(20)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_comment_like` | UNIQUE | `comment_id`, `actor_uuid` |
| `idx_comment_like_actor` | INDEX | `actor_uuid`, `created_at` |

**외래키**

확인된 외래키가 없습니다.

#### `svc_community.follow`

팔로우 중계. 양쪽 모두 identity uuid

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `follower_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `following_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `follower_uuid`, `following_uuid` |
| `idx_follow_following` | INDEX | `following_uuid`, `created_at` |

**외래키**

모델에 명시된 외래키가 없습니다.

#### `svc_community.outbox`

community 트랜잭셔널 아웃박스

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

#### `svc_community.post`

게시글 본문과 작성 당시 스냅샷을 저장한다.

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `board_id` | `BIGINT` | NOT NULL | — | — |
| `category_id` | `BIGINT` | NOT NULL | — | — |
| `creation_snapshot` | `JSON` | NULL | `NULL` | 작성 당시 제목·본문·카테고리명 |
| `author_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `title` | `VARCHAR(200)` | NOT NULL | — | — |
| `content` | `TEXT` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `updated_at` | `DATETIME` | NULL | `NULL` | — |
| `deleted_at` | `DATETIME` | NULL | `NULL` | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_post_uuid` | UNIQUE | `uuid` |
| `idx_post_board_created` | INDEX | `board_id`, `created_at` |
| `idx_post_category_created` | INDEX | `category_id`, `created_at` |
| `idx_post_author_created` | INDEX | `author_uuid`, `created_at` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_post_board` | `board_id` | `svc_community.board` (`id`) | 미지정 / 미지정 | — |
| `fk_post_category` | `category_id` | `svc_community.category` (`id`) | 미지정 / 미지정 | — |

#### `svc_community.post_comment`

댓글. 작성자는 uuid 값

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `post_id` | `BIGINT` | NOT NULL | — | — |
| `parent_comment_id` | `BIGINT` | NULL | `NULL` | — |
| `author_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `depth` | `TINYINT` | NOT NULL | — | — |
| `content` | `VARCHAR(2000)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |
| `updated_at` | `DATETIME` | NULL | `NULL` | — |
| `deleted_at` | `DATETIME` | NULL | `NULL` | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_comment_uuid` | UNIQUE | `uuid` |
| `idx_comment_post_depth_created` | INDEX | `post_id`, `depth`, `created_at` |
| `idx_comment_author_created` | INDEX | `author_uuid`, `created_at` |
| `fk_comment_parent` | INDEX | `parent_comment_id` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_comment_parent` | `parent_comment_id` | `svc_community.post_comment` (`id`) | 미지정 / 미지정 | — |
| `fk_comment_post` | `post_id` | `svc_community.post` (`id`) | 미지정 / 미지정 | — |

#### `svc_community.post_like`

게시글 좋아요 중계

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `post_id` | `BIGINT` | NOT NULL | — | — |
| `actor_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_role` | `VARCHAR(20)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_post_like` | UNIQUE | `post_id`, `actor_uuid` |
| `idx_post_like_actor` | INDEX | `actor_uuid`, `created_at` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_post_like_post` | `post_id` | `svc_community.post` (`id`) | 미지정 / 미지정 | — |
