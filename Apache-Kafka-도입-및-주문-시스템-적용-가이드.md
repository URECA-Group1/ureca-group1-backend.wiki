
# Apache Kafka 도입 및 주문 시스템 적용 가이드

## 1\. 개요 (Overview)

### 1.1 Apache Kafka란?

  * **정의:** LinkedIn에서 개발하고 현재 Apache 재단이 관리하는 **분산 이벤트 스트리밍 플랫폼(Distributed Event Streaming Platform)**.
  * **핵심 기능:** 데이터 파이프라인 구축, 실시간 데이터 스트림 처리.
  * **특징:**
      * **고성능:** 대용량 데이터를 실시간으로 처리 가능.
      * **확장성:** 브로커(Broker)를 늘려 쉽게 스케일 아웃 가능.
      * **영속성:** 데이터를 디스크에 저장하여 유실 방지.

### 1.2 왜 Kafka를 선택했는가? (Why Kafka?)

  * **트래픽 완충(Buffering):** 선착순 이벤트 등 폭발적인 트래픽(Burst Traffic) 발생 시 DB가 다운되는 것을 방지하기 위한 '방파제' 역할.
  * **비동기 처리(Asynchronous):** 사용자의 주문 요청(Producer)과 실제 DB 반영(Consumer)을 분리하여 빠른 응답 속도 보장.
  * **결합도 감소(Decoupling):** 주문 시스템과 알림, 정산 등 다른 시스템 간의 의존성을 낮춤.

## 2\. 핵심 아키텍처 및 용어 (Core Concepts)

  * **Topic (토픽):** 데이터가 들어가는 사서함 (예: `snack-orders`).
  * **Partition (파티션):** 토픽을 쪼개어 놓은 물리적 저장소. 병렬 처리의 핵심.
  * **Offset (오프셋):** 파티션 내에서 메시지의 위치(순서)를 나타내는 숫자.
  * **Producer (생산자):** 메시지를 보내는 주체 (주문 API).
  * **Consumer (소비자):** 메시지를 가져가서 처리하는 주체 (주문 처리 서비스).
  * **Consumer Group:** 하나의 토픽을 나눠서 처리하는 소비자들의 묶음.

## 3\. 환경 구축 (Installation via Docker)

### 3.1 Docker Compose 설정

  * `docker-compose.yml` 파일을 이용한 로컬 개발 환경 구축 방법.
  * Zookeeper 및 Kafka Broker 설정 예시.

<!-- end list -->

```yaml
# docker-compose.yml
version: '3.8'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:7.4.0
    ports:
      - "2181:2181"
  kafka:
    image: confluentinc/cp-kafka:7.4.0
    ports:
      - "9092:9092"
    environment:
      KAFKA_ADVERTISED_HOST_NAME: localhost
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
```

## 4\. Spring Boot 프로젝트 적용 (Implementation)

### 4.1 의존성 추가 (Dependencies)

  * `build.gradle` 설정 (`implementation 'org.springframework.kafka:spring-kafka'`).

### 4.2 설정 파일 (Application.yml)

  * Producer 및 Consumer 설정 (Bootstrap servers, Group ID, Serializer/Deserializer).

## 5\. 핵심 코드 설명 (Code Analysis)

### 5.1 주문 생산자 (OrderProducer)

  * **역할:** 주문 요청을 받아 JSON으로 직렬화 후 Kafka로 전송.
  * **핵심 로직:** `kafkaTemplate.send(topic, key, data)`
      * `ObjectMapper`를 사용한 DTO -\> JSON String 변환.
      * **[중요]** `Key`를 `snackId`로 설정하여 순서 보장 전략 사용.

### 5.2 주문 소비자 (OrderConsumer)

  * **역할:** Kafka에서 메시지를 수신하여 DB 로직 수행.
  * **핵심 로직:** `@KafkaListener`
      * `ObjectMapper`를 사용한 JSON String -\> DTO 변환.
      * 비즈니스 로직(`OrderService`) 호출.

## 6\. 기술적 의사결정: 동시성 제어 전략 (Concurrency Control)

> **Q. DB Lock 없이 어떻게 동시성 문제를 해결했는가?**

  * **문제 상황:** 다수의 사용자가 동시에 동일한 간식(Snack)을 주문할 때 발생하는 Race Condition.
  * **해결 전략:** **Kafka Partition Key 활용**.
    1.  **Partitioning:** Producer에서 보낼 때 `snackId`를 Key로 설정.
    2.  **Ordering:** 동일한 Key(`snackId`)를 가진 메시지는 무조건 **동일한 파티션**에 순서대로 저장됨.
    3.  **Sequential Processing:** Consumer는 파티션 내의 메시지를 **순차적으로(Single Threaded within Partition)** 처리함.
  * **결과:** 복잡한 DB Lock이나 Redis 분산 락 없이도 데이터 정합성 보장 및 성능 확보.

## 7\. 트러블슈팅 및 운영 팁 (Troubleshooting)

  * **메시지 포맷 에러:** JSON 파싱 실패 시 예외 처리(`try-catch`)로 Consumer 중단 방지.
  * **데이터 유실 방지:** Producer의 `acks` 설정 및 Consumer의 `Offset` 커밋 전략 (Auto vs Manual).
  * **모니터링:** Kafka-UI 등을 활용한 토픽 모니터링 방법.
