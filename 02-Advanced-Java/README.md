# Advanced Java

> **Priority guide:** P1 = detailed interview preparation; P2 = moderate coverage; P3 = concise revision.
>
> These notes focus on Java runtime internals, concurrency, performance and I/O. Core language fundamentals are covered in [Core Java](../01-Core-Java/README.md). Distributed systems, Kafka and low-latency trading technologies have separate sections in this repository.

## Topic roadmap

| # | Topic | Priority |
|---|---|---|
| 1 | JVM Architecture and Internals | P2 |
| 2 | Class Loading, Linking and Initialization | P2 |
| 3 | JVM Memory Model: Heap, Stack, Metaspace | P1 |
| 4 | Garbage Collection Algorithms and Collectors | P1 |
| 5 | Java Memory Model and Happens-Before | P1 |
| 6 | Multithreading Internals and Thread Coordination | P1 |
| 7 | Locks, Atomics, CAS and Lock-Free Concepts | P1 |
| 8 | ExecutorService, ThreadPoolExecutor and ForkJoinPool | P1 |
| 9 | CompletableFuture and Asynchronous Programming | P1 |
| 10 | Virtual Threads and Structured Concurrency | P1 |
| 11 | Concurrent Collections and Blocking Queues | P1 |
| 12 | ThreadLocal and InheritableThreadLocal | P2 |
| 13 | Deadlock, Livelock, Starvation and Race Conditions | P1 |
| 14 | JVM Performance Tuning and GC Analysis | P1 |
| 15 | JIT Compiler, JIT Optimizations and Escape Analysis | P1 |
| 16 | Reflection, Dynamic Proxies and Annotation Internals | P2 |
| 17 | Java I/O, NIO, Channels, Buffers and Selectors | P1 |
| 18 | Java Networking and Socket Programming | P2 |
| 19 | Serialization Internals and Custom Serialization | P2 |
| 20 | Java Agents, Instrumentation and Profiling | P3 |

---

## 1. JVM Architecture and Internals — P2

### What is the JVM?

The Java Virtual Machine is the runtime environment that loads, verifies and executes Java bytecode. It provides platform independence at the bytecode level: the same compiled class files can run on different operating systems when a compatible JVM implementation is available.

**Execution flow**

```text
.java source
    |
    v
Java compiler (javac)
    |
    v
.class bytecode
    |
    v
Class Loader
    |
    v
Bytecode Verifier / Linker
    |
    v
Runtime Data Areas
    |
    +---- Interpreter
    |
    +---- JIT Compiler ----> Native machine code
    |
    v
Operating System / CPU
```

### Main JVM components

1. **Class Loader Subsystem:** Finds and loads class definitions.
2. **Runtime Data Areas:** Heap, Java stacks, method-area metadata, PC registers and native method stacks.
3. **Execution Engine:** Executes bytecode through interpretation and JIT compilation.
4. **Garbage Collector:** Reclaims unreachable heap objects.
5. **JNI (Java Native Interface):** Allows Java code to interact with native libraries and code.

### Interpreter vs JIT compiler

- **Interpreter:** Executes bytecode instructions. It can start executing code quickly, but repeatedly interpreting hot code has overhead.
- **JIT (Just-In-Time) compiler:** Identifies frequently executed code and compiles it into native machine code. It can apply runtime optimizations using observed execution information.
- A JVM commonly uses both: interpretation initially and compilation of hot methods/loops as execution progresses.

### Frequently asked questions

**Is JVM platform independent?**

Java bytecode is platform independent; the JVM implementation is platform-specific. A Windows JVM and Linux JVM execute the same compatible bytecode using their respective native implementations.

**Is JVM responsible for garbage collection?**

Yes. The JVM manages object memory and its garbage collector reclaims eligible unreachable heap objects. Garbage collection does not guarantee immediate reclamation at the exact moment an object becomes unreachable.

**JDK vs JRE vs JVM?**

- JVM: Executes bytecode.
- JRE: Runtime components needed to run Java applications (conceptually JVM plus libraries and supporting files).
- JDK: Development kit containing tools such as the compiler and diagnostic utilities, along with runtime components. Modern Java distributions may package runtime and development components differently.

---

## 2. Class Loading, Linking and Initialization — P2

### Class loading phases

The lifecycle is commonly described in three broad stages: **Loading → Linking → Initialization**.

1. **Loading:** The class loader locates the class bytes and creates the JVM's runtime representation of the class.
2. **Linking:**
   - **Verification:** Checks that bytecode is structurally and semantically valid.
   - **Preparation:** Allocates class-level storage and assigns default values to static fields.
   - **Resolution:** Converts symbolic references into direct references; resolution may be lazy.
3. **Initialization:** Executes static field initializers and static initializer blocks in the order defined by the class.

### Class loader hierarchy

- **Bootstrap ClassLoader:** Loads core Java platform classes.
- **Platform ClassLoader:** Loads platform modules and classes.
- **Application ClassLoader:** Loads application classes from the class path/module path.
- **Custom ClassLoader:** Can load classes from custom locations or with custom policies.

Class loaders generally follow **parent delegation**: ask the parent first, then attempt to load locally. This avoids casually replacing core platform classes and helps maintain type safety. Frameworks and application servers sometimes use specialized delegation policies.

### Static initialization example

```java
class Config {
    static int value = 10;

    static {
        value += 5;
        System.out.println("static block: " + value);
    }
}

public class Main {
    public static void main(String[] args) {
        System.out.println(Config.value);
    }
}
```

Output:

```text
static block: 15
15
```

### Important interview points

- A class is initialized before its active use in situations defined by the Java Language Specification, such as creating an instance, invoking a declared static method, or reading/writing a non-constant static field.
- Compile-time constant variables may be inlined by the compiler and do not necessarily trigger initialization when read.
- Static initialization occurs once per class definition per defining class loader.
- Two classes with the same fully qualified name but different defining class loaders are different runtime types.
- Circular initialization can expose default values before a static field has been assigned.

**Common question: Can we load the same class twice?**

A class is identified at runtime by its binary name and defining class loader. Different defining class loaders can define separate classes with the same binary name.

---

## 3. JVM Memory Model: Heap, Stack, Metaspace — P1

> This section is about JVM runtime memory areas. Do not confuse it with the Java Memory Model (JMM), which defines visibility and ordering between threads and is covered in Topic 5.

### JVM runtime memory areas

```text
                 JVM PROCESS
+--------------------------------------------------+
| Heap (shared by threads)                         |
|  Objects, arrays, object fields                  |
|  Young generation / Old generation (collector-   |
|  dependent organization)                         |
+--------------------------------------------------+
| Metaspace (native memory)                        |
|  Class metadata, runtime constant-pool metadata  |
+--------------------------------------------------+
| Thread 1          Thread 2          Thread N     |
| +-------------+   +-------------+   +----------+ |
| | Java Stack  |   | Java Stack  |   | Stack    | |
| | Stack frames|   | Stack frames|   |          | |
| | PC register |   | PC register |   | PC       | |
| | Native stack|   | Native stack|   | Native   | |
| +-------------+   +-------------+   +----------+ |
+--------------------------------------------------+
```

### 1. Heap

- Stores objects and arrays created at runtime.
- Shared by application threads.
- Managed by the garbage collector.
- Instance fields are part of their containing objects; static fields belong to class-level runtime state, not to each object.
- Heap exhaustion commonly results in `OutOfMemoryError: Java heap space`.

Example:

```java
class Employee {
    String name;
}

public class Main {
    public static void main(String[] args) {
        Employee employee = new Employee();
        employee.name = "Asha";
    }
}
```

