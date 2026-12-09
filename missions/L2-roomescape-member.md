# 방탈출 사용자 예약 (레벨2)

- 미션: 사이클1 테마 + 사용자 예약(페어) → 사이클2 예약 변경/취소와 에러 처리(개인)
- PR: [사이클1](https://github.com/woowacourse/spring-roomescape-member/pull/341) · [사이클2](https://github.com/woowacourse/spring-roomescape-member/pull/456)
- 최종 코드: [Seonwu-K/spring-roomescape-member `step2`](https://github.com/Seonwu-K/spring-roomescape-member/tree/step2)
- 핵심 질문: 사용자가 이 응답을 받으면 다음에 뭘 할 수 있는가?

## 학습 포인트

### 1. 에러 응답은 누구를 위한 정보인가: 상태 코드, code, message와 ErrorCode

에러 응답에는 받는 사람이 둘 있다. 클라이언트 코드는 HTTP 상태 코드로 먼저 분기하고 `code`로 세부 분기를 하며, 화면을 보는 사용자는 `message`나 프론트가 다시 만든 문구를 읽는다. 4XX와 5XX는 "사용자가 의도대로 값을 보내지 않았는가, 제대로 보냈는데 서버가 처리하지 못했는가"로 나눈다(구구). 서버가 따로 코드로 알려 줄 것은 빈값·길이·형식처럼 프론트가 혼자 검사할 수 있는 오류가 아니라, 중복 예약·사용 중인 시간·없는 리소스처럼 서버에 물어봐야만 알 수 있는 상황이다.

- 미션에서: 응답 본문을 `{code, status, message}`로 통일하고 입력 오류는 400, 없는 리소스는 404, 정책 충돌은 409로 나눴다. 페이지는 `message`를 그대로 쓰지 않고 `code`를 기준으로 사용자 문구를 매핑했다(`cycle2.md`). 처음에는 여러 예외를 500이나 `INVALID_INPUT`으로 뭉뚱그려서 중복 예약인지, 지난 예약 취소인지, 없는 내 예약인지가 화면에서 구분되지 않았던 것을 이렇게 고쳤다.
- 미션에서: 에러 코드를 문자열 리터럴로 여러 계층에서 비교하던 코드는 백호의 지적([r3241651108](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241651108)) 뒤 여러 계층이 공유하는 코드는 enum, 한 곳에서만 쓰는 값은 상수로 나눴다([r3246612073](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3246612073)). 그런데 파라미터와 필드마다 코드를 만들다 보니 `GlobalExceptionHandler`가 계속 길어졌고, 백호가 "루디가 ErrorCode라는 개념을 만든 이유는 무엇인가요?"라고 물었다([r3260669844](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260669844)). 코드를 클라이언트 개발자가 볼지 백엔드 개발자끼리 볼지 정하지 않은 것이 원인이었다([r3263259000](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263259000)). "클라이언트가 다르게 처리해야 하는 코드"만 남기고 입력 오류는 `INVALID_INPUT` 하나로 합쳐 최종 `ErrorCode`는 15개가 됐다.
- 미션에서: 빈 이름 같은 오류도 서버 응답으로만 알려 주던 템플릿에 대해 백호는 "서버를 통해서만 알 수 있는 상황만 에러로 핸들링하면 좋을 것 같아요"라고 했다([r3242334518](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3242334518)). 백엔드 예외부터 만들고 프론트를 나중에 붙이다 보니 프론트가 서버 응답에 과하게 기댔다. 빈값·길이·형식은 브라우저에서 먼저 막고, 백엔드 검증은 우회 요청을 막는 용도로 함께 두었다([r3246551170](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3246551170)).
- 미션에서: 그룹 토론에서 에러 응답 규칙을 세 가지로 정했다. `message`는 사용자용, `code`와 status는 클라이언트 분기용으로 나누고, 할 수 없는 행동이면 이유를 알려 주고, "다음 행동"은 응답만으로 다음에 할 일을 알기 어려울 때만 담는다(`cycle2.md` 에러 처리 설계 규칙). 사이클2에서 가장 효과를 본 규칙은 첫 번째였다. 정책 위반을 `ConflictException`으로 던지고 `@ExceptionHandler(ApiException.class)` 하나가 같은 형식으로 바꿔 주니, 변경·취소 정책을 추가할 때도 그대로 썼다.

### 2. 예외는 어디서 던지고 어디서 바꾸는가: 도메인 표준 예외, @RestControllerAdvice, Bean Validation

도메인은 자기 규칙이 깨졌을 때 자바 표준 예외만 던진다. API 에러 코드가 담긴 커스텀 예외는 응답 형식, 곧 표현 계층의 일이라 도메인이 알 필요가 없다. 요청 형식 검증은 앞단(DTO의 Bean Validation, 컨트롤러)에서 하고, 응답 형식으로 바꾸는 일은 `@RestControllerAdvice` 한 곳에서 한다. 컨트롤러에 들어오기 전에 Spring과 Jackson이 던지는 예외(`MethodArgumentNotValidException`, `HttpMessageNotReadableException` 등)도 여기서 잡아야 응답 형식이 하나로 유지된다.

- 미션에서: `Reservation`이 `INVALID_RESERVATION_ID` 같은 API 코드를 품은 예외를 던졌다. 백호는 "도메인이 에러 응답 구조를 알아야할 필요가 전혀 없다고 생각합니다"라고 했다([r3260685476](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260685476)). 생각해 보지 못한 지점이었다([r3263772971](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263772971)). 지금 `Reservation`, `ReservationTime`은 `IllegalArgumentException`만 던지고, `ReservationTimeService.save()`처럼 호출하는 쪽이 이를 받아 `InvalidInputException`으로 감싼다.
- 미션에서: `GlobalExceptionHandler`가 DTO 필드마다 수동으로 코드를 분기하고 있었다. "DTO가 앞으로 계속 늘어나면 이 메소드는 어떻게 될까요?"라는 질문([r3241662027](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241662027))을 받고 검증 메시지를 `ReservationCreateRequest`의 `@NotBlank`, `@Size`, `@NotNull` 메타데이터로 옮겼다. 이어서 받은 리뷰로 핸들러를 더 줄였다.
  - `MethodArgumentNotValidException`이 `BindException`을 상속하므로 `BindException` 핸들러 하나만 남겼다([r3266192757](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266192757)).
  - 누락 파라미터 메시지를 파라미터 이름마다 따로 쓰지 않고 `String.format("'%s' 파라미터가 누락되었습니다.", parameterName)`으로 바꿨다([r3266220640](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266220640)).
  - 예외 메시지에서 `"java.time.LocalDate"` 문자열을 찾아 날짜 형식 오류를 구분하던 코드는 라이브러리가 바뀌면 깨진다. `exception.getCause()`를 `InvalidFormatException`으로 받아 `getTargetType()`이 `LocalDate`인지 `LocalTime`인지로 구분하게 고쳤다([r3266269551](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266269551)).
- 미션에서: `ReservationService`가 `Reservation.createNew()`, `withDateAndTime()` 주변을 try-catch로 감싸고 있었다. 요구사항의 "500 노출 금지"를 의식해 예외는 가능한 한 모두 잡아야 한다고 생각했기 때문이다([r3271456160](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3271456160)). 백호는 "모든 예외를 잡아야 한다고 생각하지 않으셔도 됩니다!"라고 했다([r3266314157](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266314157)). `ReservationValidator`와 `themeService.getById()`, `reservationTimeService.getById()`에서 이미 검증한 뒤에 나는 예외는 서버 에러로 두고 try-catch를 지웠다. 대신 `@ExceptionHandler(Exception.class)`는 500을 내리기 전에 `log.error`로 예외를 남긴다([r3266245021](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266245021)). 구구도 "로그를 잘 쓰기 전에, 예외를 잘 처리할 것"이라고 했다.
- 미션에서: 예외 클래스(`ApiException`, `InvalidInputException`, `ResourceNotFoundException`, `ConflictException`)는 공통 `exception` 패키지에 두었다. `ResourceNotFoundException`은 404를 만드는 API 성격인데 실제로는 Service에서 던지기 때문에 계층별로 나누기도 애매하다는 것이 백호의 설명이었고, 도메인별 커스텀 예외가 많아지면 그때 나눈다([PR #456 리뷰](https://github.com/woowacourse/spring-roomescape-member/pull/456)).

### 3. 데이터 접근 계층에서 비즈니스 예외를 판단하지 않는다

Repository가 DB 예외를 잡아 "중복 예약" 같은 비즈니스 상황으로 바꾸면, 그 예외가 정말 그 이유로 났는지 보장할 수 없다. 테이블에 유니크 제약이 하나만 더 생겨도 같은 예외가 다른 이유로 난다. 비즈니스 규칙은 서비스에서 `exists...` 같은 선행 조회로 명시적으로 확인하고, 그걸 통과한 뒤에 나는 DB 예외는 예상하지 못한 서버 에러로 전파한다.

- 미션에서: `JdbcReservationRepository`가 `DataIntegrityViolationException`을 잡아 `RESERVATION_DUPLICATED`로 바꾸고 있었다. 백호는 "DataIntegrityViolationException이 발생하면 항상 RESERVATION_DUPLICATED인 것이 보장될까요?"라고 물었다([r3241424623](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241424623)). 처음에는 변환을 서비스로 옮기고 `DuplicateKeyException`만 잡도록 좁혔다. 그래도 이미 `existsByDateAndThemeIdAndTimeId`로 중복을 확인하고 있고 `DuplicateKeyException`도 중복 예약을 보장하지 않는다는 답을 받았다([r3260544362](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260544362)). 변환 코드를 모두 지우고 중복 판단은 `ReservationService`의 선행 검증에만 맡겼다([r3263208404](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263208404)). `JdbcReservationTimeRepository`의 같은 패턴도 지웠다([r3260706000](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260706000)).
- 미션에서: 반대 방향의 실수도 있었다. 더미 데이터의 id 때문에 난 DB 쪽 에러를 `INVALID_INPUT`으로 뭉개서 사용자 입력 오류처럼 응답한 적이 있다. DB 예외를 입력 오류로 묶으면 진짜 원인이 가려진다.
- 미션에서: 사이클1에서는 예약이 있는 시간이나 테마를 지우면 외래키 제약 때문에 500이 났다([r3203649785](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3203649785)). `ReservationTimeService.deleteById()`와 `ThemeService`가 `reservationRepository.existsByTimeId()`, `existsByThemeId()`로 먼저 확인하고 409(`RESERVATION_TIME_IN_USE`, `THEME_IN_USE`)를 던지게 바꿨다([r3207412096](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3207412096)).

### 4. 엔드포인트는 클라이언트가 읽는 문장이다

API는 내부 코드보다 바꾸기 어렵다. 한 번 공개한 URI와 응답 필드는 이미 누군가 호출하고 있다. 그래서 엔드포인트는 객체 사이의 의존 관계를 드러내는 곳이 아니라, 클라이언트가 필요한 자원을 기준으로 URI만 보고 무엇을 하는지 예측할 수 있게 짓는 곳이다. 객체지향 설계와 API 설계는 기준이 다르다.

- 미션에서: 사이클1은 API 명세 없이 페어와 URL을 정했다. 예약 가능 시간과 인기 테마 조회는 "결국 Reservation 데이터에 의존적"이라는 이유로 예약 쪽 경로와 `ReservationController`에 두었다([PR #341 본문](https://github.com/woowacourse/spring-roomescape-member/pull/341)). 백호는 "루디의 엔드포인트 설계 기준은 무엇인가요?"라고 물으며 도메인 의존 관계를 엔드포인트에 드러낼 이유가 있는지 되물었다([r3195844686](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3195844686)). 코드를 쓸 때 기준을 정하지 않았고, 그 인터페이스는 설계한 내 입장에서만 납득되는 모양이었다고 답했다([r3200126706](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3200126706)). 최종 API는 `GET /themes/popular?period=&limit=`, `GET /themes/{themeId}/times/available?date=`, 관리자 기능은 `/admin/**`로 나눴다(README API 명세).
- 미션에서: 토론에서 그룹의 "좋은 API" 정의를 만들었다. 클라이언트 관점에서 핵심 리소스를 파악할 수 있고, 오해의 소지가 없이 일관되며, 사용자가 명확하다(`/api/admin/**`, `/api/**`). 사이클1을 마친 뒤에는 이 규칙들 중 두 개(리소스 식별 기준, 좋은 API 정의)만 남겼다. 너무 당연한 규칙은 다시 들여다보지 않게 되니, 지금 의식적으로 연습해야 하는 규칙만 남겼다. "좋은 API"에 대한 생각은 토론 첫날과 같았지만, 미션 중에는 객체 설계에 집중하느라 토론에서 정한 규칙을 코드에 적용하지 못했다. 이 사실은 리뷰와 토론조 활동을 거치며 알았다.
- 미션에서: "좋은 API"가 무엇인지 막연하게 묻는 대신, 좋다는 기준부터 내 말로 정하라는 것이 구구의 피드백이었다. 리뷰어에게 "실무에서는요?"라고 묻는 대신 "나는 이렇게 생각해서 이렇게 설계했는데 기대한 결과가 나올까?"로 질문을 바꿔 보라는 말도 함께 들었다.

### 5. 코드는 찾기 쉬운 곳에 둔다: 컨트롤러, 리포지토리, 패키지

클래스를 나누고 엔드포인트를 구분하는 이유는 여러 개발자가 쉽게 협업하기 위해서다. 그래서 기능의 위치는 "다른 개발자가 어디부터 찾아볼까"로 정한다. 기능 하나를 위해 컨트롤러를 새로 만드는 것은 과하지만, 가장 비슷한 기능을 하는 곳에는 두어야 한다. 의존 관계는 계층을 옮겨도 사라지지 않으니, 어디에 두어야 가장 읽기 쉽고 고치기 쉬운지를 본다.

- 미션에서: 페어는 컨트롤러가 자기 리소스 CRUD만 다루고 여러 도메인을 쓰는 기능은 조합형 컨트롤러로 빼자는 입장이었다. 나는 `ReservationReservationTimeController` 같은 클래스가 계속 생기는 것은 YAGNI에 어긋난다며 예약 쪽에 두자고 페어를 설득했다([PR #341 본문](https://github.com/woowacourse/spring-roomescape-member/pull/341)). 백호는 조합형 컨트롤러가 필요 없다는 데는 동의했지만, "루디가 인기 테마 조회 API를 찾고 싶으면 어떤 Controller부터 볼 것 같으세요?"라고 물었다. 인기 테마 조회는 전체 테마 조회에 조건만 붙은 기능이라 응답 형식도 같이 바뀔 가능성이 높다는 설명도 있었다([PR #341 리뷰](https://github.com/woowacourse/spring-roomescape-member/pull/341)). 인기 테마는 `ThemeController.getPopularThemes()`, 예약 가능 시간은 `ReservationTimeController.getAvailableTimes()`로 옮겼다.
- 미션에서: 리포지토리 메서드 위치는 "어떤 테이블을 기준으로 삼느냐"보다 "최종적으로 어떤 리소스를 조회하고 반환하는가"로 정했다([r3209831306](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3209831306)). 그래서 예약을 집계하더라도 `Theme`를 반환하는 `findPopularThemes()`는 `ThemeRepository`에 두었다. 백호는 예약 리포지토리에 두는 방법도 가능하다고 했지만 "루디가 스스로의 기준을 세웠으면 충분합니다!"라고 답했다([r3210022302](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3210022302)). 예약 가능 시간은 계산 자체를 비즈니스 규칙으로 다시 정의했다. `ReservationRepository.findReservedTimeIdsByDateAndThemeId()`는 예약된 시간 id만 주고, `ReservationTimeService.findAvailableTimes()`가 전체 시간에서 이를 뺀다([r3210050803](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3210050803)).
- 미션에서: 서비스가 다른 도메인의 리포지토리를 아는 것이 꺼려진 이유를 따로 정리했다. 꺼려진 것은 의존이 생기는 것인데, 도메인끼리 이미 협력하기로 되어 있다면 의존을 낮은 계층으로 옮겨 안 보이게 해도 의존은 그대로다. "예약이 있으면 시간 삭제 불가"는 비즈니스 규칙으로 읽히므로 `ReservationTimeService`가 `ReservationRepository`를 직접 쓰는 편이 더 잘 보인다.
- 미션에서: 최상위 패키지를 `reservation`, `reservationtime`, `theme`으로 나눴던 이유는 "기능이 확장될수록 관련 코드가 한 곳에 모여 있는 편이 변경 범위를 파악하기 쉽겠다"였다. 돌아보니 근거보다 추상적인 기대에 가까웠다([r3199362517](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199362517)). 백호는 패키지를 도메인으로 나누는 것은 서로 다른 도메인이라고 말하는 것과 같고, 시간 삭제 규칙처럼 서로 참조하는 순간 순환 의존이 생긴다고 했다([r3203628004](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3203628004)). 도메인을 "해결해야 할 문제"로 다시 정의하면 예약·시간·테마는 "방탈출 테마 예약 관리"라는 하나의 문제를 푼다. 그래서 controller/service/repository/domain 계층형 패키지로 되돌렸다([r3207536471](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3207536471)).

### 6. 응답 DTO로 도메인을 감춘다

도메인 객체를 그대로 응답으로 내보내면 도메인이 "어떻게 표현될지"까지 신경 쓰게 된다. 컨트롤러가 엔티티 내부를 직접 보면 비즈니스 규칙이 흩어질 수도 있다. 응답 값이 지금은 도메인 필드와 똑같더라도 응답 DTO를 따로 두는 이유는 관심사 분리와 캡슐화다.

- 미션에서: 요구한 응답이 도메인 값과 같아서 응답 DTO는 YAGNI라고 판단하고 `ReservationController`가 도메인을 그대로 반환했다. "Controller에 Domain객체가 노출되면 어떤 문제가 있을 수 있을까요?"라는 질문([r3195737218](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3195737218))을 받고 관심사 분리, 에릭 에반스 DDD의 엔티티가 특정 기술(JSON, 템플릿)에 묶이지 않아야 한다는 설명, 캡슐화를 찾아 정리했다([r3199483922](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199483922)). `ReservationResponse`, `ThemeResponse`, `ReservationTimeResponse`를 `controller/*/dto`에 만들었다.
- 미션에서: 같은 리뷰에서 201을 하드코딩하던 응답은 `ResponseEntity.created(URI)`로 바꿨고([r3199338365](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199338365)), GET 메서드를 모두 `read()`로 짓던 이름은 조회 대상이 드러나게 컨트롤러 전체에서 고쳤다([r3199945494](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199945494)).

### 7. Tell, Don't Ask: 판단은 상태를 가진 객체에게 묻는다

객체의 상태로 판단할 수 있는 규칙은 그 객체가 직접 판단하게 한다. 서비스가 도메인의 값을 꺼내 비교하면 도메인은 값만 들고 있는 객체가 되고, 같은 계산이 여러 곳에 흩어진다. 사이클2 첫 리뷰에서 백호는 질문에 답하기 전에 "객체에게 책임이 적절하게 부여되었는지를 먼저 고민해주세요"라고 했다([PR #456 리뷰](https://github.com/woowacourse/spring-roomescape-member/pull/456)). 고칠 일이 생겼을 때 한 곳만 고치면 되게 하라는 말도 함께였다.

- 미션에서: `ReservationService`가 예약 날짜와 시간을 꺼내 현재 시각과 비교하고 있었다. "Reservation에게 물어보면 좋을 것 같아요"라는 리뷰([r3241623529](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241623529))를 받고 `Reservation.isPastAt(LocalDateTime)`를 만들었다. 현재 시각은 `ReservationValidator`가 `LocalDateTime.now()`로 넘긴다([r3252385326](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3252385326)). 백호는 현재 시간에 대한 책임을 `Reservation` 밖으로 꺼내 테스트하기 쉬워졌다고 짚었다([r3266318751](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266318751)). `MemoryReservationRepository`에서 이름을 꺼내 비교하던 코드도 `Reservation.hasName()`으로 옮겼다([r3252387433](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3252387433)).
- 미션에서: 백호가 `ValidationUtil`을 제안했지만([r3241636648](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241636648)), 중복을 먼저 나눠 보니 도메인 검증, 파라미터 파싱, 예외 변환이 섞여 있었다. 유틸 하나로 묶지 않고 예약 검증만 `ReservationValidator`로 먼저 뺐다([r3252367628](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3252367628)).
- 미션에서: `ReservationPageController`가 요청 처리에 더해 파라미터 파싱과 화면 모델 조립까지 맡고 있었다([r3241614390](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241614390)). 파싱은 `ReservationPageRequestParser`, 모델 조립은 `ReservationPageModelAssembler`로 나눠 컨트롤러에는 요청 흐름만 남겼다([r3255952686](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3255952686)).

### 8. 요구사항을 다시 읽는다

설계가 막히거나 리뷰에서 "왜?"라는 질문을 받으면, 내 가정을 적어 보고 요구사항 원문과 맞춰 본다. 놓친 문장 하나가 도메인 관계를 바꾸기도 하고, 문구를 글자 그대로 읽으면 코드가 과해지기도 한다.

- 미션에서: 처음에는 `ReservationTime`이 `Theme`을 가졌다. 테마마다 운영 시간이 다를 수 있다고 가정했기 때문이다. 백호가 "ReservationTime이 왜 Theme을 가지고 있어야할까요?"라고 물었고([r3198250678](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3198250678)), 요구사항을 다시 읽다가 "모든 테마의 시작 시간과 소요 시간은 동일하다고 가정한다"를 놓친 것을 찾았다([r3199173606](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199173606)). 시간과 테마를 각각 독립된 정보로 두고, `reservation` 테이블이 `theme_id`, `time_id` 외래키와 `UNIQUE (date, theme_id, time_id)`를 갖게 바꿨다.
- 미션에서: 이어서 예약은 시간과 테마 없이는 의미가 없으니 자체 생명주기가 없다고 답했다. 백호는 "의존 관계와 생명주기는 다르다고 생각해요"라고 했다([r3203503337](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3203503337)). 생명주기가 같으려면 예약이 생길 때 시간과 테마도 같이 생기고 지워질 때 같이 지워져야 한다. 예약도 생성·조회·취소 흐름을 따로 가지므로 세 객체 모두 자기 생명주기가 있다([r3206985624](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3206985624)).
- 미션에서: 사이클2의 "500이 사용자에게 노출되지 않도록 한다"를 글자 그대로 읽고 모든 예외를 잡으려 했다(2번 참고). 다시 읽어 보니 정책 위반이나 잘못된 요청 때문에 난 예외를 500으로 뭉뚱그리지 말라는 뜻이었다. 500 코드 자체가 보이면 안 된다는 뜻은 아니었다. `cycle2.md`의 해당 항목에 취소선을 긋고 "사용자에게 의미 있는 형태로 전달해야 하는 경우를 500으로 뭉뚱그리지 않도록 한다"로 고쳐 적었다. "브라우저에서 사용자에게 의미 있는 메시지"의 사용자도 백엔드에게는 프론트, 프론트에게는 실제 사용자로 나눠 읽었다.

## 다시 볼 것

- Repository의 예외 변환은 지웠지만 `GlobalExceptionHandler`는 여전히 `DataIntegrityViolationException`을 409(`DATA_CONFLICT`)로 응답한다. 선행 검증을 통과한 뒤에 나는 DB 제약 위반을 409로 볼지 500으로 볼지 정리하지 못했다.
- 예약자 이름 길이를 DTO(`@Size(max = 9)`), `ReservationValidator`, `Reservation` 세 곳에서 검사한다. 입력 검증은 앞단에서, 도메인은 불변식만 지킨다는 기준에 비추어 어디까지가 필요한 중복인지 답을 내지 못했다.
- 공통 에러 응답에 Spring의 `ProblemDetail`(RFC 9457)을 도입할 필요가 있는지는 `cycle2.md`에 질문으로만 남겼다.
- 미뤄 둔 요청·예외 흐름 학습: DispatcherServlet부터 `@RequestBody` 역직렬화, `@Valid` 검증, `@ExceptionHandler` 선택 순서까지. 백호는 디버깅할 수 있을 정도면 충분하다고 했다.
