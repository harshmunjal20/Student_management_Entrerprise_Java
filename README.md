# Student Management System — Enterprise Java

A Spring Boot REST API for managing students and courses, developed to practice Enterprise Java concepts including REST controllers, persistence with JPA, relational modeling, validation, security, and testing.

> This is a backend learning project. No frontend is included.

## Tech Stack

- **Java 21** and **Spring Boot 4.1.2**
- **Spring MVC** for REST endpoints
- **Spring Data JPA / Hibernate** and **MySQL** for persistence
- **Jakarta Bean Validation** for request validation
- **Spring Security (HTTP Basic)** for endpoint authentication
- **Maven / Maven Wrapper** for builds
- **Spring Boot Test, MockMvc, TestNG** for testing (test configuration needs review; see below)

## Features

- Create, read, update, and delete students.
- Find students by exact name, partial name, or email.
- Sort students by name and retrieve paginated student records.
- List courses and add courses to existing students.
- Persist student–course relationships using JPA.
- Return HTTP 404 for missing students and HTTP 400 for failed bean validation.
- Require HTTP Basic authentication for all routes except `GET /hello`.

## Architecture

```text
Client (Postman / curl)
        |
Spring Security Filter Chain
        |
HelloController (REST API)
        |
StudentRepository / CourseRepository
        |
Spring Data JPA / Hibernate
        |
       MySQL
```

Currently the controller accesses repositories directly; a dedicated service layer has not been implemented.

### Project Structure

```text
src/
├── main/java/com/example/ucs067/studentmanagement/
│   ├── StudentManagementApplication.java   # Entry point
│   ├── Student.java                        # Student entity
│   ├── Course.java                         # Course entity
│   ├── controller/HelloController.java     # REST API endpoints
│   ├── repository/StudentRepository.java   # Student CRUD and searches
│   ├── repository/CourseRepository.java    # Course persistence
│   ├── config/SecurityConfig.java          # HTTP Basic security
│   └── exception/GlobalExceptionHandler.java
└── test/java/com/example/ucs067/studentmanagement/
    └── StudentManagementApplicationTests.java
pom.xml
mvnw
mvnw.cmd
```

### Data Model

- `Student`: `id`, `name`, `email`, `courses`.
- `Course`: `id`, `courseName`, `credits`, `student`.
- A `Student` has multiple `Course` records (`@OneToMany`), while each `Course` belongs to one `Student` (`@ManyToOne`).
- The student-to-courses association uses `cascade = CascadeType.ALL` and `orphanRemoval = true`.
- `@JsonManagedReference` and `@JsonBackReference` prevent infinite recursive JSON serialization.

## Implementation Steps

1. **Initialize Spring Boot:** Set up a Java 21 Maven project and add Spring MVC, Spring Data JPA, MySQL, Validation, Security, and testing dependencies in `pom.xml`.
2. **Create entity classes:** Use `@Entity`, `@Id`, and `@GeneratedValue` to model students and courses as database tables.
3. **Map entity relationships:** Configure the `@OneToMany`/`@ManyToOne` association to connect courses to students.
4. **Add repository interfaces:** Extend `JpaRepository` for CRUD methods and add derived queries such as `findByNameContaining`.
5. **Build the REST controller:** Implement GET, POST, PUT, and DELETE handlers using Spring MVC annotations.
6. **Implement sorting and pagination:** Use `Sort` and `Pageable` from Spring Data.
7. **Add validation and error handling:** Use `@Valid`, validation constraints, and a global `@RestControllerAdvice`.
8. **Secure API routes:** Set up HTTP Basic authentication in `SecurityConfig`.
9. **Write tests:** Use Spring Boot Test and MockMvc to verify endpoints and response codes; resolve the current test discrepancies before treating tests as passing.

## Prerequisites

- JDK **21**
- A running **MySQL** server
- Git
- An IDE or terminal; Maven is optional because a Maven Wrapper is included
- Optional: Postman or curl to test the endpoints

## Running the Application

### 1. Clone the repository

```bash
git clone https://github.com/harshmunjal20/Student_management_Entrerprise_Java.git
cd Student_management_Entrerprise_Java
```

### 2. Create the database

Connect to your MySQL instance and execute:

```sql
CREATE DATABASE student_management;
```

### 3. Configure the application

