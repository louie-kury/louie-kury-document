# 루이쿠리 백엔드 코드 컨벤션

새 Java 백엔드 코드의 구현 기준은 로컬 `참고/KJH-auth-service/KJH-auth-service`의 실제 코드다. 기능을 작성하거나 리뷰할 때 같은 역할의 클래스를 먼저 확인한다. 패키지·타입 이름·생성자 주입·매핑 방식은 KJH 패턴을 따르고, 공개 경로·요청 필드·상태 코드·응답 본문은 대상 서비스의 API 계약을 따른다. [AuthController](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/AuthController.java) · [AuthVoMapper](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/mapper/AuthVoMapper.java) · [SignUpService](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/service/command/SignUpService.java)

코드 작성과 리뷰는 이 문서를 따른다. 브랜치·커밋·PR 형식은 [Git 컨벤션](GIT_CONVENTIONS.md), 작업 진행은 [워크플로](../ai/WORKFLOW.md), API 계약은 [API 명세](../api/README.md), 서비스별 데이터 구조는 [ERD 디렉터리](../erd/)를 참고한다.

## 적용 범위

- 백엔드 소스와 테스트 코드에 적용한다. 자동 생성 코드와 외부 코드는 원본 또는 생성 설정에서 관리한다.
- 새 코드와 이번 작업에서 수정하는 부분에 적용한다. 컨트롤러만 요청된 작업은 해당 계층으로 한정한다. 기존 계층 구조의 전환은 해당 기능의 호출 경로와 데이터 저장 동작을 함께 검증할 수 있는 범위로 진행한다.
- 아래 규칙을 기본 기준으로 지킨다. 외부 계약·프레임워크 제약·기존 호환성 때문에 예외가 필요하면 규칙, 사유와 적용 범위를 PR에 기록한다.

## SOLID 원칙

백엔드 코드를 설계하고 작성할 때 다음 SOLID 원칙을 지킨다. 기존 계층별 책임과 의존 방향을 함께 따른다.

- **단일 책임 원칙(SRP)**: 클래스와 모듈은 하나의 명확한 책임을 갖고, 서로 다른 변경 이유가 섞이지 않도록 분리한다.
- **개방-폐쇄 원칙(OCP)**: 변경이 예상되는 동작은 필요한 계약을 통해 확장하고, 기존 호출자의 코드를 반복해서 수정하지 않도록 설계한다.
- **리스코프 치환 원칙(LSP)**: 포트나 상위 타입의 구현체는 호출자가 기대하는 입력·반환·실패 계약을 지켜 서로 대체할 수 있어야 한다.
- **인터페이스 분리 원칙(ISP)**: 호출자에게 필요한 기능만 포트에 정의하고, 사용하지 않는 메서드에 의존하게 하지 않는다.
- **의존 역전 원칙(DIP)**: 애플리케이션은 외부 기술의 구현체가 아닌 내부에서 소유한 포트에 의존하고, 어댑터가 그 포트를 구현한다.

원칙을 적용하기 위해 사용하지 않는 인터페이스나 확장 지점을 미리 만들지 않는다.

## 패키지 구조

서비스 디렉터리에는 소문자와 하이픈을 사용하고 Java 루트 패키지는 `com.louiekury.<서비스명>`으로 작성한다. 실행 클래스는 루트에 둔다. 아래는 인증 서비스의 실제 패키지다. 업무 모듈을 이미 분리한 서비스는 해당 모듈 안에 같은 역할을 배치하고 필요한 디렉터리만 만든다.

```text
com.louiekury.auth
├── AuthApplication.java
├── adapter
│   ├── in.web
│   │   ├── AuthController.java
│   │   ├── vo
│   │   ├── mapper
│   │   ├── response
│   │   └── exception
│   └── out
│       ├── mysql
│       │   ├── AuthRepositoryAdapter.java
│       │   ├── entity
│       │   ├── repository
│       │   └── mapper
│       ├── kafka
│       ├── redis
│       └── security
├── application
│   ├── port
│   │   ├── in
│   │   │   ├── command
│   │   │   ├── query
│   │   │   └── dto
│   │   └── out
│   └── service
│       ├── command
│       └── query
├── domain
│   ├── model
│   ├── event
│   └── exception
└── config
```

패키지 철자는 `adapter`, 구현 클래스의 접미사는 `Adapter`다. 예를 들어 MySQL 출력 어댑터는 `adapter.out.mysql.AuthRepositoryAdapter`다. [AuthRepositoryAdapter](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/out/mysql/AuthRepositoryAdapter.java)

#### 반려동물 등록 적용 예시

반려동물 서비스의 `com.louiekury.pet.pet` 모듈을 기준으로 새 기능의 파일 위치와 호출 경로를 확인한다.

| 순서 | 모듈 기준 패키지 | 파일과 역할 |
| --- | --- | --- |
| 1. HTTP 진입 | `adapter.in.web`, `adapter.in.web.dto.request` | `PetController`가 `CreatePetRequestDto`와 인증된 호출자 정보 등을 받아 `PetWebAdapter`에 위임한다. |
| 2. 입력 변환과 유스케이스 호출 | `adapter.in.web`, `application.createpet` | `PetWebAdapter`가 `CreatePetCommand`를 만들고 `CreatePetUseCase`를 호출한다. |
| 3. 업무 처리 | `application.createpet`, `application.port.out` | `CreatePetService`가 입력 포트를 구현한다. 서비스가 업무 검증을 수행하고 저장을 `CreatePetPort`에 요청한다. |
| 4. 저장 | `adapter.out.persistence` | `PetPersistenceAdapter`가 출력 포트를 구현하고 영속성 모델로 변환해 MongoDB에 저장한다. |
| 5. HTTP 응답 | `application.createpet`, `adapter.in.web.dto.response` | 서비스가 `PetResult`를 반환하면 웹 어댑터가 `PetDetailResponseDto`와 HTTP 응답을 만든다. |

