### DB shall be up and running (This POC used MySQL Server Community Edition with MySQL Workbench)

***

### Run [users_administration_api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api) for user's administration stuff like registration ... etc => [part of the internal system - for demo purposes it's made in Java]:

* Using Terminal: `./mvnw clean package spring-boot:run`

**OR**

* Using IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/java/com/poc/Launcher.java#L9)

***

### Run [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/sample-app) => This one shall simulate a REST-API-SERVICE [represents a business activity upon applying automation from manual-system] which interacts with the frontend channels:

* Using Terminal: `./mvnw clean package spring-boot:run`

**OR**

* Using IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/Launcher.java#L9)

***

This [tool](https://www.postman.com/downloads/) is recommended to interact with those REST-API-SERVICEs.

To get more visibility, you can use this awesome 😍 command_line-utility [`CURL`](https://curl.se/docs/manpage.html)