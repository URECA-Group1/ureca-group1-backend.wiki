# 회의실 예약 시스템: 동시성 제어를 위한 분산 락과 트랜잭션 적용 전략

## 1. 배경 및 문제 상황
회의실 예약 기능은 다수의 사용자가 동시에 같은 자원을 요청하는 대표적인 동시성 이슈 발생 영역입니다. 이를 해결하기 위해 Redisson 기반의 분산 락(`@DistributedLock`)을 도입하였으나, Spring의 `@Transactional`과 함께 사용할 때 실행 순서 및 적용 범위에 대한 구조적 고민이 필요했습니다. 전제는 두 AOP를 하나의 메서드에 걸게 되면 순서 보장이 안 된다는 것입니다.

### 핵심 요구 사항
데이터 정합성을 보장하기 위해 반드시 락이 트랜잭션보다 넓은 범위를 감싸야 합니다.

- **올바른 순서:** `Lock 획득 → Transaction 시작 → 비즈니스 로직 → Commit → Lock 해제`
- **잘못된 순서:** `Transaction 시작 → Lock 획득 → ...`

- **문제 1 (성능):** 트랜잭션이 먼저 시작되면 락을 대기하는 시간 동안 DB 커넥션을 불필요하게 점유합니다.
- **문제 2 (정합성)(사실 이게 가장 큰 문제):** 락이 트랜잭션 내부에서 먼저 해제될 경우, 트랜잭션이 커밋되기 직전의 짧은 찰나에 다른 스레드가 락을 획득하여 변경 전 데이터를 읽을 수 있습니다.

## 2. 왜 단순한 메서드 분리는 불가능한가? (AOP 프록시와 Self-Invocation)
처음에 가장 쉽게 떠올릴 수 있는 방법은 "하나의 클래스 내에서 락 메서드가 트랜잭션 메서드를 호출하는 구조"입니다. 하지만 이 방식은 Spring AOP의 동작 원리 때문에 기술적으로 불가능합니다.

### 2.1 실패하는 코드 예시
```java
public class MeetingRoomService {
    
    // 1. 외부에서 호출 -> @DistributedLock AOP 적용됨
    @DistributedLock
    public void reserve(Long id) {
        // 2. 내부 메서드 호출 (this.processReserve)
        // -> 프록시를 거치지 않고 인스턴스를 직접 호출하므로 AOP 적용 불가!
        processReserve(id); 
    }

    @Transactional // 3. 적용되지 않음 (무시됨)
    public void processReserve(Long id) {
        // 비즈니스 로직 (트랜잭션 없이 실행되거나, 상위 트랜잭션에 의존)
    }
}
```

### 2.2 원인 분석: 프록시 객체와 자기 호출 (Self-Invocation)
Spring AOP는 대상 빈을 감싸는 프록시 객체를 생성하여 동작합니다.

- **외부 호출 시:** 클라이언트가 `service.reserve()`를 호출하면 실제로는 Proxy 객체의 메서드가 호출됩니다. Proxy는 락 로직을 수행한 뒤 실제 타겟 객체를 호출합니다.
- **내부 호출 시:** `reserve()` 메서드 안에서 `this.processReserve()`를 호출하면, Proxy를 거치지 않고 `this`의 메서드를 다이렉트로 호출합니다.

**결과:** `processReserve()`에 붙은 `@Transactional`을 처리할 프록시 코드가 실행되지 않으므로, 트랜잭션이 새로 시작되지 않습니다.

이러한 Self-Invocation 문제 때문에, 한 클래스 내에서 어노테이션만으로 락과 트랜잭션을 분리하는 것은 불가능하며 구조적인 해결책이 필요합니다.

## 3. 해결 방안 상세 검토
### 3.1 Facade 패턴 도입 (물리적 계층 분리)
락을 담당하는 서비스와 트랜잭션을 담당하는 서비스를 물리적으로 분리하는 방식입니다.

