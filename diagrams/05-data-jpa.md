# Data / JPA — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@Entity` | Maps a class to a database table. |
| `@Table` | Customizes table name and constraints. |
| `@Id` | Marks the primary key. |
| `@GeneratedValue` | Auto-generates primary key values. |
| `@Column` | Customizes column mapping. |
| `@Enumerated` | Stores an enum as ORDINAL or STRING. |
| `@Transient` | Excludes a field from persistence. |
| `@Lob` | Maps a large object (BLOB/CLOB). |
| `@Embedded / @Embeddable` | Embeds a value object inside an entity. |
| `@MappedSuperclass` | Shares fields among entities without its own table. |
| `@Version` | Enables optimistic locking. |
| `@CreatedDate / @LastModifiedDate` | Auditing timestamps (needs @EnableJpaAuditing). |
| `@OneToOne` | One-to-one relationship. |
| `@OneToMany` | One-to-many relationship. |
| `@ManyToOne` | Many-to-one relationship (owning side). |
| `@ManyToMany` | Many-to-many relationship. |
| `@JoinColumn` | Specifies the foreign-key column. |
| `@JoinTable` | Specifies the join table for many-to-many. |
| `@Query` | Defines a custom JPQL or native query. |
| `@Param` | Binds a method argument to a named query parameter. |
| `@Modifying` | Marks an update/delete query. |
| `@EntityGraph` | Controls which associations are fetched eagerly. |
| `@Transactional` | Wraps a method in a database transaction. |
| `@EnableJpaRepositories` | Enables Spring Data repository scanning. |

## `@Entity`

Maps a class to a database table.

```mermaid
flowchart LR
    n0["Java class"]
    n1["@Entity"]
    n2["Hibernate maps it"]
    n3["Table row = object"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Entity
public class User { @Id Long id; String name; }
```

---

## `@Table`

Customizes table name and constraints.

```mermaid
flowchart LR
    n0["Entity"]
    n1["@Table(name=users)"]
    n2["DDL / SQL uses name"]
    n3["Table users"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Entity
@Table(name = "users")
class User {}
```

---

## `@Id`

Marks the primary key.

```mermaid
flowchart LR
    n0["Field annotated"]
    n1["Primary key column"]
    n2["Unique row identity"]
    n3["findById works"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Id
private Long id;
```

---

## `@GeneratedValue`

Auto-generates primary key values.

```mermaid
flowchart LR
    n0["save(new entity)"]
    n1["Strategy IDENTITY"]
    n2["DB generates id"]
    n3["Entity has id"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Id
@GeneratedValue(strategy = GenerationType.IDENTITY)
private Long id;
```

---

## `@Column`

Customizes column mapping.

```mermaid
flowchart LR
    n0["Field"]
    n1["@Column options"]
    n2["Column created"]
    n3["Constraints applied"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Column(nullable = false, length = 100)
private String name;
```

---

## `@Enumerated`

Stores an enum as ORDINAL or STRING.

```mermaid
flowchart LR
    n0["Enum field"]
    n1["EnumType.STRING"]
    n2["Name stored"]
    n3["Readable column"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Enumerated(EnumType.STRING)
private Role role;
```

---

## `@Transient`

Excludes a field from persistence.

```mermaid
flowchart LR
    n0["Entity saved"]
    n1["Field with @Transient"]
    n2["Ignored by JPA"]
    n3["Not in table"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Transient
private String tempToken;
```

---

## `@Lob`

Maps a large object (BLOB/CLOB).

```mermaid
flowchart LR
    n0["Large field"]
    n1["@Lob"]
    n2["Stored as BLOB/CLOB"]
    n3["Loaded on demand"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Lob
private byte[] photo;
```

---

## `@Embedded / @Embeddable`

Embeds a value object inside an entity.

```mermaid
flowchart LR
    n0["Address class @Embeddable"]
    n1["Entity @Embedded"]
    n2["Columns flattened"]
    n3["Single table"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Embeddable class Address { String city; }
@Entity class User { @Embedded Address address; }
```

---

## `@MappedSuperclass`

Shares fields among entities without its own table.

```mermaid
flowchart LR
    n0["BaseEntity"]
    n1["@MappedSuperclass"]
    n2["Subclasses inherit fields"]
    n3["Each has own table"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@MappedSuperclass
abstract class BaseEntity { @Id Long id; }
```

---

## `@Version`

