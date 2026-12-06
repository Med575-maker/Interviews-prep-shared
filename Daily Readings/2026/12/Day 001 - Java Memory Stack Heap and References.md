---
tags: [daily-reading, java, jvm, memory, backend]
day: 1
difficulty: beginner
reading-time: 15-min
---

# Day 001 — Java Memory
<small>Java & JVM · Beginner · 15 minutes</small>

> [!abstract] Today's goal
> Understand **Stack**, **Heap**, **References**, and **Garbage Collection**.
>
> **One key idea:** a reference is not the object. It points to the object.

## 🧭 The big picture

~~~mermaid
flowchart TB
    JVM["Java program / JVM"]
    JVM --> STACK["STACK"]
    JVM --> HEAP["HEAP"]
    STACK --> FRAMES["Method call frames"]
    FRAMES --> LOCAL["Local variables + references"]
    HEAP --> OBJECTS["Objects + arrays"]
    LOCAL -. "reference points to" .-> OBJECTS
~~~

| Stack | Heap |
|---|---|
| Method call frames | Objects and arrays |
| Local variables / references | Object data |
| Each thread has its own stack | Shared heap for JVM threads |
| Frame is removed when call ends | Object stays while reachable |

*This is a learning model. The JVM can optimize how values are stored.*

---

## 1. Stack — a workspace for each method

When a method is called, Java creates a **stack frame** for that call.

A frame can contain:
- Local primitive values, like **int**.
- Local object references.
- Data needed to continue the method.

When the method ends, its frame is removed.

~~~java
void calculate() {
    int age = 25;
    double price = 19.99;
}
~~~

**Picture it:**

~~~text
STACK
┌──────────────────────┐
│ calculate() frame    │
│ age   = 25           │
│ price = 19.99        │
└──────────────────────┘
~~~

<details>
<summary>Quick check</summary>

**What happens to this frame when calculate() ends?**

It is removed from that thread's stack.
</details>

## 2. Heap — where objects live

Objects and arrays are allocated on the **heap**.

~~~java
void createUser() {
    User user = new User("Sam");
}
~~~

There are two separate things:

1. **user** is a local reference in the method frame.
2. **new User("Sam")** creates an object on the heap.

~~~mermaid
flowchart LR
    subgraph S["STACK"]
      R["user (reference)"]
    end
    subgraph H["HEAP"]
      O["User object - name: Sam"]
    end
    R -->|"points to"| O
~~~

**Remember:** the reference is like an address on a map. The object is the place it points to.

## 3. References — the most important part

Look at this:

~~~java
User first = new User("Sam");
User second = first;

second.setName("Alex");

System.out.println(first.getName()); // Alex
~~~

Why does it print **Alex**?

Because both variables point to the **same object**.

~~~mermaid
flowchart TB
    F["first"] --> U["One User object - name: Alex"]
    S["second"] --> U
~~~

You copied the reference. You did **not** copy the object.

### Two references vs two objects

~~~java
User first = new User("Sam");
User second = new User("Alex");
~~~

~~~mermaid
flowchart TB
    F["first"] --> A["User: Sam"]
    S["second"] --> B["User: Alex"]
~~~

Now there are two different objects.

<details>
<summary>Quick check</summary>

For **User second = first;**, how many objects were created by that line?

**Zero.** It only copies the reference.
</details>

---

## 4. What happens during a method call?

~~~java
void process() {
    User user = new User("Sam");
    update(user);
}

void update(User user) {
    user.setName("Alex");
}
~~~

Follow the flow:

~~~mermaid
sequenceDiagram
    participant P as process()
    participant U as update()
    participant H as Heap
    P->>H: Create User("Sam")
    P->>U: Pass a copy of the reference
    U->>H: Change the same object's name
    Note over H: User name is now Alex
    U-->>P: Method ends; update frame is removed
~~~

1. **process()** gets a stack frame.
2. A User object is created on the heap.
3. **user** points to that object.
4. **update()** gets its own frame.
5. Java passes a **copy of the reference**.
6. Both references point to the same object.
7. The object's name changes to Alex.
8. The **update()** frame is removed.

**Important:** Java is always pass-by-value. For an object, the copied value is the reference.

The object can stay alive after **process()** ends if another part of the program can still reach it.

---

## 5. Garbage Collection (GC)

The garbage collector reclaims memory used by objects that are **no longer reachable**.

~~~java
User user = new User("Sam");
user = null;
~~~

If no other reference points to the object, it becomes eligible for garbage collection.

~~~mermaid
flowchart TD
    A["Object created"] --> B{"Any reachable reference?"}
    B -->|"Yes"| C["Object stays alive"]
    B -->|"No"| D["Eligible for GC"]
    D --> E["GC may reclaim its memory later"]
~~~

Keep these in mind:
- Setting a reference to **null** does **not** destroy the object immediately.
- GC decides when to reclaim eligible objects.
- Reachable objects cannot be collected.
- Java can still have memory leaks.

## 6. Real-world example — a memory leak

Imagine a Spring Boot service that stores every request in a static list:

~~~java
private static final List<RequestData> requests =
        new ArrayList<>();

public void record(RequestData request) {
    requests.add(request);
}
~~~

If old requests are never removed, the list keeps references to them.

~~~mermaid
flowchart TD
    LIST["Static requests list"] --> R1["Request 1"]
    LIST --> R2["Request 2"]
    LIST --> R3["Request 3"]
    R1 --> KEEP["Objects stay reachable"]
    R2 --> KEEP
    R3 --> KEEP
    KEEP --> NOGC["GC cannot reclaim them"]
    NOGC --> MEM["Memory usage can keep growing"]
~~~

**The problem:** the objects are still reachable, even if the application no longer needs them.

**Possible fix:** remove old entries, limit the list size, or use a suitable bounded storage approach.

---

## 🧠 One-minute recap

~~~text
STACK  = method frames + local variables
HEAP   = objects + arrays
REF    = points to an object
GC     = reclaims unreachable objects
LEAK   = code keeps unwanted objects reachable
~~~

If you remember only one thing:

> **Two variables can point to one object. Copying a reference does not copy the object.**

## 🎯 Quick knowledge check

Try these without looking back.

1. What does a stack frame represent?
2. Where are objects allocated?
3. What happens when **User b = a;** runs?
4. Does **user = null;** immediately delete the object?
5. Why can a static list cause a memory leak?

<details>
<summary>Show answers</summary>

1. A method call's workspace on the thread's stack.
2. On the heap.
3. The reference is copied. Both variables point to the same object.
4. No. It removes one reference. GC may reclaim the object later if it is unreachable.
5. The list keeps references to objects, so they remain reachable.

</details>

## 🧪 Small practical exercise

Create a **User** class with a **name** field, getter, and setter.

Do these 4 steps:

1. Create **first** with the name Sam.
2. Set **second = first**.
3. Change the name through **second**.
4. Print the name through **first**.

**Expected result:** Alex.

Then create a second User object. Compare the two references with **==**.

<details>
<summary>Extra challenge (optional)</summary>

Write an **update(User user)** method that changes the name. Call it from another method.

Explain why the caller sees the changed name, even though Java passes arguments by value.

</details>

## 💬 Interview practice

Answer in your own words:

**“What is the difference between stack and heap memory in Java? How do object references work?”**

Aim for 3 points:
- What the stack stores.
- What the heap stores.
- Why two references can point to the same object.

---

<small>End of Day 001 · Next: Java parameter passing — why Java is always pass-by-value.</small>
