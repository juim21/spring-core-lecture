# 3강. 객체 지향 원리 적용과 스프링 전환 (IoC / DI)

> **한 줄 요약**: 기획자가 "할인 정책을 10%로 바꿔주세요!"라고 하자 우리 코드의 **DIP/OCP 위반**이 터집니다. 이를 해결하기 위해 **공연 기획자(`AppConfig`)**를 도입하고, 이 역할을 **스프링 컨테이너**에게 넘겨줍니다!

---

## 1. 위기 발생: 새로운 할인 정책(10% 정률 할인) 등장!

오픈 직전 카페 사장님이 말합니다.
> *"1,000원 정액 할인 대신, **VIP 고객은 주문 금액의 10% 할인**으로 바꿔주세요!"*

좋아요! 우리는 2강에서 인터페이스를 만들어 뒀으니 새 구현체만 만들면 되겠네요!

```java
public class RateDiscountPolicy implements DiscountPolicy {
    private static final int DISCOUNT_PERCENT = 10;

    @Override
    public int discount(Member member, int price) {
        if (member.getGrade() == Grade.VIP) {
            return price * DISCOUNT_PERCENT / 100;
        }
        return 0;
    }
}
```

### 😱 그런데 적용하려고 보니 이상하다?!
새 정책을 적용하려면 `OrderServiceImpl`의 코드를 **직접 수정**해야 합니다!

```java
public class OrderServiceImpl implements OrderService {
    private final MemberRepository memberRepository = new MemoryMemberRepository();
    // ❌ 기존 코드를 지우고 새 코드로 고쳐야 함!
    // private final DiscountPolicy discountPolicy = new FixDiscountPolicy();
    private final DiscountPolicy discountPolicy = new RateDiscountPolicy();
}
```

### 🔍 원인 분석: 기대했던 그림 vs 현실
- **우리가 기대했던 의존관계**: `OrderServiceImpl` → `DiscountPolicy` (추상화에만 의존)
- **실제 코드의 의존관계**: `OrderServiceImpl` → `DiscountPolicy` **+ `FixDiscountPolicy` / `RateDiscountPolicy`** (구체 클래스에도 의존!)

```mermaid
flowchart LR
    OSI["OrderServiceImpl"] --> DP["DiscountPolicy (인터페이스)"]
    OSI -.->|"❌ 직접 new 때문에<br/>구현체에도 의존!"| RDP["RateDiscountPolicy (구현체)"]
```

1. **DIP 위반**: 클라이언트(`OrderServiceImpl`)가 인터페이스뿐만 아니라 구체 클래스에도 의존하고 있다.
2. **OCP 위반**: 기능을 확장(`RateDiscountPolicy`)했는데 클라이언트 코드를 수정해야 했다.

### 💡 해결의 실마리
`OrderServiceImpl`이 인터페이스에만 의존하도록 코드를 바꿔봅시다.
```java
public class OrderServiceImpl implements OrderService {
    private MemberRepository memberRepository;
    private DiscountPolicy discountPolicy; // 인터페이스에만 의존!
}
```
어? 이대로 실행하면 당연히 **`NullPointerException`**이 터집니다!
그렇다면 **누군가가 밖에서 `OrderServiceImpl`에 `DiscountPolicy`의 구현 객체를 대신 생성해서 넣어(주입해) 주어야 합니다!**

---

## 2. 관심사의 분리: 공연 기획자 `AppConfig` 등장!

### 🎭 비유로 이해하기
지금까지 `OrderServiceImpl`(로미오 배우)은:
1. 본인 연기(주문 생성)도 하고,
2. 상대역 줄리엣 배우(`FixDiscountPolicy`)를 **직접 캐스팅(`new`)**까지 했습니다!

배우가 너무 많은 책임을 지고 있죠. 이제 **배우 캐스팅과 무대 설정을 전담하는 '공연 기획자(`AppConfig`)'**를 따로 둡시다!

### `AppConfig` 작성 (애플리케이션 전체 설정/조립 담당)
```java
public class AppConfig {

    public MemberService memberService() {
        return new MemberServiceImpl(memberRepository());
    }

    public OrderService orderService() {
        return new OrderServiceImpl(memberRepository(), discountPolicy());
    }

    public MemberRepository memberRepository() {
        return new MemoryMemberRepository();
    }

    public DiscountPolicy discountPolicy() {
        // ✅ 할인 정책 변경? 이제 딱 이 한 줄만 바꾸면 끝!
        return new RateDiscountPolicy();
    }
}
```

