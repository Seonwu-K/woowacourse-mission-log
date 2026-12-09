# 방탈출 예약 대기 (레벨2)

- 미션: 사이클1 예약 대기(페어) → 사이클2 예약 대기 승인(개인) → JPA 전환(선택)
- PR: [사이클1](https://github.com/woowacourse/spring-roomescape-waiting/pull/370) · [사이클2](https://github.com/woowacourse/spring-roomescape-waiting/pull/511) · [JPA](https://github.com/woowacourse/spring-roomescape-waiting/pull/576)
- 핵심 질문: 예약과 대기를 어떤 데이터 모델로 나누고, 함께 일어나야 하는 변경을 어디까지 하나의 트랜잭션으로 묶을 것인가

## 학습 포인트

### 1. 트랜잭션 경계는 작업 단위로 정한다

트랜잭션은 동시 요청을 막는 도구이기 전에 하나의 유스케이스를 일관된 작업 단위로 선언하는 경계다.
묶을 범위는 사용자가 하나의 사건으로 인식하는 상태 변화를 기준으로 정한다.
저장값이 아니라 조회 때 계산하는 값이면 트랜잭션에 넣을 변경 자체가 사라지고, 알림 같은 외부 부수 효과는 실패 성격이 달라 트랜잭션 밖에 둔다.
기본 격리 수준의 트랜잭션만으로는 조회와 저장 사이의 경쟁을 막지 못하므로, 동시성은 따로 판단해야 한다(4번).

- 미션에서 (사전학습): 대기 승인을 만들기 전에 `docs/cycle2_experiment_record.md`에 기능별로 "함께 바뀌는 데이터 / 첫 변경만 성공했을 때 상태 / 사용자가 보게 되는 것"을 표로 정리했다.
  "예약 전환은 됐는데 승인된 대기 삭제는 실패"하면 한 사용자가 같은 슬롯에 예약자이면서 대기자로 남는다는 것을 이 표로 확인했다.
  자동 전환을 골랐고, 기존 예약 삭제 → 같은 슬롯에 새 예약 생성 → 승격된 대기 삭제를 `ReservationService`의 취소 메서드 하나의 `@Transactional`로 묶었다.
  순번은 `requested_at`, `id`로 조회 때 계산하므로 남은 대기의 순번 재정렬은 트랜잭션에 넣을 UPDATE가 아니었다.
- 미션에서 (예약 생성): 처음에는 예약 생성(`ReservationService.save`)에 `@Transactional`을 붙이지 않았다.
  실제 변경은 `reservation` INSERT 하나이고 중복은 `UNIQUE(slot_id)`가 막는다는 이유였다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389726252)).
  아루가 "한 번 작성되고 변경이 발생하지 않는다는 보장이 있을까요?"라고 다시 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397874610)).
  트랜잭션을 동시성 제어 관점에서만 생각했다는 것을 인정하고 `@Transactional`을 추가했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409048130)).
  리뷰 기록 문서(`docs/pr-review/cycle2-pr-review-1.md` 10번)에는 처음의 미도입 판단이, `docs/cycle2_record.md`에는 바뀐 판단 질문 3개가 남아 있다.
  "동시성 제어가 필요한가 / 여러 데이터 변경이 함께 성립해야 하는가 / 변경이 추가되어도 같은 작업 단위로 유지되어야 하는가"

### 2. 데이터 모델은 의미와 생명주기로 나눈다

테이블은 구현이 편한 쪽보다 데이터의 의미와 생명주기를 기준으로 나눈다.
여러 데이터가 함께 바라보는 기준점이 있으면, 그것을 값 객체로 둘지 독립된 row로 둘지에 따라 참조가 흔들리는지와 무엇을 잠글 수 있는지가 달라진다.
구조를 바꿀 때 손볼 곳이 많으면, 스키마가 바뀌어서 생기는 자연스러운 비용인지 중심 개념이 여러 계층에 흩어져 있어서 생긴 비용인지 나눠 본다.

