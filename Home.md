
# URECA-GROUP1-BACKEND 위키

## 1. 📖 프로젝트 개요

URECA-GROUP1-BACKEND는 스터디 카페 또는 공유 오피스 환경을 위한 좌석 및 회의실 예약, 간식 주문 및 결제 기능을 제공하는 백엔드 시스템입니다.

이 프로젝트는 동시성 문제 해결을 위해 다양한 고민을 해보고 적용하는 것을 목표로 합니다.

## 2. ✨ 주요 기능

프로젝트의 주요 기능은 다음과 같습니다.

- **🙍‍♂️ 회원 관리:**
  - JWT 기반의 자체 로그인 및 회원가입
  - Google, Kakao를 이용한 소셜 로그인

- **🪑 좌석 관리:**
  - 실시간 좌석 현황 조회
  - 좌석 예약 및 반납 (동시성 제어를 위한 Redisson 분산 락 적용)

- **🚪 회의실 관리:**
  - 회의실 목록 및 예약 현황 조회
  - 회의실 예약 (동시성 제어를 위한 Redisson 분산 락 적용)

- **🍫 간식 주문:**
  - 간식 주문 및 결제
  - Kafka를 이용한 비동기 주문 처리

- **💳 결제:**
  - Toss Payments 연동을 통한 결제 기능

- **💰 포인트:**
  - 사용자 포인트 조회 및 관리

## 3. 🛠️ 기술 스택

이 프로젝트는 다음의 기술 스택을 기반으로 구축되었습니다.

- **Backend:** `Java 17`, `Spring Boot 3.3.1`
- **Database:** `MySQL`, `Spring Data JPA`
- **Cache & Locking:** `Redis`, `Redisson`
- **Messaging Queue:** `Kafka`
- **Authentication:** `Spring Security`, `JWT`, `OAuth 2.0`
- **API-Client:** `OpenFeign`
- **API-Docs:** `SpringDoc (Swagger)`
- **Build Tool:** `Gradle`
- **Test:** `JUnit 5`, `H2 Database`

## 4. Wiki를 작성하는 이유

본 위키는 단순히 기능 명세서를 넘어, 동시성 제어와 시스템 안정성 확보를 위한 기술적 의사결정 과정을 기록하기 위해 작성되었습니다.