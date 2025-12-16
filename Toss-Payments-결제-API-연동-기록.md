# Toss Payments 결제 API 연동 기록

## 1. 작성 목적
- 외부 API 연동 시 발생할 수 있는 문제와 대응  
- 왜 특정 설계를 선택했는지 근거  
- 프론트-백엔드 연동 구조와 예외 처리 전략  
- 향후 유지보수 및 다른 PG사 연동 시 참고 가능  

---

## 2. 프로젝트 상황
- 프로젝트: URECA-Group1 (Backend/Frontend)  
- 기능: 포인트 충전 (사용자가 결제 후 포인트 적립)  
- 요구사항:
  1. 결제 성공 시 DB에 포인트 반영
  2. 실패 시 적절한 오류 처리
  3. 트랜잭션 보장
  4. 프론트에서 Toss 위젯으로 결제 처리

---

## 3. 기술적 선택 및 코드

### 3.1 백엔드

#### 3.1.1 Feign Client 사용
**설명**: Spring Boot 환경에서 외부 REST API를 호출할 때, 인터페이스 기반 선언적 방법을 사용하여 코드량을 줄이고 유지보수를 용이하게 하기 위해 Feign Client를 선택했습니다. 인증 헤더, URL 매핑 등을 설정 파일에서 관리할 수 있어 반복 코드 최소화가 가능합니다.

**코드: PaymentClient.java**
```java
@FeignClient(
        name = "paymentClient",
        url = "https://api.tosspayments.com/v1/payments",
        configuration = PaymentFeignConfig.class
)
public interface PaymentClient {
    @PostMapping("/confirm")
    Map<String, Object> confirmPayment(@RequestBody PaymentConfirmRequest request);
}
```

- 이 방식은 RestTemplate 대비 유지보수성이 뛰어납니다. RestTemplate은 HTTP 요청 생성, 인증, 헤더, 예외 처리를 직접 구현해야 하므로 코드가 늘어나고 테스트가 복잡해집니다. Feign은 인터페이스만 정의하면 Spring이 구현체를 생성하므로 테스트, 재사용, 인증 적용이 간단합니다.

#### 3.1.2 인증 처리

**설명**: 토스 API는 Basic Auth를 사용합니다. 따라서 Feign Client 호출 시 RequestInterceptor를 통해 인증 헤더를 자동으로 추가했습니다.

**코드: PaymentFeignConfig.java**
```java
@Bean
public RequestInterceptor requestInterceptor() {
    return template -> {
        String secretKey = "test_gsk_docs_OaPz8L5KdmQXkzRz3y47BMw6";
        String encoded = Base64.getEncoder().encodeToString((secretKey + ":").getBytes(StandardCharsets.UTF_8));
        template.header("Authorization", "Basic " + encoded);
        template.header("Content-Type", "application/json");
    };
}
```

- RequestInterceptor를 사용하면 Feign Client 호출 시마다 인증 헤더를 반복 작성할 필요가 없으며, 보안 및 코드 일관성 측면에서 장점이 있습니다.

#### 3.1.3 결제 승인 및 트랜잭션 처리

**설명**: 결제 승인과 DB 포인트 충전을 하나의 트랜잭션으로 묶어, 외부 API 호출 중 오류가 발생하면 DB 롤백이 가능하도록 설계했습니다.

**코드: PaymentService.java**
```java
@Transactional
public void confirmPayment(PaymentConfirmRequest request, Long userId) {
    Map<String, Object> tossResponse = paymentClient.confirmPayment(request);

    String status = (String) tossResponse.get("status");
    if (!"DONE".equals(status)) {
        throw new IllegalStateException("결제 승인 실패: status=" + status);
    }

    Number amountNumber = (Number) tossResponse.get("totalAmount");
    if (amountNumber == null || amountNumber.longValue() <= 0) {
        throw new IllegalArgumentException("토스 응답에 totalAmount 없음");
    }
    Long amount = amountNumber.longValue();

    Member member = memberRepository.findById(userId)
            .orElseThrow(() -> new IllegalArgumentException("회원 정보 없음"));

    Point point = pointRepository.findByMember_Id(userId)
            .orElseThrow(() -> new IllegalArgumentException("포인트 정보 없음"));

    point.addPoint(amount);
}
```

