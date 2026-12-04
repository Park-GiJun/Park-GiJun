<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png" />
  <img src="assets/banner-light.png" alt="서버 상자와 심박선이 이어진 그림" width="100%" />
</picture>

<div align="center">
  <h1>박기준</h1>
  <p>백엔드 개발자 · Kotlin · Spring Boot · MSA</p>
  <p>
    <a href="https://blog.gijun.net">블로그</a> ·
    <a href="mailto:tpgj98@naver.com">tpgj98@naver.com</a> ·
    <a href="https://wakatime.com/@018badd4-cf7b-462e-b4fa-4f2381a155a8"><img src="https://wakatime.com/badge/user/018badd4-cf7b-462e-b4fa-4f2381a155a8.svg" alt="WakaTime 누적 코딩 시간" align="center" /></a>
  </p>
</div>

아스템즈에서 백엔드를 만듭니다(2024.01 ~). 퇴근하고는 홈서버에 올린 개인 프로젝트를 굴립니다.
아래 카드는 그 홈서버가 작업 기록과 커밋을 모아 직접 그린 것이라 **지금 하고 있는 일**이 그대로 보입니다.

<img src="assets/desk.png" alt="미니 서버와 차트를 띄운 모니터가 놓인 책상 그림" width="100%" />

## 지금 진행 중

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/now.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/now.svg" alt="최근 7일 동안 작업한 프로젝트와 작업 시간" width="100%" />
</picture>

## 1년 커밋

GitHub 잔디에 잡히지 않는 비공개 · 개인 Git 서버 커밋까지 합친 달력입니다.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/calendar.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/calendar.svg" alt="최근 1년 커밋 달력" width="100%" />
</picture>

## 코딩 습관

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/habits.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/habits.svg" alt="최근 90일 커밋 수 · 언어 비중 · 커밋 종류 · 커밋 시간대" width="100%" />
</picture>

## 최근 글

<a href="https://blog.gijun.net/cards/go/1"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/post/1.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/post/1.svg" alt="가장 최근 블로그 글" width="100%" />
</picture></a>
<a href="https://blog.gijun.net/cards/go/2"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/post/2.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/post/2.svg" alt="두 번째로 최근 블로그 글" width="100%" />
</picture></a>
<a href="https://blog.gijun.net/cards/go/3"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://blog.gijun.net/cards/post/3.svg?theme=dark" />
  <img src="https://blog.gijun.net/cards/post/3.svg" alt="세 번째로 최근 블로그 글" width="100%" />
</picture></a>

글 전체는 [blog.gijun.net](https://blog.gijun.net) 에 있습니다.

## 프로젝트

| 프로젝트 | 무엇 | 기술 |
|---|---|---|
| [commerce-server](https://github.com/Park-GiJun/commerce-server) | 모의 커머스 MSA · Kafka 사가 | Kotlin · Spring Boot 4 · WebFlux · Exposed R2DBC · Kafka |
| lab-server | 홈서버 통합 대시보드 · 개인 MCP 서버 · 블로그 | Kotlin · WebFlux · Exposed R2DBC · Kotlin Multiplatform |
| homeserver-infra | 홈서버 공용 인프라 · CI · nginx 를 코드로 | Docker Compose · Jenkins · nginx |
| herdr-custom | Herdr 터미널 앱에 입힌 디자인 시스템 · mod | TypeScript |

### 지난 프로젝트

| 프로젝트 | 무엇 | 기술 |
|---|---|---|
| [trading-server](https://github.com/Park-GiJun/trading-server) | 매칭엔진이 가격을 만드는 가상 주식 거래소 | Kotlin · Spring Boot · Kafka |
| [fds-service](https://github.com/Park-GiJun/fds-service) | 결제 이상거래 탐지(FDS) MSA | Kotlin · Spring Boot · Kafka |
| [lol-event](https://github.com/Park-GiJun/lol-event) | LoL 내전 기록 수집 · 통계 | Kotlin · Rust |
| [wms-server](https://github.com/Park-GiJun/wms-server) | 가상 창고관리(WMS) 백엔드 | Kotlin · Spring Cloud · 헥사고날 + CQRS |
| [ticket-server](https://github.com/Park-GiJun/ticket-server) | 티켓 예매 서버 | Kotlin · Spring Cloud · 헥사고날 + CQRS |
| [kotlin-redis-like](https://github.com/Park-GiJun/kotlin-redis-like) | 밑바닥부터 만드는 인메모리 캐시 · 분산락 서버 | Kotlin · java.nio |

## 기술

| | |
|---|---|
| 언어 | Kotlin · Java · TypeScript |
| 백엔드 | Spring Boot · WebFlux · 코루틴 · Exposed · JPA |
| 데이터 | PostgreSQL · Oracle · MySQL · Redis · Kafka |
| 운영 | Docker · Jenkins · Grafana · Prometheus · Loki |

<sub>그림은 홈서버 옆 LLM 장비의 FLUX 로 그렸습니다 · 항해 플러스 백엔드 수료 · 카드는 <code>lab-server</code> 가 10분마다 새로 그립니다. 카드에는 위 표의 개인 프로젝트만 들어가고 회사 업무는 담지 않습니다.</sub>
