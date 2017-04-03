What happens when no service available. We have to be failure tolerant.

Let's create a circuit breaker.

We use our last project (client).

## Step by step
- enable client for circuit breaker
- add fallback method

Cut of carsharing-reservation-service 

Go to: http://localhost:9999/reservations/names/

See the mighty empty list.

Thanks to hystrix - faulback strategy implemented :)

Well done. Congratulations 👍