- 미션에서 (예약/대기 분리): `reservation`에 `status`, `requested_at` 컬럼을 추가해 한 테이블로 관리하는 방법도 고려했다.
  예약은 대기 요청 시각이 필요 없는데 빈 컬럼을 계속 가지게 되고, 둘의 생명주기와 의미가 다르다는 이유로 `reservation_waiting` 테이블을 따로 두고 `UNIQUE (reservation_id, name)`으로 같은 이름의 중복 대기를 막았다 ([#370 본문](https://github.com/woowacourse/spring-roomescape-waiting/pull/370)).
- 미션에서 (승격된 예약은 새 예약): 대기자를 승격할 때 기존 예약 row의 이름만 바꾸는 방식을 두고, 아루가 "같은 `예약`이라고 볼 수 있을까요?"라고 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328061504)).
  예약을 "테마, 날짜, 시간의 자리"로 보면 문제가 없지만 "사용자의 신청 행위와 이력"으로 보면 원래 예약자와 승격 여부를 추적할 수 없다고 정리했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338787903)).
  사이클2에서는 기존 예약을 지우고 새 예약을 만들었다.
- 미션에서 (슬롯 테이블): 사이클1 구조에서는 대기가 `reservation_id`를 참조해서, 승격으로 예약 row가 바뀌면 남은 대기의 FK를 모두 옮겨야 했다.
  `docs/cycle2_record.md`에서 기존 구조 유지와 `reservation_slot` 테이블 도입을 비교했고, "대기는 무엇을 기다리는가"라는 질문에 슬롯이라고 답하고 테이블을 추가했다.
  `reservation`은 `UNIQUE(slot_id)`, `reservation_waiting`은 `UNIQUE(slot_id, name)`으로 같은 슬롯을 참조해 승격 때 남은 대기는 손대지 않는다.
  변경 비용이 컸던 원인은 코드 일부에만 있던 슬롯 개념을 DB 관계와 서비스 흐름의 중심으로 옮기는 변경이었기 때문이라고 기록했다.
  다음 설계에서 먼저 물을 질문으로 "사용자가 실제로 기다리는 대상은 무엇인가", "어떤 row가 삭제되거나 새로 생길 때 다른 참조가 흔들리는가"를 남겼다.
- 미션에서 (슬롯의 근거): 슬롯이 DB row로 쌓일 만한 개념인지 묻는 리뷰에 "관리자가 열어둔 예약 가능 단위"로 정의하고 관리자 슬롯 오픈 API(`ReservationSlotService.open`)를 추가했다.
  이후 아루가 요구사항에서 파생된 테이블인지 테이블 근거를 위해 요구사항을 만든 것인지 다시 물었고 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397853131)), 같은 정의로 답한 채 머지됐다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3400969260)).
- 미션에서 (인덱스): "인덱스 설계도 함께 진행해주세요"라는 리뷰를 받고 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328005571)), 이름 조회와 존재 확인에 쓰는 컬럼, 순번 계산에 쓰는 `(reservation_id, requested_at, id)` 복합 인덱스를 추가했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331763693)).

### 3. 업무 규칙은 그 정보를 가진 도메인 객체에 둔다

대기 순번처럼 조회용 값으로 보여도 "먼저 신청한 순서대로"라는 업무 규칙이면, 이름 있는 객체로 드러내야 규칙이 바뀔 때 고칠 곳을 바로 찾을 수 있다.
판단에 필요한 정보를 이미 가진 객체가 그 규칙을 맡고, 서비스는 조회, 저장, 흐름 조율만 한다.
애플리케이션에서 계산하는 비용은 막연한 대용량이 아니라 도메인의 실제 규모로 따진다.

- 미션에서 (대기 순번): 사이클1 제출 때는 히스토리 조회 SQL의 `COUNT` 서브쿼리로 순번을 계산했다.
  아루가 순번 규칙이 바뀌면 어디가 바뀌는지, 대기의 모음을 객체로 표현할 수 없는지 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328014822)).
  "DB에 비즈니스 로직이 들어가면 안 된다"고 말해 왔는데 정작 SQL에 규칙을 넣었다는 것을 인정하고 `ReservationWaitingLine`을 만들었다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331812014)).
