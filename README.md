# Engineering Projects

A portfolio of hands-on projects exploring backend engineering, application security, distributed systems, resilience, data platforms, and software architecture.

The projects emphasize implementation, testing, operational behavior, and engineering tradeoffs rather than isolated code samples.

## Featured Projects

### 🔐 Account Service — JWT & OAuth2 Security

A Spring Boot Account Service exploring multiple authentication and authorization models, from locally issued JWTs through external identity-provider integration.

**Key engineering areas**
- Spring Security
- HMAC and RSA JWT validation
- OAuth2 Resource Server
- Keycloak integration
- Authorization Code + PKCE
- Scope- and role-based authorization
- Resource ownership enforcement
- Docker-based local identity environment
- Security-focused automated testing
- JaCoCo coverage
- AI-assisted implementation, testing, and independent review workflow

**Repository:** [account-service-jwt-security-demo](https://github.com/eajakap/account-service-jwt-security-demo)

---

### ⚡ Spring Boot Kafka Resilience Demo

An event-driven Spring Boot application combining Kafka messaging with failure-handling and service-resilience patterns.

**Key engineering areas**
- Apache Kafka producer and consumer
- Keyed event publishing and partitioning
- Idempotent producer configuration
- Concurrent consumers
- Consumer retries and dead-letter topics
- Resilience4j retry and circuit breaker patterns
- Bulkhead isolation
- External pricing-service integration
- Last-known-price fallback
- Embedded Kafka and Testcontainers testing
- Docker-based local environment

**Repository:** [spring-boot-kafka-resilience-demo](https://github.com/eajakap/spring-boot-kafka-resilience-demo)

---

### 🧭 Spring Boot CQRS Demo

A Spring Boot application demonstrating Command Query Responsibility Segregation by separating write and read paths and using different data-access approaches for each.

**Key engineering areas**
- CQRS architecture
- Separate command and query models
- Spring Data JPA command-side persistence
- `JdbcClient` query-side reads
- MySQL
- REST API validation
- Problem Details error handling
- Docker
- Kubernetes deployment
- H2-backed tests
- Testcontainers integration testing
- Architecture and operations documentation

**Repository:** [spring-boot-cqrs-demo](https://github.com/eajakap/spring-boot-cqrs-demo)

---

### 💳 Spring Boot Payment Tracker Demo

A layered Spring Boot payment-transfer application demonstrating REST APIs and relational persistence across lightweight local and containerized database environments.

**Key engineering areas**
- Spring Boot REST API
- Controller / service / repository layering
- Spring Data JPA
- H2 for local development
- PostgreSQL with Docker
- Database schema and seed-data initialization
- Centralized exception handling
- Maven
- Automated tests

**Repository:** [spring-boot-payment-tracker-demo](https://github.com/eajakap/spring-boot-cqrs-demo)

---

## Data Engineering & Analytics

### Supplier Analytics

A data warehouse and BI project focused on supplier performance, delivery, quality, spend, capacity, and supply-risk analytics.

Areas explored include dimensional modeling, data integration, executive dashboards, supplier scorecards, and analytical reporting.

**Repository:** Coming soon

---

## Engineering Themes

Across these projects I explore several recurring engineering concerns:

- **Backend architecture:** layered services, CQRS, REST APIs, persistence boundaries
- **Security:** JWT, OAuth2, Keycloak, authentication, authorization, resource ownership
- **Distributed systems:** Kafka, asynchronous processing, retries, dead-letter handling
- **Resilience:** circuit breakers, bulkheads, retry strategies, service fallbacks
- **Data:** relational modeling, data warehousing, BI, analytical reporting
- **Delivery:** Docker, Kubernetes, automated testing, documentation, and reproducible local environments

## About This Portfolio

Each application is maintained as an independent repository with its own source code, documentation, tests, and Git history.

The goal is to demonstrate not only how a technology works, but how design choices affect security, failure behavior, maintainability, testability, and operations.