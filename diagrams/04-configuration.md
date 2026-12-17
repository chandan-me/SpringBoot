# Configuration & Properties — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@ConfigurationProperties` | Binds a group of properties to a typed object. |
| `@EnableConfigurationProperties` | Registers properties classes as beans. |
| `@ConfigurationPropertiesScan` | Scans for @ConfigurationProperties classes. |
| `@PropertySource` | Loads an extra .properties file. |
| `@RefreshScope` | Rebuilds a bean when configuration refreshes (Spring Cloud). |

## `@ConfigurationProperties`

Binds a group of properties to a typed object.

```mermaid
flowchart LR
    n0["application.yml"]
    n1["Prefix matched"]
    n2["Relaxed binding"]
    n3["Typed bean populated"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ConfigurationProperties(prefix = "app.mail")
record MailProps(String host, int port) {}
```

---

## `@EnableConfigurationProperties`

Registers properties classes as beans.

```mermaid
flowchart LR
    n0["Config class"]
    n1["@EnableConfigurationProperties"]
    n2["Properties bean created"]
    n3["Injectable"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@EnableConfigurationProperties(MailProps.class)
class MailConfig {}
```

---

## `@ConfigurationPropertiesScan`

Scans for @ConfigurationProperties classes.

```mermaid
flowchart LR
    n0["App starts"]
    n1["Scan packages"]
    n2["Properties classes found"]
    n3["Registered as beans"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class App {}
```

---

## `@PropertySource`

Loads an extra .properties file.

```mermaid
flowchart LR
    n0["Custom file"]
    n1["@PropertySource"]
    n2["Added to Environment"]
    n3["@Value can read it"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@PropertySource("classpath:custom.properties")
class Cfg {}
```

---

## `@RefreshScope`

Rebuilds a bean when configuration refreshes (Spring Cloud).

```mermaid
flowchart LR
    n0["Config changes"]
    n1["POST /actuator/refresh"]
    n2["Bean destroyed"]
    n3["Rebuilt with new values"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@RefreshScope
@RestController
class MsgController {
    @Value("${msg}") String msg;
}
```

---
