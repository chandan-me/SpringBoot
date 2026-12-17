# 3. Stereotype & Dependency Injection Annotations

## Stereotype Annotations

| Annotation | Layer | Notes |
|---|---|---|
| `@Component` | Generic | Base stereotype for any managed bean |
| `@Service` | Business | Holds business logic |
| `@Repository` | Persistence | Adds exception translation to `DataAccessException` |
| `@Controller` | Web (MVC) | Returns views |
| `@RestController` | Web (REST) | `@Controller` + `@ResponseBody` |

```java
@Service
public class UserService {
    private final UserRepository repo;

    public UserService(UserRepository repo) { // constructor injection
        this.repo = repo;
    }
}
```

## Dependency Injection Annotations

### `@Autowired`
Injects a dependency by type. Works on constructors, setters, and fields.

> **Best practice:** prefer constructor injection. `@Autowired` is optional on a single constructor.

### `@Qualifier`
Disambiguates when multiple beans share a type.

```java
@Autowired
@Qualifier("smsSender")
private MessageSender sender;
```

### `@Primary`
Marks the preferred bean when several candidates exist.

### `@Resource` / `@Inject`
JSR-250 (`jakarta.annotation.Resource`, by name) and JSR-330 (`jakarta.inject.Inject`, by type) alternatives.

### `@Value`
Injects values from properties or SpEL.

```java
@Value("${app.name:DefaultApp}")
private String appName;
```

### `@Lazy`
Delays bean initialization until first use.

### `@Scope`
Defines bean scope: `singleton` (default), `prototype`, `request`, `session`, `application`.

```java
@Component
@Scope("prototype")
public class ShoppingCart { ... }
```

### `@DependsOn`
Forces initialization order.

### Lifecycle: `@PostConstruct` / `@PreDestroy`

```java
@PostConstruct
void init() { /* after injection */ }

@PreDestroy
void cleanup() { /* before shutdown */ }
```
