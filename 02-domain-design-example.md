# 2강. 순수 Java로 예제 만들기 (카페 주문 & 할인 시스템)

> **한 줄 요약**: 스프링을 바로 쓰기 전에, **순수 Java 코드만으로** 객체 지향적인 도메인을 설계하고 만들어 봅니다. 이렇게 해봐야 다음 챕터에서 "어디서 문제가 터지는지" 몸소 느낄 수 있습니다!

---

## 1. 비즈니스 요구사항 정의: ☕ BeanCafe 시스템

우리가 만들 시스템은 동네 스마트 카페 **BeanCafe**의 주문 시스템입니다.

### 회원 요구사항
- 회원을 가입하고 조회할 수 있다.
- 회원 등급은 **일반(`BASIC`)**과 **단골(`VIP`)** 두 가지가 있다.
- 회원 데이터 저장소는 아직 확정되지 않았다. (지금은 메모리 DB를 쓰다가, 나중에 MySQL이나 외부 회원 시스템으로 바꿀 예정!)

### 주문과 할인 요구사항
- 회원은 커피를 주문할 수 있다.
- 회원 등급에 따라 할인 정책을 적용한다.
- **초기 정책**: VIP 회원은 주문 금액과 상관없이 **무조건 1,000원 정액 할인**을 해준다.
- **주의**: 할인 정책은 오픈 직전에 바뀔 가능성이 매우 높다! (예: 10% 정률 할인으로 변경될 수도 있음)

> 💡 **설계 포인트**: 저장소(DB)와 할인 정책이 **"바뀔 수 있는 부분"**입니다. 1강에서 배운 대로 **역할(인터페이스)**과 **구현(클래스)**을 분리해서 설계합시다!

---

## 2. 도메인 설계도

```mermaid
flowchart LR
    Client["클라이언트"] --> MS["MemberService (역할)"]
    MS -.-> MSI["MemberServiceImpl"]
    MSI --> MR["MemberRepository (역할)"]
    MR -.-> MMR["MemoryMemberRepository (메모리)"]
    MR -.-> DBMR["DbMemberRepository (추후 교체)"]

    Client --> OS["OrderService (역할)"]
    OS -.-> OSI["OrderServiceImpl"]
    OSI --> MR
    OSI --> DP["DiscountPolicy (역할)"]
    DP -.-> FDP["FixDiscountPolicy (1,000원 할인)"]
    DP -.-> RDP["RateDiscountPolicy (추후 10% 할인)"]
```

---

## 3. 회원 도메인 개발 (순수 Java)

### 3-1. 회원 등급 & 회원 엔티티
```java
public enum Grade {
    BASIC,
    VIP
}

public class Member {
    private Long id;
    private String name;
    private Grade grade;

    public Member(Long id, String name, Grade grade) {
        this.id = id;
        this.name = name;
        this.grade = grade;
    }

    public Long getId() { return id; }
    public String getName() { return name; }
    public Grade getGrade() { return grade; }
}
```

### 3-2. 회원 저장소 역할 & 메모리 구현체
```java
// 역할(인터페이스)
public interface MemberRepository {
    void save(Member member);
    Member findById(Long memberId);
}

// 구현(메모리 저장소 - 개발 초기용)
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class MemoryMemberRepository implements MemberRepository {
    // 실무에서는 동시성 이슈를 고려해 ConcurrentHashMap 사용!
    private static final Map<Long, Member> store = new ConcurrentHashMap<>();

    @Override
    public void save(Member member) {
        store.put(member.getId(), member);
    }

    @Override
    public Member findById(Long memberId) {
        return store.get(memberId);
    }
}
```

### 3-3. 회원 서비스 역할 & 구현체
```java
public interface MemberService {
    void join(Member member);
    Member findMember(Long memberId);
}

public class MemberServiceImpl implements MemberService {
    // ⚠️ 잘 기억해 두세요! 여기서 구현체를 직접 생성(new)하고 있습니다.
    private final MemberRepository memberRepository = new MemoryMemberRepository();

    @Override
    public void join(Member member) {
        memberRepository.save(member);
    }

    @Override
    public Member findMember(Long memberId) {
        return memberRepository.findById(memberId);
    }
}
```