The `Employee` object is allocated on the heap. The local variable `employee` is a reference held in the executing method's frame; the referenced object is on the heap. JVM optimizations can change physical allocation details, so this is the conceptual model used for learning.

### 2. Java Stack

- Each platform thread has its own Java stack.
- Each method invocation creates a stack frame.
- A frame contains local variables, an operand stack, and bookkeeping for the method invocation and return.
- Frames are removed as methods return.
- Deep or infinite recursion can cause `StackOverflowError`.

```java
static void first() {
    int x = 10;
    second();
}

static void second() {
    int y = 20;
}
```

When `first()` calls `second()`, a new frame is pushed. When `second()` returns, its frame is popped.

### 3. Metaspace

- Stores class metadata such as class structure, method metadata and runtime constant-pool information.
- Uses native memory rather than the Java heap.
- Replaced PermGen starting in Java 8.
- Can grow as classes are loaded; class-loader leaks can prevent class unloading.
- Exhaustion may produce `OutOfMemoryError: Metaspace`.

### 4. PC Register and Native Method Stack

- **PC register:** Each JVM thread has a program-counter register tracking the current JVM instruction for the executing thread (with JVM-specification details for native execution).
- **Native method stack:** Supports execution of native methods, depending on JVM implementation.

### Stack vs Heap vs Metaspace

| Feature | Stack | Heap | Metaspace |
|---|---|---|---|
| Scope | Per thread | Shared | Shared runtime area |
| Stores | Frames, local variables, operand stacks | Objects and arrays | Class metadata |
| Lifecycle | Method/frame execution | Object reachability and GC | Class loading/unloading |
| Common error | StackOverflowError | Java heap space OOME | Metaspace OOME |

### What happens when an object is created?

1. The JVM evaluates the object-creation expression.
2. It ensures the class is initialized when required.
3. Memory is allocated for the object according to the JVM implementation.
4. Instance fields receive default values, then field initializers and constructor logic run in the required order.
5. A reference to the resulting object is returned.

### Memory-related errors

- `StackOverflowError`: A thread exhausts its stack, often because of uncontrolled recursion.
- `OutOfMemoryError: Java heap space`: The JVM cannot allocate a requested object in the heap.
- `OutOfMemoryError: Metaspace`: Metaspace cannot satisfy a metadata allocation.
- `OutOfMemoryError: unable to create native thread`: The process/OS cannot create another native thread or required native resources are exhausted.
- Direct-buffer allocation failures can occur outside the Java heap.

### Memory leak in Java

A Java memory leak occurs when objects are still reachable but are no longer useful to the application. GC cannot reclaim objects that remain reachable from GC roots.

Common causes:
- Static collections that continuously retain objects.
- Listeners/callbacks registered but never removed.
- Unbounded caches.
- Incorrect ThreadLocal usage in long-lived thread pools.
- Class-loader retention in application servers.

**How to investigate:** Compare heap dumps, inspect dominator trees and retained sizes, identify GC roots, and trace which references keep unexpected objects alive.

### Interview-ready answer

"The heap stores objects and is shared by threads. Each thread has its own Java stack containing method frames and local execution state. Metaspace stores class metadata in native memory. The PC register tracks a thread's current bytecode instruction. Heap memory is reclaimed by GC, while stack frames are released as method calls return."

---

## 4. Garbage Collection Algorithms and Collectors — P1

### What is garbage collection?

Garbage collection automatically reclaims memory occupied by objects that are no longer reachable from GC roots.

Typical GC roots include:
- References in active thread stacks.
- References from static fields of loaded classes.
- JNI references and other JVM-managed roots.

An object is eligible for collection when it is unreachable from all relevant roots. Eligibility does not mean it will be collected immediately.

### Core GC concepts

**1. Mark:** Identify objects reachable from GC roots.

**2. Sweep:** Reclaim memory occupied by unreachable objects.

**3. Compact:** Move surviving objects together to reduce fragmentation and make free memory more contiguous.

**4. Copying:** Copy live objects from one region/space to another, allowing the source region to be reclaimed.

Collectors combine these ideas differently.

### Generational hypothesis

Many applications create a large number of short-lived objects. Generational collectors exploit this behavior.

Conceptually:
- **Young generation:** New objects are allocated here in collectors that use this layout. Minor/young collections process young-generation regions.
- **Old generation:** Objects that survive enough collections may be promoted or moved here.
- Exact generation layout and collection terminology vary by collector. G1, for example, uses regions rather than one contiguous young/old layout.

### Stop-the-world pause

A stop-the-world (STW) pause is a period when application threads are paused to allow the JVM to perform certain operations safely. Some GC work can happen concurrently with application threads, but most collectors still have some pause phases.

Important metrics:
- Pause duration.
- Pause frequency.
- Allocation rate.
- Promotion rate.
- Concurrent GC CPU usage.
- Heap occupancy after collection.
- Throughput and tail latency.

### Major collector families

| Collector | Main characteristic | Typical consideration |
|---|---|---|
| Serial GC | Single-threaded collection | Small heaps/small applications |
| Parallel GC | Parallel collection, throughput-oriented | Throughput-focused workloads |
| G1 GC | Region-based, aims for predictable pause targets | General-purpose server applications |
| ZGC | Low-latency, highly concurrent collector | Large heaps and latency-sensitive workloads |
| Shenandoah | Concurrent compaction-oriented low-pause collector | Latency-sensitive workloads where supported |

Availability and defaults vary by JDK version, platform and distribution. Always verify the target runtime.

### G1 GC overview

- Divides the heap into equal-sized regions.
- Regions can belong to young or old generations dynamically.
- Performs young collections and mixed collections.
- Uses remembered sets to track cross-region references.
- Selects regions based partly on expected collection benefit and pause-time goals.
- A pause-time goal is a target, not a hard real-time guarantee.

### GC tuning principles

1. Measure before changing flags.
2. Understand allocation rate and live-set size.
3. Choose a collector based on latency and throughput requirements.
4. Avoid setting an unrealistically small pause target.
5. Check heap sizing and container memory limits.
6. Use GC logs and JFR to understand actual behavior.
7. Fix allocation pressure or retention problems before blindly increasing heap size.

### Useful commands and options

```bash
# Enable unified GC logging (modern JDKs)
-Xlog:gc*:file=gc.log:time,uptime,level,tags

# Heap sizing examples
-Xms2g
-Xmx2g

# Select G1 explicitly
-XX:+UseG1GC

# Print heap summary on supported JDKs
jcmd <pid> GC.heap_info
```

### Common interview questions

**Does System.gc() guarantee garbage collection?**

No. It requests that the JVM consider performing GC. The JVM may ignore or handle the request according to its implementation and configuration.

**Can we force an object to be garbage collected?**

No. We can remove references and make an object eligible for collection, but cannot guarantee when or whether a particular object will be collected.

**What is a memory leak if Java has GC?**

GC only reclaims unreachable objects. If an application unintentionally retains references to unused objects, they remain reachable and cannot be reclaimed.

**How do you reduce GC pressure?**

- Avoid unnecessary temporary object creation in hot paths.
- Reuse buffers only when it is safe and beneficial.
- Bound caches and queues.
- Avoid retaining large object graphs.
- Use appropriate data structures and primitive representations when profiling shows boxing/allocation is costly.
- Measure before introducing object pools; pooling can make modern JVM performance worse.

---

## 5. Java Memory Model and Happens-Before — P1

### What is the Java Memory Model?

The Java Memory Model (JMM) defines how threads interact through memory, including when writes made by one thread become visible to another and which instruction reorderings are permitted.

