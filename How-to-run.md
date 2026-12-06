![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Instructions:

* Start MySQL server dbms
  - execute `db\schema.sql` and `db\initialize_system_settings.sql` once

* `Users administration` service for registering citizens over a country:
  - DB connection configuration:
    - ```
      spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
      spring.datasource.driverClassName=com.mysql.jdbc.Driver
      spring.datasource.url=jdbc:mysql://localhost:3306/system_security
      spring.datasource.username=root
      spring.datasource.password=root
      ```
  - Run from the command prompt: 
    - ```
      cd users-administration
      mvn clean package
      java -jar target\users-administration-1.0.jar
      ```

* `Authentication` service for login purposes.
  - Run from the command prompt:
    - ```
      cd authentication
      mvn clean package
      java -jar target\authentication-1.0.jar
      ```

* Business services represent business activities upon applying automation from a manual-system which interact with the frontend channels that have the below common configuration:
  - DB connection configuration:
    - ```
      spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
      spring.datasource.driverClassName=com.mysql.jdbc.Driver
      spring.datasource.url=jdbc:mysql://localhost:3306/system_security
      spring.datasource.username=root
      spring.datasource.password=root
      ```
  - `business-service-1`
  - `business-service-2`
  - Run from the command prompt:
    - ```
      cd business-service-<N>
      mvn clean package
      java -jar target\business-service-<N>-1.0.jar
      ```

***

# Those components shall be live on those ports on the same machine to avoid port conflict:

* Users administration service [8080]
* Authentication service [8081]
* Business service 1 [8082]
* Business service 2 [8083]

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)