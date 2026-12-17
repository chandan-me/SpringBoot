# 2. Core & Bootstrapping Annotations

## `@SpringBootApplication`
Entry-point annotation. Combines three annotations:

| Annotation | Purpose |
|---|---|
| `@SpringBootConfiguration` | Marks the class as a configuration class |
| `@EnableAutoConfiguration` | Turns on Spring Boot auto-configuration |
| `@ComponentScan` | Scans the current package and sub-packages for components |

```java
@SpringBootApplication
public class DemoApplication { ... }
```

## `@EnableAutoConfiguration`
Enables automatic bean configuration based on the classpath.

```java
@EnableAutoConfiguration(exclude = DataSourceAutoConfiguration.class)
```

## `@ComponentScan`
Specifies packages to scan.

```java
@ComponentScan(basePackages = {"com.example.core", "com.example.extra"})
```

## `@Configuration`
Declares a class that defines beans.

```java
@Configuration
public class AppConfig {
    @Bean
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
```

## `@Bean`
Marks a method whose return value is registered as a Spring bean.

## `@Import` / `@ImportResource`
Import other configuration classes or XML files.

## `@Conditional` Family
Register beans only when conditions are met.

| Annotation | Condition |
|---|---|
| `@ConditionalOnProperty` | A property has a given value |
| `@ConditionalOnClass` | A class is on the classpath |
| `@ConditionalOnMissingClass` | A class is absent |
| `@ConditionalOnBean` | A bean exists |
| `@ConditionalOnMissingBean` | A bean does not exist |
| `@ConditionalOnWebApplication` | The app is a web app |
| `@ConditionalOnExpression` | A SpEL expression is true |

```java
@Bean
@ConditionalOnProperty(name = "feature.cache.enabled", havingValue = "true")
public CacheManager cacheManager() { ... }
```

## `@Profile`
Activates beans for specific profiles.

```java
@Configuration
@Profile("dev")
public class DevConfig { ... }
```
Activate with `spring.profiles.active=dev`.
