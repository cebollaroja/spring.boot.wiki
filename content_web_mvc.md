## Spring Web MVC Framework
### HttpMessageConverters
스프링 MVC는 HTTP 요청과 응답을 컨버팅 해주는 HttpMessageConverter 인터페이스를 제공한다.  
MappingJackson2HttpMessageConverter의 경우 Object를 JSON으로 컨버팅 해주는 역할을 한다.  
XML, String, JAXB, RSS 등 다양한 컨버터가 기본으로 제공되는데, 사용자가 임의로 컨버터를 추가하는 것도 가능하다. 
```java
import org.springframework.boot.autoconfigure.web.HttpMessageConverters;
import org.springframework.context.annotation.*;
import org.springframework.http.converter.*;

@Configuration
public class MyConfiguration {

	@Bean
	public HttpMessageConverters customConverters() {
		HttpMessageConverter<?> additional = ...
		HttpMessageConverter<?> another = ...
		return new HttpMessageConverters(additional, another);
	}

}
```

* org.codehaus 모듈 대신 com.fastxml 모듈 사용 
* https://github.com/FasterXML 에서 fastxml 모듈들을 확인 가능. (ex, jsr310 같이 datetime 을 변환해주는 모듈들 제공)

### Custom JSON Serializers and Deserializers
jackson 을 이용하여 JSON 데이터를 serialize, deserialize 할 때, 데이터를 customize 하고 싶을 때 JsonSerializer 와 JsonDeserializer 클래스를 사용하면 된다. 스프링 부트에서는 @JsonComponent 를 통해 간편하게 bean으로 등록해 준다. 

```java
package springboot.samples.context;

import java.io.IOException;

import org.springframework.boot.jackson.JsonComponent;

import com.fasterxml.jackson.core.JsonGenerator;
import com.fasterxml.jackson.core.JsonParser;
import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.core.TreeNode;
import com.fasterxml.jackson.databind.DeserializationContext;
import com.fasterxml.jackson.databind.JsonDeserializer;
import com.fasterxml.jackson.databind.JsonSerializer;
import com.fasterxml.jackson.databind.SerializerProvider;

import springboot.samples.domain.User;

@JsonComponent
public class UserJsonSerializer {

	public static class UserSerializer extends JsonSerializer<User> {

		@Override
		public void serialize(User user, JsonGenerator gen, SerializerProvider serializers) throws IOException {
			// TODO Auto-generated method stub
			gen.writeStartObject();
			gen.writeStringField("name", user.getName());
			gen.writeStringField("value", Integer.toHexString(user.getValue()));
			gen.writeEndObject();
		}
	}
	
	public static class UserDeserializer extends JsonDeserializer<User> {

		@Override
		public User deserialize(JsonParser jsonParser, DeserializationContext ctxt) throws IOException, JsonProcessingException {
			// TODO Auto-generated method stub
			TreeNode treeNode = jsonParser.getCodec().readTree(jsonParser);

			User user = new User();
			user.setName(treeNode.get("name").toString());
			user.setValue(Integer.decode(treeNode.get("value").toString()));
			
			return user;
		}
	}
}
```

### MessageCodesResolver
* 다시 정리 할 것.

### Static Content
부트는 클래스패스 내에 정적 컨텐츠를 위한 /static 디렉토리를 제공한다. (/public or /resources or /META-INF/resources)  
WebMvcConfigurer 를 추가하거나 addResourceHandlers 를 오버라이딩 하여 customize 할 수 있다. 

기본적으로 리소스들은 /** 로 매핑 된다. 패턴을 변경하고 싶을 경우 아래와 같이 패턴을 지정한다.
```properties
spring.mvc.static-path-pattern=/resources/**
```
리소스의 위치를 변경하고 싶을 경우 아래와 같이 프로퍼티를 설정한다. 
```properties
spring.resources.static-locations=[/META-INF/resources/, /resources/, /static/, /public/]
```
* default location   
  classpath:/META-INF/resources/  
  classpath:/resources/  
  classpath:/static/  
  classpath:/public/  

* jar 형태로 패키징 할 경우 /src/main/webapp 디렉토리를 사용하지 말 것. webapp는 war 패키징 때에만 사용된다. 

### Welcome Page
부트는 static welcome 페이지와 templated welcom 페이지를 모두 지원합니다. 
부트는 static content 위치에 있는 index.html 파일을 찾고, 없으면 template 위치에서 찾는다. 


### Custom Favicon
static content 위치나 classpath 내에 favicon.ico 파일이 존재한다면 해당 파일을 사용한다. 

### Path Matching and Content Negotiation
스프링 MVC는 HTTP 요청과 핸들러를 매핑해주는 역할을 하는데, 기본적으로 suffix 패턴 매칭을 비활성화 한다.  
즉, "GET /projects/spring-boot.json" 은 @GetMapping("/projects/spring-boot") 매핑에 매칭되지 않는다.  
과거에는 브라우저에서 "Accept" 헤더를 올바르게 인식하도록 명확하게 하기 위해서 사용했지만 현재는 굳이 사용할 필요가 없다.  
Query String은 별개. 


### [Template Engines](https://github.com/cebollaroja/spring.boot/wiki/content_template_engines#template-engines)





