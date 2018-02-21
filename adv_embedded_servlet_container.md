## Embedded Servlet Container
### Servlets, Filters, Listeners
#### 1. ServletRegistrationBean, FilterRegistrationBean, ServletListenerRegistrationBean를 사용하는 방법 

#### MyServlet.java
```java
package springboot.samples.context.servlet;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

/**
 * Servlet implementation class MyServlet
 */
public class MyServlet extends HttpServlet {
	private static final long serialVersionUID = 1L;
       
    /**
     * @see HttpServlet#HttpServlet()
     */
    public MyServlet() {
        super();
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see HttpServlet#doGet(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		System.out.println("##### doGet()");
		// TODO Auto-generated method stub
		response.getWriter().append("Served at: ").append(request.getContextPath());
	}

	/**
	 * @see HttpServlet#doPost(HttpServletRequest request, HttpServletResponse response)
	 */
	protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
		System.out.println("##### doPost()");
		// TODO Auto-generated method stub
		doGet(request, response);
	}

}
```

#### MyFilter.java
```java
package springboot.samples.context.filter;

import java.io.IOException;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;

/**
 * Servlet Filter implementation class MyFilter
 */
public class MyFilter implements Filter {

    /**
     * Default constructor. 
     */
    public MyFilter() {
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see Filter#destroy()
	 */
	public void destroy() {
		// TODO Auto-generated method stub
	}

	/**
	 * @see Filter#doFilter(ServletRequest, ServletResponse, FilterChain)
	 */
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
		// TODO Auto-generated method stub
		// place your code here

		System.out.println("## doFilter()");
		// pass the request along the filter chain
		chain.doFilter(request, response);
	}

	/**
	 * @see Filter#init(FilterConfig)
	 */
	public void init(FilterConfig fConfig) throws ServletException {
		// TODO Auto-generated method stub
	}

}
```

#### MySecondFilter.java
```java
package springboot.samples.context.filter;

import java.io.IOException;
import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;

/**
 * Servlet Filter implementation class MySecondFilter
 */
public class MySecondFilter implements Filter {

    /**
     * Default constructor. 
     */
    public MySecondFilter() {
        // TODO Auto-generated constructor stub
    }

	/**
	 * @see Filter#destroy()
	 */
	public void destroy() {
		// TODO Auto-generated method stub
	}

	/**
	 * @see Filter#doFilter(ServletRequest, ServletResponse, FilterChain)
	 */
	public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain) throws IOException, ServletException {
		// TODO Auto-generated method stub
		// place your code here

		System.out.println("## MySecondFilter - doFilter()");
		// pass the request along the filter chain
		chain.doFilter(request, response);
	}

	/**
	 * @see Filter#init(FilterConfig)
	 */
	public void init(FilterConfig fConfig) throws ServletException {
		// TODO Auto-generated method stub
	}

}
```

#### MyServletContextListener.java
```java
package springboot.samples.context.listener;

import javax.servlet.ServletContextEvent;
import javax.servlet.ServletContextListener;

/**
 * Application Lifecycle Listener implementation class MyServletContextListener
 *
 */
public class MyServletContextListener implements ServletContextListener {

    /**
     * Default constructor. 
     */
    public MyServletContextListener() {
        // TODO Auto-generated constructor stub
    }

	/**
     * @see ServletContextListener#contextDestroyed(ServletContextEvent)
     */
    public void contextDestroyed(ServletContextEvent sce)  { 
         // TODO Auto-generated method stub
    	System.out.println("## context destroyed()");
    }

	/**
     * @see ServletContextListener#contextInitialized(ServletContextEvent)
     */
    public void contextInitialized(ServletContextEvent sce)  { 
         // TODO Auto-generated method stub
    	System.out.println("## context initialized()");
    }
	
}
```

