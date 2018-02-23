## Profile
스프링에서는 @Component나 @Configuration 어노테이션에 @Profile 어노테이션을 추가함으로써 특정 환경에서만 로드 되도록 제한 한다. 
```java
@Configuration
@Profile("production")
public class ProductionConfiguration {

	// ...

}
```
다음과 같이 appication.properties 속성을 통해 지정 할 수 있다. 
```properties
spring.profiles.active=dev,hsqldb
```
아니면, 커맨드 라인 실행 시 옵션으로 지정하는 방법도 제공한다. 
```
--spring.profiles.active=dev,hsqldb.
```

### Adding Active Profiles
--spring.profiles.active=dev,hsqldb 와 같이 특정 조건에 해당하는 profile 들을 모두 지정하는 방법도 있지만, 
spring.profiles.include를 통해 한번에 관련 profile 들을 activate 시키는 방법도 있다. 
커맨드 라인에서 --spring.profiles.active=prod 실행 시 proddb, prodmq 또한 activate 된다.
```yaml
---
my.property: fromyamlfile
---
spring.profiles: prod
spring.profiles.include:
  - proddb
  - prodmq
```

### Change Configuration Depending on the Environment
YAML 파일은 --- 라인을 통해 profile을 구분한다. 
```
server:
	port: 9000
---

spring:
	profiles: development
server:
	port: 9001

---

spring:
	profiles: production
server:
	port: 0
```
spring.profiles 키를 포함하고 있다면 activated 된 profile에 따라 해당 설정들이 적용된다. 

### Programmatically Setting Profiles
```
SpringApplication.setAdditionalProfiles(…​)
```

### Profile-specific Configuration Files
application-{profile}.properties 와 같이 profile 별로 별도의 설정 파일을 두어 처리.

### Multi-profile YAML Documents
```
server:
	address: 192.168.1.100
---
spring:
	profiles: development
server:
	address: 127.0.0.1
---
spring:
	profiles: production
server:
	address: 192.168.1.120
```
특정 profile을 지정하여 active 시키지 않으면 default profile이 적용된다. 
spring.profiles.active=development 이면 address는 127.0.0.1 이 적용되고, active 된 profile이 없다면 address 는 192.168.1.100 이 적용된다. 
