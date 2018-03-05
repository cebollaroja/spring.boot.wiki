## Internalization (i18n)
### properties를 이용하는 방법 
```properties
# INTERNATIONALIZATION (MessageSourceProperties)
spring.messages.always-use-message-format=false # Whether to always apply the MessageFormat rules, parsing even messages without arguments.
spring.messages.basename=messages # Comma-separated list of basenames (essentially a fully-qualified classpath location), each following the ResourceBundle convention with relaxed support for slash based locations.
spring.messages.cache-duration= # Loaded resource bundle files cache duration. When not set, bundles are cached forever. If a duration suffix is not specified, seconds will be used.
spring.messages.encoding=UTF-8 # Message bundles encoding.
spring.messages.fallback-to-system-locale=true # Whether to fall back to the system Locale if no files for a specific Locale have been found.
spring.messages.use-code-as-default-message=false # Whether to use the message code as the default message instead of throwing a "NoSuchMessageException". Recommended during development only.
```

### @Configuration을 이용하는 방법 (+ mustache)
* 쿠키에 언어 설정 정보를 저장하며 쿠키가 없으면 한국어가 기본 설정 
* messages 는 주기적으로 reload 하도록 설정 

LocaleConfig.java
```java


import java.util.Locale;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.support.ReloadableResourceBundleMessageSource;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.i18n.CookieLocaleResolver;
import org.springframework.web.servlet.i18n.LocaleChangeInterceptor;
import org.springframework.web.servlet.view.mustache.jmustache.LocalizationMessageInterceptor;

@Configuration
public class LocaleConfig implements WebMvcConfigurer {

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
	registry.addInterceptor(localeChangeInterceptor());
	WebMvcConfigurer.super.addInterceptors(registry);
    }

    @Bean
    public LocaleChangeInterceptor localeChangeInterceptor() {
        LocaleChangeInterceptor localeChangeInterceptor = new LocaleChangeInterceptor();
        localeChangeInterceptor.setParamName("language");
        return localeChangeInterceptor;
    }
	
    @Bean(name = "localeResolver")
    public CookieLocaleResolver localeResolver() {
        CookieLocaleResolver localeResolver = new CookieLocaleResolver();
        localeResolver.setDefaultLocale(Locale.KOREAN);
        localeResolver.setCookieName("testLocale");
        localeResolver.setCookieMaxAge(604800);
        return localeResolver;
    }

    @Bean
    public ReloadableResourceBundleMessageSource messageSource() {
        ReloadableResourceBundleMessageSource messageSource = new ReloadableResourceBundleMessageSource();
        messageSource.setBasename("classpath:i18n/messages");
        messageSource.setCacheSeconds(60); //reload messages every 60 seconds
        return messageSource;
    }
}
```
MainController.java
```java
@Controller
public class MainController {

	@GetMapping("/")
	public String welcome() {
		return "welcome";
	}
}
```

welcome.mustache
```html
<a href="?language=ko">ko</a>
<a href="?language=en">en</a>
<br/>
<br/>

<h1>{{#i18n}}welcome{{/i18n}}</h1>

```



#### mustache 사용 시 추가 작업 
* [mustache-spring-view](https://github.com/sps/mustache-spring-view)  

build.gradle
```
compile('com.github.sps.mustache:mustache-spring-view:1.4')
```
LocaleConfig.java
```java
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
	...
	registry.addInterceptor(i18nMessageInterceptor());
        ...
    }

    @Bean
    public LocalizationMessageInterceptor i18nMessageInterceptor() {
        LocalizationMessageInterceptor localizationInterceptor = new LocalizationMessageInterceptor();
        localizationInterceptor.setLocaleResolver(localeResolver());
        localizationInterceptor.setMessageSource(messageSource());
        return localizationInterceptor;
    }
```
welcome.mustache
* {{#i18n}}messages-key{{/i18n}} 형태로 표시.


### 코드 내에서 사용하는 방법 
messages_ko.properties
```properties
invalid_min_max_value=\uC785\uB825\uAC12\uC740 {0} \uC774\uC0C1\uC774\uACE0 {1} \uC774\uD558\uC774\uC5B4\uC57C \uD569\uB2C8\uB2E4.
```
messages_en.properties
```properties
invalid_min_max_value=The value should be between {0} and {1}.
```
MessageByLocaleService.java
```java
public interface MessageByLocaleService {
	public String getMessage(String code);
	public String getMessage(String code, Object[] args);
}

```
MessageByLocaleServiceImpl.java
```java
import java.util.Locale;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.MessageSource;
import org.springframework.context.i18n.LocaleContextHolder;
import org.springframework.stereotype.Component;

@Component
public class MessageByLocaleServiceImpl implements MessageByLocaleService {

	@Autowired MessageSource messageSource;
	
	@Override
	public String getMessage(String code) {
		Locale locale = LocaleContextHolder.getLocale();
		return messageSource.getMessage(code, null, locale);
	}

	@Override
	public String getMessage(String code, Object[] args) {
		Locale locale = LocaleContextHolder.getLocale();
		return messageSource.getMessage(code, args, locale);
	}
}
```
MainController.java
```java
@Controller
public class MainController {

	@Autowired MessageByLocaleService messageService;
	
	@GetMapping("/")
	public String welcome() {
		
		System.out.println(messageService.getMessage("invalid_min_max_value", new Integer[] {10, 20}));
		
		return "welcome";
	}
}

```
