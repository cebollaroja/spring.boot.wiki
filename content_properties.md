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

### Application Property Files
SpringApplication은 아래와 같은 순서로 해당 위치에 있는 application.properties 파일들을 불러와서 스프링의 Environment에 추가한다.  
- A /config subdirectory of the current directory
- The current directory
- A classpath /config package
- The classpath root

파일 위치와 파일명은 환경 변수를 통해 변경할 수 있다. (os environment variable, system property, command-line argument)  
* 파일명 변경 
```
$ java -jar myproject.jar --spring.config.name=myproject
```

* 위치 변경 
```
$ java -jar myproject.jar --spring.config.location=classpath:/default.properties,classpath:/override.properties
```
spring.config.location 이 디렉토리들을 포함하고 있을 경우 '/' 로 끝나야 한다.    

* 설정 위치 검색 순서 (default)
  - 1.file:./config/
  - 2.file:./
  - 3.classpath:/config/
  - 4.classpath:/  


* 설정 위치 검색 순서 (custom)
  - 1.file:./custom-config/
  - 2.classpath:custom-config/
  ```
  --spring.config.location=classpath:/custom-config/,file:./custom-config/
  ```

* 설정 위치 검색 순서 (additional-location)
  - 1.file:./custom-config/
  - 2.classpath:custom-config/
  - 3.file:./config/
  - 4.file:./
  - 5.classpath:/config/
  - 6.classpath:/
  ```
  --spring.config.additional-location=classpath:/custom-config/,file:./custom-config/
  ```
  spring.config.additional-location 사용 시 default 위치 보다 우선적으로 검색한다.


### Profile-specific Properties
활성화된 프로파일에 따라 프로퍼티 설정을 사용하려면 다음과 같은 이름으로 프로퍼티 파일을 생성하면 된다. 
```
application-{profile}.properties
```
활성화된 프로파일이 없으면 Environment는 디폴트 프로파일을 로드한다. (application-default.proeprties)  

### Placeholders in Properties
```
app.name=MyApp
app.description=${app.name} is a Spring Boot application
```

### Using YAML Instead of Properties
'스타터'를 사용할 경우 기본으로 제공되므로 그냥 사용하면 되지만 아닌 경우 SnakeYAML 라이브러리를 추가해 줘야 한다.  

#### YAML을 사용하면 어떤 이점이 있는가?
- YAML is easily readable by humans.
- YAML data is portable between programming languages.
- YAML matches the native data structures of agile languages.
- YAML has a consistent model to support generic tools.
- YAML supports one-pass processing.
- YAML is expressive and extensible.
- YAML is easy to implement and use.

추가로 properties를 사용할 경우 application-dev.properties, application-local.properties와 같이 별도의 파일로 관리를 했다면 YAML은 한 파일에서 profile 별 설정이 가능하다. 

### Loading YAML
YamlPropertiesFactoryBean loads YAML as Properties and the YamlMapFactoryBean loads YAML as a Map.

* YAML
```
environments:
	dev:
		url: http://dev.example.com
		name: Developer Setup
	prod:
		url: http://another.example.com
		name: My Cool App
```
* Properties
```
environments.dev.url=http://dev.example.com
environments.dev.name=Developer Setup
environments.prod.url=http://another.example.com
environments.prod.name=My Cool App
```
* YAML
```
my:
servers:
	- dev.example.com
	- another.example.com
```
* Properties
```
my.servers[0]=dev.example.com
my.servers[1]=another.example.com
```

@Value("${property}") 를 사용하는 방법은 계층 구조를 가지거나 리스트 구조를 가지는 프로퍼티에 사용하기에는 번거로운 점이 있다.  
스프링은 Bean 형태로 프로퍼티를 사용할 수 있는 @ConfigurationProperties 를 제공한다.  
```java
package springboot.samples.properties;

import java.util.ArrayList;
import java.util.List;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Component
@ConfigurationProperties(prefix="my")
public class MyProperties {

	private List<String> servers = new ArrayList<String>();

	public List<String> getServers() {
		return servers;
	}

	public void setServers(List<String> servers) {
		this.servers = servers;
	}
}
```
@Component 가 지정되어 있으므로 @Autowired로 가져다 사용하는 방법도 있다. 

#### servlet, filter, listener 에서는 어떻게 Properties를 가져다 사용할까?

### @PropertySource
YAML 파일은 @PropertySource 어노테이션을 사용하여 불러올 수 없다.  
@PropertySource를 사용하려면 properties 파일을 사용해야 한다.  

* 참고 
  Environment 에 custom 리소스를 추가하기 위해 @SpringBootApplication 어노테이션과 함께 @PropertySource 어노테이션을 사용하기도 하는데 스프링 부트에서는 권장하지 않는다. 정확한 이해는 잘 안되는데 auto configuration 할 때 @PropertySource 에 정의된 속성들을 미처 로드하지 못하는 경우가 있는 것으로 보임. 


### Type-safe Configuration Properties

```yaml
my:
  servers:
    - google.com
    - naver.com
```

```java
@Component
@ConfigurationProperties(prefix="my")
public class MyProperties {

	private List<String> servers = new ArrayList<String>();

	public List<String> getServers() {
		return servers;
	}

	public void setServers(List<String> servers) {
		this.servers = servers;
	}
}
```

```java
@Service
public class MyService {
    @Autowired private final MyProperties myProperties;

    public void getServers() {
        return myProperties.getServers();
    }
}
```
* 이 방법은 YAML 설정을 사용할 경우 적합하다. 
* @ConfigurationProperties 어노테이션을 통해 bean 을 생성하지만, 해당 bean 안에 다른 컴포넌트를 inject 하는 것은 권장하지 않는다.  

#### Relaxed Binding
* Environment 프로퍼티들을 @ConfigurationProperties 빈에 매핑할 때 이름이 정확하게 매칭되지 않아도 된다. 

```java
package springboot.samples.properties;

import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.stereotype.Component;

@Component
@ConfigurationProperties(prefix="user-info")
public class UserInfoProperties {

	private String firstName;
	private String middleName;
	private String lastName;
	
	public String getFirstName() {
		return firstName;
	}
	public void setFirstName(String firstName) {
		this.firstName = firstName;
	}
	public String getMiddleName() {
		return middleName;
	}
	public void setMiddleName(String middleName) {
		this.middleName = middleName;
	}
	public String getLastName() {
		return lastName;
	}
	public void setLastName(String lastName) {
		this.lastName = lastName;
	}
}
```

```yaml
user-info:
  firstName: monkey
  middle-name: D
  last_name: luffy
```

* .properties, .yml 파일에서 사용할 경우 'first-name' 과 같은 kebab case 스타일을 권장. 
* prefix 는 '소문자' 와 'kebab case' 로만 사용해야 한다. 
* 스프링 부트에서는 properties 값들이 lower-case kebab format 으로 저장하는 것을 권장.

#### @ConfigurationProperties Validation
@Validated 어노테이션을 지정하면 configuration 클래스에 JSR-303 제약 조건을 적용할 수 있다. 
```java
@ConfigurationProperties(prefix="acme")
@Validated
public class AcmeProperties {

	@NotNull
	private InetAddress remoteAddress;

	// ... getters and setters

}
```

