# 방탈출 예약 대기 (레벨2)

- PR: [사이클1](https://github.com/woowacourse/spring-roomescape-waiting/pull/370) · [사이클2](https://github.com/woowacourse/spring-roomescape-waiting/pull/511) · [JPA](https://github.com/woowacourse/spring-roomescape-waiting/pull/576) / 최종 코드: [step2](https://github.com/Seonwu-K/spring-roomescape-waiting/tree/step2) · [jpa-mission](https://github.com/Seonwu-K/spring-roomescape-waiting/tree/jpa-mission)
- 핵심 질문: 예약과 대기를 어떤 데이터 모델로 나누고, 함께 일어나야 하는 변경을 어디까지 하나의 트랜잭션으로 묶을 것인가?

## 1. 트랜잭션 경계는 작업 단위로 정한다
트랜잭션은 동시성 도구이기 전에 하나의 유스케이스를 작업 단위로 묶는 경계다. 함께 성립해야 하는 변경인지, 나중에 변경이 추가돼도 같은 단위인지로 판단한다. 조회 때 계산하는 값은 트랜잭션에 넣을 변경이 아니다.
- 코드: 취소 시 기존 예약 삭제 → 새 예약 생성 → 대기 삭제를 하나의 `@Transactional`로 묶음, 예약 생성에도 붙임
- 링크: [예약 생성에 트랜잭션 추가](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409048130) · [사이클2 기록](https://github.com/Seonwu-K/spring-roomescape-waiting/blob/step2/docs/cycle2_record.md)

## 2. 데이터 모델은 의미와 생명주기로 나눈다
예약과 대기는 생명주기가 달라 테이블을 나눴다. 승격된 대기는 기존 예약의 이름만 바꾸지 않고 새 예약으로 만든다. 예약은 신청 이력이기 때문이다. 대기가 기다리는 대상은 슬롯이라서 `reservation_slot` 테이블을 두었고, 승격할 때 남은 대기의 참조가 흔들리지 않게 했다.
- 코드: `reservation`은 `UNIQUE(slot_id)`, `reservation_waiting`은 `UNIQUE(slot_id, name)`
- 링크: [테이블 분리](https://github.com/woowacourse/spring-roomescape-waiting/pull/370) · [승격된 예약은 새 예약](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338787903) · [슬롯 테이블 비교](https://github.com/Seonwu-K/spring-roomescape-waiting/blob/step2/docs/cycle2_record.md)

## 3. 업무 규칙은 그 정보를 가진 도메인 객체에
대기 순번처럼 조회용으로 보이는 값도 업무 규칙이면 이름 있는 객체로 드러낸다. 규칙을 SQL에 넣지 않는다. 계산 비용은 막연한 대용량이 아니라 도메인의 실제 규모로 따진다. 요청 시각은 컨트롤러에서 한 번만 만든다.
- 코드: `ReservationWaitingLine`과 `first()`, `Reservation.reserve()`, `ReservationName`
- 링크: [순번을 객체로](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331812014) · [규모로 판단하기](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339840573) · [요청 시각](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409046593)

## 4. 동시성
같은 값이 두 번 들어가는 경합은 UNIQUE 제약으로 DB에 맡긴다. 슬롯 row 락은 같은 슬롯을 동시에 바꾸는 유스케이스가 늘어날 때 도입하고, 그때 락 순서는 `slot → reservation → reservation_waiting`로 정했다. 동시성 테스트는 테스트 트랜잭션 없이 스레드를 같은 시점에 출발시키고, 예외를 모아 최종 상태를 검증한다.
- 코드: `UniqueConstraintConcurrencyTest`(`ExecutorService`, `CountDownLatch`)
- 링크: [PR 본문](https://github.com/woowacourse/spring-roomescape-waiting/pull/511) · [락 도입 조건](https://github.com/Seonwu-K/spring-roomescape-waiting/blob/step2/docs/cycle2_record.md)

## 5. Repository는 컬렉션처럼, 쿼리 비용은 따로
Repository는 컬렉션처럼 쓰되 전체를 가져와 메모리에서 거르지 않는다. 조회 단위는 줄이고, "예약 가능한가" 같은 정책은 서비스에 둔다. 슬롯마다 예약을 조회하던 N+1은 슬롯과 예약을 한 번씩 가져와 쿼리 2번으로 고정했다.
- 링크: [DAO와 Repository](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338724233) · [N+1](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3387068816)

## 6. 테스트 전략
JVM 안의 로직은 단위 테스트, DB나 HTTP 같은 외부 의존이 있는 부분은 통합 테스트로 나눴다. 서비스 테스트는 Mock 대신 Fake 저장소를 쓴다. Fake로는 DB 제약과 롤백을 검증할 수 없다는 한계도 안고 간다.
- 코드: 도메인은 단위 테스트, 서비스는 Fake 저장소, `@JdbcTest`, `@SpringBootTest` + MockMvc
- 링크: [테스트 전략](https://github.com/woowacourse/spring-roomescape-waiting/pull/370) · [롤백 테스트를 미룬 이유](https://github.com/Seonwu-K/spring-roomescape-waiting/blob/step2/docs/cycle2_record.md)

## 7. 객체와 빈을 나누는 기준
컨테이너가 주는 것(주입, 생명주기, 교체)이 필요할 때만 빈으로 등록한다. 별도 객체는 역할이 분명할 때만 만든다. 리뷰를 반영할 때는 새 클래스를 만들기 전에 기존 도메인 객체로 해결되는지 먼저 본다.
- 코드: Parser, Validator, Policy 빈 삭제. `ReservationCancellationService`와 `ReservationFactory`를 만들었다가 지우고 도메인으로 옮김
- 링크: [빈 등록 기준](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3349304774) · [구조가 커진 것을 되돌림](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389865328)

## 8. JPA: 영속성 컨텍스트와 fetch 전략
영속성 컨텍스트 때문에 SQL이 나가는 시점이 코드 순서와 다르다. LAZY 연관을 하나씩 따라가면 N+1이 생기므로, 함께 읽을 연관을 fetch join이나 `@EntityGraph`로 정한다. 연관관계는 단방향만 두었다.
- 코드: 기존 Repository 인터페이스를 JPA 어댑터가 구현, `@EntityGraph(attributePaths = {"slot", "slot.theme", "slot.time"})`
- 링크: [JPA 정리](https://github.com/Seonwu-K/spring-roomescape-waiting/blob/jpa-mission/docs/jpa_mission.md) · [PR](https://github.com/woowacourse/spring-roomescape-waiting/pull/576)

## 다시 볼 것
- Spring의 트랜잭션과 DB 트랜잭션의 단위 차이 (Logical/Physical transaction)
- 자연스러운 실패 지점이 없는 트랜잭션의 롤백을 무엇으로 검증할 것인가
- 예약 취소와 대기 신청이 겹치는 경합을 언제부터 슬롯 락으로 막을 것인가
- 컨테이너가 등장한 이유, `ReservationSlotBooking`, `ReservationCancellation`, `Reservation`을 나눈 기준
