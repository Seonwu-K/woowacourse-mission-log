# 방탈출 사용자 예약 (레벨2)
- 기간: 사이클1 2026-05-06 ~ 2026-05-08 / 사이클2 2026-05-14 ~ 2026-05-20 (PR 생성일 ~ 머지일, UTC 기준)
- PR: 사이클1 (테마 + 사용자 예약) https://github.com/woowacourse/spring-roomescape-member/pull/341 / 사이클2 (예약 변경/취소와 에러 처리) https://github.com/woowacourse/spring-roomescape-member/pull/456
- 리뷰어: 백호 (Arachneee) / 페어: 사이클1 PR 본문에 페어와 설계 의견이 부딪혔고 내가 설득했다는 내용은 있으나 이름은 PR 자료에 없음 (확인 필요). 두 사이클 모두 "이전 미션의 내 코드에서 시작"에 체크했다.

## 구현 요약
- 사이클1 (커밋 26, 변경 파일 50, +3803 -13)
  - 테마(이름, 설명, 썸네일 URL) 도메인 추가, 관리자 테마 추가·삭제·조회
  - 사용자: 날짜와 테마를 고르면 예약 가능한 시간 목록을 보여 주고, 그 시간으로 예약
  - 인기 테마: 최근 기간(`period`) 동안 예약이 많은 테마 상위 `limit`개 (`GET /themes/popular`)
  - JSON API 컨트롤러와 Thymeleaf 페이지 컨트롤러를 따로 두었다.
  - 최종본: 응답 DTO(`ReservationResponse` 등), `ResponseEntity.created(URI)`, 계층형 최상위 패키지(controller/service/repository/domain), Service 테스트 3종 추가
- 사이클2 (커밋 39, 변경 파일 48, +2590 -152)
  - 정책: 지난 날짜·시간 예약 거부, 같은 날짜+시간+테마 중복 거부, 예약이 있는 시간·테마 삭제 거부, 입력값 검증
  - 에러 응답: `{code, status, message}` 형식, 400/404/409 구분, `GlobalExceptionHandler`, `ApiException` 하위 `InvalidInputException`·`ResourceNotFoundException`·`ConflictException`, `ErrorCode` enum
  - 이름으로 내 예약 조회, 내 예약 취소, 내 예약 날짜·시간 변경 (페이지)
  - `ReservationValidator`, `ReservationPageRequestParser`, `ReservationPageModelAssembler` 분리, Bean Validation 도입, 500 응답 전 예외 로그

## 코드 특징과 설계 선택
- [사이클1] 예약 가능 시간·인기 테마 조회를 처음에는 `ReservationController`/`ReservationService`에 두었다. PR 본문 이유: 두 기능 모두 "결국 Reservation 데이터에 의존적"이고, 기능마다 조합형 컨트롤러를 만들면 "과한 분리이자 오버엔지니어링이고 YAGNI에 가까워지는 선택"이라고 보았다. 페어는 컨트롤러를 "퓨어하게" 두자는 입장이었다.
  - 리뷰 후 최종본: 인기 테마는 `ThemeController`(`/themes/popular`)와 `ThemeRepository.findPopularThemes()`, 예약 가능 시간은 `ReservationTimeController`(`/themes/{themeId}/times/available`)로 옮겼다.
