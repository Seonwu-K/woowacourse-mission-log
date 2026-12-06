# 소재 카드 후보: 방탈출 예약 대기 (레벨2)

- 출처: #370 (사이클1), #511 (사이클2), #576 (JPA, 리뷰 없음)의 PR 본문, 대화, diff
- 리뷰어: 아루 (donghoony)
- 날짜는 GitHub 기록(UTC) 기준이다. 예: 2026-06-01T15:10Z는 한국 시간으로 6월 2일 00:10

## 먼저 확인한 것
- 피드백 메모의 아루 문구("도메인을 파악해 대기 50명 제한처럼 정책으로 푸는 해법을 찾았고 부족한 책임을 스스로 알았다. 관성적 3계층으로 시작한 점과 리뷰 반영 때 코드가 비대해지는 점은 보완")는 세 PR 어디에도 원문이 없다. "관성", "3계층", "비대", "50명"으로 검색해도 나오지 않는다. PR 밖의 피드백 문서에서 온 것으로 보이며 원문과 링크는 확인 필요.
  - 내용상 가장 가까운 PR 근거
    - 정책으로 푼 해법: 아루 "너무 좋네요! 기술적인 구현을 깊게 탐구하는 것도 좋지만, 도메인을 탐구하다보면서 도출되는 추가 정책은 개발자를 훨씬 편하게 만들어주기도 하지요 👍🏻" (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339933478)
    - 코드 비대: 아루 "코드리뷰를 반영하시면서 구조가 더 복잡해지는 방향을 경계해주세요." (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3388508787)
    - 계층 관성: 아루 "검증을 Service로 옮기면 계층 구조에 알맞게 보일지 모르겠지만, 재사용 불가능한 구조가 됩니다." (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327961646), "스프링이 들어오고 `웹 계층`을 신경쓰면서 도메인을 과소평가하지 않았으면 하는 바람입니다." (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409842131)
    - 부족한 책임을 스스로 앎: 아루가 아니라 본인 답글 "아직까지 서비스 계층과 도메인의 책임을 나누는 과정에서 부족한 점이 많은 것 같습니다." (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409043521)
- 페어: #370 본문과 답글에 "페어"가 나오지만 이름은 없다. 아이큐, 도우너 중 누구인지 소스로는 알 수 없다 (확인 필요).

---

## 카드 1. 근거로 든 출처를 잘못 읽었고, 다시 읽어 바로잡았다 (Dao와 Repository)
- 한 줄 요약: Repository를 쓴 근거로 `@Repository` Javadoc을 들었는데 해석이 틀렸다. 아루가 원문을 짚자 다시 읽고 오독을 인정했으며, Repository를 컬렉션 메서드 중심으로 줄였다.
- 상황: #370 1차 리뷰에서 아루가 `ReservationRepository`에 메서드가 너무 많다며 Dao와 Repository를 어떻게 구분하는지 물었다.
- 내 행동
  1. 이전 미션에서 조사한 결과로 답했다. 탄생 배경과 목적은 다르지만 도메인을 데이터 계층과 분리한다는 점에서 같은 용도이고, 스프링 `@Repository` 코멘트도 둘을 구분하지 않는다고 이해했다고 썼다.
  2. 아루가 Javadoc 원문을 인용해 반박했고, 12분 뒤 "혼동의 여지가 있었을 것 같네요"라며 보충했다. 스프링은 둘 다 도메인과 데이터 계층을 분리한다는 입장이지만 같은 선상이라는 뜻은 아니고, Repository는 객체 컬렉션을 흉내 내는 개념이니 쿼리가 생길 때마다 메서드를 추가하는 게 맞는지 보라는 내용이었다. DDD 말고 객체지향 관점으로 보라고도 했다.
  3. 다음 날 "Dao와 Repository에 대한 개인적인 해석" 답글을 썼다. Repository는 DDD, Dao는 J2EE에서 온 개념이라 처음 정의된 문서를 찾아 읽었다는 과정, Javadoc을 "둘을 동일하게 취급한다"로 잘못 읽었다는 인정, 새 해석, Repository라는 이름을 고른 목적과 실제 코드가 어긋났다는 점을 적었다.
  4. 머지 시점 `ReservationRepository`는 `findAll`, `findById`, `findBySlot`, `save`, `delete` 5개 메서드였다 (아루 코멘트 diff 헤더 `@@ -1,33 +1,19 @@`).
  5. 사이클2에서 N+1을 고칠 때도 "예약 가능한 슬롯" 판단은 Repository에 넣지 않고 서비스에 두었다. 설계 기록에 Repository를 컬렉션처럼 쓰려던 방향을 이유로 적었다.