#### ServletContainerConfig.java
```java
package springboot.samples.config;

import javax.servlet.Filter;
import javax.servlet.Servlet;
import javax.servlet.ServletContextListener;

import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.boot.web.servlet.ServletListenerRegistrationBean;
import org.springframework.boot.web.servlet.ServletRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import springboot.samples.context.filter.MyFilter;
import springboot.samples.context.filter.MySecondFilter;
import springboot.samples.context.listener.MyServletContextListener;
import springboot.samples.context.servlet.MyServlet;

@Configuration
public class ServletContainerConfig {

	@Bean
	public ServletRegistrationBean<Servlet> myServletBean() {
		ServletRegistrationBean<Servlet> bean = new ServletRegistrationBean<>();
		
		bean.setServlet(new MyServlet());
//		bean.setOrder(1);
		bean.addUrlMappings("/hello");
		
		return bean;
	}
	
	@Bean
	public FilterRegistrationBean<Filter> myFilterBean() {
		FilterRegistrationBean<Filter> bean = new FilterRegistrationBean<>();
		
		bean.setFilter(new MyFilter());
		bean.setOrder(1);
		bean.addUrlPatterns("/*");
		
		return bean;
	}
	
	@Bean
	public FilterRegistrationBean<Filter> mySecondFilterBean() {
		FilterRegistrationBean<Filter> bean = new FilterRegistrationBean<>();
		
		bean.setFilter(new MySecondFilter());
		bean.setOrder(2);
		bean.addUrlPatterns("/*");
		
		return bean;
	}
	
	@Bean
	public ServletListenerRegistrationBean<ServletContextListener> myServletContextListener() {
		ServletListenerRegistrationBean<ServletContextListener> bean = new ServletListenerRegistrationBean<>();
		
		bean.setListener(new MyServletContextListener());
		
		return bean;
	}
}
```

#### 로그 확인 
```
2018-02-19 16:10:08.003  INFO 12304 --- [ost-startStop-1] o.s.web.context.ContextLoader            : Root WebApplicationContext: initialization completed in 871 ms
2018-02-19 16:10:08.118  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'characterEncodingFilter' to: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'hiddenHttpMethodFilter' to: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'httpPutFormContentFilter' to: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'requestContextFilter' to: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'myFilter' to urls: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.FilterRegistrationBean   : Mapping filter: 'mySecondFilter' to urls: [/*]
2018-02-19 16:10:08.119  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.ServletRegistrationBean  : Servlet myServlet mapped to [/hello]
2018-02-19 16:10:08.120  INFO 12304 --- [ost-startStop-1] o.s.b.w.servlet.ServletRegistrationBean  : Servlet dispatcherServlet mapped to [/]
```

#### 2. @WebServlet, @WebFilter, @WebListener 를 사용하는 방법 
* 위 어노테이션을 사용하려면 @ServletComponentScan 을 선언해야 한다.
* 위 어노테이션은 spring에서 제공하는 것이 아니라 servlet 3 에서 제공하는 어노테이션이다. 

#### SampleFilter.java
```java
@WebFilter(urlPatterns = "/*")
public class SampleFilter implements Filter {

}
```

#### SampleServlet.java
```java
@WebServlet
public class SampleServlet extends HttpServlet {

}
```

#### SampleServletRequestListener.java
```java
@WebListener
public class SampleServletRequestListener implements ServletRequestListener {

}
```

#### SpringbootSamplesServletFilterListenerApplication.java
```java
package springboot.samples;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.web.servlet.ServletComponentScan;

@SpringBootApplication
@ServletComponentScan(basePackages = {
		"springboot.samples.context.servlet",
		"springboot.samples.context.filter",
		"springboot.samples.context.listener"
})
public class SpringbootSamplesServletFilterListenerApplication {

	public static void main(String[] args) {
		SpringApplication.run(SpringbootSamplesServletFilterListenerApplication.class, args);
	}
}
```

### 어떤 방법을 사용해야 할까? 
* 개인 취향이지 않을까 싶은데 관리적인 측면에서 1번이 좀 더 명확하지 않나 생각해 봄. 
* filter 나 listener 에서 @Autowired를 사용하려면 2번 방법이 편하긴 한데 ...
