# Use case diagram:

![Use case diagram - system security service](https://github.com/user-attachments/assets/3b296116-c318-4a19-a0df-2f03a7a251ff)

***

# Notes:

* `username` shall be generated based on the `name` that is entered in the form of "firstName + secondName" to be unique which will be used later during login
  - Example: (firstName\_secondName)`(-[1-9][0-9]*)?`
    - Generated `username` example from "Sarah Arthur" => **sarah_arthur** and in case of name duplication the generated username will be **sarah_arthur-1**, **sarah_arthur-2**, ..., **sarah_arthur-N**.

* `password` shall be generated using certain rules of complexity, then the created account request (username/password) is sent via email to the end user.

***

# RESTful endpoints design:

* [Register user endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Register-user-endpoint)

* [Get system actors endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Get-system-actors-endpoint)

* [Login endpoint](https://github.com/muhamed-hassan/one_system_security/wiki/Login-endpoint)
  - this endpoint URI **/authenticate** is stored in **system_security_configuration** table within DB.
  - login occurs as a form-submission via the frontend channels UI (WEB | MOBILE).

***

# Then use the credentials of the registered users to be able to access the secured endpoints:

* thomas_wilson / 1234AAaa  => ( Type 1 = `user_a` )

* sophia_william / 1234ZZqw => ( Type 1 = `user_b` )



