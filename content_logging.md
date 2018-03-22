## Logging
스타터를 사용할 경우 logback 이 기본으로 사용된다. 

### Log Level (logback)
* ERROR
* WARN
* INFO
* DEBUG
* TRACE

* ERROR 위 단계는 FATAL 인데, logback 에서 FATAL은 ERROR 에 포함된다. 

```properties
logging.level.root=WARN
logging.level.org.springframework.web=DEBUG
logging.level.org.hibernate=ERROR
```

### Console Output
디폴트 로그 레벨은 INFO 이다. DEBUG 로 설정하는 방법은 커맨드 라인의 옵션이나 프로퍼티 속성을 통해 지정 가능하다. 
```
$ java -jar myapp.jar --debug
```
* application.properties
```properties
debug=true
```

### Color-coded Output
```properties
spring.output.ansi.enabled=detect (default)
```

### File Output
스프링 부트는 기본적으로 로그를 콘솔에만 출력하고 파일에는 쓰지 않는다. 
* 로그를 파일로 남기려면 logging.file, logging.path 프로퍼티를 설정한다.
```properties
logging.path=/tmp/log
logging.file=${logging.path}/springboot.log
```
logging.file에 이름만 지정하면 현재 디렉토리에 파일이 생성되어 logging.path를 넣었는데 확인 필요.

* 로그 파일은 10MB가 될 때마다 rotate 된다. rotate 되는 파일 사이즈는 logging.file.max-size 프로퍼티를 사용한다. 
```properties
logging.file.max-size=1MB (default 10MB)
```
max-size 초과 시 
```
-rw-rw-r--  1 xxx xxx   5407  2월 26 13:55 springboot.log
-rw-rw-r--  1 xxx xxx   2878  2월 26 13:54 springboot.log.2018-02-26.0.gz
```


* rotate 된 파일들은 logging.file.max-history 설정을 하지 않는 한 무기한 보존된다.
```properties
logging.file.max-history=10
```

* logging은 애플리케이션 구동 시 이른 시점에 초기화 되므로, @ProperySource를 통해 로드할 경우 프로퍼티를 제대로 로드하지 못하므로 주의해야 한다. 


### Custom Log Configuration
스프링 부트에서 제공하는 프로퍼티 설정 외에 별도의 로깅 설정을 사용하고 싶으면 logging.config 프로퍼티에 설정 파일을 지정한다.

Logback 이용 시 logback-spring.xml, logback-spring.groovy, logback.xml, logback.groovy 파일이 로드 된다. 

```properties
logging.config=classpath:logback-spring.xml
```

* logback 이용 시 기존에는 보통 logback.xml 을 많이 이용하는데, 스프링 부트에서는 logback-spring.xml 을 사용하는 것을 권장. 
* 클래스 로딩 이슈가 존재하므로 'executable jar' 형태로 동작할 경우에는 로깅 시스템으로 Java Util Logging 은 사용하지 말 것. 

###  Profile-specific Configuration
```xml
<springProfile name="staging">
	<!-- configuration to be enabled when the "staging" profile is active -->
</springProfile>

<springProfile name="dev, staging">
	<!-- configuration to be enabled when the "dev" or "staging" profiles are active -->
</springProfile>

<springProfile name="!production">
	<!-- configuration to be enabled when the "production" profile is not active -->
</springProfile>
```

* 일반적인 애플리케이션이라면 properties 속성을 지정하는 것만으로도 충분하지만, 규모가 큰 애플리케이션의 경우 로깅 설정이 복잡할 수 있다. 이때는 외부의 설정 파일을 이용하는 것이 좋다. 


