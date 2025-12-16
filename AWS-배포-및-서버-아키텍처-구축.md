
아키텍처 다이어그램: (Frontend(Vercel) ↔ Nginx(EC2) ↔ Spring Boot ↔ DB 구조)

# 2. 인프라 구축 (Infrastructure)
프로젝트의 안정적인 운영과 배포를 위해 AWS 클라우드 환경을 기반으로 인프라를 구축했습니다. Spring Boot 백엔드와 Kafka 미들웨어, Nginx 웹 서버를 단일 EC2 인스턴스에 통합하여 관리 효율성을 높였습니다.
## 2-1. AWS EC2 인스턴스 생성 및 세팅
### 1) 인스턴스 사양 및 OS
- 인스턴스 이름: ureca-group1-server
- OS: Amazon Linux 2023
- 인스턴스 유형: t3.medium (vCPU 2, RAM 4GB)
선정 이유: Java 기반의 Spring Boot 애플리케이션과 Kafka, Redis 등 메모리 사용량이 높은 미들웨어를 안정적으로 구동하기 위해 최소 4GB 메모리가 확보된 유형을 선택했습니다.
### 2) 네트워크 및 IP 설정
- 탄력적 IP (Elastic IP): 할당 완료
설정 이유: EC2 인스턴스 재부팅 시 퍼블릭 IP가 변경되어 도메인 연결이 끊기는 것을 방지하기 위해, 고정 IP를 할당하여 영구적인 접근 경로를 확보했습니다.

### 3) 보안 그룹 (Security Group) 설정
외부에서의 무분별한 접근을 막고 필요한 포트만 개방했습니다.

- TCP 80 (HTTP)
접속 허용: 0.0.0.0/0 (전체 허용)
설명: Nginx 웹 서버 (사용자 접속 진입점)

- TCP 443 (HTTPS)
접속 허용: 0.0.0.0/0 (전체 허용)
설명: SSL 보안 통신 (보안 접속 필수 포트)

- TCP 22 (SSH)
접속 허용: 내 IP / 팀원 IP (특정 IP만 허용)
설명: 서버 관리자 원격 접속용

- TCP 8080
접속 허용: 0.0.0.0/0 (전체 허용)
설명: Spring Boot API (개발 및 테스트 목적)

## 2-2. 도메인 및 네트워크 설정
사용자가 기억하기 쉬운 도메인 주소를 제공하고, 프론트엔드와 백엔드 서비스를 논리적으로 분리하기 위해 Route 53을 구성했습니다.
### 1) Route 53 호스팅 영역 구성
- 도메인 구입처: 가비아 (Gabia)
- DNS 관리: AWS Route 53 (네임서버 연동 완료)
레코드 등록 (A Record): urecastudycafe.store 및 api.urecastudycafe.store

### 2) 레코드(Record) 등록 현황
하나의 탄력적 IP를 바라보되, 서브도메인을 활용하여 서비스 목적을 분리했습니다.
- urecastudycafe.store
유형: A 레코드
값: [EC2 탄력적 IP]
역할: Frontend 메인 웹 서비스 접근 주소

- api.urecastudycafe.store
유형: A 레코드
값: [EC2 탄력적 IP]
역할: Backend API (클라이언트가 데이터를 요청하는 API 서버 주소)

# 3. 서버 환경 구성 (Server Environment)
안정적인 애플리케이션 구동을 위해 OS 레벨의 필수 패키지를 설치하고, 메모리 부족 방지 및 웹 서버 보안 환경을 구축했습니다.
## 3-1. 필수 패키지 설치 및 시스템 설정
### 1) JDK 17 설치 (Java Development Kit)
Spring Boot 3.x 버전 구동을 위해 Amazon Corretto 17을 설치했습니다.
설치 패키지: java-17-amazon-corretto
환경 변수: 시스템 전역에서 java 명령어를 사용할 수 있도록 설정.

