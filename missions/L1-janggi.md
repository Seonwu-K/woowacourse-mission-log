# 장기 (레벨1)

- 미션: 사이클1 보드 초기화 + 기물 이동(페어) → 사이클2 궁성·점수·종료 + DB 적용(개인)
- PR: [사이클1](https://github.com/woowacourse/java-janggi/pull/256) · [사이클2](https://github.com/woowacourse/java-janggi/pull/351)
- 핵심 질문: 복잡한 도메인을 객체로 어떻게 모델링하는가?

## 학습 포인트

### 1. 상태의 위치와 책임 분배

변하는 정보(기물의 위치)를 여러 객체가 나눠 가지면 둘을 맞추는 일이 생긴다. 그래서 상태는 한 객체에 모으고, 그 상태를 쓰는 행동도 같은 객체에 둔다. 다만 상태를 한 곳에 모으면 다른 객체들이 그 객체에 값을 물어보는 일이 늘어난다. 상태를 어디에 둘지 정한 다음에는 "그 상태로 하는 판단을 누가 할지"까지 나눠야 한다.

- 미션에서: 사전 학습 때는 기물이 자기 위치를 갖고 보드도 위치를 모아 두는 안을 놓고 동기화 문제를 고민했다. 페어와 처음 만든 `Board`는 `Map<Piece, Position>`이었는데, 테스트를 쓰다 보니 같은 종류의 기물을 구분할 ID가 필요해졌다. 페어의 제안으로 `Map<Position, Piece>`로 바꾸고, 위치 상태는 `Board`만 관리하게 했다. PR 본문에는 기물이 자기 위치를 들고 있으면 상태 동기화가 어려워진다는 이유를 적었다. ([PR 본문](https://github.com/woowacourse/java-janggi/pull/256))
- 미션에서: 그 대신 `Board`가 `getBlockingPieces()`, `getDestinationPiece()`로 판정 재료를 꺼내 주고, `Piece`는 모든 판단을 `MoveStrategy`에 넘기는 모양이 됐다. PR에 이 구조가 Tell, Don't Ask에 맞지 않는 것 같다고 적었고, 제나는 `Board`가 이동 판정까지 맡아 과부하이고 `Piece`는 스스로 판단하는 것이 없다고 정리했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#pullrequestreview-4033919617)) `Piece`에 `isSameTeam()`, `isEnemy()`, `canOccupy()`(목적지에 아군이 있으면 못 간다)를 옮기고, `Board`의 판정 보조 메서드는 `private`으로 바꿨다.
- 미션에서: `Board`가 `isInsideBoard()`로 경로를 한 번 더 걸렀는데, `Position`이 생성될 때 이미 범위를 검증하고 있었다. 생성할 때 보장되는 조건은 사용할 때 다시 검사하지 않아도 된다. 이 필터를 지웠다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012696160) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3027040077))
- 미션에서(사이클2): `GameRunner.playTurn()`이 "왕이 잡히면 끝, 아니면 턴을 넘긴다"는 규칙을 직접 알고 있었다. 제나는 "장기의 규칙"은 `Game`이 알게 하자고 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067783422)) `Game.move()`가 `MoveResult.capturedKing()`을 보고 `finish()`나 `advanceTurn()`을 고르고 `TurnResult`를 돌려주게 바꿨다. `GameRunner`에는 입력 → `game.move()` → 출력 → 저장 순서만 남겼다. 선택 가능한 기물과 경로 조회는 사용자에게 무엇을 보여 줄지에 대한 판단이라 Runner에 둬도 된다는 답을 받았다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073644600))
- 미션에서(사이클2): `Board.move()`는 잡힌 기물을 지우지 않고 `put()`으로 덮어써서 없애고 있었다. 동작은 맞지만 상태 변경이 부수효과에 숨어 있었다. `pieces.remove()`를 따로 호출하도록 고쳤다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067785221))

### 2. Tell, Don't Ask를 어디까지 적용할지

값을 꺼내 밖에서 계산하면 그 계산 규칙이 객체 밖으로 흩어진다. 다음 위치나 다음 턴처럼 데이터를 가진 객체가 답해야 하는 판단은 그 객체에게 메시지로 시킨다. 하지만 모든 조회를 메시지로 바꾸면, 객체와 상관없는 관심사가 그 객체 안으로 들어온다. 사이클2에서 얻은 기준은 이렇다. 데이터의 주인이 해야 할 판단을 밖에서 대신 하면 위반이고, 주인과 무관한 관심사가 값을 읽어 가는 것은 괜찮다.

