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


---

## 📰 Tech News & Things to Know
<small>Edition: 6 December 2026 · Quick tech briefing</small>

> A short newspaper section to help you stay updated. These are selected updates, not a complete list of everything happening in tech.

### ☕ Java & JVM

**1. JDK 28 feature set is now frozen**
- **Date:** 5 December 2026
- JDK 28 has entered Rampdown Phase 1. Its feature set is now frozen, so the focus moves toward stabilization and fixing issues.
- **Why it matters:** It is a good time to start watching the release notes and testing early builds if you maintain Java applications.
- Source: [Inside Java — Everything Great in JDK 28](https://inside.java/2026/12/05/inside-java-newscast-118/)

**2. Quarkus 4.0 has arrived**
- **Date:** 2 December 2026
- Quarkus 4.0 is a major release in the Java framework ecosystem.
- **Why it matters:** Even if you mainly use Spring Boot, knowing what other Java frameworks are doing helps you understand the wider backend ecosystem.
- Source: [InfoQ — Java news and updates](https://www.infoq.com/java/)

### 🍃 Spring & AI

**3. Spring AI Agent is being introduced**
- **Date:** 3 December 2026
- Spring's experimental project introduces an `Agent<I, O>` abstraction for building AI agent workflows with Java and Kotlin. It builds on Spring AI and is still incubating.
- **Why it matters:** Java developers are getting more ways to build AI-powered features inside familiar JVM applications. It is worth exploring, but it is not something to adopt blindly in production.
- Source: [This Week in Spring — 1 December 2026](https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026/)

**4. Spring AI 2.1 brings more AI features to Spring developers**
- **Date:** 1 December 2026
- The Spring roundup highlights tools such as RAG, tool calling, session memory, MCP support and observability.
- **Why it matters:** These features connect normal backend development with AI assistants, document search and automated workflows.
- Source: [This Week in Spring](https://spring.io/blog/2026/12/01/this-week-in-spring-december-1st-2026/)

### 🔐 Security

**5. Java4Shell: a Java runtime security issue**
- **Date:** 17 November 2026
- A serious vulnerability was disclosed in parts of the OpenJDK HotSpot runtime. Security teams advised organizations to check and update affected Java runtimes.
- **Why it matters:** Security is not only about your application dependencies. The JDK and the runtime inside Docker images also need to be tracked and patched.
- **Takeaway:** When checking a Java service, check its actual runtime version too — including the runtime bundled inside its container image.
- Sources: [CISA alert](https://www.cisa.gov/news-events/alerts/2026/11/17/critical-java-vulnerability-requires-immediate-patching) · [Cloud Security Alliance research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/11/CSA_research_note_java4shell_cve_2026_114938_20261119-csa-styled.pdf)

### 🧰 One tool / idea worth knowing

**MCP — Model Context Protocol**
- MCP is a standard that lets AI applications connect to external tools and data sources through a shared protocol.
- **Why it matters:** It is becoming part of the conversation around AI agents and developer tools. As a backend engineer, understand the basics: clients, servers, tools, resources and permissions.
- Further reading: [Spring AI documentation](https://docs.spring.io/spring-ai/reference/)

---

### ⚡ 60-second recap

| Topic | What to remember |
|---|---|
| JDK 28 | Feature set frozen; stabilization phase |
| Quarkus 4 | New major Java framework release |
| Spring AI Agent | Experimental Java/Kotlin agent building blocks |
| Spring AI 2.1 | RAG, tools, memory, MCP and observability |
| Java4Shell | Track and patch the Java runtime, not just app dependencies |
| MCP | A shared way for AI apps to connect to tools and data |

<details>
<summary>Quick news check</summary>

1. Why should you check the JDK inside a Docker image?
2. Is Spring AI Agent ready to adopt blindly in production?
3. What problem does MCP help solve?

**Answers**
1. The image may contain its own Java runtime, which can have separate updates.
2. No. It is an experimental project and should be evaluated carefully.
3. It gives AI applications a shared way to connect to external tools and data.

</details>

<small>News checked for this edition on 6 December 2026. Always open the original source for full details and verify release or security guidance before making production changes.</small>

<small>End of Day 001 · Next: Java parameter passing — why Java is always pass-by-value.</small>
