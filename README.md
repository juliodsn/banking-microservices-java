# 🏦 Banking Microservices — Java

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

A Java 17 / Spring Boot learning project demonstrating customer-management microservices, REST communication, validation and a simple credit-score rule.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[API consumer] --> B[Request service]
    B -->|OpenFeign| C[Customer CRUD service]
    C --> D[(Relational database)]
```

## 📂 Modules

- `api-crud/` — controllers, DTOs, JPA entities, repositories, service layer, exception handling and integration tests.
- `requisicao/` — request-facing controllers, Feign proxy, score utility, DTOs and integration tests.

Both modules have Maven wrappers. Dependencies include Spring Web, Spring Data JPA, validation, OpenAPI tooling, and H2/MySQL drivers.

## 🔌 API overview

- Customer CRUD on the request-facing service under `/api/v1/conta/clientes`.
- Customer CRUD on the persistence service under `/api/v1/clientes`.
- A credit-score endpoint on the request-facing service.

Refer to the controller classes and OpenAPI configuration for the precise request/response contracts.

## 🚀 Local development

Install Java 17. Review the datasource and service configuration in each module's `src/main/resources/application.properties` before starting.

From each module directory, use the Maven wrapper:

```bash
./mvnw spring-boot:run
./mvnw test
```

On Windows use `mvnw.cmd`. Start the persistence service before the request-facing service. A fresh-environment run has not yet been validated.

## 🛣️ Roadmap

- [ ] Externalize configuration and review dependency compatibility.
- [ ] Standardize API contracts and integration-test fixtures.
- [ ] Add containerized local infrastructure and CI.
- [ ] Explore database change events for downstream financial analytics.

Educational project; the score rule is not a production credit-risk model.
