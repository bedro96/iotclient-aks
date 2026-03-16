# IoT Client AKS — Java IoT Device Simulator

Maven 기반의 대규모 IoT 디바이스 시뮬레이터입니다. Azure Kubernetes Service(AKS) 위에서 최대 200개의 Pod가 동시에 동작하며, WebSocket을 통해 중앙 컨트롤러 서버로부터 명령을 수신하고 Azure IoT Hub로 MQTT 텔레메트리를 전송합니다.

---

## 아키텍처 개요 (Architecture Overview)

### 전체 시스템 아키텍처

```
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                           GitHub (Source Control & CI/CD)                            │
│                                                                                      │
│   ┌─────────────────────────────────────────────────────────────────────────────┐    │
│   │  GitHub Actions (.github/workflows/maven.yml)                               │    │
│   │                                                                             │    │
│   │  1. Checkout → 2. Setup JDK 21 → 3. mvn package → 4. Dependency Graph      │    │
│   │  5. Azure OIDC Login → 6. ACR Login → 7. Docker Buildx → 8. Push to ACR    │    │
│   └──────────────────────────────────────┬──────────────────────────────────────┘    │
└─────────────────────────────────────────-│──────────────────────────────────────────┘
                                           │ docker push (linux/amd64)
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────┐
│                   Azure Container Registry (ACR)                                     │
│                   iotacr.azurecr.io                                                  │
│                   Image: iotclient-java-simulator:latest                             │
└──────────────────────────────────────────┬───────────────────────────────────────────┘
                                           │ imagePullPolicy: IfNotPresent
                                           ▼
┌──────────────────────────────────────────────────────────────────────────────────────┐
│              Azure Kubernetes Service (AKS)  — Namespace: iotsimulator               │
│                                                                                      │
│   Deployment: iotclient  (replicas: 200, nodeSelector: agentpool=iotclient)          │
│                                                                                      │
│   ┌────────────────────────────────────────────────────────────────────────────┐     │
│   │  Pod (× 200)                                                               │     │
│   │  CPU: 25m req / 50m limit  │  Memory: 50Mi req / 120Mi limit              │     │
│   │  terminationGracePeriodSeconds: 30                                         │     │
│   │                                                                            │     │
│   │  ┌─────────────────────────────────────────────────────────────────────┐   │     │
│   │  │ Container: iotclient-java-simulator (Java 21 / eclipse-temurin)     │   │     │
│   │  │                                                                     │   │     │
│   │  │  ┌──────────────────┐   Controls  ┌──────────────────────────────┐  │   │     │
│   │  │  │ SimulatorWSClient│────────────►│        IotClient             │  │   │     │
│   │  │  │ (Main thread)    │             │  (IotClient-Worker thread)   │  │   │     │
│   │  │  │                  │             │                              │  │   │     │
│   │  │  │ • UUID gen       │             │ • MQTT DeviceClient          │  │   │     │
│   │  │  │ • Random delay   │             │ • Exponential backoff retry  │  │   │     │
│   │  │  │   (0–4 sec)      │             │ • 3000 telemetry msgs/run    │  │   │     │
│   │  │  │ • WS reconnect   │             │ • Configurable interval      │  │   │     │
│   │  │  │   (3 retries)    │             │   (default 5 sec)            │  │   │     │
│   │  │  │ • Keepalive      │             └──────────────┬───────────────┘  │   │     │
│   │  │  │   (10 sec ping)  │                            │ MQTT (port 8883) │   │     │
│   │  │  └────────┬─────────┘                            │                  │   │     │
│   │  │           │ WSS (port 443)                       │                  │   │     │
│   │  │           │                                      │                  │   │     │
│   │  │  ┌────────▼─────────┐                            │                  │   │     │
│   │  │  │   HealthServer   │                            │                  │   │     │
│   │  │  │  HTTP :8080 /    │◄── readiness/liveness      │                  │   │     │
│   │  │  │  → 200 OK        │    probes (K8s)            │                  │   │     │
│   │  │  └──────────────────┘                            │                  │   │     │
│   │  └─────────────────────────────────────────────────-│─────────────────┘   │     │
│   └──────────────────────────────────────────────────────│──────────────────────┘     │
└──────────────────────────────────────────────────────────│──────────────────────────-─┘
                            │                              │
                            │ WSS                          │ MQTT
                            ▼                              ▼
┌────────────────────────────────────┐    ┌────────────────────────────────────────────┐
│  Azure Container Apps              │    │  Azure IoT Hub                             │
│  iothub-controller                 │    │  • Telemetry ingestion (MQTT)              │
│  .orangebush-c16220a0              │    │  • Device registry                         │
│  .koreacentral                     │    │  • Device twin / status tracking           │
│  .azurecontainerapps.io/ws/        │    │                                            │
│                                    │    │  Telemetry payload:                        │
│  • Command dispatch                │    │  { deviceId, Type, modelId,               │
│  • Device registry                 │    │    Status, temp, Humidity, ts }            │
│  • Fleet management                │    │                                            │
└────────────────────────────────────┘    └────────────────────────────────────────────┘
```

