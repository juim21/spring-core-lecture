# 6강. 컴포넌트 스캔

> **한 줄 요약**: 스프링 빈이 수백 개가 되면 `AppConfig`에 `@Bean`을 일일이 적는 건 고역입니다. **`@ComponentScan`과 `@Component`를 사용하면 스프링이 자동으로 클래스를 찾아 빈으로 등록**해 줍니다!

---

## 1. 컴포넌트 스캔과 의존관계 자동 주입 시작하기

지금까지는 `AppConfig`에 `@Bean`을 하나씩 수동으로 적었습니다. 실무 프로젝트에 클래스가 500개라면 어떨까요? 누락도 생기고 설정 파일이 끝없이 길어집니다.

그래서 스프링은 **자동 스캔 기능**을 제공합니다!

### 📡 일상 비유: 도서관 바코드 자동 스캐너
- **`@Component` 스티커**: "나를 스프링 빈으로 등록해 줘!"라고 클래스에 붙여두는 바코드 스티커.
- **`@ComponentScan` 스캐너**: 지정된 패키지 아래를 쭉 훑으면서 `@Component` 스티커가 붙은 클래스를 자동으로 컨테이너에 등록.
- **`@Autowired` 자동 조립**: 빈을 생성할 때 생성자 파라미터에 필요한 다른 빈을 컨테이너가 자동으로 찾아서 꽂아줌!

### 코드로 보기
```java
// 1. 설정 클래스는 단 3줄이면 끝!
@Configuration
@ComponentScan
public class AutoAppConfig {
    // 비어 있음!
}
```

```java
// 2. 빈으로 등록할 각 구현 클래스에 @Component 붙이기
@Component
public class MemoryMemberRepository implements MemberRepository { ... }

@Component
public class RateDiscountPolicy implements DiscountPolicy { ... }

@Component
public class OrderServiceImpl implements OrderService {
    private final MemberRepository memberRepository;
    private final DiscountPolicy discountPolicy;

    @Autowired // "스프링 컨테이너야, 이 타입에 맞는 빈을 자동으로 찾아서 넣어줘!"
    public OrderServiceImpl(MemberRepository memberRepository, DiscountPolicy discountPolicy) {
        this.memberRepository = memberRepository;
        this.discountPolicy = discountPolicy;
    }
}
```

### 빈 이름은 어떻게 정해질까?
- **기본 전략**: 클래스명에서 **맨 앞 글자만 소문자**로 바꾼 이름!
  - `OrderServiceImpl` → `"orderServiceImpl"`
  - `RateDiscountPolicy` → `"rateDiscountPolicy"`
- **직접 지정**: `@Component("myCustomOrderService")`처럼 이름을 지정할 수도 있습니다.

---

## 2. 탐색 위치와 기본 스캔 대상

### 어디서부터 어디까지 스캔할까?
모든 자바 클래스와 라이브러리까지 전부 뒤지면 서버 켜지는 데 한 세월 걸립니다. 그래서 탐색 시작 위치를 지정할 수 있습니다.
```java
@ComponentScan(
    basePackages = "com.beancafe.member",          // 문자열로 패키지 지정
    basePackageClasses = AutoAppConfig.class       // 지정 클래스의 패키지를 시작 위치로
)
```
- **지정하지 않으면?(기본값)**: `@ComponentScan`이 붙은 **설정 정보 클래스의 패키지가 시작 위치**가 됩니다!
- **🌟 실무 권장 패턴**: 프로젝트 최상단 루트 패키지(예: `com.beancafe`)에 메인 설정 클래스를 두고 `basePackages`는 생략합니다.
  - 실제로 **스프링 부트의 `@SpringBootApplication`**을 열어보면 안에 `@ComponentScan`이 들어있고, 이 메인 클래스를 프로젝트 루트에 두는 것이 관례입니다!

### 컴포넌트 스캔 기본 대상 (스테레오타입 애노테이션)
`@Component`뿐만 아니라, 내부에 `@Component`를 품고 있는 아래 애노테이션들도 모두 자동 스캔 대상입니다!

| 애노테이션 | 사용 계층 | 단순 빈 등록 외에 스프링이 해주는 부가 기능 |
| :--- | :--- | :--- |
| **`@Component`** | 일반 컴포넌트 | 컴포넌트 스캔 대상 지정 |
| **`@Controller`** | 스프링 MVC 컨트롤러 | 스프링 MVC 컨트롤러로 인식(웹 요청 매핑) |
| **`@Service`** | 비즈니스 로직 계층 | 특별한 기술적 처리는 없으나, 핵심 비즈니스 계층임을 개발자들에게 명시 |
| **`@Repository`** | 데이터 접근 계층 (DB) | 데이터 접근 계층으로 인식 + **DB 벤더별 예외를 스프링의 추상화된 예외(`DataAccessException`)로 자동 변환!** |
| **`@Configuration`** | 스프링 설정 정보 | 설정 정보로 인식 + **CGLIB 프록시로 싱글톤 보장** |