- 미션에서 (규모로 판단하기): 애플리케이션 계산이 비효율적일 수 있다고 쓰자, 아루가 한 슬롯에 최대 몇 명이 대기할지 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335315965)).
  방탈출은 취소가 잦지 않아 뒤 순번이 승격될 일이 드물다는 이유로 대기를 최대 50개 정도로 제한하는 정책을 제안했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339840573)).
  이 제한은 코드로 구현하지 않았고, 순번 조회를 O(n) 리스트 순회로 둔 근거와 사이클2 슬롯 테이블 비교의 전제로 썼다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3349392044)).
- 미션에서 (규칙의 주인 하나로): 사이클2에서 `findFirstBySlot`의 `ORDER BY requested_at, id`와 `ReservationWaitingLine`의 정렬이 중복됐다는 리뷰를 받았다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381811053)).
  `findFirstBySlot`을 지우고 Repository는 `findLineBySlot`으로 목록만 가져오게 했고, 첫 대기 선택은 `ReservationWaitingLine.first()`로 옮겼다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386608982)).
  `sequenceOf()`가 `index + 1`을 돌려주던 것도 화면 표시 약속이라 도메인은 0 기반 `indexOf()`(`OptionalInt`)만 두고, +1은 응답 조립용 `MyWaitingLines`에서 했다.
- 미션에서 (불변식): 지난 시간 검증을 `ReservationAvailabilityPolicy`로 따로 뺐는데, 아루가 예약한 시각(`createdAt`)을 `Reservation` 필드로 두지 않은 이유를 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335142895)).
  예약 일시와 예약 생성 시각을 구분하지 못했다는 것을 알고 Policy를 지웠다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3345941804)).
  사이클2 최종 코드에서는 신규 예약을 `Reservation.reserve(...)`로만 만들어 과거 슬롯 금지까지 검증하고, 대기 승격도 같은 경로로 예약을 만든다.
- 미션에서 (값 객체): 예약과 대기 서비스에 중복된 이름 검증을 `ReservationName` 값 객체로 모으고, 필드 타입도 `String`에서 `ReservationName`으로 바꿨다. 사이클2에서 동등성 비교를 위해 `equals`/`hashCode`를 추가했다.
- 미션에서 (요청 시각): 서비스 안에서 `LocalDateTime.now()`를 여러 번 호출하던 것을 두고 아루가 요청 시각이 메서드를 지날 때인지 컨트롤러에서 요청을 받았을 때인지 물었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397878934)).
  컨트롤러에서 `requestedAt`을 한 번 만들어 서비스에 넘기도록 바꿨고 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409046593)), 서비스 테스트에서 기준 시각을 고정할 수 있게 됐다.

### 4. 동시성: UNIQUE 제약, 락, 락 순서, 동시성 테스트

격리 수준은 동시에 실행되는 트랜잭션이 어떤 데이터를 볼 수 있는지 정하는 정책이고, 락은 다른 트랜잭션의 작업을 막는 수단이다.
같은 값이 두 번 들어가는 것만 막으면 되는 경합은 UNIQUE 제약(내부적으로 인덱스와 락을 쓴다)으로 DB에 맡길 수 있고, 순서와 상태 전이가 중요한 경합은 잠글 기준 row가 필요하다.
비관적 락을 여러 흐름에 걸면 모든 트랜잭션이 같은 순서로 락을 잡아야 데드락을 피한다.
동시성 테스트는 테스트에 `@Transactional`을 붙이지 않고, 스레드를 같은 시점에 출발시키고, 스레드에서 난 예외를 모아서 최종 상태를 검증한다.

