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

프로퍼티 순서 [상세](https://docs.spring.io/spring-boot/docs/2.0.0.BUILD-SNAPSHOT/reference/htmlsingle/#boot-features-external-config)  
동일한 이름의 프로퍼티가 있을 경우 우선 순위에 따라 오버라이딩 된다. 

### Configuring Random Values
```
my.secret=${random.value}
my.number=${random.int}
my.bignumber=${random.long}
my.uuid=${random.uuid}
my.number.less.than.ten=${random.int(10)}
my.number.in.range=${random.int[1024,65536]}
```

### Accessing Command Line Properties
커맨드 라인 실행 시 --으로 시작하는 옵션 아규먼트 지정이 가능하다. (--server.port=9000)  
지정된 아규먼트들은 스프링의 Environment 에 추가되며, Environment는 application.properties 보다 우선 순위가 높으므로 동일한 이름을 가진 프로퍼티를 오버라이딩 하게 된다.  
커맨드 라인 프로퍼티를 Environment에 추가하고 싶지 않으면 아래와 같이 disable 시킬 수 있다. 
```
SpringApplication.setAddCommandLineProperties(false)
```
