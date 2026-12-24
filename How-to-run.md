![wp11266092](https://user-images.githubusercontent.com/17825804/219566034-f2326610-b1dc-4f41-bf66-6dd98f6fa972.png)

***

# Instructions:

* DB connection configuration for all components:
  - ```
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
    spring.datasource.driverClassName=com.mysql.jdbc.Driver
    spring.datasource.url=jdbc:mysql://localhost:3306/system_security
    spring.datasource.username=root
    spring.datasource.password=root
    ```

* `System security` service:
  - Used for:
    - registering citizens over a country.
    - login purposes.
  - Run from the command prompt:
    - ```
      cd system-security
      mvn clean package
      java -jar target\system-security-1.0.jar
      ```

* Business services represent business activities upon applying automation from a manual-system which interact with the frontend channels that have the below common configuration:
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

  * System security service [8080]
  * Business service 1 [8082]
  * Business service 2 [8083]

***

To get more visibility, you can use this awesome 😍 command_line-tool [`CURL`](https://curl.se/docs/manpage.html)