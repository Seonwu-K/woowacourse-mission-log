# 장기 (레벨1)
- 기간: 사이클1 2026-03-29 ~ 2026-04-07 / 사이클2 2026-04-10 ~ 2026-04-13 (PR 생성일 ~ 머지일, UTC 기준)
- PR: 사이클1 (보드 초기화 + 기물 이동) https://github.com/woowacourse/java-janggi/pull/256 / 사이클2 (기물 확장 + DB 적용) https://github.com/woowacourse/java-janggi/pull/351
- 리뷰어: 제나 (yenawee, 사이클2 일부 코멘트는 YaenaWee 계정으로 표시) / 페어: 내 답글에 "페어와 설계를 짜다가"라는 언급은 있으나 이름은 PR 자료에 나오지 않음 (확인 필요)

## 구현 요약
- 사이클1 (커밋 100, 변경 파일 55, +3413 -0)
  - 상차림 4종(안상, 바깥상, 좌상, 우상) 선택 후 장기판 초기화
  - 차, 포, 마, 상, 왕, 사, 졸의 이동 후보 경로 계산과 경로 차단, 포의 다리 규칙, 포획 처리 (궁성 규칙 제외)
  - 콘솔 게임 루프: 현재 턴 기물 목록 출력 → 기물 선택 → 이동 후보 출력 → 목적지 선택 → 이동 → 턴 교체
  - 잘못된 입력이 들어오면 게임 전체가 아니라 현재 단계만 다시 진행
- 사이클2 (커밋 31, 변경 파일 50, +1932 -187)
  - 궁성 규칙: 궁/사는 궁성 안에서만 이동, 차와 포는 궁성 안에서 대각선 이동, 졸은 궁성 안에서 앞 대각선 이동
  - 점수 계산: 차 13, 포 7, 마 5, 상 3, 사 3, 졸 2, 왕 0, 한은 1.5점 추가. 보드를 출력할 때마다 점수를 함께 출력
  - 왕이 잡히면 게임 종료
  - H2 DB로 진행 중인 게임 저장과 재개 (`game_session`, `piece_snapshot` 테이블)

## 코드 특징과 설계 선택
- `Board`가 `Map<Position, Piece>`로 기물 위치를 단독 관리했다. PR 본문에 "기물 자체가 자신의 위치를 들고 있게 하면 상태 동기화가 어려워질 수 있다"고 이유를 적었다.
- 이동 규칙 템플릿(`MovePath`)과 실제 좌표가 계산된 경로(`Route`)를 나눴다. `Route`는 시작점, 도착점, 중간 칸을 함께 가진다.
- `MoveStrategy` 인터페이스에 공통 경로 생성 로직을 `default` 메서드로 두었다. 제나는 "상태 없이 행위만 공유"하므로 추상 클래스보다 인터페이스 `default`가 적절하다고 답했다.
- 상차림은 `InitialFormationStrategy` 추상 클래스로 공통 배치 절차를 고정하고, 상과 마 배치만 하위 클래스가 구현하게 했다.
- `Position`은 정적 팩토리 `of()`와 90칸 캐시를 사용했다. 이전 미션에서 편의 목적의 정적 팩토리를 지적받아 생성자로 바꿨던 경험이 있어서, 이번에는 테코블 글을 참고해 이점을 확인한 뒤 도입했다고 PR 본문에 적었다. 제나는 "캐싱의 교과서적인 조건을 모두 만족"한다고 평가했다.
- record 사용 현황 (최종 코드 기준)
  - 사이클1: `Row`, `Column`(compact constructor에서 범위 검증), `MovePath`, `Route`, `PiecePosition`
  - 사이클2: `MoveResult`(`capturedKing()` 보유), `TurnResult`(정적 팩토리 보유), `PieceScore`(`scoreOf()` 보유), `SavedGame`
  - `Position`은 class로 유지했다. 이유는 `docs/cycle1_mission_record.md`에 "공식 문서를 기반으로 '데이터만 담는 클래스'를 간결하게 만들기 위한 문법이라는 것을 확인"했고, 보드 크기 검증이라는 행동을 해야 하므로 클래스로 두었다고 적혀 있다.
- 사이클2에서 `Game`을 도입해 "왕이 잡히면 종료, 아니면 턴 전환"이라는 상태 전이를 `Game.move()`가 맡고 `TurnResult`를 반환하게 했다. `GameRunner`는 입력, `game.move()` 호출, 출력, 저장의 흐름만 조율한다.
- `MoveRule`이 `PieceType → MoveStrategy`, `PieceType → PalaceRouteRule` 매핑을 관리한다. 궁성 규칙이 없는 기물은 `getOrDefault`로 빈 리스트를 반환하는 람다를 써서 `Optional` 필드를 피했다.
- 점수는 정책(`PieceScorePolicy`)과 조율(`PieceScoreCalculator`)을 나눴다. `Board`에서 기물 목록을 꺼내 외부에서 계산하는 구조가 TDA에 맞는지 직접 질문했다.
- 저장소는 `GameRepository` 인터페이스(domain)와 `H2GameRepository`(database)로 나눴다. DB id는 `Game`에서 빼고 `SavedGame(id, game)`이 들고 있다.

