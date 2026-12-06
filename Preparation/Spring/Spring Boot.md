---
type: study-note
area: spring
tags: [spring, spring-boot, dependency-injection, rest, interview]
---

# 🍃 Spring Boot

> Build Spring applications with less manual configuration.

## 1. What is Spring and Spring Boot?

- **Spring Framework:** provides core features such as dependency injection, AOP, transactions and web support.
- **Spring Boot:** builds on Spring and simplifies setup with auto-configuration, starters, externalized configuration and embedded servers.

Spring Boot does not replace Spring. It makes Spring applications easier to configure and run.

## 2. @SpringBootApplication

Combines three annotations:

~~~java
@SpringBootConfiguration
@EnableAutoConfiguration
@ComponentScan
~~~

- **@SpringBootConfiguration:** specialized configuration class.
- **@EnableAutoConfiguration:** configures beans based on classpath, properties and existing beans.
- **@ComponentScan:** finds components in the package and subpackages by default.

Place the main application class in a root package above the components you want scanned.

## 3. IoC and Dependency Injection

- **IoC:** the framework controls object creation and lifecycle instead of application code creating everything manually.
- **DI:** dependencies are supplied to an object, usually through its constructor.

~~~java
@Service
class OrderService {
    private final OrderRepository repository;

    OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
~~~

Prefer constructor injection. It makes dependencies explicit, supports immutability and simplifies unit testing.

~~~mermaid
flowchart TB
  APP["Spring Application"] --> CTX["ApplicationContext"]
  CTX --> REPO["OrderRepository bean"]
  CTX --> SERVICE["OrderService bean"]
  SERVICE --> REPO
  CTX --> CTRL["OrderController bean"]
  CTRL --> SERVICE
~~~

## 4. ApplicationContext

The ApplicationContext is Spring's IoC container. It creates, configures and manages beans and provides access to application infrastructure.

A **bean** is an object managed by Spring.

## 5. @Component, @Service, @Repository, @Controller

| Annotation | Purpose |
|---|---|
| @Component | General Spring-managed component |
| @Service | Service/business logic layer |
| @Repository | Persistence layer; supports exception translation |
| @Controller | MVC controller, commonly returns a view |
| @RestController | @Controller + @ResponseBody; returns response data |

These stereotypes help communicate the role of a class.

## 6. @Bean vs component scanning

~~~java
@Configuration
class AppConfig {
    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }
}

@Component
class EmailService { }
~~~

- **@Component:** put on a class that component scanning should discover.
- **@Bean:** put on a configuration method to register the returned object.
- Use @Bean often for third-party classes you cannot annotate.

## 7. @Primary and @Qualifier

When multiple beans implement the same interface:
- @Primary marks the preferred default.
- @Qualifier selects a specific bean at the injection point.

~~~java
@Service("emailSender")
class EmailSender implements Sender { }

@Service("smsSender")
class SmsSender implements Sender { }

class AlertService {
    AlertService(@Qualifier("smsSender") Sender sender) { }
}
~~~

## 8. Auto-configuration

Spring Boot configures beans based on conditions and backs off when application configuration provides replacements.

- **@EnableAutoConfiguration:** enables Boot auto-configuration.
- **@ConditionalOnClass:** condition matches when a specified class is on the classpath.
- Other conditions can check beans, properties and resources.

## 9. REST API basics

- **API:** a contract that lets software systems communicate.
- **REST:** an architectural style commonly used over HTTP.
- **Resource:** a thing exposed by the API, such as /users/42.
- HTTP methods: GET (read), POST (create/process), PUT (replace), PATCH (partial update), DELETE (remove).

~~~mermaid
sequenceDiagram
  participant Client
  participant Controller
  participant Service
  participant Repository
  Client->>Controller: GET /users/42
  Controller->>Service: findUser(42)
  Service->>Repository: findById(42)
  Repository-->>Service: User
  Service-->>Controller: User DTO
  Controller-->>Client: 200 OK + JSON
~~~

Use DTOs rather than exposing persistence entities directly.

## 10. Embedded servlet container

Spring Boot web applications can run with an embedded server such as Tomcat by default for the standard servlet starter. The application can be packaged and run without deploying a WAR to a separate server. Other server choices are possible.

## 11. Profiles and configuration

Profiles allow environment-specific configuration.

~~~yaml
spring:
  profiles:
    active: dev
~~~

Common files: `application.yml`, `application-dev.yml`, `application-prod.yml`.

