![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Instructions:

* Run DB using [`those configs`](https://github.com/muhamed-hassan/one_system_security_poc/wiki/ERD)

* [Authentication component](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/authentication-component) for login purposes.
  - **Run from the command prompt:** 
    - ```
      cd authentication-component
      mvn clean package
      java -jar target\authentication-component-1.0.jar
      ```

* [Users administration api](https://github.com/muhamed-hassan/one_system_security_poc/tree/master/users_administration_api) for user's administration stuff like registration ... etc => [part of the internal system - for demo purposes it's made in Java]:
  - [Connection configuration](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/users_administration_api/src/main/resources/application.properties):
    - ![image](https://user-images.githubusercontent.com/17825804/231869916-6f60da5b-9f31-408c-9995-b5265107fd9f.png)
  - **Run from the command prompt:** 
    - ```
      cd users_administration_api
      mvn clean package
      java -jar target\users_administration_api-1.0.jar
      ```

* Business components represent business activities upon applying automation from a manual-system which interact with the frontend channels have the below common configuration:
  - Connection configuration:
    - ![image](https://user-images.githubusercontent.com/17825804/231869885-c3a878ae-dcc0-4a06-bc2f-85d9b4110e3d.png)
  - [business-component-1](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-1/src/main/resources/application.properties)
  - [business-component-2](https://github.com/muhamed-hassan/one_system_security_poc/blob/master/business-component-2/src/main/resources/application.properties)
  - **Run from the command prompt:** 
    - ```
      cd business-component-<N>
      mvn clean package
      java -jar target\business-component-<N>-1.0.jar
      ```

***

# Those components shall be live on those ports on the same machine to avoid port conflict:

* Authentication component [8081]
* Users administration api [8080]
* Business component 1 [8082]
* Business component 2 [8083]

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)