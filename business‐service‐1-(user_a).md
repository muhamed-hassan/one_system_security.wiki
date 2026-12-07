After valid login using `authentication` service, you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

# Post a new message:

- **Controller:** `SampleController`
- **POST** `/business-service-1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 201

# Test case:

```
curl --verbose --data "{ \"body\": \"hello world sec\" }" --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw" --header "Content-Type: application/json" --request POST http://localhost:8082/business-service-1/resources
        
Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8082 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8082...
* Connected to localhost (::1) port 8082
* using HTTP/1.x
> POST /business-service-1/resources HTTP/1.1
> Host: localhost:8082
> User-Agent: curl/8.13.0
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw
> Content-Type: application/json
> Content-Length: 29
>
* upload completely sent off: 29 bytes
< HTTP/1.1 201 Created
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=F23E73707A5E1B65D36F7CC4ADB6E45B; Path=/; HttpOnly
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:37:19 GMT
<
* Connection #0 to host localhost left intact
```

***

# Get message contains an authenticated username: 

- **Controller:** `SampleController`
- **GET** `/business-service-1/resources`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 200

> **Endpoint request example:** 

# Test case:

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw" --header "Accept: application/json" --request GET http://localhost:8082/business-service-1/resources

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8082 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8082...
* Connected to localhost (::1) port 8082
* using HTTP/1.x
> GET /business-service-1/resources HTTP/1.1
> Host: localhost:8082
> User-Agent: curl/8.13.0
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw
> Accept: application/json
>
* Request completely sent off
< HTTP/1.1 200 OK
< Server: Apache-Coyote/1.1
< Access-Control-Allow-Origin: *
< Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
< Access-Control-Allow-Headers: *
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=FDC05048809A4680758BB793EDF34D13; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:38:02 GMT
<
{"body":"thomas_wilson || business-service-1"}* Connection #0 to host localhost left intact
```


