# 방탈출 예약 대기 (레벨2)
- 기간: 사이클1 2026-05-28 ~ 2026-06-06 / 사이클2 2026-06-08 ~ 2026-06-14 / JPA 2026-06-18 생성, 미머지(open) (PR 생성일 ~ 머지일, UTC 기준)
- PR: 사이클1 (예약 대기) https://github.com/woowacourse/spring-roomescape-waiting/pull/370 / 사이클2 (예약 대기 승인) https://github.com/woowacourse/spring-roomescape-waiting/pull/511 / JPA 전환 https://github.com/woowacourse/spring-roomescape-waiting/pull/576
- 포크 저장소: https://github.com/Seonwu-K/spring-roomescape-waiting (브랜치 main, step2, jpa-mission. #370과 #511의 head는 step2, #576의 head는 jpa-mission)
- 리뷰어: 아루 (donghoony), #370과 #511 모두. #576은 리뷰 기록 없음 / 페어: PR 본문과 답글에 "페어" 언급이 3번 있으나 이름은 나오지 않음 (확인 필요)
  - 페어 언급 1: DB 접근을 두 번보다 한 번으로 줄이는 게 비용 차이가 크다는 페어 의견을 반영해 히스토리 조회를 UNION 쿼리 하나로 설계 (#370 본문)
  - 페어 언급 2: 더블 클릭, 동시 신청은 사이클2 내용이니 미리 다룰 필요가 없다는 페어 의견을 수용해 README에만 적음 (#370 본문)
  - 페어 언급 3: 삭제 대상이 없을 때 예외를 던질지 페어와 함께 고민했다 (#370 답글, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328032490)

## 구현 요약
- 사이클1 (커밋 46, 변경 파일 96, +8658 -18. 베이스 브랜치 기준 diff에 README와 기존 도메인까지 신규 파일로 잡혀 있어 이전 미션 코드가 포함된 수치)
  - 이미 예약이 있는 날짜/테마/시간에만 대기 신청. 예약이 가능한 시간은 기존 예약 생성 흐름을 쓴다
  - 대기는 예약을 참조하는 별도 `reservation_waiting` 테이블에 저장, `UNIQUE (reservation_id, name)`으로 같은 이름 중복 대기 방지
  - 대기 순번: 요청 시각 순, 같은 시각이면 id 순. 순번은 저장하지 않고 조회할 때 계산
  - 이름 기준으로 내 예약과 대기를 함께 조회, 대기 취소, 화면에서 예약/대기 신청 분기
  - 머지 시점 구조: `ReservationName` 값 객체, `ReservationWaitingLine`(순번 계산 도메인), `ReservationSlot`(record), `Reservation.createdAt`, `ReservationRepository`는 `findAll`, `findById`, `findBySlot`, `save`, `delete` 5개 메서드
- 사이클2 (커밋 50, 변경 파일 76, +3228 -612)
  - `reservation_slot` 테이블 도입. `reservation`(UNIQUE slot_id)과 `reservation_waiting`(UNIQUE slot_id, name)이 모두 `slot_id`를 참조
  - 예약 취소 시 첫 대기 자동 승격: 기존 예약 삭제 → 같은 슬롯에 새 예약 생성 → 승격된 대기 삭제, 하나의 트랜잭션
  - 관리자 슬롯 오픈 API와 페이지 추가 (`ReservationSlotService.open`)
  - 동시 예약 생성, 같은 이름 동시 대기, 다른 이름 동시 대기를 `ExecutorService`와 `CountDownLatch`로 검증하는 테스트 3개

## 코드 특징과 설계 선택
- 예약과 대기를 한 테이블(status 컬럼)이 아니라 별도 테이블로 나눴다. 이유는 PR 본문에 "예약 데이터는 대기 요청 시간을 필요로 하지 않는데도 빈 컬럼을 계속 가지게 되는 점이 어색"하고 생명주기와 의미가 다르다고 적었다.
- 삭제 대상이 없을 때 예외를 던졌다. 아루가 "이미 목표를 달성한 것 아닐까요?"라고 물었지만, '있던 데이터를 삭제한 것'과 '처음부터 없던 것'을 구분해야 한다며 정책 선택으로 유지한다고 답했다.
- 대기 순번 규칙의 위치가 바뀌었다: SQL 서브쿼리(사이클1 제출) → `ReservationWaitingLine` 도메인(사이클1 리뷰 반영) → 사이클2에서 SQL `ORDER BY`와 도메인 정렬 중복 제거, `first()`와 0 기반 `indexOf()`(OptionalInt)만 도메인에 두고 화면용 +1은 `MyWaitingLines`에서 처리.
- Repository를 컬렉션처럼 쓰려고 했다. 사이클1 머지 시점에는 메서드를 5개로 줄였고, `ReservationTimeService`는 `reservationRepository.findAll()`을 가져와 메모리에서 필터링했다. 사이클2에서 전체 조회와 N+1을 지적받고 `findByDateAndTheme`, `existsByTime`을 추가했다. "예약 가능한 슬롯" 판단은 Repository가 아니라 서비스에 두었다.
- DB 무결성 예외는 Repository가 `PersistenceConflictException`으로 감싸고, 서비스가 `ConflictException`(409)으로 바꾼다. 에러 응답은 code, status, message 세 필드.
- 동시성: 예약 생성과 대기 신청은 UNIQUE 제약으로 막고, 비관적 락은 도입하지 않았다. 이유는 성능을 일부 포기하는 트레이드오프가 있고 "예약의 취소와 대기의 변경이 겹치는 상황은 적다"는 판단 (#511 본문).
- 요청 시각은 컨트롤러 경계에서 `requestedAt`을 만들어 서비스에 넘긴다 (사이클2 리뷰 반영).
- `Reservation` 생성 경로: 저장소 복원용 생성자는 공통 불변식만, 신규 예약은 `Reservation.reserve(...)`에서 과거 슬롯 금지 정책까지 검증. 대기 승격도 `reserve` 경로를 탄다. 취소/승격 판단은 `ReservationSlotBooking`이 `ReservationCancellation` 결과를 만들고 서비스는 반영만 한다 (사이클2 최종).
- 정적 팩토리 `createNew`/`of`를 쓴 이유를 "호출부에서 null을 넘기지 않고 신규 생성 의도를 이름으로 드러내기 위해"라고 두 번 설명했지만, 사이클2에서 아루가 다시 `of`의 의미를 묻자 `ReservationSlot`은 생성자 두 개로 바꿨다.

## 학습하고 다룬 내용
- `docs/cycle2-record.md` (사이클2에서 `cycle2_experiment_record.md`로 이름 변경) "사이클2 사전학습 기록": 기능별로 함께 바뀌는 데이터, 첫 변경만 성공했을 때 상태, 사용자가 보게 되는 것을 표로 정리. 결론은 "사용자가 하나의 사건으로 보는 상태 변화는 하나의 작업 단위로 묶어야 한다".
- `docs/cycle2_record.md` "사이클2 설계 고민 기록"
  - 슬롯 테이블 도입 선택지 비교: 기존 구조 유지(대기 수 50개 미만 제한 정책을 전제로 FK 갱신 비용 감당 가능) vs 슬롯 테이블 도입(남은 대기의 참조가 흔들리지 않고, 슬롯 row 기준 락 가능)
  - 변경 비용의 원인: 도메인의 중심 개념을 "예약"에서 "슬롯"으로 옮기는 변경이기 때문 (문서 원문 표현)
  - 동시성 경계, 데드락을 피하기 위한 락 순서 규칙(`slot -> reservation -> reservation_waiting`), 롤백 테스트를 보류한 이유(자연스러운 실패 지점이 없고 Fake/Mock은 실제 롤백을 검증하지 못함)
  - N+1 쿼리를 이번 리뷰에서 처음 알게 된 과정, 트랜잭션을 바라보는 기준 변화, 요청 시각의 기준 위치
- `docs/pr-review/cycle2-pr-review-1.md`, `-2.md`: 리뷰마다 "받은 리뷰 / 판단 기준 / 해결 내용"을 적는 형식. 1차 문서 10번에는 예약 생성에 트랜잭션을 붙이지 않는다는 처음 판단이, 2차 문서 7번에는 바뀐 판단이 남아 있다.
- README에 "사이클1 머지 당시 리뷰 반영 사항 리스트"를 따로 두고 사이클2에서 반영했다.
- 테스트 기준: 토론 그룹에서 정한 "JVM 내부 로직은 단위 테스트, DB/HTTP 등 외부 의존이 포함된 부분은 통합 테스트" (#370 본문).
- 참고: #370 diff에 들어 있는 `cycle2.md`(서비스 정책, 에러 응답, API 설계 규칙)는 이전 미션의 사이클2 산출물로 보인다 (확인 필요).

## 리뷰에서 얻은 인사이트
1. Dao와 Repository의 차이
   - 리뷰어 지적: "메서드가 굉장히 많은데, 객체 입장에서 너무 많은 책임을 떠안게 된 것은 아닐까", Dao와 Repository를 어떻게 구분하는지 질문 (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327930217)
   - 내 답변 1: 이전 미션에서 조사한 결과 목적은 다르지만 도메인을 데이터 계층과 분리한다는 점에서 같은 용도로 판단했고, 스프링의 `@Repository` 코멘트도 둘을 구분하지 않는다고 이해했다 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331260167)
   - 리뷰어 반박: `@Repository` Javadoc 원문("care should be taken to understand the distinction between Data Access Object and DDD-style repositories")을 인용하며 어디서 구분하지 않는다고 봤는지 질문 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335171026). 12분 뒤 "혼동의 여지가 있었을 것 같네요"라며 보충: 스프링은 둘 다 도메인과 데이터 계층을 분리한다는 입장이지만 같은 선상이라는 뜻은 아니다, Repository는 "emulates a collection of objects", `existsByDateAndThemeIdAndTimeIdExcludingId`, `update`가 컬렉션에 왜 들어와야 하는지 책임 관점에서 보라, DDD 말고 객체지향 관점으로 보라 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335251499)
   - 내 답변 2: Repository는 DDD, Dao는 J2EE에서 온 개념이라 처음 정의된 문서를 찾아 읽었다고 과정을 설명하고, Javadoc을 '둘을 동일하게 취급한다'로 잘못 이해했다고 인정. Repository라는 이름을 고른 목적(도메인 보호)은 있었지만 "정작 컬렉션으로서 활용하진 못한 것 같습니다" (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338724233)
   - 반영: 머지 시점 `ReservationRepository`가 컬렉션 메서드 5개로 줄었고 `findBySlot`이 생겼다. 아루는 "`Slot`이라는 새로운 식별자가 등장했네요"라고 코멘트 (2026-06-06, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3366803568). 답글에서 이 변경이 Dao/Repository 논의 때문이라고 직접 연결한 문장은 없음
   - 배운 점: 출처를 읽고도 해석이 틀릴 수 있다. 이름(Repository)을 붙였으면 그 개념이 요구하는 형태(컬렉션)까지 코드에 반영해야 한다
2. 대기 순번이 SQL에 숨어 있음
   - 리뷰어 지적: 순번은 도메인 로직인데 DB에 둔 이유, 규칙이 바뀌면 어디가 변하는지, 대기의 모음을 객체로 표현할 수 없는지, 트레이드오프를 생각하는 습관 (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328014822)
   - 내 답변/반영: "'DB에 비즈니스 로직이 흘러들어가면 안될 것 같다'고 주장하고 있었지만 정작 제 코드에서는 SQL문에 비즈니스 로직이 섞여있었네요" → `ReservationWaitingLine` 추가 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331812014)
   - 이어진 대화: 아루가 "한 슬롯에 최대 몇 명이 대기할 수 있을 것으로 기대하나요?"라고 묻자 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335315965), 방탈출은 취소가 빈번하지 않으니 최대 50개 정도 제한을 걸어보겠다고 답했고 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339840573), 아루가 "너무 좋네요!"라고 답함 (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339933478)
   - 배운 점: 예상 부하는 도메인을 탐구해서 정책으로 정할 수 있고, 그 정책이 설계 선택지를 넓힌다
