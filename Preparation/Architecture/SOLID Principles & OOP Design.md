---
type: study-note
area: architecture
tags: [solid, oop, clean-code, java, interview]
---

# SOLID Principles & OOP Design

> SOLID helps you design code that is easier to change, test and extend. It is not a checklist to apply blindly.

## The big picture

| Principle | Main question |
|---|---|
| SRP | Does this class have one clear responsibility? |
| OCP | Can I add behavior without repeatedly changing stable code? |
| LSP | Can a subtype safely replace its parent? |
| ISP | Are clients forced to depend on methods they do not use? |
| DIP | Does high-level policy depend on abstractions instead of details? |

## 1. Single Responsibility Principle (SRP)

**A class should have one reason to change.**

Bad: one service validates orders, saves them, sends email and creates PDF invoices.

~~~java
class OrderService {
    void createOrder() { /* validation + persistence + email + PDF */ }
}
~~~

Better: separate responsibilities and coordinate them in an application service.

~~~java
class OrderValidator {
    void validate(Order order) { }
}

class InvoiceGenerator {
    Invoice generate(Order order) { return new Invoice(); }
}

class OrderNotification {
    void sendConfirmation(Order order) { }
}

class CreateOrderUseCase {
    private final OrderValidator validator;
    private final OrderRepository repository;
    private final OrderNotification notification;

    CreateOrderUseCase(OrderValidator validator,
                       OrderRepository repository,
                       OrderNotification notification) {
        this.validator = validator;
        this.repository = repository;
        this.notification = notification;
    }

    void execute(Order order) {
        validator.validate(order);
        repository.save(order);
        notification.sendConfirmation(order);
    }
}
~~~

**Important:** SRP does not mean one method per class. Group code around one cohesive responsibility.

## 2. Open/Closed Principle (OCP)

**Software entities should be open for extension, closed for modification.**

If every new payment type requires editing a large switch statement, the design becomes fragile.

~~~java
interface PaymentMethod {
    void pay(BigDecimal amount);
}

class CardPayment implements PaymentMethod {
    public void pay(BigDecimal amount) { }
}

class WalletPayment implements PaymentMethod {
    public void pay(BigDecimal amount) { }
}

class CheckoutService {
    void checkout(PaymentMethod method, BigDecimal amount) {
        method.pay(amount);
    }
}
~~~

Add a new implementation without changing CheckoutService.

**Common implementation:** Strategy pattern + dependency injection.

Do not create abstractions for every possible future change. Extend where change is likely and meaningful.

## 3. Liskov Substitution Principle (LSP)

**A subtype must be usable wherever its parent type is expected without breaking correctness.**

A classic violation is a subtype that strengthens preconditions or changes expected behavior.

~~~java
interface Bird {
    void eat();
}

interface FlyingBird extends Bird {
    void fly();
}

class Sparrow implements FlyingBird {
    public void eat() { }
    public void fly() { }
}

class Penguin implements Bird {
    public void eat() { }
}
~~~

Do not put fly() on a general Bird type if some birds cannot fly.

Check:
- Does the subtype honor the parent contract?
- Does it unexpectedly throw UnsupportedOperationException?
- Does it require stricter input?
- Does it return weaker guarantees?

## 4. Interface Segregation Principle (ISP)

**Clients should not depend on methods they do not need.**

Bad: one giant interface for every worker.

~~~java
interface Worker {
    void work();
    void eat();
    void attendMeeting();
}
~~~

Better: small role-based interfaces.

~~~java
interface Workable { void work(); }
interface Eatable { void eat(); }

class HumanWorker implements Workable, Eatable {
    public void work() { }
    public void eat() { }
}

class RobotWorker implements Workable {
    public void work() { }
}
~~~

Keep interfaces focused on the needs of their consumers.

## 5. Dependency Inversion Principle (DIP)

**High-level policy should not depend directly on low-level details. Both should depend on abstractions.**

~~~java
interface OrderRepository {
    void save(Order order);
}

class JpaOrderRepository implements OrderRepository {
    public void save(Order order) { }
}

class CreateOrderService {
    private final OrderRepository repository;

    CreateOrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
~~~

The use case knows the repository contract, not the database implementation.

### DIP vs Dependency Injection

- **DIP:** a design principle about dependency direction.
- **Dependency Injection:** a technique for supplying dependencies.
- **Spring DI:** the container creates and injects configured beans.

## SOLID in a Spring Boot application

~~~mermaid
flowchart TB
  C["OrderController"] --> U["CreateOrderUseCase"]
  U --> R["OrderRepository interface"]
  U --> N["NotificationPort interface"]
  R -. implemented by .-> J["JpaOrderRepository"]
  N -. implemented by .-> M["RabbitNotificationAdapter"]
~~~

- Controller handles HTTP concerns.
- Use case coordinates application behavior.
- Domain model protects business rules.
- Repository interface expresses the required capability.
- JPA adapter handles persistence details.
- Messaging adapter handles RabbitMQ details.

## Interview questions

1. Explain each SOLID principle with a real example.
2. Is SRP the same as having one method per class?
3. How does Strategy help OCP?
4. Give an example of an LSP violation.
5. Why are large interfaces a problem?
6. DIP vs Dependency Injection?
7. Can applying SOLID too aggressively hurt a design?

## Common mistakes

- Creating an interface for every class without a real boundary.
- Splitting cohesive behavior into too many tiny classes.
- Using inheritance only to reuse code.
- Returning UnsupportedOperationException from an unexpected subtype method.
- Confusing DIP with Spring's @Autowired.
- Treating SOLID as rules that matter more than readability.

## Quick revision

> SRP: one reason to change. OCP: extend behavior without changing stable code. LSP: subtypes preserve contracts. ISP: small client-focused interfaces. DIP: depend on abstractions.

## Practice

Refactor a service that validates an order, saves it, charges a card and sends an email. Identify each responsibility, define useful interfaces and explain which changes should not affect the use case.

## Related

- [[../Java/Design Patterns]]
- [[Clean Code & Refactoring]]
- [[Clean Architecture & DDD]]
