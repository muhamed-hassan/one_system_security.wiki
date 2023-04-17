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
  - Accessible UI-screens => **screen_name_x1,screen_name_x2,screen_name_x3**

> **Endpoint request example:** 

```
curl --verbose --data "username=username_x" --data "password=1234AAaa" --header "Content-Type: application/x-www-form-urlencoded" --header "Device-Type: WEB" --request POST http://localhost:8080/authenticate
```

> **Endpoint response example:**

```
> POST /authenticate HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/x-www-form-urlencoded
> Device-Type: WEB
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
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19._LeHG1qxI122L
xleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw
< Content-Length: 0
< Date: Sun, 16 Apr 2023 08:23:49 GMT
```

***
***

After valid login, you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Post a new message:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java)
- **POST** `/v1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --data '{"body": "hello"}' --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW
5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19._LeHG1qxI122LxleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw" --header "Content-Type: application/json" --request POST http://localhost:8080/v1/resources
```

> **Endpoint response example:**

```
> POST /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19._LeHG1qxI122L
xleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw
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
< Set-Cookie: JSESSIONID=E475B6DDD3AADA304F3037337B04AA53; Path=/; HttpOnly
< Date: Sun, 16 Apr 2023 09:03:13 GMT
```

***

### Get message contains authenticated user name: 

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java)
- **GET** `/v1/resources`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 200

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uY
W1lX3gzIl19._LeHG1qxI122LxleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw" --header "Accept: application/json" --request GET http://localhost:8080/v1/resources
```

> **Endpoint response example:**

```
> GET /v1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19._LeHG1qxI122L
xleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw
> Accept: application/json
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=8A5BC1FFB0E136F71AA8FCDB12CF704A; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sun, 16 Apr 2023 08:50:38 GMT
< {"body":"username_x"}
```

***

### Force exception:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java)
- **GET** `/v1/resources/forced-exception`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 500

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uY
W1lX3gzIl19._LeHG1qxI122LxleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw" --header "Accept: application/json" --request GET http://localhost:8080/v1/resources/forced-exception
```

> **Endpoint response example:**

```
> GET /v1/resources/forced-exception HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjgxNzE5ODI5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19._LeHG1qxI122L
xleaqGEKhb4B-n3Pjp3sAKlSTp_kgstiAMsIajgf4uOWLa0aYtZIik7r-rIuOJY1ht0C6RBzw
> Accept: application/json
>

< HTTP/1.1 500 Internal Server Error
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=63ACC9E61C435EE708C4B28FDC2074FA; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Sun, 16 Apr 2023 08:57:49 GMT
< Connection: close
< {"error":"forced exception => getWithException()"}
```



