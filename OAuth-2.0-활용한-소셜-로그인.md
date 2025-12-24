# OAuth 2.0을 활용한 구글, 카카오 소셜 로그인

OAuth 2.0과 Access Token, Refresh Token을 이용해 구글, 카카오 소셜 로그인을 구현했다.

기능을 구현하면서 헷갈리는 점도 많았고 작성된 코드도 정답이라고 말할 순 없지만 전체 동작 구조, 사용한 코드 및 개발하며 알게된 지식과 고민했던 점, 느낀 점 등을 적어보려 한다.

# 사용한 패키지 구조

### member

회원과 관련있는 코드로 구성된 패키지

- controller
    - docs
        - MemberControllerDocs
    - MemberController
        - 내 로그인 정보 가져오기
        - 로그아웃
        - 토큰 재발급

- domain
    - CustomUserDetails
        - Spring Security & OAuth 2.0에서 인증된 사용자 (Principal)의 정보를 담는 클래스
        - Spring Security가 인증 성공한 사용자의 정보를 `CustomUserDetails` 객체에 담아 `SecurityContextHolder`에 저장
        - `@AuthenticationPrincipal` 을 사용해 로그인된 사용자의 정보를 꺼내쓸 수 있음
    - Member
    - SocialType (Enum)
        - GOOGLE
        - KAKAO

- dto
    - MemberDto

- repository
    - MemberRepository

- service
    - MemberService

### auth

oauth 로그인과 관련된 코드로 구성된 패키지

- domain
    - Token
        - Redis에 (회원id, 액세스 토큰, 리프레시 토큰)을 저장
- dto
    - GoogleResponse
        - OAuth2Response를 구현해 구글에서 발급받은 인증코드를 토대로 유저의 정보 (이름, 이메일, 프로필 이미지 등)을 받아서 저장
    - KakaoResponse
        - OAuth2Response를 구현해 카카오에서 발급받은 인증코드를 토대로 유저의 정보 (이름, 이메일, 프로필 이미지 등)을 받아서 저장
    - OAuth2Response (Interface)
        - CustomOAuth2UserService에서 인증된 OAuth2User를 토대로 응답값을 저장
    - TokenResDto
        - 토큰 재발급 시 컨트롤러로 전달할 때 사용하는 Dto
            - accessToken
            - refreshToken
- filter
    - JwtTokenFilter
        - Spring Security Filter Chain에 등록되며, 클라이언트 → 백엔드 서버로 보내는 모든 요청이 Controller에 도달하기 직전 사용됨
        - 헤더에서 토큰 읽음 → 토큰 유효성 검증 → 유효 시 인증 객체 설정 → 다음 필터 진행
- handler
    - OAuth2SuccessHandler
        - OAuth 2.0 로그인 플로우에서 인증이 최종적으로 성공한 직후에 호출됨
        - JWT 토큰 발급 & 클라이언트에게 전달하는 인증 성공 핸들러
        - JwtTokenFilter에서 authentication 저장되면 이 정보를 토대로 액세스 토큰, 리프레시 토큰 발급 (JwtTokenProvider를 통해) 후 Redis에 저장
        - 액세스 토큰 (임시 쿠키), 리프레시 토큰을 쿠키에 담아서 프론트 페이지로 리다이렉트 진행
- provider
    - JwtTokenProvider
        - JWT 생성 & 관리하는 유틸리티 클래스
        - 인증된 사용자 신원 증명 & 인가 수행하는데 사용되는 액세스 토큰, 리프레시 토큰 생성
- repository
    - TokenRepository
- service
    - AuthService
        - 로그아웃, 토큰 저장, 토큰 재발급 비즈니스 로직 수행하는 서비스 코드
    - CustomOAuth2UserService
        - 소셜 로그인 인증 성공 후 실제 회원가입 or 로그인 처리하는 코드
        - loadUser()
            - 기존에 가입된 회원 아니면 DB에 저장
            - 이후, memberDto에 회원 정보 담아서 CustomUserDetails (OAuth2User) 리턴
            - 이후 `OAuth2SuccessHandler`로 전달됨

