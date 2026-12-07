# Microservices Interview Handbook

Priority guide: **P1** = detailed concepts, design trade-offs, implementation guidance and interview scenarios; **P2** = moderate coverage and practical examples; **P3** = concise revision notes.

> Examples use Java/Spring Boot terminology. Align Spring Cloud, Kafka, Kubernetes and library versions with the versions used by the target project; APIs and defaults can vary by release.

## Contents
1. Monolithic vs Microservices Architecture — P2
2. Microservices Architecture Principles and Characteristics — P2
3. Service Decomposition: DDD and Bounded Contexts — P1
4. Synchronous vs Asynchronous Communication — P1
5. REST API Communication Between Services — P1
6. OpenFeign and WebClient — P2
7. API Gateway — P1
8. Service Discovery and Eureka — P2
9. Load Balancing — P2
10. Spring Cloud Config — P2
11. Resilience Patterns — P1
12. Resilience4j in Spring Boot — P2
13. Distributed Transactions and Saga — P1
14. Database per Service and Data Consistency — P1
15. Event-Driven Architecture and Messaging — P1
16. Apache Kafka — P1
17. RabbitMQ — P1
18. Delivery Guarantees, Idempotency and Duplicates — P1
19. Redis Distributed Caching — P2
20. Distributed Tracing and Correlation IDs — P1
21. Centralized Logging and Monitoring — P2
22. Microservices Security and JWT — P1
23. OAuth2 and Service-to-Service Security — P3
24. Docker and Containerization — P1
25. Kubernetes — P2
26. Deployment, Scaling and High Availability — P1
27. Microservices Testing — P2
28. Production Troubleshooting, Performance and System Design — P1

---

## 1. Monolithic vs Microservices Architecture (P2)

### Monolith
A monolith packages multiple business capabilities into one deployable application. Modules may be logically separated but usually share a runtime and release unit.

**Advantages:** simpler local development and deployment, in-process calls, easier ACID transactions, straightforward debugging at small scale.

**Disadvantages:** coupled releases, scaling the whole application for one hot module, larger regression surface, and potential architectural erosion as the codebase grows.

### Microservices
A system is split into independently deployable services aligned to business capabilities. Each service owns its logic and data and communicates through explicit contracts.

**Advantages:** independent deployment and scaling, team autonomy, fault isolation when designed correctly, and technology flexibility.

**Costs:** network latency and failures, distributed transactions, duplicated operational infrastructure, contract/version management, observability and security complexity.

| Dimension | Monolith | Microservices |
|---|---|---|
| Deployment | Usually one unit | Independent service deployments |
| Calls | Often in-process | Network or messaging |
| Data | Common database is common | Service-owned data is preferred |
| Scaling | Often whole application | Per-service |
| Operations | Simpler initially | Requires platform/observability maturity |

**Interview answer:** Microservices are not automatically better. I would start with a modular monolith unless independent scaling, deployment, team ownership or domain boundaries justify the distributed-system cost.

## 2. Microservices Architecture Principles and Characteristics (P2)

- **Business capability alignment:** services represent business responsibilities, not arbitrary technical layers.
- **Loose coupling, high cohesion:** keep related rules together and minimize cross-service knowledge.
- **Independent deployability:** a service can be released without coordinating every other service, subject to compatible contracts.
- **Data ownership:** one service is authoritative for its data; other services use APIs or events rather than directly updating its tables.
- **Failure isolation:** timeouts, bulkheads, circuit breakers and bounded queues prevent failures from spreading.
- **Automation:** CI/CD, infrastructure as code, automated tests and repeatable deployments.
- **Observability:** logs, metrics and traces are designed in from the start.
- **Evolutionary contracts:** backward-compatible APIs/events and planned deprecation.

A microservice should not be created merely because a table or entity exists. Too many tiny services increase network hops and operational overhead.

## 3. Service Decomposition: Domain-Driven Design and Bounded Contexts (P1)

### How to identify service boundaries
1. Understand business capabilities and end-to-end workflows.
2. Identify domain subdomains: core, supporting and generic.
3. Model the domain with domain experts and identify aggregates, entities and value objects.
4. Define **bounded contexts**: a boundary within which a domain model and its language have a consistent meaning.
5. Assign ownership of business rules and data to a service/team.
6. Identify interactions and consistency requirements between contexts.
7. Split gradually; avoid designing boundaries only from the current database schema.

