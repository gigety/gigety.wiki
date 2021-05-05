## Authorization_code flow or grant type:
* Build the authorization URL and redirect the user to the authorization server
* After the user is redirected back to the client, verify the state matches
* Exchange the authorization code for an access token



## [[Gigety-Web-API | https://github.com/gigety/gigety/tree/master/gigety-web-api]]

Current Gigety API is protected via OAuth2 using JWT tokens. This is a stateless workflow that follows the [[authorization_code authorization grant type | https://oauth.net/2/grant-types/authorization-code/]]. As new services are growing to accommodate new ideas, Gigety has found a need to hand off security concerns to the gateway. Amongst other enhancements a plan is in effect to ease these service / feature deployments with safety in mind. 🙂
### Common Flow  
* As a contract just settled a user wants to access gigety to check for potential future gigs.  
* User chooses a login and is redirected to the chosen one of [[many configured | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/resources/application-prod.yml#L29]] authorization servers, this server provides a page to log the user in as well as  ask the user for permission to allow gigety-web-api to use the login to access its configured resources, currently this is just the users email. 
* Once the user confirms permission and says ok, they are redirected back to the configured redirect uri with an authorization_code that is given to the confidential gigety-web-api application from the [[configured | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/resources/application-prod.yml#L29]] authorization provider (google, facebook, gigety auth / resource server) that is chosen to be used by end user. Here the request state parameter is checked to be the same as the one sent in original redirect. Then the authorization code is redirected back to authorization server in order to obtain an access token that is sent back to gigety-web-api 
* Then gigety-web-api creates another JWT token for the javascript client application to use as an access token for the end user (resource owner). In the future we should probably implement some sort of [[Proof Key for Code of Exchange | https://oauth.net/2/pkce/]] here.
* All requests to the api go through a [[configured | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/java/com/gigety/web/api/conf/SecurityConfiguration.java#L111]] 
 [[JWT Authentication 'OncePerRequest' Filter | https://github.com/gigety/gigety/blob/25e6c218b7d642146e928fa226e7666ea31375a4/gigety-web-api/src/main/java/com/gigety/web/api/security/JwtAuthenticationFilter.java#L29]]
* In this filter the jwt is decoded in order to obtain the user email defined in payload to get the user detailed information from database as well as set the authentication for this given request, this is how our API is stateless, as the user info is embedded in each request via the digitally signed JSON Web Token (JWT)

* JWT tokens are created, validated, and read in the [[JWTTokenProvider | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/java/com/gigety/web/api/security/JwtTokenProvider.java]]
* Token secret and expiration time is configured via [[auth properties | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/resources/application-prod.yml#L95]]
* Authorization / Resource servers are configured via [[security.ouath2.client.registration properties | https://github.com/gigety/gigety/blob/master/gigety-web-api/src/main/resources/application-prod.yml#L29]]

## [[Gigety User Registration  | https://github.com/gigety/gigety/tree/master/gigety-user-registration]]
The gigety-user-registration application is the custom authorization / resource server developed by gigety
* [[Authorization Server | https://github.com/samuelsegal/gigety/blob/master/gigety-user-registration/src/main/java/com/gigety/ur/conf/AuthorizationServerConfiguration.java]]
* [[Resource Server | https://github.com/samuelsegal/gigety/blob/master/gigety-user-registration/src/main/java/com/gigety/ur/conf/ResourceServerConfiguration.java]]