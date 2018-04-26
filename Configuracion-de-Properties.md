### Configuration de Properties

Este archivo está localizado en ${PROJECT_HOME}/src/main/resources/application.properties y no debe ser versionado, la estructura del archivo es la siguiente:

```properties
spring.messages.basename=i18n/messages

spring.data.mongodb.database=softtek_meetups
spring.data.mongodb.host=localhost
spring.data.mongodb.username=username
spring.data.mongodb.password=password

spring.profiles.include=development

emailer.url=http://jmailer.josdem.io/emailer/
emailer.path=message
template.register.name=register.ftl
template.register.path=recovery/activate/
server.name=http://localhost:8080/
token=token
```

Si estás usando una pataforma iOS o Linux, crea un directorio en el ${USER_HOME} llamado .softtek_meetups y dentro un archivo llamado `application-development.yaml` con este contenido

```yaml
spring:
  messages:
     basename: i18n/messages
  data:
    mongodb:
      database: softtek_meetups
      host: localhost
      username: username
      password: password
  profiles:
    include: development
emailer:
  url: http://jmailer.josdem.io/emailer/
  path: message
template:
  register:
    path: recovery/activate/
    name: register.ftl
  forgot:
    name: forgotPassword.ftl
    path: recovery/forgot/
server: http://localhost:8080/
token: token
```