It provides rules for:
- Visibility.
- Atomicity guarantees.
- Ordering constraints.
- Synchronization between threads.

The JMM is not the same thing as JVM heap/stack memory areas.

### The visibility problem

```java
class Worker {
    boolean running = true;

    void stop() {
        running = false;
    }

    void work() {
        while (running) {
            // Work
        }
    }
}
```

Without proper synchronization, the worker thread is not guaranteed to observe the updated value promptly (or at all under the allowed execution model). Use a suitable synchronization mechanism.

### volatile

```java
class Worker {
    private volatile boolean running = true;

    void stop() {
        running = false;
    }

    void work() {
        while (running) {
            // Work
        }
    }
}
```

A volatile write happens-before a subsequent read of that same variable that observes it. This provides visibility and ordering guarantees.

**volatile does not make compound operations atomic.**

```java
volatile int count = 0;
count++; // Not atomic
```

Increment consists conceptually of read → add → write. Concurrent increments can overwrite one another.

### synchronized and happens-before

- Unlocking a monitor happens-before a subsequent lock of the same monitor.
- A synchronized block provides mutual exclusion and visibility for code using the same monitor.
- Exiting a synchronized block publishes changes made inside it to a thread that subsequently enters a synchronized block guarded by the same monitor.

```java
class Counter {
    private int count;

    synchronized void increment() {
        count++;
    }

    synchronized int getCount() {
        return count;
    }
}
```

### Important happens-before rules

1. **Program order:** Within one thread, each action happens-before subsequent actions in that thread according to the program-order rule.
2. **Monitor lock:** An unlock happens-before a subsequent lock on the same monitor.
3. **Volatile:** A write to a volatile field happens-before a subsequent read of that field.
4. **Thread start:** Calling `Thread.start()` happens-before actions in the started thread.
5. **Thread join:** All actions in a thread happen-before another thread successfully returns from joining it.
6. **Transitivity:** If A happens-before B and B happens-before C, then A happens-before C.

### Safe publication

Safe publication ensures another thread sees an object in a properly initialized state.

Common approaches:
- Publish through a volatile reference.
- Publish while holding a lock that readers also acquire.
- Store in a properly synchronized/concurrent collection.
- Use static initialization.
- Use immutable objects with correct construction and publication.

### final fields

The Java Memory Model gives special initialization-safety guarantees to properly constructed objects with final fields, provided the object does not escape during construction. This is not a substitute for safe publication of arbitrary mutable state.

### Interview scenario: Is volatile enough for a counter?

No. Volatile provides visibility and ordering but not atomic read-modify-write behavior. Use `AtomicInteger`, `LongAdder` for suitable high-contention statistics, or synchronization depending on the requirement.

---

## 6. Multithreading Internals and Thread Coordination — P1

### Process vs thread

- **Process:** An executing program with its own process-level resources and address space.
- **Thread:** An execution path within a process. Threads share process memory/resources but maintain their own execution state, such as stacks and program counters.

### Creating a thread

```java
Thread thread = new Thread(() ->
    System.out.println(Thread.currentThread().getName())
);
thread.start(); // Starts a new thread
```

Calling `run()` directly is an ordinary method call on the current thread; calling `start()` asks the JVM to start a new thread that invokes `run()`.

Prefer task submission to a managed executor in most application code.

### Thread states

Java's `Thread.State` values:

- `NEW`: Created but not started.
- `RUNNABLE`: Executing or eligible to execute; Java does not expose a separate RUNNING state.
- `BLOCKED`: Waiting to acquire an intrinsic monitor lock.
- `WAITING`: Waiting indefinitely for another thread's action.
- `TIMED_WAITING`: Waiting for a bounded time.
- `TERMINATED`: Execution completed.

### sleep vs wait vs join

| Method | Purpose | Releases monitor? |
|---|---|---|
| `Thread.sleep()` | Pause current thread for a time | No |
| `Object.wait()` | Wait for notification/condition while owning object's monitor | Yes, releases that monitor |
| `Thread.join()` | Wait for another thread to terminate | Not an object-monitor release operation |

`wait()`, `notify()` and `notifyAll()` must be called while owning the same object's monitor.

### wait/notify example

```java
class Signal {
    private boolean ready;

    synchronized void await() throws InterruptedException {
        while (!ready) {
            wait();
        }
        System.out.println("Proceed");
    }

    synchronized void signal() {
        ready = true;
        notifyAll();
    }
}
```

Always wait in a loop because of spurious wakeups and because the condition may no longer be true when the thread reacquires the monitor.

### interrupt

Interruption is a cooperative cancellation signal, not a forced thread kill.

```java
while (!Thread.currentThread().isInterrupted()) {
    try {
        doWork();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        break;
    }
}
```

Methods such as `sleep()`, `wait()` and `join()` can throw `InterruptedException`. When catching it, either propagate it or restore the interrupt status if the method cannot propagate it.

### Coordination utilities

- **CountDownLatch:** One or more threads wait until a count reaches zero. One-shot.
- **CyclicBarrier:** A fixed group of threads wait for one another at a common barrier; reusable.
- **Semaphore:** Controls concurrent access using permits.
- **Phaser:** Flexible multi-phase coordination.
- **Exchanger:** Allows two threads to exchange objects at a synchronization point.

### CountDownLatch example

```java
CountDownLatch latch = new CountDownLatch(2);

Runnable task = () -> {
    try {
        loadService();
    } finally {
        latch.countDown();
    }
};

new Thread(task).start();
new Thread(task).start();

latch.await();
System.out.println("Both services completed");
```

### Interview points

- More threads do not automatically mean better performance.
- CPU-bound tasks are commonly limited by available CPU cores.
- I/O-bound tasks spend time waiting and may benefit from greater concurrency, subject to downstream capacity.
- Thread creation has cost; pools or virtual threads may be appropriate depending on the workload.
- Shared mutable state requires a synchronization strategy.

---

## 7. Locks, Atomics, CAS and Lock-Free Concepts — P1

### Intrinsic locks: synchronized

Every Java object can act as a monitor.

```java
synchronized (lock) {
    // Critical section
}
```

- Mutual exclusion: only one thread at a time owns the monitor.
- Visibility: monitor unlock/lock establishes a happens-before relationship.
- Reentrant: a thread that already owns the monitor can acquire it again.
- Lock release is automatic when control exits the synchronized block, including by exception.

### ReentrantLock

```java
private final ReentrantLock lock = new ReentrantLock();

void update() {
    lock.lock();
    try {
        // Critical section
    } finally {
        lock.unlock();
    }
}
```

Useful features include:
- `tryLock()` for non-blocking or timed acquisition.
- Optional fairness policy.
- Interruptible lock acquisition.
- Multiple `Condition` objects for explicit wait sets.

Always unlock in a `finally` block.

### ReadWriteLock

A `ReentrantReadWriteLock` supports multiple concurrent readers or one writer. It is useful when reads are frequent and writes are relatively infrequent, but lock overhead and contention must be measured.

### StampedLock

Provides read, write and optimistic-read modes. Optimistic reads must be validated; it is not reentrant and should be used carefully.

### Atomic classes

Examples:
- `AtomicInteger`
- `AtomicLong`
- `AtomicBoolean`
- `AtomicReference<T>`
- `LongAdder`

```java
AtomicInteger count = new AtomicInteger();

count.incrementAndGet();
count.addAndGet(5);
int current = count.get();
```

Atomic classes provide thread-safe operations without requiring callers to write an explicit synchronized block.

### CAS (Compare-And-Set)

CAS conceptually performs:

