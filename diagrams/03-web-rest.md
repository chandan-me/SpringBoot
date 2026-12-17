# Web / REST — Annotation Diagrams

| Annotation | Purpose |
|---|---|
| `@RequestMapping` | Maps requests to classes or methods. |
| `@GetMapping` | Handles HTTP GET. |
| `@PostMapping` | Handles HTTP POST. |
| `@PutMapping` | Handles HTTP PUT (full update). |
| `@PatchMapping` | Handles HTTP PATCH (partial update). |
| `@DeleteMapping` | Handles HTTP DELETE. |
| `@PathVariable` | Binds a URI segment to a parameter. |
| `@RequestParam` | Binds a query/form parameter. |
| `@RequestBody` | Deserializes the request body into an object. |
| `@RequestHeader` | Binds an HTTP header value. |
| `@CookieValue` | Binds a cookie value. |
| `@ModelAttribute` | Binds form fields to a model object. |
| `@RequestPart` | Binds a part of a multipart request. |
| `@ResponseBody` | Writes the return value directly to the response body. |
| `@ResponseStatus` | Sets the HTTP status code. |
| `@ControllerAdvice` | Global advice shared by all controllers. |
| `@RestControllerAdvice` | @ControllerAdvice + @ResponseBody for JSON errors. |
| `@ExceptionHandler` | Handles a specific exception type. |
| `@CrossOrigin` | Enables CORS for a controller or method. |

## `@RequestMapping`

Maps requests to classes or methods.

```mermaid
flowchart LR
    n0["Incoming URL"]
    n1["Match path + method"]
    n2["Handler invoked"]
    n3["Response"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@RestController
@RequestMapping("/api/users")
class UserController {}
```

---

## `@GetMapping`

Handles HTTP GET.

```mermaid
flowchart LR
    n0["GET /api/users"]
    n1["Handler method"]
    n2["Service returns data"]
    n3["200 + JSON"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping
List<User> all() { return service.findAll(); }
```

---

## `@PostMapping`

Handles HTTP POST.

```mermaid
flowchart LR
    n0["POST /api/users"]
    n1["Body parsed"]
    n2["Service saves"]
    n3["201 Created"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping
User create(@RequestBody User u) { return service.save(u); }
```

---

## `@PutMapping`

Handles HTTP PUT (full update).

```mermaid
flowchart LR
    n0["PUT /api/users/1"]
    n1["Body parsed"]
    n2["Replace record"]
    n3["200 + JSON"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PutMapping("/{id}")
User update(@PathVariable Long id, @RequestBody User u) { ... }
```

---

## `@PatchMapping`

Handles HTTP PATCH (partial update).

```mermaid
flowchart LR
    n0["PATCH /api/users/1"]
    n1["Partial body"]
    n2["Update fields"]
    n3["200 + JSON"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PatchMapping("/{id}")
User patch(@PathVariable Long id, @RequestBody Map<String,Object> f) { ... }
```

---

## `@DeleteMapping`

Handles HTTP DELETE.

```mermaid
flowchart LR
    n0["DELETE /api/users/1"]
    n1["Handler method"]
    n2["Delete record"]
    n3["204 No Content"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@DeleteMapping("/{id}")
void delete(@PathVariable Long id) { service.delete(id); }
```

---

## `@PathVariable`

Binds a URI segment to a parameter.

```mermaid
flowchart LR
    n0["/users/42"]
    n1["Extract {id}"]
    n2["Convert to Long"]
    n3["Method param = 42"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping("/users/{id}")
User get(@PathVariable Long id) { ... }
```

---

## `@RequestParam`

Binds a query/form parameter.

```mermaid
flowchart LR
    n0["/search?name=Ann"]
    n1["Read param name"]
    n2["Convert type"]
    n3["Method param = Ann"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping("/search")
List<User> find(@RequestParam String name) { ... }
```

---

## `@RequestBody`

Deserializes the request body into an object.

```mermaid
flowchart LR
    n0["JSON body"]
    n1["Jackson parses"]
    n2["Object created"]
    n3["Method param"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping
void add(@RequestBody UserDto dto) { ... }
```

---

## `@RequestHeader`

Binds an HTTP header value.

```mermaid
flowchart LR
    n0["Request headers"]
    n1["Read X-Trace-Id"]
    n2["Inject value"]
    n3["Method param"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping
String t(@RequestHeader("X-Trace-Id") String id) { return id; }
```

---

## `@CookieValue`

Binds a cookie value.

```mermaid
flowchart LR
    n0["Cookie sent"]
    n1["Read cookie"]
    n2["Inject value"]
    n3["Method param"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping
String s(@CookieValue("session") String s) { return s; }
```

---

## `@ModelAttribute`

Binds form fields to a model object.

```mermaid
flowchart LR
    n0["Form submit"]
    n1["Fields mapped"]
    n2["Object populated"]
    n3["Handler uses it"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping("/register")
String reg(@ModelAttribute UserForm form) { ... }
```

---

## `@RequestPart`

Binds a part of a multipart request.

```mermaid
flowchart LR
    n0["Multipart upload"]
    n1["Pick part"]
    n2["Convert to MultipartFile"]
    n3["Handler saves"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping("/upload")
void up(@RequestPart MultipartFile file) { ... }
```

---

## `@ResponseBody`

Writes the return value directly to the response body.

```mermaid
flowchart LR
    n0["Method returns object"]
    n1["HttpMessageConverter"]
    n2["JSON written"]
    n3["Client receives"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@GetMapping("/u")
@ResponseBody User u() { return new User(); }
```

---

## `@ResponseStatus`

Sets the HTTP status code.

```mermaid
flowchart LR
    n0["Method completes"]
    n1["Status annotation read"]
    n2["Set status"]
    n3["Response sent"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@PostMapping
@ResponseStatus(HttpStatus.CREATED)
User create(...) { ... }
```

---

## `@ControllerAdvice`

Global advice shared by all controllers.

```mermaid
flowchart LR
    n0["Any controller throws"]
    n1["Advice intercepts"]
    n2["Handler method"]
    n3["Custom response"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ControllerAdvice
class GlobalAdvice {}
```

---

## `@RestControllerAdvice`

@ControllerAdvice + @ResponseBody for JSON errors.

```mermaid
flowchart LR
    n0["Exception thrown"]
    n1["Advice matches"]
    n2["Build error object"]
    n3["JSON error response"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@RestControllerAdvice
class ApiErrors {}
```

---

## `@ExceptionHandler`

Handles a specific exception type.

```mermaid
flowchart LR
    n0["Service throws NotFound"]
    n1["Handler matched"]
    n2["Create ErrorResponse"]
    n3["404 JSON"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@ExceptionHandler(NotFoundException.class)
@ResponseStatus(HttpStatus.NOT_FOUND)
ErrorResponse nf(NotFoundException e) { return new ErrorResponse(e.getMessage()); }
```

---

## `@CrossOrigin`

Enables CORS for a controller or method.

```mermaid
flowchart LR
    n0["Browser preflight"]
    n1["Origin checked"]
    n2["Allowed"]
    n3["Request proceeds"]
    n0 --> n1 --> n2 --> n3
    style n0 fill:#dbeafe,stroke:#3b82f6
    style n3 fill:#dcfce7,stroke:#22c55e
```

**Example**

```java
@CrossOrigin(origins = "http://localhost:3000")
@RestController
class Api {}
```

---