### common

- domain
    - BaseTimeEntity
- exception
    - ApiControllerAdvice
    - InvalidTokenException
        - 토큰 관련 Custom Exception
- util
    - CookieUtil
        - 쿠키 생성, 조회, 삭제하는 유틸리티 클랳스

### config

- SecurityConfig
    - 스프링 시큐리티를 위한 config 파일

# 전체 구조

### 소셜 인증 및 인가 코드 획득 (클라이언트 → 서버)

1. **인증 시작**
- 프론트엔드에서 구글 / 카카오 로그인 버튼 클릭
- 백엔드 소셜 로그인 엔드포인트로 접근

1. **코드 발급 (SecurityConfig)**
- FilterChain 적용
- Spring Security가 구글 / 카카오로부터 인가 코드를 redirect-uri로 전달 받음

### 사용자 처리 및 JWT 토큰 생성 (백엔드)

1. **사용자 정보 로드 & 인증 객체 생성 (CustomOAuth2UserService)**
- 발급 받은 인가 코드를 이용해 구글 / 카카오로부터 사용자 정보 가져옴
- DB에 이미 가입된 회원인지 조회 후 회원 가입 진행
- 인증 객체 (CustomUserDetails) 생성

1. **성공 핸들러 호출 (OAuth2SuccessHandler) & JwtToken 발급**
- 인증 객체 (CustomUserDetails)를 받아 AccessToken, RefreshToken 생성
- Redis에 (회원 ID, AccessToken, RefreshToken) 저장

### 토큰 전달 및 리다이렉트 (서버 → 클라이언트)

1. **AccessToken & RefreshToken 전달 (OAuth2SuccessHandler)**
- AccessToken (쿠키)
- RefreshToken (쿠키)
- 에 담아서 sendRedirect()로 프론트엔드 URL로 리다이렉트

1. **클라이언트 저장**
- 프론트 JS에서 쿠키에서 AccessToken 읽어 LocalStorage 저장

### 로그인 완료 후 API 접근 (JWT 인증 과정)

로그인 완료 후, 클라이언트가 AP를 요청할 때마다 발생하는 과정

1. **요청 발송 (프론트)**
- 클라이언트가 Local Storage의 AccessToken을 Authorization 헤더에 담아 API 요청 (RefreshToken은 HttpOnly 쿠키로 자동 전송)

1. **필터 작동 (JwtTokenFilter)**
- SecurityConfig에 등록된 JwtTokenFilter 가장 먼저 거침

1. **토큰 추출 및 검증 (JwtTokenFilter & JwtTokenProvider)**
- JwtTokenFilter에서 JwtTokenProvider를 사용해 헤더에서 토큰 추출 & 토큰 검증

1. **인증 객체 설정  (JwtTokenFilter & JwtTokenProvider)**
- JwtTokenFilter에서 JwtTokenProvider 사용해 인증 객체 생성 & SecurityContextHolder에 설정

1. **API 접근 (@AuthenticationPrincipal CustomUserDetails user)**
- 컨트롤러는 SecurityContext의 인증 정보 사용해 다른 로직 수행

# 주요 코드 설명

### SecurityConfig

Spring Security를 위한 Config 파일

- `SecurityFilterChain myFilter()`
- `CorsConfigurationSource configurationSource()`

---

### JwtTokenFilter

Spring Security Filter Chain에 등록되며, 클라이언트 → 백엔드 서버로 보내는 모든 요청이 Controller에 도달하기 직전 사용됨

- `doFilterInternal()`
- `setAuthentication(String jwtToken)`

---

### JwtTokenProvider

JWT 생성 & 관리하는 유틸리티 클래스

인증된 사용자 신원 증명 & 인가 수행하는데 사용되는 액세스 토큰, 리프레시 토큰 생성

