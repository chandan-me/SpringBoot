# Testing — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Loads the full application context. |
| `@WebMvcTest` | Loads only the web layer. |
| `@DataJpaTest` | Loads only the JPA layer with an in-memory DB. |
| `@JsonTest` | Tests JSON serialization. |
| `@AutoConfigureMockMvc` | Adds MockMvc to a full-context test. |
| `@MockBean` | Replaces a bean with a Mockito mock. |
| `@SpyBean` | Wraps a real bean in a Mockito spy. |
| `@TestConfiguration` | Adds test-only beans. |
| `@ActiveProfiles` | Activates profiles for a test. |
| `@TestPropertySource` | Overrides properties in a test. |
| `@DirtiesContext` | Resets the cached context after a test. |
| `@Sql` | Runs SQL scripts before or after a test. |
| `@DynamicPropertySource` | Sets properties at runtime (e.g. Testcontainers). |
| `@Test (JUnit 5)` | Marks a test method. |

## `@SpringBootTest`

Loads the full application context.

```mermaid
flowchart LR
    n0["Test starts"]
    n1["Full context loaded"]
    n2["Beans autowired"]
    n3["Integration test runs"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpringBootTest
class AppTest { @Autowired UserService s; }
```

---

## `@WebMvcTest`

Loads only the web layer.

```mermaid
flowchart LR
    n0["Test starts"]
    n1["Controllers + MVC only"]
    n2["MockMvc ready"]
    n3["Services mocked"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@WebMvcTest(UserController.class)
class UserControllerTest { @Autowired MockMvc mvc; }
```

---

## `@DataJpaTest`

Loads only the JPA layer with an in-memory DB.

```mermaid
flowchart LR
    n0["Test starts"]
    n1["Entities + repos"]
    n2["H2 database"]
    n3["Rolled back after test"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@DataJpaTest
class RepoTest { @Autowired UserRepository repo; }
```

---

## `@JsonTest`

Tests JSON serialization.

```mermaid
flowchart LR
    n0["Object"]
    n1["ObjectMapper"]
    n2["JSON string"]
    n3["Assertions"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@JsonTest
class DtoJsonTest { @Autowired JacksonTester<UserDto> json; }
```

---

## `@AutoConfigureMockMvc`

Adds MockMvc to a full-context test.

```mermaid
flowchart LR
    n0["@SpringBootTest"]
    n1["+ @AutoConfigureMockMvc"]
    n2["MockMvc injected"]
    n3["HTTP-like calls"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpringBootTest
@AutoConfigureMockMvc
class ApiTest { @Autowired MockMvc mvc; }
```

---

## `@MockBean`

Replaces a bean with a Mockito mock.

```mermaid
flowchart LR
    n0["Context built"]
    n1["Real bean replaced"]
    n2["Mock configured"]
    n3["Test isolated"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@MockBean UserService service;
// when(service.find(1L)).thenReturn(user);
```

---

## `@SpyBean`

Wraps a real bean in a Mockito spy.

```mermaid
flowchart LR
    n0["Real bean"]
    n1["Wrapped in spy"]
    n2["Partial stubbing"]
    n3["Verify calls"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@SpyBean EmailService email;
// verify(email).send(any());
```

---

## `@TestConfiguration`

Adds test-only beans.

```mermaid
flowchart LR
    n0["Test"]
    n1["@TestConfiguration"]
    n2["Extra beans"]
    n3["Used only in tests"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@TestConfiguration
class TestCfg { @Bean Clock clock() { return fixedClock; } }
```

---

## `@ActiveProfiles`

Activates profiles for a test.

```mermaid
flowchart LR
    n0["Test class"]
    n1["@ActiveProfiles(test)"]
    n2["application-test.yml loaded"]
    n3["Test beans used"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ActiveProfiles("test")
@SpringBootTest class T {}
```

---

## `@TestPropertySource`

Overrides properties in a test.

```mermaid
flowchart LR
    n0["Test"]
    n1["Inline properties"]
    n2["Override config"]
    n3["Test runs"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@TestPropertySource(properties = "app.feature=true")
```

---

## `@DirtiesContext`

Resets the cached context after a test.

```mermaid
flowchart LR
    n0["Test modifies context"]
    n1["@DirtiesContext"]
    n2["Context closed"]
    n3["Next test rebuilds"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@DirtiesContext
@Test void changesState() {}
```

---

## `@Sql`

Runs SQL scripts before or after a test.

```mermaid
flowchart LR
    n0["Test begins"]
    n1["Run script"]
    n2["DB seeded"]
    n3["Test executes"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Sql("/seed-users.sql")
@Test void findsUsers() {}
```

---

## `@DynamicPropertySource`

Sets properties at runtime (e.g. Testcontainers).

```mermaid
flowchart LR
    n0["Container starts"]
    n1["Get dynamic URL"]
    n2["Register property"]
    n3["Context uses it"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@DynamicPropertySource
static void props(DynamicPropertyRegistry r) {
    r.add("spring.datasource.url", pg::getJdbcUrl);
}
```

---

## `@Test (JUnit 5)`

Marks a test method.

```mermaid
flowchart LR
    n0["Runner discovers"]
    n1["Method invoked"]
    n2["Assertions"]
    n3["Pass or fail"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Test
void sum() { assertEquals(4, 2 + 2); }
```

---
