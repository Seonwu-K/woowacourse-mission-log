# 방탈출 예약 관리 (레벨2)

- 미션: 예약 관리 API 1~4단계 (웹 요청-응답 → DB 연동 → 시간 관리 → 계층 분리) + 학습법 튜닝
- PR: [방탈출 예약 관리](https://github.com/woowacourse/spring-roomescape-admin/pull/437) / 최종 코드와 학습 로그: [seonwu-k 브랜치 docs/study-log](https://github.com/Seonwu-K/spring-roomescape-admin/tree/seonwu-k/docs/study-log)
- 핵심 질문: 관리자가 전화·현장 예약을 등록하는 API를 단계별로 키우면서, 단계마다 학습 전략을 바꿔 가며 그 변화를 기록할 수 있는가

## 학습 포인트

### 1. 계층별 책임: 컨트롤러, 서비스, 레포지토리는 각각 무엇을 맡는가

컨트롤러는 요청을 받아 값을 꺼내고, 일을 맡을 계층에 넘기고, 응답을 만드는 데까지만 책임진다. "저장하고 다시 조회해서 돌려준다"처럼 여러 단계를 이어 붙이는 흐름은 단순 CRUD처럼 보여도 비즈니스 흐름이고, 그 순서를 정하는 일은 서비스가 맡는다. 레포지토리는 데이터 접근과 영속성만 다루고, 도메인 규칙에 따른 검증은 서비스로 올린다. 서비스가 필요한지는 "로직이 있는가"가 아니라 "누가 이 흐름을 책임지는가"로 판단해야 했다.

- 미션에서: 4단계 요구사항은 Controller, Service, DAO(Repository), Domain 분리였지만, PR 본문에 "컨트롤러가 요청을 Repository에 넘기기만 하므로 서비스는 두지 않는다"고 적고 제출했다. 이때 `ReservationController.create()`가 `reservationRepository.create()` 다음에 `findById()`를 직접 호출했다.
- 매트가 "생성 후 조회하는 흐름을 컨트롤러가 제어해도 괜찮은가요?"라고 물었고([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171753845)), 생성 후 조회를 이어 붙이는 것 자체가 흐름 관리라는 걸 답하면서 깨달았다([내 답글](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3176243564)). `ReservationService`를 새로 만들고 `create()`에서 저장과 `findById()` 재조회를 묶었다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/651a54c20c182c522f39e2d1d8d6ad1a2baac4ce)).
- 같은 날 "validate 같은 로직을 repository에서 소화해도 괜찮을까요?"라는 질문도 받았다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171779388)). `JdbcReservationRepository.create()` 안에 있던 timeId 검증(null 여부, 존재 여부)을 `ReservationService.validateTimeId()`로 옮기고, 존재 확인 쿼리만 `JdbcReservationTimeRepository.existsById()`로 남겼다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/438cfcdc2ee27234cf5f8e512a9fe4d67afaee4c)).
- 예약 시간 쪽(`ReservationTimeController`)은 최종본에서도 서비스 없이 `JdbcReservationTimeRepository`를 직접 쓴다. 두 API에 같은 기준을 적용하지는 못했다.

### 2. DAO와 Repository: 이름 하나를 정하려고 등장 배경을 찾았다

DAO(Core J2EE Patterns)는 영속 저장소 접근을 별도 계층으로 감싸 데이터 소스가 바뀌어도 같은 API를 쓰게 하려고 나왔다. Repository(DDD)는 도메인 객체를 메모리 안의 컬렉션처럼 다루게 해서, 쿼리 때문에 도메인 규칙이 흔들리지 않게 하려고 나왔다. 데이터 접근을 분리한다는 행위는 같지만 지키려는 대상이 다르다. 그래서 이름보다 반환 타입(DTO·Map이면 DAO, 도메인 객체면 Repository), 테이블을 의식하는지, 변경이 어디서 자주 생기는지로 구분한다. 스프링은 둘을 엄격히 나누지 않고 `@Repository` 하나로 데이터 접근 계층을 묶어 제공한다.

