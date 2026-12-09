# 게시글 API 7개 · 요청·응답 상세 명세

Gateway 기본 경로는 `/board-service/api`다. 현재 컨트롤러에는 등록·목록·상세·수정·삭제 경로가 있고, 좋아요 등록·취소는 신규 작업이다. 아래 체크박스는 목표 계약까지 검증했을 때 표시한다. [게시글 정책](../prd.md#67-커뮤니티--com)

| 기능 | 메서드·경로 | 권한 | 성공 응답 |
| --- | --- | --- | --- |
| [게시글 등록](#post-create) | `POST /posts` | 로그인 | 201 · 게시글 상세 |
| [게시글 목록 조회](#post-list) | `GET /posts` | 공개 | 200 · 게시글 페이지 |
| [게시글 상세 조회](#post-detail) | `GET /posts/{postUuid}` | 공개 | 200 · 본문을 포함한 게시글 상세 |
| [게시글 수정](#post-edit) | `PATCH /posts/{postUuid}` | 작성자 | 200 · 수정된 게시글 상세 |
| [게시글 삭제](#post-delete) | `DELETE /posts/{postUuid}` | 작성자 | 204 · 본문 없음 |
| [게시글 좋아요 등록](#like-add) | `PUT /posts/{postUuid}/like` | 로그인 | 202 · `requestUuid`, `requestedLiked=true` |
| [게시글 좋아요 취소](#like-remove) | `DELETE /posts/{postUuid}/like` | 로그인 | 202 · `requestUuid`, `requestedLiked=false` |

## 요청과 응답을 읽는 방법

클라이언트는 로컬 기준 `http://localhost:8080/board-service/api`로 요청한다. 아래 HTTP 예시에서 토큰과 UUID를 실제 환경의 값으로 바꾼다. 경로의 `postUuid`는 본문에 반복하지 않는다. URI에 넣는 한글 검색어는 UTF-8로 URL 인코딩한다.

| 전송 규칙 | 값과 의미 |
| --- | --- |
| 인증 | 보호 API는 `Authorization: Bearer <accessToken>`이 필수다. 작성자 UUID는 인증에서 결정한다. `X-Account-Id`는 Gateway가 서비스에 전달하는 내부 헤더다. |
| JSON 본문 | 등록·수정에 `Content-Type: application/json`을 보낸다. 나머지 5개 요청은 본문이 없다. |
| 식별자와 시각 | UUID는 하이픈을 포함한 36자 문자열이다. 응답 시각은 오프셋을 포함한 ISO 8601 문자열이다. |
| 성공 본문 | 아래 예시의 `data`는 목표 계약에서 보장하는 값이다. 현재 Board의 JSON 래퍼에는 `status`(HTTP 상태와 같은 정수), `message`(문자열), `data`가 있다. 삭제 성공은 본문이 0바이트다. |
| 오류 본문 | 아래 오류 표의 `code`는 목표 계약의 기계 판독용 값이다. 현재 Board 예외 처리기는 HTTP 상태와 함께 `{"status":404,"message":"게시글을 찾을 수 없습니다.","data":null}` 형식으로 반환한다. Gateway 인증 실패는 Gateway에서 응답한다. |

**현재 코드와 목표 계약.** 등록 요청에는 `boardUuid`, `title`, `content`가 필요하고, 수정 요청에는 `title` 또는 `content`가 필요하다. 목록·상세는 카테고리 한 개 또는 null을 반환한다. 작성자 응답에는 `memberUuid`, `nickname`, `profileMedia`가 있으며 현재 `profileMedia`는 null이다. 카테고리 입력·첨부 연결·등록 멱등성, 응답의 반응 집계 필드, 좋아요 등록·취소는 후속 작업이다. [커뮤니티 계약](community.md#데이터-모델) · [공통 응답과 인증](README.md#공통-계약)

<a id="post-response-fields"></a>

## 게시글 응답 필드

목록에서는 아래 값이 `data.content[]`의 각 항목에 들어간다. 등록·상세·수정에서는 같은 값이 `data` 바로 아래에 있고, 전체 본문과 첨부가 추가된다. 표의 필드는 목표 응답에 포함되며, 타입에 `null`이 명시된 경우만 값이 비어 있을 수 있다.

| JSON 필드 | 타입 | 의미 |
| --- | --- | --- |
| `postUuid` | UUID 문자열 | 게시글 식별자. 상세·수정·삭제·좋아요 요청의 경로에 사용한다. |
| `boardUuid` | UUID 문자열 | 게시판 식별자. 목록의 `boardUuid` 필터와 같은 값이다. |
| `category` | 객체 또는 null | 글에 지정한 카테고리 한 개. 카테고리를 저장하지 않은 기존 글은 null을 허용한다. |
| `category.categoryUuid`, `category.name` | UUID 문자열, 문자열 | 카테고리 식별자와 화면 표시명. 예를 들어 `name`은 `"일상"`이다. |
| `title` | 문자열 | 게시글 제목. |
| `author` | 객체 | 작성자의 공개 프로필. |
| `author.memberUuid`, `author.nickname` | UUID 문자열, 문자열 | 작성자 공개 식별자와 닉네임. 닉네임 조회값이 없으면 현재 조회 SQL은 `"알 수 없는 사용자"`를 사용한다. |
| `author.profileMedia` | MediaRef 객체 또는 null | 작성자의 프로필 미디어. 없으면 null이다. |
| `likeCount` | 0 이상 정수 | DB에 반영된 좋아요 수. 새 글은 0이며, 좋아요 접수 직후에는 이전 값이 보일 수 있다. |
| `commentCount` | 0 이상 정수 | 게시글의 댓글·답글 수. 삭제 자리 표시를 집계하는 기준은 커뮤니티 명세의 제안 단계다. |
| `likedByMe` | 불리언 또는 null | 비회원은 null. 로그인 회원은 마지막 배치 기준으로 좋아하면 true, 좋아하지 않으면 false다. 공개 조회에서 회원 신원을 전달하는 Gateway 연동이 필요하다. |
| `createdAt`, `updatedAt` | 시각 문자열, 시각 문자열 또는 null | 작성 시각과 마지막 수정 시각. 처음 등록한 글의 `updatedAt`은 null이다. |
| `content` (상세만) | 문자열 | 게시글 전체 본문. 페이지 객체의 `content`는 게시글 **배열**이다. |
| `media` (상세만) | MediaRef 객체 배열 | 표시 순서대로 정렬한 첨부. 첨부가 없으면 빈 배열 `[]`이다. |

**MediaRef.** 프로필과 첨부 항목은 같은 형식을 쓴다. `mediaId`는 식별자 문자열, `fileName`은 파일명, `contentType`은 MIME 타입, `fileSize`는 바이트 단위 정수, `fileUrl`은 파일 조회 경로 문자열이다. 쓰기 요청의 배열 필드명은 `mediaUuids`다. [미디어 필드와 용량 제한](media.md#데이터-모델)

게시글 첨부 정책은 이미지(JPEG·PNG·WebP) 파일당 최대 10,000,000바이트, MP4 파일당 최대 100,000,000바이트이며 합산 최대 5개다. 예를 들어 이미지 한 장을 첨부한 글에는 `media[0].fileSize`로 실제 파일 크기가 내려온다. 저장된 순서대로 화면에 표시한다.

<a id="post-create"></a>

### 게시글 등록 · `POST /posts`

- [ ] 첨부 없는 글 등록 경로가 있다. 카테고리 입력·첨부 연결·중복 등록 방지는 보완 대상이다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 헤더 | `Authorization` | 문자열 | 필수 | `Bearer <accessToken>`. 유효한 로그인 토큰. |
| 헤더 | `Content-Type` | 문자열 | 필수 | `application/json`. |
| 헤더 | `Idempotency-Key` | UUID 문자열 | 필수(목표) | 사용자 동작마다 새 UUID를 만들고 네트워크 재시도에는 같은 키를 재사용한다. |
| 본문 | `boardUuid` | UUID 문자열 | 필수 | 글을 등록할 게시판. |
| 본문 | `categoryUuid` | UUID 문자열 | 목표 필수 | 선택한 카테고리. 현재 등록 VO는 이 필드를 저장하지 않는다. |
| 본문 | `title` | 문자열 | 필수 | 현재 검증은 유니코드 코드 포인트 1~200개이며 공백만 있는 값은 400이다. |
| 본문 | `content` | 문자열 | 필수 | 현재 검증은 공백만 있는 값을 거부하고 UTF-8 기준 최대 65,535바이트다. 제품의 세부 입력 정책은 D08에서 결정한다. |
| 본문 | `mediaUuids` | UUID 문자열 배열 | 선택 | 본인이 업로드한 미디어의 최종 표시 순서. 첨부 없음은 생략 또는 `[]`. 최대 5개가 목표이며 현재 등록은 첨부 없는 경우만 허용한다. |

현재 요청 VO 기준 최소 본문은 `{"boardUuid":"bd000000-0000-4000-8000-000000000001","title":"안녕하세요","content":"반갑습니다."}`이다. 아래는 카테고리와 멱등성까지 연결한 목표 요청이다.

```http
POST /board-service/api/posts HTTP/1.1
Host: localhost:8080
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-330000000005
Content-Type: application/json

{
  "boardUuid": "bd000000-0000-4000-8000-000000000001",
  "categoryUuid": "ca000000-0000-4000-8000-000000000001",
  "title": "안녕하세요",
  "content": "반갑습니다.",
  "mediaUuids": []
}
```

**성공 응답 `201 Created`**

`data`는 생성된 [게시글 상세](#post-response-fields)다. 클라이언트는 `data.postUuid`로 새 글을 연다. 첨부 연동 시 모든 파일이 연결되고 공개된 뒤 201을 반환한다. 공통 설계안의 `Location`은 `/board-service/api/posts/{생성된 postUuid}`이며 현재 컨트롤러는 이 헤더를 설정하지 않는다.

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

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 필수 필드 누락, UUID 형식 또는 제목·본문 검증 실패. |
| 401 | `UNAUTHORIZED` | 인증 누락·실패. |
| 404 | `NOT_FOUND` | 게시판 또는 요청한 카테고리가 없음. |
| 409 | `IDEMPOTENCY_CONFLICT` | 같은 등록 키로 다른 입력 전송. |
| 409 | `MEDIA_NOT_READY` | 첨부 연결에 필요한 파일이 준비되지 않음. |
| 422 | `ATTACHMENT_LIMIT_EXCEEDED` | 첨부 제한 초과. |

`409` 응답 본문 예시

```json
{"code":"IDEMPOTENCY_CONFLICT","message":"같은 등록 키에 다른 요청값이 전달되었습니다."}
```

<a id="post-list"></a>

### 게시글 목록 조회 · `GET /posts`

- [ ] 최신순·좋아요순 페이지 조회를 지원한다. 카테고리 필터와 응답의 반응 집계 필드는 후속 작업이다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 헤더 | `Authorization` | 문자열 | 선택 | 공개 조회. 생략하면 비회원이고, 선택 인증 연동 후 유효한 토큰을 보내면 회원별 `likedByMe`를 받는다. |
| 쿼리 | `boardUuid` | UUID 문자열 | 필수 | 목록을 조회할 게시판. |
| 쿼리 | `categoryUuid` | UUID 문자열 | 선택·목표 | 이 카테고리만 조회. 생략하면 전체 카테고리. |
| 쿼리 | `q` | 문자열 | 선택·목표 | 본문·작성자 검색어. 생략하면 검색 조건 없음. |
| 쿼리 | `authorUuid` | UUID 문자열 | 선택·목표 | 특정 작성자로 제한. 응답의 `author.memberUuid`에 대응한다. |
| 쿼리 | `page` | 정수 | 선택 | 0 이상. 기본 0(첫 페이지). |
| 쿼리 | `size` | 정수 | 선택 | 1~100. 기본 20. |
| 쿼리 | `sort` | 문자열 | 선택 | `latest`(기본)는 작성 시각 내림차순, `popular`는 배치 반영 좋아요 수 내림차순. 좋아요 수가 같으면 최신순, 작성 시각도 같으면 내부 ID 내림차순. |

요청 본문 없음. 아래 예시는 기본 최신순이다. 같은 URL에 `&sort=popular`를 붙이면 DB에 반영된 게시글 좋아요 수가 많은 순서로 조회한다. 현재 지원하는 쿼리는 `boardUuid`, `page`, `size`, `sort`다. 지원하지 않는 정렬값은 400을 반환한다.

```http
GET /board-service/api/posts?boardUuid=bd000000-0000-4000-8000-000000000001&page=0&size=20 HTTP/1.1
Host: localhost:8080
```

**성공 응답 `200 OK`**

`data`는 페이지 객체 한 개다. 배열의 각 항목은 [게시글 요약](#post-response-fields)이다.

| 응답 필드 | 타입 | 의미 |
| --- | --- | --- |
| `data.content` | 게시글 요약 배열 | 현재 페이지에 포함된 글. 일치하는 글이 없거나 페이지 범위를 넘으면 `[]`. |
| `data.page`, `data.size` | 정수, 정수 | 요청한 페이지 번호와 페이지당 최대 건수. 실제 반환 개수는 `content` 배열 길이다. |
| `data.totalElements` | 0 이상 정수 | 모든 필터를 적용한 전체 글 수. 페이지를 넘겨도 유지된다. |
| `data.totalPages` | 0 이상 정수 | 전체 페이지 수. 총건수가 0이면 0이다. |
| `data.hasNext` | 불리언 | 다음 페이지가 있으면 true, 마지막이거나 빈 결과면 false다. |

```json
{
  "data": {
    "content": [
      {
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
        "updatedAt": null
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

**빈 결과 예시 · `200 OK`** — 현재 Board의 `status`, `message`, `data` 래퍼까지 포함한 형태다.

```json
{"status":200,"message":"요청에 성공했습니다.","data":{"content":[],"page":0,"size":20,"totalElements":0,"totalPages":0,"hasNext":false}}
```

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 필수 게시판 UUID 누락 또는 형식 오류. |
| 400 | `INVALID_FILTER` | page·size 범위 오류 또는 지원하지 않는 sort(목표 계약). |
| 404 | `NOT_FOUND` | 게시판 또는 선택한 카테고리가 없음. 존재하는 게시판의 빈 목록은 200이다. |

`400` 응답 본문 예시

```json
{"code":"INVALID_FILTER","message":"size는 1~100 범위여야 합니다."}
```

<a id="post-detail"></a>

### 게시글 상세 조회 · `GET /posts/{postUuid}`

- [ ] 상세 조회 경로가 있다. 좋아요 수와 로그인별 반응은 보완 대상이다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 경로 | `postUuid` | UUID 문자열 | 필수 | 대상 게시글의 UUID. |
| 헤더 | `Authorization` | 문자열 | 선택 | 공개 조회. 생략하면 비회원이고, 선택 인증 연동 후 유효한 토큰을 보내면 회원별 `likedByMe`를 받는다. |

쿼리와 요청 본문 없음. 회원 토큰을 생략한 공개 글 조회 예시다.

```http
GET /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
Host: localhost:8080
```

**성공 응답 `200 OK`**

`data`는 [게시글 상세](#post-response-fields)다. 목록에서 보던 글의 UUID로 전체 `content`와 순서가 있는 `media`를 읽는다. 아래 비회원 예시의 `likedByMe`는 `null`이다.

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

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 경로 UUID 형식 오류. |
| 404 | `NOT_FOUND` | 대상이 없거나 삭제·숨김 등으로 공개할 수 없음. |

`404` 응답 본문 예시

```json
{"code":"NOT_FOUND","message":"게시글을 찾을 수 없습니다."}
```

<a id="post-edit"></a>

### 게시글 수정 · `PATCH /posts/{postUuid}`

- [ ] 작성자의 제목·본문 수정 경로가 있다. 첨부 교체·제거는 연동 대상이다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 경로 | `postUuid` | UUID 문자열 | 필수 | 대상 게시글의 UUID. |
| 헤더 | `Authorization` | 문자열 | 필수 | `Bearer <accessToken>`. 유효한 로그인 토큰. |
| 헤더 | `Content-Type` | 문자열 | 필수 | `application/json`. |
| 본문 | `title` | 문자열 | 변경 시 | 생략하면 기존 제목 유지. 명시적 null은 400. 현재 검증은 유니코드 코드 포인트 1~200개이며 공백만 있는 값은 400이다. |
| 본문 | `content` | 문자열 | 변경 시 | 생략하면 기존 본문 유지. 명시적 null은 400. 현재 검증은 공백만 있는 값을 거부하고 UTF-8 기준 최대 65,535바이트다. 제품의 세부 입력 정책은 D08에서 결정한다. |
| 본문 | `mediaUuids` | UUID 문자열 배열 | 선택·목표 | 생략하면 기존 첨부 유지, `[]`는 전부 해제, 값이 있으면 지정 순서로 교체. 현재는 빈 배열을 포함한 첨부 변경도 지원하지 않는다. |

작성자 토큰으로 변경할 필드만 보낸다. 최소 한 개의 변경 필드가 필요하다. 아래 예시에서는 제목만 바꾸므로 본문은 유지된다.

```http
PATCH /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <액세스 토큰>
Content-Type: application/json

{
  "title": "수정한 제목"
}
```

**성공 응답 `200 OK`**

`data`는 수정 후의 [게시글 상세](#post-response-fields)다. `postUuid`와 `createdAt`은 유지되고 `updatedAt`은 수정 시각이다.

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

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `EMPTY_UPDATE` | 변경 필드가 없는 `{}` 전송. |
| 400 | `VALIDATION_ERROR` | 제목·본문이 null, 공백뿐이거나 허용 길이 초과. |
| 401 | `UNAUTHORIZED` | 인증 누락·실패. |
| 403 | `FORBIDDEN` | 로그인한 회원이 다른 작성자의 게시글을 수정하려 함. |
| 404 | `NOT_FOUND` | 게시글이 없거나 삭제됨. |
| 422 | `ATTACHMENT_LIMIT_EXCEEDED` | 첨부 연동 후 허용 개수·한도 초과. |

`400` 응답 본문 예시

```json
{"code":"EMPTY_UPDATE","message":"수정할 제목이나 본문을 입력해 주세요."}
```

<a id="post-delete"></a>

### 게시글 삭제 · `DELETE /posts/{postUuid}`

- [ ] 작성자 소프트 삭제 경로가 있다. 삭제 후 공개 목록·상세·첨부 접근 차단을 확인한다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 경로 | `postUuid` | UUID 문자열 | 필수 | 대상 게시글의 UUID. |
| 헤더 | `Authorization` | 문자열 | 필수 | `Bearer <accessToken>`. 유효한 로그인 토큰. |

쿼리와 요청 본문 없음. 작성자의 토큰이 삭제 권한을 결정한다.

```http
DELETE /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001 HTTP/1.1
Host: localhost:8080
Authorization: Bearer <액세스 토큰>
```

**성공 응답 `204 No Content`**

삭제된 글은 공개 목록·상세에서 제외한다. 성공 시 JSON 파싱을 건너뛴다. 같은 글을 다시 삭제하면 현재 소프트 삭제 조건에서 404가 된다.

```http
HTTP/1.1 204 No Content
```

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 경로 UUID 형식 오류. |
| 401 | `UNAUTHORIZED` | 인증 누락·실패. |
| 404 | `NOT_FOUND` | 글이 없거나 이미 삭제됐거나 요청자가 작성자가 아님. |

`404` 응답 본문 예시

```json
{"code":"NOT_FOUND","message":"게시글을 찾을 수 없습니다."}
```

<a id="like-add"></a>

### 게시글 좋아요 등록 · `PUT /posts/{postUuid}/like`

- [ ] 신규. Kafka 기록을 확인한 뒤 접수하고 배치에서 회원별 좋아요를 반영한다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 경로 | `postUuid` | UUID 문자열 | 필수 | 대상 게시글의 UUID. |
| 헤더 | `Authorization` | 문자열 | 필수 | `Bearer <accessToken>`. 유효한 로그인 토큰. |
| 헤더 | `Idempotency-Key` | UUID 문자열 | 필수(목표) | 사용자 동작마다 새 UUID를 만들고 네트워크 재시도에는 같은 키를 재사용한다. |

쿼리와 요청 본문 없음. 같은 등록 동작을 재전송할 때는 같은 키를 쓴다. 사용자 식별자와 좋아요 여부는 본문으로 보내지 않는다.

```http
PUT /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001/like HTTP/1.1
Host: localhost:8080
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea350
```

**성공 응답 `202 Accepted`**

Kafka 기록을 확인한 뒤 접수 결과를 반환한다. `data.requestUuid`(UUID 문자열)는 요청의 `Idempotency-Key`와 같은 값이다. `data.requestedLiked`(불리언)는 등록 목표 상태로 항상 `true`다. 실제 `likedByMe`와 `likeCount`는 배치 반영 후 목록·상세에서 확인한다.

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea350",
    "requestedLiked": true
  }
}
```

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 요청 키 누락 또는 키·경로 UUID 형식 오류. |
| 401 | `UNAUTHORIZED` | 인증 누락·실패. |
| 404 | `NOT_FOUND` | 글이 없거나 접근 불가. |
| 503 | `SERVICE_UNAVAILABLE` | Kafka 기록 여부 확인 실패. 같은 키로 재시도. |

`503` 응답 본문 예시

```json
{"code":"SERVICE_UNAVAILABLE","message":"좋아요 요청의 접수를 확인하지 못했습니다."}
```

<a id="like-remove"></a>

### 게시글 좋아요 취소 · `DELETE /posts/{postUuid}/like`

- [ ] 신규. 취소에는 새 키를 발급하고 같은 취소의 재시도에는 같은 키를 사용한다.

**요청 필드**

| 위치 | 이름 | 타입 | 필수 여부 | 값·검증 규칙 |
| --- | --- | --- | --- | --- |
| 경로 | `postUuid` | UUID 문자열 | 필수 | 대상 게시글의 UUID. |
| 헤더 | `Authorization` | 문자열 | 필수 | `Bearer <accessToken>`. 유효한 로그인 토큰. |
| 헤더 | `Idempotency-Key` | UUID 문자열 | 필수(목표) | 사용자 동작마다 새 UUID를 만들고 네트워크 재시도에는 같은 키를 재사용한다. |

쿼리와 요청 본문 없음. 취소는 등록과 다른 동작이므로 새 키를 발급한다. 같은 취소 요청의 재전송에는 이 취소 키를 쓴다.

```http
DELETE /board-service/api/posts/550e8400-e29b-41d4-a716-446655440001/like HTTP/1.1
Host: localhost:8080
Authorization: Bearer <액세스 토큰>
Idempotency-Key: 90103d91-8ca2-42dd-a142-33ed710ea351
```

**성공 응답 `202 Accepted`**

Kafka 기록을 확인한 뒤 접수 결과를 반환한다. `data.requestUuid`(UUID 문자열)는 요청의 `Idempotency-Key`와 같은 값이다. `data.requestedLiked`(불리언)는 취소 목표 상태로 항상 `false`다. 실제 `likedByMe`와 `likeCount`는 배치 반영 후 목록·상세에서 확인한다.

```json
{
  "data": {
    "requestUuid": "90103d91-8ca2-42dd-a142-33ed710ea351",
    "requestedLiked": false
  }
}
```

**실패 응답 · 목표 계약**

| HTTP | 코드 | 발생 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_ERROR` | 요청 키 누락 또는 키·경로 UUID 형식 오류. |
| 401 | `UNAUTHORIZED` | 인증 누락·실패. |
| 404 | `NOT_FOUND` | 글이 없거나 접근 불가. |
| 503 | `SERVICE_UNAVAILABLE` | Kafka 기록 여부 확인 실패. 같은 키로 재시도. |

`400` 응답 본문 예시

```json
{"code":"VALIDATION_ERROR","message":"Idempotency-Key에 UUID가 필요합니다."}
```
