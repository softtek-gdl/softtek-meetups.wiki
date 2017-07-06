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
token=token
```

Si estás usando una pataforma iOS o Linux, crea un directorio en el ${USER_HOME} llamado .softtek_meetups y dentro un archivo llamado `application-development.yaml` con este contenido

```yaml
spring:
  messages:
     basename: i18n/messages
  datasource:
    url:  jdbc:mysql://localhost:3306/softtek_meetups
    username: softtekMeetupsUser
    password: s0ftt3kDB
    driverClassName: com.mysql.jdbc.Driver
    maxActive:  50
    maxIdle: 5
    minIdle: 25
    initialSize: 10
    validationQuery: SELECT 1
    testOnBorrow: true
    testOnReturn: false
    testWhileIdle: true
    timeBetweenEvictionRunsMillis: 5000
    minEvictableIdleTimeMillis: 60000
    maxWait: 10000
    template:
      cache: false
  jpa:
    generateDdl: true
    hibernate:
      DdlAuto: update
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