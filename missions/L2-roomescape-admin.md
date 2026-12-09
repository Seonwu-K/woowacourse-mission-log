# 방탈출 예약 관리 (레벨2)

- PR: [방탈출 예약 관리](https://github.com/woowacourse/spring-roomescape-admin/pull/437) / 최종 코드: [seonwu-k](https://github.com/Seonwu-K/spring-roomescape-admin/tree/seonwu-k)
- 미션: 예약 API 1~4단계(웹 요청과 응답 → DB 연동 → 시간 관리 → 계층 분리)와 학습법 다듬기

## 1. 계층별 책임
"저장하고 다시 조회해서 돌려준다"처럼 순서를 정하는 일은 단순 CRUD처럼 보여도 비즈니스 흐름이고 서비스가 맡는다. 서비스가 필요한지는 "로직이 있는가"가 아니라 "이 흐름을 누가 책임지는가"로 판단한다. 도메인 규칙 검증도 레포지토리가 아니라 서비스에 둔다.
- 코드: `ReservationService` 추가, timeId 검증을 `validateTimeId()`로 옮김
- 링크: [흐름의 책임](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3176243564) · [서비스 추가 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/651a54c20c182c522f39e2d1d8d6ad1a2baac4ce) · [검증 이동 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/438cfcdc2ee27234cf5f8e512a9fe4d67afaee4c)

## 2. DAO와 Repository
둘 다 데이터 접근을 분리하지만 지키려는 대상이 다르다. DAO는 데이터 소스가 바뀌어도 같은 API를 쓰려고, Repository는 도메인 객체를 컬렉션처럼 다뤄 쿼리 때문에 도메인 규칙이 흔들리지 않게 하려고 나왔다. 반환 타입(DTO면 DAO, 도메인 객체면 Repository)과 테이블을 의식하는지로 구분하기로 했다. 이름을 정할 때는 그 개념이 나온 배경부터 찾는다.
- 코드: `Reservation`을 돌려주는 `JdbcReservationRepository`
- 링크: [log-01](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-01.md) · [log-02](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-02.md)

## 3. 학습법: 범위, 제외 목록, 시간 제한, 종료 기준
학습을 시작하기 전에 무엇을, 어디까지, 언제까지 볼지 정한다. 끝났는지는 자료를 덮고 설명할 수 있는지로 판단한다. 구조를 잡을 때는 다이어그램 대신 한 줄짜리 흐름 글로도 충분했다. 기술을 비교할 때는 내가 아는 방식과 견주고 한계와 대안까지 찾아야 선택 근거가 생긴다.
- 링크: [학습법 v1 → v3](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/README.md) · [log-03](https://github.com/Seonwu-K/spring-roomescape-admin/blob/seonwu-k/docs/study-log/log-03.md) · [딥다이브 순서](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171803578)

## 4. 기술은 쓰는 이유까지 알고 고른다
예제에서 가져온 기술도 어떤 문제를 풀려고 나왔는지 확인해야 내가 고른 이유를 말할 수 있다. `RowMapper`는 행을 객체로 바꾸는 규칙을 SQL 실행과 분리해 여러 쿼리에서 다시 쓰려고 쓴다.
- 링크: [RowMapper](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177523953)

## 5. FK를 객체로 옮기기
FK로 연결된 테이블은 id만 들고 있을지, 참조하는 객체를 상태로 가질지 정해야 한다. `Reservation`이 `ReservationTime`을 갖게 하고, JOIN 결과를 RowMapper에서 한 번에 조립했다.
- 링크: [JOIN 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/cc146bd7043fe6282e0d62ebd71879ba2e953f79)

## 6. 인터페이스와 DI
구현체를 직접 만들지 않고, 빈 등록과 생성자 주입으로 연결한다. 인터페이스가 있으면 저장 방식이 바뀌어도 새 구현 클래스만 끼우면 된다.
- 코드: 메모리 저장소에서 JDBC로 바꿀 때 새 클래스만 추가
- 링크: [교체 범위](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3172717690) · [생성자 주입 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/3996944c00b7f4e605208f02938fb7672f237f52)

## 7. 요청 DTO는 컨트롤러에서 푼다
요청 DTO가 레포지토리까지 내려가면 API 스펙이 바뀔 때 레포지토리까지 고쳐야 한다.
- 코드: `create(String name, LocalDate date, Long timeId)`로 값만 넘김
- 링크: [DTO 경계 리뷰](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171781094)

## 8. 상태 코드와 주어진 테스트
생성은 201, 본문 없는 삭제는 204로 정했다. 미션이 준 테스트는 가이드이므로, 기준이 분명하면 테스트를 고치고 이유를 남긴다. 깨진 테스트는 주석으로 남기지 않는다.
- 링크: [201/204 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/405556b2e977ff8b66c680ff4c687924893f06f3) · [테스트 복구 커밋](https://github.com/woowacourse/spring-roomescape-admin/commit/e46ba408e1dee274f30cd3e8b28a8f1afb13aaf5)

## 다시 볼 것
- 저장 직후 `findById()`로 다시 조회하는 방식(쿼리 2회)이 괜찮은가
- 예약이 예약 시간을 FK 값으로 가질 때와 객체로 가질 때의 차이
- 서비스가 `JdbcReservationTimeRepository` 같은 구체 클래스에 의존하지 않게 하는 방법
