![502558979-af7ad74d-3565-4be3-a6e0-ef66b515b6bd](https://github.com/user-attachments/assets/909dca1b-9cc9-430a-b043-6f535c6bfaa5)

***

- **Controller:** `UserController`
- **POST** `/users`
- **Request:**
  - Body: `{name: text, password: text, mobile: text, email: text, systemActorId: unsigned int32}`
    - Constraints `UserValidator::validateUserCreateModel(userCreateModel: UserCreateModel)`
      - `name` 
        - is required
        - name contains invalid characters and shall contain letters only with maximum of 100 => Pattern `[a-zA-Z\\ ]{5,100}`
      - `password` 
        - is required 
        - should be a mixture of at least 8 characters made of lower/upper case letters and digits => Pattern `[a-zA-Z0-9]{8,}`
      - `mobile` 
        - is required
        - mobile contains invalid characters and shall be in this form 07123456789 => Pattern `(07)[0-9]{9}`
      - `email` 
        - is required
        - email format is invalid => Pattern `[a-zA-Z0-9_\\.]+(\\@)[a-zA-Z0-9]+(\\.)[a-zA-Z]+`
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - HttpStatus: 201
- **Data Storage WRITE:**
  - Creates a user entity with proper active flags
    - Encrypt password field

***
***

# Test cases:

> register 2 users with the available types of existing system actors as below: ✅

```
curl --verbose --data "{ \"name\": \"Thomas Wilson\", \"password\": \"1234AAaa\", \"mobile\": \"07700900622\", \"email\": \"thomas_wilson@gmail.com\", \"systemActorId\": 1 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 132
>
* upload completely sent off: 132 bytes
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
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:18:37 GMT
<
* Connection #0 to host localhost left intact

=====================================================================================================================

curl --verbose --data "{ \"name\": \"Sophia William\", \"password\": \"1234ZZqw\", \"mobile\": \"07700900555\", \"email\": \"sophia_william@gmail.com\", \"systemActorId\": 2 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 134
>
* upload completely sent off: 134 bytes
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
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:19:46 GMT
```

***

> register 2 users with duplicate names to check the generated username ✅

```
curl --verbose --data "{ \"name\": \"Thomas Wilson\", \"password\": \"1234AAbb\", \"mobile\": \"07700900633\", \"email\": \"thomas_wilson@yahoo.com\", \"systemActorId\": 1 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 132
>
* upload completely sent off: 132 bytes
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
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:20:21 GMT
<
* Connection #0 to host localhost left intact

=====================================================================================================================

curl --verbose --data "{ \"name\": \"Thomas Wilson\", \"password\": \"1234AAcc\", \"mobile\": \"07700900644\", \"email\": \"thomas_wilson@outlook.com\", \"systemActorId\": 1 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 134
>
* upload completely sent off: 134 bytes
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
< Content-Length: 0
< Date: Mon, 07 Dec 2026 06:20:47 GMT
<
* Connection #0 to host localhost left intact
```

***

> register user with invalid inputs to trigger validation messages in an accumulated manner ✅

```
curl --verbose --data "{ \"name\": \"fala7 i3rabi\", \"password\": \"@#@xx$x$xx\", \"mobile\": \"077$090#622\", \"email\": \"$-$_***@gmail.c0m\", \"systemActorId\": 2 }" --header "Content-Type: application/json" --request POST http://localhost:8080/users

Note: Unnecessary use of -X or --request, POST is already inferred.
* Host localhost:8080 was resolved.
* IPv6: ::1
* IPv4: 127.0.0.1
*   Trying [::1]:8080...
* Connected to localhost (::1) port 8080
* using HTTP/1.x
> POST /users HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/8.13.0
> Accept: */*
> Content-Type: application/json
> Content-Length: 139
>
* upload completely sent off: 139 bytes
< HTTP/1.1 400 Bad Request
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
< Date: Mon, 07 Dec 2026 06:21:29 GMT
< Connection: close
<
{"name":"Name contains invalid characters which shall contain letters with minimum of 5 characters and maximum of 100 characters.","password":"Password should be a mixture of at least 8 characters made of lower/upper case letters and digits.","email":"Email format is invalid.","mobile":"Mobile contains invalid characters which shall be in the form of 07123456789."}* shutting down connection #0
```