Do not commit secrets. Use environment variables or a secrets manager for credentials.

## 12. Caching

Caching stores results so repeated reads can be served faster.

~~~java
@Configuration
@EnableCaching
class CacheConfig { }

@Service
class ProductService {
    @Cacheable("products")
    public Product findById(Long id) {
        return repository.findById(id).orElseThrow();
    }

    @CacheEvict(value = "products", key = "#id")
    public void delete(Long id) {
        repository.deleteById(id);
    }
}
~~~

- @Cacheable: use cached result when available.
- @CachePut: always execute method and update cache.
- @CacheEvict: remove cache entries.

Consider expiration, invalidation, cache key design and multi-instance consistency. Spring's simple cache is not automatically a distributed cache.

## 13. Actuator

Spring Boot Actuator provides operational endpoints such as health, metrics and info. Expose only what is needed and secure sensitive endpoints.

## 14. AOP

Aspect-Oriented Programming separates cross-cutting concerns such as logging, metrics and security from business logic.

Terms:
- **Aspect:** module containing cross-cutting behavior.
- **Advice:** action to run.
- **Join point:** execution point (Spring AOP commonly method execution).
- **Pointcut:** expression selecting join points.
- **Proxy:** object used to apply advice around calls.

## 15. @Transactional

Runs a method within a transaction boundary.

~~~java
@Service
class TransferService {
    @Transactional
    public void transfer(long from, long to, BigDecimal amount) {
        accountService.debit(from, amount);
        accountService.credit(to, amount);
    }
}
~~~

By default, Spring rolls back for unchecked exceptions and Errors, not every checked exception. Use rollbackFor when required. Proxy-based transaction behavior can be bypassed by self-invocation.

## 16. Validation and lifecycle annotations

- **@Valid:** triggers Bean Validation on an object parameter or field.
- **@PostConstruct:** runs after dependency injection and bean initialization.
- **@PreAuthorize:** checks access before method execution.
- **@PostAuthorize:** checks access after method execution.
- **@PreFilter / @PostFilter:** filter collection or array values before/after method execution.

~~~java
@PostMapping
public UserDto create(@Valid @RequestBody CreateUserRequest request) {
    return service.create(request);
}
~~~

## 17. Global exception handling

~~~java
@RestControllerAdvice
class GlobalExceptionHandler {
    @ExceptionHandler(UserNotFoundException.class)
    ResponseEntity<String> handle(UserNotFoundException ex) {
        return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(ex.getMessage());
    }
}
~~~

Use consistent error response objects and avoid leaking stack traces or sensitive internal details.

## 18. Async execution

See [[../Java/Multithreading & Concurrency]] for @Async and CompletableFuture. Enable it with @EnableAsync and configure a bounded executor.

## Interview questions

1. What does @SpringBootApplication combine?
2. What is the difference between Spring and Spring Boot?
3. Explain IoC and DI.
4. What is the ApplicationContext?
5. @Bean vs @Component?
6. @Primary vs @Qualifier?
7. How does auto-configuration work?
8. What is the difference between @Controller and @RestController?
9. How do you implement caching?
10. What does @Transactional do?
11. What is AOP?
12. How do profiles work?
13. What does Actuator provide?
14. How does @RestControllerAdvice work?

## Common mistakes

- Using field injection when constructor injection is clearer.
- Putting the main application class in a package that misses components.
- Returning JPA entities directly from public APIs.
- Assuming @Cacheable always uses Redis.
- Assuming @Transactional works on every self-invoked method.
- Exposing all Actuator endpoints publicly.
- Assuming every exception triggers transaction rollback by default.

## Quick revision

> **Boot:** Spring + auto-configuration + starters.  
> **IoC:** container manages objects. **DI:** dependencies are supplied.  
> **@Bean:** configuration method. **@Component:** scanned class.  
> **REST:** resources over HTTP.  
> **Cache:** reuse results; plan invalidation.  
> **AOP:** cross-cutting behavior. **@Transactional:** transaction boundary.

## Practice quiz

1. Which annotation combines three core Boot annotations? **@SpringBootApplication.**
2. What selects a specific bean? **@Qualifier.**
3. What does @CacheEvict do? **Removes cache entries.**
4. What is the default embedded servlet server for the standard starter? **Tomcat.**
5. Does Spring roll back every checked exception by default? **No.**

## Related notes

- [[Java/Multithreading & Concurrency]]
- [[Spring Data JPA]]
- [[Spring Security]]
- [[Architecture/Microservices]]
