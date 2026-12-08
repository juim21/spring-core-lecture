# 부록. 실무 아키텍처 총정리, 트러블슈팅 & 면접 핵심 Q&A

> **이 문서의 목적**: 1강~9강에서 배운 개념들이 **실제 Spring Boot 실무 프로젝트에서 어떻게 하나로 합쳐지는지** 한눈에 연결하고, 실무에서 가장 자주 터지는 장애 7선과 백엔드 기술 면접 단골 질문 15선을 정리합니다.

---

## 1. 1~9장 개념이 실무 Spring Boot 프로젝트에 녹아든 전체 지도

```mermaid
flowchart TB
    Boot["@SpringBootApplication (6강: @ComponentScan + @Configuration)"]
    Boot --> Web["@RestController OrderController<br/>(5강: 싱글톤 무상태 / 7강: 생성자 주입)"]
    Web --> Logger["RequestLogger<br/>(9강: @Scope('request', TARGET_CLASS) 프록시)"]
    Web --> Svc["@Service OrderServiceImpl<br/>(1~3강: DIP/OCP / 7강: @RequiredArgsConstructor)"]
    Svc --> Policy["Map<String, DiscountPolicy><br/>(7강: 전략 패턴 자동 주입)"]
    Svc --> Repo["@Repository MemberRepository<br/>(6강: DataAccessException 자동 변환)"]
    Boot --> Config["@Configuration InfraConfig<br/>(5강: CGLIB 싱글톤 / 8강: 외부 라이브러리 @Bean init/destroy)"]
    Boot --> Ready["@EventListener(ApplicationReadyEvent)<br/>(8강: AOP 프록시 완료 후 안전 초기화)"]
```

---

## 2. 실무에서 가장 자주 터지는 스프링 핵심 원리 장애 TOP 7

| # | 증상 / 에러 메시지 | 근본 원인 (해당 챕터) | 해결 방법 |
| :---: | :--- | :--- | :--- |
| **1** | A 사용자가 B 사용자의 결제 금액/개인정보를 봄 | 싱글톤 빈에 가변 인스턴스 필드 선언 (**5강 Stateful 장애**) | 공유 필드 제거, 파라미터·지역변수 사용 (`ThreadLocal` 사용 시 `finally`에서 `remove()`) |
| **2** | `NoUniqueBeanDefinitionException` | 같은 인터페이스의 구현 빈이 2개 이상 등록됨 (**4강, 7강**) | 기본 빈에 `@Primary`, 특수 빈에 `@Qualifier` 부여 또는 `Map`/`List`로 주입 |
| **3** | `BeanCurrentlyInCreationException` | A ↔ B 순환 참조 발생 (**7강**) | 공통 로직을 제3의 서비스 C로 분리하거나 이벤트(`ApplicationEventPublisher`)로 결합 해소 |
| **4** | `@PostConstruct` 안에서 `@Transactional`이 동작 안 함 | `@PostConstruct`는 AOP 프록시 생성 이전에 실행됨 (**8강**) | `@EventListener(ApplicationReadyEvent.class)`로 시점 이동 |
| **5** | `ScopeNotActiveException: No thread-bound request found` | `request` 스코프 빈에 `@Async` 비동기 스레드나 서버 기동 시점에 접근 (**9강**) | 기동 시점 문제는 `ScopedProxyMode.TARGET_CLASS`, 비동기 문제는 호출 전 값 추출 후 DTO로 전달 |
| **6** | `BeanDefinitionOverrideException` | 서로 다른 설정에서 동일한 이름의 빈 등록 (**6강**) | 빈 이름 변경 또는 불필요한 중복 설정 제거 (`allow-bean-definition-overriding=true`는 최후의 수단) |
| **7** | `@Configuration` 없는 `@Bean` 메서드 간 호출에서 객체가 2개 생성됨 | CGLIB 프록시 미적용 (**5강 Lite Mode**) | `@Configuration` 추가하거나, 메서드 직접 호출 대신 파라미터 주입 사용 |

---

## 3. 주니어~미들 백엔드 기술 면접 핵심 Q&A 15선

### Q1. 스프링의 핵심 가치인 IoC와 DI를 초보자도 이해할 수 있게 설명해 주세요.
> **모범 답안**: **IoC(제어의 역전)**는 객체가 자신이 사용할 의존 객체를 직접 생성(`new`)하고 제어하는 대신, 객체의 생성과 생명주기 제어권을 외부 컨테이너(스프링)에 위임하는 원칙입니다. **DI(의존관계 주입)**는 IoC를 구현하는 구체적인 패턴으로, 실행 시점(Runtime)에 외부 컨테이너가 실제 구현 객체를 생성해 생성자 등을 통해 주입해 줌으로써 **DIP와 OCP를 지킬 수 있게** 해줍니다.

