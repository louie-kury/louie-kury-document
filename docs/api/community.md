# 커뮤니티·신고

화면 기준 Board 9개(게시글 7개·게시판 2개)와 Comment 9개의 요청, 권한, 성공 상태와 Kafka 배치 규칙은 [Board·Comment API 명세](board-comment.md)를 따른다. 이 문서는 기존 경로의 상세 예시·개발 브랜치 대조와 신고·프로필 계약을 담는다.

**개발 기능별 API** — [Board](#board)는 게시판·게시글과 게시글 좋아요, [Comment](#comment)는 댓글·답글과 댓글 좋아요를 다룬다. 게시글·작성자·댓글 신고는 `moderation-service`, 작성자 프로필 조회는 `member-service`를 사용한다. [신고·프로필 API](#신고프로필-api) · [팔로우·팔로잉 명세](follow.md)

**우선 개발.** PRD `COM-01·COM-02`, `NTF-01`, `MED-01`, `D08`, 요구사항정의서 C90:H103 기준. 게시글·댓글·반응·신고는 MySQL, 작성자 프로필은 MongoDB에서 조회한다.

[공통 계약](README.md#공통-계약)을 함께 적용한다. 아래 경로·필드·오류 코드는 API 설계 초안이며 미정 정책은 마지막 절에서 추적한다.

## 데이터 모델

| 모델 | 필드 |
| --- | --- |
| Author | `memberUuid:UUID 문자열`, `nickname:string`, `profileMedia:MediaRef 또는 null` |
| Board | `boardUuid:UUID 문자열`, `name:string` |
| Category | `categoryUuid:UUID 문자열`, `name:string` |
| PostWrite | `boardUuid:UUID 문자열`, `categoryUuid:UUID 문자열`, `title:string`, `content:string`, `mediaUuids?:UUID 문자열[]` (첨부 전송 제안) |
| PostSummary | `postUuid:UUID 문자열`, `boardUuid:UUID 문자열`, `category:Category`, `title:string`, `author:Author`, `likeCount:integer`, `commentCount:integer`, `likedByMe:boolean 또는 null`, `createdAt:timestamp`, `updatedAt:timestamp 또는 null` |
| PostDetail | PostSummary + `content:string`, `media:MediaRef[]` |
| Comment | `commentUuid:UUID 문자열`, `postUuid:UUID 문자열`, `parentCommentUuid:UUID 문자열 또는 null`, `depth:integer`, `author:Author 또는 null`, `content:string 또는 null`, `deleted:boolean`, `likeCount:integer`, `replyCount:integer`, `likedByMe:boolean 또는 null`, `createdAt:timestamp`, `updatedAt:timestamp 또는 null` |
| ReactionAccepted | `requestUuid:UUID 문자열`, `requestedLiked:boolean` (Kafka에 접수한 목표 상태) |
| ReportReason | `reasonCode:string`, `name:string` |
| ReportWrite | `targetType:POST\|COMMENT\|MEMBER`, `targetId:UUID`, `reasonCode:string`, `content:string`, `postUuid?:UUID` (MEMBER의 선택 근거 글), `contextPostId?:null` (호환 필드) |
| ReportReceipt | `reportId:string`, `receivedAt:timestamp` |
| ReportHistory | 공통 필드 `reportId:UUID`, `targetType`, `targetId:UUID`, `targetDeleted:boolean`, `reasonCode:string`, `reasonName:string`, `content:string`, `status`, `receivedAt:timestamp`. POST는 `contextPostId:null`, COMMENT는 `postUuid:UUID`, MEMBER는 근거 글이 있을 때 `postUuid:UUID`를 반환한다. |

Board·Comment 경로와 DTO는 `boardUuid`, `categoryUuid`, `postUuid`, `commentUuid`, `parentCommentUuid`, `memberUuid` 등 리소스별 UUID 문자열을 사용한다. 연관 대상을 조회하고 연결할 때는 대상의 고유한 `uuid`를 사용한다. 예를 들어 글 작성 시 `boardUuid`는 `board.uuid`, `categoryUuid`는 `category.uuid`로 찾는다. 숫자 PK를 전달하거나 UUID 조회 실패 후 숫자 PK로 재조회하는 방식은 지원하지 않는다. [커뮤니티 ERD의 UUID 참조 기준](../erd/svc_community.md#uuid-참조-기준)

게시글의 `postUuid`를 댓글 경로의 `{postUuid}`에 그대로 전달한다. 답글 작성 시 `parentCommentUuid`로 부모 댓글의 `uuid`를 찾고, 부모가 참조하는 게시글 UUID와 경로의 `postUuid`가 같은지 확인한다. 게시글·댓글 좋아요도 대상 UUID로 찾는다.

첫 버전에는 게시판이 하나다. 글 작성에는 게시판·카테고리·제목·본문이 필요하고 첨부는 선택이다. 제목·본문의 입력 한도 등 세부 검증은 D08에서 정한다. 공개 목록·상세·최상위 댓글 조회에서 토큰을 생략하면 `likedByMe: null`, 유효한 토큰을 보내면 마지막 배치에서 반영된 회원의 좋아요 여부를 반환한다. 사용자별 응답은 공유 캐시에 저장하지 않는다. [PRD COM-01](../prd.md#67-커뮤니티--com)

신고 저장 구조는 사용자 제공 SQL의 [신고 ERD](../erd/svc_moderation.md)를 따른다. `report`는 신고자·대상 UUID 및 유형, 본문·상태·검토 정보를 기록하고, `report_reason_pick`은 신고와 사유를 FK로 연결하며 같은 조합의 중복을 제한한다. `report_reason`의 `(target_type, code)`는 UNIQUE다. 신고 대상·신고자·검토자에는 다른 서비스의 FK가 없으며 `q_report.reason_codes`는 표시용이다. API `reportId`는 `report.uuid`를 사용하고 내부 관계는 숫자 `id`를 사용한다. 조회 모델의 동기화 방식은 미정이다.

신고 본문은 `VARCHAR(2000) NOT NULL`이다. 구현은 유니코드 코드 포인트 기준 1~2,000자를 받고 공백만 있는 입력은 거부하며 원문을 저장한다. 공개 `MEMBER` 신규 신고는 DB에서 `CAREGIVER`로 저장하고, 사유는 공통 `MEMBER` 코드에서 조회한다. 원글 UUID와 중복 방지 제약은 [신고 ERD](../erd/svc_moderation.md)를 참고한다.

<a id="엔드포인트"></a>

## Board

Gateway 기본 경로는 `/board-service/api`다. 아래는 공용 명세 9개를 2026-12-06 기준 Board·Gateway의 `dev` 코드와 대조한 결과다. [게시판 컨트롤러](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/board/adapter/in/web/BoardController.java) · [게시글 컨트롤러](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/post/adapter/in/web/PostController.java)

| 기능 | 메서드 | 경로 | 명세상 권한 | 개발 브랜치 상태 |
| --- | --- | --- | --- | --- |
| 게시판 목록 조회 | GET | `/boards` | 공개 | 구현. 응답 식별자 필드는 `uuid` |
| 게시판 카테고리 조회 | GET | `/boards/{boardUuid}/categories` | 공개 | 컨트롤러 없음. Gateway는 인증 요구 |
| 게시글 목록 조회 | GET | `/posts` | 공개 | 구현. `boardUuid` 쿼리 필수 |
| 게시글 상세 조회 | GET | `/posts/{postUuid}` | 공개 | 구현 |
| 게시글 작성 | POST | `/posts` | 로그인 | 구현. 첨부 없는 글만 허용 |
| 게시글 수정 | PATCH | `/posts/{postUuid}` | 작성자 | 구현. 제목·본문만 변경 가능 |
| 게시글 삭제 | DELETE | `/posts/{postUuid}` | 작성자 | 구현. 소프트 삭제 |
| 게시글 좋아요 등록 | PUT | `/posts/{postUuid}/like` | 로그인 | 컨트롤러 없음 |
| 게시글 좋아요 취소 | DELETE | `/posts/{postUuid}/like` | 로그인 | 컨트롤러 없음 |

공용 명세의 9개와 별도로 Board 컨트롤러에는 게시판 생성 `POST /boards`, 이름 수정 `PATCH /boards/{uuid}`, 삭제 `DELETE /boards/{uuid}`가 있다. 아래 예시는 UUID 필드명을 통일한 목표 계약이다. 개발 브랜치의 게시판 목록은 `data[].uuid`를 반환하며, 목표 계약에서는 같은 값을 `data[].boardUuid`로 반환한다. 게시글 요청·응답 DTO도 목표 필드명에 맞춰야 한다. 게시글 응답에는 아직 `likeCount`, `commentCount`, `likedByMe`가 없다. [게시판 응답](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/board/adapter/in/web/vo/BoardResponseVo.java) · [게시글 응답](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/post/adapter/in/web/vo/PostSummaryResponseVo.java)

### `GET /board-service/api/boards`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/boards` | `GET /api/boards` | 공개 | 없음 | `Board[]` / 200 | 공통 오류 |

요청 예시:

```http
GET /board-service/api/boards HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": [
    {
      "boardUuid": "bd000000-0000-4000-8000-000000000001",
      "name": "자유게시판"
    }
  ]
}
```

### `GET /board-service/api/boards/{boardUuid}/categories`

카테고리가 아직 사용되지 않았어도 첫 글 작성 화면에서 선택할 수 있어야 한다. 현재 ERD의 카테고리는 게시판과 직접 연결되지 않는다. 초기 단일 게시판에서는 존재하는 게시판인지 확인한 뒤 공통 카테고리를 반환하는 안을 제안한다. 게시판이 여러 개가 될 때의 배정 방식은 별도 결정 사항이다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/boards/{boardUuid}/categories` | `GET /api/boards/{boardUuid}/categories` | 공개 설계 · 개발 Gateway는 로그인 | 경로 boardUuid | `Category[]` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/boards/bd000000-0000-4000-8000-000000000001/categories HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": [
    {
      "categoryUuid": "ca000000-0000-4000-8000-000000000001",
      "name": "일상"
    }
  ]
}
```

### `GET /board-service/api/posts`

목록은 `sort=latest`(기본) 또는 `sort=popular`를 받는 계약이다. `popular`는 반영된 좋아요 수, 동률이면 작성 시각과 내부 ID 내림차순이다. 지원하지 않는 정렬값은 400이다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/posts` | `GET /api/posts` | 공개 | `boardUuid,categoryUuid?,q?,authorUuid?,page,size,sort?` | `Page<PostSummary>` / 200 | 400 INVALID_FILTER, 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/posts?boardUuid=bd000000-0000-4000-8000-000000000001&page=0&size=20 HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": {
    "content": [],
    "page": 0,
    "size": 20,
    "totalElements": 0,
    "totalPages": 0,
    "hasNext": false
  }
}
```

### `GET /board-service/api/posts/{postUuid}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/posts/{postUuid}` | `GET /api/posts/{postUuid}` | 공개 | 경로 postUuid | `PostDetail` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": {
    "postUuid": "550e8400-e29b-41d4-a716-446655440001",
    "boardUuid": "bd000000-0000-4000-8000-000000000001",
    "category": {
      "categoryUuid": "ca000000-0000-4000-8000-000000000001",
      "name": "일상"
    },
    "title": "안녕하세요",
    "author": {
      "memberUuid": "ae000000-0000-4000-8000-000000000001",
      "nickname": "루이집사",
      "profileMedia": null
    },
    "likeCount": 0,
    "commentCount": 0,
    "likedByMe": null,
    "createdAt": "2026-11-19T10:00:00+09:00",
    "updatedAt": null,
    "content": "반갑습니다.",
    "media": []
  }
}
```

### `POST /board-service/api/posts`

> 아래는 첨부 없는 글의 요청·응답 예시다. 첨부 글은 저장 버튼 이후 업로드 → 비공개 임시 글 저장 → 첨부 연결 → 공개 순서를 따른다. 파일 전송과 재시도에 사용할 계약은 [첨부 저장과 재시도 제안](#첨부-저장과-재시도-제안)을 참고한다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `POST /board-service/api/posts` | `POST /api/posts` | 필수 | JSON `PostWrite`, 글 단위 `Idempotency-Key` | 공개 완료 `PostDetail` / 201 | 400 VALIDATION_ERROR, 409 MEDIA_NOT_READY·IDEMPOTENCY_CONFLICT, 422 ATTACHMENT_LIMIT_EXCEEDED |

요청 예시:

```http
POST /board-service/api/posts HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "boardUuid": "bd000000-0000-4000-8000-000000000001",
  "categoryUuid": "ca000000-0000-4000-8000-000000000001",
  "title": "안녕하세요",
  "content": "반갑습니다.",
  "mediaUuids": []
}
```

응답 예시 (`201`):

```json
{
  "data": {
    "postUuid": "550e8400-e29b-41d4-a716-446655440001",
    "boardUuid": "bd000000-0000-4000-8000-000000000001",
    "category": {
      "categoryUuid": "ca000000-0000-4000-8000-000000000001",
      "name": "일상"
    },
    "title": "안녕하세요",
    "author": {
      "memberUuid": "ae000000-0000-4000-8000-000000000001",
      "nickname": "루이집사",
      "profileMedia": null
    },
    "likeCount": 0,
    "commentCount": 0,
    "likedByMe": false,
    "createdAt": "2026-11-19T10:00:00+09:00",
    "updatedAt": null,
    "content": "반갑습니다.",
    "media": []
  }
}
```

### `PATCH /board-service/api/posts/{postUuid}`

개발 브랜치는 제목·본문 수정을 지원한다. 아래의 `mediaUuids`는 첨부 수정 설계안이며, 개발 브랜치의 기존 첨부 필드로 빈 배열을 포함해 목록을 전달하면 검증 오류가 발생한다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PATCH /board-service/api/posts/{postUuid}` | `PATCH /api/posts/{postUuid}` | 필수·작성자 | JSON `title?,content?,mediaUuids?` | `PostDetail` / 200 | 400 EMPTY_UPDATE, 404 NOT_FOUND, 422 ATTACHMENT_LIMIT_EXCEEDED |

요청 예시:

```http
PATCH /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
Authorization: Bearer <액세스 토큰>
Content-Type: application/json

{
  "title": "수정한 제목"
}
```

응답 예시 (`200`):

```json
{
  "data": {
    "postUuid": "550e8400-e29b-41d4-a716-446655440001",
    "boardUuid": "bd000000-0000-4000-8000-000000000001",
    "category": {
      "categoryUuid": "ca000000-0000-4000-8000-000000000001",
      "name": "일상"
    },
    "title": "수정한 제목",
    "author": {
      "memberUuid": "ae000000-0000-4000-8000-000000000001",
      "nickname": "루이집사",
      "profileMedia": null
    },
    "likeCount": 0,
    "commentCount": 0,
    "likedByMe": false,
    "createdAt": "2026-11-19T10:00:00+09:00",
    "updatedAt": "2026-11-19T10:05:00+09:00",
    "content": "반갑습니다.",
    "media": []
  }
}
```

### `DELETE /board-service/api/posts/{postUuid}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/posts/{postUuid}` | `DELETE /api/posts/{postUuid}` | 필수·작성자 | 경로 postUuid | 본문 없음 / 204 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답: `204`, 본문 없음.

### `PUT /board-service/api/posts/{postUuid}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PUT /board-service/api/posts/{postUuid}/like` | `PUT /api/posts/{postUuid}/like` | 필수 | `Idempotency-Key` 헤더, 본문 없음 | `ReactionAccepted` / 202 | 400 VALIDATION_ERROR, 401 UNAUTHORIZED, 404 NOT_FOUND, 503 SERVICE_UNAVAILABLE |

요청 예시:

```http
PUT /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea350
```

응답 예시 (`202`):

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea350",
    "requestedLiked": true
  }
}
```

### `DELETE /board-service/api/posts/{postUuid}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/posts/{postUuid}/like` | `DELETE /api/posts/{postUuid}/like` | 필수 | `Idempotency-Key` 헤더, 본문 없음 | `ReactionAccepted` / 202 | 400 VALIDATION_ERROR, 401 UNAUTHORIZED, 404 NOT_FOUND, 503 SERVICE_UNAVAILABLE |

요청 예시:

```http
DELETE /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea351
```

응답 예시 (`202`):

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea351",
    "requestedLiked": false
  }
}
```

