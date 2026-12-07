![529139136-1f14391a-7c1d-4322-abc5-14d380c667ef](https://github.com/user-attachments/assets/9cb9a4f5-63b2-49b4-b055-f028dbb04169)

***

# Try HTTP method of DELETE:

- **Controller:** `SampleController`
- **DELETE** `/business-service-1/resources`
- **Request:**
- **Response:** 
  - HttpStatus: 204

## Test case:

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw" --request DELETE http://localhost:8082/business-service-1/resources

* Host localhost:8082 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8082...
* Connected to localhost (::1) port 8082
* using HTTP/1.x
> DELETE /business-service-1/resources HTTP/1.1
> Host: localhost:8082
> User-Agent: curl/8.13.0
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw
>
< HTTP/1.1 204 No Content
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
< Set-Cookie: JSESSIONID=F9BCB9AA7A715E350F6DA03D93B03164; Path=/; HttpOnly
< Date: Mon, 07 Dec 2026 06:38:50 GMT
<
* Connection #0 to host localhost left intact
```

***

# Try HTTP method of PUT:

- **Controller:** `SampleController`
- **PUT** `/business-service-1/resources`
- **Request:**
  - Body: `{body: text}`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 204

## Test case:

```
curl --verbose --data "{ \"body\": \"hello\" }" --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw" --header "Content-Type: application/json" --request PUT http://localhost:8082/business-service-1/resources

* Host localhost:8082 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8082...
* Connected to localhost (::1) port 8082
* using HTTP/1.x
> PUT /business-service-1/resources HTTP/1.1
> Host: localhost:8082
> User-Agent: curl/8.13.0
> Accept: */*
> Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw
> Content-Type: application/json
> Content-Length: 19
>
* upload completely sent off: 19 bytes
< HTTP/1.1 204 No Content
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
< Set-Cookie: JSESSIONID=EAB3053478C6712D2DD9D97E06672E9B; Path=/; HttpOnly
< Date: Mon, 07 Dec 2026 06:50:42 GMT
<
* Connection #0 to host localhost left intact
```