> 💡 참고: 자바 언어에는 "애노테이션 상속"이라는 문법이 없습니다. `@Service` 안에 `@Component`가 붙어 있는 것을 인식하는 기능은 자바가 아니라 **스프링이 지원하는 기능**입니다.

---

## 3. 필터 (`includeFilters` / `excludeFilters`)

스캔할 때 특정 클래스를 강제로 포함하거나 제외하고 싶을 때 필터를 사용합니다.
```java
@Configuration
@ComponentScan(
    includeFilters = @Filter(type = FilterType.ANNOTATION, classes = MyIncludeComponent.class),
    excludeFilters = @Filter(type = FilterType.ANNOTATION, classes = MyExcludeComponent.class)
)
public class FilterConfig {}
```
- **`FilterType` 5가지 옵션**:
  1. `ANNOTATION` (기본값): 애노테이션으로 인식
  2. `ASSIGNABLE_TYPE`: 지정한 타입과 자식 타입으로 인식
  3. `ASPECTJ`: AspectJ 패턴 사용
  4. `REGEX`: 정규표현식
  5. `CUSTOM`: `TypeFilter` 인터페이스를 직접 구현

> 📌 **실무 팁**: `@Component`만으로 충분하기 때문에 `includeFilters`를 쓸 일은 거의 없습니다. 간혹 테스트나 기존 예제 설정 클래스를 제외할 때 `excludeFilters`를 가끔 사용합니다.

---

## 4. 중복 등록과 충돌

만약 서로 다른 클래스가 똑같은 빈 이름을 가지게 되면 어떻게 될까요? 두 가지 경우가 있습니다.

### 경우 1: 자동 빈 등록 vs 자동 빈 등록
- 두 개의 `@Component` 클래스가 같은 빈 이름을 가짐 (예: `@Component("service")`가 2개).
- **결과**: 예외 발생! → **`ConflictingBeanDefinitionException`**

### 경우 2: 수동 빈 등록(`@Bean`) vs 자동 빈 등록(`@Component`)
- **순수 스프링 프레임워크**: 수동 빈이 자동 빈을 **오버라이딩(덮어쓰기)** 합니다.
  - 로그 출력: `Overriding bean definition for bean 'memoryMemberRepository' with a different definition...`
- **🚨 실무의 비극**: 개발자가 의도해서 덮어쓴 게 아니라, 여러 설정이 꼬여서 우연히 이름이 겹치면 **잡기 극도로 어려운 버그**가 됩니다!
- **스프링 부트(Spring Boot 2.1+)의 결단**: 최근 스프링 부트는 기본값을 **충돌 시 에러 발생**으로 바꿨습니다!
  ```text
  Consider renaming one of the beans or enabling overriding by setting
  spring.main.allow-bean-definition-overriding=true
  ```
  *(어설픈 자동 덮어쓰기보다, 명확하게 에러를 내서 고치게 만드는 것이 좋은 설계입니다!)*

---

## 🧪 직접 따라 치는 실습: `AutoAppConfig` 컴포넌트 스캔 테스트

> 💡 **사전 준비 (기존 3~5강 `AppConfig`를 살리면서 진행!)**
> 1. `src/main/java/spring/beancafecore/AutoAppConfig.java`에 `excludeFilters`로 기존 `@Configuration`(`AppConfig`)을 제외합니다.
> 2. `MemoryMemberRepository`, `RateDiscountPolicy`, `MemberServiceImpl`, `OrderServiceImpl`에 `@Component`를 붙이고, 두 서비스의 생성자에 `@Autowired`를 붙입니다.

### 1) `src/main/java/spring/beancafecore/AutoAppConfig.java`
```java
package spring.beancafecore;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.FilterType;

@Configuration
@ComponentScan(
        // ✅ 기존 3~5강 AppConfig(@Configuration)와 충돌하지 않도록 스캔에서 제외!
        excludeFilters = @ComponentScan.Filter(type = FilterType.ANNOTATION, classes = Configuration.class)
)
public class AutoAppConfig {
}
```

### 2) `src/test/java/spring/beancafecore/scan/AutoAppConfigTest.java`
```java
package spring.beancafecore.scan;

import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import spring.beancafecore.AutoAppConfig;
import spring.beancafecore.member.Grade;
import spring.beancafecore.member.Member;
import spring.beancafecore.member.MemberService;
import spring.beancafecore.order.Order;
import spring.beancafecore.order.OrderService;

import static org.assertj.core.api.Assertions.assertThat;

class AutoAppConfigTest {

    @Test
    @DisplayName("@Bean 하나도 안 적었는데 @ComponentScan + @Autowired로 자동 조립 성공!")
    void basicScan() {
        AnnotationConfigApplicationContext ac =
                new AnnotationConfigApplicationContext(AutoAppConfig.class);

        MemberService memberService = ac.getBean(MemberService.class);
        OrderService orderService = ac.getBean(OrderService.class);

        memberService.join(new Member(1L, "김자동", Grade.VIP));
        Order order = orderService.createOrder(1L, "바닐라라떼", 5000);

        System.out.println("할인 금액 = " + order.getDiscountPrice() + "원");
        assertThat(order.getDiscountPrice()).isEqualTo(500);
    }
}
```

