# ToyChatting

- 초기 개발 기간 : 2024.11.01 ~ 2024.11.25
- 보안 · 동시성 · 성능 고도화 및 AWS 배포 : 2026.11 ~ 2026.12

## 📢 Introduction

소규모 그룹 간의 원활한 소통과 협업을 지원하는 실시간 채팅 웹사이트입니다. 사용자들은 **공개 채팅방**과 **초대 코드**를 통해 참여할 수 있는 **비공개 채팅방** 중에서 선택할 수 있습니다. 초기 기능 구현 이후 **STOMP 인가 검증, 비관적 락 기반 동시성 제어, 쿼리 N+1 제거 및 커서 페이지네이션, AWS 기반 빌드·실행 분리 자동 배포** 중심으로 백엔드 안정성과 운영 구조를 고도화했습니다.

### 🔧 주요 백엔드 개선 내역 (2026.11 ~ 2026.12)
- **접근 제어 & 보안**: 비공개 방 일반 입장 차단, STOMP `CONNECT`/`SUBSCRIBE`/`SEND` 및 아웃바운드 메시지 멤버십 재검증, `JWT_SECRET` 환경 변수 외부화, `SecureRandom` 초대 코드 발급 및 입장 요청 속도 제한, 로그 내 민감 본문 제거
- **정합성 & 동시성**: 일반/초대 코드 입장 경로 모두 방 행 비관적 쓰기 락(`PESSIMISTIC_WRITE`) + `READ_COMMITTED` 트랜잭션 적용, 채팅방 생성 트랜잭션 원자성 및 회원탈퇴 FK 삭제 순서 보장, 메시지 수정 DB 커밋 후(`AFTER_COMMIT`) WebSocket 브로드캐스트
- **조회 성능 & 예외 처리**: 요약 DTO 프로젝션·`GROUP BY` 집계(1단계 100건 기준 공개 방 `240→2`, 내 방 `119→2`, 메시지 `19→4`) 및 채팅방 목록 오프셋 `Slice`(공개 방 4회·내 방 3회 고정)·메시지 ID 커서 `Slice` 페이지네이션 분리, Bean Validation 및 MVC/STOMP 예외 처리·세션 오류 격리
- **CI/CD & 운영 인프라**: CI(`ci.yml`) JUnit 테스트·프론트엔드 병렬 검증, `deploy.yml` 기반 Private ECR 커밋 SHA 이미지 푸시 및 AWS SSM 무SSH 배포, SSM Parameter Store(`SecureString`) 비밀값 자동 주입, HTTP `80` 단독 개방·비공개 RDS 격리, Actuator 헬스체크(`--wait`) 및 CloudWatch Logs 중앙 수집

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

> 단일 인스턴스 환경에서 `SimpleBroker` 기반으로 동작하며, 운영 도메인 적용 시 HTTPS/WSS 및 허용 Origin 제한을, 다중 인스턴스 확장 시 외부 STOMP 브로커(RabbitMQ) 또는 Redis Pub/Sub 팬아웃 구조 전환을 고려한 구성입니다.   
> GitHub Actions `ci.yml`에서 백엔드 JUnit 테스트·빌드와 프론트엔드 빌드를 병렬 검증하고, `deploy.yml`이 검증 통과 후 Private ECR로 커밋 SHA 이미지를 푸시합니다. EC2(`t3.small`)는 AWS SSM Run Command로 Parameter Store 비밀값을 `.env.prod`에 주입한 뒤 이미지를 `pull`해 헬스체크(`--wait`)까지 확인하며, 컨테이너 로그는 CloudWatch Logs(`/toychatting/prod`)로 수집합니다. (AWS EC2·비공개 RDS·ECR·SSM·CloudWatch 자동 배포 및 실시간 채팅 흐름 검증 후 비용·보안 관리를 위해 클라우드 리소스와 접근 키를 정리했습니다.)

<hr>

## 🛠 Tech stack

