# Core Java Interview Handbook

Depth follows your priorities: **P1 = detailed**, **P2 = moderate**, **P3 = concise**.

---

## 1. Java Fundamentals — JDK, JRE, JVM and Execution Flow
**Priority: P2**

Java is a high-level, class-based, object-oriented language. javac compiles source code into platform-independent bytecode; a compatible, platform-specific JVM executes it. This is the basis of Write Once, Run Anywhere.

| Component | Purpose |
|---|---|
| JDK | Development kit: compiler, launcher, tools and runtime |
| JRE | Conceptual runtime: JVM and runtime libraries |
| JVM | Loads, verifies, links and executes bytecode; manages memory and GC |

Since Java 11, Oracle no longer distributes a separate traditional JRE in the same way as older releases. Modern JDK distributions commonly include runtime components; jlink can create custom runtime images.

Example:
~~~java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello Java");
    }
}
~~~
Compile and run:
~~~bash
javac Hello.java
java Hello
~~~

Execution: source → javac → class-file bytecode → class loading → linking → initialization → execution engine → OS/hardware.

- Loading: class loader locates and loads class definitions.
- Linking: verification checks bytecode; preparation allocates static fields and assigns default values; resolution resolves symbolic references as needed.
- Initialization: static field initializers and static blocks execute in textual order.
- Execution: JVM interprets bytecode and may JIT-compile frequently executed code to native machine instructions.

Class loaders: Bootstrap loads core platform classes; Platform loads platform libraries; Application/System loads application classes. Parent delegation generally asks the parent first, helping avoid duplicate core classes. Custom class loaders support plugin isolation.

Interpreter executes bytecode. JIT identifies hot code and compiles it using runtime profiling and optimizations. JVM can de-optimize if assumptions change.

**Interview follow-ups**
- Is Java compiled or interpreted? Both: source is compiled to bytecode; JVM interprets and may JIT-compile hot code.
- Is JVM platform independent? No, JVM implementations are platform-specific; bytecode is portable.
- Can we run without JDK? Yes, an already compiled app can run on a suitable runtime; compilation needs JDK tools.
- What does javac do? Generates class-file bytecode.
- What is bytecode? Intermediate instructions executed by a JVM.
- What are linking stages? Verification, preparation and resolution.
- Can Kotlin/Scala run on JVM? Yes, when compiled to compatible bytecode.
- What is main? The conventional entry point: public static void main(String[] args).

**Quick revision:** JDK develops; JRE is the runtime concept; JVM executes bytecode; lifecycle is loading/linking/initialization; interpreter and JIT both participate.

---

## 2. Data Types, Variables and Type Casting
**Priority: P3**

Java is statically and strongly typed. Primitive types: byte (8-bit), short (16-bit), int (32-bit), long (64-bit), float (32-bit), double (64-bit), char (16-bit UTF-16 code unit), boolean (true/false; storage size is JVM-dependent). Reference types include classes, arrays, interfaces, enums and records.

Variables: local variables must be initialized before use; instance and static fields receive default values; parameters receive invocation values.

- Widening: generally automatic, e.g. int to long.
- Narrowing: explicit and may lose data, e.g. double to int.
- byte/short/char arithmetic is generally promoted to int.
~~~java
int count = 10;
long total = count;
double price = 12.8;
int whole = (int) price; // 12
~~~
Floating-point types are approximate. Use BigDecimal for exact decimal business calculations such as currency. Integer overflow wraps for ordinary integer arithmetic.

---

## 3. OOP Principles
**Priority: P1**

Object-oriented programming models software using objects that combine state and behavior. The four pillars are encapsulation, abstraction, inheritance and polymorphism.

### Encapsulation
Keep state and operations together and control access to internal data. Use private fields and validated public methods. Encapsulation is not merely generating getters/setters; unrestricted setters may expose state without protecting invariants.
~~~java
class BankAccount {
    private double balance;
    public void deposit(double amount) {
        if (amount <= 0) throw new IllegalArgumentException();
        balance += amount;
    }
    public double getBalance() { return balance; }
}
~~~
Benefits: protects invariants, reduces coupling, centralizes validation and allows implementation changes.

### Abstraction
Expose what an object does, hide how it does it. Interfaces and abstract classes are common mechanisms.
~~~java
interface PaymentService {
    void pay(double amount);
}
class UpiPaymentService implements PaymentService {
    public void pay(double amount) {
        System.out.println("UPI payment: " + amount);
    }
}
~~~

### Inheritance
A subclass extends a superclass and specializes behavior. Java supports single class inheritance, but a class can implement multiple interfaces. Use inheritance for a genuine is-a relationship; avoid deep, rigid hierarchies.

### Polymorphism
One contract can have multiple implementations.
- Compile-time: overload resolution.
- Runtime: overridden instance method dispatch based on actual object.
~~~java
class Animal { void sound() { System.out.println("Animal"); } }
class Dog extends Animal {
    @Override void sound() { System.out.println("Bark"); }
}
Animal animal = new Dog();
animal.sound(); // Bark
~~~
Reference type determines accessible members at compile time; runtime object determines overridden instance-method implementation. Fields and static methods are not dynamically overridden.

