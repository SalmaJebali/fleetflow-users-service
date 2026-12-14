# FleetFlow: Users Microservice

The **Users** service of **FleetFlow**, an integrated supply chain and fleet management platform built as a university team project at **ESPRIT**. I designed and developed this service. It manages user accounts and roles for the whole platform.

> Part of a larger microservices system (API Gateway, Eureka, Deliveries, Vehicles, Drivers, Notifications...). Team repository: https://github.com/D4C-Prof/FleetFlow
> Only my own service is published here.

## What it does

- **User management**: full CRUD with search by role, UUID identifiers
- **Roles**: six roles matching the actors of the platform
- **Validation and error handling**: request validation, unique email check, consistent JSON error responses through a global exception handler
- **Service discovery**: registers with Eureka; health and metrics through Spring Boot Actuator
- **Synchronous communication** (OpenFeign): refuses to deactivate or delete a driver who still has unfinished deliveries, by calling the Deliveries service
- **Asynchronous communication** (RabbitMQ): publishes a `user.created` event; the service stays healthy if the broker is down
- **API documentation** with Swagger / OpenAPI
- **Unit tests** for the service layer and the event publisher

## Tech stack

Java 21, Spring Boot, Spring Data JPA, PostgreSQL, Spring Cloud (Eureka, OpenFeign), RabbitMQ, Swagger/OpenAPI, JUnit, Maven, Git, GitHub.

## Run locally

Prerequisites: JDK 21, PostgreSQL (database `users_db`), optionally Eureka and RabbitMQ.

```bash
# Credentials are read from environment variables, never stored in the code
export DB_PASSWORD=your_password
# optional: DB_USERNAME (default: postgres), RABBITMQ_USERNAME, RABBITMQ_PASSWORD
mvn spring-boot:run
```

The service starts on port `8086` with context path `/api`.

## Project structure

```text
src/main/java/lockin/fleetflow/users/
├── controller/   REST endpoints
├── service/      business logic
├── repository/   Spring Data JPA
├── domain/       User entity and roles
├── dto/          request and response objects
├── client/       OpenFeign client (Deliveries)
├── messaging/    RabbitMQ publisher
└── exception/    custom exceptions and global handler
```

## Screenshots

Add images to `docs/screenshots/` (Swagger UI, Eureka dashboard, tests passing).
