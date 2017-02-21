### Configuration de Properties

Este archivo está localizado en ${PROJECT_HOME}/src/main/resources/application.properties y no debe ser versionado, la estructura del archivo es la siguiente:

```properties
spring.messages.basename=i18n/messages

spring.datasource.url=jdbc:mysql://localhost:3306/softtek_meetups
spring.datasource.username=username
spring.datasource.password=password
spring.datasource.driver-class-name=com.mysql.jdbc.Driver

spring.jpa.generate-ddl=true
spring.jpa.hibernate.ddl-auto=update
spring.profiles.include=development

emailer.url=http://jmailer.josdem.io/emailer/
emailer.path=message
template.register.name=register.ftl
template.register.path=recovery/activate/
server.name=http://localhost:8080/
```