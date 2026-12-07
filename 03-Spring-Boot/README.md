# Spring Boot — Interview Handbook

> Priority guide: **P1** = detailed coverage with internals, examples and interview follow-ups; **P2** = moderate coverage with key concepts, examples and common pitfalls.
> Examples use Java annotations and common Spring Boot conventions. Exact APIs and defaults can vary by Spring Framework / Spring Boot version.

## Contents

1. [Spring Framework fundamentals, IoC and Dependency Injection](#1-spring-framework-fundamentals-ioc-and-dependency-injection)
2. [Spring Bean lifecycle, scopes and configuration](#2-spring-bean-lifecycle-scopes-and-configuration)
3. [Spring Core annotations and Java-based configuration](#3-spring-core-annotations-and-java-based-configuration)
4. [Spring Boot architecture, auto-configuration and starters](#4-spring-boot-architecture-auto-configuration-and-starters)
5. [Spring Boot application startup internals](#5-spring-boot-application-startup-internals)
6. [REST API development and HTTP methods/status codes](#6-rest-api-development-and-http-methodsstatus-codes)
7. [Request validation, exception handling and global handlers](#7-request-validation-exception-handling-and-global-handlers)
8. [Filters, Interceptors and AOP](#8-filters-interceptors-and-aop)
9. [Spring Security, authentication and authorization](#9-spring-security-authentication-and-authorization)
10. [JWT, OAuth2 and role-based access control](#10-jwt-oauth2-and-role-based-access-control)
11. [CORS and CSRF](#11-cors-and-csrf)
12. [Spring Data JPA and Hibernate integration](#12-spring-data-jpa-and-hibernate-integration)
13. [Entity relationships, cascading and fetch types](#13-entity-relationships-cascading-and-fetch-types)
14. [Transactions, propagation and isolation levels](#14-transactions-propagation-and-isolation-levels)
15. [Hibernate caching and N+1 query problem](#15-hibernate-caching-and-n1-query-problem)
16. [Spring Boot configuration, profiles and properties](#16-spring-boot-configuration-profiles-and-properties)
17. [Externalized configuration and configuration refresh](#17-externalized-configuration-and-configuration-refresh)
18. [Actuator, health checks, liveness and readiness probes](#18-actuator-health-checks-liveness-and-readiness-probes)
19. [Logging, monitoring and distributed tracing](#19-logging-monitoring-and-distributed-tracing)
20. [Testing: JUnit 5, Mockito, MockMvc and integration tests](#20-testing-junit-5-mockito-mockmvc-and-integration-tests)
21. [Performance tuning and HikariCP](#21-performance-tuning-and-connection-pooling-hikaricp)
22. [Scheduling, async processing and @Async](#22-scheduling-async-processing-and-async)
23. [Spring Batch fundamentals and architecture](#23-spring-batch-fundamentals-and-architecture)
24. [Caching with Spring Cache and Redis](#24-caching-with-spring-cache-and-redis)
25. [Deployment, Docker and production troubleshooting](#25-deployment-docker-and-production-troubleshooting)

---

## 1. Spring Framework fundamentals, IoC and Dependency Injection — P1

### What is the Spring Framework?

Spring is a Java framework for building applications with loosely coupled components. Its core container manages object creation, dependency wiring and lifecycle. Other modules provide web MVC, data access, transactions, security, messaging and testing support.

**Important benefits**
- Dependency management through IoC and Dependency Injection.
- Declarative services such as transactions, caching and security.
- Consistent abstractions for JDBC, ORM, messaging and web applications.
- Testability through replaceable dependencies and application-context support.

### What is IoC?

Inversion of Control means application code does not directly control the creation and assembly of all its dependencies. The Spring IoC container takes responsibility for creating configured objects (beans), resolving their dependencies and managing their lifecycle.

Without IoC:

```java
class PaymentService {
    private final PaymentRepository repository =
            new JdbcPaymentRepository();
}
```

The service is tightly coupled to a concrete repository implementation.

With IoC and DI:

```java
interface PaymentRepository {
    void save(Payment payment);
}

@Repository
class JdbcPaymentRepository implements PaymentRepository {
    public void save(Payment payment) {
        // Persist payment
    }
}

@Service
class PaymentService {
    private final PaymentRepository repository;

    PaymentService(PaymentRepository repository) {
        this.repository = repository;
    }
}
```

Spring creates the repository bean and injects it into PaymentService.

### What is Dependency Injection?

Dependency Injection is the technique through which an object's dependencies are supplied from outside rather than constructed inside the object.

**Types of DI**

1. Constructor injection — dependencies are passed through the constructor.
2. Setter injection — dependencies are supplied through setter methods.
3. Field injection — dependencies are injected directly into fields.

**Prefer constructor injection** for mandatory dependencies:
- Required dependencies are explicit.
- Fields can be final.
- Objects cannot be created in an invalid partially initialized state.
- Unit tests can instantiate the class without starting Spring.
- Circular dependencies become easier to identify.

```java
@Service
class TransferService {
    private final AccountRepository accountRepository;
    private final AuditService auditService;

    TransferService(AccountRepository accountRepository,
                    AuditService auditService) {
        this.accountRepository = accountRepository;
        this.auditService = auditService;
    }
}
```

Use setter injection for genuinely optional or reconfigurable dependencies. Field injection is concise but makes dependencies less visible and complicates plain unit testing.

### IoC container: BeanFactory vs ApplicationContext

- **BeanFactory** is the basic container contract for creating and retrieving beans.
- **ApplicationContext** builds on BeanFactory and adds features such as application events, message resolution, resource loading and integration with framework infrastructure.
- In typical Spring Boot applications, the application context is used.

### How does Spring resolve dependencies?

Spring discovers bean definitions through component scanning, configuration classes and imported configuration. It then resolves constructor or property dependencies by type and qualifiers.

If multiple beans match a dependency, use `@Qualifier` to select one or `@Primary` to define a preferred candidate.

```java
interface PaymentGateway {
    void pay();
}

@Component("upiGateway")
class UpiGateway implements PaymentGateway {
    public void pay() {}
}

@Component("cardGateway")
class CardGateway implements PaymentGateway {
    public void pay() {}
}

@Service
class CheckoutService {
    private final PaymentGateway gateway;

    CheckoutService(@Qualifier("upiGateway") PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

### Circular dependency

A circular dependency exists when A requires B and B requires A. Constructor-injected cycles generally fail during context creation because neither object can be fully constructed first. Refactor responsibilities, introduce a third collaborator, or use events where appropriate rather than routinely hiding the cycle with lazy injection.

**Interview-ready answer:** “IoC means the Spring container manages object creation and wiring. Dependency Injection is how dependencies are provided to those objects. I prefer constructor injection because it makes required dependencies explicit, supports immutability and makes unit testing easier.”

**Common follow-ups**
- IoC vs DI: IoC is the broader principle; DI is one way to implement it.
- `@Primary` vs `@Qualifier`: primary selects a default; qualifier explicitly narrows the candidate.
- Can an object be a Spring bean without an annotation? Yes, it can be declared using a `@Bean` method in a configuration class.

---

## 2. Spring Bean lifecycle, scopes and configuration — P2

A **bean** is an object managed by the Spring IoC container.

### Typical lifecycle

1. Spring reads bean definitions.
2. Instantiates the bean.
3. Injects dependencies.
4. Invokes aware callbacks, where applicable.
5. Runs BeanPostProcessor callbacks before initialization.
6. Runs initialization callbacks.
7. Runs BeanPostProcessor callbacks after initialization; proxies may be created here.
8. Bean is available for use.
9. On context shutdown, destruction callbacks run for supported managed scopes.

Common initialization hooks:
- `@PostConstruct`
- `InitializingBean.afterPropertiesSet()`
- Custom `initMethod` on `@Bean`

Common destruction hooks:
- `@PreDestroy`
- `DisposableBean.destroy()`
- Custom `destroyMethod`

Prefer annotations or explicit configuration for application code rather than coupling business classes to lifecycle interfaces.

### Bean scopes

| Scope | Meaning |
|---|---|
| singleton | One instance per bean definition per Spring container; default |
| prototype | A new instance each time the container is asked for the bean |
| request | One instance per HTTP request |
| session | One instance per HTTP session |
| application | One instance per ServletContext |
| websocket | One instance per WebSocket lifecycle |

A Spring singleton is **not** the GoF singleton pattern and is not necessarily one instance per JVM. Multiple application contexts can each have their own instance.

### Prototype injected into singleton

A prototype dependency injected directly into a singleton is usually resolved once when the singleton is created. It does not automatically produce a fresh prototype on every method call.

Options for obtaining a fresh instance include `ObjectProvider<T>`, a provider/factory abstraction or method injection.

```java
@Component
@Scope("prototype")
class TaskContext {}

@Service
class TaskService {
    private final ObjectProvider<TaskContext> provider;

    TaskService(ObjectProvider<TaskContext> provider) {
        this.provider = provider;
    }

    void execute() {
        TaskContext context = provider.getObject();
        // A fresh prototype can be requested here.
    }
}
```

Spring creates prototype beans but does not generally manage their complete destruction lifecycle after handing them to the caller. The caller may need to release resources.

### Singleton injected into prototype

A prototype can depend on a singleton. The singleton is resolved and shared in the normal way.

**Interview point:** Singleton beans are shared and may be accessed concurrently. Keep them stateless where possible, or make shared mutable state thread-safe.

---

## 3. Spring Core annotations and Java-based configuration — P1

### Stereotype annotations

- `@Component`: generic component detected by component scanning.
- `@Service`: service/business layer component; specialization of Component.
- `@Repository`: persistence component; also participates in persistence exception translation when configured.
- `@Controller`: Spring MVC controller, commonly returns a view name.
- `@RestController`: combination of `@Controller` and `@ResponseBody`; methods write response bodies.

These annotations help communicate architectural responsibility. They do not by themselves enforce a strict layered architecture.

### Configuration annotations

- `@Configuration`: declares a source of bean definitions.
- `@Bean`: registers the returned object as a bean.
- `@ComponentScan`: configures component scanning.
- `@Import`: imports other configuration.
- `@PropertySource`: adds a properties resource to the Environment (Boot configuration loading commonly uses its Config Data mechanism instead).

```java
@Configuration
class PaymentConfiguration {
    @Bean
    PaymentGateway paymentGateway() {
        return new UpiGateway();
    }
}
```

In a full `@Configuration` class, Spring can intercept calls between `@Bean` methods to preserve container-managed bean semantics. In lite configuration (for example, a class with `@Bean` but without full `@Configuration` proxying), direct Java calls between methods may create ordinary objects instead of retrieving managed beans.

### Injection and selection annotations

- `@Autowired`: asks Spring to resolve and inject a dependency. A single constructor generally needs no annotation.
- `@Qualifier`: selects a specific candidate.
- `@Primary`: marks a preferred candidate.
- `@Value`: injects a property or expression.
- `@Lazy`: defers bean initialization or resolution in supported scenarios.
- `@Profile`: activates a bean definition only for selected profiles.

### Conditional annotations

Spring Boot configuration often uses conditions such as:
- `@ConditionalOnClass`
- `@ConditionalOnMissingBean`
- `@ConditionalOnProperty`
- `@ConditionalOnBean`

These are important to understand auto-configuration and why a default bean may or may not be created.

### Component scanning

By default, `@SpringBootApplication` scans the package containing the application class and its subpackages. Put the main class in a suitable root package or explicitly configure scanning. Avoid scanning the entire classpath or unrelated packages.

**Interview-ready answer:** “I use stereotypes to separate controller, service and persistence responsibilities, and Java configuration with `@Configuration` and `@Bean` when I need explicit control over object creation. Qualifier and Primary help resolve multiple implementations.”

---

## 4. Spring Boot architecture, auto-configuration and starters — P1

### What is Spring Boot?

Spring Boot builds on Spring Framework and reduces application setup through:
- Auto-configuration.
- Starter dependencies.
- Embedded web servers.
- Externalized configuration.
- Production features such as Actuator.
- Executable application packaging.

Spring Boot does not replace Spring; it makes Spring applications easier to configure and run.

### `@SpringBootApplication`

It combines:
- `@SpringBootConfiguration` — a specialized configuration annotation.
- `@EnableAutoConfiguration` — enables Boot's auto-configuration mechanism.
- `@ComponentScan` — scans components from the application's package downward by default.

### Auto-configuration: how it works

Auto-configuration registers configuration based on the application's environment and available dependencies. Conditions may examine:
- Whether a class is on the classpath.
- Whether a bean already exists.
- Whether a property has a particular value.
- Whether the application is a web application.

For example, when a supported web stack is present, Boot can configure web infrastructure. If the application supplies its own bean for a conditional default, the auto-configuration may back off.

This is often described as **convention over configuration**, not “magic”: the behavior is driven by configuration classes and explicit conditions.

### How to debug auto-configuration

- Start with the startup condition evaluation report (for example, enable the debug report).
- Inspect which auto-configurations matched and which conditions did not.
- Check classpath dependencies and configuration properties.
- Look for user-defined beans that cause a conditional configuration to back off.
- Inspect the application context when necessary.

### Starter dependencies

A starter is a curated dependency descriptor that brings together libraries commonly needed for a capability.

Examples:
- `spring-boot-starter-web`: Spring MVC and embedded servlet web-server dependencies.
- `spring-boot-starter-data-jpa`: Spring Data JPA and ORM-related dependencies.
- `spring-boot-starter-security`: Spring Security dependencies.
- `spring-boot-starter-test`: common test libraries and Spring test support.
- `spring-boot-starter-actuator`: operational and monitoring endpoints.

A starter is not itself the runtime feature; it simplifies dependency management.

### Embedded server

A web application can package an embedded server such as Tomcat, Jetty or Undertow (depending on the stack and dependencies). It can then run as an executable JAR without deploying a WAR to a separately managed application server.

**Interview-ready answer:** “Spring Boot auto-configuration uses classpath and property conditions to configure sensible defaults. Starters provide curated dependencies. If I define a custom bean, conditional auto-configuration can back off. I debug this using the condition evaluation report.”

---

## 5. Spring Boot application startup internals — P2

Typical entry point:

```java
@SpringBootApplication
public class BankingApplication {
    public static void main(String[] args) {
        SpringApplication.run(BankingApplication.class, args);
    }
}
```

At a high level, startup includes:

1. Create and configure the SpringApplication.
2. Determine the application type and prepare the Environment.
3. Load configuration data and profiles.
4. Create the appropriate ApplicationContext.
5. Register bean definitions and process configuration classes.
6. Perform component scanning and auto-configuration imports.
7. Refresh the context: create non-lazy singleton beans, apply post-processors and initialize infrastructure.
8. Start the embedded web server for a web application.
9. Publish startup/ready events and invoke application runners.

Exact internal ordering and implementation details can vary between Boot versions.

### Important startup hooks

- `ApplicationContextInitializer`: customizes the context before refresh.
- `ApplicationListener`: reacts to application events.
- `CommandLineRunner`: runs after context startup and receives raw arguments.
- `ApplicationRunner`: similar, but receives parsed application arguments.

Use runners for startup tasks that should happen after the context is ready; avoid blocking startup with long or unreliable remote operations unless that is an explicit requirement.

### Startup failure troubleshooting

- Read the first meaningful root-cause exception, not just the final wrapper exception.
- Check bean creation and dependency resolution errors.
- Verify configuration properties, active profiles and environment variables.
- Check port conflicts and database connectivity.
- Inspect conditional auto-configuration reports.

---

## 6. REST API development and HTTP methods/status codes — P1

### REST fundamentals

REST is an architectural style based on resources, representations and a uniform interface. Practical API design should use resource-oriented URLs, correct HTTP semantics, stateless requests and consistent representations.

Example resource URLs:
- `GET /api/v1/payments/123`
- `POST /api/v1/payments`
- `PUT /api/v1/payments/123`
- `PATCH /api/v1/payments/123`
- `DELETE /api/v1/payments/123`

### Common HTTP methods

| Method | Typical purpose | Idempotent? |
|---|---|---|
| GET | Retrieve a representation | Yes |
| POST | Create or trigger processing | Not inherently |
| PUT | Replace resource state | Yes |
| PATCH | Partially modify a resource | Depends on operation; often designed to be idempotent |
| DELETE | Remove a resource | Yes in intended effect |
| HEAD | GET-like metadata without response body | Yes |
| OPTIONS | Discover supported communication options | Yes |

Idempotent means repeating the same request has the same intended effect as performing it once. It does not necessarily mean the response body or status code is identical.

### Common status codes

| Code | Meaning / use |
|---|---|
| 200 OK | Successful request with response |
| 201 Created | Resource created; often include Location |
| 202 Accepted | Accepted for asynchronous processing, not yet completed |
| 204 No Content | Success with no response body |
| 400 Bad Request | Invalid request syntax or input |
| 401 Unauthorized | Missing or invalid authentication credentials |
| 403 Forbidden | Authenticated or identified caller lacks permission |
| 404 Not Found | Resource not found |
| 409 Conflict | State conflict, duplicate or version conflict |
| 422 Unprocessable Content | Semantically invalid content, where adopted by the API |
| 429 Too Many Requests | Rate limit exceeded |
| 500 Internal Server Error | Unexpected server-side failure |
| 503 Service Unavailable | Temporarily unable to handle request |

### Spring MVC example

```java
@RestController
@RequestMapping("/api/v1/payments")
class PaymentController {
    private final PaymentService service;

    PaymentController(PaymentService service) {
        this.service = service;
    }

    @GetMapping("/{id}")
    ResponseEntity<PaymentResponse> get(@PathVariable long id) {
        return ResponseEntity.ok(service.get(id));
    }

    @PostMapping
    ResponseEntity<PaymentResponse> create(
            @Valid @RequestBody CreatePaymentRequest request) {
        PaymentResponse created = service.create(request);
        URI location = URI.create("/api/v1/payments/" + created.id());
        return ResponseEntity.created(location).body(created);
    }
}
```

### API design principles

- Use DTOs rather than exposing persistence entities directly.
- Validate at the boundary and enforce business rules in the service layer.
- Use consistent error formats and meaningful status codes.
- Support pagination, filtering and sorting for collection endpoints.
- Define timeout, retry and idempotency behavior for important operations.
- Use idempotency keys for retryable create/payment operations where duplicate execution would be harmful.
- Document contracts with OpenAPI.
- Version deliberately and preserve backward compatibility.
- Apply authentication, authorization, rate limiting and observability.

### PUT vs PATCH

PUT usually represents replacement of the target resource state; PATCH applies a partial modification. Define null/omitted-field semantics carefully in PATCH requests.

### DTO vs Entity

DTOs represent API input/output. Entities represent persistence state and relationships. Separating them prevents accidental exposure of internal fields, lazy-loading problems and API coupling to database design.

**Interview-ready answer:** “I design APIs around resources, use the correct HTTP methods and status codes, validate requests, return consistent error responses, paginate large result sets, and use DTOs so the API contract is independent of the database entity model.”

---

## 7. Request validation, exception handling and global handlers — P1

### Bean Validation

Use Jakarta Bean Validation constraints on request DTOs and trigger validation with `@Valid` or `@Validated`.

```java
public record CreateCustomerRequest(
    @NotBlank String name,
    @Email String email,
    @NotNull @Positive BigDecimal creditLimit
) {}
```

```java
@PostMapping("/customers")
ResponseEntity<Void> create(
        @Valid @RequestBody CreateCustomerRequest request) {
    customerService.create(request);
    return ResponseEntity.status(HttpStatus.CREATED).build();
}
```

Common constraints:
- `@NotNull`, `@NotBlank`, `@NotEmpty`
- `@Size`, `@Min`, `@Max`, `@Positive`
- `@Email`, `@Pattern`
- `@Past`, `@Future`

Use `@Valid` for cascaded validation of nested objects. Use `@Validated` where method-level validation or validation groups are needed. Constraint availability depends on the validation provider on the classpath.

### Centralized exception handling

`@RestControllerAdvice` provides centralized exception handling for REST controllers. `@ExceptionHandler` maps exception types to responses.

```java
public record ApiError(
    Instant timestamp,
    int status,
    String error,
    String message,
    String path
) {}

@RestControllerAdvice
class GlobalExceptionHandler {

    @ExceptionHandler(ResourceNotFoundException.class)
    ResponseEntity<ApiError> handleNotFound(
            ResourceNotFoundException ex,
            HttpServletRequest request) {
        ApiError error = new ApiError(
            Instant.now(), 404, "Not Found",
            ex.getMessage(), request.getRequestURI());
        return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    ResponseEntity<Map<String, String>> handleValidation(
            MethodArgumentNotValidException ex) {
        Map<String, String> errors = new LinkedHashMap<>();
        ex.getBindingResult().getFieldErrors().forEach(
            e -> errors.put(e.getField(), e.getDefaultMessage()));
        return ResponseEntity.badRequest().body(errors);
    }
}
```

For newer Spring versions, consider the Problem Details support based on RFC 9457, such as `ProblemDetail`, when it fits the API contract.

### Good exception-handling practices

- Use domain-specific exceptions for meaningful business failures.
- Map exceptions to stable API error codes and suitable HTTP statuses.
- Do not expose stack traces, SQL details, secrets or internal class names to clients.
- Log unexpected failures with a correlation/trace ID.
- Avoid catching and swallowing exceptions.
- Do not use exceptions for normal control flow.
- Ensure validation errors are actionable but do not leak sensitive submitted values.

**Follow-up:** `@ControllerAdvice` can also apply to MVC controllers returning views; `@RestControllerAdvice` adds response-body semantics for handler results.

---

## 8. Filters, Interceptors and AOP — P2

### Filter

A Servlet Filter runs at the servlet-container boundary, before the request reaches Spring MVC's DispatcherServlet and on the response path. Common uses:
- Request/response wrapping.
- CORS handling.
- Correlation IDs and request logging.
- Security-related processing (Spring Security itself is implemented as a filter chain).

### HandlerInterceptor

A Spring MVC interceptor runs around handler execution:
- `preHandle`: before controller handler execution.
- `postHandle`: after handler execution, before view rendering in the traditional MVC flow.
- `afterCompletion`: after request completion.

Useful for MVC-specific concerns such as request timing or handler metadata. It is not a replacement for security filters.

### AOP (Aspect-Oriented Programming)

AOP modularizes cross-cutting concerns such as logging, metrics and transaction boundaries.

Key terms:
- Aspect: module containing cross-cutting behavior.
- Join point: an execution point; in Spring proxy-based AOP, typically a method execution.
- Pointcut: expression selecting join points.
- Advice: code executed before, after or around a selected join point.
- Target: advised object.
- Proxy: wrapper through which advice is applied.

```java
@Aspect
@Component
class TimingAspect {
    @Around("execution(* com.example.service..*(..))")
    Object measure(ProceedingJoinPoint joinPoint) throws Throwable {
        long start = System.nanoTime();
        try {
            return joinPoint.proceed();
        } finally {
            long elapsed = System.nanoTime() - start;
            // Record elapsed time in a metrics system.
        }
    }
}
```

Spring AOP is commonly proxy-based. Calls that bypass the proxy, such as self-invocation, generally do not pass through proxy advice. AspectJ weaving has different capabilities.

### Quick comparison

| Feature | Filter | Interceptor | AOP |
|---|---|---|---|
| Layer | Servlet container | Spring MVC | Spring bean method/proxy |
| Scope | Servlet requests/responses | MVC handler lifecycle | Selected method executions |
| Typical use | Request wrapping, correlation ID | Handler-specific logic | Transactions, metrics, logging |

**Interview answer:** “A filter works at the servlet level, an interceptor is part of Spring MVC around controller handling, and AOP applies advice to selected Spring bean method executions.”

---

## 9. Spring Security, authentication and authorization — P1

### Core concepts

- Authentication: establishes who the caller is.
- Authorization: determines what an authenticated caller may do.
- Principal: identity of the current caller.
- GrantedAuthority: permission/authority granted to the caller.
- SecurityContext: holds the current Authentication.
- SecurityFilterChain: ordered chain of servlet filters that applies security rules.

### Request flow (simplified)

1. Request enters the servlet filter chain.
2. Spring Security's filter chain matches the request.
3. An authentication mechanism extracts credentials.
4. AuthenticationManager delegates to an AuthenticationProvider.
5. Provider validates credentials, often using UserDetailsService and PasswordEncoder for username/password authentication.
6. A successful Authentication is stored in the SecurityContext.
7. Authorization rules decide whether access is allowed.
8. Request proceeds to the controller or receives an authentication/authorization error.

Exact filters and flow depend on the configured authentication mechanism.

### Modern Java configuration

```java
@Configuration
@EnableWebSecurity
class SecurityConfiguration {

    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
```

This is an illustrative configuration; production applications should choose an authentication mechanism appropriate to the clients and threat model.

### Password storage

Never store plaintext passwords or reversible encrypted passwords. Use a purpose-built password hashing function through Spring Security's `PasswordEncoder`, such as BCrypt or Argon2, with suitable parameters.

### Method-level authorization

```java
@Configuration
@EnableMethodSecurity
class MethodSecurityConfiguration {}

@Service
class AccountService {
    @PreAuthorize("hasAuthority('ACCOUNT_READ')")
    public Account getAccount(long id) {
        // ...
        return null;
    }
}
```

Use request-level and method-level rules thoughtfully. Method-level checks help protect business operations even if another controller later calls the service.

### 401 vs 403

- 401: authentication is missing or invalid; the client needs valid credentials.
- 403: the request is understood but access is not permitted.

**Interview follow-ups**
- AuthenticationManager coordinates authentication.
- AuthenticationProvider performs a specific authentication method.
- UserDetailsService loads user information for username/password authentication.
- PasswordEncoder verifies encoded password hashes.
- SecurityContextHolder exposes the current security context; its strategy and lifecycle matter in asynchronous execution.

---

## 10. JWT, OAuth2 and role-based access control — P1

### JWT

A JSON Web Token is a compact token format. A signed JWT commonly has three Base64URL-encoded parts:

`header.payload.signature`

- Header: token type and signing algorithm metadata.
- Payload: claims such as subject, issuer, audience, expiry and authorities.
- Signature: protects integrity and verifies that the token was signed by a trusted key.

A signed JWT is generally **not encrypted**. Do not put passwords, secrets or sensitive personal information in its payload.

### Typical JWT request flow

1. Client authenticates with an identity provider or authentication endpoint.
2. A token is issued with claims and an expiry.
3. Client sends `Authorization: Bearer <token>`.
4. Resource server verifies signature, issuer, audience and time claims.
5. Authorities/roles are mapped.
6. Authorization rules decide access.

Use established Spring Security OAuth2 Resource Server support instead of writing custom JWT parsing and signature validation.

```java
@Bean
SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/health").permitAll()
            .anyRequest().authenticated())
        .oauth2ResourceServer(oauth2 -> oauth2.jwt(
            Customizer.withDefaults()))
        .build();
}
```

Configure trusted issuer/JWK information through the application's security properties or decoder configuration.

### Token security

- Validate signature and allowed algorithms.
- Validate issuer, audience, expiry and not-before claims.
- Use short-lived access tokens and a controlled refresh-token strategy.
- Protect signing keys and rotate them.
- Use HTTPS.
- Plan revocation/rotation and logout behavior; a stateless access token is not automatically revocable at every resource server.
- Do not log bearer tokens.

### OAuth2 vs JWT

They are not alternatives at the same level:
- OAuth 2.0 is an authorization framework defining flows and roles.
- JWT is a token format that can be used for access tokens or identity tokens.
- OAuth access tokens may also be opaque rather than JWTs.
- OpenID Connect (OIDC) is an identity layer built on OAuth 2.0.

### Common OAuth2 roles

- Resource Owner: the user who owns protected resources.
- Client: application requesting access.
- Authorization Server: authenticates/authorizes and issues tokens.
- Resource Server: hosts protected APIs and validates access tokens.

### RBAC

Role-Based Access Control groups permissions into roles.

Example:
- ADMIN: customer create/update/delete.
- SUPPORT: customer read and case update.
- CUSTOMER: read own profile.

Use least privilege and distinguish role names from fine-grained authorities. In Spring, `hasRole("ADMIN")` conventionally checks for `ROLE_ADMIN`; `hasAuthority("PAYMENT_READ")` checks the exact authority string.

---

## 11. CORS and CSRF — P2

### CORS (Cross-Origin Resource Sharing)

Browsers enforce the same-origin policy. CORS is a browser mechanism that allows a server to declare which cross-origin requests are permitted.

An origin is the combination of scheme, host and port. A different port is a different origin.

The server may return headers such as:
- `Access-Control-Allow-Origin`
- `Access-Control-Allow-Methods`
- `Access-Control-Allow-Headers`
- `Access-Control-Allow-Credentials`

Some requests trigger a preflight OPTIONS request. CORS is not authentication and does not stop non-browser clients from calling an API.

In Spring MVC, CORS can be configured with `@CrossOrigin` or centrally through `WebMvcConfigurer`. When Spring Security is used, integrate CORS handling into the security configuration so preflight requests are handled correctly.

### CSRF (Cross-Site Request Forgery)

CSRF tricks a browser into sending an unwanted authenticated request to a site where the user is already logged in. It is especially relevant when browsers automatically attach credentials, such as session cookies.

Protection commonly uses a CSRF token that the legitimate application must include in state-changing requests. SameSite cookies are useful defense-in-depth but should not be treated as a universal replacement for a correct CSRF strategy.

### When can CSRF be disabled?

For a stateless API that authenticates exclusively through bearer tokens explicitly attached by the client and not automatically sent by the browser, CSRF risk may be different and disabling CSRF can be appropriate. Do not disable it blindly for cookie/session-based browser applications.

### Interview comparison

| CORS | CSRF |
|---|---|
| Browser cross-origin access policy | Forged authenticated request attack |
| Controls which origins browser JavaScript may access | Ensures state-changing request came through a legitimate application flow |
| Server sends CORS response headers | Commonly uses CSRF token validation |
| Not an authentication mechanism | Not an authorization mechanism |

---

## 12. Spring Data JPA and Hibernate integration — P1

### JPA vs Hibernate vs Spring Data JPA

- **JPA** (Jakarta Persistence) is the persistence specification/API.
- **Hibernate** is a popular ORM implementation of that specification.
- **Spring Data JPA** provides repository abstractions and integrates JPA with Spring.

Spring Data JPA reduces repetitive repository code; Hibernate performs ORM work such as entity state management and SQL generation.

### Entity and repository

```java
@Entity
@Table(name = "payments")
class Payment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private BigDecimal amount;

    protected Payment() {}

    public Payment(BigDecimal amount) {
        this.amount = amount;
    }
}
```

```java
interface PaymentRepository extends JpaRepository<Payment, Long> {
    List<Payment> findByStatusOrderByCreatedAtDesc(String status);

    @Query("select p from Payment p where p.amount > :minimum")
    List<Payment> findAbove(@Param("minimum") BigDecimal minimum);
}
```

### Entity states

- Transient: new object not associated with a persistence context.
- Managed: associated with the current persistence context; changes can be detected.
- Detached: was managed but is no longer associated with the current persistence context.
- Removed: marked for deletion.

### Persistence context and dirty checking

The EntityManager maintains a first-level cache/persistence context. Managed entities are tracked. At flush/commit, Hibernate detects changes (dirty checking) and synchronizes them with the database.

```java
@Transactional
public void changeAmount(long id, BigDecimal amount) {
    Payment payment = repository.findById(id)
        .orElseThrow(() -> new ResourceNotFoundException("Payment"));
    payment.setAmount(amount);
    // Dirty checking writes the change at flush/commit.
}
```

Calling `save` is not always necessary for a managed entity inside a transaction. Detached entities and new entities have different behavior.

### save vs saveAll

- `save(entity)` persists or merges one entity according to Spring Data's new-entity detection.
- `saveAll(entities)` saves multiple entities through repository operations.
- Do not assume `saveAll` automatically means one SQL statement or a JDBC batch. Actual batching depends on Hibernate/JDBC configuration, identifier strategy and driver behavior.

### Lazy vs eager loading

- LAZY: association is fetched when accessed (subject to persistence-context/session availability).
- EAGER: association is required eagerly by the mapping contract, but it does not guarantee one SQL join in every query.

Prefer deliberate query plans such as fetch joins, entity graphs or DTO projections for use cases that need related data.

### Query options

- Derived query methods.
- JPQL with `@Query`.
- Native SQL for database-specific use cases.
- Projections and DTO queries.
- Specifications/criteria for dynamic predicates.
- Pagination with `Pageable`.

**Interview-ready answer:** “Spring Data JPA gives repository abstractions over JPA. Hibernate is the ORM implementation. The persistence context tracks managed entities and dirty checking synchronizes their changes at flush or commit.”

---

## 13. Entity relationships, cascading and fetch types — P1

### Relationship types

| Mapping | Meaning |
|---|---|
| `@OneToOne` | One entity relates to one other entity |
| `@OneToMany` | One parent relates to multiple children |
| `@ManyToOne` | Multiple child rows relate to one parent |
| `@ManyToMany` | Multiple entities relate to multiple entities, usually through a join table |

### One-to-many / many-to-one example

```java
@Entity
class Department {
    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "department",
               cascade = CascadeType.ALL,
               orphanRemoval = true)
    private List<Employee> employees = new ArrayList<>();

    public void addEmployee(Employee employee) {
        employees.add(employee);
        employee.setDepartment(this);
    }

    public void removeEmployee(Employee employee) {
        employees.remove(employee);
        employee.setDepartment(null);
    }
}

@Entity
class Employee {
    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "department_id")
    private Department department;

    public void setDepartment(Department department) {
        this.department = department;
    }
}
```

In a typical relational one-to-many mapping, the child table contains the foreign key. The `@ManyToOne` side owns the relationship; `mappedBy` marks the inverse side.

Keep both sides of a bidirectional relationship synchronized using helper methods.

### Cascade types

- PERSIST: persist operation cascades.
- MERGE: merge operation cascades.
- REMOVE: remove operation cascades.
- REFRESH: refresh cascades.
- DETACH: detach cascades.
- ALL: all listed operations.

Cascade is about propagating entity lifecycle operations; it is not the same as database foreign-key cascade.

Use `CascadeType.REMOVE` carefully. Deleting a parent should not unexpectedly delete shared or independently owned child records.

### orphanRemoval

When an owned child is removed from the parent's relationship, orphan removal can delete that child at flush. It is suitable for privately owned child records, not shared entities.

### Lazy vs eager

For many associations, LAZY loading avoids loading unnecessary related records. Be aware of:
- LazyInitializationException when an uninitialized association is accessed outside an active persistence context.
- N+1 queries when iterating and accessing lazy relationships.
- Large joins and duplicated rows when fetching multiple collections.

Use fetch joins, entity graphs, batch fetching or DTO projections to match the query to the use case.

### Bidirectional vs unidirectional

Bidirectional mappings allow navigation from either side but require both sides to remain consistent and can cause JSON serialization cycles. Unidirectional mappings are simpler when reverse navigation is not needed.

For REST responses, prefer DTO mapping rather than serializing bidirectional entities directly.

---

## 14. Transactions, propagation and isolation levels — P1

### What is a transaction?

A transaction groups operations into a unit of work. ACID:
- Atomicity: all-or-nothing.
- Consistency: preserves defined constraints.
- Isolation: concurrent operations behave according to the isolation level.
- Durability: committed changes survive failures according to database guarantees.

### `@Transactional`

```java
@Service
class TransferService {
    private final AccountRepository accounts;

    TransferService(AccountRepository accounts) {
        this.accounts = accounts;
    }

    @Transactional
    public void transfer(long fromId, long toId, BigDecimal amount) {
        Account from = accounts.findById(fromId).orElseThrow();
        Account to = accounts.findById(toId).orElseThrow();

        from.debit(amount);
        to.credit(amount);
    }
}
```

The transaction manager coordinates the transaction. With typical Spring proxy-based configuration, calls through the proxy are intercepted. Self-invocation within the same object normally bypasses the proxy and may therefore bypass transactional advice.

By default, Spring rolls back on unchecked exceptions (RuntimeException and Error), not on checked exceptions. Configure `rollbackFor` when checked exceptions should trigger rollback.

### Propagation

| Propagation | Behavior |
|---|---|
| REQUIRED | Join existing transaction; otherwise create one. Default |
| REQUIRES_NEW | Suspend existing transaction and create a new one |
| SUPPORTS | Join if present; otherwise execute without transaction |
| NOT_SUPPORTED | Suspend existing transaction and execute without one |
| MANDATORY | Require an existing transaction; otherwise fail |
| NEVER | Fail if a transaction exists |
| NESTED | Nested transaction/savepoint where supported by transaction manager |

Important: `REQUIRES_NEW` can require an additional database connection while the outer transaction is suspended. Under load, this can contribute to pool exhaustion if designed carelessly.

### Isolation levels

| Level | Main guarantee / issue |
|---|---|
| READ_UNCOMMITTED | May permit dirty reads; database support varies |
| READ_COMMITTED | Prevents dirty reads; non-repeatable reads may occur |
| REPEATABLE_READ | Re-reading a row is stable under the database's semantics; phantom behavior varies |
| SERIALIZABLE | Strongest isolation; may reduce concurrency or cause retries |

The exact behavior depends on the database engine and its MVCC/locking implementation.

### Common anomalies

- Dirty read: reading another transaction's uncommitted change.
- Non-repeatable read: same row returns different committed values on repeated reads.
- Phantom read: repeated predicate query returns a different set of rows.
- Lost update: concurrent changes overwrite one another without adequate coordination.

### Transaction best practices

- Keep transaction boundaries around business operations.
- Avoid slow remote HTTP calls inside DB transactions.
- Use optimistic locking (`@Version`) for suitable concurrent update cases.
- Use pessimistic locking only when justified and understand lock contention.
- Keep transactions short.
- Ensure rollback rules match business requirements.

### Common interview traps

- `@Transactional` on private methods is not normally applied through Spring proxies.
- Self-invocation can bypass the proxy.
- A transaction does not automatically make a remote API call atomic with a database write.
- Catching an exception and not rethrowing it can prevent rollback unless rollback is explicitly marked.
- Read-only is generally a hint/optimization, not a universal guarantee that writes are impossible.

---

## 15. Hibernate caching and N+1 query problem — P2

### First-level cache

- Belongs to the EntityManager/persistence context.
- Enabled as part of normal JPA entity management.
- Scoped to the persistence context.
- Repeated lookup of the same entity identity in one context can reuse the managed instance.

### Second-level cache

- Optional cache shared across persistence contexts for a SessionFactory.
- Requires configuration and a supported cache provider.
- Can cache entity state and, depending on configuration, collections.
- Requires a clear invalidation/consistency strategy, especially when data is modified outside Hibernate.

### Query cache

Hibernate query caching is separate from entity caching. It stores query result information/identifiers and works with second-level cache configuration. It should be enabled only after understanding invalidation and data freshness requirements.

### N+1 problem

One query loads a list of N parent entities; then accessing a lazy child association can issue one additional query per parent. This results in 1 + N queries.

Ways to address it:
- JPQL fetch join.
- `@EntityGraph`.
- DTO projections.
- Hibernate batch fetching.
- Query the required data directly rather than navigating associations in a loop.

Do not blindly make every association EAGER; that can create oversized joins and new performance issues.

---

## 16. Spring Boot configuration, profiles and properties — P1

### Externalized configuration

Spring Boot supports configuration from sources such as:
- `application.properties` or `application.yml`.
- Profile-specific files such as `application-dev.yml`.
- Environment variables.
- JVM system properties.
- Command-line arguments.
- Config data imports and external configuration locations.

Higher-precedence sources can override lower-precedence values. Consult the Boot version's property-source precedence documentation when debugging an unexpected value.

### YAML example

```yaml
server:
  port: 8081

app:
  payment:
    timeout: 3s
    retry-count: 2
```

### `@Value` vs `@ConfigurationProperties`

`@Value` is convenient for injecting an individual property.

`@ConfigurationProperties` binds a group of related properties to a typed object and supports relaxed binding and validation. Prefer it for structured application configuration.

```java
@ConfigurationProperties(prefix = "app.payment")
@Validated
public record PaymentProperties(
    @NotNull Duration timeout,
    @Min(0) int retryCount
) {}
```

Register it using `@ConfigurationPropertiesScan` or `@EnableConfigurationProperties(PaymentProperties.class)`, as appropriate.

### Profiles

Profiles select environment-specific bean definitions or configuration:
- `application-dev.yml`
- `application-test.yml`
- `application-prod.yml`

Activate using `spring.profiles.active` or the deployment environment. Do not package production secrets into source control or bake environment-specific credentials into the JAR.

### Good practices

- Keep secrets in a secret manager or protected deployment configuration.
- Validate mandatory properties at startup.
- Use typed configuration objects.
- Document defaults and units.
- Avoid scattering literal values through business code.
- Be deliberate about profile activation and property precedence.

---

## 17. Externalized configuration and configuration refresh — P2

Externalized configuration separates environment-specific settings from application code and packaged artifacts.

### Common approaches

- Environment variables and mounted configuration files.
- Kubernetes ConfigMaps and Secrets.
- Cloud secret/configuration managers.
- Spring Cloud Config Server for centralized configuration in distributed systems.

### Spring Cloud Config (conceptual flow)

1. A Config Server reads configuration from a backing repository or supported source.
2. A client application requests configuration for its application name/profile/label.
3. The client loads the values into its Environment during startup.
4. A refresh mechanism can update eligible beans/properties, depending on setup.

### Refresh considerations

- Not every bean or property is automatically refreshable.
- Spring Cloud's `@RefreshScope` can recreate a bean when refresh is triggered.
- Refresh events and actuator refresh endpoints must be secured.
- Applications need a safe strategy for partial refresh, validation and rollback.
- Some settings require a restart (for example, changes that cannot be safely applied to already initialized infrastructure).

Do not assume that editing an external file automatically changes every running application instance. Define how changes are distributed, authenticated, applied and audited.

---

## 18. Actuator, health checks, liveness and readiness probes — P2

Spring Boot Actuator provides operational endpoints and integrations for monitoring and managing an application.

Common endpoints (when enabled/exposed and supported):
- `/actuator/health`
- `/actuator/info`
- `/actuator/metrics`
- `/actuator/prometheus` when the relevant registry is configured
- `/actuator/env` and configuration-related endpoints, which require careful access control

Do not expose all actuator endpoints publicly. Restrict sensitive endpoints using network controls and Spring Security.

### Liveness vs readiness

- **Liveness:** Is the application process healthy enough to continue, or should the orchestrator restart it?
- **Readiness:** Is the application ready to receive traffic?

A downstream database outage should not automatically make liveness fail; otherwise every pod may restart during a dependency outage, making recovery worse. Readiness may include dependency checks when the application cannot safely serve requests without those dependencies.

### Kubernetes probes

Kubernetes can use HTTP, TCP or exec probes. Configure initial delay, period, timeout and failure thresholds based on actual startup and recovery characteristics.

### Metrics

Actuator integrates with Micrometer. Metrics can include request counts, latency distributions, JVM memory, GC, thread pools and datasource pool statistics. Use percentiles/histograms and tags carefully; unbounded/high-cardinality labels can overload the metrics backend.

---

## 19. Logging, monitoring and distributed tracing — P1

### Logging

Common levels:
- TRACE: very detailed diagnostic events.
- DEBUG: detailed troubleshooting information.
- INFO: important application lifecycle/business events.
- WARN: unexpected but recoverable conditions.
- ERROR: failures requiring attention.

Use SLF4J as the logging facade and a supported backend such as Logback.

```java
private static final Logger log =
    LoggerFactory.getLogger(PaymentService.class);

log.info("Payment initiated paymentId={}", paymentId);
log.error("Payment processing failed paymentId={}", paymentId, ex);
```

Use parameterized logging. Do not log passwords, access tokens, card data, private keys or unnecessary personal information.

### Structured logging and correlation IDs

Structured JSON logs make fields searchable. Include stable fields such as:
- timestamp and log level.
- service name and environment.
- trace ID / span ID.
- correlation or request ID.
- operation and outcome.

Propagate correlation identifiers across service boundaries using a consistent mechanism. Avoid generating a new unrelated ID at every layer.

### Metrics vs logs vs traces

| Signal | Answers |
|---|---|
| Metrics | How much? How often? How slow? |
| Logs | What event or error occurred? |
| Traces | Which services/operations contributed to this request's latency or failure? |

### Distributed tracing

A trace represents an end-to-end request; spans represent individual operations. Context propagation carries trace information between services and messaging boundaries.

Modern Spring applications commonly use Micrometer Observation/Tracing and OpenTelemetry-compatible exporters/collectors. Exact instrumentation depends on the Boot version and dependencies. Do not assume the older Spring Cloud Sleuth setup is the default in current Spring Boot versions.

### Production investigation flow

1. Identify the affected endpoint, time window and impact.
2. Check request rate, error rate and latency (including p95/p99).
3. Find representative trace IDs.
4. Follow spans across services and database/messaging calls.
5. Correlate with structured logs.
6. Check JVM, GC, thread pool, connection pool and infrastructure metrics.
7. Form a hypothesis, test it and verify recovery.

---

## 20. Testing: JUnit 5, Mockito, MockMvc and integration tests — P1

### Testing layers

- Unit test: tests one class in isolation; no Spring context required.
- Slice test: loads a focused part of Spring, such as MVC or JPA.
- Integration test: verifies multiple components working together.
- End-to-end test: verifies the deployed application through its public interfaces.

### JUnit 5

Common annotations:
- `@Test`
- `@BeforeEach`, `@AfterEach`
- `@BeforeAll`, `@AfterAll`
- `@ParameterizedTest`
- `@ValueSource`, `@CsvSource`
- `@DisplayName`

### Mockito

```java
@ExtendWith(MockitoExtension.class)
class PaymentServiceTest {
    @Mock
    PaymentRepository repository;

    @InjectMocks
    PaymentService service;

    @Test
    void returnsPaymentWhenFound() {
        Payment payment = new Payment(/* test values */);
        when(repository.findById(10L)).thenReturn(Optional.of(payment));

        Payment result = service.get(10L);

        assertNotNull(result);
        verify(repository).findById(10L);
    }
}
```

- `@Mock`: creates a mock dependency.
- `@InjectMocks`: creates the test subject and injects mocks where possible.
- `when(...).thenReturn(...)`: stubs behavior.
- `verify(...)`: verifies interaction.
- `@Spy`: wraps a real object and allows selected methods to be stubbed/verified.

Be careful: stubbing a spy with `when(spy.method())` may call the real method during stubbing. `doReturn(...).when(spy).method()` avoids that in common cases. Prefer mocks for isolated unit tests and spies only when partial real behavior is intentional.

### Spring test annotations

| Annotation | Purpose |
|---|---|
| `@WebMvcTest` | MVC/controller slice |
| `@DataJpaTest` | JPA repository/entity slice |
| `@SpringBootTest` | Loads the broader application context |
| `@AutoConfigureMockMvc` | Configures MockMvc in a test context |
| `@MockBean` / `@MockitoBean` | Replaces a bean with a mock; availability/name depends on Spring Boot/Spring Framework version |

### MockMvc example

```java
@WebMvcTest(PaymentController.class)
class PaymentControllerTest {
    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    PaymentService service;

    @Test
    void returnsNotFoundWhenPaymentMissing() throws Exception {
        when(service.get(99L))
            .thenThrow(new ResourceNotFoundException("Payment"));

        mockMvc.perform(get("/api/v1/payments/99"))
            .andExpect(status().isNotFound());
    }
}
```

If using an older Spring Boot version, use the supported mock-bean annotation for that version.

### What should be tested?

- Success and failure paths.
- Input validation and error response format.
- Authorization rules.
- Repository query behavior.
- Transaction and persistence behavior.
- Message publishing/consumption boundaries.
- Retry, timeout and idempotency behavior.
- Integration with real infrastructure using containers where appropriate.

Avoid over-mocking the behavior that the test is meant to verify. Keep tests deterministic and independent.

---

## 21. Spring Boot performance tuning and connection pooling (HikariCP) — P2

### HikariCP

HikariCP is a JDBC connection pool commonly used by Spring Boot. It maintains reusable database connections so the application does not create a new physical connection for every request.

Important properties include:
- `maximumPoolSize`: maximum total connections in the pool.
- `minimumIdle`: target minimum idle connections; behavior depends on configuration.
- `connectionTimeout`: maximum time a caller waits to borrow a connection.
- `idleTimeout`: when an idle connection may be removed, subject to pool settings.
- `maxLifetime`: maximum connection lifetime before retirement.
- `keepaliveTime`: periodic keepalive for eligible idle connections.

### Pool sizing

A larger pool is not automatically faster. Too many concurrent database connections can increase database contention, CPU scheduling and memory usage.

Size the pool based on:
- Database capacity and workload.
- Query duration and concurrency.
- Number of application replicas.
- Other clients using the database.
- Measured pool wait time and database saturation.

Remember total potential connections = pool size per instance × number of instances (plus other consumers).

### Performance troubleshooting

Check:
- p95/p99 endpoint latency and throughput.
- Slow SQL and missing indexes.
- N+1 queries and oversized result sets.
- Connection acquisition wait and active/idle/pending pool counts.
- Thread pool saturation and blocked threads.
- GC pauses, allocation rate and heap pressure.
- Network calls and timeout/retry behavior.

### Practical improvements

- Add indexes based on query plans and workload.
- Use pagination and DTO projections.
- Avoid unnecessary entity graph loading.
- Set timeouts for DB and remote calls.
- Bound executors and queues.
- Cache only appropriate data with clear invalidation rules.
- Load test with production-like data and concurrency.

---

## 22. Scheduling, async processing and @Async — P2

### Scheduling

Enable scheduling with `@EnableScheduling` and define jobs using `@Scheduled`.

```java
@Configuration
@EnableScheduling
class SchedulingConfiguration {}

@Component
class ReconciliationJob {
    @Scheduled(cron = "0 0/15 * * * *")
    public void reconcile() {
        // Reconcile pending records.
    }
}
```

- `fixedRate`: schedule based on start times.
- `fixedDelay`: wait the configured delay after the previous execution completes.
- `initialDelay`: delay before first execution.
- `cron`: calendar-based schedule.

In a multi-instance deployment, each instance may execute the same scheduled method. Use distributed coordination/locking or a job platform when only one execution should occur.

### Asynchronous execution

Enable with `@EnableAsync`; annotate suitable methods with `@Async`.

```java
@Configuration
@EnableAsync
class AsyncConfiguration {
    @Bean
    Executor taskExecutor() {
        ThreadPoolTaskExecutor executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(5);
        executor.setMaxPoolSize(10);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("payment-async-");
        executor.initialize();
        return executor;
    }
}

@Service
class NotificationService {
    @Async
    public CompletableFuture<Void> sendEmail(String paymentId) {
        // Send email
        return CompletableFuture.completedFuture(null);
    }
}
```

### Important pitfalls

- Proxy-based `@Async` can be bypassed by self-invocation.
- Configure a bounded executor and rejection behavior.
- Handle exceptions; exceptions from void-returning async methods need an AsyncUncaughtExceptionHandler or other explicit handling.
- Do not assume request ThreadLocal/security context is automatically propagated to arbitrary executor threads.
- Async work is not automatically durable. Use a message broker or persistent job mechanism when work must survive process restarts.
- Return a Future/CompletableFuture when callers need result or failure observation.

---

## 23. Spring Batch fundamentals and architecture — P2

Spring Batch is designed for reliable, restartable batch processing of large volumes of data.

### Core concepts

- Job: a batch process.
- Step: an independent phase of a job.
- JobInstance: logical job identified by job name and identifying parameters.
- JobExecution: one attempt to execute a JobInstance.
- StepExecution: execution metadata for a step.
- JobRepository: stores job/step execution metadata.
- ItemReader: reads input items.
- ItemProcessor: transforms or validates items.
- ItemWriter: writes a chunk of items.

### Chunk-oriented processing

A typical chunk step:
1. Read items one at a time.
2. Process each item.
3. Collect up to the configured chunk size.
4. Write the chunk.
5. Commit the transaction.
6. Repeat until input is exhausted.

```java
@Bean
Step importPayments(
        JobRepository jobRepository,
        PlatformTransactionManager transactionManager,
        ItemReader<PaymentInput> reader,
        ItemProcessor<PaymentInput, Payment> processor,
        ItemWriter<Payment> writer) {

    return new StepBuilder("importPayments", jobRepository)
        .<PaymentInput, Payment>chunk(500, transactionManager)
        .reader(reader)
        .processor(processor)
        .writer(writer)
        .build();
}
```

The exact builder APIs vary by Spring Batch version; modern versions require the JobRepository and transaction manager in the step builder.

### Fault tolerance

Spring Batch supports configurable skip, retry and restart behavior. Decide which failures are retryable, which records can be skipped, and how failed records are reported. Ensure writes are idempotent or transactionally safe where retries can repeat work.

### When to use it

Use Spring Batch for scheduled imports/exports, reconciliation, bulk transformations and long-running restartable jobs. For continuous event-driven processing, a message broker and streaming/consumer design may be more suitable.

---

## 24. Caching with Spring Cache and Redis — P2

### Spring Cache abstraction

Spring provides a cache abstraction so business code can use annotations independently of a specific provider.

Enable caching with `@EnableCaching`.

```java
@Service
class CustomerService {
    @Cacheable(cacheNames = "customers", key = "#customerId")
    public CustomerDto getCustomer(long customerId) {
        return loadFromDatabase(customerId);
    }

    @CachePut(cacheNames = "customers", key = "#result.id")
    public CustomerDto updateCustomer(CustomerDto request) {
        return updateInDatabase(request);
    }

    @CacheEvict(cacheNames = "customers", key = "#customerId")
    public void deleteCustomer(long customerId) {
        deleteFromDatabase(customerId);
    }
}
```

- `@Cacheable`: returns cached value when present; otherwise executes method and stores result.
- `@CachePut`: always executes method and updates cache with result.
- `@CacheEvict`: removes cache entry.
- `@Caching`: groups multiple cache operations.

Proxy-based caching has the same self-invocation limitation as other proxy advice. Cache keys and values need stable serialization behavior when using a remote cache.

### Redis

Redis is an in-memory data store often used as a distributed cache. Multiple application instances can share cached data through the same Redis deployment.

### Cache design concerns

- TTL/expiration and stale data.
- Invalidation after writes.
- Cache stampede when many requests miss simultaneously.
- Cache penetration for repeated missing keys.
- Hot keys and uneven load.
- Serialization compatibility.
- Redis availability and timeout behavior.
- Memory limits and eviction policy.
- Sensitive data exposure.

Caching is an optimization, not the source of truth for critical business state unless the architecture explicitly makes it so.

---

## 25. Deployment, Docker and production troubleshooting — P1

### Executable JAR deployment

Spring Boot applications are commonly packaged as executable JARs and run with:

```bash
java -jar application.jar
```

Externalize configuration rather than rebuilding the artifact for each environment. Supply environment-specific settings through supported configuration sources.

### Dockerfile example

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/application.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

For production, use a maintained, appropriately patched base image, run as a non-root user, keep images small, scan dependencies/images and avoid copying secrets into image layers.

### Container considerations

- Configure CPU and memory requests/limits appropriately.
- Set JVM/container memory expectations; do not allocate the entire container limit to heap.
- Configure liveness and readiness probes.
- Handle graceful shutdown and in-flight requests.
- Emit logs to standard output/error for platform collection.
- Externalize secrets and environment configuration.
- Use immutable image tags/digests and a controlled rollout strategy.

### Graceful shutdown

On termination, the application should stop accepting new work, allow in-flight requests to complete within a configured window, and close resources. Coordinate the shutdown timeout with orchestrator termination grace periods and load-balancer deregistration.

### Production issue troubleshooting framework

**Scenario: API latency increased**
1. Confirm impact and compare p50/p95/p99 latency.
2. Check whether the issue affects one endpoint, one pod or all instances.
3. Inspect traces for slow database, broker or downstream spans.
4. Check slow SQL, indexes and N+1 behavior.
5. Check Hikari active/idle/pending connections and acquisition timeouts.
6. Check thread pool saturation, queue depth and blocked threads.
7. Inspect GC pauses, allocation rate, heap and CPU.
8. Check network latency, retries and timeout configuration.
9. Mitigate safely, then identify and verify the root cause.

**Scenario: application fails at startup**
- Inspect the first root-cause exception.
- Verify active profile and required properties.
- Check bean ambiguity/circular dependencies.
- Check database/broker connectivity and credentials.
- Check port availability and incompatible dependencies.
- Use the auto-configuration condition report.

**Scenario: duplicate processing**
- Identify whether the source is client retries, message redelivery, multiple schedulers or non-idempotent writes.
- Introduce idempotency keys or unique constraints.
- Use transactional state transitions and deduplication where appropriate.
- Understand at-least-once delivery and design consumers to be idempotent.

**Scenario: memory grows continuously**
- Compare heap usage after GC over time.
- Capture heap dump and inspect retained objects.
- Look for unbounded caches, collections, ThreadLocal leaks, listener registrations and large queues.
- Check direct/native memory separately from heap.
- Validate with load tests after the fix.

### Deployment checklist

- [ ] Externalized and validated configuration.
- [ ] Secrets kept outside source and image layers.
- [ ] Health, readiness and liveness configured correctly.
- [ ] Graceful shutdown enabled and tested.
- [ ] Resource limits and JVM sizing reviewed.
- [ ] Logs, metrics and traces available.
- [ ] Database migrations are controlled and backward-compatible.
- [ ] Timeouts, retries and circuit breakers are appropriate.
- [ ] Rollback strategy is documented.
- [ ] Security headers, TLS and access controls are reviewed.

---

# Interview revision: frequently asked questions

1. **What is IoC?** The container controls object creation and dependency wiring; DI is how dependencies are supplied.
2. **Why constructor injection?** Explicit required dependencies, final fields, easier unit testing and earlier detection of cycles.
3. **What is a Spring bean?** An object instantiated and managed by the Spring IoC container.
4. **Singleton vs prototype?** One instance per bean definition per container vs a new instance for each container request.
5. **What is auto-configuration?** Conditional configuration based on classpath, properties and existing beans.
6. **What does `@SpringBootApplication` combine?** Boot configuration, auto-configuration and component scanning.
7. **Filter vs interceptor vs AOP?** Servlet layer vs Spring MVC handler lifecycle vs Spring bean method advice.
8. **Authentication vs authorization?** Establish identity vs check permissions.
9. **401 vs 403?** Missing/invalid authentication vs insufficient permission.
10. **JWT vs OAuth2?** JWT is a token format; OAuth2 is an authorization framework.
11. **CORS vs CSRF?** Browser cross-origin access policy vs forged authenticated request protection.
12. **JPA vs Hibernate vs Spring Data JPA?** Specification vs ORM implementation vs repository abstraction.
13. **What is dirty checking?** Hibernate detects changes to managed entities and synchronizes them at flush.
14. **What causes N+1?** Loading a list then issuing additional queries for each accessed association.
15. **What does `@Transactional` do?** Applies transaction boundaries through transaction infrastructure, commonly via a proxy.
16. **Why might `@Transactional` not work on self-invocation?** The internal call bypasses the proxy.
17. **REQUIRED vs REQUIRES_NEW?** Join existing transaction or create a separate one while suspending the existing one.
18. **Liveness vs readiness?** Restart decision vs whether the instance should receive traffic.
19. **`@Mock` vs `@Spy`?** Mock simulates a collaborator; spy wraps a real object and supports partial stubbing.
20. **`@WebMvcTest` vs `@SpringBootTest`?** MVC slice vs broad application context.
21. **Why can a large Hikari pool hurt?** It can overload the database and increase contention rather than improve throughput.
22. **Is `@Async` durable?** No; in-memory executor work can be lost on process failure.
23. **When use Spring Batch?** Large, restartable, chunk-oriented or scheduled data processing.
24. **What is a cache stampede?** Many concurrent misses trigger the same expensive recomputation.
25. **How do you investigate high latency?** Correlate endpoint metrics, traces, logs, DB/pool metrics, thread pools and JVM telemetry.

# Final revision checklist

- [ ] Explain IoC, DI, bean lifecycle and scopes.
- [ ] Explain Boot auto-configuration and how to debug it.
- [ ] Build REST endpoints with validation and consistent errors.
- [ ] Explain filter/interceptor/AOP differences.
- [ ] Explain Security filter chain, JWT and OAuth2.
- [ ] Explain JPA entity states, relationships, fetch plans and dirty checking.
- [ ] Explain transaction propagation, isolation and proxy limitations.
- [ ] Explain profiles, configuration binding and refresh limitations.
- [ ] Explain Actuator, probes, metrics, logs and distributed traces.
- [ ] Write unit, slice and integration tests using JUnit and Mockito.
- [ ] Diagnose Hikari pool exhaustion and N+1 queries.
- [ ] Explain async execution, scheduling and Spring Batch.
- [ ] Explain cache invalidation and Redis failure considerations.
- [ ] Troubleshoot startup, latency, memory and duplicate-processing incidents.

## Version awareness

Spring Boot, Spring Framework, Spring Security, Spring Data and Spring Batch evolve independently. Confirm the APIs and configuration properties against the version used by the project. In particular, security configuration, test mock-bean annotations, Spring Batch builders, observability integrations and Java baseline requirements can differ between major versions.