Enables optimistic locking.

```mermaid
flowchart LR
    n0["Two users read v1"]
    n1["First updates v2"]
    n2["Second update fails"]
    n3["OptimisticLockException"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Version
private Long version;
```

---

## `@CreatedDate / @LastModifiedDate`

Auditing timestamps (needs @EnableJpaAuditing).

```mermaid
flowchart LR
    n0["Entity saved"]
    n1["Auditing listener"]
    n2["Timestamps set"]
    n3["Stored in row"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EntityListeners(AuditingEntityListener.class)
@Entity class Post {
    @CreatedDate Instant createdAt;
}
```

---

## `@OneToOne`

One-to-one relationship.

```mermaid
flowchart LR
    n0["User"]
    n1["1 : 1"]
    n2["Profile"]
    n3["Shared or FK key"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@OneToOne
@JoinColumn(name = "profile_id")
private Profile profile;
```

---

## `@OneToMany`

One-to-many relationship.

```mermaid
flowchart LR
    n0["User"]
    n1["1 : N"]
    n2["Orders list"]
    n3["mappedBy on child"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@OneToMany(mappedBy = "user", cascade = CascadeType.ALL)
private List<Order> orders;
```

---

## `@ManyToOne`

Many-to-one relationship (owning side).

```mermaid
flowchart LR
    n0["Order"]
    n1["N : 1"]
    n2["User"]
    n3["FK user_id in orders"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "user_id")
private User user;
```

---

## `@ManyToMany`

Many-to-many relationship.

```mermaid
flowchart LR
    n0["Student"]
    n1["N : N"]
    n2["Course"]
    n3["Join table"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ManyToMany
@JoinTable(name = "enrollment")
private Set<Course> courses;
```

---

## `@JoinColumn`

Specifies the foreign-key column.

```mermaid
flowchart LR
    n0["Relationship field"]
    n1["@JoinColumn name"]
    n2["FK column created"]
    n3["References parent PK"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@JoinColumn(name = "dept_id")
private Department dept;
```

---

## `@JoinTable`

Specifies the join table for many-to-many.

```mermaid
flowchart LR
    n0["Two entities"]
    n1["@JoinTable"]
    n2["Join table with 2 FKs"]
    n3["Rows link entities"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@JoinTable(name = "user_role",
  joinColumns = @JoinColumn(name = "user_id"),
  inverseJoinColumns = @JoinColumn(name = "role_id"))
Set<Role> roles;
```

---

## `@Query`

Defines a custom JPQL or native query.

```mermaid
flowchart LR
    n0["Repository method"]
    n1["JPQL string"]
    n2["Executed by JPA"]
    n3["Results mapped"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Query("SELECT u FROM User u WHERE u.email = :email")
Optional<User> byEmail(@Param("email") String email);
```

---

## `@Param`

Binds a method argument to a named query parameter.

```mermaid
flowchart LR
    n0["Method arg"]
    n1["@Param(email)"]
    n2["Replaces :email"]
    n3["Query runs"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
List<User> find(@Param("name") String name);
```

---

## `@Modifying`

Marks an update/delete query.

```mermaid
flowchart LR
    n0["@Query UPDATE"]
    n1["@Modifying"]
    n2["Executes DML"]
    n3["Returns rows affected"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Modifying
@Transactional
@Query("UPDATE User u SET u.active=false WHERE u.id=:id")
int deactivate(@Param("id") Long id);
```

---

## `@EntityGraph`

Controls which associations are fetched eagerly.

```mermaid
flowchart LR
    n0["Repository method"]
    n1["@EntityGraph(orders)"]
    n2["Single JOIN FETCH"]
    n3["No N+1"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EntityGraph(attributePaths = "orders")
List<User> findAll();
```

---

## `@Transactional`

Wraps a method in a database transaction.

```mermaid
flowchart LR
    n0["Method called"]
    n1["Transaction begins"]
    n2["Success: commit / Exception: rollback"]
    n3["Done"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Transactional
public void transfer(Long a, Long b, BigDecimal amt) { ... }
```

---

## `@EnableJpaRepositories`

Enables Spring Data repository scanning.

```mermaid
flowchart LR
    n0["Config"]
    n1["@EnableJpaRepositories"]
    n2["Interfaces found"]
    n3["Proxy repos created"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@EnableJpaRepositories(basePackages = "com.example.repo")
class JpaConfig {}
```

---