### 애플리케이션 내부 구조 (Application Internal Flow)

```
애플리케이션 시작 (SimulatorWSClient.main)
         │
         ├─ 1. HealthServer.start()         → HTTP :8080 을 백그라운드에서 기동
         │
         ├─ 2. Random sleep (0–4 sec)       → 200 Pod 동시 시작 시 스파이크 분산
         │
         ├─ 3. WebSocketContainer           → Tyrus standalone client
         │       .connectToServer()
         │       URI: wss://iothub-controller.orangebush-c16220a0
         │             .koreacentral.azurecontainerapps.io/ws/{DEVICE_UUID}
         │       최대 3회 재시도 (2s, 4s 지연)
         │
         ├─ 4. @OnOpen                      → "connected" 이벤트 전송
         │                                  → "device need device_id" 요청 전송
         │                                  → Keepalive 스케줄러 시작 (10초 간격)
         │
         ├─ 5. @OnMessage (명령 처리)
         │       ├─ device.start        → IotClient.start() 비동기 실행
         │       ├─ device.stop         → IotClient.stop(), Future.cancel(true)
         │       ├─ device.restart      → stop → sleep 2s → start
         │       └─ device.config.update → 설정값 업데이트 후 즉시 적용
         │
         ├─ 6. @OnClose / @OnError          → Keepalive 스케줄러 종료
         │                                  → CountDownLatch.countDown()
         │
         └─ 7. latch.await()               → 연결 종료까지 메인 스레드 대기


IotClient (IotClient-Worker 스레드)
         │
         ├─ 1. isReadytoRun 플래그 폴링 (1초 간격)
         │
         ├─ 2. IOTHUB_DEVICE_CONNECTION_STRING 유효성 검사
         │
         ├─ 3. DeviceClient 생성 (MQTT 프로토콜)
         │
         ├─ 4. connectWithRetry()
         │       지수 백오프: 30s → 60s → 120s → ... → 최대 960s
         │       최대 10회 시도
         │
         ├─ 5. 텔레메트리 루프 (3000건)
         │       ├─ IotDeviceStatus로 온도/습도 생성 (가우시안 분포)
         │       ├─ Message 구성 및 속성 설정
         │       ├─ sendMessageWithRetry() — 비동기 콜백 기반
         │       │   지수 백오프 + 랜덤 솔트(0–3s) 적용
         │       └─ MESSAGE_INTERVAL_SECONDS 대기 (기본 5s)
         │
         └─ 6. 완료 후 DeviceClient.close() 및 재루프 대기
```

---

## 주요 기능 (Features)

| 기능 | 상세 |
|------|------|
| **WebSocket 원격 제어** | Azure Container Apps 상의 컨트롤러 서버와 WSS(port 443) 연결, 실시간 명령 수신 |
| **Keepalive 유지** | 10초 간격으로 `EVENT:report` 메시지를 전송해 유휴 연결 끊김 방지 |
| **WebSocket 재연결** | 연결 실패 시 최대 3회, 2s / 4s 지수적 딜레이로 재시도 |
| **MQTT 텔레메트리** | Azure IoT Hub로 온도/습도 데이터를 JSON 형태로 전송 (기본 5초 간격) |
| **지수 백오프 재시도** | IoT Hub 연결 실패 시 30s → 60s → 120s → ... → 960s, 최대 10회 |
| **메시지 전송 재시도** | 비동기 콜백 기반 재시도 + 0–3s 랜덤 솔트로 동시 재시도 분산 |
| **디바이스 식별** | 시작 시 UUID 자동 생성; device_id, model_id 원격 설정 가능 |
| **가우시안 센서 시뮬레이션** | 온도(μ=25°C, σ=5°C), 습도(μ=50%, σ=10%) — 현실적인 분포 |
| **쿠버네티스 헬스체크** | HealthServer(HTTP :8080)가 readiness/liveness probe에 응답 |
| **시작 지연 분산** | 랜덤 0–4초 sleep으로 200 Pod 동시 기동 시 IoT Hub 연결 스파이크 완화 |
| **Graceful Shutdown** | JVM shutdown hook으로 DeviceClient 정리, terminationGracePeriodSeconds=30 |
| **원격 설정 변경** | `device.config.update` 명령으로 device_id, 연결문자열, retry, interval 실시간 변경 |