- 트랜잭션을 적용함으로써 외부 API 호출 성공 여부와 DB 업데이트를 안전하게 연결할 수 있었고, status 및 totalAmount 검증으로 잘못된 데이터가 반영되는 것을 방지했습니다.

##### 3.1.4 DTO 설계

**설명**: API 요청 구조를 명확히 하기 위해 DTO를 설계했습니다. 서비스 계층과 API 호출 구조를 분리하고 Swagger 문서화를 지원합니다.

**코드: PaymentConfirmRequest.java**

```java
public record PaymentConfirmRequest (
        String paymentKey,
        String orderId,
        Long amount
) {}
```

### 3.2 프론트
#### 3.2.1 결제 위젯 초기화

**설명**: Toss SDK를 사용하여 결제 위젯을 초기화하고, CSR 환경에서 customerKey를 안전하게 생성했습니다.


```JavaScript
const clientKey = "test_gck_docs_Ovk5rk1EwkEbP0W43n07xlzm";
const customerKey = useMemo(() => generateCustomerKey(), []);

useEffect(() => {
    async function initWidgets() {
        const tossPayments = await loadTossPayments(clientKey);
        const widgets = tossPayments.widgets({ customerKey });
        setWidgets(widgets);
    }
    initWidgets();
}, [customerKey]);
```

- CSR 환경에서만 customerKey를 생성해야 하므로 useMemo를 사용했고, widgets 초기화는 비동기적으로 처리했습니다.

#### 3.2.2 결제 요청 및 성공/실패 처리

**설명**: 사용자가 결제를 완료하면 SuccessPage에서 백엔드 API를 호출하여 결제를 승인하고 포인트를 충전합니다. 실패 시 FailPage에서 오류를 안내합니다.

**코드: SuccessPage.tsx**

```JavaScript
useEffect(() => {
    if (!paymentKey || !orderId || !amount) return;

    async function approve() {
        try {
            await api.post("/api/v1/payment", {
                paymentKey,
                orderId,
                amount: Number(amount),
            });
            alert("포인트 충전 완료!");
            window.location.href = "/points/charge";
        } catch (err) {
            console.error(err);
            alert("결제 승인 오류가 발생했습니다.");
            window.location.href = "/points/charge";
        }
    }

    approve();
}, [paymentKey, orderId, amount]);
```

**코드: FailPage.tsx**

```JavaScript
const message = params.get("message");
const code = params.get("code");

return (
    <div>
        <h2>결제 실패</h2>
        {code && <p>오류 코드: {code}</p>}
        {message && <p>사유: {message}</p>}
    </div>
);
```

- 예외 처리에는 필수 약관 미동의, 사용자가 결제 취소, 기타 오류를 구분하여 UX를 고려했습니다.

### 3.3 Feign Client vs RestTemplate

**RestTemplate**

```
1. 전통적인 Spring 방식

2. HTTP 요청 구성, 인증, 헤더, 예외 처리 직접 구현 필요

3. 코드량 증가, 테스트와 재사용 어려움
```

**Feign Client**

```
1. 선언적 인터페이스 기반

2. 인증, 헤더, URL 매핑 등을 설정으로 처리

3. 재사용성과 테스트 용이, 코드 가독성 높음

4. 특히 인증이 필요한 외부 API 연동에 유리
```

**결론**: 반복적인 API 호출이나 인증이 필요한 서비스는 Feign Client가 효율적이며 유지보수가 쉽습니다.

## 4. 배운 점

1. Feign Client + RequestInterceptor 활용 → 인증 자동화 및 REST API 호출 패턴 이해

2. 외부 API 응답 검증 중요성 → 결제 실패 대응 및 안전한 포인트 충전

3. Spring 트랜잭션 + 서비스 계층 설계 → 데이터 무결성 확보

4. 프론트-백엔드 연동 패턴 이해 → CSR 환경, API 호출 흐름

5. 예외 처리 전략 및 UX 고려 → 약관, 결제 취소, 기타 오류 처리

6. Swagger 문서 작성 → API 명세와 코드 분리, 요청 예시 제공