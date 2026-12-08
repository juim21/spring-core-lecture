# 5강. 싱글톤 컨테이너

> **한 줄 요약**: 웹 애플리케이션은 동시에 수많은 요청이 들어옵니다. 요청마다 객체를 새로 만들면 메모리가 터지므로, **객체를 딱 1개만 만들어 공유하는 '싱글톤 컨테이너'**를 사용합니다. 단, 공유 객체는 반드시 **무상태(Stateless)**로 설계해야 합니다!

---

## 1. 왜 싱글톤이 필요할까? (순수 DI 컨테이너의 문제)

3강에서 만들었던 순수 Java `AppConfig`를 떠올려 봅시다.
```java
AppConfig appConfig = new AppConfig();
MemberService service1 = appConfig.memberService(); // 새 객체 생성! (x01)
MemberService service2 = appConfig.memberService(); // 또 새 객체 생성! (x02)
```
### 😱 웹 서버에서 일어나는 대참사
우리 BeanCafe 앱이 대박 나서 **초당 1,000건의 주문 요청**이 들어온다고 합시다.
요청이 올 때마다 `OrderServiceImpl`과 내부의 `MemberRepository`, `DiscountPolicy`까지 매번 `new`로 새로 만든다면?
→ **1초에 3,000개의 객체가 생성되었다가 버려지며 메모리 낭비와 GC(가비지 컬렉션) 부하가 폭발**합니다!

### 💡 해결책: 싱글톤(Singleton)
> **클래스의 인스턴스가 JVM 안에 딱 1개만 생성되어 모두가 공유하게 만들자!**

### 🖨️ 일상 비유: 회사 공용 프린터
직원 100명이 문서를 인쇄할 때마다 프린터를 100대 사서 쓰고 버리지 않습니다. **복도에 공용 프린터 1대(싱글톤 빈)**를 두고, 100명이 각자의 문서(메서드 파라미터/지역변수)만 들고 와서 출력하고 돌아갑니다!

---

## 2. 직접 만드는 싱글톤 패턴의 한계 vs 싱글톤 컨테이너

개발자가 순수 Java로 싱글톤 패턴을 직접 구현하면 다음과 같습니다.
```java
public class SingletonService {
    // 1. static 영역에 객체 딱 1개만 미리 생성
    private static final SingletonService instance = new SingletonService();

    // 2. 오직 이 메서드를 통해서만 조회 허용
    public static SingletonService getInstance() {
        return instance;
    }

    // 3. 외부에서 new 키워드로 생성하지 못하도록 private 생성자!
    private SingletonService() {}
}
```
하지만 모든 서비스 클래스마다 이 코드를 직접 작성하면 **치명적인 단점**이 생깁니다:
- 코드가 지저분해진다 (보일러플레이트 코드).
- 클라이언트가 `ConcreteClass.getInstance()`처럼 구체 클래스에 의존한다 (**DIP, OCP 위반**).
- `private` 생성자 때문에 상속·모킹·테스트가 어렵다 (**안티패턴**이라 불리기도 함).

### ✨ 스프링 싱글톤 컨테이너의 마법
스프링 컨테이너는 **싱글톤 레지스트리(Singleton Registry)** 역할을 합니다.
- 개발자는 지저분한 `private` 생성자나 `getInstance()` 코드를 **단 한 줄도 작성할 필요가 없습니다!**
- 평범한 자바 클래스(POJO)를 스프링 빈으로 등록하기만 하면, **스프링 컨테이너가 알아서 딱 1개만 생성해 보관하고 공유**해 줍니다.
- 덕분에 싱글톤의 성능 이점은 챙기면서, DIP·OCP·테스트 용이성까지 모두 지킬 수 있습니다!

---

## 3. ⚠️ 싱글톤 방식의 가장 치명적인 주의점: 무상태(Stateless) 설계!

**실무에서 초보자들이 가장 많이 일으키는 대형 장애 1순위입니다!**
싱글톤 객체는 **여러 사용자(스레드)가 동시에 같은 인스턴스를 공유**하므로, 절대 상태를 유지(Stateful)하면 안 됩니다.

### ❌ 절대 하면 안 되는 코드 (Stateful 장애 예시)
```java
public class StatefulOrderService {
    private int price; // 💥 위험! 여러 사용자가 공유하는 '상태를 유지하는 필드'!

    public void order(String name, int price) {
        System.out.println("name = " + name + ", price = " + price);
        this.price = price; // 💥 여기서 문제 발생!
    }

    public int getPrice() {
        return price;
    }
}
```

