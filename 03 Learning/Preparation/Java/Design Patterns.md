---
type: study-note
area: java
tags: [java, design-patterns, oop, solid, spring, interview]
---

# Java Design Patterns

> Patterns are reusable design ideas. Understand the problem first; use a pattern only when it makes the design clearer.

## Pattern map

| Category | Pattern | Problem it solves |
|---|---|---|
| Creational | Factory Method | Delegate object creation to implementations |
| Creational | Abstract Factory | Create families of related objects |
| Creational | Builder | Construct complex objects step by step |
| Creational | Singleton | One instance in a defined scope |
| Creational | Prototype | Create objects by copying a prototype |
| Structural | Adapter | Make incompatible interfaces work together |
| Structural | Decorator | Add behavior without changing the wrapped class |
| Structural | Facade | Offer a simpler interface to a complex subsystem |
| Structural | Proxy | Control access to another object |
| Structural | Composite | Treat individual objects and groups uniformly |
| Behavioral | Strategy | Swap algorithms or business rules |
| Behavioral | Observer | Notify subscribers about changes |
| Behavioral | Template Method | Define a workflow with customizable steps |
| Behavioral | Chain of Responsibility | Pass a request through handlers |
| Behavioral | Command | Represent an action as an object |
| Behavioral | State | Change behavior based on internal state |
| Behavioral | Mediator | Centralize communication between collaborators |

## Creational patterns

### 1. Factory Method

Delegate creation to a method or creator abstraction. Useful when callers should not know the concrete implementation.

~~~java
interface Exporter {
    void export(String data);
}

class CsvExporter implements Exporter {
    public void export(String data) { }
}

class JsonExporter implements Exporter {
    public void export(String data) { }
}

class ExporterFactory {
    Exporter create(String format) {
        return switch (format) {
            case "csv" -> new CsvExporter();
            case "json" -> new JsonExporter();
            default -> throw new IllegalArgumentException("Unsupported format");
        };
    }
}
~~~

A simple factory is a common implementation technique; it is not always the formal GoF Factory Method pattern.

### 2. Abstract Factory

Creates families of related objects without exposing their concrete classes. Example: a UI toolkit that creates matching light-theme buttons and inputs, or dark-theme buttons and inputs.

Use when products must be compatible as a family. Avoid it when there is only one simple implementation.

### 3. Builder

Useful when an object has many optional parameters or construction steps.

~~~java
User user = User.builder()
    .name("Mina")
    .email("mina@example.com")
    .active(true)
    .build();
~~~

Validate required fields and invariants at build time. Lombok can generate builders, but it does not replace good domain validation.

### 4. Singleton

One instance in a defined scope. Java enum singleton is a robust simple implementation:

~~~java
enum AppConfig {
    INSTANCE;
}
~~~

Avoid using Singleton as a shortcut for global mutable state. In Spring, singleton scope means one bean instance per application context and bean definition, not one instance across every JVM.

### 5. Prototype

Create new objects by copying an existing configured object. Useful when initialization is expensive or configurations are reusable. Be careful with shallow vs deep copies and mutable nested fields.

## Structural patterns

### 6. Adapter

Converts one interface into the interface the client expects.

~~~java
interface PaymentGateway {
    PaymentResult charge(Money amount);
}

class LegacyProviderAdapter implements PaymentGateway {
    private final LegacyPaymentClient client;

    LegacyProviderAdapter(LegacyPaymentClient client) {
        this.client = client;
    }

    public PaymentResult charge(Money amount) {
        LegacyResponse response = client.makePayment(amount.amount());
        return mapResponse(response);
    }

    private PaymentResult mapResponse(LegacyResponse response) {
        return PaymentResult.from(response);
    }
}
~~~

Use when integrating a legacy SDK or external provider without spreading its API through your application.

### 7. Decorator

Wraps an object to add behavior while keeping the same interface. Examples: adding logging, metrics or compression around a component.

~~~java
interface DataSource {
    String read();
}

class LoggingDataSource implements DataSource {
    private final DataSource delegate;

    LoggingDataSource(DataSource delegate) {
        this.delegate = delegate;
    }

    public String read() {
        // log before/after
        return delegate.read();
    }
}
~~~

### 8. Facade

Provides a simple entry point to a complex subsystem. Example: CheckoutFacade coordinates inventory, payment and order operations. Keep business rules in the appropriate services; do not turn the facade into a God object.

### 9. Proxy

Controls access to a target object. Common uses: lazy loading, security checks, caching and transaction interception.

**Spring connection:** Spring often uses proxies for declarative transactions, method security and aspects. This explains why proxy-based features can behave differently on self-invocation.

### 10. Composite

Treats individual objects and groups through the same interface. Example: a file and a folder can both expose a common operation such as calculateSize(). Useful for tree structures.

