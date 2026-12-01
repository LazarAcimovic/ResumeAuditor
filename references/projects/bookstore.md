# Book Store Microservices — Project Reference

**Type:** Distributed microservices system (Java/Spring Boot, Master's degree project)

## Technology Stack

| Layer | Technology |
|---|---|
| **Backend** | Java 17+, Spring Boot 3.x, Maven |
| **Microservices** | Spring Cloud (Netflix Eureka, Spring Cloud Gateway, Config Server, OpenFeign) |
| **Database** | PostgreSQL — Database-per-Service pattern (4 separate DBs) |
| **Messaging** | RabbitMQ (async event-driven communication) |
| **Containerization** | Docker, Docker Compose |
| **CI/CD** | GitHub Actions |
| **Testing** | JUnit 5, Mockito, @SpringBootTest, MockMvc |
| **Email** | JavaMailSender + MailDev (SMTP simulation) |

## Services

- **Naming Server** — Netflix Eureka for service discovery
- **Config Server** — centralized configuration
- **API Gateway** — single entry point, routing + security headers
- **User Service** — auth/authorization, role management (ADMIN / USER)
- **Book Service** — catalog, ISBN tracking, triggers inventory init on book creation
- **Inventory Service** — stock tracking, updated by Order Service
- **Order Service** — creates orders, validates via Feign, publishes RabbitMQ event
- **Notification Service** — consumes RabbitMQ event, sends email via MailDev
- **Shared Libraries** — `Util` (exceptions) and `ServiceLibrary` (DTOs, Feign Proxies)

## Implicit Skills & Concepts Demonstrated

- **Spring Cloud Netflix Eureka** — service registration and discovery
- **Spring Cloud Gateway** — API gateway pattern, routing rules
- **Spring Cloud Config Server** — centralized config for all environments
- **OpenFeign** — declarative synchronous inter-service HTTP calls
- **RabbitMQ** — async messaging, exchange + queue + routing key setup, `OrderEvent` DTO published after order creation
- **Event-driven architecture** — order placed → RabbitMQ event → Notification Service → email (fully decoupled)
- **Database-per-Service pattern** — `user_db`, `book_db`, `inventory_db`, `order_db` — loose coupling, independent deployability
- **Docker & Docker Compose** — multi-container orchestration, health checks, `depends_on` with `condition: service_healthy`
- **Docker Hub** — publishing images (`mvn clean package` → `docker build` → `docker push`)
- **GitHub Actions CI/CD pipeline** — Phase 1 (build + test, all branches), Phase 2 (dockerize + push to Docker Hub, main only)
- **Branch strategy** — `develop` (build only) vs `main` (build + publish images)
- **JUnit 5 + Mockito** — unit tests for service layer, mocking repositories
- **@SpringBootTest + MockMvc** — integration tests for REST controllers
- **Role-based authorization** — ADMIN vs USER permissions enforced in service logic
- **JavaMailSender** — programmatic email sending
- **Maven shared libraries** — `mvn clean install` to local cache before dependent services build
- **DRY with shared DTOs and Feign proxies** — ServiceLibrary shared across services
- **HTTP status codes** — proper use across REST endpoints (validated in integration tests)
- **Swagger / OpenAPI** — API documentation at `/swagger-ui.html`

## Architecture Notes

- Synchronous communication: Order Service → User/Book/Inventory via OpenFeign
- Asynchronous communication: Order Service → RabbitMQ → Notification Service
- Docker Compose startup order: PostgreSQL + RabbitMQ + MailDev → Eureka → Config Server → business services (parallel) → API Gateway
- Health checks required because `depends_on` alone only waits for container start, not application readiness
- GitHub Actions secrets: `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`
