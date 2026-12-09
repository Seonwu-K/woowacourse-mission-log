[우아한테크코스](https://woowacourse.github.io/) 8기 백엔드 과정에서 학습한 내용을 정리한 레포지토리입니다.

## 🐣 Level 1 (2026-02 ~ 04)
- 자바 프로그래밍 언어 문법 학습 (final, static, 접근 제어자, 스트림)
- 객체 지향 설계, 객체 간 책임 분배에 대한 학습
  - 데이터를 꺼내 판단하지 않고 객체에게 시키기 (Tell, Don't Ask)
  - 일급 컬렉션, 값 객체, 불변 객체
  - 인터페이스 default 메서드와 추상 클래스, 전략 패턴
  - 정적 팩토리 메서드와 캐싱
- 확장하기 쉬운 코드와 필요 없는 코드를 미리 써두는 것의 구분 (YAGNI)
- 테스트하기 어려운 코드를 설계 문제의 신호로 보는 연습
- JDBC와 H2를 이용한 게임 저장, 이어하기
- 페어 프로그래밍과 코드 리뷰를 통해 내 판단의 근거를 설명하는 연습

| Project       | Repository                                                              | Pull Requests                                                                                                                                                         |
| ------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Gemini 웹앱 출시 | [gemini-canvas-mission](https://github.com/Seonwu-K/gemini-canvas-mission) | [사용자가 있는 Gemini 웹앱 출시하기](https://github.com/woowacourse/gemini-canvas-mission/pull/26)                                                                                |
| 블랙잭           | [java-blackjack](https://github.com/Seonwu-K/java-blackjack/tree/step2)   | [사이클1 - 블랙잭 게임 실행](https://github.com/woowacourse/java-blackjack/pull/941)</br>[사이클2 - 블랙잭 베팅](https://github.com/woowacourse/java-blackjack/pull/1107)                     |
| Today I Learn | [web-today-i-learn](https://github.com/Seonwu-K/web-today-i-learn)       | [Today I Learn 페이지 만들기](https://github.com/woowacourse/web-today-i-learn/pull/60)                                                                                     |
| 장기            | [java-janggi](https://github.com/Seonwu-K/java-janggi/tree/step2)         | [사이클1 - 보드 초기화 + 기물 이동](https://github.com/woowacourse/java-janggi/pull/256)</br>[사이클2 - 기물 확장 + DB 적용](https://github.com/woowacourse/java-janggi/pull/351)          |

### 학습 로그
#### 테코톡
- [JVM 컴파일러](https://youtu.be/HGCSxKkwSjM) - 바이트코드, 인터프리터와 JIT 컴파일러
- [테코톡 회고](https://kimjoraeng.tistory.com/90)
#### 글쓰기
- [레벨1 글쓰기 미션](https://github.com/Seonwu-K/woowa-writing/blob/main/level1-review.md) - `부족함을 드러내기`, `발표 리허설`

## 🐥 Level 2 (2026-04 ~ 06)
- Spring 프레임워크 기반으로 웹 애플리케이션 작성하는 경험
- JdbcTemplate을 이용한 DB 연동, 메모리 저장소에서 JDBC 저장소로 교체
- 레이어드 아키텍처의 각 계층별 역할에 대한 고민
  - Controller, Service, Repository가 맡을 책임과 검증 로직의 위치
  - DAO와 Repository의 차이
  - 응답 DTO 분리, 도메인이 에러 응답 구조를 모르게 하기
- API 설계 기준 (엔드포인트, 상태 코드, 에러 응답과 ErrorCode)
- `@RestControllerAdvice`와 Bean Validation을 이용한 예외 처리
- 트랜잭션 경계를 유스케이스의 작업 단위로 보는 관점
- UNIQUE 제약을 이용한 동시성 제어와 동시성 테스트 (`ExecutorService`, `CountDownLatch`)
- N+1 쿼리와 쿼리 비용
- JPA로 전환하며 영속성 컨텍스트(1차 캐시, 변경 감지, 쓰기 지연)와 fetch join 학습
- 학습 범위와 시간 제한을 정하고 학습 로그를 남기는 학습법 만들기

| Project    | Repository                                                                                        | Pull Requests                                                                                                                                                                                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 방탈출 예약 관리  | [spring-roomescape-admin](https://github.com/Seonwu-K/spring-roomescape-admin/tree/seonwu-k)      | [방탈출 예약 관리](https://github.com/woowacourse/spring-roomescape-admin/pull/437)                                                                                                                                                                                  |
| 방탈출 사용자 예약 | [spring-roomescape-member](https://github.com/Seonwu-K/spring-roomescape-member/tree/step2)       | [사이클1 - 테마 + 사용자 예약](https://github.com/woowacourse/spring-roomescape-member/pull/341)</br>[사이클2 - 예약 변경/취소와 에러 처리](https://github.com/woowacourse/spring-roomescape-member/pull/456)                                                                        |
| 방탈출 예약 대기  | [spring-roomescape-waiting](https://github.com/Seonwu-K/spring-roomescape-waiting/tree/jpa-mission) | [사이클1 - 예약 대기](https://github.com/woowacourse/spring-roomescape-waiting/pull/370)</br>[사이클2 - 예약 대기 승인](https://github.com/woowacourse/spring-roomescape-waiting/pull/511)</br>[JPA 방탈출 예약 대기](https://github.com/woowacourse/spring-roomescape-waiting/pull/576) |

### 학습 로그
#### 글쓰기
- [레벨2 글쓰기 미션](https://github.com/Seonwu-K/woowa-writing/blob/main/level2-reivew.md) - `나만의 학습법 찾기`, `흔들리는 마음을 다루는 법`, `AI를 대하는 기준`

## 🐤 Level 3 (2026-07 ~ 08)
- 개인 실험 기간: 문제를 찾고 가설을 세운 뒤 가장 싼 방법으로 검증하는 경험
  - 불편 고르기 → 가설 한 문장 → 작은 프로토타입 → 사용자 반응 확인 → 배운 것 정리
  - 미래 의견 대신 최근에 겪은 일을 묻는 사용자 인터뷰, 관찰과 해석을 나눈 회고
  - 문제를 겪는 것과 내가 만든 해결책을 쓰는 것은 별개라는 것을 확인한 경험
- 팀 프로젝트: 화장품 전성분 기반 뷰티 정보 서비스 Poudy 기획과 개발
  - 기능 기획, 성분 데이터 설계, 관리자 기능 개발, 인프라 담당
  - MVP 출시 후 사용자 반응을 바탕으로 다음 방향을 정하는 경험
- 참고한 서적
  - The Mom Test
  - 린 스타트업

| Project        | Repository                                                                    | Description                    |
| -------------- | ----------------------------------------------------------------------------- | ------------------------------ |
| 주차 위치 기록 (개인 실험) | [parking_record-prototype](https://github.com/Seonwu-K/parking_record-prototype) | 주차 위치를 기록하는 프로토타입으로 문제와 해결책 검증 |
| Poudy (팀 프로젝트)  | [2026-poudy](https://github.com/woowacourse-teams/2026-poudy)                  | 화장품 전성분 기반 성분 분석 및 맞춤형 뷰티 정보 서비스 |

### 학습 로그
#### 글쓰기
- [레벨3 글쓰기 미션](https://github.com/Seonwu-K/woowa-writing/blob/main/level3-review.md) - `가설을 세우고 검증해`, `문제와 해결책은 별개다`, `정답이 없는 고민이라도 꺼내놓는 용기`, `서비스 개발은 끝이 아닌 시작이다`

## 🐔 Level 4 (2026-09 ~ 11)
- 톰캣 구조를 따라 HTTP 서버를 직접 구현하는 경험
  - HTTP 요청 파싱과 정적 파일 응답
  - 쿠키와 세션을 이용한 로그인
  - 스레드 풀로 동시 요청 처리, 대기열이 가득 차면 503 응답, 소켓 읽기 타임아웃
- 리플렉션과 애노테이션을 이용해 @MVC 프레임워크를 구현하는 경험
  - 애노테이션 기반 핸들러 매핑과 실행
  - JspView의 forward, redirect 처리와 JSON View
  - 기존 컨트롤러를 유지하며 점진적으로 리팩터링
- JDBC 라이브러리(JdbcTemplate)를 직접 구현하는 경험
  - 반복되는 JDBC 코드 리팩터링
  - 트랜잭션 적용과 트랜잭션 동기화
- 팀 프로젝트 Poudy 운영과 고도화

| Project      | Repository                                                  | Pull Requests                                                                                                                                                                                                                                                                                 |
| ------------ | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| HTTP 서버 구현   | [java-http](https://github.com/Seonwu-K/java-http/tree/step4) | [1단계 - HTTP 서버 구현하기](https://github.com/woowacourse/java-http/pull/1171)</br>[2단계 - 로그인 구현하기](https://github.com/woowacourse/java-http/pull/1249)</br>[3단계 - Controller 구현하기](https://github.com/woowacourse/java-http/pull/1384)</br>[4단계 - 동시성 확장하기](https://github.com/woowacourse/java-http/pull/1403) |
| MVC 프레임워크 구현 | [java-mvc](https://github.com/Seonwu-K/java-mvc/tree/step3)   | [1단계 - @MVC 프레임워크 구현하기](https://github.com/woowacourse/java-mvc/pull/1186)</br>[2단계 - 점진적인 리팩터링](https://github.com/woowacourse/java-mvc/pull/1234)</br>[3단계 - JSON View 구현하기](https://github.com/woowacourse/java-mvc/pull/1331)                                                                      |
| JDBC 라이브러리 구현 | [java-jdbc](https://github.com/Seonwu-K/java-jdbc/tree/step4) | [1단계 - JDBC 라이브러리 구현하기](https://github.com/woowacourse/java-jdbc/pull/1413)</br>[2단계 - 리팩터링](https://github.com/woowacourse/java-jdbc/pull/1433)</br>[3단계 - Transaction 적용하기](https://github.com/woowacourse/java-jdbc/pull/1532)</br>[4단계 - Transaction synchronization 적용하기](https://github.com/woowacourse/java-jdbc/pull/1586) |

### 학습 로그
#### 글쓰기
- [테크니컬 라이팅](https://github.com/Seonwu-K/woowa-writing/blob/main/tech.md) - `AI와 쓰는 문서, 무엇을 어디에 남길까`
