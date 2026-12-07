![545383848-d952d513-0b12-485a-83a7-acc62444db30](https://github.com/user-attachments/assets/9d3b5b51-a21f-4f8e-95e7-a6bdc7ae5e12)

***

# Try HTTP method of DELETE :

- **Controller:** `SampleController`
- **DELETE** `/business-service-2/resources`
- **Request:**
- **Response:** 
  - HttpStatus: 204

## Test case:

```
curl --verbose --header "Authorization: Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjYyNDY1NSwiZXhwIjoxNzk2NzExMDU1LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.ZsfFu5TApFzlW40u7zgUywBcrRocQLorgN-Vl-8smZSMJE9cVP-9pprzcHiaQJzMpuxt3h4DTMj3wiMbcp-_iw" --request DELETE http://localhost:8083/business-service-2/resources

* Host localhost:8083 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8083...
* Connected to localhost (::1) port 8083
* using HTTP/1.x
> DELETE /business-service-2/resources HTTP/1.1
> Host: localhost:8083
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
< Set-Cookie: JSESSIONID=BC3A75A568168D39105F7F41A0A8944C; Path=/; HttpOnly
< Date: Mon, 07 Dec 2026 06:52:31 GMT
<
* Connection #0 to host localhost left intact
```