- 미션에서 (UNIQUE로 막은 것): 예약 생성은 `reservation.slot_id` UNIQUE, 대기 신청은 `reservation_waiting(slot_id, name)` UNIQUE로 막았다.
  Repository가 DB 무결성 예외를 `PersistenceConflictException`으로 감싸고, 서비스가 `ConflictException`(409)으로 바꿔 동시 요청에서도 의도한 에러 응답이 나가게 했다.
  예약 요청은 "지금 비어 있는 슬롯을 차지하고 싶다", 대기 요청은 "취소되면 순번대로 들어가고 싶다"로 의도가 달라서, 예약 실패를 대기 신청으로 자동 연결하지 않았다 ([#511 본문](https://github.com/woowacourse/spring-roomescape-waiting/pull/511)).
- 미션에서 (락을 보류한 것): 슬롯 row에 비관적 락을 걸면 같은 슬롯의 모든 요청을 직렬화할 수 있지만, 성능을 일부 포기해야 하고 예약 취소와 대기 변경이 겹치는 상황은 적다고 판단해 도입하지 않았다.
  수동 승인, 관리자 강제 승격처럼 같은 슬롯을 동시에 바꾸는 유스케이스가 늘면 도입한다는 조건과, 그때 지킬 락 순서 `slot -> reservation -> reservation_waiting`을 `docs/cycle2_record.md`에 적었다.
  예약 취소 도중 대기 신청이 들어와 기존 예약 삭제와 새 예약 생성 사이를 읽으면 대기 신청이 실패할 수 있다는 것도 남은 경합으로 기록했다.
- 미션에서 (동시성 테스트): `UniqueConstraintConcurrencyTest`에 동시 예약, 같은 이름 동시 대기, 다른 이름 동시 대기 3개를 썼다.
  `ExecutorService`와 `CountDownLatch` 두 개(준비, 출발)로 요청을 같은 시점에 보내고, 요청별 예외를 모아 "성공 1건, 충돌 N-1건, row 1개"를 검증했다.
- 미션에서 (판단 기준 질문): "발생 가능성은 낮지만 발생하면 데이터가 어긋나는 상황"을 언제부터 락으로 막는지 PR 본문에서 물었다.
  아루는 "이번 미션에서는 그런 생각을 꺼내보셨다면 충분하다"고 답하며, 선택지와 선택 이유를 앞으로의 리뷰에 남기라고 했다 ([#511 리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511)).
  구구도 동시성은 이번 요구사항이 아니었고, 트랜잭션을 잘 적용하고 동시성 문제가 생길 수 있다는 것을 알면 된다고 했다.
- 같이 정리한 개념: 락, 격리 수준, 타임아웃 동작은 DB마다 달라 동시성 테스트는 운영 DB와 같은 DB로 하는 편이 맞다. 이번 테스트는 H2로 돌렸다.

### 5. Repository는 컬렉션처럼, 쿼리 비용은 따로 본다

Repository는 객체 컬렉션을 흉내 내는 개념이고, DAO는 데이터 접근 연산을 감싸는 개념이다.
스프링 `@Repository`가 둘 모두에 붙을 수 있다고 해서 둘이 같은 것은 아니다.
쿼리가 필요할 때마다 메서드를 늘리면 Repository가 화면과 검증의 책임까지 떠안는다.
반대로 컬렉션처럼 쓴다고 전체를 가져와 메모리에서 거르면 쿼리 비용이 커지므로, 조회 단위는 줄이되 "예약 가능한가" 같은 판단은 서비스와 도메인에 남긴다.

- 미션에서 (DAO와 차이): `ReservationRepository`에 메서드가 많다는 리뷰와 함께 DAO와 Repository를 어떻게 구분하는지 질문을 받았다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327930217)).
  `@Repository` Javadoc이 둘을 구분하지 않는다고 읽고 답했는데 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331260167)), 아루가 같은 Javadoc의 "distinction" 문장을 짚었다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335171026), [보충](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335251499)).
  오독을 인정하고, Repository라는 이름만 골랐을 뿐 컬렉션으로 쓰지 못했다고 정리했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338724233)).
  머지 시점 `ReservationRepository`는 `findAll`, `findById`, `findBySlot`, `save`, `delete` 5개였다.
