# Advanced Java

## 1. JVM memory areas
- **Heap:** Objects and arrays; shared across threads; garbage-collected.
- **Java stacks:** Per-thread frames, local variables, and method call state.
- **Metaspace:** Class metadata, allocated in native memory.
- **PC register:** Per-thread current bytecode instruction position.
- **Native method stack:** Supports native calls.

A Java memory leak usually means objects remain reachable even though the application no longer needs them.

## 2. Garbage collection
GC reclaims heap objects that are no longer reachable from GC roots. Common roots include thread stacks, static references, and JNI references.

Generational collectors exploit the observation that many objects die young. Choose and tune a collector using latency/throughput goals and measured GC logs, not assumptions.

## 3. Thread lifecycle
`NEW → RUNNABLE → BLOCKED / WAITING / TIMED_WAITING → TERMINATED`.

- `sleep()` pauses the current thread but does not release monitors.
- `wait()` releases the monitor and must be called while owning it.
- `join()` waits for another thread to finish.
- `interrupt()` is a cooperative cancellation signal; code should preserve or handle interruption.

## 4. Synchronization and visibility
- `synchronized` provides mutual exclusion and happens-before visibility.
- `volatile` provides visibility and ordering guarantees for reads/writes, but does not make compound operations such as `count++` atomic.
- `AtomicInteger` uses atomic operations such as compare-and-set.
- Locks such as `ReentrantLock` provide explicit lock/unlock and optional fairness/condition features.

## 5. ExecutorService
Use a thread pool to control concurrency and reuse threads.

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
try {
    Future<Integer> future = pool.submit(() -> 20 + 22);
    System.out.println(future.get());
} finally {
    pool.shutdown();
}
```

For production workloads, prefer explicitly configured `ThreadPoolExecutor` with a bounded queue and a deliberate rejection policy. An unbounded queue can cause memory growth under overload.

## 6. CompletableFuture
Compose asynchronous stages without manually managing every thread.

```java
CompletableFuture<String> result =
    CompletableFuture.supplyAsync(() -> loadUser())
        .thenApply(user -> user.toUpperCase())
        .exceptionally(ex -> "FALLBACK");
```

Use a dedicated executor for blocking I/O. Avoid blocking the common ForkJoinPool with long-running tasks.

## 7. Virtual threads (Java 21)
Virtual threads are lightweight threads managed by the JVM. They are useful for high-concurrency, mostly-blocking workloads. They do not make CPU-bound work faster and do not remove downstream limits such as database connection capacity.

## 8. Concurrent collections
- `ConcurrentHashMap`: Concurrent access with per-bin/operation coordination; no null keys or values.
- `CopyOnWriteArrayList`: Efficient reads, expensive writes; good for read-mostly small collections.
- `BlockingQueue`: Producer-consumer coordination with blocking `put`/`take`.

## 9. Deadlock
Deadlock requires a cycle of threads waiting for locks held by one another. Prevent it with consistent lock ordering, small critical sections, timeouts where suitable, and avoiding nested locks.

## Interview scenarios
**A pool has 10 threads and receives 100 tasks.** The first 10 may execute while remaining tasks queue or are rejected, depending on queue and policy. Size the pool based on CPU/I/O behavior and protect the system with bounded queues and backpressure.

**Why does `volatile int count; count++` lose updates?** Increment is read-modify-write, not one atomic operation. Use `AtomicInteger` or locking.

## Quick revision
- Visibility is not the same as atomicity.
- Always shut down executors gracefully.
- Bound queues to make overload explicit.
- Interruption is cooperative cancellation.
- Virtual threads help blocking concurrency, not CPU throughput.