### 생성자를 통해 주입받도록 변경된 `OrderServiceImpl`
```java
public class OrderServiceImpl implements OrderService {
    private final MemberRepository memberRepository;
    private final DiscountPolicy discountPolicy;

    // 생성자를 통해 외부(AppConfig)에서 구현 객체를 주입받음!
    public OrderServiceImpl(MemberRepository memberRepository, DiscountPolicy discountPolicy) {
        this.memberRepository = memberRepository;
        this.discountPolicy = discountPolicy;
    }

    @Override
    public Order createOrder(Long memberId, String menuName, int menuPrice) {
        Member member = memberRepository.findById(memberId);
        int discountPrice = discountPolicy.discount(member, menuPrice);
        return new Order(memberId, menuName, menuPrice, discountPrice);
    }
}
```

### 🎉 결과 확인
- **DIP 완성**: `OrderServiceImpl` 소스 코드 어디에도 `FixDiscountPolicy`나 `RateDiscountPolicy`가 없습니다! 오직 인터페이스에만 의존합니다.
- **OCP 완성**: 할인 정책을 바꿀 때 **사용 영역(`OrderServiceImpl`)의 코드는 단 한 줄도 건드리지 않고**, **구성 영역(`AppConfig`)**만 변경하면 됩니다!
- **SRP 완성**: 객체 생성/연결 책임은 `AppConfig`가, 실행 책임은 각 서비스 객체가 담당합니다.

---

## 3. 드디어 등장하는 핵심 용어: IoC, DI, 컨테이너

우리가 방금 `AppConfig`로 만든 구조에 개발자들이 멋진 학술 용어를 붙였을 뿐입니다!

1. **IoC (Inversion of Control, 제어의 역전)**
   - 기존: `OrderServiceImpl`이 스스로 필요한 객체를 생성하고 제어함.
   - 변경 후: `OrderServiceImpl`은 어떤 구현체가 들어올지 모른 채 수동적으로 자기 로직만 실행하고, **프로그램의 제어 흐름 전체를 외부(`AppConfig`)가 관리**함.
   - *참고 — 프레임워크 vs 라이브러리*: 내가 작성한 코드를 제어하고 대신 실행해 주면 **프레임워크**(Spring, JUnit), 내 코드가 직접 흐름을 제어하며 필요할 때 불러다 쓰면 **라이브러리**(Gson, Apache Commons).

2. **DI (Dependency Injection, 의존관계 주입)**
   - 외부(`AppConfig`)에서 실제 구현 객체를 생성해서 클라이언트에게 생성자/메서드 등으로 전달해 주는 행위.
   - **정적 클래스 의존관계**: 코드의 `import`만 보고 알 수 있는 관계 (`OrderServiceImpl` → `DiscountPolicy`).
   - **동적 객체 인스턴스 의존관계**: 애플리케이션 **실행 시점(Runtime)**에 실제 생성된 객체가 연결되는 관계 (`OrderServiceImpl` → `RateDiscountPolicy` 인스턴스).

3. **IoC 컨테이너 / DI 컨테이너**
   - `AppConfig`처럼 객체를 생성하고 관리하면서 의존관계를 연결해 주는 것. 주로 의존관계 주입에 초점을 맞춰 **DI 컨테이너**라고 부릅니다.

---

## 4. 순수 Java `AppConfig` → 스프링으로 전환하기!

이제 우리가 만든 `AppConfig`를 스프링 컨테이너가 관리하도록 애노테이션 딱 2개만 붙여봅시다!

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration // "이 클래스는 스프링 설정 정보입니다!"
public class AppConfig {

    @Bean // "이 메서드가 반환하는 객체를 스프링 컨테이너에 등록(스프링 빈)해 주세요!"
    public MemberService memberService() {
        return new MemberServiceImpl(memberRepository());
    }

    @Bean
    public OrderService orderService() {
        return new OrderServiceImpl(memberRepository(), discountPolicy());
    }

    @Bean
    public MemberRepository memberRepository() {
        return new MemoryMemberRepository();
    }

