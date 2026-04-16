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
- **Swagger UI**: `http://localhost:8080/swagger-ui.html`
- **OpenAPI Spec**: `http://localhost:8080/v3/api-docs`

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
