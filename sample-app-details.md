# [Use case diagram:](https://en.wikipedia.org/wiki/Use_case_diagram)

![Use Case Diagram - sample-app](https://user-images.githubusercontent.com/17825804/232246216-23065a01-0a3d-4c2b-867e-e7f1d94d4de9.png)

[**`RESTful endpoints design of user_a`**](https://github.com/muhamed-hassan/one_system_security_poc/wiki/RESTful-endpoints-design-of-user_a)

***

![Use Case Diagram - sample-app  - user_b](https://user-images.githubusercontent.com/17825804/232283603-6fc5683f-86a0-458d-9976-170bda13e1a2.png)

***

### Users in action to access the endpoints after register them using the [users_administration_api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api)

username_x/1234AAaa => Type 1 => `user_a`

username_y/1234AAaa => Type 2 => `user_b`

***

> **1. Test login endpoint example which is considered a form-submission via the [frontend channels UI (WEB | MOBILE)](https://github.com/muhamed-hassan/one_system_security_poc/wiki#imagined-login-form-to-do-the-authentication):** 

```
curl --verbose --data "username=username_x" --data "password=1234AAaa" --header "Content-Type: application/x-www-form-urlencoded" --header "Device-Type: WEB" --request POST http://localhost:8080/authenticate
```

### Hint: 

We use a custom request-header `Device-Type: WEB` on login to differentiate the source-device-type like a browser opened from a computer or a mobile app ([*.apk](https://en.wikipedia.org/wiki/Apk_(file_format))) installed over android-based-device, so later the frontend channel will have the accessible UI-screens AKA **Authorization Level Per System-Actor** decoded from the JWT-Token which is used from the incoming response based on the source-device-type. 

For more details check this [file](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java).

**source-device-type** request-header can be either `Device-Type: WEB` OR `Device-Type: MOBILE`

***

> **2. Test a secured endpoint after viewing it's frontend channel whether it's UI (WEB or MOBILE):** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyX2EiLCJleHAiOjE2NzA2NTU5NzYsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.KQnFj_VzooqTBa9dGRnl-hxnzn7f9-7HzaHFpb_PVCTLcFrcEyxE1HxzyR5TncoMooF7HwjxdYCp3KwnMeiItg" --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```


