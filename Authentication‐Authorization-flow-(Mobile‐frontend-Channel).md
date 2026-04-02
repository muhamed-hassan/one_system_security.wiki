# Abstract example:

![Authentication-Authorization flow (Mobile-frontend channel)](https://github.com/user-attachments/assets/f99c568a-7555-4da0-a885-e04db605c641)

Request-URL => `http[s]://<DNS-HOST-SERVER>/authenticate`

`authentication-component::JwtAuthenticationFilter`

[Code example](https://github.com/muhamed-hassan/one_system_security/wiki/Code-example-with-mobile%E2%80%90frontend-channel)

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

# Hint:

* [JWT-Token](https://en.wikipedia.org/wiki/JSON_Web_Token) is stored in [file-system](https://en.wikipedia.org/wiki/File_system) 
  - For each automated-system, do as below:
    - Write the JWT-Token that is named **`userJwtInfoOfAppName`** under a directory named **`external-apps-jwt-store`** on file-system.

* Upon logout remove the JWT-Token from file-system.

* Exchanging JWT-Token later along with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints
  - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* `jwtTokenExpirationTime` is useful to renew the JWT-Token after expiration using the authentication flow which is followed during login 