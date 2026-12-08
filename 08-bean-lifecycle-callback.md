# 8강. 빈 생명주기 콜백 (Bean Lifecycle Callback)

> **한 줄 요약**: 데이터베이스 커넥션 풀이나 외부 결제 서버 소켓처럼 **"빈이 준비된 직후 연결을 열고, 서버가 꺼지기 직전에 안전하게 닫아야 하는 작업"**은 생성자가 아닌 **생명주기 콜백(`@PostConstruct`, `@PreDestroy`)**에 맡겨야 합니다!

---

## 1. 왜 빈 생명주기 콜백이 필요할까?

### ☕ 일상 비유: 카페 오픈 준비와 마감 정리
카페 건물(객체)을 짓는 것(`new`)과, 실제로 커피 머신을 예열하고 원두를 세팅하는 **오픈 준비(초기화)**, 영업 종료 후 머신 전원을 끄고 가스를 잠그는 **마감 정리(소멸)**는 별개의 단계입니다!

### 코드로 보는 문제 상황 (외부 결제 클라이언트 예제)
```java
public class PaymentNetworkClient {
    private String url;

    public PaymentNetworkClient() {
        System.out.println("생성자 호출, url = " + url);
        connect(); // ❌ 여기서 url은 아직 null!!
    }

    public void setUrl(String url) {
        this.url = url;
    }

    public void connect() { System.out.println("연결: " + url); }
    public void disconnect() { System.out.println("연결 종료: " + url); }
}
```
객체를 생성(`new`)하는 시점에는 아직 `setUrl(...)` 등 필요한 값이나 의존관계가 모두 세팅되지 않았을 수 있습니다.

### 🧭 스프링 빈의 이벤트 라이프사이클 (싱글톤 기준)
```mermaid
flowchart LR
    A["1. 스프링 컨테이너 생성"] --> B["2. 스프링 빈 생성<br/>(생성자 주입은 이때 실행)"]
    B --> C["3. 의존관계 주입<br/>(수정자/필드 주입)"]
    C --> D["4. 초기화 콜백<br/>(@PostConstruct)"]
    D --> E["5. 애플리케이션 사용"]
    E --> F["6. 소멸 전 콜백<br/>(@PreDestroy)"]
    F --> G["7. 스프링 종료"]
```

> 💡 **핵심 설계 원칙: 객체의 생성과 초기화를 분리하라!**
> - **생성자**: 필수 정보(파라미터)를 받아 메모리를 할당하고 **객체를 생성하는 책임**만 집니다.
> - **초기화 콜백**: 생성된 값을 활용해 **외부 커넥션 연결, 캐시 워밍업 등 무거운 동작**을 수행합니다.
> 이렇게 분리해야 유지보수가 쉬워지고, 필요 시 최초 요청 전까지 초기화를 지연시킬 수도 있습니다.

---

## 2. 스프링이 지원하는 3가지 생명주기 콜백 방법

### 방법 1: 인터페이스 구현 (`InitializingBean`, `DisposableBean`) — ⛔ 구식 (거의 사용 X)
```java
public class PaymentNetworkClient implements InitializingBean, DisposableBean {
    @Override public void afterPropertiesSet() { connect(); } // 초기화
    @Override public void destroy() { disconnect(); }         // 소멸
}
```
- **단점**: 스프링 전용 인터페이스에 코드가 강하게 묶임, 메서드 이름 변경 불가, 외부 라이브러리 코드에는 적용 불가.

### 방법 2: `@Bean` 설정 정보에 메서드 지정 — 🔧 외부 라이브러리용
```java
@Bean(initMethod = "init", destroyMethod = "close")
public PaymentNetworkClient paymentNetworkClient() {
    PaymentNetworkClient client = new PaymentNetworkClient();
    client.setUrl("https://pay.beancafe.kr");
    return client;
}
```
- **장점**: 코드가 스프링에 의존하지 않으며, **코드를 고칠 수 없는 외부 라이브러리(예: HikariCP `DataSource`)에도 초기화/종료 메서드를 지정**할 수 있습니다!
- **숨겨진 꿀기능 (`destroyMethod`의 추론 기능)**:
  - `destroyMethod`의 기본값은 `"(inferred)"`(추론)입니다.
  - 따로 적지 않아도 빈 클래스에 **`close` 또는 `shutdown`**이라는 이름의 메서드가 있으면 스프링이 자동으로 찾아서 호출해 줍니다! (끄고 싶으면 `destroyMethod = ""`)

