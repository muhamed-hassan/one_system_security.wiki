![Authentication-Authorization flow (Web Frontend Channel)](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/docs/Authentication-Authorization%20flow%20(Web%20Frontend%20Channel).png)

// Request-URL => `http[s]://<DNS-HOST-SERVER>/authenticate`

// [sample-app::com.poc.infrastructure.configs.JwtAuthenticationFilter](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)

var jwtToken = // extract response-header "Authorization" and trim "Bearer " which prefixes the JWT token value [the final value shall be like the above]

var decodedJwtToken = JSON.parse(window.atob(jwtToken.split(".")[1]));

var accessibleUiScreens = decodedJwtToken.rol;

var jwtTokenExpirationTime = decodedJwtToken.exp; //Expiration-Time in milli-seconds

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

**`Hint:`** 

* [JWT-Token](https://en.wikipedia.org/wiki/JSON_Web_Token) is stored in [local-storage](https://www.w3schools.com/jsref/prop_win_localstorage.asp)

* Upon logout you can remove the JWT-Token from local-storage or keep it for future usage based on UI/UX Designer analysis

* Exchanging JWT-Token later along with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints
  - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* `jwtTokenExpirationTime` is useful to renew the JWT-Token after expiration using the authentication flow which is followed during login 