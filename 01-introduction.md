# 1. Introduction to Spring Boot

Spring Boot is an opinionated framework on top of the Spring Framework that lets you create stand-alone, production-grade applications with minimal configuration.

## Key Features

| Feature | Description |
|---|---|
| Auto-configuration | Configures beans automatically based on the classpath and properties |
| Starters | Curated dependency bundles (e.g. `spring-boot-starter-web`) |
| Embedded servers | Tomcat / Jetty / Undertow bundled in the jar |
| Actuator | Health checks, metrics, and monitoring endpoints |
| Externalized config | `application.properties` / `application.yml`, env vars, profiles |

## Minimal Application

```java
@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

## Typical Project Layout

```
src/main/java/com/example/demo
├── DemoApplication.java
├── controller/
├── service/
├── repository/
├── model/ (entity, dto)
└── config/
src/main/resources
├── application.yml
└── static/ , templates/
```

## Common Starters

- `spring-boot-starter-web` – REST / MVC
- `spring-boot-starter-data-jpa` – JPA + Hibernate
- `spring-boot-starter-security` – Spring Security
- `spring-boot-starter-validation` – Bean Validation
- `spring-boot-starter-test` – JUnit, Mockito, AssertJ
- `spring-boot-starter-actuator` – Production monitoring