3. 도메인을 데이터 그릇으로만 본 문제
   - 리뷰어 지적: `requestAt`이 Time만으로 충분한가, 지난 시간대 검증은 `ReservationWaiting`이 해야 하지 않나, "Service를 최대한 얇게 유지" (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327961646). 예약의 불변식 탐구 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327970814)
   - 내 답변/반영: `LocalDateTime`으로 변경, "도메인을 주로 데이터를 담는 엔티티처럼 바라보고, 비즈니스 로직은 서비스에서 처리하는 구조로 생각했습니다" (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331314483). 처음엔 `ReservationAvailabilityPolicy`를 만들었으나 아루가 `createdAt`을 `Reservation` 필드로 두면 된다고 하자 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335142895) Policy를 없애는 방향으로 정리 (2026-06-03, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3345941804)
   - 배운 점: 판단에 필요한 정보를 이미 가진 객체가 그 규칙을 책임진다
4. 같은 규칙의 중복과 값 객체: 이름 검증이 두 서비스에 중복 → `ReservationName` 값 객체로 분리 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327905352 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3332726758). 이후 필드 타입도 `ReservationName`으로 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335549242 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3349364786), 사이클2에서 `equals`/`hashCode` 추가 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397802027 → https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409049637)
5. 빈 등록 기준: `@Component`를 단순 파서, Validator, Policy에 붙인 이유를 세 번 질문받음 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328011499, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327910289, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335541146). 기준을 "공통 사용, 외부 의존성, 테스트 대체 가능" 정도로 답했고, 아루는 컨테이너가 무엇을 제공하려고 등장했는지 고민해보라고 남김 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335304289)
6. 뷰와 도메인 분리: 서비스가 controller 계층의 `ReservationHistoryStatus`, `HistoryResponse`를 쓰고 있었음 → 서비스는 `MyHistoryResult` 반환, 변환은 controller에서 (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328015249 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3332081821)
7. Optional: `EmptyResultDataAccessException`을 잡는 대신 Repository가 `Optional<Reservation>`을 반환하도록 변경, "“조회 결과가 없을 수 있다"는 사실을 메서드 시그니처에 드러낼 수 있는 형태" (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328018431 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3332109341)
8. 요구사항 계층 판단: 삭제 쿼리에 name 조건을 넣은 이유를 질문받고, 이름 검증은 Repository가 아니라 서비스/도메인에서 하도록 수정. 아루: "`필요하네? 추가해야지~`라는 맥락으로 코드를 작성하는 것보다는 ... 어떤 계층에서 진행되어야 하지?" (https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327964271 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331332847 → https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335287924)
9. 트랜잭션 (사이클2)
   - 리뷰어 지적: 예약 생성에 트랜잭션이 불필요한가 (2026-06-09, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381873542)
   - 내 답변: 핵심 조건은 `UNIQUE(slot_id)`가 보장하고 도중에 조건이 바뀌는 유스케이스가 없어 도입하지 않았다고 이유를 먼저 설명 (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389726252)
   - 리뷰어 재질문: 다른 개발자가 로직을 추가할 때 놓칠 수 있다, 트랜잭션은 "하나의 작업을 일관된 단위로 수행하기 위한 경계" (2026-06-11, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397874610)
   - 반영: "트랜잭션을 지금까지 동시성 제어 관점에서만 생각해서" → `@Transactional` 추가 (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409048130). 기록 문서에도 기준 변화를 적었고, 아루가 Logical/Physical transaction을 공부해보라고 추천 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409845268)