---

## 프로젝트 구조 (Project Structure)

```
iotclient-aks/
├── .github/
│   ├── workflows/
│   │   └── maven.yml                   # GitHub Actions CI/CD 파이프라인
│   └── dependabot.yml                  # 주간 Maven 의존성 자동 업데이트
├── .mvn/
│   ├── jvm.config                      # JVM 옵션 (비어 있음, 필요 시 설정)
│   └── maven.config                    # Maven 글로벌 옵션
├── src/
│   └── main/
│       └── java/
│           └── com/example/iot/
│               ├── SimulatorWSClient.java      # 메인 진입점 — WebSocket 클라이언트
│               ├── IotClient.java              # Azure IoT Hub MQTT 클라이언트
│               ├── IotDeviceStatus.java        # 센서 데이터 생성기
│               ├── HealthServer.java           # Kubernetes 헬스체크 HTTP 서버
│               └── device_client_sample.java.txt  # 참고용 샘플 코드
├── Dockerfile                          # 컨테이너 이미지 빌드 (eclipse-temurin:21-jre-jammy)
├── deployment.yaml                     # Kubernetes Deployment 매니페스트
├── pom.xml                             # Maven 빌드 설정 (fat JAR, Java 21)
└── README.md
```

---

## 클래스 상세 (Class Details)

### SimulatorWSClient.java

애플리케이션의 메인 진입점. JSR 356 WebSocket API를 구현한 클라이언트로, Azure Container Apps 상의 IoT 컨트롤러 서버와 연결을 유지합니다.

**연결 정보:**
- 서버 URI: `wss://iothub-controller.orangebush-c16220a0.koreacentral.azurecontainerapps.io/ws/{DEVICE_UUID}`
- WebSocket 구현체: Tyrus Standalone Client (Grizzly 기반)
- 각 Pod는 시작 시 고유 UUID를 생성하여 URI에 포함

**WebSocket 이벤트 핸들러:**

| 어노테이션 | 메서드 | 설명 |
|------------|--------|------|
| `@OnOpen` | `onOpen(Session)` | 연결 수립 시: "connected" 이벤트 전송, device_id 요청, 10초 주기 keepalive 스케줄러 시작 |
| `@OnMessage` | `onMessage(String)` | JSON 명령 파싱 및 처리 (`action` 필드 기반 switch) |
| `@OnClose` | `onClose(Session, CloseReason)` | 연결 종료 시: keepalive 스케줄러 정지, latch.countDown() 호출 |
| `@OnError` | `onError(Session, Throwable)` | 오류 발생 시: keepalive 스케줄러 정지, ERROR 메시지 전송 |

**지원 서버 명령 (action 필드):**

| Action | 설명 |
|--------|------|
| `device.start` | IotClient 워커 스레드 시작 (이미 실행 중이면 무시) |
| `device.stop` | IotClient 워커 중단 (`Future.cancel(true)` + `stop()`) |
| `device.restart` | stop → 2초 대기 → start 순서로 재시작 |
| `device.config.update` | payload 내 설정값을 파싱하여 IotClient에 즉시 적용 |

**device.config.update payload 필드:**

| 필드 | 타입 | 설명 |
|------|------|------|
| `device_id` | String | 디바이스 식별자 (`IotClient.setDeviceString()`) |
| `IOTHUB_DEVICE_CONNECTION_STRING` | String | IoT Hub 연결 문자열 (`IotClient.setIothubConnectionString()`) |
| `initialRetryTimeout` | int | 초기 재시도 지연 시간(초) |
| `maxRetry` | int | 최대 재시도 횟수 |
| `messageIntervalSeconds` | int | 텔레메트리 전송 간격(초) |

**MessageType 열거형:**

