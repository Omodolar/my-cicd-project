<<<<<<< HEAD
# Java Backend Application

A production-ready Java Spring Boot backend application with REST APIs, comprehensive testing, Docker support, and GitHub Actions CI/CD pipeline.

## Features

- ✅ **Spring Boot 3.x** - Modern Java web framework
- ✅ **REST APIs** - Fully functional user management endpoints
- ✅ **JPA/Hibernate** - Database ORM with support for MySQL, PostgreSQL, and H2
- ✅ **Validation** - Input validation with Jakarta Bean Validation
- ✅ **Testing** - JUnit 5, Mockito, and integration tests
- ✅ **Docker Support** - Docker and Docker Compose for containerization
- ✅ **CI/CD Pipeline** - GitHub Actions for automated build, test, and deployment
- ✅ **Security Scanning** - Trivy vulnerability scanner integration
- ✅ **Logging** - Structured logging configuration
- ✅ **Health Checks** - Application health endpoint

## Project Structure

```
java-backend-app/
├── .github/
│   ├── copilot-instructions.md    # Copilot instructions
│   └── workflows/
│       └── ci-cd.yml              # GitHub Actions CI/CD
├── src/
│   ├── main/
│   │   ├── java/com/example/app/
│   │   │   ├── JavaBackendAppApplication.java  # Main class
│   │   │   ├── controller/
│   │   │   │   └── UserController.java         # REST endpoints
│   │   │   ├── service/
│   │   │   │   └── UserService.java            # Business logic
│   │   │   ├── model/
│   │   │   │   └── User.java                   # Entity model
│   │   │   └── repository/
│   │   │       └── UserRepository.java         # Data access layer
│   │   └── resources/
│   │       └── application.properties          # Configuration
│   └── test/
│       └── java/com/example/app/
│           ├── controller/
│           │   └── UserControllerTest.java     # Controller tests
│           ├── service/
│           │   └── UserServiceTest.java        # Service tests
│           └── JavaBackendAppApplicationTest.java  # Integration tests
├── pom.xml                        # Maven configuration
├── Dockerfile                     # Docker image
├── docker-compose.yml             # Docker Compose setup
├── .gitignore                     # Git ignore rules
├── README.md                      # This file
```

## Prerequisites