- 미션에서 (N+1): 메서드를 줄인 뒤 `ReservationTimeService`가 `findAll()`로 전체 예약을 가져와 거르고 있었고, `findAvailableTimes()`는 슬롯마다 `findBySlot`을 호출했다.
  "쿼리가 몇 번 발생될지 살펴볼까요?"라는 리뷰로 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381861821)) 슬롯 1번 조회 뒤 슬롯 수만큼 추가 조회하는 N+1을 처음 알았다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3387068816)).
  슬롯과 예약을 `findByDateAndTheme`로 각각 한 번씩 가져와 서비스에서 예약된 `slotId`를 `Set`으로 빼서 쿼리를 2번으로 고정했다.
  "예약이 없는 슬롯"을 Repository 쿼리로 만들 수도 있었지만 그것은 예약 가능 정책이라 서비스에 두었다.
  시간 삭제는 전체 예약 조회 대신 `existsByTime`으로 존재 여부만 확인했다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381859143) → [답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386899960)).
- 미션에서 (어느 계층의 요구인가): 대기 삭제 쿼리에 `id + name` 조건을 넣어 식별과 소유자 검증을 섞었다.
  아루가 필요하니 추가하기보다 어떤 계층에서 해야 하는지 물었고 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327964271)), id로 대상을 찾고 이름 확인은 서비스와 도메인에서 하도록 고쳤다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331332847)).
  조회 결과가 없을 수 있는 메서드는 예외를 잡는 대신 `Optional<Reservation>`을 돌려주게 바꿨다.

### 6. 테스트 전략: 무엇을 어느 범위에서 검증하는가

테스트를 나누는 기준은 "이 테스트가 검증하려는 책임이 무엇인가"다.
레벨1의 순수 자바 코드는 입력과 출력만 보면 됐지만, 웹 코드는 DB, HTTP, 스프링 컨테이너 같은 외부 의존이 생겨 테스트 범위를 나눠야 한다.
Mock은 의존 객체가 바뀌면 Mock을 쓴 테스트를 함께 고쳐야 하고, Fake는 실제 DB의 제약과 롤백을 검증하지 못한다.
도메인이 자기 규칙을 가질수록 외부 의존 없는 단위 테스트로 덮을 수 있는 범위가 넓어진다.

- 미션에서 (기준): 토론 그룹에서 정한 "JVM 내부 로직은 단위 테스트, DB/HTTP 등 외부 의존이 포함된 부분은 통합 테스트"를 기준으로 삼았다 ([#370 본문](https://github.com/woowacourse/spring-roomescape-waiting/pull/370)).
  구구와의 Q&A에서 서비스 테스트는 Repository를 Mock으로 감싸면 Repository가 바뀔 때 함께 깨지고, 그게 싫으면 Fake를 쓴다는 이야기를 들었다.
- 미션에서 (구성): 도메인(`ReservationTest`, `ReservationWaitingTest`, `MyWaitingLinesTest`)은 순수 단위 테스트, 서비스(`ReservationServiceTest`)는 `FakeReservationRepository` 등 Fake 저장소, Repository는 `@JdbcTest`, API는 `@SpringBootTest` + `MockMvc`로 나눴다.
  삭제할 대기가 없는 경우를 예로 들면, Repository 테스트는 삭제된 row 수가 0인지, API 테스트는 404 응답과 에러 코드를 확인했다.
  이 404 정책 자체는 아루가 "사용자 입장에서는 이미 목표를 달성한 것 아닐까요?"라고 물었지만, 원래 있던 데이터를 지운 경우와 처음부터 없던 경우를 사용자가 구분할 수 있어야 한다는 이유로 유지했다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328032490)).
- 미션에서 (사이클2에서 바뀐 범위): 슬롯 테이블을 도입하면서 Repository 테스트 fixture를 슬롯부터 만드는 방식으로 바꿨다.
  테스트가 실제 DB 구조를 보호하고 있어서 생기는 수정 비용이고, 나쁜 비용은 아니라고 기록했다.
- 미션에서 (롤백 테스트 보류): 취소-승격 트랜잭션의 중간 실패를 일부러 만드는 테스트는 쓰지 않았다.
  삭제 후 생성 순서라 `UNIQUE(slot_id)`가 자연스러운 실패 지점이 되지 않고, Fake로 실패를 주입하면 실제 DB 롤백을 검증하지 못하며, Repository Mock은 이번 전략에서 피하기로 했다는 이유를 `docs/cycle2_record.md`에 적었다.
  대신 정상 전환 통합 테스트로 결과 상태를 확인했다.
  구구는 생각하지 못한 곳에서 롤백되거나 롤백돼야 하는데 안 되는 경우가 있으니 이를 검증해야 한다고 했다.