## Comment

Gateway 기본 경로는 `/comment-service/api`다. 아래는 2026-12-06 기준 Comment·Gateway의 `dev` 코드를 대조한 결과다. 댓글 조회·작성 메서드는 둘 다 `null`을 반환한다. 아래의 성공 응답과 처리 규칙은 기능 구현 시 충족할 명세다. [댓글 컨트롤러](https://github.com/louie-kury/KGB-comment-service/blob/f84232f360ab73e38bffc59ccf68f73a61907121/src/main/java/com/louiekury/comment/adapter/in/web/controller/CommentController.java) · [Gateway 라우트](https://github.com/louie-kury/gateway/blob/dcd288c5f6dd0b3cb9b089ef6ca5cdeaa2f224be/src/main/resources/application.yaml#L63-L66) · [Gateway 인증 조건](https://github.com/louie-kury/gateway/blob/dcd288c5f6dd0b3cb9b089ef6ca5cdeaa2f224be/src/main/java/com/example/gateway/adapter/in/web/AccessIdentityGatewayFilter.java#L157-L173)

| 기능 | 메서드 | 경로 | 명세상 권한 | 개발 브랜치 상태 |
| --- | --- | --- | --- | --- |
| 게시글의 최상위 댓글 조회 | GET | `/posts/{postUuid}/comments` | 공개 | 경로만 선언. Gateway는 인증 요구 |
| 댓글의 직계 답글 조회 | GET | `/comments/{commentUuid}/replies` | 로그인 | 설계안. 컨트롤러 없음 |
| 댓글·답글 작성 | POST | `/posts/{postUuid}/comments` | 로그인 | 경로만 선언 |
| 댓글·답글 수정 | PATCH | `/comments/{commentUuid}` | 작성자 | 설계안. 컨트롤러 없음 |
| 댓글·답글 삭제 | DELETE | `/comments/{commentUuid}` | 작성자 | 설계안. 컨트롤러 없음 |
| 댓글·답글 좋아요 등록 | PUT | `/comments/{commentUuid}/like` | 로그인 | 설계안. 컨트롤러 없음 |
| 댓글·답글 좋아요 취소 | DELETE | `/comments/{commentUuid}/like` | 로그인 | 설계안. 컨트롤러 없음 |

공용 작성 초안은 본문 `content`와 선택 필드 `parentCommentUuid`를 받는다. 작성자는 인증 정보에서, 깊이는 같은 글에 속한 부모 댓글에서 서버가 결정한다. 개발 브랜치의 요청 객체도 `parentCommentUuid`를 사용한다. 제품 정책은 최상위 댓글을 포함해 4단계까지 허용한다. 하위 답글이 있으면 부모 댓글의 수정을 거부하고, 삭제 시 답글과 삭제 표시를 유지한다. [댓글 작성 요청 객체](https://github.com/louie-kury/KGB-comment-service/blob/f84232f360ab73e38bffc59ccf68f73a61907121/src/main/java/com/louiekury/comment/adapter/in/web/vo/CreateCommentRequestVo.java) · [PRD COM-01](../prd.md#67-커뮤니티--com)

### `GET /comment-service/api/posts/{postUuid}/comments`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /comment-service/api/posts/{postUuid}/comments` | `GET /api/posts/{postUuid}/comments` | 공개 설계 · 개발 Gateway는 로그인 | `page,size` 최상위만 | `Page<Comment>` / 200 | 404 NOT_FOUND |

비회원 요청 예시 (제품 명세):

```http
GET /comment-service/api/posts/550e8400-e29b-41d4-a716-446655440001/comments?page=0&size=20 HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": {
    "content": [],
    "page": 0,
    "size": 20,
    "totalElements": 0,
    "totalPages": 0,
    "hasNext": false
  }
}
```

### `GET /comment-service/api/comments/{commentUuid}/replies`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /comment-service/api/comments/{commentUuid}/replies` | `GET /api/comments/{commentUuid}/replies` | 필수 | `page,size` 직계 답글 | `Page<Comment>` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/replies?page=0&size=20 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "content": [],
    "page": 0,
    "size": 20,
    "totalElements": 0,
    "totalPages": 0,
    "hasNext": false
  }
}
```

### `POST /comment-service/api/posts/{postUuid}/comments`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `POST /comment-service/api/posts/{postUuid}/comments` | `POST /api/posts/{postUuid}/comments` | 필수 | JSON `content:string,parentCommentUuid?:UUID 문자열` | `Comment` / 201 | 400 INVALID_PARENT, 409 COMMENT_DEPTH_EXCEEDED, 404 NOT_FOUND |

아래는 최상위 댓글의 예시다. 이 댓글에 답글을 쓸 때는 같은 글 경로에 `{"content":"답글입니다","parentCommentUuid":"cc000000-0000-4000-8000-000000000001"}`을 보낸다. 성공 응답은 새 `commentUuid`, 지정한 `parentCommentUuid`와 `depth: 2`를 반환한다. 부모가 다른 글에 있으면 `400 INVALID_PARENT`, 이미 4단계면 `409 COMMENT_DEPTH_EXCEEDED`다.

요청 예시:

```http
POST /comment-service/api/posts/550e8400-e29b-41d4-a716-446655440001/comments HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "content": "안녕하세요"
}
```

응답 예시 (`201`):

```json
{
  "data": {
    "commentUuid": "cc000000-0000-4000-8000-000000000001",
    "postUuid": "550e8400-e29b-41d4-a716-446655440001",
    "parentCommentUuid": null,
    "depth": 1,
    "author": {
      "memberUuid": "ae000000-0000-4000-8000-000000000001",
      "nickname": "루이집사",
      "profileMedia": null
    },
    "content": "안녕하세요",
    "deleted": false,
    "likeCount": 0,
    "replyCount": 0,
    "likedByMe": false,
    "createdAt": "2026-11-19T10:00:00+09:00",
    "updatedAt": null
  }
}
```

### `PATCH /comment-service/api/comments/{commentUuid}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PATCH /comment-service/api/comments/{commentUuid}` | `PATCH /api/comments/{commentUuid}` | 필수·작성자 | JSON `content:string` | `Comment` / 200 | 404 NOT_FOUND, 409 COMMENT_HAS_REPLIES |

요청 예시:

```http
PATCH /comment-service/api/comments/cc000000-0000-4000-8000-000000000001 HTTP/1.1
Authorization: Bearer <액세스 토큰>
Content-Type: application/json

