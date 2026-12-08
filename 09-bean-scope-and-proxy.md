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

## 🔥 5. 심화 (Deep Dive): 프록시 모드 비교, `RequestContextHolder` 원리 & `@Async` 함정

### 5-1. `ScopedProxyMode.TARGET_CLASS` vs `INTERFACES`
- **`TARGET_CLASS`**: 적용 대상이 구체 클래스일 때 사용. **CGLIB**로 클래스를 상속한 프록시를 생성 (`final` 클래스/메서드 불가).
- **`INTERFACES`**: 적용 대상이 인터페이스일 때 사용. **JDK Dynamic Proxy**로 인터페이스를 구현한 프록시를 생성.
- 실무에서는 인터페이스 없이 구체 클래스로 빈을 만드는 경우가 많아 `TARGET_CLASS`를 주로 사용합니다.

### 5-2. 스프링은 수많은 동시 요청 중에서 "내 요청의 `request` 빈"을 어떻게 찾아낼까?
비밀은 **`RequestContextHolder` 내부의 `ThreadLocal`**입니다!
1. HTTP 요청이 `DispatcherServlet`에 도착하면, `FrameworkServlet`이 현재 스레드의 `ThreadLocal`(`RequestContextHolder`)에 `ServletRequestAttributes`(현재 `HttpServletRequest` 포함)를 바인딩합니다.
2. `RequestScope.get()`이 호출되면 `RequestContextHolder.currentRequestAttributes()`에서 현재 스레드의 `HttpServletRequest` 속성에 저장된 빈을 꺼내 반환합니다.
3. HTTP 응답이 끝나면 `finally` 블록에서 등록된 `request` 빈들의 `@PreDestroy`를 호출하고 `ThreadLocal`을 깔끔하게 `reset()`(정리)합니다!

### 5-3. 🚨 실무 대형 함정: `@Async` 비동기 스레드에서 `request` 스코프 빈 접근 시 장애!
`RequestScope`는 **`ThreadLocal` 기반**입니다!
만약 `OrderController`에서 `@Async` 메서드를 호출해 **별도의 비동기 스레드 풀**로 작업을 넘겼는데, 그 비동기 메서드 안에서 `RequestLogger`(`request` 스코프 프록시)를 호출하면?
- **결과**: 비동기 스레드의 `ThreadLocal`에는 `HttpServletRequest`가 바인딩되어 있지 않으므로 **`ScopeNotActiveException: No thread-bound request found`** 에러가 터집니다!
- **해결책**:
  1. **(가장 권장)** 비동기 메서드를 호출하기 **전에** 필요한 값(`uuid`, `requestURL`, `userId` 등)을 추출해 일반 파라미터(DTO)로 넘기세요! (비동기 작업은 HTTP 요청 생명주기보다 더 오래 살 수 있으므로, 요청 객체 자체를 넘기면 안 됩니다.)
  2. 정말 컨텍스트 전파가 필요하다면 `TaskDecorator`를 구현해 부모 스레드의 컨텍스트(MDC 로그 컨텍스트 등)를 자식 스레드로 복사하고, 완료 시 `finally`에서 제거합니다.

### 5-4. 스코프 사용 시 실무 주의사항
- `request` 스코프 프록시는 마치 싱글톤처럼 보이지만 실제로는 요청마다 객체가 새로 생성되고 프록시 조회 비용이 발생합니다.
- 따라서 꼭 필요한 로깅·인증 컨텍스트 등에 **최소화해서 사용**하고, 남발하면 테스트와 유지보수가 어려워집니다. (실무 요청 단위 로깅은 보통 Servlet Filter + **SLF4J `MDC(Mapped Diagnostic Context)`**를 가장 많이 사용합니다!)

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
