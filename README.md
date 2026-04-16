# Ecommerce API - Spring Boot Scaffolding

This is a robust, production-ready scaffolding for a Java Spring Boot e-commerce application.

## 🛠 Tech Stack
- **Framework**: Spring Boot 3.3
- **Database (SQL)**: PostgreSQL (Primary persistence, Flyway migrations)
- **Database (NoSQL)**: MongoDB (Product catalog, unstructured data)
- **Caching**: Redis
- **Reverse Proxy**: Nginx
- **Containerization**: Docker & Docker Compose
- **Quality**: JUnit 5, Mockito, Checkstyle, PMD

## 🏗 Architecture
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

## 📂 Project Structure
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

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- Java 21 & Maven (optional)

### Running the Full Stack
1. Clone the repository.
2. Start the infrastructure and app:
   ```bash
   docker compose up --build -d
   ```
3. Access the API via Nginx at `http://localhost`.

## 📥 API Reference
The project uses **SpringDoc OpenAPI (Swagger)** for interactive documentation.
- **Swagger UI**: `http://localhost/swagger-ui/index.html`
- **OpenAPI Spec**: `http://localhost/v3/api-docs`

### Example Endpoints
- `POST /api/v1/users`: Create a new user.
- `GET /api/v1/users/{id}`: Get user by ID.
- `GET /api/v1/users`: List all users.

## 📊 Observability & Monitoring
Integrated with **Spring Boot Actuator** and **Micrometer** for health and performance tracking.
- **Health Check**: `http://localhost/actuator/health`
- **Metrics (Prometheus)**: `http://localhost/actuator/prometheus`
- **Info**: `http://localhost/actuator/info`

## 🧪 Testing
Maintain code quality with unit and integration tests.
```bash
# Run unit tests
./mvnw test

# Run checkstyle
./mvnw checkstyle:check

# Run PMD
./mvnw pmd:check
```

## ☁️ Supported Cloud Providers
This project is containerized and Kubernetes-ready, making it highly portable across modern cloud platforms:
- **AWS**: ECS (Fargate), EKS
- **Azure**: Azure Kubernetes Service (AKS), Container Apps
- **GCP**: Google Kubernetes Engine (GKE), Cloud Run
- **On-Premise**: Any Docker-compatible runtime

## 🔧 Troubleshooting
### Access Denied (403 Forbidden)
Ensure that `SecurityConfig.java` permits the required paths. Currently allowed:
- `/`, `/api/v1/users/**`, `/v3/api-docs/**`, `/swagger-ui/**`, `/actuator/**`.

### Database Connection Issues
If the app fails to connect to PostgreSQL or MongoDB, verify the container states:
```bash
docker compose ps
```
Ensure that environment variables in `compose.yaml` match the database credentials.