1. Read the current value.
2. Compare it with an expected value.
3. If equal, replace it with the new value atomically.
4. Otherwise, report failure so the operation can retry or take another path.

```java
AtomicInteger value = new AtomicInteger(10);

boolean updated = value.compareAndSet(10, 20);
System.out.println(updated); // true
```

CAS is central to many lock-free algorithms and atomic utilities.

### CAS limitations

- **Contention:** Many threads repeatedly retrying CAS can waste CPU.
- **ABA problem:** A value changes A → B → A; a CAS checking only the current value may not detect the intermediate change.
- **Retry loops:** Lock-free algorithms may retry repeatedly under contention.
- **Memory ordering:** Correct algorithms must use the appropriate atomic memory semantics.

`AtomicStampedReference` can pair a reference with a stamp/version to help detect ABA-style changes.

### Lock-based vs lock-free

| Lock-based | Lock-free |
|---|---|
| Uses locks/monitors | Uses atomic primitives and algorithms |
| A paused lock owner can block others | System-wide progress can continue despite a delayed thread |
| Can be easier to reason about | Often harder to implement and prove correct |
| May be suitable under contention | Not automatically faster under contention |

- **Obstruction-free:** A thread can complete if it eventually runs alone.
- **Lock-free:** System-wide progress is guaranteed; some thread makes progress.
- **Wait-free:** Every participating thread completes in a bounded number of its own steps.

These are formal progress guarantees, not synonyms for "fast."

### AtomicInteger vs LongAdder

- Use `AtomicInteger` / `AtomicLong` when you need an exact atomic value for operations such as compare-and-set.
- Use `LongAdder` for highly contended statistical counters where frequent updates matter more than an immediately exact read during concurrent updates. Its `sum()` is not an atomic snapshot with respect to concurrent updates.

---

## 8. ExecutorService, ThreadPoolExecutor and ForkJoinPool — P1

### Why use a thread pool?

A pool reuses worker threads, controls concurrency, and separates task submission from task execution.

### ExecutorService

```java
ExecutorService executor = Executors.newFixedThreadPool(4);

try {
    Future<Integer> future = executor.submit(() -> 20 + 22);
    System.out.println(future.get());
} finally {
    executor.shutdown();
}
```

- `execute(Runnable)`: Submits a task without a returned result.
- `submit(...)`: Returns a `Future`.
- `shutdown()`: Stops accepting new tasks but allows submitted tasks to finish.
- `shutdownNow()`: Attempts to interrupt active tasks and returns tasks that never commenced; it is still cooperative.
- `awaitTermination(...)`: Waits for termination.

### ThreadPoolExecutor internals

Important constructor parameters:

```java
ThreadPoolExecutor(
    int corePoolSize,
    int maximumPoolSize,
    long keepAliveTime,
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,
    ThreadFactory threadFactory,
    RejectedExecutionHandler handler
);
```

**Task submission flow**

1. If running worker count is below core size, try to create a worker for the task.
2. Otherwise, try to enqueue the task.
3. If enqueueing fails and worker count is below maximum size, try to create another worker.
4. If neither is possible, invoke the rejection handler.

This is why queue choice changes pool behavior.

### Queue choices

- **Unbounded queue:** Tasks can accumulate without a practical bound. Maximum pool size generally does not help once tasks can always be queued; memory and latency can grow under overload.
- **Bounded queue:** Limits queued work and makes overload explicit.
- **SynchronousQueue:** Direct handoff; no task storage. If no worker can accept a task, the pool may grow or reject depending on configuration.

### Rejection policies

- `AbortPolicy`: Throws `RejectedExecutionException`.
- `CallerRunsPolicy`: Runs the task in the submitting thread unless the executor is shut down.
- `DiscardPolicy`: Silently discards the rejected task.
- `DiscardOldestPolicy`: Drops the oldest queued task and retries submission.

Choose a policy based on business semantics. Silent dropping is dangerous for important business operations.

### Configure a bounded pool

```java
int core = 4;
int max = 8;

ThreadPoolExecutor executor = new ThreadPoolExecutor(
    core,
    max,
    60,
    TimeUnit.SECONDS,
    new ArrayBlockingQueue<>(100),
    Executors.defaultThreadFactory(),
    new ThreadPoolExecutor.AbortPolicy()
);
```

Production configuration should also consider naming threads, metrics, shutdown, exception handling, task deadlines and downstream capacity.

### How many threads?

There is no universal formula.

- CPU-bound: begin around the number of available processors and benchmark.
- I/O-bound: concurrency can be higher because threads spend time waiting, but use measured service time, queueing, and downstream limits.
- Database-bound: the database connection pool may be the true concurrency limit.
- Never create unlimited concurrency simply because a pool can be made large.

### Scenario: 10 threads and 100 requests

If a pool has 10 active workers, up to 10 tasks can execute concurrently. The remaining tasks are queued, handled by additional workers, or rejected depending on the pool configuration and queue capacity. A bounded queue protects memory but requires a deliberate overload strategy.

### Future

A `Future` represents a result that may become available later. `get()` blocks until completion (or timeout), `cancel(true)` attempts interruption, and `isDone()` checks completion.

### ForkJoinPool and work stealing

ForkJoinPool is designed for tasks that can be divided into smaller subtasks.

- A worker maintains a deque of tasks.
- It processes its own tasks and may steal work from other workers.
- Work stealing helps balance uneven task sizes.
- `RecursiveTask<V>` returns a result; `RecursiveAction` does not.

```java
class SumTask extends RecursiveTask<Long> {
    private final long[] values;
    private final int start, end;

    SumTask(long[] values, int start, int end) {
        this.values = values;
        this.start = start;
        this.end = end;
    }

    protected Long compute() {
        if (end - start <= 1_000) {
            long sum = 0;
            for (int i = start; i < end; i++) sum += values[i];
            return sum;
        }

        int mid = (start + end) / 2;
        SumTask left = new SumTask(values, start, mid);
        SumTask right = new SumTask(values, mid, end);
        left.fork();
        return right.compute() + left.join();
    }
}
```

Avoid blocking I/O in the common ForkJoinPool unless you understand its compensation behavior. Use a dedicated executor for blocking work when appropriate.

---

## 9. CompletableFuture and Asynchronous Programming — P1

### What is CompletableFuture?

`CompletableFuture<T>` represents a future result and supports composing dependent asynchronous stages.

### Common methods

| Method | Purpose |
|---|---|
| `supplyAsync()` | Run a supplier asynchronously and produce a value |
| `runAsync()` | Run a task asynchronously without a result |
| `thenApply()` | Transform a completed result |
| `thenAccept()` | Consume a result without returning one |
| `thenRun()` | Run an action after completion without consuming the result |
| `thenCompose()` | Flatten/chains another asynchronous stage |
| `thenCombine()` | Combine two independent results |
| `allOf()` | Complete when all supplied futures complete |
| `anyOf()` | Complete when one supplied future completes |
| `exceptionally()` | Recover from an exceptional completion |
| `handle()` | Process either result or exception |
| `whenComplete()` | Observe completion without transforming the outcome |

### thenApply vs thenCompose

- `thenApply`: transforms T into U.
- `thenCompose`: transforms T into another `CompletionStage<U>` and flattens the nested stage.

```java
CompletableFuture<User> userFuture = loadUserAsync();

CompletableFuture<String> nameFuture =
    userFuture.thenApply(User::getName);

CompletableFuture<List<Order>> ordersFuture =
    userFuture.thenCompose(user -> loadOrdersAsync(user.getId()));
```

### thenCombine: independent tasks