- `String createAccessToken(Authentication authentication)`
- `String createRefreshToken(Authentication authentication)`
- `Authentication getAuthentication(String token)` : 토큰에서 인증 정보 추출
- `String resolveToken(HttpServletRequest request)` : Request Header에서 토큰 추출
- `boolean validateToken(String token)`  : 토큰 검증
- `Claims parseClaims(String token)`  : 토큰 파싱

---

### CustomOAuth2UserService

SecurityConfig에서 로그인 성공 이후 사용자 정보 가져오는 서비스

- `OAuth2User loadUser(OAuth2UserRequest userRequest)`
    - Resource Server에서 프로바이더 별 유저 정보 받아온 후 회원 가입 및 인증객체 리턴

---

### CustomUserDetails

로그인된 사용자의 정보 저장

- `private final MemberDto memberDto;`

---

### OAuth2Response

로그인 응답값 공통 인터페이스 ⇒ `GoogleResponse`, `KakaoResponse`에서 구현해서 사용

---

### Oauth2SuccessHandler

로그인 성공적으로 끝난 후 호출되는 Handler

- `void OnAuthenticationSuccess(HttpServletRequest request, HttpServletResponse response, Authentication authentication)`
    - 액세스, 리프레시 토큰 발급 후 Redis 저장
    - 프론트로 리다이렉트

---

### CookieUtil

쿠키 관련 Util 클래스

- `String resolveCookie(HttpServletRequest request, String name)`
- `ResponseCookie createCookie(String key, String token, Boolean httpOnly, int maxAgeMinutes)`
- `ResponseCookie deleteCookie(String key, Boolean httpOnly)`

---

### AuthService

로그아웃, 토큰 저장, 토큰 재발급 비즈니스 로직

- `void logOut(Long memberId)`
- `TokenResDto saveToken(Long memberId, String accessToken, String refreshToken)`
- `TokenResDto reissueToken(String refreshToken)`

---

### InvalidTokenException

토큰 관련 CustomException

- K6테스트할 때 CustomException 발생시켜 리턴 코드 확인하기 위해 추가

# 고민했던 점

## OAuth2.0 책임 분배 : 프론트, 백엔드, 프론트-백엔드

### 프론트에서만 구현

백엔드 서버 없이 프론트에서 직접 인가 서버와 통신해 토큰 발급 & 관리

- 프론트에서 인가 코드 발급 받아 accessToken 획득 후 localStorage에 저장
- **장점**
    - 구현 간단함
- **단점**
    - 보안 취약성 증가 (accessToken이 브라우저에 노출)
    - 프론트 측에서 보낸 유저 정보의 진위 따지는 게 중요함
    - 토큰 관리 어려움
    - 리프레시 토큰 사용 제한

### 프론트 - 백엔드 나눠서 구현

프론트는 UX 담당, 백엔드는 보안 & 인증 처리 담당

- 프론트에서 로그인 시도 해 인가 코드 받음
- 인가 코드 백엔드로 전달
- 백엔드가 인가 서버와 통신해 액세스 토큰 가져옴
- 백엔드는 토큰 발급 받아 프론트로 전달
- **장점**
    - 액세스 토큰이 서버에만 존재
    - 리프레시 토큰 안전하게 보관 가능
- **단점**
    - 프론트-백엔드 통신 설계 필요
    - 최초 로그인 시 리다이렉트 처리 복잡

### 백엔드에서만 구현

프론트에서는 로그인 결과만 수신하고 백엔드로 리다이렉트

- 프론트
    - 로그인 요청 & 로그인 결과만 수신
- 백엔드
    - OAuth 인가 요청
    - 인가 코드 수신
    - 토큰 발급
    - 사용자 정보 조회
    - JWT 발급
- **장점**
    - 강력한 보안

실무에서는 백엔드에서만 구현해 보안을 중점으로 개발해서 이 방법으로 채택!

