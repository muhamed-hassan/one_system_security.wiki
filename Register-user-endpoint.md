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
curl --data "{ \"name\": \"Ethan hunt\", \"password\": \"1234AAaa\", \"mobile\": \"07700955503\", \"email\": \"ethan.hunt.2020@gmail.com\", \"systemActorId\": 1 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users
```

> **Endpoint response example:**

```
Http status CREATED 201
```