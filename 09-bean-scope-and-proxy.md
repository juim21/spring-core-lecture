# 9강. 빈 스코프와 프록시 (Bean Scope & Proxy)

> **한 줄 요약**: 스프링 빈은 기본적으로 서버가 켜져서 꺼질 때까지 살아있는 **싱글톤**이지만, 요청할 때마다 새로 만드는 **프로토타입(Prototype)**이나 HTTP 요청 1건 동안만 살아있는 **웹 스코프(`request`)**도 존재합니다. 이들을 싱글톤 빈과 안전하게 조합하는 핵심 기술이 **Provider와 프록시(Proxy)**입니다!

---

## 1. 빈 스코프(Scope)란 무엇일까?

**스코프(Scope)**는 말 그대로 **"스프링 빈이 존재할 수 있는 범위(수명)"**를 뜻합니다.

### 🥤 일상 비유: 카페 컵의 종류
| 스코프 종류 | 일상 비유 | 생존 범위 |
| :--- | :--- | :--- |
| **`singleton`** (기본값) | 카페 공용 정수기 | 스프링 컨테이너 시작 ~ 종료까지 **딱 1개** 유지 |
| **`prototype`** | 일회용 종이컵 | 요청할 때마다 **새로 만들어 주고, 그 뒤엔 스프링이 신경 안 씀** |
| **`request`** (웹) | 손님 1명의 주문 영수증 | **HTTP 요청 1건**이 들어오고 나갈 때까지만 유지 |
| **`session`** (웹) | 로그인 회원 라커룸 | 웹 세션이 생성되고 종료될 때까지 유지 |
| **`application`** (웹) | 매장 전체 게시판 | 서블릿 컨텍스트와 같은 범위로 유지 |

---

## 2. 프로토타입(Prototype) 스코프의 특징과 함정

```java
@Scope("prototype")
@Component
public class PrototypeOrderTicket {
    private int count = 0;

    public void addCount() { count++; }
    public int getCount() { return count; }

    @PostConstruct public void init() { System.out.println("티켓 생성! " + this); }
    @PreDestroy    public void destroy() { System.out.println("❌ 절대 호출 안 됨!"); }
}
```

### ⚠️ 프로토타입 스코프의 핵심 3가지 특징
1. 컨테이너에 빈을 조회(`getBean`)할 때마다 **항상 새로운 인스턴스**를 생성해서 반환합니다.
2. 스프링 컨테이너는 **생성 → 의존관계 주입 → `@PostConstruct` 초기화**까지만 관여하고, 반환한 뒤에는 더 이상 관리하지 않습니다!
3. 따라서 컨테이너가 종료되어도 **`@PreDestroy` 같은 종료 메서드가 절대 호출되지 않습니다.** (종료 작업이 필요하면 빈을 받은 클라이언트가 직접 호출해야 함!)

### 😱 대형 함정: 싱글톤 빈과 프로토타입 빈을 함께 쓸 때!
아래 그림을 보세요. `SingletonClient`가 생성될 때 `PrototypeBean`을 주입받았습니다.
```mermaid
flowchart LR
    U1["사용자 A 호출"] --> SB["SingletonClient (싱글톤 1개)"]
    U2["사용자 B 호출"] --> SB
    SB -->|"생성 시점에 딱 1번 주입되어<br/>영원히 붙어 있음! 💥"| PB["PrototypeBean@x01<br/>(count: 1 -> 2 !!)"]
```
- `PrototypeBean`은 분명 프로토타입인데, **싱글톤 빈이 생성되는 시점에 딱 한 번 주입되어 계속 재사용**됩니다!
- 사용자 A가 `addCount()`를 호출하면 `1`, 사용자 B가 호출하면 `1`을 기대했는데 **`2`**가 되어 버립니다!

### ✅ 해결책: `ObjectProvider`로 필요할 때마다 컨테이너에서 새로 찾기 (DL: Dependency Lookup)
직접 `ApplicationContext`를 주입받으면 스프링에 너무 종속적이므로, 스프링이 제공하는 깔끔한 편의 도구 **`ObjectProvider<T>`**를 사용합니다.