**Example — banking platform**
- Customer Service: customer profile and KYC status.
- Account Service: account lifecycle and balances.
- Payment Service: payment initiation and state.
- Dispute Service: dispute workflow and evidence.
- Notification Service: email/SMS delivery.

A customer identifier may be shared as a stable reference, but Payment Service should not directly update Account Service tables.

### Good vs poor boundaries
- Good: Payment owns payment state and payment rules.
- Poor: one service per database table, such as PaymentHeaderService and PaymentLineService, when they change together and have no independent business meaning.
- Good: a bounded context may contain multiple internal modules and tables.
- Poor: one service for every CRUD operation.

### Context mapping
Contexts may integrate through customer/supplier relationships, published language, anti-corruption layers or events. An anti-corruption layer translates an external model into the local domain model so external concepts do not leak throughout the codebase.

**Interview answer:** I decompose around business capabilities and bounded contexts, then check data ownership, change frequency, team ownership, scaling needs and consistency boundaries. I avoid both oversized services and excessively fine-grained services.

## 4. Microservices Communication: Synchronous vs Asynchronous (P1)

### Synchronous
The caller sends a request and waits for a response, commonly REST/HTTP or gRPC.

**Flow:** API → Payment Service → Account Service → response.

Advantages: simple request-response semantics and immediate result. Disadvantages: runtime dependency, accumulated latency, and cascading failure risk.

### Asynchronous
A producer publishes a message/event to a broker; consumers process it independently.

**Flow:** Payment Service → broker/topic → Notification Service.

Advantages: temporal decoupling, buffering, independent processing and fan-out. Costs: eventual consistency, duplicate delivery, ordering considerations, retries and more complex debugging.

| Use case | Better fit |
|---|---|
| Fetch current customer profile | Synchronous query |
| Notify customer after payment | Asynchronous event |
| Validate a payment limit before accepting | Often synchronous, depending on business rules |
| Generate monthly statements | Asynchronous job/event |

**Important:** Events describe facts that have happened (PaymentCompleted); commands request work (SendNotification). Do not treat them as interchangeable.

Choose based on response-time needs, coupling, consistency and failure behavior—not simply because asynchronous sounds more scalable.

## 5. REST API Communication Between Services (P1)

### Design principles
- Use resource-oriented nouns: `/payments/{paymentId}`.
- Use HTTP methods correctly: GET read, POST create/action, PUT replace, PATCH partial update, DELETE remove.
- Return meaningful status codes: 200, 201 with Location, 202 for accepted asynchronous work, 204, 400, 401, 403, 404, 409, 422 where appropriate, 429, and 5xx.
- Validate input at the boundary and return a stable error schema.
- Add pagination, filtering, sorting and limits for collection endpoints.
- Set connection/read/overall deadlines; do not rely on infinite waits.
- Use TLS and service authentication; do not trust internal network traffic automatically.
- Version contracts deliberately and prefer additive, backward-compatible changes.
- Propagate trace context and avoid logging credentials or sensitive payloads.

### Spring Boot example
```java
@RestController
@RequestMapping("/api/payments")
class PaymentController {
    private final PaymentService service;

    PaymentController(PaymentService service) {
        this.service = service;
    }

    @PostMapping
    ResponseEntity<PaymentResponse> create(
            @Valid @RequestBody CreatePaymentRequest request) {
        PaymentResponse result = service.create(request);
        return ResponseEntity.status(HttpStatus.CREATED).body(result);
    }

    @GetMapping("/{id}")
    PaymentResponse get(@PathVariable UUID id) {
        return service.get(id);
    }
}
```

### Reliability considerations
A timeout does not prove the remote operation failed; the server may have completed the operation but the response was lost. For payment-like operations, use an idempotency key and queryable operation status to avoid duplicate business effects.

Do not make long chains of synchronous calls. If A calls B, B calls C and C calls D, latency and availability become dependent on every hop. Consider orchestration, events, aggregation, caching or a redesigned boundary.

## 6. Inter-Service Communication Using OpenFeign and WebClient (P2)

### OpenFeign
A declarative HTTP client: define an interface and map methods to HTTP endpoints. It reduces boilerplate and integrates with Spring Cloud patterns.

```java
@FeignClient(name = "customer-service")
interface CustomerClient {
    @GetMapping("/api/customers/{id}")
    CustomerDto getCustomer(@PathVariable UUID id);
}
```

Configure connect/read timeouts, error decoding, authentication propagation and resilience explicitly. A Feign client call is generally blocking.