## Behavioral patterns

### 11. Strategy

Encapsulates interchangeable algorithms.

~~~java
interface DiscountPolicy {
    BigDecimal apply(BigDecimal total);
}

class NoDiscount implements DiscountPolicy {
    public BigDecimal apply(BigDecimal total) { return total; }
}

class PercentageDiscount implements DiscountPolicy {
    public BigDecimal apply(BigDecimal total) {
        return total.multiply(new BigDecimal("0.90"));
    }
}

class PricingService {
    BigDecimal price(BigDecimal total, DiscountPolicy policy) {
        return policy.apply(total);
    }
}
~~~

Use for payment methods, pricing rules, shipping policies or export formats. Strategy supports OCP when new behavior can be added as a new implementation.

### 12. Observer

A publisher notifies subscribers when an event occurs. In Spring, application events provide an in-process event mechanism. RabbitMQ provides cross-process messaging and different delivery/failure concerns.

### 13. Template Method

Defines the skeleton of an algorithm and lets subclasses customize selected steps. Spring's template classes, such as JdbcTemplate, are inspired by this idea: common workflow and resource handling are centralized while callers provide specific operations.

### 14. Chain of Responsibility

Passes a request through ordered handlers. Examples: servlet filters, Spring Security filter chain, validation pipelines and middleware. Each handler can process, reject or pass the request onward.

### 15. Command

Encapsulates a request as an object. Useful for queues, audit logs, undo/redo, scheduling and separating invocation from execution.

### 16. State

Moves behavior into state-specific objects rather than large conditionals. Example: an order behaves differently when PENDING, PAID, SHIPPED or CANCELLED. Protect valid transitions.

### 17. Mediator

Coordinates communication between components through a mediator rather than direct many-to-many references. Useful when interactions become complex; avoid creating a central mediator that knows everything.

## Patterns you can recognize in Spring

| Pattern / idea | Spring example |
|---|---|
| Dependency Injection / IoC | ApplicationContext creates and wires beans |
| Proxy | @Transactional, method security, AOP |
| Factory | BeanFactory / ApplicationContext create beans |
| Template Method | JdbcTemplate and other template APIs |
| Chain of Responsibility | Servlet filters, Spring Security filters |
| Observer | ApplicationEventPublisher and listeners |
| Adapter | Handler adapters and integration adapters |
| Decorator | Wrapping components with extra behavior |

Framework implementations can combine patterns; do not assume every Spring class is a textbook example.

## Pattern selection guide

- Different algorithms? Strategy.
- Need to adapt an external API? Adapter.
- Need to add behavior around an object? Decorator.
- Need a simple entry point to a subsystem? Facade.
- Need controlled/lazy access? Proxy.
- Complex object construction? Builder.
- Ordered request handlers? Chain of Responsibility.
- State-specific behavior? State.
- Notify listeners? Observer or events.
- Shared workflow with customizable steps? Template Method.

## Pattern comparisons

- **Factory vs Builder:** choose an implementation vs construct one complex object.
- **Strategy vs State:** interchangeable behavior chosen by context vs behavior changes with an object's state.
- **Decorator vs Proxy:** both wrap; Decorator adds responsibilities, Proxy controls access.
- **Adapter vs Facade:** Adapter changes an interface; Facade simplifies a subsystem.
- **Observer vs Command:** notify subscribers vs represent an action/request.

## Common mistakes

- Applying patterns to simple code that does not need them.
- Confusing names with purpose.
- Creating factories with no real creation decision.
- Using inheritance where composition is clearer.
- Forgetting ordering and failure behavior in handler chains.
- Treating in-process Spring events as durable distributed messaging.
- Assuming Spring singleton scope is a JVM-wide singleton.

## Interview questions

1. Explain Factory, Strategy and Builder with Java examples.
2. Adapter vs Facade?
3. Decorator vs Proxy?
4. How does Spring use proxies?
5. Why can @Transactional fail on self-invocation?
6. How does the Spring Security filter chain relate to Chain of Responsibility?
7. Observer vs RabbitMQ?
8. Strategy vs State?
9. When is Singleton harmful?
10. Which pattern would you use for payment providers and why?

## Quick revision

> Factory creates. Builder constructs. Adapter translates. Decorator adds behavior. Facade simplifies. Proxy controls access. Strategy swaps algorithms. Observer notifies. Template Method fixes workflow. Chain passes requests. State changes behavior by state.

## Practice exercise

Design a notification module with email, SMS and push providers. Add retry policy, logging and provider selection. Explain which parts use Strategy, Adapter, Decorator or Chain of Responsibility—and why you do not need every pattern.

## Related

- [[SOLID Principles & OOP Design]]
- [[Clean Code & Refactoring]]
- [[../Spring/Spring Boot]]
- [[../Spring/Spring Security]]
