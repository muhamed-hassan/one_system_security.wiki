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

* Business activities tables can be added to this script `data_definition.sql` as well.

* Remove the `security-layer` over RESTful-endpoints that are responsible of integration with other systems because they're secured by design. They are known ONLY for those other systems during asynchronous-integration utilizing **scheduled-jobs**.

***

# Example:

* User management system:
  - `users-administration` => This RESTful service is part of another system that is made specifically to be a central storage of users in a country.
    - `username` shall be generated based on the `name` that is entered in the form of "firstName + secondName" to be unique which will be used later during login
      - Example: (firstName\_secondName)`(-[1-9][0-9]*)?`
        - Generated `username` example from "Sarah Arthur" => **sarah_arthur** and in case of name duplication the generated username will be **sarah_arthur-1**, **sarah_arthur-2**, ..., **sarah_arthur-N**.
    - `password` shall be generated using certain rules of complexity, then the created account request (username/password) is sent via email to the end user
    - unsecured [out of scope]
    - accepts a json payload of `user` who is a [system-actor](https://en.wikipedia.org/wiki/Actor_(UML)) from a certain type, so he/she can access the externalized service from outside properly
  - `authentication`: 
    - is added to control the login process from a central location.

* Business components can be added later as below where you just configure them to authorize any access to its endpoints after getting the jwtToken from the authentication:
  - You can access multiple endpoints based on the system-actor-type that the logged-in user belongs to it, after a valid login using `authentication` service for a certain period of time based on a configuration called `jwtTokenExpirationTime`.
  - Sample of business services
    - `business-service-1`
    - `business-service-2`
    - ..
    - `business-service-N`

***

# Planned logic:

* authentication flow: 
  - username/password using login-form [Frontend (WEB | MOBILE)] to get the [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

* authorization flow: 
  - decoding 'rol' property so the [Frontend (WEB | MOBILE)] can understand the authorization level of a user AKA the UI screens to be displayed.
  - exchanging [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints 
    - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* for moderate user experience, [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) expiration is set to 1 day:
  - Used formula: 
    - 1 day = 24 hours * 60 minutes * 60 seconds * 1,000 ms = 86,400,000 [ms](https://en.wikipedia.org/wiki/Millisecond)
  - after that the user has to do a login again as redirect to login ui-screen if the user tried to access a ui-screen or backend-rest-endpoint to get a new [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

***
***
***

# Example of a university system

1 network with n sub-networks planned via `network engineers` during the design phase using the help of `Internal IT Unit`.

Users-db should be planned within the network of the internal system.
 
Users registration via administration of the university, then it shall be reused via another network of the other system.