{
  "content": "수정한 댓글"
}
```

응답 예시 (`200`):

```json
{
  "data": {
    "commentUuid": "cc000000-0000-4000-8000-000000000001",
    "postUuid": "550e8400-e29b-41d4-a716-446655440001",
    "parentCommentUuid": null,
    "depth": 1,
    "author": {
      "memberUuid": "ae000000-0000-4000-8000-000000000001",
      "nickname": "루이집사",
      "profileMedia": null
    },
    "content": "수정한 댓글",
    "deleted": false,
    "likeCount": 0,
    "replyCount": 0,
    "likedByMe": false,
    "createdAt": "2026-11-19T10:00:00+09:00",
    "updatedAt": "2026-11-19T10:05:00+09:00"
  }
}
```

### `DELETE /comment-service/api/comments/{commentUuid}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /comment-service/api/comments/{commentUuid}` | `DELETE /api/comments/{commentUuid}` | 필수·작성자 | 경로 commentUuid | 본문 없음 / 204 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /comment-service/api/comments/cc000000-0000-4000-8000-000000000001 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답: `204`, 본문 없음.

### `PUT /comment-service/api/comments/{commentUuid}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PUT /comment-service/api/comments/{commentUuid}/like` | `PUT /api/comments/{commentUuid}/like` | 필수 | `Idempotency-Key` 헤더, 본문 없음 | `ReactionAccepted` / 202 | 400 VALIDATION_ERROR, 401 UNAUTHORIZED, 404 NOT_FOUND, 503 SERVICE_UNAVAILABLE |

요청 예시:

```http
PUT /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea352
```

응답 예시 (`202`):

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea352",
    "requestedLiked": true
  }
}
```