- [사이클1] 예약 가능 시간: `ReservationRepository`는 해당 날짜·테마에 예약된 시간 ID만 주고, `ReservationTimeService`가 전체 시간에서 이를 빼서 계산한다. "이미 예약된 시간을 제외하고 사용자에게 예약 가능한 시간만 제공한다"는 비즈니스 규칙을 서비스에서 드러내려는 선택이었다.
- [사이클1] 책임 위치 기준: "어떤 테이블을 기준으로 삼느냐"보다 "최종적으로 어떤 리소스를 조회하고 반환하는가"를 기준으로 Repository 메서드 위치를 정했다.
- [사이클1] 처음에는 `ReservationTime`이 `Theme`을 가졌다(테마별 운영 시간이 다를 수 있다고 가정). 요구사항 "모든 테마의 시작 시간과 소요 시간은 동일하다고 가정한다"를 놓친 것을 확인하고 시간을 독립 정보로 바꿨다.
- [사이클1] 패키지를 도메인별로 나눴다가 계층형으로 되돌렸다. 처음 이유는 "기능이 확장될수록 관련 코드가 한 곳에 모여 있는 편이 변경 범위를 파악하기 쉽겠다"였고, 돌아보며 "추상적인 기대에 가까웠던 것 같습니다"라고 적었다.
- [사이클1] 응답 DTO: 처음에는 요구 응답이 도메인 값과 같아서 별도 DTO가 YAGNI라고 판단했다. 리뷰 후 조사해 응답 DTO를 분리했다.
- [사이클2] 에러 응답 기준(PR 본문): 백엔드는 프론트가 분기할 수 있을 정도의 코드로 전달하고, 사용자 메시지는 프론트/뷰가 `code`를 기준으로 다시 구성한다.
- [사이클2] 예외 클래스는 공통 `exception` 패키지에 두었다. "복잡해져서 분리가 필요한 시점이 오면 그때 가서 분리하겠다"는 판단이었고, 백호도 "지금 수준에서는 공통으로 두는게 적절하다"고 답했다.
- [사이클2] 에러 코드: 문자열 리터럴 → 여러 계층이 공유하는 코드만 enum, 로컬 값은 상수로 정리 → 리뷰 후 "클라이언트 측에서 다르게 처리해야 하는 코드"만 남기고 입력 오류는 `INVALID_INPUT`으로 압축. 최종 enum은 15개다.
- [사이클2] 도메인(`Reservation` 등)은 자바 표준 예외(`IllegalArgumentException`)만 던지고, API용 커스텀 예외는 호출하는 쪽에서 쓴다.
- [사이클2] 과거 예약 판단은 `Reservation.isPastAt(LocalDateTime)`이 하고, 현재 시각은 `ReservationValidator`가 넘긴다. 이름 비교는 `Reservation.hasName()`.
- [사이클2] Repository에서 DB 예외를 잡아 비즈니스 예외로 바꾸던 코드를 모두 지우고, 중복 판단은 서비스의 선행 검증(`exists...`)에만 맡겼다.

## 학습하고 다룬 내용
- README "API 설계 룰"(사이클1): 리소스 식별 기준, 관리자/사용자 API 분리 기준(`/api/admin/**`, `/api/**`), "우리 그룹의 '좋은 API' 정의", 서버·클라이언트 책임 기준.
- `cycle2.md`(사이클2): 단계별 기능 메모, API·엔드포인트·에러 처리 설계 규칙, "의문사항과 내 생각 기록", "이번 사이클에서 가장 효과를 많이 본 규칙".
  - "500 노출 금지" 요구사항을 다시 해석했다: 정책·잘못된 접근에 의한 예외를 500으로 뭉뚱그리지 말라는 뜻이지 "500 코드가 아예 보이면 안된다는 의미는 아닌 것으로 보인다". 요구사항 문구도 취소선으로 고쳐 두었다 (고친 시점은 확인 필요).
- 응답 DTO 분리 근거: 관심사 분리, 에릭 에반스 DDD의 "엔티티가 특정 기술에 종속되지 않아야 한다"는 설명, 캡슐화.
- 도메인의 의미: "문제를 해결하기 위한 비즈니스 영역". 예약·시간·테마는 하나의 문제를 푸는 같은 도메인이라고 다시 정의했다.
- 생명주기와 의존 관계의 차이 (백호 설명으로 정리).
- Tell, Don't Ask: 날짜 비교와 이름 비교를 `Reservation`에게 묻도록 옮겼다.
- 스프링 예외 처리: Bean Validation 메타데이터, `MethodArgumentNotValidException`이 `BindException`을 상속한다는 점, `HttpMessageNotReadableException`의 원인을 `InvalidFormatException`으로 받아 `targetType`으로 구분, `String.format`으로 누락 파라미터 메시지 일반화, 500 응답 전 로깅.
- 학습 범위: 사이클2 PR 본문에서 "당장 필요한 부분만 짧게 찾아보고 다시 코드로 돌아오는 식"으로 진행했고, 요청·예외 흐름 학습은 메모만 하고 미뤘다고 적었다. 백호는 "지금은 프레임워크를 어떻게 사용해야하는지에 더 초점"을 두고 "디버깅할 수 있을 정도면 충분"하다고 답했다.

## 리뷰에서 얻은 인사이트
1. [사이클1] 컨트롤러 배치: 단순하게, 찾기 쉬운 곳에
   - 리뷰어(05-07 리뷰 본문): "좀 더 단순하게 생각해보면 좋을 것 같아요. 루디가 인기 테마 조회 API를 찾고 싶으면 어떤 Controller부터 볼 것 같으세요?" 클래스와 엔드포인트를 나누는 이유는 "여러 개발자들이 쉽게 협업하기 위함"이라고 했다.
   - 반영: 인기 테마는 테마 쪽, 예약 가능 시간은 시간 쪽 컨트롤러로 옮겼다.
   - 배운 점: 설계 기준을 "도메인 의존 관계"가 아니라 "다른 개발자가 예측할 수 있는 위치"에서도 봐야 한다.
   - https://github.com/woowacourse/spring-roomescape-member/pull/341 (리뷰 본문, 인라인 링크 없음)
