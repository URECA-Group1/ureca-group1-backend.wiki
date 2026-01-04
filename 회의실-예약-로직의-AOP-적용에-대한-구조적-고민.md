
## 1. 배경 및 문제 상황 (회의실 예약 시스템: 동시성 제어를 위한 분산 락과 트랜잭션 적용 전략)
회의실 예약 기능은 다수의 사용자가 동시에 같은 자원을 요청하는 대표적인 동시성 이슈 발생 영역입니다. 이를 해결하기 위해 Redisson 기반의 분산 락을 도입하였으나, Spring의 `@Transactional`과 함께 사용할 때 실행 순서 및 적용 범위에 대한 구조적 고민이 필요했습니다. 전제는 두 AOP를 하나의 메서드에 걸게 되면 순서 보장이 안 된다는 것입니다.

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
    
    @DistributedLock
    public void reserve(Long id) {
        // 내부 메서드 호출 (this.processReserve)
        // -> 프록시를 거치지 않고 인스턴스를 직접 호출하므로 AOP 적용 불가!
        processReserve(id); 
    }

    @Transactional // 적용되지 않음 (무시됨)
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
  @Component @RequiredArgsConstructor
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

### 3.4 통합 템플릿 (Template-Callback + TransactionTemplate)
템플릿-콜백 패턴을 사용하여 반복적인 `Lock-Transaction` 로직을 캡슐화하는 방식입니다. 이 방식이 AOP Self-Invocation 문제를 해결하려면, **반드시 `TransactionTemplate`을 이용한 프로그래밍 방식의 트랜잭션 제어가 결합되어야 합니다.**

- **구조:** 템플릿(Executor)이 락 획득과 트랜잭션 시작을 모두 책임지고, 실제 비즈니스 로직은 콜백으로 주입받아 실행합니다.
- **코드:**
  ```java
  @Component @RequiredArgsConstructor
  public class LockAndTransactionExecutor {
      private final DistributedLock distributedLock;
      private final TransactionTemplate transactionTemplate;

      public <T> T execute(String lockKey, Supplier<T> operation) {
          // 1. 락 획득
          return distributedLock.executeWithLock(lockKey, ..., () -> {
              // 2. 트랜잭션 시작
              return transactionTemplate.execute(status -> {
                  // 3. 콜백(비즈니스 로직) 실행
                  return operation.get();
              });
          });
      }
  }
  ```
- **장점:**
  - `Lock → Transaction` 순서를 코드 레벨에서 완벽히 보장.
  - AOP 프록시 문제에서 완전히 자유로우며, 재사용성이 매우 높음.
- **단점:**
  - Spring의 핵심 기능인 선언적 트랜잭션(`@Transactional`)의 이점을 포기하게 됨.
  - 비즈니스 로직 자체의 트랜잭션 여부를 파악하기 위해 호출부를 확인해야 함.

### 3.5 자기 자신 주입 (Self-Invocation 우회)
클래스 내부에서 자기 자신을 주입받아, 메서드 호출 시 `this`가 아닌 주입받은 프록시 객체를 사용하게 만듭니다.

- **코드:**
  ```java
  @Service
  public class MeetingRoomService {

      @Resource @Lazy // 순환 참조(Circular Dependency) 방지 필수
      private MeetingRoomService self;

      @DistributedLock
      public void reserve(Long id) {
          // this.processReserve가 아니라 self.processReserve 호출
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
| **4. 통합 템플릿** | **상** | **최상** | **상** | **재사용성 극대화. 단, 선언적 트랜잭션(@Transactional) 이점 포기.** |
| 5. Self-Injection | 중 | 중 | 하 | 순환 참조 이슈, 같은 레이어를 부르는 행위는 자제하는 게 좋아보임. |

### 최종 선택: 트랜잭션 경계 분리를 위한 서비스 계층 분리 (Service Layer Separation)

초기에 가장 유력하게 검토했던 템플릿-콜백 패턴은, 그 자체만으로는 Spring AOP의 Self-Invocation 문제를 해결하지 못하는 명확한 한계를 가지고 있었습니다. 이 문제를 해결하기 위해서는 템플릿 내부에 `TransactionTemplate`을 사용하여 프로그래밍 방식으로 트랜잭션을 직접 제어해야만 합니다. 이는 Spring의 강력한 기능인 선언적 트랜잭션의 이점을 포기하고, 비즈니스 로직과 인프라 로직의 분리 원칙을 일부 훼손하는 방식이기에 최종안으로 채택하지 않았습니다.

또한, Facade 패턴을 직접적으로 적용하는 방안 역시 논의되었습니다. 하지만 이는 여러 복잡한 서브시스템을 감싸 단순화하는 고전적인 용례와는 거리가 있어, 패턴의 본래 의도와는 맞지 않는다는 결론에 도달했습니다.

따라서 저희는 위 대안들의 한계를 극복하고 문제의 본질에 집중하여, `Lock`과 `Transaction`의 경계를 명확히 분리하고 제어하는 새로운 서비스 계층을 만드는 것을 최종 해결책으로 선택했습니다.

이 방식의 핵심은 다음과 같습니다.

1.  **조정 계층 (Orchestration Layer) 신설:**
    새로 생성된 외부 계층(예: `MeetingRoomLockService`)은 오직 **동시성 제어(Lock)라는 인프라적 책임**만을 담당합니다. 이 계층은 비즈니스 로직을 직접 수행하지 않고, 락을 획득한 뒤 내부 계층을 호출하는 조정자(Orchestrator) 역할을 합니다.

2.  **비즈니스 계층 (Business Logic Layer) 분리:**
    기존 서비스에서 분리된 내부 계층(예: `ReservationService`)은 `@Transactional` 하에서 **순수한 비즈니스 로직**만을 책임집니다. 이 구조는 '조정 계층 → 비즈니스 계층'으로 이어지는 명백한 외부 Bean 호출을 만들어내므로, Spring AOP가 정상적으로 트랜잭션을 적용하게 만듭니다.

결과적으로 이 구조는 다음과 같은 장점을 가집니다.

*   `Lock → Transaction` 실행 순서를 코드 구조 수준에서 완벽하게 보장합니다.
*   AOP의 기술적 한계를 가장 Spring다운 방식(선언적 트랜잭션 유지)으로 해결합니다.
*   각 계층의 책임이 명확해져 코드의 가독성과 유지보수성이 향상됩니다.

이는 특정 디자인 패턴의 이름을 따르기보다, 우리가 마주한 문제를 해결하기 위한 가장 실용적이고 안정적인 아키텍처라고 결정했고 적용해보았습니다.
