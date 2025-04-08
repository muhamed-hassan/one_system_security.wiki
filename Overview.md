![schtgJ](https://user-images.githubusercontent.com/17825804/219566126-fcf77be5-4dad-4038-bae4-a57814189994.jpg)

***

# Design Notes for real world need:

* MySQL-DB is installed inside a [VM](https://en.wikipedia.org/wiki/Virtual_machine) packed by [`Ubuntu Server LTS distro`](https://en.wikipedia.org/wiki/Ubuntu)

* A system made specifically for registering users per country, so they can access other systems inside it.
  - Use this system later for authentication purposes AKA getting the JWT token that is connected to certain users, then renew later upon need.

* **A system with life service for an organization of certain type as university** which is responsible of the authorization flow and externalizing the services to the end users like: 
    - checking the results of exams, 
    - enrolling in certain subjects during a certain semester, 
    - ... etc

* Business activities tables can be added to the current [`mysql-schema`](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/db) as well. Just rename the `schema-name` to simulate a business real world case

* Remove the `security-layer` over RESTful-endpoints that are responsible of integration with other systems because they're secured by design. They are known ONLY for those other systems during asynchronous-integration utilizing **scheduled-jobs**.

***

# Example:

* User management system:
  - [Users Administration API](https://github.com/muhamed-hassan/one_system_security_poc/wiki/Users-Administration-API) => This RESTful service is part of another system that is made specifically to be a central storage of users in a country.
    - `username` shall be generated based on `name` to be unique which will be used later during login
      - Example: (namePart)(\_namePart)*
        - Where `namePart` can be firstName, secondName and so on ...
        - Generated `username` example from "[Nikola Tesla](https://en.wikipedia.org/wiki/Nikola_Tesla)" => **nikola_tesla** and in case of name duplication the generated username will be **nikola_tesla1** and so  on ...
    - `password` shall be generated using certain rules of complexity, then the created account request (username/password) is sent via email to the end user
    - unsecured [out of scope]
    - accepts a json payload of `user` who is a [system-actor](https://en.wikipedia.org/wiki/Actor_(UML)) from a certain type, so he/she can access the externalized service from outside properly
  - [Authentication component](https://github.com/muhamed-hassan/one_system_security_poc/wiki/authentication%E2%80%90component): is added to control the login process in a central location.

* Business components can be added later as below where you just configure them to authorize any access to its endpoints after getting the jwtToken from the authentication-component:
  - [business-component-1](https://github.com/muhamed-hassan/one_system_security_poc/wiki/business%E2%80%90component%E2%80%901)
  - [business-component-2](https://github.com/muhamed-hassan/one_system_security_poc/wiki/business%E2%80%90component%E2%80%902)
  - ..
  - business-component-N

***

# Planned Logic:

* authentication flow: 
  - username/password using [login-form [Frontend (WEB | MOBILE)]](https://github.com/muhamed-hassan/one_system_security_poc/wiki#imagined-login-form-to-do-the-authentication) to get the [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

* authorization flow: 
  - decoding 'rol' property so the [Frontend (WEB | MOBILE)] can understand the authorization level of a user AKA the UI screens to be displayed.
  - exchanging [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints 
    - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* for moderate user experience, [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) expiration is set to 1 day:
  - Used formula: 
    - 1 day = 24 hours * 60 minutes * 60 seconds * 1,000 milli-seconds = 86,400,000 ms (ms refers to [milli](https://en.wikipedia.org/wiki/Milli-)-seconds)
  - after that the user has to do a login again as redirect to login ui-screen if the user tried to access a ui-screen or backend-rest-endpoint to get a new [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

***
***
***

# Example of a university system

1 network with n sub-networks planned via `network engineers` during the [design phase](https://en.wikipedia.org/wiki/Systems_development_life_cycle#Design) using the help of [`Internal IT Unit`](https://github.com/muhamed-hassan/internal-it-unit).

Users-db should be planned within the network of the internal system.
 
Users registration via administration of the university, then it shall be reused via another network of the other system.