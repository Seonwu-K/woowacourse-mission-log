# 블랙잭 (레벨1)

- 미션: 사이클1 블랙잭 게임 실행(페어) → 사이클2 베팅(개인)
- PR: [사이클1](https://github.com/woowacourse/java-blackjack/pull/941) · [사이클2](https://github.com/woowacourse/java-blackjack/pull/1107)
- 최종 코드: [Seonwu-K/java-blackjack step2](https://github.com/Seonwu-K/java-blackjack/tree/step2)
- 핵심 질문: 변경 가능한 프로그램은 어떻게 만드는가?

## 학습 포인트

### 1. 객체의 책임 분배와 Tell, Don't Ask

판단에 필요한 데이터를 가진 객체가 판단까지 맡는다. 밖에서 값을 꺼내 와 if로 판단하면 규칙이 바뀔 때 값을 꺼내 쓰던 곳을 모두 고쳐야 한다.
사이클2에서 팀이 정한 if-then 규칙 세 개 중 "데이터를 꺼내 판단하지 말고 객체에게 묻는다"를 가장 의식하며 작업했다(step2 README).
다만 getter를 모두 없애지는 못했고, `getName()`, `getScore()` 같은 조회 메서드는 남아 있다.

- 사이클1의 `GameManager`는 Deck 초기화·셔플, DTO 생성, 승패 판정을 함께 맡았다.
  주디가 Deck 메서드가 바뀌면 GameManager도 바뀌는 게 맞는지 물었고([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896837431)),
  셔플은 `Deck` 생성자로 옮기고(덱은 만들어지면서 바로 섞이는 것이 규칙상 자연스럽다), DTO 생성은 `DtoFactory`, 승패 판정은 `GameResultJudge`로 나눴다.
  Deck은 `Application`에서 만들어 생성자로 넘긴다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2910182978))
- `GameController`가 플레이어 턴을 돌리면서 스탠드 여부라는 규칙까지 알고 있었다.
  "GameController가 PlayerTurn인지 알아야할까요?"([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896854348))를 받고,
  컨트롤러는 흐름에 필요한 정보만 알고 카드를 더 받을 수 있는지는 `player.canDraw()`가 답하게 바꿨다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2903341744))
- 사이클2 처음에는 내추럴 블랙잭 여부를 `PlayerStatus`에 저장하고, `Players`에서 갱신 메서드를 밖에서 호출했다.
  호출 시점에 따라 결과가 달라질 수 있다는 리뷰([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934562320))를 받고,
  상태를 저장하지 않고 `Participant.isNaturalBlackJack()`이 `hasTwoCards() && isBlackJack()`으로 그때그때 계산하게 했다.
  딜러에게도 필요한 판단이라 Player가 아니라 Participant에 두었고, 역할이 줄어든 `PlayerStatus`는 지웠다.
  ([답변1](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934952906), [답변2](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958506981))
- `Hand.calculateScore()` 안에 그대로 드러나 있던 Ace 조건식을 `hasAce()`, `canApplyAceBonus()`로 나눠 계산 흐름만 남겼다.
  "캡슐화를 해보면 어떨까요?"라는 리뷰를 이렇게 해석한 게 맞는지 되물었고, 의도가 맞다는 답을 받았다.
  ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940165920), [주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2946120401))

### 2. 테스트하기 쉬운 코드와 테스트 단위 기준

사이클1의 질문은 "테스트가 어려운 코드는 변경도 어렵다"였다. 테스트가 어려운 이유는 작성법보다 설계에 있는 경우가 많다.
받은 값을 직접 바꾸는 함수, 안에서 랜덤을 호출하는 로직, 책임이 많은 객체가 테스트를 어렵게 만든다.
테스트는 객체의 상태가 아니라 행동(메시지)을 기준으로 쓴다.

- 사전 학습에서 Ace 1/11 규칙을 `drawAce(List<Integer>)`로 짜고 `main`에서 출력을 눈으로 비교했다.
  케이스가 늘수록 `main`이 테스트 데이터·실행·출력을 다 떠안았다. JUnit으로 옮기니 `drawAce`가 받은 리스트에 직접 `add`해서, 케이스마다 `new ArrayList<>(cards)`로 복사해 넘겨야 했다.
  그래서 Ace 값 결정과 리스트 수정을 나누거나, 새 리스트를 반환하게 바꾸고 싶다고 적었다.