2. [사이클1] 엔드포인트 설계 기준
   - 리뷰어(05-06): "루디의 엔드포인트 설계 기준은 무엇인가요?" "엔드포인트는 왜 사용하는 것일까요?" "API 엔드포인트에 도메인의 의존관계를 노출해야할까요?"
   - 내 답변(05-07): "솔직하게 말씀드리면 해당 코드 작성 당시 엔드포인트 설계 기준을 명확히 하지는 못하였으며" 빠른 구현을 우선했다고 인정했다. "현재 인터페이스는 설계를 하는 제 입장에서만 납득이 될 뿐 클라이언트가 이해하기 좋은 인터페이스는 아닌 것 같습니다."
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3195844686
3. [사이클1] 도메인 객체를 응답으로 노출
   - 리뷰어(05-06): "Controller에 Domain객체가 노출되면 어떤 문제가 있을 수 있을까요?"
   - 내 답변(05-07): 처음엔 YAGNI라고 판단했지만 조사 후 "응답 DTO는 별도로 구성하는 것이 Entity와 Controller의 본질적 의미를 지키면서 각 개념을 의도대로 사용하는 방식"이라고 정리하고 DTO를 만들었다.
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3195737218
4. [사이클1] 메서드 이름
   - 리뷰어(05-06): "GET 이라고 모든 메소드의 이름이 read일 필요는 없을 것 같아요."
   - 내 답변(05-07): "read뿐 아니라 컨트롤러 메서드 전반적으로 네이밍을 의도를 드러낼 수 있도록 수정하여 적용해보았습니다" (지적받은 곳 외에도 반영)
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3195749251
5. [사이클1] 요구사항 재확인: 시간은 테마의 하위 개념이 아니다
   - 리뷰어(05-07): "ReservationTime이 왜 Theme을 가지고 있어야할까요?"
   - 내 답변(05-07): 설계 당시 가정을 나열하고, 놓친 요구사항을 다시 읽은 뒤 시간을 독립 정보로 재정의했다.
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3198250678
6. [사이클1] 생명주기와 의존 관계
   - 리뷰어(05-07): "의존 관계와 생명주기는 다르다고 생각해요." → 내 답변(05-08): "의존 관계와 생명주기를 혼동한 것 같습니다"
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3198223885
7. [사이클1] 패키지를 도메인별로 나누는 의미
   - 리뷰어(05-07): "패지키를 도메인 기준으로 분리한다는 의미는 서로 다른 도메인이라고 말하는 것과 같다고 생각해요." 순환 의존 예시를 들었다.
   - 내 답변(05-08): 현재 단계에서 도메인 기준 분리는 오버엔지니어링으로 보고 계층형 패키지로 정리했다.
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3196021057
8. [사이클1] 내 기준을 세우고 설명하기
   - 리뷰어(05-07)는 `findAvailableTimes`가 `ReservationRepository`에 있는 편이 더 자연스럽다고 했다. 나는(05-08) 처음엔 반환 대상(`ReservationTime`) 기준으로 시간 쪽 Repository에 두었다고 설명한 뒤, 이 기능을 비즈니스 규칙으로 다시 보고 `ReservationRepository`는 예약된 시간 ID만 주고 `ReservationTimeService`가 계산하도록 바꿨다. 리뷰어: "비즈니스 규칙을 다루는 서비스 계층에서 명시적으로 드러내는 판단 좋아요 👍"
   - 인기 테마 위치도 내 기준을 설명하고 의견을 물었고, 리뷰어는 "루디가 스스로의 기준을 세웠으면 충분합니다! 👍"라고 답했다.
   - https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3203660072 / https://github.com/woowacourse/spring-roomescape-member/pull/341#discussion_r3198222496
9. [사이클1] 500 에러 가능성과 테스트
   - 예약이 있는 시간·테마 삭제 시 500이 날 수 있다는 지적에 서비스에서 먼저 확인하도록 고쳤고(r3203649785, r3203665383), API 테스트가 size만 보던 것을 응답 내용까지 확인하도록 고쳤다(r3203682242). Service 테스트 추가 요청도 반영했다.
10. [사이클2] 첫 리뷰: 질문보다 기본기 먼저
    - 리뷰어(05-14 리뷰 본문): "지금 고민할 단계가 아닌 것 같아요. 기본적으로 읽기 좋은 코드인지 객체에게 책임이 적절하게 부여되었는지를 먼저 고민해주세요. 나중에 수정 사항이 발생했을 때 어떻게 하면 한 곳만 수정할 수 있을지 고민해주세요."
    - 반영: 페이지 컨트롤러 책임 분리(리뷰어 "확실히 단순해졌네요 👍"), 날짜·이름 판단을 `Reservation`에게 이동, `ReservationValidator` 분리.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456 (리뷰 본문) / https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241614390
