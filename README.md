##  Student Management System

A RESTful backend application built with **Spring Boot** for managing students and the courses they are enrolled in. It supports full CRUD operations, searching, sorting, pagination, input validation, global exception handling and HTTP Basic authentication, with data stored in a **MySQL** database.

---

##  Project Overview

My goal with this project is to build a backend service that manages student records and their enrolled courses. It exposes REST APIs that a client (Postman, a browser app, or a mobile app) can call to create, view, update, delete, search and sort students, and to attach courses to a student.

```
 Postman / curl
      │   HTTP + JSON
      ▼
 SecurityConfig ── is this /hello? ── yes ──┐
      │ no                                  │
      ▼                                     │
 HTTP Basic check (admin credentials)       │
      │ ok                                  │
      ▼                                     ▼
 HelloController  ◄─────────────────────────┘
      │
      ├── @Valid fails ──► GlobalExceptionHandler ──► 400 + {field: message}
      │
      ▼
 StudentRepository / CourseRepository
      │   Hibernate generates the SQL
      ▼
   MySQL (studentdb)
```


---

##  Features

- Create, read, update and delete students (CRUD)
- Add courses to a student (one-to-many relationship)
- Search students by exact name, partial name, or email
- Sort students by name
- Pagination support
- Input validation (`@NotBlank`, `@Email`) with clean JSON error responses
- Global exception handling
- HTTP Basic authentication using Spring Security

---

##  Tech Stack

| Layer       | Technology                      |
|-------------|---------------------------------|
| Language    | Java 21                         |
| Framework   | Spring Boot 4.1.1               |
| Web         | Spring Web MVC                  |
| Database    | MySQL                           |
| ORM         | Spring Data JPA / Hibernate     |
| Security    | Spring Security (HTTP Basic)    |
| Validation  | Spring Boot Starter Validation  |
| Build Tool  | Maven (Maven Wrapper included)  |
| Testing     | JUnit                           |

---

##  Project Structure

```
student-management/
├── pom.xml
├── mvnw / mvnw.cmd
└── src/
    ├── main/
    │   ├── java/com/example/ucs067/studentmanagement/
    │   │   ├── StudentManagementApplication.java
    │   │   ├── Student.java
    │   │   ├── Course.java
    │   │   ├── config/SecurityConfig.java
    │   │   ├── controller/HelloController.java
    │   │   ├── exception/GlobalExceptionHandler.java
    │   │   └── repository/
    │   │       ├── StudentRepository.java
    │   │       └── CourseRepository.java
    │   └── resources/application.properties
    └── test/java/.../StudentManagementApplicationTests.java
```

---

##  How I built it (Inplementation Steps)

### Step 1: Project setup
- I generated a Spring Boot project (Java 21, Maven) with the Web, Data JPA, MySQL Driver, Validation, Security and DevTools dependencies.
- I created the main class `StudentManagementApplication` and annotated it with `@SpringBootApplication`.

### Step 2: First REST endpoint
- I created `HelloController` with `@RestController` and a `GET /hello` endpoint to confirm the server runs.
- I added a `GET /student` endpoint that returns a sample `Student` object as JSON.

### Step 3: Database connection
- I configured MySQL in `application.properties` (datasource URL, username, password).
- I set `spring.jpa.hibernate.ddl-auto=update` so Hibernate creates and updates tables automatically.

### Step 4: Entity and repository
- I created the `Student` entity (`@Entity`, `@Table`, `@Id`, `@GeneratedValue`).
- I created `StudentRepository`, extending `JpaRepository<Student, Integer>`.

### Step 5: CRUD operations
- I implemented `GET /students`, `GET /students/{id}`, `POST /students`, `PUT /students/{id}` and `DELETE /students/{id}`.
- I used `ResponseEntity` to return proper status codes such as `200 OK` and `404 Not Found`.

### Step 6: Validation and exception handling
- I added `@NotBlank` and `@Email` constraints and `@Valid` on request bodies.
- I created `GlobalExceptionHandler` (`@RestControllerAdvice`) to return field-wise error messages with `400 Bad Request`.

### Step 7: Derived queries, sorting and pagination
- I added `findByName`, `findByNameContaining` and `findByEmail`.
- I added sorting with `Sort.by("name")` and pagination with `Pageable`.

### Step 8: Entity relationships
- I created the `Course` entity and linked it to `Student` using `@OneToMany` / `@ManyToOne`.
- I used `@JsonManagedReference` and `@JsonBackReference` to avoid infinite recursion.
- I created `CourseRepository` and endpoints to add a course to a student and list all courses.

### Step 9: Security
- I added Spring Security with HTTP Basic authentication in `SecurityConfig`.
- I made `GET /hello` public and required authentication for every other endpoint.

### Step 10: Testing
- I tested all endpoints using Postman and added a basic JUnit test class.
---

##  Challenges I Faced

### 1. Infinite recursion when returning a student with courses
**Problem:** After linking `Student` and `Course` with `@OneToMany` / `@ManyToOne`, `GET /students/{id}` crashed. A student contained its courses, and each course contained the student again, so JSON serialization looped forever.
**Solution:** I used `@JsonManagedReference` on the student's course list and `@JsonBackReference` on the course's student field, so the course is serialized inside the student but not the other way round.