### Composition vs inheritance
Inheritance: Developer is an Employee. Composition: Order has a PaymentProcessor. Prefer composition when behavior can be assembled from collaborators; it reduces coupling and improves testing.

### SOLID connection
- SRP: one reason to change.
- OCP: extend behavior without repeatedly modifying stable code.
- LSP: subtypes honor base contracts.
- ISP: focused interfaces.
- DIP: high-level policy depends on abstractions.

**Follow-ups:** Java has no multiple inheritance of classes; private methods are not overridden; constructors are not inherited; static methods are hidden, not overridden; use composition for flexible behavior.

---

## 4. Classes, Objects and Constructors
**Priority: P1**

A class defines state and behavior; an object is a runtime instance.

~~~java
class Employee {
    private final int id;
    private String name;
    Employee(int id, String name) {
        this.id = id;
        this.name = name;
    }
    void introduce() { System.out.println(id + " " + name); }
}
Employee employee = new Employee(101, "Asha");
~~~

A constructor initializes an object. It has the class name and no return type. Constructors can be overloaded, but are not inherited or overridden. If no constructor is declared, the compiler supplies a no-argument default constructor; once any constructor is declared, no default constructor is generated automatically.

- this refers to current object; this() invokes another constructor in same class.
- super refers to superclass behavior; super() invokes a superclass constructor.
- In traditional Java syntax, this()/super() must be first constructor statement. Check target JDK version for newer flexible constructor-body rules.
- Constructor can be private, throw exceptions and be overloaded; it cannot be static, final or abstract.

Initialization, simplified: class initialization (static fields/blocks) happens once; object memory is allocated and fields receive defaults; superclass construction runs; instance field initializers and initializer blocks run in textual order; constructor body runs.

Constructor vs method: constructor initializes an instance and has no return type; method implements behavior and has a return type (possibly void).

**Follow-ups:** private constructors support factories/singletons; copy constructors are user-defined; constructors cannot be called like ordinary methods; abstract classes can have constructors.

---

## 5. Overloading, Overriding and Polymorphism
**Priority: P1**

**Overloading:** same method name, different parameter list (number, types or order). Return type alone cannot distinguish overloads. Compiler selects overload using declared types and invocation conversion rules.
~~~java
class Calculator {
    int add(int a, int b) { return a + b; }
    double add(double a, double b) { return a + b; }
    int add(int a, int b, int c) { return a + b + c; }
}
~~~

**Overriding:** subclass provides implementation for inherited instance method.
- Same signature; covariant return type is allowed.
- Cannot reduce access.
- Checked exceptions cannot be broader than parent declaration.
- final methods cannot be overridden; private methods are not overridden.
- static methods are hidden, not overridden.
- Use @Override to catch mistakes.

~~~java
class Parent { Number value() { return 10; } }
class Child extends Parent {
    @Override Integer value() { return 20; }
}
Parent ref = new Child();
System.out.println(ref.value()); // 20
~~~

**Traps:** overload resolution is compile-time; override dispatch is runtime. Static method selection and field access use compile-time type. null can make overloads ambiguous when unrelated reference types are both applicable. Constructors can be overloaded, never overridden.

---

## 6. Access Modifiers, static, final and abstract
**Priority: P1**

### Access levels
- private: same class only.
- package-private (no modifier): same package.
- protected: same package and subclasses in other packages, subject to protected-access rules.
- public: accessible wherever the type itself is accessible.
Top-level classes can be public or package-private, not private/protected.

### static
Belongs to class, not individual instance. Static fields are shared; static methods cannot directly access instance members; static blocks run during class initialization; static nested classes do not require an outer instance. Static methods are hidden, not overridden.

### final
- final variable: assigned once.
- final method: cannot be overridden.
- final class: cannot be subclassed.
A final reference cannot be reassigned, but its target may remain mutable.
~~~java
final List<String> names = new ArrayList<>();
names.add("A"); // valid
// names = new ArrayList<>(); // invalid
~~~

### abstract
Abstract class cannot be instantiated directly; can have constructors, fields, concrete and abstract methods. A concrete subclass must implement inherited abstract methods. Abstract class may have no abstract methods.

Remember: static = class association; final = restriction; abstract = incomplete base contract/behavior.

---

## 7. Interfaces vs Abstract Classes
**Priority: P1**

Interface defines a capability/contract; a class can implement multiple interfaces. It can contain abstract methods, constants (implicitly public static final), default methods, static methods and private helper methods (Java 9+).

Abstract class can have constructors, instance state, varied access modifiers, abstract methods and concrete behavior. A class can extend only one class.

| Interface | Abstract class |
|---|---|
| Contract/capability | Shared base abstraction |
| Multiple can be implemented | Only one class can be extended |
| No per-instance constructor/state | Can have constructors and instance fields |
| Default/static/private methods supported | Concrete and abstract methods |
| Fields are public static final | Fields can have varied modifiers |