| 값 | 설명 |
|----|------|
| `request` | 서버에 정보 요청 |
| `response` | 서버 요청에 대한 응답 |
| `event` | 상태 변화 및 이벤트 보고 |
| `error` | 오류 상황 보고 |

**발신 메시지 포맷:**
```json
{
  "version": "1.0",
  "type": "event",
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "correlation_id": "",
  "ts": "2024-01-01T00:00:00.000000Z",
  "action": "",
  "status": "connected",
  "payload": { "DEVICE_UUID": "550e8400-e29b-41d4-a716-446655440000" },
  "meta": { "source": "simulator" }
}
```

**시작 순서 (main 메서드):**
1. `HealthServer.start()` — HTTP :8080 백그라운드 기동
2. `Thread.sleep(getRandomSalt() * 1000)` — 0~4초 랜덤 지연
3. `WebSocketContainer.connectToServer()` — WSS 연결 시도 (최대 3회, 2s/4s 재시도)
4. `latch.await()` — `@OnClose` 호출까지 메인 스레드 블로킹

---

### IotClient.java

Azure IoT Hub SDK를 이용해 MQTT 프로토콜로 텔레메트리를 전송하는 워커 클래스.

**기본 설정값:**

| 파라미터 | 기본값 | 환경변수 | 설명 |
|----------|--------|----------|------|
| `DEVICE_ID` | `"javadevice001"` | `DEVICE_ID` | 디바이스 식별자 |
| `MODEL_ID` | `"dtmi:iotdevice"` | `MODEL_ID` | 디바이스 모델 ID |
| `PROTOCOL` | `MQTT` | — | IoT Hub 통신 프로토콜 (port 8883) |
| `INITIAL_RETRY_DELAY_SECONDS` | `30` | — | 초기 재시도 지연(초) |
| `MAX_RETRY_DELAY_SECONDS` | `960` | — | 최대 재시도 지연(초, ~16분) |
| `MAX_RETRIES` | `10` | — | 최대 재시도 횟수 |
| `MESSAGE_INTERVAL_SECONDS` | `5` | — | 텔레메트리 전송 간격(초) |

**공개 메서드:**

| 메서드 | 반환 타입 | 설명 |
|--------|-----------|------|
| `start()` | `Future<?>` | 데몬 워커 스레드(`IotClient-Worker`)를 `ExecutorService`로 비동기 시작 |
| `stop()` | void | `workerRunning=false`, `Future.cancel(true)`, `shutdownNow()` |
| `setDeviceString(String)` | void | device_id 갱신 |
| `setReadytoRun(boolean)` | void | 텔레메트리 루프 활성화 플래그 |
| `setInitialRetryDelaySeconds(int)` | void | 초기 재시도 지연 설정 |
| `setMaxRetries(int)` | void | 최대 재시도 횟수 설정 |
| `setMaxRetryDelaySeconds(int)` | void | 최대 재시도 지연 설정 |
| `setMessageIntervalSeconds(int)` | void | 텔레메트리 전송 간격 설정 |
| `setIothubConnectionString(String)` | void | IoT Hub 연결 문자열 갱신 (빈값이면 무시) |

**텔레메트리 메시지 포맷:**
```json
{
  "deviceId": "javadevice001",
  "Type": "Thermo-hygrometer",
  "modelId": "dtmi:iotdevice",
  "Status": "online",
  "temp": 25,
  "Humidity": 50,
  "ts": "2024-01-01T00:00:00.000000Z"
}
```

**메시지 속성(Properties):**

| 속성명 | 값 | 설명 |
|--------|-----|------|
| `Content-Type` | `application/json` | IoT Hub 라우팅 필터에 활용 |
| `level` | `info` | 로그 레벨 표시 |
| `deviceId` | `<device-id>` | 디바이스 식별자 |
| `modelId` | `<model-id>` | DTDL 모델 ID |

**실행 흐름 (runLoop):**
1. `isReadytoRun` 플래그가 `true`가 될 때까지 1초 간격으로 대기
2. `IOTHUB_DEVICE_CONNECTION_STRING` 유효성 검사
3. `DeviceClient` 인스턴스 생성 (MQTT 프로토콜)
4. `connectWithRetry()` — 지수 백오프 연결 시도
5. `IotDeviceStatus` 초기화
6. 텔레메트리 루프: **3000건** 전송 후 DeviceClient 닫고 재루프

**재시도 로직:**

