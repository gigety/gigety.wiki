# Ecology  

### [[DevOps | DevOps]]
  - Docker - platform as a service (PaaS). 
  - Digital Ocean - Droplets
  - [[Traefik | Traefik]] - Reverse Proxy or Edge Router used in production cluster
  - [[Nginx | Nginx]] - Reverse Proxy for local deployment as well as local docker-compose deployment
  - Docker Swarm - Orchestration for containers. we use docker stack for declarative approach in docker-compose yaml's.

### [[Current OAuth2 Flow Explained | OAuth2 Flow Explained]]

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
* ActiveMQ message broker  

Milestone 1 has been branched off to https://github.com/gigety/gigety/tree/non-reactive-milestone-1.  

#

#### Milestone 2 Goals: 
* eased development / testing and deployment of new features
* improved testing all around 
* new options for scalability
* application monitoring
* enhanced deployment options
* improved tracing
* mobile application  
* reactivity

#### Milestone 2 Technologies: 
* Spring Cloud Gateway 
* Spring 5 Oauth2
* OpenID Connect Flow (Authorization code + PKCE)
* Offload Authorization Server to Keycloak
* Reactive Streams with Back pressure ability
* micro-services: Spring Cloud Native
  * Service Discovery (maybe)
  * Load Balancing (maybe)
  * Tracing 
  * Circuit Breaker (maybe)
  * Configuration as a service (spring-cloud-config)
* Reactive API's
* Adding a Vue client to compare with React. Both JS and Native.
* RSocket for messaging
* Jenkins

### References: 
* [An excellent explanation of Reactive Functional Programming (RFP)](https://blog.danlew.net/2017/07/27/an-introduction-to-functional-reactive-programming/) -> Reactive Streams combined with Functional Operators




