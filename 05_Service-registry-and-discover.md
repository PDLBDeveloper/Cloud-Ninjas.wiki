Its important to talk to other services without knowing where they live (host, port)!


Let's create our registration service.

Go [Spring magic box](https://start.spring.io/)

## Service
Dependencies:

Config Server : library for config server 

## Step by step
- create config service project
- enable config server 
- add local path/git url for gitclone of configs
- bind message to application

gradle bootRun

Now you can dynamically change configs for every connected service. 
Try change configs for config server.

POST to /refresh

`` 
curl -d{} http://localhost:8000/refresh 
``

Thanks to actuator - properties changed :)

Well done. Congratulations 👍