### Q2. 왜 스프링에서 필드 주입 대신 '생성자 주입'을 권장하나요?
> **모범 답안**: 크게 4가지 이유입니다. ① 의존 필드에 **`final`**을 붙여 불변성을 보장하고 누락을 컴파일 타임에 잡을 수 있습니다. ② 스프링 컨테이너 없이 **순수 자바 단위 테스트**에서 가짜 구현체를 쉽게 주입할 수 있습니다. ③ **순환 참조**를 애플리케이션 기동 시점에 즉시 발견할 수 있습니다. ④ 클래스의 의존성이 생성자 시그니처에 투명하게 드러나 단일 책임 원칙(SRP) 위반(의존성 과다)을 조기에 인지할 수 있습니다.

### Q3. `BeanFactory`와 `ApplicationContext`의 차이는 무엇인가요?
> **모범 답안**: `BeanFactory`는 스프링 컨테이너의 최상위 인터페이스로 빈의 생성·조회 등 기본 관리 기능만 제공합니다. `ApplicationContext`는 `BeanFactory`를 상속받으면서 국제화(`MessageSource`), 환경변수(`Environment`), 이벤트 발행(`ApplicationEventPublisher`), 리소스 조회 등 실무에 필수적인 부가 기능을 추가 제공하며, 기동 시점에 싱글톤 빈을 미리 생성(Pre-instantiation)합니다.

### Q4. 스프링이 싱글톤 패턴의 단점을 어떻게 극복했나요?
> **모범 답안**: 직접 구현한 싱글톤 패턴은 `private` 생성자, `getInstance()` 정적 메서드 때문에 코드가 지저분해지고 DIP/OCP 위반 및 테스트가 어려워집니다. 스프링 컨테이너는 평범한 자바 객체(POJO)를 내부 싱글톤 레지스트리에 딱 1개만 생성·보관하여 공유하므로, 싱글톤의 성능 이점은 취하면서도 객체 지향 원칙과 테스트 용이성을 모두 유지합니다.

### Q5. 싱글톤 빈 설계 시 가장 주의해야 할 점은 무엇인가요?
> **모범 답안**: 여러 스레드가 하나의 인스턴스를 동시에 공유하므로 반드시 **무상태(Stateless)**로 설계해야 합니다. 요청마다 값이 변하는 가변 필드를 클래스 멤버 변수로 두면 스레드 간 데이터 오염(동시성 장애)이 발생하므로, 지역변수·파라미터·불변(`final`) 필드만 사용해야 합니다.

### Q6. `@Configuration` 클래스에서 `@Bean` 메서드를 여러 번 호출해도 싱글톤이 유지되는 원리는?
> **모범 답안**: 스프링이 `@Configuration` 클래스를 그대로 등록하지 않고 **CGLIB 바이트코드 조작**으로 해당 클래스를 상속한 프록시 서브클래스를 생성해 등록하기 때문입니다. 프록시 메서드는 호출 시 컨테이너에 이미 해당 빈이 존재하면 기존 빈을 반환하고, 없을 때만 원래 메서드를 호출해 새로 등록합니다.

### Q7. `@Configuration(proxyBeanMethods = false)`(Lite Mode)는 언제 사용하나요?
> **모범 답안**: `@Bean` 메서드끼리 서로 직접 호출하지 않고 파라미터 주입 등으로만 의존관계를 맺을 때 사용합니다. CGLIB 프록시 생성 비용을 줄여 애플리케이션 부팅 시간과 메모리를 절약할 수 있으며, Spring Boot의 다수 자동 설정 클래스가 이 방식을 사용합니다.

### Q8. `@ComponentScan`은 어떻게 수많은 클래스를 빠르게 탐색하나요?
> **모범 답안**: 클래스를 JVM에 직접 로딩(`Class.forName`)하지 않고, **ASM 바이트코드 분석 라이브러리**를 사용해 `.class` 파일의 메타데이터만 가볍게 읽어 `@Component`(및 이를 메타 애노테이션으로 가진 스테레오타입) 여부를 판별한 뒤 `BeanDefinition`을 생성합니다.

### Q9. `@Service`와 `@Repository`의 기술적 차이점이 있나요?
> **모범 답안**: `@Service`는 현재 스프링 내부적으로 추가 기술 처리 없이 비즈니스 계층임을 명시하는 역할이지만, **`@Repository`**는 데이터 접근 계층임을 명시함과 동시에 `PersistenceExceptionTranslationPostProcessor`를 통해 JDBC/JPA 등 벤더별 DB 예외를 스프링의 공통 `DataAccessException`으로 자동 변환해 줍니다.