### `DELETE /comment-service/api/comments/{commentUuid}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /comment-service/api/comments/{commentUuid}/like` | `DELETE /api/comments/{commentUuid}/like` | 필수 | `Idempotency-Key` 헤더, 본문 없음 | `ReactionAccepted` / 202 | 400 VALIDATION_ERROR, 401 UNAUTHORIZED, 404 NOT_FOUND, 503 SERVICE_UNAVAILABLE |

요청 예시:

```http
DELETE /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea353
```

응답 예시 (`202`):

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea353",
    "requestedLiked": false
  }
}
```

## 신고·프로필 API

### `GET /moderation-service/api/report-reasons`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /moderation-service/api/report-reasons` | `GET /api/report-reasons` | 필수 | `targetType:POST 또는 COMMENT 또는 MEMBER` | `ReportReason[]` / 200 | 400 INVALID_TARGET_TYPE |

요청 예시:

```http
GET /moderation-service/api/report-reasons?targetType=POST HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": [
    {
      "reasonCode": "SPAM",
      "name": "광고·도배"
    }
  ]
}
```

### `POST /moderation-service/api/reports`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `POST /moderation-service/api/reports` | `POST /api/reports` | 필수 | `Idempotency-Key` 필수, JSON `ReportWrite` | `ReportReceipt` / 201 | 400 `VALIDATION_ERROR`·`INVALID_REPORT_REASON`·`SELF_REPORT_NOT_ALLOWED`, 404 `NOT_FOUND`·`MEMBER_NOT_FOUND`·`MEMBER_WITHDRAWN`, 409 `REPORT_ALREADY_EXISTS`·`IDEMPOTENCY_CONFLICT`, 415 `VALIDATION_ERROR`, 503 `SERVICE_UNAVAILABLE` |