- 미션에서: 1단계에서 크루들 사이에 Repository 이야기가 나왔는데, 정의를 내릴 만큼 알지 못해 미션에 쓸지 판단할 수 없었다. 30분 제한을 두고 용어의 출처(2003년 DDD 책), Repository의 정의, 스프링 공식 문서의 Repository 용도를 찾았다. Aggregate 같은 주변 용어는 메모만 하고 넘겼다([log-01](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-01.md)).
- 처음에는 "1단계엔 DB가 없으니 Repository가 필요 없다"고 정리했다. AI 피드백을 받고 다시 따져 보니, id로 찾아 지우고 목록을 모아 돌려주는 기능이 이미 있어서, 도메인 객체를 조회 대상으로 다루는 코드가 도메인 밖에 생긴다는 점을 들어 `MemoryReservationRepository`를 두었다.
- 2단계에서는 60분 동안 DAO의 탄생 배경을 찾아 Repository와 비교했다. J2EE의 다른 계층과 패턴은 보지 않고 DAO만 봤다([log-02](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-02.md)). 최종 `JdbcReservationRepository`는 DTO가 아니라 `Reservation`을 반환하고, 이름도 Repository로 정했다.
- 리뷰에서 레포지토리와 서비스의 정의를 묻는 질문에 이때 정리한 내용으로 답했다. 매트는 Repository나 DAO 같은 이름의 도입 배경을 따라가면 역할과 책임이 보인다고 덧붙였다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177973799)).

### 3. 자기 학습법 설계 v1 → v3

학습을 시작하기 전에 "무엇을, 어디까지, 언제까지" 정하지 않으면 주변 개념을 따라가다 시간을 놓치고 처음 목적을 잊는다. 그래서 범위, 제외 목록, 시간 제한, 종료 기준을 먼저 정하고, 끝나면 자료를 덮고 설명할 수 있는지, 코드로 확인할 수 있는지로 끝났는지 판단한다. 학습한 내용은 거창한 다이어그램이 아니라 한 줄짜리 흐름 글로 남겨도 구조가 잡힌다.

- 미션에서: 사전학습에서 레벨1 방식(미션부터 진행하고 막히면 검색·AI로 가볍게 학습)을 돌아보니 충돌 지점이 두 가지였다. 당장 필요한 것보다 깊게 들어가고, 배운 것을 꺼내 설명하는 시도를 거의 하지 않았다.
- [학습법 README](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/README.md)에 버전을 남겼다.
  - v1: 문제에서 학습 포인트를 정하고 이해할 때까지 학습했다. 추가 학습거리가 계속 보여 시간 배분에 실패했다.
  - v2: 학습할 주제를 미리 정하고 그것만 봤다. 주제가 처음부터 분명할 때만 통했다.
  - v3: 토론 활동에서 AI에 학습 이론가 다섯 명의 페르소나를 주고 받은 조언 중 Metalearning Map(구조 먼저 보기), 학습하지 않을 것 정하기, 시간 제한, 종료 기준, 리뷰로 확인하기를 골라 넣었다.
- log-01, log-02에서는 시간 제한과 제외 목록이 효과가 있었다. log-02에서 AI에게 "차이점을 코드로 기록하라"는 제안을 받았지만 시간상 모두 직접 만들어 보지는 못했다.
- log-03에서 JOIN 흐름이 머리에 안 잡혀서, 요청부터 응답까지 내 코드를 따라가며 한 줄 글로 적었다. 그제야 전체 구조가 정리됐다. 다이어그램을 그려야 한다는 부담 때문에 미뤄 왔던 구조화를 줄글로 바꾸니 미션 진행에 지장이 없었다([log-03](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-03.md)).
- 매트에게 학습법 조언을 구했고, 질문을 넓혀 가는 딥다이브 순서(단순 질문 → 키워드 수집 → 내가 아는 방식과 비교 → 단점·한계와 대안 → 반복)를 들었다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171803578)). 그중 내가 아는 방식과 비교하고 한계와 대안을 찾는 단계가 트레이드오프의 근거를 만든다고 했다. AI는 이 과정을 돌리는 수단이라는 답도 받았다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177955292)).

### 4. JdbcTemplate과 RowMapper: 쓰는 법이 아니라 쓰는 이유

`RowMapper`는 조회 결과 한 행을 객체로 바꾸는 규칙을 SQL 실행과 분리한다. 그래서 `ResultSet`을 꺼내는 반복 코드가 줄고, 같은 매핑 규칙을 여러 쿼리에서 다시 쓸 수 있다. INSERT 후 생성된 PK가 응답, 도메인 객체 생성, FK 연결에 필요할 때는 `KeyHolder`로 받아 온다. 기술을 예제에서 가져올 때는 그 기술이 어떤 문제를 풀려고 나왔는지까지 확인해야 내가 고른 이유를 말할 수 있다.

