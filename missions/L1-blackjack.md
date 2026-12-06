# 블랙잭 (레벨1)

- 기간 (PR 생성일 ~ 머지일, GitHub 기록 UTC 기준)
  - 사이클1 (블랙잭 게임 실행): 2026-03-06 ~ 2026-03-10 (머지는 KST 기준 03-11 00시대)
  - 사이클2 (블랙잭 베팅): 2026-03-13 ~ 2026-03-19
- PR
  - 사이클1: https://github.com/woowacourse/java-blackjack/pull/941 (커밋 65, 변경 파일 27, +1447 -0)
  - 사이클2: https://github.com/woowacourse/java-blackjack/pull/1107 (커밋 114, 변경 파일 38, +1423 -760)
- 리뷰어: 주디(`jurlring`, 사이클1·2). 사이클2에서는 구구(`kang-hyungu`)도 리뷰를 남김.
- 페어: 사이클1은 페어 미션이었다고 PR 본문에 적혀 있음. 페어 이름은 소스에 없음(확인 필요). 사이클2는 페어 언급 없음(크루 토론·팀 규칙 언급만 있음).

## 구현 요약

사이클1 (머지 시점 diff 기준)
- 52장 덱 생성·셔플, 플레이어/딜러에게 2장씩 분배, 점수 계산(J·Q·K=10, Ace는 10점을 더해도 21을 넘지 않으면 11), 버스트 판정, 히트/스탠드 입력, 딜러 16 이하 추가 드로우, 승·무·패 판정과 출력.
- 구조: `card`(Card, Rank, Suit, Deck), `Hand`(카드 일급 컬렉션 + 점수·버스트·블랙잭 판단), `participant`(Player, Dealer extends Player, Players), `game`(GameManager, GameResultJudge), `DtoFactory`, `GameController`, `InputView`/`OutputView`.
- 테스트: Dealer, Deck, DtoFactory, GameManager, GameResultJudge, Hand, Players.
- PR 본문에서 "모든 엔티티를 작게 유지", "인스턴스 변수 3개 이상 금지", "원시 값과 문자열 포장", "메서드 10라인 이하" 요구사항은 "설계 미스로 인해" 충족하지 못했다고 밝히고 제출함.

사이클2
- 플레이어별 배팅 금액 입력, 결과(BUST/BLACKJACK/WIN/LOSE/DRAW)별 수익 계산, 딜러 수익은 플레이어 수익 합의 음수, 처음 2장으로 블랙잭(내추럴 블랙잭)인 플레이어는 히트/스탠드 대상에서 제외.
- 구조 변화: `Participant` 추상 클래스 도입(Dealer가 더 이상 Player를 상속하지 않음), `Name`·`BettingMoney`(long) 값 객체에서 검증, `Result.from(player, dealer)`, 배당률을 가진 `ProceedsCalculator`, `GameManager` → `BlackJackGame`(`hit`, `dealerHit`, `dealInitialCards`), DTO를 `domain.dto`에서 `dto` 패키지로 이동, 초기 핸드 크기 상수 `BlackJackRule.INITIAL_HAND_SIZE`.
- 테스트: BettingMoney, BlackJackGame, GameResultJudge, Player, Result 등.
- PR 본문 체크리스트의 "필수 요구사항을 모두 구현" 항목을 체크하고 제출함.

## 코드 특징과 설계 선택

