![https://github.com/muhamed-hassan/one_system_security_poc/blob/master/docs/Authentication-Authorization%20flow%20(Mobile%20Frontend%20Channel).png](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/docs/Authentication-Authorization%20flow%20(Mobile%20Frontend%20Channel).png)


/*
// Example of JWT Token:
//

"eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyX2EiLCJleHAiOjE2NzA0MzA5MTIsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.z_ZTYKPcLVtgB6bn5iQ6SvANCK8VOcSiuG_THIdCB4w-gMn1tYlMnbBTFcmCnH_U9J2QEstb2V9VuDzDzP3MWQ"

*/

// Request-URL => `http[s]://<DNS-HOST-SERVER>/authenticate`

// Check this file: [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/sample-app) => [com.poc.infrastructure.configs.JwtAuthenticationFilter](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)

var jwtToken = // extract response-header "Authorization" and trim "Bearer " which prefixes the JWT token value [the final value shall be like the above]

var decodedJwtToken = // split jwtToken based on `.` then parse it via a jsonLib to get a json object

var accessibleUiScreens = decodedJwtToken.rol;

var jwtTokenExpirationTime = decodedJwtToken.exp; //Expiration-Time in milli-seconds


//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

**`Hint:`** JWT-Token is stored in file-system 

**`Hint:`** Upon logout you can remove the JWT-Token from file-system or keep it for future usage based on UI/UX Designer analysis

**`Hint:`** exchanging JWT-Token later along with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints

**`Hint:`** jwtTokenExpirationTime is useful to renew the JWT-Token after expiration using the authentication flow which is followed during login 