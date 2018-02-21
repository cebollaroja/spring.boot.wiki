## Properties
개발된 애플리케이션은 로컬, 개발, 스테이징, 운영 서버 등 다양한 환경을 거치게 된다. 
개발 환경과 운영 환경이 다른 경우가 대부분이므로 각 환경에 맞는 설정들을 별도로 관리하게 된다. (이를테면 DB 접속 정보 등)

프로퍼티를 저장하는 방법
- properties files
- YAML files
- environment variables
- command-line arguments

프로퍼티를 읽어오는 방법 
- @Value 어노테이션을 통해 bean 에 직접 inject.
- Spring Environment 를 이용.
- @ConfigurationProperties 를 이용. [상세](https://docs.spring.io/spring-boot/docs/2.0.0.BUILD-SNAPSHOT/reference/htmlsingle/#boot-features-external-config-typesafe-configuration-properties)

[참고: 프로퍼티 순서](https://docs.spring.io/spring-boot/docs/2.0.0.BUILD-SNAPSHOT/reference/htmlsingle/#boot-features-external-config)