#### 어떤 사고가 터질까?
```mermaid
sequenceDiagram
    participant UserA as 사용자 A (아메리카노 4,500원)
    participant Service as StatefulOrderService (싱글톤 1개)
    participant UserB as 사용자 B (케이크 20,000원)

    UserA->>Service: order("A", 4500) -> this.price = 4500
    UserB->>Service: order("B", 20000) -> this.price = 20000 (덮어씀!)
    UserA->>Service: getPrice()
    Service-->>UserA: 💥 20,000원 반환! (A가 B의 금액을 결제!)
```

### ✅ 올바른 코드 (Stateless 무상태 설계)
공유 필드(`this.price`)를 없애고, **지역 변수·파라미터·반환값**만 사용하세요!
```java
public class StatelessOrderService {
    // 공유 필드 없음! (다른 싱글톤 빈 참조용 '읽기 전용 final 필드'만 허용)
    public int order(String name, int price) {
        System.out.println("name = " + name + ", price = " + price);
        return price; // 지역 변수/파라미터는 스레드마다 독립된 Stack 메모리에 저장되므로 안전!
    }
}
```

### 무상태(Stateless) 설계 4원칙
1. 특정 클라이언트에 의존적인 필드가 있으면 안 된다.
2. 특정 클라이언트가 값을 변경할 수 있는 필드가 있으면 안 된다.
3. 가급적 **읽기 전용(`final`)**만 사용해야 한다.
4. 필드 대신 자바에서 공유되지 않는 **지역변수, 파라미터, `ThreadLocal`** 등을 사용해야 한다.

---

## 4. `@Configuration`과 바이트코드 조작의 마법 (CGLIB)

잠깐! 3강에서 작성한 `AppConfig` 코드를 다시 유심히 보세요. **이상한 점**이 있습니다!

```java
@Configuration
public class AppConfig {

    @Bean
    public MemberService memberService() {
        return new MemberServiceImpl(memberRepository()); // 1번 호출?
    }

    @Bean
    public OrderService orderService() {
        return new OrderServiceImpl(memberRepository(), discountPolicy()); // 2번 호출?
    }

    @Bean
    public MemberRepository memberRepository() {
        return new MemoryMemberRepository(); // 3번 호출? -> new가 3번 실행되나?!
    }
}
```
자바 문법만 보면 `new MemoryMemberRepository()`가 **최소 2~3번 호출되어 서로 다른 객체가 생성되어야 정상**입니다!
그런데 테스트로 확인해 보면 **`memberService`, `orderService`, 컨테이너에 등록된 `memberRepository`가 모두 똑같은 하나의 인스턴스**입니다! 도대체 어떻게?!

### 🪄 비밀: 스프링의 CGLIB 바이트코드 조작
`ac.getBean(AppConfig.class).getClass()`를 출력해 보면 우리가 기대한 `AppConfig`가 아닙니다!
```text
class com.beancafe.AppConfig$$SpringCGLIB$$0
```
스프링은 `@Configuration`이 붙은 클래스를 그대로 쓰지 않고, **CGLIB라는 바이트코드 조작 라이브러리**로 `AppConfig`를 상속받은 **가짜 자식 클래스(`AppConfig$$SpringCGLIB`)**를 동적으로 만들어 컨테이너에 등록합니다.

```mermaid
flowchart TD
    Call["memberRepository() 호출"] --> Check{"스프링 컨테이너에<br/>이미 등록된 빈인가?"}
    Check -- "예 (이미 있음)" --> ReturnExisting["컨테이너에서 기존 빈 찾아 반환!"]
    Check -- "아니오 (처음임)" --> CreateNew["원래 AppConfig.memberRepository() 호출<br/>-> 새 객체 생성 후 컨테이너에 등록 & 반환"]
```

### 만약 `@Configuration`을 빼고 `@Bean`만 붙이면 어떻게 될까?
- CGLIB 프록시가 생성되지 않고, **순수한 `AppConfig`가 그대로 등록**됩니다!
- `@Bean`으로 등록된 빈 자체는 컨테이너에 올라가지만, `memberService()` 내부에서 `memberRepository()`를 호출할 때 스프링 컨테이너를 거치지 않고 **진짜 `new MemoryMemberRepository()`가 매번 실행**되어 **싱글톤이 깨집니다!**
- **결론**: 스프링 설정 정보에는 고민하지 말고 항상 **`@Configuration`**을 붙이세요!

---

## 🧪 직접 따라 치는 실습: 싱글톤 비교, Stateful 장애 재현 & CGLIB 확인

> 📁 파일 위치: `src/test/java/spring/beancafecore/singleton/SingletonAndCglibTest.java`
> 사용자 A가 4,500원 주문했는데 **20,000원이 출력되는 Stateful 버그**와 **`AppConfig$$SpringCGLIB`**를 콘솔에서 직접 눈으로 확인해 보세요!

