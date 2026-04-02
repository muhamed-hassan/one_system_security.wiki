# Abstract example:

![Authentication-Authorization flow (Web-frontend channel)](https://github.com/user-attachments/assets/1701440e-f004-4c8d-8362-9bec23238626)

Request-URL => `http[s]://<DNS-HOST-SERVER>/authenticate`

`authentication-component::JwtAuthenticationFilter`

[Code example](https://github.com/muhamed-hassan/one_system_security/wiki/Code-example-with-web%E2%80%90frontend-channel)

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

# Hint:

* [JWT-Token](https://en.wikipedia.org/wiki/JSON_Web_Token) is stored in [local-storage](https://en.wikipedia.org/wiki/Web_storage#Local_and_session_storage)
  - For each automated-system, do as below:
    - Write the JWT-Token that is named **`userJwtInfoOfAppName`** in local-storage.

* Upon logout remove the JWT-Token from local-storage

* Exchanging JWT-Token later along with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints
  - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* `jwtTokenExpirationTime` is useful to renew the JWT-Token after expiration using the authentication flow which is followed during login 