## 학습하고 다룬 내용
- 불변 객체 기준을 If/Then 규칙으로 정리했다: 값을 표현하는 객체라면 불변으로 설계하고, setter를 두지 않으며, 필드는 final을 기본으로 한다.
- 빈 칸을 `null` 대신 `Optional<Piece>`로 다루도록 바꿨다. 다만 `equals()`의 `o == null` 검사는 동등성 비교 계약을 지키는 표준 구현으로 보고 유지했다.
- record의 용도: 공식 문서를 확인하고 Position은 class로 유지했다 (어떤 공식 문서인지 링크는 없음, 확인 필요).
- `Comparable`의 natural ordering: Java 21 API 문서를 읽고, Position의 행/열 정렬은 출력 맥락의 정렬이라 natural ordering으로 보기 어렵다고 판단했다.
- 정적 팩토리 메서드의 이점 (테코블 글 참고), 생성 제어와 캐싱
- Tell, Don't Ask를 어디까지 적용할지 기준
- OCP와 변경 범위: `docs/cycle2.md`에 기능별 수정 위치를 셌다. 궁성 이동 3곳, 점수 2곳(`GameRunner`, `OutputView`), 종료와 복구는 `GameRunner`, `Main`, `Board`, `TurnManager` 4곳에서 큰 수정이 있었고, 사이클1보다 수정 범위가 "줄었다고 생각한다"고 적었다.
- 의존 방향(전략이 도메인에 의존), 도메인과 영속성 계층 분리
- README의 "미션 중 기록" 항목: 상태 위치 고민, 불변/캡슐화 적용, 규칙 적용으로 바꾼 설계, 조건문을 다형성으로 대체, 인터페이스/추상 클래스 도입 이유, 새 기물 추가 시 변경 범위 (`docs/cycle1_mission_record.md`에 정리)

## 리뷰에서 얻은 인사이트
### 사이클1
- Getter 지양과 책임 재분배: 제나는 `Board`가 이동 판정까지 맡아 과부하이고 `Piece`는 판단하는 것이 없다고 짚었다 → `Piece`에 상대/아군 판별, 목적지 점유 판단 등의 책임을 옮겼다 (2026-04-04 코멘트) → 게터가 많아지는 원인이 판단 능력 없는 객체에 있다는 점을 배웠다. https://github.com/woowacourse/java-janggi/pull/256
- 값을 꺼내 계산하지 말고 `Direction`에게 다음 위치 계산을 시키자 → 타협하다 캡슐화가 깨졌다고 인정하고 `Direction.move()`로 옮겼다 → TDA를 코드 단위에서 적용했다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012603037 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026314569
- `Comparable` 구현 제안 → 공식 문서를 근거로 Position에는 natural ordering이 없다고 보고 별도 비교 메서드를 제안했고 `compareBoardOrder()`를 구현했다 → 제나가 동의했다. Comparable은 "모두가 동의할 수 있는 기본 순서"일 때 쓴다는 기준을 얻었다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012651495 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026870390 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036686660
- 사이클2를 미리 설계한 점과 쓰지 않는 `moveCount` 변수 → 페어와 설계하다 범위가 넓어졌다고 설명하고 변수를 제거했다 → 요구사항이 추가될 때 얼마나 고쳐야 하는지 겪는 데서 배운다는 관점을 받아들였다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012662174 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026904646 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026309163
- `isInsideBoard()`가 무의미하다 → Position이 생성 시점에 범위를 검증하므로 제거했다 → 생성 불변식으로 보장되는 것은 다시 검사할 필요가 없다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3012696160 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3027040077
- 외부에서 `isSameType`으로 포를 확인하는 것은 `instanceof`와 같다 → Piece 공통 행위로 올리기, `Cannon extends Piece`, 전략 내부 응집의 세 방향을 비교하고 `CannonMoveStrategy` 안에 `isValidBridge()`, `isCapturableTarget()`으로 응집했다 → 제나는 방향은 맞지만 여전히 `getPieceType()`을 묻고 있다고 남겼다. 사이클2 diff에는 이 파일 변경이 없다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036707117 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3037972352 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3047919289
- 도메인 API에 `Map.Entry`가 노출된다 → 값 객체 `PiecePosition`(record)을 도입했다 → 별도 로직이 없어도 자료구조를 감싸야 호출부가 구현에 의존하지 않는다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036719296 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038092508
- 왕과 사의 이동 전략이 100% 같다 → 분리와 통합의 장단점을 항목별로 비교하고, YAGNI를 들어 `PalaceMoveStrategy`로 통합했다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036700831 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3038127806
- `TurnManager`가 `TeamColor`의 다음 값을 안다 → `TeamColor.next()`를 만들고 TurnManager는 호출만 하게 했다. https://github.com/woowacourse/java-janggi/pull/256#discussion_r3036699711 , https://github.com/woowacourse/java-janggi/pull/256#discussion_r3037643027
- "구현 우선 → 리팩토링" 질문 → 제나는 테크 부채의 우선순위 기준(데드라인, 요구사항 변경 빈도)과 함께 핵심 기능 테스트는 구현 우선 단계에서도 작성하라고 권했다 (2026-03-31 리뷰). https://github.com/woowacourse/java-janggi/pull/256

