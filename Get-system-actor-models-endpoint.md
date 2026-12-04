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

> **Endpoint request example:** 

```
curl --verbose --header "Accept: application/json" --request GET http://localhost:8080/system-actors
```

> **Endpoint response example:**

```
> GET /system-actors HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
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
< Set-Cookie: JSESSIONID=E4C7AEF922AFCD81AA33BFB7009E7ADA; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Wed, 25 Oct 2023 06:55:26 GMT
< [{"id": 1, "type": "user_a"}, {"id": 2, "type": "user_b"}]
```