## AccessToken, RefreshToken의 전달 방식

- 나는 최초 로그인 시
    - AccessToken (쿠키)
    - RefreshToken (쿠키)

- 토큰 재발급 시
    - AccessToken(헤더)
    - RefreshToken(쿠키)

로그인 성공 (successHandler)에서는 왜 accessToken을 헤더에 보내면 프론트에서 헤더를 읽을 수 없는가??

- 프론트에서 요청한 게 아니라 백엔드에서 리다이렉트로 프론트로 전달하는 거라 프론트 코드가 응답 객체를 잡을 기회 자체가 없기 때문!

근데 현재는 프론트에서 localStorage에 accessToken을 저장하고 쓰는데 보안적으로 권장되지 않는다고 함

따라서, accessToken도 secure, httpOnly 쿠키에 저장해놓고 사용한다고 함?!

- 단점
    - csrf 방어가 필요함
    - 프론트가 토큰 만료 여부를 직접 모름

프론트 메모리 (전역 변수)에 저장하는 방법도 있음

- 장점
    - XSS 공격에 강함
    - CSRF 걱정 없음
- 단점
    - 새로고침하면 로그아웃됨
        - 리프레시 토큰 기준으로 재발급 필요함
    - 초기 로딩 시 토큰 복구 과정 필요함
        - 앱 시작 시 토큰 재발급 API 자동 호출 후 다시 메모리에 저장

![스크린샷 2025-12-15 오전 12.51.58.png](Wiki/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-12-15_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.51.58.png)

## 배포 환경에서 겪었던 문제

액세스, 리프레시 토큰을 쿠키로 전달했지만 배포 환경에서 쿠키를 못 읽는 문제 발생함

**기존 쿠키 코드**

```java
public static void createCookie(HttpServletResponse res, String key, String token, int maxAgeMinutes) {
		int maxAgeSeconds = maxAgeMinutes * 60;
		
		Cookie cookie = new Cookie(key, token);
		cookie.setPath("/");
		cookie.setMaxAge(maxAgeSeconds);
		res.addCookie(cookie);
```

**변경된 쿠키 코드**

```java
private static final String COOKIE_DOMAIN = ".urecastudycafe.store";

public static ResponseCookie createCookie(String key, String token, Boolean httpOnly, int maxAgeMinutes) {
		long maxAgeSeconds = maxAgeMinutes * 60L;
		return ResponseCookie.from(key, token)
				.path("/")
				.domain(COOKIE_DOMAIN)
				.secure(true)
				.httpOnly(httpOnly)
				.sameSite("None")
				.maxAge(maxAgeSeconds)
				.build();
	}
```

프론트 주소 : https://urecastudycafe.store

백엔드 주소 : https://api.urecastudycafe.store

프론트 - 백엔드 주소가 달라서 `.sameSite(”None”)` 특성이 필요했음

근데 `Cookie`에는 없어서 `ResponseCookie` 로 바꿈

`.secure(true)` 

- 로컬 → 배포로 바뀌며 http → https로 바뀜

`.httpOnly(boolean)` 

- 액세스 토큰 localStorage 저장 → httpOnly(false)
- 리프레시 토큰 직접 값 사용 X → httpOnly(true)

`.domain(COOKIE_DOMAIN)` 

- 쿠키가 유효한 서브 도메인 설정

# 느낀 점

나는 OAuth 2.0 로그인해서 모두 공통적으로 사용하는 정답인 방식이 있는 줄 알았음

그러나, 여러 사람들의 코드를 보며 정답 없이 개발 방식이 천차만별로 다른 것을 보았다.

따라서, 지금의 나의 코드가 정답인지는 모르지만, 리팩토링과 계속 공부를 해가면서 실무 관점에서 어떻게 사용되는지에 중점을 둬서 Spring Security, Jwt, OAuth 로그인을 완성해 나가려고 한다.