- `Hand` 네이밍: 블랙잭 규칙을 조사하며 손에 쥔 카드 패를 '핸드'라고 부른다는 것을 근거로 선택. 주디가 처음엔 의문을 가졌다가 설명을 듣고 납득함. ([r2899239094](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899239094), [r2912476656](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2912476656))
- GameManager 책임 분리(사이클1 리뷰 반영): Deck 초기화·셔플은 Deck 생성자로("덱은 생성되는 동시에 셔플도 진행되는 것이 자연스러운 듯"), DTO 생성은 `DtoFactory`, 승패 판정은 `GameResultJudge`로 옮김. Deck은 `Application`에서 만들어 생성자로 넘김. ([r2910182978](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2910182978))
- 컨트롤러 유지: 사이클2 PR 본문에서 "Controller를 도입하는 것이 맞는가"를 스스로 질문함. 리뷰 후에도 "현재의 제가 떠올릴 수 있는 구조에서는 가장 합리적인 구조"라고 판단해 유지했고, README의 "컨트롤러가 매니저를 상태로 들고있는 구조 개선" 항목은 취소선 처리함. ([r2935074635](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935074635))
- 미션 규칙과 도메인 설계가 부딪힐 때: Player가 name, hand, playerStatus 3개 필드를 갖는 설계를 유지함. 이유는 "Player와 관련된 정보가 하나의 객체에 모이는 것이 더 응집도가 높다", "구조를 억지로 분리하는 것이 오히려 도메인 모델을 흐리게 만들 수 있다"(사이클2 PR 본문). 이후 리뷰 반영 과정에서 PlayerStatus를 없애고 Player가 BettingMoney만 직접 가지도록 바뀜. ([r2958506981](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958506981))
- 결과 판정: "enum을 잘 활용해보면" 이라는 리뷰에 Predicate enum 방식을 검토한 뒤, 블랙잭 규칙이 한눈에 보이도록 if문은 유지하고 판정 책임만 `Result.from(player, dealer)`로 옮기자고 제안함. README에 "결과 분기 책임을 enum에게 넘기기" 완료로 기록됨. ([r2935591922](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935591922))
- 검증 위치: 처음에는 형식 검증은 InputView, 흐름 제어용 검증(이름 존재 여부)은 Controller에 둠. 리뷰 후 배팅 금액 규칙은 `BettingMoney`, 이름 규칙은 `Name`이 생성 시 검증하도록 옮김. ([r2940530962](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940530962))
- 내추럴 블랙잭: 처음에는 PlayerStatus에 상태로 저장하고 외부에서 갱신 메서드를 호출함. 리뷰 후 Participant에서 `hasTwoCards() && isBlackJack()`으로 계산하도록 바꿈(딜러에게도 필요한 판단이라서). ([r2958506981](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958506981))
- 딜러 수익: 테스트를 쓰다가 별도 규칙 대신 "플레이어 수익의 합에 음수를 취한 값"으로 정의하는 게 단순하다고 판단함(README "테스트가 설계를 도운 순간").
- 네이밍 판단: 구구의 "게임에서 실제 사용하는 용어" 리뷰에 대해 플레이어 행동은 `hit`으로 바꾸되, Participant의 `receiveCard`는 "전달된 카드를 상태에 반영하는 역할"이라 `hit`과 섞이지 않게 `addCard`로 정함. ([r2958090833](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958090833))

## 학습하고 다룬 내용