Use interface for capabilities shared by unrelated classes; abstract class for closely related classes sharing state/implementation.

Default-method conflict: if two interfaces supply the same default method, implementing class must resolve it. A class method takes precedence over interface defaults; a more specific subinterface default takes precedence over a parent interface default.
~~~java
interface A { default void show() { System.out.println("A"); } }
interface B { default void show() { System.out.println("B"); } }
class C implements A, B {
    public void show() { A.super.show(); }
}
~~~
An interface can extend multiple interfaces; it cannot extend a class.

---

## 8. Object Class Methods
**Priority: P2**

Every ordinary Java class directly or indirectly inherits Object.
- toString(): textual representation; override for useful diagnostics.
- equals(Object): logical equality; default implementation is identity-based.
- hashCode(): used by hash-based collections.
- getClass(): runtime Class object.
- clone(): protected; default behavior is shallow copy; Cloneable permits Object.clone.
- wait/notify/notifyAll: monitor coordination; call while owning the object's monitor.
- finalize(): deprecated for removal; do not use for cleanup.

equals contract: reflexive, symmetric, transitive, consistent, and false for null. If two objects are equal, hashCode must match; unequal objects may collide. Override equals and hashCode together. Never expose passwords/tokens in toString or logs.

---

## 9. String, String Pool, StringBuilder and StringBuffer
**Priority: P1**

String is immutable. Operations such as concat return a new String.
~~~java
String value = "Java";
value.concat(" 17");
System.out.println(value); // Java
value = value.concat(" 17");
~~~

String literals are interned and may share pooled instances.
~~~java
String a = "hello";
String b = "hello";
String c = new String("hello");
System.out.println(a == b);      // true
System.out.println(a == c);      // false
System.out.println(a.equals(c)); // true
~~~
Use equals for content, == for identity. intern() returns the canonical pooled representation.

| Type | Mutable | Thread safety | Typical use |
|---|---|---|---|
| String | No | Safe to share due to immutability | Fixed text, keys |
| StringBuilder | Yes | Not synchronized | Local repeated concatenation |
| StringBuffer | Yes | Synchronized methods | Shared mutable text when required |

~~~java
StringBuilder sb = new StringBuilder();
sb.append("Java").append(" 17");
~~~
String immutability supports safe sharing, stable hash keys and pooling. StringBuilder is usually preferred in loops; simple + concatenation may be optimized. StringBuffer's individual synchronized methods do not make a multi-call operation atomic.

---

## 10. Wrapper Classes and Autoboxing
**Priority: P2**

Wrappers represent primitives as objects: Integer, Long, Double, Boolean, Character, Byte, Short, Float. Generics/collections require reference types.
~~~java
int primitive = 10;
Integer boxed = primitive; // boxing
int value = boxed;         // unboxing
~~~
Pitfalls:
- Unboxing null throws NullPointerException.
- Wrapper == compares references; equals compares values.
- Integer caching includes at least -128 to 127; do not rely on reference identity.
- Repeated boxing can add overhead in hot loops; use primitives where suitable.
~~~java
Integer x = 1000, y = 1000;
System.out.println(x.equals(y)); // true
~~~

---

## 11. Pass-by-Value in Java
**Priority: P1**

Java is always pass-by-value. For an object parameter, the copied value is the reference. The method can mutate the shared object, but cannot reassign the caller's variable.

Primitive:
~~~java
static void change(int n) { n = 99; }
int value = 10;
change(value);
System.out.println(value); // 10
~~~

Object mutation:
~~~java
class Person { String name; Person(String n) { name = n; } }
static void rename(Person p) { p.name = "Updated"; }
Person p = new Person("Original");
rename(p);
System.out.println(p.name); // Updated
~~~

Reference reassignment:
~~~java
static void replace(Person p) { p = new Person("New"); }
Person p = new Person("Original");
replace(p);
System.out.println(p.name); // Original
~~~

Interview answer: Java never passes an object itself by reference. It passes a copy of the reference value. Mutating the referenced object is visible; reassigning the local parameter is not. Return a new object if caller must receive a replacement.

---

## 12. Immutability
**Priority: P1**

Immutable object has no observable state changes after construction.

Design rules:
1. Make class final or prevent unsafe subclassing.
2. Fields private and final.
3. Initialize through constructor; no setters.
4. Defensively copy mutable inputs.
5. Do not expose internal mutable state; return defensive copies or immutable copies.
6. Ensure nested elements are immutable/copied too.

~~~java
public final class EmployeeRecord {
    private final String name;
    private final Date joiningDate;
    public EmployeeRecord(String name, Date date) {
        this.name = name;
        this.joiningDate = new Date(date.getTime());
    }
    public String getName() { return name; }
    public Date getJoiningDate() {
        return new Date(joiningDate.getTime());
    }
}
~~~

Benefits: safer sharing, simpler concurrency, stable map keys, easier testing/debugging. final reference does not make its target immutable. Records are not deeply immutable if components reference mutable objects.