---

## 🔥 5. 심화 (Deep Dive): ASM 바이트코드 스캔 원리와 부가 기능 내부 동작

### 5-1. 스프링은 클래스를 JVM에 로딩하지 않고도 어떻게 `@Component`를 찾을까? (ASM)
만약 컴포넌트 스캔이 `Class.forName()` 리플렉션으로 패키지 아래 모든 `.class` 파일을 JVM에 로딩한다면, 사용하지 않는 수천 개 클래스까지 모두 메모리에 올라가고 `static` 초기화 블록이 실행되는 재앙이 발생합니다.

스프링의 `ClassPathBeanDefinitionScanner`는 **ASM(바이트코드 분석 라이브러리)**을 사용합니다:
1. 클래스패스에서 `.class` 파일들을 리소스로 탐색 (`PathMatchingResourcePatternResolver`).
2. 각 `.class` 파일의 바이트코드를 스트림으로 읽어 **`SimpleMetadataReader`**가 애노테이션 메타데이터만 추출 (클래스 로딩 X!).
3. `@Component`(또는 메타 애노테이션으로 `@Component`를 가진 애노테이션)가 매칭되면 그때 **`ScannedGenericBeanDefinition`**을 생성해 컨테이너에 등록합니다.
4. 심지어 대규모 프로젝트의 부팅 속도를 더 높이기 위해, 컴파일 타임에 컴포넌트 목록을 미리 인덱싱하는 **`spring-context-indexer`**(`META-INF/spring.components`)도 지원합니다!

### 5-2. `@Repository`의 예외 변환은 어떻게 동작할까?
- MySQL JDBC, JPA(Hibernate), MyBatis는 DB 장애 시 각자 다른 예외(`SQLException`, `PersistenceException` 등)를 던집니다.
- 스프링은 `@Repository`가 붙은 빈에 대해 **`PersistenceExceptionTranslationPostProcessor`**(BeanPostProcessor)를 적용하여 프록시를 감싸고, 벤더별 예외를 스프링의 공통 `DataAccessException`(Unchecked 예외) 계층으로 자동 변환해 줍니다.
- 덕분에 서비스 계층 코드가 특정 DB 기술에 종속되지 않습니다(DIP 유지!).

### 5-3. 주의: 클래스명 앞 두 글자가 모두 대문자일 때의 빈 이름 규칙!
JavaBeans `Introspector.decapitalize()` 규칙을 따르기 때문에 재밌는 예외 규칙이 있습니다:
- `OrderService` → `"orderService"` (첫 글자만 대문자 → 소문자 변환)
- `URLService` → **`"URLService"`** (앞 두 글자가 모두 대문자 → 그대로 유지!)
빈 이름으로 직접 조회하거나 `@Qualifier` 매칭 시 종종 실수하는 포인트입니다.

---

## ✅ 6. 핵심 요약 & 자가 점검 퀴즈

### 핵심 요약
1. `@ComponentScan`은 `@Component`가 붙은 클래스를 자동으로 찾아 스프링 빈으로 등록한다.
2. `@Controller`, `@Service`, `@Repository`, `@Configuration` 모두 `@Component`를 포함하므로 스캔 대상이며, 각 계층에 맞는 스프링 부가 기능을 제공한다.
3. 설정 클래스는 프로젝트 **최상단 루트 패키지**에 두어 `basePackages` 지정을 생략하는 것이 관례다.
4. 빈 이름 충돌 시 스프링 부트는 기본적으로 **에러를 발생시켜** 모호한 버그를 원천 차단한다.

### 퀴즈
1. **Q1**: `@ComponentScan`에 `basePackages`를 명시하지 않으면 어디를 기준으로 하위 패키지를 스캔하는가?
2. **Q2**: `@Repository` 애노테이션이 단순 빈 등록 외에 추가로 제공하는 핵심 기능은?
3. **Q3**: 자동 빈과 수동 빈의 이름이 충돌할 때, 순수 스프링과 스프링 부트의 기본 동작 차이는?

<details>
<summary>정답 및 해설 보기</summary>

1. `@ComponentScan`이 붙은 **설정 정보 클래스가 속한 패키지**부터 그 하위 패키지를 모두 탐색합니다.
2. DB 기술(JDBC, JPA 등)에 따라 다르게 발생하는 예외를 스프링의 일관된 추상화 예외(**`DataAccessException`**)로 자동 변환해 줍니다.
3. 순수 스프링은 수동 빈이 자동 빈을 **오버라이딩**하지만, 스프링 부트는 모호한 버그를 막기 위해 기본적으로 **예외를 발생시키고 기동을 중단**합니다(`allow-bean-definition-overriding=false`).

</details>

---
👉 다음 강의: [7강. 의존관계 자동 주입](./07-dependency-injection.md)
