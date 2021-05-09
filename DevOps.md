## [[CI / CD | ContinuousIntegrationAndDelivery]]

## Local Non-Docker deployment for api development phases
* ```brew services start mysql```
* ```brew services start redis```
* ```mongod```
* ```brew services nginx```
* Build and deploy gigety-reactjs as you wish
* Build and deploy gigety-web-api as you wish using main/resources/application.yml file adjust to local profile
* Build and deploy gigety-user-registration as wish using main/resources/application.yml file adjust to local profile

### Local Docker Deployment
For local environment we use docker-compose.  
```docker-compose up``` - starts following services
```
gigety_nginx_1           - nginx proxy server
gigety-user-registration - spring boot authorization / authentication server, includes its own front end for user magt
gigety-web-api           - spring boot web api server
gigety-mysql     - mysql server 
gigety-redis             - redis cache server - currently used by both gigety-user-registration  for locked users and gigety-web-api for oauth providers
gigety-reactjs           - front end reactjs application
  
```

### Production swarm deployment 
1) A prod.yml is created:  
```docker-compose -f docker-compose.yml -f docker-compose.prod.yml -f docker-compose.prod.stack.yml config > prod.yml```
2) prod.yml is deployed:  
```docker stack deploy -c prod.yml gigety```

#### Note:  
Currently I create the prod.yml on my local environment, then sftp the prod.yml to production.  
Using docker secrets files requires me to do a global replace of /Users/samuelsegal/git/gigety to /root. I do this using vim with following vim command:
```:%s/Users\/samuelsegal\/git\/gigety\//root//g```