- 근거
  - 아루 (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3327930217): "`Dao`와 `Repository`의 차이를 어떻게 구분짓고 있는지 루디의 생각이 궁금합니다."
  - 내 첫 답 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331260167): "스프링 진영에서 작성한 @Repository 코멘트에서도 Dao와 Repository를 구분짓지 않는다고 이해하였어요."
  - 아루 반박 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335171026): "스프링 진영에서 Dao와 Repository를 구분짓지 않고 있나요?" (이어서 Javadoc 원문 "care should be taken to understand the distinction between Data Access Object and DDD-style repositories" 인용)
  - 아루 보충 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335251499): "말씀드린 것처럼 이 내용이 Dao와 Repository를 같은 선상에서 바라본다는 의미는 아닙니다. 차이를 조금 더 공부해보셔요!"
  - 내 정정 (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338724233): "'둘을 동일하게 취급한다'는 의미로 잘못 이해한 것 같습니다."
  - 내 정정 (같은 답글): "Repository 라는 이름을 채택하였으나 정작 컬렉션으로서 활용하진 못한 것 같습니다."
  - 아루 (2026-06-06, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3366803568): "`Slot`이라는 새로운 식별자가 등장했네요. 도메인 계층에서는 이를 기반으로 상호작용할 수 있겠군요!"
  - 사이클2 기록 (`docs/cycle2_record.md`, #511 diff, 머지 2026-06-14): "지금까지 Repository를 컬렉션처럼 쓰려고 했던 방향을 고려하면, Repository에는 필요한 컬렉션을 조회하는 책임만 두고"
- 연결 원칙: 기술의 등장 배경 이해, 피드백 수용, Stay Humble, Dive Deep
- 쓸 곳: 자소서 개선 피드백 문항("기술을 먼저 쓰고 이유는 나중에 찾던 습관")의 핵심 장면. 면접의 "틀렸던 경험", "Repository와 DAO의 차이" 질문
- 주의
  - 소스상 이유 없이 Repository를 쓴 것은 아니다. 이전 미션에서 조사했다고 본인이 밝혔다. "근거는 찾았지만 출처를 잘못 읽었고, 개념(컬렉션)을 코드에 적용하지 못했다"가 정확한 표현이다.
  - DDD와 J2EE 원 문서를 읽었다는 것은 본인 답글의 진술뿐이고 어떤 문서인지 링크가 없다 (확인 필요). 아루가 "DDD라는 맥락은 전혀 공부할 이유가 없으니"라고 했으므로 DDD를 깊이 공부했다고 쓰지 않는다.
  - 아루가 스스로 "혼동의 여지가 있었을 것 같네요"라고 완화했다. "리뷰어에게 완전히 틀렸다고 지적받았다"처럼 과장하지 않는다.
  - Repository 축소가 이 논의 때문이라고 본인이 직접 쓴 문장은 없다 (시점상 연결). 축소 후 `ReservationTimeService`가 `findAll()`로 전체 예약을 가져와 메모리에서 거르고 있었고, 사이클2에서 "모든 예약을 들고올 필요가 있을까요?"라고 지적받았다 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381859143). 면접에서 이어질 수 있다.
  - "차이를 조금 더 공부해보셔요" 이후의 추가 학습 기록은 소스에 없다.

