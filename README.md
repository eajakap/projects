# Technical Projects

A portfolio of hands-on projects demonstrating backend engineering,
application security, distributed systems, data engineering, and analytics.

## Backend Engineering & Security

### Account Service - JWT Security Demo

Spring Boot REST API demonstrating authentication and authorization patterns.

Highlights:

- Spring Security
- JWT authentication
- HMAC-signed JWTs
- RSA-signed JWTs
- OAuth2 Resource Server
- Keycloak
- Authorization Code + PKCE
- scopes and roles
- resource ownership authorization
- Docker
- automated security testing
- JaCoCo coverage
- AI-assisted engineering workflow

Repository:
https://github.com/eajakap/account-service-jwt-security-demo

---

### Payment Tracker Demo

### Spring Boot Payment Tracker Demo

Spring Boot REST application demonstrating a layered payment-transfer service with relational persistence and multiple local database configurations.

**Highlights**
- Java 17 and Spring Boot
- REST API
- Controller, service, repository, and entity layers
- Spring Data JPA
- H2 database for local development
- PostgreSQL with Docker
- Schema and seed-data initialization
- Centralized exception handling
- Maven
- Automated tests

**Repository:** https://github.com/eajakap/spring-boot-payment-tracker-demo
## Distributed Systems

### Spring Boot CQRS Demo

Spring Boot application demonstrating Command Query Responsibility Segregation (CQRS) by separating write and read paths.

**Highlights**
- Java 17 and Spring Boot 3
- Separate command and query packages, models, handlers, and controllers
- Spring Data JPA for command-side persistence
- `JdbcClient` for query-side reads
- MySQL
- REST API validation and problem-detail error handling
- Docker support
- Kubernetes deployment configuration
- Unit and integration testing
- Architecture and operational documentation

**Repository:** https://github.com/eajakap/spring-boot-cqrs-demo
---

### Kafka Demo

### Spring Boot Kafka Resilience Demo

Event-driven Spring Boot application demonstrating Apache Kafka messaging and application resilience patterns.

**Highlights**
- Java 17 and Spring Boot
- Kafka producer and consumer
- Keyed messages and partitioned order processing
- Idempotent producer configuration
- Concurrent Kafka consumers
- Consumer retry and dead-letter topic handling
- Resilience4j retry and circuit breaker patterns
- External pricing-service integration
- Bulkhead isolation
- Last-known-price cache fallback
- Docker
- Embedded Kafka and Testcontainers integration testing
- Failure-path and resilience testing

**Repository:** https://github.com/eajakap/spring-boot-kafka-resilience-demo
## Data Engineering & Analytics

### Supplier Analytics

Data warehouse and BI solution focused on supplier performance,
delivery, quality, spend, capacity, and supply risk analytics.

Repository:
https://github.com/eajakap/supplier-analytics

## About

These projects are designed as hands-on implementations of architecture,
engineering, security, distributed-system, and data-platform concepts.
Each application is maintained in its own repository with independent
documentation, tests, and Git history.
