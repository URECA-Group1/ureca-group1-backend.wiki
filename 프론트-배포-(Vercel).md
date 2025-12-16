# 프론트엔드 배포 환경 선택 (Vercel)

## 1. 기술 스택 개요
- Language: TypeScript
- Framework: Next.js (App Router)
- Deployment: Vercel
- 결제 SDK: Toss Payments Widget
- Runtime: Edge Runtime 일부 적용

---

## 2. Next.js 기반 프론트엔드 구조 선택 이유
### 2.1 TypeScript 
본 프로젝트의 백엔드는 Spring Boot 기반의 Java 언어로 개발되었습니다.  
Java는 **정적 타입 언어**로, 컴파일 시점에 타입 오류를 사전에 검출할 수 있어
대규모 서비스와 결제 시스템과 같이 **안정성이 중요한 도메인**에 적합한 언어입니다.

프론트엔드에서도 이러한 안정성과 일관성을 유지하기 위해  
JavaScript 대신 **TypeScript를 사용**하였습니다.
TypeScript는 정적 타입을 통해 다음과 같은 장점을 제공합니다.

- 결제 요청 시 `paymentKey`, `orderId`, `amount` 등 **외부 API 연동 데이터의 타입 안정성 확보**
- 프론트 → 백엔드 요청 구조를 명확히 정의 가능
- 런타임 오류 감소 및 협업 시 커뮤니케이션 비용 절감

특히 결제 도메인에서는 **숫자 타입, 필수 파라미터 누락**이 치명적일 수 있기 때문에 TypeScript의 타입 검증이 큰 역할을 했습니다.

---

### 2.2 Next.js(App Router) 
Next.js는 CSR, SSR, SSG를 유연하게 혼합할 수 있어 결제 흐름에 적합한 구조를 제공했습니다.

- 결제 페이지: **CSR 중심**
  - Toss Payments SDK는 브라우저 환경(window 객체)에 의존
  - `use client` 기반으로 안전한 결제 위젯 렌더링
- 성공/실패 페이지: **동적 라우팅 + Suspense**
  - 결제 결과 파라미터(`paymentKey`, `orderId`, `amount`)를 쿼리 스트링으로 수신
  - 비동기 승인 처리 동안 로딩 UI 제공

이를 통해 **UX 안정성과 코드 구조의 명확성**을 동시에 확보할 수 있었습니다.

---

## 3. Vercel 선택 이유
### 3.1 Next.js와의 높은 호환성
Vercel은 Next.js의 공식 제작사(Vercel Inc.)에서 제공하는 배포 플랫폼으로,
- App Router
- Edge Runtime
- Dynamic Rendering

등 Next.js 기능을 **추가 설정 없이 자연스럽게 지원**합니다.

---

### 3.2 빠른 배포와 낮은 운영 부담
Vercel은 GitHub Repository와 연동만으로  
코드 변경 시 자동으로 빌드 및 배포가 이루어지는 구조를 제공하여,  
별도의 배포 서버나 스크립트 설정 없이도 안정적인 배포 환경을 구성할 수 있습니다.

이를 통해 배포 환경 구성에 소요되는 시간을 최소화하고,  
프론트엔드 기능 구현과 결제 플로우 안정성 확보에 집중할 수 있었습니다.

---

### 3.3 프론트엔드 프로젝트에 적합한 기본 CI/CD 제공

Vercel은 기본적으로 GitHub 연동 기반 자동 배포를 제공하여  
코드 변경 → 빌드 → 배포의 흐름을 자연스럽게 자동화합니다.

본 프로젝트에서는 별도의 토큰 기반 CI/CD 파이프라인을 구성하지 않았으나,  
프로젝트 규모와 복잡도를 고려할 때  
기본 자동 배포 방식만으로도 충분한 개발 및 검증 효율을 확보할 수 있었습니다.

---

## 4. Vercel을 사용하며 느낀 장점
```
1. Next.js와의 높은 궁합 (설정 최소화)

2. GitHub 연동 자동 배포로 운영 부담 감소

3. Edge Runtime 지원으로 빠른 사용자 응답

4. 프론트엔드 단독 배포 환경으로 백엔드와 책임 분리 가능
```