---

## 13. Exception Handling
**Priority: P1**

Throwable hierarchy: Error (serious JVM/environment issues) and Exception. Checked exceptions must be caught/declared (e.g. IOException); RuntimeException subclasses are unchecked (e.g. NullPointerException, IllegalArgumentException).

~~~java
try {
    int result = 10 / 0;
} catch (ArithmeticException ex) {
    System.out.println("Invalid division");
} finally {
    System.out.println("Cleanup");
}
~~~

- try: code that may fail.
- catch: handles matching exception.
- finally: normally runs whether or not exception occurs; abrupt process/JVM termination can prevent it.
- throw: actually throws an exception.
- throws: declares possible exceptions.
- try-with-resources: automatically closes AutoCloseable resources.

~~~java
try (BufferedReader reader = Files.newBufferedReader(Path.of("input.txt"))) {
    System.out.println(reader.readLine());
}
~~~

Custom exception:
~~~java
class InsufficientBalanceException extends RuntimeException {
    InsufficientBalanceException(String message) { super(message); }
}
~~~

Best practices: catch specific exceptions; preserve causes when wrapping; do not swallow failures; avoid logging the same exception at every layer; do not catch Throwable casually; prefer try-with-resources; avoid return from finally because it can override a return/exception.

Follow-ups: try can appear with finally and no catch; catch can throw; checked vs unchecked depends on Exception/RuntimeException hierarchy; finally is not guaranteed after abrupt termination.

---

## 14. Collections Framework
**Priority: P1**

Framework interfaces: Iterable → Collection → List, Set, Queue/Deque. Map is part of the framework but does not extend Collection.

| Need | Typical implementation | Characteristics |
|---|---|---|
| Indexed list/duplicates | ArrayList | Resizable array |
| Unique, no order guarantee | HashSet | Hash-based |
| Unique, insertion order | LinkedHashSet | Maintains insertion order |
| Sorted unique | TreeSet | Sorted |
| FIFO/deque | ArrayDeque | Efficient ends |
| Priority retrieval | PriorityQueue | Head by priority |
| Key/value lookup | HashMap | No order guarantee |
| Insertion-order map | LinkedHashMap | Predictable order |
| Sorted keys | TreeMap | Navigable sorted map |
| Concurrent map | ConcurrentHashMap | Concurrent access |

Many ordinary collection iterators are fail-fast on a best-effort basis. This is not a thread-safety guarantee. Use Iterator.remove while iterating; concurrent collections have different iteration semantics.

Collection is an interface; Collections is a utility class. Map is not a Collection. Choose based on ordering, uniqueness, concurrency and access patterns.

---

## 15. List, Set, Queue and Map
**Priority: P1**

- **List:** positional order, duplicates; ArrayList, LinkedList, CopyOnWriteArrayList.
- **Set:** unique elements; HashSet (no order guarantee), LinkedHashSet (insertion order), TreeSet (sorted).
- **Queue:** processing order; offer inserts, poll removes head or returns null, peek inspects head or returns null.
- **Deque:** insertion/removal at both ends; can act as queue or stack. ArrayDeque is generally preferred over legacy Stack.
- **Map:** key/value associations; HashMap, LinkedHashMap, TreeMap, ConcurrentHashMap.

Traps:
- Set does not necessarily mean sorted.
- HashMap does not guarantee insertion order.
- TreeMap sorts keys, not values.
- PriorityQueue iterator is not globally sorted; repeatedly poll for priority order.
- Putting an existing Map key replaces its value.
- ConcurrentHashMap disallows null keys and values.

---

## 16. ArrayList vs LinkedList
**Priority: P1**

ArrayList uses a resizable array of references. LinkedList uses doubly linked nodes.

| Operation | ArrayList | LinkedList |
|---|---:|---:|
| get(index) | O(1) | O(n) |
| Add at end | Amortized O(1) | O(1) |
| Insert/remove at beginning | O(n) | O(1) |
| Insert/remove at known iterator position | Shifting/search cost | O(1) relinking |
| Search by value | O(n) | O(n) |

LinkedList insertion is O(1) only after locating the node; finding an index costs O(n). ArrayList resize allocates a larger array and copies references; exact growth policy is implementation detail. ensureCapacity can reduce resizing.

ArrayList is usually preferred due to cache locality, lower per-element overhead and fast random access. LinkedList can suit operations at known positions/ends, but ArrayDeque is often better for queue/deque use.

---

## 17. HashMap Internals
**Priority: P1**

HashMap uses a bucket array. Collision occurs when different keys map to the same bucket.

### put flow
1. Compute/spread key hash.
2. Derive bucket index from hash and capacity.
3. Insert if bucket empty.
4. Otherwise compare hash and key equality.
5. Replace value if equal key exists; otherwise add collision node.
6. Resize may occur when size exceeds capacity × load factor.

### get flow
Compute hash → locate bucket → compare hash/key using equals → return value or null.

