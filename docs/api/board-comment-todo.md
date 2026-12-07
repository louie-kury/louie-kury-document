# Board·Comment API 구현 현황과 배포 TODO

| 서비스 | 기존 경로 | 경로만 선언 | 신규 | 합계 |
| --- | ---: | ---: | ---: | ---: |
| board-service | 6 | 0 | 3 | 9 |
| comment-service | 0 | 2 | 7 | 9 |
| **합계** | **6** | **2** | **10** | **18** |

기존 경로 수에는 후속 연동이 필요한 API도 포함한다. Board의 9개는 게시글 7개와 게시판·카테고리 조회 2개다. [전체 계약](board-comment.md) · [상세 요청·응답](board-comment-contract-checklist.md)

## board-service

| 기능 | 메서드·경로 | 현재 구현과 남은 작업 |
| --- | --- | --- |
| [게시글 등록](post-todo.md#post-create) | `POST /posts` | 첨부 없는 글 등록 경로가 있다. 카테고리 입력·첨부 연결·중복 등록 방지는 보완 대상이다. |
| [게시글 목록 조회](post-todo.md#post-list) | `GET /posts` | 최신순·좋아요순 페이지 조회를 지원한다. 카테고리 필터와 응답의 반응 집계 필드는 후속 작업이다. |
| [게시글 상세 조회](post-todo.md#post-detail) | `GET /posts/{postUuid}` | 상세 조회 경로가 있다. 좋아요 수와 로그인별 반응은 보완 대상이다. |
| [게시글 수정](post-todo.md#post-edit) | `PATCH /posts/{postUuid}` | 작성자의 제목·본문 수정 경로가 있다. 첨부 교체·제거는 연동 대상이다. |
| [게시글 삭제](post-todo.md#post-delete) | `DELETE /posts/{postUuid}` | 작성자 소프트 삭제 경로가 있다. 삭제 후 공개 목록·상세·첨부 접근 차단을 확인한다. |
| [게시글 좋아요 등록](post-todo.md#like-add) | `PUT /posts/{postUuid}/like` | 신규. Kafka 기록을 확인한 뒤 접수하고 배치에서 회원별 좋아요를 반영한다. |
| [게시글 좋아요 취소](post-todo.md#like-remove) | `DELETE /posts/{postUuid}/like` | 신규. 취소에는 새 키를 발급하고 같은 취소의 재시도에는 같은 키를 사용한다. |
| 게시판 목록 | `GET /boards` | 구현. 공개 게시판의 UUID와 이름을 반환한다. |
| 카테고리 선택 목록 | `GET /boards/{boardUuid}/categories` | 신규. 게시판을 확인한 뒤 선택 가능한 카테고리를 반환한다. |

기본 경로는 `/board-service/api`다. 게시글 조회는 공개이고 등록·좋아요는 로그인이 필요하다. 수정·삭제는 작성자만 할 수 있다.

## comment-service

기본 경로는 `/comment-service/api`다.

### Kafka 처리 API · 2개

| 메서드·경로 | 상태 | 화면 요청 | 목표 응답 | 코드에서 확인한 동작 | 남은 작업 |
| --- | --- | --- | --- | --- | --- |
| `PUT /comments/{commentUuid}/like` | 신규 | 로그인, `Idempotency-Key`. 본문 없음 | 202 · `requestUuid`, `requestedLiked=true` | — | 등록 목표 상태를 Kafka에 기록한 뒤 202. 배치에서 `comment_like`와 집계 갱신 |
| `DELETE /comments/{commentUuid}/like` | 신규 | 로그인, `Idempotency-Key`. 본문 없음 | 202 · `requestUuid`, `requestedLiked=false` | — | 취소 목표 상태 접수 후 202. 중복 취소 제외 |

### 일반 API · 7개

| 메서드·경로 | 상태 | 화면 요청 | 목표 응답 | 코드에서 확인한 동작 | 남은 작업 |
| --- | --- | --- | --- | --- | --- |
| `GET /posts/{postUuid}/comments` | 경로만 | 공개. `sort=popular/latest` 중 하나, 페이지 | 200 · `Page<댓글>`(최상위만). 댓글 없음은 빈 페이지. 숨김·삭제된 원글은 404 | UUID 경로·페이지 입력 선언 | 컨트롤러가 `null` 반환. 원글 공개 여부 확인, 최상위 댓글 인기순·최신순 페이지 조회 연결 |
| `POST /posts/{postUuid}/comments` | 경로만 | 로그인, `Idempotency-Key`. `content`, 선택 `parentCommentUuid`. 작성자·깊이는 서버에서 결정 | 201 · 새 댓글 전체(`commentUuid`, `postUuid`, `parentCommentUuid`, `depth` 포함). 다른 글의 부모는 400, 최대 깊이 초과는 409 | UUID 경로·작성 DTO 선언 | 컨트롤러·저장 어댑터가 `null` 반환. 인증된 작성자, 같은 글의 부모 UUID·깊이 1~4 검증, 저장 후 201 |
| `GET /comments/{commentUuid}/replies` | 신규 | 로그인. 경로의 댓글을 부모로 지정, 페이지 | 200 · `Page<댓글>`(직계 답글만). 원글 접근 권한 적용 | — | 원글 접근 확인, 부모 UUID로 직계 답글 조회 |
| `PATCH /comments/{commentUuid}` | 신규 | 작성자. `content` | 200 · 수정된 댓글과 `updatedAt`. 하위 답글이 있으면 `409 COMMENT_HAS_REPLIES` | — | 작성자 본문 수정. 하위 답글이 있으면 409 |
| `DELETE /comments/{commentUuid}` | 신규 | 작성자. 본문 없음 | 204 · 본문 없음. 재조회 시 답글이 남으면 `deleted=true`, 원문·작성자 비노출. 답글이 없으면 목록에서 제외 | — | 작성자 삭제. 하위 답글이 있으면 자리 표시 유지 |
| `GET /me/comments` | 신규 | 로그인. `filter=authored/liked` 중 하나, 페이지 | 200 · 댓글·표시명·시각, `postUuid`·원글 미리보기를 담은 페이지. 좋아요 탭은 배치 반영 기준 | — | 내 댓글·좋아요 한 댓글을 원글 미리보기와 조회 |
| `GET /admin/hospital/comments` | 신규 | 병원관리자. 내용·작성자 검색 `q`, 페이지. 소속은 인증으로 결정 | 200 · 최신순 페이지와 총건수. 댓글·작성자·시각·내 병원 표시, 접근 가능한 원글의 `postUuid`와 미리보기 | — | 소속 병원 댓글과 접근 가능한 원글 미리보기 조회 |

댓글 엔티티에는 `post_uuid`·`parent_comment_uuid`·`author_uuid`가 있다. [댓글 컨트롤러](https://github.com/louie-kury/KGB-comment-service/blob/f84232f360ab73e38bffc59ccf68f73a61907121/src/main/java/com/louiekury/comment/adapter/in/web/controller/CommentController.java) · [저장 어댑터](https://github.com/louie-kury/KGB-comment-service/blob/f84232f360ab73e38bffc59ccf68f73a61907121/src/main/java/com/louiekury/comment/adapter/out/mysql/CommentRepositoryAdapter.java)

## 화면과 현행 계약의 차이

| 화면 근거 | 확인한 차이 | TODO·확인 기준 |
| --- | --- | --- |
| 글쓰기·수정 | 글 등록에는 제목과 본문이 필요하다. | 등록·수정 화면에 제목을 표시하고 작성자에게 편집을 허용한다. |
| 사용자 답글 작성 전후 `352:666`, `352:943`, 삭제 확인 `715:2979` | 실제 댓글 입력은 본문과 선택한 부모다. 현재 작성 VO에는 `authorUuid`와 `depth`까지 있고 컨트롤러는 null을 반환한다. | 두 필드를 외부 입력에서 제외한다. 작성자는 인증에서, 깊이는 부모에서 계산한다. 생성 결과만으로 새 답글을 그릴 수 있어야 한다. 하위 답글이 있으면 수정 시 `409 COMMENT_HAS_REPLIES`를 유지한다. [PRD COM-01](../prd.md#67-커뮤니티--com) |
| 내 댓글·병원 댓글 | 내 댓글·좋아요 한 댓글과 소속 병원의 댓글 목록에서 원글을 열 수 있다. | 각 댓글에 원글 UUID와 미리보기를 제공하고 접근 가능한 게시글 상세로 이동한다. |

## 배포 파일 검토

`deploy-db/deploy/docker-compose.yml`은 MySQL·Kafka와 초기화 파일을 연결한다. `deploy-service/deploy-service/docker-compose.yml`은 Board·Comment를 같은 `svc_community`에 연결한다. 두 Compose 모두 제공된 환경 설정으로 `docker compose config --quiet`를 통과했다. 아래 경로는 각 배포 디렉터리 기준이다.

| 대상 | 파일에서 확인한 상태 | 반영할 작업 |
| --- | --- | --- |
| 신규 DB와 Board 코드 | `mysql/init/01_write.sql`의 `post.board_uuid`·`category_uuid`와 두 좋아요 테이블의 대상 FK는 이미 UUID다. Board는 `post.board_uuid`와 `member_nickname.member_uuid`를 사용한다. 새 글의 `category_uuid`는 NULL이며 기존 값과 FK는 보존한다. | 기존 UUID 스키마에서 `post.category_uuid`가 `NOT NULL`이면 Board 배포 전에 `ALTER TABLE svc_community.post MODIFY COLUMN category_uuid CHAR(36) NULL;`을 적용한다. |
| 기존 DB 전환 | `mysql/migrations/community_uuid_references.sql`은 숫자 FK가 있는 `post`, `post_comment`, `post_like`, `comment_like`를 전환한다. Compose는 `mysql/init`만 초기화 경로에 마운트한다. | 기존 볼륨의 실제 컬럼·제약·적용 이력을 확인한다. 구형 스키마에서 쓰기 중지·백필·검증·호환 코드 전환을 조율한다. 기존 FK 이름과 `reaction_request` 유무도 확인한다. 마이그레이션은 기존 닉네임을 보존하고 종전 카테고리 시드 참조를 유효한 UUID로 바꾼다. |
| 댓글과 원글 | 두 서비스가 공유하는 DB에 `fk_comment_post`와 `fk_comment_parent`가 실제 선언돼 있다. | 댓글은 `postUuid`·`parentCommentUuid`로 연결한다. FK로 확인되지 않는 글의 삭제·숨김·접근 권한과 부모의 동일 게시글 여부는 서비스에서 검증한다. |
| Kafka 연결과 토픽 | DB Compose는 외부 리스너 `9092`와 내부 `kafka:9094`를 제공한다. `kafka/create-topics.sh`에는 커뮤니티 토픽이 없고 서비스 Compose의 Board·Comment에는 브로커 주소가 없다. | 두 앱에 Kafka 클라이언트와 외부 광고 주소에 맞는 bootstrap 설정(예: `SPRING_KAFKA_BOOTSTRAP_SERVERS=${DATA_SERVER_HOST}:9092`)을 연결한다. 게시글·댓글 좋아요를 처리할 토픽·키·컨슈머 그룹을 확정하고 생성 스크립트, 발행기, 배치 컨슈머에 반영한다. |
| 좋아요 관계와 중복 제거 | `post_like`·`comment_like`에 대상 UUID와 `actor_uuid`의 유일키가 있다. `reaction_request`의 PK는 `(reaction_key, request_id)`이고 `batch_id`가 필수다. | 같은 대상·사용자 명령을 순서대로 처리한다. `requestUuid`를 `request_id`에 매핑하고 중복 기록·관계·카운터를 한 트랜잭션으로 반영한 뒤 오프셋을 커밋한다. |
| 집계 저장·조회 | `mysql/init/02_read.sql`의 `vet_query.q_post`에는 게시글 좋아요·댓글 수가 있다. 댓글별 좋아요 카운터는 제공된 스키마에 없다. `04_grants.sql`은 업무 DB와 조회 모델 쓰기 권한을 구분한다. | 좋아요 관계와 함께 갱신할 카운터의 위치, `q_post` 동기화 및 쓰기 권한을 정한다. |
| 시드 데이터 | `mysql/init/03_seed.sql`의 카테고리 UUID는 `ca000000-…`이며 최상위 댓글은 `depth=0`이다. | API의 최상위 깊이 1·최대 4에 맞춰 시드와 기존 데이터의 깊이 기준을 정렬한다. |
