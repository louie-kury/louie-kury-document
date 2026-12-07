# Board·Comment API 구현 현황과 배포 TODO

API별 체크박스, 필드 타입·필수 여부, 전체 HTTP 요청과 JSON 응답 예시는 [개발용 요청·응답 체크리스트](board-comment-contract-checklist.md)에서 확인한다. 아래 표는 원격 `dev`를 기준으로 로컬에 반영한 UUID 변경까지 포함한다. 배포 이미지와 운영 DB의 적용 여부는 별도로 확인해야 한다. [전체 API 명세](board-comment.md)

| 서비스 | 명세 충족 | 기존 기능 수정 | 경로만 선언 | 신규 구현 | 합계 |
| --- | ---: | ---: | ---: | ---: | ---: |
| board-service | 1 | 5 | 0 | 14 | 20 |
| comment-service | 0 | 0 | 2 | 7 | 9 |
| **합계** | **1** | **5** | **2** | **21** | **29** |

## 화면 대조 기준

다음 네 표의 **화면 요청**과 **목표 응답**은 사용자·수의사 앱 및 병원관리자 웹에 맞춘 개발 계약 제안이다. **상태**와 **코드에서 확인한 동작**은 로컬 구현 현황이다. 요청 경로의 UUID는 경로에서 전달하며, 로그인 요청은 Bearer 토큰을 사용한다. 응답 열에는 성공 본문의 `data` 또는 본문 없는 상태 코드를 적었다. 페이지는 `page`, `size`를 받으며 빈 결과도 200과 빈 `content`를 반환한다. 게시판·카테고리 선택 목록은 배열이다.

- **게시글 카드**에는 `postUuid`, `boardUuid`, 카테고리 UUID·이름, `contentPreview`, 작성자(`memberUuid`, 유형, 표시명), 작성·수정 시각, 좋아요·댓글·조회 수, `likedByMe`, `bookmarkedByMe`가 필요하다. 앱의 ‘나’·‘수정됨’, 웹의 ‘내 병원’과 수정·삭제 버튼을 위해 `isMine`, `isEdited`, `isMyHospital`, `canEdit`, `canDelete`를 제안한다. 비회원의 개인 반응은 null이다. 카운터 갱신으로 ‘수정됨’이 표시되지 않게 콘텐츠 편집만 구분한다.
- **댓글**에는 `commentUuid`, `postUuid`, `parentCommentUuid`, `depth`, 작성자 UUID·유형·표시명, 본문, 작성·수정 시각, `deleted`, `likeCount`, `replyCount`, `likedByMe`가 필요하다. 답글 입력창은 선택한 부모 댓글의 표시명을 재사용한다. `canEdit`, `canDelete`, `canReply`를 제안하며 쓰기 요청 때도 서버가 조건을 재검사한다. 답글 등록 후 화면 예시에서 게시글 댓글 수가 2에서 3으로 증가하므로 `commentCount`에 답글도 포함한다. 삭제 자리 표시를 합계에 포함할지는 확정이 필요하다.
- **초안 카드**에는 `draftUuid`, 선택한 카테고리, 본문 미리보기, 작성자 표시명, `savedAt`·`expiresAt`을 제안한다. 관리자 목록의 ‘이어서 작성’에는 초안 UUID를 전달한다. 앱에서는 본인의 초안만, 병원관리자 웹에서는 권한 범위 내 병원 초안만 반환한다.
- **좋아요 접수**는 등록·취소 모두 Kafka 기록 확인 후 202다. 같은 동작의 재시도에는 같은 UUID 형식 `Idempotency-Key`를 사용한다. 확정 상태와 수는 배치 후 조회한다. 브로커 기록 확인 실패는 503이다.

## board-service

기본 경로는 `/board-service/api`다.

### Kafka 처리 API · 3개

