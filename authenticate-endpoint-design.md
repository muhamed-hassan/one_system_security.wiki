# user-a:

- **Controller:** [`JwtAuthenticationFilter`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/authentication-component/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)
- **POST** `/authenticate`
- **Request:**
  - Body: `{username: text, password: text}`
    - Constraints:
      - `username` 
        - is required 
      - `password` 
        - is required 
  - Headers:
    - Content-Type: `application/json`
    - Device-Type: `WEB`
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` where **<JWT-TOKEN>** we will have the accessible UI-screens based on **source-device-type request-header** in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens => **screen_name_x1,screen_name_x2,screen_name_x3**

> **Endpoint request example:** 

```
curl --verbose --data '{ "username": "username_x", "password": "1234AAaa" }' --header "Content-Type: application/json" --header "Device-Type: WEB" --request POST http://localhost:8081/authenticate
```

> **Endpoint response example:**

```
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Device-Type: WEB
> Content-Length: 52
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Access-Control-Expose-Headers: *
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNzE0NjM5NTA5LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.7h0_I9arPA_Afanfl2AlcaCezOW3T6LHdpzqZ_TtOwei-gM2UrqZhCP0lkEkzW7Pr5eRe1lZSrzf8Om3VSG5wg
< Content-Length: 0
< Date: Wed, 01 May 2024 08:45:09 GMT
```

***
***

# user-b:

- **Controller:** [`JwtAuthenticationFilter`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/authentication-component/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)
- **POST** `/authenticate`
- **Request:**
  - Body: `{username: text, password: text}`
    - Constraints:
      - `username` 
        - is required 
      - `password` 
        - is required 
  - Headers:
    - Content-Type: `application/json`
    - Device-Type: `WEB`
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` where **<JWT-TOKEN>** we will have the accessible UI-screens based on **source-device-type request-header** in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens => **screen_name_x4,screen_name_x5,screen_name_x6**

> **Endpoint request example:** 

```
curl --verbose --data '{ "username": "username_y", "password": "1234AAaa" }' --header "Content-Type: application/json" --header "Device-Type: WEB" --request POST http://localhost:8081/authenticate
```

> **Endpoint response example:**

```
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/7.83.1
> Accept: */*
> Content-Type: application/json
> Device-Type: WEB
> Content-Length: 52
>

< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< Access-Control-Expose-Headers: *
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNzE0NjM5OTM2LCJyb2wiOlsic2NyZWVuX25hbWVfeDR8TU9CSUxFIiwic2NyZWVuX25hbWVfeDV8TU9CSUxFIiwic2NyZWVuX25hbWVfeDZ8TU9CSUxFIl19.KoLmTtU8vW0d-opkiKql2p8q4-u1EtQ9BGsmXtXrdzaxYz2KzpwEP6j1jledIfESEJ7zQAEkUpNRfvFR-shfrA
< Content-Length: 0
< Date: Wed, 01 May 2024 08:52:16 GMT
```