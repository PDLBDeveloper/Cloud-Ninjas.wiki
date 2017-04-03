## Login Web
Login here: https://login.run.pivotal.io/

Introduction to web services
- Development
- Marketplace

## Login to CLI
``` 
cf --version
cf login -a api.run.pivotal.io
// enter your email 
// enter your password
```

## Push into Cloud Foundry
Repository for hello world nodejs app: 

git clone https://github.com/FollowJack/Cloud-Ninja.git

Time is come to push that app:
``` 
cf push
``` 
Details (app name, memory size, path to jar, etc.) about the app are described in manifest.yml .

Automatic build pack detection will do the rest and build our app onto the servers.

## Monitor App
- See pivotal web overview.
- See logs.
- See running app.


Thanks to cloud foundry - cloud enabled :)

Well done. Congratulations 👍
