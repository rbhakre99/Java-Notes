# Core Java

## 1. Java Fundamentals — JDK, JRE, JVM and Execution Flow

**Priority: P2 — Moderate depth**

### 1.1 What is Java?

Java is a high-level, class-based, object-oriented programming language. Java source code is compiled into bytecode, which can run on any platform that provides a compatible JVM.

Important characteristics:

| Characteristic | Explanation |
|---|---|
| Platform independent | The same bytecode can run on compatible JVM implementations on different operating systems. |
| Object-oriented | Supports encapsulation, inheritance, abstraction and polymorphism. |
| Strongly typed | Variables have declared types and type rules are checked by the compiler and runtime. |
| Multithreaded | Provides language and library support for concurrent execution. |
| Automatic memory management | Garbage collection reclaims memory occupied by unreachable objects. |
| Robust | Type checking, exception handling and runtime checks help prevent many common errors. |
| Portable | Java defines consistent language and runtime behavior across platforms. |

**Interview question: Why is Java platform independent?**

Java source code is compiled into platform-independent bytecode rather than directly into machine code for one operating system. Each platform has a compatible JVM implementation that can execute that bytecode.

This is commonly summarized as **Write Once, Run Anywhere (WORA)**.

Important distinction: Java bytecode is platform-independent, but the JVM implementation itself is platform-specific because it interacts with the operating system and hardware.

### 1.2 Explain JDK, JRE and JVM

These three terms describe different parts of the Java development and runtime environment.

#### JDK — Java Development Kit

The JDK is used to develop, compile, debug, package and run Java applications.

It provides tools such as:
- `javac`: Java compiler.
- `java`: Application launcher.
- `javadoc`: Documentation generator.
- `jar`: Tool for creating and managing JAR files.
- Debugging and diagnostic tools such as `jdb`, `jcmd`, `jstack` and `jmap` (availability varies by distribution/version).

#### JRE — Java Runtime Environment

Conceptually, the JRE provides the components required to run Java applications:
- JVM.
- Java class libraries.
- Supporting runtime files.

It does not provide the full development toolchain, such as the Java compiler.

**Modern Java clarification:** The JDK/JRE/JVM relationship is often shown as a conceptual hierarchy. Since Java 11, Oracle no longer provides a separate traditional JRE download in the same way as older releases. Many modern JDK distributions provide the runtime as part of the JDK; custom runtime images can also be created using tools such as `jlink`.

#### JVM — Java Virtual Machine

The JVM is the abstract machine/runtime that loads and executes Java bytecode.

Its responsibilities include:
- Loading class definitions.
- Verifying and linking classes.
- Managing runtime memory.
- Executing bytecode.
- Managing threads and synchronization.
- Garbage collection.
- Runtime compilation and optimization through the JIT compiler.

#### JDK vs JRE vs JVM

| Feature | JDK | JRE (conceptual) | JVM |
|---|---|---|---|
| Main purpose | Develop and run applications | Run applications | Execute bytecode |
| Java compiler | Included | Not included | Not included |
| Runtime libraries | Included | Included | Uses runtime classes |
| Bytecode execution | Through JVM | Through JVM | Yes |
| Development tools | Yes | No | No |

**Interview question: Can we run a Java program without JDK?**

Yes. Compilation requires a JDK compiler, but an already compiled Java application can run using a suitable Java runtime.

**Interview question: Can we run Java without JVM?**

A conventional Java bytecode application needs a compatible JVM or another runtime capable of executing that bytecode. Native-image technologies can compile Java applications ahead of time into native executables, which changes the runtime model.

### 1.3 Explain the complete Java execution flow

Consider this program:

```java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
```

**Step 1 — Write source code**

Save the program as `Hello.java`.

**Step 2 — Compile the source**

```bash
javac Hello.java
```

The compiler checks the source and generates `Hello.class`, containing JVM bytecode.

**Step 3 — Launch the application**

```bash
java Hello
```

The Java launcher starts the JVM and asks it to load the application class.

**Step 4 — Class loading**

The class loader locates and loads the required class definitions into the JVM.

**Step 5 — Linking**

