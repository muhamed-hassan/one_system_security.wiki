# Credentials of the registered users via `users-administration` service to be able to access the secured endpoints:

* thomas_wilson / 1234AAaa  => ( Type 1 = `user_a` )

* sophia_william / 1234ZZqw => ( Type 1 = `user_b` )

***

# Use case diagram:

![Use Case Diagram - authentication](https://github.com/user-attachments/assets/e7f1f8a0-7aa2-4a16-a3a0-a0b4a6d32124)

***

# RESTful endpoints design:

* [Login endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Login-endpoint)

***

Login endpoint URI **/authenticate** is stored in **system_security_configuration** table within DB.

Login occurs as a form-submission via the frontend channels UI (WEB | MOBILE).