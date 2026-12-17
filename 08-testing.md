# 8. Testing Annotations

Dependency: `spring-boot-starter-test` (JUnit 5, Mockito, AssertJ, MockMvc).

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Loads the full application context |
| `@WebMvcTest` | Web layer slice (controllers only) |
| `@DataJpaTest` | JPA slice with in-memory DB |
| `@JsonTest` | JSON serialization slice |
| `@RestClientTest` | REST client slice |
| `@AutoConfigureMockMvc` | Provides `MockMvc` in full-context tests |
| `@MockBean` / `@MockitoBean` | Replaces a bean with a Mockito mock |
| `@SpyBean` / `@MockitoSpyBean` | Wraps a bean in a Mockito spy |
| `@TestConfiguration` | Extra test-only configuration |
| `@ActiveProfiles` | Activate profiles in tests |
| `@TestPropertySource` | Override properties |
| `@DirtiesContext` | Reset context after test |
| `@Sql` | Run SQL scripts before / after tests |
| `@Transactional` | Roll back DB changes after each test |
| `@DynamicPropertySource` | Dynamic properties (e.g. Testcontainers) |

> In Spring Boot 3.4+, `@MockBean` / `@SpyBean` are deprecated in favor of `@MockitoBean` / `@MockitoSpyBean`.

## Controller Slice Test

```java
@WebMvcTest(UserController.class)
class UserControllerTest {

    @Autowired MockMvc mockMvc;
    @MockBean UserService service;

    @Test
    void getUser() throws Exception {
        when(service.findById(1L)).thenReturn(new UserDto("Alice", "a@x.com"));

        mockMvc.perform(get("/api/users/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.name").value("Alice"));
    }
}
```

## Repository Slice Test

```java
@DataJpaTest
class UserRepositoryTest {

    @Autowired UserRepository repo;

    @Test
    void findByEmail() {
        repo.save(new User("Bob", "bob@x.com"));
        assertThat(repo.findByEmail("bob@x.com")).isPresent();
    }
}
```

## Full Integration Test

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@ActiveProfiles("test")
class ApiIntegrationTest {

    @Autowired TestRestTemplate rest;

    @Test
    void contextLoads() {
        ResponseEntity<String> res = rest.getForEntity("/actuator/health", String.class);
        assertThat(res.getStatusCode()).isEqualTo(HttpStatus.OK);
    }
}
```

## JUnit 5 Annotations (commonly used)

`@Test`, `@BeforeEach`, `@AfterEach`, `@BeforeAll`, `@AfterAll`, `@DisplayName`, `@Disabled`, `@ParameterizedTest`, `@ValueSource`, `@Nested`.
