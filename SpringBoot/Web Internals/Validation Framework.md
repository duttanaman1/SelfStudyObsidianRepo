Declarative constraint validation using annotations, executed automatically during request binding.

# What it is

Spring integrates Jakarta Bean Validation (Hibernate Validator default implementation) to validate objects via annotations.

# Dependency

`spring-boot-starter-validation` → auto-configures validator.

# Field-level validation
```java
public class UserRequest {

    @NotBlank
    private String name;

    @Email
    private String email;

    @Min(18)
    private int age;
}
```
# Trigger validation (Controller)
```java
@PostMapping("/users")
public ResponseEntity<?> create(
        @Valid @RequestBody UserRequest request) {
    return ResponseEntity.ok("Valid");
}
```
`@Valid` → triggers validation before method execution.

# Validation flow

Request → Data binding → Validator →
If errors → `MethodArgumentNotValidException` → 400 response.

# Custom validation

Custom annotation
```java
@Constraint(validatedBy = StrongPasswordValidator.class)
@Target({ FIELD })
@Retention(RUNTIME)
public @interface StrongPassword {}
```

Validator
```java
public class StrongPasswordValidator
        implements ConstraintValidator<StrongPassword, String> {

    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        return value != null && value.length() >= 8;
    }
}
```
# Method-level validation

Enable:
```java
@Validated
@Service
class UserService {

    public void process(@Min(1) int id) {}
}
```
Works via AOP proxy.
# Groups (advanced)

Used for conditional validation scenarios (Create vs Update).
```java
public interface Create {}
public interface Update {}

@NotNull(groups = Update.class)
```
# Common constraints

- `@NotNull`
- `@NotBlank`
- `@Size`
- `@Min` / `@Max`
- `@Pattern`
- `@Email`
- `@Past` / `@Future`

# Senior insights

- Validation happens before controller logic
- `@Valid` does not work without binding context
- Method-level validation requires proxy (won’t work in self-invocation)
- Avoid business logic inside validators
- Always handle validation errors centrally

# Global exception handling
```java 
@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ResponseEntity<?> handle(Exception ex) {
        return ResponseEntity.badRequest().body("Invalid input");
    }
}
```
# 2–5 min revision summary

Spring Validation = annotation-based constraint validation.
Triggered by `@Valid` during request binding.
Backed by Hibernate Validator.
Supports custom constraints, groups, and method-level validation.
Fail-fast before business logic executes.
