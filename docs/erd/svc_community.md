# svc_community ERD

[서비스별 ERD 목록](./)


## UUID 참조 기준

Board·Comment 설계에서 연관 대상을 식별하는 키는 대상의 고유한 `uuid`다. 숫자 `id`는 각 테이블의 내부 PK로만 사용한다. 같은 서비스가 소유한 테이블 사이의 외래키는 대상의 `UNIQUE uuid`를 참조한다. Board와 Comment는 제공된 배포 구성에서 `svc_community`를 공유한다. `post_comment.post_uuid`에는 Board의 `post.uuid`를 참조하는 물리 FK도 있다. 삭제·숨김 상태와 접근 권한은 Board의 계약으로 확인한다.

| 관계 | 신규 배포 DDL의 참조 컬럼 | 참조 대상 |
| --- | --- | --- |
| 게시글의 게시판 | `post.board_uuid` | `board.uuid` |
| 게시글의 카테고리 | `post.category_uuid` (선택) | `category.uuid` |
| 댓글의 원글 | `post_comment.post_uuid` | Board의 `post.uuid` |
| 답글의 부모 댓글 | `post_comment.parent_comment_uuid` | `post_comment.uuid` (최상위 댓글이면 NULL) |
| 게시글 좋아요의 대상 | `post_like.post_uuid` | `post.uuid` |
| 댓글 좋아요의 대상 | `comment_like.comment_uuid` | `post_comment.uuid` |

좋아요의 유일성은 대상 UUID와 `actor_uuid`의 조합으로 보장한다. 기존 데이터를 전환할 때는 원래 참조가 가리키던 행의 UUID를 옮겨 댓글 트리와 좋아요 관계를 보존한다.

## 테이블 구조

