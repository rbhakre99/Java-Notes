# Microservices

## 1. Microservices fundamentals
A microservice is an independently deployable service organized around a business capability. Services should own their data and communicate through well-defined contracts.

Benefits include independent deployment and scaling. Costs include network failure, distributed data consistency, observability, and operational complexity.

## 2. Communication
- **Synchronous:** REST/gRPC; simple request-response, but callers depend on availability and latency of callees.
- **Asynchronous:** Kafka/RabbitMQ; decouples producer and consumer, but introduces eventual consistency and delivery/retry concerns.

## 3. API Gateway
A gateway can centralize routing, TLS termination, authentication integration, rate limiting, and request aggregation. Avoid turning it into a large business-logic service.

## 4. Resilience patterns
- **Timeout:** Bound how long a caller waits.
- **Retry:** Retry transient failures with backoff and jitter; only retry safe/idempotent operations.
- **Circuit breaker:** Temporarily stop calls to a failing dependency; states are closed, open, and half-open.
- **Bulkhead:** Isolate resource pools so one dependency cannot exhaust all capacity.
- **Rate limiting:** Protect a service from excessive traffic.

## 5. Distributed transactions
Prefer local transactions plus an event-driven Saga for multi-service workflows. Sagas use steps and compensating actions; compensation is a business operation, not a magical rollback.

## 6. Idempotency
An operation is idempotent if repeating it has the same intended effect as performing it once. Use an idempotency key or unique business request ID, persist the result, and handle concurrent duplicates safely.

## 7. Service discovery and configuration
Services can discover instances through a registry or platform DNS. Externalize environment-specific configuration and protect secrets with a secret manager.

## 8. Observability
- **Logs:** Detailed events with correlation/trace IDs.
- **Metrics:** Counters, gauges, histograms, latency percentiles.
- **Traces:** End-to-end request path across services.

Use consistent trace context propagation and avoid logging secrets or sensitive personal data.

## 9. Kafka essentials
A topic is split into partitions. Ordering is guaranteed within a partition, not across the whole topic. Consumer group members divide partitions; at most one member in a group consumes a given partition at a time.

For reliable processing, design for retries and duplicate delivery, commit offsets only when processing is safely complete, and use idempotent consumers. A dead-letter topic is one option for messages that cannot be processed after policy-defined retries.

## Scenario: circuit breaker in a Kafka consumer
Pause or stop dispatching work to the failing downstream dependency while continuing to retain messages safely in Kafka. Do not commit offsets for records whose processing is incomplete. Control poll/heartbeat behavior, bound in-flight work, and resume after recovery. A DLT is for poison messages or exhausted retry policy, not a substitute for preserving temporarily blocked work.
