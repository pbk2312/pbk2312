<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img src="./assets/banner-light.svg" width="100%" alt="박유한, 백엔드 개발자. 원인을 끝까지 파악하고, 서비스를 멈추지 않고 고칩니다">
</picture>
</p>

아름다운가게 [나눔플랫폼](https://share.beautifulstore.org)의 백엔드를 Go 로 개발하고 운영합니다.
느린 조회를 로그와 실행 계획으로 추적해 고치는 일을 가장 많이 합니다.

[Email](mailto:parkyuhan0525@gmail.com) · [Velog](https://velog.io/@pbk2312)

## 하는 일

**아름다운가게** 플랫폼사업팀 백엔드 개발자 · 2026.01 ~ 재직 중

| 개선한 것 | 한 일 | 결과 |
|---|---|---|
| 어드민 기부 조회 | 요청마다 수백만 행을 집계하던 조인 제거 | p50 수십 초 → **8~16ms** |
| 매장소식 목록 | 조회된 10건만 집계하도록 쿼리 변경 | 5.27초 → **4.4ms** |
| 회원 이력 조회 | 조회가 몰리던 컬럼에 인덱스 추가 | p50 1.2초 → **7~8ms** |
| 본인인증 처리 | 누락된 유니크 인덱스를 찾아 전체 스캔 제거 | p50 1.5초 → **127ms** |
| 캠페인 목록 이미지 | S3 이벤트와 Lambda 로 WebP 자동 변환 | 3.21MB → **270KB** |

그 밖에 한 일

- 개인정보 암호화 방식을 서비스 중단 없이 전환
- 도메인 경계를 어기면 CI 가 실패하도록 정적 분석 테스트와 린트 규칙 도입
- HashiCorp Vault 구축, Grafana 기반 DB 알림 구축

## 기술

- **실무**: Go, Echo, xorm, GORM, MySQL, Redis
- **인프라**: AWS (EKS, RDS, S3, Lambda, SQS, CloudFront), Docker, Kubernetes, Helm, Vault, GitLab CI, Grafana
- **개인·팀 프로젝트**: Kotlin, Java, Spring Boot, JPA

## 프로젝트

**[ieum](https://github.com/pbk2312/ieum)** · 개발 중<br>
모임, 장소, 코스 서비스 백엔드. 서비스별로 DB 를 나누고, 헥사고날 의존 방향을 ArchUnit 으로 검사합니다.<br>
<sub>Kotlin, Spring Boot 4, MySQL</sub>

**[DevTalk](https://github.com/pbk2312/orgTalk)**<br>
GitHub 계정 기반 실시간 채팅. Redis Pub/Sub 으로 여러 채팅 서버의 메시지를 동기화합니다.<br>
<sub>Java, Spring Boot, MySQL, MongoDB, Redis</sub>

**[Deal4U](https://github.com/pbk2312/WEB5_7_4Please_BE)** · 팀 프로젝트<br>
실시간 입찰 중고 경매 플랫폼. 프로그래머스 백엔드 데브코스 최종 프로젝트입니다.<br>
<sub>Java, Spring Boot, MySQL</sub>
