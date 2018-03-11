# Requirements:
* Java 1.8
* mvn
* MySQL

# Application Properties
* spring.jpa.hibernate.ddl-auto=update
* spring.datasource.url=jdbc:mysql://localhost:3306/survey?userSSL=false
* spring.datasource.username=surveyadmin
* spring.datasource.password=surveyadmin
* spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5Dialect

# How to run
* git clone https://github.com/cannarap/surveyApp.git
* cd surveyApp
* mvn spring-boot:run
