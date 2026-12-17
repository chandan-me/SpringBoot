# 4. Web / REST Annotations

## Controllers

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService service;
    public UserController(UserService service) { this.service = service; }

    @GetMapping
    public List<UserDto> all() { return service.findAll(); }

    @GetMapping("/{id}")
    public UserDto one(@PathVariable Long id) { return service.findById(id); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public UserDto create(@Valid @RequestBody UserDto dto) { return service.create(dto); }

    @PutMapping("/{id}")
    public UserDto update(@PathVariable Long id, @Valid @RequestBody UserDto dto) {
        return service.update(id, dto);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) { service.delete(id); }
}
```

## Request Mapping Annotations

| Annotation | HTTP Method |
|---|---|
| `@RequestMapping` | Any (configurable); class- or method-level |
| `@GetMapping` | GET |
| `@PostMapping` | POST |
| `@PutMapping` | PUT |
| `@PatchMapping` | PATCH |
| `@DeleteMapping` | DELETE |

`@RequestMapping` attributes: `value/path`, `method`, `params`, `headers`, `consumes`, `produces`.

## Parameter Binding Annotations

| Annotation | Binds |
|---|---|
| `@PathVariable` | URI template variable (`/users/{id}`) |
| `@RequestParam` | Query / form parameter (`?page=1`) |
| `@RequestBody` | HTTP body → object (JSON) |
| `@RequestHeader` | Header value |
| `@CookieValue` | Cookie value |
| `@ModelAttribute` | Form data → model object |
| `@RequestPart` | Part of multipart request |
| `@SessionAttribute` | Session attribute |

```java
@GetMapping("/search")
public List<UserDto> search(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(required = false) String name,
        @RequestHeader("X-Trace-Id") String traceId) { ... }
```

## Response Annotations

- `@ResponseBody` – serialize return value to the response body
- `@ResponseStatus` – set HTTP status for a method or exception
- `ResponseEntity<T>` (a class, not an annotation) – full control of status, headers, body

## Exception Handling

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse notFound(ResourceNotFoundException ex) {
        return new ErrorResponse(ex.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> invalid(MethodArgumentNotValidException ex) {
        Map<String, String> errors = new HashMap<>();
        ex.getBindingResult().getFieldErrors()
          .forEach(e -> errors.put(e.getField(), e.getDefaultMessage()));
        return errors;
    }
}
```

| Annotation | Purpose |
|---|---|
| `@ControllerAdvice` | Global advice for controllers |
| `@RestControllerAdvice` | `@ControllerAdvice` + `@ResponseBody` |
| `@ExceptionHandler` | Handles specific exceptions |

## CORS

```java
@CrossOrigin(origins = "http://localhost:3000")
@RestController
public class ApiController { ... }
```