- 사이클1 구현 중 도메인 이후로는 급해져서 전체 흐름을 `main`으로 확인했다. 셔플 때문에 보고 싶은 케이스가 잘 나오지 않았고, 입력도 매번 끝까지 넣어야 했다.
  피드백 시간에 팀 규칙을 고쳤다.
  - 테스트 단위: "기능 목록 하나가 끝나면"에서 "도메인의 행동이 정해지면 그 행동"으로
  - 도메인 로직에서 랜덤 호출이 보이면 밖으로 빼서 값으로 주입한다
  - 입출력 자체와 로직 없는 getter/setter는 테스트하지 않는다
- `Player.handSize()`는 테스트에서만 쓰이는 메서드였다([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2912545015)).
  핸드 크기 대신 카드를 뽑기 전후로 점수가 바뀌었는지 확인하게 테스트를 고치고 `handSize()`를 지웠다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916198290))
  결과 판정 테스트(`GameResultJudgeTest`)는 Deck을 쓰지 않고 Player와 Dealer에 원하는 카드를 직접 넣어 셔플과 상관없이 돌게 했다.
- 사이클2 PR에서 TDD를 시도했다가 구조가 그려지지 않아 클래스 구조를 먼저 잡고 테스트를 맞추는 방식으로 돌아갔다고 쓰고, 테스트가 어려울 때 무엇을 먼저 의심하는지 물었다.
  주디는 책임이 많은 객체, 랜덤·시간·입출력 의존, 강한 결합 세 가지를 꼽았다([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934539161)).
  그 뒤로는 테스트가 어려우면 작성법보다 무엇이 테스트를 어렵게 만드는지부터 보기로 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935016207))
- 딜러 최종 수익 테스트를 쓰다가, 딜러 수익을 따로 계산하지 않고 "플레이어 수익의 합에 음수를 취한 값"으로 정의하면 규칙이 한 곳에만 있게 된다는 것을 알았다(README "테스트가 설계를 도운 순간").
  `GameResultJudge.calculateDealerProceeds()`가 이렇게 계산한다.

### 3. 설계 선택지를 고르는 기준

설계에는 정답이 드물어서, 왜 골랐는지 설명할 수 있어야 한다. 주디에게 받은 기준은 세 가지다.
요구사항대로 동작하는가, 다른 사람이 읽기 쉬운가, 변경이 생겼을 때 고치기 쉬운가. 경험이 적을 때는 여기에 단일 책임 원칙(SRP)을 계속 의심해 본다.
미션의 프로그래밍 요구사항은 교육용 가이드에 가깝고, 지키지 않는다면 이유가 있어야 한다.

- 사이클1 PR에서 "설계를 어디까지 해 두고 시작하는가"를 물었다. 프리코스 때는 하루를 설계에 썼고, 이번 페어 미션에서는 최소 기능 목록만 쓰고 고쳐 가며 진행했다.
  책임을 어디에 둘지 미리 정하지 못해 수정이 늘었고, 원시값 포장·인스턴스 변수 3개 제한·메서드 10줄 요구사항을 지키지 못한 채 제출했다.
  주디는 지금은 경험을 쌓는 단계라 구현하면서 설계를 고쳐 가면 된다고 답했다. ([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896961844))
- 사이클2 PR에서는 기준 자체를 물었다(배팅 금액을 누가 가질지, Result를 상태로 둘지 계산할지, 상속을 유지할지). 위의 세 기준과 SRP를 받았다([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934502377)).
  나흘 뒤 `DtoFactory`를 고치면서 "Players가 데이터만 넘길지, 순회까지 맡을지"를 이 기준으로 비교했다. 요구사항과 가독성은 비슷했고 캡슐화와 책임 분리에서 갈렸다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951075347), 결론은 7번)
- `Player`가 name, hand, playerStatus 세 필드를 갖게 되자, 규칙을 지키려고 억지로 쪼갤지 도메인상 자연스러운 형태를 둘지 고민했고 후자를 골랐다(사이클2 PR 본문).
  주디는 이 정도 규모에서 규칙을 못 지키는 곳이 많다면 설계를 의심해 보라고 했다([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934549974)).
  이후 `PlayerStatus`를 지우면서 `Player`는 `BettingMoney` 하나만 직접 갖게 되었다(name, hand는 `Participant`).
