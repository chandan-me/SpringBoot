# Security, Scheduling, Caching, AOP & More — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@EnableWebSecurity` | Enables Spring Security web configuration. |
| `@EnableMethodSecurity` | Enables method-level security annotations. |
| `@PreAuthorize` | Checks access before a method runs. |
| `@PostAuthorize` | Checks access after a method returns. |
| `@Secured` | Role-based method security. |
| `@AuthenticationPrincipal` | Injects the current user. |
| `@EnableScheduling` | Turns on scheduled task support. |
| `@Scheduled` | Runs a method on a schedule. |
| `@EnableAsync` | Turns on asynchronous method execution. |
| `@Async` | Runs a method on a separate thread. |
| `@EnableCaching` | Turns on Spring's cache abstraction. |
| `@Cacheable` | Caches a method result. |
| `@CachePut` | Always runs and updates the cache. |
| `@CacheEvict` | Removes entries from the cache. |
| `@Aspect` | Declares an AOP aspect class. |
| `@Pointcut` | Defines a reusable join point expression. |
| `@Before` | Advice that runs before a method. |
| `@After` | Advice that runs after a method (always). |
| `@Around` | Advice wrapping the method call. |
| `@EventListener` | Listens to application events. |
| `@TransactionalEventListener` | Listens to events at a transaction phase. |
| `@Retryable` | Retries a failing method (Spring Retry). |
| `@CircuitBreaker` | Stops calls to a failing service (Resilience4j). |

## `@EnableWebSecurity`

Enables Spring Security web configuration.

```mermaid
flowchart LR
    n0["Request"]
    n1["Security filter chain"]
    n2["Authenticate + authorize"]
    n3["Controller or 401/403"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Configuration
@EnableWebSecurity
class SecurityConfig {}
```

---

## `@EnableMethodSecurity`

Enables method-level security annotations.

```mermaid
flowchart LR
    n0["Config"]
    n1["@EnableMethodSecurity"]
    n2["Proxy created"]
    n3["@PreAuthorize active"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EnableMethodSecurity
class MethodSec {}
```

---

## `@PreAuthorize`

Checks access before a method runs.

```mermaid
flowchart LR
    n0["Method call"]
    n1["Evaluate SpEL"]
    n2["Allowed: execute / Denied: 403"]
    n3["Result"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PreAuthorize("hasRole('ADMIN')")
void deleteUser(Long id) { ... }
```

---

## `@PostAuthorize`

Checks access after a method returns.

```mermaid
flowchart LR
    n0["Method runs"]
    n1["Result returned"]
    n2["Check expression"]
    n3["Return or deny"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostAuthorize("returnObject.owner == authentication.name")
Doc get(Long id) { ... }
```

---

## `@Secured`

Role-based method security.

```mermaid
flowchart LR
    n0["Method call"]
    n1["Role check"]
    n2["Has role: run"]
    n3["No role: AccessDenied"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Secured("ROLE_ADMIN")
void purge() { ... }
```

---

## `@AuthenticationPrincipal`

Injects the current user.

```mermaid
flowchart LR
    n0["Authenticated request"]
    n1["Principal in context"]
    n2["Injected"]
    n3["Method uses user"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping("/me")
String me(@AuthenticationPrincipal UserDetails u) { return u.getUsername(); }
```

---

## `@EnableScheduling`

Turns on scheduled task support.

```mermaid
flowchart LR
    n0["App starts"]
    n1["@EnableScheduling"]
    n2["Scheduler created"]
    n3["@Scheduled methods run"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpringBootApplication
@EnableScheduling
public class App {}
```

---

## `@Scheduled`

Runs a method on a schedule.

```mermaid
flowchart LR
    n0["Timer or cron"]
    n1["Trigger fires"]
    n2["Method runs"]
    n3["Wait for next trigger"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Scheduled(cron = "0 0 2 * * *")
void nightlyJob() { ... }
```

---

## `@EnableAsync`

Turns on asynchronous method execution.

```mermaid
flowchart LR
    n0["App starts"]
    n1["@EnableAsync"]
    n2["Executor created"]
    n3["@Async works"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EnableAsync
class AsyncConfig {}
```

