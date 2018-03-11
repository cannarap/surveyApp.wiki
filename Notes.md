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

# Test Results
## URL 
### GET http://localhost:8080/surveyService/getAllQuestions
### GET http://localhost:8080/surveyService/getQuestionWithAnswers/2
### GET http://localhost:8080/surveyService/analyseQuestionWithAllAnswers/2

### POST http://localhost:8080/surveyService/addQuestion?surveyName=testSurvey
### POST http://localhost:8080/surveyService/updateQuestion?surveyName=testSurvey
### Sample JSON
{
	"id": null,
	"text": "did you pass the test",
	"options": [{
		"id": null,
		"value": "yes"
	}, {
		"id": null,
		"value": "no"
	}],
	"survey": {
		"id" : 1,
		"name": "testSurvey"
	}
}

### DELETE http://localhost:8080/surveyService/deleteQuestion/22

### POST http://localhost:8080/surveyService/addAnswer?questionId=22
### POST http://localhost:8080/surveyService/updateAnswer?questionId=22
### Sample JSON
{
		"id": null,
		"user": {
			"id": 7,
			"name": "testUser1"
		},
		"selectedOption": {
			"id": 24,
			"value": "no"
		}
}

### DELETE http://localhost:8080/surveyService/deleteAnswer/14