- 사이클2 자가점검에 남긴 규칙: 테스트하지 않을 것의 기준(단순 getter, 프레임워크와 라이브러리 내부 동작)과 Mock과 Fake를 언제 쓸지의 기준을 계속 가져가기로 했다.

### 7. 객체를 나누는 기준과 빈 등록 기준

빈으로 등록하는 이유는 컨테이너가 주는 것(의존성 주입, 생명주기 관리, 교체 가능성)이 필요할 때다.
주입받을 의존성도 상태도 없는 파서, 검증기, 정책 객체에 `@Component`를 붙이는 것은 습관이었다.
리뷰를 반영할 때도 리뷰가 짚는 문제가 무엇인지 먼저 적고, 새 클래스를 만들기 전에 작은 수정이나 기존 도메인 객체로 해결되는지 확인한다.

- 미션에서 (빈 등록): `ReservationPageRequestParser`는 불필요한 빈이라는 리뷰를 받았고 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328011499)), Spring MVC가 `Long`, `LocalDate`를 바인딩해 준다는 리뷰와 함께 파일을 지웠다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331780135)).
  `ReservationValidator`도 지우고 이름 검증은 `ReservationName`으로 옮겼다.
  `ReservationAvailabilityPolicy`는 주입받을 필드가 없다는 리뷰를 받고 삭제했다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335541146) → [답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3349304774)).
  "공통 사용, 외부 의존성, 테스트 대체"라는 내 기준에 아루는 컨테이너가 무엇을 제공하려고 등장했는지 고민해 보라고 남겼다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335304289)).
- 미션에서 (리뷰 반영 중 구조 비대화): private 메서드가 쌓이는 것을 경계하라는 리뷰에 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381892567)) `ReservationCancellationService`와 `ReservationFactory`를 새로 만들었다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386534802)).
  아루가 "코드리뷰를 반영하시면서 구조가 더 복잡해지는 방향을 경계해주세요"라고 했다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3388508787)).
  둘 다 지우고 첫 대기 선택은 `ReservationWaitingLine.first()`, 승격 예약 생성은 `ReservationWaiting.toReservation()`으로 옮겼다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389865328)).
  리뷰 기록 9번에 "별도 객체는 역할이 분명할 때만 유지한다"를 판단 기준으로 적었다.
- 미션에서 (빈약한 도메인 모델): 취소 시 첫 대기를 승급하는 규칙이 서비스에 있다는 리뷰에서, 아루는 "도메인은 하나의 객체만을 의미하지 않습니다"라며 [슬롯, 확정된 예약, 대기 N개]를 하나로 묶어 불변식을 지키는 설계를 예로 들고 Martin Fowler의 AnemicDomainModel 글을 권했다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397952879)).
  확정 예약과 대기 줄을 함께 살펴 취소 결과(`ReservationCancellation`)를 정하는 `ReservationSlotBooking`을 추가했고, 서비스에는 저장소 조회와 결과 반영(기존 예약 삭제, 승급 예약 저장, 승급된 대기 삭제)만 남겼다 ([답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409043521)).
  머지 직전에도 `ReservationSlotBooking`, `ReservationCancellation`, `Reservation`이 각각 어떤 성격인지 드러나는지 보라는 코멘트가 남았다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409848692)).
- 미션에서 (표현 계층 분리): 서비스가 컨트롤러 계층의 `ReservationHistoryStatus`, `HistoryResponse`를 쓰고 있어서, 서비스는 `MyHistoryResult`를 돌려주고 응답 변환은 컨트롤러에서 하도록 고쳤다 ([리뷰](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328015249) → [답글](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3332081821)).

### 8. JPA: 영속성 컨텍스트와 fetch 전략