- "enum을 잘 활용해보면 어때요?"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934574132))에 Predicate enum 방식을 검토했다.
  조건과 판정 흐름이 떨어져 블랙잭 규칙을 한눈에 보기 어려워진다고 판단해, if문은 두고 판정 책임만 `Result.from(player, dealer)`로 옮기자고 제안했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935591922))
  이 `Result.from`은 처음에 딜러 버스트 경우가 빠져 있어서 다시 지적받고 고쳤다. ([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954418769))
- 크루 토론 중 "컨트롤러를 왜 사용해요?"라는 코치 질문을 듣고 Controller를 둘지 고민했다. View가 있으면 흐름을 조정하는 객체가 자연스럽다는 답을 받고, 지금 떠올릴 수 있는 구조 중에서는 가장 합리적이라고 판단해 유지했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935074635))

### 4. 변경 이유로 책임 나누기

사이클2의 질문은 "요구사항이 추가될 때 코드가 깨지는 이유는?"이었다. 요구사항 하나에 여러 객체가 함께 바뀐다면, 한 객체에 변경 이유가 둘 이상 섞였거나 한 규칙이 여러 곳에 흩어진 것이다.
팀 규칙은 "변경 이유가 둘 이상이면 분리한다", "기능 추가로 3곳 이상 고쳐야 하면 책임을 다시 나눈다"였다.
반대로 아직 생기지 않은 변경에 대비해 코드를 미리 넣어 두는 것은 확장하기 쉬운 코드와 다르다(YAGNI).

- README에 베팅 기능 추가로 고친 곳을 세어 적었다. `Player`, `Players`, `GameManager`, `GameController`, `InputView`, `OutputView`, `GameFinalResultDto`, `Result`로 8곳이었다.
  입력 → 상태 저장 → 진행 → 결과 계산 → 출력을 모두 지나는 기능이라 범위가 넓었다. 사이클1에서 GameManager에 몰려 있던 일을 `Hand`, `Players`, `GameResultJudge`로 나눠 두어서, 수정이 한 객체에 몰리지는 않았다.
- 처음에는 배당률을 `Result`가 갖고 `PlayerStatus`가 그 값으로 수익을 계산했다.
  "수익 계산에 대한 요구사항이 변경되었을때 Result도 PlayerStatus도 변경이 될 것 같아요!"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934566205))
  결과를 나타내는 일(`Result`)과 수익을 계산하는 일을 나눠 배당률을 `ProceedsCalculator`로 옮겼다. 이제 배당 규칙이 바뀌면 `ProceedsCalculator`만 고친다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934962538))
- `GameInitialInfoDto`에 초기 핸드 크기를 필드로 두었다. 초기 카드 수가 바뀔 때를 대비한 것이었다.
  "요기 어차피 2만 들어가는데 굳이 상태로 가져야하는지 모르겠어요!"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934580547))를 받고 YAGNI를 찾아본 뒤 필드를 지웠다.
  "확장하기 쉬운 코드"와 "확장을 대비해 필요 없는 코드를 미리 써 두는 것"을 나눠 보기로 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934883544))
  Participant와 OutputView에 따로 있던 숫자 2는 구구의 리뷰를 받고 `BlackJackRule.INITIAL_HAND_SIZE` 상수로 모았다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958207794))
- 미션을 마치고 README에 적은 것: 역할이 분명한 `Card`, `Hand`, `Deck`은 변화에 강했고, 여러 책임이 섞인 `GameManager`는 약했다. 테스트를 쓰다 보면 설계에서 불안한 곳이 보인다.

### 5. 상속 대신 추상 클래스: Participant

딜러와 플레이어는 카드를 받고 점수를 계산하는 부분은 같고, 카드를 더 받는 조건과 처음에 공개하는 카드 수가 다르다.
같은 부분은 추상 클래스에 두고, 다른 부분은 추상 메서드로 각자 구현하게 했다.

- 사이클1에서는 `Dealer extends Player`였다. 사이클2에서 베팅이 들어오면서 이 상속을 유지할지 새 추상화를 만들지 고민했고(사이클2 PR 본문), 딜러와 플레이어 모두 `Participant`를 상속하게 바꿨다(README).
  지금 `BettingMoney`는 `Player`만 갖는다.
