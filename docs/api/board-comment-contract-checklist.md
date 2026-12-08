# 커뮤니티 API 개발 체크리스트 · 요청과 응답

Board 9개(게시글 7개·게시판 2개), Comment 9개의 개발 체크리스트다. 게시글 기본 5개는 경로가 있고 좋아요 2개는 신규다. [구현 현황](board-comment-todo.md)

[Board Kafka](#board-kafka) · [Board 일반](#board-http) · [Comment Kafka](#comment-kafka) · [Comment 일반](#comment-http) · [오류·경계 사례](#cases) · [결정이 필요한 항목](#decisions)

## 기준과 읽는 법

화면별 판정과 구현 현황은 [화면 대조 TODO](board-comment-todo.md), 성공 상태와 Kafka 처리 순서는 [Board·Comment 명세](board-comment.md), 기존 DTO와 기술 오류 코드는 [커뮤니티 상세 명세](community.md), 인증·페이지·멱등성은 [공통 계약](README.md#공통-계약), 댓글의 수정·삭제·깊이는 [PRD COM-01](../prd.md#67-커뮤니티--com)을 따른다. DB의 UUID 관계와 저장 제약은 [커뮤니티 ERD](../erd/svc_community.md)에 있다.

**구현 상태와 설계 제안.** 체크 여부는 현재 코드에 대한 판정이다. 예시는 목표 계약을 구현했을 때의 독립된 호출이다. 화면 대조 때 제안한 댓글 권한 플래그와 DTO의 프로퍼티 이름·enum·null 처리는 이 문서에서 구현 가능한 한 가지 형태로 구체화했다. 제품 결정이 필요한 부분은 마지막에 모았다.

### 공통 요청

| 위치 | 이름 | 타입·필수 여부 | 전송 규칙 |
| --- | --- | --- | --- |
| Path | `{…Uuid}` | UUID 문자열, 경로에 있으면 필수 | 대상 이름 뒤에 `Uuid`를 붙인다. 경로의 UUID를 JSON 본문에 반복하지 않는다. 외래키도 대상 UUID로 조회한다. |
| Header | `Authorization` | 문자열. 로그인·작성자·관리자 권한 API 필수 | `Bearer <accessToken>`. 공개·선택 인증은 토큰 생략 시 비회원, 유효한 토큰이면 본인 상태를 반환한다. 사용자·병원 소속·관리자 권한은 인증으로 정한다. |
| Header | `Content-Type` | JSON 본문을 보낼 때 필수 | `application/json`. ‘본문 없음’은 요청 바이트가 없는 경우다. |
| Header | `Idempotency-Key` | 게시글·댓글 생성과 좋아요 등록·취소에 사용 | 좋아요는 UUID 필수. 생성도 UUID 키를 보내는 목표안이다. 사용자 동작마다 새 키, 같은 동작의 재시도에는 같은 키·입력을 쓴다. 좋아요에서 키가 곧 응답의 `requestUuid`다. |
| Query | `page`, `size` | 정수. 페이지 목록만 사용 | `page >= 0`, `size >= 1`. 현재 Board 피드는 기본 0·20, size 최대 100이다. 다른 목록은 이 값을 공통으로 적용하는 안이며 예시에서는 둘 다 명시한다. |
| Body | PATCH의 필드 | 필드별 명시 | 생략은 기존 값 유지다. 명시적 null 해제를 허용한 필드만 null을 받는다. 변경할 값이 없으면 `400 EMPTY_UPDATE`다. |

외부 경로는 `/{서비스명}/api/...`이고 서비스 컨트롤러는 `/api/...`를 받는다. 아래 HTTP 블록은 로컬 Gateway를 기준으로 경로·헤더·JSON 본문을 보여준다. 인증 예시의 토큰과 리소스 UUID는 개발 환경의 값으로 교체한다. 쿼리의 선택값은 사용하지 않을 때 키 자체를 생략한다.

### 공통 응답

- 200·201·202는 JSON이며 각 예시의 `data`가 클라이언트가 읽는 값이다. 현재 로컬 Board의 성공 래퍼에는 추가로 `status: integer`, `message: string`이 있다. 게시판 목록은 그 실제 래퍼 형태를 표시했다. 나머지 목표 예시는 공통 명세에서 보장하는 `data`를 표시한다. 기존 래퍼 소비자와 호환성을 유지한다.
- 201의 `Location`은 생성 리소스의 Gateway 경로를 반환하는 공통 **제안**이다. 댓글 주소는 생성한 댓글 리소스를 가리킨다. 댓글을 화면에 붙일 때는 생성 응답을 사용하고, 목록은 부모 글·댓글의 목록 API에서 다시 조회한다.
- 204에는 응답 본문이 없다. 프런트는 JSON 파싱을 건너뛴다. 202는 Kafka가 명령을 기록했다는 접수 결과다. `likeCount`와 `likedByMe`는 조회 API의 마지막 DB 반영값이다.
- 시각은 오프셋을 포함한 ISO 8601 문자열이다. 개수는 0 이상 정수다. 날짜·마스킹·말줄임 표시 문구는 화면에서 만든다. 본문과 표시명에는 공개 가능한 값만 담는다.
- 공통 오류 본문은 `{"code":"VALIDATION_ERROR","message":"요청 값이 올바르지 않습니다."}` 형태의 목표 계약이다. 경로·본문 UUID 형식 오류는 400, 인증 필수 요청의 인증 누락·실패는 401, 인증된 계정의 행위 제한은 403, 존재하지 않거나 공개할 수 없는 개별 자원은 404다. 관리자 전용 목록을 일반 회원이 요청하면 403으로 처리하는 안이다. 서버·의존 서비스 장애는 5xx로 구분한다. 아래에는 각 동작에서 추가로 구분할 실패를 적었다.

## 응답 DTO 필드 사전

아래 타입은 JSON 필드 정의다. `UUID`·`Timestamp`는 문자열이고 `Int`는 정수다. `T | null` 필드는 키를 포함하며 값이 없으면 null이다. `A & B`는 한 객체에 두 타입의 필드가 함께 직렬화된다는 뜻이다. `Page<T>.content`는 항상 배열이다.

```typescript
type UUID = string;
type Timestamp = string;
type Int = number;

type Page<T> = {
  content: T[]; page: Int; size: Int;
  totalElements: Int; totalPages: Int; hasNext: boolean;
};
type Board = { boardUuid: UUID; name: string };
type Category = { categoryUuid: UUID; name: string };
type Author = {
  memberUuid: UUID;
  nickname: string | null;
  authorType: "CAREGIVER" | "VETERINARIAN" | "HOSPITAL_ADMIN" | "SUPER_ADMIN";
  displayName: string;
};
type PostLink = { postUuid: UUID; contentPreview: string };
type ReactionAccepted = { requestUuid: UUID; requestedLiked: boolean };
type Comment = {
  commentUuid: UUID; postUuid: UUID; parentCommentUuid: UUID | null;
  depth: 1 | 2 | 3 | 4; author: Author | null; content: string | null;
  deleted: boolean; createdAt: Timestamp; updatedAt: Timestamp | null;
  likeCount: Int; replyCount: Int; likedByMe: boolean | null;
  isMine: boolean; isMyHospital: boolean;
  canEdit: boolean; canDelete: boolean; canReply: boolean;
};
type CommentPostRow = { comment: Comment; post: PostLink };
```

**필드 해석**

- `author.memberUuid`는 게시글·댓글 작성자 식별자, `authorUuid`는 피드에서 작성자를 고르는 쿼리다. `nickname`은 기존 모델 필드이고 `authorType`·`displayName`과 관리자 닉네임의 null 허용은 화면 제안이다. 표시 문자열과 내부 계정 식별값은 구분한다.
- 게시글 응답 필드는 [게시글 7개 요청·응답](post-todo.md)에 있다. 목록·상세의 `likedByMe`는 비회원이면 null이다.
- 댓글의 `isMine`, `isMyHospital`, `canEdit`, `canDelete`, `canReply`는 요청자의 권한과 댓글 상태를 나타낸다. `replyCount`는 직계 답글 수다.
- `Comment.deleted=true`인 자리 표시는 `author=null`, `content=null`로 원문을 숨긴다. `parentCommentUuid=null`은 최상위 댓글이다. 화면은 부모 UUID로 트리를 연결하고, 작성 중인 답글의 대상 이름은 선택한 부모의 표시명을 사용한다.

<a id="board-kafka"></a>

## board-service · 좋아요

- [ ] **게시글 좋아요 등록** · `PUT /board-service/api/posts/{postUuid}/like` · [요청·202 응답](post-todo.md#like-add)
- [ ] **게시글 좋아요 취소** · `DELETE /board-service/api/posts/{postUuid}/like` · [요청·202 응답](post-todo.md#like-remove)

<a id="board-http"></a>

## board-service · 게시글과 게시판

- [ ] **게시글 등록** · `POST /board-service/api/posts` · [요청·201 응답](post-todo.md#post-create)
- [ ] **게시글 목록 조회** · `GET /board-service/api/posts` · [요청·200 응답](post-todo.md#post-list)
- [ ] **게시글 상세 조회** · `GET /board-service/api/posts/{postUuid}` · [요청·200 응답](post-todo.md#post-detail)
- [ ] **게시글 수정** · `PATCH /board-service/api/posts/{postUuid}` · [요청·200 응답](post-todo.md#post-edit)
- [ ] **게시글 삭제** · `DELETE /board-service/api/posts/{postUuid}` · [요청·204 응답](post-todo.md#post-delete)

- [x] **게시판 목록** · 구현 완료 · `GET /board-service/api/boards`

  **인증** 공개 · **Path** 없음

  **요청 필드** 경로 변수·쿼리·본문 없음.

  ```http
  GET /board-service/api/boards HTTP/1.1
  Host: localhost:8080
  ```

  **성공** `200 OK` · `data: Board[]`.

  ```json
  {
    "status": 200,
    "message": "요청에 성공했습니다.",
    "data": [
      {
        "boardUuid": "bd000000-0000-4000-8000-000000000001",
        "name": "자유게시판"
      }
    ]
  }
  ```

  **주요 오류** 업무 데이터가 없으면 200과 빈 배열. 서버 저장소 장애는 공통 서버 오류.

  **동작·검수** 게시판 선택 목록은 페이지 래퍼 없이 배열을 반환한다.

  **로컬 구현** `boardUuid`·이름만 반환. 현재 응답으로 화면 요구를 충족한다.

- [ ] **카테고리 선택 목록** · 미구현 · `GET /board-service/api/boards/{boardUuid}/categories`

  **인증** 공개 · **Path** `boardUuid` (UUID, 필수)

  **요청 필드** 경로의 게시판 UUID만 전달한다. 쿼리·본문 없음.

  ```http
  GET /board-service/api/boards/bd000000-0000-4000-8000-000000000001/categories HTTP/1.1
  Host: localhost:8080
  ```

  **성공** `200 OK` · `data: Category[]`.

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

  **주요 오류** 404 `NOT_FOUND` (게시판 없음).

  **동작·검수** 초기 단일 게시판은 존재 확인 후 공통 카테고리를 반환한다. ‘전체’는 선택 목록에 저장하는 리소스가 아니다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 초기 단일 게시판은 존재 확인 후 공통 카테고리 반환. 유효한 `categoryUuid` 제공.

<a id="comment-kafka"></a>

## comment-service · Kafka 처리 API

댓글과 답글은 같은 좋아요 경로를 사용한다.

- [ ] **댓글·답글 좋아요 등록** · 미구현 · `PUT /comment-service/api/comments/{commentUuid}/like`

  **인증** 로그인 · **Path** `commentUuid` (UUID, 필수) · **Header** `Idempotency-Key` 필수

  **요청 필드** 본문·쿼리 없음. 대상은 경로로, 사용자는 인증으로 결정한다.

  ```http
  PUT /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/like HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  Idempotency-Key: 90103d91-8ca2-42dd-a142-330000000020
  ```

  **성공** `202 Accepted` · `data: ReactionAccepted`.

  ```json
  {
    "data": {
      "requestUuid": "90103d91-8ca2-42dd-a142-330000000020",
      "requestedLiked": true
    }
  }
  ```

  **주요 오류** 400 `VALIDATION_ERROR` (키 누락·형식 오류), 404 `NOT_FOUND` (대상·원글 접근 불가), 503 `SERVICE_UNAVAILABLE` (Kafka 기록 확인 실패).

  **동작·검수** HTTP 202를 받은 시점에는 기존 좋아요 상태가 조회될 수 있다. 같은 동작의 재시도에는 같은 키를 사용하고 새로운 의사표시에는 새 키를 사용한다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 등록 목표 상태를 Kafka에 기록한 뒤 202. 배치에서 `comment_like`와 집계 갱신.

- [ ] **댓글·답글 좋아요 취소** · 미구현 · `DELETE /comment-service/api/comments/{commentUuid}/like`

  **인증** 로그인 · **Path** `commentUuid` (UUID, 필수) · **Header** `Idempotency-Key` 필수

  **요청 필드** 본문·쿼리 없음. 대상은 경로로, 사용자는 인증으로 결정한다.

  ```http
  DELETE /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/like HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  Idempotency-Key: 90103d91-8ca2-42dd-a142-330000000021
  ```

  **성공** `202 Accepted` · `data: ReactionAccepted`.

  ```json
  {
    "data": {
      "requestUuid": "90103d91-8ca2-42dd-a142-330000000021",
      "requestedLiked": false
    }
  }
  ```

  **주요 오류** 400 `VALIDATION_ERROR` (키 누락·형식 오류), 404 `NOT_FOUND` (대상·원글 접근 불가), 503 `SERVICE_UNAVAILABLE` (Kafka 기록 확인 실패).

  **동작·검수** HTTP 202를 받은 시점에는 기존 좋아요 상태가 조회될 수 있다. 같은 동작의 재시도에는 같은 키를 사용하고 새로운 의사표시에는 새 키를 사용한다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 취소 목표 상태 접수 후 202. 중복 취소 제외.

<a id="comment-http"></a>

## comment-service · 일반 API

최상위 댓글·직계 답글·내 활동·병원관리자 목록.

- [ ] **최상위 댓글 목록** · 미구현 · 경로만 선언 · `GET /comment-service/api/posts/{postUuid}/comments`

  **인증** 공개·선택 인증 · **Path** `postUuid` (UUID, 필수)

  **요청 필드** 쿼리 `sort: popular | latest`, `page`, `size`. 화면은 정렬 값을 명시한다. 생략 시 popular는 설계 제안이다.

  ```http
  GET /comment-service/api/posts/550e8400-e29b-41d4-a716-446655440001/comments?sort=popular&page=0&size=20 HTTP/1.1
  Host: localhost:8080
  ```

  **성공** `200 OK` · `data: Page<Comment>`.

  ```json
  {
    "data": {
      "content": [
        {
          "commentUuid": "cc000000-0000-4000-8000-000000000001",
          "postUuid": "550e8400-e29b-41d4-a716-446655440001",
          "parentCommentUuid": null,
          "depth": 1,
          "author": {
            "memberUuid": "ae000000-0000-4000-8000-000000000001",
            "nickname": "루이집사",
            "authorType": "CAREGIVER",
            "displayName": "루이집사"
          },
          "content": "산책 코스가 궁금해요.",
          "deleted": false,
          "createdAt": "2026-12-06T10:00:00+09:00",
          "updatedAt": null,
          "likeCount": 1,
          "replyCount": 1,
          "likedByMe": null,
          "isMine": false,
          "isMyHospital": false,
          "canEdit": false,
          "canDelete": false,
          "canReply": false
        }
      ],
      "page": 0,
      "size": 20,
      "totalElements": 1,
      "totalPages": 1,
      "hasNext": false
    }
  }
  ```

  **주요 오류** 400 `INVALID_FILTER`, 404 `NOT_FOUND` (원글이 삭제·숨김·없음).

  **동작·검수** 최상위만 반환한다. popular는 마지막 배치의 좋아요 수를 사용한다. 빈 목록은 200이다. 원글 확인 장애를 댓글 0개로 처리하지 않는다.

  **로컬 구현** UUID 경로·페이지 입력 선언. 남은 작업은 컨트롤러가 `null` 반환. 원글 공개 여부 확인, 최상위 댓글 인기순·최신순 페이지 조회 연결.

- [ ] **댓글·답글 작성** · 미구현 · 경로만 선언 · `POST /comment-service/api/posts/{postUuid}/comments`

  **인증** 로그인 · **Path** `postUuid` (UUID, 필수) · **Header** `Idempotency-Key` 필수

  **요청 필드** JSON 필수 `content: string`(비어 있지 않은 본문). 선택 `parentCommentUuid: UUID`는 답글일 때만 보낸다. 작성자·depth는 서버 결정.

  ```http
  POST /comment-service/api/posts/550e8400-e29b-41d4-a716-446655440001/comments HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  Idempotency-Key: 90103d91-8ca2-42dd-a142-330000000023
  Content-Type: application/json

  {
    "content": "공원 둘레길로 다녀왔어요.",
    "parentCommentUuid": "cc000000-0000-4000-8000-000000000001"
  }
  ```

  **성공** `201 Created` · `data: Comment`.

  `Location: /comment-service/api/comments/cc000000-0000-4000-8000-000000000002` (제안)

  ```json
  {
    "data": {
      "commentUuid": "cc000000-0000-4000-8000-000000000002",
      "postUuid": "550e8400-e29b-41d4-a716-446655440001",
      "parentCommentUuid": "cc000000-0000-4000-8000-000000000001",
      "depth": 2,
      "author": {
        "memberUuid": "ae000000-0000-4000-8000-000000000001",
        "nickname": "루이집사",
        "authorType": "CAREGIVER",
        "displayName": "루이집사"
      },
      "content": "공원 둘레길로 다녀왔어요.",
      "deleted": false,
      "createdAt": "2026-12-06T10:00:00+09:00",
      "updatedAt": null,
      "likeCount": 0,
      "replyCount": 0,
      "likedByMe": false,
      "isMine": true,
      "isMyHospital": false,
      "canEdit": true,
      "canDelete": true,
      "canReply": true
    }
  }
  ```

  **주요 오류** 400 `VALIDATION_ERROR`, 400 `INVALID_PARENT` (다른 글의 부모), 404 `NOT_FOUND` (원글·부모 접근 불가), 409 `COMMENT_DEPTH_EXCEEDED` (5단계), 409 `IDEMPOTENCY_CONFLICT`.

  **동작·검수** 예시는 1단계 댓글에 단 답글이다. 최상위는 parentCommentUuid를 생략하며 응답은 parentCommentUuid=null, depth=1이다. 서버는 같은 글의 부모인지 확인한 뒤 깊이를 계산한다.

  **로컬 구현** UUID 경로·작성 DTO 선언. 남은 작업은 컨트롤러·저장 어댑터가 `null` 반환. 인증된 작성자, 같은 글의 부모 UUID·깊이 1~4 검증, 저장 후 201.

- [ ] **직계 답글 목록** · 미구현 · `GET /comment-service/api/comments/{commentUuid}/replies`

  **인증** 로그인 · **Path** `commentUuid` (UUID, 필수)

  **요청 필드** 선택 쿼리 `page`, `size`. 경로의 UUID는 부모 댓글이다.

  ```http
  GET /comment-service/api/comments/cc000000-0000-4000-8000-000000000001/replies?page=0&size=20 HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  ```

  **성공** `200 OK` · `data: Page<Comment>`.

  ```json
  {
    "data": {
      "content": [
        {
          "commentUuid": "cc000000-0000-4000-8000-000000000002",
          "postUuid": "550e8400-e29b-41d4-a716-446655440001",
          "parentCommentUuid": "cc000000-0000-4000-8000-000000000001",
          "depth": 2,
          "author": {
            "memberUuid": "ae000000-0000-4000-8000-000000000001",
            "nickname": "루이집사",
            "authorType": "CAREGIVER",
            "displayName": "루이집사"
          },
          "content": "공원 둘레길로 다녀왔어요.",
          "deleted": false,
          "createdAt": "2026-12-06T10:00:00+09:00",
          "updatedAt": null,
          "likeCount": 0,
          "replyCount": 0,
          "likedByMe": false,
          "isMine": true,
          "isMyHospital": false,
          "canEdit": true,
          "canDelete": true,
          "canReply": true
        }
      ],
      "page": 0,
      "size": 20,
      "totalElements": 1,
      "totalPages": 1,
      "hasNext": false
    }
  }
  ```

  **주요 오류** 400 `INVALID_FILTER`, 404 `NOT_FOUND` (부모 또는 원글 접근 불가).

  **동작·검수** 각 행의 parentCommentUuid는 경로의 UUID와 같다. 손자 답글은 해당 부모의 replies 경로에서 조회한다. 삭제된 자리 표시가 남은 부모도 접근 가능한 답글을 보존한다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 원글 접근 확인, 부모 UUID로 직계 답글 조회.

- [ ] **댓글·답글 본문 수정** · 미구현 · `PATCH /comment-service/api/comments/{commentUuid}`

  **인증** 작성자 · **Path** `commentUuid` (UUID, 필수)

  **요청 필드** JSON 필수 `content: string`, null·빈 본문 거부.

  ```http
  PATCH /comment-service/api/comments/cc000000-0000-4000-8000-000000000001 HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  Content-Type: application/json

  {
    "content": "산책 코스를 알려 주세요."
  }
  ```

  **성공** `200 OK` · `data: Comment`.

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
        "authorType": "CAREGIVER",
        "displayName": "루이집사"
      },
      "content": "산책 코스를 알려 주세요.",
      "deleted": false,
      "createdAt": "2026-12-06T10:00:00+09:00",
      "updatedAt": "2026-12-06T10:10:00+09:00",
      "likeCount": 0,
      "replyCount": 0,
      "likedByMe": false,
      "isMine": true,
      "isMyHospital": false,
      "canEdit": true,
      "canDelete": true,
      "canReply": true
    }
  }
  ```

  **주요 오류** 400 `EMPTY_UPDATE`, 400 `VALIDATION_ERROR`, 404 `NOT_FOUND`, 409 `COMMENT_HAS_REPLIES` (하위 답글이 생김).

  **동작·검수** 저장 시점에 작성자·삭제·하위 답글을 재검사한다. 수정된 댓글과 수정 시각으로 목록의 해당 항목을 갱신한다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 작성자 본문 수정. 하위 답글이 있으면 409.

- [ ] **댓글·답글 삭제** · 미구현 · `DELETE /comment-service/api/comments/{commentUuid}`

  **인증** 작성자 · **Path** `commentUuid` (UUID, 필수)

  **요청 필드** 쿼리·본문 없음.

  ```http
  DELETE /comment-service/api/comments/cc000000-0000-4000-8000-000000000001 HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  ```

  **성공** `204 No Content` · 응답 본문 0바이트.

  **주요 오류** 404 `NOT_FOUND` (대상·권한 없음).

  **동작·검수** 하위 답글이 남으면 재조회 시 deleted=true, author=null, content=null인 자리를 유지한다. 하위 답글이 없으면 목록에서 제외한다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 작성자 삭제. 하위 답글이 있으면 자리 표시 유지.

- [ ] **내 댓글·좋아요 한 댓글** · 미구현 · `GET /comment-service/api/me/comments`

  **인증** 로그인 · **Path** 없음

  **요청 필드** 쿼리 필수 `filter: authored | liked`, 선택 `page`, `size`.

  ```http
  GET /comment-service/api/me/comments?filter=authored&page=0&size=20 HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  ```

  **성공** `200 OK` · `data: Page<CommentPostRow>`.

  ```json
  {
    "data": {
      "content": [
        {
          "comment": {
            "commentUuid": "cc000000-0000-4000-8000-000000000001",
            "postUuid": "550e8400-e29b-41d4-a716-446655440001",
            "parentCommentUuid": null,
            "depth": 1,
            "author": {
              "memberUuid": "ae000000-0000-4000-8000-000000000001",
              "nickname": "루이집사",
              "authorType": "CAREGIVER",
              "displayName": "루이집사"
            },
            "content": "산책 코스가 궁금해요.",
            "deleted": false,
            "createdAt": "2026-12-06T10:00:00+09:00",
            "updatedAt": null,
            "likeCount": 0,
            "replyCount": 0,
            "likedByMe": false,
            "isMine": true,
            "isMyHospital": false,
            "canEdit": true,
            "canDelete": true,
            "canReply": true
          },
          "post": {
            "postUuid": "550e8400-e29b-41d4-a716-446655440001",
            "contentPreview": "오늘 루이와 산책했어요."
          }
        }
      ],
      "page": 0,
      "size": 20,
      "totalElements": 1,
      "totalPages": 1,
      "hasNext": false
    }
  }
  ```

  **주요 오류** 400 `INVALID_FILTER` (탭·페이지).

  **동작·검수** 댓글과 접근 가능한 원글 미리보기를 한 행으로 제공한다. liked는 배치 반영 완료 기준이다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 내 댓글·좋아요 한 댓글을 원글 미리보기와 조회.

- [ ] **내 병원 댓글 검색** · 미구현 · `GET /comment-service/api/admin/hospital/comments`

  **인증** 병원관리자 · **Path** 없음

  **요청 필드** 선택 쿼리 `q: string`(댓글 내용·작성자), `page`, `size`. 인증된 병원으로 제한한다.

  ```http
  GET /comment-service/api/admin/hospital/comments?q=%EC%82%B0%EC%B1%85&page=0&size=20 HTTP/1.1
  Host: localhost:8080
  Authorization: Bearer <accessToken>
  ```

  **성공** `200 OK` · `data: Page<CommentPostRow>`.

  ```json
  {
    "data": {
      "content": [
        {
          "comment": {
            "commentUuid": "cc000000-0000-4000-8000-000000000001",
            "postUuid": "550e8400-e29b-41d4-a716-446655440001",
            "parentCommentUuid": null,
            "depth": 1,
            "author": {
              "memberUuid": "ae000000-0000-4000-8000-000000000002",
              "nickname": null,
              "authorType": "HOSPITAL_ADMIN",
              "displayName": "예시동물병원 관리자"
            },
            "content": "산책 코스가 궁금해요.",
            "deleted": false,
            "createdAt": "2026-12-06T10:00:00+09:00",
            "updatedAt": null,
            "likeCount": 1,
            "replyCount": 1,
            "likedByMe": false,
            "isMine": false,
            "isMyHospital": true,
            "canEdit": false,
            "canDelete": false,
            "canReply": true
          },
          "post": {
            "postUuid": "550e8400-e29b-41d4-a716-446655440001",
            "contentPreview": "오늘 루이와 산책했어요."
          }
        }
      ],
      "page": 0,
      "size": 20,
      "totalElements": 1,
      "totalPages": 1,
      "hasNext": false
    }
  }
  ```

  **주요 오류** 400 `INVALID_FILTER` (페이지·검색 조건).

  **동작·검수** 소속 병원 댓글을 최신순으로 조회한다. 권한 밖 원글의 본문이 미리보기로 유출되지 않도록 접근 가능한 행만 반환하는 안이다. 내 병원 표시가 타 직원 댓글 삭제 권한을 부여하지 않는다.

  **로컬 구현** 해당 경로 없음. 남은 작업은 소속 병원 댓글과 접근 가능한 원글 미리보기 조회.

<a id="cases"></a>

## 화면에서 구분해야 하는 응답


**최상위 댓글과 답글의 입력 차이** — 같은 댓글 생성 경로에서 아래 JSON은 최상위 댓글을 만든다. 201 응답의 `parentCommentUuid`는 null이고 `depth`는 1이다. 부모 UUID를 지정해 답글을 새로 작성할 때는 별도의 사용자 동작이므로 새 멱등 키를 사용한다.

```json
{"content":"산책 코스가 궁금해요."}
```

**빈 게시글·댓글 목록** — 검색 결과가 없거나 공개 글에 아직 댓글이 없으면 아래와 같이 응답한다. 삭제됐거나 접근할 수 없는 원글의 조회는 404다.

```json
{"data":{"content":[],"page":0,"size":20,"totalElements":0,"totalPages":0,"hasNext":false}}
```

**삭제된 댓글 아래 답글 유지** — 삭제 요청 성공은 204다. 아래는 이후 목록 조회의 `data.content`에 들어갈 한 항목의 예시다. 화면은 ‘삭제된 댓글입니다’라는 문구를 렌더링하고 같은 `commentUuid`로 답글을 펼친다.

```json
{
  "commentUuid": "cc000000-0000-4000-8000-000000000001",
  "postUuid": "550e8400-e29b-41d4-a716-446655440001",
  "parentCommentUuid": null,
  "depth": 1,
  "author": null,
  "content": null,
  "deleted": true,
  "createdAt": "2026-12-06T10:00:00+09:00",
  "updatedAt": null,
  "likeCount": 0,
  "replyCount": 1,
  "likedByMe": null,
  "isMine": false,
  "isMyHospital": false,
  "canEdit": false,
  "canDelete": false,
  "canReply": false
}
```

**댓글 수정 중 답글이 생긴 경우** — 저장 시점에 하위 답글이 있으면 수정 요청은 `409`다. 5단계 작성과 서로 다른 오류 코드를 사용한다.

```json
{"code":"COMMENT_HAS_REPLIES","message":"답글이 있는 댓글은 수정할 수 없습니다."}
```

**Kafka 접수 실패** — 좋아요 명령을 브로커가 내구성 있게 기록했는지 확인할 수 없으면 503으로 응답한다. 클라이언트는 같은 키로 재시도한다.

```json
{"code":"SERVICE_UNAVAILABLE","message":"좋아요 요청의 접수를 확인하지 못했습니다."}
```

**집계 검증** — 같은 사용자·대상 명령을 같은 파티션에서 순서대로 소비한다. 같은 `requestUuid`를 중복 제거하고, 처리 기록·실제 관계 변화·수 변경을 한 DB 트랜잭션으로 반영한 뒤 오프셋을 커밋한다. 등록 A → 취소 B → A 재전송의 최종 상태는 해제, 순증가는 0이다.

<a id="decisions"></a>

## 구현 전 확정 또는 조율할 사항

| 항목 | 구현에 적용할 구분 |
| --- | --- |
| 제목과 본문 | 게시글 등록에는 제목과 본문이 필수다. 입력 길이와 공백 기준은 D08과 DB 저장 한도를 함께 적용한다. |
| 댓글 목록과 집계 | 삭제 자리 표시의 집계 여부, 인기순 동률 처리와 답글 순서를 확정한다. |
| 역할·권한 | 댓글의 병원 소속 표시와 편집 권한을 각각 판정한다. 좋아요의 `actor_role`과 로그인 역할 매핑을 확인한다. |
| 배포 호환성 | 공개 조회에 선택 인증을 연결하고 댓글 작성자의 신원과 깊이는 서버에서 결정한다. 좋아요 배치 주기와 재시도 키 보관 기간을 정한다. |

이 문서는 로컬 자료 기준 개발 계약이다. 배포 Gateway·실제 서비스·Kafka 배치에 대한 통합 검증은 구현 후 수행한다.
