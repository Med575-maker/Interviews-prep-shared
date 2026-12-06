---
type: study-note
area: java
tags: [java, core, oop, jvm, interview]
---

# ☕ Java Core

> The language fundamentals interviewers expect you to explain clearly.

## 1. Object-oriented programming

### The four main principles

| Principle | Meaning | Example |
|---|---|---|
| Encapsulation | Keep state private and expose safe operations | private fields + methods |
| Inheritance | Reuse and specialize a parent class | `extends` |
| Polymorphism | Same contract, different behavior | overriding |
| Abstraction | Expose what an object does, hide how | interface / abstract class |

### Inheritance and polymorphism

~~~java
class Animal {
    void speak() {
        System.out.println("Some sound");
    }
}

class Dog extends Animal {
    @Override
    void speak() {
        System.out.println("Woof");
    }
}

Animal animal = new Dog();
animal.speak(); // Woof
~~~

- **Compile-time polymorphism:** method overloading; selected from the declared argument types.
- **Runtime polymorphism:** method overriding; selected from the actual object type.

**Common mistake:** Java classes have single inheritance. A class can implement multiple interfaces.

## 2. Abstract class vs interface

| Feature | Abstract class | Interface |
|---|---|---|
| Constructor | Yes | No instance constructor |
| Instance state | Yes | No instance fields |
| Methods | Abstract and concrete | Abstract, default, static, private |
| Inheritance | Extend one class | Implement many interfaces |
| Best use | Shared base state/behavior | Shared capability/contract |

~~~java
interface Payable {
    void pay();
    default void printReceipt() {
        System.out.println("Receipt");
    }
    static boolean isSupported() {
        return true;
    }
}

abstract class Employee {
    private final String name;
    protected Employee(String name) { this.name = name; }
    abstract double calculateSalary();
}
~~~

If two interfaces declare the same abstract method signature, one implementation can satisfy both. If conflicting **default** methods exist, the class must override the method and resolve the conflict.

## 3. The `final` keyword

- **Variable:** can be assigned only once.
- **Method:** cannot be overridden.
- **Class:** cannot be extended.

~~~java
final class Constants { }
final int limit = 10;

final List<String> names = new ArrayList<>();
names.add("A");          // allowed
// names = new ArrayList<>(); // not allowed
~~~

A final reference cannot point to another object. It does not make the referenced object immutable.

## 4. Access modifiers

| Modifier | Same class | Same package | Subclass outside package | Other package |
|---|---:|---:|---:|---:|
| `public` | Yes | Yes | Yes | Yes |
| `protected` | Yes | Yes | Yes* | No |
| package-private (no keyword) | Yes | Yes | No | No |
| `private` | Yes | No | No | No |

*Outside the package, protected access is available through subclass rules; it is not unrestricted access to every instance.

## 5. `==`, `equals()` and `hashCode()`

- `==` compares primitive values, but for objects it compares references.
- `equals()` compares logical equality when a class implements it.
- Equal objects must have the same `hashCode()`.
- Same hash code does **not** guarantee equal objects.