분야| 사용 기술|
:--------:|:------------------------------:|
**Backend** | <img src="https://img.shields.io/badge/SpringBoot-6DB33F?style=for-the-badge&logo=Spring&logoColor=white"> <img src="https://img.shields.io/badge/Spring%20Security-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white"> <br> <img src="https://img.shields.io/badge/Spring%20WebSocket-6DB33F?style=for-the-badge&logo=spring&logoColor=white"> <img src="https://img.shields.io/badge/mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
**Frontend** | <img src="https://img.shields.io/badge/react-61DAFB?style=for-the-badge&logo=react&logoColor=black"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=TypeScript&logoColor=white"/> <img src="https://img.shields.io/badge/WebSocket%20API-FF6600?style=for-the-badge">
**DevOps** | <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"> <img src="https://img.shields.io/badge/githubactions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/> <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=black"> <br> <img src="https://img.shields.io/badge/Amazon_EC2-FF9900?style=for-the-badge&logo=Amazon-EC2&logoColor=black"> <img src="https://img.shields.io/badge/Amazon_RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_ECR-FF9900?style=for-the-badge&logoColor=white"> <img src="https://img.shields.io/badge/AWS_SSM-FF4F8B?style=for-the-badge&logoColor=white"> <img src="https://img.shields.io/badge/Amazon_CloudWatch-FF4F8B?style=for-the-badge&logo=amazoncloudwatch&logoColor=white">
**Testing** | <img src="https://img.shields.io/badge/-JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white"/> <img src="https://img.shields.io/badge/Mockito-FF9900?style=for-the-badge"> <img src="https://img.shields.io/badge/-k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white"/> <img src="https://img.shields.io/badge/-ZAP-00549E?style=for-the-badge&logo=zap&logoColor=white"/>
**etc** | <img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=Notion&logoColor=white"/> <img src="https://img.shields.io/badge/postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white"/>

<hr>

## 💾 ERD

<img width="1200" src=".github/assets/erd.PNG">

<hr>

## 📚 API 요약

### REST API

| Method | Endpoint | 설명 | 권한 |
| --- | --- | --- | --- |
| `POST` | `/api/register` | 회원가입 | Public |
| `POST` | `/api/login` | 로그인 (JWT 발급) | Public |
| `DELETE` | `/api/delete` | 회원 탈퇴 (소유 방 잔존 시 거부) | JWT |
| `POST` | `/api/chatrooms` | 채팅방 생성 (공개 / 비공개) | JWT |
| `POST` | `/api/chatrooms/join` | 공개 채팅방 참여 | JWT |
| `GET` | `/api/chatrooms?page=0&size=20` | 공개 채팅방 목록 조회 (오프셋 Slice) | JWT |
| `GET` | `/api/chatrooms/lists?page=0&size=20` | 참여 중인 채팅방 목록 조회 (오프셋 Slice) | JWT |
| `GET` | `/api/chatrooms/{chatroom_id}/members` | 채팅방 참여 멤버 목록 조회 | JWT (방 멤버) |
| `DELETE` | `/api/chatrooms/{chatroom_id}/delete` | 채팅방 퇴장 / 생성자 방 삭제 | JWT |
| `POST` | `/api/invite/create` | 초대코드 발급 (8자리 · 1시간 유효) | JWT (방 생성자) |
| `POST` | `/api/invite/join` | 초대코드로 비공개 방 참여 (1분 10회 제한) | JWT |
| `GET` | `/api/messages/{chatroom_id}?beforeId={id}&size=20` | 채팅방 메시지 이력 조회 (ID 커서 Slice) | JWT (방 멤버) |
| `PUT` | `/api/messages/{chatroom_id}/{message_id}` | 메시지 수정 (커밋 후 실시간 전파) | JWT (방 멤버 · 작성자) |
| `GET` | `/actuator/health` | 운영 헬스체크 (상세 정보 미노출) | Public |

### WebSocket / STOMP

| Command | Destination / Endpoint | 설명 | 권한 |
| --- | --- | --- | --- |
| `WS` | `/ws` | WebSocket 연결 엔드포인트 (`CONNECT` 헤더 JWT 인증) | JWT (`CONNECT` 헤더) |
| `SUBSCRIBE` | `/topic/public/{chatroom_id}` | 채팅방 실시간 메시지 구독 (인·아웃바운드 멤버십 검증) | JWT (방 멤버) |
| `SEND` | `/app/chat.sendMessage/{chatroom_id}` | 실시간 메시지 전송 (작성자 서버 고정) | JWT (방 멤버) |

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

# .env.prod (Production - 배포 시 AWS SSM Parameter Store에서 자동 생성)
AWS_REGION=
ECR_REGISTRY=
IMAGE_TAG=
SPRING_DATASOURCE_URL=
SPRING_DATASOURCE_USERNAME=
SPRING_DATASOURCE_PASSWORD=

# 공통 (Base64 디코딩 기준 32바이트 이상)
JWT_SECRET=
```

### Run Docker

- Local Development
  ```
  docker compose up --build
  ```

- Production (Private ECR 이미지 pull 후 헬스체크 대기 기동)
  ```
  docker compose --env-file .env.prod -f docker-compose.prod.yml pull
  docker compose --env-file .env.prod -f docker-compose.prod.yml up -d --wait
  ```

- Testing
  ```
  docker compose -f docker-compose.test.yml up --build
  ```