- 미션에서(사이클1): `Position`이 `Direction`의 값을 꺼내 더하고 있었다. 구현을 먼저 끝내려고 타협하다 캡슐화가 깨진 코드였다. 다음 위치 계산을 `Direction.move(Position)`으로 옮기고, `Position.next()`는 그 메서드를 호출만 하게 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012603037) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026314569))
- 미션에서(사이클1): `TurnManager`가 다음 차례가 어느 팀인지 알고 있었다. `TeamColor.next()`를 만들고, `TurnManager.advanceTurn()`은 `currentTurn.next()`만 호출하게 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036699711) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3037643027))
- 미션에서(사이클2): 점수는 점수표(`PieceScorePolicy`)와 계산(`PieceScoreCalculator`)으로 나눴지만, 계산기가 여전히 `Board`에서 기물 목록을 꺼내 `PieceType`으로 점수를 매겼다. 이게 TDA 위반인지 코드에 직접 코멘트로 물었다. ([질문](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3062799178)) 제나의 답은 이랬다. `Piece`에 점수를 물으면 `Piece`가 자기 관심사가 아닌 점수에 의존하고, `Board`에 물으면 `Board`가 점수 정책을 알아야 한다. 읽기 전용 조회는 밖에서 조합하는 편이 각 객체의 책임을 지킨다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069930249)) 그래서 이 분리는 그대로 두었다.
- 미션에서(사이클2): 반대로 `OutputView`가 점수를 계산하던 코드는 계층이 맞지 않았다. 계산은 `GameRunner`로 옮기고, View는 계산된 값을 받아 출력만 하게 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069976705))

### 3. 조건문 대신 다형성, 그리고 남은 분기의 위치

같은 역할을 하는 객체를 타입으로 나눠 if/switch를 쓰면, 타입이 늘어날 때마다 그 분기를 고쳐야 한다. 이 미션에서 정한 규칙은 "분기 기준이 타입이나 역할이면 다형성, 단순한 값 분기면 조건문 유지"였다. 다형성으로 바꿔도 "어떤 타입에 어떤 구현을 붙일지" 정하는 분기는 어딘가에 남는다. 그 분기를 누가 갖는지까지 봐야 했다.

- 미션에서: 기물별 이동 규칙을 `MoveStrategy` 구현체(`RookMoveStrategy`, `CannonMoveStrategy` 등)로 나누고, `Piece`는 전략에 넘기기만 했다.
- 미션에서: 포의 다리 규칙 때문에 바깥에서 `isSameType()`으로 포인지 확인하고 있었다. 제나는 이것이 "구조적으로 instanceof와 다르지 않습니다"라고 짚었다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036707117)) 포 규칙을 `Piece` 공통 행위로 올리는 안, `Cannon extends Piece`로 상속하는 안, 전략 안에 모으는 안을 비교했다. 앞의 두 안은 기물 차이를 표현하는 곳이 여러 군데로 퍼진다. 그래서 `CannonMoveStrategy` 안에 `isValidBridge()`, `isCapturableTarget()`을 두었다. ([답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3037972352)) 제나는 방향은 맞지만 여전히 `getPieceType()`을 묻고 있다고 남겼다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3047919289))
- 미션에서: 왕과 사의 이동 전략이 완전히 같았다. 분리할 때와 합칠 때의 장단점을 나눠 적었고, 지금 규칙에서 둘이 달라질 일이 없으니 분리는 YAGNI에 가깝다고 판단했다. 그래서 `PalaceMoveStrategy` 하나로 합쳤다. ([답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038127806))
- 미션에서(사이클2): 궁성 규칙을 넣으면서 `Piece`가 "궁·사는 궁성 경로만, 차·포·졸은 기본 경로에 궁성 경로 추가"를 직접 분기했다. 궁성 규칙을 `Optional` 필드로 들고 있었고, 모든 구체 전략도 직접 생성했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067775827) · [리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069968877)) `MoveRule`을 만들어 `PieceType → MoveStrategy`, `PieceType → PalaceRouteRule` 매핑을 `EnumMap`으로 옮겼다. 궁성 규칙이 없는 기물은 `getOrDefault()`로 빈 리스트를 돌려주는 람다를 받게 해서 `Optional` 필드를 없앴다. ([답글](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071563826))
- 미션에서: 미리 확장해 둔 코드도 비용이었다. 사이클2를 가정하고 넣었지만 쓰지 않는 `moveCount` 변수가 있었다. 제나는 요구사항이 추가됐을 때 얼마나 고쳐야 하는지 겪어 보는 데서 배울 것이 있다고 했다. 변수를 지우고, 설계는 사이클 범위에 맞추기로 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012662174) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026904646))
- 미션에서: 사이클2를 마치고 `docs/cycle2.md`에 기존 코드를 고친 곳을 셌다. 궁성 이동은 3곳, 점수는 2곳(`GameRunner`, `OutputView`)이었다. 종료와 복구는 `GameRunner`, `Main`, `Board`, `TurnManager` 4곳을 크게 고쳤다. 사이클1보다 수정 범위가 줄었다고 판단했지만, 상태를 모아 둔 `Board`는 기능이 늘 때마다 손댈 수밖에 없었다.