### WebClient
A reactive, non-blocking HTTP client, useful when the application uses reactive pipelines or needs high concurrency without blocking request threads.

```java
Mono<CustomerDto> getCustomer(UUID id) {
    return webClient.get()
        .uri("/api/customers/{id}", id)
        .retrieve()
        .bodyToMono(CustomerDto.class);
}
```

Do not call `block()` in a reactive request path; it defeats non-blocking execution. WebClient can also be used for synchronous-style integration, but avoid mixing models carelessly.

**Comparison:** Feign is declarative and commonly blocking; WebClient is programmatic and supports reactive non-blocking flows. Choose based on the application's execution model and operational requirements.

## 7. API Gateway: Routing, Filters and Responsibilities (P1)

An API Gateway is the client-facing entry point that routes requests to backend services.

### Responsibilities
- Route requests based on path, host or headers.
- TLS termination and cross-cutting authentication integration.
- Rate limiting, quotas and request-size limits.
- CORS policy, request/response headers and correlation IDs.
- Load balancing and sometimes response aggregation.
- Metrics and access logging.

### Spring Cloud Gateway example
```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: payment-route
          uri: lb://PAYMENT-SERVICE
          predicates:
            - Path=/api/payments/**
          filters:
            - StripPrefix=1
```

Here `lb://` indicates routing through a load-balancer/service-discovery integration when configured.

### Gateway vs load balancer
A load balancer distributes traffic among instances of a service. An API Gateway is an application-layer entry point that can route to multiple services and apply policies.

### Design cautions
- Avoid putting domain/business logic in the gateway.
- Avoid a single gateway becoming an unscalable bottleneck or single point of failure; deploy multiple instances.
- Validate identity and authorization at the service boundary too, especially for sensitive operations.
- Use rate limits and timeouts; do not blindly retry non-idempotent writes.

## 8. Service Discovery and Registration: Eureka (P2)

Service discovery lets services find healthy instances without hardcoding hostnames and ports.

### Eureka flow
1. A service starts and registers its instance metadata with Eureka Server.
2. It sends periodic heartbeats.
3. The registry tracks instances and may remove instances considered unavailable.
4. A client or load-balancer integration obtains available instances and chooses one.
5. Clients use logical service names rather than fixed instance addresses.

### Typical Spring configuration
Eureka server uses `@EnableEurekaServer`; clients configure the registry URL and application name. Exact configuration keys depend on Spring Cloud release.

**Important:** Discovery is not health checking by itself. Heartbeats, health indicators, readiness, network partitions and registry caching all affect what a client sees. Avoid assuming registry state is perfectly current.

In Kubernetes, built-in Services and DNS often provide discovery, so a separate Eureka registry may not be necessary.

## 9. Load Balancing: Client-Side vs Server-Side (P2)

- **Client-side:** the client obtains a list of instances and selects one, often using Spring Cloud LoadBalancer.
- **Server-side:** the client sends traffic to a load balancer/reverse proxy, which selects a backend instance.

Common algorithms:
- Round robin: rotate through instances.
- Weighted round robin: distribute based on configured weights.
- Least connections: choose the instance with fewer active connections.
- Random: choose an instance randomly.
- Consistent hashing: useful where stable key-to-node mapping matters.

Consider health, zone awareness, connection reuse, uneven request cost and retries. Retries at multiple layers can multiply traffic and worsen an outage.

## 10. Centralized Configuration: Spring Cloud Config (P2)

Spring Cloud Config externalizes configuration so services can obtain environment-specific settings from a central source such as Git.

- Config Server reads and serves configuration.
- Config Client fetches configuration during startup or refresh, depending on setup.
- Profiles distinguish dev/test/prod settings.
- Secrets should be stored in a dedicated secret manager or secured mechanism, not committed as plaintext in Git.

Centralization improves consistency but creates an availability and security dependency. Define startup behavior if the config server is unavailable, secure access, audit changes and plan refresh/restart semantics. Not every property is safely refreshable at runtime.

## 11. Resilience Patterns: Retry, Circuit Breaker, Timeout and Bulkhead (P1)

### Timeout
Places an upper bound on waiting for a dependency. Configure connection, response and end-to-end deadlines. Propagate a deadline where possible so downstream work does not continue pointlessly after the caller has timed out.

### Retry
Retry only transient failures, with a small bounded attempt count, exponential backoff and jitter. Retry only when the operation is safe or protected by idempotency. Do not retry validation errors or permanent business failures.

