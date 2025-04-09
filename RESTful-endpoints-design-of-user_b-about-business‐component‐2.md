After valid login using [authentication-component](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authentication%E2%80%90component), you can access multiple endpoints based on your system-actor-type for a certain period of time based on a configuration called `jwtTokenExpirationTime`

***
***

### Try DELETE http-verb:

- **Controller:** [`SampleController`](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-2/src/main/java/com/poc/web/controllers/SampleController.java)
- **DELETE** `/business-component-2/resources`
- **Request:**
- **Response:** 
  - HttpStatus: 502

> **Endpoint request example:** 

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jgbdQ80wD1IaNP6MKNiBRN745w" --request DELETE http://localhost:8083/business-component-2/resources
```

> **Endpoint response example:**

```
> DELETE /business-component-2/resources HTTP/1.1
> Host: localhost:8083
> User-Agent: curl/7.83.1
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJhdXRoZW50aWNhdGlvbi1jb21wb25lbnQiLCJzdWIiOiJ1c2VybmFtZV95IiwiZXhwIjoxNjk4MzA
0MTM4LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.iuCR8Mt2eK81GLTCrB7LcL6eK_OOdkyCUNN7liKJqcU02-IgmGuZk2dAnGQ8jg
bdQ80wD1IaNP6MKNiBRN745w
>

< HTTP/1.1 502 Bad Gateway
< Server: Apache-Coyote/1.1
< X-Content-Type-Options: nosniff
< X-XSS-Protection: 1; mode=block
< Cache-Control: no-cache, no-store, max-age=0, must-revalidate
< Pragma: no-cache
< Expires: 0
< X-Frame-Options: DENY
< Set-Cookie: JSESSIONID=BEE3376DC246EF57B3B17E081C18F2F0; Path=/; HttpOnly
< Content-Length: 0
< Date: Wed, 25 Oct 2023 07:20:36 GMT
```