## 의존 방향과 계층별 책임

| 위치 | 책임과 의존 대상 |
| --- | --- |
| `adapter.in.web` | 컨트롤러가 인증 주체·경로·검증된 요청 VO를 받고, VO 매퍼와 입력 포트를 호출해 HTTP 응답을 만든다. |
| `application.port.in.command` / `query` | 변경·조회 유스케이스의 계약을 선언한다. 인자와 결과는 필요한 값 또는 `application.port.in.dto`의 DTO다. |
| `application.service.command` / `query` | 입력 포트를 구현한다. 업무 순서·권한·트랜잭션을 관리하고 도메인과 필요한 출력 포트를 사용한다. |
| `domain.model` | 업무 상태와 그 상태에 속하는 규칙을 표현한다. 도메인 타입은 JDK와 내부 타입을 사용한다. |
| `application.port.out` | 서비스가 저장·조회·이벤트 발행·외부 연동에 요구하는 작업을 정의한다. |
| `adapter.out.<기술>` | 출력 포트를 구현한다. JPA·Redis·Kafka 등 기술 타입 및 변환은 이 경계에 둔다. |

컨트롤러, 서비스, 출력 어댑터는 협력 객체를 `private final` 필드로 선언하고 **명시적 생성자**로 주입한다. 컨트롤러는 서비스 구현체 대신 `UseCase` 인터페이스를 주입받는다. 서비스는 출력 포트에 의존하고 출력 어댑터가 그 포트를 구현한다. 배선에는 컴포넌트 스캔 또는 서비스 설정을 사용한다.

포트 시그니처에는 HTTP·JPA·외부 SDK 타입을 노출하지 않는다. 페이지 조건과 결과는 애플리케이션 모델로 표현한다. 도메인은 웹·애플리케이션·영속성 계층을 참조하지 않는다. 서비스에서는 `@Service`와 `@Transactional`을 사용할 수 있다. 모듈 간 호출은 공개 입력 포트, 다른 마이크로서비스와의 연동은 출력 포트를 통해 수행하고 순환 의존과 다른 서비스 DB에 대한 직접 접근을 피한다.

## 네이밍

| 역할 | KJH 구현 예 |
| --- | --- |
| 웹 요청·응답 VO | `AuthSignUpRequestVo`, `AuthSignUpResponseVo` |
| 웹 매퍼 | `AuthVoMapper.toSignUpRequestDto`, `toSignUpResponseVo` |
| 입력 포트와 구현 | `SignUpUseCase.signUp` / `SignUpService`, `GetMeUseCase.getMe` / `GetMeService` |
| 애플리케이션 요청·결과 DTO | `AuthSignUpRequestDto`, `AuthSignUpResultDto` |
| 도메인 모델 | `AuthDomain` |
| 출력 포트와 어댑터 | `AuthRepositoryPort`, `AuthQueryPort` / `AuthRepositoryAdapter` |
| MySQL 엔티티·레포지토리·매퍼 | `AccountEntity`, `AccountRepository`, `AuthEntityMapper` |

타입은 PascalCase, 메서드·변수는 lowerCamelCase, 상수·오류 코드는 UPPER_SNAKE_CASE를 사용한다. 유스케이스 이름은 `login`, `signUp`, `getMe`처럼 실제 업무 행위를 표현한다. 같은 개념은 같은 단어로 부르고 숫자의 단위가 불분명하면 이름에 단위를 적는다. Java 모델은 일반 클래스로 작성한다.

## DTO와 경계 변환

1. 컨트롤러는 `@Valid @RequestBody` 요청 VO를 받고, `VoMapper`가 이를 입력 포트용 요청 DTO로 변환한다. 단순 조회는 인증 주체에서 얻은 식별자나 경로값을 입력 포트에 바로 전달할 수 있다.
2. 유스케이스는 필요한 출력 포트를 호출하고 결과 DTO를 반환한다. 웹 VO, HTTP 상태, 응답 래퍼는 웹 계층이 소유한다.
3. 매퍼가 결과 DTO를 응답 VO로 바꾸고 컨트롤러가 상태·헤더·응답 본문을 API 계약에 맞춘다. [AuthController](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/AuthController.java) · [AuthVoMapper](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/mapper/AuthVoMapper.java)

Bean Validation은 요청 VO의 필드에 둔다. 필수 여부와 값의 범위는 API 명세를 따르고, 누락을 구분할 숫자·불리언에는 Wrapper 타입을 사용한다. PATCH에서 생략과 명시적 `null`을 구분해야 하면 웹 경계에서 존재 여부를 읽어 변경 의도를 전달한다. 호출자 식별자는 인증된 주체에서 얻는다. 메시지·배치에서도 지켜야 할 업무 규칙은 도메인과 유스케이스에서 검증한다.

## Lombok과 객체 생성

| 대상 | 생성 방식 |
| --- | --- |
| 컨트롤러·서비스·출력 어댑터 | `private final` 협력 객체와 명시적 생성자 |
| 요청 VO | Jackson이 역직렬화할 수 있는 일반 클래스. KJH 로그인 요청은 `@Getter`, `@NoArgsConstructor`와 필드별 검증을 사용한다. |
| 요청 DTO | VO 매퍼가 입력값을 조합한다. KJH 로그인 요청 DTO는 빌더를 제공한다. |
| 결과 DTO·응답 VO | 생성자로 필요한 값을 받아 초기화한다. 매퍼가 응답 VO를 생성한다. |
| 도메인 모델·JPA 엔티티 | 업무 생성과 복원에 필요한 생성 경로를 명시한다. JPA 기본 생성자는 protected로 둔다. |

