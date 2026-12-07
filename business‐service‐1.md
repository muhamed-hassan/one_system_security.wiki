You can access multiple endpoints based on the system-actor-type that the logged-in user belongs to it, after a valid login using `authentication` service for a certain period of time based on a configuration called `jwtTokenExpirationTime`.

***
***

# Use case diagram (user-a):

![Use Case Diagram - user_a - business-service-1](https://github.com/user-attachments/assets/c6ab04a0-9603-41ff-bbbb-1c38a8480f46)

# RESTful endpoints design: 

### Accessible endpoints for username `thomas_wilson` which is from system actor type `user_a`

* [Post a new message](https://github.com/muhamed-hassan/one_system_security/wiki/business%E2%80%90service%E2%80%901-(user_a)#post-a-new-message)

* [Get message contains an authenticated username](https://github.com/muhamed-hassan/one_system_security/wiki/business%E2%80%90service%E2%80%901-(user_a)#get-message-contains-an-authenticated-username)

***
***

# Use case diagram (user-b): 

![Use Case Diagram - user_b - business-service-1](https://github.com/user-attachments/assets/7e9860d7-d2dc-41ef-9196-34edd8e6a6a4)

# RESTful endpoints design:

### Accessible endpoints for username `sophia_william` which is from system actor type `user_b`

* [Try HTTP method of DELETE](https://github.com/muhamed-hassan/one_system_security/wiki/business%E2%80%90service%E2%80%901-(user_b)#try-http-method-of-delete)

* [Try HTTP method of PUT](https://github.com/muhamed-hassan/one_system_security/wiki/business%E2%80%90service%E2%80%901-(user_b)#try-http-method-of-put)