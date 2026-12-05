# Low-Latency Java

## 1. Latency metrics
Measure p50, p90, p99, and p99.9—not only average latency. Tail latency reveals slow outliers that can dominate user experience and trading workflows.

## 2. Measure before optimizing
Use JFR, async-profiler, GC logs, thread dumps, and application metrics. Benchmark with realistic data and load; separate warm-up from measurement.

## 3. Reduce allocation and GC pressure
- Avoid unnecessary temporary objects in hot paths.
- Reuse buffers only when ownership and concurrency are clear.
- Prefer primitive data structures for large primitive-key/value workloads where profiling supports it.
- Do not pool objects blindly; pooling can increase contention and retention.

## 4. Concurrency choices
Use single-writer ownership or partitioned state to reduce lock contention where the domain allows it. Compare locks, atomics, and message-passing with measurements. Lock-free algorithms are complex and not automatically faster.

## 5. CPU and memory
Cache locality, false sharing, context switches, NUMA, and CPU scheduling affect latency. Keep hot data compact and avoid unnecessary cross-core sharing. Core pinning and kernel-bypass networking are specialized operational choices, not first-line optimizations.

## 6. Networking and Java NIO
NIO provides buffers, channels, and selectors for scalable non-blocking I/O. Non-blocking I/O helps manage many connections, but application code must still handle partial reads/writes, backpressure, and lifecycle correctly.

## 7. Numeric precision
`BigDecimal` provides decimal arithmetic but can be relatively expensive. In a measured hot path, scaled integers/fixed-point representations may be appropriate if scale, overflow, rounding, and regulatory precision are rigorously specified.

## 8. Market-data feed reliability
For UDP multicast systems, consider sequence numbers, gap detection, redundant feeds, recovery requests, and snapshot/replay mechanisms. UDP does not guarantee delivery or ordering.

## 9. Interview talking points
- Optimize p99, not just average.
- Avoid blocking critical event loops.
- Bound queues and apply backpressure.
- Minimize allocation only after profiling.
- Preserve correctness, ordering, and financial precision.
