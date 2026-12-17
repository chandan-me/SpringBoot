# Validation — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@Valid` | Triggers Bean Validation (cascades to nested objects). |
| `@Validated` | Spring validation; supports groups and method validation. |
| `@NotNull` | Value must not be null. |
| `@NotEmpty` | Not null and not empty. |
| `@NotBlank` | Has at least one non-whitespace character. |
| `@Size` | Length or size within bounds. |
| `@Min / @Max` | Numeric bounds. |
| `@Positive` | Number must be greater than 0. |
| `@Email` | Valid email format. |
| `@Pattern` | Must match a regex. |
| `@Past / @Future` | Date must be in the past or future. |
| `@AssertTrue` | Boolean must be true. |
| `@Constraint (custom)` | Creates your own validation annotation. |

## `@Valid`

Triggers Bean Validation (cascades to nested objects).

```mermaid
flowchart LR
    n0["Request body"]
    n1["@Valid"]
    n2["Constraints checked"]
    n3["400 if invalid"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping
void add(@Valid @RequestBody UserDto dto) { ... }
```

---

## `@Validated`

Spring validation; supports groups and method validation.

```mermaid
flowchart LR
    n0["Class @Validated"]
    n1["Method called"]
    n2["Params validated"]
    n3["ConstraintViolationException"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Validated
@RestController
class Api {
    @GetMapping String g(@RequestParam @Min(1) int n) { ... }
}
```

---

## `@NotNull`

Value must not be null.

```mermaid
flowchart LR
    n0["Field value"]
    n1["null?"]
    n2["Yes: violation"]
    n3["No: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@NotNull private String name;
```

---

## `@NotEmpty`

Not null and not empty.

```mermaid
flowchart LR
    n0["String or list"]
    n1["Empty?"]
    n2["Yes: violation"]
    n3["No: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@NotEmpty private List<String> tags;
```

---

## `@NotBlank`

Has at least one non-whitespace character.

```mermaid
flowchart LR
    n0["Text"]
    n1["Blank or spaces?"]
    n2["Yes: violation"]
    n3["No: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@NotBlank(message = "Name required")
private String name;
```

---

## `@Size`

Length or size within bounds.

```mermaid
flowchart LR
    n0["Value length"]
    n1["Within min..max?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Size(min = 2, max = 50) private String name;
```

---

## `@Min / @Max`

Numeric bounds.

```mermaid
flowchart LR
    n0["Number"]
    n1["Within bounds?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Min(18) @Max(120) private int age;
```

---

## `@Positive`

Number must be greater than 0.

```mermaid
flowchart LR
    n0["Number"]
    n1["> 0?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Positive private BigDecimal price;
```

---

## `@Email`

Valid email format.

```mermaid
flowchart LR
    n0["String"]
    n1["Matches email pattern?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Email private String email;
```

---

## `@Pattern`

Must match a regex.

```mermaid
flowchart LR
    n0["String"]
    n1["Regex match?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Pattern(regexp = "^\\d{10}$")
private String phone;
```

---

## `@Past / @Future`

Date must be in the past or future.

```mermaid
flowchart LR
    n0["Date value"]
    n1["Compare with now"]
    n2["Out of range: violation"]
    n3["In range: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Past private LocalDate birthDate;
```

---

## `@AssertTrue`

Boolean must be true.

```mermaid
flowchart LR
    n0["Boolean"]
    n1["true?"]
    n2["No: violation"]
    n3["Yes: pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@AssertTrue private boolean acceptedTerms;
```

---

## `@Constraint (custom)`

Creates your own validation annotation.

```mermaid
flowchart LR
    n0["Custom annotation"]
    n1["Validator class"]
    n2["isValid()"]
    n3["Violation or pass"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@Constraint(validatedBy = StrongPwdValidator.class)
@interface StrongPassword { String message() default "Weak"; ... }
```

---