```java
CompletableFuture<User> userFuture =
    CompletableFuture.supplyAsync(() -> loadUser());

CompletableFuture<List<Order>> ordersFuture =
    CompletableFuture.supplyAsync(() -> loadOrders());

CompletableFuture<String> result =
    userFuture.thenCombine(ordersFuture,
        (user, orders) -> user.getName() + " has " + orders.size() + " orders");
```

### allOf

`allOf()` returns a future that completes when all supplied futures complete. It does not directly return a list of their values; retrieve each result after completion.

```java
List<CompletableFuture<String>> futures = List.of(
    CompletableFuture.supplyAsync(() -> "A"),
    CompletableFuture.supplyAsync(() -> "B")
);

CompletableFuture<Void> all =
    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]));

CompletableFuture<List<String>> values =
    all.thenApply(ignored ->
        futures.stream().map(CompletableFuture::join).toList());
```

### Exception handling

```java
CompletableFuture<String> future =
    CompletableFuture.supplyAsync(() -> {
        throw new RuntimeException("Service unavailable");
    }).exceptionally(ex -> "Fallback");
```

- `exceptionally` maps an exceptional completion to a recovery value.
- `handle` can transform success or failure.
- `whenComplete` is useful for observation/logging; it does not normally turn a failure into success.

### Default executor vs custom executor

Async methods without an explicit executor commonly use the common ForkJoinPool. For blocking database or HTTP calls, use a dedicated executor or an appropriate virtual-thread strategy.

```java
ExecutorService ioPool = Executors.newFixedThreadPool(20);

CompletableFuture<User> user =
    CompletableFuture.supplyAsync(() -> userService.load(), ioPool);
```

### Common mistakes

- Calling `get()` or `join()` too early defeats asynchronous composition.
- Blocking the common pool with long-running I/O can starve unrelated tasks.
- Ignoring exceptional completion can hide failures.
- Creating an unbounded number of tasks can overload downstream services.
- A timeout on a future does not necessarily stop the underlying operation; cancellation and resource-level timeouts must be designed explicitly.

### Interview-ready explanation

"CompletableFuture lets us compose asynchronous tasks. I use thenApply for synchronous transformation, thenCompose when the next step itself returns a future, and thenCombine for independent tasks. I handle errors with exceptionally or handle, and use a dedicated executor for blocking I/O rather than starving the common ForkJoinPool."

---

## 10. Virtual Threads and Structured Concurrency — P1

### What are virtual threads?

Virtual threads are lightweight threads managed by the Java runtime. They allow applications to represent large numbers of concurrent tasks without requiring one operating-system thread per task.

They are especially useful for applications with many concurrent tasks that spend much of their time blocked on I/O.

### Platform thread vs virtual thread

| Platform thread | Virtual thread |
|---|---|
| Typically maps to an OS thread for its lifetime | Scheduled by the JVM onto carrier/platform threads |
| Higher per-thread resource cost | Much lower per-thread footprint |
| Good for CPU work and bounded worker pools | Good for high-concurrency blocking tasks |
| OS thread count limits concurrency | Supports very large numbers of concurrent tasks, within resource limits |

### Creating virtual threads

```java
Thread thread = Thread.ofVirtual().start(() -> {
    System.out.println("Running in a virtual thread");
});

thread.join();
```

Or use an executor:

```java
try (ExecutorService executor =
         Executors.newVirtualThreadPerTaskExecutor()) {

    Future<String> future = executor.submit(() -> callRemoteService());
    System.out.println(future.get());
}
```

The executor creates a virtual thread per submitted task; it is not a fixed-size virtual-thread pool.

### When to use virtual threads

Good fit:
- Many concurrent HTTP requests.
- Blocking database or network operations.
- Request-per-task programming models.
- Applications where thread-per-request code is simpler than callback chains.

Not a magic solution for:
- CPU-bound computation.
- Slow database queries.
- Limited database connection pools.
- Rate-limited external APIs.
- Unbounded task submission and memory growth.

Virtual threads reduce the cost of waiting; they do not increase the capacity of downstream systems.

### Pinning and synchronized blocks

A virtual thread is mounted on a carrier thread while executing. Certain operations can pin a virtual thread to its carrier, limiting scheduler flexibility. The exact pinning behavior and diagnostics are JDK-version dependent; newer JDK releases have improved monitor-related behavior. Check the target JDK's documentation rather than assuming all synchronized code pins.

Native calls and other runtime-specific situations may still affect carrier availability. Use JFR and current JDK diagnostics to investigate.

### Structured concurrency

Structured concurrency treats related concurrent tasks as one logical unit with a clear parent-child lifetime. It aims to make cancellation, failure handling and result collection easier to reason about.

Conceptual example (API availability and syntax depend on the JDK release; structured concurrency has been delivered as a preview API in multiple releases):

```java
// Illustrative pseudocode: exact StructuredTaskScope API
// depends on the JDK preview/finalization status.
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    var user = scope.fork(() -> findUser());
    var orders = scope.fork(() -> findOrders());

    scope.join();
    scope.throwIfFailed();

    return combine(user.get(), orders.get());
}
```

Benefits:
- Related tasks share a lexical lifetime.
- Failure can trigger cancellation of sibling tasks.
- Parent code waits for child tasks to finish.
- Easier reasoning about task ownership and cancellation.

**Interview distinction:** Virtual threads are a lightweight thread implementation. Structured concurrency is a way to organize and manage related concurrent tasks. They complement each other but solve different problems.

---

## 11. Concurrent Collections and Blocking Queues — P1

### Why concurrent collections?

Ordinary collections such as `HashMap` and `ArrayList` are not designed for unsynchronized concurrent mutation. Concurrent collections provide defined thread-safe operations and concurrency policies.

### ConcurrentHashMap

```java
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();

counts.put("Java", 1);
counts.merge("Java", 1, Integer::sum);
```

Important points:
- Supports concurrent retrieval and updates.
- Does not allow null keys or null values.
- Uses fine-grained coordination and CAS-based techniques rather than synchronizing the entire map for every operation.
- Iterators are weakly consistent: they can reflect some concurrent updates without throwing `ConcurrentModificationException`.
- Compound workflows should use atomic map methods such as `compute`, `computeIfAbsent` or `merge`, rather than separate get/put sequences.

### CopyOnWriteArrayList

- Every mutative operation creates a new underlying array.
- Iterators use a snapshot and do not reflect later changes.
- Reads and iteration are efficient.
- Writes are expensive and should be relatively rare.
- Useful for small, read-mostly listener registries.

### BlockingQueue

A `BlockingQueue` supports producer-consumer coordination.

Important methods:
- `put(e)`: Waits if the queue is full.
- `take()`: Waits if the queue is empty.
- `offer(e)`: Attempts insertion without waiting indefinitely.
- `poll()`: Attempts removal without waiting indefinitely.
- Timed `offer` / `poll`: Wait up to a specified duration.

### ArrayBlockingQueue vs LinkedBlockingQueue

| ArrayBlockingQueue | LinkedBlockingQueue |
|---|---|
| Array-backed | Node/linked structure |
| Fixed capacity | Can be bounded or effectively unbounded |
| Predictable fixed storage | Node allocation overhead |
| Uses a lock-based coordination design | Uses separate put/take locks in its implementation |

Always set a meaningful capacity for production queues unless unbounded buffering is explicitly safe.

### Producer-consumer example

```java
BlockingQueue<String> queue = new ArrayBlockingQueue<>(100);

Runnable producer = () -> {
    try {
        queue.put("payment-123");
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};

Runnable consumer = () -> {
    try {
        String message = queue.take();
        process(message);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
};
```

