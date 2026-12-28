# Quiz Platform — Java Backend

A Spring Boot REST API for the companion React quiz application. The backend provides persistence and HTTP endpoints for user records, multiple-choice questions, quizzes, and submitted answers.

> **Project status:** This is a learning/demo backend. The current source does not implement production-grade authentication or authorization. Do not expose it publicly or use real user credentials or personal data until the security and data-handling issues below are addressed.

## Features implemented in the source
- User record CRUD endpoints.
- Login endpoint that checks a submitted username and password and returns an `admin`, `user`, or `invalid` role string.
- Question creation, retrieval, update, and deletion.
- Quiz creation, retrieval, update, and deletion.
- Quiz-question retrieval by quiz ID.
- User-answer submission and CRUD/retrieval endpoints.
- JPA persistence backed by PostgreSQL.

## Technology stack
- Java 17
- Spring Boot 3.1.0
- Spring Data JPA
- Spring Data REST dependency
- PostgreSQL JDBC driver
- Maven Wrapper
- JUnit 5 / Spring Boot Test

## Architecture

The Maven project is located in `QuizApplication/` and follows a conventional controller/service/repository/entity structure:

    QuizApplication/
    ├── pom.xml
    ├── mvnw
    └── src/
        ├── main/
        │   ├── java/com/telusko/contest/
        │   │   ├── controller/
        │   │   ├── entity/
        │   │   ├── repository/
        │   │   └── service/
        │   └── resources/application.properties
        └── test/java/com/telusko/contest/

## Run locally

### Prerequisites
- JDK 17
- PostgreSQL
- A database created for the application (the example below uses `quiz_app`)

### Configure the database

The application reads these environment variables:
- `DB_URL` — JDBC connection URL
- `DB_USERNAME` — database username
- `DB_PASSWORD` — database password

Linux or macOS:

    export DB_URL="jdbc:postgresql://localhost:5432/quiz_app"
    export DB_USERNAME="postgres"
    export DB_PASSWORD="change-me"
    cd QuizApplication
    ./mvnw spring-boot:run

Windows PowerShell:

    $env:DB_URL = "jdbc:postgresql://localhost:5432/quiz_app"
    $env:DB_USERNAME = "postgres"
    $env:DB_PASSWORD = "change-me"
    cd QuizApplication
    .\mvnw.cmd spring-boot:run

The Spring Boot application uses port `8080` by default. Replace the example password with a local value and never commit credentials.

## API overview

The following routes are defined by the current controllers. They are not a claim of secured or production-ready API access.

| Area | Method | Route |
|---|---|---|
| Login | POST | `/login` |
| Questions | POST | `/api/questions/addquestion` |
| Questions | GET | `/api/questions/getAllQuestion` |
| Questions | GET / PUT / DELETE | `/api/questions/{id}` |
| Quizzes | POST / GET | `/api/quizzes` |
| Quizzes | GET / PUT / DELETE | `/api/quizzes/{id}` |
| Quiz questions | GET | `/api/quizzes/getQuizQuestById/{id}` |
| User answers | POST / GET | `/api/user-answers` |
| User answers | GET / PUT / DELETE | `/api/user-answers/{id}` |
| Users | POST / GET | `/api/users` |
| Users | GET / PUT / DELETE | `/api/users/{id}` |

The companion React client currently calls `http://localhost:8080`. See the [Quiz-app frontend repository](https://github.com/gurusumiran25/Quiz-app).

## Build and test

Run these commands from `QuizApplication/`:

    ./mvnw test
    ./mvnw package

On Windows PowerShell, use `.mmvnw.cmd test` and `.mmvnw.cmd package`.

The repository currently contains a Spring application context-load test. This is only a basic startup test; it does not establish controller, repository, security, or end-to-end correctness. A PostgreSQL configuration is required for a successful application context run unless a test database is configured.

## Security and reliability limitations

These findings are based on the current checked-in source:
- **Plaintext password comparison:** the login controller compares the submitted password directly with the stored password. Passwords must be stored using a suitable one-way password hash and verified through a password encoder.
- **No authentication session or token:** login returns a role string; it does not establish a server-side session or issue a verified authentication token.
- **No role-based authorization:** admin and user routes are not protected by a Spring Security authorization policy. CORS is not authentication or access control.
- **Sensitive user data exposure risk:** user CRUD endpoints return `Users` entities, which include a password field. Do not expose these responses; use safe response DTOs that never include password hashes.
- **Untrusted user ID on answer submission:** the answer endpoint accepts a user ID in the request DTO rather than deriving the identity from an authenticated principal.
- **Broad answer-management operations:** user-answer update, delete, and list endpoints have no visible ownership or role checks.
- **CORS configuration:** several controllers allow `http://localhost:3000`, while `UserController` has no matching controller-level CORS annotation. Configure CORS centrally for known frontend origins.
- **Validation and error handling:** request DTO validation and consistent HTTP error responses should be added; current controller paths can surface unchecked exceptions.
- **Test coverage:** only a context-load test is present. Add unit, repository, controller, authorization, and integration tests using a controlled test database.
- **Database configuration:** credentials are externalized, but schema migration management and explicit database initialization instructions are not included.

## Recommended next improvements

1. Add Spring Security, password hashing, authenticated sessions or tokens, and explicit role-based endpoint authorization.
2. Replace entity responses with request/response DTOs and ensure password fields are never serialized.
3. Derive the submitting user from the authenticated principal rather than accepting a client-supplied user ID.
4. Add Bean Validation, centralized exception handling, and consistent status codes.
5. Configure CORS centrally and restrict it to the intended frontend origin(s).
6. Add PostgreSQL-backed integration tests and security regression tests.
7. Introduce database migrations (for example, Flyway) and document a reproducible local seed-data workflow.

## Related repository
- [Quiz Platform React frontend](https://github.com/gurusumiran25/Quiz-app)
