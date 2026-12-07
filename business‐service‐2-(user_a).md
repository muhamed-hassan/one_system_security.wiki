![502559353-6f294ab7-e2c5-494c-83b9-aa5beb3f132c](https://github.com/user-attachments/assets/609250f0-12f8-40ed-9ab6-a8e2c3130925)

***

# Get list of messages: 

- **Controller:** `SampleController`
- **GET** `/business-service-2/resources`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 200

## Test case:

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NjI0NjIwLCJleHAiOjE3OTY3MTEwMjAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.fSHz2xVFX9VeKKxmLHb9-uwuiN-G9vEE9V3dzavgtviSYOi3qIlm99SXXcswsthqTNGrqnkIC2SSclmq2Js2hw" --header "Accept: application/json" --request GET http://localhost:8083/business-service-2/resources

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8083 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8083...
* Connected to localhost (::1) port 8083
* using HTTP/1.x
> GET /business-service-2/resources HTTP/1.1
> Host: localhost:8083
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
< Set-Cookie: JSESSIONID=7CF1A6C0AD0202C2021DDC853FE0E245; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:52:03 GMT
<
[{"body":"sample text from business-service-2 - xx0"},{"body":"sample text from business-service-2 - xx1"}]* Connection #0 to host localhost left intact
```