Modern OpenJDK uses linked nodes for ordinary collision buckets and may treeify heavily collided buckets when thresholds and capacity conditions are met. These are implementation details, not Map API guarantees.

Default load factor is commonly 0.75; default initial capacity is commonly 16 when table is allocated. Resize redistributes entries. Higher load factor saves memory but may increase collisions.

Contract: equal keys must have equal hash codes. Override equals and hashCode together. Never mutate fields used in key hash/equality after insertion; lookup may fail because bucket placement is based on the old hash.

~~~java
Map<String, Integer> scores = new HashMap<>();
scores.put("Asha", 90);
scores.put("Asha", 95);
System.out.println(scores.size()); // 1
System.out.println(scores.get("Asha")); // 95
~~~

Follow-ups: HashMap is not thread-safe; allows one null key and multiple null values; same hash but unequal keys coexist; equal keys replace value; ordering is not guaranteed; resize expands bucket table.

---

## 18. HashSet, TreeSet and Other Map Implementations
**Priority: P1**

HashSet is backed by a HashMap-style structure, uses elements as keys and a dummy value, permits one null, and has no iteration-order guarantee. Expected add/contains/remove is O(1) with good hashing.

LinkedHashSet maintains insertion encounter order. TreeSet stores sorted unique values, usually using a TreeMap; operations are O(log n). TreeSet uniqueness follows comparator/natural-order equivalence, so compare returning zero means duplicate.

| Map | Ordering | Null | Use |
|---|---|---|---|
| HashMap | None guaranteed | One null key; null values | General lookup |
| LinkedHashMap | Insertion or access order | Allowed | Predictable order/LRU building block |
| TreeMap | Sorted keys | Natural ordering generally rejects null key | Sorted/range queries |
| Hashtable | None | No null key/value | Legacy synchronized map |
| ConcurrentHashMap | None | No null key/value | Concurrent access |
| WeakHashMap | None | Weak-key semantics | Entries may disappear when keys are weakly reachable |

LRU building block:
~~~java
class LruCache<K, V> extends LinkedHashMap<K, V> {
    private final int capacity;
    LruCache(int capacity) {
        super(capacity, 0.75f, true); // access order
        this.capacity = capacity;
    }
    protected boolean removeEldestEntry(Map.Entry<K, V> e) {
        return size() > capacity;
    }
}
~~~
This example is not thread-safe. Use synchronization or a production cache for concurrent workloads.

---

## 19. Comparable and Comparator
**Priority: P1**

Comparable defines natural order inside a class via compareTo. Comparator defines external/custom ordering via compare.

~~~java
class Employee implements Comparable<Employee> {
    private final int salary;
    Employee(int salary) { this.salary = salary; }
    public int compareTo(Employee other) {
        return Integer.compare(this.salary, other.salary);
    }
}
~~~

Custom sorting:
~~~java
Comparator<Employee> bySalaryDesc =
    Comparator.comparingInt(Employee::getSalary).reversed();

Comparator<Employee> bySalaryThenName =
    Comparator.comparingInt(Employee::getSalary).reversed()
              .thenComparing(Employee::getName);
~~~

Negative means before; zero means equal in ordering; positive means after. Avoid subtraction in comparators due to integer overflow; use Integer.compare/comparingInt.

Use Comparable for one natural order, Comparator for multiple external strategies. TreeSet/TreeMap use ordering to determine equivalence; comparator consistency with equals is desirable.

---

## 20. Generics
**Priority: P2**

Generics provide compile-time type safety and reduce casting.
~~~java
List<String> names = new ArrayList<>();
names.add("Asha");
// names.add(10); // compile error
String name = names.get(0);
~~~

Generic class/method:
~~~java
class Box<T> {
    private T value;
    void set(T value) { this.value = value; }
    T get() { return value; }
}
static <T> void print(T value) { System.out.println(value); }
~~~

Bounds: <T extends Number> restricts T to Number or subclasses.

Wildcards and PECS:
- ? extends T: producer; safely read T values, generally cannot add a specific T.
- ? super T: consumer; can add T values, read as Object.
~~~java
static void copy(List<? extends Number> src,
                 List<? super Number> dest) {
    for (Number n : src) dest.add(n);
}
~~~

Generics are invariant: List<Integer> is not List<Number>. Type erasure removes most generic type information at runtime. Consequences: cannot use new T(), create new T[] directly, or use primitives as type arguments; overloads that erase to same signature conflict.

---

## 21. Java 8 — Lambda, Streams and Functional Interfaces
**Priority: P1**

Java 8 introduced lambdas, functional interfaces, streams, method references, Optional and interface default/static methods.

### Functional interfaces
An interface with one abstract method (SAM); may also have default/static methods.
- Predicate<T>: T → boolean.
- Function<T,R>: T → R.
- Consumer<T>: T → void.
- Supplier<T>: () → T.
- UnaryOperator<T>: T → T.
- BinaryOperator<T>: (T,T) → T.

