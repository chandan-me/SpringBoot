# 10. Cheat Sheet

| Category | Annotations |
|---|---|
| **Bootstrap** | `@SpringBootApplication`, `@EnableAutoConfiguration`, `@ComponentScan`, `@SpringBootConfiguration` |
| **Config** | `@Configuration`, `@Bean`, `@Import`, `@Profile`, `@Conditional*`, `@PropertySource` |
| **Properties** | `@Value`, `@ConfigurationProperties`, `@EnableConfigurationProperties`, `@ConfigurationPropertiesScan` |
| **Stereotypes** | `@Component`, `@Service`, `@Repository`, `@Controller`, `@RestController` |
| **DI** | `@Autowired`, `@Qualifier`, `@Primary`, `@Lazy`, `@Scope`, `@DependsOn`, `@Resource`, `@Inject` |
| **Lifecycle** | `@PostConstruct`, `@PreDestroy` |
| **Web mapping** | `@RequestMapping`, `@GetMapping`, `@PostMapping`, `@PutMapping`, `@PatchMapping`, `@DeleteMapping` |
| **Web params** | `@PathVariable`, `@RequestParam`, `@RequestBody`, `@RequestHeader`, `@CookieValue`, `@ModelAttribute` |
| **Web response** | `@ResponseBody`, `@ResponseStatus`, `@CrossOrigin` |
| **Errors** | `@ControllerAdvice`, `@RestControllerAdvice`, `@ExceptionHandler` |
| **JPA** | `@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, `@Enumerated`, `@Transient`, `@Embedded`, `@Version` |
| **Relations** | `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`, `@JoinColumn`, `@JoinTable` |
| **Data** | `@Query`, `@Param`, `@Modifying`, `@EntityGraph`, `@Transactional`, `@EnableJpaRepositories` |
| **Validation** | `@Valid`, `@Validated`, `@NotNull`, `@NotBlank`, `@Size`, `@Min`, `@Max`, `@Email`, `@Pattern` |
| **Security** | `@EnableWebSecurity`, `@EnableMethodSecurity`, `@PreAuthorize`, `@Secured` |
| **Scheduling** | `@EnableScheduling`, `@Scheduled`, `@EnableAsync`, `@Async` |
| **Caching** | `@EnableCaching`, `@Cacheable`, `@CachePut`, `@CacheEvict` |
| **AOP** | `@Aspect`, `@Pointcut`, `@Before`, `@After`, `@Around` |
| **Testing** | `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, `@MockBean`, `@AutoConfigureMockMvc`, `@ActiveProfiles` |

## Quick Tips

1. Prefer **constructor injection** over field injection.
2. Keep `@SpringBootApplication` in the **root package** so component scanning finds everything.
3. Use **DTOs** instead of exposing entities in APIs.
4. Use `@ConfigurationProperties` for grouped configuration.
5. Put `@Transactional` on the **service layer**, not controllers.
6. Use **slice tests** (`@WebMvcTest`, `@DataJpaTest`) to keep tests fast.
7. Centralize error handling with `@RestControllerAdvice`.