JPA는 쿼리를 대신 써 주는 도구라기보다 객체와 테이블의 차이(객체는 참조로, 테이블은 FK로 관계를 가진다)를 메우는 도구다.
영속성 컨텍스트는 엔티티를 관리하는 메모리 공간이라서 dirty checking, 1차 캐시, 쓰기 지연, flush 시점에 따라 SQL이 언제 나가는지가 코드 순서와 달라진다.
LAZY 연관을 하나씩 따라가면 N+1이 생기고, fetch join이나 `@EntityGraph`로 함께 읽을 연관을 미리 정해서 줄인다.

- 미션에서 (전환 방식): `spring-boot-starter-jdbc`를 `spring-boot-starter-data-jpa`로 바꾸고, `Jdbc*Repository` 5개를 `Jpa*RepositoryAdapter` + `*JpaEntity` + Spring Data `*JpaRepository`로 바꿨다.
  기존 Repository 인터페이스는 그대로 두고 어댑터가 구현하며, JPA 엔티티와 도메인 객체는 `from()`/`toDomain()`으로 변환한다.
  연관관계는 단방향만 두었다. 양방향과 `cascade`는 역참조와 소유권 전파가 오히려 복잡도를 늘린다고 판단했다.
  `schema.sql`은 Hibernate가 만든 DDL과 충돌해 지우고 `data.sql`만 남겼다.
- 미션에서 (영속성 컨텍스트 관찰): `PersistenceContextObservationTest`에 dirty checking, 1차 캐시, 쓰기 지연, JPQL 실행 전 flush, 기본 fetch, `LazyInitializationException` 6개 항목을 두고 `docs/jpa_mission.md`에 "예측 / 실제 / 차이" 형식으로 정리했다.
  예를 들어 `save()` 없이 `ReservationJpaEntity#setSlot()`만 호출하면 DB가 바뀌지 않을 것이라 예측했고, 실제 JPA는 managed 엔티티의 변경을 커밋 시점에 UPDATE로 반영한다는 차이를 적었다.
  `@ManyToOne`은 기본 EAGER, `@OneToMany`는 기본 LAZY라는 것도 이 과정에서 정리했다.
- 미션에서 (N+1과 fetch join): 내 예약 목록(`GET /reservations-mine`)에서 예약 2건과 대기 2건이 `slot`, `theme`, `time`을 각각 따라가면 statement가 14번 나갈 것으로 예측하고, 이를 검증하는 `MineQueryObservationTest`를 썼다.
  fetch join을 쓰면 루트 조회 2번으로 끝난다는 것을 비교했고, 실제 조회 경로에는 `@EntityGraph(attributePaths = {"slot", "slot.theme", "slot.time"})`를 붙였다.
  메서드 이름 쿼리로 표현하기 어려운 대기 순번은 JPQL `COUNT` 서브쿼리(`findAllWithRankByName`)로 써 봤다.
- 미션에서 (취소-승격의 flush 순서): 취소-승격은 `ReservationService`의 `@Transactional` 메서드 안에서 예약 삭제 → 승격 예약 저장 → 대기 삭제 순서로 호출하고, 각 Repository 메서드가 `flush()`까지 해서 슬롯을 먼저 비운 뒤 새 예약이 들어가게 했다.
  저장은 `saveAndFlush`로 하고 `DataIntegrityViolationException`을 `PersistenceConflictException`으로 바꿔 JDBC 때와 같은 409 흐름을 유지했다.
- JPA PR(#576)은 리뷰를 받지 않았다.

## 다시 볼 것
- Spring이 관리하는 트랜잭션과 DB 트랜잭션의 단위는 어떻게 다른가 (Logical/Physical transaction, [아루 추천](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409845268))
- 자연스러운 실패 지점이 없는 트랜잭션에서 중간 실패 시 롤백을 무엇으로 검증할 것인가
- 예약 취소와 대기 신청이 겹치는 경합을 어느 시점부터 슬롯 row 락으로 막아야 하는가
- 컨테이너는 무엇을 제공하려고 등장했고, `ReservationSlotBooking`, `ReservationCancellation`, `Reservation`을 나눈 기준을 역할과 생명주기로 설명할 수 있는가
