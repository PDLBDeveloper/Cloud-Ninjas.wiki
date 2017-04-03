Its important to talk to other services without knowing where they live (host, port)!


Let's create our registration service.

Go [Spring magic box](https://start.spring.io/)

## Service
Dependencies:
- Eureka server : server where microservices can register themselves so others can discover them
- Config client : Get configs from config server

## Step by step
- create eureka service project
- enable eureka server 
- add config server url and application name
- enable discovery client in carsharing service 

gradle bootRun
> Eureka server runs default on 8761


Go to http://localhost:8761 to see binded services


Thanks to eureka server - services registered :)

Well done. Congratulations 👍