Linking consists of:
1. **Verification:** Checks that the bytecode is structurally valid and follows JVM safety rules.
2. **Preparation:** Creates static fields and assigns their default values.
3. **Resolution:** Converts symbolic references into direct references as required. Resolution may be lazy.

**Step 6 — Initialization**

The JVM executes static field initializers and static initialization blocks in textual order, subject to class initialization rules.

**Step 7 — Execution**

The JVM execution engine interprets bytecode and may compile frequently executed code into native machine code using the Just-In-Time (JIT) compiler.

Execution flow at a glance:

```text
Hello.java
    |
    v
Java compiler (javac)
    |
    v
Hello.class (bytecode)
    |
    v
Class loading
    |
    v
Linking
(verification, preparation, resolution)
    |
    v
Class initialization
    |
    v
JVM execution engine
(interpreter + JIT compiler)
    |
    v
Operating system / hardware
```

### 1.4 What is a class loader?

A class loader loads Java class definitions into the JVM when they are needed.

The main built-in class loaders in modern Java are:

| Class loader | Responsibility |
|---|---|
| Bootstrap | Loads core platform classes. |
| Platform | Loads platform classes and libraries. |
| Application/System | Loads application classes from the class path or module path. |

**What is parent delegation?**

With the standard delegation model, a class loader generally asks its parent to load a class before attempting to load it itself. If the parent cannot find the class, the child loader may try.

Benefits:
- Avoids unnecessary duplicate loading of core platform classes.
- Helps prevent application classes from replacing core Java classes.
- Maintains a consistent view of platform classes.

Custom class loaders can implement different loading policies when an application has a specific requirement, such as plugin isolation.

### 1.5 What is JIT compilation?

JIT stands for **Just-In-Time** compilation.

The JVM can initially interpret bytecode. While the application runs, it gathers execution information and identifies frequently executed code (hot code). The JIT compiler can compile that code into native machine instructions and apply runtime optimizations.

| Interpreter | JIT compiler |
|---|---|
| Executes bytecode instructions | Compiles selected bytecode into native machine code |
| Can begin execution quickly | Compilation itself has a cost |
| Repeated interpretation has execution overhead | Hot compiled code can run more efficiently |
| Does not need to compile a method first | Uses runtime profiling and optimization opportunities |

The JVM can de-optimize compiled code if assumptions made during optimization are no longer valid.

**Interview question: Is Java compiled or interpreted?**

Both. The Java compiler first compiles source code into bytecode. At runtime, the JVM interprets bytecode and may JIT-compile frequently executed code into native machine instructions.

### 1.6 Important follow-up interview questions

**Q1. Is JVM platform independent?**

No. JVM implementations are platform-specific. The bytecode is portable, while each operating system needs a compatible JVM implementation.

**Q2. What is bytecode?**

Bytecode is the intermediate instruction format generated by the Java compiler. It is stored in class files and executed by a JVM.

**Q3. What is the difference between `javac` and `java`?**

- `javac` compiles Java source files into class files.
- `java` launches the JVM to run an application.

**Q4. What happens if the class file is missing when we run `java Hello`?**

The JVM cannot load the requested class and reports a class-loading error, commonly `ClassNotFoundException` in APIs that explicitly load classes or `NoClassDefFoundError` in certain runtime linkage situations. The exact error depends on how the class is being loaded and when it is missing.

**Q5. What is the role of the main method?**

For a conventional Java application launch, the launcher looks for the entry-point method:

```java
public static void main(String[] args)
```

- `public`: The launcher can access it.
- `static`: It can be invoked without creating an instance.
- `void`: It does not return a value to the launcher.
- `String[] args`: Receives command-line arguments.

Modern Java releases also support additional main-method forms in certain source-file and instance-main launch modes, but the signature above remains the standard interview answer.

**Q6. What is the difference between compile-time and runtime?**

- Compile-time: The compiler parses and checks source code and generates bytecode.
- Runtime: The JVM loads classes, links and initializes them, and executes the application.

**Q7. Does JVM execute only Java code?**

No. JVM bytecode can be produced by other JVM languages as well, such as Kotlin and Scala. The JVM executes compatible bytecode, not only code written in Java.

**Q8. What is the difference between JDK and JVM?**

JDK is the development kit containing tools and runtime components. JVM is the runtime engine responsible for executing bytecode.

### 1.7 Quick revision

