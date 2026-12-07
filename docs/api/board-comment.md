# Board·Comment API 명세

[서비스별 Kafka·일반 API 구현 TODO](board-comment-todo.md) · [개발용 체크리스트와 API별 HTTP·JSON 예시](board-comment-contract-checklist.md)

사용자·수의사 앱과 병원관리자 웹의 커뮤니티 화면에 필요한 HTTP 계약이다. Board는 20개, Comment는 9개다. **게시글·댓글 좋아요의 등록과 취소, 게시글 조회수는 Kafka 컨슈머가 배치로 DB에 반영한다.** 나머지 성공 응답은 각 표에서 설명하는 결과를 뜻한다. 아래 경로·필드·상태 코드는 화면 기준 설계안이다.

경로·쿼리·요청·응답에서 리소스 식별자는 `boardUuid`, `categoryUuid`, `postUuid`, `commentUuid`, `parentCommentUuid`, `draftUuid`처럼 대상 이름에 `Uuid`를 붙인 UUID 문자열이다. 조회와 연결에는 대상의 고유한 `uuid`를 사용한다. 같은 서비스의 외래키는 `*_uuid`에서 대상의 `uuid`를 참조하고, 다른 서비스의 리소스는 소유 서비스의 UUID로 조회한다. 요청의 식별자가 UUID 형식에 맞지 않으면 400을 반환한다. 사용자 UUID는 인증 정보에서, 관리자 작업의 병원 범위는 확인된 소속에서 결정한다. 목록은 `page`, `size`를 받고 공통 `Page<T>`를 반환한다. [공통 응답·인증](README.md#공통-계약) · [UUID 참조 기준](../erd/svc_community.md#uuid-참조-기준)

## Board

Gateway 기본 경로는 `/board-service/api`다. 현재 게시글 생성 요청의 필수 필드는 `boardUuid`, `title`, `content`다. 목록은 `boardUuid`로 조회하고 상세·수정·삭제는 경로에 `postUuid`를 사용한다. 아래 표의 카테고리 입력·필터·응답은 후속 기능이다.

| 메서드 | 경로 | 권한 | 요청과 성공 결과 |
| --- | --- | --- | --- |
| GET | `/boards` | 공개 | 200. 게시판 UUID와 이름 목록 |
| GET | `/boards/{boardUuid}/categories` | 공개 | 200. 글쓰기·목록 필터에 사용할 카테고리 UUID와 이름 목록 |
| GET | `/posts` | 공개 | `boardUuid` 필수. 선택 필터 `categoryUuid`, 본문·작성자 검색어 `q`, 프로필의 `authorUuid`. 200. 최신순 피드와 필터 적용 후 총건수. ‘전체’는 카테고리 생략, 검색 결과 없음은 빈 페이지 |
| GET | `/posts/{postUuid}` | 공개 | 200. 본문·작성자·카테고리와 집계값. 상세 화면 열람 시 조회 이벤트를 발행한다. 관리자 이전글·다음글은 목록과 같은 검색·필터·권한 범위에서 UUID와 본문 미리보기를 제공한다. |
| POST | `/posts` | 로그인 | `boardUuid`, `categoryUuid`, `content`, 선택 `draftUuid`. 201. 발행한 글. 같은 초안·발행 요청을 재시도해도 글은 하나만 생성한다. |
| PATCH | `/posts/{postUuid}` | 작성자·권한 있는 병원관리자 | `categoryUuid`, `content` 중 변경할 값. 병원관리자는 선택 `editReason` 최대 30자. 200. 변경값과 수정 시각 |
| DELETE | `/posts/{postUuid}` | 작성자·권한 있는 병원관리자 | 204. 삭제한 글은 공개 조회에서 제외 |
| PUT | `/posts/{postUuid}/like` | 로그인 | 좋아요 등록 접수. 202, `requestedLiked=true` |
| DELETE | `/posts/{postUuid}/like` | 로그인 | 좋아요 취소 접수. 202, `requestedLiked=false` |
| PUT | `/posts/{postUuid}/bookmark` | 로그인 | 200. `bookmarkedByMe=true`. 같은 요청을 반복해도 한 건 |
| DELETE | `/posts/{postUuid}/bookmark` | 로그인 | 204. 내 북마크 해제 |
| GET | `/me/posts` | 로그인 | `filter=authored`, `liked`, `bookmarked` 중 하나. 200. 탭별 내 게시글 목록. `liked`는 배치 반영 기준 |
| POST | `/post-drafts` | 로그인 | 작성 중인 카테고리·본문을 저장한다. 201. `draftUuid`, `savedAt`, `expiresAt`. 초안에는 미완성 입력도 허용 |
| GET | `/post-drafts` | 로그인 | 200. 접근 가능한 초안을 최근 저장순으로 조회. 앱은 첫 항목, 관리자 웹은 소속 병원에서 접근 가능한 목록 사용 |
| GET | `/post-drafts/{draftUuid}` | 초안 접근 권한 | 200. 이어 쓸 카테고리·본문과 만료 시각 |
| PATCH | `/post-drafts/{draftUuid}` | 초안 편집 권한 | 200. 변경한 초안과 저장·만료 시각. 화면 보관 기간은 3일 |
| GET | `/admin/hospital/posts` | 병원관리자 | 소속 병원의 카테고리·검색어·게시상태 필터. 200. 발행 글과 초안을 구분한 목록 및 총건수 |
| GET | `/posts/{postUuid}/revisions` | 권한 있는 병원관리자 | 200. 편집자·시각·변경 항목·수정 사유를 최근순으로 페이지 조회 |
| PUT | `/posts/{postUuid}/edit-lock` | 권한 있는 병원관리자 | 편집 시작·갱신. 200. 편집 권한 만료 시각. 다른 관리자가 편집 중이면 409와 화면에 표시할 편집자 |
| DELETE | `/posts/{postUuid}/edit-lock` | 편집 잠금 보유자 | 204. 편집 종료. 중단된 세션의 잠금은 만료 시 해제 |

피드에는 `postUuid`, `boardUuid`, 카테고리(`categoryUuid`, 이름), `contentPreview`, 작성자(`memberUuid`, 유형, 표시명), 작성·수정 시각, `commentCount`, `likeCount`, `viewCount`, `likedByMe`, `bookmarkedByMe`가 필요하다. 공개 글을 비회원이 조회하면 개인 상태 두 값은 `null`이다. 상세는 전체 본문을 반환한다. 화면 원안의 글 입력은 카테고리와 본문 최대 1,000자이며, 제목 필수 여부는 기존 PRD와 조정할 항목이다. [PRD COM-01](../prd.md#67-커뮤니티--com)

## Comment

Gateway 기본 경로는 `/comment-service/api`다. 답글에도 댓글과 같은 수정·삭제·좋아요 계약을 적용한다.

| 메서드 | 경로 | 권한 | 요청과 성공 결과 |
| --- | --- | --- | --- |
| GET | `/posts/{postUuid}/comments` | 공개 | `sort=popular` 또는 `latest`. 200. 공개 글의 최상위 댓글 페이지. 인기순의 좋아요 수는 마지막 배치 반영값 |
| GET | `/comments/{commentUuid}/replies` | 로그인 | 200. 원글 접근 권한을 확인한 뒤 직계 답글 페이지 반환 |
| POST | `/posts/{postUuid}/comments` | 로그인 | `content`, 선택 `parentCommentUuid`. 부모 생략 시 최상위 댓글. 201. 생성한 댓글·부모 UUID와 깊이. 다른 글의 부모는 400, 5단계 작성은 409 |
| PATCH | `/comments/{commentUuid}` | 작성자 | `content`. 200. 수정한 댓글과 수정 시각. 하위 답글이 있으면 409 |
| DELETE | `/comments/{commentUuid}` | 작성자 | 204. 답글이 남으면 삭제 표시를 유지하고, 없으면 목록에서 숨김 |
| PUT | `/comments/{commentUuid}/like` | 로그인 | 좋아요 등록 접수. 202, `requestedLiked=true` |
| DELETE | `/comments/{commentUuid}/like` | 로그인 | 좋아요 취소 접수. 202, `requestedLiked=false` |
| GET | `/me/comments` | 로그인 | `filter=authored` 또는 `liked`. 200. 댓글 UUID·본문·작성자·시각과 원글 UUID·미리보기. `liked`는 배치 반영 기준 |
| GET | `/admin/hospital/comments` | 병원관리자 | 200. 소속 병원에서 작성한 댓글과 권한 범위 내 원글 미리보기 페이지 |

댓글 응답은 `commentUuid`, `postUuid`, `parentCommentUuid`, `depth`, 작성자(`memberUuid` 포함), 본문, 삭제 여부, 작성·수정 시각, `likeCount`, `replyCount`, `likedByMe`를 포함한다. 비회원의 `likedByMe`는 `null`이다. 댓글 자체의 조회수는 집계 대상에 포함하지 않는다.

## Kafka 배치 계약

### 좋아요 등록·취소

1. 서버는 인증과 대상 접근 권한을 확인한다. PUT은 등록, DELETE는 취소라는 **목표 상태**를 담는다. 요청 본문은 비워 둔다. 클라이언트는 사용자 동작마다 UUID 형식의 `Idempotency-Key`를 만들고 네트워크 재시도에는 같은 키를 사용한다.
2. Kafka의 내구성 있는 기록을 확인한 뒤 **202 Accepted**를 반환한다. `requestUuid`는 해당 동작의 키, `requestedLiked`는 접수한 목표 상태다. 응답에 확정된 `likedByMe`나 `likeCount`를 넣지 않는다. 인증 누락은 401, 접근 불가·부재는 404, 키 형식 오류는 400이다. Kafka 기록 성공 여부를 확인할 수 없으면 503이며, 같은 키로 재시도할 수 있다.
3. 좋아요 명령에는 `requestUuid`, 대상의 `postUuid` 또는 `commentUuid`, 인증에서 얻은 `actorUuid`, `requestedLiked`를 담는다. 같은 대상 유형·대상 UUID·사용자 UUID의 명령은 같은 파티션에서 기록 순서대로 처리한다. 서로 다른 명령이 경합하면 뒤에 기록된 목표 상태가 적용된다. 같은 동작의 재전송·재처리는 중복으로 제외해 예전 등록의 재시도가 이후 취소를 되돌리지 않게 한다.
4. 컨슈머는 한 배치에서 처리한 명령의 `requestUuid`, 사용자별 좋아요 관계, 대상별 카운트 증감을 같은 DB 트랜잭션으로 반영한다. DB 커밋 후 Kafka 오프셋을 커밋한다. 관계가 실제로 변한 경우에만 수를 바꾼다. 최초 미등록 상태에서 등록 → 등록 → 취소를 처리하면 최종 상태는 미등록, 순증감은 0이다. 배치 처리 전에 삭제된 대상을 다시 노출하거나 좋아요로 복구하지 않는다.

등록 접수 예시. 취소 응답은 `requestedLiked`가 `false`다.

```json
{"data":{"requestUuid":"90103d91-8ca2-42dd-a142-33ed710ea350","requestedLiked":true}}
```

게시글·댓글 조회의 `likedByMe`·`likeCount`, 좋아요 한 목록과 댓글 인기순은 DB에 반영된 값을 읽는다. 202 직후에는 이전 값이 보일 수 있다. 화면은 가장 최근 동작을 임시 표시하고, 뒤늦게 도착한 이전 요청의 응답으로 하트를 되돌리지 않는다. 북마크, 글·댓글 작성, 수정·삭제의 응답 시점은 각 API 표를 따른다.

### 게시글 조회수

조회수를 위한 별도 공개 쓰기 API는 두지 않는다. 상세 화면이 열릴 때 `GET /posts/{postUuid}`에 UUID 형식의 `X-View-Uuid`를 보내는 방식을 제안한다. 접근 가능한 게시글을 성공적으로 읽은 경우에만 Board가 `postUuid`와 헤더에서 받은 `viewUuid`를 담아 조회 이벤트를 발행한다. 상세 응답은 200이며 `viewCount`는 마지막 DB 배치 결과다. 방금 발생한 열람은 다음 배치에서 반영될 수 있다.

- 같은 화면 열람의 네트워크 재시도는 같은 열람 UUID를 사용한다. 컨슈머는 중복 이벤트를 먼저 제거하고 게시글 UUID별로 합산해 DB에 반영한다. 중복 처리 기록과 카운트 갱신은 한 트랜잭션으로 커밋한다.
- 제안 기본값은 새로고침·재방문으로 상세 화면을 새로 열면 1회 추가하는 것이다. 목록 조회, 미리 가져오기, 내부 권한 확인, 좋아요 상태만 재조회하는 요청은 열람 UUID를 보내지 않는다. 실패·삭제·숨김 글 조회도 집계하지 않는다.
- 집계 지연 중에도 상세 읽기는 제공한다. 발행 장애는 기록하고 같은 열람 UUID로 재시도한다. 배치 주기·크기, 발행 재시도 보관 기간, 사용자별 반복 열람 제한은 운영값으로 별도 결정한다.