    @Bean
    public DiscountPolicy discountPolicy() {
        return new RateDiscountPolicy();
    }
}
```

### 스프링 컨테이너에서 꺼내 쓰기
```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class CafeApp {
    public static void main(String[] args) {
        // 1. 스프링 컨테이너 생성 (AppConfig 설정 정보를 읽어들임)
        ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);

        // 2. 컨테이너에서 필요한 빈(Bean) 조회
        MemberService memberService = ac.getBean("memberService", MemberService.class);
        OrderService orderService = ac.getBean("orderService", OrderService.class);

        memberService.join(new Member(1L, "김단골", Grade.VIP));
        Order order = orderService.createOrder(1L, "카페라떼", 5000);
        System.out.println("할인 금액 = " + order.getDiscountPrice()); // 500원!
    }
}
```

> ❓ **초보자 질문**: *"순수 Java `AppConfig`로도 잘 돌아갔는데, 굳이 스프링으로 바꾸면 뭐가 더 좋은가요?"*
> 👉 **대답**: 지금부터 배울 **싱글톤 자동 관리(5강), 컴포넌트 스캔(6강), 자동 주입(7강), 생명주기 관리(8강), AOP, 트랜잭션** 등 어마어마한 기능들을 스프링 컨테이너가 공짜로 제공해 주기 때문입니다!

---

## 🔥 5. 심화 (Deep Dive): DI 패턴 vs Service Locator, 컨테이너 부트스트랩

### 5-1. 의존관계 주입(DI) vs 서비스 로케이터(Service Locator) 패턴
객체 생성 책임을 분리하는 또 다른 고전 패턴으로 **서비스 로케이터**가 있습니다.

> ☕ **10초 비유**
> - **생성자 DI (추천)**: 바리스타에게 원두와 우유를 **손에 직접 쥐여주고** *"라떼 만들어 주세요!"* 하는 방식
> - **Service Locator (비추천)**: 바리스타에게 아무것도 안 주고, 바리스타가 **직접 공용 창고(`ServiceLocator`)에 가서 몰래 재료를 꺼내 쓰는** 방식

```java
// ❌ Service Locator 패턴 (비권장)
public class OrderServiceImpl implements OrderService {
    public OrderServiceImpl() {} // 겉모습만 봐서는 뭘 필요로 하는지 전혀 안 보임!

