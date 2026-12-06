---
type: study-note
area: java
tags: [java, collections, streams, functional-programming, interview]
---

# 🧺 Collections & Functional Programming

> Choose the right data structure, then process data clearly.

## 1. Java Collections Framework

The framework provides interfaces and implementations for storing and processing groups of objects.

~~~mermaid
flowchart TB
  COL["Collection"]
  COL --> LIST["List"]
  COL --> SET["Set"]
  COL --> QUEUE["Queue / Deque"]
  MAP["Map — separate hierarchy"]
  LIST --> AL["ArrayList"]
  LIST --> LL["LinkedList"]
  SET --> HS["HashSet"]
  SET --> TS["TreeSet"]
  MAP --> HM["HashMap"]
  MAP --> CHM["ConcurrentHashMap"]
~~~

- **List:** ordered sequence; duplicates allowed.
- **Set:** unique elements.
- **Queue:** elements handled according to a queue policy.
- **Map:** key-value pairs; keys are unique. Map does not extend Collection.

## 2. ArrayList vs LinkedList

| Topic | ArrayList | LinkedList |
|---|---|---|
| Structure | Resizable array | Doubly linked list |
| Random access | Fast, O(1) | Slow, O(n) |
| Add at end | Amortized O(1) | O(1) |
| Insert/remove in middle | O(n) due to shifting | O(n) to reach position, then O(1) relinking |
| Memory | Usually lower overhead | More node overhead |

Use ArrayList by default for most list use cases. LinkedList is useful when its deque operations fit the workload; it is not automatically faster for inserts.

## 3. List vs Set

| List | Set |
|---|---|
| Keeps positional order | Ordering depends on implementation |
| Allows duplicates | No duplicate elements |
| Access by index | No index-based access |

## 4. HashSet vs TreeSet

| HashSet | TreeSet |
|---|---|
| Hash-table based | Tree-based (typically red-black tree) |
| No guaranteed iteration order | Sorted iteration order |
| Average O(1) add/contains | O(log n) add/contains |
| Allows one null | Natural ordering generally does not allow null |

TreeSet uses natural ordering or a Comparator. Its ordering must be consistent with equality for Set behavior to match expectations.

## 5. HashMap

A HashMap stores key-value pairs. It uses a key's hash code to locate a bucket and equality to find a matching key.

~~~java
Map<String, Integer> scores = new HashMap<>();
scores.put("Amina", 90);
scores.put("Yassine", 85);

int score = scores.getOrDefault("Amina", 0);
~~~

Important:
- One null key and multiple null values are allowed.
- It is not thread-safe for concurrent structural modification.
- A key should not change in a way that affects its equals/hashCode while stored.
- Collisions are handled inside buckets; modern implementations can treeify some heavily-collided buckets.

## 6. ConcurrentHashMap

ConcurrentHashMap is designed for concurrent access. It supports thread-safe operations without locking the entire map for every operation.

- Uses techniques such as CAS and fine-grained synchronization.
- Does not allow null keys or values.
- Individual operations are thread-safe; a sequence of separate operations is not automatically atomic.
- Use atomic methods such as `computeIfAbsent` when the operation must be coordinated.

## 7. Comparable vs Comparator

- **Comparable:** defines a class's natural ordering through `compareTo`.
- **Comparator:** defines an external or alternative ordering through `compare`.

~~~java
List<String> names = new ArrayList<>(
    List.of("Zara", "Ali", "Mona")
);

names.sort(Comparator.comparingInt(String::length));
~~~

Use Comparator when you need multiple sort rules without changing the class.

## 8. Functional programming

Functional programming emphasizes functions, transformations and avoiding unnecessary shared mutable state.

Benefits:
- Expresses data transformations clearly.
- Makes many operations easier to test.
- Can reduce side effects.
- Works naturally with Streams.

Java is not a purely functional language. It supports functional style alongside object-oriented programming.

## 9. Functional interfaces

A functional interface has exactly one abstract method (SAM). It may still contain default, static and Object-compatible methods.

Common interfaces:

