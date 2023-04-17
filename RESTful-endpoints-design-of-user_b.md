# 1. Login which is considered a form-submission via the [frontend channels UI (WEB | MOBILE)](https://github.com/muhamed-hassan/one_system_security_poc/wiki#imagined-login-form-to-do-the-authentication)

- **Controller:** [`JwtAuthenticationFilter`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)
- **POST** `/authenticate`
- **Request:**
  - Body: `form-key-1=username_value, form-key-2=password_value`
    - Constraints:
      - `username` 
        - is required 
      - `password` 
        - is required 
  - Headers:
    - Content-Type: `application/x-www-form-urlencoded`
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` where **<JWT-TOKEN>** we will have the accessible UI-screens based on **source-device-type request-header** in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens => **screen_name_x4,screen_name_x5,screen_name_x6**

> **Endpoint request example:** 

```
curl --verbose --data "username=username_y" --data "password=1234AAaa" --header "Content-Type: application/x-www-form-urlencoded" --header "Device-Type: MOBILE" --request POST http://localhost:8080/authenticate
```

> **Endpoint response example:**

```
> POST /authenticate HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/x-www-form-urlencoded
> Device-Type: MOBILE
> Content-Length: 37
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjgxODM5Mjk4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInN
jcmVlbl9uYW1lX3g2Il19.kLviCzV3YV0igswC3c3EXSXG3SIWSIcE0ryetJlgZeDu9Fco164B7upeYYAqm2q9VkssRMtJbtUlG2INZLa8jw
< Content-Length: 0
< Date: Mon, 17 Apr 2023 17:34:58 GMT
```

***
***

After valid login, you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Try DELETE http-verb:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java)
- **DELETE** `/v1/resources`
- **Request:**
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjgxODM5Mjk4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uY
W1lX3g2Il19.kLviCzV3YV0igswC3c3EXSXG3SIWSIcE0ryetJlgZeDu9Fco164B7upeYYAqm2q9VkssRMtJbtUlG2INZLa8jw" --request DELETE http://localhost:8080/v1/resources
```

> **Endpoint response example:**

```
> DELETE /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjgxODM5Mjk4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.kLviCzV3YV0ig
swC3c3EXSXG3SIWSIcE0ryetJlgZeDu9Fco164B7upeYYAqm2q9VkssRMtJbtUlG2INZLa8jw
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=963AB349105DD706E9A73594A99B2D03; Path=/; HttpOnly
< Date: Mon, 17 Apr 2023 17:45:47 GMT
```

***

### Try PUT http-verb:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java)
- **PUT** `/v1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --data '{"body": "hello"}' --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjgxODM5Mjk4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.kLviCzV3YV0igswC3c3EXSXG3SIWSIcE0ryetJlgZeDu9Fco164B7upeYYAqm2q9VkssRMtJbtUlG2INZLa8jw" --header "Content-Type: application/json" --request PUT http://localhost:8080/v1/resources
```

> **Endpoint response example:**

```
> PUT /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjgxODM5Mjk4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.kLviCzV3YV0ig
swC3c3EXSXG3SIWSIcE0ryetJlgZeDu9Fco164B7upeYYAqm2q9VkssRMtJbtUlG2INZLa8jw
> Content-Type: application/json
> Content-Length: 17
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=D1FAFD251988686A02CA8EF2465AE96F; Path=/; HttpOnly
< Date: Mon, 17 Apr 2023 17:50:40 GMT
```

