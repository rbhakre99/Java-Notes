# Spring Boot

## 1. Why Spring Boot?
Spring Boot reduces setup through auto-configuration, starter dependencies, embedded servers, externalized configuration, and production features through Actuator.

## 2. IoC and Dependency Injection
The IoC container creates and wires application objects (beans). Prefer constructor injection because dependencies are explicit, testable, and can be final.

```java
@Service
class PaymentService {
    private final PaymentRepository repository;

    PaymentService(PaymentRepository repository) {
        this.repository = repository;
    }
}
```

## 3. Bean scopes and lifecycle
Common scopes: singleton (default), prototype, request, and session in web applications. A singleton is one bean instance per Spring container, not necessarily one instance per JVM.

Lifecycle includes instantiation, dependency injection, aware callbacks, post-processors, initialization callbacks, use, and destruction callbacks (for managed scopes).

## 4. Auto-configuration
Spring Boot evaluates conditions based on classpath, properties, and existing beans. User-defined beans can cause conditional auto-configurations to back off. Inspect the condition evaluation report when debugging.

## 5. REST API practices
- Use resource-oriented URLs and correct HTTP methods/status codes.
- Validate input and return consistent error responses.
- Add pagination/filtering for large collections.
- Version APIs deliberately and maintain backward compatibility.
- Apply authentication, authorization, rate limits, and observability.

## 6. `@Transactional`
Spring commonly implements transactions through proxies. Self-invocation may bypass proxy advice. By default, unchecked exceptions trigger rollback; checked exceptions generally do not unless configured.

Keep transaction boundaries around business operations and avoid long-running remote calls inside database transactions.

## 7. Spring Security
Typical request flow: filter chain → authentication → security context → authorization → controller. Authentication establishes identity; authorization checks permissions.

Use least privilege, secure password hashing, short-lived credentials where appropriate, and validate authorization at service boundaries.

## 8. Actuator and health checks
Actuator exposes operational endpoints. Liveness indicates whether the process should be restarted; readiness indicates whether it should receive traffic. Do not make liveness depend on every downstream service, or a dependency outage may trigger restart storms.

## 9. Testing
- Unit test business logic with JUnit and Mockito.
- `@WebMvcTest` focuses on MVC/controller slice.
- `@DataJpaTest` focuses on JPA components.
- `@SpringBootTest` loads a broader application context.
- Use integration tests for database, messaging, and external boundaries.

## Interview questions
**Why constructor injection?** It makes required dependencies explicit, supports immutability, and simplifies unit testing.

**Why might `@Transactional` not work on a private method or self-invocation?** Proxy-based interception is bypassed when the call does not pass through the Spring proxy.

**CORS vs CSRF?** CORS controls cross-origin browser access. CSRF protects against forged requests made with automatically attached credentials. They solve different problems.