### 방법 3: `@PostConstruct`, `@PreDestroy` 애노테이션 — 🌟 최우선 권장!
```java
import jakarta.annotation.PostConstruct; // Spring Boot 3+ (이전 버전은 javax.annotation)
import jakarta.annotation.PreDestroy;

public class PaymentNetworkClient {
    private String url;

    public void setUrl(String url) { this.url = url; }

    @PostConstruct
    public void init() {
        System.out.println("초기화 콜백 실행 -> 연결 시작: " + url);
    }

    @PreDestroy
    public void close() {
        System.out.println("소멸 전 콜백 실행 -> 안전하게 연결 종료: " + url);
    }
}
```
- **장점**:
  1. 최신 스프링에서 가장 권장하는 방법. 애노테이션 하나만 붙이면 끝!
  2. `jakarta.annotation.*`은 스프링 종속 기술이 아닌 **자바 표준(JSR-250)**이므로 다른 컨테이너에서도 동작.
  3. 컴포넌트 스캔(`@Component`)과 궁합이 완벽함.
- **유일한 단점**: 외부 라이브러리에는 애노테이션을 직접 붙일 수 없으므로, 그럴 때만 **방법 2(`@Bean(initMethod, destroyMethod)`)**를 사용하세요!

---

## 🧪 직접 따라 치는 실습: `@PostConstruct` / `@PreDestroy` 생명주기 눈으로 확인하기

> 📁 파일 위치: `src/test/java/spring/beancafecore/lifecycle/BeanLifeCycleTest.java`
> `ac.close()`를 호출할 때 **생성자 → 의존 주입 → `@PostConstruct` 연결 → 호출 → `@PreDestroy` 종료** 순서를 콘솔에서 직접 확인해 보세요!

```java
package spring.beancafecore.lifecycle;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

class BeanLifeCycleTest {

    @Test
    @DisplayName("빈 생성 -> @PostConstruct 초기화 -> 사용 -> ac.close() 시 @PreDestroy 자동 호출!")
    void lifeCycleTest() {
        // close() 메서드를 쓰려면 ApplicationContext 대신 ConfigurableApplicationContext 타입 사용!
        ConfigurableApplicationContext ac =
                new AnnotationConfigApplicationContext(LifeCycleConfig.class);

        PaymentNetworkClient client = ac.getBean(PaymentNetworkClient.class);
        client.call("아메리카노 4,500원 결제 요청");

        ac.close(); // ✅ 스프링 컨테이너 종료 -> @PreDestroy 자동 호출!
    }

    @Configuration
    static class LifeCycleConfig {
        @Bean
        public PaymentNetworkClient paymentNetworkClient() {
            PaymentNetworkClient client = new PaymentNetworkClient();
            client.setUrl("https://pay.beancafe.kr");
            return client;
        }
    }

    static class PaymentNetworkClient {
        private String url;

        public PaymentNetworkClient() {
            System.out.println("1. 생성자 호출, url = " + url); // 아직 null!
        }

        public void setUrl(String url) {
            this.url = url;
        }

        @PostConstruct
        public void init() {
            System.out.println("2. [@PostConstruct] 결제 서버 연결 시작: " + url);
        }

        public void call(String message) {
            System.out.println("3. [사용] 서버(" + url + ") 전송 -> " + message);
        }

        @PreDestroy
        public void close() {
            System.out.println("4. [@PreDestroy] 결제 서버 연결 안전 종료: " + url);
        }
    }
}
```

### 👀 예상 콘솔 출력
```text
1. 생성자 호출, url = null
2. [@PostConstruct] 결제 서버 연결 시작: https://pay.beancafe.kr
3. [사용] 서버(https://pay.beancafe.kr) 전송 -> 아메리카노 4,500원 결제 요청
4. [@PreDestroy] 결제 서버 연결 안전 종료: https://pay.beancafe.kr
```

---

## 🔥 3. 심화 (Deep Dive): 12단계 상세 라이프사이클 & `@PostConstruct` + `@Transactional` 함정

### 3-1. 스프링 빈 내부 전체 생명주기 12단계 (면접 최상급 지식)
단순화된 7단계 안쪽에서 실제로는 아래 순서대로 실행됩니다:
1. **인스턴스화 (Instantiation)**: 생성자 호출 (`new`).
2. **프로퍼티/의존성 주입 (Populate Properties)**: 수정자/필드 `@Autowired` 주입.
3. **`BeanNameAware.setBeanName()`**: 빈 이름 전달.
4. **`BeanFactoryAware.setBeanFactory()` / `ApplicationContextAware.setApplicationContext()`**: 컨테이너 참조 전달.
5. **`BeanPostProcessor.postProcessBeforeInitialization()`**: 초기화 직전 후처리 (**여기서 `CommonAnnotationBeanPostProcessor`가 `@PostConstruct` 메서드를 실행!**).
6. **`InitializingBean.afterPropertiesSet()`** 실행.
7. **커스텀 `@Bean(initMethod = ...)`** 실행.
8. **`BeanPostProcessor.postProcessAfterInitialization()`**: 초기화 직후 후처리 (**⭐ 바로 여기서 AOP 프록시—`@Transactional`, `@Async`, `@Cacheable`—가 생성되어 원본 빈을 감쌉니다!**).
9. *(애플리케이션 실행 및 빈 사용)*
10. **`@PreDestroy`** 실행 (`DestructionAwareBeanPostProcessor`).
11. **`DisposableBean.destroy()`** 실행.
12. **커스텀 `@Bean(destroyMethod = ...)`** 실행.