필드 주입과 클래스 전체에 적용하는 `@Data`·`@Setter`를 피한다. 필드를 기본 `private`으로 두고 필요한 동작만 공개한다. [AuthLoginRequestVo](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/vo/AuthLoginRequestVo.java) · [AuthLoginRequestDto](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/port/in/dto/AuthLoginRequestDto.java)

## 도메인 규칙

- 도메인 모델은 Spring, JPA, Jackson 및 외부 SDK에 의존하지 않는 Java 객체로 작성한다.
- 한 도메인 상태만으로 판단할 수 있는 불변 조건과 상태 전이는 도메인 메서드에서 검증한다. 여러 객체의 조회, 중복 확인, 권한 확인과 외부 요청 순서는 유스케이스 서비스가 조정한다. [AuthDomain](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/domain/model/AuthDomain.java) · [SignUpService](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/service/command/SignUpService.java)
- 신규 업무 입력과 상태 변경은 같은 업무 규칙을 통과시킨다. 영속성 복원은 별도 경로로 다루고 손상된 데이터를 정상 결과로 취급하지 않는다.

- 현재 시각이 업무 판단에 필요하면 서비스에서 `Clock` 등으로 얻어 테스트에서 시간을 제어할 수 있게 한다.
- 날짜와 시각은 의미에 맞는 타입으로 표현한다. API 오프셋·시간대와 DB 시각 변환 기준은 계약과 스키마에 맞춰 어댑터에서 명시한다.
- 금액·코인 계산은 요구사항의 단위와 반올림 기준을 따른다. 정확한 소수 계산에는 `BigDecimal`, 정수 단위에는 범위를 검토한 정수 타입을 사용한다.

## 영속성과 JPA 엔티티

- MySQL 어댑터에서 JPA 엔티티는 `adapter.out.mysql.entity`, Spring Data 인터페이스와 커스텀 쿼리는 `repository`, 도메인과 엔티티 사이의 매퍼는 `mapper`에 둔다. Spring Data 인터페이스는 `JpaRepository<엔티티, ID>`를 상속하고 `@Repository`를 중복 선언하지 않는다.
- JPA 엔티티는 DB 매핑을 담당하고, 도메인과 유스케이스가 업무 규칙을 담당한다. 테이블·컬럼·식별자 생성 전략·필수값·제약은 ERD와 실제 마이그레이션에 맞춘다.
- 저장 시 도메인 모델을 JPA 엔티티에 반영하고, 생성된 ID 등 이후 흐름에 필요한 저장 결과를 포트 반환값에 담는다.
- 도메인 객체의 변경을 영속화할 때는 저장 포트를 명시적으로 호출한다. 도메인 객체는 JPA 변경 감지 대상이 아니다.
- 기존 데이터를 수정할 때는 식별자, 기존 감사 시각, 삭제 상태와 연관관계를 보존한다. 전달되지 않은 필드를 새 엔티티의 기본값으로 덮어쓰지 않는다.
- 낙관적 잠금을 사용하면 읽은 버전을 저장 시점까지 전달·검증한다. 최신 엔티티를 다시 읽어 이전 버전을 잃는 매핑으로 충돌 검사를 우회하지 않는다.
- 어댑터는 포트가 요구하는 데이터를 트랜잭션 안에서 읽어 변환한다. 지연 로딩 프록시나 영속 컬렉션을 내부 계층에 반환하지 않는다.

| 참조 대상 | 매핑 기준 |
| --- | --- |
| 같은 서비스에서 객체 탐색이 필요한 데이터 | JPA 엔티티 사이에 연관관계를 매핑하고 지연 로딩을 명시한다. |
| 같은 서비스에서 식별자만 필요한 데이터 | ID 필드를 사용하고 참조 무결성은 필요한 DB 제약으로 보장한다. |
| 다른 서비스가 소유한 데이터 | 외부 ID를 저장하고 API·이벤트 출력 포트를 통해 필요한 값을 받는다. |

도메인 모델의 관계는 업무에 필요한 객체·값·식별자로 표현한다. JPA 연관관계 어노테이션은 영속성 어댑터 안에 둔다.

### 연관관계와 ID 참조 예시

같은 서비스의 상품 이미지 JPA 엔티티에서 상품을 탐색해야 하는 경우 다음 필드를 둔다. 아래 코드는 엔티티 필드의 발췌다.

```java
@ManyToOne(fetch = FetchType.LAZY, optional = false)
@JoinColumn(name = "product_id", nullable = false)
private ProductEntity product;
```

다른 서비스의 상품을 참조하는 주문 항목 JPA 엔티티에는 외부 식별자를 저장한다.

```java
@Column(name = "product_id", nullable = false)
private Long productId;
```

### BaseEntity와 소프트 삭제

