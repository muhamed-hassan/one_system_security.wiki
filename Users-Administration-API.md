### [`Used DB Instance Configs`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.properties)

***

### [`UserController.register()`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/java/com/poc/interfaces/rest/controllers/UserController.java)

- **Controller:** `UserController`
- **POST** `/v1/users`
- **Request:**
  - Body: `{systemActorId: unsigned int32, username: text, password: text, name: text, mobile: text, email: text}`
    - Constraints:
      - `username` is required
      - `password` 
        - is required 
        - should be a mixture of at least 8 characters made of lower/upper case letters and digits => Pattern `[a-zA-Z0-9]{8,}`
      - `name` is required
      - `mobile` 
        - is required
        - is invalid => Pattern `(01)[0-9]{9}`
      - `email` 
        - is required
        - is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 201
- **Data Storage WRITE:**
  - Creates a user entity with proper active flags
    - Encrypt password field

> **Endpoint request example:** 

```
curl --verbose --data '{"systemActorId": "1", "username": "user_zzz", "password": "1234ZZqw", "name": "user zzz", "mobile": "01123455999", "email": "user_zzz@university.com"}' --header "Content-Type: application/json" --request POST http://localhost:8080/v1/users
```

> **Endpoint response example:**

```
> POST /v1/users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Content-Length: 151
>

< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Content-Length: 0
< Date: Tue, 24 Jan 2023 09:06:21 GMT
```

***

# Imagined REGISTRATION-FORM in action:

![image](https://user-images.githubusercontent.com/17825804/214245852-b513bf0c-ab52-4dc2-86ab-05b5907714c6.png)

