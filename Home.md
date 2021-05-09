# Ecology  

### [[DevOps | DevOps]]
  - Docker - platform as a service (PaaS). 
  - Digital Ocean - Droplets
  - [[Traefik | Traefik]] - Reverse Proxy or Edge Router used in production cluster
  - [[Nginx | Nginx]] - Reverse Proxy for local deployment as well as local docker-compose deployment
  - Docker Swarm - Orchestration for containers. we use docker stack for declarative approach in docker-compose yaml's.

### [[OAuth2 Flow Explained | OAuth2 Flow Explained]]

### [[Gigety's Authorization / Resource Server  | Authorization / Authentication Resource Server]]
 - Spring Boot / Spring Security  
 - Thymeleaf  
 - MySQL  
 - Redis Cache server  

### Web App API  
 - Spring Boot / Spring Data / Spring Security / Spring REST 
 - Mongodb - for the less sensitive application data. Geospatial features of mongo also are utilized
 - Redis Cache Server  
 - MySQL - for sensitive user account info
 - Google GeoLocation API

### Web Client 
   - Reactjs  
   - Redux
   - Semantic UI  

### Messaging Server and Client 
* spring-boot-starter-websocket  
* Mongodb
* react-stomp / SockJs

The first milestone has been branched off to https://github.com/gigety/gigety/tree/gigety-non-reactive.  

#

#### Milestone 2 Goals: 
* eased development / testing and deployment of new features
* improved testing all around 
* new options for scalability
* application monitoring
* enhanced deployment options
* improved tracing
* mobile application  


#### Milestone 2 Technologies: 
* Spring Cloud Gateway 
* Spring 5 Oauth2
* OpenID Connect Flow (Authorization code + PKCE)
* Offload Authorization Server to Keycloak
* Reactive Streams with Back pressure ability
* microservices: Spring Cloud Native
  * Service Discovery (maybe)
  * Load Balancing (maybe)
  * Tracing 
  * Circuit Breaker (maybe)
  * Configuration (maybe)
* Reactive API's
* Adding a Vue client to compare with React. Both JS and Native.
* RSocket for messaging
* Jenkins

Some current features include:  
* social login
* oauth2 
* geolocation 
* messaging over web sockets
* SPA
* container orchestration.  

### Current Technologies 
* Docker / Docker Swarm
* Traefik / Lets Encrypt / Digital Ocean
* Nginx (used in local environment in place of Traefik for reference purposes)
* Spring Boot
* Spring Security
* Spring Data
* Spring Web / Rest
* Oauth2 / JWT
* MongoDB
* MySQL
* Redis Cache Server
* ReactJS / Redux
* ActiveMQ Message Broker. 
* Web Sockets / STOMP
* Google Geolocation API

#