### 3-2. 🚨 실무에서 정말 많이 빠지는 함정: "`@PostConstruct` 안에서 `@Transactional`이 안 먹혀요!"
위 **5번**과 **8번**의 순서를 다시 보세요!
- `@PostConstruct`는 **5번(초기화 전 단계)**에서 **원본 객체** 위에서 실행됩니다.
- `@Transactional`을 처리하는 AOP 프록시는 **8번(초기화 후 단계)**에 만들어집니다!
- 따라서 `@PostConstruct` 메서드에 `@Transactional`을 붙이거나, `@PostConstruct` 안에서 자기 자신의 `@Transactional` 메서드를 호출하면 **아직 프록시가 생성되기 전이므로 트랜잭션이 전혀 적용되지 않습니다!**

#### ✅ 실무 해결책: `ApplicationReadyEvent` 리스너 사용!
모든 빈 생성과 AOP 프록시 적용, 웹 서버 기동까지 완전히 끝난 뒤 실행되는 이벤트를 사용하세요:
```java
@Component
@RequiredArgsConstructor
public class CafeDataInitializer {
    private final MenuService menuService; // AOP 프록시가 완벽히 적용된 빈!

    @EventListener(ApplicationReadyEvent.class)
    public void initDefaultMenus() {
        menuService.createInitialMenusWithTransaction(); // ✅ @Transactional 정상 동작!
    }
}
```

### 3-3. 실무 운영 핵심: Graceful Shutdown과 `@PreDestroy`
운영 서버를 배포(재시작)할 때 `kill -9`(강제 종료)를 쓰면 `@PreDestroy`가 호출되지 않고 진행 중이던 결제·주문 요청이 중간에 끊깁니다!
- `SIGTERM`(`kill -15`) 시그널을 보내면 스프링의 **JVM Shutdown Hook**이 동작해 `ApplicationContext.close()`를 호출하고 `@PreDestroy`가 안전하게 실행됩니다.
- Spring Boot에서는 아래 설정으로 **진행 중인 HTTP 요청이 모두 완료될 때까지 기다린 뒤** 빈을 종료하는 **Graceful Shutdown**을 켤 수 있습니다:
  ```yaml
  server:
    shutdown: graceful
  spring:
    lifecycle:
      timeout-per-shutdown-phase: 30s
  ```

---

## ✅ 4. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **객체 생성(생성자)**과 **무거운 초기화(외부 연결 등)**는 명확히 분리하는 것이 좋다.
2. 기본은 무조건 자바 표준인 **`@PostConstruct`와 `@PreDestroy`**를 사용한다.
3. 코드를 수정할 수 없는 외부 라이브러리에 적용할 때만 **`@Bean(initMethod = ..., destroyMethod = ...)`**를 사용한다.
4. `@PostConstruct`는 AOP 프록시 생성 이전에 실행되므로, 트랜잭션이 필요한 초기 작업은 **`@EventListener(ApplicationReadyEvent.class)`**를 사용한다.

### 퀴즈
1. **Q1**: `@Bean(destroyMethod = ...)`를 생략했을 때 스프링이 자동으로 찾아 호출해 주는 대표적인 메서드 이름 2가지는?
2. **Q2**: 외부 라이브러리 클래스의 초기화/종료 메서드를 지정할 때 `@PostConstruct` 대신 `@Bean(initMethod, destroyMethod)`를 써야 하는 이유는?
3. **Q3**: `@PostConstruct` 메서드에 `@Transactional`을 붙였을 때 트랜잭션이 적용되지 않는 이유를 `BeanPostProcessor` 실행 순서와 연관 지어 설명하시오.

<details>
<summary>정답 및 해설 보기</summary>

1. **`close`**, **`shutdown`** (기본값 `"(inferred)"` 추론 기능 덕분입니다.)
2. 외부 라이브러리는 이미 컴파일된 바이너리(`.jar`)이므로 소스 코드를 직접 열어 `@PostConstruct` 애노테이션을 붙일 수 없기 때문입니다.
3. `@PostConstruct`는 `postProcessBeforeInitialization` 시점에 원본 객체에서 실행되지만, `@Transactional`용 AOP 프록시는 그 이후인 `postProcessAfterInitialization` 시점에 생성되기 때문입니다.

</details>

---
👉 다음 강의: [9강. 빈 스코프와 프록시](./09-bean-scope-and-proxy.md)
