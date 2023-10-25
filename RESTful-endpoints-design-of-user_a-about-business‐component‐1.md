After valid login using [authentication-component](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authentication%E2%80%90component), you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Post a new message:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/java/com/poc/web/controllers/SampleController.java)
- **POST** `/business-component-1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --data '{"body": "hello world sec"}' --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzAyOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe1sPuZ0zlrcqM3ZHdnSQDOGCw" --header "Content-Type: application/json" --request POST http://localhost:8080/business-component-1/resources
```

> **Endpoint response example:**

```
> POST /business-component-1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzA
yOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe
1sPuZ0zlrcqM3ZHdnSQDOGCw
> Content-Type: application/json
> Content-Length: 27
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=2BF4E529ADEC740F0D814FFB7373EEA4; Path=/; HttpOnly
< Date: Wed, 25 Oct 2023 06:53:15 GMT
```

***

### Get message contains authenticated user name: 

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/java/com/poc/web/controllers/SampleController.java)
- **GET** `/business-component-1/resources`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 200

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzAyOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe1sPuZ0zlrcqM3ZHdnSQDOGCw" --header "Accept: application/json" --request GET http://localhost:8080/business-component-1/resources
```

> **Endpoint response example:**

```
> GET /business-component-1/resources HTTP/1.1
> Host: localhost:8080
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
< Set-Cookie: JSESSIONID=E4C7AEF922AFCD81AA33BFB7009E7ADA; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Wed, 25 Oct 2023 06:55:26 GMT
< {"body":"username_x || business-component-1"}
```

***

### Force exception:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/java/com/poc/web/controllers/SampleController.java)
- **GET** `/business-component-1/resources/forced-exception`
- **Request:**
  - Headers:
    - Accept: `application/json`
- **Response:** 
  - HttpStatus: 500

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzAyOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe1sPuZ0zlrcqM3ZHdnSQDOGCw" --header "Accept: application/json" --request GET http://localhost:8080/business-component-1/resources/forced-exception
```

> **Endpoint response example:**

```
> GET /business-component-1/resources/forced-exception HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV94IiwiZXhwIjoxNjk4MzA
yOTM3LCJyb2wiOlsic2NyZWVuX25hbWVfeDEiLCJzY3JlZW5fbmFtZV94MiIsInNjcmVlbl9uYW1lX3gzIl19.YnlhYABGP1CVSHPUfB-A-zw-9YTWkjTAAqX96daeMRvR1hkE75HxQyGZ39OsHe
1sPuZ0zlrcqM3ZHdnSQDOGCw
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
< Set-Cookie: JSESSIONID=9408FD07C0F77C9DF6F34379F6BBF0F3; Path=/; HttpOnly
< Content-Type: application/json;charset=UTF-8
< Transfer-Encoding: chunked
< Date: Wed, 25 Oct 2023 06:57:53 GMT
< Connection: close
< {"error":"forced exception => getWithException() || business-component-1"}
```