```java
@Component
@RequiredArgsConstructor
public class SingletonClient {
    // PrototypeBean 자체가 아니라, "PrototypeBean을 찾아주는 대리인"을 주입받음!
    private final ObjectProvider<PrototypeOrderTicket> ticketProvider;

    public int logic() {
        // 호출할 때마다 스프링 컨테이너에서 새 프로토타입 빈을 생성해서 꺼내옴!
        PrototypeOrderTicket ticket = ticketProvider.getObject();
        ticket.addCount();
        return ticket.getCount(); // 항상 1!
    }
}
```
- **참고**: 자바 표준(`jakarta.inject:jakarta.inject-api`)을 원하면 `Provider<T>`(`provider.get()`)를 쓸 수도 있습니다. 스프링 환경에서는 별도 라이브러리 추가 없이 쓸 수 있는 `ObjectProvider`가 가장 편리합니다.

---

## 3. 웹 스코프 (`request` 스코프)와 치명적 오류

카페 주문 API에 요청이 들어올 때마다 **요청별 고유 UUID와 URL을 묶어서 로그를 남기는 `RequestLogger`**를 만든다고 해봅시다.
- 사용자 A 요청: `[uuid-A][/order] 주문 시작` → `[uuid-A][/order] 할인 완료`
- 사용자 B 요청: `[uuid-B][/order] 주문 시작` → `[uuid-B][/order] 할인 완료`
수백 명이 동시에 요청해도 로그가 섞이지 않게 하려면, **HTTP 요청 1건마다 독립된 `RequestLogger` 빈**이 필요합니다! → **`@Scope("request")`**!

```java
@Component
@Scope(value = "request")
public class RequestLogger {
    private String uuid;
    private String requestURL;

    public void setRequestURL(String requestURL) { this.requestURL = requestURL; }
    public void log(String message) {
        System.out.println("[" + uuid + "][" + requestURL + "] " + message);
    }

    @PostConstruct
    public void init() {
        this.uuid = UUID.randomUUID().toString();
        System.out.println("[" + uuid + "] request scope bean create: " + this);
    }

    @PreDestroy
    public void close() {
        System.out.println("[" + uuid + "] request scope bean close: " + this);
    }
}
```

### 💥 서버를 켜자마자 에러 폭발!
`OrderController`(싱글톤)에서 `private final RequestLogger logger;`를 바로 주입받으려 하면 서버 시작 시점에 에러가 터집니다!
```text
Error creating bean with name 'requestLogger': Scope 'request' is not active for the current thread
```
- **이유**: `OrderController`는 서버가 켜질 때(싱글톤) 생성되는데, 그때는 **아직 고객의 HTTP 요청이 단 하나도 들어오지 않았으므로 `request` 스코프 빈이 존재하지 않기 때문**입니다!

---

## 4. 해결책 1 (Provider) vs 해결책 2 (프록시 모드 — 🌟 마법!)

### 해결책 1: `ObjectProvider<RequestLogger>`
컨트롤러와 서비스에서 `loggerProvider.getObject()`를 HTTP 요청 처리 메서드 안에서 호출하면, 그때는 요청이 살아 있으므로 정상 동작합니다!
- *아쉬운 점*: 사용하는 곳마다 `ObjectProvider`를 쓰고 `.getObject()`를 호출해야 해서 코드가 조금 번거롭습니다.

### 해결책 2: 스코프 프록시 (`proxyMode = ScopedProxyMode.TARGET_CLASS`) ✨
단 **한 줄의 옵션**만 추가하면, 컨트롤러나 서비스 코드를 **싱글톤 빈 쓰듯이 그대로** 작성할 수 있습니다!

```java
@Component
@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestLogger {
    // 내부 코드는 그대로!
}
```
```java
@RestController
@RequiredArgsConstructor
public class OrderController {
    private final RequestLogger logger; // ✅ 그냥 바로 주입받음! 에러 안 남!

    @GetMapping("/order")
    public String order(HttpServletRequest request) {
        logger.setRequestURL(request.getRequestURL().toString());
        logger.log("controller 주문 접수");
        return "OK";
    }
}
```

### 🪄 프록시는 어떻게 이 마법을 부릴까?
```mermaid
sequenceDiagram
    participant Controller as OrderController (싱글톤)
    participant Proxy as RequestLogger$$CGLIB (가짜 프록시)
    participant Container as 스프링 컨테이너 (Request Scope)
    participant Real as 진짜 RequestLogger (현재 HTTP 요청용)

    Note over Controller,Proxy: 서버 기동 시: 가짜 프록시 객체(싱글톤처럼 동작)를 미리 주입해 둠!
    Controller->>Proxy: logger.log("주문 접수") 호출
    Proxy->>Container: 현재 스레드 HTTP 요청의 진짜 RequestLogger 조회!
    Container-->>Proxy: 진짜 RequestLogger 반환 (없으면 이때 생성)
    Proxy->>Real: 진짜 객체의 log("주문 접수") 위임 실행!
```

