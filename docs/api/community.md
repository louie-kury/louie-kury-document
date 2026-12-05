# 커뮤니티·신고

**담당 서비스 (Eureka 등록명 · Gateway 라우트 ID)** `board-service` (게시판·게시글·댓글·좋아요·팔로우), `moderation-service` (신고·신고 사유), `member-service` (회원 정보·프로필). [서비스 ID와 Gateway 매칭](README.md#서비스-id와-gateway-매칭)

**우선 개발.** PRD `COM-01·COM-02`, `NTF-01`, `MED-01`, `D08`, 요구사항정의서 C90:H103 기준. 게시글·댓글·반응·신고는 MySQL, 작성자 프로필은 MongoDB에서 조회한다.

[공통 계약](README.md#공통-계약)을 함께 적용한다. 아래 경로·필드·오류 코드는 API 설계 초안이며 미정 정책은 마지막 절에서 추적한다.

## 데이터 모델

| 모델 | 필드 |
| --- | --- |
| Author | `memberId:string`, `nickname:string`, `profileMedia:MediaRef 또는 null` |
| Board | `boardId:string`, `name:string` |
| Category | `categoryId:string`, `name:string` |
| PostWrite | `boardId:string`, `categoryId:string`, `title:string`, `content:string`, `mediaIds:string[]` |
| PostSummary | `postId:string`, `boardId:string`, `category:Category`, `title:string`, `author:Author`, `likeCount:integer`, `commentCount:integer`, `likedByMe:boolean 또는 null`, `createdAt:timestamp`, `updatedAt:timestamp 또는 null` |
| PostDetail | PostSummary + `content:string`, `media:MediaRef[]` |
| Comment | `commentId:string`, `postId:string`, `parentCommentId:string 또는 null`, `depth:integer`, `author:Author 또는 null`, `content:string 또는 null`, `deleted:boolean`, `likeCount:integer`, `replyCount:integer`, `likedByMe:boolean 또는 null`, `createdAt:timestamp`, `updatedAt:timestamp 또는 null` |
| Reaction | `liked:boolean`, `likeCount:integer` |
| ReportReason | `reasonCode:string`, `name:string` |
| ReportWrite | `targetType:string`, `targetId:string`, `reasonCode:string`, `content:string`, `contextPostId?:string` (MEMBER 신고에서 필요) |
| ReportReceipt | `reportId:string`, `receivedAt:timestamp` |
| ReportHistory | `reportId:string`, `targetType:string`, `targetId:string`, `targetDeleted:boolean`, `contextPostId:string 또는 null`, `reasonCode:string`, `reasonName:string`, `content:string`, `status:string`, `receivedAt:timestamp` |

게시글 생성에 boardId는 서버가 제공한 유일한 초기 게시판을 사용한다. 게시판은 이후 확장을 지원한다. 게시글 생성 필드의 필수값·길이는 D08에서 확정한다. 비회원의 `likedByMe`는 null이며 회원의 실제 상태를 임의로 false 처리하지 않는다. 삭제 댓글은 본문 null과 deleted=true로 반환하고 화면에서 “삭제된 댓글입니다”로 표시한다.

신고 저장 구조는 사용자 제공 SQL의 [신고 ERD](../erd/svc_moderation.md)를 따른다. `report`는 신고자·대상 UUID 및 유형, 본문·상태·검토 정보를 기록하고, `report_reason_pick`은 신고와 사유를 FK로 연결하며 같은 조합의 중복을 제한한다. `report_reason`의 `(target_type, code)`는 UNIQUE다. 신고 대상·신고자·검토자에는 다른 서비스의 FK가 없으며 `q_report.reason_codes`는 표시용이다. API `reportId`는 `report.uuid`를 사용하고 내부 관계는 숫자 `id`를 사용한다. 조회 모델의 동기화 방식은 미정이다.

SQL의 신고 본문 `content`는 `VARCHAR(2000) NOT NULL`이다. 본문 필수·최대 2,000자는 [PRD COM-02](../prd.md#67-커뮤니티--com)에 반영되어 있으며, 공백만 입력한 내용은 거부하기로 결정했다. 길이 측정과 앞뒤 공백 저장 기준은 구현 설계에서 정한다. SQL에 `contextPostId` 저장 컬럼이 없어 회원 신고의 게시글 맥락을 보존할 구조가 필요하다. 팀 DB의 `report` 테이블은 CHECK 제약으로 신고자 유형을 `CAREGIVER`·`VETERINARIAN`, 대상 유형을 `CAREGIVER`·`VETERINARIAN`·`POST`·`COMMENT`로 제한한다. 신고 상태 필터와 응답의 `status`에는 DB와 같은 `RECEIVED`, `IN_PROGRESS`, `COMPLETED`를 사용한다. API 대상 유형 `MEMBER`와 DB 회원 유형 간 매핑은 후속 설계에서 정한다.

## 엔드포인트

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
      "boardId": "board_01",
      "name": "자유게시판"
    }
  ]
}
```

### `GET /board-service/api/boards/{boardId}/categories`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/boards/{boardId}/categories` | `GET /api/boards/{boardId}/categories` | 공개 | 경로 boardId | `Category[]` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/boards/board_01/categories HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": [
    {
      "categoryId": "category_01",
      "name": "일상"
    }
  ]
}
```

### `GET /board-service/api/posts`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/posts` | `GET /api/posts` | 공개 | `boardUuid,categoryId?,page,size` | `Page<PostSummary>` / 200 | 400 INVALID_FILTER, 404 NOT_FOUND |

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