- 미션에서: 2단계에서 JDBC 설정은 공식 문서를 "미션에 필요한 만큼만" 읽고, `JdbcTemplate` 문법은 학습 테스트로 확인한 뒤 바로 옮겼다. `JdbcReservationRepository`의 `reservationRowMapper` 필드도 학습 테스트 예제 그대로였다.
- PR에서 RowMapper 도입이 적절한지 물었더니, 매트는 도입은 문제없다면서 어떤 문제를 해결하려고 쓰는 패턴인지 챙겨 보라고 했다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171749683)). 의도 없이 예제를 옮겼다고 인정하고, 그 뒤에 용도를 찾아 노션에 한 문장으로 정리해 답했다([내 답글](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177523953)).
- 매트는 RowMapper를 다 알아보라는 뜻이 아니라 "어떤 기술을 선택 하였을 때 충분한 근거를 만들어 보라"는 의견이었다고 다시 설명했다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177971813)). 레벨 피드백에서도 기술을 고르는 시점에 이유를 먼저 따져 보라는 개선점을 받았다.
- 같은 미션 안에 이름은 등장 배경부터 찾고 정한 곳(포인트 2)과, 예제를 그대로 옮긴 곳(RowMapper)이 함께 있었다.

### 5. 테이블 관계를 객체로 옮기기: 예약과 예약 시간의 JOIN

FK로 연결된 두 테이블을 객체로 옮길 때는 FK 값(id)만 들고 있을지, 참조하는 객체 자체를 상태로 가질지 정해야 한다. 객체를 상태로 가지면 JOIN 결과를 `RowMapper`에서 한 번에 조립해 응답으로 바로 직렬화할 수 있다. 스키마에서는 참조되는 테이블을 먼저 만들어야 FK 제약을 걸 수 있다.

- 미션에서: 처음에는 요구사항을 놓치고 `ReservationTime`을 `Reservation`의 상태로 두지 않은 채, id로 응답을 다시 만들었다. 그때 테스트에서 응답 JSON을 도메인 객체로 역직렬화하려고 `ReservationTime`에 빈 생성자를 넣었다.
- 3단계에서 `Reservation`의 `time` 필드를 `LocalTime`에서 `ReservationTime`으로 바꾸고, `schema.sql`에서 `reservation_time`을 먼저 만든 뒤 `reservation.time_id`가 이를 참조하게 했다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/cc146bd7043fe6282e0d62ebd71879ba2e953f79)). `read()`와 `findById()`는 `JOIN reservation_time` 결과를 `mapReservationTime()`으로 묶어 `Reservation` 안에 넣는다.
- FK를 상태로 가질지 비교하는 일은 리뷰 뒤로 미뤘다. AI 코치는 이걸 "설계 결정을 보류"했다고 짚으며 불완전한 정리라도 남기라고 했다(log-03).
- 리뷰에서 빈 생성자의 목적을 묻는 질문을 받고([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171756751)), 이제는 역직렬화 경로가 없다는 걸 확인해 `ReservationTime`의 빈 생성자를 지웠다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/be8702aeebc0c91313fef481d3cfea09edde6e54)).

### 6. 인터페이스와 DI: 구현체를 직접 만들지 않는다

`@Repository`는 구현체를 스프링 빈으로 등록하고, 생성자 주입은 등록된 빈을 필요한 곳에 연결한다. 둘이 함께 있어야 컨트롤러가 구현체를 몰라도 된다. 저장 방식이 바뀔 가능성이 보이면 인터페이스를 두고, 바뀔 때는 구현 클래스만 새로 만들어 끼운다.

- 미션에서: 1단계 `ReservationController`는 `private final ReservationRepository reservationRepository = new MemoryReservationRepository();`로 구현체를 직접 만들었다.
- 2단계에서 `JdbcReservationRepository`를 추가하면서 생성자 주입으로 바꿨다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/3996944c00b7f4e605208f02938fb7672f237f52)). `ReservationRepository` 인터페이스가 이미 있어서 메모리에서 JDBC로 바꿀 때 새 클래스를 만드는 것 말고는 손댈 곳이 없었다([내 답글](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3172717690)).
- 매트는 IoC/DI와 인터페이스 활용을 더 공부하면 서비스 계층에서 DB 같은 인프라에 대한 직접 의존도 없앨 수 있다고 했다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177975446)).
- `JdbcReservationTimeRepository`는 인터페이스 없는 구체 클래스로 남았고, `ReservationService`도 이 구체 클래스를 직접 받는다.

