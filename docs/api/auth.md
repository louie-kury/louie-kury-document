# 계정·인증 API

**담당 서비스 (Eureka 등록명 · Gateway 라우트 ID)** `auth-service` (가입·로그인·세션·계정·복구·탈퇴). 프로필·닉네임 유일성은 `member-service`가 관리한다. [서비스 ID와 Gateway 매칭](README.md#서비스-id와-gateway-매칭)

이 문서는 [KJH-auth-service](https://github.com/louie-kury/KJH-auth-service)에 **구현된 API만** 정리한다. 근거는 [PRD ACC-01·ACC-03](../prd.md#61-보호자-계정--acc)이다. 필드 검증 규칙, 요청 한도, 재시도·장애 처리 같은 세부 계약은 각 절의 **상세** 링크가 가리키는 auth-service의 [API 계약 문서](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md)를 따른다. 두 문서가 다르면 auth-service 문서와 구현을 우선한다. 실행 환경의 요청·응답은 Swagger UI에서 확인한다.

## 경로와 공통 규칙

- 외부 호출은 Gateway 경로 `/auth-service/api/auth/...`를 사용한다. Gateway는 서비스명만 제거하므로 컨트롤러 수신 경로는 `/api/auth/...`다. 아래 표는 컨트롤러 수신 경로로 표기한다.
- `GET /.well-known/jwks.json`과 `POST /internal/auth/sessions/check`는 Gateway·BFF가 auth-service에 직접 호출하는 경로다. Gateway 라우트 `/auth-service/api/auth/**`에 포함되지 않는다.
- 요청 본문은 `Content-Type: application/json`인 JSON 객체다. 본문은 실제로 읽은 바이트 기준 최대 16 KiB다.
- 성공 본문은 `{"code": <HTTP 상태>, "data": ...}`다. 반환 데이터가 없으면 `data`는 `null`이다.
- 실패 본문은 `{"code", "errorCode", "message", "details"?}`다. 프런트엔드는 `errorCode`로 분기한다. 필드 오류(`VALIDATION_FAILED`)일 때만 `details`에 `field`·`message` 배열을 넣는다.
- 인증 관련 응답에는 `Cache-Control: no-store`를 적용한다. 429 응답에는 초 단위 `Retry-After`를 포함한다.

| HTTP | errorCode | 조건 |
| --- | --- | --- |
| 400 | `VALIDATION_FAILED` | 필드 누락·타입·형식 오류, 잘못된 JSON, JSON 객체가 아닌 본문 |
| 413 | `REQUEST_BODY_TOO_LARGE` | 요청 본문이 16 KiB 초과 |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | `Content-Type`이 없거나 `application/json`이 아님 |
| 503 | `SERVICE_UNAVAILABLE` | DB·Redis·Member·메일 등 의존 시스템 장애 또는 결과 확인 불가 |
| 500 | `INTERNAL_SERVER_ERROR` | 예상하지 못한 서버 오류 |

아래 표의 **주요 오류**에는 위 공통 오류를 반복하지 않는다.

## 인증 수단

| 수단 | 대상 |
| --- | --- |
| 없음 (공개) | 가입, 중복 확인, 로그인, 로그아웃, 아이디 찾기, 비밀번호 재설정, JWKS |
| `Authorization: Bearer <Access JWT>` | 본인 계정 조회·수정, 회원탈퇴 |
| NextAuth 서버 호출 (브라우저 직접 호출 금지) | 소셜 로그인 |
| `X-Auth-Internal-Key` (BFF·Gateway 전용 내부 키) | BFF 세션 API, 세션 상태 확인 |

내부 키가 없거나, 두 개 이상이거나, 일치하지 않으면 `403 REQUEST_SOURCE_UNTRUSTED`를 반환한다. 키 교체 기간에는 현재 키와 이전 키를 함께 허용한다.

## 엔드포인트 요약

| 기능 | 메서드·컨트롤러 경로 | 성공 |
| --- | --- | --- |
| 가입 이메일 인증번호 발송 | `POST /api/auth/signup/email/code` | 202 |
| 가입 이메일 인증번호 검증 | `POST /api/auth/signup/email/verify` | 200 |
| 가입 증명 폐기 | `POST /api/auth/signup/email/proof/revoke` | 200 |
| 아이디 중복 확인 | `POST /api/auth/signup/login-id/check` | 200 |
| 닉네임 중복 확인 | `POST /api/auth/signup/nickname/check` | 200 |
| 보호자 회원가입 | `POST /api/auth/signup/caregiver` | 201 / 202 |
| 로그인 | `POST /api/auth/login` | 200 |
| 소셜 로그인 | `POST /api/auth/social/login` | 200 |
| 로그아웃 | `POST /api/auth/logout` | 200 |
| 공개 서명 키 조회 | `GET /.well-known/jwks.json` | 200 |
| 아이디 찾기 | `POST /api/auth/find-login-id` | 202 |
| 비밀번호 재설정 인증번호 요청 | `POST /api/auth/password-reset/code` | 202 |
| 비밀번호 재설정 인증번호 검증 | `POST /api/auth/password-reset/verify` | 200 |
| 비밀번호 재설정 완료 | `POST /api/auth/password-reset/confirm` | 200 |
| 본인 계정 조회 | `GET /api/auth/accounts/me` | 200 |
| 본인 계정 수정 | `PATCH /api/auth/accounts/me` | 200 |
| 회원탈퇴 | `POST /api/auth/withdrawal` | 200 |
| BFF 세션 생성 | `POST /api/auth/bff-sessions` | 201 |
| BFF 세션 조회 | `POST /api/auth/bff-sessions/read` | 200 |
| BFF 세션 삭제 | `POST /api/auth/bff-sessions/delete` | 204 |
| 세션 상태 확인 | `POST /internal/auth/sessions/check` | 200 |

## 가입

가입 흐름은 이메일 인증 → 가입 증명 발급 → 회원가입 순서다. 아이디·닉네임 중복 확인은 화면 안내용이며 서버가 호출 순서를 강제하지 않는다. 최종 중복 판정은 회원가입 요청에서 한다.

| 메서드·경로 | 요청 | 성공 `data` | 주요 오류 |
| --- | --- | --- | --- |
| `POST /api/auth/signup/email/code` | `email` | `null` | 409 `EMAIL_ALREADY_EXISTS`, 429 `EMAIL_RESEND_COOLDOWN`·`EMAIL_SEND_LIMIT_EXCEEDED`·`RATE_LIMITED` |
| `POST /api/auth/signup/email/verify` | `email`, `code` (숫자 6자리) | `emailVerificationProof` | 400 `VERIFICATION_CODE_MISMATCH`·`VERIFICATION_CODE_UNAVAILABLE`, 409 `EMAIL_ALREADY_EXISTS`, 429 `RATE_LIMITED` |
| `POST /api/auth/signup/email/proof/revoke` | `emailVerificationProof` | `null` | 400 `EMAIL_VERIFICATION_PROOF_INVALID` |
| `POST /api/auth/signup/login-id/check` | `loginId` | `available` (boolean) | — |
| `POST /api/auth/signup/nickname/check` | `nickname` | `available` (boolean) | — |
| `POST /api/auth/signup/caregiver` | 아래 표 | `uuid`, `loginId`, `nickname` | 400 `EMAIL_VERIFICATION_PROOF_INVALID`·`EMAIL_VERIFICATION_EMAIL_MISMATCH`, 409 `LOGIN_ID_ALREADY_EXISTS`·`NICKNAME_ALREADY_EXISTS`·`EMAIL_ALREADY_EXISTS` |

- 이메일은 앞뒤 공백을 제거하고 전체 소문자로 정규화한다. 전체 254자, 로컬 부분 64자 이하다.
- `emailVerificationProof`는 유효기간 10분의 일회용 가입 증명이다. 값을 해석하거나 변경하지 않고 그대로 전달한다.
- `loginId`는 ASCII 영문·숫자 4~20자다. 대소문자를 구분하지 않고 비교한다.
- `nickname`은 완성된 한글·영문·숫자 2~10자다. 영문은 대소문자를 구분하지 않고 비교한다.

보호자 회원가입 요청 필드:

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `loginId` | string | 아이디 중복 확인과 같은 규칙 |
| `name` | string | 이름 |
| `nickname` | string | 닉네임 중복 확인과 같은 규칙 |
| `password` | string | 비밀번호 |
| `phoneNumber` | string | 휴대전화 번호 |
| `gender` | string | `MALE`, `FEMALE`, `UNKNOWN` |
| `birthDate` | string | `YYYY-MM-DD` |
| `address` | string | 주소 |
| `termsAgreed` | boolean | 약관 동의 |
| `email` | string | 가입 증명을 발급받은 이메일 |
| `emailVerificationProof` | string | 가입 증명. 미완료 계정 재개 요청에서는 생략할 수 있다 |

- `201 Created`: 계정 저장과 Member 프로필 생성이 끝났다.
- `202 Accepted`: 계정은 저장했지만 Member 프로필이 준비 중이다. auth-service가 자동으로 재시도한다.

상세: [이메일 인증](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#보호자-가입-이메일-인증-auth-006), [아이디 중복 확인](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#아이디-중복-확인-auth-012), [닉네임 중복 확인](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#닉네임-중복-확인-auth-014), [보호자 회원가입](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#보호자-회원가입-auth-005)

## 로그인·로그아웃

| 메서드·경로 | 요청 | 성공 `data` | 주요 오류 |
| --- | --- | --- | --- |
| `POST /api/auth/login` | `loginId`, `password` | 로그인 결과 | 401 `INVALID_CREDENTIALS` |
| `POST /api/auth/social/login` | `provider`, `providerAccessToken`, `providerAccountId`?, `name`? | 로그인 결과 | 400 `SOCIAL_EMAIL_REQUIRED`, 401 `SOCIAL_AUTHENTICATION_FAILED`, 409 `SOCIAL_EMAIL_ALREADY_REGISTERED` |
| `POST /api/auth/logout` | `refreshToken` | `null` | — |
| `GET /.well-known/jwks.json` | — | 표준 JWKS `{"keys":[...]}` (공통 응답 형식 아님) | — |

로그인 결과(일반·소셜 공통):

| 필드 | 타입 | 설명 |
| --- | --- | --- |
| `accessToken` | string | Access JWT. `sub`는 계정 UUID, `sid`는 Auth 세션 ID |
| `refreshToken` | string | 32바이트 난수를 패딩 없는 Base64URL로 인코딩한 43자 문자열 |
| `sessionId` | string (UUID) | Auth 세션 ID. JWT의 `sid`와 같다 |
| `accessTokenExpiresAt` | datetime | Access JWT 만료 시각 |
| `sessionExpiresAt` | datetime | 세션 절대 만료 시각 |
| `replacedPreviousSession` | boolean | 이전 세션을 대체했는지 여부 |

- 소셜 로그인은 NextAuth 서버 콜백에서 호출한다. `provider`는 `kakao`, `google`이다. auth-service가 제공자 access token을 검증한다. 연결된 계정과 같은 이메일의 계정이 모두 없으면 가입까지 처리한다.
- 연결되지 않은 같은 이메일 계정이 있으면 `409 SOCIAL_EMAIL_ALREADY_REGISTERED`다. 자동으로 연결하지 않는다.
- 신규 가입에서 제공자가 인증된 이메일을 주지 않으면 `400 SOCIAL_EMAIL_REQUIRED`다. 이미 연결된 계정은 이메일 없이 로그인한다.
- 로그아웃은 공개 경로다. 없는 토큰이나 이미 종료된 토큰도 `200`으로 응답한다.
- JWKS의 `keys`에는 공개 RSA 키(`kty`, `kid`, `n`, `e`)만 포함한다. Gateway는 JWT 헤더의 `kid`로 서명 검증 키를 선택한다.
- Refresh Token으로 Access Token을 갱신하는 API는 아직 없다.

상세: [로그인](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#로그인-auth-001), [소셜 로그인](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#소셜-로그인-78-auth-008), [로그아웃](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#로그아웃--post-apiauthlogout), [공개 서명 키 조회](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#공개-서명-키-조회)

## 아이디 찾기·비밀번호 재설정

| 메서드·경로 | 요청 | 성공 `data` | 주요 오류 |
| --- | --- | --- | --- |
| `POST /api/auth/find-login-id` | `email` | `message` | 429 `RATE_LIMITED` |
| `POST /api/auth/password-reset/code` | `loginId`, `email` | `message` | 429 `RATE_LIMITED` |
| `POST /api/auth/password-reset/verify` | `loginId`, `email`, `code` (숫자 6자리) | `resetToken` | 400 `INVALID_RESET_CODE`, 429 `RATE_LIMITED` |
| `POST /api/auth/password-reset/confirm` | `resetToken`, `password`, `passwordConfirm` | `message` | 400 `INVALID_PASSWORD`·`INVALID_RESET_TOKEN`, 429 `RATE_LIMITED` |

- 아이디 찾기와 인증번호 요청은 가입 여부와 관계없이 같은 `202` 응답을 반환한다. 아이디와 인증번호는 응답하지 않고 가입 이메일로만 보낸다.
- 아이디 찾기는 비밀번호와 아이디가 있는 `ACTIVE` 계정에만 메일을 보낸다. 소셜 전용 계정은 대상이 아니다.
- 인증번호는 5분간 유효하다. 불일치·만료·이미 사용한 번호는 모두 `400 INVALID_RESET_CODE`다.
- `resetToken`은 5분간 유효한 일회용 토큰이다. 재설정 완료 API에만 사용한다.
- `INVALID_PASSWORD`이면 토큰을 보존하므로 같은 토큰으로 다시 요청할 수 있다. 토큰 부재·만료·재사용은 `INVALID_RESET_TOKEN`이다.

상세: [아이디 찾기](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#아이디-찾기-auth-009-60), [인증번호 요청](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#비밀번호-재설정-인증번호-요청-62-auth-007auth-010), [인증번호 검증](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#비밀번호-재설정-인증번호-검증-62), [재설정 완료](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#비밀번호-재설정-완료-62)

## 내 회원정보와 탈퇴

`Authorization: Bearer <Access JWT>`가 정확히 하나 있어야 한다. 없거나 유효하지 않으면 `401 AUTHENTICATION_REQUIRED`다.

| 메서드·경로 | 요청 | 성공 `data` | 주요 오류 |
| --- | --- | --- | --- |
| `GET /api/auth/accounts/me` | — | 계정 정보 | 401 `AUTHENTICATION_REQUIRED` |
| `PATCH /api/auth/accounts/me` | `name`?, `phoneNumber`?, `address`? | 계정 정보 | 401 `AUTHENTICATION_REQUIRED` |
| `POST /api/auth/withdrawal` | `password`? | `null` | 401 `AUTHENTICATION_REQUIRED`·`INVALID_PASSWORD`·`REAUTHENTICATION_REQUIRED` |

계정 정보 필드: `accountId` (UUID), `loginId`, `name`, `phoneNumber`, `email`, `address`, `gender`, `birthDate`. 소셜 가입 계정은 `loginId`·`phoneNumber`·`gender`·`birthDate`·`address`가 비어 있을 수 있다.

- 필드를 하나 이상 보낸다. 보내지 않은 필드는 유지한다. 명시적 `null`, 빈 문자열, 허용하지 않는 필드는 요청 전체를 `400 VALIDATION_FAILED`로 거부한다. `name`은 앞뒤 공백 제거 후 2~50자이며 내부 공백을 허용하지 않는다.
- 탈퇴 요청에는 현재 비밀번호를 보낸다. 비밀번호가 없는 소셜 계정은 빈 객체 `{}`를 보낸다.
- 소셜 계정은 Access JWT 발급 후 10분 이내일 때만 탈퇴할 수 있다. 그 밖에는 `401 REAUTHENTICATION_REQUIRED`이며 소셜 계정으로 다시 로그인해야 한다.
- 탈퇴는 취소·복구할 수 없다. 기존 세션을 모두 종료하고 계정을 익명화한 뒤 상태를 `WITHDRAWN`으로 바꾼다.
- `200`은 auth-service 처리 완료만 뜻한다. Member 프로필 정리는 Member가 `204`를 응답할 때까지 auth-service가 재시도한다.

상세: [본인 계정 조회](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#본인-계정-조회-82), [본인 계정 수정](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#본인-계정-수정-85), [회원탈퇴](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#회원탈퇴-64-auth-011)

## 내부 API

BFF·Gateway 전용이다. 모든 요청에 `X-Auth-Internal-Key`가 필요하다.

### BFF 세션 보관

BFF가 로그인 토큰을 브라우저에 노출하지 않고 auth-service의 서버 세션에 보관한다.

| 메서드·경로 | 요청 | 성공 | 주요 오류 |
| --- | --- | --- | --- |
| `POST /api/auth/bff-sessions` | `accessToken`, `refreshToken`, `user` {`id`, `email`, `name`, `profileImageUrl`} | `201`, `data`: `sessionId`, `expiresAt` (Unix 초) | 401 `ACCESS_TOKEN_INVALID` |
| `POST /api/auth/bff-sessions/read` | `sessionId` | `200`, `data`: `accessToken`, `refreshToken`, `expiresAt`, `user` | 404 `BFF_SESSION_NOT_FOUND` |
| `POST /api/auth/bff-sessions/delete` | `sessionId` | `204` (본문 없음) | — |

- `user.id`는 계정 UUID다. `user.name`과 `user.profileImageUrl`은 빈 문자열을 허용한다.
- `accessToken`이 유효하지 않으면 `401 ACCESS_TOKEN_INVALID`다. 세션이 없거나 만료되면 `404 BFF_SESSION_NOT_FOUND`다.

상세: [BFF 서버 세션 보관 API](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#bff-서버-세션-보관-api-92)

### 세션 상태 확인

`POST /internal/auth/sessions/check`

Gateway가 Access JWT 서명을 검증한 뒤, 세션이 아직 유효한지 확인한다.

| 필드 | 설명 |
| --- | --- |
| `accountId` | 계정 UUID. 검증한 JWT의 `sub` |
| `sessionId` | Auth 세션 ID. 검증한 JWT의 `sid` |

활성·비활성 모두 조회 성공이므로 `200`이다. `data`는 `active` (boolean)와 `reason`이다.

| `reason` | 의미 |
| --- | --- |
| `null` | 활성 세션 |
| `SESSION_REPLACED` | 새 로그인으로 대체됨 |
| `SESSION_LOGGED_OUT` | 로그아웃됨 |
| `SESSION_EXPIRED` | 세션 절대 만료 |
| `SESSION_INVALID` | 세션 없음, 계정 불일치 또는 기록 정리로 상세 사유를 확인할 수 없음 |

Gateway는 `active=false`이면 원래 요청에 `401`을 반환하고 `reason`을 `errorCode`로 사용한다. 400·403·503과 연결 실패·시간 초과는 사용자 인증 실패로 노출하지 않고 `503 SERVICE_UNAVAILABLE`로 처리한다.

상세: [세션 상태 확인 API](https://github.com/louie-kury/KJH-auth-service/blob/dev/docs/api.md#세션-상태-확인-api)