| 메서드·경로 | 상태 | 화면 요청 | 목표 응답 | 코드에서 확인한 동작 | 남은 작업 |
| --- | --- | --- | --- | --- | --- |
| `GET /posts/{postUuid}` | 수정 | 실제 열람만 `X-View-Uuid`. 관리자 이전·다음 이동 시 목록 조건 전달¹ | 200 · 게시글 카드와 전체 `content`, 관리자용 `previousPost`·`nextPost`¹. `viewCount`는 마지막 배치 값 | 게시글·연관 대상 UUID로 상세 본문·작성자 조회 | 실제 열람만 `X-View-Uuid`로 발행하고 배치에서 중복 제거·조회수 반영. 개인 상태와 관리자 이전글·다음글 보완 |
| `PUT /posts/{postUuid}/like` | 신규 | 로그인, `Idempotency-Key`. 본문 없음 | 202 · `requestUuid`, `requestedLiked=true` | — | 등록 목표 상태를 Kafka에 기록한 뒤 202. 배치에서 `post_like`와 집계 갱신 |
| `DELETE /posts/{postUuid}/like` | 신규 | 로그인, `Idempotency-Key`. 본문 없음 | 202 · `requestUuid`, `requestedLiked=false` | — | 취소 목표 상태 접수 후 202. 같은 요청을 재처리해도 한 번만 해제 |

### 일반 API · 17개

| 메서드·경로 | 상태 | 화면 요청 | 목표 응답 | 코드에서 확인한 동작 | 남은 작업 |
| --- | --- | --- | --- | --- | --- |
| `GET /boards` | 완료 | 공개. 쿼리·본문 없음 | 200 · `[{boardUuid, name}]` | `boardUuid`·이름만 반환 | — |
| `GET /posts` | 수정 | `boardUuid`, 선택 `categoryUuid`·`q`(내용/작성자)·`authorUuid`, 페이지. 전체 카테고리는 `categoryUuid` 생략 | 200 · `Page<게시글 카드>`, 필터 적용 후 `totalElements`. 검색 결과 없음은 빈 페이지 | `boardUuid`로 해당 게시판의 글을 최신순 조회 | 카테고리 필터는 보류. `q`·`authorUuid` 검색/필터, 본문 미리보기·집계·개인 상태 추가 |
| `POST /posts` | 수정 | 로그인, `Idempotency-Key`. `boardUuid`, `categoryUuid`, `content`(1,000자 이내), 선택 `draftUuid`. `title` 정책 충돌² | 201 · `postUuid`를 포함한 발행 글 상세. 같은 초안 재발행 시 같은 글을 식별 | 인증된 작성자의 `boardUuid`·`title`·`content`로 글 저장, 201. 카테고리는 입력받지 않음 | `draftUuid` 발행 재시도의 중복 방지, 본문 1,000자 검증. 제목 필수 정책은 DB와 조율 |
| `PATCH /posts/{postUuid}` | 수정 | 작성자·권한 있는 병원관리자. `categoryUuid`·`content` 중 변경값, 관리자 선택 `editReason`(30자 이내) | 200 · `postUuid`, 반영한 카테고리·본문, `updatedAt`. 빈 수정은 400 | `postUuid` 검증 후 작성자가 제목·본문 수정 | `categoryUuid` 변경, 병원관리자 권한·수정 사유 기록 |
| `DELETE /posts/{postUuid}` | 수정 | 작성자·권한 있는 병원관리자. 본문 없음 | 204 · 본문 없음. 공개 목록과 상세에서 제외 | 게시글·작성자 UUID 검증, 소프트 삭제, 204 | 소속 병원관리자 삭제 권한 반영 |
| `GET /boards/{boardUuid}/categories` | 신규 | 공개. 경로 `boardUuid` | 200 · `[{categoryUuid, name}]`. ‘전체’는 화면 필터 | — | 초기 단일 게시판은 존재 확인 후 공통 카테고리 반환. 유효한 `categoryUuid` 제공 |
| `PUT /posts/{postUuid}/bookmark` | 신규 | 로그인. 본문 없음 | 200 · `bookmarkedByMe=true` | — | 회원·글 UUID별 북마크 등록. 재요청 시 한 건 유지 |
| `DELETE /posts/{postUuid}/bookmark` | 신규 | 로그인. 본문 없음 | 204 · 본문 없음 | — | 회원·글 UUID로 북마크 해제 |
| `GET /me/posts` | 신규 | 로그인. `filter=authored/liked/bookmarked` 중 하나, 페이지 | 200 · `Page<게시글 카드>`. 좋아요 탭은 배치 반영 기준. 임시저장 탭은 초안 목록 사용 | — | 내 글·좋아요·북마크 탭 조회. 좋아요 탭은 배치 반영값 사용 |
| `POST /post-drafts` | 신규 | 로그인. 게시판 `boardUuid`, 작성 중인 `categoryUuid`·`content`는 선택 | 201 · `draftUuid`, `savedAt`, `expiresAt` | — | 미완성 카테고리·본문 임시저장, `draftUuid` 반환 |
| `GET /post-drafts` | 신규 | 로그인, 페이지. 앱에서 최근 1건은 `page=0&size=1` | 200 · 최근 저장순 `Page<초안 카드>`. 만료·발행한 초안 제외. 없으면 빈 목록 | — | 접근 가능한 초안을 최근 저장순으로 조회 |
| `GET /post-drafts/{draftUuid}` | 신규 | 초안 접근 권한. 경로 `draftUuid` | 200 · `draftUuid`, `boardUuid`, `categoryUuid`, 전체 `content`, `savedAt`, `expiresAt`. 접근 불가·만료는 404 제안 | — | 초안 접근 권한 확인 후 이어 쓸 내용과 만료 시각 반환 |
| `PATCH /post-drafts/{draftUuid}` | 신규 | 초안 편집 권한. 변경할 `categoryUuid`·`content` | 200 · 갱신된 초안과 `savedAt`, `expiresAt`. 3일 보관 기준 적용 | — | 초안 내용·저장 시각·만료 시각 갱신 |
| `GET /admin/hospital/posts` | 신규 | 병원관리자. 선택 `q`·`categoryUuid`·`status`(발행/임시저장), 페이지. 병원 범위는 인증으로 결정 | 200 · 최신순 페이지와 `totalElements`. 행의 `status`로 게시글 카드(`postUuid`)와 초안 카드(`draftUuid`) 구분 | — | 소속 병원 범위로 글·초안 검색 및 상태 필터 |
| `GET /posts/{postUuid}/revisions` | 신규 | 권한 있는 병원관리자. 페이지 | 200 · 최근순 이력 페이지, 총건수, 편집자 표시명·시각·변경 항목·수정 사유. 카테고리 변경은 이전/새 이름 포함 | — | 권한을 확인하고 편집자·변경 항목·사유 조회 |
| `PUT /posts/{postUuid}/edit-lock` | 신규 | 권한 있는 병원관리자. 본문 없음. 같은 보유자는 갱신 | 200 · `expiresAt`. 다른 관리자가 보유하면 409와 현재 편집자 표시명 | — | 편집 잠금 획득·갱신. 다른 관리자가 보유하면 409 |
| `DELETE /posts/{postUuid}/edit-lock` | 신규 | 잠금 보유자. 본문 없음 | 204 · 본문 없음 | — | 보유자의 잠금 해제 |

