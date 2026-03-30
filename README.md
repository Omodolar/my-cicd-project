# Java Backend Application

A simple Java Spring Boot backend application with REST APIs and basic user management.

## Features

- ✅ **Spring Boot 3.x** - Modern Java web framework
- ✅ **REST APIs** - User management endpoints (CRUD operations)
- ✅ **JPA/Hibernate** - Database ORM with H2 in-memory database
- ✅ **Validation** - Input validation with Jakarta Bean Validation
- ✅ **Testing** - JUnit 5 and Mockito unit tests

## Prerequisites

- **Java 17+** - [Download](https://www.oracle.com/java/technologies/downloads/#java17)
- **Maven 3.6+** - [Download](https://maven.apache.org/download.cgi)

## Quick Start

### 1. Clone and Build
```bash
git clone <repository-url>
cd java-backend-app
mvn clean install
```

### 2. Run the Application
```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

## API Endpoints

### Health Check
```bash
GET /api/users/health
```

### Create User
```bash
POST /api/users
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890"
}
```

### Get All Users
```bash
GET /api/users
```

### Get User by ID
```bash
GET /api/users/{id}
```

### Update User
```bash
PUT /api/users/{id}
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "phone": "0987654321"
}
```

### Delete User
```bash
DELETE /api/users/{id}
```

## Configuration

The application uses H2 in-memory database by default for development. The database is automatically created and populated when the application starts.

### H2 Console (Development)
Access the H2 database console at: `http://localhost:8080/h2-console`

Default credentials:
- JDBC URL: `jdbc:h2:mem:testdb`
- Username: (leave empty)
- Password: (leave empty)

## Technologies Used

- **Spring Boot 3.2.3**
- **Spring Data JPA**
- **Spring Web**
- **Spring Validation**
- **H2 Database** (default)
- **JUnit 5**
- **Mockito**

## Project Structure

```
java-backend-app/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/javabackendapp/
│   │   │       ├── JavaBackendAppApplication.java
│   │   │       ├── controller/
│   │   │       │   └── UserController.java
│   │   │       ├── model/
│   │   │       │   └── User.java
│   │   │       ├── repository/
│   │   │       │   └── UserRepository.java
│   │   │       └── service/
│   │   │           └── UserService.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/
│           └── com/example/javabackendapp/
│               ├── controller/
│               │   └── UserControllerTest.java
│               └── service/
│                   └── UserServiceTest.java
├── pom.xml
├── README.md
└── .gitignore
```

## Testing

Run the tests:
```bash
mvn test
```

## Troubleshooting

### Port Already in Use
```bash
# On Windows
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# On Linux/Mac
lsof -i :8080
kill -9 <PID>
```

---

**Happy Coding!** 🚀
