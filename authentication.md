# Credentials of registered users via `users_administration` to be able to access the secured endpoints:

* username_x / 1234AAaa => ( Type 1 = `user_a` )

* username_y / 1234AAaa => ( Type 2 = `user_b` )

***

# Use case diagram:

![Use Case Diagram - authentication](https://github.com/user-attachments/assets/e7f1f8a0-7aa2-4a16-a3a0-a0b4a6d32124)

***

# RESTful endpoints design:

* [Login endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Login-endpoint)

***

Login endpoint URI **/authenticate** is stored in **system_security_configuration** table within DB.

Login occurs as a form-submission via the frontend channels UI (WEB | MOBILE).