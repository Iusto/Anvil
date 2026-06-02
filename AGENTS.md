<!-- Generated: 2026-05-06 | Updated: 2026-05-06 -->

# anvil

## 목적
**한정된 자원으로 대규모 트래픽을 어떻게 견딜 수 있는지** 탐구·학습하기 위한 프로젝트. 현업 기준의 풀 스택(LB, 앱, 캐시, 메시지 큐, DB)을 동원해 실제 운영 환경을 시뮬레이션한다.

## 현재 미션 (Mission)

> **AWS t3.medium 1대 기준, 4GB 인스턴스가 견딜 수 있는 한계 TPS는 얼마인가?**
> "당근마켓 류" 서비스를 가정한 3가지 워크로드를 HTTPS로 처리하면서, 각각의 SLO를 만족하는 **지속 가능한 최대 RPS(SLO 한계)** 와 **시스템 포화점(saturation)** 두 숫자를 측정한다.

### 결정된 것

| 항목 | 값 |
|------|----|
| 언어/런타임 | Java 21 |
| 빌드 도구 | Gradle |
| 프레임워크 | Spring Boot |
| 기준 인스턴스 | AWS **t3.medium** (2 vCPU, 4 GB RAM, 버스트형) |
| 프로토콜 | HTTPS |
| 외부 의존 | 자유 — Redis, Kafka/RabbitMQ, RDB 등 현업 스타일 풀 스택 허용 |
| 1차 KPI | 1대당 SLO 한계 RPS 극대화 |

### 워크로드 (당근마켓 풍 시나리오)

| # | 시나리오 | 패턴 | SLO |
|---|----------|------|-----|
| 1 | **채팅방 전체 메시지 전송** | 1 inbound → N outbound (broadcast) | 응답 **300 ms** 이내 |
| 2 | **1:1 메시지 전송** | 1 inbound → 1 outbound | 응답 **300 ms** 이내 |
| 3 | **입금 요청 (잔액 반영)** | 1 inbound → 비동기 정합성 처리 | 잔액 반영 **30 s** 이내 |

> 입금 SLO가 30초로 느슨하므로, 비동기 큐 + 워커 모델이 자연스러운 선택지.

### 미정 (진행하면서 결정)

| 항목 | 메모 |
|------|------|
| HTTPS termination 위치 | Spring Boot에서 직접 종료할지, ALB/Nginx에서 종료해 앱은 평문으로 받을지. TLS 비용은 RPS에 직접 영향 |
| 외부 의존 인스턴스 배치 | 같은 t3.medium에 함께 띄울지, 별도 인스턴스로 분리할지 (분리해야 "앱 서버 1대 한계"가 의미 있음) |
| 부하 발생기 위치 | 부하 발생기는 **반드시 별도 머신**. 같은 머신은 측정 오염 |
| 채팅방 평균 인원 N | broadcast 비용에 직결, 시나리오 1의 outbound TPS 정의에 필요 |

## ⚠ t3.medium 선택이 측정에 미치는 영향 (필독)

t3.medium은 **버스트형(Burstable)** 인스턴스다. 이 사실을 모르고 측정하면 결과가 엉뚱해진다.

- **Baseline CPU**: 2 vCPU의 **40%** (= vCPU 0.8개 분량) 만 지속 사용 가능. 그 이상은 **CPU 크레딧**을 소비하며 잠시 풀 속도(2 vCPU 100%)로 동작한다.
- 크레딧이 소진되면 자동으로 baseline으로 떨어져 **throughput이 절반 이하로 급락**한다. 짧은 부하 테스트는 풀 속도로 측정되고, 긴 테스트는 baseline으로 측정되는 함정에 빠지기 쉽다.
- **선택지 3가지**:
  1. **CPU Credits = Unlimited** 켜기 → 항상 풀 속도, 단 초과 사용 시 추가 과금. *측정의 의미가 가장 안정적.*
  2. **Standard 모드 그대로** → baseline 한계가 곧 "지속 가능한 최대 RPS". *학습 관점에선 솔직한 숫자.*
  3. **m6i.large / c6i.large(2 vCPU 고정 성능)** 로 비교 측정 → t3.medium의 burst 특성을 분리해서 본다.
- 본 프로젝트는 학습 목적이 강하므로 **Standard 모드로 baseline 측정 → Unlimited로 burst 측정 → 두 숫자를 같이 보고**하는 것을 권장.

## 측정의 정의

### "한계 RPS" 두 숫자

1. **SLO 한계 RPS** — 위 SLO를 만족하면서 **5분 이상 지속 가능한** 최대 inbound RPS. *운영에서 의미 있는 숫자.*
2. **포화점 RPS** — 부하를 더 줘도 throughput이 더 늘지 않고 큐만 쌓이거나 에러율이 오르는 지점. *시스템의 이론적 천장.*

### 워크로드별로 분리 측정

세 시나리오를 섞어서 측정하지 말고 먼저 각각 단독으로 한계를 잰 뒤, 마지막에 운영 비율(예: 채팅 80% / 1:1 15% / 입금 5%)로 혼합 측정한다. **inbound 요청 RPS와 outbound 메시지 TPS를 분리 보고**한다 (broadcast 때문).

## 현재 상태

