# 7강. 의존관계 자동 주입 (Dependency Injection 마스터)

> **한 줄 요약**: 의존관계 주입에는 4가지 방법이 있지만 **항상 '생성자 주입'을 기본으로 선택**하세요! 여기에 Lombok, 다중 빈 해결(`@Primary`/`@Qualifier`), 전략 패턴(`Map`/`List`), 자동·수동 등록 기준까지 완벽히 정리합니다.

---

## 1. 다양한 의존관계 주입 방법 4가지

1. **생성자 주입 (Constructor Injection)** — 🌟 **최우선 권장!**
   ```java
   @Component
   public class OrderServiceImpl implements OrderService {
       private final MemberRepository memberRepository;
       private final DiscountPolicy discountPolicy;

       // ✅ 스프링 빈의 생성자가 딱 1개만 있으면 @Autowired를 생략해도 자동 주입!
       public OrderServiceImpl(MemberRepository memberRepository, DiscountPolicy discountPolicy) {
           this.memberRepository = memberRepository;
           this.discountPolicy = discountPolicy;
       }
   }
   ```
   - 특징: 생성자 호출 시점에 딱 1번만 호출 보장. **불변(`final`), 필수** 의존관계에 사용.

2. **수정자 주입 (Setter Injection)**
   ```java
   @Autowired
   public void setDiscountPolicy(DiscountPolicy discountPolicy) {
       this.discountPolicy = discountPolicy;
   }
   ```
   - 특징: **선택적(Optional)이거나 변경 가능성**이 있는 의존관계에 사용.

3. **필드 주입 (Field Injection)** — ❌ **실무 사용 금지! (테스트 코드 정도만 예외)**
   ```java
   @Autowired private MemberRepository memberRepository; // 외부에서 변경 불가!
   ```
   - 단점: 순수 자바 테스트 코드에서 가짜 객체(`MemoryMemberRepository`)를 넣어줄 방법이 없어 **스프링 컨테이너 없이는 테스트가 불가능**해집니다.

4. **일반 메서드 주입**: 아무 메서드에나 `@Autowired`를 붙이는 방식. 거의 사용하지 않습니다.

---

## 2. 왜 무조건 '생성자 주입'을 선택해야 할까? (4가지 결정적 이유)

1. **불변(Immutability)**
   - 대부분의 의존관계는 앱이 종료될 때까지 바뀔 일이 없습니다. 수정자(`setter`)를 열어두면 누군가 실수로 의존 객체를 바꿀 위험이 생깁니다.
2. **누락 방지 (컴파일 타임 에러!)**
   - 순수 자바 단위 테스트에서 `new OrderServiceImpl(...)`을 호출할 때, 필수 인자를 빼먹으면 **실행하기도 전에 컴파일 에러**로 즉시 알려줍니다. (수정자 주입은 실행 후 `NullPointerException`이 터져서야 발견!)
3. **`final` 키워드 사용 가능**
   - 필드에 `final`을 붙이면 생성자에서 실수로 대입 코드를 빠뜨려도 자바 컴파일러가 바로 잡아줍니다! *(세상에서 가장 좋은 에러 = 컴파일 에러!)*
4. **순환 참조(Circular Dependency) 조기 발견**
   - A가 B를 참조하고 B가 A를 참조할 때, 생성자 주입은 애플리케이션 **실행(부팅) 시점에 즉시 에러**를 내어 문제를 조기에 잡을 수 있습니다.

### ✨ 롬복(Lombok)과 최신 실무 트렌드
생성자 주입 코드가 길어지는 귀찮음을 **Lombok의 `@RequiredArgsConstructor`**가 완벽하게 해결해 줍니다!
```java
@Component
@RequiredArgsConstructor // final이 붙은 필드를 모아서 생성자를 컴파일 시점에 자동 생성!
public class OrderServiceImpl implements OrderService {
    private final MemberRepository memberRepository;
    private final DiscountPolicy discountPolicy;
    // 생성자 코드 0줄! @Autowired도 생략! 깔끔 그 자체!
}
```

---

## 3. 옵션 처리: 주입할 빈이 없어도 동작하게 하려면?

`@Autowired`는 기본적으로 `required = true`라서 대상 빈이 없으면 에러가 납니다. 빈이 선택적(없을 수도 있음)일 때는 3가지 방법을 씁니다.
1. `@Autowired(required = false)`: 대상 빈이 없으면 **메서드 자체가 호출되지 않음**.
2. `@Nullable`: 대상 빈이 없으면 **`null`**이 입력됨 (`public void setBean(@Nullable Member member)`).
3. `Optional<>`: 대상 빈이 없으면 **`Optional.empty`**가 입력됨 (`public void setBean(Optional<Member> member)`).