- **구조:** `LockService (Facade) → BusinessService (Transaction)`
- **코드:**
  ```java
  @Component 
  @RequiredArgsConstructor
  public class MeetingRoomLockFacade {
      private final MeetingRoomService meetingRoomService;

      @DistributedLock(key = "#id")
      public void reserve(Long id) {
          // 외부 빈(Bean) 호출이므로 트랜잭션 AOP가 정상 적용됨
          meetingRoomService.reserve(id); 
      }
  }
  ```
- **장점:** 책임이 명확히 분리되며, 프록시 문제를 가장 정석적으로 해결함.
- **단점:** 클래스가 늘어나 구조가 다소 복잡해질 수 있음. 그리고 Facade 구조의 도입 목적과는 거리가 멀다. <- 이게 가장 중요한 요소..

### 3.2 @Order를 이용한 AOP 우선순위 설정
커스텀 락 AOP의 우선순위를 트랜잭션 AOP보다 높게 설정하여 실행 순서를 제어합니다.

- **설정:** `@Order` 값이 낮을수록 우선순위가 높습니다. (`@Transactional`은 기본적으로 가장 낮은 우선순위)
- **코드:**
  ```java
  @Aspect
  @Order(1) // Transaction보다 먼저 실행되도록 설정
  public class DistributedLockAspect { ... }
  ```
- **장점:** 클래스 추가 없이 어노테이션만으로 해결 가능.
- **단점:** 전역 설정이므로 다른 Aspect들과의 순서 충돌 가능성이 있으며, 프로젝트 규모가 커질수록 관리가 어려움. ex) 락 순서, 캐시 순서, 검증 순서 .... 등등

### 3.3 Controller 계층에서 락 제어
컨트롤러에서 락을 잡고 서비스를 호출합니다.

- **장점:** 서비스 계층은 순수 비즈니스 로직에만 집중 가능.
- **단점:** 락의 범위가 HTTP 요청 처리 전체로 늘어나 성능 저하 우려. 컨트롤러가 인프라 로직을 알게 되어 계층 간 결합도 상승.

### 3.4 Template Method 패턴 (Callback 활용)
락을 처리하는 템플릿 클래스를 만들고, 비즈니스 로직을 콜백으로 주입받습니다.

- **코드:**
  ```java
  lockTemplate.execute("lockKey", () -> meetingRoomService.reserve(id));
  ```
- **장점:** 락 정책(재시도, 타임아웃)을 한 곳에서 중앙 관리 가능.
- **단점:** 람다식 사용 등으로 코드가 복잡해질 수 있음.

### 3.5 TransactionTemplate을 이용한 명시적 제어
`@Transactional` 어노테이션 대신, 코드 내부에서 트랜잭션 범위를 수동으로 설정합니다. AOP 순서 문제에서 완전히 해방될 수 있는 방법입니다.
하지만 사용하는 순간, Spring이 자랑하는 PSA와 AOP의 가장 큰 장점인 "비즈니스 로직과 인프라 로직(트랜잭션)의 분리"가 깨지게 됩니다.
보통 복잡한 트랜잭션 제어 상황에서 어쩔 수 없이 선택하는 경향이 있습니다.
- **코드:**
  ```java
  @Service 
  @RequiredArgsConstructor
  public class MeetingRoomService {
      private final TransactionTemplate transactionTemplate;

      @DistributedLock(key = "#id")
      public void reserve(Long id) {
          // 락 획득 상태에서 트랜잭션 시작 -> 커밋 -> 종료 보장
          transactionTemplate.executeWithoutResult(status -> {
              MeetingRoom room = repository.findById(id);
              room.reserve();
          });
      }
  }
  ```
- **장점:**
  - `Lock → Transaction` 순서를 코드 라인 레벨에서 물리적으로 강제할 수 있음.
  - Facade 클래스를 추가하지 않고 단일 클래스에서 처리가 가능함.
- **단점:** Spring의 장점을 버림.