### 4. 도메인과 저장소 분리

사이클2 토론에서 세운 기준은 세 가지다. 도메인은 저장소 구현체를 모른다. SQL을 고쳤을 때 도메인도 고쳐야 하면 둘이 섞인 것이다. 저장소는 비즈니스 흐름을 모르고, 언제 저장할지는 흐름을 아는 쪽이 정한다. 의존 방향도 같은 원리다. 전략이나 DB 같은 바깥 쪽이 도메인에 의존한다.

- 미션에서: `domain.game.GameRepository` 인터페이스를 두고, H2 구현인 `database.H2GameRepository`는 따로 뒀다. 테이블은 `game_session`(상태, 현재 턴)과 `piece_snapshot`(행, 열, 진영, 기물 종류) 두 개다. `Board`, `Piece`, `Position`을 테이블과 1:1로 맞추지 않고, 기물 하나를 한 행으로 펼쳐 저장했다. 스키마가 바뀌어도 영향은 `H2GameRepository`와 `schema.sql`에서 끝난다고 `docs/cycle2.md`에 적었다.
- 미션에서: 저장 시점은 저장소가 아니라 `GameRunner`가 정한다. 매 턴 `game.move()`를 호출한 다음에 `gameRepository.save()`를 부른다.
- 미션에서: 처음에는 `Game`이 `Long id`를 갖고, 저장한 뒤에 id를 주입받았다. 제나는 식별자가 나중에 바뀌는 가변 상태가 된다는 점을 먼저 짚었고, 다음 날 이 id가 DB를 위한 값인지 물었다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067788660) · [리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069941626)) 처음에는 저장 후 새 `Game`을 돌려주려 했다. 그런데 그렇게 해도 `Game`이 DB id를 알아야 했다. 그래서 id는 `SavedGame(id, game)` record가 들게 하고 `Game`에서는 뺐다. ([답글](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071163697))
- 미션에서: 도메인 패키지의 `FormationType`이 상차림 전략 패키지에 의존하고 있었다. 의존 방향을 의식하지 못하고 쓴 코드였다. `strategy.formation.FormationStrategyFactory`가 `FormationType`을 전략에 연결하게 해서 의존을 전략 → 도메인으로 바꿨다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067778351) · [답글](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070910096))

### 5. 인터페이스와 추상 클래스

상태 없이 행위만 공유하면 인터페이스의 `default` 메서드로 충분하다. 공통 절차를 고정하고 그중 일부 단계만 하위 타입이 바꾸게 하려면 추상 클래스가 맞다. 이 미션에서 정한 규칙에도 "추상 클래스, 인터페이스, 컴포지션을 비교한 뒤에 상속을 쓴다"는 항목이 있었다.

- 미션에서: `MoveStrategy`는 구현체가 `getPaths()`만 정의하고, 경로를 실제 좌표로 바꾸는 `makeRoutes()`는 `default` 메서드로 두었다. 인터페이스를 이렇게 쓴 것이 처음이라 추상 클래스가 나았는지 PR에서 물었다. 제나는 상태 없이 행위만 공유하고 있으니 인터페이스 `default`가 적절하다고 답했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#pullrequestreview-4033919617))
- 미션에서: 상차림 4종은 상과 마의 배치만 다르다. `InitialFormationStrategy` 추상 클래스에서 `setUpPieces()`를 `final`로 고정하고, `setupFormation()`만 하위 클래스가 구현하게 했다. 리뷰 후에는 하위 클래스에 남아 있던 팀별 `if`를 `findBackRankRow()` 기준의 상대 거리 계산으로 바꿨다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036704301) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038045870))

### 6. 불변 객체와 record, null 대신 Optional

값을 표현하는 객체는 불변으로 둔다. 규칙으로는 setter를 두지 않고 필드는 `final`을 기본으로 한다. record는 데이터만 담는 클래스를 간결하게 만들기 위한 문법이다. 코드가 줄어든다는 이유만으로 쓰지 않고, 이 타입이 값인지 도메인 규칙을 가진 객체인지 먼저 본다. "값이 없음"은 `null` 대신 `Optional`로 드러낸다.

