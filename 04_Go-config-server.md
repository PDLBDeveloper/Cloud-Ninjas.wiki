Let's create our Config Server.

Go [Spring magic box](https://github.com/PDLBDeveloper/MHP-Cloud-Ninjas/wiki/04_Go-config-server)

Service

Dependencies:

Web : web support
JPA : used for h2 embedded db
Actuator : monitor and manage your application
Config Client : client for our config server
Eureka Discovery : service discovery using spring-cloud-netflix and Eureka
Stream Rabbit : messaging with RabbitMQ
ZipKin Client : Zipkin helps gather timing data needed to troubleshoot latency problems in microservice architectures. It manages both the collection and lookup of this data.
Rest : Get all the Rest repositories 👍
What IDE do you use?

Full Service go

open main file
create entity "Reservation"
create RepositoryRestResource "ReservationRepository"
create CommandLineRunner "DummyCommandLineRunner"
create and inject test dummy data
gradle bootRun

Well done. Congratulations 👍