~~~java
Predicate<String> startsWithA = s -> s.startsWith("A");
~~~

### Streams
Pipeline = source + intermediate operations + terminal operation. Intermediate operations are lazy; terminal operation triggers processing.
~~~java
int total = List.of(1, 2, 3, 4, 5).stream()
    .filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n)
    .sum(); // 20
~~~

Important operations: filter, map, flatMap, distinct, sorted, limit, skip, peek, collect, reduce, forEach, anyMatch/allMatch/noneMatch, findFirst/findAny.

map transforms one element to one result. flatMap transforms to a nested stream and flattens it. Use primitive streams IntStream/LongStream/DoubleStream to reduce boxing.

Collectors: toList, toSet, joining, counting, groupingBy, partitioningBy, mapping, averagingInt, summingInt, toMap. toMap throws on duplicate keys unless merge function is supplied.

reduce combines to a value; collect accumulates into a result container.

### Coding patterns
Even values squared and summed:
~~~java
int sum = numbers.stream().filter(n -> n % 2 == 0)
    .mapToInt(n -> n * n).sum();
~~~

Join lists (Java 8):
~~~java
List<String> joined = Stream.concat(a.stream(), b.stream())
    .collect(Collectors.toList());
~~~

Count words:
~~~java
Map<String, Long> counts = words.stream()
    .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));
~~~

Sort salary descending, then name ascending:
~~~java
employees.sort(Comparator.comparingInt(Employee::getSalary).reversed()
    .thenComparing(Employee::getName));
~~~

### Parallel streams and traps
Parallel streams commonly use ForkJoinPool.commonPool. They may help large CPU-bound independent work, but overhead, contention and blocking can make them slower. Do not mutate shared state. Streams are single-use; avoid modifying source during traversal; avoid side effects in intermediate operations. findFirst respects encounter order; findAny may return any result.

Lambdas can capture local variables only when effectively final. In a lambda, this refers to the enclosing instance.

---

## 22. Optional and Interface Enhancements
**Priority: P1**

Optional<T> represents a possibly absent value and is primarily useful as a return type.
~~~java
Optional<String> findName(int id) {
    return id == 1 ? Optional.of("Asha") : Optional.empty();
}
String name = findName(1).orElse("Unknown");
~~~

Methods: of (non-null), ofNullable, empty, isPresent, ifPresent, map, flatMap, orElse, orElseGet, orElseThrow. Avoid get() without checking.

orElse(value) evaluates fallback eagerly; orElseGet(supplier) evaluates only when empty.

Java 8 interface enhancements: default and static methods. Java 9 added private and private static helper methods.
~~~java
interface Auditable {
    default void audit() { writeAudit(); }
    private void writeAudit() { System.out.println("Audited"); }
}
~~~
Avoid Optional as a field/parameter by default; it is most useful for method return values.

---

## 23. Enum, Annotations and Reflection
**Priority: P2**

Enum defines a fixed set of constants and can have fields, methods and constructors. Enum constructors are not public.
~~~java
enum Status { NEW, PROCESSING, COMPLETED }
~~~

Annotations add metadata. Examples: @Override, @Deprecated, @SuppressWarnings, @FunctionalInterface. Custom annotation:
~~~java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface TrackExecution {}
~~~
Retention: SOURCE (discarded by compiler), CLASS (stored in class file), RUNTIME (available through reflection). Target controls applicable program elements.

Reflection inspects classes, methods, fields and constructors at runtime; frameworks such as Spring use it for dependency injection and mapping.
~~~java
Class<?> type = Employee.class;
for (var method : type.getDeclaredMethods()) {
    System.out.println(method.getName());
}
~~~
Trade-offs: weaker compile-time guarantees, complexity, access restrictions and overhead. Prefer ordinary APIs when possible.

---

## 24. Nested and Inner Classes
**Priority: P2**

Types:
1. Static nested class: no enclosing instance required.
2. Member inner class: tied to an enclosing instance; can access its instance members.
3. Local class: declared inside a method/block.
4. Anonymous class: unnamed one-off implementation/subclass.

~~~java
class Outer {
    private int value = 10;
    static class Nested { void show() { System.out.println("Nested"); } }
    class Inner { void show() { System.out.println(value); } }
}
Outer outer = new Outer();
Outer.Inner inner = outer.new Inner();
~~~
Use static nested classes when outer instance state is unnecessary. Inner classes can retain the outer instance, which matters for object lifecycle and memory.

---

## 25. Serialization and transient
**Priority: P2**

Serialization converts object state into a byte stream; deserialization reconstructs it. Java native serialization commonly uses Serializable.
~~~java
class UserSession implements Serializable {
    private static final long serialVersionUID = 1L;
    private String username;
    private transient String accessToken;
}
~~~
serialVersionUID supports version compatibility checks. transient excludes a field from default Java serialization. Static fields are class-level, not ordinary per-object serialized state.

Native Java deserialization of untrusted input is dangerous. Avoid it for untrusted streams; use filters/allow-lists and safer explicit formats. transient behavior does not automatically apply to JSON; Jackson and other serializers have their own rules.