---

## 4. 주문과 할인 도메인 개발 (순수 Java)

### 4-1. 할인 정책 역할 & 정액 할인 구현체
```java
// 역할(인터페이스): 할인 대상 금액을 반환
public interface DiscountPolicy {
    int discount(Member member, int price);
}

// 구현(정액 할인: VIP면 무조건 1,000원 할인)
public class FixDiscountPolicy implements DiscountPolicy {
    private static final int DISCOUNT_FIX_AMOUNT = 1000;

    @Override
    public int discount(Member member, int price) {
        if (member.getGrade() == Grade.VIP) {
            return DISCOUNT_FIX_AMOUNT;
        }
        return 0;
    }
}
```

### 4-2. 주문 엔티티
```java
public class Order {
    private Long memberId;
    private String menuName;
    private int menuPrice;
    private int discountPrice;

    public Order(Long memberId, String menuName, int menuPrice, int discountPrice) {
        this.memberId = memberId;
        this.menuName = menuName;
        this.menuPrice = menuPrice;
        this.discountPrice = discountPrice;
    }

    // 최종 결제 금액 계산
    public int calculatePrice() {
        return menuPrice - discountPrice;
    }

    public int getDiscountPrice() { return discountPrice; }
    public String getMenuName() { return menuName; }
}
```

### 4-3. 주문 서비스 역할 & 구현체
주문 서비스는 **(1) 회원을 조회**하고, **(2) 할인 정책에 할인을 위임**한 뒤, **(3) 주문을 생성해 반환**합니다.
여기서 주목할 점: 주문 서비스는 **"할인을 어떻게 계산하는지" 전혀 모릅니다.** 그냥 `discountPolicy.discount(...)`만 호출합니다! -> **단일 책임 원칙(SRP)을 잘 지킨 설계**입니다.

```java
public interface OrderService {
    Order createOrder(Long memberId, String menuName, int menuPrice);
}

public class OrderServiceImpl implements OrderService {
    // ⚠️ 여기도 구현체를 직접 new 하고 있습니다!
    private final MemberRepository memberRepository = new MemoryMemberRepository();
    private final DiscountPolicy discountPolicy = new FixDiscountPolicy();

    @Override
    public Order createOrder(Long memberId, String menuName, int menuPrice) {
        Member member = memberRepository.findById(memberId);
        int discountPrice = discountPolicy.discount(member, menuPrice);
        return new Order(memberId, menuName, menuPrice, discountPrice);
    }
}
```

---

## 5. `main` 메서드 대신 JUnit 5로 테스트하기

초보자는 보통 `System.out.println()`으로 눈으로 결과를 확인합니다. 하지만 기능이 100개가 넘어가면 눈으로 일일이 확인할 수 없습니다. **자동화된 단위 테스트(JUnit 5 + AssertJ)**를 작성하는 습관을 들이세요!

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.assertj.core.api.Assertions.assertThat;

class OrderServiceTest {

    MemberService memberService = new MemberServiceImpl();
    OrderService orderService = new OrderServiceImpl();

