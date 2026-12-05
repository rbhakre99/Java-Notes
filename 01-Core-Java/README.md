# Core Java

## 1. JDK, JRE and JVM
- **JDK:** Development kit containing the compiler, runtime, and development tools.
- **JRE:** Runtime libraries and JVM needed to run Java applications (a useful conceptual distinction).
- **JVM:** Loads and executes bytecode; manages memory, garbage collection, and runtime compilation.

**Execution flow:** `.java` → `javac` → `.class` bytecode → class loading, linking and initialization → interpreter/JIT → machine instructions.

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