---

## 26. Java I/O and NIO
**Priority: P2**

Classic I/O:
- InputStream/OutputStream: byte streams for binary data.
- Reader/Writer: character streams for text.
- Buffered streams reduce underlying small I/O operations.
- Use try-with-resources.

~~~java
try (InputStream in = Files.newInputStream(Path.of("in.bin"));
     OutputStream out = Files.newOutputStream(Path.of("out.bin"))) {
    in.transferTo(out);
}
~~~

NIO provides Path/Files, Buffer, Channel, Selector and FileChannel. Buffers manage position/limit; channels transfer data; selectors multiplex readiness events for non-blocking channels.

Traditional stream I/O is generally blocking and stream-oriented. NIO enables buffer/channel-based and non-blocking multiplexed networking where supported. NIO is not automatically faster for every workload; choose based on concurrency model and complexity.

Blocking call may wait for data/progress. Non-blocking call returns without waiting for the full operation; readiness is handled later, often using selectors/event loops.

---

## 27. Date and Time API
**Priority: P3**

Use java.time (Java 8+) instead of legacy Date/Calendar for new code.
- LocalDate: date only.
- LocalTime: time only.
- LocalDateTime: date/time without zone.
- Instant: point on UTC timeline.
- ZonedDateTime: date/time with zone rules.
- Duration: time-based amount.
- Period: date-based amount.
- DateTimeFormatter: parse/format.

~~~java
LocalDate today = LocalDate.now();
LocalDate nextWeek = today.plusWeeks(1);
Instant now = Instant.now();
ZonedDateTime india = now.atZone(ZoneId.of("Asia/Kolkata"));
~~~
java.time types are generally immutable and thread-safe. Use Instant for machine timestamps and ZonedDateTime for regional time-zone rules.

---

## 28. Cloning — Shallow vs Deep Copy
**Priority: P2**

Shallow copy copies field values but nested object references still point to the same objects. Deep copy also copies mutable referenced objects so the new graph is independent.

Object.clone() is protected and performs shallow field-by-field copying. Cloneable allows Object.clone; otherwise CloneNotSupportedException is thrown.

~~~java
class Address { String city; }
class Person implements Cloneable {
    String name;
    Address address;
    @Override public Person clone() throws CloneNotSupportedException {
        Person copy = (Person) super.clone();
        Address a = new Address();
        a.city = this.address.city;
        copy.address = a;
        return copy;
    }
}
~~~
Prefer copy constructors, factories or explicit copy methods in modern code because they make copy semantics clearer.

---

## 29. Garbage Collection Fundamentals
**Priority: P1**

GC reclaims heap memory occupied by objects unreachable from GC roots.

### Memory areas (simplified)
- Heap: objects and arrays; shared by threads.
- Thread stack: per-thread frames, local variables and call state.
- Metaspace (HotSpot): class metadata in native memory.
Objects are generally heap allocated, but JIT escape analysis can optimize allocations; this is a conceptual model.

### GC roots
Examples: active thread stack/register references, static/class references, JNI references and JVM internal references. An object is eligible when unreachable from roots, not merely when a local variable goes out of scope.

### Generational idea
Many collectors exploit the fact that many objects die young. Young objects may be collected in young collections; survivors may be promoted to older regions. Exact regions and terms depend on collector.

### HotSpot collectors
- Serial: simple, single-threaded collector.
- Parallel: throughput-oriented, multiple GC threads.
- G1: region-based, balances throughput and pause-time goals.
- ZGC: low-latency collector with very short pauses on supported platforms/configurations.
- Shenandoah: concurrent low-pause collector in supported distributions.
Availability/defaults depend on JDK vendor, version and platform. No collector is best for every workload.

### Java memory leaks
GC cannot reclaim objects still reachable unintentionally:
- Static collections retaining obsolete objects.
- Unbounded caches.
- Listeners not deregistered.
- ThreadLocal values retained by long-lived threads.
- References held by callbacks/class loaders.

### Diagnostics
Monitor heap and GC logs; capture heap dumps; inspect with JFR/JMC; use jcmd/jstat and profilers. Analyze allocation rate, retained heap, object counts, pause time and promotion.

**Follow-ups**
- Eligible for GC? Unreachable from roots.
- Can System.gc() force collection? No; it is only a request/hint.
- Does GC close sockets/files/DB connections? No; close resources explicitly.
- Memory leak? Unwanted references retain objects.
- Stop-the-world? Application threads pause for certain runtime/GC phases.
- finalize()? Deprecated for removal; do not use for cleanup.
- Stack vs heap? Per-thread execution frames vs shared object memory.

---

## 30. Tricky Output-Based Questions
**Priority: P1**

Predict the output, then read the explanation.

### Q1 — String immutability
~~~java
String s = "Java";
s.concat(" 17");
System.out.println(s);
~~~
Output: Java. concat returns a new String; result was not assigned.

