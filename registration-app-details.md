### [`Used DB Instance Configs`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.yaml#L4-L7)

***

- User registration endpoint design:
    - POST /v1/users
    - Request: 
        - Body: NewUser `{systemActorId: int32, username: text, password: text, name: text, mobile: text, email: text}`
    - Response: 
        - Http Status: 201
    - Data Storage Write [TX]:
        - Creates a user entity with proper active flags
        - Encrypt password field
    - Controller: `UserController`