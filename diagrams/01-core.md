# Core & Bootstrapping — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@SpringBootApplication` | Entry point; combines @Configuration, @EnableAutoConfiguration and @ComponentScan. |
| `@EnableAutoConfiguration` | Configures beans automatically from the classpath. |
| `@ComponentScan` | Tells Spring which packages to scan for components. |
| `@Configuration` | Marks a class that declares beans. |
| `@Bean` | Registers a method's return value as a bean. |
| `@Import` | Imports other configuration classes. |
| `@ConditionalOnProperty` | Creates a bean only if a property has a given value. |
| `@ConditionalOnClass` | Creates a bean only if a class is on the classpath. |
| `@ConditionalOnMissingBean` | Creates a default bean only if the user has not defined one. |
| `@Profile` | Activates a bean/config only for specific profiles. |

## `@SpringBootApplication`

Entry point; combines @Configuration, @EnableAutoConfiguration and @ComponentScan.

```mermaid
flowchart LR
    n0["main() runs"]
    n1["SpringApplication.run"]
    n2["Component scan + auto-config"]
    n3["ApplicationContext ready"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpringBootApplication
public class DemoApp {
    public static void main(String[] a) { SpringApplication.run(DemoApp.class, a); }
}
```

---

## `@EnableAutoConfiguration`

Configures beans automatically from the classpath.

```mermaid
flowchart LR
    n0["Scan classpath"]
    n1["Match conditions"]
    n2["Register default beans"]
    n3["App starts configured"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EnableAutoConfiguration(exclude = DataSourceAutoConfiguration.class)
public class App {}
```

---

## `@ComponentScan`

Tells Spring which packages to scan for components.

```mermaid
flowchart LR
    n0["Base package"]
    n1["Find @Component classes"]
    n2["Create beans"]
    n3["Add to context"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ComponentScan(basePackages = "com.example.service")
public class AppConfig {}
```

---

## `@Configuration`

Marks a class that declares beans.

```mermaid
flowchart LR
    n0["Config class"]
    n1["@Bean methods"]
    n2["Spring proxies class"]
    n3["Beans in context"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
public class AppConfig {
    @Bean RestTemplate rest() { return new RestTemplate(); }
}
```

---

## `@Bean`

Registers a method's return value as a bean.

```mermaid
flowchart LR
    n0["Method called once"]
    n1["Return object"]
    n2["Stored as bean"]
    n3["Injectable anywhere"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Bean
public ObjectMapper mapper() { return new ObjectMapper(); }
```

---

## `@Import`

Imports other configuration classes.

```mermaid
flowchart LR
    n0["Main config"]
    n1["@Import(OtherConfig)"]
    n2["Other beans loaded"]
    n3["Single context"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@Import(SecurityConfig.class)
public class AppConfig {}
```

---

## `@ConditionalOnProperty`

Creates a bean only if a property has a given value.

```mermaid
flowchart LR
    n0["Read property"]
    n1["Value matches?"]
    n2["Yes: create bean"]
    n3["No: skip"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Bean
@ConditionalOnProperty(name = "feature.x", havingValue = "true")
FeatureX featureX() { return new FeatureX(); }
```

---

## `@ConditionalOnClass`

Creates a bean only if a class is on the classpath.

```mermaid
flowchart LR
    n0["Check classpath"]
    n1["Class present?"]
    n2["Yes: configure"]
    n3["No: skip"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@ConditionalOnClass(DataSource.class)
class DbConfig {}
```

---

## `@ConditionalOnMissingBean`

Creates a default bean only if the user has not defined one.

```mermaid
flowchart LR
    n0["Look for bean"]
    n1["User bean exists?"]
    n2["No: use default"]
    n3["Yes: back off"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Bean
@ConditionalOnMissingBean
Clock clock() { return Clock.systemUTC(); }
```

---

## `@Profile`

Activates a bean/config only for specific profiles.

```mermaid
flowchart LR
    n0["spring.profiles.active=dev"]
    n1["Match @Profile(dev)?"]
    n2["Load dev beans"]
    n3["Skip others"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@Profile("dev")
class DevConfig {}
```

---