```java
package spring.beancafecore.singleton;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import spring.beancafecore.AppConfig;
import spring.beancafecore.member.MemberService;

import static org.assertj.core.api.Assertions.assertThat;

class SingletonAndCglibTest {

    @Test
    @DisplayName("1. 순수 자바 AppConfig(매번 새 객체) vs 스프링 싱글톤 컨테이너(항상 같은 객체)")
    void pureContainerVsSpringContainer() {
        // 순수 자바: 호출할 때마다 다른 객체 생성!
        AppConfig pureConfig = new AppConfig();
        MemberService pure1 = pureConfig.memberService();
        MemberService pure2 = pureConfig.memberService();
        System.out.println("pure1 = " + pure1);
        System.out.println("pure2 = " + pure2);
        assertThat(pure1).isNotSameAs(pure2); // 서로 다른 인스턴스!

        // 스프링 컨테이너: 항상 똑같은 싱글톤 인스턴스 반환!
        ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);
        MemberService spring1 = ac.getBean("memberService", MemberService.class);
        MemberService spring2 = ac.getBean("memberService", MemberService.class);
        System.out.println("spring1 = " + spring1);
        System.out.println("spring2 = " + spring2);
        assertThat(spring1).isSameAs(spring2); // == 비교 완전 동일!
    }

    @Test
    @DisplayName("2. Stateful 싱글톤 장애 직접 재현하기 (A가 4,500원 주문했는데 20,000원 나옴!)")
    void statefulServiceFail() {
        ApplicationContext ac = new AnnotationConfigApplicationContext(StatefulConfig.class);
        StatefulOrderService serviceA = ac.getBean(StatefulOrderService.class);
        StatefulOrderService serviceB = ac.getBean(StatefulOrderService.class);

        // 사용자 A: 아메리카노 4,500원 주문
        serviceA.order("사용자A", 4500);
        // 사용자 B: 케이크 20,000원 주문 (싱글톤 공유 필드 price를 덮어씀!)
        serviceB.order("사용자B", 20000);

        // 사용자 A가 자기 주문 금액 조회 -> 💥 20,000원이 나옴!!
        int userAPrice = serviceA.getPrice();
        System.out.println("💥 사용자 A의 조회 금액 = " + userAPrice + "원 (기대값: 4500원)");
        assertThat(userAPrice).isEqualTo(20000);
    }

    @Test
    @DisplayName("3. @Configuration의 CGLIB 바이트코드 조작 클래스명 직접 확인")
    void checkCglibClassName() {
        ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);
        AppConfig bean = ac.getBean(AppConfig.class);

        System.out.println("실제 등록된 AppConfig 클래스 = " + bean.getClass());
        // 출력 예: class spring.beancafecore.AppConfig$$SpringCGLIB$$0
        assertThat(bean.getClass().getName()).contains("SpringCGLIB");
    }

    static class StatefulOrderService {
        private int price; // 💥 공유 가변 필드!

        public void order(String name, int price) {
            this.price = price;
        }

        public int getPrice() {
            return price;
        }
    }

    @Configuration
    static class StatefulConfig {
        @Bean
        public StatefulOrderService statefulOrderService() {
            return new StatefulOrderService();
        }
    }
}
```

### 👀 예상 콘솔 출력
```text
pure1 = spring.beancafecore.member.MemberServiceImpl@6b53e23f
pure2 = spring.beancafecore.member.MemberServiceImpl@64d2d351
spring1 = spring.beancafecore.member.MemberServiceImpl@397fbdb
spring2 = spring.beancafecore.member.MemberServiceImpl@397fbdb
💥 사용자 A의 조회 금액 = 20000원 (기대값: 4500원)
실제 등록된 AppConfig 클래스 = class spring.beancafecore.AppConfig$$SpringCGLIB$$0
```

---

## 🔥 5. 심화 (Deep Dive): JVM 싱글톤 패턴, ThreadLocal 함정, Full vs Lite Mode

### 5-1. 순수 Java에서 완벽한 싱글톤 구현법 (면접 단골)
만약 스프링 없이 순수 자바 라이브러리에서 싱글톤을 구현해야 한다면 어떤 방식이 가장 안전할까요?
1. **DCL (Double-Checked Locking)**: `private static volatile Singleton instance;` (`volatile`을 빼면 CPU 명령어 재배치로 인해 초기화가 덜 끝난 객체를 다른 스레드가 읽을 수 있음).
2. **Bill Pugh Solution (Static Inner Holder — 권장)**:
   ```java
   public class HolderSingleton {
       private HolderSingleton() {}
       private static class Holder {
           private static final HolderSingleton INSTANCE = new HolderSingleton();
       }
       public static HolderSingleton getInstance() {
           return Holder.INSTANCE; // JVM 클래스 로딩 메커니즘으로 지연 로딩 + 스레드 안전 완벽 보장!
       }
   }
   ```
