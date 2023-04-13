![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Steps:

* Run DB using [`those configs`](https://github.com/muhamed-hassan/one_system_security_poc/wiki/ERD)
* [users_administration_api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api) for user's administration stuff like registration ... etc => [part of the internal system - for demo purposes it's made in Java]:
  - [Connection configuration](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.properties):
    - ![image](https://user-images.githubusercontent.com/17825804/231869916-6f60da5b-9f31-408c-9995-b5265107fd9f.png)
  - Run using:
    - Terminal: `./mvnw clean package spring-boot:run` **OR**
    - IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/java/com/poc/Launcher.java)
* [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/sample-app) => This one shall simulate a REST-API-SERVICE [represents a single business activity upon applying automation from a manual-system] which interacts with the frontend channels:
  - [Connection configuration](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/resources/application.properties):
    - ![image](https://user-images.githubusercontent.com/17825804/231869885-c3a878ae-dcc0-4a06-bc2f-85d9b4110e3d.png)
  - Run using:
    - Terminal: `./mvnw clean package spring-boot:run` **OR**
    - IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/Launcher.java)

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)