### 3.6 자기 자신 주입 (Self-Invocation 우회)
클래스 내부에서 자기 자신을 주입받아, 메서드 호출 시 `this`가 아닌 주입받은 프록시 객체를 사용하게 만듭니다.

- **코드:**
  ```java
  @Service
  public class MeetingRoomService {

      @Resource 
      @Lazy // 순환 참조(Circular Dependency) 방지 필수
      private MeetingRoomService self;

      @DistributedLock
      public void reserve(Long id) {
          // this.processReserve가 아니라 self.processReserve 호출
          // 프록시를 거치게 되므로 트랜잭션 적용됨
          self.processReserve(id); 
      }

      @Transactional(propagation = Propagation.REQUIRES_NEW)
      public void processReserve(Long id) { ... }
  }
  ```
- **장점:** 파일을 분리하지 않고 AOP를 적용할 수 있음.
- **단점:** 순환 참조 문제가 발생하므로 `@Lazy` 설정이 필수적임. Spring Boot 2.6 이상에서는 기본적으로 순환 참조를 금지하므로 설정 변경이 필요할 수 있으며, 다소 기형적인 패턴으로 간주될 수 있음.

## 4. 종합 비교 및 결론

| 방안 | 복잡도 | 안전성 | 유지보수성 | 특징 |
| :--- | :---: | :---: | :---: | :--- |
| 1. Facade 패턴 | 중 | 최상 | 상 | Facade의 사용 목적을 보면 쓸 수 없음 |
| 2. `@Order` 설정 | 하 | 중 | 중 | 설정 의존적, 사이드 이펙트 주의 |
| 3. Controller | 하 | 하 | 하 | 간단한 프로젝트용, 성능 이슈 가능성 다분, 계층간 임무에 충실하지 않음. |
| 4. Template Method 패턴 | 상 | 상 | 중 | 콜백지옥 조심. |
| 5. TransactionTemplate | 중 | 최상 | 상 | 나쁘지 않음. 하지만 Spring의 장점을 버릴 건가..? |
| 6. Self-Injection | 중 | 중 | 하 | 순환 참조 이슈, 같은 레이어를 부르는 행위는 자제하는 게 좋아보임. |

### 최종 선택
템플릿 메서드 패턴의 의도를 채택하고, 이를 Spring에서 가장 잘 표현하는 방법인 전략 패턴으로 구현한 템플릿-콜백 방식을 도입하기로 결정했습니다.

  - 의도: 템플릿 메서드 패턴
    - 알고리즘의 골격(Lock → Transaction → Business Logic → Unlock)은 템플릿이 정의
    - 세부 구현(비즈니스 로직)은 클라이언트가 주입
  - 구현 방식: 전략 패턴 + 템플릿-콜백
    - 상속(Inheritance) 대신 조합(Composition) 사용
    - 람다(Supplier<T>)로 전략을 런타임에 주입
    - Spring의 JdbcTemplate, RestTemplate과 동일한 구조

  락 획득과 해제, 예외 처리처럼 변하지 않는 인프라 로직은 템플릿으로 격리하고, 비즈니스 로직만 콜백으로 주입하는 방식이 관심사의 분리라는 본질에 가장 부합하기 때문입니다.

Self-Injection, Facade 패턴과 비교해도 구조적, 의미적 우위를 가지고 있습니다.
1. 코드 중복을 제거 (DRY 원칙)
2. 클래스 폭발을 방지 (단일 Executor)
3. 관심사를 명확히 분리 (인프라 vs 비즈니스)
4. Spring 철학에 부합 (조합 > 상속)
5. 유지보수성을 극대화 (변경 지점 최소화)

- **코드:**
  ```java
  class DistributedLockExecutor {
      public <T> T executeWithLock(String lockKey, Supplier<T> operation) {
          // Lock 획득
          T result = operation.get();  // 전략 실행
          // Lock 해제
          return result;
      }
  }

  // 람다로 간단히 전략 주입
  lockExecutor.executeWithLock(
      "meeting-room:123",
      () -> createReservation(...)
  );
```