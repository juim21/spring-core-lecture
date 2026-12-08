# 🌱 스프링 핵심 원리 - 입문부터 실무 심화까지 완전 정복

> 인프런 **「스프링 핵심 원리 - 기본편」** 커리큘럼의 핵심 주제들을 바탕으로, **초보자도 일상 비유와 그림으로 술술 이해할 수 있는 기초 설명**과 **실무·내부 동작 원리까지 파고드는 심화(Deep Dive)**를 한 번에 학습할 수 있도록 새롭게 구성한 오리지널 강의 노트입니다.

---

## 🎯 이 강의의 목표

1. **초보자 눈높이(입문)**: "스프링이 왜 필요한지"를 억지로 외우지 않고, 순수 Java 코드가 망가지는 순간을 직접 경험하며 자연스럽게 이해합니다.
2. **일관된 실습 도메인**: 전 챕터를 관통하는 친숙한 **☕ 카페 주문 & 할인 시스템(BeanCafe)** 예제로 객체 지향 설계부터 스프링 컨테이너, 스코프, 프록시까지 연결합니다.
3. **실무 & 내부 원리(심화)**: 각 챕터마다 `🔥 심화 (Deep Dive)` 파트를 두어, 스프링 프레임워크 소스 레벨 동작(CGLIB, ASM 스캐닝, 3단계 순환 참조 캐시, BeanPostProcessor, ThreadLocal 등)과 실무 트러블슈팅까지 마스터합니다.

---

## 🗺️ 전체 커리큘럼 & 학습 로드맵

```mermaid
flowchart TD
    C1["1강. 객체 지향 설계와 스프링<br/>(다형성, SOLID)"] --> C2["2강. 순수 Java 도메인 만들기<br/>(카페 주문/할인 예제)"]
    C2 --> C3["3강. 객체 지향 원리 적용<br/>(AppConfig, IoC/DI, 스프링 전환)"]
    C3 --> C4["4강. 스프링 컨테이너와 빈<br/>(ApplicationContext, BeanDefinition)"]
    C4 --> C5["5강. 싱글톤 컨테이너<br/>(무상태 설계, @Configuration & CGLIB)"]
    C5 --> C6["6강. 컴포넌트 스캔<br/>(@ComponentScan, 필터, 충돌)"]
    C6 --> C7["7강. 의존관계 자동 주입<br/>(생성자 주입, @Primary/@Qualifier, Map/List)"]
    C7 --> C8["8강. 빈 생명주기 콜백<br/>(@PostConstruct, @PreDestroy)"]
    C8 --> C9["9강. 빈 스코프와 프록시<br/>(Prototype, Provider, Request 스코프)"]
    C9 --> C10["부록. 실무 아키텍처 & 면접 Q&A<br/>(트러블슈팅 치트시트)"]
```

| 챕터 | 제목 | 핵심 입문 키워드 | 🔥 심화 (Deep Dive) 키워드 |
| :--- | :--- | :--- | :--- |
| **1강** | [객체 지향 설계와 스프링](./01-oop-and-spring.md) | 역할과 구현, 다형성, SOLID 5원칙 | vtable 동적 디스패치, 과도한 추상화(YAGNI), Spring 생태계 |
| **2강** | [순수 Java 예제 만들기](./02-domain-design-example.md) | 도메인 설계, 인터페이스 분리, 단위 테스트 | 동시성(`ConcurrentHashMap`), 금액 계산(`BigDecimal`), 테스트 더블 |
| **3강** | [객체 지향 원리 적용과 스프링 전환](./03-oop-principles-and-di.md) | OCP/DIP 위반, 관심사 분리(`AppConfig`), IoC/DI | Service Locator vs DI, 정적/동적 의존관계, 컨테이너 부트스트랩 |
| **4강** | [스프링 컨테이너와 스프링 빈](./04-spring-container-and-beans.md) | `ApplicationContext`, 빈 조회, 상속 관계 | `DefaultListableBeanFactory`, `BeanDefinition` 파이프라인, 확장 포인트 |
| **5강** | [싱글톤 컨테이너](./05-singleton-container.md) | 싱글톤 필요성, 무상태(Stateless) 설계, `@Configuration` | Java 싱글톤 5패턴, `ThreadLocal` 오염, Full vs Lite Mode, CGLIB 제약 |
| **6강** | [컴포넌트 스캔](./06-component-scan.md) | `@ComponentScan`, 탐색 위치, 필터, 빈 충돌 | ASM 바이트코드 스캔 원리, 스테레오타입 부가기능, Boot 충돌 방어 |
| **7강** | [의존관계 자동 주입](./07-dependency-injection.md) | 생성자 주입, Lombok, 다중 빈 해결, 전략 패턴(`Map`) | `AutowiredAnnotationBeanPostProcessor`, 3단계 순환 참조 캐시, 매칭 알고리즘 |
| **8강** | [빈 생명주기 콜백](./08-bean-lifecycle-callback.md) | 초기화/소멸 분리, `@PostConstruct`, `@PreDestroy` | 12단계 상세 생명주기, `@PostConstruct`+`@Transactional` 함정, Graceful Shutdown |
| **9강** | [빈 스코프](./09-bean-scope-and-proxy.md) | `prototype`, `ObjectProvider`, `request` 스코프, 프록시 | 프로토타입 누수, `ScopedProxyMode` 비교, `RequestContextHolder` & `@Async` 함정 |
| **부록** | [실무 종합 & 면접 치트시트](./10-practical-deep-dive-and-interview.md) | 전체 개념 연결 지도 | 실무 계층 아키텍처, 자주 터지는 장애 7선, 핵심 면접 Q&A 20선 |

---

## 📖 추천 학습 방법

### 🐣 입문자 (Java 기초 문법만 아는 상태)
1. 각 챕터의 **1~4절(비유 → 개념 → 코드 → 요약 & 퀴즈)**을 먼저 정독하세요.
2. `🔥 심화 (Deep Dive)` 파트는 1회독 때는 "아, 내부에 이런 원리가 있구나" 정도로 가볍게 훑고 넘어가도 좋습니다.
3. 1강~9강을 한 바퀴 완주한 뒤, 2회독에서 심화 파트를 깊게 파면 머릿속에 퍼즐이 완벽하게 맞춰집니다.

### 🚀 실무자 / 취업 준비생 (Spring Boot로 CRUD는 만들어 본 상태)
1. 기초 파트에서 자신이 "왜 그렇게 쓰는지 모르고 습관적으로 썼던 어노테이션"의 이유를 점검하세요.
2. 모든 챕터의 **`🔥 심화 (Deep Dive)`**와 **[부록: 실무 & 면접 Q&A](./10-practical-deep-dive-and-interview.md)**를 집중적으로 학습하며 자신의 프로젝트 코드와 비교해 보세요.
