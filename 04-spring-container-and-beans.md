# 4강. 스프링 컨테이너와 스프링 빈

> **한 줄 요약**: 스프링 컨테이너(`ApplicationContext`)는 **객체(스프링 빈)를 생성·보관·조립하는 대형 창고**이며, Java 코드든 XML이든 `BeanDefinition`이라는 공통 설계도 덕분에 유연하게 빈을 관리합니다.

---

## 1. 스프링 컨테이너 생성 과정 (한눈에 보기)

`ApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);`
이 한 줄을 실행하면 컨테이너 내부에서 정확히 3단계가 일어납니다.

```mermaid
flowchart TD
    S1["1단계: 스프링 컨테이너 생성<br/>(내부에 빈 이름 -> 빈 객체 저장소 생성)"]
    S2["2단계: 스프링 빈 등록<br/>(@Bean 메서드 호출 -> 반환 객체를 저장소에 등록)"]
    S3["3단계: 스프링 빈 의존관계 설정<br/>(객체들끼리 참조 연결 - DI 완료)"]
    S1 --> S2 --> S3
```

### 📦 일상 비유: 스마트 물류 창고
- **스프링 컨테이너**: 이름표(빈 이름)와 실제 물건(빈 객체)을 짝지어 보관하는 스마트 창고.
- **빈 이름**: 중복되면 안 됩니다! (기본값: 메서드 이름, 예: `"orderService"`)
- **빈 객체**: 실제 생성된 인스턴스 (예: `OrderServiceImpl@x01`)

> 💡 참고: 자바 코드로 `@Bean`을 등록하면 생성자를 호출하면서 **빈 등록과 의존관계 주입이 동시에** 처리됩니다. 개념적으로는 등록 → 의존관계 주입 2단계로 나누어 이해하는 것이 중요합니다.

---

## 2. 스프링 빈 조회 방법 (초보자 필수 테스트 패턴)

컨테이너에서 빈을 꺼낼 때 사용하는 핵심 메서드들입니다.

### 2-1. 기본 조회
```java
// 1. 빈 이름 + 타입으로 조회 (가장 명확)
MemberService memberService = ac.getBean("memberService", MemberService.class);

// 2. 타입만으로 조회 (같은 타입이 1개일 때 편리)
MemberService memberService = ac.getBean(MemberService.class);

// 3. 구체 타입으로도 조회 가능 (비권장: 역할이 아닌 구현에 의존하므로 유연성 저하!)
MemberServiceImpl memberService = ac.getBean("memberService", MemberServiceImpl.class);
```
- 조회 대상 빈이 없으면? → **`NoSuchBeanDefinitionException`** 예외 발생!

### 2-2. 동일한 타입이 둘 이상 있을 때
예를 들어 `MemberRepository` 타입의 빈이 `"memberRepository1"`, `"memberRepository2"` 두 개 등록되어 있다면?
- `ac.getBean(MemberRepository.class)` 호출 시 → **`NoUniqueBeanDefinitionException`** 예외 발생! ("어떤 걸 줄지 모르겠어!")
- **해결 1**: 빈 이름을 함께 지정한다 → `ac.getBean("memberRepository1", MemberRepository.class)`
- **해결 2**: 해당 타입의 모든 빈을 `Map`으로 한 번에 조회한다 → `ac.getBeansOfType(MemberRepository.class)`

### 2-3. 상속 관계 조회 (매우 중요! ⭐)
> **대원칙: 부모 타입으로 조회하면, 자식 타입도 모두 함께 딸려 나온다!**

```mermaid
flowchart TD
    OBJ["Object (모든 자바 객체의 부모)"] --> DP["DiscountPolicy (인터페이스)"]
    DP --> FDP["FixDiscountPolicy"]
    DP --> RDP["RateDiscountPolicy"]
```
- `ac.getBean(DiscountPolicy.class)`를 호출했는데 `FixDiscountPolicy`와 `RateDiscountPolicy` 둘 다 빈으로 등록되어 있다면? → **중복 오류(`NoUniqueBeanDefinitionException`) 발생!**
- `ac.getBeansOfType(Object.class)`를 호출하면? → 스프링 내부 빈까지 포함해 **모든 자바 객체 빈이 전부 조회**됩니다.
- 실무에서 `ac.getBean()`을 직접 호출할 일은 드물지만, **7강에서 배울 `@Autowired` 자동 주입도 정확히 이 타입 조회 규칙**을 따르기 때문에 반드시 이해해야 합니다!

---

## 3. `BeanFactory` vs `ApplicationContext`

