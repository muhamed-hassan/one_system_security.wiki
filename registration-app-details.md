### [`Used DB Instance Configs`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.properties)

***

```
# User registration endpoint design:
    - Controller: `UserController`
    - POST /v1/users
    - Request: 
        - Body: NewUser `{systemActorId: int32, username: text, password: text, name: text, mobile: text, email: text}`
    - Response: 
        - Http Status: 201
    - Data Storage Write [TX]:
        - Creates a user entity with proper active flags
        - Encrypt password field
```
    
***

### Test the endpoint using [`CURL`](https://curl.se/docs/manpage.html) example:

`curl --verbose --data '{"systemActorId": "1", "username": "user_yyy", "password": "1234ZZqw", "name": "user yyy", "mobile": "01123455611", "email": "user_yyy@university.com"}' --header "Content-Type: application/json" --request POST http://localhost:8080/v1/users`