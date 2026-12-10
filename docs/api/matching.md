# 실시간 상담 매칭 API

**담당 서비스 (Eureka 등록명 · Gateway 라우트 ID)** `matching-service`. [서비스 ID와 Gateway 매칭](README.md#서비스-id와-gateway-매칭)

진료과목 목록을 제외한 내용은 **후순위 설계 초안**이다. [PRD](../prd.md)의 `CON-01`~`CON-05`, `VET-01`과 요구사항정의서 `(필수3)요구사항정의서` 42~48행을 근거로 한다. 보호자는 위치 기반 매칭으로 채팅·화상 상담을 신청하고 진행·종료·이력을 확인한다.

[공통 계약](README.md)을 적용한다. 아래 모델은 성공 응답 `data`이며 모든 ID는 문자열이다. 진료과목 목록을 제외한 HTTP 경로·상태 코드·내부 상태의 영문 표기는 설계안이다. 가용 정보·수락·상담 연결의 외부 제공 계약은 `D04`~`D07`·`D17`에서 확인한다.

## 데이터 모델

| 모델 | 필드 |
| --- | --- |
| ConsultationInput | `petId:string`, `medicalSubjectId:string`, `isEmergency:boolean`, `channel:CHAT 또는 VIDEO`, `symptom?:string`, `location:{latitude:number,longitude:number}` |
| VeterinarianInfo | `veterinarianId:string`, `name:string`, `hospital:{hospitalId:string,name:string}` |
| ConsultationItem | `consultationId:string`, `pet:{petId:string,name:string}`, `veterinarian:VeterinarianInfo?`, `channel:string`, `status:string`, `requestedAt:datetime` |
| ConsultationDetail | ConsultationItem + `symptom:string?`, `matchedAt:datetime?` |
| MatchingStatus | `consultationId:string`, `status:string`, `requestedAt:datetime`, `expiresAt:datetime?`, `elapsedSeconds:integer`, `veterinarian:VeterinarianInfo?` |
| Connection | `connectionId:string`, `channel:string`, `status:string`, `expiresAt:datetime?`, `access:{url:string?,token:string?}` |
| EndAcceptance | `actionId:string`, `consultationId:string`, `status:ACCEPTED`, `requestedAt:datetime` |
| ConsultationEvent | `eventId:string`, `type:string`, `consultationId:string`, `occurredAt:datetime`, `data:object` |

- `medicalSubjectId`와 `isEmergency`는 ERD의 필수 진료 과목과 긴급 여부를 위한 API 입력 제안이다. `symptom`은 선택 메모이며 최대 200자다. 증상 선택 목록의 입력과 위치 권한 거부 시 대체 입력은 확정 전이다.
- 외부 응답과 DB enum을 그대로 노출하지 않는다. 화면 상태의 코드 초안은 `MATCHING`, `MATCHED`, `CONNECTING`, `IN_PROGRESS`, `ENDED`, `COMPLETED`, `CANCELLED`, `EXPIRED`, `CONNECTION_FAILED`다. `ENDED`와 `COMPLETED`의 구분·전이 조건은 `D04`에서 정한다.
- 매칭 전 수의사·병원 정보는 `null`이다.
- Connection의 외부 접속 정보는 채팅·화상 업체 계약에 따라 구체화한다. 임의 URL·토큰을 본문으로 받아 연결 대상으로 신뢰하지 않는다.

## 엔드포인트

모든 API는 Bearer 인증이 필요하다. 상담 관련 API의 본인 접근 범위는 아래 설계안을 따른다.

공개 API에서는 상담 신청부터 매칭을 시작한다. `/matching-service/api/consultations/{consultationId}/matching`은 해당 상담의 매칭 진행과 결과를 조회하는 경로다. 신청·조회·취소와 구독은 요청한 보호자 본인에게만 허용하며, 인증 실패는 공통 계약의 401, 존재하지 않거나 본인 상담이 아닌 경우는 404로 처리하는 설계안이다. 매칭된 수의사의 상담 접근 범위는 별도 연동 계약에서 정한다.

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

이 목록 API와 상담 신청의 유효성 검증은 별개다. 현재 신청은 과목의 존재·사용 가능 여부를 검증하지 않으며, 신청 검증기가 503을 반환하므로 신청 완료를 보장하지 않는다. 신청 시 과목 검증 연결은 [매칭 이슈 #9](https://github.com/louie-kury/JYJ-matching-service/issues/9)에서 진행한다.

### `POST /matching-service/api/consultations`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 실시간 상담 신청 | `POST /matching-service/api/consultations` | `POST /api/consultations` | Body `ConsultationInput`, Header `Idempotency-Key` | `ConsultationDetail`, 201 | 400 VALIDATION_ERROR, 404 NOT_FOUND, 409 IDEMPOTENCY_CONFLICT, 503 UPSTREAM_UNAVAILABLE | CON-01·CON-05 |

다음은 신청 API의 설계안이다. 보호자와 반려동물의 관계를 확인하고 유효한 진료 과목·긴급 여부·위치·채널을 검사하도록 제안한다. 현재 과목 검증은 미연결 상태다. 신청 접수는 매칭 성공을 뜻하지 않으며 응답의 `MATCHING`은 대기 상태다. 인증 정보에서 보호자를 식별하며 다른 보호자의 동물은 조회할 수 없는 동물과 같이 404로 처리한다. 동일한 멱등성 키와 입력의 재시도는 기존 결과를 반환하고, 동일 키에 다른 입력이면 409다.

요청 예시:

```http
POST /matching-service/api/consultations HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
Content-Type: application/json

{
  "petId": "pet_01",
  "medicalSubjectId": "subject_01",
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
    "consultationId": "consult_01",
    "pet": {
      "petId": "pet_01",
      "name": "루이"
    },
    "veterinarian": null,
    "channel": "CHAT",
    "status": "MATCHING",
    "requestedAt": "2026-11-19T10:00:00+09:00",
    "symptom": "상담 요청",
    "matchedAt": null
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

### `GET /matching-service/api/consultations/{consultationId}`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 상담 상세 | `GET /matching-service/api/consultations/{consultationId}` | `GET /api/consultations/{consultationId}` | 없음 | `ConsultationDetail`, 200 | 404 NOT_FOUND | CON-04 |

요청 예시:

```http
GET /matching-service/api/consultations/consult_01 HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "consultationId": "consult_01",
    "pet": {
      "petId": "pet_01",
      "name": "루이"
    },
    "veterinarian": null,
    "channel": "CHAT",
    "status": "MATCHING",
    "requestedAt": "2026-11-19T10:00:00+09:00",
    "symptom": "상담 요청",
    "matchedAt": null
  }
}
```

### `GET /matching-service/api/consultations/{consultationId}/matching`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 진행·결과 | `GET /matching-service/api/consultations/{consultationId}/matching` | `GET /api/consultations/{consultationId}/matching` | 없음 | `MatchingStatus`, 200 | 404 NOT_FOUND | CON-02·CON-05 |

`elapsedSeconds`는 요청 접수 이후 서버 기준 경과 시간이고, `expiresAt`은 확정된 기한이 없으면 `null`이다. `MATCHING`에서는 수의사가 `null`이며 `MATCHED`에서는 확정된 수의사와 병원 정보를 반환한다. `CANCELLED`와 `EXPIRED`는 각각 취소와 미매칭 종료를 나타낸다. 상태값은 외부 응답 초안이며 내부 저장 상태는 D18에서 정한다.

요청 예시:

```http
GET /matching-service/api/consultations/consult_01/matching HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "consultationId": "consult_01",
    "status": "MATCHING",
    "requestedAt": "2026-11-19T10:00:00+09:00",
    "expiresAt": null,
    "elapsedSeconds": 0,
    "veterinarian": null
  }
}
```

### `GET /matching-service/api/consultations/{consultationId}/stream`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭·상담 상태 구독 | `GET /matching-service/api/consultations/{consultationId}/stream` | `GET /api/consultations/{consultationId}/stream` | Header `Last-Event-ID?:string` | `ConsultationEvent` 스트림, 200 | 404 NOT_FOUND, 503 UPSTREAM_UNAVAILABLE | CON-02·CON-05 |

구독은 신청한 보호자 본인만 가능하다. 연결이 끊긴 뒤에는 매칭 상태 조회 API로 최신 상태를 확인한다. `Last-Event-ID`의 재전송 보장과 이벤트 유형은 D17에서 정하며, 현재 예시만으로 이벤트 유실이 없다고 가정하지 않는다.

요청 예시:

```http
GET /matching-service/api/consultations/consult_01/stream HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200 text/event-stream`, 이벤트 유형은 미정):

```text
id: event_01
event: <이벤트_유형>
data: {"eventId":"event_01","type":"<이벤트_유형>","consultationId":"consult_01","occurredAt":"2026-11-19T10:00:00+09:00","data":{}}
```

### `POST /matching-service/api/consultations/{consultationId}/cancellation`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 상담 취소 | `POST /matching-service/api/consultations/{consultationId}/cancellation` | `POST /api/consultations/{consultationId}/cancellation` | Body `{reason?:string}` | `ConsultationDetail`, 200 | 404 NOT_FOUND, 409 STATE_CONFLICT | CON-02·CON-04 |

보호자는 매칭 대기 중 취소할 수 있다. 같은 취소를 다시 요청하면 기존 취소 결과를 반환한다. 취소와 수락·만료가 경합할 때는 확정된 상태에 따라 처리하며, 이미 취소·만료된 상담은 늦은 수락으로 연결하지 않는다. 매칭 후 취소는 D04·D17 확정 전까지 허용을 보장하지 않는다.

요청 예시:

```http
POST /matching-service/api/consultations/consult_01/cancellation HTTP/1.1
Authorization: Bearer <액세스 토큰>
Content-Type: application/json