IntelliJ 스캐폴딩만 존재. Gradle, Spring Boot 부트스트랩, 의존성, 소스 코드, 테스트, 외부 의존 인프라 정의(docker-compose 등) 모두 아직 없음.

## 주요 파일

| 파일 | 설명 |
|------|------|
| `.idea/misc.xml` | 프로젝트 SDK가 **JDK 21**로 고정 |
| `.gitignore` | 표준 ignore 규칙. Gradle 도입 시 `.gradle/`, `build/` 추가 필요 |

## 하위 디렉터리

아직 없음. 도입 예정 구조 (Spring Initializr 표준 + 프로젝트 추가):

```
src/main/java/        # 애플리케이션 코드
src/main/resources/   # application.yml 등
src/test/java/        # 단위 테스트
docs/benchmarks/      # 매 측정의 결과 markdown (이 프로젝트의 1급 산출물)
infra/                # docker-compose / k6 스크립트 / Grafana 대시보드 등
```

## AI 에이전트를 위한 가이드

### 작업 원칙

- **"1대당 RPS"가 곧 점수.** 응답이 빨라졌어요·코드가 깔끔해졌어요는 이 프로젝트에서 보고할 변경 가치가 아니다. 부하 테스트 측정값이 늘었거나, 동일 RPS에서 자원 사용량이 줄었을 때만 의미 있다.
- **측정 없는 최적화 금지.** 가설은 환영, 미머지 변경 전후 RPS 비교는 필수.
- **모든 큐·풀·버퍼는 상한 설정.** 무제한 자원은 부하 시 OOM으로 직결되고, 본 프로젝트의 "한정된 자원" 전제를 무너뜨린다.
- **백프레셔는 기능.** 한계 초과 시 조용히 드롭하지 말고 429 / 메트릭 / 로그로 가시화한다.
- **Spring Boot 스택은 그 자체가 검증 대상.** MVC + 플랫폼 스레드 풀 → MVC + Java 21 virtual threads → WebFlux 순으로 비교하고 결과를 `docs/benchmarks/`에 기록한다.
- **HTTPS 비용은 무시 못 한다.** TLS termination 위치를 매 측정마다 명시하고, 같은 위치끼리 비교한다.

### 측정 절차

매 측정은 다음을 함께 기록해 `docs/benchmarks/<날짜>-<시나리오>-<변경요약>.md`로 저장:

- **달성 RPS** (5분 이상 지속 기준 / 30초 burst 기준 둘 다)
- **p50 / p95 / p99 / max 지연**
- **CPU 사용률 / context switch / softirq** (`mpstat`, `vmstat`)
- **힙 사용량 / GC pause / 할당률** (JFR or `-Xlog:gc*`)
- **소켓 / FD 사용량** (`ss -s`, `lsof | wc -l`)
- **TLS 핸드셰이크 / 재사용 비율**
- **t3 CPU 크레딧 잔량 추이** (CloudWatch)
- **에러율 / 4xx-5xx 분포**

### 인스턴스 한계 산정 절차

1. 단일 인스턴스에서 워크로드별 SLO 한계 RPS와 포화점을 측정.
2. 같은 측정을 t3.medium Standard / Unlimited / m6i.large 비교군으로 반복.
3. 운영 비율 혼합 측정으로 "현실 트래픽" 한계 도출.
4. 코드/설정 변경 → 1단계 재측정. 한계 RPS가 오르지 않으면 변경을 받지 않는다.

### 탐구 로드맵

1. **인프라 베이스라인**: Gradle + Spring Boot 3.x + JDK 21 부트스트랩, `/health` 만 노출. t3.medium에서 첫 RPS 측정.
2. **HTTPS 도입**: TLS termination 위치 결정 (직접 종료 vs ALB/Nginx). 같은 엔드포인트로 RPS 비교.
3. **세 워크로드 구현 (단순 버전)**:
   - 채팅 broadcast — WebSocket 또는 SSE
   - 1:1 메시지 — REST or WebSocket
   - 입금 — REST 인입 + 비동기 큐(Kafka/Redis Streams) + 워커
4. **외부 의존 도입**: Redis(세션·채팅 pub/sub), 메시지 브로커(입금), RDB(잔액 정합성). 별도 인스턴스 권장.
5. **virtual threads 활성화** (`spring.threads.virtual.enabled=true`) 후 동일 부하 재측정.
6. **WebFlux 변형** — 같은 시나리오를 리액티브로 다시 작성, RPS·메모리 비교.
7. **백프레셔 / 상한 튜닝** — 톰캣 acceptCount, max-connections, Hikari 풀, Kafka producer batch, Netty worker.
8. **GC 튜닝** — ZGC / Generational ZGC, 힙 크기. 4GB 안에서 안정적인 GC 프로파일 찾기.
9. **혼합 워크로드 + 장기 부하 (1시간+)** — 크레딧 소진 시나리오 포함, 운영 환경 시뮬레이션.

## 의존성

### 내부
없음.

### 외부
도입 예정 (시점은 로드맵 단계에 따름): Spring Boot starter (web, websocket, data-redis, kafka), Redis, Kafka 또는 RabbitMQ, PostgreSQL, k6 또는 gatling, Prometheus + Grafana.

<!-- MANUAL: 이 줄 아래 수동으로 추가하는 메모는 재생성 시에도 보존됩니다 -->