[BaseEntity](#베이스-엔티티--baseentityjava)와 [감사 설정](#감사-설정--jpaauditingconfigjava) 예제를 함께 적용한다.

- 공통 JPA 상위 클래스 `BaseEntity`는 `adapter.out.mysql.entity`에 둔다. 도메인 모델은 이를 상속하지 않는다.
- `createdAt`, `updatedAt`, `deletedAt`을 공유하는 테이블만 해당 상위 클래스를 적용한다. 컬럼 구성이 다른 엔티티는 스키마에 맞는 필드를 직접 선언하거나 필요한 감사 필드만 공유한다.
- JPA Auditing을 사용하는 서비스는 설정에서 `@EnableJpaAuditing`을 활성화하고 생성·수정 시각 저장을 검증한다.
- 소프트 삭제 시각을 변경하는 저장 동작과 삭제된 데이터를 제외하는 조회 조건을 함께 구현한다. 단건·목록·존재 확인·집계와 관련 첨부 조회에 동일한 접근 정책을 적용한다.
- 소프트 삭제·보관·파기 정책의 기준은 PRD와 API 명세다. 보관 기간 등 미정 정책은 기능 구현 전에 확인한다.

## Querydsl 사용 기준

- 기본 CRUD와 단순 조회는 Spring Data JPA의 기본 메서드와 쿼리 메서드를 사용한다.
- 선택 조건 조합, 다중 조인·집계 등 복잡한 조회는 Querydsl로 작성한다. 구현 위치는 영속성 어댑터의 커스텀 조회 구현이다.
- 목록 조회에서 필요한 데이터를 묶어 읽는다. 연관관계 탐색과 ID별 개별 조회 모두 실제 SQL·외부 호출 횟수를 확인한다.
- 읽기 전용 목록은 출력 포트가 정의한 조회 결과 모델로 직접 매핑할 수 있다.
- 성능 개선을 위해 조회 방식을 바꾸면 실제 SQL, 쿼리 횟수와 필요한 실행 계획을 비교한다.

## 트랜잭션과 외부 연동

- DB 쓰기 유스케이스의 공개 서비스 메서드에 `@Transactional`, DB 조회 전용 유스케이스에 `@Transactional(readOnly = true)`을 적용한다.
- 하나의 유스케이스에서 원자적으로 처리해야 하는 DB 변경은 같은 트랜잭션에 포함한다. 예외를 삼켜 부분 변경이 커밋되지 않도록 하고, 롤백이 필요한 예외의 동작을 검증한다.
- 같은 객체 내부 호출로 트랜잭션 프록시를 우회하지 않도록 진입 경로를 확인한다. 동시성 제어는 업무 조건에 따라 DB 제약·조건부 갱신·잠금 등을 선택하고 경쟁 상황을 검증한다.
- 비밀번호 해싱·검증, 토큰 발급·검증처럼 유스케이스가 요구하는 기술 기능도 출력 포트로 정의한다. 포트는 필요한 연산과 실패 계약만 노출하며, BCrypt/JWT 구현과 기술 예외는 출력 어댑터에서 처리한다. 입력 필터가 전송 계층 인증만 수행할 때는 내부가 소유한 검증 포트에 의존할 수 있다. 사용자 상태·권한 등 업무 판단이 필요하면 해당 입력 포트를 호출한다.
- 외부 API, 메시지, 파일 저장은 각각 출력 포트와 어댑터로 연결한다. 타임아웃과 재시도는 연동 계약에 맞추고 중복 실행 가능한 작업인지 먼저 확인한다. 외부 호출 실패를 무시하고 유스케이스를 성공 처리하지 않는다.
- 로컬 DB 트랜잭션은 외부 시스템의 변경을 함께 롤백하지 않는다. DB 변경과 이벤트 발행의 일관성이 필요하면 아웃박스 등 전달 보장 방법을 정하고, 외부 변경 후 실패할 수 있는 작업은 보상·재시도 경로를 설계한다.
- 멱등성 키의 범위, 동일 키의 다른 입력 처리, 재시도 시 결과와 보관 기간은 API 계약을 따른다. 소비자는 중복 메시지와 순서 변경에 대한 처리 기준을 갖는다.

## API와 공통 응답

- HTTP 경로·메서드·상태·필드·페이지네이션은 [API 공통 계약](../api/README.md#공통-계약-초안)과 해당 도메인 명세를 따른다. 외부 요청은 `/{서비스명}/api/...`를 사용한다. 웹 어댑터는 Gateway가 서비스명 접두사를 제거한 내부 경로와 계약의 응답 형식을 구현한다.
- 컨트롤러에 `@RestController`, 공통 경로에 `@RequestMapping`, 엔드포인트에 HTTP 메서드별 매핑을 사용한다. JSON 본문 검증은 `@Valid @RequestBody`로 수행한다. 본문은 등록할 값이고 헤더는 인증 토큰 등 요청 메타데이터다. 인증 사용자 식별자는 인증된 보안 컨텍스트나 신뢰할 수 있는 게이트웨이 계약을 통해 전달하며, 클라이언트가 임의로 설정할 수 있는 사용자 ID 헤더를 인증 근거로 신뢰하지 않는다.
- `ApiResponse<T>`는 `adapter.in.web.response`에 둔다. KJH 인증 서비스는 `ApiResponse.of(code, message, data)`를 사용한다. 상태가 고정된 메서드는 `@ResponseStatus`, 헤더나 동적 상태가 필요한 메서드는 `ResponseEntity`를 사용한다.
- API 공통 계약 초안을 따르는 서비스의 성공은 `{"data":{"balanceCoins":7000}}`, 오류는 `{"code":"VALIDATION_ERROR","message":"요청 값이 올바르지 않습니다."}` 형식을 따른다. 공통 래퍼의 사용하지 않는 필드는 직렬화에서 제외한다.
- `204`, 본문 없는 `202`, 파일 응답과 `302` 리다이렉트는 API 명세의 본문 규칙을 따른다.

## 예외와 오류 처리

[업무 예외](#비즈니스-예외--businessexceptionjava), [오류 코드](#오류-코드--errorcodejava), [HTTP 매핑](#http-오류-매핑--errorcodehttpmapperjava), [전역 핸들러](#전역-예외-핸들러--globalexceptionhandlerjava)의 전체 코드는 공통 클래스 예제에 있다.

- 업무 규칙 위반은 기술 독립적인 `BusinessException`과 `ErrorCode`로 표현한다. 공통 타입은 `domain.exception`에 두고 코드와 공개 가능한 기본 메시지를 관리한다.
- `BusinessException`은 `RuntimeException`을 상속하고 오류 코드를 보관한다. 기본 메시지, 공개 가능한 사용자 메시지 또는 원인 예외를 지정할 수 있다.
- `ErrorCode`는 업무 실패의 식별자와 메시지만 가진다. HTTP 요청 형식·메서드 등 전송 계층 전용 실패는 웹 계층의 `WebErrorCode`에 둔다. `HttpStatus`와 업무 오류의 HTTP 매핑은 `adapter.in.web.exception.ErrorCodeHttpMapper` 등 웹 계층에서 관리한다.
- `GlobalExceptionHandler`는 `@RestControllerAdvice`로 업무 예외, 입력 오류, 예상하지 못한 오류를 공통 응답에 매핑한다. 업무 코드별 HTTP 상태는 해당 API 명세에 맞춰 명시적으로 매핑하고 누락을 테스트한다.
- Spring MVC 요청 오류는 상태와 필요한 헤더를 보존한다. 예상하지 못한 오류는 서버에 원인을 기록하고 클라이언트에는 기본 500 메시지를 반환한다.
- Spring Security 필터의 인증·인가 오류는 `AuthenticationEntryPoint`, `AccessDeniedHandler`에서 같은 오류 형식으로 반환한다.
- 출력 어댑터는 처리 가능한 외부 기술 오류를 포트 계약의 실패로 변환한다. 고유성에 사전 조회를 사용하더라도 동시 요청에 대한 최종 보장은 DB의 고유 제약으로 한다. 위반된 제약을 확인해 해당 업무 예외로 변환하고, 다른 무결성 위반은 원인을 보존한다. 변환이 필요한 쓰기는 제약 오류가 어디에서 발생하는지 확인한다. 저장 시점에 어댑터에서 처리해야 하는 경우에만 필요한 flush를 적용한다. 예상하지 못한 장애를 정상적인 조회 부재나 성공으로 바꾸지 않는다.
- 원인 예외의 메시지, SQL, 외부 응답 본문과 비밀값을 클라이언트 오류 메시지에 그대로 노출하지 않는다.

## 테스트 작성 규칙

| 대상 | 확인할 내용 |
| --- | --- |
| 도메인 단위 테스트 | 업무 불변 조건과 상태 변경을 검증한다. |
| 유스케이스 단위 테스트 | 입력 포트를 호출하고 출력 포트의 Fake·Mock으로 업무 검증·계산·상태 변경과 성공·실패 및 권한 조건을 검증한다. |
| 웹 어댑터 테스트 | 입력 검증, 인증 정보 변환, HTTP 상태·헤더·JSON 필드값과 예외 매핑을 확인한다. |
| 영속성 통합 테스트 | 실제 대상 DB에서 매핑, 조회 조건, 제약, 저장·롤백·동시성 동작을 확인한다. |
| 외부 연동 테스트 | 외부 계약, 타임아웃, 오류 변환·재시도·중복 처리를 해당 연동 환경에서 확인한다. |

- 테스트는 대상과 대응하는 패키지에 두고 일반 테스트는 `XxxTest`, 통합 테스트는 `XxxIntegrationTest`로 이름 짓는다.
- 메서드 이름은 검증 동작이 드러나는 영어로 작성하고, `@DisplayName`에는 조건과 기대 결과를 한글로 적는다.
- 실제 값을 가진 DTO·결과 모델로 검증하고 구현의 호출 순서를 그대로 복제하는 테스트를 피한다.
- 정상·빈 입력·경계·실패 사례를 필요한 만큼 구분한다. 버그 수정은 가능한 경우 수정 전 재현과 회귀 검증을 남긴다.
- 아키텍처 검증은 서비스의 업무 모듈을 포함해 [의존 방향과 계층별 책임](#의존-방향과-계층별-책임)을 확인한다. ArchUnit을 도입한 서비스는 패키지·타입 규칙과 모듈 순환 검사를 자동화하고 서비스 어노테이션의 허용 범위를 검사 설정에 반영한다. 그 외에는 코드 리뷰로 확인한다.
- Mock·단위 테스트 통과를 실제 DB·외부 API 검증 완료로 표현하지 않는다. 실행한 환경과 미검증 범위를 보고한다.

### 테스트 이름 예시

가격이 0인 상품 생성을 거부하는 테스트라면 `rejectsZeroPrice`와 `@DisplayName("가격이 0이면 상품 생성에 실패한다")`처럼 조건과 결과를 드러낸다.

## 코드 서식과 주석

- Java 서식의 기본은 [네이버 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/) v1.2다. 팀원이 IntelliJ에서는 [공식 IntelliJ 포매터](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)를 가져오고, Eclipse에서는 [공식 Eclipse 포매터](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-eclipse-formatter.xml)를 가져와 적용한다. [공식 Checkstyle 규칙](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-checkstyle-rules.xml)은 8.24 이상과 호환되며 일부 규칙은 자동 검사하지 못한다. 각 서비스에 도구가 실제로 설정된 경우 해당 명령을 실행하고, 미설정이면 별도 작업으로 도입한다. 포매터 적용만으로 전체 규칙 준수를 보장하지 않는다. 아래에 명시한 팀 규칙과 차이가 있으면 팀 규칙을 우선하고 도구 설정도 그에 맞춘다.
- 공식 포매터와 Checkstyle의 기본 탭 들여쓰기는 이 팀의 스페이스 4칸 규칙과 다르다. 공식 포매터를 가져온 뒤 IntelliJ의 Java Code Style > Tabs and Indents에서 `Use tab character`를 해제하고 들여쓰기 크기를 4로 설정한다. Eclipse에서는 Java > Code Style > Formatter의 프로필을 편집해 Indentation의 탭 정책을 spaces only, 크기를 4로 설정한다. 서비스에 Checkstyle을 도입할 때도 탭·들여쓰기 검사를 팀 설정으로 조정해 포매터와 같은 기준으로 검사한다. 상세 가져오기 절차는 [네이버 공식 도구 설정 안내](https://github.com/naver/hackday-conventions-java/blob/master/src/tool-configs.adoc)를 따른다.
- UTF-8(BOM 없음), LF, 스페이스 4칸을 사용한다. 줄 끝 공백을 제거하고 파일 끝은 개행 하나로 마친다.
- 한 줄은 들여쓰기를 포함해 120자 이내로 쓴다. URL·외부 계약값처럼 분리할 수 없는 값은 예외로 둔다.
- 연산자 양옆과 쉼표 뒤에는 공백 한 칸을 둔다. 제어문 키워드와 여는 소괄호 사이는 띄우고 메서드 이름과 소괄호는 붙인다.
- 여러 줄 인자는 여는 소괄호 다음 줄부터 한 줄에 하나씩 쓰고 4칸 추가 들여쓰기한다. 닫는 소괄호는 시작 줄과 같은 깊이에 둔다. 연쇄 호출은 이어지는 줄 앞에 마침표를 둔다.
- 조건문·반복문은 한 줄이어도 중괄호를 쓴다. 여는 중괄호는 같은 줄에 두고 `else`, `catch`, `finally`는 앞의 닫는 중괄호와 같은 줄에 둔다.
- 메서드 사이에는 빈 줄 하나를 둔다. 연속 빈 줄과 블록의 처음·마지막 빈 줄을 피한다.
- 패키지 선언, import, 타입 선언 순서로 두고 사이에 빈 줄을 둔다. 일반 import 다음 정적 import를 별도 그룹으로 두고 그룹 안은 전체 이름으로 정렬한다. 와일드카드·미사용 import는 금지한다.
- 클래스 선언 순서는 상수, 필드, 생성자, 메서드, 중첩 타입이다. private 보조 메서드는 호출하는 메서드 가까이에 둘 수 있다.
- 이름과 구조로 드러나는 동작을 주석으로 반복하지 않는다. 코드만으로 알기 어려운 제약·결정 이유가 있으면 짧게 설명하고, 설계 결정은 관련 ADR에 기록한다.
- 포매터·정적 분석·테스트 명령은 서비스 저장소의 실제 빌드 설정을 확인해 실행한다.

## 설정과 로깅

- 비밀번호·API 키·토큰은 코드나 공유 설정 파일에 저장하지 않는다. 환경 변수 등 서비스의 비밀값 주입 방식으로 전달한다.
- 외부 기술 설정은 `config` 또는 기능별 어댑터 설정에 둔다. 도메인이 환경 변수나 설정 파일을 직접 읽지 않도록 한다.
- 로그에는 실패 맥락과 추적 식별자를 남기고, 요청·응답 본문과 개인정보·인증 정보를 그대로 기록하지 않는다.
- 동일한 예외를 여러 계층에서 반복 기록하지 않도록 처리 책임이 있는 경계에서 기록한다.

## 실제 구현 예제

### 회원가입 · Command

회원가입 컨트롤러는 `AuthSignUpRequestVo`를 검증하고 `AuthVoMapper`와 `SignUpUseCase`를 호출한다. 다음은 실제 메서드의 호출을 단계별로 펼친 예다. 인증 서비스는 생성 성공을 201로 반환한다. [AuthController](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/AuthController.java)

```java
@PostMapping("/auth/sign-up")
@ResponseStatus(HttpStatus.CREATED)
public ApiResponse<AuthSignUpResponseVo> signUp(@Valid @RequestBody AuthSignUpRequestVo request) {
    AuthSignUpRequestDto input = authVoMapper.toSignUpRequestDto(request);
    AuthSignUpResultDto result = signUpUseCase.signUp(input);
    return success(authVoMapper.toSignUpResponseVo(result));
}
```

유스케이스 인터페이스는 `application.port.in.command`, 구현 서비스는 `application.service.command`에서 확인한다. MySQL 어댑터는 출력 포트를 구현하고 엔티티 변환을 `AuthEntityMapper`에 위임한다. [SignUpUseCase](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/port/in/command/SignUpUseCase.java) · [SignUpService](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/service/command/SignUpService.java) · [AuthRepositoryAdapter](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/out/mysql/AuthRepositoryAdapter.java) · [AuthEntityMapper](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/out/mysql/mapper/AuthEntityMapper.java)

### 내 정보 조회 · Query

컨트롤러가 인증 주체에서 식별자를 얻어 조회 입력 포트에 전달한다. 조회 서비스는 `@Transactional(readOnly = true)`에서 `AuthQueryPort`를 호출하고 결과 DTO를 조립한다. 컨트롤러가 VO 매퍼를 통해 응답을 만든다. [GetMeUseCase](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/port/in/query/GetMeUseCase.java) · [GetMeService](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/application/service/query/GetMeService.java) · [AuthVoMapper](../../../참고/KJH-auth-service/KJH-auth-service/src/main/java/com/louiekury/auth/adapter/in/web/mapper/AuthVoMapper.java)

```java
@GetMapping("/auth/me")
public ApiResponse<AuthMeResponseVo> me(@AuthenticationPrincipal LoginUser loginUser) {
    AuthMeResultDto result = getMeUseCase.getMe(loginUser.getAuthUuid());
    return success(authVoMapper.toMeResponseVo(result));
}
```

인증 컨트롤러 구현에는 클래스 경로 `/api`와 메서드 경로 `/auth/...`를 조합한다. 게시판 목록을 구현할 때는 외부 명세는 `GET /board-service/api/boards`, 컨트롤러 매핑은 `GET /api/boards`다. [커뮤니티 API 명세](../api/community.md)

## 공통 클래스 예제

아래는 공통 API 계약을 사용하는 상품 서비스의 예제다. 응답 필드와 업무 오류 코드는 대상 서비스의 계약을 따른다. HTTP 응답·예외 매핑은 웹 계층, 업무 예외는 `domain.exception`, 감사 필드는 영속성 어댑터에 둔다.

### 공통 API 응답 · ApiResponse.java

success와 error 정적 팩토리를 사용하고 비공개 빌더로 생성한다.

```java
package com.louiekury.product.adapter.in.web.response;

import com.fasterxml.jackson.annotation.JsonInclude;
import java.util.Objects;
import lombok.AccessLevel;
import lombok.Builder;
import lombok.Getter;
import lombok.RequiredArgsConstructor;

@Getter
@RequiredArgsConstructor(access = AccessLevel.PRIVATE)
@Builder(access = AccessLevel.PRIVATE)
@JsonInclude(JsonInclude.Include.NON_NULL)
public class ApiResponse<T> {

    private final String code;
    private final String message;
    private final T data;

    public static <T> ApiResponse<T> success(T data) {
        return ApiResponse.<T>builder()
            .data(Objects.requireNonNull(data, "data"))
            .build();
    }

    public static ApiResponse<Void> error(String code, String message) {
        return ApiResponse.<Void>builder()
            .code(Objects.requireNonNull(code, "code"))
            .message(Objects.requireNonNull(message, "message"))
            .build();
    }
}
```

### 비즈니스 예외 · BusinessException.java

업무 코드, 공개 가능한 메시지와 원인 예외를 보관한다.

```java
package com.louiekury.product.domain.exception;

import lombok.Getter;

@Getter
public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        this(errorCode, errorCode.getMessage());
    }

    public BusinessException(ErrorCode errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public BusinessException(ErrorCode errorCode, Throwable cause) {
        super(errorCode.getMessage(), cause);
        this.errorCode = errorCode;
    }
}
```

### 오류 코드 · ErrorCode.java

HTTP 상태를 필드에 포함하지 않는다. 아래 코드는 예제용이며 실제 업무 코드는 API 명세에 맞춘다.

```java
package com.louiekury.product.domain.exception;

import lombok.Getter;
import lombok.RequiredArgsConstructor;

@Getter
@RequiredArgsConstructor
public enum ErrorCode {

    // 참고용 예시 코드입니다.
    PRODUCT_NOT_FOUND("상품을 찾을 수 없습니다."),
    INVALID_PRODUCT("상품 이름과 가격이 올바르지 않습니다.");

    private final String message;
}
```

### HTTP 오류 매핑 · ErrorCodeHttpMapper.java

업무 코드의 HTTP 표현을 웹 계층에서 정한다. 모든 상수를 명시적으로 매핑한다.

```java
package com.louiekury.product.adapter.in.web.exception;

import com.louiekury.product.domain.exception.ErrorCode;
import org.springframework.http.HttpStatus;

public final class ErrorCodeHttpMapper {

    private ErrorCodeHttpMapper() {
    }

    public static HttpStatus toStatus(ErrorCode code) {
        return switch (code) {
            case INVALID_PRODUCT -> HttpStatus.BAD_REQUEST;
            case PRODUCT_NOT_FOUND -> HttpStatus.NOT_FOUND;
        };
    }
}
```

### 웹 오류 코드 · WebErrorCode.java

HTTP 요청과 인증 처리에서만 사용하는 코드는 웹 경계에 둔다. 업무 코드에는 HTTP 상태를 추가하지 않는다.

```java
package com.louiekury.product.adapter.in.web.exception;

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum WebErrorCode {
    VALIDATION_ERROR(HttpStatus.BAD_REQUEST, "요청 값이 올바르지 않습니다."),
    UNAUTHORIZED(HttpStatus.UNAUTHORIZED, "인증이 필요합니다."),
    FORBIDDEN(HttpStatus.FORBIDDEN, "접근 권한이 없습니다."),
    NOT_FOUND(HttpStatus.NOT_FOUND, "대상을 찾을 수 없습니다."),
    METHOD_NOT_ALLOWED(HttpStatus.METHOD_NOT_ALLOWED, "지원하지 않는 요청 방식입니다."),
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "서버 내부 오류가 발생했습니다.");

    private final HttpStatus status;
    private final String message;
}
```

### 전역 예외 핸들러 · GlobalExceptionHandler.java

업무 예외와 Spring MVC 오류를 공통 오류 본문으로 변환한다. Spring Security 필터에서 발생한 실패는 별도 AuthenticationEntryPoint·AccessDeniedHandler에서도 같은 ApiResponse.error 형식을 사용한다.

```java
package com.louiekury.product.adapter.in.web.exception;

import com.louiekury.product.adapter.in.web.response.ApiResponse;
import com.louiekury.product.domain.exception.BusinessException;
import com.louiekury.product.domain.exception.ErrorCode;
import jakarta.validation.ConstraintViolationException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.AccessDeniedException;
import org.springframework.security.core.AuthenticationException;
import org.springframework.web.ErrorResponse;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BusinessException.class)
    public ResponseEntity<ApiResponse<Void>> handleBusinessException(BusinessException exception) {
        ErrorCode code = exception.getErrorCode();
        return ResponseEntity.status(ErrorCodeHttpMapper.toStatus(code))
            .body(ApiResponse.error(code.name(), exception.getMessage()));
    }

    @ExceptionHandler(ConstraintViolationException.class)
    public ResponseEntity<ApiResponse<Void>> handleValidation() {
        return build(WebErrorCode.VALIDATION_ERROR);
    }

    @ExceptionHandler(AuthenticationException.class)
    public ResponseEntity<ApiResponse<Void>> handleAuthentication() {
        return build(WebErrorCode.UNAUTHORIZED);
    }

    @ExceptionHandler(AccessDeniedException.class)
    public ResponseEntity<ApiResponse<Void>> handleAccessDenied() {
        return build(WebErrorCode.FORBIDDEN);
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ApiResponse<Void>> handleException(Exception exception) {
        if (exception instanceof ErrorResponse error && error.getStatusCode().is4xxClientError()) {
            return handleRequestError(error);
        }
        log.error("요청 처리 중 예상하지 못한 예외가 발생했습니다.", exception);
        if (exception instanceof ErrorResponse error) {
            return ResponseEntity.status(error.getStatusCode())
                .headers(error.getHeaders())
                .body(errorBody(WebErrorCode.INTERNAL_SERVER_ERROR));
        }
        return build(WebErrorCode.INTERNAL_SERVER_ERROR);
    }

    private ResponseEntity<ApiResponse<Void>> handleRequestError(ErrorResponse error) {
        var status = error.getStatusCode();
        ApiResponse<Void> body = switch (status.value()) {
            case 400 -> errorBody(WebErrorCode.VALIDATION_ERROR);
            case 404 -> errorBody(WebErrorCode.NOT_FOUND);
            case 405 -> errorBody(WebErrorCode.METHOD_NOT_ALLOWED);
            default -> status instanceof HttpStatus standardStatus
                ? ApiResponse.error(standardStatus.name(), standardStatus.getReasonPhrase())
                : ApiResponse.error("HTTP_" + status.value(), "요청을 처리할 수 없습니다.");
        };
        return ResponseEntity.status(status).headers(error.getHeaders()).body(body);
    }

    private ResponseEntity<ApiResponse<Void>> build(WebErrorCode code) {
        return ResponseEntity.status(code.getStatus()).body(errorBody(code));
    }

    private ApiResponse<Void> errorBody(WebErrorCode code) {
        return ApiResponse.error(code.name(), code.getMessage());
    }
}
```

### 베이스 엔티티 · BaseEntity.java

삭제 유스케이스의 저장 어댑터는 관리 중인 JPA 엔티티에 updateDeletedAt를 호출할 수 있다. 실제 삭제 허용 조건은 서비스가 판단하고, 조회에는 삭제 제외 조건을 적용한다.

```java
package com.louiekury.product.adapter.out.mysql.entity;

import jakarta.persistence.Column;
import jakarta.persistence.EntityListeners;
import jakarta.persistence.MappedSuperclass;
import java.time.LocalDateTime;
import java.util.Objects;
import lombok.Getter;
import org.springframework.data.annotation.CreatedDate;
import org.springframework.data.annotation.LastModifiedDate;
import org.springframework.data.jpa.domain.support.AuditingEntityListener;

@Getter
@MappedSuperclass
@EntityListeners(AuditingEntityListener.class)
public abstract class BaseEntity {

    @CreatedDate
    @Column(name = "created_at", nullable = false, updatable = false)
    private LocalDateTime createdAt;

    @LastModifiedDate
    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    @Column(name = "deleted_at")
    private LocalDateTime deletedAt;

    public void updateDeletedAt(LocalDateTime deletedAt) {
        if (this.deletedAt == null) {
            this.deletedAt = Objects.requireNonNull(deletedAt, "deletedAt");
        }
    }
}
```

### 감사 설정 · JpaAuditingConfig.java

서비스에서 감사 기능을 활성화한다. 시각의 저장·변환 기준은 실제 DB와 API 계약에 맞춰 설정한다.

```java
package com.louiekury.product.config;

import org.springframework.context.annotation.Configuration;
import org.springframework.data.jpa.repository.config.EnableJpaAuditing;

@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {
}
```

## 참고 자료

- [Domain-Driven Hexagon](https://github.com/Sairyss/domain-driven-hexagon): 도메인과 포트·어댑터 경계를 설명하는 보조 자료.
- [네이버 핵데이 Java 코딩 컨벤션](https://naver.github.io/hackday-conventions-java/): Java 서식과 도구 설정의 기본 기준.

- [FinPlay 코드 컨벤션](https://github.com/finplay-team/finplay-backend/blob/dev/docs/conventions/code.md)의 주제별 문서 구성을 참고했다.
- 포트와 어댑터의 역할과 내부·외부 경계는 [Alistair Cockburn의 헥사고날 아키텍처 원문](https://alistair.cockburn.us/hexagonal-architecture)을 참고했다.
