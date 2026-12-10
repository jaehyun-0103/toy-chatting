# toy chatting

- 초기 개발 기간 : 2024.11.01 ~ 2024.11.25
- 보안 · 동시성 · 성능 고도화 : 2026.11.19 ~ 2026.11.20

## 📢 Introduction

소규모 그룹 간의 원활한 소통과 협업을 지원하는 실시간 채팅 웹사이트입니다. 사용자들은 **공개 채팅방**과 **초대 코드**를 통해 참여할 수 있는 **비공개 채팅방** 중에서 선택할 수 있습니다. 초기 기능 구현 이후 **STOMP 인가 검증, 비관적 락 기반 동시성 제어, 쿼리 N+1 제거 및 커서 페이지네이션** 중심으로 백엔드 안정성을 고도화했습니다.

### 🔧 주요 백엔드 개선 내역 (2026.11)
- **접근 제어 & 보안**: 비공개 방 일반 입장 차단, STOMP `CONNECT`/`SUBSCRIBE`/`SEND` 및 아웃바운드 메시지 멤버십 재검증, `JWT_SECRET` 환경 변수 외부화, `SecureRandom` 초대 코드 발급 및 입장 요청 속도 제한, 로그 내 민감 본문 제거
- **정합성 & 동시성**: 일반/초대 코드 입장 경로 모두 방 행 비관적 쓰기 락(`PESSIMISTIC_WRITE`) + `READ_COMMITTED` 트랜잭션 적용, 채팅방 생성 트랜잭션 원자성 및 회원탈퇴 FK 삭제 순서 보장, 메시지 수정 DB 커밋 후(`AFTER_COMMIT`) WebSocket 브로드캐스트
- **조회 성능 & 예외 처리**: 채팅방 목록 오프셋 페이지네이션 + 요약 DTO 프로젝션(N+1 제거), 메시지 커서 기반 페이지네이션, Bean Validation 및 MVC/STOMP 예외 처리·세션 오류 격리

<hr>

## 📖 DEMO

> 아래 시연 GIF는 초기 MVP 버전(2024.11) 기준으로 촬영되었으며, 이후 초대코드 8자리 확장 및 페이지네이션 UI가 반영되었습니다.

### 공개 채팅방 생성

<img width="1200" src=".github/assets/gif/chatList_public.gif">

### 비공개 채팅방 생성

<img width="1200" src=".github/assets/gif/chatList_private.gif">

### 초대코드 발급

<img width="1200" src=".github/assets/gif/inviteCode.gif">

### 초대코드 입력

<img width="1200" src=".github/assets/gif/inviteCode_input.gif">

### 메시지 전송

<img width="1200" src=".github/assets/gif/chatting_send.gif">

### 메시지 수정

<img width="1200" src=".github/assets/gif/chatting_edit.gif">

<hr>

## 💻 System Architecture

<img width="800" src=".github/assets/architecture.png">

> 단일 인스턴스 환경에서 `SimpleBroker` 기반으로 동작하며, 다중 인스턴스 확장 시 외부 메시지 브로커(Redis Pub/Sub 등) 및 허용 Origin 제한 적용을 고려한 구조입니다.  
> GitHub Actions CI에서 백엔드 Docker 이미지와 프론트엔드 빌드를 검증하고, 백엔드 JUnit 테스트는 로컬 Gradle 환경에서 실행합니다. CD 워크플로(`cd.yaml`)와 운영 Compose(`docker-compose.prod.yml`)는 AWS EC2·RDS 배포 환경을 기준으로 구성했습니다.

<hr>

## 🛠 Tech stack

분야| 사용 기술|
:--------:|:------------------------------:|
**Backend** | <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=Spring&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"> <br> <img src="https://img.shields.io/badge/Spring%20WebSocket-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
**Frontend** | <img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket%20API-FF6600?style=for-the-badge">
**DevOps** | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/githubactions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=black"> <br> <img src="https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=Amazon-EC2&logoColor=black"> <img src="https://img.shields.io/badge/Amazon_RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white">
**Testing** | <img src="https://img.shields.io/badge/-JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white"/> <img src="https://img.shields.io/badge/Mockito-FF9900?style=for-the-badge"> <img src="https://img.shields.io/badge/-k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white"/> <img src="https://img.shields.io/badge/-ZAP-00549E?style=for-the-badge&logo=zap&logoColor=white"/>
**etc** | <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/>

<hr>

## 💾 ERD

<img width="1200" src=".github/assets/erd.PNG">

<hr>

## 📚 API

<img width="600" src=".github/assets/api.PNG">

<hr>

## Testing

### K6

- **측정 범위**: 최대 10 VU 환경에서 `회원가입 → 로그인 → 회원탈퇴` HTTP 인증 흐름을 7분간 반복 테스트 (`k6/script.js`)
- **결과 요약**: 총 6,741 요청 100% 성공(실패율 0%), 평균 응답 50ms / p95 76.7ms / 처리량 약 16.03 req/s
- **참고**: 초기 개발 시점의 HTTP 인증 경로 기준 측정 결과이며, WebSocket 동시 접속 및 브로드캐스트 부하는 측정 범위에 포함되지 않았습니다.

<img width="600" src=".github/assets/k6.PNG">

### OWASP ZAP

- **측정 범위**: 초기 개발 시점 로컬 환경(`http://localhost`) 대상 OWASP ZAP 2.15.0 Automated Scan 수행
- **확인 결과**: 총 5건의 알림(CSP Wildcard / `unsafe-inline` 3건, Suspicious Comments, Modern Web Application)이 탐지되었으며, 인증이 필요한 API·WebSocket 구간은 자동 스캔 범위에 포함되지 않아 별도 인가 검증(`StompHandler`, Spring Security)으로 보완했습니다.

<img width="1200" src=".github/assets/owasp%20zap.PNG">

<hr>

## 🧐 How to start

### Clone Repository

```
git clone https://github.com/jaehyun-0103/toy-chatting
```

### Set up .env in toy-chatting folder

```
# .env (Local / Test)
MYSQL_ROOT_PASSWORD=
MYSQL_DATABASE=chatting
MYSQL_USER=
MYSQL_PASSWORD=

# .env (Production - docker-compose.prod.yml 사용 시)
MYSQL_URL=
MYSQL_USERNAME=
MYSQL_PASSWORD=

# 공통 (Base64 디코딩 기준 32바이트 이상)
JWT_SECRET=
```

### Run Docker

- Local Development
  ```
  docker-compose up --build
  ```

- Production
  ```
  docker-compose -f docker-compose.prod.yml up --build
  ```

- Testing
  ```
  docker-compose -f docker-compose.test.yml up --build
  ```
