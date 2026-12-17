# 7. Validation Annotations

Requires `spring-boot-starter-validation` (Jakarta Bean Validation).

```java
public class UserDto {

    @NotBlank(message = "Name is required")
    @Size(min = 2, max = 50)
    private String name;

    @Email
    @NotNull
    private String email;

    @Min(18) @Max(120)
    private int age;

    @Pattern(regexp = "^\\d{10}$", message = "Phone must be 10 digits")
    private String phone;

    @Past
    private LocalDate birthDate;
}
```

## Common Constraints

| Annotation | Applies to | Rule |
|---|---|---|
| `@NotNull` | Any | Not null |
| `@NotEmpty` | String, Collection | Not null and not empty |
| `@NotBlank` | String | Not null and has non-whitespace |
| `@Size` | String, Collection | Length / size bounds |
| `@Min`, `@Max` | Numbers | Value bounds |
| `@Positive`, `@PositiveOrZero` | Numbers | Sign constraints |
| `@Negative`, `@NegativeOrZero` | Numbers | Sign constraints |
| `@DecimalMin`, `@DecimalMax` | Numbers | Decimal bounds |
| `@Digits` | Numbers | Integer / fraction digits |
| `@Email` | String | Email format |
| `@Pattern` | String | Regex |
| `@Past`, `@PastOrPresent` | Dates | Date in the past |
| `@Future`, `@FutureOrPresent` | Dates | Date in the future |
| `@AssertTrue`, `@AssertFalse` | Boolean | Must be true / false |

## Triggering Validation

```java
@PostMapping
public UserDto create(@Valid @RequestBody UserDto dto) { ... }
```

- `@Valid` – standard Jakarta validation (cascades into nested objects)
- `@Validated` – Spring variant; supports **validation groups** and class-level method validation

```java
@RestController
@Validated
public class ParamController {
    @GetMapping("/items/{id}")
    public Item get(@PathVariable @Min(1) Long id) { ... }
}
```

## Custom Constraint

```java
@Target({ElementType.FIELD})
@Retention(RetentionPolicy.RUNTIME)
@Constraint(validatedBy = StrongPasswordValidator.class)
public @interface StrongPassword {
    String message() default "Password is too weak";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class StrongPasswordValidator implements ConstraintValidator<StrongPassword, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && value.length() >= 8 && value.matches(".*\\d.*");
    }
}
```