The repository does **not** currently contain an `application.properties` file. Create `src/main/resources/application.properties` with these local-development settings:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/student_management
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=${APP_USERNAME}
spring.security.user.password=${APP_PASSWORD}
server.port=8080
```

Set the environment variables before running. For example, on Linux/macOS:

```bash
export DB_USERNAME=your_mysql_user
export DB_PASSWORD=your_mysql_password
export APP_USERNAME=admin
export APP_PASSWORD=your_local_password
```

On Windows PowerShell, set the same variables with `$env:DB_USERNAME="..."`, etc. Do not commit credentials. `ddl-auto=update` is for local experimentation; prefer database migrations for production.

### 4. Start the server

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

After successful startup, the server listens at `http://localhost:8080`.

### 5. Build and test

```bash
./mvnw test
./mvnw clean package
java -jar target/student-management-0.0.1-SNAPSHOT.jar
```

On Windows, replace `./mvnw` with `.\mvnw.cmd`. **Tests may currently fail:** review the caveats below.

## REST API Reference

Except for `GET /hello`, endpoints require HTTP Basic authentication.

| Method | Route | Description |
| --- | --- | --- |
| GET | `/hello` | Public greeting |
| GET | `/student` | Return a hardcoded sample student |
| GET | `/students` | Get all students |
| POST | `/students` | Create a student |
| GET | `/students/{id}` | Get student by ID |
| PUT | `/students/{id}` | Update a student's name and email |
| DELETE | `/students/{id}` | Delete a student |
| GET | `/students/search/name/{name}` | Search by exact name |
| GET | `/students/search/name/contains/{keyword}` | Search by partial name |
| GET | `/students/search/email/{email}` | Search by exact email |
| GET | `/students/sort/name` | Sort students by name |
| GET | `/students/page?page=0&size=10&sort=name,asc` | Paginated and sorted students |
| GET | `/courses` | List all courses |
| POST | `/students/{studentId}/courses` | Add a course to an existing student |

### Example API Requests

Public greeting:

```bash
curl http://localhost:8080/hello
```

Create a student:

```bash
curl -u admin:your_local_password \
  -H "Content-Type: application/json" \
  -d '{"name":"Aditi Sharma","email":"aditi@example.com"}' \
  http://localhost:8080/students
```

Fetch all students:

```bash
curl -u admin:your_local_password http://localhost:8080/students
```

Fetch a page of students:

```bash
curl -u admin:your_local_password "http://localhost:8080/students/page?page=0&size=5&sort=name,asc"
```

Add a course to an existing student (example ID `1`):

```bash
curl -u admin:your_local_password \
  -H "Content-Type: application/json" \
  -d '{"courseName":"Enterprise Java","credits":4}' \
  http://localhost:8080/students/1/courses
```

## Key Concepts and Learning Outcomes

This project provides practical experience with:

1. **Spring Boot configuration and dependency management:** Maven dependencies, Spring Boot auto-configuration, and application entry points.
2. **REST API development:** HTTP methods, path variables, JSON request bodies, response entities, and status codes.
3. **Dependency injection:** Constructor injection of Spring Data repository dependencies into a controller.
4. **JPA/Hibernate ORM:** Mapping Java objects to relational tables and managing generated identifiers.
5. **Entity relationships:** One-to-many / many-to-one modeling, cascade operations, and orphan removal.
6. **Spring Data JPA queries:** Built-in repository methods, derived queries, sorting, and pagination.
7. **Bean validation:** Declaring request constraints and understanding field-level validation errors.
8. **Exception handling:** Using `@RestControllerAdvice` and `@ExceptionHandler` for consistent HTTP errors.
9. **Spring Security fundamentals:** HTTP Basic authentication, request authorization, and route access controls.
10. **Backend testing:** Using MockMvc to test status codes and responses and learning to identify mismatches between tests, validation, and authentication.

## Current Limitations and Future Improvements

- **Validation tests are not aligned with the entities.** In `Student.java`, the `@NotBlank` annotation for `name` and `@Email` annotation for `email` are commented out, yet the tests expect validation errors for these fields.
- **Security tests need adjustment.** The test for `POST /students` supplies no authentication, but the security configuration protects that endpoint. The TestNG/Spring test integration may also require attention. The test suite has not been verified as passing.
- **Security is for learning.** The current configuration disables CSRF protection and uses HTTP Basic, without user roles or a persistent user database.
- **A service layer and DTOs are not implemented.** The controller interacts directly with repositories and returns JPA entities.
- **Course management is partial.** Courses can be added and listed, but they do not yet have dedicated update and delete endpoints.
- **Production improvements:** Add Flyway/Liquibase migrations, clearer error models, integration tests, API documentation with OpenAPI, and environment-specific deployment configuration.

## Author

[Harsh Munjal](https://github.com/harshmunjal20)

*An Enterprise Java learning project demonstrating a Spring Boot REST backend and relational data persistence.*