```
연결 재시도 (connectWithRetry):
  attempt 1 → 30s 대기
  attempt 2 → 60s 대기
  attempt 3 → 120s 대기
  ...
  attempt N → min(delay × 2, 960s) 대기
  최대 10회 후 포기

메시지 전송 재시도 (sendMessageWithRetryInternal):
  비동기 콜백에서 실패 감지
  nextDelay = min((currentDelay + salt) × 2, 960s)
  salt = 0~3초 랜덤값 (동시 재시도 분산)
  ScheduledExecutorService로 비콜백 스레드에서 재스케줄
```

---

### IotDeviceStatus.java

온도계/습도계 디바이스를 시뮬레이션하는 센서 데이터 생성기. 가우시안 분포를 사용해 현실적인 측정값을 생성합니다.

**센서 시뮬레이션 파라미터:**

| 센서 | 평균(μ) | 표준편차(σ) | 생성 방식 |
|------|---------|------------|----------|
| 온도 | 25°C | 5°C | `(int) Math.round(25.0 + 5.0 × nextGaussian())` |
| 습도 | 50% | 10% | `(int) Math.round(50.0 + 10.0 × nextGaussian())` |

**디바이스 상태 (Status 열거형):**

| 상태 | 조건 | 설명 |
|------|------|------|
| `online` | 온도 ≤ 30°C **AND** 습도 ≤ 70% | 정상 동작 |
| `warning` | 온도 > 30°C **OR** 습도 > 70% | 임계값 초과 |
| `offline` | (현재 미사용) | 디바이스 오프라인 |
| `maintenance` | (현재 미사용) | 점검 중 |

**공개 메서드:**

| 메서드 | 반환 타입 | 설명 |
|--------|-----------|------|
| `getDeviceTemperature()` | int | 현재 온도 값(°C) |
| `getDeviceHumidity()` | int | 현재 습도 값(%) |
| `getDeviceStatus()` | String | 디바이스 상태 문자열 |

---

### HealthServer.java

Kubernetes의 readiness/liveness probe에 응답하는 최소 HTTP 서버. `com.sun.net.httpserver.HttpServer` (JDK 내장)를 사용하므로 추가 의존성 없음.

**동작:**
- 포트 `8080`에서 모든 경로(`/`)에 대해 `HTTP 200 OK` / `"OK"` 응답
- `SimulatorWSClient.main()`에서 WebSocket 연결 전에 시작 (백그라운드 스레드)
- Kubernetes `readinessProbe` / `livenessProbe` 대상

**Kubernetes probe 설정 (deployment.yaml):**

| Probe | initialDelaySeconds | periodSeconds | timeoutSeconds | failureThreshold |
|-------|--------------------:|-------------:|---------------:|-----------------:|
| readinessProbe | 5 | 10 | 2 | 3 |
| livenessProbe | 10 | 20 | 2 | 3 |

---

## 환경 변수 및 설정 (Configuration)

### 환경 변수

| 변수 | 필수 | 기본값 | 설명 |
|------|------|--------|------|
| `IOTHUB_DEVICE_CONNECTION_STRING` | Yes | (없음) | Azure IoT Hub 디바이스 연결 문자열 |
| `DEVICE_ID` | No | `javadevice001` | 디바이스 식별자 |
| `MODEL_ID` | No | `dtmi:iotdevice` | DTDL 모델 ID |
| `JAVA_OPTS` | No | `""` | JVM 옵션 (Dockerfile ENV) |

```bash
# 필수: IoT Hub 연결 문자열
export IOTHUB_DEVICE_CONNECTION_STRING="HostName=<hub>.azure-devices.net;DeviceId=<id>;SharedAccessKey=<key>"

# 선택: 디바이스 정보
export DEVICE_ID="my-device-001"
export MODEL_ID="dtmi:com:example:thermoHygrometer;1"
```

### WebSocket 원격 설정 변경 (device.config.update)

```json
{
  "action": "device.config.update",
  "payload": {
    "device_id": "new-device-001",
    "IOTHUB_DEVICE_CONNECTION_STRING": "HostName=...;DeviceId=...;SharedAccessKey=...",
    "initialRetryTimeout": 60,
    "maxRetry": 5,
    "messageIntervalSeconds": 10
  }
}
```

> **Note:** `device.config.update` 후 `device.start`를 보내면 새 설정으로 즉시 적용됩니다.

---

## 의존성 (Dependencies)

