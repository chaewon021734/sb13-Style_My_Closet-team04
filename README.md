# 옷장을 부탁해 · Otboo

오늘 날씨에 맞춰 **내 옷장에 실제로 있는 옷**으로 코디를 추천받고 OOTD 피드로 공유하는 서비스입니다. 코드잇 스프린트 스프링 백엔드 13기 고급 프로젝트 4팀이 2026년 10월 20일부터 11월 30일까지 개발했습니다.

[발표 자료](https://drive.google.com/file/d/1vz6VGbITEdFaNBUI-vDjexgNr85QDFLu/view?usp=drive_link) · [시연 영상](https://drive.google.com/file/d/1dm7YOyjoM1rXf2jRNoA9sezP-NqIibmK/view?usp=drive_link) · [팀 저장소](https://github.com/chaewon021734/sb13-Style_My_Closet-team04)

**운영 상태** — 평가 기간에 사용한 [CloudFront 주소](https://d3doforc4s97rn.cloudfront.net/)는 비용 관리를 위해 서비스 운영을 종료했습니다. 구현 화면은 시연 영상에서 확인할 수 있습니다.

## 사용자 흐름과 담당 영역

| 영역 | 사용자가 할 수 있는 일 | 담당 |
|---|---|---|
| 인증·프로필 | 로그인, 임시 비밀번호 메일 복구, 위치·온도 민감도 설정, 관리자 권한 관리 | 장현서 |
| 의상·속성 | 속성을 정의하고 옷에 부여하며 사진을 등록·교체한다. 이미지 저장과 배포 인프라를 관리한다. | 최진희 |
| 날씨·추천 | 위치에 해당하는 예보를 조회하고 날씨·민감도·보유 의상을 반영한 코디를 추천받는다. | 강현구 |
| OOTD·소셜 | 코디를 게시하고 피드를 검색하거나 댓글·좋아요·팔로우로 반응한다. | 양성식 |
| 실시간 | 개인 알림을 SSE로 받고 STOMP 대화 채널에서 DM을 주고받는다. | 유채원 |

## 로컬 실행

JDK 17과 Docker Compose가 필요합니다. 저장소 루트에서 실행합니다. Gradle은 포함된 Wrapper를 사용합니다.

```bash
git clone https://github.com/chaewon021734/sb13-Style_My_Closet-team04.git
cd sb13-Style_My_Closet-team04
cp .env.example .env
```

`.env`에서 `DB_PASSWORD`를 로컬 전용 값으로 변경하고 `JWT_SECRET`에 충분히 긴 무작위 키(예: `openssl rand -hex 32` 출력)를 입력합니다. HTTP 로컬 환경에서 refresh 쿠키를 시험할 때는 `JWT_REFRESH_TOKEN_COOKIE_SECURE=false`를 사용합니다. 운영에서는 HTTPS와 Secure 쿠키를 사용했습니다. 실제 키와 비밀번호는 Git에 올리지 않습니다.

```bash
docker compose up -d postgres redis
docker compose ps
# PostgreSQL이 healthy가 되면 실행합니다.
bash ./gradlew bootRun
```

기본 dev 프로필은 루트의 .env를 읽습니다. PostgreSQL 16에는 Flyway가 스키마를 적용하고 로컬 Redis 8은 6379 포트를 사용합니다. 앱은 [localhost:8080](http://localhost:8080/)에서 열고 [readiness](http://localhost:8080/actuator/health/readiness)로 기동 상태를 확인합니다. 종료는 앱에서 Ctrl+C, 이어서 `docker compose stop`입니다.

| 기능 | 추가 설정 |
|---|---|
| 위치·날씨 | `KAKAO_REST_API_KEY`, `KMA_SERVICE_KEY`. 좌표·행정구역 변환은 [카카오 로컬 API의 좌표계·응답 필드](https://developers.kakao.com/docs/ko/local/dev-guide)를 기준으로 확인합니다. |
| 메일 복구 | `MAIL_USERNAME`, `MAIL_PASSWORD`. Gmail 사용 시 SMTP 앱 비밀번호를 사용합니다. 접수 응답과 실제 메일 수신은 각각 검증합니다. |
| 의상 이미지 | `OTBOO_CLOTHES_S3_BUCKET`, `OTBOO_AWS_REGION`, 브라우저가 접근할 `OTBOO_CLOTHES_IMAGE_PUBLIC_BASE_URL` 및 S3 접근 권한이 필요합니다. 로컬 호환 저장소는 `OTBOO_AWS_ENDPOINT`로 지정합니다. |

## 배포 당시 아키텍처

```mermaid
flowchart LR
  Browser[브라우저] --> Edge[앱 CloudFront · WAF] --> ALB
  ALB --> A[ECS Fargate A]
  ALB --> B[ECS Fargate B]
  A & B --> DB[(RDS PostgreSQL)]
  A & B <--> V[(ElastiCache Valkey)]
  A & B --> S3[(의상 이미지 S3)]
  Browser --> CDN[이미지 CloudFront] --> S3
```

- GitHub Actions가 OIDC로 AWS 배포 역할을 사용하고, 커밋 SHA로 식별한 ECR 이미지를 ECS 작업 정의에 반영했습니다. 최초 안정 개정은 3, 후속 개정 5에서는 두 AZ의 태스크와 ALB 대상 두 개의 Healthy를 확인했습니다. [릴리스 PR #64](https://github.com/chaewon021734/sb13-Style_My_Closet-team04/pull/64) · [배포 검증 #63](https://github.com/chaewon021734/sb13-Style_My_Closet-team04/issues/63)
- DM과 알림은 커밋 후 각각 `dm:messages`, `sse:notifications`에 발행합니다. 각 태스크는 자기 연결에만 전달합니다. 댓글 작성·상대 계정 SSE 수신·재조회 후 저장 유지까지 확인했습니다. 서로 다른 태스크로 연결됐다는 증적은 별도로 추적합니다. 서버 간 발행과 브라우저 수신을 구분하는 설계 비교 자료는 [우아한형제들 채팅 아키텍처](https://techblog.woowahan.com/5268/)입니다.
- 검색은 PostgreSQL·Spring Data JPA로 처리합니다. Kafka·Elasticsearch 스타터는 빌드 의존성에 있으나 위 운영 메시징·검색 경로에서는 사용하지 않습니다.

## 코드 탐색과 품질 검증

[도메인별 Java 코드](src/main/java/com/project/sb13ootbsteam04) · [DB 마이그레이션](src/main/resources/db/migration) · [테스트](src/test) · [CI/CD](.github/workflows) · [환경 예시](.env.example)

Docker 실행 상태에서 `bash ./gradlew clean test`로 테스트합니다. 통합 검증에는 Testcontainers가 포함됩니다. 운영 시연에서는 JPEG·PNG 등록, 이미지 교체 후 재조회, 미지원 AVIF의 HTTP 415 및 기존 이미지 보존을 확인했습니다. 이미지 첨부 시 발생한 WAF 403과 형식 검증 415의 원인·조치는 [배포 이슈 #28](https://github.com/chaewon021734/sb13-Style_My_Closet-team04/issues/28)에 기록했습니다.

## 협업 문서

[Jira 보드](https://zeta01873.atlassian.net/jira/core/projects/LSZM/board) · [프로젝트 문서 탭](https://zeta01873.atlassian.net/jira/core/projects/LSZM/pages) · [Confluence 팀 허브](https://zeta01873.atlassian.net/wiki/spaces/4/pages/622593) · [다중 인스턴스 운영 기록](https://zeta01873.atlassian.net/wiki/spaces/4/pages/12517387). 팀 문서에는 Atlassian 접근 권한이 필요할 수 있습니다.

## 기상청 단기예보 설정

`KMA_SERVICE_KEY`에는 공공데이터포털에서 발급된 **디코딩 서비스 키**를 설정한다.
애플리케이션이 쿼리 파라미터를 한 번만 인코딩하므로 `%2B`와 같은 인코딩 키를 입력하지 않는다.

단기예보 수집 배치는 기본적으로 KST 기준 발표 시각(02, 05, 08, 11, 14, 17, 20, 23시)의
20분 후에 실행된다. 운영 환경에서는 다음 환경 변수로 실행 여부와 일정을 조정할 수 있다.

- `WEATHER_BATCH_SCHEDULE_ENABLED`: 스케줄러 활성화 여부, 기본값 `true`
- `WEATHER_BATCH_SCHEDULE_CRON`: Spring cron 표현식, 기본값 `0 20 2,5,8,11,14,17,20,23 * * *`

스케줄 기준 시간대는 기상청 발표 기준인 `Asia/Seoul`로 고정한다. cron의 실행 시간은 단기예보 발표
시각과 같은 시간대로 유지해야 한다. 실행 중인 동일 Job이
있으면 다음 스케줄은 건너뛰며, 같은 발표 일시의 완료된 Job은 Spring Batch 실행 이력으로 중복 실행되지 않는다.
