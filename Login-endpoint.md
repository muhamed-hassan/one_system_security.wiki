![502559169-170a549c-9371-488e-a847-ff17323b70fe](https://github.com/user-attachments/assets/57d6121e-120f-4c58-bd80-8c343a6286fe)

***

- **Controller:** `JwtAuthenticationFilter`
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
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` 
    - where `<JWT-TOKEN>` will has the accessible UI-screens in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens by a certain system actor that this user belongs to.

***
***

# Test cases:

> login using the previously 2 registered users ✅

```
curl --verbose --data "{ \"username\": \"thomas_wilson\", \"password\": \"1234AAaa\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate 

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 55
>
* upload completely sent off: 55 bytes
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
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:23:41 GMT
<
* Connection #0 to host localhost left intact

=====================================================================================================================

curl --verbose --data "{ \"username\": \"sophia_william\", \"password\": \"1234ZZqw\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 56
>
* upload completely sent off: 56 bytes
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
< Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:24:15 GMT
<
* Connection #0 to host localhost left intact
```

***

> login with invalid credentials ✅

```
curl --verbose --data "{ \"username\": \"thomas_wilson\", \"password\": \"\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate 

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 47
>
* upload completely sent off: 47 bytes
< HTTP/1.1 400 Bad Request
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
< Content-Type: application/json;charset=ISO-8859-1
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:44:05 GMT
< Connection: close
<
{"message":"Invalid credentials"}* shutting down connection #0

=====================================================================================================================

curl --verbose --data "{ \"username\": \"\", \"password\": \"1234AAaa\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 42
>
* upload completely sent off: 42 bytes
< HTTP/1.1 400 Bad Request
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
< Content-Type: application/json;charset=ISO-8859-1
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:44:56 GMT
< Connection: close
<
{"message":"Invalid credentials"}* shutting down connection #0

=====================================================================================================================

curl --verbose --data "{ \"username\": \"thomas_wilson\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate 

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 31
>
* upload completely sent off: 31 bytes
< HTTP/1.1 400 Bad Request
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
< Content-Type: application/json;charset=ISO-8859-1
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:45:50 GMT
< Connection: close
<
{"message":"Invalid credentials"}* shutting down connection #0

=====================================================================================================================

curl --verbose --data "{ \"password\": \"1234AAaa\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8081 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8081...
* Connected to localhost (::1) port 8081
* using HTTP/1.x
> POST /authenticate HTTP/1.1
> Host: localhost:8081
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 26
>
* upload completely sent off: 26 bytes
< HTTP/1.1 400 Bad Request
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
< Content-Type: application/json;charset=ISO-8859-1
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:46:14 GMT
< Connection: close
<
{"message":"Invalid credentials"}* shutting down connection #0
```