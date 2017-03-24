Create an edge service which is exposed to public. 
Consume our service with help of the eureka discovery.

Let's create our registration client.

Go [Spring magic box](https://start.spring.io/)

## Service
Dependencies:

Eureka discovery : Gonna discover them all
Hystrix : 
Config client : you already know 
Stream Rabbit : 
Zipkin client :
Zuul : proxy
Web : 
HATEOAS :

## Step by step
- create reservation-client project
- enable discovery client
- add config server url and application name
- enable discovery client in carsharing service 

gradle bootRun
> Reservation-client (Edge service) runs on 9999


Go to http://localhost:8761 to see binded services


Thanks to eureka server - services registered :)

Well done. Congratulations 👍