- JDK is used to develop and run Java applications.
- JRE is the conceptual runtime environment: JVM plus runtime libraries.
- JVM loads and executes bytecode.
- `javac` converts `.java` source into `.class` bytecode.
- Class lifecycle: loading, linking and initialization.
- Linking includes verification, preparation and resolution.
- JVM execution uses interpretation and may use JIT compilation.
- Bytecode is portable; JVM implementations are platform-specific.
- Java is both compiled and interpreted in the usual JVM execution model.

---

## 2. OOP principles

- **Encapsulation:** Keep state private and expose controlled operations.
- **Abstraction:** Expose what an object does and hide implementation details.
- **Inheritance:** Reuse and specialize behavior through an `is-a` relationship.
- **Polymorphism:** A common contract can have multiple implementations; overridden instance methods use runtime dispatch.

Prefer composition when the relationship is not genuinely `is-a`.

## 3. `==`, `equals()` and `hashCode()`
- For primitives, `==` compares values; for references, it compares object identity.
- `equals()` expresses logical equality when overridden.
- Equal objects must have equal hash codes. Unequal objects may share a hash code.
- Hash-based collections use `hashCode()` to locate a bucket and `equals()` to identify a matching key.

## 4. String, StringBuilder and StringBuffer
| Type | Mutable? | Thread-safe? | Typical use |
|---|---|---|---|
| String | No | Safe to share due to immutability | Fixed text, keys |
| StringBuilder | Yes | No | Efficient local concatenation |
| StringBuffer | Yes | Synchronized methods | Shared mutable text when needed |

String literals are interned in the string pool. Immutability supports safe sharing and stable hash keys.

## 5. Collections framework
- **List:** Ordered, duplicates allowed. `ArrayList`, `LinkedList`.
- **Set:** Unique elements. `HashSet`, `LinkedHashSet`, `TreeSet`.
- **Queue/Deque:** Processing order. `ArrayDeque`, `PriorityQueue`.
- **Map:** Key-value associations. `HashMap`, `LinkedHashMap`, `TreeMap`, `ConcurrentHashMap`.

Choose based on ordering, uniqueness, concurrency, and access patterns.

## 6. ArrayList vs LinkedList
- `ArrayList` uses a resizable array: O(1) indexed access; middle insertion/removal is O(n) due to shifting.
- `LinkedList` is doubly linked: O(n) indexed access; insertion/removal is O(1) after locating the node.
- In most application code, `ArrayList` is the default because of cache locality and lower per-element overhead.

## 7. HashMap internals
1. Hash of key is spread and used to calculate a bucket index.
2. Entries are stored in buckets; collisions share a bucket.
3. `equals()` distinguishes keys with matching hashes.
4. Resize occurs when size exceeds capacity × load factor (default load factor 0.75).
5. In modern Java, a heavily-collided bucket may become a balanced tree once implementation thresholds and capacity conditions are met.

`HashMap` is not thread-safe; it permits one null key and multiple null values.

## 8. Immutability
Make fields private/final, initialize in constructor, avoid setters, and defensively copy mutable inputs and outputs. Immutability simplifies concurrency and makes map keys reliable.

## 9. Exceptions
- Checked exceptions must be caught or declared.
- Unchecked exceptions extend `RuntimeException`.
- `Error` generally represents serious JVM/environment problems.
- Prefer specific exceptions, preserve causes, and do not silently swallow failures.

## 10. Common interview questions
**Can constructors be overridden?** No. Constructors are not inherited. A subclass can call a superclass constructor with `super()`.

**Can static methods be overridden?** No. They are hidden; resolution is based on the class/reference type.

**Can an abstract class have a constructor?** Yes. It initializes the abstract-class portion of a subclass instance.

**Can interfaces have method implementations?** Yes. Interfaces can define default, static, and private methods.

**Why override `equals()` and `hashCode()` together?** Hash collections use both to find and identify keys correctly.

## Quick revision
- Java source compiles to bytecode; JVM executes it.
- Reference `==` checks identity; `equals()` can check logical equality.
- Equal objects must have equal hash codes.
- Prefer `ArrayList` for general-purpose list usage.
- `HashMap` is not thread-safe.
- Prefer immutable value objects for safe sharing.