### Circuit breaker
Stops calls to a dependency that is failing or too slow.

- **Closed:** requests pass through; failures are measured.
- **Open:** calls fail fast or use a fallback without calling the dependency.
- **Half-open:** a limited number of trial calls test recovery.

### Bulkhead
Isolates resources (thread pools, semaphores or concurrency limits) so a slow dependency cannot consume all application capacity.

### Rate limiter
Restricts request rate to protect a service or downstream dependency.

### Fallback
A controlled alternative response, such as cached/stale non-critical data or a clear unavailable response. A fallback must not silently invent success or hide a failed payment.

### Interview scenario
If a downstream payment-status API is slow:
1. Set a realistic timeout.
2. Limit concurrent calls with a bulkhead.
3. Open a circuit after configured failure/slow-call thresholds.
4. Retry only safe transient operations with backoff.
5. Return an explicit pending/temporarily unavailable result where business semantics permit.
6. Monitor latency, failure rate and circuit state.

A circuit breaker does not fix the dependency; it protects callers while the dependency recovers.

## 12. Resilience4j Implementation in Spring Boot (P2)

Resilience4j provides composable modules for circuit breaker, retry, rate limiter, bulkhead and time limiter. Configure thresholds and windows from measured traffic and service objectives.

Illustrative annotation usage (requires the appropriate Spring Boot integration and configuration):
```java
@CircuitBreaker(name = "customerService", fallbackMethod = "fallback")
@Retry(name = "customerService")
public CustomerDto getCustomer(UUID id) {
    return customerClient.getCustomer(id);
}

private CustomerDto fallback(UUID id, Throwable ex) {
    throw new CustomerUnavailableException("Customer service unavailable", ex);
}
```

Keep fallback signatures compatible with the original method plus an exception parameter. Annotation aspect ordering matters when combining retry and circuit breaker; verify the intended composition. Prefer explicit configuration for sliding window type/size, failure thresholds, wait duration in open state, permitted half-open calls, slow-call thresholds, retry count and backoff.

Do not use a fake empty DTO as a fallback if it could be mistaken for valid business data.

## 13. Distributed Transactions and Saga Pattern (P1)

A local database transaction cannot atomically commit changes across independent service databases without distributed coordination.

### Saga
A Saga is a sequence of local transactions. Each step commits locally and triggers the next step. If a later step fails, compensating business actions are executed for completed steps.

**Example — order/payment**
1. Order Service creates order as PENDING.
2. Inventory Service reserves stock.
3. Payment Service authorizes payment.
4. Order Service marks order CONFIRMED.

If payment fails, release the inventory reservation and mark the order FAILED. Compensation is not necessarily a literal rollback; it is a new business action and can itself fail or require retry/manual handling.

### Choreography vs orchestration
- **Choreography:** services react to events; fewer central coordinators, but the workflow can become hard to understand as event dependencies grow.
- **Orchestration:** a coordinator directs steps and tracks workflow state; clearer control, but the orchestrator must be designed for resilience and should not become a monolith.

Use an explicit state machine, correlation ID, timeout policy, retry strategy, compensation rules and operational visibility. Sagas provide eventual consistency, not one global ACID transaction.

## 14. Database per Service and Data Consistency (P1)

Each service owns its database/schema and is the only service allowed to write its authoritative data. Other services access it through an API or published event.

### Why
- Independent schema evolution and deployment.
- Clear ownership and reduced accidental coupling.
- Service-specific storage choices.

### Challenges
- Cross-service joins are unavailable; compose data through APIs, events, read models or a reporting store.
- Cross-service transactions become distributed workflows.
- Data is often eventually consistent.
- Duplicated read data requires update and reconciliation strategies.

### Consistency patterns
- **Strong consistency:** needed for certain invariants within one service/database transaction.
- **Eventual consistency:** replicas/read models converge after events are processed.
- **CQRS:** separate write model from read model when query needs differ; do not add it without a real need.
- **Outbox pattern:** write business data and an outgoing event record in the same local DB transaction; a publisher later sends the event.
- **CDC:** capture database changes from the transaction log and publish downstream, with careful schema and delivery management.

Never let one service directly update another service's tables merely to avoid an API call.

## 15. Event-Driven Architecture and Messaging (P1)

An event-driven system communicates through events that represent facts, such as `PaymentCompleted` or `CustomerAddressChanged`.

### Core components
- Producer publishes an event.
- Broker stores/routes it.
- Consumer subscribes and processes it.
- Schema/contract defines event structure and evolution.

