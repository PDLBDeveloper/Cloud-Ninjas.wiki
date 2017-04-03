Let's create our config server.

Go [Spring magic box](https://start.spring.io/)

## Service
Dependencies:
- Config Server : library for config server 

## Step by step
- create config service project
- enable config server 
- add local path/git url for gitclone of configs https://github.com/FollowJack/carsharing-config.git
- bind message to application

Test it with: 
``
gradle bootRun
``

Now you can dynamically change configs for every connected service. 
Try change configs for config server.
- change a property in git
- POST to /refresh

`` 
curl -d{} http://localhost:8000/refresh 
``

Thanks to actuator - properties changed :)

Well done. Congratulations 👍
