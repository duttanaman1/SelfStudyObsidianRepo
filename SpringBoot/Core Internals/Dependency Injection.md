Dependency Injection → Container supplies required dependencies instead of object creating them.
# Injection Types
## Constructor Injection (Preferred)
```java
@Component
class OrderService {

    private final PaymentService paymentService;

    public OrderService(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```
- Enforces mandatory dependencies
- Supports immutability
- Easier unit testing
- Detects circular dependency early
## Setter Injection
```java
@Autowired
public void setPaymentService(PaymentService paymentService) {
    this.paymentService = paymentService;
}
```
- Optional dependencies
- Allows late modification

## Field Injection (Avoid)
```java
@Autowired
private PaymentService paymentService;
```
- Reflection-based
- Hard to mock in tests
- Breaks immutability

# Dependency Resolution Process

1. Find candidate beans by type
2. If multiple:
    
    - `@Primary`
    - `@Qualifier`
        
3. Inject resolved bean

# Multiple Bean Handling

`@Primary` → default choice when multiple candidates exist
```java
@Primary
@Component
class StripePaymentService implements PaymentService {}
```

`@Qualifier` → explicit bean selection
```java
public OrderService(@Qualifier("paypalPaymentService") PaymentService ps) {}
```
# Optional Injection
```java
@Autowired(required = false)
```
Better:
```java
Optional<AuditService>
ObjectProvider<AuditService>
```
# Lazy Injection
```java
@Lazy
@Autowired
private HeavyService heavyService;
```
Injects proxy; actual bean created on first access.
# Circular Dependency
- Constructor injection → fails
- Setter/field injection → resolved via 3-level singleton cache
# Internal Infrastructure
- `DefaultListableBeanFactory`
- `AutowiredAnnotationBeanPostProcessor`
- `DependencyDescriptor`
# Senior Interview Focus
- Prefer constructor injection
- Understand resolution precedence
- Know circular dependency behavior
- DI occurs before initialization phase
- Proxy may be injected instead of real bean (AOP / @Lazy / [[@Transactional]])
