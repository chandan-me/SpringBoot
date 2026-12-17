# 9. Security, AOP, Scheduling & Misc

## Spring Security

| Annotation | Purpose |
|---|---|
| `@EnableWebSecurity` | Enables web security configuration |
| `@EnableMethodSecurity` | Enables method-level security |
| `@PreAuthorize` | Check before method runs (SpEL) |
| `@PostAuthorize` | Check after method runs |
| `@Secured` | Role-based check |
| `@RolesAllowed` | JSR-250 role check |
| `@AuthenticationPrincipal` | Inject the current user in a controller |

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    @Bean
    SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(a -> a
                .requestMatchers("/public/**").permitAll()
                .anyRequest().authenticated())
            .build();
    }
}

@PreAuthorize("hasRole('ADMIN') or #id == authentication.principal.id")
public UserDto get(Long id) { ... }
```

## Scheduling & Async

```java
@SpringBootApplication
@EnableScheduling
@EnableAsync
public class App {}

@Component
public class Jobs {
    @Scheduled(cron = "0 0 2 * * *")      // daily at 02:00
    void nightly() { }

    @Scheduled(fixedRate = 5000)           // every 5 s
    void poll() { }

    @Async
    public CompletableFuture<String> slowTask() { ... }
}
```

## Caching

```java
@EnableCaching

@Cacheable(value = "users", key = "#id")
public User find(Long id) { ... }

@CachePut(value = "users", key = "#user.id")
public User update(User user) { ... }

@CacheEvict(value = "users", allEntries = true)
public void clear() { }
```

## Aspect-Oriented Programming

```java
@Aspect
@Component
public class LoggingAspect {

    @Pointcut("execution(* com.example.service..*(..))")
    void serviceMethods() {}

    @Before("serviceMethods()")
    void before(JoinPoint jp) { ... }

    @Around("serviceMethods()")
    Object time(ProceedingJoinPoint pjp) throws Throwable {
        long t = System.nanoTime();
        try { return pjp.proceed(); }
        finally { System.out.println(pjp.getSignature() + " took " + (System.nanoTime() - t)); }
    }
}
```

Advice types: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around`.

## Events

```java
@EventListener
public void onUserCreated(UserCreatedEvent e) { ... }

@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void afterCommit(OrderPlacedEvent e) { ... }
```

## Retry & Resilience

- `@EnableRetry`, `@Retryable`, `@Recover` (Spring Retry)
- `@CircuitBreaker`, `@RateLimiter`, `@Retry` (Resilience4j)

## OpenAPI / Swagger (springdoc)

`@Operation`, `@ApiResponse`, `@Tag`, `@Schema`, `@Parameter`

## Lombok (commonly paired)

`@Data`, `@Getter`, `@Setter`, `@Builder`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@RequiredArgsConstructor`, `@Slf4j`

## Actuator

`@Endpoint`, `@ReadOperation`, `@WriteOperation` for custom actuator endpoints.
