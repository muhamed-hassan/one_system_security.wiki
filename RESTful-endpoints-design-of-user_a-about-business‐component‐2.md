After valid login using [authentication-component](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authentication%E2%80%90component), you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Get list of messages: 

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-2/src/main/java/com/poc/web/controllers/SampleController.java)
- **GET** `/business-component-2/resources`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 200

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzAyOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe1sPuZ0zlrcqM3ZHdnSQDOGCw" --header "Accept: application/json" --request GET http://localhost:8083/business-component-2/resources
```

> **Endpoint response example:**

```
> GET /business-component-2/resources HTTP/1.1
> Host: localhost:8083
> User-Agent: curl/7.83.1
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzA
yOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe
1sPuZ0zlrcqM3ZHdnSQDOGCw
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
< Set-Cookie: JSESSIONID=DEF67B275803752A8E49A3911B6F00BB; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Wed, 25 Oct 2023 07:05:07 GMT
< [{"body":"sample text from business-component-2 - xx0"},{"body":"sample text from business-component-2 - xx1"}]
```