| Interface | Main method | Purpose |
|---|---|---|
| Predicate<T> | `test(T)` | Check a condition |
| Function<T,R> | `apply(T)` | Convert a value |
| Consumer<T> | `accept(T)` | Use a value, return nothing |
| Supplier<T> | `get()` | Provide a value |
| Runnable | `run()` | Execute task |
| Comparator<T> | `compare(a,b)` | Compare values |

~~~java
@FunctionalInterface
interface Formatter {
    String format(String value);
}

Formatter upper = value -> value.toUpperCase();
System.out.println(upper.format("java"));
~~~

A functional interface can extend another interface if the inherited abstract methods still form one compatible abstract method after accounting for override-equivalent signatures.

## 10. Lambda expressions

A lambda is a concise implementation of a functional interface's abstract method.

~~~java
Predicate<Integer> isEven = n -> n % 2 == 0;
Function<String, Integer> length = text -> text.length();
~~~

**Relationship:** functional interface defines the target contract → lambda provides its implementation → Streams can use lambdas to describe operations.

## 11. Streams

A Stream processes a sequence of data through a pipeline. It does not store the data itself.

~~~mermaid
flowchart LR
  SRC["Collection"] --> SOURCE["stream()"]
  SOURCE --> INTER["filter / map / sorted"]
  INTER --> TERM["collect / count / reduce"]
  TERM --> RESULT["Result"]
~~~

~~~java
List<String> names = List.of("Ali", "Mona", "Amine");

List<String> result = names.stream()
    .filter(name -> name.length() > 3)
    .map(String::toUpperCase)
    .sorted()
    .toList();
~~~

- **Intermediate operations:** lazy; return another stream. Examples: filter, map, sorted.
- **Terminal operations:** trigger processing. Examples: collect, toList, count, reduce, forEach.
- A stream is generally consumed once.
- Prefer side-effect-free transformations.

## 12. Streams vs loops

| Streams | Loops |
|---|---|
| Declarative: describe the result | Imperative: describe each step |
| Convenient pipelines | Direct control and early exits |
| Can use parallel streams | Sequential unless concurrency is added |
| Can be less clear for complex branching | Often clearer for complex control flow |

Do not claim streams are always faster. Measure performance for important hot paths.

## 13. collect vs reduce

- **collect:** mutable reduction; accumulates elements into a result container such as a List or Map.
- **reduce:** combines elements into one value using an associative operation.

~~~java
int total = List.of(1, 2, 3).stream()
    .reduce(0, Integer::sum);

List<Integer> doubled = List.of(1, 2, 3).stream()
    .map(n -> n * 2)
    .collect(Collectors.toList());
~~~

For parallel reduction, the operation should be associative and compatible with the identity value.

## Interview questions

1. Why is Map not a subtype of Collection?
2. Why is ArrayList usually the default List?
3. How does HashMap use hashCode and equals?
4. Is ConcurrentHashMap fully safe for every multi-step workflow?
5. What makes an interface a functional interface?
6. Can a functional interface contain default methods?
7. What is lazy evaluation in Streams?
8. What is the difference between map and flatMap?
9. When would you use collect instead of reduce?
10. Are parallel streams always faster?

## Common mistakes

- Assuming HashSet preserves insertion order. Use LinkedHashSet for that.
- Assuming LinkedList insertion is always O(1); locating the position costs time.
- Modifying a collection from inside a stream pipeline.
- Reusing a consumed Stream.
- Using reduce to build a mutable collection when collect is the correct tool.
- Assuming ConcurrentHashMap makes a multi-call business operation atomic.

## Quick revision

> **List:** ordered, duplicates. **Set:** unique. **Map:** key-value.  
> **HashMap:** hash + equality; not thread-safe.  
> **Lambda:** implementation of a functional interface.  
> **Stream:** source → intermediate operations → terminal operation.  
> **collect:** container. **reduce:** one combined result.

## Practice quiz

1. Which collection keeps sorted unique elements? **TreeSet.**
2. Which interface checks a condition? **Predicate.**
3. Which stream operation transforms each item? **map.**
4. Which operation starts stream processing? **A terminal operation.**
5. Is ConcurrentHashMap allowed to store null? **No.**

## Related notes

- [[Java Core]]
- [[Multithreading & Concurrency]]
