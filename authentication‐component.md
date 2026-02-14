# Credentials of registered users via `users_administration_component` to be able to access the secured endpoints:

username_x/1234AAaa => Type 1 => `user_a`

username_y/1234AAaa => Type 2 => `user_b`

***

# Use case diagram:

![Use Case Diagram - authentication-component](https://github.com/user-attachments/assets/921bedc7-7a9f-40a4-91a3-226269969809)

***

The user do login to get the **jwtToken** after `successful authentication` for further interactions with business components of the system.

We use a custom request-header `Device-Type: WEB` on login to differentiate the source-device-type like a browser opened from a computer or a mobile app ([*.apk](https://en.wikipedia.org/wiki/Apk_(file_format))) installed over android-based-device, so later the frontend channel will have the accessible UI-screens AKA **Authorization Level Per System-Actor** decoded from the JWT-Token which is used from the incoming response based on the source-device-type. 

For more details check this [file](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/authentication-component/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java).

**source-device-type** request-header can be either `Device-Type: WEB` OR `Device-Type: MOBILE`

[Login endpoint (username/password)](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authenticate-endpoint-design) => **/authenticate** which is stored in **system_security_configuration** table within DB.

Login which is considered a form-submission via the [frontend channels UI (WEB | MOBILE)](https://github.com/muhamed-hassan/one_system_security_poc/wiki#imagined-login-form-to-do-the-authentication).