- final: 리뷰를 받고 "final을 붙이는 이유"를 조사함. 변경 방지 외에 "생성된 이후 변경되지 않는다는 '의도 표현'", 멀티 스레드 환경 이점 등을 정리함. ([r2899224483](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483))
- static: 상수에 static을 붙이는 이유와 주의점(인스턴스마다 다른 값이면 안 됨, 과도한 사용 주의)을 정리함. ([r2916034736](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916034736))
- 접근 제어자: 외부에 최소한의 정보만 노출하고 의도치 않은 변경을 막는 수단으로 정리, DTO 필드를 private final로 수정. ([r2916144462](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916144462))
- 디미터의 법칙: "이번에 처음 알게 되었고" 찾아보며 정리. stream 체이닝은 줄바꿈하는 방식 적용. ([r2910231475](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2910231475))
- primitive vs wrapper: 차이를 설명하고 isBust에 wrapper가 필요 없다는 의견을 냄. 리뷰어는 "null, 메모리 쪽"을 더 공부해 보라고 권함. ([r2900086375](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2900086375))
- `Collectors.toList()` vs `Stream.toList()`: 반환 리스트의 가변/불변 차이를 확인하고 `toList()`로 수정. ([r2935010676](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935010676))
- stream lazy evaluation: 다시 학습함. 중간 연산이 여러 번이면 무엇이 문제인지 되물었고, 리뷰 의도가 가독성(`isBlank()` 사용)이었음을 확인함. ([r2940409502](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940409502))
- null: 리뷰어가 공유한 글을 읽고 "값이 없는 것이 아니라 속성이 적용되지 않는" 경우로 해석, 딜러/플레이어 결과 DTO를 분리함. ([r2939871823](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939871823))
- YAGNI, 정적 팩토리 메서드, int 범위(약 20억) 등 리뷰를 계기로 찾아본 내용이 있음. ([r2934883544](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934883544), [r2958381753](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958381753), [r2951161558](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951161558))
- 팀 if-then 규칙(README): 변경 이유가 둘 이상이면 책임 분리, 기능 추가 시 3곳 이상 수정이면 책임 재분배, 데이터를 꺼내 판단하지 말고 객체에게 묻기(Tell, Don't Ask). 이 중 Tell, Don't Ask를 가장 의식했다고 기록함.
- 변경 범위 분석(README): 베팅 기능 추가로 수정한 위치를 8곳(Player, Players, GameManager, GameController, InputView, OutputView, GameFinalResultDto, Result)으로 정리함.
- 학습 출처: 리뷰어가 공유한 null 관련 글, '오브젝트' 책 언급([r2951075347](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951075347)) 외에는 조사 출처(공식 문서 등)가 PR에 기록되어 있지 않음.
- 확인 필요: static 정리의 "메모리 할당을 컴파일 시간에 하도록 하는 키워드", final 정리의 "메모리 사용량을 줄여 성능을 향상" 같은 표현은 면접 전에 공식 자료로 다시 확인할 것.

## 리뷰에서 얻은 인사이트

- 빠른 PR: 주디 "결국 정답이 있는 문제라기보다는 선택의 영역" → "그 과정에서 얼마나 고민했고 무엇을 배웠는지" 문장에서 방향을 잡음 → 기간 안에서 충분히 고민한 뒤 PR을 보내기로 함. ([r2899090546](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899090546))
- 설계 범위·AI 사용: 설계는 경험을 쌓으며 수정해 가면 되고, 구현을 AI에 맡기지 말라는 의견 → "모르는 내용을 물어보거나 빠른 서칭을 위한 용도로" 쓰겠다고 답함. ([r2899836333](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899836333))
- final: "final을 붙이지 않으신 이유가 있나요?" → IDE 밑줄이 뜰 때만 붙였다고 인정, 조사 후 코드 수정 → mutable일 이유가 없으면 final. 사이클2에서 주디가 "final은 잘 붙여주셨지만 접근제어자는 빠진 것 같아요"라고 남김. ([r2899224483](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483), [r2954426613](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954426613))
- Domain vs DTO: "어떤 기준으로 나누셨나요?" → "충분한 고민을 하지 않고" 나눴고 규칙을 지키려는 목적으로 DTO를 썼다고 답함 → 규칙도 의미를 알고 적용해야 함. ([r2898660749](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2898660749))
- 컨트롤러와 규칙: "GameController가 PlayerTurn인지 알아야할까요?" → 흐름용 최소 정보는 알아야 한다는 의견과 함께, 스탠드 규칙까지 아는 건 문제라고 보고 구조 수정(`player.canDraw()`). ([r2903341744](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2903341744))
- 미사용 코드·테스트 전용 메서드: 사이클1에서 지적 → IDE의 미사용 검사 기능으로 제거, 테스트를 점수 변화 검증으로 바꾸고 `handSize` 제거. 사이클2에서도 미사용 필드·상수·메서드 지적이 다시 나옴. ([r2916168561](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916168561), [r2916198290](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916198290), [r2939036149](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939036149))
- 확장 대비 코드: "어차피 2만 들어가는데 굳이 상태로" → YAGNI를 찾아보고 필드 제거 → '확장하기 쉬운 코드'와 '필요 없는 코드를 미리 써두는 것'을 구분. ([r2934883544](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934883544))
- 변경 최소화: "수익 계산 요구사항이 바뀌면 Result도 PlayerStatus도 변경" → 결과 표현과 수익 계산 역할을 나누겠다고 답하고 `ProceedsCalculator`로 분리. ([r2934962538](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934962538))
- 상태 변경 시점: 외부에서 내추럴 블랙잭 상태를 갱신하는 구조 지적 → 상태를 저장하지 않고 계산하는 방식으로 변경. ([r2934952906](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934952906))
- 컬렉션 생성 시점: "add를 밖으로 open 하게 되면" → 생성 시 목록을 받아 초기화하고 외부 add를 막는 쪽으로 수정. ([r2934948318](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934948318))
- 설계 판단 기준: 주디의 세 가지 기준(요구사항대로 동작, 읽기 쉬움, 변경하기 쉬움)과 SRP → 이후 질문에서 이 기준으로 선택지를 비교함. ([r2935020575](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935020575), [r2951075347](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951075347))
- 테스트와 설계: 책임 과다, 랜덤·입출력 의존, 강한 결합을 먼저 의심하라는 조언 → 테스트가 어려우면 작성법보다 설계를 먼저 보겠다고 정리. ([r2935016207](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935016207))
- 데이터 타입과 엣지 케이스: "0보다 작다 밖에 없을까요?", "Integer.Max보다 더 큰 값이 오면" → BettingMoney 도메인 객체로 검증 이동, long으로 변경, 테스트 케이스 추가. ([r2940202195](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940202195), [r2951161558](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951161558))
- DTO 생성 책임과 레이어: Players가 결과를 직접 만드는 게 캡슐화인지 질문 → 주디 "도메인 → DTO 방향의 역방향 의존" → 객체 단위 캡슐화만 보고 레이어를 고려하지 못했다고 정리. ([r2958579355](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958579355))
- 도메인 용어 네이밍(구구): GameManager, judge, receive, NonNaturalBlackJackPlayers 등 지적 → `BlackJackGame`, `hit`, `getPlayersInTurn` 등으로 수정(`GameResultJudge.judge`는 diff상 그대로). ([r2957842783](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957842783))
- if 중괄호(구구): 한 줄이어도 중괄호 → 메서드 라인 수를 의식해 생략했다고 답하고 수정, 규칙의 이유(수정 시 실수 방지)를 이해함. ([r2957781988](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957781988))

## 남은 질문

- 컨트롤러가 플레이어 정보를 직접 참조하는 구조: "컨트롤러의 책임을 덜 수 있는 구조가 무엇이 있을지 계속 고민"으로 남김. ([r2935074635](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935074635))
- 실무에서도 도메인 이해를 전제로 도메인 용어 네이밍을 선호하는지 구구에게 질문했으나 답변 기록 없음. ([r2957842783](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2957842783))
- `getHandToString`에 대한 질문이 중계 메서드 자체인지, 문자열 변환 자체의 필요성인지 되물었으나 답변 기록 없음. ([r2958311136](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958311136))
- `Result.from` 제안에 대한 주디의 직접 답변은 기록에 없음. 또 이후 "딜러가 21점이 넘었을 때 요구사항이 반영되지 않은 것 같아요" 지적을 받아 보완함. ([r2954418769](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954418769))
- 딜러 수익 앞의 `-`가 "놓치기 쉽겠는데요"라는 지적에 대한 답변·반영 기록 없음(diff에도 `-results.stream()` 그대로). ([r2952064637](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2952064637))
- README 고민: `Players`를 `copyOf`로 반환해도 얕은 복사라 Player 자체는 바뀔 수 있다는 문제.
- primitive/wrapper의 null·메모리 관점, 메시지 기준으로 테스트를 먼저 쓰는 연습은 "공부해보겠다", "연습해보겠다"로 끝남. 이후 실천 여부 확인 필요.
- README에 "GameManager 클래스명 블랙잭 용어로 수정"이 미체크로 남아 있으나 diff에서는 `BlackJackGame`으로 바뀌어 있음(확인 필요). README "primitive 타입을 wrapper 객체로 감싸기" 완료 항목이 구체적으로 무엇을 바꾼 것인지도 확인 필요.
- README 미션 기록의 "응집도가 감소하고"는 결합도를 뜻한 것인지 확인 필요.