    public Order createOrder(...) {
        // 🙈 메서드 안쪽에서 몰래 창고(ServiceLocator)에서 꺼내 씀!
        DiscountPolicy policy = ServiceLocator.getBean(DiscountPolicy.class);
        ...
    }
}
```

#### 왜 생성자 DI가 압도적으로 좋을까?
1. **은닉된 의존성 제거 (생성자 겉면에 투명하게 드러남)**
   - **시그니처(Signature)**란 생성자나 메서드의 겉모습(파라미터 목록)을 뜻합니다.
   - **Service Locator**는 `new OrderServiceImpl()`처럼 겉모습만 봐서는 어떤 부품이 필요한지 숨겨져 있어(**은닉된 의존성**), 막상 실행해 보고 나서야 창고에 빈이 없다는 에러가 터집니다.
   - 반면 **생성자 DI**는 `new OrderServiceImpl(memberRepository, discountPolicy)`처럼 **필요한 부품이 생성자 겉면에 투명하게 드러나고**, 하나라도 빼먹으면 컴파일 에러로 즉시 잡아줍니다.
2. **프레임워크 종속성 제거 (순수 자바 POJO 유지)**
   - **POJO (Plain Old Java Object)**란 `import org.springframework...` 같은 프레임워크 코드 없이 **순수 자바 문법만으로 만든 평범한 클래스**를 말합니다.
   - **Service Locator**는 도메인 코드 안에 `ServiceLocator`나 `ApplicationContext`가 직접 박혀 있어, 간단한 단위 테스트 하나를 돌려도 매번 거대한 컨테이너를 먼저 띄워야 합니다.
   - **생성자 DI**는 스프링 코드가 단 한 줄도 들어가지 않는 **순수 POJO**를 유지하므로, 스프링 없이도 가짜 객체를 바로 넣어 0.01초 만에 단위 테스트할 수 있습니다!

### 5-2. `new AnnotationConfigApplicationContext(AppConfig.class)` 내부 부트스트랩 흐름
**부트스트랩(Bootstrap)**이란 컴퓨터가 부팅되듯 **스프링 컨테이너가 처음 켜지면서 영업 준비를 마치는 과정**을 말합니다.
이 한 줄을 실행하면 내부에서 `AbstractApplicationContext.refresh()`가 실행되며, 마치 **🏪 카페 오픈 준비 6단계**처럼 진행됩니다.

| 순서 | 스프링 내부 메서드 | 🏪 카페 오픈 비유 | 실제로 하는 일 |
| :---: | :--- | :--- | :--- |
| **1** | `prepareRefresh()` | 출근 & 전기·수도 점검 | 시작 시간 기록, 실행 환경(`Environment`: local/prod 등) 이상 없는지 검증 |
| **2** | `obtainFreshBeanFactory()` | 텅 빈 창고 문 열기 | 빈을 저장할 내부 창고(`DefaultListableBeanFactory`) 준비 및 `AppConfig` 등록 |
| **3** | `invokeBeanFactoryPostProcessors()` | **설계도 목록 적기** | `ConfigurationClassPostProcessor`가 `@Configuration`, `@Bean`, `@ComponentScan`을 읽어 **설계도(`BeanDefinition`) 목록**만 먼저 등록 *(아직 실제 객체 생성 X!)* |
| **4** | `registerBeanPostProcessors()` | **조립·포장 직원 먼저 배치** | 빈이 만들어질 때 `@Autowired`, AOP 등을 처리할 특수 직원(`BeanPostProcessor`)을 미리 배치 |
| **5** | `finishBeanFactoryInitialization()` | **⭐ 실제 물건 생산 & 조립!** | 지연 로딩(`@Lazy`)이 아닌 모든 싱글톤 빈을 실제로 생성(`new`)하고 의존관계를 주입(`preInstantiateSingletons()`) |
| **6** | `finishRefresh()` | 🔔 **"오픈!" 방송하기** | "컨테이너 준비 완료!" 이벤트(`ContextRefreshedEvent`) 발행 |

> 💡 **핵심 3박자만 기억하세요!** (긴 메서드 이름을 외울 필요는 없습니다)
> **① 설계도(`BeanDefinition`) 먼저 쫙 읽고 → ② 특수 직원(`BeanPostProcessor`) 배치한 뒤 → ③ 실제 싱글톤 빈을 한꺼번에 만들어 조립한다!**

### 5-3. DI의 본질: "컴파일 타임 의존성과 런타임 의존성의 분리"
DIP와 DI를 결합하면 **🎮 게임기 본체와 게임 팩(카트리지)**처럼 부품을 자유롭게 갈아끼우는 **플러그인 아키텍처(Plugin Architecture)**를 만들 수 있습니다.

- **컴파일 타임 의존성 (코드를 작성·번역할 때)**:
  - 게임기 본체(핵심 비즈니스 모듈 `OrderServiceImpl`)는 **"카트리지 슬롯 규격(인터페이스: `MemberRepository`, `DiscountPolicy`)"**만 알고 컴파일됩니다. 특정 DB나 할인 구현체 이름이 코드에 전혀 없습니다.
- **런타임 의존성 (프로그램을 실제로 실행할 때)**:
  - 실행 환경에 따라 슬롯에 끼우는 **팩(구현체)**만 갈아끼웁니다!
  - 테스트 환경 → 가벼운 `MemoryMemberRepository` / 운영 환경 → 실제 DB `MySqlMemberRepository` / 이벤트(A/B 테스트) → `RateDiscountPolicy`
- **구성 영역(Configuration)과 사용 영역(Usage)의 완전한 분리**:
  - **사용 영역 (`OrderServiceImpl` 등)**: 본체 역할. 팩이 바뀌어도 코드 수정 0줄!
  - **구성 영역 (`AppConfig`)**: 상황에 맞는 팩을 골라 꽂아주는 역할. 변경이 생기면 여기만 수정!

---

## ✅ 6. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 구현 클래스가 다른 구현 클래스를 직접 `new` 하면 **DIP와 OCP를 위반**한다.
2. **관심사의 분리**: 객체 생성/조립 전담자(`AppConfig`)를 분리하고 **생성자 주입**을 통해 외부에서 의존관계를 넣어준다.
3. 제어 흐름을 외부가 관리하는 것을 **IoC**, 실행 시점에 구현 객체를 연결하는 것을 **DI**, 이를 수행하는 주체를 **DI 컨테이너**라고 한다.
4. `@Configuration`과 `@Bean`을 붙여 스프링 컨테이너(`ApplicationContext`)로 전환했다.

### 퀴즈
1. **Q1**: `AppConfig` 도입 후 `FixDiscountPolicy`에서 `RateDiscountPolicy`로 변경할 때 `OrderServiceImpl`의 코드는 몇 줄 수정해야 하는가?
2. **Q2**: 다음 중 "프레임워크"와 "라이브러리"를 구분하는 가장 핵심적인 기준은?
3. **Q3**: `@Bean`을 메서드에 붙였을 때, 별도 옵션을 주지 않으면 스프링 빈의 기본 이름은 무엇이 되는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **0줄**: 구성 영역(`AppConfig`)만 수정하면 되고, 사용 영역(`OrderServiceImpl`)은 전혀 건드리지 않습니다.
2. **제어권의 주체(IoC)**: 내가 작성한 코드를 대신 호출하고 전체 흐름을 제어하면 프레임워크, 내가 주도적으로 필요할 때 호출하면 라이브러리입니다.
3. **메서드 이름**: 예를 들어 `public OrderService orderService()`의 빈 이름은 `"orderService"`가 됩니다. (`@Bean(name="customName")`으로 직접 지정할 수도 있습니다.)

</details>

---
👉 다음 강의: [4강. 스프링 컨테이너와 스프링 빈](./04-spring-container-and-beans.md)
