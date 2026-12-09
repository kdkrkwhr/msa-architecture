# Spring Cloud 마이크로서비스 예제

Spring Boot와 Flask 서비스를 Eureka에 등록하고, Zuul 게이트웨이가 URL 경로에 따라 요청을 전달하는 과정을 살펴보는 예제입니다.

| 구성 요소 | 예제에서 하는 일 |
| --- | --- |
| [Eureka 서버](./spring-eureka) | 서비스 인스턴스의 등록 정보를 관리합니다. [클라이언트 예제](./spring-eureka-client)에서 등록 설정을 볼 수 있습니다. |
| [Zuul 게이트웨이](./spring-eureka-zuul/src/main/resources/application.yml) | `/api/**` 요청은 [Spring Boot 서비스](./spring-eureka-zuul-service)로, `/craw/**` 요청은 [Flask 서비스](./flask-eureka-zuul-service)로 전달합니다. |

이 예제의 Zuul 라우팅에는 각 서비스의 로컬 URL을 직접 지정했습니다. 전체 구성은 [아키텍처 그림](https://i.ibb.co/tZfVPqg/tt.png)과 [설계 자료](https://drive.google.com/file/d/1rV180ZR_8y1ivjaB3C8ZTEwOlAzbsKN6/view?usp=sharing)에서 볼 수 있습니다.

개발을 종료했으며, 당시의 구성과 코드를 참고용으로 보관합니다.