### 7. DTO: 계층 경계에서 데이터를 나르는 객체

DTO는 원래(Fowler) 원격 호출 횟수를 줄이려고 여러 값을 한 번에 묶어 나르는 객체였다. 스프링에서는 `@RequestBody`와 `HttpMessageConverter`가 요청 본문을 선언한 객체로 바꿔 주는 구조 위에서, HTTP API의 요청·응답 모양을 표현하는 용도로 쓴다. 목적은 달라졌지만 경계를 넘는 데이터 구조라는 점은 같다. 요청 DTO는 컨트롤러 경계에서 풀어야 하고, 아래 계층까지 내려가면 API 스펙이 바뀔 때 레포지토리까지 수정해야 한다.

- 미션에서: 1단계에서 DTO의 원래 정의와 등장 배경을 찾아본 뒤, 응답 구조가 정해지지 않았고 여러 값을 조합해 보내지도 않아 응답 DTO는 만들지 않았다.
- 요청은 `ReservationCreateReqDto`로 받았는데, 이 DTO를 `ReservationRepository.create()`가 그대로 받았다. 매트가 이 경우 DTO 스펙 변경에 따른 수정 전파를 막을 수 있는지 물었다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171781094)).
- 컨트롤러에서 DTO를 풀어 `create(String name, LocalDate date, Long timeId)`로 값만 넘기게 바꿨다. `MemoryReservationRepository`와 `JdbcReservationRepository` 모두 `roomescape.controller` import가 사라졌다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/651a54c20c182c522f39e2d1d8d6ad1a2baac4ce)).

### 8. HTTP 상태 코드와 ResponseEntity: 기준을 정하고 테스트도 그 기준에 맞춘다

`ResponseEntity`는 body뿐 아니라 상태 코드와 헤더까지 한 객체로 다룰 수 있게 해 준다. 생성 성공은 201, 본문 없는 삭제 성공은 204가 의미에 맞다. 미션이 준 테스트는 가이드이므로, 내 기준이 분명하면 테스트를 그 기준에 맞춰 고치고 이유를 남긴다. 요구사항이 바뀌어 깨진 테스트는 주석으로 남기지 않고 고치거나 지운다.

- 미션에서: 학습 테스트대로 생성 201, 삭제 204로 만들었다가, 미션 테스트가 모두 200을 기대해서 `ResponseEntity.ok()`로 바꿨다.
- 매트가 상태 코드 선택 기준을 물었고([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171754989)), 테스트가 이상적인 결과를 검증하지 않으면 테스트를 고쳐도 되는지 되물었다. 예약과 예약 시간 API를 201/204로 되돌리고 `MissionStepTest`의 기대값도 같이 고쳤다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/405556b2e977ff8b66c680ff4c687924893f06f3)). 매트는 "가이드는 가이드일뿐" 근거가 있으면 수정해도 된다고 답했다([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177968702)).
- JOIN 도입으로 깨진 1단계 테스트를 "통과했던 기록"으로 남기려고 주석 처리했었다. 매트가 그 맥락은 주석으로는 알기 어렵다고 해서([리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177977577)), `예약_추가_및_삭제` 테스트를 주석 해제하고 `timeId`와 201/204 기준으로 다시 썼다([커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/e46ba408e1dee274f30cd3e8b28a8f1afb13aaf5)).

## 다시 볼 것
- 저장 직후 `findById()`로 다시 조회해 응답을 만드는 방식(쿼리 2회)이 괜찮은가. 리뷰는 "누가 이 흐름을 책임지는가"로 정리됐고 방식 자체의 결론은 내지 못했다.
- 예약이 예약 시간을 FK 값으로 가질 때와 객체로 가질 때 무엇이 달라지는가. log-03에서 리뷰 뒤로 미룬 비교를 하지 못했다.
- 도메인 캡슐화와 TDA를 생각하면, 도메인 값을 꺼내 쓰는 Repository를 따로 두는 분리는 어떤 근거로 적절한가.
- 서비스가 `JdbcReservationTimeRepository` 같은 구체 클래스에 직접 의존하지 않게 하려면 IoC/DI와 인터페이스를 어떻게 써야 하는가.