1. 서버 기동 시 CGLIB가 `RequestLogger`를 상속받은 **가짜 프록시 객체**를 만들어 `OrderController`에 미리 주입합니다.
2. 클라이언트가 실제로 `logger.log()` 메서드를 호출하는 순간, 가짜 프록시가 **현재 HTTP 요청에 묶인 진짜 `RequestLogger` 빈을 찾아서 작업을 위임**합니다!
3. **핵심 교훈**: Provider든 프록시든 본질은 딱 하나! **"진짜 객체 조회를 꼭 필요한 시점(실제 호출 시점)까지 지연(Lazy) 처리한다!"**

---

## 🧪 직접 따라 치는 실습: 프로토타입 함정 해결 & 웹 `request` 스코프 실시간 체험

### 실습 A: 프로토타입 함정(`count == 2`) → `ObjectProvider` 해결(`count == 1`)
> 📁 파일 위치: `src/test/java/spring/beancafecore/scope/SingletonWithPrototypeTest.java`

```java
package spring.beancafecore.scope;

import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.ObjectProvider;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Scope;

import static org.assertj.core.api.Assertions.assertThat;

class SingletonWithPrototypeTest {

    @Test
    @DisplayName("1. 함정 재현: 싱글톤에 프로토타입을 직접 주입하면 매번 같은 인스턴스를 재사용한다!")
    void singletonClientDirectInjectTrap() {
        AnnotationConfigApplicationContext ac =
                new AnnotationConfigApplicationContext(BadClientBean.class, PrototypeOrderTicket.class);

        BadClientBean client1 = ac.getBean(BadClientBean.class);
        int count1 = client1.logic();
        assertThat(count1).isEqualTo(1);

        BadClientBean client2 = ac.getBean(BadClientBean.class);
        int count2 = client2.logic(); // 💥 1을 기대했지만 2가 나옴!
        System.out.println("💥 함정 재현 결과 count2 = " + count2);
        assertThat(count2).isEqualTo(2);

        ac.close(); // 참고: 콘솔에 PrototypeOrderTicket의 @PreDestroy는 출력되지 않음!
    }

    @Test
    @DisplayName("2. 해결: ObjectProvider로 매 호출마다 새 프로토타입 빈을 꺼낸다!")
    void singletonClientWithProvider() {
        AnnotationConfigApplicationContext ac =
                new AnnotationConfigApplicationContext(GoodClientBean.class, PrototypeOrderTicket.class);

        GoodClientBean client1 = ac.getBean(GoodClientBean.class);
        assertThat(client1.logic()).isEqualTo(1);

        GoodClientBean client2 = ac.getBean(GoodClientBean.class);
        int count2 = client2.logic(); // ✅ 항상 새 프로토타입 -> 1!
        System.out.println("✅ Provider 해결 결과 count2 = " + count2);
        assertThat(count2).isEqualTo(1);

        ac.close();
    }

    static class BadClientBean {
        private final PrototypeOrderTicket ticket; // 생성 시점에 1번만 주입되어 고정!
        @Autowired public BadClientBean(PrototypeOrderTicket ticket) { this.ticket = ticket; }
        public int logic() { ticket.addCount(); return ticket.getCount(); }
    }

    static class GoodClientBean {
        private final ObjectProvider<PrototypeOrderTicket> ticketProvider;
        @Autowired public GoodClientBean(ObjectProvider<PrototypeOrderTicket> ticketProvider) {
            this.ticketProvider = ticketProvider;
        }
        public int logic() {
            PrototypeOrderTicket ticket = ticketProvider.getObject(); // 매번 새 빈 조회!
            ticket.addCount();
            return ticket.getCount();
        }
    }

    @Scope("prototype")
    static class PrototypeOrderTicket {
        private int count = 0;
        public void addCount() { count++; }
        public int getCount() { return count; }
        @PostConstruct public void init() { System.out.println("프로토타입 생성! " + this); }
        @PreDestroy public void destroy() { System.out.println("❌ 절대 호출 안 됨!"); }
    }
}
```