둘 다 "스프링 컨테이너"라고 부르지만 계층과 기능에 차이가 있습니다.

```mermaid
flowchart TD
    BF["BeanFactory (최상위 인터페이스)<br/>- 빈 관리 및 조회(getBean)"]
    AC["ApplicationContext (BeanFactory 상속 + 부가기능)<br/>- 국제화(MessageSource)<br/>- 환경변수(EnvironmentCapable)<br/>- 이벤트(ApplicationEventPublisher)<br/>- 리소스 조회(ResourceLoader)"]
    IMPL["AnnotationConfigApplicationContext<br/>(구현 클래스)"]
    BF --> AC --> IMPL
```

- **`BeanFactory`**: 스프링 컨테이너의 최상위 인터페이스. `getBean()` 등 기본적인 빈 관리 기능만 제공.
- **`ApplicationContext`**: `BeanFactory`를 상속받고, 실무 애플리케이션 개발에 꼭 필요한 부가기능 4가지를 추가 제공!
  1. **메시지소스를 활용한 국제화**: 한국 접속자는 한국어, 미국 접속자는 영어로 메시지 자동 변환.
  2. **환경변수(`Environment`)**: 로컬(`local`), 개발(`dev`), 운영(`prod`) 환경별 설정 분리.
  3. **애플리케이션 이벤트**: 이벤트 발행/구독 모델 지원 (`ApplicationEventPublisher`).
  4. **편리한 리소스 조회**: 파일, 클래스패스, 외부 URL 등 리소스를 통일된 방식으로 읽기.

> 📌 결론: `BeanFactory`를 직접 쓸 일은 거의 없고, 실무에서는 항상 부가기능이 포함된 **`ApplicationContext`**를 사용합니다.

---

## 4. 다양한 설정 형식 지원과 `BeanDefinition` (빈 설정 메타 정보)

초기 스프링은 XML(`appConfig.xml`)로 빈을 등록했고, 요즘은 자바 코드(`@Configuration`)를 주로 쓰며, 심지어 Groovy나 Kotlin DSL로도 설정할 수 있습니다.
**어떻게 스프링 컨테이너는 설정 형식이 바뀌어도 똑같이 동작할까요?**

정답은 **역할과 구현의 분리**에 있습니다! 바로 **`BeanDefinition`**이라는 추상화 인터페이스 덕분입니다.

```mermaid
flowchart LR
    Java["AppConfig.java"] --> Reader1["AnnotatedBeanDefinitionReader"]
    Xml["appConfig.xml"] --> Reader2["XmlBeanDefinitionReader"]
    Reader1 --> BD["BeanDefinition<br/>(빈 설정 메타정보 - 공통 설계도)"]
    Reader2 --> BD
    BD --> Container["스프링 컨테이너<br/>(설계도만 보고 빈 생성!)"]
```

- 스프링 컨테이너는 설정이 Java 코드인지 XML인지 **전혀 몰라도 됩니다.**
- 오직 각 Reader가 만들어 준 **`BeanDefinition`(설계도)**만 보고 빈을 생성합니다!
- `BeanDefinition`에 들어있는 주요 정보:
  - `BeanClassName`: 생성할 빈의 클래스명
  - `factoryBeanName` / `factoryMethodName`: 팩토리 메서드 방식(`@Bean`) 사용 시 설정 클래스와 메서드명
  - `Scope`: 싱글톤(기본값), 프로토타입 등
  - `lazyInit`: 컨테이너 시작 시 바로 만들지, 실제 사용할 때까지 미룰지 여부
  - `InitMethodName` / `DestroyMethodName`: 초기화·종료 메서드명

---

## 🧪 직접 따라 치는 실습: 스프링 빈 조회 & `BeanDefinition` 확인

> 📁 파일 위치: `src/test/java/spring/beancafecore/beanfind/ApplicationContextFindTest.java`
> 아래 코드를 그대로 붙여넣고 **초록 재생 버튼(▶)**을 눌러 콘솔 출력을 직접 확인해 보세요!

