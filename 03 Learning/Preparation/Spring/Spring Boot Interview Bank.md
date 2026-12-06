---
type: study-note
tags: [spring, spring-boot, interview]
---
# 🌱 Spring Boot — Interview Bank

## Foundations
**Spring Boot** builds on Spring and reduces setup through auto-configuration, starters, embedded servers and production features.

**@SpringBootApplication** combines:
- @Configuration: class can declare beans.
- @EnableAutoConfiguration: configures beans from classpath and conditions.
- @ComponentScan: scans components under the application package.

Auto-configuration checks class presence, properties and existing beans. User-defined beans can make defaults back off. Starters are curated dependency bundles; Boot's BOM aligns compatible versions.

**Spring Framework vs Spring MVC vs Spring Boot:** core container/infrastructure vs servlet web framework vs opinionated application setup.

## Beans and DI
A bean is an object managed by Spring's IoC container. Dependency injection supplies dependencies rather than constructing them inside a class.

~~~java
@Service
class OrderService {
    private final OrderRepository repository;
    OrderService(OrderRepository repository) {
        this.repository = repository;
    }
}
~~~

Constructor injection is usually preferred: explicit dependencies, final fields, easier tests.

| Annotation | Purpose |
|---|---|
| @Component | Generic scanned component |
| @Service | Business-layer component |
| @Repository | Persistence component; exception translation |
| @Controller | MVC controller |
| @RestController | Controller + response body |
| @Bean | Factory method registering an object |
| @Primary | Default bean candidate |
| @Qualifier | Selects a specific candidate |

@Autowired is Spring-specific; @Inject is Jakarta standard; @Resource is Jakarta resource injection, commonly name-oriented. Singleton = one instance per bean definition/context; prototype = new instance per request from container. Request/session scopes are web scopes. @ComponentScan discovers Spring components; @EntityScan discovers JPA entities.

## Configuration
application.properties and application.yml both configure Spring Environment. YAML supports nested structure. Profiles separate dev/test/prod. Use environment variables or a secrets manager for credentials.

~~~yaml
spring:
  profiles:
    active: dev
server:
  port: 8080
~~~

@Value injects individual properties. @ConfigurationProperties binds a group into a typed object and supports validation. @ConditionalOnClass activates configuration only if a class exists. @EnableAutoConfiguration activates Boot auto-configuration.

## Web and REST
An API is a software contract. REST is an architectural style using resources, representations and stateless HTTP requests.

- @RequestMapping: general route mapping.
- @GetMapping, @PostMapping, @PutMapping, @PatchMapping, @DeleteMapping: HTTP method mappings.
- @PathVariable: resource path such as /users/{id}.
- @RequestParam: query parameter such as /users?active=true.
- @RequestBody: deserialize request body.
- @Valid: Bean Validation.
- @ControllerAdvice / @RestControllerAdvice + @ExceptionHandler: global exception mapping.

~~~java
@RestControllerAdvice
class ApiErrors {
    @ExceptionHandler(EntityNotFoundException.class)
    ResponseEntity<ProblemDetail> notFound(EntityNotFoundException ex) {
        var p = ProblemDetail.forStatus(HttpStatus.NOT_FOUND);
        p.setDetail("Resource not found");
        return ResponseEntity.status(404).body(p);
    }
}
~~~

Do not expose stack traces or internal exception messages. Validate uploads, limit size and never trust client filenames. CORS is a browser cross-origin policy, not authentication; configure exact origins, methods and headers.

## AOP, transactions and async
AOP handles cross-cutting concerns such as logging, security and transactions. @PostConstruct runs after dependency injection. @PreAuthorize checks before a method; @PostAuthorize checks after; @PreFilter/@PostFilter filter arguments/return collections.

@Transactional commonly works through Spring proxies. By default, unchecked exceptions cause rollback; checked exceptions do not unless configured. Self-invocation may bypass the proxy.

@EnableAsync enables async execution; @Async runs eligible methods through an executor. CompletableFuture represents completion/result composition. Configure bounded executor capacity and error handling.

## JPA and data
JPA is a persistence specification; Hibernate is an implementation. JPQL is standardized around entities; HQL is Hibernate-specific. JdbcTemplate gives SQL control; JpaRepository gives repository abstractions.

CrudRepository = CRUD; PagingAndSortingRepository = paging/sorting; JpaRepository = JPA-specific operations (inheritance differs by Spring Data version). @Entity, @Table, @Id and @GeneratedValue map entities. Relationships: @OneToOne, @OneToMany, @ManyToOne, @ManyToMany.

Pagination: PageRequest.of(page,size). Dynamic filtering: Specifications/Criteria. Soft delete marks a row (e.g. deleted_at) instead of physically removing it.

Lazy loads when accessed; eager requests immediately. Neither guarantees one query. Watch N+1; use fetch joins, entity graphs or DTO projections deliberately.

## Security and monitoring
Authentication = who you are. Authorization = what you may do. JWT is usually signed, not encrypted. Validate signature, issuer, expiry and audience. Hash passwords with BCrypt/Argon2, not reversible encryption.

OAuth2 is authorization; OIDC adds identity. Keycloak can be an OIDC provider. CSRF decisions depend on credential transport: cookie-authenticated browser apps generally need CSRF protection; bearer-token APIs have a different threat model.

Actuator provides health, metrics and info endpoints. Expose only needed endpoints and secure sensitive ones. Custom health indicators can check databases/brokers.

## Testing and advanced topics
- @SpringBootTest loads application context.
- @WebMvcTest tests MVC slice; MockMvc drives HTTP handling.
- @DataJpaTest tests repository slice.
- Mockito mocks isolate collaborators; @Autowired injects Spring beans.
- HikariCP is a common JDBC pool; tune from DB capacity and measurements.
- CommandLineRunner receives raw args; ApplicationRunner receives parsed args.
- RestTemplate is synchronous/older; WebClient supports reactive non-blocking I/O.
- Boot 3 requires Java 17+ and Jakarta namespace for many EE APIs.
- Embedded Tomcat is common; WAR deployment to external server is possible.

## Interview prompts
1. What makes auto-configuration back off?
2. Why constructor injection?
3. @Primary vs @Qualifier?
4. Why might @Transactional fail on self-invocation?
5. How do you avoid N+1?
6. Access token vs ID token?
7. How do you secure Actuator?
8. When choose WebClient?

## Quick revision
@SpringBootApplication = config + auto-config + scan. Prefer constructor injection. Validate inputs. Secure APIs server-side. Measure before optimizing.

## Quiz
1. Does CORS authenticate? 2. Is JWT payload encrypted by default? 3. What does @ConfigurationProperties bind? 4. Why can lazy fetching still cause N+1?

<details><summary>Answers</summary>
1. No. 2. No, normally encoded and signed. 3. Related properties into a typed object. 4. Accessing each lazy relationship can trigger a query per entity.
</details>