---

## `@Async`

Runs a method on a separate thread.

```mermaid
flowchart LR
    n0["Caller invokes"]
    n1["Task submitted"]
    n2["Worker thread runs"]
    n3["Caller continues"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Async
public CompletableFuture<String> slow() { ... }
```

---

## `@EnableCaching`

Turns on Spring's cache abstraction.

```mermaid
flowchart LR
    n0["App starts"]
    n1["@EnableCaching"]
    n2["CacheManager"]
    n3["Cache annotations active"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EnableCaching
@Configuration class CacheConfig {}
```

---

## `@Cacheable`

Caches a method result.

```mermaid
flowchart LR
    n0["Call method"]
    n1["Cache hit?"]
    n2["Hit: return cached / Miss: run + store"]
    n3["Result"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Cacheable("users")
User find(Long id) { ... }
```

---

## `@CachePut`

Always runs and updates the cache.

```mermaid
flowchart LR
    n0["Method runs"]
    n1["Result produced"]
    n2["Cache updated"]
    n3["Result returned"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@CachePut(value = "users", key = "#u.id")
User save(User u) { ... }
```

---

## `@CacheEvict`

Removes entries from the cache.

```mermaid
flowchart LR
    n0["Method runs"]
    n1["Evict key(s)"]
    n2["Cache entry removed"]
    n3["Next call recomputes"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@CacheEvict(value = "users", key = "#id")
void delete(Long id) { ... }
```

---

## `@Aspect`

Declares an AOP aspect class.

```mermaid
flowchart LR
    n0["Aspect class"]
    n1["Pointcuts + advice"]
    n2["Weaved via proxy"]
    n3["Cross-cutting logic runs"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Aspect
@Component
class LoggingAspect {}
```

---

## `@Pointcut`

Defines a reusable join point expression.

```mermaid
flowchart LR
    n0["Expression"]
    n1["Matches methods"]
    n2["Named pointcut"]
    n3["Reused by advice"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Pointcut("execution(* com.example.service..*(..))")
void services() {}
```

---

## `@Before`

Advice that runs before a method.

```mermaid
flowchart LR
    n0["Target called"]
    n1["@Before advice"]
    n2["Target runs"]
    n3["Return"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Before("services()")
void log(JoinPoint jp) { ... }
```

---

## `@After`

Advice that runs after a method (always).

```mermaid
flowchart LR
    n0["Target runs"]
    n1["Finishes or throws"]
    n2["@After advice"]
    n3["Return"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@After("services()")
void done() { ... }
```

---

## `@Around`

Advice wrapping the method call.

```mermaid
flowchart LR
    n0["Call intercepted"]
    n1["Before logic"]
    n2["proceed()"]
    n3["After logic"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Around("services()")
Object time(ProceedingJoinPoint p) throws Throwable { return p.proceed(); }
```

---

## `@EventListener`

Listens to application events.

```mermaid
flowchart LR
    n0["publishEvent()"]
    n1["Context dispatches"]
    n2["@EventListener method"]
    n3["Handled"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EventListener
void on(UserCreatedEvent e) { ... }
```

---

## `@TransactionalEventListener`

Listens to events at a transaction phase.

```mermaid
flowchart LR
    n0["Transaction running"]
    n1["Event published"]
    n2["Commit happens"]
    n3["Listener fires"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
void after(OrderPlaced e) { ... }
```

---

## `@Retryable`

Retries a failing method (Spring Retry).

```mermaid
flowchart LR
    n0["Call method"]
    n1["Exception?"]
    n2["Retry up to N times"]
    n3["Success or @Recover"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Retryable(maxAttempts = 3)
String callApi() { ... }
```

---

## `@CircuitBreaker`

Stops calls to a failing service (Resilience4j).

```mermaid
flowchart LR
    n0["Call"]
    n1["Failures counted"]
    n2["Threshold: circuit OPEN"]
    n3["Fallback returned"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@CircuitBreaker(name = "pay", fallbackMethod = "fb")
String pay() { ... }
```

---
