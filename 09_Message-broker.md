Let's create a message broker.

## Step by step
- enable client for messages
- create method which pushes reservation messages
- enable receiver (carsharing-reservation-service) for messages
- create message processor which handles incoming messages and stores them to db

- start rabbitmq server

POST to 
> http://localhost:9999/reservations 
> //with body 
> { "reservationName" : "MHP AWESOME" }

Thanks to hystrix - faulback strategy implemented :)

Well done. Congratulations 👍