### 실습 B: 브라우저에서 웹 `request` 스코프 + 프록시 직접 체험하기 🌐
1. **`build.gradle`에 웹 의존성 1줄 추가** 후 코끼리 새로고침!
   ```groovy
   implementation 'org.springframework.boot:spring-boot-starter-web'
   ```
2. `src/main/java/spring/beancafecore/common/RequestLogger.java` 생성 (위 4절의 `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)` 코드 그대로!)
3. `src/main/java/spring/beancafecore/web/OrderController.java` 생성 (위 4절의 컨트롤러 코드 그대로!)
4. **`BeancafeCoreApplication.main()` 실행**!
   *(⚠️ 만약 `AppConfig` 빈 이름 충돌 에러가 나면, 잠시 `AppConfig`의 `@Configuration`만 주석 처리 후 실행하세요!)*
5. 브라우저에서 **`http://localhost:8080/order`** 접속 후 **새로고침(F5)을 3번** 눌러보세요!
   - 콘솔에 새로고침할 때마다 **완전히 다른 UUID로 생성 → 로그 출력 → 즉시 `@PreDestroy` 종료**가 찍히는 걸 실시간으로 확인할 수 있습니다! 🎉

---

## 🔥 5. 심화 (Deep Dive): 프록시 모드 비교, `RequestContextHolder` 원리 & `@Async` 함정

### 5-1. `ScopedProxyMode.TARGET_CLASS` vs `INTERFACES` (가짜 대역을 만드는 2가지 방법)
프록시는 진짜 `RequestLogger` 대신 컨트롤러에 먼저 들어가 앉아 있는 **가짜 대역 배우**입니다. 대역을 만들 때 재료가 **클래스냐, 인터페이스냐**에 따라 옵션을 고릅니다.
- **`TARGET_CLASS` (CGLIB 방식)**: `RequestLogger`처럼 **인터페이스 없이 그냥 클래스만 있을 때** 사용. 그 클래스를 상속(`extends`)한 가짜 자식 클래스를 대역으로 생성합니다. *(상속을 쓰므로 `final` 클래스/메서드는 불가)*
- **`INTERFACES` (JDK Dynamic Proxy 방식)**: `interface Logger`가 따로 있을 때 사용. 인터페이스를 구현(`implements`)한 대역을 생성합니다.
- **결론**: 실무에서는 인터페이스 없는 일반 클래스로 빈을 만드는 경우가 많아 대부분 **`TARGET_CLASS`**를 사용합니다.

### 5-2. 스프링은 손님 100명 중 "내 요청의 `request` 빈"을 어떻게 안 헷갈리고 찾을까?
비밀은 5강에서 배운 **`ThreadLocal` (직원 개인 주머니)**입니다! 카페에 손님 A, B, C가 동시에 들어오면 서버는 각 손님마다 전담 직원(스레드 1, 2, 3)을 1명씩 붙입니다.

1. **손님 입장 (HTTP 요청 도착)**: 스프링 출입구(`DispatcherServlet`)가 담당 직원의 **개인 주머니(`ThreadLocal`, 내부 이름은 `RequestContextHolder`)**에 **"이 손님의 주문서(`HttpServletRequest`)와 전용 `RequestLogger`"**를 쏙 넣어둡니다.
2. **주문 처리 중 (`logger.log()` 호출)**: 컨트롤러에 꽂혀 있던 가짜 대역(프록시)이 **"지금 일하는 직원 주머니(`RequestContextHolder`)에서 이 손님 전용 진짜 `RequestLogger` 꺼내와!"** 하고 찾아 실행합니다. *(각자 자기 주머니만 보니 손님 A와 B가 절대 안 섞임!)*
3. **손님 퇴장 (HTTP 응답 완료)**: 응답이 끝나면 스프링이 `finally` 블록에서 `@PreDestroy`를 호출하고 **직원 주머니를 깔끔하게 비워줍니다(`reset`)**!

> 💡 **한 줄 요약**: 복잡한 내부 클래스 이름(`DispatcherServlet`, `ServletRequestAttributes`)을 외울 필요 없이, **"스프링이 요청마다 스레드 개인 주머니(`ThreadLocal`)에 `request` 빈을 보관했다가 응답 끝나면 자동으로 비워준다!"**만 기억하세요!

