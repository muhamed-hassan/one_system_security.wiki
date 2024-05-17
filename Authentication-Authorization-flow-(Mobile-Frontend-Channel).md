### **`Abstract Example:`**

![Authentication-Authorization flow (Mobile Frontend Channel)](https://github.com/muhamed-hassan/one_system_security_poc/assets/17825804/5ebdbb57-c88b-477f-a047-5e240b863049)

Request-URL => `http[s]://<DNS-HOST-SERVER>/authenticate`

[authentication-component::com.poc.infrastructure.configs.JwtAuthenticationFilter](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/authentication-component/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)

[Code example](https://github.com/muhamed-hassan/one_system_security_poc/wiki/Code-example-with-Mobile-Frontend-Channel)

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

### **`Hint:`** 

* [JWT-Token](https://en.wikipedia.org/wiki/JSON_Web_Token) is stored in [file-system](https://en.wikipedia.org/wiki/File_system) 
  - Java File Handling tutorials:
    - [Java Files](https://www.w3schools.com/java/java_files.asp)
    - [Java Create/Write Files](https://www.w3schools.com/java/java_files_create.asp)
    - [Java Read Files](https://www.w3schools.com/java/java_files_read.asp)
    - [Java Delete Files](https://www.w3schools.com/java/java_files_delete.asp)
  - For each automated-system, do as below:
    - Write the JWT-Token that is named **`userJwtInfoOfAppName`** under a directory named **`external-apps-jwt-store`** on file-system.

* Upon logout remove the JWT-Token from file-system.

* Exchanging JWT-Token later along with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints
  - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* `jwtTokenExpirationTime` is useful to renew the JWT-Token after expiration using the authentication flow which is followed during login 