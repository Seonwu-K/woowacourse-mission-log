# 블랙잭 (레벨1)

- PR: [사이클1](https://github.com/woowacourse/java-blackjack/pull/941) · [사이클2](https://github.com/woowacourse/java-blackjack/pull/1107) / 최종 코드: [step2](https://github.com/Seonwu-K/java-blackjack/tree/step2)
- 핵심 질문: 변경 가능한 프로그램은 어떻게 만드는가?

## 1. Tell, Don't Ask
판단에 필요한 데이터를 가진 객체가 판단까지 맡게 한다. 밖에서 값을 꺼내 if로 판단하면, 규칙이 바뀔 때 값을 꺼내 쓰던 곳을 모두 고쳐야 한다.
- 코드: `player.canDraw()`, 상태로 저장하지 않고 그때그때 계산하는 `Participant.isNaturalBlackJack()`
- 링크: [컨트롤러가 턴 규칙을 알던 문제](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2903341744) · [PlayerStatus 제거](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934952906)

## 2. 테스트하기 어려운 코드는 설계 문제의 신호
테스트가 어려우면 작성법보다 설계를 먼저 본다. 받은 값을 직접 바꾸는 메서드, 안에서 랜덤을 부르는 로직, 책임이 많은 객체가 원인이었다. 테스트는 상태가 아니라 행동을 기준으로 쓰고, 테스트에서만 쓰는 메서드는 만들지 않는다.
- 팀 규칙: 도메인의 행동이 정해지면 그 행동을 테스트한다, 랜덤은 밖으로 빼서 주입한다
- 링크: [handSize() 삭제](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916198290) · [테스트가 어려울 때 먼저 볼 것](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935016207)

## 3. 설계를 고르는 기준
요구사항대로 동작하는가, 읽기 쉬운가, 고치기 쉬운가로 비교하고, 그래도 비슷하면 단일 책임 원칙을 의심한다. 프로그래밍 요구사항을 지키지 않을 때는 이유를 남긴다.
- 코드: Predicate enum 대신 if문을 두고 판정 책임만 `Result.from()`으로 옮김
- 링크: [기준에 대한 질문](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934502377) · [enum 검토](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935591922)

## 4. 변경 이유로 책임 나누기
요구사항 하나에 여러 객체가 함께 바뀌면 변경 이유가 섞였거나 규칙이 흩어진 것이다. 아직 없는 변경에 대비해 코드를 미리 넣어 두는 것은 확장하기 쉬운 코드와 다르다(YAGNI).
- 코드: 배당률을 `Result`에서 `ProceedsCalculator`로 옮김, 쓰지 않던 초기 핸드 크기 필드 삭제
- 링크: [배당률 위치](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934962538) · [YAGNI](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934883544) · [베팅 추가로 고친 곳 8곳](https://github.com/Seonwu-K/java-blackjack/blob/step2/README.md)

## 5. 같은 메시지, 다른 방법은 추상화
딜러와 플레이어는 카드를 받고 점수를 계산하는 부분이 같고, 카드를 더 받는 조건과 처음 공개하는 카드 수만 다르다. 메시지가 같고 방법만 다르면 추상 메서드로 둔다.
- 코드: `Dealer extends Player` → `Participant` 추상 클래스, `canDraw()`와 `getInitialOpenCards()`를 각자 구현
- 링크: [카드 공개 추상화](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2950845626)

## 6. 원시값 포장과 일급 컬렉션
값을 객체로 감싸면 만들 때 한 번 검증하고, 그 뒤로는 올바른 값만 돌아다닌다. 컬렉션을 감싸면 목록이 언제 바뀔 수 있는지를 그 객체가 정한다.
- 코드: `Hand`, `BettingMoney`(타입 상한까지 고려해 long), `Name`, 생성자에서만 채우는 `Players`
- 링크: [BettingMoney](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940202195) · [int 상한](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951161558) · [Players.add 제거](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934948318)

## 7. 도메인과 DTO의 경계
DTO를 만드는 일은 도메인의 책임이 아니다. 도메인이 DTO를 만들면 표현 계층 쪽으로 의존이 거꾸로 생긴다. 객체 하나의 캡슐화만 보면 이 방향을 놓친다. "매개변수가 3개면 DTO" 같은 규칙도 의미를 알고 적용한다.
- 코드: DTO를 `domain.dto`에서 `dto` 패키지로 옮김, 딜러 result를 null로 두지 않고 `DealerResultDto`/`PlayerResultDto`로 나눔
- 링크: [Domain과 DTO의 차이](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2898660749) · [null 대신 분리](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939871823) · [역방향 의존](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958579355)

## 8. 이름과 키워드로 의도 드러내기
도메인을 아는 사람이 바로 알아보는 용어가 동작을 풀어 쓴 이름보다 짧고 분명하다. final은 "바뀔 이유가 없으면 붙인다"를 원칙으로 정했다.
- 코드: `GameManager` → `BlackJackGame`, `drawPlayerCard` → `hit`, `getHandToString` → `revealCards`
- 링크: [도메인 용어로 이름 바꾸기](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957842783) · [final](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483)

## 다시 볼 것
- 컨트롤러가 플레이어 정보를 직접 참조한다. 컨트롤러의 책임을 덜어 낼 구조는 무엇인가?
- `List.copyOf`는 얕은 복사라 `Player` 자체는 밖에서 바뀔 수 있다. Player를 어디까지 열어 둘 것인가?
- 객체를 먼저 만들고 테스트를 맞추는 대신, 필요한 메시지부터 테스트로 쓰며 설계하는 연습
- primitive와 wrapper를 null과 메모리 관점에서 고르는 기준