---

## 4. 조회 빈이 2개 이상일 때 해결법! (실무 필수 ⭐)

`@Autowired`는 **타입(Type)**으로 빈을 조회합니다.
만약 `FixDiscountPolicy`와 `RateDiscountPolicy` **둘 다 `@Component`로 등록**되어 있다면?
→ `NoUniqueBeanDefinitionException` 발생! 해결 방법 3가지를 알아봅시다.

### 방법 1: `@Autowired` 필드명 / 파라미터명 매칭
타입 매칭 결과가 2개 이상일 때, 스프링은 **필드 이름 또는 파라미터 이름과 같은 빈 이름**을 추가로 찾습니다.
```java
// DiscountPolicy 타입이 2개라도, 파라미터 이름이 'rateDiscountPolicy'이므로 자동 매칭!
public OrderServiceImpl(MemberRepository memberRepository, DiscountPolicy rateDiscountPolicy) { ... }
```

### 방법 2: `@Qualifier` (추가 구분자 이름표 붙이기)
```java
@Component
@Qualifier("mainDiscountPolicy")
public class RateDiscountPolicy implements DiscountPolicy { ... }

// 주입받는 곳
public OrderServiceImpl(MemberRepository memberRepository,
                        @Qualifier("mainDiscountPolicy") DiscountPolicy discountPolicy) { ... }
```
*(팁: `@Qualifier("mainDiscountPolicy")` 문자열은 오타가 나도 컴파일 에러가 안 나므로, 직접 커스텀 애노테이션 `@MainDiscountPolicy`를 만들어 쓰면 컴파일 타임 체크가 가능합니다!)*

```java
@Target({ElementType.FIELD, ElementType.METHOD, ElementType.PARAMETER, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier("mainDiscountPolicy")
public @interface MainDiscountPolicy {}
```

### 방법 3: `@Primary` (우선순위 지정 — 🌟 실무에서 가장 자주 사용!)
```java
@Component
@Primary // 여러 빈이 매칭되면 무조건 나를 1순위로 선택해!
public class RateDiscountPolicy implements DiscountPolicy { ... }
```

### 💡 실무 활용 공식: `@Primary` + `@Qualifier` 조합
- 메인 DB 커넥션(`Primary DB`): **`@Primary`**를 붙여서 평소에 아무 애노테이션 없이 편하게 주입.
- 서브 DB 커넥션(`Sub DB`): 특수하게 필요할 때만 **`@Qualifier("subDataSource")`**를 명시.
- **우선순위**: `@Primary`는 기본값처럼 동작하고, `@Qualifier`는 매우 상세하게 지정하는 것이므로 **`@Qualifier`가 `@Primary`보다 우선권이 높습니다!**

---

## 5. 조회한 빈이 '모두' 필요할 때: `Map` & `List` (전략 패턴의 극치!)

만약 **고객이 결제 화면에서 "정액 할인"과 "정률 할인" 중 직접 고르게** 하고 싶다면 어떨까요?
스프링은 해당 타입의 모든 빈을 **`Map<String, DiscountPolicy>` 또는 `List<DiscountPolicy>`로 한꺼번에 주입**해 줍니다!

```java
@Service
@RequiredArgsConstructor
public class DiscountRouterService {
    // key: 빈 이름("fixDiscountPolicy", "rateDiscountPolicy"), value: 실제 빈 객체
    private final Map<String, DiscountPolicy> policyMap;
    private final List<DiscountPolicy> policies;

    public int discount(Member member, int price, String discountCode) {
        DiscountPolicy discountPolicy = policyMap.get(discountCode);
        if (discountPolicy == null) {
            throw new IllegalArgumentException("지원하지 않는 할인 코드입니다: " + discountCode);
        }
        return discountPolicy.discount(member, price);
    }
}
```
> 🤯 **놀라운 점**: `if / else if` 문이 하나도 없습니다! 나중에 `VipSpecialDiscountPolicy`를 추가해도 `@Component`만 붙이면 `policyMap`에 자동으로 들어옵니다(**완벽한 OCP!**).

---

## 6. 실무 운영 기준: 자동 빈 등록 vs 수동 빈 등록

