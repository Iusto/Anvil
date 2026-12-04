# Anvil

Anvil은 AWS t3.medium 한 대에서 처리할 수 있는 채팅·입금 요청량을 측정하기 위한 Spring Boot 학습 프로젝트입니다. 현재 구현은 애플리케이션의 기동을 확인하는 `GET /health`까지입니다. 채팅과 입금 워크로드 구현, HTTPS 부하 테스트와 처리량 측정은 후속 단계입니다. [실험 목표와 측정 기준](AGENTS.md)

## 로컬 실행

JDK 21과 저장소에 포함된 Gradle Wrapper 9.4.1을 사용합니다. Spring Boot 버전은 4.0.10입니다. 현재 앱은 DB나 메시지 브로커 없이 실행할 수 있습니다. [빌드 설정](build.gradle) · [보안 업데이트 PR](https://github.com/Iusto/Anvil/pull/1)

저장소 루트에서 빌드합니다. `build`는 애플리케이션 컨텍스트가 로드되는지 검사하고 실행형 JAR를 생성합니다.

```powershell
# Windows PowerShell
.\gradlew.bat clean build
```

```sh
# macOS 및 Linux
sh gradlew clean build
```

다음 명령으로 앱을 실행한 뒤 다른 터미널에서 `http://127.0.0.1:8080/health`를 요청합니다.

```sh
java -jar build/libs/anvil-0.0.1-SNAPSHOT.jar --server.address=127.0.0.1
```

```powershell
# Windows PowerShell
curl.exe -i http://127.0.0.1:8080/health
```

macOS와 Linux에서는 `curl -i http://127.0.0.1:8080/health`를 사용합니다. 정상 응답은 HTTP 200과 아래 JSON입니다. 실행한 터미널에서 `Ctrl+C`로 종료합니다.

```json
{"status":"UP"}
```
