Create an edge service which is exposed to public. 
Then consume our service with help of the eureka discovery.

Let's create our registration client.

Go [Spring magic box](https://start.spring.io/)

## Service
Dependencies:
- Eureka discovery : library for discovery of other registered services - gonna discover them all
- Hystrix : latency and fault tolerance library (circuit breaker)
- Config client : client for config server
- Stream Rabbit : messaging with rabbitmq
- Zipkin client : Zipkin is a distributed tracing system. It helps gather timing data needed to troubleshoot latency problems in microservice architectures. It manages both the collection and lookup of this data
- Zuul : enable dynamic routing, monitoring, resiliency and security
- Web : web support
- HATEOAS : Hypermedia As The Engine Of Application State

## Step by step
- create reservation-client project
- add application properties for name and config uri
- change application to bootstrap.properties
- enable discovery client
- enable zuul proxy

gradle bootRun
> Reservation-client (Edge service) runs on 9999

Go to http://localhost:9999/carsharing-reservation-service/reservations to see reservations

Thanks to zuul proxy - exposed public service created :)

Well done. Congratulations 👍 

