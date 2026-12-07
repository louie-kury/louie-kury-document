# 신고 서비스 2단계 기동과 개발 서버 연동

## 현재 DB 준비 기준

신고 서비스의 `svc_moderation` 스키마와 시드는 팀 공용 저장소의 SQL로 관리한다. 공용 SQL로 스키마를 준비한 뒤 앱을 기동한다. 앱은 `ddl-auto: none`으로 준비된 스키마를 사용한다. 신규 DB 초기화와 기존 팀 DB 전환 절차는 서비스 README의 MySQL 준비와 검증을 따른다. [신고 Flyway 제거 PR #16](https://github.com/louie-kury/KJM-moderation-service/pull/16) · [현재 MySQL 준비와 검증](https://github.com/louie-kury/KJM-moderation-service/blob/dev/README.md#mysql-준비와-검증) · [팀 공용 SQL 저장소](https://github.com/louie-kury/docker-compose)

## 2단계 기동 검증 기록

1단계 문서 정리에 이어 신고 앱의 MySQL 기동, Eureka 등록 설정, OpenAPI 문서 제공을 구현했다. 당시 다음 기능 단계는 게시글 신고 접수와 본인 내역이었다. [서비스 로드맵](https://github.com/louie-kury/KJM-moderation-service/blob/a38f5043/docs/WORKFLOW.md#L3-L27) · [이슈 #3](https://github.com/louie-kury/KJM-moderation-service/issues/3) · [PR #4](https://github.com/louie-kury/KJM-moderation-service/pull/4)

신고 상태는 API와 DB에서 `RECEIVED`(접수), `IN_PROGRESS`(검토 중), `COMPLETED`(처리 완료)를 사용한다. 이후 신고 내역 기능은 `status` 조회 필터와 응답에 같은 값을 적용한다. [COM-02](../../prd.md#67-커뮤니티--com) · [신고 내역 API](../../api/community.md) · [신고 ERD](../../erd/svc_moderation.md)

### 당시 DB 생성 기준

팀 초기화 SQL은 `svc_moderation`에 문자셋 `utf8mb4`와 정렬 규칙 `utf8mb4_0900_ai_ci`를 지정한다. V1의 테이블은 DB 기본값을 상속한다. 격리 MySQL 8.4.13에서 같은 `POST` 유형에 코드 `SPAM`과 `spam`을 넣었을 때 팀 설정에서는 한 건, `utf8mb4_bin`에서는 두 건이 저장됐다. 검증에서는 로컬 빈 DB도 팀 설정으로 생성했다. 팀 SQL로 초기화한 격리 복제본에서는 테이블·제약·시드를 대조했다.

### 당시 검증 결과와 서버 확인 항목

README 수정 커밋 [`57a8773`](https://github.com/louie-kury/KJM-moderation-service/commit/57a877394f59414916b3ad5aba5ea4f7f5af3b74)의 생성문을 격리 MySQL 8.4.13에서 실행했다. V1 적용 후 네 테이블 모두 `utf8mb4_0900_ai_ci`였고, `POST` 유형의 `SPAM`과 `spam`을 넣었을 때 한 건만 저장됐다.

기동 구현 커밋은 `417289d`다. 게시 전에 빌드·실행·테스트 파일 16개가 검증한 임시 클론의 파일과 동일함을 해시로 확인했다. JDK 17에서 테스트 4개와 JAR 빌드가 통과했고, 실제 MySQL 8.4.13의 빈 DB와 팀 SQL 복제본, Docker 이미지, 로컬 Swagger UI까지 확인했다. [검증 대상 커밋](https://github.com/louie-kury/KJM-moderation-service/commit/417289d7acfbbdca227fd5f44f01bea7d852ac6d)

PR 머지와 해당 이미지의 개발 서버 배포 후 이슈 #3에 배포 커밋·이미지·시각과 다음 결과를 기록한다.

1. Eureka에서 `MODERATION-SERVICE`가 `UP`이고 등록 호스트가 `moderation-service`인지 확인한다.
2. Gateway에서 `GET /moderation-service/api/docs`가 HTTP 200과 신고 서비스 OpenAPI 문서를 반환하는지 확인한다.
3. 팀 공용 Swagger UI에서 `moderation-service`를 선택해 같은 문서가 열리는지 확인한다.