### Q2 — String pool
~~~java
String a = "hello", b = "hello", c = new String("hello");
System.out.println(a == b);
System.out.println(a == c);
System.out.println(a.equals(c));
~~~
Output: true, false, true. Literal pooling shares a/b; c is a different object; equals checks content.

### Q3 — Integer cache
~~~java
Integer a = 100, b = 100, x = 1000, y = 1000;
System.out.println(a == b);
System.out.println(x == y);
~~~
Typical standard OpenJDK output: true, false. Integer caching includes at least -128..127; never use == for wrapper value comparison.

### Q4 — Pass by value
~~~java
static void change(int x) { x = 50; }
int a = 10;
change(a);
System.out.println(a);
~~~
Output: 10. Method changes its local copy.

### Q5 — Static hiding
~~~java
class A { static void show() { System.out.println("A"); } }
class B extends A { static void show() { System.out.println("B"); } }
A ref = new B();
ref.show();
~~~
Output: A. Static method selection uses reference type.

### Q6 — Runtime overriding
~~~java
class A { void show() { System.out.println("A"); } }
class B extends A { @Override void show() { System.out.println("B"); } }
A ref = new B();
ref.show();
~~~
Output: B. Overridden instance method dispatch uses runtime object.

### Q7 — Initialization order
~~~java
class Demo {
    static { System.out.println("Static"); }
    { System.out.println("Instance"); }
    Demo() { System.out.println("Constructor"); }
    public static void main(String[] args) {
        System.out.println("Main");
        new Demo();
    }
}
~~~
Output: Static, Main, Instance, Constructor. Class initialization precedes main; instance initializer precedes constructor body.

### Q8 — finally
~~~java
static int test() {
    try { return 1; }
    finally { System.out.println("Finally"); }
}
System.out.println(test());
~~~
Output: Finally then 1. finally executes before method completes the return. Returning from finally can override result/exception; avoid it.

### Q9 — HashSet duplicate
~~~java
Set<String> set = new HashSet<>();
set.add("Java");
set.add(new String("Java"));
System.out.println(set.size());
~~~
Output: 1. String equals/hashCode use content.

### Q10 — ArrayList remove overload
~~~java
List<Integer> values = new ArrayList<>(List.of(10, 20, 30));
values.remove(1);
System.out.println(values);
~~~
Output: [10, 30]. remove(1) selects index overload. Use remove(Integer.valueOf(20)) to remove by value.

### Q11 — Integer division
~~~java
System.out.println(10 / 3);
System.out.println(10 / 3.0);
~~~
Output: 3 and approximately 3.3333333333333335. Integer division truncates fractional part.

### Q12 — Short circuit
~~~java
int x = 0;
if (false && ++x > 0) { System.out.println("yes"); }
System.out.println(x);
~~~
Output: 0. && skips right side when left is false.

### Q13 — Overload with null
~~~java
static void print(Object x) { System.out.println("Object"); }
static void print(String x) { System.out.println("String"); }
print(null);
~~~
Output: String. String is more specific than Object. Unrelated reference overloads can make null ambiguous.

### Q14 — HashMap replace
~~~java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("A", 2);
System.out.println(map.size());
System.out.println(map.get("A"));
~~~
Output: 1 then 2. Same key replaces previous value.

### Q15 — StringBuilder
~~~java
StringBuilder sb = new StringBuilder("Java");
sb.append(" 17");
System.out.println(sb);
~~~
Output: Java 17. StringBuilder mutates its character sequence.

For any output question, trace: compile-time type, runtime object, overload selection, evaluation order, mutation vs reassignment, equals/hashCode and initialization sequence.

---

## Core Java Revision Checklist
- [ ] Java platform independence, JDK/JRE/JVM, bytecode and JIT
- [ ] Primitive/reference types, defaults and casting
- [ ] OOP pillars, composition and SOLID
- [ ] Classes, objects, constructors, this and super
- [ ] Overloading, overriding, hiding and runtime dispatch
- [ ] Access modifiers, static, final and abstract
- [ ] Interfaces, abstract classes and default-method conflicts
- [ ] Object methods and equals/hashCode contract
- [ ] String pool, StringBuilder and StringBuffer
- [ ] Wrappers, boxing and unboxing
- [ ] Pass-by-value
- [ ] Immutable class design and defensive copying
- [ ] Exceptions and try-with-resources
- [ ] Collections, List/Set/Queue/Map
- [ ] ArrayList vs LinkedList
- [ ] HashMap internals and collision handling
- [ ] HashSet, TreeSet and Map implementations
- [ ] Comparable and Comparator
- [ ] Generics, wildcards, PECS and type erasure
- [ ] Lambdas, functional interfaces, streams and collectors
- [ ] Optional and interface enhancements
- [ ] Enum, annotations and reflection
- [ ] Nested/inner classes
- [ ] Serialization and transient
- [ ] I/O and NIO
- [ ] java.time API
- [ ] Shallow/deep copy
- [ ] GC, memory leaks and diagnostics
- [ ] Output-based questions