게시글 자체는 UUID로 조회한다. 로컬 통합 테스트는 UUID FK와 `member_nickname` 기준이다. 조회수 기능을 구현할 때 기존 `viewCount` 미포함 검증을 변경한다. 아래 링크는 변경 전 원격 코드다. [조회 SQL](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/post/adapter/out/mysql/repository/PostReadRepository.java) · [저장 코드](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/main/java/com/louiekury/board/post/adapter/out/mysql/PostRepositoryAdapter.java) · [통합 테스트](https://github.com/louie-kury/KGB-board-service/blob/eb0bc036312b0cdbb1985c695a0e81e8ddf95aba/src/test/java/com/louiekury/board/post/PostMySqlIntegrationTest.java)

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

화면 근거는 로컬 `반려동물 상담 프로그램.fig`의 프레임 이름과 노드 번호다. 아래 필드명과 조회 조건은 화면 연동 제안이며, 정책 결정이 필요한 항목은 해당 행에 표시했다.

| 화면 근거 | 확인한 차이 | TODO·확인 기준 |
| --- | --- | --- |
| ² 사용자 글쓰기 `267:949`, 수의사 글쓰기 `699:2546`, 관리자 글쓰기 `936:9351` | 세 화면 모두 필수 입력은 카테고리·본문이고 본문에 1,000자 카운터가 있다. 현행 생성 DTO는 `title`에 `@NotBlank`를 두고 PRD와 DB도 제목을 요구한다. | 현재 화면 입력만 전송하면 등록 검증을 통과할 수 없다. 화면을 기준으로 한다면 외부 제목 필수를 해제하고 PRD·DB·생성/수정 검증을 함께 정리한다. 제목 필수 정책을 유지하면 화면 입력란이 필요하다. |
| 사용자 목록 `267:464`, 상세 `267:692`, 빈 검색 `267:1347`, 수의사 목록 `686:295` | 내용·작성자 검색, ‘나’, ‘수정됨’, 본문 미리보기와 개인 반응이 필요하다. 로컬 게시글 요약에는 본문 미리보기·집계·역할이 없다. Gateway는 공개 글에서 내부 사용자 신원을 비우고, 카테고리·최상위 댓글 조회를 비회원에게 허용하는 규칙도 없다. | 비회원의 카테고리·최상위 댓글 조회를 열고 답글은 로그인으로 유지한다. 공개 조회에서 유효한 토큰이 있으면 검증된 사용자별 상태를 제공한다. 비회원과 로그인 회원으로 같은 글을 읽어 응답을 각각 확인한다. |
| 사용자 답글 작성 전후 `352:666`, `352:943`, 삭제 확인 `715:2979` | 실제 댓글 입력은 본문과 선택한 부모다. 현재 작성 VO에는 `authorUuid`와 `depth`까지 있고 컨트롤러는 null을 반환한다. | 두 필드를 외부 입력에서 제외한다. 작성자는 인증에서, 깊이는 부모에서 계산한다. 생성 결과만으로 새 답글을 그릴 수 있어야 한다. 하위 답글이 있으면 수정 시 `409 COMMENT_HAS_REPLIES`를 유지한다. [PRD COM-01](../prd.md#67-커뮤니티--com) |
| 마이페이지 `663:665`, `669:990`, `674:1313`, `677:1762`, `677:1844`와 최근 초안 팝업 `498:906` | 내가 쓴 글·좋아요·저장됨·임시저장이 구분되고, 내 댓글·좋아요 한 댓글에는 원글 미리보기가 있다. | 게시글·댓글·초안 목록을 탭별로 연결한다. 만료 또는 발행한 초안은 다시 제안하지 않는다. ‘내가 쓴 글 → 전체’에 초안도 섞는지는 화면 라벨만으로 확정하기 어려워 목록 통합 여부를 결정한다. |
| ¹ 관리자 전체 `949:4298`, 내 병원 게시글 `951:5164`·댓글 `956:7324`, 상세 `925:5064` | ‘전체’와 ‘내 병원 글’의 조회 범위가 다르다. 내 병원 게시글에 발행 글·초안이 섞이고, 댓글 탭에도 내용·작성자 검색과 총건수가 보인다. 상세의 이전·다음에는 본문 미리보기가 있다. | 전체는 공개 피드, 내 병원은 관리자 API를 사용한다. 상세에는 목록의 `scope`(전체/내 병원), `boardUuid`, 적용한 `categoryUuid`·`q`·게시 상태 등을 전달하는 안이다. 동일 조건과 권한으로 열 수 있는 글만 `previousPost`·`nextPost`에 `{postUuid, contentPreview}`로 반환하며 양끝은 null이다. 초안은 초안 경로로 연다. |
| 관리자 수정 확인 `945:2435`, 이력 `956:7216`, 편집 충돌 `973:6278` | 수정 사유는 선택·최대 30자다. 이력은 카테고리 전후 이름, 내용 수정 여부, 편집자, 시각, 총건수를 표시한다. 잠금 팝업에는 현재 편집자 이름이 보인다. | 이력에 변경 종류와 카테고리 전후 값을 담고 사유 미입력은 null로 반환한다. 잠금 경합 409에 표시용 편집자 이름을 넣고 관리자 저장 시에도 잠금 보유·만료를 검증한다. 댓글 상세의 ‘내 병원’ 표시는 별도로 계산하며, 타 직원 댓글 삭제 권한은 화면만 보고 확대하지 않는다. |
| 작성자 프로필 `742:2302`, `742:2745`, `742:3338`, 작성 글 보기 `742:2978` | 작성 글 총수와 목록은 게시판·작성자 필터로 구성할 수 있다. 수의사 직책·병원·진료 분야, 병원 지역·24시·전문 분야는 기존 회원 프로필 응답에 부족하다. | Board는 `memberUuid`와 유형·표시명, 작성자 필터의 `totalElements`를 제공한다. 역할별 상세는 프로필 소유 서비스와 계약을 맞춘다. 기존 [프로필 예시](community.md#신고프로필-api)의 `memberId` 표기도 `memberUuid`로 조율한다. 병원별 게시글 수를 관리 계정별로 셀지 병원 단위로 셀지는 확정이 필요하다. |

## 배포 파일 검토

`deploy-db/deploy/docker-compose.yml`은 MySQL·Kafka와 초기화 파일을 연결한다. `deploy-service/deploy-service/docker-compose.yml`은 Board·Comment를 같은 `svc_community`에 연결한다. 두 Compose 모두 제공된 환경 설정으로 `docker compose config --quiet`를 통과했다. 아래 경로는 각 배포 디렉터리 기준이다.

| 대상 | 파일에서 확인한 상태 | 반영할 작업 |
| --- | --- | --- |
| 신규 DB와 Board 코드 | `mysql/init/01_write.sql`의 `post.board_uuid`·`category_uuid`와 두 좋아요 테이블의 대상 FK는 이미 UUID다. Board는 `post.board_uuid`와 `member_nickname.member_uuid`를 사용한다. 새 글의 `category_uuid`는 NULL이며 기존 값과 FK는 보존한다. | 기존 UUID 스키마에서 `post.category_uuid`가 `NOT NULL`이면 Board 배포 전에 `ALTER TABLE svc_community.post MODIFY COLUMN category_uuid CHAR(36) NULL;`을 적용한다. |
| 기존 DB 전환 | `mysql/migrations/community_uuid_references.sql`은 숫자 FK가 있는 `post`, `post_comment`, `post_like`, `comment_like`를 전환한다. Compose는 `mysql/init`만 초기화 경로에 마운트한다. | 기존 볼륨의 실제 컬럼·제약·적용 이력을 확인한다. 구형 스키마에서 쓰기 중지·백필·검증·호환 코드 전환을 조율한다. 기존 FK 이름과 `reaction_request` 유무도 확인한다. 마이그레이션은 기존 닉네임을 보존하고 종전 카테고리 시드 참조를 유효한 UUID로 바꾼다. |
| 댓글과 원글 | 두 서비스가 공유하는 DB에 `fk_comment_post`와 `fk_comment_parent`가 실제 선언돼 있다. | 댓글은 `postUuid`·`parentCommentUuid`로 연결한다. FK로 확인되지 않는 글의 삭제·숨김·접근 권한과 부모의 동일 게시글 여부는 서비스에서 검증한다. |
| Kafka 연결과 토픽 | DB Compose는 외부 리스너 `9092`와 내부 `kafka:9094`를 제공한다. `kafka/create-topics.sh`에는 커뮤니티 토픽이 없고 서비스 Compose의 Board·Comment에는 브로커 주소가 없다. | 두 앱에 Kafka 클라이언트와 외부 광고 주소에 맞는 bootstrap 설정(예: `SPRING_KAFKA_BOOTSTRAP_SERVERS=${DATA_SERVER_HOST}:9092`)을 연결한다. 게시글·댓글 좋아요와 게시글 열람을 처리할 토픽·키·컨슈머 그룹을 확정하고 생성 스크립트, 발행기, 배치 컨슈머에 반영한다. |
| 좋아요 관계와 중복 제거 | `post_like`·`comment_like`에 대상 UUID와 `actor_uuid`의 유일키가 있다. `reaction_request`의 PK는 `(reaction_key, request_id)`이고 `batch_id`가 필수다. | 같은 대상·사용자 명령을 순서대로 처리한다. `requestUuid`를 `request_id`에 매핑하고 중복 기록·관계·카운터를 한 트랜잭션으로 반영한 뒤 오프셋을 커밋한다. |
| 집계 저장·조회 | `mysql/init/02_read.sql`의 `vet_query.q_post`에는 게시글 좋아요·댓글 수가 있다. 조회수, 댓글별 좋아요 카운터, 열람 중복 제거 전용 키는 제공된 스키마에 없다. `04_grants.sql`은 업무 DB와 조회 모델 쓰기 권한을 구분한다. | 게시글 조회수·댓글 좋아요 수 저장과 `viewUuid` 중복 제거를 설계한다. 좋아요 관계와 함께 갱신할 카운터의 위치, `q_post` 동기화 및 쓰기 권한을 정한다. |
| 시드 데이터 | `mysql/init/03_seed.sql`의 카테고리 UUID는 `ca000000-…`이며 최상위 댓글은 `depth=0`이다. | API의 최상위 깊이 1·최대 4에 맞춰 시드와 기존 데이터의 깊이 기준을 정렬한다. |
| 화면 기능 저장 | 초기화 SQL의 게시글 제목은 필수다. 커뮤니티 DDL에는 북마크·초안·수정 이력·편집 잠금 전용 테이블과 소속 병원 컬럼이 없다. | 제목의 필수 여부를 먼저 확정한다. 북마크·초안·이력의 저장 구조, 잠금 만료 처리, 관리자 소속 판정에 사용할 데이터를 해당 API와 함께 설계한다. |
