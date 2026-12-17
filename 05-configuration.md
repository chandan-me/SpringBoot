# 5. Configuration & Properties Annotations

## `@Value`
Simple single-value injection.

```java
@Value("${server.port}")
private int port;
```

## `@ConfigurationProperties`
Type-safe binding of grouped properties.

`application.yml`
```yaml
app:
  mail:
    host: smtp.example.com
    port: 587
    enabled: true
```

```java
@ConfigurationProperties(prefix = "app.mail")
public record MailProperties(String host, int port, boolean enabled) {}
```

Enable it with either:
```java
@EnableConfigurationProperties(MailProperties.class)
// or
@ConfigurationPropertiesScan
```

## `@PropertySource`
Loads an additional `.properties` file.

```java
@Configuration
@PropertySource("classpath:custom.properties")
public class CustomConfig {}
```

## `@Profile` + Profile-specific files
`application-dev.yml`, `application-prod.yml`, activated via `spring.profiles.active`.

## `@RefreshScope` (Spring Cloud)
Rebuilds a bean when configuration refreshes.

## `@Validated` on properties
```java
@ConfigurationProperties(prefix = "app")
@Validated
public class AppProps {
    @NotBlank private String name;
    // getters/setters
}
```

## Comparison

| | `@Value` | `@ConfigurationProperties` |
|---|---|---|
| Best for | One-off values | Grouped, structured config |
| Type-safe | Partial | Yes |
| Relaxed binding | No | Yes |
| Validation | No | Yes (`@Validated`) |
| SpEL | Yes | No |
