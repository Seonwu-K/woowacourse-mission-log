# 장기 (레벨1)

- PR: [사이클1](https://github.com/woowacourse/java-janggi/pull/256) · [사이클2](https://github.com/woowacourse/java-janggi/pull/351) / 최종 코드: [step2](https://github.com/Seonwu-K/java-janggi/tree/step2)
- 핵심 질문: 복잡한 도메인을 객체로 어떻게 모델링하는가?

## 1. 상태는 한 곳에, 판단은 주인에게
기물의 위치처럼 변하는 정보를 여러 객체가 나눠 가지면 서로 맞추는 일이 생긴다. 그래서 위치는 `Board`만 관리하게 했다. 대신 상태를 모은 객체가 모든 판단을 떠안지 않게, 그 상태로 하는 판단은 판단의 주인에게 나눠 준다. "왕이 잡히면 끝"이라는 게임 규칙은 실행 흐름(Runner)이 아니라 `Game`이 안다.
- 코드: `Map<Position, Piece>`, `Piece.canOccupy()`, `Game.move()`가 `TurnResult`를 돌려줌
- 링크: [PR 본문](https://github.com/woowacourse/java-janggi/pull/256) · [Board 과부하 리뷰](https://github.com/woowacourse/java-janggi/pull/256#pullrequestreview-4033919617) · [게임 규칙의 위치](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067783422)

## 2. Tell, Don't Ask를 어디까지 적용할까
데이터의 주인이 해야 할 판단을 밖에서 대신 하면 위반이다. 주인과 상관없는 관심사가 값을 읽어 가는 것은 괜찮다. 모든 조회를 메시지로 바꾸면 상관없는 관심사가 객체 안으로 들어온다.
- 코드: 다음 위치는 `Direction.move()`, 다음 턴은 `TeamColor.next()`. 점수는 `PieceScoreCalculator`가 밖에서 조합하는 구조를 유지
- 링크: [Direction](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026314569) · [점수 계산이 TDA 위반인지 질문](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3062799178)

## 3. 조건문 대신 다형성, 남은 분기의 위치
분기 기준이 타입이나 역할이면 다형성, 단순한 값이면 조건문을 둔다. 다형성으로 바꿔도 "어떤 타입에 어떤 구현을 붙일지"는 어딘가에 남으니 그 위치까지 정한다. 쓰지 않는 확장 코드는 미리 넣지 않는다.
- 코드: `MoveStrategy` 구현체, 포 규칙은 `CannonMoveStrategy` 안에, 궁·사 전략은 하나로 합침, 타입별 매핑은 `MoveRule`의 `EnumMap`
- 링크: [포 규칙](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3037972352) · [궁·사 통합](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038127806) · [MoveRule](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071563826) · [쓰지 않는 moveCount](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026904646)

## 4. 도메인과 저장소 분리
도메인은 저장소 구현을 모르고, SQL을 고쳐도 도메인은 그대로여야 한다. 언제 저장할지는 흐름을 아는 쪽이 정한다. 의존은 전략이나 DB 같은 바깥에서 도메인 쪽으로 향한다.
- 코드: `GameRepository` 인터페이스와 `H2GameRepository`, DB id는 `Game`이 아니라 `SavedGame`이 가짐, `FormationStrategyFactory`로 의존 방향을 바꿈
- 링크: [DB id 위치](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071163697) · [의존 방향](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070910096) · [사이클2 기록](https://github.com/Seonwu-K/java-janggi/blob/step2/docs/cycle2.md)

## 5. 인터페이스 default와 추상 클래스
상태 없이 행위만 공유하면 인터페이스의 default 메서드로 충분하다. 공통 절차를 고정하고 일부 단계만 바꾸게 하려면 추상 클래스를 쓴다.
- 코드: `MoveStrategy.makeRoutes()`는 default, `InitialFormationStrategy.setUpPieces()`는 final
- 링크: [MoveStrategy 질문과 답](https://github.com/woowacourse/java-janggi/pull/256#pullrequestreview-4033919617) · [상차림 전략](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038045870)

## 6. 불변 객체, record, Optional
record는 코드가 줄어서가 아니라 "이 타입이 값인가"로 판단한다. 검증 규칙을 가진 `Position`은 class로 두었다. 값이 없다는 것은 null 대신 Optional로 드러낸다.
- 코드: `MovePath`, `Route`, `PiecePosition`, `TurnResult`는 record, 빈 칸은 `Optional<Piece>`
- 링크: [Map.Entry 대신 PiecePosition](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038092508)

## 7. Comparable은 기본 순서가 있을 때만
`Comparable`은 그 타입에 누구나 동의할 기본 순서가 있을 때 구현한다. 출력할 때만 쓰는 정렬은 별도 비교 메서드로 둔다.
- 코드: `Position.compareBoardOrder()`
- 링크: [Comparable 검토](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026870390)

## 8. 정적 팩토리와 캐싱
정적 팩토리는 생성을 제어할 이유가 있을 때 쓴다. 캐싱은 값이 유한하고, 불변이고, 반복해서 참조될 때 한다.
- 코드: `Position.of()`가 미리 만든 90칸에서 꺼내 줌, `Palace` 연결 그래프를 static으로 캐싱
- 링크: [PR 본문](https://github.com/woowacourse/java-janggi/pull/256) · [Palace 캐싱](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070988271)

## 다시 볼 것
- `CannonMoveStrategy`는 아직 `getPieceType()`을 묻는다. `Piece`가 직접 답하게 하려면?
- `MoveRule`을 static 유틸로 둘지, 주입받을지
- domain 패키지에 있는 `SavedGame`, 매 턴 DELETE → INSERT, 호출마다 새로 여는 커넥션
- 범위를 검증하는 record인 `Row`, `Column`과 class인 `Position`의 기준