### 2. Spring Security locked every endpoint, including `/hello`
**Problem:** As soon as I added Spring Security, every request returned `401 Unauthorized`, even the simple hello endpoint I used to check that the server was running.
**Solution:** I wrote a custom `SecurityFilterChain` in `SecurityConfig` that permits `GET /hello` and requires HTTP Basic authentication for everything else, and set the username and password in `application.properties`.

##  Running the Application

### Prerequisites
- **JDK 21** or higher
- **MySQL 8+** running on port `3306`
- **Maven** (optional, `mvnw` is included)
- **Postman** or `curl`

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/student-management.git
cd student-management
```

### 2. Create the database
```sql
CREATE DATABASE studentdb;
```

### 3. Configure `application.properties`
```properties
spring.application.name=student-management
server.port=8081

spring.datasource.url=jdbc:mysql://localhost:3306/studentdb
spring.datasource.username=<your-mysql-username>
spring.datasource.password=<your-mysql-password>

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.security.user.name=<api-username>
spring.security.user.password=<api-password>
```

### 4. Run the application
```bash
./mvnw spring-boot:run        # Linux / macOS
mvnw.cmd spring-boot:run      # Windows
```

### 5. Test it
```bash
curl http://localhost:8081/hello
curl -u <api-username>:<api-password> http://localhost:8081/students
```

### 6. Run the unit tests
```bash
./mvnw test
```

---

##  API Endpoints

| Method | Endpoint                                   | Description                  |
|--------|--------------------------------------------|------------------------------|
| GET    | `/hello`                                   | Hello message (no auth)      |
| GET    | `/student`                                 | Returns a sample student     |
| GET    | `/students`                                | Get all students             |
| GET    | `/students/{id}`                           | Get a student by ID          |
| POST   | `/students`                                | Add a new student            |
| PUT    | `/students/{id}`                           | Update an existing student   |
| DELETE | `/students/{id}`                           | Delete a student             |
| GET    | `/students/search/name/{name}`             | Search by exact name         |
| GET    | `/students/search/name/contains/{keyword}` | Search by partial name       |
| GET    | `/students/search/email/{email}`           | Search by email              |
| GET    | `/students/sort/name`                      | Get students sorted by name  |
| GET    | `/students/page?page=0&size=5`             | Get students with pagination |
| POST   | `/students/{studentId}/courses`            | Add a course to a student    |
| GET    | `/courses`                                 | Get all courses              |

---

##  Sample Requests and Responses

`POST /students`
```json
{ "name": "Rahul Sharma", "email": "rahul@example.com" }
```

`POST /students/1/courses`
```json
{ "courseName": "Data Structures", "credits": 4 }
```

`GET /students/1`
```json
{
  "id": 1,
  "name": "Rahul Sharma",
  "email": "rahul@example.com",
  "courses": [ { "id": 1, "courseName": "Data Structures", "credits": 4 } ]
}
```

Validation error (`400 Bad Request`):
```json
{
  "name": "must not be blank",
  "email": "must be a well-formed email address"
}
```

---

## Data model

```
students                         course
┌────────────┐   1        N     ┌───────────────┐
│ id (PK)    │◄─────────────────│ id (PK)       │
│ name       │                  │ course_name   │
│ email      │                  │ credits       │
└────────────┘                  │ student_id FK │
                                └───────────────┘
```

##  Key Concepts

| Concept | Where i used it in this project |
|---------|----------------------------------|
| Spring Boot & auto-configuration | `@SpringBootApplication` |
| REST API design | `@RestController`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@DeleteMapping` |
| Dependency Injection | Repositories injected into the controller |
| JPA / Hibernate (ORM) | `Student` and `Course` mapped to MySQL tables |
| Spring Data JPA | `JpaRepository` for CRUD, sorting and pagination |
| Derived query methods | `findByName`, `findByNameContaining`, `findByEmail` |
| Entity relationships | `@OneToMany` / `@ManyToOne` with cascade and orphan removal |
| JSON serialization | `@JsonManagedReference` / `@JsonBackReference` |
| Bean validation | `@NotBlank`, `@Email`, `@Valid` |
| Global exception handling | `@RestControllerAdvice` |
| Spring Security | HTTP Basic with a custom `SecurityFilterChain` |
| HTTP status codes | `ResponseEntity` (200, 400, 404) |
| Externalized configuration | `application.properties` |

---

##  Learning Outcomes

Through this project, I learned how to:
- Build and run a Spring Boot application from scratch using Maven.
- Design and implement RESTful APIs following proper HTTP conventions.
- Connect Spring Boot to MySQL and map Java classes to tables using JPA and Hibernate.
- Perform CRUD operations using Spring Data JPA repositories.
- Write custom query methods, and apply sorting and pagination.
- Model a one-to-many relationship and handle JSON serialization of related data.
- Validate input and return meaningful errors using a global exception handler.
- Secure API endpoints using Spring Security and HTTP Basic authentication.
- Test REST APIs using Postman and `curl`.
- Organize code into controller, repository, config and exception packages, and manage a project using Git and GitHub.

---

##  Future Improvements

- Add endpoints to update and delete individual courses
- Move logic into a separate service layer
- Role-based access control
- JWT-based authentication
- Frontend integration
- Docker support

---
##  Author
**Shresth**