## 카드 2. 트랜잭션을 붙이지 않은 이유를 먼저 말했고, 리뷰로 기준을 넓혔다
- 한 줄 요약: 예약 생성에 `@Transactional`을 붙이지 않은 이유를 먼저 설명했지만 트랜잭션을 동시성 도구로만 본 좁은 기준이었다. 리뷰 후 "유스케이스의 작업 단위"라는 기준을 더해 코드와 기록에 반영했다.
- 상황: #511 1차 리뷰에서 아루가 예약 생성 메서드에 트랜잭션이 불필요한지 물었다 (2026-06-09, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381873542).
- 내 행동
  1. 핵심 조건 "같은 슬롯에 예약이 없어야 한다"는 DB `UNIQUE(slot_id)`가 보장하고, 조회 후 생성 사이에 조건이 바뀌는 유스케이스가 없다는 이유로 도입하지 않았다고 답하고, 놓친 부분이 있으면 알려달라고 했다.
  2. `docs/pr-review/cycle2-pr-review-1.md` 10번에 판단 기준(기본 격리 수준 트랜잭션은 조회 후 저장 사이 경쟁을 막지 못한다)과 함께 "추가하지 않는다"는 결정을 적었다.
  3. 아루가 이후 로직이 추가될 때 놓칠 수 있다며 다시 물었고, `@Transactional`을 추가했다. 설계 기록에 "트랜잭션을 바라보는 기준 변화" 절을 쓰고 판단 질문 3개(동시성 제어가 필요한가, 여러 데이터 변경이 함께 성립해야 하는가, 하나의 유스케이스로 유지되어야 하는가)를 남겼다.
- 근거
  - 내 첫 답 (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389726252): "`@Transactional` 추가하여도 크게 변동이 없다고 판단하여 도입하지 않았습니다. 제가 놓친 부분이 있다면 알려주시면 감사하겠습니다..!"
  - 아루 (2026-06-11, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3397874610): "해당 코드는 한 번 작성되고 변경이 발생하지 않는다는 보장이 있을까요?"
  - 내 반영 (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409048130): "트랜잭션을 지금까지 동시성 제어 관점에서만 생각해서, 예약 생성은 UNIQUE 제약으로 충분하다고 판단했습니다."
  - 기록 (`docs/cycle2_record.md`, #511 diff): "앞으로는 트랜잭션을 "동시성 처리 도구"로만 보지 않고, 유스케이스의 작업 단위를 드러내는 설계 요소로도 함께 판단한다."
  - 아루 (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409845268): "Logical transaction, Physical transaction에 대해서 알아보시죠!" / 내 답 (2026-06-15, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3410617388): "같은 트랜잭션이라는 용어를 써도 그 의미가 다르군요..!"
- 연결 원칙: 기술의 등장 배경 이해, 적극적 의견 제시, 피드백 수용
- 쓸 곳: 자소서 개선 피드백 문항에서 카드 1과 묶어 "이유를 먼저 말하는 단계로 넘어갔지만, 그 이유도 검증받아야 했다"는 흐름. 면접의 "트랜잭션은 언제 거나" 질문
- 주의
  - 기준을 넓힌 계기는 리뷰어의 재질문이다. 혼자 깨달은 것처럼 쓰지 않는다.
  - Logical/Physical transaction은 추천만 받았고 공부한 기록은 없다. 면접에서 물으면 답할 수 있게 따로 준비해야 한다.
  - "기본 격리 수준에서는 조회 후 저장 사이 경쟁을 막지 못한다"는 판단을 리뷰어가 맞다 틀리다 평가한 기록은 없다.
  - 1차 리뷰 문서(10번)에는 미도입 판단이 그대로 남아 있어 2차 문서(7번)와 결론이 다르다.

## 카드 3. DB에 숨어 있던 순번 규칙을 도메인으로 올리고, 부하 걱정은 정책으로 풀었다
- 한 줄 요약: "DB에 비즈니스 로직이 들어가면 안 된다"고 말해 왔지만 정작 순번 규칙을 SQL에 넣었던 점을 인정하고 도메인 객체로 옮겼다. 애플리케이션 계산의 성능 우려는 "대기 최대 50개" 정책으로 풀자고 제안했다.
- 상황: #370 1차 리뷰에서 아루가 대기 순번을 SQL 서브쿼리로 계산한 이유와 규칙 변경 시 수정 지점을 물었다 (2026-05-30, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3328014822).
- 내 행동
  1. 순번 규칙을 `ReservationWaitingLine`으로 옮기고, 데이터가 많으면 DB 계산보다 비효율일 수 있다는 트레이드오프를 적었다.
  2. 아루가 한 슬롯에 몇 명이 대기할지 묻자, 방탈출은 취소가 잦지 않고 3~4번 뒤 대기자가 승격될 일도 드물다는 이유로 최대 50개 정도 제한을 제안했다.
  3. 사이클2 설계 기록에서 "대기 수 50개 미만 제한"을 슬롯 테이블 도입 여부를 비교하는 전제로 썼다.
  4. 사이클2에서 SQL `ORDER BY`와 도메인 정렬이 중복됐다는 지적을 받고 정렬의 주인을 `ReservationWaitingLine` 한 곳으로 모았다 (https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381811053 → https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386608982).
- 근거
  - 나 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3331812014): "'DB에 비즈니스 로직이 흘러들어가면 안될 것 같다'고 주장하고 있었지만 정작 제 코드에서는 SQL문에 비즈니스 로직이 섞여있었네요.."
  - 아루 (2026-06-01, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3335315965): "`방탈출 예약 대기`라는 것은 한 슬롯에 최대 몇 명이 대기할 수 있을 것으로 기대하나요? 이것 또한 하나의 도메인 탐구랍니다 😉"
  - 나 (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339840573): "3~4번 이상 순번의 대기자가 승격될 일도 드물 것이라고 생각되어 최대 50개 정도 제한을 걸어보려고 합니다."
  - 아루 (2026-06-02, https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3339933478): "너무 좋네요! 기술적인 구현을 깊게 탐구하는 것도 좋지만, 도메인을 탐구하다보면서 도출되는 추가 정책은 개발자를 훨씬 편하게 만들어주기도 하지요 👍🏻"
  - 아루 (2026-06-09, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381811053): "같은 대기 순서 규칙이 findFirstBySlot과 ReservationWaitingLine 두 군데에 각각 구현돼 있어요."
