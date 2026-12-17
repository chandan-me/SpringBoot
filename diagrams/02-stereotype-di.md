# Stereotype & Dependency Injection — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@Component` | Generic managed bean. |
| `@Service` | Business-logic layer bean. |
| `@Repository` | Persistence layer bean with exception translation. |
| `@Controller` | MVC controller that returns views. |
| `@RestController` | Controller whose return values are written as JSON. |
| `@Autowired` | Injects a dependency by type. |
| `@Qualifier` | Picks one bean by name when several share a type. |
| `@Primary` | Marks the default bean among several candidates. |
| `@Value` | Injects a property or SpEL value. |
| `@Lazy` | Delays bean creation until first use. |
| `@Scope` | Defines the bean lifecycle scope. |
| `@DependsOn` | Forces bean initialization order. |
| `@PostConstruct` | Runs after dependency injection. |
| `@PreDestroy` | Runs before the bean is destroyed. |

## `@Component`

Generic managed bean.

```mermaid
flowchart LR
    n0["Class annotated"]
    n1["Found by scan"]
    n2["Instance created"]
    n3["Registered as bean"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Component
public class EmailValidator {}
```

---

## `@Service`

Business-logic layer bean.

```mermaid
flowchart LR
    n0["Controller calls"]
    n1["Service logic"]
    n2["Calls repository"]
    n3["Returns result"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Service
public class UserService {
    private final UserRepository repo;
    public UserService(UserRepository repo) { this.repo = repo; }
}
```

---

## `@Repository`

Persistence layer bean with exception translation.

```mermaid
flowchart LR
    n0["Service calls"]
    n1["Repository query"]
    n2["DB exception"]
    n3["Translated to DataAccessException"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Repository
public class UserDao {}
```

---

## `@Controller`

MVC controller that returns views.

```mermaid
flowchart LR
    n0["HTTP request"]
    n1["@Controller method"]
    n2["Returns view name"]
    n3["Template rendered"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Controller
public class HomeController {
    @GetMapping("/") String home() { return "index"; }
}
```

---

## `@RestController`

Controller whose return values are written as JSON.

```mermaid
flowchart LR
    n0["HTTP request"]
    n1["Controller method"]
    n2["Return object"]
    n3["JSON response"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@RestController
public class PingController {
    @GetMapping("/ping") String ping() { return "pong"; }
}
```

---

## `@Autowired`

Injects a dependency by type.

```mermaid
flowchart LR
    n0["Spring creates bean"]
    n1["Finds matching type"]
    n2["Injects dependency"]
    n3["Bean ready"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Autowired
private UserService userService;
```

---

## `@Qualifier`

Picks one bean by name when several share a type.

```mermaid
flowchart LR
    n0["Two beans same type"]
    n1["@Qualifier name"]
    n2["Exact bean chosen"]
    n3["Injected"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Autowired
@Qualifier("smsSender")
private MessageSender sender;
```

---

## `@Primary`

Marks the default bean among several candidates.

```mermaid
flowchart LR
    n0["Multiple candidates"]
    n1["@Primary present"]
    n2["Primary chosen"]
    n3["Injected by default"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Bean @Primary
DataSource mainDs() { ... }
```

---

## `@Value`

Injects a property or SpEL value.

```mermaid
flowchart LR
    n0["application.yml"]
    n1["Resolve ${key}"]
    n2["Convert type"]
    n3["Field populated"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Value("${app.name:Demo}")
private String appName;
```

---

## `@Lazy`

Delays bean creation until first use.

```mermaid
flowchart LR
    n0["Startup"]
    n1["Bean skipped"]
    n2["First call"]
    n3["Bean created"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Component
@Lazy
class HeavyService {}
```

---

## `@Scope`

Defines the bean lifecycle scope.

```mermaid
flowchart LR
    n0["Request bean"]
    n1["Check scope"]
    n2["singleton: reuse / prototype: new"]
    n3["Return instance"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Component
@Scope("prototype")
class Cart {}
```

---

## `@DependsOn`

Forces bean initialization order.

```mermaid
flowchart LR
    n0["Bean A needs B first"]
    n1["@DependsOn(B)"]
    n2["B initialized"]
    n3["A initialized"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Bean
@DependsOn("cacheInit")
Service service() { ... }
```

---

## `@PostConstruct`

Runs after dependency injection.

```mermaid
flowchart LR
    n0["Constructor"]
    n1["Dependencies injected"]
    n2["@PostConstruct runs"]
    n3["Bean in service"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostConstruct
void init() { loadCache(); }
```

---

## `@PreDestroy`

Runs before the bean is destroyed.

```mermaid
flowchart LR
    n0["Shutdown signal"]
    n1["@PreDestroy runs"]
    n2["Resources released"]
    n3["Context closed"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PreDestroy
void cleanup() { pool.close(); }
```

---
