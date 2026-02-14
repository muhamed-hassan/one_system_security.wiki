![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Instructions:

* Start MySQL server dbms
  - execute `db\schema.sql` and `db\init-data.sql` once

* `Users administration component` for registering citizens over a country:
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
      cd users_administration_component
      mvn clean package
      java -jar target\users_administration_component-1.0.jar
      ```

* `Authentication component` for login purposes.
  - Run from the command prompt:
    - ```
      cd authentication-component
      mvn clean package
      java -jar target\authentication-component-1.0.jar
      ```

* Business components represent business activities upon applying automation from a manual-system which interact with the frontend channels that have the below common configuration:
  - DB connection configuration:
    - ```
      spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
      spring.datasource.driverClassName=com.mysql.jdbc.Driver
      spring.datasource.url=jdbc:mysql://localhost:3306/system_security
      spring.datasource.username=root
      spring.datasource.password=root
      ```
  - `business-component-1`
  - `business-component-2`
  - Run from the command prompt:
    - ```
      cd business-component-<N>
      mvn clean package
      java -jar target\business-component-<N>-1.0.jar
      ```

***

# Those components shall be live on those ports on the same machine to avoid port conflict:

* Authentication component [8081]
* Users administration component [8080]
* Business component 1 [8082]
* Business component 2 [8083]

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)