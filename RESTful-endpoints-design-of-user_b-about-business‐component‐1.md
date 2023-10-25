After valid login using [authentication-component](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authentication%E2%80%90component), you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Try DELETE http-verb:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/java/com/poc/web/controllers/SampleController.java)
- **DELETE** `/business-component-1/resources`
- **Request:**
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jgbdQ80wD1IaNP6MKNiBRN745w" --request DELETE http://localhost:8080/business-component-1/resources
```

> **Endpoint response example:**

```
> DELETE /business-component-1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA
0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jg
bdQ80wD1IaNP6MKNiBRN745w
>

< HTTP/1.1 204 No Content
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=AE86995144509C77BD989724DCC7F552; Path=/; HttpOnly
< Date: Wed, 25 Oct 2023 07:10:48 GMT
```

***

### Try PUT http-verb:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/java/com/poc/web/controllers/SampleController.java)
- **PUT** `/business-component-1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 204

> **Endpoint request example:** 

```
curl --verbose --data '{"body": "hello"}' --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jgbdQ80wD1IaNP6MKNiBRN745w" --header "Content-Type: application/json" --request PUT http://localhost:8080/business-component-1/resources
```

> **Endpoint response example:**

```
> PUT /business-component-1/resources HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA
0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jg
bdQ80wD1IaNP6MKNiBRN745w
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
< Set-Cookie: JSESSIONID=74E0F9D200EDE55372B47E84EF91D218; Path=/; HttpOnly
< Date: Wed, 25 Oct 2023 07:14:01 GMT
```