### 2) Git 설치 및 리포지토리 연동
소스 코드 버전 관리를 위해 Git을 설치하고, GitHub 리포지토리와 연동하여 배포 기반을 마련했습니다.
사용 목적: git pull을 통한 최신 코드 배포 및 버전 관리.

### 3) Swap 메모리 설정 (안정성 확보)
EC2 인스턴스의 물리적 RAM 부족 시, 디스크의 일부를 가상 메모리(RAM)처럼 사용하도록 Swap 파일을 생성했습니다.
설정 크기: 2GB (물리 메모리 부족 시 OOM Killer에 의해 프로세스가 강제 종료되는 현상 방지)
구성 파일: /swapfile 생성 및 /etc/fstab 등록을 통해 재부팅 후에도 유지되도록 설정.

## 3-2. 웹 서버(Nginx) 구축
클라이언트의 요청을 가장 먼저 받아 백엔드로 전달하는 **웹 서버(Web Server)**이자 **리버스 프록시(Reverse Proxy)**로 Nginx를 채택했습니다.
### 1) Nginx 설치 및 라이프사이클 관리
설치: Amazon Linux 2023 기본 패키지 매니저(dnf) 사용.
서비스 등록: systemctl enable nginx를 통해 서버 재부팅 시 자동 실행되도록 설정.

### 2) 리버스 프록시 (Reverse Proxy) 설정
사용자가 내부 포트(8080)를 알 필요 없이, 도메인(80, 443)으로 접속하면 Nginx가 이를 백엔드로 전달합니다.
설정 파일: /etc/nginx/nginx.conf 또는 /etc/nginx/conf.d/default.conf
주요 설정 내용:proxy_pass: 들어온 요청을 http://localhost:8080으로 전달.
proxy_set_header: 클라이언트의 실제 IP(X-Forwarded-For)와 프로토콜 정보를 백엔드에 그대로 전달 (헤더 유실 방지).
### 3) SSL/TLS 인증서 적용 (HTTPS 보안)
Certbot과 Let's Encrypt를 사용하여 무료 SSL 인증서를 발급받고 자동 갱신을 설정했습니다.
보안 효과: 클라이언트와 서버 간 통신 암호화 (패킷 감청 방지).
자동 리다이렉트: http:// (80 포트)로 접속하더라도 자동으로 https:// (443 포트)로 전환되도록 Nginx 설정을 업데이트했습니다.

# 4. 배포 시스템 및 CI/CD (Deployment Pipeline)
## 4-1. 배포 프로세스 및 권한 설계
설계 흐름: GitHub Push → GitHub Actions 빌드 → S3에 아티팩트(.zip) 업로드 → CodeDeploy가 EC2에 배포

권한 설정 (IAM):
- EC2 Role: S3 접근 권한 및 CodeDeploy 에이전트 구동 권한 부여.
- CodeDeploy Role: EC2 인스턴스에 접근하여 배포를 수행할 수 있는 권한 부여.

구성 파일 작성:
- appspec.yml: 배포 단계별(BeforeInstall, ApplicationStart 등) 실행 순서 정의.
- deploy.sh: 프로세스 종료 및 재시작 스크립트 작성.

## 4-2. 최종 배포 프로세스 (Current Workflow)
현재는 안정적인 서비스 운영을 위해 **"Git Pull → Clean Build → 프로세스 강제 종료 → 백그라운드 실행"**의 4단계를 수행하는 스크립트 방식으로 배포하고 있습니다.

배포 방식: 쉘 스크립트 및 Linux 명령어 활용

상세 단계:
- 코드 동기화: git pull을 통해 원격 저장소의 최신 변경 사항 반영.
- 클린 빌드: ./gradlew clean build -x test로 기존 빌드 아티팩트 제거 후 재생성.
- 프로세스 정리: fuser -k 8080/tcp 및 kill -9 명령어로 기존 프로세스를 확실하게 종료 (포트 충돌 방지).
- 백그라운드 실행: nohup java -jar ... & 명령어로 세션이 끊겨도 서버가 유지되도록 구동.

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