### 사이클2
- TDA 적용 기준 질문 (점수 계산) → 제나: "데이터의 주인이 해야 할 판단을 외부에서 대신 하고 있으면 TDA 위반이고, 데이터의 주인과 무관한 관심사가 읽어가는 것은 괜찮다". 리뷰에 "제가 코드리뷰를 하면서 이 원칙에 너무 매몰되어 있었는데 루디의 코멘트를 읽으면서 다시금 생각하게 되었습니다"라고 적었다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3062799178 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069930249
- 객체가 너무 많은지 질문 → 객체 분리 기준으로 "이 클래스가 독립적으로 변경될 이유가 있는가?"를 받았다 (2026-04-12 리뷰). https://github.com/woowacourse/java-janggi/pull/351
- `Piece`가 궁성/전략 분기를 직접 하고 `Optional`을 필드로 쓴다, 구체 전략을 직접 생성한다 → 기존 설계 의도, 문제점, 수정 내용을 정리하고 `MoveRule`로 매핑을 옮겼다 → 제나가 정리 방식을 칭찬했고, `MoveRule`의 상태가 모두 static이라 사실상 유틸리티 클래스라는 점을 추가로 짚었다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067775827 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069968877 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071563826 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073462939
- `GameRunner`가 "왕이 잡히면 끝, 아니면 턴 전환"이라는 장기 규칙을 안다 → `Game.move()`로 옮기고 `TurnResult`를 반환하게 했다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067783422 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071025274 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073644600
- save 후 id를 주입해 `Game`이 가변이 된다, DB용 id인가 → 새 인스턴스 반환만으로는 Game이 여전히 DB id를 알게 된다고 보고 `SavedGame`으로 도메인과 영속성을 분리했다 → 이후 제나는 `SavedGame`이 domain 패키지에 있어 일관성이 떨어진다고 짚었다 (머지 전 답변 없음). https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067788660 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069941626 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071163697 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073698153
- `FormationType`(도메인)이 전략 패키지에 의존한다 → 팩토리를 도입해 전략이 도메인에 의존하게 했다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067778351 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070910096
- 잡힌 기물 제거가 `put`의 부수효과로 숨어 있다 → 명시적으로 `remove`하도록 바꿨다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3067785221 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070918945
- `Palace.of()`가 매번 연결 그래프를 만든다 → static 필드로 캐싱했다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069918507 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3070988271
- View에서 점수를 계산한다 → `GameRunner`에서 계산해 View에 넘기도록 했다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3069976705 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3071013008
- 참고 코멘트 (머지 직전, 답변 없음): 매 턴 스냅샷 DELETE → INSERT가 의도된 판단인지 인지할 것, 커넥션을 매번 새로 만든다. https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073693450 , https://github.com/woowacourse/java-janggi/pull/351#discussion_r3073717817
- 최종 리뷰에서 제나는 "고민한 과정들을 자세히 글로 남겨주셔서 리뷰에 수월했습니다"라고 남겼다.

## 남은 질문
- `isValidBridge()`에서 `getPieceType()`을 묻는 구조를 "Piece가 다리 역할을 할 수 있는가"라는 행위로 바꿀 수 있을까? (사이클1 승인 시 다음 단계에서 수정 또는 유지하라고 함, 사이클2에서는 변경 없음)
- `MoveRule`을 static 유틸로 둘지, 인스턴스로 바꿔 주입받을지
- `SavedGame`을 도메인 바깥으로 옮기는 것이 맞는지
- 커넥션 재사용(풀 또는 단일 커넥션), 스냅샷 전체 DELETE → INSERT 방식의 한계
- `Row`, `Column`은 범위 검증을 하는 record로 남아 있다. "검증하는 Position은 class"라는 기준과 어떻게 구분하는지 정리가 필요하다 (확인 필요).
- 구현 우선으로 진행할 때 어떤 원칙을 끝까지 지킬지 (제나는 핵심 기능 테스트를 권함)