~~~java
String a = new String("java");
String b = new String("java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
~~~

Hash-based collections use the hash code to find a bucket, then use equality to identify the matching key.

## 6. Strings and memory

### String pool

String literals are interned so identical literals can share a pooled String object.

~~~java
String a = "hello";
String b = "hello";
String c = new String("hello");

System.out.println(a == b); // true
System.out.println(a == c); // false
~~~

`new String("hello")` creates a distinct String object. The literal may also be present in the pool.

### Heap vs stack

~~~mermaid
flowchart TB
  JVM["JVM process"]
  JVM --> STACK["Thread stacks"]
  JVM --> HEAP["Heap"]
  STACK --> FRAME["Method frames / local variables"]
  FRAME --> REF["Object references"]
  HEAP --> OBJ["Objects and arrays"]
  HEAP --> POOL["String pool (within heap)"]
  REF -. points to .-> OBJ
~~~

- **Stack:** per-thread method frames, local primitive values and references.
- **Heap:** objects and arrays; shared by threads.
- **String pool:** a pool of interned strings stored in the heap in modern Java.

Do not say that every local variable is always on the stack in every optimized execution; the JVM may optimize allocations.

## 7. `String` vs `StringBuilder` vs `StringBuffer`

| Type | Mutable? | Thread-safe? | Typical use |
|---|---|---|---|
| String | No | Safe to share because immutable | Fixed text |
| StringBuilder | Yes | No | Building text in one thread |
| StringBuffer | Yes | Yes, synchronized methods | Legacy shared mutable text |

`String` is final and immutable. Immutability helps safe sharing, caching and security.

## 8. JVM, JRE and JDK

~~~mermaid
flowchart TB
  JDK["JDK — development tools"]
  JRE["Runtime libraries and runtime environment"]
  JVM["JVM — executes bytecode"]
  JDK --> JRE --> JVM
~~~

- **JVM:** loads and executes bytecode.
- **JRE:** conceptually the JVM plus runtime libraries.
- **JDK:** development tools such as the compiler plus runtime components.

Modern Java distributions package these differently, so JRE is not always a separate download.

## 9. Garbage collection

The garbage collector reclaims heap memory occupied by objects that are no longer reachable from GC roots.

~~~mermaid
flowchart LR
  A["GC roots"] --> B["Reachability analysis"]
  B --> C["Unreachable objects"]
  C --> D["Memory reclaimed"]
~~~

- GC is automatic, but its exact timing is not guaranteed.
- Objects can become eligible when no live path reaches them.
- Do not rely on finalization for resource cleanup. Use try-with-resources for files, sockets and similar resources.

## 10. Optional

`Optional<T>` represents a value that may be present or absent. It is useful mainly as a return type when absence is expected.

~~~java
Optional<User> findUser(long id) {
    return repository.findById(id);
}

String name = findUser(1L)
    .map(User::getName)
    .orElse("Unknown");
~~~

Avoid calling `get()` without checking presence. Optional is not a replacement for every nullable field or method parameter.

## 11. Java 8 and Java 17 highlights

**Java 8**
- Lambda expressions and functional interfaces
- Streams API
- Optional
- Default and static interface methods
- New Date/Time API

**Java 17**
- Records (finalized in Java 16)
- Sealed classes (finalized in Java 17)
- Pattern matching for `instanceof`
- Text blocks
- Switch expressions (finalized in Java 14)

Java 17 is an LTS release. Do not describe every preview feature as a finalized Java 17 feature.

## 12. Reactive programming

Reactive programming models asynchronous data flows and reacts to events. In Spring, WebFlux with Project Reactor supports non-blocking request handling.

- **Non-blocking:** a thread does not need to wait while I/O is pending.
- **Backpressure:** a consumer can control how much data it receives.
- **Mono:** zero or one item.
- **Flux:** zero to many items.

Reactive code is useful for high-concurrency I/O workloads, but it adds complexity. It does not automatically make CPU-heavy work faster.

## 12. Exceptions

An exception interrupts normal program flow. Java uses exceptions to report and handle errors.

| Type | Meaning | Examples |
|---|---|---|
| Checked | Must be caught or declared | IOException, SQLException |
| Unchecked | RuntimeException and its subclasses; not required to be caught or declared | NullPointerException, IllegalArgumentException |
| Error | Serious JVM or environment problem; usually not handled by application code | OutOfMemoryError |

~~~java
try {
    readFile();
} catch (IOException ex) {
    log.error("Could not read file", ex);
} finally {
    // Cleanup that should normally happen
}
~~~

- **try:** code that may fail.
- **catch:** handles a matching exception.
- **finally:** normally runs when control leaves the try/catch, whether or not an exception occurred.
- **throw:** throws an exception.
- **throws:** declares exceptions a method may pass to its caller.

Multiple catch blocks are allowed. Catch more specific exceptions before more general ones.

~~~java
try {
    process();
} catch (IOException | SQLException ex) {
    log.error("I/O or database problem", ex);
}
~~~

Multi-catch alternatives cannot be related by subclassing. Use a shared parent catch when one alternative is a subtype of another.

**When might finally not run?**
- The JVM exits abruptly, for example through `System.exit()`.
- The process or JVM crashes or is forcibly terminated.
- The thread never leaves the try block, for example an infinite loop.

Use try-with-resources for AutoCloseable resources such as streams and database resources.

## 13. Generics

Generics let classes, interfaces and methods work with types while keeping compile-time type safety.

~~~java
List<String> names = new ArrayList<>();
names.add("Mona");
// names.add(10); // compile-time error
String first = names.get(0);
~~~

### Generics vs Object vs wildcard

| Form | Meaning |
|---|---|
| `Object` | General supertype; values often need casting |
| `List<String>` | A list whose elements are Strings |
| `List<?>` | A list of some unknown element type |

~~~java
Object value = "hello";
String text = (String) value; // cast required

List<?> values = List.of("A", "B");
Object firstValue = values.get(0);
// values.add("C"); // not allowed (except null)
~~~

### Bounded wildcards

- `? extends T`: read values as T; useful when a structure produces T values.
- `? super T`: safely add T values; useful when a structure consumes T values.

~~~java
static double sum(List<? extends Number> numbers) {
    return numbers.stream()
        .mapToDouble(Number::doubleValue)
        .sum();
}

static void addDefaults(List<? super Integer> target) {
    target.add(10);
}
~~~

Remember **PECS**: Producer Extends, Consumer Super.

Generic types are invariant: `List<Integer>` is not a subtype of `List<Number>`, even though Integer extends Number.

## Interview questions

1. What is the difference between abstraction and encapsulation?
2. Can an abstract class have a constructor? Why?
3. Can a final object change its internal state?
4. Why should `equals()` and `hashCode()` be consistent?
5. What is the difference between `==` and `equals()`?
6. Where is the String pool stored?
7. When would you choose StringBuilder over StringBuffer?
8. What makes an object eligible for garbage collection?
9. What is the difference between JDK and JVM?
10. What problem does Optional solve?

## Common mistakes

- Saying `==` always compares values.
- Saying a final reference makes its object immutable.
- Saying HashMap uses only `hashCode()` and never `equals()`.
- Saying GC immediately frees an object after it becomes unreachable.
- Treating reactive programming as the same thing as multithreading.

## Quick revision

> **OOP:** encapsulation, inheritance, polymorphism, abstraction.  
> **String:** immutable; literals can be pooled.  
> **Memory:** stack frames + heap objects; pool is in heap.  
> **JDK:** development; JVM: bytecode execution.  
> **GC:** reclaims unreachable heap objects.

## Practice quiz

1. Two different objects return the same hash code. Must they be equal? **No.**
2. Can a final List accept new elements? **Yes, if the reference points to a mutable list.**
3. Which method is chosen at runtime in overriding? **The implementation on the actual object.**
4. Is StringBuilder thread-safe? **No.**
5. Does Optional guarantee that a value is present? **No.**

## Related notes

- [[Collections & Functional Programming]]
- [[Multithreading & Concurrency]]
- [[Design Patterns]]
- [[Spring/Spring Boot]]
