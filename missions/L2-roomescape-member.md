# 방탈출 사용자 예약 (레벨2)

- PR: [사이클1](https://github.com/woowacourse/spring-roomescape-member/pull/341) · [사이클2](https://github.com/woowacourse/spring-roomescape-member/pull/456) / 최종 코드: [step2](https://github.com/Seonwu-K/spring-roomescape-member/tree/step2)
- 핵심 질문: 사용자가 이 응답을 받으면 다음에 무엇을 할 수 있는가?

## 1. 에러 응답은 누가 읽는가
상태 코드는 클라이언트의 1차 분기, `code`는 세부 분기, `message`는 사용자용으로 나눴다. 서버가 코드로 알려 줄 것은 중복 예약, 사용 중인 시간, 없는 리소스처럼 서버에 물어봐야만 아는 상황이다. 빈값, 길이, 형식은 프론트에서 먼저 막는다. ErrorCode에는 클라이언트가 다르게 처리해야 하는 것만 남긴다.
- 코드: `{code, status, message}` 형식, ErrorCode 15개, 입력 오류는 `INVALID_INPUT` 하나
- 링크: [ErrorCode를 만든 이유](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263259000) · [프론트 검증](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3246551170) · [에러 처리 규칙](https://github.com/Seonwu-K/spring-roomescape-member/blob/step2/cycle2.md)

## 2. 예외는 어디서 던지고 어디서 바꾸는가
도메인은 자바 표준 예외만 던지고, API 에러 코드는 표현 계층이 붙인다. 요청 형식은 Bean Validation으로 앞단에서 막고, 응답 형식으로 바꾸는 일은 `@RestControllerAdvice` 한 곳에서 한다. 이미 검증을 통과한 뒤에 나는 예외까지 잡으려 하지 않고, 500으로 두되 로그를 남긴다.
- 코드: `Reservation`은 `IllegalArgumentException`만 던짐, 검증 메시지는 DTO의 `@NotBlank`, `@Size`로
- 링크: [도메인이 응답 구조를 모르게](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263772971) · [모든 예외를 잡지 않기](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3271456160)

## 3. Repository에서 비즈니스 예외를 판단하지 않는다
DB 예외가 났다고 항상 특정 비즈니스 상황이라고 볼 수 없다. 유니크 제약이 하나만 더 생겨도 같은 예외가 다른 이유로 난다. 비즈니스 규칙은 서비스에서 `exists...`로 먼저 확인하고, 그 뒤에 나는 DB 예외는 서버 에러로 둔다.
- 코드: `DataIntegrityViolationException` → `RESERVATION_DUPLICATED` 변환 삭제, 시간·테마 삭제 전 `existsByTimeId()`, `existsByThemeId()` 확인
- 링크: [변환 코드 삭제](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263208404) · [삭제 전 확인](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3207412096)

## 4. 엔드포인트는 클라이언트 기준으로
URI는 객체 사이의 의존 관계가 아니라 클라이언트가 필요한 자원을 기준으로 짓는다. 객체 설계와 API 설계는 기준이 다르다. 한 번 공개한 API는 바꾸기 어렵다.
- 코드: `GET /themes/popular`, `GET /themes/{themeId}/times/available`, 관리자 기능은 `/admin/**`
- 링크: [엔드포인트 설계 기준](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3200126706)

## 5. 코드는 찾는 사람 기준으로 둔다
기능은 다른 개발자가 먼저 찾아볼 곳에 둔다. 리포지토리 메서드는 최종적으로 어떤 리소스를 반환하는지로 위치를 정한다. 의존은 계층을 옮겨도 사라지지 않으니 숨기지 않는다. 예약, 시간, 테마는 하나의 문제를 풀기 때문에 패키지는 계층형으로 되돌렸다.
- 코드: `ThemeController.getPopularThemes()`, `ThemeRepository.findPopularThemes()`
- 링크: [리포지토리 메서드 위치](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3209831306) · [패키지 구조](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3207536471)

## 6. 응답 DTO
응답 값이 지금은 도메인과 같아도 응답 DTO를 둔다. 도메인이 JSON 같은 표현 방식에 묶이지 않게 하려는 것이다.
- 코드: `ReservationResponse`, `ThemeResponse`, `ReservationTimeResponse`
- 링크: [도메인 노출 문제](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199483922)

## 7. Tell, Don't Ask
객체의 상태로 판단할 수 있는 규칙은 그 객체가 판단한다. 현재 시각은 밖에서 넘겨 테스트하기 쉽게 한다. 중복 코드를 유틸 하나로 묶기 전에 성격별로 먼저 나눈다.
- 코드: `Reservation.isPastAt(LocalDateTime)`, `Reservation.hasName()`, `ReservationValidator`
- 링크: [isPastAt](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3252385326) · [ValidationUtil 대신 Validator](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3252367628)

## 8. 요구사항을 다시 읽는다
막히면 내 가정을 적고 요구사항 원문과 맞춰 본다. 놓친 문장("모든 테마의 시작 시간과 소요 시간은 같다")을 찾아 시간과 테마를 독립된 정보로 두었다. "500 노출 금지"는 의미 있는 오류를 500으로 뭉뚱그리지 말라는 뜻으로 다시 읽었다. 의존 관계와 생명주기는 다르다.
- 링크: [시간과 테마의 관계](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3199173606) · [생명주기](https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3206985624)

## 다시 볼 것
- `GlobalExceptionHandler`가 `DataIntegrityViolationException`을 409로 응답한다. 선행 검증 뒤의 DB 제약 위반은 409인가 500인가
- 이름 길이를 DTO, `ReservationValidator`, `Reservation` 세 곳에서 검사한다. 어디까지가 필요한 중복인가
- `ProblemDetail`(RFC 9457) 도입 여부
- DispatcherServlet부터 `@ExceptionHandler` 선택까지 요청·예외 흐름