요청 예시:

```http
POST /moderation-service/api/reports HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "targetType": "POST",
  "targetId": "550e8400-e29b-41d4-a716-446655440001",
  "reasonCode": "ABUSE",
  "content": "신고 내용"
}
```

회원 신고와 댓글·대댓글 신고 요청 본문 예시입니다. 회원 신고에 근거 글이 없으면 `postUuid`를 생략합니다.

```json
{
  "targetType": "MEMBER",
  "targetId": "550e8400-e29b-41d4-a716-446655440003",
  "postUuid": "550e8400-e29b-41d4-a716-446655440001",
  "reasonCode": "ABUSE",
  "content": "작성자 신고 내용"
}
```

```json
{
  "targetType": "COMMENT",
  "targetId": "550e8400-e29b-41d4-a716-446655440004",
  "reasonCode": "ABUSE",
  "content": "댓글 신고 내용"
}
```

- 탈퇴 회원은 404 `MEMBER_WITHDRAWN`, 정지·미존재 회원은 404 `MEMBER_NOT_FOUND`다. 대상 글·댓글 또는 접근 가능한 원글을 찾을 수 없으면 404 `NOT_FOUND`다.
- 본문이 있는데 Content-Type이 없거나 지원되지 않으면 415 `VALIDATION_ERROR`다. 대상 서비스 조회 장애나 해석할 수 없는 응답은 503 `SERVICE_UNAVAILABLE`이다.