### Java Logging Framework
* java.util.logging (jul)
* log4j
* log4j2
* [logback](https://logback.qos.ch/index.html)
* SLF4J
* [Kibana](https://www.elastic.co/products/kibana)- Analyzes and visualizes log files. Some features require payment.
* [Logstash](https://www.elastic.co/products/logstash) - Tool for managing log files.

스프링 부트에서는 기본으로 jul,log4j2, logback 을 제공한다.  
SLF4J 는 다양한 로깅 프레임워크들을 위한 추상 인터페이스를 제공한다.  
즉, slf4j 인터페이스를 통해 로그를 남기도록 구현하면 slf4j를 구현한 어떤 로깅 프레임워크를 사용하든 상관없으며 변경도 자유롭다.  

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private Logger logger = LoggerFactory.getLogger(CustomScheduler.class);

logger.debug("");
```

## Logback

### Log4j 대신 왜 logback을 사용해야 하는가
* 같은 개발자에 의해 log4j를 기반으로 재 작성된 것으로 더 나은 성능과 더 적은 메모리 공간을 필요로 한다.  
* log4j는 몇년간 가장 많이 사용되는 프레임워크 였으므로 log4j를 기반으로 하는 logback 또한 그만큼 검증을 거쳤다고 볼 수 있다. 
* logback-classic은 SLF4J API를 구현하므로 차후 프레임워크 변경 등이 수월하다. 
* logback 은 XML 또는 Groovy 로 작성된 설정 파일을 사용할 수 있다. 
* 설정 파일이 변경되면 자동으로 reloading 하는 기능을 제공한다. 설정을 변경하기 위해 WAS 를 재가동 할 필요가 없다. 
* FileAppender를 통해 파일 서버에 로그를 남기다 파일 서버와 I/O failure 발생 시 로깅을 다시 동작하기 위해 WAS를 재가동 할 필요가 없다. 
* TimeBasedRollingPolicy 또는 maxHistory 속성을 이용하여 아카이브 된 파일을 얼마동안 유지하고 삭제할지 설정할 수 있다. 
* RollingFileAppender 를 통해 아카이브 된 로그 파일을 자동으로 압축한다. 
* 개발, staging, 릴리즈 환경에 따라 별도의 로그 설정 파일을 두어 관리하지 않고 <if><then><else>를 통해 하나의 설정 파일에서 관리할 수 있다. 
* 배포 서버의 로그 레벨을 WARN 으로 설정한 상태에서 문제가 발생하여 좀 더 상세한 로그 확인이 필요한 경우 로그 레벨을 DEBUG로 변경할 경우 로그 분석에 어려움이 있을 수 있다. 이 때는 Filter를 이용하여 로그 레벨을 WARN으로 두고 특정 사용자에게만 로그 레벨을 DEBUG 로 적용할 수 있다. 
* ShiftingAppender는 사용자 또는 특정 조건에 맞게 로그를 분리하여 저장할 수 있다. 
* 예외를 출력할 때 패키징 데이터가 포함된다. 어떤 버전의 라이브러리에서 발생한 것인지를 표시함으로써 확인이 용이하다. 
* jetty, tomcat과 은 서블릿 컨테이너와 통합되어 http-access 로그 기능을 제공한다. 

### Appender
logback은 appedner라고 불리는 컴포넌트들에게 로그 이벤트를 기록하는 일을 위임한다.
* ConsoleAppender
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>


<!-- ConsoleAppender -->
<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder>
    	<pattern>%-4relative [%thread] %-5level %logger{35} - %msg %n</pattern>
    </encoder>
</appender>


<root level="DEBUG">
    <appender-ref ref="STDOUT" />
</root>

</configuration>
```
* FileAppender
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

<!-- FileAppender -->
<appender name="FILE" class="ch.qos.logback.core.FileAppender">
	<!-- 로그를 저장할 파일명. 파일이 존재하지 않으면 생성합니다. -->
	<file>/tmp/springboot/test.log</file>
	<!-- 파일이 존재하면 파일의 끝에 로그를 추가한다. -->
	<append>true</append>
	<!--
		각각의 로그 이벤트를 output stream에 쓴 후 바로 flush 해준다.
		모았다가 한번에 쓰는 것은 중간에 에러가 발생하면 로그 손실 우려가 있으므로 바로 flush 해주는 것이 안전하기는 하지만, 
		그만큼 부하가 증가한다. 성능을 고려하여 설정하는 것이 좋다.   
	 -->
	<immediateFlush>true</immediateFlush>
	<!--
		encoder는 layout과 유사하지만 layout 보다는 encoder를 쓰는 것을 권장.  
	 -->
	<encoder>
		<pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
	</encoder>
</appender>


<root level="DEBUG">
    <appender-ref ref="STDOUT" />
</root>

</configuration>
```
**prudent** 속성  
```
  여러 JVM에서 동일한 로그 파일에 접근하는 경우 file lock을 적용한다. 기본값은 false 이다.  
  true 로 설정할 경우 약 3배 정도의 처리 시간이 더 소요된다. 
```
**Uniquely named files**
```xml
<configuration>

  <!-- Insert the current time formatted as "yyyyMMdd'T'HHmmss" under
       the key "bySecond" into the logger context. This value will be
       available to all subsequent configuration elements. -->
  <timestamp key="bySecond" datePattern="yyyyMMdd'T'HHmmss"/>

  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <!-- use the previously created timestamp to create a uniquely
         named log file -->
    <file>log-${bySecond}.txt</file>
    <encoder>
      <pattern>%logger{35} - %msg%n</pattern>
    </encoder>
  </appender>

  <root level="DEBUG">
    <appender-ref ref="FILE" />
  </root>
</configuration>
```

* RollingFileAppender
```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

	<!-- RollingFileAppender (TimeBasedRollingPolicy) -->	
	<appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
	    <file>logFile.log</file>
	    <rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">

		<!-- daily rollover -->
		<fileNamePattern>logFile.%d{yyyy-MM-dd}.log</fileNamePattern>
		<!-- Daily rollover (at midnight) with automatic GZIP compression of the archived files. <fileNamePattern>/wombat/foo.%d.gz</fileNamePattern> -->
			<!-- each file should be at most 100MB -->
       		<maxFileSize>100MB</maxFileSize>   
			<!-- keep 30 days' worth of history capped at 3GB total size -->
			<!-- 
				아카이브 파일들을 얼마동안 유지할 것인지를 설정. 아래의 경우 30일 보다 이전의 파일드르을 삭제한다. 
				위에서 daily rollover를 설정 하였으므로 maxHistory는 days 값이 되며, monthly rollover면 maxHistory이면 month 값이 된다.  
			-->
			<maxHistory>30</maxHistory>
			<!--
				전체 아카이브 파일들의 용량의 총합을 설정. 용량을 벗어나면 오래된 것부터 삭제.   
			-->
			<totalSizeCap>3GB</totalSizeCap>
	    </rollingPolicy>
	
	    <encoder>
			<pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
	    </encoder>
	</appender> 
	
	<!-- RollingFileAppender (FixedWindowRollingPolicy) -->
	<appender name="FIXED_ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
    	<file>test.log</file>

		<!--
			트리거가 발생할 때마다 minIndex, 와 maxIndex 설정한 만큼 아카이브 파일이 생성된다.  
		 -->
	    <rollingPolicy class="ch.qos.logback.core.rolling.FixedWindowRollingPolicy">
	      	<fileNamePattern>tests.%i.log.zip</fileNamePattern>
	      	<minIndex>1</minIndex>
	      	<maxIndex>3</maxIndex>
	    </rollingPolicy>

		<!-- 5MB가 될 때마다 tests.0.log.zip, tests.1.log.zip ... 과 같이 아카이브를 생성하도록 하는 트리거 (bytes, kilobytes, megabytes or gigabytes ) -->
	    <triggeringPolicy class="ch.qos.logback.core.rolling.SizeBasedTriggeringPolicy">
	      	<maxFileSize>5MB</maxFileSize> <!-- default 10MB -->
	    </triggeringPolicy>
	    
	    <encoder>
	      	<pattern>%-4relative [%thread] %-5level %logger{35} - %msg%n</pattern>
	    </encoder>
  	</appender>
	
	
	<root level="DEBUG">
	    <appender-ref ref="ROLLING" />
	</root>

</configuration>
```

* SocketAppender
* SSLSocketAppender
* SMTPAppender
* DBAppender
* SyslogAppedner
* SifitingAppender
* AsyncAppender

### Configuration

**Automatic printing of status messages in case of warning or errors**  
logback 자체에 대한 상태 메시지를 보여줄지를 설정합니다.
```xml
<configuration debug="true"> 
</configuration>
```

**Automatically reloading configuration file upon modification**   
운영중인 서비스에서 에러 발생 시 좀 더 자세한 정보 확인이 필요한 경우 로그 레벨을 조절할 필요가 있다.  
이 기능을 통해 서비스 재시작 없이도 변경 시 자동으로 설정을 다시 읽어 들일 수 있다.   
```xml
<configuration scan="true" scanPeriod="30 seconds" > <!--milliseconds, seconds, minutes or hours-->
  ...
</configuration> 
```

**Variable substitution**  
```xml
<configuration>

  <property name="USER_HOME" value="/home/sebastien" />

  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
    <file>${USER_HOME}/myApp.log</file>
   
  </appender>

</configuration>
```
```xml
<configuration>

  <property file="src/main/java/chapters/configuration/variables1.properties" />

  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
     <file>${USER_HOME}/myApp.log</file>
   </appender>

</configuration>
```
```xml
<configuration>

  <property resource="resource1.properties" />

  <appender name="FILE" class="ch.qos.logback.core.FileAppender">
     <file>${USER_HOME}/myApp.log</file>
   </appender>

</configuration>
```
### Logger
**additivity**  
```xml
<logger name="org.springframework" level="INFO" additivity="false">
```
default 인 additivity = "true" 일 경우 위 로거는 org.springframework 패키지의 하위 로그들도 모두 출력하지만,   
false 이면 org.springframework 패키지에 해나 로그만을 출력한다.


### Encoder 
**pattern**  
```xml
<pattern>%d [%thread] [%-5level] %logger.%method - %msg %F:%L %n</pattern>

2018-03-22 14:11:39,875 [pool-1-thread-1] [INFO ]  springboot.samples.LogScheduler.printLog - INFO LogScheduler.java:18 
```

### Example
* profile이 'dev' 이면 console에 로그를 출력하고, 'prod' 이면 파일에 로그를 쌓는다. 
* 10분에 한번씩 설정을 자동으로 갱신하도록 한다. 

```xml
<?xml version="1.0" encoding="UTF-8"?>

<configuration scan="true" scanPeriod="5 minutes" debug="true">
	
	<!-- property -->
	<property name="LOG_HOME" value="/tmp/smtw" />

	<springProfile name="dev">
		<property name="LOG_LEVEL" value="DEBUG" />
		<property name="LOG_APPENDER" value="CONSOLE" />
	</springProfile>
	
	<springProfile name="prod">
		<property name="LOG_LEVEL" value="INFO" />
		<property name="LOG_APPENDER" value="ROLLING" />
	</springProfile>

	<!-- appender -->
	<appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
	    <encoder>
	    	<pattern>%d [%thread] %highlight([%-5level]) %logger.%method - %msg %F:%L %n</pattern>
	    </encoder>
	</appender>
	
	<appender name="ROLLING" class="ch.qos.logback.core.rolling.RollingFileAppender">
	    <file>${LOG_HOME}/smtw.app.log</file>
    	<rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
	      	<fileNamePattern>smtw-%d{yyyy-MM-dd}.%i.log</fileNamePattern>
	       	<maxFileSize>10MB</maxFileSize>    
	       	<maxHistory>30</maxHistory>
	       	<totalSizeCap>10GB</totalSizeCap>
    	</rollingPolicy>
	    <encoder>
			<pattern>%d [%thread] %highlight([%-5level]) %logger.%method - %msg %F:%L %n</pattern>
	    </encoder>
	</appender>
	
	<!-- logger -->
	<logger name="com.test.smtw" level="${LOG_LEVEL}" />
	
	<root level="INFO">          
    	<appender-ref ref="${LOG_APPENDER}" />
  	</root>

</configuration> 
```