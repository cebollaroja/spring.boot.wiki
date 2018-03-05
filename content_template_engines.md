## Template Engines

### 스프링 부트에서 제공하는 template engine.
* FreeMarker
* Groovy
* Thymeleaf
* Mustache

JSP 도 사용 가능하지만 임베디드 서블릿 컨테이너에서 동작 시 몇 가지 제약 사항이 존재하므로 사용을 지양 함.  

### mustache 
* build.gradle
```
compile('org.springframework.boot:spring-boot-starter-mustache')
compile('org.springframework.boot:spring-boot-starter-web')
```

* controller.java
```java
import java.util.Map;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;

@Controller
public class MainController {

	@RequestMapping("/")
	public String welcome(Map<String, Object> model) {
		model.put("name", "sala");
		model.put("age", "26");
		return "welcome";
	}
}
```

* /resources/templates/welcome.mustache 
```mustache
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>

<h1>{{name}}</h1>
<h1>{{age}}</h1>
</body>
</html>
```

mustache 스타터 사용 시 template 확장자는 .mustache 이다. .html 을 사용할 경우 404 에러가 발생한다.  
확장자 변경은 properties 를 변경하거나 InternalResourceViewResolver를 오버라이딩 하면 된다.  

* [mustache 사이트](https://mustache.github.io/)
* [mustache 매뉴얼](http://mustache.github.io/mustache.5.html)
* [handlebars 스타터](https://github.com/allegro/handlebars-spring-boot-starter)  
  공식적으로 지원하지는 않지만 mustache를 기반으로 한 wrapper 템플릿으로 많이 사용하는 템플릿 중 하나. 
