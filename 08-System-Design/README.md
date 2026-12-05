# System Design

## 1. A practical design sequence
1. Clarify functional and non-functional requirements.
2. Estimate traffic, storage, and throughput.
3. Define APIs and data model.
4. Draw high-level components and data flow.
5. Identify bottlenecks and failure modes.
6. Address security, observability, deployment, and scaling.
7. Explain trade-offs and alternatives.

## 2. Scalability
- Vertical scaling: larger machine.
- Horizontal scaling: more instances.
- Stateless services are easier to scale horizontally.
- Use load balancing, caching, partitioning, and asynchronous work where justified.

## 3. Caching
Define cache key, TTL, invalidation, maximum size, and behavior on cache miss. Common patterns: cache-aside, read-through, write-through, write-behind. Watch for stale data, cache stampedes, and hot keys.

## 4. Rate limiting
Token bucket allows bursts up to bucket capacity while enforcing an average refill rate. Leaky bucket smooths output. A distributed limiter needs shared coordination or a carefully designed approximation.

## 5. Messaging
Queues distribute work; pub/sub broadcasts events to subscribers. Design for at-least-once delivery, duplicate messages, retries, ordering requirements, and poison messages.

## 6. Availability and reliability
Use timeouts, retries with jitter, circuit breakers, bulkheads, health checks, graceful degradation, and tested recovery procedures. Avoid retry storms.

## 7. Common architecture diagrams
- Context diagram: system and external actors.
- Container/component diagram: services and major modules.
- Sequence diagram: time-ordered interactions.
- Deployment diagram: runtime nodes and network boundaries.
- Data-flow diagram: how data moves and is transformed.