### Other concurrent collections

- `ConcurrentLinkedQueue`: Non-blocking concurrent FIFO queue.
- `ConcurrentSkipListMap`: Concurrent sorted map.
- `ConcurrentSkipListSet`: Concurrent sorted set.
- `PriorityBlockingQueue`: Blocking priority queue; logically unbounded, so it does not provide producer backpressure by capacity.
- `SynchronousQueue`: Direct handoff queue with no internal capacity.

### Interview question: How do you avoid lost updates in ConcurrentHashMap?

Use atomic compound methods:

```java
map.compute("A", (key, oldValue) ->
    oldValue == null ? 1 : oldValue + 1);
```

A separate `get()` followed by `put()` is not an atomic compound operation.

---

## 12. ThreadLocal and InheritableThreadLocal — P2

### ThreadLocal

A ThreadLocal gives each thread its own independently maintained value.

```ThreadLocal<Integer> local =
    ThreadLocal.withInitial(() -> 0);

local.set(10);
int value = local.get();
local.remove();
```

Common uses include request-scoped context, tracing identifiers and legacy APIs that rely on per-thread state.

### How it works

Each thread maintains its own ThreadLocal-associated values. The ThreadLocal object acts as a key used to access the current thread's value.

### ThreadLocal memory leak risk

Thread pools reuse long-lived threads. If a task stores a large object in a ThreadLocal and does not remove it, that value can remain associated with the worker thread after the request ends.

Best practice:

```java
try {
    context.set(requestContext);
    handleRequest();
} finally {
    context.remove();
}
```

### InheritableThreadLocal

A child thread can inherit an initial value from its parent thread. This is not automatically a safe context-propagation strategy for executor pools because worker threads may have been created earlier and reused for unrelated tasks.

**Interview point:** Use ThreadLocal carefully with pooled threads; always clean up request-specific values. For modern frameworks, prefer explicit context propagation mechanisms where available.

---

## 13. Deadlock, Livelock, Starvation and Race Conditions — P1

### Deadlock

Two or more threads wait forever for resources held by one another.

```text
Thread 1 holds Lock A and waits for Lock B
Thread 2 holds Lock B and waits for Lock A
```

### Four Coffman conditions

Deadlock requires all four conditions:
1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

Breaking any one condition can prevent this form of deadlock.

### Example

```java
Object lockA = new Object();
Object lockB = new Object();

// Thread 1
synchronized (lockA) {
    synchronized (lockB) {
        // Work
    }
}

// Thread 2 (opposite lock order)
synchronized (lockB) {
    synchronized (lockA) {
        // Work
    }
}
```

### Prevention

- Acquire locks in a consistent global order.
- Avoid nested locks where possible.
- Keep critical sections small.
- Use timed `tryLock` when appropriate.
- Avoid calling unknown/external code while holding locks.
- Inspect thread dumps when diagnosing a suspected deadlock.

### Livelock

Threads remain active and keep responding to one another, but the system makes no useful progress. Example: two workers repeatedly back off for each other in a synchronized retry policy.

Mitigation: randomized backoff, bounded retries, ownership rules and idempotent retry design.

### Starvation

A thread waits indefinitely or for an unreasonably long time because other threads continually get access to CPU or a resource first.

Mitigation: fair locks where suitable, bounded critical sections, balanced scheduling and avoiding priority misuse. Fairness may reduce throughput.

### Race condition

The result depends on the timing/interleaving of concurrent operations.

```java
class Counter {
    int count;

    void increment() {
        count++; // Race condition under concurrent calls
    }
}
```

Fix with synchronization, atomic operations, confinement or immutable state.

### How to diagnose

- Capture thread dumps using `jcmd <pid> Thread.print` or equivalent tools.
- Look for threads in BLOCKED/WAITING states and monitor ownership.
- Use Java Flight Recorder to inspect lock contention and thread activity.
- Reproduce with stress tests and concurrency-focused tests.
- Avoid relying on logs alone; timing changes can hide races.

### Interview distinction

| Problem | What happens |
|---|---|
| Deadlock | Threads are stuck waiting for each other's resources |
| Livelock | Threads are active but make no useful progress |
| Starvation | A thread cannot get a fair chance at a resource/CPU |
| Race condition | Outcome depends on timing/interleaving |

---

## 14. JVM Performance Tuning and GC Analysis — P1

### Performance tuning approach

Do not start by changing JVM flags. First establish a measurable baseline.

1. Define the performance objective: throughput, average latency, p95/p99 latency, startup time, CPU or memory.
2. Reproduce under representative load.
3. Measure CPU, heap, allocation, GC, thread contention, I/O and database behavior.
4. Identify the bottleneck.
5. Change one meaningful variable at a time.
6. Compare results under the same workload.

### Key metrics

- CPU utilization and saturation.
- Heap occupancy after GC.
- Allocation rate.
- GC pause duration and frequency.
- Thread count and blocked/waiting threads.
- Lock contention.
- Request throughput and p95/p99 latency.
- Connection-pool usage and queue depth.
- Native memory and direct-buffer usage.

### Useful JVM tools

| Tool | Purpose |
|---|---|
| `jcmd` | JVM diagnostic commands, heap info, thread dumps, JFR |
| `jstack` | Thread dump |
| `jmap` | Heap inspection/dump utilities (availability and recommended usage vary) |
| `jstat` | GC and class-loading statistics |
| `jfr` | Java Flight Recorder command-line tool |
| VisualVM / JDK Mission Control | Profiling and runtime analysis |

### Useful commands

```bash
# Find JVM processes
jcmd -l

# Thread dump
jcmd <pid> Thread.print

# Heap summary
jcmd <pid> GC.heap_info

# Heap dump (can pause or consume significant disk space)
jcmd <pid> GC.heap_dump /path/heap.hprof

# Start a JFR recording
jcmd <pid> JFR.start name=profile settings=profile duration=60s filename=profile.jfr
```

Check command support in the specific JDK. Heap dumps can be large and sensitive; store and share them securely.

### GC log analysis

Look for:
- Frequent young collections: may indicate high allocation rate.
- Long pauses: inspect collector phases, heap size, live set, humongous allocations and concurrent-cycle behavior.
- Old-generation occupancy increasing after collections: possible retention/leak or insufficient capacity.
- Full GC: investigate the trigger and why normal collection could not meet allocation needs.
- High GC CPU: collector overhead may be reducing application throughput.

### Heap dump analysis

Use tools such as Eclipse MAT or JDK Mission Control where appropriate:
- Find objects with large retained sizes.
- Inspect dominator tree.
- Trace paths to GC roots.
- Compare dumps over time.
- Identify static collections, caches, listeners or ThreadLocal values retaining objects.

### CPU profiling vs memory profiling

- **CPU profiling:** Finds hot methods and where CPU time is spent.
- **Allocation profiling:** Finds methods allocating the most objects/bytes.
- **Heap analysis:** Finds retained objects and memory leaks.
- **Lock profiling:** Finds contention and blocked execution.

### Interview scenario: API latency increases under load

A good investigation sequence:
1. Check p50/p95/p99 and throughput to establish scope.
2. Check CPU saturation and thread-pool queue/rejection metrics.
3. Inspect GC pauses and allocation rate.
4. Inspect thread dumps/JFR for lock contention or blocked I/O.
5. Check DB connection pool, slow queries and downstream latency.
6. Identify whether the bottleneck is CPU, memory, lock, network or dependency.
7. Fix the root cause and validate with load tests.

**Important:** Increasing heap, thread count or pool size without identifying the bottleneck can make latency worse.

