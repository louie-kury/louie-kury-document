# 루이쿠리 API 명세

현재 [PRD](../prd.md), 최신 요구사항정의서 `(필수3)요구사항정의서`와 사용자가 확정한 저장소 구분에 맞춰 새로 작성한 **검토용 API 설계 초안**이다. 기준일은 2026-11-19이다. 기능별 계약을 먼저 읽고 필요한 공통 규칙만 참고한다.

제품 정책은 PRD가 기준이며 API의 경로·DTO 필드명·상태코드·기술 코드는 이번 설계 제안이다. D 항목의 미정값은 본문에 표시했다. 구현된 서버의 라우트나 실제 연동 성공을 뜻하지 않는다.

## 문서와 개발 우선순위

| 문서 | 개발 구분 | HTTP 계약 수 |
| --- | --- | --- |
| [계정·인증](auth.md) | 가입·로그인·복구 우선 / 내 정보·탈퇴 후순위 | 21 |
| [반려동물](pet.md) | 우선 | 6 |
| [예방접종](vaccination.md) | 우선 | 6 |
| [팔로우·팔로잉](follow.md) | 우선 | 6 |
| [알림](notifications.md) | 우선 | 5 |
| [공통 미디어](media.md) | 우선 | 4 |
| [Board·Comment](board-comment.md) | 게시글 7 · 게시판 2 · 댓글 9 | 18 |
| [커뮤니티 신고·프로필](community.md#신고프로필-api) | 우선 | 4 |
| [건강 기록·병원진료](health.md) | 후순위 | 11 |
| [실시간 상담 매칭](matching.md) | 후순위 | 9 |
| [지도·병원 조회](hospital.md) | 후순위 | 2 |

총 **92개 메서드·경로 조합**이다. 하나의 경로에 여러 HTTP 메서드가 있으면 각각 센다. 실시간 채널 제안도 포함한다.

## 저장소 경계

| 데이터 | 저장소 |
| --- | --- |
| 일반 회원 프로필, 반려동물·소유 관계·건강 기록·접종 이력·병원진료 | MongoDB |
| 종·품종·접종명 기준 데이터 | MySQL |
| 계정·인증, 팔로우·알림·공통 미디어·커뮤니티 등의 관계 데이터 | 현재 [MySQL ERD](../erd/)를 시작 기준으로 개발 시 구체화 |

현재 인증 서비스의 일반 가입은 위 일반 회원 프로필 설계와 달리 MySQL `user_profile`에 저장한다. MongoDB 사용 여부는 후속 검토 사항이다.

API는 저장소의 물리 컬럼·MongoDB 문서 전체를 외부에 노출하지 않는다. 모든 ID는 문자열로 전송한다. Board·Comment는 경로·쿼리·요청·응답에 리소스별 `*Uuid` 필드를 사용하고, 모든 연관 리소스를 UUID로 조회한다. 다른 도메인에서 노출하는 MySQL BIGINT는 JSON 문자열로 전송한다. MongoDB 이력과 MySQL 기준 데이터의 연결은 애플리케이션에서 검증하며 저장소 간 FK를 가정하지 않는다.

<a id="공통-계약-초안"></a>

## 공통 계약

### Gateway 요청 경로

업무 API는 `{GATEWAY_BASE_URL}/{서비스명}/api/...`로 호출한다. 로컬 기본 주소는 `http://localhost:8080`이다. 예를 들어 게시판 목록은 `GET http://localhost:8080/board-service/api/boards`로 요청한다. 각 명세의 HTTP 요청 예시와 클라이언트가 사용하는 `Location`·파일 URL은 Gateway 기준이다.

엔드포인트 표의 **Gateway 요청 경로**는 클라이언트가 호출하는 주소이고, **컨트롤러 수신 경로**는 Gateway가 서비스로 전달하는 주소다. HTTP 메서드와 쿼리 매개변수는 그대로 전달한다. 미구현 기능의 수신 경로는 설계값이다. 인증 API도 같은 규칙을 적용하며 컨트롤러 수신 경로는 `/api/auth/...`다.

| Gateway 요청 경로 | 컨트롤러 수신 경로 |
| --- | --- |
| `GET /board-service/api/boards` | `GET /api/boards` |
| `POST /matching-service/api/consultations` | `POST /api/consultations` |
| `POST /auth-service/api/auth/login` | `POST /api/auth/login` |

Swagger UI는 `/swagger-ui/index.html`에서 연다. 인증과 게시판의 OpenAPI JSON은 각각 `GET /auth-service/api/docs`, `GET /board-service/api/docs`에서 제공한다. Gateway는 각 서비스의 `GET /api/docs`를 조회하고, Swagger에서 요청을 실행할 때 사용할 서버 주소를 해당 서비스의 Gateway 접두사로 설정한다.

### 서비스 ID와 Gateway 매칭

업무 서비스의 ID는 영문 소문자와 하이픈으로 `<도메인>-service` 형식으로 작성한다. 같은 ID를 Spring의 `spring.application.name`(Eureka 등록명), Gateway의 `routes[].id`, 외부 URL의 첫 경로 조각, `lb://` 뒤의 조회 대상에 사용한다. 배포 환경에서 `SPRING_APPLICATION_NAME`으로 지정할 때도 같은 값을 사용한다.

| 담당 API | 서비스 ID (Eureka 등록명 · Gateway 라우트 ID) | Gateway 요청 매칭 (`Path`) | Eureka 조회 대상 (`uri`) |
| --- | --- | --- | --- |
| 가입·로그인·인증 세션 | `auth-service` | `/auth-service/api/auth/**` | `lb://auth-service` |
| 회원 정보·프로필 | `member-service` | `/member-service/api/**` | `lb://member-service` |
| 게시판·게시글 (게시글 좋아요·팔로우는 설계안) | `board-service` | `/board-service/api/**` | `lb://board-service` |
| 댓글·답글 (댓글 좋아요 포함, [구현 상태](community.md#comment)) | `comment-service` | `/comment-service/api/**` | `lb://comment-service` |
| 신고·신고 사유 | `moderation-service` | `/moderation-service/api/**` | `lb://moderation-service` |
| 반려동물·예방접종·건강·진료 이력 | `pet-service` | `/pet-service/api/**` | `lb://pet-service` |
| 미디어 업로드·조회 | `media-service` | `/media-service/api/**` | `lb://media-service` |
| 알림·알림 구독 | `notification-service` | `/notification-service/api/**` | `lb://notification-service` |
| 실시간 상담 매칭 | `matching-service` | `/matching-service/api/**` | `lb://matching-service` |
| 병원 조회 | `clinic-service` | `/clinic-service/api/**` | `lb://clinic-service` |

예를 들어 `GET /board-service/api/boards`는 `Path=/board-service/api/**`에 매칭된다. Gateway는 `lb://board-service`로 Eureka에서 인스턴스를 찾고 해당 컨트롤러에 `GET /api/boards`를 전달한다. 라우트 ID는 설정과 로그에서 이 규칙을 식별하는 이름이다.

표는 Gateway 설정과 서비스 등록 기준을 나타낸다. t3large Compose는 `auth-service`와 `board-service`를 환경변수로 지정한다. KJH 인증 서비스를 단독 실행할 때도 Gateway와 연동하려면 `SPRING_APPLICATION_NAME=auth-service`를 사용한다. 나머지 업무 서비스는 Eureka에 등록할 때 표의 ID를 사용한다.

명세에 있는 기능을 실제로 호출하려면 해당 서비스 인스턴스와 컨트롤러가 있어야 한다. Gateway가 현재 비회원에게 허용하는 업무 요청은 회원가입·로그인 POST, 게시판 목록과 게시글 목록·상세 GET이다. 나머지 기능의 공개 정책은 해당 기능을 연결할 때 반영한다.

### 인증과 접근

- 인증이 필요한 요청은 `Authorization: Bearer <accessToken>`을 사용한다. 가입·OAuth·이메일 증명·복구·갱신의 인증 수단은 auth.md의 각 행에 명시했다.
- 게시글 공개 열람과 공개 첨부는 비회원도 이용할 수 있다. 게시글 목록·상세·최상위 댓글 조회에서 유효한 토큰이 있으면 해당 회원의 마지막 배치 반영값을 `likedByMe`로 반환하고, 토큰을 생략하면 null을 반환한다. [Board·Comment 명세](board-comment.md)
- 팔로우 목록·수의 비회원 조회는 D08 미정이므로 잠정 로그인 설계안을 사용한다.
- 요청자 식별자는 인증에서 결정한다. 클라이언트가 다른 사용자의 식별자를 본문에 넣어 주체를 바꾸지 못한다.
- 본인 소유·당사자 제한 자원은 타인 ID와 없는 ID를 모두 404 `NOT_FOUND`로 처리한다. 명시적으로 공개된 프로필·콘텐츠는 공개 필드만 반환한다.
- 파일 조회도 현재 원본 사용처의 권한·삭제·숨김 상태를 검사한다. 파일 식별자나 기존 URL은 추가 조회 권한을 주지 않는다.

### 요청·응답과 타입

JSON 요청은 `Content-Type: application/json`이다. 파일 업로드는 `multipart/form-data`를 사용한다. 게시글 생성은 저장 버튼 이후 파일 업로드와 비공개 임시 글 저장·첨부 연결을 거쳐 공개하며, 외부 파일 전송과 부모 저장 API의 구체 계약은 미정이다. 다른 도메인의 기존 mediaId 계약은 각 명세를 따른다.

```json
{
  "data": {
    "petId": "pet_01",
    "name": "루이"
  }
}
```

```json
{
  "code": "VALIDATION_ERROR",
  "message": "요청 값이 올바르지 않습니다."
}
```

위 오류 형식은 공통 설계 초안이다. 현재 인증 서비스는 `message` 대신 `title`, 숫자 `status`, `detail`, `code`를 반환한다. 기존 클라이언트의 오류 처리와 전환 시점은 배포 전에 확인해야 하며 다른 서비스의 실제 응답까지 확정하는 것은 아니다.

- 성공 표의 모델은 `data` 내부다. 201 생성 성공은 새 리소스의 Location을 반환하는 설계안이다. 202는 접수 결과이며 완료 여부는 각 도메인의 조회 API로 확인한다.
- 204는 본문이 없다. 파일 바이너리·302 리다이렉트·실시간 스트림은 각 전용 형식을 사용한다.
- `field?` 또는 `field?:type`은 요청 생략 가능, `type?`·`type 또는 null`은 null 허용을 뜻한다. `datetime`·`timestamp`는 오프셋 포함 ISO 8601, `date`는 YYYY-MM-DD다.
- 별도 설명 없는 필드 표는 제안 스키마다. PRD D12 등에서 미정인 필수값·null 허용·범위·단위는 API 예시만으로 확정하지 않는다. 회원가입 필수값처럼 PRD에 확정된 항목은 그대로 검증한다.
- 각 API의 요청·응답 예시는 별도 상황이며, 미정 정책·제한값·상태 전이나 실제 서버 동작을 확정하지 않는다. 문자열 ID·시각·숫자는 형태를 설명하는 값이다. 비밀번호·토큰·메일 인증값은 저장 로그와 일반 조회 응답에 노출하지 않는다.
- PATCH의 생략은 기존 값 유지, 허용된 null은 값 해제다. 변경 필드가 없으면 400 `EMPTY_UPDATE`다. 필드별 null 허용은 해당 모델·D 항목을 따른다.
- `mediaIds`를 사용하는 기존 변경 계약에서 이 값은 최종 연결 목록이다. 생략은 유지, `[]`는 전체 연결 해제다. 새 게시글 생성 요청의 전송 계약은 미정이다. 같은 파일은 동시에 한 사용처에만 연결하며 연결 해제 파일은 공통 미디어 정책에 따라 정리한다.

`MediaRef`의 공통 필드는 [미디어 모델](media.md#데이터-모델)에 정의했다. 각 도메인은 같은 파일 식별자·파일명·유형·크기·권한 검사 경로를 사용한다.

### 목록·날짜·읽기 일관성

`Page<T>`는 다음 구조다. 목록 query는 `page`, `size`를 사용하고 page는 0부터, size는 양의 정수인 설계안이다. 기본값·최대값·정렬은 도메인별 미정 항목을 구현 전에 확정한다.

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

- 예시 size=20은 기본값 확정이 아니다. 빈 결과도 200이며 content는 빈 배열이다.
- 날짜별 건강 기록의 달력 경계·기준 시간대는 D12에서 확정한다. 시각은 명시한 오프셋으로 해석하고 서버 로컬 시간대로 임의 변환하지 않는다.
- 카운트·목록·상태 응답은 각 조회 시점의 결과다. 동시 변경을 처리하고 재조회로 동기화한다. 별도 시점의 모든 응답이 같은 스냅샷이라고 가정하지 않는다.

### 오류

| HTTP 상태 | 공통 코드 또는 적용 기준 |
| --- | --- |
| 400 | VALIDATION_ERROR, EMPTY_UPDATE, 입력·목적·토큰 형식 오류 |
| 401 | UNAUTHORIZED, INVALID_CREDENTIALS, 인증 증명 부재·실패 |
| 403 | ACCOUNT_UNAVAILABLE, 인증된 계정의 행위 제한 |
| 404 | NOT_FOUND, 비공개 자원의 타인 접근 포함 |
| 409 | 상태 경합, 중복 제약, IDEMPOTENCY_CONFLICT |
| 413 / 415 / 422 | FILE_TOO_LARGE / UNSUPPORTED_MEDIA_TYPE / ATTACHMENT_LIMIT_EXCEEDED |
| 429 | RATE_LIMITED. 상세 제한·재시도 간격은 확정 정책 적용 |
| 500 / 503 | INTERNAL_SERVER_ERROR / 도메인별 일시 장애. 내부 상세 대신 공개 가능한 메시지 |

각 API 표는 공통 오류 외의 주요 실패를 적었다. 존재하지 않는 개인 자원과 외부 의존성 장애를 구분하고, DB·스토리지·연동 실패를 빈 목록·정상 부재로 변환하지 않는다. 오류 본문에 스택·SQL·외부 응답 원문을 담지 않는다.

### 생성 재시도와 부분 실패

- 가입·반려동물·접종·게시글·댓글·신고·건강/진료·상담 생성은 `Idempotency-Key` 헤더를 받는 설계안이다. 아직 자원 ID가 없는 인증 절차는 해당 문서의 challenge/ticket으로 구분한다.
- 키는 인증 주체와 메서드·경로 범위에 묶는다. 공개 가입은 검증된 가입 절차에 묶는다. 같은 키·같은 입력은 기존 결과 또는 진행 중 상태를 반환하고 같은 키의 다른 입력은 409 `IDEMPOTENCY_CONFLICT`다.
- 재시도 키의 보관기간·진행 중 응답·원문 비교 방식은 구현 전에 정한다. 키 보관 만료 후까지 중복 방지를 보장한다고 표현하지 않는다.
- 게시글·댓글 좋아요 PUT/DELETE는 Kafka 접수 시 202를 반환한다. 좋아요 관계와 수는 배치로 DB에 반영한다. [Kafka 배치 계약](board-comment.md#kafka-배치-계약)
- PUT 팔로우와 개별 읽음처럼 목표 상태를 지정하는 요청은 같은 요청을 반복해도 수와 알림을 중복 생성하지 않는다. 언팔로우 후 재팔로우는 새로운 이벤트로 처리해 상대에게 새 알림을 생성한다.
- MySQL·MongoDB·파일 저장소·알림 전달이 함께 동작하는 경우 부분 실패를 기록·복구한다. 부모 저장 실패 후 기존 파일 연결을 보존하고, 사용 중 파일을 미사용 파일로 정리하지 않는다.
- 소프트 삭제는 PRD의 자원별 정책을 따른다. 미사용 미디어의 최종 파기는 D19의 별도 보관·정리 정책을 적용한다.

## PRD 기능 연결

| PRD 기능 | 명세 | 정의서 행 / 개발 구분 |
| --- | --- | --- |
| ACC-01 | [계정·인증](auth.md) | 6~11행 우선 / 34~35행 후순위 |
| ACC-03 | [탈퇴](auth.md#내-회원정보와-탈퇴) | 36행 후순위 |
| PET-01 | [반려동물](pet.md) | 18~22행 우선 |
| PET-02 | [예방접종](vaccination.md) | 23~28행 우선 |
| PET-03 | [병원진료](health.md) | 29~33행 후순위 |
| HLT-01·HLT-02·HLT-04 | [건강 기록](health.md)·[미디어](media.md) | 37~41행 후순위 |
| HLT-03 | [예방접종](vaccination.md)·[병원진료](health.md) | PET-02·PET-03으로 이관 |
| VET-01 | [상담 상대 정보](matching.md) | 44~48행의 보호자 상담 정보 |
| CON-01·CON-02·CON-03·CON-04·CON-05 | [실시간 상담](matching.md) | 42~48행 후순위 |
| LOG-01·REV-01 | 명세 보류 | PRD 요구사항이며 ERD·제공 계약 확인 필요 |
| COM-01·COM-02 | [커뮤니티·신고](community.md) | 90~103행 우선 |
| COM-03 | [팔로우·팔로잉](follow.md) | 12~17행 우선 |
| NTF-01 | [알림](notifications.md) | 67~70·72~75행 우선 |
| MED-01 | [공통 미디어](media.md) | 76~89행 우선 |
| 지도 화면 | [지도·병원 조회](hospital.md) | 4행·D16 후순위 |

화면 소개·헤더·푸터의 정적 문구는 화면 구현에서 관리한다. 알림 아이콘·접종 동물 선택처럼 기존 API를 조합하는 화면 동작은 별도 중복 엔드포인트를 만들지 않는다.

## 미정 정책 확인 위치

- D11 — 인증·복구·세션·회원 변경·탈퇴. auth.md에 설계 제안을 표시했다.
- D12 — 반려동물·접종·건강·진료 필수값·단위·범위·날짜. 각 문서 입력 모델은 후보 필드다.
- D08·D15 — 커뮤니티·팔로우의 공개 범위, 알림 이벤트 식별·전달 및 조회 모델 동기화 방식.
- D04·D05·D06·D07·D16·D17 — 후순위 상담 상태·자료 공유·연동·일지·후기·지도 경계.
- D18·D19 — MongoDB/MySQL/미디어 연결, 제약·인덱스, 파일 제한·보관·정리.

검증은 문서의 경로·링크·모델·PRD 연결 확인을 대상으로 한다. 실제 서버·DB·OAuth·메일·파일 저장소·실시간 연동은 구현 이후 검증한다.
