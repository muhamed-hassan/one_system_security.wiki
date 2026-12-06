# `user-a`:

- **Controller:** `JwtAuthenticationFilter`
- **POST** `/authenticate`
- **Request:**
  - Body: `{username: text, password: text}`
    - Constraints:
      - `username` 
        - is required 
      - `password` 
        - is required 
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` 
    - where `<JWT-TOKEN>` will has the accessible UI-screens in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens => **screen_name_x1,screen_name_x2,screen_name_x3**

> **Endpoint request example:** 

```
curl --data "{ \"username\": \"thomas_wilson\", \"password\": \"1234AAaa\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate --write-out %header{Authorization}
```

> **Endpoint response example:**

```
Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJ0aG9tYXNfd2lsc29uIiwiaWF0IjoxNzk2NTkxMTAwLCJleHAiOjE3OTY2Nzc1MDAsInJvbCI6WyJzY3JlZW5fbmFtZV94MSIsInNjcmVlbl9uYW1lX3gyIiwic2NyZWVuX25hbWVfeDMiXX0.SKznZ4MrAVDpD-H5c5kX23Mc02u-ysT7GVmu0FAlbrP-i-1Mp3cDK-tzfCVgHeXukiezmsFsbNyJusV4K6P6jg
```

***
***

# `user-b`:

- **Controller:** `JwtAuthenticationFilter`
- **POST** `/authenticate`
- **Request:**
  - Body: `{username: text, password: text}`
    - Constraints:
      - `username` 
        - is required 
      - `password` 
        - is required 
  - Headers:
    - Content-Type: `application/json`
- **Response:** 
  - Header: `Authorization: Bearer <JWT-TOKEN>` 
    - where `<JWT-TOKEN>` will has the accessible UI-screens in a decoded form
  - HttpStatus: 200
- **Data Storage READ:**
  - Accessible UI-screens => **screen_name_x4,screen_name_x5,screen_name_x6**

> **Endpoint request example:** 

```
curl --data "{ \"username\": \"sophia_william\", \"password\": \"1234ZZqw\" }" --header "Content-Type: application/json" --request POST http://localhost:8081/authenticate --write-out %header{Authorization}
```

> **Endpoint response example:**

```
Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzUxMiJ9.eyJpc3MiOiJkdW1teV9uYW1lX29mX2F1dG9tYXRlZF9zeXN0ZW0iLCJzdWIiOiJzb3BoaWFfd2lsbGlhbSIsImlhdCI6MTc5NjU5MTE3NCwiZXhwIjoxNzk2Njc3NTc0LCJyb2wiOlsic2NyZWVuX25hbWVfeDQiLCJzY3JlZW5fbmFtZV94NSIsInNjcmVlbl9uYW1lX3g2Il19.S3e9veuZirNQChJxksm5UI1_0_OtECPDqEkLUsy6HR-jtKnzwM8qD213mvxXLKZTwogm7qB0xqYOHvGffiJf3A
```