---

## 15. JIT Compiler, JIT Optimizations and Escape Analysis — P1

### What is JIT?

The Just-In-Time compiler compiles frequently executed bytecode into native machine code while the application runs. The JVM gathers runtime profiling information and can optimize code based on observed behavior.

### Tiered compilation

Modern HotSpot JVMs commonly use tiered compilation:
- Interpreter starts executing bytecode and gathers profiling information.
- Compilers compile code at different optimization levels.
- Hot methods can receive more aggressive optimization.
- If runtime assumptions become invalid, the JVM can deoptimize and return to less optimized execution.

Exact compilation tiers and policies are JVM implementation details.

### Common JIT optimizations

**1. Method inlining**

A method call may be replaced by the method body when the JIT determines inlining is beneficial.

**2. Dead-code elimination**

Code whose result cannot affect observable behavior may be removed.

**3. Loop optimizations**

The JIT may optimize loops, including range-check elimination and loop transformations where legal.

**4. Constant folding**

Expressions with known constant values can be evaluated at compile time or during optimization.

**5. Devirtualization**

If runtime profiling shows a call target is predictable, the JIT may optimize a virtual call based on that information, with guards/deoptimization where needed.

### Escape analysis

Escape analysis determines whether an object reference escapes a method or thread.

If an object does not escape, the JIT may optimize away its allocation or apply other optimizations.

### Scalar replacement

An object that does not need to exist as a materialized object may be represented as separate scalar values in optimized code.

### Important correction: Does escape analysis always allocate objects on the stack?

No. Java does not guarantee stack allocation of ordinary objects. Escape analysis enables optimizations such as scalar replacement and lock elimination; actual behavior depends on the JVM and optimization context.

### Lock elimination

If the JIT proves that an object's monitor is not observable by other threads, it may remove unnecessary synchronization.

### Interview answer

"The JIT identifies hot code and compiles it to native machine code using runtime profiling. It can inline methods, eliminate dead code, fold constants and optimize virtual calls. Escape analysis identifies objects that do not escape, enabling optimizations such as scalar replacement and lock elimination. These are runtime optimizations, not Java language guarantees."

---

## 16. Reflection, Dynamic Proxies and Annotation Internals — P2

### Reflection

Reflection allows inspection and interaction with classes, fields, constructors and methods at runtime.

```java
Class<?> clazz = Employee.class;

for (var method : clazz.getDeclaredMethods()) {
    System.out.println(method.getName());
}
```

Use cases:
- Dependency injection frameworks.
- Object mappers and serializers.
- Test frameworks.
- Framework/plugin discovery.
- Runtime metadata inspection.

Trade-offs:
- Can reduce compile-time type safety.
- May have performance and maintainability costs.
- Strong module encapsulation can restrict access to non-public members.
- Deep reflection should not be used casually.

### Dynamic proxies

The JDK dynamic proxy API creates a proxy implementing one or more interfaces. Method calls are routed to an `InvocationHandler`.

```java
interface PaymentService {
    void pay();
}

class PaymentHandler implements InvocationHandler {
    private final PaymentService target;

    PaymentHandler(PaymentService target) {
        this.target = target;
    }

    public Object invoke(Object proxy, Method method, Object[] args)
            throws Throwable {
        System.out.println("Before method");
        try {
            return method.invoke(target, args);
        } finally {
            System.out.println("After method");
        }
    }
}
```

Spring AOP commonly uses JDK dynamic proxies for interface-based proxies and class-based proxies where appropriate. Self-invocation can bypass proxy-based advice because the call does not pass through the proxy.

### Annotations

Annotations attach metadata to program elements.

Retention policies:
- `SOURCE`: Discarded by the compiler.
- `CLASS`: Stored in class files; not necessarily available through runtime reflection.
- `RUNTIME`: Available through runtime reflection.

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Audited {
}
```

An annotation declaration defines metadata; a framework or application must inspect/process it for behavior to occur.

---

## 17. Java I/O, NIO, Channels, Buffers and Selectors — P1

### Traditional I/O

The `java.io` package provides stream-oriented I/O.

- `InputStream` / `OutputStream`: Byte streams.
- `Reader` / `Writer`: Character streams.
- `BufferedInputStream`, `BufferedReader`: Buffering to reduce underlying I/O calls.
- `FileInputStream`, `FileOutputStream`: File byte streams.

### Byte stream vs character stream

- Byte streams process raw bytes and are appropriate for binary data.
- Character streams process text using a character encoding.

### NIO

Java NIO provides buffers, channels and selectors.

- **Buffer:** Holds data to be read or written.
- **Channel:** Connection to an entity capable of I/O, such as a file or socket.
- **Selector:** Allows one thread to monitor multiple selectable channels.

### Buffer lifecycle

A buffer has:
- `capacity`: Total storage size.
- `position`: Current read/write position.
- `limit`: Boundary for reading/writing.

Typical write-to-read flow:

```java
ByteBuffer buffer = ByteBuffer.allocate(1024);

buffer.put("Hello".getBytes(StandardCharsets.UTF_8));
buffer.flip(); // Switch from writing to reading

while (buffer.hasRemaining()) {
    System.out.print((char) buffer.get());
}

buffer.clear(); // Prepare for writing again
```

- `flip()`: Sets limit to current position and resets position to zero.
- `clear()`: Resets position and limit for writing; it does not erase bytes.
- `rewind()`: Resets position to zero while keeping the limit.
- `compact()`: Preserves unread data and prepares remaining space for writing.

### Channel example

```java
try (FileChannel channel = FileChannel.open(
        Path.of("input.txt"), StandardOpenOption.READ)) {

    ByteBuffer buffer = ByteBuffer.allocate(1024);

    while (channel.read(buffer) != -1) {
        buffer.flip();

        while (buffer.hasRemaining()) {
            System.out.print((char) buffer.get());
        }

        buffer.clear();
    }
}
```

### Blocking vs non-blocking I/O

- **Blocking I/O:** A thread waits for an I/O operation to complete.
- **Non-blocking I/O:** An operation returns without waiting for the entire operation to complete; the caller can check readiness or continue other work.
- **Selector-based I/O:** One thread can manage readiness events for multiple selectable channels.

### Selector conceptual flow

```text
ServerSocketChannel
       |
Configure non-blocking
       |
Register with Selector (OP_ACCEPT)
       |
Selector.select()
       |
Process selected key
       |