| 라이브러리 | 버전 | 용도 |
|------------|------|------|
| `com.microsoft.azure.sdk.iot:iot-device-client` | 2.1.5 | Azure IoT Hub MQTT SDK |
| `javax.websocket:javax.websocket-api` | 1.1 | WebSocket API (JSR 356) |
| `org.glassfish.tyrus.bundles:tyrus-standalone-client` | 1.19 | WebSocket 클라이언트 구현체 |
| `org.glassfish.tyrus:tyrus-client` | 1.17 | Tyrus 코어 |
| `org.glassfish.tyrus:tyrus-container-grizzly-client` | 1.17 | Grizzly NIO 컨테이너 |
| `com.fasterxml.jackson.core:jackson-databind` | 2.15.2 | JSON 직렬화/역직렬화 |

**빌드 플러그인:**

| 플러그인 | 버전 | 용도 |
|----------|------|------|
| `maven-shade-plugin` | 3.5.0 | 모든 의존성을 포함한 Fat JAR 생성 |
| `maven-jar-plugin` | 3.4.2 | Main-Class 매니페스트 설정 |
| `maven-compiler-plugin` | 3.13.0 | Java 21 컴파일 |

---

## 빌드 방법 (Building)

### 사전 요구사항

- Java 21 이상
- Maven 3.x

### 빌드 명령

```bash
# 클린 빌드 (fat JAR 생성)
mvn clean package

# 결과물: target/iot-device-java21-1.0-SNAPSHOT.jar
# Main-Class: com.example.iot.SimulatorWSClient
```

---

## 실행 방법 (Running)

### 로컬 실행

```bash
export IOTHUB_DEVICE_CONNECTION_STRING="HostName=...;DeviceId=...;SharedAccessKey=..."

java -jar target/iot-device-java21-1.0-SNAPSHOT.jar
```

### Docker 실행

```bash
# 이미지 빌드
docker build -t iot-client-java .

# 컨테이너 실행
docker run \
  -e IOTHUB_DEVICE_CONNECTION_STRING="HostName=...;DeviceId=...;SharedAccessKey=..." \
  -p 8080:8080 \
  iot-client-java

# ACR 이미지 직접 실행
docker run \
  -e IOTHUB_DEVICE_CONNECTION_STRING="..." \
  iotacr.azurecr.io/iotclient-java-simulator:latest
```

### Kubernetes 배포

```bash
# Kubernetes 매니페스트 적용
kubectl apply -f deployment.yaml

# 배포 상태 확인
kubectl rollout status deployment/iotclient -n iotsimulator

# Pod 로그 확인
kubectl logs -l app=iotclient -n iotsimulator --tail=50
```

---

## Kubernetes 배포 상세 (Kubernetes Deployment)

`deployment.yaml`에 정의된 배포 설정:

| 항목 | 값 | 설명 |
|------|-----|------|
| 네임스페이스 | `iotsimulator` | 전용 네임스페이스 |
| 레플리카 수 | `200` | 동시 시뮬레이터 Pod 수 |
| 노드 셀렉터 | `agentpool: iotclient` | 전용 AKS 노드 풀에 고정 |
| CPU 요청 | `25m` | 최소 보장 CPU |
| CPU 한도 | `50m` | 최대 허용 CPU |
| 메모리 요청 | `50Mi` | 최소 보장 메모리 |
| 메모리 한도 | `120Mi` | 최대 허용 메모리 |
| 종료 유예 기간 | `30s` | `terminationGracePeriodSeconds` |
| 이미지 | `iotacr.azurecr.io/iotclient-java-simulator:latest` | ACR 이미지 |
| ImagePullPolicy | `IfNotPresent` | 노드에 이미지 캐시 시 재다운로드 생략 |

---

## 네트워크 요구사항 (Network Requirements)

| 포트 | 프로토콜 | 방향 | 대상 | 용도 |
|------|----------|------|------|------|
| 443 | WSS (WebSocket Secure) | 아웃바운드 | Azure Container Apps | 컨트롤러 서버 명령 수신 |
| 8883 | MQTT | 아웃바운드 | Azure IoT Hub | 텔레메트리 전송 |
| 8080 | HTTP | 인바운드 (클러스터 내부) | Kubernetes | readiness/liveness probe |

---

## CI/CD 파이프라인 (CI/CD Pipeline)

### GitHub Actions 워크플로우 (`.github/workflows/maven.yml`)

