### Configuration de Properties

Este archivo está localizado en ${PROJECT_HOME}/src/main/resources/application.properties y no debe ser versionado, la estructura del archivo es la siguiente:

```properties
spring.messages.basename=i18n/messages

spring.datasource.url=jdbc:mysql://localhost:3306/vetlog_spring_boot
spring.datasource.username=username
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.jdbc.Driver

spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=create-drop
```