Accept client / read / write
```

### Direct vs heap ByteBuffer

- Heap buffer uses JVM heap memory.
- Direct buffer uses memory outside the normal Java heap and may reduce copying for certain native I/O operations.
- Direct buffers have allocation/deallocation costs and native-memory limits; they are not automatically faster for every workload.

### Interview questions

**Is NIO always non-blocking?** No. NIO includes blocking and non-blocking APIs. Selectors are used with selectable channels configured as non-blocking.

**Why use a Selector?** It lets a small number of threads monitor many channels, which can be useful for high-concurrency network servers.

**What is zero-copy?** A family of techniques that reduce data copying between user space, kernel space and devices. It is not guaranteed merely by using NIO; the exact API, OS and data path matter.

---

## 18. Java Networking and Socket Programming — P2

### Socket basics

A socket is an endpoint for network communication.

- **ServerSocket / ServerSocketChannel:** Accept incoming TCP connections.
- **Socket / SocketChannel:** Communicate with a remote endpoint.
- **TCP:** Connection-oriented, reliable, ordered byte stream.
- **UDP:** Datagram-based, connectionless transport without TCP's delivery/order guarantees.

### Simple TCP server

```java
try (ServerSocket server = new ServerSocket(8080)) {
    while (true) {
        try (Socket client = server.accept();
             BufferedReader in = new BufferedReader(
                 new InputStreamReader(client.getInputStream()));
             PrintWriter out = new PrintWriter(
                 client.getOutputStream(), true)) {

            String request = in.readLine();
            out.println("Received: " + request);
        }
    }
}
```

This is a simple illustrative server; production servers need concurrency, framing, validation, timeouts, resource limits and error handling.

### TCP vs UDP

| TCP | UDP |
|---|---|
| Reliable ordered byte stream | Datagrams; delivery/order not guaranteed |
| Connection-oriented | Connectionless transport |
| Retransmission and flow/congestion control | Application handles reliability if needed |
| Suitable for many request/response services | Useful for latency-sensitive or multicast use cases |

### Important networking concepts

- **DNS:** Resolves host names to addresses.
- **Port:** Identifies an application endpoint on a host.
- **Socket timeout:** Bounds waiting for certain operations; use connect/read timeouts appropriately.
- **Backpressure:** Prevents a fast producer from overwhelming a slower consumer.
- **Framing:** TCP is a byte stream; applications need a protocol to determine message boundaries.
- **TLS:** Adds encryption and authentication to a transport connection.

### Interview point

TCP preserves byte order but does not preserve application message boundaries. A single read may return part of a message or multiple messages. Use length-prefixing, delimiters or another explicit framing protocol.

---

## 19. Serialization Internals and Custom Serialization — P2

### What is serialization?

Serialization converts an object's state into a representation that can be stored or transmitted. Deserialization reconstructs an object from that representation.

Java native serialization uses `Serializable` and `ObjectOutputStream` / `ObjectInputStream`.

```java
class Employee implements Serializable {
    private static final long serialVersionUID = 1L;

    private String name;
    private transient String password;
}
```

### transient

A transient instance field is excluded from the default Java serialization mechanism. During ordinary deserialization, it receives its default value unless custom logic restores it.

Static fields are not serialized as part of an object's instance state.

### serialVersionUID

A version identifier used by Java serialization to check compatibility between the serialized form and the local class definition.

If a compatible UID is not available, deserialization may fail with `InvalidClassException`.

### Custom serialization hooks

- `writeObject(ObjectOutputStream)`
- `readObject(ObjectInputStream)`
- `writeReplace()`
- `readResolve()`

These hooks allow customization of the serialized representation and reconstructed object.

### Security warning

Do not deserialize untrusted native Java serialization data. Deserialization can invoke gadget chains and lead to serious security vulnerabilities. Prefer safer formats such as JSON or Protocol Buffers with strict validation and allow-lists where appropriate.

### Interview point

`Serializable` is a marker interface. It signals that Java's serialization mechanism can serialize instances, subject to class fields, object graph constraints and serialization rules.

---

## 20. Java Agents, Instrumentation and Profiling — P3

### Java Agent

A Java agent can participate in JVM startup or attach to a running JVM (subject to runtime and permissions) to inspect or transform class bytecode.

Common entry methods:
- `premain()`: Agent loaded at JVM startup.
- `agentmain()`: Agent attached to a running JVM.

### Instrumentation API

The `java.lang.instrument` package provides instrumentation capabilities, including class-file transformers and retransformation/redefinition where supported.

Use cases:
- APM agents.
- Monitoring and tracing.
- Profilers.
- Bytecode-based framework enhancements.

### Profiling

- CPU profiler: Finds hot methods.
- Allocation profiler: Finds allocation-heavy code.
- Lock profiler: Finds synchronization contention.
- JFR: Low-overhead event recording for JVM/application diagnostics when configured appropriately.

**Interview answer:** "Java agents use the Instrumentation API to observe or transform bytecode, commonly for monitoring, profiling and APM. I would use established tools such as JFR and JDK Mission Control before writing a custom agent."

---

# Advanced Java Interview Revision

## Frequently asked scenario questions

### 1. Why is volatile not enough for count++?

Because increment is a read-modify-write operation. Volatile provides visibility and ordering but not atomicity for the compound operation. Use AtomicInteger or synchronization.

### 2. How do you prevent a thread pool from exhausting memory?

Use a bounded queue, sensible concurrency limits, rejection/backpressure, timeouts and monitoring. An unbounded queue can grow indefinitely when producers outpace consumers.

### 3. When would you choose virtual threads over a fixed thread pool?

For large numbers of mostly-blocking concurrent tasks where thread-per-task code is useful. For CPU-bound work, limit parallelism according to available CPU capacity.

### 4. How do you investigate high GC?

Inspect GC logs and JFR; measure allocation rate, live set, pause duration, promotion and heap occupancy. Then inspect heap dumps if retention/leak is suspected.

### 5. How do you troubleshoot deadlock?

Capture a thread dump, inspect monitor ownership and wait chains, identify circular lock acquisition, then fix lock ordering or reduce nested locking.

### 6. How do you improve CompletableFuture performance?

Compose stages instead of blocking; use a dedicated executor for blocking work; limit concurrency; apply timeouts; and handle failures explicitly.

### 7. ConcurrentHashMap vs synchronized HashMap?

ConcurrentHashMap is designed for concurrent access and supports concurrent operations with finer-grained coordination. A synchronized wrapper serializes access through a common lock. Choose based on required semantics and measured contention.

### 8. What is the difference between heap memory and native memory?

Heap is the JVM-managed object allocation area. Native memory includes resources outside the Java heap, such as Metaspace, direct buffers, native libraries, thread stacks and JVM internals.

### 9. Why can a Java application run out of memory even when heap usage is low?

The process can exhaust native memory, direct buffers, thread stacks, metaspace, file descriptors or OS/container limits. Check process RSS, native memory tracking, thread count and direct-buffer usage.

### 10. What is the difference between deadlock and starvation?

Deadlock is a circular waiting dependency in which involved threads cannot progress. Starvation occurs when a thread is continually denied CPU or resource access while other threads continue to progress.

---

## Quick revision checklist

- [ ] Explain JVM architecture and bytecode execution.
- [ ] Explain class loading, linking and initialization.
- [ ] Differentiate heap, stack, metaspace and native memory.
- [ ] Explain GC roots, reachability, collectors and pause metrics.
- [ ] Explain JMM, happens-before, volatile and safe publication.
- [ ] Explain thread lifecycle, wait/notify, join and interruption.
- [ ] Compare synchronized, ReentrantLock, read-write locks and atomics.
- [ ] Explain CAS, ABA, lock-free and wait-free.
- [ ] Explain ThreadPoolExecutor task submission and rejection.
- [ ] Compare ExecutorService and ForkJoinPool.
- [ ] Explain thenApply vs thenCompose vs thenCombine.
- [ ] Explain virtual threads and structured concurrency.
- [ ] Compare ConcurrentHashMap, CopyOnWriteArrayList and BlockingQueue.
- [ ] Explain ThreadLocal cleanup and thread-pool risks.
- [ ] Identify deadlock, livelock, starvation and race conditions.
- [ ] Read GC logs, thread dumps, heap dumps and JFR recordings.
- [ ] Explain JIT, inlining and escape analysis.
- [ ] Explain NIO buffers, channels, selectors and non-blocking I/O.
- [ ] Explain TCP framing, socket timeouts and UDP trade-offs.
- [ ] Explain serialization risks, agents and instrumentation.

---

**Version note:** Java APIs and JVM implementation details evolve. Validate preview APIs (especially structured concurrency), collector availability, flags and diagnostic commands against the exact JDK used by the application.