    @Test
    @DisplayName("VIP 회원은 아메리카노 주문 시 1,000원 정액 할인을 받는다")
    void createOrderForVip() {
        // given (준비)
        Long memberId = 1L;
        Member member = new Member(memberId, "김단골", Grade.VIP);
        memberService.join(member);

        // when (실행)
        Order order = orderService.createOrder(memberId, "아이스 아메리카노", 4500);

        // then (검증)
        assertThat(order.getDiscountPrice()).isEqualTo(1000);
        assertThat(order.calculatePrice()).isEqualTo(3500);
    }
}
```

---

## 🔥 6. 심화 (Deep Dive): 실무 도메인 설계와 테스트 전략

### 6-1. `HashMap` 대신 `ConcurrentHashMap`을 써야 하는 이유
웹 애플리케이션은 동시에 수십~수천 개의 스레드가 하나의 저장소에 접근합니다.
- `HashMap`은 스레드 안전(Thread-Safe)하지 않습니다. 동시 `put()` 발생 시 데이터가 유실되거나, 리해싱(Rehashing) 과정에서 내부 버킷 구조가 깨져 `NullPointerException`이나 무한 루프(Java 7 이하)가 발생할 수 있습니다.
- `ConcurrentHashMap`은 전체 락(`Hashtable`, `Collections.synchronizedMap`)을 걸지 않고, **버킷(노드) 단위의 세밀한 CAS + `synchronized` 락**을 사용하여 높은 동시성 처리량을 보장합니다.

### 6-2. 실무에서의 금액 계산: `int` vs `long` vs `BigDecimal`
예제에서는 간단히 `int`를 썼지만, 실무 결제/정산 도메인에서는 다음을 주의해야 합니다.
- **`double` / `float` 절대 금지**: IEEE 754 이진 부동소수점 오차(`0.1 + 0.2 == 0.30000000000000004`)로 1원 단위 오차가 발생합니다.
- **원화(KRW)**: 소수점이 없으므로 `long`(21억 초과 거래 대비) 또는 불변 값 객체(`Money` VO)로 감싸서 사용합니다.
- **달러(USD), 이자율, 세율 등 소수점 연산**: 반드시 `BigDecimal`을 사용하고, 문자열 생성자(`new BigDecimal("10.5")`)와 명확한 반올림 모드(`RoundingMode.HALF_UP` 등)를 지정해야 합니다.

### 6-3. 순수 POJO 도메인의 가치와 테스트 속도
지금 작성한 `OrderServiceTest`는 스프링을 띄우지 않고 순수 Java로만 실행되므로 **0.05초 이내**에 끝납니다.
- 도메인 코드가 특정 프레임워크(Spring, JPA 어노테이션 등)에 과도하게 오염되지 않을수록 **단위 테스트가 빠르고 쉬워집니다.**
- **테스트 더블(Test Double) 구분**:
  - **Fake**: `MemoryMemberRepository`처럼 실제 동작하지만 단순화된 가짜 구현체 (가장 추천되는 단위 테스트 방식 중 하나).
  - **Stub**: 호출 시 미리 정해진 값만 반환하도록 설정한 객체.
  - **Mock**: 특정 메서드가 몇 번, 어떤 인자로 호출되었는지 행위(Interaction)를 검증하는 객체(Mockito 등).

---

## ✅ 7. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 변할 가능성이 높은 부분(저장소, 할인 정책)을 **인터페이스**로 추상화했다.
2. `OrderServiceImpl`은 할인 계산 세부 로직을 몰라도 되도록 `DiscountPolicy`에 위임했다(**SRP 준수**).
3. 하지만 코드 어딘가에 `new MemoryMemberRepository()`, `new FixDiscountPolicy()`가 숨어 있다. (이게 다음 챕터의 시한폭탄!)

### 퀴즈
1. **Q1**: `OrderServiceImpl`에서 `discountPolicy.discount()`를 호출하여 할인 로직을 분리한 것은 SOLID 중 어떤 원칙을 잘 지킨 사례인가?
2. **Q2**: 위 예제 코드에서 `MemberServiceImpl`과 `OrderServiceImpl`이 각각 `new MemoryMemberRepository()`를 생성했는데, 왜 `OrderServiceTest`가 실패하지 않고 회원을 찾을 수 있었을까?

<details>
<summary>정답 및 해설 보기</summary>

1. **SRP(단일 책임 원칙)**: 할인 정책이 바뀌어도 주문 서비스는 할인 계산 로직을 건드릴 필요가 없도록 책임을 분리했습니다.
2. `MemoryMemberRepository`의 `store` 필드가 **`static`**으로 선언되어 있어서, 인스턴스는 2개지만 메모리 저장소 맵을 공유했기 때문입니다. (`static`이 아니었다면 서로 다른 저장소를 보게 되어 `member`가 `null`이 되었을 것입니다! 5강 싱글톤과도 연결되는 중요한 포인트입니다.)

</details>

---
👉 다음 강의: [3강. 객체 지향 원리 적용과 스프링 전환 (IoC / DI)](./03-oop-principles-and-di.md)