**트리거 조건:**
- `main` 브랜치에 push 또는 PR — 단, `**.java`, `pom.xml`, `Dockerfile`, `target/**` 변경 시에만

**파이프라인 단계:**

| 단계 | 액션 | 설명 |
|------|------|------|
| 1. Checkout | `actions/checkout@v4` | 소스 코드 체크아웃 |
| 2. Setup JDK | `actions/setup-java@v4` | Temurin JDK 21 설정, Maven 캐시 활성화 |
| 3. Build | `mvn -B package` | Fat JAR 빌드 |
| 4. Dependency Graph | `advanced-security/maven-dependency-submission-action` | Dependabot 보안 알림용 의존성 그래프 업로드 |
| 5. Azure Login | `azure/login@v1` | OIDC 기반 Azure 인증 (시크릿 없이) |
| 6. ACR Login | `az acr login` | Azure Container Registry 로그인 |
| 7. Extract Metadata | `docker/metadata-action@v5` | Docker 태그/레이블 생성 |
| 8. Setup Buildx | `docker/setup-buildx-action@v3` | docker-container 드라이버 설정 |
| 9. Build & Push | `docker/build-push-action@v5` | `linux/amd64` 이미지 빌드 및 ACR 푸시 |

**생성되는 Docker 태그:**
- Git 커밋 SHA (long format)
- 브랜치명 (브랜치 push 시)
- PR 참조 번호 (PR 시)
- `latest` (main 브랜치 push 시에만)

**필요한 Azure 리소스:**

| 리소스 | 목적 |
|--------|------|
| Azure Container Registry (`iotacr`) | Docker 이미지 저장 |
| OIDC Federated Identity | GitHub Actions 보안 인증 |
| Resource Group (`aks-rg`) | Azure 리소스 그룹 |

**필요한 GitHub Secrets:**

| 시크릿 | 설명 |
|--------|------|
| `AZURE_CLIENT_ID` | Azure 서비스 주체 클라이언트 ID |
| `AZURE_TENANT_ID` | Azure 테넌트 ID |
| `AZURE_SUBSCRIPTION_ID` | Azure 구독 ID |

**자동 의존성 업데이트 (Dependabot):**
- `.github/dependabot.yml`에 Maven 의존성 주간 업데이트 설정

---

## 문제 해결 (Troubleshooting)

### 자주 발생하는 문제

**1. WebSocket 연결 실패**
```
Connection failed (attempt 1): ...
Retrying in 2 seconds...
```
- 포트 443 아웃바운드 방화벽 허용 여부 확인
- `iothub-controller.orangebush-c16220a0.koreacentral.azurecontainerapps.io` DNS 해석 확인
- 최대 3회 재시도 후 프로세스 종료 (Pod 재시작으로 복구)

**2. IoT Hub 연결 실패**
```
Connection failed (attempt 1/10): ...
Retrying in 30 seconds...
```
- `IOTHUB_DEVICE_CONNECTION_STRING` 환경변수 설정 여부 확인
- 포트 8883 아웃바운드 허용 여부 확인
- Azure IoT Hub 서비스 상태 확인
- 최대 10회(최대 ~16분) 재시도 후 포기

**3. 재시도 소진**
```
Failed to connect after 10 attempts. Giving up.
```
- 네트워크 연결 및 IoT Hub 가용성 확인
- Pod를 재시작하면 재시도 카운터 초기화됨

**4. 연결 문자열 누락**
```
환경변수 IOTHUB_DEVICE_CONNECTION_STRING이 설정되지 않았습니다.
```
- `device.config.update` 명령으로 원격 설정 가능
- 또는 Pod 환경 변수로 주입

**5. Kubernetes Health Check 실패**
```
Readiness probe failed: ...
```
- HealthServer 가 정상 시작되었는지 확인 (`[HealthServer] Listening on port 8080` 로그)
- 포트 8080 바인딩 충돌 여부 확인

### 유용한 kubectl 명령

```bash
# Pod 상태 확인
kubectl get pods -n iotsimulator -l app=iotclient

# 특정 Pod 로그
kubectl logs <pod-name> -n iotsimulator

# 실시간 로그 스트림
kubectl logs -f -l app=iotclient -n iotsimulator

# Pod 재시작
kubectl rollout restart deployment/iotclient -n iotsimulator

# 리소스 사용량 확인
kubectl top pods -n iotsimulator -l app=iotclient
```
