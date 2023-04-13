![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Steps:

- Run DB using [`those configs`](https://github.com/muhamed-hassan/one_system_security_poc/wiki/ERD)
- Run [users_administration_api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api) for user's administration stuff like registration ... etc => [part of the internal system - for demo purposes it's made in Java]:
  - Using Terminal: `./mvnw clean package spring-boot:run` **OR**
  - Using IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/java/com/poc/Launcher.java)
- Run [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/sample-app) => This one shall simulate a REST-API-SERVICE [represents a single business activity upon applying automation from a manual-system] which interacts with the frontend channels:
  - Using Terminal: `./mvnw clean package spring-boot:run` **OR**
  - Using IDE: Launch the app using the [**`main()`**](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/sample-app/src/main/java/com/poc/Launcher.java)

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)