### Benefits
Loose temporal coupling, buffering, fan-out, independent consumers and asynchronous workflows.

### Challenges
Eventual consistency, duplicate delivery, ordering, replay, poison messages, schema compatibility, observability and debugging.

### Event design
Include event ID, event type, event version, occurrence time, aggregate/business key and trace/correlation context. Avoid secrets and unnecessary personal data. Prefer immutable facts and backward-compatible schema evolution.

A command asks a receiver to do something; an event states something happened. Consumers should be idempotent because brokers and clients may redeliver.

## 16. Apache Kafka: Architecture, Producers, Consumers and Consumer Groups (P1)

### Architecture
- **Topic:** named stream of records.
- **Partition:** ordered append-only log; ordering is guaranteed within a partition.
- **Offset:** record position within a partition.
- **Broker:** Kafka server that stores partitions.
- **Producer:** publishes records; key determines partitioning when key-based partitioning is used.
- **Consumer:** reads records and tracks offsets.
- **Consumer group:** group members share partitions; within one group, a partition is assigned to at most one consumer at a time.

### Example
A Payment Service publishes `PaymentCompleted` to a topic. Notification and Ledger consumer groups independently process the event. Each group maintains its own offsets.

### Ordering and scaling
Ordering is per partition, not global across a topic. Use a stable key such as paymentId when events for the same payment must stay ordered. Maximum parallelism in a consumer group is bounded by the number of assigned partitions; extra consumers may remain idle.

### Offset handling
- Auto commit is convenient but can commit before business processing is complete depending on configuration.
- Manual commit after successful processing gives more control.
- If a consumer processes a record but crashes before committing, it may process the record again: design idempotently.
- Committing before processing risks losing work.

### Producer reliability
Configure acknowledgements, retries, idempotent producer support and appropriate replication/minimum in-sync replicas for the required durability. Kafka transactions can provide atomicity for Kafka read-process-write workflows within their supported scope; they do not automatically make an external database transaction atomic.

### Consumer reliability checklist
- Handle rebalances and graceful shutdown.
- Bound processing and in-flight work.
- Monitor consumer lag and processing time.
- Retry transient errors with a bounded policy.
- Route poison messages to a retry/DLT strategy with original metadata.
- Make side effects idempotent.

## 17. RabbitMQ: Exchanges, Queues, Routing Keys and Acknowledgements (P1)

RabbitMQ is a message broker built around exchanges, queues and bindings.

### Main components
- **Producer:** publishes a message to an exchange.
- **Exchange:** routes messages according to its type and bindings.
- **Queue:** stores messages for consumers.
- **Binding:** rule connecting an exchange to a queue.
- **Routing key:** message attribute used by exchange routing.
- **Consumer:** receives and processes messages.

### Exchange types
- **Direct:** exact routing-key match.
- **Fanout:** broadcasts to all bound queues; routing key is ignored.
- **Topic:** pattern matching, commonly `*` for one word and `#` for zero or more words.
- **Headers:** routes based on headers rather than routing key.

### Acknowledgements
- Manual ACK after successful processing tells the broker the message is handled.
- NACK/reject can requeue or discard/dead-letter depending on configuration.
- Auto-ack can lose a message if the consumer crashes after delivery but before processing completes.
- Requeue loops can overload a system; use delayed retries/backoff and dead-letter handling.

### Reliability
Use durable exchanges/queues and persistent messages where required, publisher confirms, manual consumer acknowledgements, bounded prefetch and idempotent consumers. Durability depends on queue type, replication and broker configuration; do not assume every queue setup has identical guarantees.

### Kafka vs RabbitMQ
Kafka is a partitioned durable event log suited to replay, high-throughput streams and independent consumer groups. RabbitMQ is a flexible message broker with exchange-based routing and work-queue patterns. Choose by delivery, routing, replay, ordering and operational requirements—not by a blanket claim that one is always faster.

## 18. Message Delivery Guarantees, Idempotency and Duplicate Handling (P1)

### Delivery semantics
- **At-most-once:** a message may be lost but is not redelivered by the chosen processing design.
- **At-least-once:** messages are retried until acknowledged/committed, so duplicates are possible.
- **Effectively-once business outcome:** achieved through idempotency and transactional boundaries; end-to-end exactly-once across arbitrary databases and services is not automatically guaranteed by a broker.