11. [사이클2] ErrorCode를 만든 이유
    - 리뷰어(05-18): "루디가 ErrorCode라는 개념을 만든 이유는 무엇인가요?" 세세한 코드는 클라이언트에게도 도움이 안 되고 복잡도만 높인다며, 분기가 필요한 경우만 남기라고 했다.
    - 내 답변(05-19): "이를 클라이언트 개발자가 볼 것인지, 백엔드 개발자끼리 볼 것인지 명확히 하지 못하여서 생긴 문제인 것 같습니다." 유지할 코드(클라이언트가 다르게 처리해야 하는 것)와 압축할 코드(입력 오류)로 나눴다.
    - 배운 점: 개념을 도입하기 전에 그것이 누구를 위한 것인지 먼저 정해야 한다.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260669844
12. [사이클2] 프론트에서 막을 수 있는 오류
    - 리뷰어(05-14): "서버를 통해서만 알 수 있는 상황만 에러로 핸들링하면 좋을 것 같아요."
    - 내 답변(05-15): 백엔드 예외에만 집중하다가 프론트가 서버 응답에 과하게 의존하게 됐다고 보고, 빈값·길이·형식은 프론트에서 먼저 처리하도록 정리했다고 답했다.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3242334518
13. [사이클2] 데이터 접근 계층에서 비즈니스 예외 판단 금지
    - 리뷰어(05-14): "DataIntegrityViolationException이 발생하면 항상 RESERVATION_DUPLICATED인 것이 보장될까요?" → 서비스로 옮기고 `DuplicateKeyException`만 잡도록 좁혔으나, 리뷰어(05-18)는 이미 선행 검증이 있으니 catch하지 말고 "서버에러로 봐야할 것 같아요"라고 했다. 내 답변(05-19): 변환 처리를 제거했다.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3241424623
14. [사이클2] 도메인은 에러 응답 구조를 모른다
    - 리뷰어(05-18): "도메인이 에러 응답 구조를 알아야할 필요가 전혀 없다고 생각합니다." → 내 답변(05-19): "생각을 못해본 부분이네요..!" 도메인은 표준 예외만 던지도록 수정했다.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3260685476
15. [사이클2] 모든 예외를 잡을 필요는 없다
    - 리뷰어(05-19): "모든 예외를 잡아야 한다고 생각하지 않으셔도 됩니다!" → 내 답변(05-20): "미션 요구사항에서 500 예외를 노출하지 않는다는 문항을 의식하다 보니, 예외 상황은 가능한 한 모두 잡아서 처리해야 한다고 생각했던 것 같습니다." try-catch를 제거했다.
    - https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3266314157
16. [사이클2] 리뷰어 제안을 그대로 따르지 않은 지점
    - `ValidationUtil` 제안에 대해 중복의 성격(도메인 검증, 파라미터 파싱, 예외 변환이 섞임)을 먼저 나눠 보고 `ReservationValidator`로 분리했다(r3241636648).
    - 에러 코드 enum은 다른 크루들의 부정적 의견도 듣고, 여러 계층이 공유하는 코드에 한해 타입 안전성이 더 크다고 판단했다(r3241651108). 리뷰어는 마지막에 "이정도 수준에서는 공통 에러코드로 관리해도 괜찮을 것 같아요"라고 했다.

## 남은 질문
- 최종 `GlobalExceptionHandler`는 `DataIntegrityViolationException`을 409(`DATA_CONFLICT`)로 응답한다. `DuplicateKeyException`은 서버 에러로 보라는 리뷰(r3260544362)와 어떻게 맞춰 생각했는지 확인 필요.
- README "Cycle2 에러 응답 명세"의 코드 예시(`RESERVATION_NAME_TOO_LONG`, `INVALID_DATE_FORMAT` 등)가 압축 후 최종 `ErrorCode` enum과 다르다. 문서 갱신 여부 확인 필요.
- 입력 검증이 DTO(Bean Validation), `ReservationValidator`, 도메인 세 곳에 나뉘어 있다. 리뷰어가 말한 "입력에 대한 예외는 앞단인 Controller에서" 처리하는 기준과 비교해 중복인지 확인 필요.
- 사이클2 PR 본문에서 미룬 요청·예외 흐름 학습(MVC 요청 처리, 검증 순서, `@RestControllerAdvice` 처리 기준 등)은 이후에 했는지 PR 자료로는 알 수 없다.
- 프론트 검증을 강화했다는 답변(05-15)의 실제 템플릿 변경 범위는 diff에서 따로 확인하지 않았다 (확인 필요).