10. 리뷰 반영 중 구조 비대화 (사이클2)
   - private 메서드를 경계하라는 리뷰(https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381892567)에 `ReservationCancellationService`, `ReservationFactory`를 만들었더니 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386534802), 아루가 "코드리뷰를 반영하시면서 구조가 더 복잡해지는 방향을 경계해주세요" (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3388508787)
   - 반영: 둘 다 제거, 첫 대기 선택은 `ReservationWaitingLine`, 승급 예약 생성은 `ReservationWaiting.toReservation()`으로 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389865328). 마지막에는 빈약한 도메인 모델 글을 받고 `ReservationSlotBooking` 추가 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397952879 → https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409043521)
   - 머지 직전에도 "클래스를 나누는 기준은 역할과 생명주기 등 명확하고 일관성있는 방향이어야 합니다"라는 코멘트가 남음 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409848692)
11. 쿼리 비용: 슬롯마다 예약을 조회하는 N+1, 시간 삭제 때 전체 예약 조회를 지적받고 쿼리를 2번으로 고정, `existsByTime`으로 존재 여부만 확인 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381861821 → https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3387068816, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381859143 → https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386899960)
12. 동시성 판단 기준 질문 (#511 본문 4번): 아루 답 "이번 미션에서는 그런 생각을 꺼내보셨다면 충분하다고 생각해요. 여러 문제 상황에서 어떤 선택지가 있었는지, 루디는 왜 그런 선택을 하셨는지를 앞으로의 리뷰에 녹여주시면 되겠습니다." (2026-06-09, #511 review CHANGES_REQUESTED)

## JPA 전환 (#576)
- PR 본문은 체크리스트만 있고 "어떤 부분에 집중하여 리뷰해야 할까요?"는 비어 있다. 리뷰 기록 없음.
- diff에는 사이클2 변경분(README, docs 등)도 같은 내용으로 함께 잡혀 있다. 아래는 JPA 전환에서 새로 생긴 변경만 정리했다.
- `build.gradle`: `spring-boot-starter-jdbc` → `spring-boot-starter-data-jpa`. `application.properties`: `ddl-auto=create-drop`, `show-sql`, `format_sql`, `defer-datasource-initialization` 추가. `schema.sql` 삭제, `data.sql` 유지.
- `Jdbc*Repository` 5개(예약, 시간, 테마, 대기, 히스토리) 삭제 → `Jpa*RepositoryAdapter` + `jpa/*JpaEntity` + `*JpaRepository`(Spring Data). 기존 Repository 인터페이스는 유지하고 어댑터가 구현하며, JPA 엔티티와 도메인 객체는 `from()`/`toDomain()`으로 변환한다.
- 연관 조회는 `@EntityGraph(attributePaths = {"slot", "slot.theme", "slot.time"})`, 저장은 `saveAndFlush`와 `DataIntegrityViolationException` → `PersistenceConflictException` 변환.
- `docs/jpa_mission.md`: 1단계 JDBC SQL 목록, 연관관계는 단방향만 남긴 이유(양방향과 cascade는 "역참조와 소유권 전파가 오히려 복잡도를 늘린다고 판단"), 영속성 컨텍스트 관찰 테스트 6개를 "예측한 동작 / 실제 동작 / 왜 다른가" 형식으로 기록(dirty checking, 1차 캐시, write-behind, JPQL 전 flush, 기본 fetch, `LazyInitializationException`), 3단계 N+1과 fetch join 비교, JPQL 서브쿼리로 순번 계산, 4단계 취소/승격 트랜잭션과 flush 순서.
- 추가 기능: `GET /reservations-mine`(`ReservationMineController`, `ReservationMineService`), 관리자 대기 목록 페이지(`ReservationWaitingAdminPageController`).
- 사이클2의 `ReservationSlotBooking`, `ReservationCancellation`은 사라지고 `ReservationCancellationResult`가 생겼다. 바꾼 이유는 PR에 없음 (확인 필요).

## 남은 질문
- 슬롯 테이블 근거: 아루가 "DB 테이블을 생성해야 한다는 근거를 위한 요구사항을 만들게 되었을까요, 요구사항으로부터 파생된 테이블과 코드를 관리하고 계신 걸까요?"라고 물었고 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397853131), 나는 "관리자가 열어둔 예약 가능 단위"라고 다시 설명했다 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3400969260). 이후 답은 없이 머지됨.
- Spring의 Logical/Physical transaction 차이, 컨테이너와 빈이 등장한 이유, Dao와 Repository의 차이를 "조금 더 공부해보셔요"라는 추천에 대해 후속 학습 기록은 소스에 없음 (확인 필요).
- 대기 50개 제한: 답글과 `cycle2_record.md`에 정책 전제로만 나오고, 세 PR의 코드에서 제한을 구현한 흔적은 찾지 못함 (확인 필요).
- 예약 취소 중 대기 신청/취소가 동시에 일어나는 경우는 완전히 직렬화하지 않았고, 트랜잭션 롤백 테스트도 보류했다.
- `ReservationSlotBooking`, `ReservationCancellation`, `Reservation`의 성격 구분 (머지 시점 코멘트, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409848692)이 #576의 `ReservationCancellationResult`로 해결된 것인지 확인 필요.
- #576에서 `ReservationMineService`가 `roomescape.controller.reservation.dto.ReservationResponse`를 반환한다. 사이클1에서 지적받은 "서비스가 controller 계층 객체에 의존" 문제와 같은 형태인지 점검 필요.
- #576에서 순번 계산 JPQL(`findAllWithRankByName`)은 관찰 테스트(`MineQueryObservationTest`)에서만 쓰인다. 사이클1에서 순번 규칙을 도메인으로 옮긴 결정과 어떻게 정리했는지 확인 필요.
- `docs/jpa_mission.md`에 "이 샌드박스에서는 Gradle 실행이 막혀 직접 수치를 캡처하지 못했다", "이 샌드박스에서는 JPQL 실행 결과를 직접 캡처하지 못했지만"이라는 문장이 있다. 관찰 테스트의 실측 결과와 문서 작성 경위는 본인 확인 필요.