### Idempotent consumer pattern
1. Every event has a stable unique event ID.
2. Consumer stores processed IDs in an inbox/deduplication table with a unique constraint.
3. In one local DB transaction, insert the event ID and apply the business update.
4. If the ID already exists, skip the repeated effect.
5. Acknowledge/commit only after the local transaction succeeds.

Illustrative table:
```sql
CREATE TABLE processed_event (
  event_id VARCHAR(100) PRIMARY KEY,
  processed_at TIMESTAMP NOT NULL
);
```

Use a unique business request ID or idempotency key for externally retried payment requests. A check-then-insert without a database uniqueness guarantee is race-prone.

### Outbox pattern
Persist the business update and outgoing event in one local transaction. A separate publisher sends unsent outbox rows and marks them published. Publication may still duplicate after a crash, so consumers remain idempotent.

### Poison messages and retries
Classify transient vs permanent failures, cap retries, use exponential backoff, preserve original payload/headers and alert on DLT growth. Do not endlessly requeue a malformed message.

## 19. Distributed Caching with Redis (P2)

Redis is an in-memory data store commonly used for distributed caching, counters, rate limits, locks (with care), sessions and ephemeral data.

### Cache-aside
1. Application checks cache.
2. On hit, return cached value.
3. On miss, read database.
4. Populate cache with a TTL and return the result.

### Important concerns
- TTL and eviction policy.
- Cache invalidation on updates.
- Stale reads and acceptable consistency window.
- Cache stampede: many requests regenerate one expired key; use request coalescing, jittered TTL or controlled refresh.
- Cache penetration: repeated misses for nonexistent keys; consider short-lived negative caching.
- Key naming, serialization compatibility and memory limits.
- Redis outage behavior: bounded fallback to the database without overwhelming it.

Do not use cache as the sole source of truth for critical financial state unless the architecture explicitly provides the required durability and recovery semantics.

## 20. Distributed Tracing and Correlation IDs (P1)

A request may cross gateway, Payment, Account, Kafka and Notification services. Distributed tracing follows the operation across these boundaries.

- **Trace:** end-to-end operation.
- **Span:** one timed operation within a trace.
- **Trace ID:** identifies the overall trace.
- **Span ID:** identifies one operation.
- **Parent context:** connects spans into a tree.

Use standard W3C Trace Context propagation (for example, traceparent) across HTTP and supported messaging instrumentation. A correlation/business ID is useful for workflow lookup but is not a substitute for trace context.

### Spring ecosystem
Micrometer Observation and Micrometer Tracing integrate instrumentation with supported tracing bridges/exporters. OpenTelemetry is a common instrumentation and telemetry standard. Exact setup depends on Spring Boot version.

Trace outbound HTTP and messaging calls, include relevant attributes, and avoid sensitive payloads. Sampling controls volume; retain enough traces to investigate errors and latency.

## 21. Centralized Logging and Monitoring (P2)

### Logging
Collect structured logs centrally. Include timestamp, service, environment, severity, trace ID, span ID and business correlation ID where appropriate. Use consistent JSON fields and log meaningful state transitions.

Never log passwords, tokens, full card/account data or unnecessary personal information. Avoid logging entire request bodies by default.

### Metrics
Track:
- Request rate, error rate and latency percentiles (RED).
- CPU, memory, thread pools, connection pools and garbage collection (USE/resource signals).
- Kafka consumer lag, queue depth, retry count and DLT volume.
- Circuit breaker state and dependency latency.

### Monitoring
Dashboards show trends; alerts should be tied to actionable service-level objectives (SLOs), not every transient spike. Logs explain events, metrics show aggregate behavior, and traces show request paths.

## 22. Microservices Security: Authentication, Authorization and JWT (P1)

### Authentication vs authorization
- Authentication: who are you?
- Authorization: what are you allowed to do?

### JWT
A JSON Web Token commonly contains a header, claims payload and signature. A signed JWT is generally encoded, not encrypted; anyone holding it can read its claims unless encryption is separately used.

Validate signature, allowed algorithm, issuer, audience, expiry and not-before claims. Keep tokens short-lived and avoid sensitive claims. Plan key rotation and revocation/session strategy.

### Typical flow
1. User authenticates with an identity provider.
2. Client receives an access token.
3. Client sends it as a Bearer token to the gateway/API.
4. Resource server validates the token.
5. Authorization checks roles/scopes and resource ownership.

### Spring Security resource server
Configure the service as an OAuth2 resource server with JWT validation rather than writing custom token parsing. Apply method- or request-level authorization and validate tenant/resource ownership in business logic.

