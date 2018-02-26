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


