### [`Used DB Instance Configs`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/resources/application.yaml#L4-L7)

***

### users in action to access the endpoints

username_x/1234AAaa => Type 1

username_y/1234AAaa => Type 2

***

### 1. Test login endpoint using [`CURL`](https://curl.se/docs/manpage.html) example which is considered a form-submission via the frontend channels UI (WEB | MOBILE):

`curl --verbose --data "username=username_x" --data "password=1234AAaa" --header "Content-Type: application/x-www-form-urlencoded" --header "Device-Type: WEB" --request POST http://localhost:8080/authenticate`

![image](https://user-images.githubusercontent.com/17825804/206645867-82617b27-54fe-4b80-b383-fee3c194b2e2.png)

**`Hint:`** This custom request-header `Device-Type: WEB` is used to differentiate the source-device-type like a browser opened from a computer or a mobile app (*.apk) installed over android-based-device, so later the frontend channel will have the accessible UI-screens (Authorization Level Per System-Actor) decoded from the JWT-Token which is used from the incoming response based on the source-device-type. For more details check this [file](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java).

***

### 2. Test a secured endpoint after viewing it's frontend channel whether it's UI (WEB or MOBILE) using [`CURL`](https://curl.se/docs/manpage.html):

`curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VyX2EiLCJleHAiOjE2NzA2NTU5NzYsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.KQnFj_VzooqTBa9dGRnl-hxnzn7f9-7HzaHFpb_PVCTLcFrcEyxE1HxzyR5TncoMooF7HwjxdYCp3KwnMeiItg" --header "Accept: application/json" --request GET http://localhost:8080/v1/resources`

![image](https://user-images.githubusercontent.com/17825804/206671295-f4a088c1-b98f-4bde-8d4e-a4dd0ddd0c3b.png)