- **Java 17+** - [Download](https://www.oracle.com/java/technologies/downloads/#java17)
- **Maven 3.6+** - [Download](https://maven.apache.org/download.cgi)
- **Docker & Docker Compose** (optional) - [Download](https://www.docker.com/products/docker-desktop)
- **Git** - [Download](https://git-scm.com/)

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/java-backend-app.git
cd java-backend-app
```

### 2. Build the Project

```bash
mvn clean install
```

### 3. Configure Database

Edit `src/main/resources/application.properties` to configure your database:

**For MySQL:**
```properties
spring.datasource.url=jdbc:mysql://localhost:3306/java_backend_db
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
spring.jpa.hibernate.ddl-auto=update
```

**For PostgreSQL:**
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/java_backend_db
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update
```

## Running the Application

### Option 1: Using Maven

```bash
mvn spring-boot:run
```

The application will start on `http://localhost:8080`

### Option 2: Using Java

```bash
mvn clean package
java -jar target/java-backend-app-1.0.0.jar
```

### Option 3: Using Docker Compose (Recommended for Development)

```bash
docker-compose up -d
```

This starts:
- Java Backend Application (port 8080)
- MySQL Database (port 3306)
- PostgreSQL Database (port 5432)

## API Endpoints

### Health Check
```bash
GET /api/users/health
```
Response: `Application is running`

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
  "phone": "9876543210"
}
```

### Delete User
```bash
DELETE /api/users/{id}
```

## Testing

### Run All Tests
```bash
mvn test
```

### Run Specific Test Class
```bash
mvn test -Dtest=UserServiceTest
```

### Run Tests with Coverage
```bash
mvn test jacoco:report
```

## Testing with Examples

### Using cURL

```bash
# Create a user
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890"
  }'

# Get all users
curl http://localhost:8080/api/users

# Get user by ID
curl http://localhost:8080/api/users/1

# Update user
curl -X PUT http://localhost:8080/api/users/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@example.com",
    "phone": "9876543210"
  }'

# Delete user
curl -X DELETE http://localhost:8080/api/users/1
```

## Building Docker Image

```bash
docker build -t java-backend-app:latest .
```

### Running Docker Container

```bash
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/java_backend_db \
  -e SPRING_DATASOURCE_USERNAME=root \
  -e SPRING_DATASOURCE_PASSWORD=your_password \
  java-backend-app:latest
```

## CI/CD Pipeline

The GitHub Actions workflow (`.github/workflows/ci-cd.yml`) includes:

1. **Build & Test** - Compiles code, runs unit and integration tests
2. **Code Quality** - Code formatting and style checks
3. **Security Scan** - Vulnerability scanning using Trivy
4. **Deploy** - Deployment to production (when merged to main branch)

### Workflow Triggers
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

### Artifact Uploads
- Test results from Maven Surefire
- Built JAR file for deployment

## Configuration Files

### application.properties
Default configuration with H2 in-memory database for development/testing.

Options:
- **Server**: Port, context path
- **Database**: URL, username, password, connection pooling
- **JPA/Hibernate**: DDL strategy, SQL formatting, dialect selection
- **Logging**: Log level, file output, pattern formatting
- **Actuator**: Health, info, metrics endpoints

### Maven (pom.xml)
Includes:
- Spring Boot 3.2.3
- Spring Data JPA, Web, Validation
- MySQL & PostgreSQL drivers
- Lombok, DevTools
- JUnit 5, Mockito test dependencies
- Maven plugins for compilation, testing, and packaging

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

### Database Connection Issues
- Verify database server is running
- Check credentials in `application.properties`
- Ensure database exists: `CREATE DATABASE java_backend_db;`

### Maven Build Issues
```bash
mvn clean -DskipTests
mvn install
```

### Docker Issues
```bash
docker-compose down -v  # Remove all volumes
docker-compose up --build  # Rebuild images
```

## IDE Setup

### VS Code
Install recommended extensions:
- Extension Pack for Java (Microsoft)
- Spring Boot Extension Pack (Vmware)
- Maven for Java (Microsoft)
- Postman (extension for API testing)

### IntelliJ IDEA
- Community or Ultimate Edition
- Spring Boot plugin (usually pre-installed)
- JPA Buddy plugin (optional)

## Database Management

### MySQL
```bash
# Access MySQL CLI from Docker
docker exec -it java-backend-mysql mysql -u root -p

# Create database
CREATE DATABASE java_backend_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### PostgreSQL
```bash
# Access PostgreSQL CLI from Docker
docker exec -it java-backend-postgres psql -U backend_user -d java_backend_db

# List databases
\l
```

## Logging

Logs are configured in `application.properties` and will be written to `logs/application.log`.

Configure log levels:
```properties
logging.level.root=INFO
logging.level.com.example.app=DEBUG
```

View logs:
```bash
tail -f logs/application.log
```

## Production Deployment

### Using Docker
1. Build the image: `docker build -t java-backend-app:v1.0.0 .`
2. Push to registry: `docker push your-registry/java-backend-app:v1.0.0`
3. Deploy using Kubernetes, Docker Swarm, or cloud platforms

### Environment Variables
- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`
- `SPRING_JPA_HIBERNATE_DDL_AUTO`
- `SERVER_PORT`

### Recommended Cloud Platforms
- **AWS EC2** with RDS database
- **Google Cloud Run** with Cloud SQL
- **Azure App Service** with Azure Database
- **DigitalOcean App Platform**
- **Heroku**

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/new-feature`
3. Commit changes: `git commit -am 'Add new feature'`
4. Push to branch: `git push origin feature/new-feature`
5. Submit a pull request

## License

This project is licensed under the MIT License - see LICENSE file for details.

## Support

For issues and questions:
- Open an issue on GitHub
- Review existing documentation
- Check the troubleshooting section

## Changelog

### Version 1.0.0
- Initial release
- Spring Boot 3.x setup
- User management REST API
- Unit and integration tests
- GitHub Actions CI/CD
- Docker support
- Database flexibility (MySQL, PostgreSQL, H2)

---

**Happy Coding!** 🚀
=======
# my-cicd-project
>>>>>>> origin/main