- 미션에서: `MovePath`(이동 규칙 템플릿)와 `Route`(시작점, 도착점, 중간 칸)는 이동을 설명하는 값이라 record로 만들었다. 페어와 `Position`도 record로 만들자는 이야기가 나왔다. 그런데 둘 다 record를 언제 쓰는지 정확히 몰라서 공식 문서를 같이 찾아봤다. 보드 크기에 맞는지 검증하는 규칙을 가진 `Position`은 class로 두었다. (`docs/cycle1_mission_record.md`, 레벨1 회고 글)
- 미션에서: `Board`가 `Map.Entry`를 그대로 반환해서 호출부가 컬렉션 구현에 묶여 있었다. 별도 로직이 없으면 감쌀 필요가 없다고 판단했던 코드였다. 위치와 기물을 묶은 `PiecePosition` record를 만들었다. 이제 호출부는 `getKey()/getValue()` 대신 `position()/piece()`만 쓴다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036719296) · [답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038092508))
- 미션에서: 사이클2의 결과 값들도 record로 만들었다. `MoveResult`, `TurnResult`(정적 팩토리 `inProgress()`, `finished()`), `PieceScore`, `SavedGame`이다.
- 미션에서: 보드 출력에서 빈 칸을 `orElse(null)`로 넘기던 코드를 `Optional<Piece>`를 그대로 넘기게 바꿨다. 중간 기물 조회도 `Optional::stream`으로 모았다. 한편 `Position.equals()`의 `o == null` 검사는 도메인 상태를 null로 표현하는 코드가 아니라 동등성 비교 계약을 지키는 코드다. 그래서 그대로 두었다. (`docs/cycle1_mission_record.md`)

### 7. Comparable과 natural ordering

`Comparable`은 클래스의 natural ordering, 즉 그 타입의 기본 순서를 정한다. 그 타입에 누구나 동의할 기본 순서가 있을 때 구현한다. 특정 화면이나 사용처를 위한 정렬은 별도 비교 메서드나 `Comparator`로 둔다.

- 미션에서: `Board`가 `Position`의 행과 열을 꺼내 정렬하고 있었다. 제나는 좌표 비교를 `Position`이 하도록 `Comparable`을 구현해 보자고 했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012651495)) 써 본 적 없는 인터페이스라 Java 21 API 문서의 정의부터 읽었다. 행·열 정렬은 기물 목록과 선택지를 출력하는 맥락에서만 쓰는 순서였다. 그래서 `Position`의 기본 순서로 보기는 어렵다고 판단해 별도 비교 메서드를 제안했다. ([답글](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026870390)) 제나도 이 상황은 `Comparable`의 조건을 만족하지 않는다고 동의했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036686660))
- 바뀐 코드: `Position.compareBoardOrder()`를 만들고 `Board.findPiecesByTeam()`, `findAllPieces()`의 정렬에서 쓴다. 비교 책임을 `Position`에 둔다는 리뷰의 의도는 그대로 따르고, 방법만 바꿨다.

### 8. 정적 팩토리와 캐싱

정적 팩토리는 이름을 붙이는 편의보다 생성을 제어할 이유가 있을 때 쓴다. 검증한 뒤 만들어 둔 인스턴스를 돌려주는 경우가 그렇다. 캐싱은 값이 유한하고, 불변이고, 반복해서 참조될 때 맞다.

- 미션에서: 이전 미션에서는 편의를 위해 쓴 정적 팩토리를 지적받고 생성자로 바꿨었다. 이번에는 테코블 글로 정적 팩토리의 이점을 먼저 확인했다. `Position.of()`는 범위를 검증한 뒤 90칸을 미리 만든 `CACHE`에서 꺼내 주고, 생성자는 `private`으로 막았다. PR에서 이 선택이 편의 수준인지 물었고, 제나는 90칸으로 유한하고 불변이며 반복 참조되니 캐싱 조건을 갖췄다고 답했다. ([PR 본문](https://github.com/woowacourse/java-janggi/pull/256) · [리뷰](https://github.com/woowacourse/java-janggi/pull/256#pullrequestreview-4033919617))
- 미션에서(사이클2): `Palace.of(TeamColor)`가 호출될 때마다 궁성 연결 그래프를 새로 만들고 있었다. 이동 경로를 계산하면서 반복 호출되는 고정 규칙이고 진영은 둘뿐이라 static 필드에 캐싱했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069918507) · [답글](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070988271))

## 다시 볼 것

- `CannonMoveStrategy.isValidBridge()`는 아직 `getPieceType()`을 묻는다. `Piece`가 "포의 다리가 될 수 있는가"에 직접 답하게 하려면 어떻게 바꿔야 할까?
- `MoveRule`은 인스턴스로 만들지만 상태는 모두 static이다. static 유틸로 둘지, 인스턴스 필드로 내려 주입받을지 정하지 못했다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073462939))
- `SavedGame`은 DB id를 가진 영속성 경계 객체인데 domain 패키지에 있다. 매 턴 스냅샷 전체를 DELETE → INSERT하는 방식과 호출마다 커넥션을 새로 여는 방식도 그대로 남았다. ([리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073698153) · [리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073693450) · [리뷰](https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073717817))
- `Row`, `Column`도 범위를 검증하는 record다. "검증 규칙을 가진 `Position`은 class"라는 기준과 어떻게 구분해야 할까?
