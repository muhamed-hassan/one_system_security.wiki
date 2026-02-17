# Credentials of registered users via `users_administration_component` to be able to access the secured endpoints:

username_x/1234AAaa => Type 1 => `user_a`

username_y/1234AAaa => Type 2 => `user_b`

***

# Use case diagram:

![Use Case Diagram - authentication-component](https://github.com/user-attachments/assets/921bedc7-7a9f-40a4-91a3-226269969809)

***

# RESTful endpoints design:

* [Login endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Login-endpoint)

***

Login endpoint URI **/authenticate** is stored in **system_security_configuration** table within DB.

Login occurs as a form-submission via the frontend channels UI (WEB | MOBILE).