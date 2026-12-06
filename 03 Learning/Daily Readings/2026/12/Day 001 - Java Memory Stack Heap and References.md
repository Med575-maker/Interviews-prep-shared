---
tags: [daily-reading, java, jvm, memory, backend]
day: 1
difficulty: beginner
reading-time: 15-min
---

# Day 001 — Java Memory: Stack, Heap, and Object References

<small>Topic: Java & JVM · Level: Beginner · Reading time: 15 minutes</small>

## 1. The main idea

When a Java program runs, it needs memory to store information.

Two important memory areas are:

- **Stack:** stores method calls and local variables.
- **Heap:** stores objects and arrays.

You do not normally choose where Java puts each object. The JVM manages this for you.

Understanding the difference helps you debug bugs, understand performance, and write safer code.

## 2. The stack

Think of the stack as a set of small workspaces used by methods.

When a method is called, the JVM creates a stack frame for that call. The frame contains information such as:

- Local primitive variables, such as `int` and `boolean`.
- Local reference variables.
- Information needed to continue the method.

When the method finishes, its stack frame is removed.

Example:

```java
public void calculate() {
    int age = 25;
    double price = 19.99;
}
```

The local variables `age` and `price` belong to this method call. Their values are stored as part of its stack frame.

Each thread has its own stack. This is one reason local variables are usually safe from direct access by other threads.

## 3. The heap

The heap is the memory area where Java objects and arrays are allocated.

Example:

```java
public void createUser() {
    User user = new User("Sam");
}
```

There are two different things here:

- The local variable `user` is a reference variable in the method's stack frame.
- The actual `User` object is allocated on the heap.

The reference points to the object. It is not the object itself.

A simplified picture:

```text
STACK                         HEAP
+------------------+          +------------------+
| user             | -------> | User object      |
| reference        |          | name = "Sam"     |
+------------------+          +------------------+
```

This is a simplified model, but it is useful for understanding Java programs.

## 4. References: the important detail

A reference lets your code access an object.

Look at this example:

```java
User first = new User("Sam");
User second = first;

second.setName("Alex");

System.out.println(first.getName()); // Alex
```

Why does it print `Alex`?

Because `first` and `second` refer to the same object. You did not create a second user. You copied the reference.

Another example:

```java
User first = new User("Sam");
User second = new User("Alex");

second = first;
```

Now both variables refer to the first object. The second object may become eligible for garbage collection if nothing else refers to it.

**Remember:** assigning an object variable usually copies the reference, not the object.

## 5. What happens when a method is called?

```java
public void process() {
    User user = new User("Sam");
    update(user);
}

private void update(User user) {
    user.setName("Alex");
}
```

Step by step:

1. `process()` gets a stack frame.
2. A `User` object is created on the heap.
3. The local variable `user` refers to that object.
4. `update()` gets a new stack frame.
5. Its parameter receives a copy of the reference.
6. Both references point to the same object.
7. The object's name changes to `Alex`.
8. `update()` finishes and its stack frame is removed.

The object can remain on the heap after the method finishes. It can be collected later when it is no longer reachable.

## 6. Garbage collection

Java has a garbage collector (GC).

Its job is to find heap objects that the running program can no longer reach, then reclaim their memory.

Example:

```java
User user = new User("Sam");
user = null;
```

If no other reference points to that object, it becomes eligible for garbage collection.

Important points:

- Setting a variable to `null` does not immediately destroy an object.
- You cannot predict the exact moment when GC will run.
- Objects that are still reachable cannot be collected.
- A memory leak can still happen in Java if your program keeps references to objects it no longer needs.

## 7. Common mistakes

**Mistake 1: Thinking the reference is the object**

A variable such as `User user` holds a reference. The object is a separate thing.

**Mistake 2: Thinking local objects always disappear when a method ends**

The local reference disappears with the stack frame, but the object may stay alive if another part of the program still refers to it.

**Mistake 3: Thinking Java has no memory leaks**

Java manages memory, but your code can accidentally keep objects reachable. For example, a static collection that grows forever can retain objects.

## 8. Real-world engineering example

Imagine a Spring Boot service that stores every request in a static list for debugging:

```java
private static final List<RequestData> requests = new ArrayList<>();

public void record(RequestData request) {
    requests.add(request);
}
```

If the list never removes old entries, it keeps references to them. The garbage collector cannot reclaim those objects.

Over time, memory usage can grow until the application becomes slow or runs out of memory.

The lesson: memory problems are not always caused by the JVM. Sometimes the application keeps data alive by mistake.

## 9. What to remember

- The **stack** stores method-call frames and local variables.
- The **heap** stores objects and arrays.
- Object variables hold references to objects.
- Copying a reference does not copy the object.
- An object can outlive the method that created it.
- Garbage collection reclaims unreachable objects, but not immediately.
- Keeping unnecessary references can cause memory leaks.

---

## 10. Check your knowledge

Try to answer before reading the explanations.

1. Where is a local `int` variable stored in the simplified JVM memory model?
2. Where is an object created with `new` allocated?
3. If `User b = a;`, do you have two objects or two references to one object?
4. Does setting a reference to `null` immediately run garbage collection?
5. Why can a static list cause a memory leak?

<details>
<summary>Show answers</summary>

1. In the method's stack frame.
2. On the heap.
3. Two references to the same object.
4. No. It only removes that reference. GC timing is controlled by the JVM.
5. The static list can keep references to objects, making them reachable and preventing collection.

</details>

## 11. Practical exercise

Create a small Java class called `User` with a `name` field and getter/setter.

Then:

1. Create one `User` object and assign it to `first`.
2. Assign `first` to `second`.
3. Change the name using `second`.
4. Print the name using `first`.
5. Create a second `User` object and compare the references using `==`.
6. Set one reference to `null`. Explain whether the object can still be reached.

**Extra challenge:** Write a method that receives a `User` reference and changes the object's name. Then explain why the caller sees the change.

## 12. Interview practice

Explain this in your own words:

> What is the difference between stack memory and heap memory in Java, and how do object references work?

Try to answer in 60–90 seconds. Focus on the difference between a reference and the object itself.

---

*End of Day 001. Next reading: Java parameter passing and why Java is always pass-by-value.*