응답 예시 (`201`):

```json
{
  "data": {
    "reportId": "550e8400-e29b-41d4-a716-446655440002",
    "receivedAt": "2026-11-19T10:00:00+09:00"
  }
}
```

### `GET /moderation-service/api/reports/me`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /moderation-service/api/reports/me` | `GET /api/reports/me` | 필수 | `page?,size?,status?,targetType?` | `Page<ReportHistory>` / 200 | 400 VALIDATION_ERROR |

요청 예시:

```http
GET /moderation-service/api/reports/me?page=0&size=10&status=IN_PROGRESS&targetType=POST HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "content": [{
      "reportId": "550e8400-e29b-41d4-a716-446655440002",
      "targetType": "POST",
      "targetId": "550e8400-e29b-41d4-a716-446655440001",
      "targetDeleted": false,
      "contextPostId": null,
      "reasonCode": "ABUSE",
      "reasonName": "욕설·비방",
      "content": "신고 내용",
      "status": "IN_PROGRESS",
      "receivedAt": "2026-11-19T10:00:00+09:00"
    }],
    "page": 0,
    "size": 10,
    "totalElements": 1,
    "totalPages": 1,
    "hasNext": false
  }
}
```

위 예시는 `POST` 항목이다. `COMMENT`의 경우 `targetId`는 댓글 UUID이고 `contextPostId` 대신 `postUuid`에 원글 UUID가 들어간다. `MEMBER`의 `targetId`는 계정 UUID이며, 근거 글이 있는 항목에는 `postUuid`가 들어가고 근거 글이 없으면 해당 필드를 생략한다.