- **기본은 자동(`@Component`, `@Service`, `@Repository`, `@Controller`)**을 사용하세요! 업무 로직 빈은 수가 매우 많고 패턴이 유사해 자동화가 압도적으로 유리합니다.
- **수동(`@Configuration` + `@Bean`)을 적극 고려해야 할 2가지 경우**:
  1. **기술 지원 빈**: DB 연결 설정, 공통 로그/보안 필터, 외부 라이브러리 객체(`ObjectMapper`, `RestClient` 등)처럼 애플리케이션 전반에 걸쳐 영향을 미치는 소수의 광범위한 기술 객체. 설정 파일에 명확히 드러내는 것이 유지보수에 좋습니다.
  2. **다형성을 적극 활용하는 비즈니스 로직**: 위 5절의 `Map<String, DiscountPolicy>`처럼 어떤 구현체들이 묶여서 동작하는지 한눈에 파악해야 할 때, 별도 설정 클래스에 `@Bean`으로 모아두거나 최소한 **특정 패키지에 깔끔하게 모아두는 것**이 좋습니다.

---

## 🧪 직접 따라 치는 실습: `@Primary` & 멀티 빈 전략 패턴 (`Map` / `List`)

> 💡 **사전 준비**
> 1. `RateDiscountPolicy` 클래스 위에 **`@Primary`**를 추가해 둡니다. *(멀티 빈이 동시에 등록될 때 `OrderServiceImpl`이 1순위로 선택하도록!)*
> 2. 파일 위치: `src/test/java/spring/beancafecore/autowired/AllBeanTest.java`

```java
package spring.beancafecore.autowired;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import spring.beancafecore.AutoAppConfig;
import spring.beancafecore.discount.DiscountPolicy;
import spring.beancafecore.discount.FixDiscountPolicy;
import spring.beancafecore.member.Grade;
import spring.beancafecore.member.Member;

import java.util.List;
import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;

class AllBeanTest {

    @Test
    @DisplayName("고객이 선택한 할인 코드에 따라 Map에서 동적으로 할인 정책 선택 (if/else 제로!)")
    void findAllBean() {
        // AutoAppConfig(RateDiscountPolicy) + FixDiscountPolicy + 테스트용 서비스 함께 등록
        ApplicationContext ac = new AnnotationConfigApplicationContext(
                AutoAppConfig.class, FixDiscountPolicy.class, DiscountRouterService.class
        );

        DiscountRouterService router = ac.getBean(DiscountRouterService.class);
        Member vip = new Member(1L, "김단골", Grade.VIP);

        // 1) 정액 할인 선택 -> 1,000원
        int fixDiscount = router.discount(vip, 20000, "fixDiscountPolicy");
        assertThat(fixDiscount).isEqualTo(1000);

        // 2) 정률 할인 선택 -> 2,000원 (10%)
        int rateDiscount = router.discount(vip, 20000, "rateDiscountPolicy");
        assertThat(rateDiscount).isEqualTo(2000);
    }

    static class DiscountRouterService {
        private final Map<String, DiscountPolicy> policyMap;
        private final List<DiscountPolicy> policies;

        public DiscountRouterService(Map<String, DiscountPolicy> policyMap, List<DiscountPolicy> policies) {
            this.policyMap = policyMap;
            this.policies = policies;
            System.out.println("policyMap = " + policyMap);
            System.out.println("policies = " + policies);
        }

        public int discount(Member member, int price, String discountCode) {
            DiscountPolicy discountPolicy = policyMap.get(discountCode);
            if (discountPolicy == null) {
                throw new IllegalArgumentException("지원하지 않는 할인 코드: " + discountCode);
            }
            return discountPolicy.discount(member, price);
        }
    }
}
```

### 👀 예상 콘솔 출력
```text
policyMap = {fixDiscountPolicy=spring.beancafecore.discount.FixDiscountPolicy@..., rateDiscountPolicy=spring.beancafecore.discount.RateDiscountPolicy@...}
policies = [spring.beancafecore.discount.FixDiscountPolicy@..., spring.beancafecore.discount.RateDiscountPolicy@...]
```

---

## 🔥 7. 심화 (Deep Dive): `@Autowired` 내부 알고리즘과 3단계 순환 참조 캐시

### 7-1. `AutowiredAnnotationBeanPostProcessor`의 빈 매칭 순서
`DefaultListableBeanFactory.doResolveDependency()` 내부에서 스프링이 의존 대상을 찾는 정확한 우선순위는 다음과 같습니다.
1. **타입 매칭**: `BeanFactory`에서 요청 타입(및 하위 타입)과 일치하는 모든 후보 빈 조회.
2. **후보 필터링**: `@Qualifier`가 지정되어 있으면 일치하는 빈만 필터링.
3. **단일 후보 결정 (후보가 2개 이상일 때)**:
   - `@Primary`가 붙은 빈이 유일하면 선택.
   - `@Priority` 애노테이션(JSR-250)의 숫자가 가장 낮은 빈 선택.
   - 파라미터명 / 필드명과 일치하는 빈 이름 선택.
   - 그래도 못 정하면 → `NoUniqueBeanDefinitionException` 발생!

