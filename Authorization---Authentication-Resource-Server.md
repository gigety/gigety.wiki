The Authorization / Authentication Resource Server is a separate SpringBoot server running in its own container named gigety-user-registration. 

Data for users info is stored in a mysql database which runs in its own container. A Redis cache server is used for locked user accounts.   

It's front end is made up [Thymeleaf template pages](https://github.com/gigety/gigety/tree/master/gigety-user-registration/src/main/resources/templates) included in the Spring Boot Application.  

The plan is to host this via its own url such as https://auth.gigety.com or maybe even https://samo-auth.com.  
Currently it is hosted on same domain as web-api at https://gigety.com/ur  

It's user management pages can be access via http://gigety-local/ur  using test credentials:
```
user: test@test.com 
password: password
```  