- `canDraw()`: `Player`는 버스트도 내추럴 블랙잭도 아닐 때, `Dealer`는 점수가 16 이하일 때 true다. `BlackJackGame.dealerHit()`은 딜러의 규칙을 모르고 `dealer.canDraw()`만 묻는다.
- `getInitialOpenCards()`: `DtoFactory`에 딜러와 플레이어의 초기 카드 공개 코드가 따로 있었다. 처음에는 공개 규칙이 달라 완전히 합치기 어렵다고 답했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940129166))
  "공개할 카드 open하는 것을 추상화하면 안되나요?"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2946094220))를 받고 보니, 둘 다 "받은 카드를 공개한다"는 메시지는 같고 방법만 달랐다.
  `Dealer`는 첫 장만, `Player`는 전부 돌려주게 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2950845626))

### 6. 원시값 포장과 일급 컬렉션

int나 List를 그대로 쓰면 그 값이 지켜야 할 규칙이 쓰는 곳마다 흩어진다. 값을 객체로 감싸면 만들 때 한 번 검증하고, 그 뒤로는 올바른 값만 돌아다닌다.
컬렉션을 감싸면 목록이 언제 어떻게 바뀔 수 있는지를 그 객체가 정한다.

- 사이클1 PR에는 "모든 원시 값과 문자열을 포장한다"를 지키지 못했다고 적고 제출했다.
  "Cards를 만들게 되면 어떤 장점이 있을까요?"([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896744421)) 이후 카드 목록을 `Hand`로 감싸고, 점수 계산·버스트/블랙잭 판단·Ace 계산을 Hand에 모은 뒤 따로 있던 Calculator를 지웠다(README).
- 배팅 금액은 처음에 `InputView`에서 0 이하만 막았다.
  "베팅금액 입력 시 발생할 수 있는 케이스가 0보다 작다 밖에 없을까요?!"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939640830))
  int로는 배팅 금액의 규칙이 드러나지 않는다고 판단해 `BettingMoney`를 만들고 생성자에서 검증하게 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940202195))
- 이어서 "Integer.Max보다 더 큰 값이 오면 어떻게 될까요?"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2946113532))를 받았다.
  도메인 규칙의 상한만 생각했지 타입 자체의 최대값(약 21억)은 생각하지 못했다. 요구사항에 상한이 없어서 long으로 바꿨다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951161558))
- 이름 규칙 검증은 Controller에 있었는데 `Name`이 만들어질 때 검증하게 옮겼다. 숫자 파싱 같은 입력 형식 검증은 InputView에 남겼다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940530962))
- `Players`는 만든 뒤 밖에서 `add`로 플레이어를 넣었다. "add를 밖으로 open 하게 되면 어떤 문제가 있을까요?"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934556376))
  만든 뒤에도 밖에서 내부 목록을 바꿀 수 있고, 덜 채워진 상태로 존재할 수 있다. 생성자에서 `List<Player>`를 받아 초기화하고 `add`를 없앴다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934948318))
  생성자를 감싸기만 하던 정적 팩토리 메서드 `of`도 구구의 질문을 받고 생성자로 바꿨다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958381753))

### 7. 도메인과 DTO의 경계, 의존 방향

DTO는 계층 사이에 데이터를 옮기는 객체이고, 도메인은 규칙과 행동을 가진다.
도메인이 DTO를 만들어 돌려주면 도메인이 표현 계층에 의존하게 된다. 객체 하나의 캡슐화만 보면 이 방향을 놓친다.

- 사이클1에서 "루디가 생각하는 Domain과 DTO의 차이가 궁금해요"([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896799419))를 받았다.
  충분히 고민하지 않고 나눴고, "매개변수가 3개 이상이면 DTO/VO로 묶는다"는 토론 규칙을 지키려고 DTO를 쓴 경우가 많았다고 답했다. 규칙도 의미를 알고 적용해야 한다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2898660749))
- 사이클2에서는 DTO가 `domain.dto` 패키지에 있었다([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934571587)). 별도 `dto` 패키지로 옮겼다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934920489))
- `GameResultDto` 하나에 딜러와 플레이어 결과를 담으면서 딜러의 result는 null로 두었다. "null이 들어가야 할 이유가 있을까요?"([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939720430))
  주디가 공유한 글을 읽고, 딜러에게 Result는 값이 없는 것이 아니라 적용되지 않는 속성이라고 정리했다. `DealerResultDto`와 `PlayerResultDto`로 나눴다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939871823))
- '오브젝트'를 읽다가 `Players`가 데이터만 넘기는 수동적인 객체처럼 보여서, Players가 결과를 직접 만들어 돌려주는 쪽이 캡슐화인지 물었다.
  주디는 DTO 생성은 도메인 책임이 아니며, 그러면 "도메인 → DTO 방향의 역방향 의존"이 생긴다고 답했다([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954477842)).
  객체 단위 캡슐화에만 집중해서 표현 계층의 책임까지 도메인이 가져오는 것을 보지 못했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958579355))