3. **Enum Singleton (Effective Java 권장)**: 리플렉션 공격과 직렬화/역직렬화 시 새 인스턴스 생성 문제까지 원천 차단.

### 5-2. `ThreadLocal` 사용 시 치명적 함정: 스레드 풀(Thread Pool) 오염!
"공유 필드 대신 `ThreadLocal`을 쓰면 안전하다"고 했지만, WAS(Tomcat)는 **스레드 풀**을 사용해 스레드를 재사용합니다!
- 요청 A가 스레드 `worker-1`에서 `ThreadLocal.set(userA)`를 저장하고, 응답 후 **`ThreadLocal.remove()`를 호출하지 않으면?**
- 다음 요청 B가 우연히 `worker-1`을 재사용할 때 **사용자 A의 데이터가 그대로 노출되는 대형 보안 사고**가 발생합니다!
- **규칙**: `ThreadLocal`을 쓰면 반드시 `try { ... } finally { threadLocal.remove(); }`로 정리해야 합니다.

### 5-3. `@Configuration(proxyBeanMethods = true vs false)` — Full Mode vs Lite Mode
Spring 5.2+ / Spring Boot에서는 `@Configuration`에 `proxyBeanMethods` 옵션을 제공합니다.
- **Full Mode (`proxyBeanMethods = true`, 기본값)**: CGLIB 프록시를 생성해 `@Bean` 메서드 간 상호 호출 시 싱글톤을 보장합니다.
- **Lite Mode (`proxyBeanMethods = false` 또는 `@Component` 내 `@Bean`)**: CGLIB 프록시를 생성하지 않습니다.
  - **왜 쓸까?**: 빈 메서드끼리 서로 직접 호출하지 않고 파라미터로 주입받는 경우라면, CGLIB 프록시 생성 비용을 아껴 **애플리케이션 기동 속도와 메모리 사용량을 최적화**할 수 있습니다! (실제로 Spring Boot의 많은 `@AutoConfiguration` 클래스들이 `proxyBeanMethods = false`를 사용합니다.)
  ```java
  @Configuration(proxyBeanMethods = false) // Lite Mode: 빠름!
  public class FastConfig {
      @Bean
      public MemberRepository memberRepository() { return new MemoryMemberRepository(); }

      @Bean // 직접 호출 대신 파라미터로 주입받으면 싱글톤 유지됨!
      public MemberService memberService(MemberRepository memberRepository) {
          return new MemberServiceImpl(memberRepository);
      }
  }
  ```

### 5-4. CGLIB의 기술적 제약사항
CGLIB는 대상 클래스를 **상속(extends)**하여 서브클래스 바이트코드를 생성합니다. 따라서:
- `@Configuration` 클래스에 **`final` 키워드**를 붙이면 상속 불가로 예외 발생!
- `@Bean` 메서드에 **`final` 또는 `private`**을 붙이면 오버라이딩 불가로 싱글톤 보장이 깨지거나 예외 발생!

---

## ✅ 6. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 스프링 컨테이너는 기본적으로 모든 빈을 **싱글톤**으로 관리하여 메모리 효율을 극대화한다.
2. 싱글톤 빈은 여러 스레드가 공유하므로 **반드시 무상태(Stateless)**로 설계해야 한다(공유 가변 필드 금지!).
3. `@Configuration`은 **CGLIB 바이트코드 조작**을 통해 `@Bean` 메서드 간 호출 시에도 싱글톤을 보장한다.

### 퀴즈
1. **Q1 (O/X)**: 스프링 빈 클래스 내부에 `private final MemberRepository memberRepository;`처럼 필드를 두는 것도 Stateful 설계이므로 금지된다.
2. **Q2**: `@Configuration`을 제거하고 `@Bean`만 남긴 설정 클래스에서, `memberService()`가 `memberRepository()`를 직접 호출하면 어떤 일이 발생하는가?
3. **Q3**: WAS 환경에서 `ThreadLocal`을 사용한 뒤 `remove()`를 호출하지 않으면 어떤 문제가 발생하는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **X**: 다른 싱글톤 빈을 참조하는 **읽기 전용(`final`) 불변 필드**는 여러 스레드가 동시에 읽어도 안전하므로 전혀 문제가 없습니다. 위험한 것은 요청마다 값이 바뀌는 **가변 상태 필드**입니다.
2. CGLIB 프록시가 적용되지 않아 `memberRepository()`가 호출될 때마다 `new MemoryMemberRepository()`가 새로 실행되어 **싱글톤이 깨집니다.**
3. 톰캣 같은 WAS는 스레드 풀의 스레드를 재사용하므로, 이전 사용자의 데이터가 다음 사용자 요청에 노출되는 **데이터 오염/보안 사고**가 발생합니다.

</details>

---
👉 다음 강의: [6강. 컴포넌트 스캔](./06-component-scan.md)
