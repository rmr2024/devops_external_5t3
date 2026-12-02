# Registration Service

A Spring Boot REST service for managing registrations, built for a DevOps laboratory assessment. It exposes endpoints to create and list registrations and serves as the application for build, test and deployment exercises.

## Features

- REST API to add a registration and list all registrations.
- In-memory storage through a service layer.
- Maven wrapper included, so no local Maven installation is required.
- Spring Boot context test.

## Technology

- Java 17
- Spring Boot (Spring Web MVC)
- Maven

## Prerequisites

- JDK 17 or later

## Getting started

```bash
git clone https://github.com/rmr2024/devops_external_5t3.git
cd devops_external_5t3/demo
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run
```

The service runs at `http://localhost:8081`.

## API reference

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | List all registrations |
| `POST` | `/` | Add a registration |

Example:

```bash
curl -X POST http://localhost:8081/ \
  -H "Content-Type: application/json" \
  -d '{"id": 1, "name": "Asha", "phone": "9876543210"}'

curl http://localhost:8081/
```

## Testing

```bash
cd demo
./mvnw test
```

## Project structure

```
demo/
  pom.xml
  src/main/java/com/example/demo/
    DemoApplication.java           Application entry point
    Registration.java              Registration model
    RegistrationController.java    REST endpoints
    RegistrationService.java       In-memory storage
  src/main/resources/application.properties
  src/test/java/com/example/demo/DemoApplicationTests.java
```