### Q10. 같은 타입의 빈이 2개 이상 등록되어 있을 때 해결 방법과 우선순위는?
> **모범 답안**: `@Autowired` 파라미터명/필드명 매칭, `@Primary`(기본 우선순위), `@Qualifier`(상세 구분자) 3가지 방법이 있습니다. 우선순위는 더 명시적인 **`@Qualifier` > `@Primary` > 필드/파라미터명 매칭** 순입니다.

### Q11. 생성자 주입이 순환 참조를 막고, 수정자/필드 주입은(과거에) 허용했던 내부 원리는?
> **모범 답안**: 스프링은 `singletonObjects`, `earlySingletonObjects`, `singletonFactories`라는 **3단계 캐시**를 사용합니다. 수정자/필드 주입은 기본 생성자로 인스턴스를 먼저 만들고 3차 캐시에 조기 노출한 뒤 의존성을 채울 수 있지만, 생성자 주입은 인스턴스 생성 자체가 불가능해 3차 캐시에 올릴 수 없으므로 `BeanCurrentlyInCreationException`이 즉시 발생합니다. (Spring Boot 2.6부터는 수정자/필드 주입의 순환 참조도 기본 차단됩니다.)

### Q12. 객체의 생성자에서 바로 DB 연결이나 외부 API 호출을 하지 않고 `@PostConstruct`를 쓰는 이유는?
> **모범 답안**: 생성자는 필수 데이터를 받아 메모리를 할당하는 책임만 지고, 외부 커넥션 연결 같은 무거운 동작은 초기화 콜백으로 분리(SRP)해야 유지보수와 테스트가 쉬워지며, 모든 의존관계 주입이 완료된 안전한 시점에 초기화를 보장받을 수 있습니다.

### Q13. `@PostConstruct`와 `@Transactional`을 함께 쓰면 왜 문제가 생기나요?
> **모범 답안**: `@PostConstruct`는 `BeanPostProcessor.postProcessBeforeInitialization` 단계에서 원본 빈에 실행되지만, `@Transactional`용 AOP 프록시는 그 이후인 `postProcessAfterInitialization` 단계에 생성됩니다. 따라서 트랜잭션이 적용되지 않으며, 해결하려면 모든 빈 초기화와 프록시 생성이 끝난 뒤 실행되는 `@EventListener(ApplicationReadyEvent.class)`를 사용해야 합니다.

### Q14. 프로토타입 빈을 싱글톤 빈에 주입할 때 발생하는 문제와 해결책은?
> **모범 답안**: 싱글톤 빈 생성 시점에 프로토타입 빈이 단 한 번 주입되어 계속 재사용되므로, 호출마다 새 인스턴스를 받으려던 의도가 깨집니다. `ObjectProvider<T>`(또는 JSR-330 `Provider<T>`)를 주입받아 필요할 때마다 `getObject()`로 컨테이너에서 지연 조회(DL)하여 해결합니다. 또한 프로토타입 빈은 컨테이너가 `@PreDestroy`를 호출하지 않으므로 클라이언트가 직접 리소스를 정리해야 합니다.

### Q15. `request` 스코프 빈에 `proxyMode = ScopedProxyMode.TARGET_CLASS`를 붙이면 어떻게 동작하나요?
> **모범 답안**: 서버 기동 시 CGLIB로 가짜 프록시 객체를 생성해 싱글톤 빈에 미리 주입해 둡니다. 실제 HTTP 요청 중 프록시의 메서드가 호출되면, 내부적으로 `RequestContextHolder`(ThreadLocal)를 통해 현재 HTTP 요청에 바인딩된 진짜 `request` 스코프 빈을 찾아 작업을 위임합니다. 핵심은 **"진짜 빈 조회를 실제 사용 시점까지 지연(Lazy) 처리하는 것"**입니다.

---

## 🎓 다음 학습 추천 로드맵
이 강의를 완주하셨다면, 스프링의 나머지 핵심 기둥으로 자연스럽게 넘어가세요!
1. **스프링 웹 MVC**: `DispatcherServlet`, 핸들러 매핑/어댑터, ArgumentResolver, 필터/인터셉터
2. **스프링 핵심 원리 - 고급편**: `ThreadLocal`, 템플릿 메서드/전략/프록시/데코레이터 패턴, 동적 프록시(JDK/CGLIB), **스프링 AOP** 내부 원리
3. **스프링 DB 접근 기술**: `DataSource`, 트랜잭션 추상화(`PlatformTransactionManager`), `@Transactional` 프록시와 전파(Propagation)

---
⬅️ [전체 목차로 돌아가기](./README.md)
