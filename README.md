# Spring Cloud 마이크로서비스 예제

하나의 Zuul 게이트웨이에서 Spring Boot API와 Python Flask 서비스로 요청을 나누는 예제입니다. Eureka 대시보드에서는 어떤 서비스가 등록됐는지 확인할 수 있습니다. 개발을 마친 프로젝트로, 당시 사용한 Spring Cloud Netflix 구성을 보관합니다.

## 요청 전달과 서비스 등록

```mermaid
flowchart TD
    caller["HTTP 클라이언트"] --> gateway["Zuul · 8100"]
    gateway -->|/api/**| spring["Spring Boot API · 8101"]
    gateway -->|/craw/**| flask["Flask 서비스 · 8102"]
    gateway -.-> registry["Eureka 서비스 레지스트리 · 8081"]
    spring -.-> registry
    flask -.-> registry
```

실선은 게이트웨이가 고정 URL로 전달하는 HTTP 요청이고, 점선은 각 서비스의 Eureka 등록입니다.

| 구성 요소 | 기본 포트 | 확인할 내용 |
| --- | --- | --- |
| [Eureka 서버](./spring-eureka) | `8081` | `http://localhost:8081/`에서 등록된 서비스 목록 확인 |
| [Zuul 게이트웨이](./spring-eureka-zuul/src/main/resources/application.yml) | `8100` | `/api/**`는 Spring으로, `/craw/**`는 Flask로 전달 |
| [Spring API](./spring-eureka-zuul-service/src/main/java/com/kdk/controller/TestRestCOntroller.java) | `8101` | `GET /api/{value}`에서 경로로 받은 값을 응답 |
| [Flask 서비스](./flask-eureka-zuul-service/app.py) | `8102` | `GET /craw/test?param=…`에서 인사와 입력값을 JSON으로 응답 |

## 게이트웨이를 거쳐 요청 보내기

Java 예제는 Spring Boot 2.3.4.RELEASE, Java 8, Gradle Wrapper 6.7.1 기준입니다. 저장소 루트에서 **PowerShell 창 세 개**를 열고, 아래 명령을 한 창에 하나씩 순서대로 실행합니다.

```powershell
.\spring-eureka\gradlew.bat -p .\spring-eureka bootRun
.\spring-eureka-zuul-service\gradlew.bat -p .\spring-eureka-zuul-service bootRun
.\spring-eureka-zuul\gradlew.bat -p .\spring-eureka-zuul bootRun
```

세 서비스가 뜨면 다른 창에서 같은 요청을 직접 호출한 뒤 게이트웨이를 거쳐 호출해 보세요. 두 응답의 본문은 모두 `hello`입니다.

```powershell
curl.exe -s http://localhost:8101/api/hello
curl.exe -s http://localhost:8100/api/hello
```

[Zuul 설정](./spring-eureka-zuul/src/main/resources/application.yml)에서 `/api/**`의 목적지는 `http://localhost:8101`로 고정돼 있습니다. `stripPrefix: false`이므로 Spring 서비스에도 `/api/hello`가 그대로 도착합니다. [게이트웨이의 PreFilter](./spring-eureka-zuul/src/main/java/com/kdk/filter/PreFilter.java)는 요청 경로와 HTTP 메서드를 로그에 남깁니다.

Flask까지 실행한 경우 `http://localhost:8100/craw/test?param=hello`의 응답은 `{"message":"Hi","param":"hello"}`입니다. [서비스 설정](./flask-eureka-zuul-service/config/server_config.py)에서 Flask 포트와 Eureka 등록 주소를 확인할 수 있습니다.

## 서비스 등록 예제와 설계 자료

[단일 Eureka 클라이언트](./spring-eureka-client)는 `8082`를 사용합니다. 별도의 등록 예제 [application-1](./kdk-msa-application-1)과 [application-2](./kdk-msa-application-2)는 둘 다 `eureka-client`라는 이름과 기본 포트 `8084`를 사용하므로, 두 인스턴스를 함께 띄울 때는 한쪽의 `server.port`를 변경하세요.

[아키텍처 그림](https://i.ibb.co/tZfVPqg/tt.png) · [설계 자료](https://drive.google.com/file/d/1rV180ZR_8y1ivjaB3C8ZTEwOlAzbsKN6/view?usp=sharing)
