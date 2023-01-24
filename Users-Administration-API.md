### [`Used DB Instance Configs`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.properties)

***

### [`UserController.register()`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/java/com/poc/interfaces/rest/controllers/UserController.java)

- **Controller:** `UserController`
- **POST** `/v1/users`
- **Request:**
  - Body: `{systemActorId: unsigned int32, username: text, password: text, name: text, mobile: text, email: text}`
    - `username` is required
    - `password` is required 
    - `password` should be a mixture of at least 8 characters made of lower/upper case letters and digits => Pattern `[a-zA-Z0-9]{8,}`
    - `name` is required
    - `mobile` is required
    - `mobile` is invalid => Pattern `(01)[0-9]{9}`
    - `email` is required
    - `email` is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 201
- **Data Storage WRITE:**
  - Creates a user entity with proper active flags
    - Encrypt password field

> **Endpoint request example:** 

```
curl --verbose --data '{"systemActorId": "1", "username": "user_yyy", "password": "1234ZZqw", "name": "user yyy", "mobile": "01123455611", "email": "user_yyy@university.com"}' --header "Content-Type: application/json" --request POST http://localhost:8080/v1/users
```

> **Endpoint response example:**

```

```

***

# Imagined REGISTRATION-FORM in action:

![image](https://user-images.githubusercontent.com/17825804/214245852-b513bf0c-ab52-4dc2-86ab-05b5907714c6.png)