아래 커뮤니티 구조는 `deploy-db/deploy/mysql/init/01_write.sql`의 신규 DB 기준이다. 기존 DB용 `community_uuid_references.sql`은 숫자 참조가 있는 게시글·댓글·좋아요 테이블을 전환하고 내부 PK와 댓글의 부모 관계를 보존한다. [배포 파일 검토](../api/board-comment-todo.md#배포-파일-검토) · [전환 전 ERD](https://github.com/louie-kury/louie-kury-document/blob/aa7d532f7b1354120ba058f64220d44737f65dd6/docs/erd/svc_community.md)

컬럼 타입은 기본 타입으로 표시한다. 길이·NULL 허용·기본값과 복합 인덱스는 아래 상세 표를 따른다. 관계선은 공유 DB의 UUID 외래키를 나타낸다.

```mermaid
erDiagram
    board {
        BIGINT id PK
        CHAR uuid UK
        VARCHAR name
    }
    category {
        BIGINT id PK
        CHAR uuid UK
        VARCHAR name
    }
    member_nickname {
        CHAR member_uuid PK
        VARCHAR nickname
    }
    reaction_request {
        VARCHAR reaction_key PK
        VARCHAR request_id PK
        CHAR batch_id
    }
    comment_like {
        BIGINT id PK
        CHAR comment_uuid FK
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
        CHAR uuid UK
        CHAR board_uuid FK
        CHAR category_uuid FK
        CHAR author_uuid
        VARCHAR title
        TEXT content
        DATETIME created_at
        DATETIME updated_at
        DATETIME deleted_at
    }
    post_comment {
        BIGINT id PK
        CHAR uuid UK
        CHAR post_uuid FK
        CHAR parent_comment_uuid FK
        CHAR author_uuid
        TINYINT depth
        VARCHAR content
        DATETIME created_at
        DATETIME updated_at
        DATETIME deleted_at
    }
    post_like {
        BIGINT id PK
        CHAR post_uuid FK
        CHAR actor_uuid
        VARCHAR actor_role
        DATETIME created_at
    }
    board ||--o{ post : "board_uuid"
    category |o--o{ post : "category_uuid"
    post_comment o|--o{ post_comment : "parent_comment_uuid"
    post ||--o{ post_comment : "post_uuid"
    post_comment ||--o{ comment_like : "comment_uuid"
    post ||--o{ post_like : "post_uuid"
```

#### `svc_community.member_nickname`

게시글·댓글에 표시하는 닉네임은 `member_uuid CHAR(36)` 기본키로 조회한다. `nickname VARCHAR(50)`은 필수다.

#### `svc_community.reaction_request`

좋아요 배치에 사용할 수 있는 처리 기록이다. 기본키는 `(reaction_key, request_id)`이며 두 컬럼은 `VARCHAR(128)`로 대소문자를 구분한다. `batch_id CHAR(36)`는 필수이며 인덱스가 있다. API의 `requestUuid`는 저장 시 `request_id`에 매핑한다.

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
| `comment_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_role` | `VARCHAR(20)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_comment_like` | UNIQUE | `comment_uuid`, `actor_uuid` |
| `idx_comment_like_actor` | INDEX | `actor_uuid`, `created_at` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_comment_like_comment_uuid` | `comment_uuid` | `svc_community.post_comment` (`uuid`) | 미지정 / 미지정 | — |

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
| `board_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `category_uuid` | `CHAR(36)` | NULL | `NULL` | 카테고리를 지정하지 않은 게시글 |
| `creation_snapshot` | `JSON` | NULL | `NULL` | 작성 당시 제목·본문·카테고리명 |
| `author_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `author_profile` | `JSON` | NULL | — | — |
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
| `idx_post_board_created` | INDEX | `board_uuid`, `created_at` |
| `idx_post_category_created` | INDEX | `category_uuid`, `created_at` |
| `idx_post_author_created` | INDEX | `author_uuid`, `created_at` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_post_board_uuid` | `board_uuid` | `svc_community.board` (`uuid`) | 미지정 / 미지정 | — |
| `fk_post_category_uuid` | `category_uuid` | `svc_community.category` (`uuid`) | 미지정 / 미지정 | — |

#### `svc_community.post_comment`

댓글. 작성자는 uuid 값

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `uuid` | `CHAR(36)` | NOT NULL | — | — |
| `post_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `parent_comment_uuid` | `CHAR(36)` | NULL | `NULL` | — |
| `author_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `author_profile` | `JSON` | NULL | — | — |
| `creation_hash` | `CHAR(64)` | NULL | — | — |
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
| `idx_comment_post_depth_created` | INDEX | `post_uuid`, `depth`, `created_at` |
| `idx_comment_author_created` | INDEX | `author_uuid`, `created_at` |
| `fk_comment_parent` | INDEX | `parent_comment_uuid` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_comment_post` | `post_uuid` | `svc_community.post` (`uuid`) | 미지정 / 미지정 | 원글 존재 확인 |
| `fk_comment_parent` | `parent_comment_uuid` | `svc_community.post_comment` (`uuid`) | 미지정 / 미지정 | — |

`post_uuid`는 Board가 소유하는 `post.uuid`다. Comment가 저장한 UUID로 Board에 원글과 접근 권한을 확인한다.

#### `svc_community.post_like`

게시글 좋아요 중계

| 컬럼 | 타입 | NULL | 기본값 | 속성 / 주석 |
| --- | --- | --- | --- | --- |
| `id` | `BIGINT` | NOT NULL | — | AUTO_INCREMENT |
| `post_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_uuid` | `CHAR(36)` | NOT NULL | — | — |
| `actor_role` | `VARCHAR(20)` | NOT NULL | — | — |
| `created_at` | `DATETIME` | NOT NULL | — | — |

**인덱스**

| 이름 | 종류 | 컬럼 |
| --- | --- | --- |
| `PRIMARY` | PRIMARY KEY | `id` |
| `uk_post_like` | UNIQUE | `post_uuid`, `actor_uuid` |
| `idx_post_like_actor` | INDEX | `actor_uuid`, `created_at` |

**외래키**

| 이름 | 컬럼 | 참조 대상 | 삭제 / 수정 규칙 | 비고 |
| --- | --- | --- | --- | --- |
| `fk_post_like_post_uuid` | `post_uuid` | `svc_community.post` (`uuid`) | 미지정 / 미지정 | — |