### `GET /board-service/api/posts/{postId}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/posts/{postId}` | `GET /api/posts/{postId}` | 공개 | 경로 postId | `PostDetail` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/posts/post_01 HTTP/1.1
```

응답 예시 (`200`):

```json
{
  "data": {
    "postId": "post_01",
    "boardId": "board_01",
    "category": {
      "categoryId": "category_01",
      "name": "일상"
    },
    "title": "안녕하세요",
    "author": {
      "memberId": "member_01",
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

> 아래 JSON 요청과 `mediaIds` 예시는 기존 API 초안이다. 확정된 새 흐름은 저장 버튼 이후 파일 업로드 → 비공개 임시 게시글 저장 → 첨부 연결 → 공개이며, 파일 전송 및 재시도 요청의 최종 경로·본문은 미정이다. 미구현 설계다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `POST /board-service/api/posts` | `POST /api/posts` | 필수 | JSON `PostWrite` | `PostDetail` / 201 | 400 VALIDATION_ERROR, 409 MEDIA_NOT_READY, 422 ATTACHMENT_LIMIT_EXCEEDED |

요청 예시:

```http
POST /board-service/api/posts HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "boardId": "board_01",
  "categoryId": "category_01",
  "title": "안녕하세요",
  "content": "반갑습니다.",
  "mediaIds": []
}
```

응답 예시 (`201`):

```json
{
  "data": {
    "postId": "post_01",
    "boardId": "board_01",
    "category": {
      "categoryId": "category_01",
      "name": "일상"
    },
    "title": "안녕하세요",
    "author": {
      "memberId": "member_01",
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

### `PATCH /board-service/api/posts/{postId}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PATCH /board-service/api/posts/{postId}` | `PATCH /api/posts/{postId}` | 필수·작성자 | JSON `title?,content?,mediaIds?` | `PostDetail` / 200 | 400 EMPTY_UPDATE, 404 NOT_FOUND, 422 ATTACHMENT_LIMIT_EXCEEDED |

요청 예시:

```http
PATCH /board-service/api/posts/post_01 HTTP/1.1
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
    "postId": "post_01",
    "boardId": "board_01",
    "category": {
      "categoryId": "category_01",
      "name": "일상"
    },
    "title": "안녕하세요",
    "author": {
      "memberId": "member_01",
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

### `DELETE /board-service/api/posts/{postId}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/posts/{postId}` | `DELETE /api/posts/{postId}` | 필수·작성자 | 경로 postId | 본문 없음 / 204 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /board-service/api/posts/post_01 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답: `204`, 본문 없음.

### `PUT /board-service/api/posts/{postId}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PUT /board-service/api/posts/{postId}/like` | `PUT /api/posts/{postId}/like` | 필수 | 본문 없음 | `Reaction` / 200 | 404 NOT_FOUND |

요청 예시:

```http
PUT /board-service/api/posts/post_01/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "liked": true,
    "likeCount": 1
  }
}
```

### `DELETE /board-service/api/posts/{postId}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/posts/{postId}/like` | `DELETE /api/posts/{postId}/like` | 필수 | 본문 없음 | `Reaction` / 200 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /board-service/api/posts/post_01/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "liked": false,
    "likeCount": 0
  }
}
```

### `GET /board-service/api/posts/{postId}/comments`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/posts/{postId}/comments` | `GET /api/posts/{postId}/comments` | 공개 | `page,size` 최상위만 | `Page<Comment>` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/posts/post_01/comments?page=0&size=20 HTTP/1.1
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

### `GET /board-service/api/comments/{commentId}/replies`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /board-service/api/comments/{commentId}/replies` | `GET /api/comments/{commentId}/replies` | 필수 | `page,size` 직계 답글 | `Page<Comment>` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /board-service/api/comments/comment_01/replies?page=0&size=20 HTTP/1.1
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

### `POST /board-service/api/posts/{postId}/comments`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `POST /board-service/api/posts/{postId}/comments` | `POST /api/posts/{postId}/comments` | 필수 | JSON `content:string,parentCommentId?:string` | `Comment` / 201 | 400 INVALID_PARENT, 409 COMMENT_DEPTH_EXCEEDED, 404 NOT_FOUND |

요청 예시:

```http
POST /board-service/api/posts/post_01/comments HTTP/1.1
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
    "commentId": "comment_01",
    "postId": "post_01",
    "parentCommentId": null,
    "depth": 1,
    "author": {
      "memberId": "member_01",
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

### `PATCH /board-service/api/comments/{commentId}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PATCH /board-service/api/comments/{commentId}` | `PATCH /api/comments/{commentId}` | 필수·작성자 | JSON `content:string` | `Comment` / 200 | 404 NOT_FOUND, 409 COMMENT_HAS_REPLIES |

요청 예시:

```http
PATCH /board-service/api/comments/comment_01 HTTP/1.1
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
    "commentId": "comment_01",
    "postId": "post_01",
    "parentCommentId": null,
    "depth": 1,
    "author": {
      "memberId": "member_01",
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

### `DELETE /board-service/api/comments/{commentId}`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/comments/{commentId}` | `DELETE /api/comments/{commentId}` | 필수·작성자 | 경로 commentId | 본문 없음 / 204 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /board-service/api/comments/comment_01 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답: `204`, 본문 없음.

### `PUT /board-service/api/comments/{commentId}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `PUT /board-service/api/comments/{commentId}/like` | `PUT /api/comments/{commentId}/like` | 필수 | 본문 없음 | `Reaction` / 200 | 404 NOT_FOUND |

요청 예시:

```http
PUT /board-service/api/comments/comment_01/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "liked": true,
    "likeCount": 1
  }
}
```

### `DELETE /board-service/api/comments/{commentId}/like`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `DELETE /board-service/api/comments/{commentId}/like` | `DELETE /api/comments/{commentId}/like` | 필수 | 본문 없음 | `Reaction` / 200 | 404 NOT_FOUND |

요청 예시:

```http
DELETE /board-service/api/comments/comment_01/like HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "liked": false,
    "likeCount": 0
  }
}
```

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
| `POST /moderation-service/api/reports` | `POST /api/reports` | 필수 | JSON `ReportWrite` | `ReportReceipt` / 201 | 400 INVALID_REPORT_REASON, 400 SELF_REPORT_NOT_ALLOWED, 404 NOT_FOUND, 409 REPORT_ALREADY_EXISTS |

요청 예시:

```http
POST /moderation-service/api/reports HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "targetType": "POST",
  "targetId": "post_01",
  "reasonCode": "ABUSE",
  "content": "신고 내용"
}
```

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
      "targetId": "post_01",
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

### `GET /member-service/api/members/{memberId}/profile`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 요청 | 성공 data / 상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| `GET /member-service/api/members/{memberId}/profile` | `GET /api/members/{memberId}/profile` | 필수 | 경로 memberId | `{memberId,nickname,profileMedia}` / 200 | 404 NOT_FOUND |

요청 예시:

```http
GET /member-service/api/members/member_02/profile HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "memberId": "member_02",
    "nickname": "루이집사",
    "profileMedia": null
  }
}
```


## 처리 규칙

- 공개 게시글의 목록·상세·미디어·최상위 댓글은 비회원 열람이 가능하다. 글쓰기·좋아요·답글 조회·신고는 인증이 필요하다. 프런트의 로그인 안내와 서버의 401 검사를 함께 적용한다.
- 게시글 저장 시 파일 업로드와 첨부 연결이 모두 완료된 뒤에만 공개한다. 실패하면 임시 글과 업로드된 파일을 보관하고 재시도를 안내한다. 마지막 작성·재시도 후 24시간이 지나면 커뮤니티 서비스가 진행 여부를 확인하고 미디어 서비스에 정리를 요청한다. 파일 표시 순서는 사용자가 선택한 순서를 유지한다.
- 커뮤니티 서비스는 사용자 key와 작업 ID로 저장 단계를 관리한다. 같은 작업의 재시도는 같은 ID를 사용해 실제 결과를 확인하고 중복 게시글을 방지한다. 저장 결과가 불명확하면 첨부를 보호한다. 여러 파일을 식별하는 재시도 계약과 보관 중 사용자 재접근 방법은 구현 전 구체화한다.
- 공개 Author에는 닉네임·프로필만 담고 이메일·전화번호·로그인 ID를 노출하지 않는다. 사용자 프로필 단독 조회의 비회원 허용 여부는 D08에서 정하며 현재 경로는 로그인 설계안이다.
- parentCommentId가 없으면 depth=1이다. 부모와 같은 postId인지 확인하고 부모 depth+1이 4를 넘으면 거절한다. 대댓글 조회에서도 원본 게시글의 공개·삭제 상태를 확인한다.
- 하위 답글의 존재 검사와 댓글 수정은 경쟁 요청에서도 일관되게 처리한다. 하위 답글이 있으면 수정 불가다. 삭제 댓글 중 답글이 남은 노드는 자리 표시를 유지하고, 답글이 없는 노드는 목록에서 숨긴다. 깊이와 부모 관계를 임의로 재배치하지 않는다.
- 게시글·댓글의 삭제·숨김은 직접 URL 접근과 관련 첨부에 반영한다. 삭제·숨김 글에 신규 댓글과 반응을 추가할 수 없다. 작성자만 수정·삭제한다.
- 좋아요 PUT/DELETE는 목표 상태를 지정한다. 중복·동시 요청으로 동일 반응이나 수가 증가하지 않으며 응답 카운트는 반영 결과와 일치한다.
- 게시글 PATCH의 mediaIds는 최종 첨부 목록이다. 생략하면 유지, 빈 배열이면 전부 제거다. 저장 실패 시 기존 첨부를 보존한다.
- 댓글 생성 성공과 연결된 알림 이벤트를 유실 없이 전달하고 재시도 시 중복 알림을 만들지 않는다. 대댓글은 직접 답글 대상 댓글 작성자에게 알린다. 자기 댓글·자기 대댓글 세부는 [알림 명세](notifications.md)를 따른다.
- ReportWrite의 targetType은 POST, COMMENT, MEMBER 설계안이며 대댓글도 COMMENT다. MEMBER는 게시글 작성자 신고를 뜻하며 접근 가능한 게시글 ID를 `contextPostId`로 함께 제출하는 안을 적용한다. 서버는 그 게시글 작성자가 targetId와 일치하는지 검증한다. 신고자는 인증 주체에서 결정한다.
- 신고 사유 코드는 `ABUSE`(욕설·비방), `SEXUAL_CONTENT`(음란물), `SPAM`(광고·도배), `PERSONAL_INFORMATION`(개인정보 노출), `OTHER`(기타)다. 사용 불가 사유는 400 `INVALID_REPORT_REASON`으로 거부하고 프런트가 최신 사유를 재조회해 재선택을 안내한다.
- 신고 사유는 하나를 선택하고 상세 내용은 필수이며 최대 2,000자다. 공백만 있는 내용은 빈 값으로 거부한다. 초기 사유는 욕설·비방, 음란물, 광고·도배, 개인정보 노출, 기타다. 사용 중지한 사유는 새 신고에서 선택할 수 없고 기존 신고 내역에는 유지한다.
- 본인의 게시글·댓글·계정은 신고할 수 없다. 게시글·댓글은 신고자별 같은 대상을 한 번만 신고하며, 회원은 신고자·대상 회원·게시글 조합을 기준으로 중복을 제한한다. 동시 요청도 같은 기준을 지켜야 한다. 현재 SQL에는 이를 보장하는 제약과 회원 신고의 게시글 맥락 저장 구조가 없으므로 구현 설계에서 보완한다.
- 신고 생성에는 공통 Idempotency-Key 제안을 적용한다. 같은 제출 재시도는 같은 접수 결과를 반환한다. 접수 후 신고자가 내용을 수정하거나 취소할 수 없다. 신고자와 운영 처리 내용을 공개 프로필·댓글에 노출하지 않는다.
- 신고 상태는 `RECEIVED`(접수) → `IN_PROGRESS`(검토 중) → `COMPLETED`(처리 완료)다. 운영자는 처리 결과를 조치함 또는 조치하지 않음으로 기록하고 메모를 선택적으로 남긴다. 신고자에게는 검토 완료만 알리고 조치 여부와 운영 메모는 공개하지 않는다. 접수 직후에는 화면에 접수 완료를 표시한다. 결과 저장과 완료 알림 전달 구조는 구현 설계에서 정한다.
- 신고자는 본인 내역에서 대상·사유·작성 내용·접수일·처리 상태를 조회할 수 있다. 페이지 크기는 기본 10개, 최대 50개다. `status`와 `targetType`은 선택 필터이며 함께 사용할 수 있다. 생략하면 전체 상태·유형을 조회하고 유효하지 않으면 400 `VALIDATION_ERROR`다. 접수일 내림차순, 동시각은 `reportId` 내림차순으로 정렬한다. 조회 모델 동기화는 구현 설계에서 정한다.
- `targetDeleted`는 삭제된 사실을 확인한 경우에만 true다. 회원 신고는 `contextPostId`를 반환하고 게시글·댓글 신고는 null이다. 관련 게시글 ID를 유지하되 이동 시 현재 접근 권한과 삭제·숨김 상태를 확인하고 삭제되었거나 접근할 수 없음을 안내한다.
- 신고된 게시글·댓글이 삭제돼도 신고 내역을 유지하고 삭제된 대상임을 표시한다. 소프트 삭제로 저장된 내용은 운영자만 확인한다. 신고 접수 당시 콘텐츠의 별도 사본은 보관하지 않으며, 수정 후에는 현재 저장된 내용으로 검토한다.
- 신고 접수만으로 콘텐츠를 자동으로 숨기지 않는다. 운영자가 숨김 처리한 경우 기존 숨김 정책에 따라 일반 사용자의 본문·댓글·첨부 접근을 차단한다.

## 구현 전 확인

- D08 — 게시글/댓글 길이·필수값, 신고 본문 길이 측정과 앞뒤 공백 저장, 프로필 공개 범위와 팔로우 목록의 비회원 접근.
- D18 — 단일 사유·중복 신고 방지, 회원 신고의 게시글 맥락, 처리 결과·완료 알림과 신고 내역을 위한 저장·조회 구조를 확정 SQL과 대조해 보완한다.
- D15 — 이벤트 ID 발급, 원본·조회 모델 동기화, SSE 인증 만료 감지·연결 유지 설정과 읽음 경합의 세부 처리.
- D18·D19 — 작성자 UUID 타입 정합성, 부모/깊이·삭제 표시, 미디어 연결과 제한 설정.
