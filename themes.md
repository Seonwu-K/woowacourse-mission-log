# 레벨 1~2를 관통하는 주제

미션 문서(`missions/`)와 소재 카드(`cards/`)에서 여러 미션에 걸쳐 반복된 흐름만 모았습니다.
인용은 모두 공개 PR 대화 원문이고, 링크를 붙였습니다.

## 1. 기술을 먼저 쓰고 이유는 나중에 찾던 습관 → 이유를 먼저 적고, 그 이유도 검증받기

**받은 피드백 (레벨2)**
- 방탈출 예약 관리 리뷰: RowMapper를 쓰는 데 그치지 말고 어떤 문제를 해결하려는 패턴인지 챙겨 보라는 지적 ([admin#437 r3171749683](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3171749683))
- 레벨2 미션 전반에서 "왜 이 방식인가"를 선택 시점에 먼저 고민하라는 피드백을 여러 리뷰어에게 받음

**흐름**
| 시점 | 장면 | 근거 |
| --- | --- | --- |
| 레벨1 장기 (04/02) | 써 본 적 없는 Comparable을 쓰기 전에 공식 문서를 읽고, natural ordering이 아니라는 근거로 다른 방법을 제안해 리뷰어 동의를 얻음 | [janggi#256 r3026870390](https://github.com/woowacourse/java-janggi/pull/256#discussion_r3026870390) |
| 레벨2 예약 관리 (04/28~29) | 클래스 이름을 정하려고 Repository(DDD)와 DAO의 등장 배경을 시간 제한을 두고 조사 | [admin#437](https://github.com/woowacourse/spring-roomescape-admin/pull/437) diff의 학습 로그 |
| 같은 미션 (05/03) | 반대로 RowMapper는 예제를 그대로 썼다고 인정: "예제를 별다른 의도를 생각하지 않고 필요하다고 판단하여 바로 적용했던 코드였습니다." | [admin#437 r3177523953](https://github.com/woowacourse/spring-roomescape-admin/pull/437#discussion_r3177523953) |
| 레벨2 사용자 예약 (05/06~19) | 설계 기준(YAGNI, 에러 응답 기준)을 PR 본문에 먼저 적음. ErrorCode는 "누구를 위한 것인가"를 정하지 않았던 것이 원인이라고 짚고 다시 설계 | [member#456 r3263259000](https://github.com/woowacourse/spring-roomescape-member/pull/456#discussion_r3263259000) |
| 레벨2 예약 대기 (05/30~06/02) | Repository를 쓴 근거로 든 `@Repository` Javadoc을 잘못 읽었다고 인정: "'둘을 동일하게 취급한다'는 의미로 잘못 이해한 것 같습니다." | [waiting#370 r3338724233](https://github.com/woowacourse/spring-roomescape-waiting/pull/370#discussion_r3338724233) |
| 레벨2 예약 대기 2 (06/10~14) | 트랜잭션을 붙이지 않은 이유를 먼저 말했지만 동시성 관점에만 머물렀다고 인정하고, "유스케이스의 작업 단위"라는 기준을 더함 | [waiting#511 r3409048130](https://github.com/woowacourse/spring-roomescape-waiting/pull/511#discussion_r3409048130) |
| 레벨2 예약 대기 2 | 리뷰마다 "받은 리뷰 / 판단 기준 / 해결 내용"을 적는 기록 형식을 만듦 | waiting#511 diff `docs/pr-review/` |

**주의**
- DAO/Repository 조사는 매트 피드백보다 먼저다. "피드백을 받고 조사했다"가 아니라 "같은 미션 안에 이유부터 찾은 곳과 예제를 그대로 쓴 곳이 함께 있었다"가 정확하다.
- 이유를 먼저 말한 뒤에도 그 이유가 틀리거나 좁았던 일이 이어졌다(Javadoc 오독, 트랜잭션). "고쳤다"보다 "이유를 먼저 말하고 검증받는 방식으로 바꿔 가는 중이었다"가 사실에 맞다.

## 2. 리뷰어 제안을 그대로 받지 않고 근거를 들어 다른 방법 제안
- 블랙잭: if문을 enum으로 줄이라는 제안에 Predicate enum을 검토한 뒤 가독성을 근거로 판정 책임을 `Result`로 옮기자고 제안
- 장기: Comparable 대신 별도 비교 메서드 제안, 리뷰어 "루디의 의견에 동의합니다!"
- 사용자 예약: 페어를 YAGNI로 설득한 설계를 리뷰에서 "다른 개발자가 찾기 쉬운 위치" 관점을 받아 다시 바꿈

## 3. 리뷰를 반영하다 구조가 커지는 문제
- 예약 대기 2: private 메서드를 경계하라는 리뷰에 서비스와 팩토리를 새로 만들었다가, 아루의 "코드리뷰를 반영하시면서 구조가 더 복잡해지는 방향을 경계해주세요."를 받고 되돌려 도메인에 책임을 내림
- 이후 리뷰를 받으면 그 리뷰가 짚는 문제가 무엇인지 먼저 적고, 작은 수정으로 해결되는지부터 확인하기로 함

## 4. 기록하는 습관 (리뷰어가 공통으로 짚은 강점)
- 방탈출 예약 관리: PR 설명에 서비스 계층 미도입 이유, RowMapper 선택 근거 등 판단을 먼저 적고, 학습법을 v1→v2→v3로 버전 관리
- 제나(장기): "고민한 과정들을 자세히 글로 남겨주셔서 리뷰에 수월했습니다"
