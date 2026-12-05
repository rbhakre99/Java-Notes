# Design Patterns

## 1. Singleton
Ensures one instance within a defined scope. In Java, an enum singleton is a robust simple option.

```java
enum AppConfig {
    INSTANCE;
}
```

Spring singleton scope means one bean instance per container; it is not automatically a JVM-wide singleton.

## 2. Factory
Encapsulates object creation and returns an implementation based on input.

```java
interface Notification { void send(String message); }
class EmailNotification implements Notification {
    public void send(String message) { System.out.println(message); }
}
class NotificationFactory {
    static Notification create(String type) {
        if ("email".equalsIgnoreCase(type)) return new EmailNotification();
        throw new IllegalArgumentException("Unsupported type: " + type);
    }
}
```

## 3. Abstract Factory
Creates families of related objects without exposing concrete classes. Useful when a product family must remain consistent, such as platform-specific UI components.

## 4. Builder
Constructs complex objects step by step and improves readability when many optional parameters exist. Often used for immutable objects.

## 5. Strategy
Defines interchangeable algorithms behind one interface. Select the strategy at runtime; useful for payment methods, pricing rules, or validation policies.

## 6. Decorator
Wraps an object to add behavior without changing its class or using a large inheritance hierarchy. Common example: Java I/O streams.

## 7. Observer
Notifies subscribers when a subject changes. Event listeners and messaging consumers use a similar idea.

## Interview tip
For every pattern, explain: problem, intent, structure, one real use case, trade-off, and why a simpler conditional or composition approach is insufficient.
