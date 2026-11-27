# Microservice-Config

Externalized configuration for the [Spring Cloud Microservices](https://github.com/CH-Wassef/MicroServices) project, served by Spring Cloud Config Server.

| File | Service | Profile |
|---|---|---|
| `department-service-dev.yml` | Department service | dev |
| `department-service-prod.yml` | Department service | prod |
| `employee-service-dev.yml` | Employee service | dev |
| `employee-service-prod.yml` | Employee service | prod |

Each file defines the server port, PostgreSQL datasource, JPA settings, Eureka registration and Actuator endpoints for its environment. Services load them at startup with:

```yaml
spring:
  config:
    import: optional:configserver:http://localhost:8888
```

---

**Author:** Mohamed Wassef Chargui — [Portfolio](https://ch-wassef.github.io)
