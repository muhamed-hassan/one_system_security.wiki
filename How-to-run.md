### DB shall be up and running (This POC used MySQL Server Community Edition with MySQL Workbench)

***

### Run [users_administration_api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api) for user's administration stuff like registration ... etc => [part of the internal system - for demo purposes it's made in Java]:
`./mvnw clean package spring-boot:run`

***

### Run [sample-app](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/sample-app) => This one shall simulate a REST-API-SERVICE [represents a business activity upon applying automation from manual-system] which interacts with the frontend channels:
`./mvnw clean package spring-boot:run`

***

This [tool](https://www.postman.com/downloads/) is recommended to interact with those REST-API-SERVICEs.

To get more visibility, you can use this awesome 😍 command_line-utility [`CURL`](https://curl.se/docs/manpage.html)