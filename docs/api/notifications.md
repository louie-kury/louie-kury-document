# API 계약 — 알림

**담당 서비스 (Eureka 등록명 · Gateway 라우트 ID)** `notification-service`. [서비스 ID와 Gateway 매칭](README.md#서비스-id와-gateway-매칭)

[PRD](../prd.md)의 NTF-01·COM-03, D15, Q24·Q26과 요구사항정의서 67~75행을 반영한 설계 초안이다. [공통 계약](README.md)을 적용한다. 시트 71행의 상담 알림은 미정이므로 아래 생성 유형에 포함하지 않는다.

알림 원본, 중복 방지 기록, 내부 outbox 모델은 [알림 ERD](../erd/svc_notification.md)를 따른다. 외부 `notificationId`는 `notification.uuid`를 사용한다. 현재 API는 알림 원본을 조회한다. `vet_query.q_notification`의 동기화 방식은 미정이다. [조회 모델 ERD](../erd/vet_query.md)

## 요청·응답 모델

- `Notification`은 `{notificationId:string,type:string,content:string,createdAt:string,read:boolean,readAt:string|null,target:NotificationTarget|null}`이다.
- 구현된 `type`은 `COMMENT`, `REPLY`, `FOLLOW`, `POST_LIKE`, `COMMENT_LIKE`다. `content`는 사용자에게 표시할 문구다.
- `NotificationTarget`은 `{type:string,id:string}`이다. 댓글·대댓글 작성과 좋아요 알림은 `type: "POST"`와 원글 UUID를 반환한다. 이동 대상을 저장하지 않는 팔로우 알림은 `target: null`을 반환한다. 대상이 삭제되거나 접근 권한이 바뀌어도 저장된 대상 값은 유지하며, 원글 조회 시 현재 권한과 삭제 상태를 검사한다.
- `createdAt`, `readAt`, `processedAt`, `occurredAt`은 오프셋이 포함된 ISO 8601 시각이다. 미읽음은 `read:false`, `readAt:null`이며 읽음은 `read:true`와 최초 읽음 시각을 반환한다.
- `UnreadCount`는 `{unreadCount:integer}`이며 수는 0 이상이다.
- `ReadAllResult`는 `{readCount:integer,unreadCount:integer,processedAt:string}`이다. `readCount`는 이번 처리에서 새로 읽음 처리한 건수, `processedAt`은 처리 완료 시각이다. `unreadCount`는 처리 후 조회 시점의 미읽음 수다.
- 목록은 `page`, `size` 쿼리와 `Page<Notification>` 응답을 사용한다. 응답 필드는 `{content:Notification[],page:integer,size:integer,totalElements:integer,totalPages:integer,hasNext:boolean}`이다. 페이지 크기는 기본 10개, 최대 50개다.
- JSON 성공은 `{"data":...}`, 오류는 `{"code":"...","message":"..."}` 형식이다. 스트림의 이벤트 형식은 아래 별도 제안을 따른다.

## 엔드포인트

모든 API는 Bearer 액세스 토큰으로 로그인한 본인만 사용한다. 수신자를 지정하는 입력은 받지 않는다.

### `GET /notification-service/api/notifications`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 입력 | 성공 | 주요 오류 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /notification-service/api/notifications` | `GET /api/notifications` | 로그인 | 쿼리 `page`, `size` | 200 `Page<Notification>` | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED` | NTF-01, 시트 67행 |

요청 예시:

```http
GET /notification-service/api/notifications?page=0&size=20 HTTP/1.1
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

### `GET /notification-service/api/notifications/unread-count`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 입력 | 성공 | 주요 오류 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /notification-service/api/notifications/unread-count` | `GET /api/notifications/unread-count` | 로그인 | 없음 | 200 `UnreadCount` | 401 `UNAUTHORIZED` | NTF-01, 시트 68행 |

요청 예시:

```http
GET /notification-service/api/notifications/unread-count HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "unreadCount": 1
  }
}
```

### `PATCH /notification-service/api/notifications/{notificationId}/read`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 입력 | 성공 | 주요 오류 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| `PATCH /notification-service/api/notifications/{notificationId}/read` | `PATCH /api/notifications/{notificationId}/read` | 로그인 | 문자열 경로 ID, 본문 없음 | 200 `Notification` | 401 `UNAUTHORIZED`, 404 `NOT_FOUND` | NTF-01, 시트 75행 |

요청 예시:

```http
PATCH /notification-service/api/notifications/550e8400-e29b-41d4-a716-446655440001/read HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "notificationId": "550e8400-e29b-41d4-a716-446655440001",
    "type": "FOLLOW",
    "content": "새 팔로워가 있습니다.",
    "createdAt": "2026-11-19T10:00:00+09:00",
    "read": true,
    "readAt": "2026-11-19T10:00:00+09:00",
    "target": null
  }
}
```

### `POST /notification-service/api/notifications/read-all`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 입력 | 성공 | 주요 오류 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| `POST /notification-service/api/notifications/read-all` | `POST /api/notifications/read-all` | 로그인 | 본문 없음 | 200 `ReadAllResult` | 401 `UNAUTHORIZED` | NTF-01, 시트 75행 |

요청 예시:

```http
POST /notification-service/api/notifications/read-all HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "readCount": 1,
    "unreadCount": 0,
    "processedAt": "2026-11-19T10:00:00+09:00"
  }
}
```

### `GET /notification-service/api/notifications/stream`

| Gateway 요청 경로 | 컨트롤러 수신 경로 | 인증 | 입력 | 성공 | 주요 오류 | 근거 |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /notification-service/api/notifications/stream` | `GET /api/notifications/stream` | 로그인 | 없음 | 200 `text/event-stream` | 연결 전 401 `UNAUTHORIZED`, 503 `NOTIFICATION_STREAM_UNAVAILABLE` | NTF-01, 시트 73행, D15 |

요청 예시:

```http
GET /notification-service/api/notifications/stream HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200 text/event-stream`):

```text
event: UNREAD_COUNT_CHANGED
data: {}
```


## 생성·조회·읽음 처리

- 서버는 댓글·대댓글 작성, 팔로우, 게시글·댓글·대댓글 좋아요 확정 이벤트로 알림을 생성한다. 클라이언트에서 수신자·내용을 지정하는 생성 API를 제공하지 않는다.
- 댓글 생성은 게시글 작성자에게 전달하고 본인 댓글이면 만들지 않는다. 대댓글은 직접 답글을 단 댓글 작성자에게만 전달하며 본인 대댓글은 제외한다. 팔로우와 재팔로우는 상대에게 새 알림을 전달하고 언팔로우는 전달하지 않는다.
- 게시글 좋아요는 `POST_LIKE`, 댓글과 대댓글 좋아요는 `COMMENT_LIKE`로 대상 작성자에게 전달한다. 자기 좋아요는 제외한다. 좋아요 취소 후 다시 확정된 좋아요와 재팔로우는 각각 새 이벤트다.
- 생산자가 `eventId`를 발급하고 재발행·재처리 시 기존 키와 `eventId`를 유지한다. 동일한 `(recipient_uuid, event_id)`는 알림이 정리된 뒤에도 추가 저장이나 SSE 변경 신호를 발생시키지 않는다. [댓글 v2](https://github.com/louie-kury/KJM-notification-service/blob/523df29/docs/notification.md#kafka-댓글-등록-이벤트) · [팔로우](https://github.com/louie-kury/KJM-notification-service/blob/523df29/docs/notification.md#팔로우-알림-생성) · [좋아요](https://github.com/louie-kury/KJM-notification-service/blob/523df29/docs/notification.md#kafka-좋아요-확정-이벤트)
- 목록은 생성 시각과 내부 ID를 내림차순으로 정렬한다. 비어 있으면 200과 빈 `content`를 반환하며 화면은 “알림이 없습니다.”를 표시한다.
- 미읽음 수가 0이면 화면의 숫자를 숨긴다. 목록과 수는 본인 알림의 실제 읽음 상태를 기준으로 계산한다.
- 알림 선택 시 개별 읽음 API를 호출한다. 이미 읽은 알림은 기존 읽음 상태·최초 `readAt`을 그대로 반환한다. 타인 ID와 없는 ID는 모두 404 `NOT_FOUND`다.
- 모두 읽음은 첫 조회에서 보이는 본인의 미읽음 알림 ID를 확정한 뒤, 그중 여전히 미읽음인 행만 갱신한다. 이후 커밋된 알림은 갱신 대상에서 빠지며, 갱신한 행이 없으면 `readCount`는 0이다.
- 모두 읽음 응답의 미읽음 수는 새 알림 때문에 0보다 클 수 있다. 통신 실패 후 다시 호출하면 새 요청 시작 시점의 집합을 대상으로 하므로 먼저 목록·수를 재조회하여 화면 상태를 확인한다.
- 읽음 저장 실패 시 성공으로 표시하지 않는다. 재조회로 실제 반영 여부를 확인하고 안전하게 재시도한다.
- 현재 정리 작업은 최초 읽음부터 24시간이 지난 알림만 삭제 대상으로 삼는다. 미읽음은 보관한다. 기존 공통 문서의 90일 기준을 24시간으로 변경하는 팀 확인은 [#87](https://github.com/louie-kury/louie-kury-document/issues/87)에서 추적한다.

## 후속 구현

- 신고 검토 완료 알림은 신고자에게 완료 사실만 전달하는 요구사항이다. `REPORT_REVIEW_COMPLETED`는 제안 코드이며 알림 서비스의 소비·저장 구현은 후속 범위다. [커뮤니티·신고 명세](community.md)
- 내부 outbox 발행과 수동 재처리는 후속 범위다. 재시도는 최대 3회, 성공 기록 보관은 7일로 설계한다. 재시도 간격은 기존 공통 계약의 1분·3분·7분과 서비스 설계의 10초·1분·5분을 대조해 [#87](https://github.com/louie-kury/louie-kury-document/issues/87)에서 확인한다. 외부 Kafka 이벤트의 현재 소비 실패·DLT 처리는 [서비스 계약](https://github.com/louie-kury/KJM-notification-service/blob/523df29/docs/notification.md#소비-실패와-재처리)을 따른다.

## 실시간 수신

후속 합의에 따라 SSE를 사용한다. Bearer 헤더를 전달할 수 있는 스트림 클라이언트를 사용하고 액세스 토큰을 URL 쿼리에 넣지 않는다.

이벤트 유형 `UNREAD_COUNT_CHANGED`는 미읽음 수가 바뀌었음을 알린다. 클라이언트는 신호를 받으면 미읽음 수를 재조회한다. 조회는 순차 처리하거나 최신 요청의 응답만 반영해 이전 응답이 최신 수를 덮어쓰지 않게 한다. 이 이벤트의 데이터는 빈 JSON 객체다.

```text
event: UNREAD_COUNT_CHANGED
data: {}
```

- 본인 수신자 스트림만 구독할 수 있다. 연결 유지 신호는 30초마다 전송하며 배포 환경의 유휴 제한을 확인한다. 인증이 만료되면 기존 토큰 갱신 흐름을 따르고 성공 시 재연결 후 목록과 수를 재조회한다. 갱신 실패는 기존 로그인 만료 처리에 따른다.
- 화면 전달용 SSE 이벤트는 재전송을 위해 별도 보관하거나 재생하지 않는다. 연결 중단 동안 발생한 알림은 재연결 후 목록과 미읽음 수를 재조회해 확인한다.
- 스트림 전송이 이미 시작된 뒤의 실패는 새 JSON HTTP 오류로 바꾸지 않고 연결 종료로 알린다. 화면은 별도 오류 표시 없이 자동 재연결하고 연결 복구 후 목록과 미읽음 수를 재조회한다.

## 미정 항목

- 원본과 조회 모델의 동기화 방식은 구체화한다.
- SSE 인증 만료 감지·재연결 세부와 실제 배포 환경의 연결 유지 설정은 D15에서 확인한다.
- 알림 선택 시 이동 대상과 조회 불가 대상의 안내 문구는 화면 상세 설계에서 정한다. 읽음 처리 자체가 원본 콘텐츠 접근 권한을 부여하지 않는다.