- 연결 원칙: Dive Deep, Stay Humble, 피드백 수용
- 쓸 곳: 피드백 메모의 강점("도메인을 파악해 정책으로 푸는 해법")을 뒷받침하는 PR 근거. 면접의 "성능과 객체지향 중 무엇을 택했나" 질문
- 주의
  - 50개 제한은 세 PR의 코드 어디에도 구현된 흔적이 없다. "제한을 구현했다"가 아니라 "정책으로 제안하고 설계 판단의 전제로 썼다"까지만 쓴다.
  - 답글은 "최대 50개 정도", 설계 기록은 "50개 미만"이다. "50명"이라는 표현은 소스에 없다.
  - 대기 제한 아이디어는 "크루원과 이야기를 나누던 중" 나온 주제라고 본인이 밝혔다. 혼자 떠올린 것처럼 쓰지 않는다.
  - 순번 규칙은 사이클2에서도 SQL에 절반이 남아 다시 지적받았다. #576 JPA 기록에서는 순번을 JPQL 서브쿼리로 계산하는 실험을 했다 (관찰 테스트에서만 사용). "한 번에 깔끔하게 옮겼다"로 쓰지 않는다.

## 카드 4. 리뷰를 반영하다 클래스를 늘렸고, 되돌려 도메인에 책임을 내렸다
- 한 줄 요약: private 메서드를 경계하라는 리뷰에 서비스와 팩토리를 새로 만들어 구조가 복잡해졌다. 아루의 경고를 받고 둘 다 지운 뒤, 승급 규칙을 도메인 객체로 옮겼다.
- 상황: #511에서 예약 취소와 대기 승급 로직이 `ReservationService`의 private 메서드로 쌓였다.
- 내 행동
  1. `ReservationCancellationService`, `ReservationFactory`로 책임을 분리했다.
  2. 아루가 구조 복잡화를 경계하라고 하자 같은 날 둘을 제거하고, 첫 대기 선택은 `ReservationWaitingLine.first()`, 승급 예약 생성은 `ReservationWaiting.toReservation()`으로 옮기겠다고 답했다.
  3. 리뷰 기록 문서 9번에 "별도 객체는 역할이 분명할 때만 유지한다"는 판단 기준을 적었다.
  4. 빈약한 도메인 모델 글을 받은 뒤 확정 예약과 대기 줄을 함께 보고 취소 결과를 결정하는 `ReservationSlotBooking`을 추가했다.