### Security principles
TLS everywhere, least privilege, secrets management, input validation, audit logs, rate limiting, dependency patching and defense in depth. Internal services must not blindly trust requests because they originate inside the network.

## 23. OAuth2 and Service-to-Service Security (P3)

OAuth 2.0 is an authorization framework. For machine-to-machine communication, the **Client Credentials** grant is commonly used: a service authenticates as a client and obtains an access token for an allowed scope.

Use short-lived tokens, narrowly scoped permissions, secure client authentication and TLS. OpenID Connect adds an identity layer on top of OAuth 2.0; OAuth access tokens and OIDC ID tokens serve different purposes.

## 24. Docker and Containerization of Microservices (P1)

A container packages an application and its runtime dependencies into an image. Containers share the host kernel and are not the same as virtual machines.

### Example Dockerfile
```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/payment-service.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

### Best practices
- Use a supported, minimal runtime base image and pin/scan dependencies.
- Use multi-stage builds so build tools are not shipped in the runtime image.
- Run as a non-root user.
- Keep secrets out of the image and source control; inject them securely at runtime.
- Use environment configuration, health checks and graceful shutdown.
- Set CPU/memory limits and JVM container-aware settings appropriately.
- Use immutable versioned image tags/digests and a trusted registry.

A container image should be reproducible and promoted between environments rather than rebuilt with different contents for each environment.

## 25. Kubernetes: Pods, Deployments, Services and ConfigMaps (P2)

- **Pod:** smallest deployable unit; contains one or more tightly coupled containers.
- **Deployment:** manages desired replicas and rolling updates for stateless workloads.
- **Service:** stable network endpoint/load-balances to selected Pods.
- **ConfigMap:** non-secret configuration data.
- **Secret:** sensitive configuration; protect with encryption/access controls and an appropriate secret-management strategy.
- **Ingress/Gateway:** exposes HTTP(S) routes into the cluster, depending on installed controller/gateway.
- **Namespace:** logical resource grouping.

### Probes
- **Startup probe:** gives slow-starting apps time to initialize.
- **Readiness probe:** controls whether a Pod receives traffic.
- **Liveness probe:** detects a stuck/unhealthy process and may trigger restart.

A readiness failure should normally remove the Pod from service endpoints; liveness should not fail merely because a downstream dependency is temporarily unavailable, or restarts may amplify an outage.

## 26. Microservices Deployment, Scaling and High Availability (P1)

### Deployment strategies
- Rolling: gradually replace old instances.
- Blue/green: switch traffic between two environments.
- Canary: expose a small percentage of traffic to a new version, then expand based on metrics.

Use backward-compatible API/event/database changes so old and new versions can coexist during rollout. Expand-contract database migration is a common safe approach.

### Scaling
- Horizontal scaling adds instances; vertical scaling adds resources to an instance.
- Stateless services are easier to scale horizontally.
- Use autoscaling signals such as CPU, memory, request rate or queue lag, with sensible minimum/maximum bounds.
- Account for database connection limits and downstream capacity; adding app replicas can overload the database.

### High availability
Run multiple instances across failure domains/zones, remove unhealthy instances from traffic, use replicated infrastructure where appropriate, back up and test restores, and define RTO/RPO. Avoid single points of failure in gateway, registry, broker, config and database tiers.

Graceful shutdown should stop accepting new work, finish or safely hand off in-flight work, and close resources.

## 27. Microservices Testing: Unit, Integration and Contract Testing (P2)

- **Unit tests:** test business logic in isolation; use Mockito for collaborators where useful.
- **Slice tests:** test focused Spring layers such as MVC.
- **Integration tests:** verify database, broker, HTTP client and framework wiring; Testcontainers can provide real dependencies in disposable containers.
- **Contract tests:** verify consumer/provider expectations so independent services can evolve safely.
- **End-to-end tests:** validate critical workflows across services; keep them focused because they are slower and more fragile.

Test failure paths: timeout, duplicate event, retry exhaustion, invalid message, authorization denial, downstream unavailable and schema compatibility. Avoid mocking every framework component in integration tests.

## 28. Production Troubleshooting, Performance and System Design (P1)

### A practical troubleshooting sequence
1. Clarify impact, affected users/endpoints, start time and recent deployments/config changes.
2. Check dashboards: request rate, error rate, p95/p99 latency, saturation and dependency metrics.
3. Follow trace IDs to locate the slow or failing hop.
4. Inspect structured logs and exceptions around the same trace/correlation ID.
5. Check thread pools, CPU, heap/GC, connection pools, database slow queries and lock contention.
6. For messaging, inspect consumer lag, queue depth, redelivery, partition assignment and DLT.
7. Mitigate safely: rollback, disable a feature, reduce traffic, scale within downstream capacity or isolate a dependency.
8. Verify recovery and document root cause, prevention and follow-up actions.

### Common production problems
- **High latency:** identify which span dominates; inspect N+1 queries, slow dependencies, pool exhaustion, GC pauses and serialization.
- **Connection pool exhaustion:** find leaks/long transactions/slow queries; do not blindly increase pool size beyond database capacity.
- **Kafka lag:** compare production and consumption rates, partitions, processing time, rebalance frequency and downstream bottlenecks.
- **Duplicate payment/event:** inspect retry/commit boundaries and enforce idempotency at the business transaction.
- **Cascading failure:** apply deadlines, bounded concurrency, circuit breakers and load shedding.
- **Memory growth:** inspect heap histograms/dumps, retained objects, caches, queues and ThreadLocal cleanup.
- **Deployment errors:** inspect readiness/startup probes, configuration, secrets, image version and database migration compatibility.

### System design checklist
For a design question, clarify functional requirements and scale, define APIs/events, draw service boundaries, assign data ownership, describe consistency and failure handling, secure service communication, explain observability/deployment, then discuss trade-offs and bottlenecks.

### Example: payment processing workflow
1. Client sends a payment request with an idempotency key.
2. Payment API authenticates and validates the request.
3. Payment Service persists PENDING state and an outbox event in one DB transaction.
4. Outbox publisher sends the event to Kafka.
5. Account/Ledger consumer processes idempotently and emits a result event.
6. Payment Service updates status from the result event.
7. Notification consumer sends an email asynchronously.
8. Tracing, metrics, retries and reconciliation make the workflow observable and recoverable.

Do not claim the whole workflow is one ACID transaction. Define timeout, compensation, duplicate handling, reconciliation and customer-visible pending status.

---

## High-value interview questions

1. When would you choose a modular monolith over microservices?
2. How do you identify a bounded context and service boundary?
3. What is the difference between a command and an event?
4. When should service communication be synchronous vs asynchronous?
5. What happens if a REST call times out but the remote service completed the operation?
6. Explain API Gateway vs service discovery vs load balancer.
7. Explain circuit breaker states and how they differ from retry.
8. How would you implement Saga for order, inventory and payment?
9. Why should each microservice own its database?
10. How do you maintain consistency without a distributed transaction?
11. Explain Kafka topic, partition, offset and consumer group.
12. What happens when a Kafka consumer processes a record but crashes before committing its offset?
13. How do RabbitMQ exchange types differ?
14. How do you prevent duplicate message processing?
15. Explain transactional outbox and inbox patterns.
16. How do you trace a request across multiple services?
17. How do you secure service-to-service communication?
18. How do readiness and liveness probes differ?
19. How would you investigate rising Kafka consumer lag?
20. How would you troubleshoot high p99 latency in production?

## Final revision checklist

- [ ] Explain service boundaries using a real business domain.
- [ ] Draw synchronous and asynchronous communication flows.
- [ ] Explain gateway, discovery and load balancing separately.
- [ ] Configure timeout, retry, circuit breaker and bulkhead safely.
- [ ] Draw a Saga and its compensating actions.
- [ ] Explain database-per-service, eventual consistency and outbox.
- [ ] Explain Kafka partitions, consumer groups, offsets and rebalances.
- [ ] Explain RabbitMQ exchanges, acknowledgements and dead lettering.
- [ ] Implement idempotent message handling.
- [ ] Explain trace context, logs, metrics and alerts.
- [ ] Explain JWT validation and service authentication.
- [ ] Build and deploy a Spring Boot container; explain Kubernetes probes.
- [ ] Troubleshoot latency, pool exhaustion, duplicate events and consumer lag.

## Java/Spring Boot version and design notes

- Spring Cloud release trains are aligned with particular Spring Boot generations; always check the official compatibility matrix before selecting dependencies.
- Prefer supported Spring Boot starters and managed dependency versions over manually mixing Spring Cloud versions.
- Treat configuration examples in this handbook as conceptual starting points; verify exact property names and APIs against the versions used by your application.
- Prefer explicit timeouts, bounded queues, controlled retries and idempotent side effects in production systems.