```java
package spring.beancafecore.beanfind;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.NoSuchBeanDefinitionException;
import org.springframework.beans.factory.NoUniqueBeanDefinitionException;
import org.springframework.beans.factory.config.BeanDefinition;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import spring.beancafecore.AppConfig;
import spring.beancafecore.discount.DiscountPolicy;
import spring.beancafecore.discount.FixDiscountPolicy;
import spring.beancafecore.discount.RateDiscountPolicy;
import spring.beancafecore.member.MemberService;
import spring.beancafecore.member.MemberServiceImpl;

import java.util.Map;

import static org.assertj.core.api.Assertions.assertThat;
import static org.junit.jupiter.api.Assertions.assertThrows;

class ApplicationContextFindTest {

    AnnotationConfigApplicationContext ac = new AnnotationConfigApplicationContext(AppConfig.class);

    @Test
    @DisplayName("1. 내가 등록한 애플리케이션 빈과 설계도(BeanDefinition) 모두 출력하기")
    void findApplicationBeans() {
        String[] beanNames = ac.getBeanDefinitionNames();
        for (String name : beanNames) {
            BeanDefinition bd = ac.getBeanDefinition(name);
            // ROLE_APPLICATION: 스프링 내부 빈 빼고 내가 등록한 빈만 필터링!
            if (bd.getRole() == BeanDefinition.ROLE_APPLICATION) {
                Object bean = ac.getBean(name);
                System.out.println("빈 이름 = " + name + " | 객체 = " + bean);
                System.out.println("  └ 설계도(BeanDefinition) = " + bd);
            }
        }
    }

    @Test
    @DisplayName("2. 빈 이름으로 조회 & 없는 빈 조회 시 예외 확인")
    void findBeanByName() {
        MemberService memberService = ac.getBean("memberService", MemberService.class);
        assertThat(memberService).isInstanceOf(MemberServiceImpl.class);

        // 없는 이름을 찾으면 NoSuchBeanDefinitionException 발생!
        assertThrows(NoSuchBeanDefinitionException.class,
                () -> ac.getBean("없는빈이름", MemberService.class));
    }

    @Test
    @DisplayName("3. 같은 부모 타입(DiscountPolicy) 자식이 2개 이상이면 중복 오류 발생!")
    void findDuplicateParentType() {
        AnnotationConfigApplicationContext dupAc =
                new AnnotationConfigApplicationContext(DuplicatePolicyConfig.class);

        // 타입만으로 조회하면 2개가 겹쳐서 예외 발생!
        assertThrows(NoUniqueBeanDefinitionException.class,
                () -> dupAc.getBean(DiscountPolicy.class));

        // 해결 1: 빈 이름을 함께 지정
        DiscountPolicy ratePolicy = dupAc.getBean("rateDiscountPolicy", DiscountPolicy.class);
        assertThat(ratePolicy).isInstanceOf(RateDiscountPolicy.class);

        // 해결 2: 해당 부모 타입의 모든 자식 빈을 Map으로 한꺼번에 조회
        Map<String, DiscountPolicy> beansOfType = dupAc.getBeansOfType(DiscountPolicy.class);
        assertThat(beansOfType.size()).isEqualTo(2);
        beansOfType.forEach((key, value) -> System.out.println("key = " + key + ", value = " + value));
    }

    @Configuration
    static class DuplicatePolicyConfig {
        @Bean
        public DiscountPolicy fixDiscountPolicy() { return new FixDiscountPolicy(); }

        @Bean
        public DiscountPolicy rateDiscountPolicy() { return new RateDiscountPolicy(); }
    }
}
```

### 👀 예상 콘솔 출력
```text
빈 이름 = appConfig | 객체 = spring.beancafecore.AppConfig$$SpringCGLIB$$0@...
빈 이름 = memberService | 객체 = spring.beancafecore.member.MemberServiceImpl@...
빈 이름 = orderService | 객체 = spring.beancafecore.order.OrderServiceImpl@...
빈 이름 = memberRepository | 객체 = spring.beancafecore.member.MemoryMemberRepository@...
빈 이름 = discountPolicy | 객체 = spring.beancafecore.discount.RateDiscountPolicy@...
```

---

## 🔥 5. 심화 (Deep Dive): 스프링 컨테이너 내부 엔진 해부

### 5-1. 진짜 핵심 엔진: `DefaultListableBeanFactory`
`AnnotationConfigApplicationContext`는 사실 빈을 직접 보관하는 Map을 가지고 있지 않고, 내부에 **`DefaultListableBeanFactory`** 객체를 위임(Delegation)하여 모든 빈 작업을 처리합니다.
- `DefaultListableBeanFactory` 내부에는 두 개의 핵심 `ConcurrentHashMap`이 존재합니다:
  1. `beanDefinitionMap` (`Map<String, BeanDefinition>`): 빈의 설계도 저장소
  2. `singletonObjects` (`Map<String, Object>` — 상위 클래스 `DefaultSingletonBeanRegistry`에 위치): 실제 생성된 싱글톤 빈 인스턴스 캐시

