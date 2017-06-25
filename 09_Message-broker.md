Let's create a message broker.

## Step by step
- enable client for messages
- create method which pushes product messages
- enable receiver (product-registry-service) for messages
- create message processor which handles incoming messages and stores them to db

- start rabbitmq server

POST to 
```
http://localhost:9999/products 
//with body 
{ "productName" : "Porsche AG AWESOME" }
```

Thanks to rabbitmq - messages are send :)

Well done. Congratulations 👍
