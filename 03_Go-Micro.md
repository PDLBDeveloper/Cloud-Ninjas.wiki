
Let's create our product registry microservice.

Go [Spring magic box ](http://start.spring.io/) 

## Service 
Dependencies:
- Web : web support
- JPA : used for h2 embedded db
- H2: embedded db
- Actuator :  auditing, health and metrics gathering can be automatically applied to your application
- Config Client : client for our config server
- Eureka Discovery : service discovery using [spring-cloud-netflix](https://github.com/spring-cloud/spring-cloud-netflix) and [Eureka](https://github.com/Netflix/eureka)
- Stream Rabbit : messaging with RabbitMQ
- ZipKin Client : [Zipkin](https://github.com/openzipkin/zipkin) helps gather timing data needed to troubleshoot latency problems in microservice architectures. It manages both the collection and lookup of this data.
- Rest : Get all the Rest repositories 👍 

## Step by step
- create entity "Product" 
- create RepositoryRestResource "ProductRegistry"
- create CommandLineRunner "DummyCommandLineRunner"
- create and inject test dummy data 

gradle bootRun

Thanks to spring boot - our product registration service is ready in nearly no time.
Well done. Congratulations 👍 
