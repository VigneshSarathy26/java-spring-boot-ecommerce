# Ecommerce API - Spring Boot Scaffolding

This is a robust, production-ready scaffolding for a Java Spring Boot e-commerce application.

## Technology Stack
- **Framework**: Spring Boot 3.3
- **Database (SQL)**: PostgreSQL (Primary persistence, Flyway migrations)
- **Database (NoSQL)**: MongoDB (Product catalog, unstructured data)
- **Caching**: Redis
- **Reverse Proxy**: Nginx
- **Containerization**: Docker & Docker Compose
- **Mapping**: MapStruct
- **Utils**: Lombok

## Quality Assurance
| Stack | Unit Testing | E2E Testing | Linting | Typical Tools |
| :--- | :--- | :--- | :--- | :--- |
| **Java / Spring Boot** | JUnit 5, Mockito | Playwright / RestAssured | Checkstyle, PMD | Maven, SonarLint |

## Folder Structure
```text
├── src/
│   ├── main/
│   │   ├── java/com/ecommerce/api/
│   │   │   ├── config/         # Security, App configurations
│   │   │   ├── controller/     # REST Endpoints
│   │   │   ├── dto/            # Data Transfer Objects
│   │   │   ├── exception/      # Global error handling
│   │   │   ├── mapper/         # MapStruct mappers
│   │   │   ├── model/          # JPA Entities and Mongo Documents
│   │   │   ├── repository/     # SQL and NoSQL Repositories
│   │   │   ├── service/        # Business Logic
│   │   │   └── EcommerceApplication.java
│   │   └── resources/
│   │       ├── application.yml
│   │       ├── application-dev.yml
│   │       └── db/migration/   # SQL Migrations
├── compose.yaml                # Infrastructure setup
├── Dockerfile                  # Application containerization
└── nginx.conf                  # Reverse proxy config
```

## Getting Started

### Prerequisites
- Docker & Docker Compose
- Java 21 (optional, for local development)
- Maven (optional, for local development)

### Running the Full Stack
1. Clone the repository.
2. Run the following command to start everything (PostgreSQL, MongoDB, Redis, Nginx, and the App):
   ```bash
   docker compose up --build -d
   ```
3. The API will be available through the Nginx reverse proxy at `http://localhost`.

### Local Development
1. Start the infrastructure (databases only):
   ```bash
   docker compose up db mongo redis -d
   ```
2. Run the application from your IDE or via Maven:
   ```bash
   ./mvnw spring-boot:run
   ```

## API Endpoints (Example)
- `POST /api/v1/users`: Create a new user.
- `GET /api/v1/users/{id}`: Get user by ID.
- `GET /api/v1/users`: List all users.

## API Documentation
The project uses **SpringDoc OpenAPI (Swagger)** for interactive API documentation. When the application is running, you can access the UI at:
- **Swagger UI**: `http://localhost/swagger-ui/index.html`
- **OpenAPI Spec**: `http://localhost/v3/api-docs`

## Quality Control & Testing
Maintain high code standards using the integrated testing and linting tools.

### Running Tests
Execute unit and integration tests using Maven:
```bash
./mvnw test
```

### Static Analysis (Linting)
Check for code style violations and potential bugs:
```bash
# Checkstyle (Google Style Guide)
./mvnw checkstyle:check

# PMD (Bug patterns)
./mvnw pmd:check
```

## Environment Configuration
The application is configured via environment variables in `compose.yaml`.

| Variable | Description | Default (Local) |
| :--- | :--- | :--- |
| `SPRING_PROFILES_ACTIVE` | Active Spring profile | `dev` |
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL | `jdbc:postgresql://db:5432/ecommerce` |
| `SPRING_DATA_MONGODB_URI` | MongoDB Connection URI | `mongodb://mongo:27017/ecommerce` |
| `SPRING_DATA_REDIS_HOST` | Redis Hostname | `redis` |

## Troubleshooting
### Access Denied (403 Forbidden)
If you encounter a `403 Forbidden` error when accessing the root or Swagger UI, ensure that `SecurityConfig.java` has the required paths in the `permitAll()` list. The current configuration allows:
- `/`
- `/api/v1/users/**`
- `/v3/api-docs/**`
- `/swagger-ui/**`
- `/swagger-ui.html`

### Database Connection Issues
Ensure the containers are fully started and healthy:
```bash
docker compose ps
```
If the app starts before the database is ready, it may fail. The `depends_on` with `service_healthy` condition in `compose.yaml` mitigates this.

## Database Design
The system utilizes a polyglot persistence strategy, combining PostgreSQL for transactional data and MongoDB for the product catalog.

```mermaid
erDiagram
    USER ||--o{ ORDER : places
    ORDER ||--|{ ORDER_ITEM : contains
    ORDER_ITEM }|--|| PRODUCT : references
    
    subgraph PostgreSQL
        USER
        ORDER
        ORDER_ITEM
    end
    
    subgraph MongoDB
        PRODUCT
    end
```