### 5-3. 🚨 실무 대형 함정: `@Async` 비동기 스레드에서 `request` 빈 접근 시 장애!
> **`@Async`(비동기)**란? 이메일 발송처럼 오래 걸리는 작업을 **뒤쪽 주방 알바생(별도 비동기 스레드)**에게 넘기고, 카운터 직원(원래 스레드)은 손님에게 먼저 "주문 완료!" 응답부터 보내주는 기능입니다.

- **💥 왜 에러가 터질까?**:
  - 손님의 `RequestLogger`는 **카운터 직원 주머니(`ThreadLocal`)**에만 들어 있습니다!
  - 그런데 뒤쪽 주방 알바생(비동기 스레드)이 코드 안에서 `logger.log()`를 호출하면 **자기 주머니가 텅 비어 있으므로** 💥 **`ScopeNotActiveException: No thread-bound request found`** ("이 스레드에는 진행 중인 HTTP 요청이 없어요!") 에러가 폭발합니다!
- **✅ 해결책**:
  1. **(가장 권장)** 알바생한테 "내 주머니에서 직접 꺼내 써!" 하지 말고, **비동기 메서드를 호출하기 전에 필요한 값(`uuid`, `requestURL`, `userId` 등)을 미리 꺼내서 일반 파라미터(DTO)로 건네주세요!** *(비동기 작업은 HTTP 요청이 끝난 뒤에도 계속 실행될 수 있으므로 요청 객체 자체를 넘기면 안 됩니다.)*
  2. 정말 컨텍스트 전파가 필요하다면 `TaskDecorator`를 구현해 부모 스레드의 컨텍스트(로그 MDC 등)를 자식 스레드로 복사하고, 완료 시 `finally`에서 제거합니다.

### 5-4. 스코프 사용 시 실무 주의사항
- `request` 스코프 프록시는 겉으로 보면 평범한 싱글톤처럼 보이지만, 실제로는 요청마다 객체가 새로 생성되고 매번 주머니(`ThreadLocal`)를 조회하는 숨은 비용이 발생합니다.
- 따라서 꼭 필요한 로깅·인증 컨텍스트 등에 **최소화해서 사용**하고 남발하지 마세요! *(실무에서 단순 요청별 로그 ID를 찍을 때는 보통 로그 라이브러리의 **SLF4J `MDC`** 기능을 가장 많이 사용합니다.)*

---

## ✅ 6. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **프로토타입 빈**은 요청마다 새로 생성되며, 스프링은 생성·의존주입·초기화까지만 관리하고 **`@PreDestroy`는 호출하지 않는다.**
2. 싱글톤 빈 안에서 프로토타입이나 `request` 빈을 쓰려면 **`ObjectProvider`**(지연 조회) 또는 **`proxyMode = ScopedProxyMode.TARGET_CLASS`**(가짜 프록시)를 사용한다.
3. Provider와 프록시의 공통 본질은 **"진짜 객체 조회를 꼭 필요한 시점까지 지연 처리하는 것"**이다.
4. `request` 스코프는 `ThreadLocal`(`RequestContextHolder`) 기반이므로 `@Async` 등 별도 스레드에서는 직접 접근할 수 없다.

### 퀴즈
1. **Q1 (O/X)**: `@Scope("prototype")` 빈에 `@PreDestroy` 메서드를 작성하면 스프링 컨테이너 종료 시 자동으로 호출된다.
2. **Q2**: 싱글톤 컨트롤러에 `@Scope("request")` 빈을 프록시 옵션 없이 직접 주입하면 왜 애플리케이션 시작 시점에 오류가 발생하는가?
3. **Q3**: `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)` 설정 시, 스프링이 가짜 프록시 객체를 생성할 때 내부적으로 사용하는 기술은?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: 프로토타입 빈은 스프링 컨테이너가 초기화 후 클라이언트에 넘겨주고 더 이상 관리하지 않으므로, 종료 콜백(`@PreDestroy`)이 호출되지 않습니다.
2. 싱글톤 컨트롤러는 서버 기동 시점에 생성되며 의존관계를 주입받는데, 그 시점에는 아직 클라이언트로부터 들어온 HTTP 요청이 없기 때문에 `request` 스코프 빈이 활성화되지 않았기 때문입니다.
3. **CGLIB** (대상 클래스를 상속받은 가짜 프록시 서브클래스를 바이트코드로 동적 생성합니다.)

</details>

---
👉 마지막 부록: [부록. 실무 아키텍처 총정리 & 기술 면접 핵심 Q&A](./10-practical-deep-dive-and-interview.md)