### `GET /member-service/api/members/{memberId}/profile`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /member-service/api/members/{memberId}/profile` | `GET /api/members/{memberId}/profile` | 필수 | 경로 memberId | `{memberId,nickname,profileMedia}` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /member-service/api/members/ae000000-0000-4000-8000-000000000002/profile HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "memberId": "ae000000-0000-4000-8000-000000000002",
    "nickname": "루이집사",
    "profileMedia": null
  }
}
```


## 처리 규칙

### 첨부 저장과 재시도 제안

첨부 연결을 끝낸 글만 공개한다. 연결 결과가 불명확하면 작성자는 같은 키와 입력으로 게시글 등록을 재시도한다. [미디어 ADR](../adr/2026-11-26-media-service-boundary.md) · [미디어 API](media.md#엔드포인트)

| 단계 | 제안하는 요청과 결과 |
| --- | --- |
| 파일 업로드 | 저장을 누르면 파일별로 `POST /media-service/api/media`에 `file`, `usage=POST_ATTACHMENT`를 보낸다. 파일별 `Idempotency-Key`를 제안한다. 응답 유실 후 같은 키·같은 파일을 보내면 기존 `mediaId`를 반환하고, 같은 키에 다른 파일이면 409다. 성공을 확인한 파일은 다시 전송하지 않는다. |
| 글 저장·공개 | `POST /board-service/api/posts`에 글 단위 `Idempotency-Key`와 사용자가 정한 순서의 `mediaUuids`를 보낸다. Board가 비공개 글을 저장하고 Media에서 본인 업로드·완료·유형·개수·단일 사용처를 확인해 모두 연결한 후 `201 PostDetail`을 반환한다. 부분 성공한 글은 공개 목록·상세에 노출하지 않는다. |
| 응답 유실·연결 실패 | 같은 키·입력으로 `POST /board-service/api/posts`를 재시도해 진행하던 저장을 재개하거나 이미 공개한 글을 반환한다. 같은 키의 다른 입력은 409다. 미완료 파일은 미디어 보관 정책을 따른다. |
| 첨부 교체·제거 | `PATCH /board-service/api/posts/{postUuid}`의 `mediaUuids` 생략은 유지, 빈 배열은 모두 제거, 배열은 최종 표시 순서를 뜻한다. 변경이 완료될 때까지 기존 글·첨부를 계속 제공하고, 결과가 불명확하면 기존 연결과 새 파일을 보호한다. |

### 서비스 간 필요한 계약

| 호출 방향 | 필요한 입력·결과와 남은 결정 |
| --- | --- |
| Media → Board | 파일 조회 시 게시글 상세 조회로 현재 공개·삭제·숨김 상태와 요청자의 접근 가능 여부를 확인한다. 확인 실패와 권한 거절을 구분한다. |
| Comment → Board | 댓글·답글을 읽거나 변경할 때 원글에 접근할 수 있는지 확인한다. 최상위 댓글 작성 시에는 알림에 필요한 원글 작성자 UUID도 얻는다. 게시글 상세 조회 계약을 재사용한다. 원글이 삭제·숨김이면 댓글에도 접근할 수 없고, Board 장애는 빈 댓글 목록으로 처리하지 않는다. |
| Moderation → Comment | 댓글·답글 신고 입력에는 대상 댓글 UUID만 있다. 댓글 목록을 순회하지 않고 해당 댓글의 원글 UUID·작성자 UUID·접근 가능 여부를 확인할 조회 계약이 필요하다. 서비스 인증과 신고자의 접근 문맥을 사용하는 `GET /internal/comments/{commentUuid}/context`를 제안한다. 타인에게 공개할 수 없는 원본을 반환하지 않고, 원본 부재·접근 거절과 확인 장애를 구분한다. 게시글·작성자 신고는 Board가 가진 원글과 작성자 관계를 확인한다. [PRD COM-02](../prd.md#67-커뮤니티--com) |
| Board → Media | 비공개 글과 업로드 파일을 글 단위 작업 UUID로 연결한다. 같은 작업의 재호출은 같은 글·파일 연결 결과를 반환해야 한다. 연결 결과 확인, 교체 확정, 만료 정리 요청의 내부 전송 계약은 아직 미정이다. |

### 댓글 수와 삭제 표시 제안

게시글의 `commentCount`는 표시 가능한 실제 댓글·답글 수, 댓글의 `replyCount`는 답글 목록에서 펼칠 수 있는 직계 항목 수로 정의하는 안이다. 삭제됐지만 살아 있는 자손을 연결하는 자리 표시는 `commentCount`에서 빼고 직계 목록의 `replyCount`와 페이지 항목 수에는 포함한다. 마지막 자손도 삭제되면 빈 자리 표시는 상위로 올라가며 제거한다. 예를 들어 부모 한 개와 답글 한 개에서 부모만 삭제하면 게시글 댓글 수는 1이고, 부모 자리 표시의 답글 수도 1이다. Comment가 집계의 기준이며 Board에서 목록·상세에 반영하는 방식은 별도로 합의한다.

같은 부모의 댓글·답글 페이지는 `createdAt` 오름차순, 동률이면 `commentUuid` 오름차순으로 정렬하는 안이다. 조회 중 등록·삭제가 발생하면 다음 조회의 수와 목록이 달라질 수 있다. 삭제 자리 표시는 `deleted: true`, `author: null`, `content: null`로 반환하고 기존 답글을 조회할 수 있게 한다.

### 공통 처리 규칙

- 공개 게시글의 목록·상세·미디어·최상위 댓글은 비회원 열람이 가능하다. 글쓰기·좋아요·답글 조회·신고는 인증이 필요하다. 프런트의 로그인 안내와 서버의 401 검사를 함께 적용한다.
- 게시글 저장 시 파일 업로드와 첨부 연결이 모두 완료된 뒤에만 공개한다. 실패하면 임시 글과 업로드된 파일을 보관하고 재시도를 안내한다. 마지막 작성·재시도 후 24시간이 지나면 커뮤니티 서비스가 진행 여부를 확인하고 미디어 서비스에 정리를 요청한다. 파일 표시 순서는 사용자가 선택한 순서를 유지한다.
- 커뮤니티 서비스는 사용자 UUID와 작업 UUID로 저장 단계를 관리한다. 같은 작업의 재시도는 같은 UUID를 사용해 실제 결과를 확인하고 중복 게시글을 방지한다. 저장 결과가 불명확하면 첨부를 보호한다. 여러 파일을 식별하는 재시도 계약과 보관 중 사용자 재접근 방법은 구현 전 구체화한다.
- 공개 `Author`에는 프로필·작성자 신고를 연결하는 공개 회원 식별자 `memberUuid`, 닉네임, 프로필 이미지를 담는다. 이메일·전화번호·로그인 ID는 노출하지 않는다. 사용자 프로필 단독 조회의 비회원 허용 여부는 D08에서 정하며 현재 경로는 로그인 설계안이다.
- parentCommentUuid가 없으면 depth=1이다. 부모와 같은 postUuid인지 확인하고 부모 depth+1이 4를 넘으면 거절한다. 대댓글 조회에서도 원본 게시글의 공개·삭제 상태를 확인한다.
- 하위 답글의 존재 검사와 댓글 수정은 경쟁 요청에서도 일관되게 처리한다. 하위 답글이 있으면 수정 불가다. 삭제 댓글 중 답글이 남은 노드는 자리 표시를 유지하고, 답글이 없는 노드는 목록에서 숨긴다. 깊이와 부모 관계를 임의로 재배치하지 않는다.
- 게시글·댓글의 삭제·숨김은 직접 URL 접근과 관련 첨부에 반영한다. 삭제·숨김 글에 신규 댓글과 반응을 추가할 수 없다. 작성자만 수정·삭제한다.
- 좋아요 PUT/DELETE는 Kafka에 목표 상태를 접수하면 202를 반환한다. 사용자별 관계와 합계는 배치에서 함께 갱신하고, 같은 이벤트를 재처리해도 결과가 중복되지 않는다. [Kafka 배치 계약](board-comment.md#kafka-배치-계약)
- 게시글 PATCH의 mediaUuids는 최종 첨부 목록이다. 생략하면 유지, 빈 배열이면 전부 제거다. 저장 실패 시 기존 첨부를 보존한다.
- 댓글 생성 성공과 연결된 알림 이벤트를 유실 없이 전달하고 재시도 시 중복 알림을 만들지 않는다. 대댓글은 직접 답글 대상 댓글 작성자에게 알린다. 자기 댓글·자기 대댓글 세부는 [알림 명세](notifications.md)를 따른다.
- `POST`는 게시글 UUID, `COMMENT`는 댓글·대댓글 UUID, `MEMBER`는 계정 UUID를 `targetId`로 받는다. `contextPostId`는 생략하거나 null을 보내며 값이 있으면 400이다. `postUuid`는 `MEMBER`에서만 선택 입력한다. 값이 있으면 접근 가능한 게시글의 작성자가 `targetId`와 일치해야 한다. `COMMENT`의 원글은 서버가 댓글 조회 결과로 확인한다. 신고자는 인증 주체에서 결정한다.
- 신고 사유 코드는 `ABUSE`(욕설·비방), `SEXUAL_CONTENT`(음란물), `SPAM`(광고·도배), `PERSONAL_INFORMATION`(개인정보 노출), `OTHER`(기타)다. 사용 불가 사유는 400 `INVALID_REPORT_REASON`으로 거부하고 프런트가 최신 사유를 재조회해 재선택을 안내한다.
- 신고 사유는 하나를 선택하고 상세 내용은 필수이며 최대 2,000자다. 공백만 있는 내용은 빈 값으로 거부한다. 초기 사유는 욕설·비방, 음란물, 광고·도배, 개인정보 노출, 기타다. 사용 중지한 사유는 새 신고에서 선택할 수 없고 기존 신고 내역에는 유지한다.
- 본인의 게시글·댓글·계정은 신고할 수 없다. 게시글·댓글은 신고자별 같은 대상을 한 번만 신고한다. 회원 신고는 같은 신고자·대상 회원 기준으로 근거 글 없는 신고 한 건과 근거 글별 신고 한 건을 각각 허용한다. 동시 중복은 DB 유일 키로 막는다.
- 같은 신고자가 같은 생성 경로에서 최초 접수 후 24시간 미만에 동일 키·동일 입력으로 다시 요청하면 같은 201 접수증을 반환한다. 재전송은 기한을 연장하지 않는다. 이 기간에 같은 키로 입력을 바꾸면 409 `IDEMPOTENCY_CONFLICT`, 업무상 같은 신고는 키나 재시도 기한과 관계없이 409 `REPORT_ALREADY_EXISTS`다. 접수 후 신고자는 내용을 수정하거나 취소할 수 없다.
- 신고 상태는 `RECEIVED`(접수) → `IN_PROGRESS`(검토 중) → `COMPLETED`(처리 완료)다. 운영자는 처리 결과를 조치함 또는 조치하지 않음으로 기록하고 메모를 선택적으로 남긴다. 신고자에게는 검토 완료만 알리고 조치 여부와 운영 메모는 공개하지 않는다. 접수 직후에는 화면에 접수 완료를 표시한다. 결과 저장 구조는 구현 설계에서 정한다. 알림 서비스의 검토 완료 알림 수신과 저장은 [후속 구현 범위](notifications.md#후속-구현)다.
- 신고자는 본인 내역에서 대상·사유·작성 내용·접수일·처리 상태를 조회할 수 있다. 페이지 크기는 기본 10개, 최대 50개다. `status`와 `targetType`은 선택 필터이며 함께 사용할 수 있다. 생략하면 전체 상태·유형을 조회하고 유효하지 않으면 400 `VALIDATION_ERROR`다. 접수일 내림차순, 동시각은 `reportId` 내림차순으로 정렬한다. 조회 모델 동기화는 구현 설계에서 정한다.
- 현재 내역 API는 원본 서비스를 조회하지 않아 `targetDeleted`를 false로 반환한다. 이 값은 삭제 여부 미확인을 뜻한다. `POST`의 `contextPostId`는 null이며 `COMMENT`의 `postUuid`는 저장된 원글 UUID다. `MEMBER`는 근거 글이 있을 때만 `postUuid`를 반환한다. 관련 글로 이동할 때는 현재 접근 권한과 삭제·숨김 상태를 확인한다.
- 신고된 게시글·댓글이 삭제돼도 신고 내역을 유지하고 삭제된 대상임을 표시한다. 소프트 삭제로 저장된 내용은 운영자만 확인한다. 신고 접수 당시 콘텐츠의 별도 사본은 보관하지 않으며, 수정 후에는 현재 저장된 내용으로 검토한다.
- 신고 접수만으로 콘텐츠를 자동으로 숨기지 않는다. 운영자가 숨김 처리한 경우 기존 숨김 정책에 따라 일반 사용자의 본문·댓글·첨부 접근을 차단한다.

## 구현 전 확인

- D08 — 게시글·댓글 입력 기준과 프로필·팔로우 목록의 비회원 접근을 정한다. 신고 본문의 길이와 공백 처리는 위 신고 계약을 따른다.
- D18 — 단일 사유·중복 신고 방지, 회원 신고의 게시글 맥락, 처리 결과·완료 알림과 신고 내역을 위한 저장·조회 구조를 확정 SQL과 대조해 보완한다.
- D15 — 이벤트 ID 발급, 원본·조회 모델 동기화, SSE 인증 만료 감지·연결 유지 설정과 읽음 경합의 세부 처리.
- D18·D19 — 작성자 UUID 타입 정합성, 부모/깊이·삭제 표시, 미디어 연결과 제한 설정.
