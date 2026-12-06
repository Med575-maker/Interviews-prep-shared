---
type: study-note
area: java
tags: [java, threads, concurrency, async, interview]
---

# ⚙️ Multithreading & Concurrency

> Run tasks safely and efficiently when work can happen at the same time.

## 1. What is multithreading?

A process can contain multiple threads. Each thread has its own call stack, while threads in the same process share the heap.

- **Concurrency:** tasks make progress during overlapping periods.
- **Parallelism:** tasks execute at the same time on different execution resources.
- More threads do not automatically mean better performance.

~~~mermaid
flowchart TB
  P["Java process"] --> H["Shared heap"]
  P --> T1["Thread 1"]
  P --> T2["Thread 2"]
  P --> T3["Thread 3"]
  T1 --> S1["Own stack"]
  T2 --> S2["Own stack"]
  T3 --> S3["Own stack"]
~~~

## 2. Thread lifecycle

~~~mermaid
stateDiagram-v2
  [*] --> NEW
  NEW --> RUNNABLE: start()
  RUNNABLE --> BLOCKED: waiting for monitor lock
  BLOCKED --> RUNNABLE: lock acquired
  RUNNABLE --> WAITING: wait / join
  WAITING --> RUNNABLE: notify / completion
  RUNNABLE --> TIMED_WAITING: sleep / timed wait
  TIMED_WAITING --> RUNNABLE: timeout / signal
  RUNNABLE --> TERMINATED: run ends
~~~

Java's official Thread states include NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING and TERMINATED. “Running” is generally represented within RUNNABLE, not as a separate Java Thread.State.

## 3. start() vs run()

- `start()` asks the JVM to start a new thread; the new thread executes `run()`.
- Calling `run()` directly is an ordinary method call on the current thread.

~~~java
Thread thread = new Thread(() ->
    System.out.println(Thread.currentThread().getName())
);

thread.start(); // new thread
// thread.run(); // current thread, if called directly
~~~

## 4. Race conditions and synchronization

A race condition happens when the result depends on unpredictable timing between threads.

~~~java
class Counter {
    private int value = 0;

    synchronized void increment() {
        value++;
    }

    synchronized int getValue() {
        return value;
    }
}
~~~

`synchronized`:
- Allows only one thread at a time to hold the same monitor lock.
- Provides visibility guarantees when threads enter and exit the same monitor.
- Can protect a critical section.

Other tools:
- `Lock` / `ReentrantLock`
- Atomic classes such as `AtomicInteger`
- Concurrent collections
- Immutable objects and message passing

## 5. volatile vs synchronized

| volatile | synchronized |
|---|---|
| Ensures visibility and ordering for a variable | Provides mutual exclusion and visibility |
| Does not make compound operations atomic | Protects compound critical sections |
| No monitor lock | Uses monitor locking |

`volatile int count; count++` is still not an atomic increment.

## 6. ExecutorService

Prefer managing tasks through executors rather than manually creating many threads.

~~~java
ExecutorService executor = Executors.newFixedThreadPool(4);

Future<Integer> future = executor.submit(() -> 10 + 20);
Integer result = future.get();

executor.shutdown();
~~~

Choose pool size based on workload and resource limits. Always shut down executors you own.

## 7. CompletableFuture

CompletableFuture composes asynchronous computations and handles their results.

~~~java
CompletableFuture<String> userFuture =
    CompletableFuture.supplyAsync(() -> loadUser());

CompletableFuture<String> result =
    userFuture.thenApply(user -> "Hello " + user)
        .exceptionally(error -> "Fallback");

String value = result.join();
~~~

- `thenApply` transforms a result.
- `thenCompose` chains another asynchronous stage.
- `thenCombine` combines independent stages.
- `exceptionally` handles an error with a fallback.
- Async methods use an executor; by default many use the common ForkJoinPool.

## 8. Spring Boot: @Async

Enable async processing and execute a method through a Spring-managed proxy.

~~~java
@Configuration
@EnableAsync
class AsyncConfig { }

@Service
class ReportService {
    @Async
    public CompletableFuture<String> generate() {
        return CompletableFuture.completedFuture("done");
    }
}
~~~

Important:
- Configure a suitable TaskExecutor and pool limits.
- Calls should normally come from another Spring bean; self-invocation does not pass through the proxy.
- Exceptions in a returned CompletableFuture can be observed by the caller.
- Do not block request threads unnecessarily.

## 9. Common concurrency problems

- **Deadlock:** threads wait forever for locks held by each other.
- **Starvation:** a thread rarely gets access to resources.
- **Race condition:** timing changes the result.
- **Visibility issue:** one thread does not see another thread's update as expected.
- **Thread exhaustion:** too many tasks occupy a limited pool.

## Interview questions

1. What is the difference between concurrency and parallelism?
2. What does start() do that run() does not?
3. What is a race condition?
4. What does synchronized guarantee?
5. Why does volatile not make count++ safe?
6. Why use ExecutorService?
7. What is the difference between thenApply and thenCompose?
8. How does @Async work in Spring?
9. Why can self-invocation break @Async?
10. What is a deadlock?

## Common mistakes

- Creating an unbounded number of threads.
- Assuming synchronized on two different objects uses the same lock.
- Assuming volatile makes every operation atomic.
- Calling CompletableFuture.get() or join() too early and blocking the caller.
- Forgetting executor shutdown and error handling.
- Expecting @Async to work on a self-invoked method.

## Quick revision

> **start():** new thread. **run():** normal call if invoked directly.  
> **synchronized:** mutual exclusion + visibility.  
> **volatile:** visibility/order, not compound atomicity.  
> **ExecutorService:** manages task execution.  
> **CompletableFuture:** composes async stages.  
> **@Async:** Spring proxy-based asynchronous method execution.

## Practice quiz

1. Is RUNNING a separate Thread.State? **No; it is represented by RUNNABLE.**
2. Does volatile make i++ atomic? **No.**
3. What prevents two threads entering the same synchronized monitor section? **The monitor lock.**
4. What chains a stage that returns another CompletionStage? **thenCompose.**
5. Why might @Async fail inside the same class? **Self-invocation bypasses the Spring proxy.**

## Related notes

- [[Collections & Functional Programming]]
- [[Design Patterns]]
- [[Spring/Spring Boot]]
