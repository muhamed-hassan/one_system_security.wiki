- **Controller:** `UserController`
- **POST** `/users`
- **Request:**
  - Body: `{name: text, password: text, mobile: text, email: text, systemActorId: unsigned int32}`
    - Constraints `UserValidator::validateUserCreateModel(userCreateModel: UserCreateModel)`
      - `name` 
        - is required
        - name contains invalid characters and shall contain letters only with maximum of 100 => Pattern `[a-zA-Z\\ ]{5,100}`
      - `password` 
        - is required 
        - should be a mixture of at least 8 characters made of lower/upper case letters and digits => Pattern `[a-zA-Z0-9]{8,}`
      - `mobile` 
        - is required
        - mobile contains invalid characters and shall be in this form 07123456789 => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - email format is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 201
- **Data Storage WRITE:**
  - Creates a user entity with proper active flags
    - Encrypt password field

> **Endpoint request example:** 

```
curl --verbose --data '{"name": "user zzz", "password": "1234ZZqw", "mobile": "07700900622", "email": "user_zzz@university.com", "systemActorId": "1"}' --header "Content-Type: application/json" --request POST http://localhost:8080/users
```

> **Endpoint response example:**

```
> POST /users HTTP/1.1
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