# 6. Data / JPA Annotations

## Entity Mapping

```java
@Entity
@Table(name = "users", uniqueConstraints = @UniqueConstraint(columnNames = "email"))
public class User {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 100)
    private String name;

    @Column(unique = true)
    private String email;

    @Enumerated(EnumType.STRING)
    private Role role;

    @Temporal(TemporalType.TIMESTAMP)
    private Date createdAt;

    @Transient
    private String tempValue;

    @OneToMany(mappedBy = "user", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<Order> orders = new ArrayList<>();
}
```

| Annotation | Purpose |
|---|---|
| `@Entity` | Marks a JPA entity |
| `@Table` | Table name / constraints |
| `@Id` | Primary key |
| `@GeneratedValue` | Key generation (`IDENTITY`, `SEQUENCE`, `AUTO`, `UUID`) |
| `@Column` | Column mapping |
| `@Enumerated` | Enum storage (prefer `STRING`) |
| `@Transient` | Not persisted |
| `@Lob` | Large object |
| `@Embedded` / `@Embeddable` | Value object embedded in the entity |
| `@MappedSuperclass` | Shared fields for subclasses |
| `@Version` | Optimistic locking |
| `@CreatedDate`, `@LastModifiedDate` | Auditing (with `@EnableJpaAuditing`) |

## Relationships

| Annotation | Relationship |
|---|---|
| `@OneToOne` | 1 : 1 |
| `@OneToMany` | 1 : N |
| `@ManyToOne` | N : 1 |
| `@ManyToMany` | N : N (with `@JoinTable`) |
| `@JoinColumn` | Foreign key column |
| `@JoinTable` | Join table for many-to-many |

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id")
private User user;
```

> Prefer `FetchType.LAZY` and watch out for the N+1 problem; use `@EntityGraph` or `JOIN FETCH`.

## Repositories

```java
@Repository
public interface UserRepository extends JpaRepository<User, Long> {

    Optional<User> findByEmail(String email);

    @Query("SELECT u FROM User u WHERE u.name LIKE %:name%")
    List<User> search(@Param("name") String name);

    @Modifying
    @Transactional
    @Query("UPDATE User u SET u.name = :name WHERE u.id = :id")
    int rename(@Param("id") Long id, @Param("name") String name);
}
```

| Annotation | Purpose |
|---|---|
| `@Query` | Custom JPQL / native query |
| `@Param` | Named query parameter |
| `@Modifying` | Query modifies data |
| `@EntityGraph` | Control eager fetching |
| `@NoRepositoryBean` | Base repository interface |
| `@EnableJpaRepositories` | Enable / configure scanning |

## Transactions

```java
@Service
public class OrderService {

    @Transactional
    public void placeOrder(OrderDto dto) { ... }

    @Transactional(readOnly = true)
    public Order find(Long id) { ... }

    @Transactional(rollbackFor = Exception.class, propagation = Propagation.REQUIRES_NEW)
    public void audit() { ... }
}
```

Key attributes: `propagation`, `isolation`, `readOnly`, `timeout`, `rollbackFor`, `noRollbackFor`.

> `@Transactional` works through proxies, so self-invocation inside the same class bypasses it.
