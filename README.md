# Quiz Platform — Java API

A Spring Boot API for the quiz platform, with controllers and persistence components for users, quizzes, questions, and submitted answers.

## Tech stack

- Java 17
- Spring Boot 3.1
- Spring Data JPA and Spring Data REST
- PostgreSQL
- Maven

## Run locally

Create a PostgreSQL database, then set connection values in your environment. The application reads `DB_URL`, `DB_USERNAME`, and `DB_PASSWORD` from the environment.

Linux or macOS:

```bash
export DB_URL="jdbc:postgresql://localhost:5432/quiz_app"
export DB_USERNAME="postgres"
export DB_PASSWORD="change-me"
cd QuizApplication
./mvnw spring-boot:run
```

PowerShell:

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/quiz_app"
$env:DB_USERNAME = "postgres"
$env:DB_PASSWORD = "change-me"
cd QuizApplication
.mvnw.cmd spring-boot:run
```

The app uses Spring Boot's default port, 8080. Replace the example password with a local value and keep it out of Git.

## Frontend

The companion React client is in [Quiz-app](https://github.com/gurusumiran25/Quiz-app). Its API URLs currently target `http://localhost:8080`.

## Repository layout

`QuizApplication/` contains the Maven project, Java source, resources, and tests.
