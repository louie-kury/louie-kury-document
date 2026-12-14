# 실시간 상담 매칭 API

**담당 서비스 (Eureka 등록명 · Gateway 라우트 ID)** `matching-service`. [서비스 ID와 Gateway 매칭](README.md#서비스-id와-gateway-매칭)

진료과목 목록과 상담 신청 응답은 현재 서비스 구현을 반영하며, 매칭 취소는 서비스 PR #28의 구현을 반영한다. 그 밖의 내용은 **후순위 설계 초안**이다. [PRD](../prd.md)의 `CON-01`~`CON-05`, `VET-01`과 요구사항정의서 `(필수3)요구사항정의서` 42~48행을 근거로 한다.

[공통 계약](README.md)을 적용한다. 아래 모델은 성공 응답 `data`이며 모든 ID는 문자열이다. 구현 상태를 명시하지 않은 HTTP 경로·상태 코드·내부 상태의 영문 표기는 설계안이다. 가용 정보·수락과 상담 연결의 매칭 서비스 작업본은 아래 절에 별도 표기하고, 미정 제공 계약은 `D04`~`D07`·`D17`에서 확인한다.

## 수의사 매칭 제안·수락 — 구현 작업본

[매칭 서비스 PR #34](https://github.com/louie-kury/JYJ-matching-service/pull/34)의 코드 기준이다. 해당 PR은 아직 머지되지 않아 배포된 API라는 뜻이 아니다. 아래 경로는 서비스 내부 경로이며 실제 Gateway 라우트는 확인되지 않았다. 격리 MySQL 8.4 테스트 스키마에서 거리·시간 경계와 동시 수락·취소 경합을 검증했으나 실제 배포 DB, Gateway 및 수의사 로그인 연동은 검증하지 않았다.

| 기능 | 서비스 경로 | 성공 응답 `data` | 주요 오류 |
| --- | --- | --- | --- |
| 본인 제안 목록 | `GET /api/veterinarians/me/matching-offers` | `[{offerId, requestId, hospitalId, distanceMeters, channel}]` | 401 인증 실패, 404 수의사 없음 |
| 본인 제안 수락 | `POST /api/veterinarians/me/matching-offers/{offerId}/acceptance` | `{offerId, requestId, status: "MATCHED"}` | 400 UUID 오류, 401 인증 실패, 404 수의사·본인 제안 없음, 409 상태 충돌 |

Gateway 내부 인증 정보와 Bearer의 계정 UUID를 검증하고 `svc_clinic.veterinarian.account_uuid`로 수의사를 찾는다. 목록은 본인에게 유효한 제안만 반환하며 빈 목록은 빈 배열이다. 수락할 때 `is_available = 1`, 종료되지 않은 근무와 병원 소속, 채널 허용 및 제안·요청의 상태와 기한을 확인한다. 이미 수락한 같은 제안은 기존 `MATCHED` 결과를 반환한다. 수의사가 없으면 404 `수의사 정보를 찾을 수 없습니다.`, 본인 제안이 아니거나 없는 제안은 404 `매칭 제안을 찾을 수 없습니다.`를 반환한다. `veterinarian.status` 의미와 실제 계정 매핑은 미확인이다.

스케줄러는 기본적으로 비활성이며 `MATCHING_OFFER_SCHEDULER_ENABLED=true`로 활성화한다. 요청 경과 0초 500m, 10초 1km, 20초 1.5km, 30초 5km, 40초 10km로 반경을 넓히고 전체 요청 기한은 기존 생성 로직의 60초다. 병원 좌표 기준 가까운 수의사부터 한 명씩 제안하며, 응답 기한은 최대 5초와 전체 요청 만료 중 빠른 시각이다. 동률은 수의사 UUID 순이고 이미 제안한 수의사에게 같은 요청을 다시 제안하지 않는다. 주기 실행이므로 실제 단계 전환은 지연될 수 있다.

실행 전 실제 매칭 스키마와 같은 MySQL 인스턴스의 `svc_clinic` 읽기·잠금 권한을 확인하고 필요한 테이블을 별도로 준비해야 한다. 자동 마이그레이션은 없다. 구체적인 SQL과 버전별 권한은 [서비스 README](https://github.com/louie-kury/JYJ-matching-service/blob/feat/33-vet-availability-acceptance/README.md)를 참조한다. 활성 배정 유일 제약은 이 매칭 DB 테이블을 거치는 배정만 보호한다. 다른 서비스의 독립 배정은 보장하지 않는다.

상담 생성·연결은 별도의 PR #42 작업본이며, 상담 종료와 종료 후 배정 해제는 후속 작업이다. 현재 활성 배정은 자동 해제되지 않으므로 한 번 수락한 수의사는 다시 배정되지 않는다. 이 구현은 실제 상담 연결이나 종료가 완료됐다는 의미가 아니다.

## 데이터 모델

| 모델 | 필드 |
| --- | --- |
| ConsultationInput | `petId:string`, `medicalSubjectId:string`, `isEmergency:boolean`, `channel:CHAT 또는 VIDEO`, `symptom?:string`, `location:{latitude:number,longitude:number}` |
| ConsultationApplication | `requestId:string`, `status:string`, `requestedAt:datetime` |
| VeterinarianInfo | `veterinarianId:string`, `name:string`, `hospital:{hospitalId:string,name:string}` |
| ConsultationItem | `consultationId:string`, `pet:{petId:string,name:string}`, `veterinarian:VeterinarianInfo?`, `channel:string`, `status:string`, `requestedAt:datetime` |
| ConsultationDetail | ConsultationItem + `symptom:string?`, `matchedAt:datetime?` |
| MatchingCancellation | `requestId:string`, `status:CANCELLED` |
| MatchingStatus (제안) | `requestId:string`, `status:string`, `requestedAt:datetime`, `expiresAt:datetime?`, `elapsedSeconds:integer`, `veterinarian:VeterinarianInfo?` |
| Connection (PR #42 작업본) | `consultationId:string`, `channel:CHAT 또는 VIDEO`, `status:PREPARED 또는 READY`, `serverUrl:string?`, `participantToken:string?` |
| ChatMessage (PR #42 작업본) | `id:string`, `sequence:integer`, `senderId:string`, `text:string`, `createdAt:datetime` |
| EndAcceptance | `actionId:string`, `consultationId:string`, `status:ACCEPTED`, `requestedAt:datetime` |
| MatchingStreamStatus | `requestId:string`, `status:string`, `requestedAt:datetime`, `expiresAt:datetime`, `elapsedSeconds:integer`, `veterinarianId:string?`, `hospitalId:string?` |

- `medicalSubjectId`와 `isEmergency`는 ERD의 필수 진료 과목과 긴급 여부를 위한 API 입력 제안이다. `symptom`은 선택 메모이며 최대 200자다. 증상 선택 목록의 입력과 위치 권한 거부 시 대체 입력은 확정 전이다.
- 외부 응답과 DB enum을 그대로 노출하지 않는다. 화면 상태의 코드 초안은 `MATCHING`, `MATCHED`, `CONNECTING`, `IN_PROGRESS`, `ENDED`, `COMPLETED`, `CANCELLED`, `EXPIRED`, `CONNECTION_FAILED`다. `ENDED`와 `COMPLETED`의 구분·전이 조건은 `D04`에서 정한다.
- 매칭 전 수의사·병원 정보는 `null`이다.
- Connection의 화상 접속 정보는 서버가 발급한다. 임의 URL·토큰을 본문으로 받아 연결 대상으로 신뢰하지 않는다.

## 엔드포인트

모든 API는 Bearer 인증이 필요하다. 상담 관련 API의 본인 접근 범위는 아래 설계안을 따른다.

신청 응답의 `requestId`는 매칭 요청 UUID다. `consultationId`는 상담의 식별자이며 둘이 같다고 가정하지 않는다. [상담 ERD](../erd/svc_care.md)의 `consultation.request_uuid`는 nullable이고 외래키가 아니며, PR #42 작업본은 요청별 상담을 생성·재사용하고 두 식별자를 연결한다. 매칭 취소와 매칭 상태 구독은 신청의 `requestId`를 사용한다. 상담 연결 및 메시지 API는 `requestId`를 사용하고 연결 응답으로 별도의 `consultationId`를 반환한다.

매칭 상태 조회는 신청의 `requestId`를 사용하는 제안이며 아직 구현되지 않았다. 신청·조회·취소와 구독은 요청한 보호자 본인에게만 허용하며, 인증 실패는 401, 존재하지 않거나 본인 자원이 아닌 경우는 404로 처리하는 설계안이다. 매칭된 수의사의 상담 접근은 아래 PR #42 작업본을 참고한다.

### `GET /matching-service/api/medical-subjects`

매칭 서비스 PR [#11](https://github.com/louie-kury/JYJ-matching-service/pull/11)의 진료과목 목록 구현이다. 배포 및 Gateway 연동 확인 전이다.

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 진료과목 목록 | `GET /matching-service/api/medical-subjects` | `GET /api/medical-subjects` | Bearer 인증 | `MedicalSubject[]`, 200 | 401 AUTHENTICATION_REQUIRED, 503 UPSTREAM_UNAVAILABLE, 500 INTERNAL_SERVER_ERROR | CON-01 |

각 항목은 `medicalSubjectId:string` (UUID), `name:string`이다. 이름과 UUID 순으로 정렬하며 데이터가 없으면 빈 배열을 반환한다. 초기 항목은 내과·외과·피부과·안과·치과·기타다. 서비스는 Gateway 내부 토큰과 사용자 식별자를 검증한다. 과목 사용 중지·관리 정책은 아직 구현되지 않았다.

요청 예시 (Gateway 경로는 연동 확인 전):

```http
GET /matching-service/api/medical-subjects HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`, 일부 항목):

```json
{
  "data": [
    { "medicalSubjectId": "c642b014-4e47-4df8-ad99-40d4e4bd0001", "name": "내과" }
  ]
}
```

현재 서비스는 매칭 DB의 `medical_subject`를 조회한다. [상담 ERD](../erd/svc_care.md)의 `svc_care.medical_subject` 표기와 데이터 원본 위치가 달라 정합성 확인이 필요하다.

이 목록 API와 상담 신청의 유효성 검증은 별개다. 현재 신청 구현은 과목 UUID의 존재를 검사하지만 사용 가능 여부 정책은 미정이다. 인증·Pet 연동이나 설정이 준비되지 않으면 신청이 실패할 수 있으며 실제 Gateway·DB 연동은 확인되지 않았다.

### `POST /matching-service/api/consultations`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 실시간 상담 신청 | `POST /matching-service/api/consultations` | `POST /api/consultations` | Body `ConsultationInput`, Header `Idempotency-Key` | `ConsultationApplication`, 201 | 400 VALIDATION_ERROR, 401 AUTHENTICATION_REQUIRED, 404 NOT_FOUND, 409 IDEMPOTENCY_CONFLICT, 503 UPSTREAM_UNAVAILABLE | CON-01·CON-05 |

다음은 신청 API의 설계안이다. 보호자와 반려동물의 관계를 확인하고 유효한 진료 과목·긴급 여부·위치·채널을 검사하도록 제안한다. 신청 접수는 매칭 성공을 뜻하지 않으며 응답의 `MATCHING`은 대기 상태다. 인증 정보에서 보호자를 식별하며 다른 보호자의 동물은 조회할 수 없는 동물과 같이 404로 처리한다. 동일한 멱등성 키와 입력의 재시도는 기존 결과를 반환하고, 동일 키에 다른 입력이면 409다.

요청 예시:

```http
POST /matching-service/api/consultations HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "petId": "11111111-1111-4111-8111-111111111111",
  "medicalSubjectId": "22222222-2222-4222-8222-222222222222",
  "isEmergency": false,
  "channel": "CHAT",
  "symptom": "상담 요청",
  "location": {
    "latitude": 37.5,
    "longitude": 127.0
  }
}
```

응답 예시 (`201`):

```json
{
  "data": {
    "requestId": "33333333-3333-4333-8333-333333333333",
    "status": "MATCHING",
    "requestedAt": "2026-11-19T01:00:00Z"
  }
}
```

### `GET /matching-service/api/consultations`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 내 상담 목록 | `GET /matching-service/api/consultations` | `GET /api/consultations` | Query `petId?:string`, `status?:string`, `page`, `size` | `Page<ConsultationItem>`, 200 | 400 VALIDATION_ERROR, 404 NOT_FOUND | CON-04 |

요청 예시:

```http
GET /matching-service/api/consultations?page=0&size=20 HTTP/1.1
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

### `GET /matching-service/api/consultations/{requestId}` — 구현 작업본

[매칭 서비스 PR #32](https://github.com/louie-kury/JYJ-matching-service/pull/32) 기준이며 머지·배포를 뜻하지 않는다. Gateway 경로와 실제 연동은 확인 전이다.

| 기능 | Gateway 요청 경로 | 서비스 경로 | 성공 | 주요 오류 |
| --- | --- | --- | --- | --- |
| 본인 매칭 요청 상세 | `GET /matching-service/api/consultations/{requestId}` | `GET /api/consultations/{requestId}` | 아래 데이터, 200 | 400 VALIDATION_ERROR, 401 AUTHENTICATION_REQUIRED, 404 NOT_FOUND |

신청 응답의 요청 UUID를 사용한다. 내부 인증과 Bearer 인증이 필요하며 타인의 요청과 없는 요청은 같은 404다. 유효하지 않은 UUID는 400이다. 조회 시 DB 시각 기준 기한에 도달한 `MATCHING`은 응답에 `EXPIRED`로 표시하지만 저장 상태는 변경하지 않는다.

```json
{
  "data": {
    "requestId": "33333333-3333-4333-8333-333333333333",
    "petId": "11111111-1111-4111-8111-111111111111",
    "medicalSubjectId": "22222222-2222-4222-8222-222222222222",
    "channel": "CHAT",
    "emergency": false,
    "latitude": 37.5,
    "longitude": 127.0,
    "symptom": null,
    "status": "MATCHING",
    "requestedAt": "2026-11-19T01:00:00Z",
    "expiresAt": "2026-11-19T01:01:00Z",
    "veterinarianId": null,
    "hospitalId": null,
    "petName": "루이",
    "petNameAvailability": "AVAILABLE"
  }
}
```

`petName`은 신청 시 저장한 이름이며 기존 데이터에 이름이 없으면 `null`과 `UNAVAILABLE`을 반환한다. 미배정 수의사·병원 ID는 `null`이다. 실제 상담 이력, 상담일지·첨부 및 수의사·병원 이름은 포함하지 않는다. 매칭 DB에 목록 기능의 `pet_name_snapshot` 컬럼이 준비돼야 한다.

### `GET /matching-service/api/consultations/{requestId}/matching` (제안)

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 진행·결과 | `GET /matching-service/api/consultations/{requestId}/matching` | `GET /api/consultations/{requestId}/matching` | 신청 응답의 `requestId` (UUID) | `MatchingStatus`, 200 | 400 VALIDATION_ERROR, 401 AUTHENTICATION_REQUIRED, 404 NOT_FOUND | CON-02·CON-05 |

이 경로·응답·오류는 [매칭 서비스 이슈 #23](https://github.com/louie-kury/JYJ-matching-service/issues/23)의 제안이며 최종 구현 전이다. 인증된 보호자 본인의 요청만 조회하고 타인의 요청과 없는 요청은 같은 404로 처리한다. 저장소 장애를 404로 바꾸지 않으며 구체적인 오류 응답은 구현 시 확인한다.

`elapsedSeconds`는 접수 이후 서버 기준 경과 시간의 제안이다. 현재 신청 저장 구현은 요청 시각으로부터 60초 후 기한을 저장하지만, 자동 만료 처리 책임과 조회 시 전이 여부는 미정이다. 기한이 지났다는 사실만으로 상태가 `EXPIRED`로 바뀌었다고 가정하지 않는다. `MATCHED`에서 수의사·병원 이름의 제공처와 미연동 시 응답도 미정이다. 아래 `veterinarian: null`은 매칭 대기 예시이며 최종 필드 계약이 아니다.

요청 예시:

```http
GET /matching-service/api/consultations/33333333-3333-4333-8333-333333333333/matching HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "requestId": "33333333-3333-4333-8333-333333333333",
    "status": "MATCHING",
    "requestedAt": "2026-11-19T01:00:00Z",
    "expiresAt": "2026-11-19T01:01:00Z",
    "elapsedSeconds": 0,
    "veterinarian": null
  }
}
```

### `GET /matching-service/api/consultations/{requestId}/stream`

아래 계약은 [매칭 서비스 PR #39](https://github.com/louie-kury/JYJ-matching-service/pull/39)의 구현 작업본을 기준으로 한다. 이 PR은 아직 병합되지 않았으며 실제 배포와 Gateway 연동은 확인되지 않았다.

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 상태 구독 | `GET /matching-service/api/consultations/{requestId}/stream` | `GET /api/consultations/{requestId}/stream` | 신청 응답의 `requestId` (UUID) | `status` 이벤트 스트림, 200 | 400 VALIDATION_ERROR, 401 AUTHENTICATION_REQUIRED, 404 NOT_FOUND, 500 INTERNAL_SERVER_ERROR, 503 UPSTREAM_UNAVAILABLE | CON-02·CON-05 |

구독은 신청한 보호자 본인만 가능하며 타인의 요청과 없는 요청은 동일한 404다. Gateway 내부 인증과 Bearer 토큰이 필요하다. 최초로 현재 상태를 보낸 뒤 `MATCHING` 상태에 대해 DB를 약 1초 간격으로 조회하여 변경을 보낸다. 만료 시각이 지난 대기는 DB 상태를 바꾸지 않고 `EXPIRED`로 표시한다. `MATCHED`, `CANCELLED`, `EXPIRED`를 보낸 뒤 연결을 종료한다. 구독 하나당 조회마다 단일 SELECT를 실행하며 지연은 DB와 서버 부하에 따라 달라질 수 있다. 스트림 연결 전에 발생한 오류는 `application/json` 공통 오류 응답으로 반환한다.

```http
GET /matching-service/api/consultations/33333333-3333-4333-8333-333333333333/stream HTTP/1.1
Authorization: Bearer <액세스 토큰>
Accept: text/event-stream
```

응답 예시 (`200 text/event-stream`, JSON 래퍼 없음):

```text
event: status
data: {"requestId":"33333333-3333-4333-8333-333333333333","status":"MATCHING","requestedAt":"2026-11-19T01:00:00Z","expiresAt":"2026-11-19T01:01:00Z","elapsedSeconds":0,"veterinarianId":null,"hospitalId":null}
```

인스턴스당 연결은 최대 32개이며 최대 60초 또는 Bearer·내부 토큰 만료 중 빠른 시각까지 유지한다. 상태 변화가 없으면 약 15초마다 heartbeat 주석을 보낸다. 오류나 연결 종료 후에는 인증을 갱신하고 상태 조회 API로 최신 상태를 확인한 뒤 다시 연결한다. 이벤트 이력 및 `Last-Event-ID` 재생은 지원하지 않으며 연결이 끊긴 동안의 모든 변화를 보장하지 않는다. 상담 연결·진행·종료 상태는 제공하지 않는다. 실제 Gateway 스트리밍·시간 제한과 배포 DB·다중 인스턴스·부하 검증은 별도로 필요하다.

### `POST /matching-service/api/consultations/{requestId}/cancellation`

매칭 서비스 [PR #28](https://github.com/louie-kury/JYJ-matching-service/pull/28)의 구현을 반영한다. 실제 Gateway·MySQL 연동과 배포 확인은 별도다.

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 요청 취소 | `POST /matching-service/api/consultations/{requestId}/cancellation` | `POST /api/consultations/{requestId}/cancellation` | 신청 응답의 `requestId` (UUID), 본문 없음 | `MatchingCancellation`, 200 | 400 VALIDATION_ERROR, 401 AUTHENTICATION_REQUIRED, 404 NOT_FOUND, 409 STATE_CONFLICT | CON-02 |

인증된 보호자 본인의 매칭 대기 요청만 취소한다. Gateway 내부 인증 정보도 필요하다. 존재하지 않는 요청과 타인의 요청은 동일하게 404다. 비어 있지 않은 본문은 400이며 취소 사유는 받지 않는다.

DB 시각 기준 기한 전인 `MATCHING` 요청은 `CANCELLED`로 변경한다. 이미 `CANCELLED`인 요청을 재시도하면 같은 성공 결과를 반환한다. `MATCHED`·`EXPIRED` 요청은 409다. 기한에 도달했거나 지난 `MATCHING` 요청은 `EXPIRED`로 저장한 뒤 409를 반환한다. 취소와 수락·만료 경합은 DB 상태 전이에서 처리한다. 수의사 수락의 매칭 서비스 작업본은 위 절에 별도로 기록한다. 취소 이벤트 발행은 범위 밖이며 매칭 후 상담 취소는 D04·D17 확정 전이다.

요청 예시:

```http
POST /matching-service/api/consultations/33333333-3333-4333-8333-333333333333/cancellation HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "requestId": "33333333-3333-4333-8333-333333333333",
    "status": "CANCELLED"
  }
}
```

### 상담 연결 및 텍스트 메시지 — 구현 작업본

[매칭 서비스 PR #42](https://github.com/louie-kury/JYJ-matching-service/pull/42)의 구현 기준이며 머지·배포된 API라는 뜻은 아니다. 아래 Gateway 경로는 라우트 적용을 전제로 하며 실제 Gateway 연동은 확인되지 않았다. 신청 ID `requestId`와 반환되는 상담 ID `consultationId`는 서로 다르다. Bearer 토큰과 Gateway 내부 인증이 필요하며 신청 보호자 또는 실제 배정된 수의사만 이용할 수 있다. 타인의 요청과 없는 요청은 동일하게 404다.

| 기능 | Gateway 요청 경로 | 서비스 경로 | 입력 | 성공 응답 `data`·상태 | 주요 오류 |
| --- | --- | --- | --- | --- | --- |
| 상담 연결 준비 | `POST /matching-service/api/consultations/{requestId}/connections` | `POST /api/consultations/{requestId}/connections` | `Idempotency-Key`, 본문 없음 | `Connection`, 200 | 400 잘못된 입력, 401 인증 실패, 404 없음·타인, 409 상태·멱등 충돌, 503 저장소·설정 오류 |
| 텍스트 전송 | `POST /matching-service/api/consultations/{requestId}/messages` | `POST /api/consultations/{requestId}/messages` | `Idempotency-Key`, JSON `{"text":"내용"}` | `ChatMessage`, 200 | 400 잘못된 입력, 401 인증 실패, 404 없음·권한 없음, 409 멱등 충돌, 503 저장 오류 |
| 텍스트 조회 | `GET /matching-service/api/consultations/{requestId}/messages?after=0` | `GET /api/consultations/{requestId}/messages?after=0` | 선택 `after` 순번 | `ChatMessage[]`, 200 | 400 잘못된 입력, 401 인증 실패, 404 없음·권한 없음, 503 저장소 오류 |

연결은 `MATCHED` 요청의 상담과 채널별 방을 생성하거나 재사용한다. 요청 키는 공백 없는 출력 가능 ASCII 1~128자이며 계정별로 비교한다. 같은 계정·키를 다른 요청에 쓰면 409다. `VIDEO`는 `status: READY`, LiveKit 서버 주소와 해당 방·참가자로 제한된 5분 토큰을 반환한다. `CHAT`은 `status: PREPARED`, 서버 주소와 토큰은 null이다. 두 상태는 접속 준비만 뜻하며 두 사람의 실제 연결을 보장하지 않는다. 응답은 `Cache-Control: no-store`이고 재시도 시 방은 재사용하되 토큰은 달라질 수 있다.

메시지는 준비된 채팅방에만 보낼 수 있다. `text`는 공백만으로 구성될 수 없고 최대 4,000자다. 같은 방·보낸 사람·키와 같은 내용의 재전송은 기존 메시지를 반환하고 내용이 다르면 409다. 조회는 `after` 기본값 0 이후 순번 오름차순으로 최대 100건이다. 마지막 `sequence`를 다음 `after`로 전달해 폴링한다. 메시지 응답에도 `Cache-Control: no-store`가 적용된다. 이미지 첨부는 미구현이다.

배포 전 매칭 DB와 같은 MySQL 인스턴스의 `svc_care`·`svc_clinic` 접근 권한 및 진료과 UUID 대응을 확인해야 한다. [서비스 SQL](https://github.com/louie-kury/JYJ-matching-service/blob/feat/40-consultation-connection/src/main/resources/sql/connection-schema.sql)의 사전 중복 검사와 적용·롤백 검토 후 멱등성 테이블 및 상담 요청별·화상 상담별 유일 제약을 준비한다. 자동 마이그레이션은 없다. 기존 중복은 임의 삭제하지 않는다. 채팅에는 트랜잭션을 지원하는 MongoDB replica set, 컬렉션 권한 및 [메시지 인덱스](https://github.com/louie-kury/JYJ-matching-service/blob/feat/40-consultation-connection/src/main/resources/sql/chat-mongodb-index.js)가 필요하다. LiveKit과 MongoDB 환경 설정은 [서비스 README](https://github.com/louie-kury/JYJ-matching-service/blob/feat/40-consultation-connection/README.md)를 따른다. 상담·방 저장 뒤 MongoDB 준비 확인이 실패할 수 있으며 재시도는 기존 상담·방을 재사용한다.

격리 DB 검증과 실제 연동 검증은 구분한다. 실제 Gateway·배포 DB·LiveKit 및 두 참여자의 통신은 미검증이며, 연결 성립 확인·종료와 이미지 전송도 제공하지 않는다.

### `POST /matching-service/api/consultations/{consultationId}/termination`

**미구현 설계 초안:** 아래 경로와 응답은 확정된 계약이 아니다. 보호자와 배정 수의사의 종료 요청과 준비 상태의 종료가 허용된다. 권한·상태·종료 실행 및 결과 확인의 구체 계약은 [상담 종료 API 계약 제안](consultation-termination.md)에서 정리한다. 매칭 상태 스트림은 상담 종료 상태를 제공하지 않는다.

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 상담 종료 요청 | `POST /matching-service/api/consultations/{consultationId}/termination` | `POST /api/consultations/{consultationId}/termination` | Header `Idempotency-Key`, 본문 없음 | `EndAcceptance`, 202 | 404 NOT_FOUND, 409 STATE_CONFLICT·IDEMPOTENCY_CONFLICT, 503 UPSTREAM_UNAVAILABLE | CON-03·CON-04 |

요청 예시:

```http
POST /matching-service/api/consultations/22222222-2222-4222-8222-222222222222/termination HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
```

응답 예시 (`202`):

```json
{
  "data": {
    "actionId": "33333333-3333-4333-8333-333333333333",
    "consultationId": "22222222-2222-4222-8222-222222222222",
    "status": "ACCEPTED",
    "requestedAt": "2026-11-19T10:00:00+09:00"
  }
}
```

### `GET /matching-service/api/consultations/{requestId}/veterinarian` — 구현 작업본

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 상대 정보 | `GET /matching-service/api/consultations/{requestId}/veterinarian` | `GET /api/consultations/{requestId}/veterinarian` | 매칭 요청 UUID | `VeterinarianInfo`, 200 | 400 VALIDATION_ERROR, 401 인증 실패, 404 NOT_FOUND, 409 STATE_CONFLICT, 500 서버 오류, 503 UPSTREAM_UNAVAILABLE | VET-01 |

Bearer 토큰과 Gateway 내부 인증이 필요하며 요청한 보호자 본인만 조회할 수 있다. `requestId`는 상담 ID가 아닌 매칭 요청 UUID다. 타인의 요청과 없는 요청은 동일하게 404로 처리한다. `MATCHED`가 아닌 요청은 409, 확정된 요청에 배정 ID가 없으면 500이다.

저장된 배정 수의사·병원 UUID를 사용해 `svc_clinic` DB의 현재 이름을 읽는다. 수의사의 현재 소속으로 병원을 추정하거나 이름의 과거 스냅샷을 반환하지 않는다. 수의사·병원 정보가 없거나 DB 조회가 실패하면 503을 반환한다. 실제 clinic DB 스키마·권한 및 Gateway 연동은 미검증이다. 표시하는 수의사와 실제 상담 상대의 일치는 실제 연동에서 검증하지 못했다.

요청 예시:

```http
GET /matching-service/api/consultations/11111111-1111-4111-8111-111111111111/veterinarian HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "veterinarianId": "22222222-2222-4222-8222-222222222222",
    "name": "수의사",
    "hospital": {
      "hospitalId": "33333333-3333-4333-8333-333333333333",
      "name": "동물병원"
    }
  }
}
```

### 매칭 상태 구독 처리

스트림은 `status` 이벤트의 `data`에 매칭 요청 현재 상태를 보낸다. JSON 래퍼·이벤트 재생은 없으며 Bearer 헤더를 지원하는 클라이언트를 사용하고 접근 토큰을 URL 쿼리로 전달하지 않는다. 연결 종료 후 상태를 재조회하고 재연결한다. 상담 상태 제공은 별도 계약이 필요하며 신청·상담 식별자 연결은 PR #42 작업본을 참고한다.

## 신청·매칭 처리

1. 신청한 동물의 소유권·삭제 상태, 진료 과목·긴급 여부·채널과 위치를 검사한다. 작성자와 상담 주체는 인증 정보에서 얻는다.
2. 요청을 매칭 대기로 저장하고 가까운 병원부터 탐색한다. 상담 생성 시점과 필수 데이터의 생성 방법은 `D18`에서 정한다.
3. 수락 결과와 취소·만료 이벤트가 경합해도 한 최종 상태만 반영한다. 취소·만료된 요청은 뒤늦은 수락으로 연결하지 않는다. 한 요청은 한 수의사에게만 확정한다.
4. 매칭 성공·미매칭·취소를 상태 조회와 실시간 전달에 동일하게 반영한다. 이벤트는 중복·순서 변경 가능성을 고려해 버전 또는 순번을 포함할지 `D17`에서 정한다. 클라이언트는 재연결 후 상태 API로 최신 결과를 재조회한다.

진행 중 상담이 있는 수의사는 다른 요청에 중복 배정하지 않는다. 제안 조회·수락의 매칭 서비스 작업본은 위 절에 별도 기록하며, 거절 및 후속 상담 연동은 D17에서 정한다. 동일 후보에 같은 요청을 중복 전달하지 않는 기존 합의를 연동 설계에 반영한다.

`Idempotency-Key`는 같은 주체·동작·같은 입력의 재시도에 기존 결과를 반환한다. 같은 키로 다른 입력을 제출하면 409다. 멱등성 키 저장과 신청 상태가 분리되어 중복 신청되는 경우를 방지하고, 키 보관 기간은 구현 전에 정한다.

매칭 서비스 작업본은 위 절의 반경과 60초를 적용하며, 그 외 정책은 `D17`에서 관리한다. 응답 `expiresAt`은 서버가 확정한 기한이 있을 때만 제공한다. 클라이언트가 임의로 반경·만료를 확정하지 않도록 한다.

### ERD와 맞출 항목

[매칭 ERD](../erd/svc_matching.md)의 `consultation_request`는 수의사 배정 전 `assigned_vet_uuid`를 비울 수 있으며, `match_offer`와 `match_wave`는 후보별 제안과 탐색 차수를 기록한다. [상담 ERD](../erd/svc_care.md)의 `consultation.request_uuid`는 매칭 요청 UUID를 기록하는 nullable 컬럼이며 외래키는 선언되지 않았다. 공개 API의 상담 ID와 요청 UUID의 매핑 및 상담 생성 시점은 미정이다. ERD의 `expire_at`, 지역·지오해시·탐색 반경 등 필수값을 서버에서 어떻게 얻을지, 만료 기한이 미확정일 때 어떻게 저장할지 D17·D18에서 정한다. DB 컬럼이 존재한다는 사실만으로 API 입력이나 탐색 정책을 확정하지 않는다.

## 연결·취소·종료

- 취소는 매칭 대기 중 보호자에게 허용한다. 같은 취소 재시도는 기존 취소 결과를 반환한다. 매칭 후 허용 시점은 `D04`·`D17`을 확정한 뒤 적용하며 허용되지 않는 현재 상태에는 409를 반환한다.
- 연결 요청은 매칭된 본인 상담에 한정한다. 같은 키의 재시도로 새 세션을 여러 개 만들지 않는다. 외부 생성 성공 후 내부 저장 실패가 생기면 기존 세션을 재사용하거나 정리·재처리할 수 있게 식별자를 기록한다.
- 종료 요청 접수 202는 연결 종료의 성공 확정을 뜻하지 않는다. 실제 종료 결과를 확인하는 상세 조회·스트림은 아직 확정되거나 구현되지 않았다. 종료 이벤트가 중복되어도 종료 시각·완료 상태를 중복 반영하거나 되돌리지 않아야 한다.
- 외부 연결이 성립하지 않았으면 정상 완료로 표시하지 않는다. 연결 실패를 기록하고 재연결 안내를 제공한다. 연결 정보와 토큰은 상담 당사자만 받을 수 있다.
- 상담 신청에는 이미지를 첨부하지 않는다. 상담 중 채팅에서는 이미지를 주고받을 수 있으며 전송·접근·보관 계약은 별도 확정한다.

일지·후기 요구는 유지된다. 현재 ERD와 제공 계약에서 해당 저장·연결 방식을 확인할 수 없어 이 API 초안에서는 제외하며, 구현 전 관련 데이터 구조와 연동을 결정해야 한다.

## 구현 전 확인

| PRD 항목 | 확인 내용 |
| --- | --- |
| D04 | 연결 종료·업무 완료 관계, 취소·중단·재시도와 완료 오처리 |
| D05 | 증상 메모의 후보·확정 상대 전달 범위 |
| D06 | 채팅·화상 업체, 연결/종료 이벤트, 세션 만료·재연결·이력 보관 |
| D16 | 상대 정보 제공 범위 |
| D17 | 가용 상태·수락 제공 주체·인증, 위치·거리·탐색 순서·반경·기한·전달 채널 |
| D18 | MySQL 상담과 MongoDB 반려동물의 식별자 연결·상태 저장·멱등성 제약 |

종료 이벤트의 내부 연동 API는 제공 주체와 인증 계약을 정한 뒤 명세화한다. 수의사 수락 API의 매칭 서비스 작업본은 위 절에 기록한다. 현재 문서는 보호자 API 초안이며 실제 상담 제공 업체·서버·DB 연동 검증은 수행하지 않았다.