### 5-2. `BeanFactory`의 Lazy Loading vs `ApplicationContext`의 Eager Loading
- 순수 `BeanFactory` 구현체는 `getBean()`이 처음 호출되는 시점에 빈을 생성(지연 로딩)합니다.
- 반면 `ApplicationContext`는 컨테이너 초기화(`refresh()`) 시점에 모든 비-지연(`!lazyInit`) 싱글톤 빈을 **미리 전부 생성(Pre-instantiation)**합니다.
- **왜 미리 생성할까?**: 서버가 켜질 때 설정 오류나 의존성 누락을 즉시 발견(Fail-Fast)하고, 첫 번째 사용자 요청이 들어왔을 때 빈 생성 지연 없이 즉각 응답하기 위함입니다.

### 5-3. 스프링의 두 가지 핵심 확장 포인트 (Extension Points)
스프링 부트의 자동 설정, AOP, `@Autowired`, `@Transactional` 등 거의 모든 마법은 아래 두 인터페이스에서 나옵니다.
1. **`BeanFactoryPostProcessor`**:
   - **시점**: `BeanDefinition`(설계도)이 모두 등록된 직후, **실제 빈 객체가 생성되기 전**.
   - **역할**: 빈의 설계도(`BeanDefinition`) 자체를 수정하거나 새 설계도를 추가합니다.
   - **대표 예시**: `ConfigurationClassPostProcessor`(`@Configuration`, `@ComponentScan`, `@Bean` 해석), `PropertySourcesPlaceholderConfigurer`(`${...}` 치환).
2. **`BeanPostProcessor` (빈 후처리기)**:
   - **시점**: 빈 객체가 **생성된 직후**, 초기화 전/후(`postProcessBeforeInitialization`, `postProcessAfterInitialization`).
   - **역할**: 생성된 빈 객체를 조작하거나, 아예 **프록시 객체로 바꿔치기**해서 컨테이너에 등록합니다!
   - **대표 예시**: `AutowiredAnnotationBeanPostProcessor`(`@Autowired` 처리), `AnnotationAwareAspectJAutoProxyCreator`(AOP·`@Transactional` 프록시 생성).

### 5-4. 애플리케이션 빈 vs 인프라 빈 (`BeanDefinition.ROLE_*`)
컨테이너 안에 등록된 빈을 출력해 보면 내가 등록하지 않은 스프링 내부 빈들이 많이 나옵니다. `BeanDefinition.getRole()`로 구분할 수 있습니다.
- `ROLE_APPLICATION`: 사용자가 직접 등록한 애플리케이션 빈
- `ROLE_INFRASTRUCTURE`: 스프링이 내부에서 사용하기 위해 등록한 인프라 빈

---

## ✅ 6. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. 스프링 컨테이너는 **생성 → 빈 등록 → 의존관계 설정** 흐름으로 초기화된다.
2. 빈 조회 시 **부모 타입으로 조회하면 모든 자식 타입 빈이 함께 조회**되며, 둘 이상이면 `NoUniqueBeanDefinitionException`이 발생한다.
3. `ApplicationContext`는 `BeanFactory`의 모든 기능 + 국제화, 환경변수, 이벤트, 리소스 조회 기능을 제공한다.
4. 스프링이 Java, XML 등 다양한 설정을 지원하는 비결은 **`BeanDefinition` 추상화**이다.

### 퀴즈
1. **Q1**: `DiscountPolicy` 구현체 2개가 빈으로 등록되어 있을 때 `ac.getBean(DiscountPolicy.class)`를 호출하면 어떤 예외가 발생하는가?
2. **Q2**: 빈을 조회할 때 구현 클래스(`MemberServiceImpl.class`)보다 인터페이스(`MemberService.class`)로 조회하는 것이 권장되는 이유는?
3. **Q3**: `BeanFactoryPostProcessor`와 `BeanPostProcessor`의 동작 시점 차이는 무엇인가?

<details>
<summary>정답 및 해설 보기</summary>

1. **`NoUniqueBeanDefinitionException`**: 조회하려는 타입에 해당하는 빈이 2개 이상이라 스프링이 하나를 특정할 수 없기 때문입니다.
2. 역할(추상화)에 의존해야 구현체가 바뀌더라도 호출 코드의 변경을 막을 수 있기 때문입니다(DIP).
3. `BeanFactoryPostProcessor`는 빈 인스턴스가 생성되기 **전**에 `BeanDefinition`(설계도)을 조작하고, `BeanPostProcessor`는 빈 인스턴스가 생성된 **후**에 실제 객체를 조작하거나 프록시로 교체합니다.

</details>

---
👉 다음 강의: [5강. 싱글톤 컨테이너와 `@Configuration` CGLIB](./05-singleton-container.md)