### 8. 읽는 사람을 위한 코드: 도메인 용어 이름과 자바 키워드

이름과 키워드는 다른 사람에게 의도를 알린다. 동작을 풀어 쓴 이름보다, 도메인을 아는 팀원이 바로 알아보는 용어가 더 짧고 분명할 때가 많다.
final과 접근 제어자도 "생성 뒤 바뀌지 않는다", "밖에서 몰라도 된다"를 코드에 남기는 수단이다.

- `Hand`는 블랙잭 규칙을 조사하며 손에 쥔 패를 '핸드'라고 부르는 것을 보고 지은 이름이다. 주디가 처음엔 낯설어했고, 설명을 듣고 납득했다.
  ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899239094), [주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2912476656))
- 구구가 `GameManager`, `judge`, `receive`, `NonNaturalBlackJackPlayers`가 실제 게임에서 쓰는 표현인지 물었다([구구](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2952082707)).
  도메인을 모르는 사람도 동작으로 읽을 수 있는 이름을 골랐었는데, 다른 크루 코드를 보며 도메인 용어가 더 간결하다고 느끼던 참이었다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957842783))
  `GameManager` → `BlackJackGame`, `drawPlayerCard` → `hit`, `getNonNaturalBlackJackPlayers` → `getPlayersInTurn`, `getHandToString` → `revealCards`로 바꿨다.
- `Participant.receiveCard`는 플레이어가 고르는 행동이 아니라 받은 카드를 상태에 반영하는 일이라, `hit`과 섞이지 않게 `addCard`로 정했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958090833))
- "생성자에서 초기화되고 있는데 final을 붙이지 않으신 이유가 있나요?"([주디](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2896610722))
  IDE가 밑줄을 띄울 때만 붙여 왔다. 찾아보니 변경을 막는 것 말고도 생성 뒤 바뀌지 않는다는 의도를 드러낸다는 이유가 있었고, "mutable일 이유가 없으면 final"을 README에 원칙으로 적었다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483))
  사이클2에서 final은 지켰지만 `Deck`에서 접근 제어자가 또 빠졌다. ([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954426613), [답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958535886))
- 그 밖에 리뷰를 받고 고친 것
  - rank를 숫자 1과 비교하던 것을 `Rank.ACE`와 비교하게 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2902797286))
  - 흐름을 정리하려고 써 둔 주석을 지우고 이름으로 의도를 드러냈다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2898670247))
  - 디미터의 법칙을 처음 찾아보고, stream 체이닝은 줄바꿈해서 쓰기로 했다. ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2910231475))
  - `collect(Collectors.toList())`는 보통 가변 리스트를, `Stream.toList()`는 수정할 수 없는 리스트를 돌려준다. 이름 목록은 바꿀 일이 없어 `toList()`로 바꿨다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935010676))
  - `trim()` 후 빈 문자열을 거르던 것을 `isBlank()` 하나로 바꿨다. 성능이 아니라 읽기 쉬운 쪽을 고른 것이다. ([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2946141708))
  - if 본문이 한 줄이어도 중괄호를 붙인다. 메서드 줄 수를 줄이려고 생략했는데, 나중에 코드를 더할 때 실수를 막기 위한 규칙이었다. ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957781988))
  - 미사용 메서드는 IDE 검사 기능으로 찾아 지웠다([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916168561)). 사이클2에서도 미사용 상수·메서드 지적이 다시 나왔다. ([주디](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939036149))

## 다시 볼 것

- 컨트롤러가 `BlackJackGame`을 필드로 들고 플레이어 정보를 직접 참조한다. 컨트롤러의 책임을 덜어 낼 구조는 무엇인가? ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935074635))
- `Players.getPlayers()`가 `List.copyOf`를 돌려줘도 얕은 복사라 `Player` 자체는 밖에서 바뀔 수 있다. Player를 어디까지 열어 둘 것인가?
- 객체를 먼저 만들고 테스트를 맞추는 대신, 필요한 메시지부터 테스트로 쓰면서 설계하려면 어떻게 연습해야 하나? ([답변](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935016207))
- primitive와 wrapper는 null과 메모리 관점에서 언제 무엇을 골라야 하나? ([답변](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916104239))
