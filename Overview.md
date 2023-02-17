![schtgJ](https://user-images.githubusercontent.com/17825804/219566126-fcf77be5-4dad-4038-bae4-a57814189994.jpg)

***

### Design Notes for real world need:

* Choose a [relational-db](https://en.wikipedia.org/wiki/Relational_database) for that purpose like [`MySQL Server`](https://en.wikipedia.org/wiki/MySQL)
* MySQL-DB is installed inside a [VM](https://en.wikipedia.org/wiki/Virtual_machine) packed by [`Ubuntu Server LTS distro`](https://en.wikipedia.org/wiki/Ubuntu)
* 2 sub-networks contains 2 systems per each as below:
  - An **internal system** (like users registration system inside a university) using other technologies to fit that purpose and pick that stuff from the technologies taught inside the universities for handling **`estimated stable load`** as [`Microsoft technologies`](https://en.wikipedia.org/wiki/Microsoft):
    - [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) over [.Net](https://en.wikipedia.org/wiki/.NET) inside lovely [`Windows Server`](https://en.wikipedia.org/wiki/Windows_Server) boxes using [virtualization](https://en.wikipedia.org/wiki/Virtualization) model ONLY with [VMs](https://en.wikipedia.org/wiki/Virtual_machine) and awesome 😍 [SQL Server](https://en.wikipedia.org/wiki/Microsoft_SQL_Server) to manage internal work of employees, so it is good for internal systems. Same logic goes here which turns manual-information-systems into automated-information-systems. Then there is an integration (Think about [Euclidean geometry](https://en.wikipedia.org/wiki/Geometry#Euclidean_geometry) for a bit) between them and the other system which externalize the internal services to the final end users we shall use a [shared-db technique](https://www.enterpriseintegrationpatterns.com/patterns/messaging/SharedDataBaseIntegration.html) using [MySQL Server](https://en.wikipedia.org/wiki/MySQL) to store the users like students data. Just think about multiple [cooperated networks](https://en.wikipedia.org/wiki/Computer_network) for a sec
  - **Another system** using [`Sun technologies`](https://en.wikipedia.org/wiki/Sun_Microsystems) which are designed for **`high fluctuated loads over the time`** which is responsible of the authentication/authorization flow on the same DB instance and externalizing the services to the end users like: 
    - checking the results of exams, 
    - enrolling in certain subjects during a certain semester, 
    - ... etc
* Business activities tables can be added to the current [`mysql-schema`](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/db) as well. Just rename the `schema-name` to simulate a business real world case

***

### Example:

* [Users Administration API](https://github.com/muhamed-hassan/one_system_security_poc/wiki/Users-Administration-API): It's used here to write properly over this DB instance for integration purposes as mentioned before
   - in real world scenario: 
     - it should be written in [C#](https://en.wikipedia.org/wiki/C_Sharp_(programming_language)) as a REST API made for that purpose. Just follow [SRP](https://en.wikipedia.org/wiki/Single-responsibility_principle) and [KISS](https://en.wikipedia.org/wiki/KISS_principle). Just check the above points.
     - `password` shall be generated using certain rules of complexity, then the created account request (username/password) is sent via email to the end user
   - `username` shall be generated based on `name` to be unique which will be used later during login
     - Example: (namePart)(\_namePart)*
       - Where `namePart` can be firstName, secondName and so on ...
       - Generated `username` example from "[Nikola Tesla](https://en.wikipedia.org/wiki/Nikola_Tesla)" => **nikola_tesla** and in case of name duplication the generated username will be **nikola_tesla1** and so  on ...
   - unsecured [out of scope]
   - accepts a json payload of `user` who is a [system-actor](https://en.wikipedia.org/wiki/Actor_(UML)) from a certain type, so he/she can access the externalized service from outside properly
* [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/wiki/sample-app-details): Mimics a **single business activity** which comes from an entity that is subject to a governing system AKA manual-information-system which is about to be automated NOT from DARK MAGIC [SAAS](https://en.wikipedia.org/wiki/Software_as_a_service) theory like cow milk bottles 🤣 who came to the light from barbarians magicians who watches a lot of their dirty business movies AKA GANGS MAFIA in the hell before their life time. Something real and bloody authentic 💪
   - login endpoint (username/password) => [/authenticate](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/infrastructure/configs/JwtAuthenticationFilter.java)
   - security configs added over the [existing endpoints](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/interfaces/rest/controllers/SampleController.java) to differentiate between `user_a` and `user_b` types in the example: 
![image](https://user-images.githubusercontent.com/17825804/214508573-4f1b0b2a-3051-47b5-b7b4-ac136e5ddc03.png)


***

### Planned Logic:

* authentication flow: 
  - username/password using [login-form [Frontend (WEB | MOBILE)]](https://github.com/muhamed-hassan/one_system_security_poc/wiki#imagined-login-form-to-do-the-authentication) to get the [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

* authorization flow: 
  - decoding 'rol' property so the [Frontend (WEB | MOBILE)] can understand the authorization level of a user AKA the UI screens to be displayed.
  - exchanging [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) with subsequent requests as an 'Authorization' header after successful authentication during calling backend REST endpoints 
    - Used form in action: `Authorization: Bearer <JWT-TOKEN>`

* for moderate user experience, [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token) expiration is set to 1 day:
  - Used formula: 
    - 24 hours * 60 minutes * 60 seconds * 1,000 milli-seconds = 86,400,000 ms (ms refers to milli-seconds)
  - after that the user has to do a login again as redirect to login ui-screen if the user tried to access a ui-screen or backend-rest-endpoint to get a new [JWT-token](https://en.wikipedia.org/wiki/JSON_Web_Token)

***
***
***

### Example: University system

1 network with n sub-networks planned via `network engineers` during the [design phase](https://en.wikipedia.org/wiki/Systems_development_life_cycle#Design) using the help of [`Internal IT Unit`](https://github.com/muhamed-hassan/specialized-software-development-company-java-backend/wiki#organization-chart).

Users-db should be planned within the network of the internal system.
 
Users registration via administration of the university, then it shall be reused via another network of the other system.