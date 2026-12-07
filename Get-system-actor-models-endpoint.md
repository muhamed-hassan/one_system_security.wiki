![524744936-98c1fc12-e6d6-47c3-b77e-ac69f9b80bad](https://github.com/user-attachments/assets/44969f5a-2001-4276-b2e2-3e8c4101b9a0)

***

- **Controller:** `SystemActorController`
- **GET** `/system-actors`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - Body: `[{id: unsigned int32, type: text}, ...]`
  - Headers:
    - Content-Type: `application/json`
  - HttpStatus: 200
- **Data Storage READ**:
  - Get a list of system actor models

***
***

# Test cases:

> retrieving available system actors ✅

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/system-actors

Note: Unnecessary use of -X or --request, GET is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> GET /system-actors HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: application/json
>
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
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Mon, 07 Dec 2026 06:22:29 GMT
<
[{"id":1,"type":"user_a"},{"id":2,"type":"user_b"}]* Connection #0 to host localhost left intact
```