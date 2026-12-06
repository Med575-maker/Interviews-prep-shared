---
type: study-note
area: java
tags: [clean-code, refactoring, java, maintainability, interview]
---

# Clean Code & Refactoring

> Clean code makes the next change easier and safer. The goal is clarity, not cleverness.

## Core principles

| Principle | Meaning | Warning sign |
|---|---|---|
| DRY | Avoid duplicated knowledge | Same business rule in many places |
| KISS | Prefer the simplest adequate solution | Unnecessary abstractions |
| YAGNI | Do not build speculative features | Code for requirements that do not exist |
| SoC | Separate different concerns | HTTP, business and SQL logic mixed |
| High cohesion | Related behavior stays together | Class has unrelated jobs |
| Low coupling | Minimize knowledge between modules | Small change breaks many modules |
| Composition over inheritance | Assemble behavior from collaborators | Deep fragile inheritance tree |

## Naming

Prefer names that reveal intent.

~~~java
// Weak
int d;
void process(List<Order> x) { }

// Clearer
int overdueDays;
void calculateMonthlyRevenue(List<Order> orders) { }
~~~

Avoid misleading abbreviations, vague names such as data/manager/helper, and names that require comments to explain them.

## Methods

- Keep one clear level of abstraction per method.
- Prefer small methods with meaningful names.
- Limit parameter count; use a request object when parameters form one concept.
- Avoid boolean flags that hide different behaviors.
- Return early for guard clauses when it improves readability.
- Keep side effects visible.

~~~java
// Clear guard clause
public Discount calculateDiscount(Customer customer) {
    if (customer == null) {
        throw new IllegalArgumentException("Customer is required");
    }
    if (!customer.isEligible()) {
        return Discount.none();
    }
    return discountPolicy.forCustomer(customer);
}
~~~

## Avoid primitive obsession

When a value has business meaning, consider a value object.

~~~java
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        if (amount.signum() < 0) {
            throw new IllegalArgumentException("Amount cannot be negative");
        }
    }
}
~~~

A value object can keep validation and meaning close to the value.

## Exceptions

- Use exceptions for exceptional conditions, not normal branching.
- Throw specific exceptions.
- Do not swallow exceptions.
- Preserve the cause when translating an exception.
- Handle errors at a layer that can make a useful decision.
- Do not expose stack traces or internal details to API clients.

~~~java
try {
    paymentGateway.charge(payment);
} catch (GatewayTimeoutException ex) {
    throw new PaymentUnavailableException("Payment provider timed out", ex);
}
~~~

## Immutability

Prefer immutable values when practical:
- Use final fields.
- Avoid exposing mutable internal collections.
- Return defensive copies or unmodifiable views.
- Use records for suitable data carriers.
- Keep mutable state local and controlled.

Immutability reduces accidental state changes and makes concurrency easier to reason about.

## Comments

Write comments to explain why a non-obvious decision exists, not to repeat what the code says. Remove outdated comments. Prefer expressive code over comments that explain unclear code.

## Refactoring workflow

1. Make sure behavior is covered by tests.
2. Identify one code smell.
3. Make one small change.
4. Run tests.
5. Review the diff.
6. Repeat.

Useful code smells:
- Long method
- Large class / God object
- Feature envy
- Primitive obsession
- Duplicated logic
- Long parameter list
- Shotgun surgery
- Speculative generality
- Deep nesting

## Refactoring example: replace conditional with polymorphism

~~~java
interface ShippingCost {
    BigDecimal calculate(Order order);
}

class StandardShipping implements ShippingCost {
    public BigDecimal calculate(Order order) {
        return new BigDecimal("30.00");
    }
}

class ExpressShipping implements ShippingCost {
    public BigDecimal calculate(Order order) {
        return new BigDecimal("70.00");
    }
}
~~~

Use this when shipping rules vary independently. A simple conditional is still fine when there are only a few stable cases.

## Code review checklist

- [ ] Does each class have a clear responsibility?
- [ ] Are names precise?
- [ ] Is business logic separated from infrastructure?
- [ ] Are edge cases handled?
- [ ] Are exceptions meaningful?
- [ ] Is mutable state limited?
- [ ] Are there unnecessary abstractions?
- [ ] Are duplicated business rules centralized?
- [ ] Are tests readable and useful?
- [ ] Is the change smaller than it needs to be?

## Interview questions

1. DRY vs WET: when can duplication be acceptable?
2. KISS vs abstraction?
3. What is high cohesion and low coupling?
4. What is primitive obsession?
5. How do you refactor safely?
6. Why prefer immutability?
7. When is a comment useful?

## Quick revision

> Readability first. Name intent. Keep responsibilities cohesive. Minimize coupling. Avoid speculative complexity. Refactor in small tested steps.

## Related

- [[Design Patterns]]
- [[../Architecture/SOLID Principles & OOP Design]]
- [[../Testing/JUnit & Mockito]]
