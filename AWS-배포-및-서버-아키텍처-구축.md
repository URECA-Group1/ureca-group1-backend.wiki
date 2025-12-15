
아키텍처 다이어그램: (Frontend(Vercel) ↔ Nginx(EC2) ↔ Spring Boot ↔ DB 구조)

# 2. 인프라 구축 (Infrastructure)
2-1. AWS EC2 인스턴스 생성 및 세팅
인스턴스 유형 선택 (t3.medium) 및 OS 선택 (Amazon Linux 2023)

탄력적 IP (Elastic IP) 할당 및 연결 (고정 IP 확보)

보안 그룹 (Security Group) 설정

인바운드 규칙: 80(HTTP), 443(HTTPS), 22(SSH), 8080(Spring Boot), 3000(React)

## 2-2. 도메인 및 네트워크 설정
Route 53 도메인 구입 및 호스팅 영역 설정

레코드 등록 (A Record): urecastudycafe.store 및 api.urecastudycafe.store

서브도메인 전략: 프론트엔드와 백엔드(api) 분리

# 3. 서버 환경 구성 (Server Environment)
## 3-1. 필수 패키지 설치
JDK 17 설치 (amazon-corretto-17)

Git 설치 및 리포지토리 설정

Swap 메모리 설정 (EC2 프리티어 램 부족 방지 - OOM Killer 예방)

## 3-2. 웹 서버(Nginx) 구축
Nginx 설치 및 기본 명령어 (systemctl start/enable/reload)

Reverse Proxy 설정: 80/443 포트 요청을 8080(Spring Boot)으로 전달

SSL/TLS 인증서 적용: Certbot(Let's Encrypt)을 이용한 HTTPS 적용

# 4. CI/CD 자동화 (AWS CodeDeploy)
## 4-1. 배포 프로세스 설계
GitHub Push → AWS S3 → CodeDeploy → EC2 배포 흐름

IAM 역할(Role) 생성 및 권한 부여 (EC2용, CodeDeploy용)

## 4-2. 배포 스크립트 작성
appspec.yml: 배포 단계별 실행 파일 지정

deploy.sh:

기존 프로세스 종료 (fuser -k or kill)

새 버전 빌드 및 실행 (nohup java -jar ...)

# 5. 백엔드 설정 (Spring Boot Configuration)
## 5-1. 프로덕션 환경 분리 (application-prod.yml)
DB 연결 정보, Redis 설정

OAuth2 리다이렉트 URI 설정: localhost가 아닌 실제 도메인(https://api...) 적용

## 5-2. CORS 설정 (Cross-Origin Resource Sharing)
SecurityConfig.java 설정: AllowedOrigins에 프론트엔드 도메인 추가

SuccessHandler 수정: 소셜 로그인 성공 후 리다이렉트 주소 변경

# 6. 트러블슈팅 (Troubleshooting & Lessons Learned) 
## 6-1. CORS 지옥 탈출기
문제: Nginx와 Spring Boot의 이중 설정으로 인한 Multiple Values 에러

해결: Nginx의 Access-Control-Allow-Origin 헤더 주석 처리 (#)

## 6-2. 소셜 로그인(OAuth2) 리다이렉트 문제
문제: 배포 후에도 localhost:3000으로 이동하거나 404 에러 발생

해결: application.yml 및 SuccessHandler 내 하드코딩된 주소를 실제 도메인으로 수정

## 6-3. 배포 반영이 안 되는 문제
문제: yml을 수정했으나 적용되지 않음

해결: 수정 후 반드시 빌드 (./gradlew build) 및 재시작 필요성 인지

## 6-4. 서버 프로세스 관리
nohup과 백그라운드 실행(&)의 이해

서버 종료 시 exit 명령어로 안전하게 로그아웃하기 (SIGHUP 방지)

# 7. 유지보수 및 모니터링 (Maintenance)
로그 확인하기: tail -f nohup.out (실시간 로그), /var/log/nginx/error.log (Nginx 에러)

프로세스 확인 및 종료: ps -ef | grep java, kill -9 [PID]

수동 재배포 명령어 모음