### 7-2. 스프링의 3단계 싱글톤 캐시와 순환 참조(Circular Dependency)의 비밀
"왜 필드/수정자 주입은 과거에 순환 참조가 돌아갔는데, 생성자 주입은 무조건 실패할까?"

스프링(`DefaultSingletonBeanRegistry`)은 싱글톤 빈 생성 시 **3단계 캐시(3-Level Cache)**를 사용합니다:
1. `singletonObjects` (1차 캐시): 초기화까지 완전히 끝난 완성품 싱글톤 빈 저장소.
2. `earlySingletonObjects` (2차 캐시): 인스턴스화(`new`)는 되었으나 의존성 주입·초기화가 끝나지 않은 **미완성(조기 노출) 빈** 저장소.
3. `singletonFactories` (3차 캐시): AOP 프록시가 필요할 경우 조기 프록시를 생성해 주는 `ObjectFactory` 저장소.

- **수정자/필드 주입 순환 참조(`A ↔ B`)**:
  - `A`를 기본 생성자로 먼저 `new` → 3차 캐시에 미완성 `A` 등록 → `A`의 필드 `B` 주입 시도 → `B` 생성 → `B`가 `A`를 찾을 때 3차 캐시에서 미완성 `A`를 꺼내 2차 캐시로 옮기고 `B`에 주입! (어찌어찌 돌아감)
- **생성자 주입 순환 참조(`A ↔ B`)**:
  - `A`를 `new A(b)`로 만들려면 **인스턴스화 자체를 하기 전에 `B`가 먼저 필요** → 3차 캐시에 `A`를 올릴 수조차 없음 → `BeanCurrentlyInCreationException` 즉시 발생!
- **Spring Boot 2.6+ 정책 변경**: 수정자/필드 주입의 순환 참조도 설계 결함(스파게티 의존성)이므로, **Spring Boot 2.6부터는 순환 참조를 전면 기본 금지(`spring.main.allow-circular-references=false`)**했습니다.
- **순환 참조 해결법**: (최선) 공통 로직을 제3의 서비스 `C`로 분리해 단방향 의존성으로 리팩토링 / (이벤트 기반) `ApplicationEventPublisher`로 결합 끊기 / (최후의 수단) `@Lazy`로 프록시 지연 주입.

---

## ✅ 8. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. **생성자 주입 + `final` + Lombok `@RequiredArgsConstructor`**가 현대 스프링 개발의 표준이다.
2. 동일 타입 빈이 2개 이상이면 **`@Primary`**(기본값)와 **`@Qualifier`**(상세 지정, 우선순위 높음)로 해결한다.
3. 모든 구현 빈이 필요할 때는 **`Map<String, Interface>` / `List<Interface>`**로 주입받아 깔끔한 전략 패턴을 구현한다.

### 퀴즈
1. **Q1**: `@Primary`가 붙은 빈 A와 `@Qualifier("special")`이 붙은 빈 B가 동시에 존재할 때, 파라미터에 `@Qualifier("special")`을 명시하면 어떤 빈이 주입되는가?
2. **Q2**: 필드 주입(`@Autowired private ...`)을 실무에서 지양해야 하는 가장 큰 이유는?
3. **Q3**: `Map<String, DiscountPolicy>`로 주입받았을 때 `Map`의 `Key`와 `Value`에는 각각 무엇이 들어가는가?

<details>
<summary>정답 및 해설 보기</summary>

1. **빈 B**: 스프링은 자동/기본 설정(`@Primary`)보다 개발자가 명시적이고 상세하게 지정한 설정(`@Qualifier`)에 더 높은 우선순위를 부여합니다.
2. 외부에서 의존 객체를 교체하거나 주입할 수 없어 **스프링 컨테이너 없는 순수 자바 단위 테스트 작성이 어렵고**, `final` 키워드를 사용할 수 없으며 순환 참조 감지에도 불리하기 때문입니다.
3. **`Key`는 스프링 빈의 이름(`String`)**, **`Value`는 해당 타입의 실제 스프링 빈 인스턴스**가 들어갑니다.

</details>

---
👉 다음 강의: [8강. 빈 생명주기 콜백](./08-bean-lifecycle-callback.md)
