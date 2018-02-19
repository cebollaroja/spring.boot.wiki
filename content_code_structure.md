## Code Structure
* 스프링 부트에서는 정해진 구조가 있는 것은 아니지만 default package 사용은 지양해야 한다. 
* default package를 사용할 경우 @ComponentScan, @EntityScan, @SpringBootApplication 사용 시 모든 jar의 모든 클래스를 읽는 문제가 있다. 

#### 1.5 layout
```
com
 +- example
     +- myproject
         +- Application.java
         |
         +- domain
         |   +- Customer.java
         |   +- CustomerRepository.java
         |
         +- service
         |   +- CustomerService.java
         |
         +- web
             +- CustomerController.java
```

#### 2.0 layout
```
com
 +- example
     +- myapplication
         +- Application.java
         |
         +- customer
         |   +- Customer.java
         |   +- CustomerController.java
         |   +- CustomerService.java
         |   +- CustomerRepository.java
         |
         +- order
             +- Order.java
             +- OrderController.java
             +- OrderService.java
             +- OrderRepository.java
```

* 레퍼런스 문서에 나와 있는 layout 을 보면 위와 같이 차이점이 있는데, 기존에 많이 사용되던 1.5 layout 에서 2.0 layout으로 변경된 이유가 뭘까? 아마도 microservice 때문이 아닐까 생각된다. MSA에서는 도메인을 적절히 나누는 것이 중요한데 1.5 layout 보다는 2.0 layout 이 차후 도메인으로 분리하기가 수월해서가 아닐까라는 추측을 해본다. 