{
  "reason": "일정 변경"
}
```

응답 예시 (`200`):

```json
{
  "data": {
    "consultationId": "consult_01",
    "pet": {
      "petId": "pet_01",
      "name": "루이"
    },
    "veterinarian": null,
    "channel": "CHAT",
    "status": "CANCELLED",
    "requestedAt": "2026-11-19T10:00:00+09:00",
    "symptom": "상담 요청",
    "matchedAt": null
  }
}
```

### `POST /matching-service/api/consultations/{consultationId}/connections`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 상담 연결 | `POST /matching-service/api/consultations/{consultationId}/connections` | `POST /api/consultations/{consultationId}/connections` | Header `Idempotency-Key`, 본문 없음 | `Connection`, 201 | 404 NOT_FOUND, 409 STATE_CONFLICT·IDEMPOTENCY_CONFLICT, 503 UPSTREAM_UNAVAILABLE | CON-03 |

요청 예시:

```http
POST /matching-service/api/consultations/consult_01/connections HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
```

응답 예시 (`201`):

```json
{
  "data": {
    "connectionId": "connection_01",
    "channel": "CHAT",
    "status": "CONNECTING",
    "expiresAt": null,
    "access": {
      "url": null,
      "token": null
    }
  }
}
```

### `POST /matching-service/api/consultations/{consultationId}/termination`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 상담 종료 요청 | `POST /matching-service/api/consultations/{consultationId}/termination` | `POST /api/consultations/{consultationId}/termination` | Header `Idempotency-Key`, 본문 없음 | `EndAcceptance`, 202 | 404 NOT_FOUND, 409 STATE_CONFLICT·IDEMPOTENCY_CONFLICT, 503 UPSTREAM_UNAVAILABLE | CON-03·CON-04 |

요청 예시:

```http
POST /matching-service/api/consultations/consult_01/termination HTTP/1.1
Authorization: Bearer <액세스 토큰>
Idempotency-Key: <요청별 고유 키>
```

응답 예시 (`202`):

```json
{
  "data": {
    "actionId": "action_01",
    "consultationId": "consult_01",
    "status": "ACCEPTED",
    "requestedAt": "2026-11-19T10:00:00+09:00"
  }
}
```

### `GET /matching-service/api/consultations/{consultationId}/veterinarian`

| 기능 | Gateway 요청 경로 | 컨트롤러 수신 경로 | 입력 | 성공 data·상태 | 주요 오류 | PRD |
| --- | --- | --- | --- | --- | --- | --- |
| 매칭 상대 정보 | `GET /matching-service/api/consultations/{consultationId}/veterinarian` | `GET /api/consultations/{consultationId}/veterinarian` | 없음 | `VeterinarianInfo`, 200 | 404 NOT_FOUND, 409 STATE_CONFLICT, 503 UPSTREAM_UNAVAILABLE | VET-01 |

매칭이 확정되기 전에는 409를 반환한다. 확정 후 상대 정보 제공 서비스의 장애는 503으로 구분한다. 표시하는 수의사와 실제 상담 상대는 같아야 한다.

요청 예시:

```http
GET /matching-service/api/consultations/consult_01/veterinarian HTTP/1.1
Authorization: Bearer <액세스 토큰>
```

응답 예시 (`200`):

```json
{
  "data": {
    "veterinarianId": "vet_01",
    "name": "수의사",
    "hospital": {
      "hospitalId": "hospital_01",
      "name": "동물병원"
    }
  }
}
```

### 상담 상태 구독 처리

상태 구독은 SSE 방식의 설계 제안이며 `D17`의 전달 방식 확정 후 적용한다. 스트림은 JSON 래퍼를 사용하지 않으며 `id`에 `eventId`, `event`에 `type`, `data`에 ConsultationEvent JSON을 보낸다. 연결 이후 오류·종료·재연결 계약은 전달 채널과 함께 확정한다. Bearer 헤더를 지원하는 클라이언트 수신 방식을 정하고 접근 토큰을 URL 쿼리로 전달하지 않는다.

## 신청·매칭 처리

1. 신청한 동물의 소유권·삭제 상태, 진료 과목·긴급 여부·채널과 위치를 검사한다. 작성자와 상담 주체는 인증 정보에서 얻는다.
2. 요청을 매칭 대기로 저장하고 가까운 병원부터 탐색한다. 상담 생성 시점과 필수 데이터의 생성 방법은 `D18`에서 정한다.
3. 수락 결과와 취소·만료 이벤트가 경합해도 한 최종 상태만 반영한다. 취소·만료된 요청은 뒤늦은 수락으로 연결하지 않는다. 한 요청은 한 수의사에게만 확정한다.
4. 매칭 성공·미매칭·취소를 상태 조회와 실시간 전달에 동일하게 반영한다. 이벤트는 중복·순서 변경 가능성을 고려해 버전 또는 순번을 포함할지 `D17`에서 정한다. 클라이언트는 재연결 후 상태 API로 최신 결과를 재조회한다.

진행 중 상담이 있는 수의사는 다른 요청에 중복 배정하지 않는다. 후보에게 요청을 전달하는 방식과 가용 상태·수락·거절을 처리하는 주체 및 API는 D17에서 정한다. 동일 후보에 같은 요청을 중복 전달하지 않는 기존 합의를 연동 설계에 반영한다.

`Idempotency-Key`는 같은 주체·동작·같은 입력의 재시도에 기존 결과를 반환한다. 같은 키로 다른 입력을 제출하면 409다. 멱등성 키 저장과 신청 상태가 분리되어 중복 신청되는 경우를 방지하고, 키 보관 기간은 구현 전에 정한다.

기존 반경·전체 60초 합의의 최신 적용 여부는 `D17` 미정이다. 응답 `expiresAt`은 서버가 확정한 기한이 있을 때만 제공한다. 클라이언트가 임의로 반경·만료를 확정하지 않도록 한다.

### ERD와 맞출 항목

[매칭 ERD](../erd/svc_matching.md)의 `consultation_request`는 수의사 배정 전 `assigned_vet_uuid`를 비울 수 있으며, `match_offer`와 `match_wave`는 후보별 제안과 탐색 차수를 기록한다. [상담 ERD](../erd/svc_care.md)의 `consultation.request_uuid`는 매칭 요청 UUID를 기록하는 nullable 컬럼이며 외래키는 선언되지 않았다. 공개 API의 상담 ID와 요청 UUID의 매핑 및 상담 생성 시점은 미정이다. ERD의 `expire_at`, 지역·지오해시·탐색 반경 등 필수값을 서버에서 어떻게 얻을지, 만료 기한이 미확정일 때 어떻게 저장할지 D17·D18에서 정한다. DB 컬럼이 존재한다는 사실만으로 API 입력이나 탐색 정책을 확정하지 않는다.

## 연결·취소·종료

- 취소는 매칭 대기 중 보호자에게 허용한다. 같은 취소 재시도는 기존 취소 결과를 반환한다. 매칭 후 허용 시점은 `D04`·`D17`을 확정한 뒤 적용하며 허용되지 않는 현재 상태에는 409를 반환한다.
- 연결 요청은 매칭된 본인 상담에 한정한다. 같은 키의 재시도로 새 세션을 여러 개 만들지 않는다. 외부 생성 성공 후 내부 저장 실패가 생기면 기존 세션을 재사용하거나 정리·재처리할 수 있게 식별자를 기록한다.
- 종료 요청 접수 202는 연결 종료의 성공 확정을 뜻하지 않는다. 실제 종료 이벤트·업무 완료 상태는 상세 조회·스트림으로 확인한다. 종료 이벤트가 중복되어도 종료 시각·완료 상태를 중복 반영하거나 되돌리지 않는다.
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

수락·종료 이벤트의 내부 연동 API는 제공 주체와 인증 계약을 정한 뒤 명세화한다. 현재 문서는 보호자 API 초안이며 실제 상담 제공 업체·서버·DB 연동 검증은 수행하지 않았다.
