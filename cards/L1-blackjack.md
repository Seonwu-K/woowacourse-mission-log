# 소재 카드 후보 — 블랙잭 (레벨1)

출처: PR #941(사이클1), PR #1107(사이클2)의 대화 기록과 diff(README 포함). 날짜는 GitHub 기록 UTC 기준.
우선 테마 매핑: (a) 기술의 '왜' 파고들기 → 카드 1 / (b) 리뷰 후 습관 변화 → 카드 1, 5 / (c) 근거 있는 의견 제시 → 카드 2 / (d) 반복 피드백(판단 기준, getter, 책임, 테스트 용이성) → 카드 3, 4, 5

---

## 카드 1. 리뷰 질문을 계기로 'final을 왜 붙이는가'를 조사하고 습관을 바꾸다

- 한 줄 요약: IDE 경고가 뜰 때만 붙이던 final을, 리뷰 질문을 받고 이유부터 조사해 "mutable일 이유가 없으면 final" 원칙으로 바꿨고, 다음 사이클에서 리뷰어가 이를 확인함.
- 상황: 사이클1 첫 리뷰(2026-03-06)에서 주디가 "생성자에서 초기화되고 있는데 final을 붙이지 않으신 이유가 있나요?"라고 질문함.
- 내 행동: IDE 밑줄에 의존해 왔다고 그대로 인정함 → final과 불변의 이유를 조사해 정리함(변경 방지 외에 '의도 표현', 멀티 스레드 환경 이점 등) → 코드에 반영하고 README에 원칙으로 기록함 → 이후 static, 접근 제어자도 리뷰를 받은 뒤 같은 방식으로 조사·정리함([r2916034736](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916034736), [r2916144462](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916144462)).
- 근거:
  - "의식적으로 final을 붙이려고 하지는 않았고, IDE가 밑줄을 띄워주면 그때서야 붙이곤 했습니다." — 루디, 2026-03-07, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483
  - "주디의 리뷰를 받고 'final을 붙이는 이유', '불변을 설정해야 하는 이유'에 대해 조사해봤는데요" — 루디, 2026-03-07, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899224483
  - "- [x] mutable이어야 할 이유가 없다면, 반드시 final을 붙일 것" — 사이클1 README(PR #941 diff, 머지 2026-03-10), https://github.com/woowacourse/java-blackjack/pull/941/files
  - "final은 잘 붙여주셨지만 접근제어자는 빠진 것 같아요 😢" — 주디, 2026-03-18, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954426613
- 연결 원칙: 기술의 등장 배경 이해, 피드백 수용
- 쓸 곳: 자소서 '피드백을 받아 성장한 경험'·'학습 방식' 문항 / 면접 "final·불변을 왜 쓰나요?" 꼬리 질문
- 주의:
  - 공식 문서나 언어 스펙을 참고했다는 기록은 없음. 소스에는 "조사해봤는데요", "조사하고 정리해보았습니다"만 있음.
  - "쓰기 전에 이유부터 찾았다"는 근거는 없음. 실제로는 쓰고 난 뒤 리뷰 질문을 받고 조사한 것.
  - 접근 제어자 누락은 사이클2 끝까지 지적받음("접근제어자를 자꾸 빼먹네요.. 의식적으로 고쳐보겠습니다", 2026-03-19, [r2958535886](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958535886)).
  - 정리 내용 중 final의 "메모리 사용량을 줄여 성능을 향상", static의 "메모리 할당을 컴파일 시간에" 같은 표현은 면접 전에 다시 확인할 것.

---

## 카드 2. 리뷰어 제안을 직접 검토한 뒤, 근거를 들어 대안을 제시하다

- 한 줄 요약: "enum을 활용해 if문을 줄여보라"는 리뷰에 Predicate enum 방식을 검토하고, 가독성을 근거로 'if문 유지 + 판정 책임을 Result로 이동'이라는 대안을 제안해 반영함. 'Hand' 네이밍도 도메인 조사 근거를 공유해 리뷰어가 납득함.
- 상황: 사이클2(2026-03-14) 주디가 "if문을 줄일 방법이 더 없을까요! enum을 잘 활용해보면 어때요?"라고 남김. 사이클1(2026-03-06)에는 "`Hand`가 도메인에 맞는 용어인지 잘 모르겠어요"라는 리뷰가 있었음.
- 내 행동: Predicate enum 방식을 검토함 → 조건과 판정 흐름이 분리되면 규칙을 한눈에 보기 어렵다고 판단함 → if문은 유지하고 판정 책임을 `Result.from(player, dealer)`로 옮기는 안을 질문 형태로 제안함 → README에 "GameResultJudge의 결과 분기 책임을 enum에게 넘기기" 완료로 기록되고 diff에 `Result.from`이 있음. Hand 건은 블랙잭 규칙 조사 내용을 설명하고 리뷰 의도를 되물음. 비슷하게 isBust의 wrapper 타입 불필요([r2900086375](https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2900086375)), `receiveCard`를 `hit`이 아닌 `addCard`로 정한 이유([r2958090833](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958090833))도 근거와 함께 의견을 냄.
- 근거:
  - "조건과 판정 흐름이 분리되어 블랙잭 룰을 한눈에 파악하기 어려워지고, 읽기에 단순한 조건 5개를 줄이려다 복잡도가 올라가는게 아닐까 하는 생각이 들었습니다." — 루디, 2026-03-14, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935591922
  - "if문은 유지하되, 판정 책임을 Result.from(player, dealer) 형태로 옮겨 Result가 스스로 자신의 값을 결정하도록 리팩토링하는 방향은 어떻게 생각하시나요?" — 루디, 2026-03-14, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935591922
  - "블랙잭 규칙을 조사하면서 플레이어가 쥐고있는 카드 패를 '핸드' 라는 용어로 지칭하는 것으로 이해하고," — 루디, 2026-03-07, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2899239094
  - "card와 hand가 연관되는 의미라고 생각하지 못했어서 리뷰드렸는데(진짜 손과 카드..?로 이해), 이제 이해했습니다~" — 주디, 2026-03-10, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2912476656
- 연결 원칙: 적극적 의견 제시, 긍정적인 협업
- 쓸 곳: 면접 "리뷰어와 의견이 다를 때 어떻게 했나요?" / 자소서 협업·소통 문항
- 주의:
  - `Result.from` 제안에 주디가 직접 동의한 답글은 없음. 반영 사실만 README와 diff로 확인됨.
  - 이 `Result.from`에서 딜러 버스트 요구사항이 빠져 있다는 지적을 이후에 받고 보완함(2026-03-18, [r2954418769](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2954418769)). 제안한 구조가 처음부터 완벽했다고 쓰면 안 됨.
  - Hand 건은 '설득'이라기보다 리뷰 의도를 묻고 도메인 근거를 공유한 것. isBust 건은 리뷰어가 "수정이 필요하다는 의미는 아닙니다"라고 답한 확인 질문이었음.

---

## 카드 3. 리뷰어에게 받은 설계 판단 기준을 다음 고민에 직접 적용하다

- 한 줄 요약: "설계 선택지를 어떤 기준으로 고르나"를 PR에서 직접 묻고, 받은 기준(요구사항대로 동작, 읽기 쉬움, 변경하기 쉬움)을 4일 뒤 다른 설계 고민에서 비교 기준으로 실제로 사용함.
- 상황: 사이클2 PR 본문(2026-03-13)에서 배팅 금액의 소유 위치, Result를 상태로 둘지 계산할지, 딜러·플레이어 상속 구조 등을 정하며 세운 기준에 확신이 없다고 질문함. 주디가 2026-03-14에 세 가지 기준과 "초보 개발자에게는 단일 책임 원칙(SRP)"을 제시함.
- 내 행동: 기준을 정리해 답하고 "의식적으로 비교해보는 연습"을 하겠다고 함 → 2026-03-18 DtoFactory 리팩터링 중 "Players가 데이터만 제공할지, 순회·로직까지 책임질지"를 두 선택지로 나누고 그 기준으로 비교해, 차이가 나는 관점(캡슐화·책임 분리)을 짚어 질문함 → 레이어 의존 방향에 대한 답을 받고 자신이 놓친 관점을 정리함.
- 근거:
  - "여러 설계 선택지 중 하나를 결정할 때 어떤 기준으로 판단하시는지" — 사이클2 PR 본문, 2026-03-13, https://github.com/woowacourse/java-blackjack/pull/1107
  - "앞으로는 설계 선택지가 여러 개 있을 때 말씀해주신 기준들을 가지고 / 조금 더 의식적으로 비교해보는 연습을 해보겠습니다." — 루디, 2026-03-14, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2935020575
  - "요구사항 충족 여부나 가독성 측면에서는 큰 차이가 없었지만, / 캡슐화와 책임 분리 관점에서는 개선 여지가 있는 것 같아 판단이 어려웠습니다." — 루디, 2026-03-18, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2951075347
  - "아직 전체 구조보다는 객체 단위의 캡슐화에 집중해서 설계를 바라보다 보니, / 표현 계층의 책임까지 도메인이 가져오는 부분을 고려하지 못했던 것 같습니다." — 루디, 2026-03-19, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2958579355
- 연결 원칙: 피드백 수용, Stay Humble, Dive Deep
- 쓸 곳: 자소서 '피드백을 행동으로 옮긴 경험' / 면접 "설계 결정을 어떻게 내리나요?"
- 주의:
  - 기준 자체는 주디가 제시한 것이지 본인이 만든 것이 아님.
  - 2026-03-18 고민에서 기울었던 방향(Players가 결과를 직접 만들어 반환)은 리뷰어가 레이어 관점에서 바로잡음.
  - PR 본문에서 말한 "나름의 기준"이 구체적으로 무엇이었는지는 소스에 없음.
  - 이후 미션에서도 이 기준을 계속 썼는지는 이 소스로 알 수 없음.

---

## 카드 4. 판단·검증 책임을 데이터를 가진 객체로 옮기다 (반복된 '책임' 피드백)

- 한 줄 요약: 컨트롤러, 외부 호출, 입력단에 흩어져 있던 규칙 판단과 검증을 리뷰에 따라 Player, Participant, Name, BettingMoney로 옮기고, 팀 규칙 Tell, Don't Ask로 정리함.
- 상황: 두 사이클 내내 책임 관련 지적이 이어짐. 컨트롤러가 턴 규칙을 아는 문제와 GameManager의 Deck 초기화·셔플(2026-03-06), 내추럴 블랙잭 상태를 외부에서 갱신하는 구조(2026-03-14), 입력 검증 위치(2026-03-16), `getHandToString`이 필요한 이유(2026-03-18, 구구).
- 내 행동: 컨트롤러에서 스탠드 규칙을 빼고 `player.canDraw()`로 판단하게 함, Deck 생성자에서 셔플, 내추럴 블랙잭은 Participant가 계산, `Name`·`BettingMoney`가 생성 시 검증, `getHandToString`은 "Hand는 Participant의 내부 상태"라는 판단으로 유지하되 `revealCards`로 이름 변경. README에 Tell, Don't Ask를 가장 의식했다고 기록함.
- 근거:
  - "지금 다시보니 플레이어턴을 진행하는 메서드가 플레이어의 턴인지에 대한 체크 뿐 아니라 스탠드 여부에 따른 답변(규칙)을 알고 있어서 문제가 될 것 같기도 합니다." — 루디, 2026-03-09, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2903341744
  - "네츄럴 블랙잭 여부처럼 특정 시점에 함께 결정되어야 하는 상태라면 / 외부에서 별도로 업데이트하게 두기보다, 카드 분배나 점수 계산 시점에 내부적으로 함께 처리되도록 구조를 다시 보는 것이 더 적절할 것 같습니다." — 루디, 2026-03-14, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2934952906
  - "`BettingMoney` 객체를 생성하면서 검증하도록 하여 도메인 규칙은 도메인 객체가 담당하도록 분리했었고," — 루디, 2026-03-16, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940530962
  - "객체의 데이터를 꺼내와 외부에서 판단하지 말고 / 해당 객체에게 직접 물어보도록 한다." — 사이클2 README(PR #1107 diff, 머지 2026-03-19), https://github.com/woowacourse/java-blackjack/pull/1107/files
- 연결 원칙: 피드백 수용, Raise the Bar
- 쓸 곳: 면접 "객체 책임을 어떻게 나누나요?", "getter를 왜 지양하나요?" 꼬리 질문 / 우테코 회고
- 주의:
  - 대부분 리뷰어가 먼저 지적한 뒤 고친 것이라 "스스로 발견했다"고 쓰면 안 됨.
  - 컨트롤러가 `BlackJackGame`을 상태로 들고 있는 구조 개선은 철회했고(README 취소선), 컨트롤러가 플레이어를 직접 참조하는 점은 남은 고민으로 둠.
  - getter를 없앤 것은 아님. diff에 `getName`, `getScore`, `getPlayers` 등이 남아 있음.
  - README의 "이를 통해 응집도가 감소하고"는 결합도를 뜻한 것인지 확인 필요.
  - README상 베팅 기능으로 수정한 위치가 8곳으로 기록돼 있어, 팀 규칙("3곳 이상 수정이면 책임 재분배")과의 관계를 물으면 답을 준비해야 함.

---

## 카드 5. 반복된 '미사용 코드·테스트 전용 메서드' 지적 — 고치는 중인 습관

- 한 줄 요약: 사이클1에서 미사용 메서드와 테스트 전용 메서드를 지적받아 IDE 검사 기능과 테스트 방식 변경으로 정리했지만, 사이클2에서도 같은 종류의 지적이 다시 나온 약점 사례.
- 상황: 사이클1 머지 직전(2026-03-10) 주디가 미사용 setter 등과 테스트에서만 쓰는 `handSize`를 지적함. 사이클2(2026-03-14~16)에도 미사용 enum 필드, 상수, 메서드, 그리고 다시 생긴 `handSize` 지적이 나옴.
- 내 행동: IDE의 미사용 메서드 검사 기능을 찾아 정리함 → `handSize` 대신 카드를 뽑기 전후의 점수 변화로 테스트를 바꿈 → 사이클2에서 `handSize`가 다시 생긴 원인을 브랜치를 새로 만드는 과정의 롤백으로 파악하고 다시 수정함 → 미사용 상수를 정리할 때 실제로 쓰는 상수는 사용처를 보여주고 남김([r2940425342](https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2940425342)).
- 근거:
  - "미사용되는 메서드네요 😢 전체적으로 많은 것 같아요~ 한번 확인해주세요!" — 주디, 2026-03-10, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2912534947
  - "IDE 자체에서 사용되지 않는 메서드를 검사하는 기능이 있음을 확인하여 미사용 메서드들을 제거하였습니다...!" — 루디, 2026-03-11, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916168561
  - "핸드 크기가 아닌 카드를 뽑기 전 후로 점수가 바뀌었는지를 체크하는 방식으로 테스트를 수정하고 handSize메서드를 제거하였습니다." — 루디, 2026-03-11, https://github.com/woowacourse/java-blackjack/pull/941#discussion_r2916198290
  - "사용되지 않는 상수로 보여요 😿 다른 곳에도 있어보입니다!" — 주디, 2026-03-16, https://github.com/woowacourse/java-blackjack/pull/1107#discussion_r2939036149
- 연결 원칙: 피드백 수용, Stay Humble
- 쓸 곳: 면접 "본인의 약점이나 반복된 실수, 그리고 개선 노력" / 회고
- 주의:
  - 습관이 고쳐졌다는 근거는 이 소스에 없음. "개선 중인 약점"으로만 쓸 것.
  - 사이클2의 `handSize` 재등장은 본인 설명상 브랜치 롤백 때문이며, 새로운 실수였는지는 확인 필요.
  - 성장 서사의 '해결' 부분으로 쓰려면 이후 미션 PR에서 근거를 더 찾아야 함.