- 근거
  - 아루 (2026-06-09, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3381892567): "private 메서드가 생겨나는 것에 경계하세요."
  - 나 (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3386534802): "취소/승급 흐름은 `ReservationCancellationService`로 분리하고, `Reservation.createNew`, `reservation.withSlot` 호출과 예외 변환은 `ReservationFactory`로 분리했습니다."
  - 아루 (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3388508787): "코드리뷰를 반영하시면서 구조가 더 복잡해지는 방향을 경계해주세요." / "Factory / 별도 Cancel Service가 필요한 상황일까요?"
  - 나 (2026-06-10, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3389865328): "도메인 객체를 좀 더 잘 활용해보는게 좋겠네요."
  - 기록 (`docs/pr-review/cycle2-pr-review-1.md` 9번, #511 diff): "별도 객체는 역할이 분명할 때만 유지한다."
  - 나 (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409043521): "남겨주신 글에서 묘사하는 빈약한 도메인 모델의 특징이 제 코드에서 많이 보이네요.."
- 연결 원칙: 피드백 수용, Raise the Bar, Stay Humble
- 쓸 곳: 면접의 "약점, 보완점" 질문(리뷰 반영 때 코드가 비대해지는 경향과 대응). 피드백 메모 보완점의 PR 근거
- 주의
  - 되돌린 뒤에도 머지 직전에 "클래스를 나누는 기준은 역할과 생명주기 등 명확하고 일관성있는 방향이어야 합니다"라는 코멘트가 남았다 (2026-06-14, https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409848692). 완전히 해결된 이야기로 쓰지 않는다.
  - #576에서 `ReservationSlotBooking`, `ReservationCancellation`이 `ReservationCancellationResult`로 바뀌었지만 이유는 기록이 없다.
  - "관성적 3계층" 피드백 원문은 소스에 없다.

## 카드 5. 락을 쓰지 않은 이유를 먼저 적고, 판단 기준을 물었다
- 한 줄 요약: 사이클2에서 예약과 대기의 동시성을 UNIQUE 제약으로 막고 비관적 락은 보류한 근거를 PR 본문과 설계 기록에 먼저 적은 뒤, 리뷰어에게 실무 판단 기준을 질문했다.
- 상황: #511, 예약 취소 시 첫 대기 승격과 동시 요청 처리.
- 내 행동
  1. 선택지(UNIQUE 제약 + 승격 흐름만 트랜잭션 vs 슬롯 row 락으로 전부 직렬화)를 비교하고, 예약과 대기는 요청 의도가 다르다는 이유로 예약 실패를 대기로 자동 연결하지 않았다.
  2. 락을 도입할 조건(수동 승인, 관리자 강제 승격 등)과 데드락을 피할 락 순서(`slot -> reservation -> reservation_waiting`)를 미리 적었다.
  3. 동시 예약, 같은 이름 동시 대기, 다른 이름 동시 대기를 테스트 3개로 검증했다. 롤백 테스트는 자연스러운 실패 지점이 없다는 이유로 보류하고 그 이유를 기록했다.
- 근거
  - #511 본문 (2026-06-08): "예약 생성은 reservation.slot_id UNIQUE 제약으로 하나만 성공하도록 하고, 대기 신청은 reservation_waiting(slot_id, name) UNIQUE 제약으로 같은 이름의 중복 대기를 막도록 했습니다."
  - #511 본문: "직렬화는 결국 성능을 일부 포기하는 트레이드 오프가 존재한다는 점을 고려하여 이번 단계에서는 도입하지 않았습니다."
  - #511 본문: "“발생 가능성은 낮지만 발생하면 데이터가 어긋날 수 있는 상황”을 어느 시점부터 반드시 락이나 격리 전략으로 해결해야 한다고 보시는지"
  - 아루 (2026-06-09, #511 리뷰 본문): "여러 문제 상황에서 어떤 선택지가 있었는지, 루디는 왜 그런 선택을 하셨는지를 앞으로의 리뷰에 녹여주시면 되겠습니다."
- 연결 원칙: 적극적 의견 제시, 기술의 등장 배경 이해, 빠른 실행과 검증
- 쓸 곳: 자소서 개선 피드백 문항의 보조 근거("선택지, 이유, 결정" 순서로 쓰기 시작한 장면). 면접 동시성 질문
- 주의
  - 예약 취소 중 대기 신청이나 대기 취소가 동시에 일어나는 경우는 해결하지 않았다고 본인이 명시했다.
  - 아루가 "(취소하면서 승급하는 경우에는 현재 어떻게 처리되어 있는지 확인해보셔도 좋겠습니다 ㅎㅎ)"라고 남겼지만 확인 결과 기록은 없다.
  - 비관적 락은 실제로 적용해 본 것이 아니라 도입 조건만 정해 둔 것이다.
  - 사이클1에서는 동시성 처리를 페어 의견에 따라 사이클2로 미뤘다 (#370 본문).

## 카드 6. 판단 기준을 먼저 적는 기록 형식을 만들었다
- 한 줄 요약: 사이클2부터 리뷰마다 "받은 리뷰 / 판단 기준 / 해결 내용"을 적었고, 구현 전 사전학습 기록과 JPA 관찰 기록에서는 예측과 결과를 비교하는 형식을 썼다.
- 상황: #370 머지 전후부터 #576까지.
- 내 행동
  1. `docs/cycle2-record.md` "사이클2 사전학습 기록": 대기 승인 기능을 만들기 전에 기능별로 함께 바뀌는 데이터, 중간 실패 시 상태, 사용자가 보게 되는 것을 표로 정리했다.
  2. `docs/pr-review/cycle2-pr-review-1.md`, `-2.md`: 리뷰 항목마다 판단 기준을 적고 나서 해결 내용을 적었다. README에는 사이클1 머지 때 받은 코멘트를 따로 목록으로 두고 반영했다.
  3. `docs/jpa_mission.md`: 영속성 컨텍스트 관찰 테스트 6개를 "시도한 코드 / 예측한 동작 / 실제 동작 / 왜 다른가"로 정리했다.
- 근거
  - `docs/pr-review/cycle2-pr-review-2.md` 템플릿 (#511 diff): "판단 기준: 현재 코드와 도메인 규칙을 기준으로 왜 수정이 필요한지 적는다."
  - `docs/cycle2-record.md` (#370 diff, 머지 2026-06-06): "대기 승인 기능의 핵심은 `@Transactional`을 어디에 붙일지가 아니라, "예약 전환과 승인된 대기 삭제는 사용자가 하나의 사건으로 인식한다"는 점이다."
  - `docs/cycle2_record.md` (#511 diff): "사용자가 실제로 기다리는 대상은 무엇인가?"
  - `docs/jpa_mission.md` (#576 diff, PR 2026-06-18): "예측한 동작: `save()`를 안 했으니 DB는 바뀌지 않을 것이라 예상" / "실제 SQL/동작: 커밋 시점에 `UPDATE reservation SET slot_id = ? WHERE id = ?`가 자동으로 반영됨"
- 연결 원칙: 기술의 등장 배경 이해, Raise the Bar, 빠른 실행과 검증
- 쓸 곳: 자소서 개선 피드백 문항에서 "습관을 고치려고 무엇을 했나"(행동) 부분
- 주의
  - 문서별 작성 날짜는 알 수 없다. PR 생성일과 머지일만 확인된다.
  - `docs/jpa_mission.md`에는 "이 샌드박스에서는 Gradle 실행이 막혀 직접 수치를 캡처하지 못했다", "이 샌드박스에서는 JPQL 실행 결과를 직접 캡처하지 못했지만"이라는 문장이 있다. 직접 실행하고 관찰했는지, 문서를 어떻게 작성했는지 본인이 확인한 뒤에만 쓴다.
  - 이 형식이 사이클1 이전부터 있었는지는 이 소스로 알 수 없다.

---

## 자소서 개선 피드백 문항에 쓸 때의 흐름 (근거가 있는 범위)
1. 전: Repository라는 이름을 골랐고 근거도 찾았지만, 출처(`@Repository` Javadoc)를 잘못 읽었고 개념을 코드에 적용하지 못했다 (카드 1).
2. 계기: 리뷰어가 원문을 짚고 "같은 선상이 아니다"라고 정정했다. 다음 날 근거를 찾은 과정과 오독을 공개 답글로 정리했다 (카드 1).
3. 후: 사이클2에서는 트랜잭션, 동시성 선택의 이유를 먼저 말하고 질문했다. 다만 그 이유도 좁았던 부분(트랜잭션 = 동시성 도구)을 리뷰로 넓혔다 (카드 2, 5).
4. 행동: "판단 기준"을 먼저 적는 기록 형식을 만들었다 (카드 6. 단, jpa_mission.md 관련 주의 확인 후 사용).
