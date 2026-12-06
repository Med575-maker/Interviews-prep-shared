---
type: study-note
area: spring
tags: [spring, jpa, hibernate, database, interview]
---

# 🗄️ Spring Data JPA

> Work with relational data through entities, repositories and queries.

## 1. What is JPA?

JPA (Jakarta Persistence) is a specification for mapping Java objects to relational database tables and managing persistence.

Spring Data JPA builds on JPA and provides repository abstractions that reduce repetitive data-access code.

## 2. JPA vs Hibernate

| JPA | Hibernate |
|---|---|
| Specification / API | ORM implementation |
| Defines standard annotations and behavior | Implements JPA and adds provider-specific features |
| Can be implemented by different providers | One popular provider |

Spring Data JPA is not the same thing as Hibernate: it provides repository support on top of a JPA provider.

## 3. Entity and repository

~~~java
@Entity
@Table(name = "users")
class User {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;
}

interface UserRepository extends JpaRepository<User, Long> {
    List<User> findByName(String name);
}
~~~

- @Entity maps a class to a table.
- @Id marks the primary key.
- @GeneratedValue configures key generation.
- JpaRepository provides common CRUD, paging and sorting methods.

## 4. JPQL vs HQL vs SQL

| Query | Meaning |
|---|---|
| SQL | Queries database tables and columns |
| JPQL | Standard JPA query language; queries entities and fields |
| HQL | Hibernate query language; closely related to JPQL with Hibernate-specific features |

~~~java
@Query("select u from User u where u.name = :name")
List<User> findUsers(@Param("name") String name);
~~~

JPQL uses entity and property names, not physical table and column names.

## 5. Lazy vs eager fetching

- **LAZY:** related data is loaded when accessed, subject to provider/session behavior.
- **EAGER:** related data is fetched as part of loading the entity, though exact SQL strategy can vary.

| Lazy | Eager |
|---|---|
| Can avoid loading unused relations | Loads relation eagerly |
| May cause LazyInitializationException outside persistence context | Can load more data than needed |
| Needs query planning | Can create large joins or extra queries |

Do not blindly switch everything to EAGER. Prefer explicit query plans such as fetch joins or entity graphs for each use case.

## 6. N+1 query problem

One query loads a list of parent records, then another query runs for each parent's relation.

~~~mermaid
flowchart TB
  A["Load 20 orders"] --> B["1 query for orders"]
  B --> C["Access customer for each order"]
  C --> D["20 extra queries"]
  D --> E["N+1 total queries"]
~~~

Ways to address it:
- Fetch join where suitable.
- Entity graphs.
- DTO projections.
- Batch fetching.
- Inspect SQL and measure.

## 7. Pagination and sorting

~~~java
Pageable pageable = PageRequest.of(
    0, 20, Sort.by("createdAt").descending()
);

Page<User> page = userRepository.findAll(pageable);
~~~

- Page contains content and total count information.
- Slice tells whether more data exists without requiring total count.
- Use stable sorting, especially for large or frequently changing datasets.

## 8. Dynamic filtering

Use Specifications for composable criteria.

~~~java
public interface UserRepository
    extends JpaRepository<User, Long>,
            JpaSpecificationExecutor<User> { }

Specification<User> hasName(String name) {
    return (root, query, cb) ->
        name == null ? cb.conjunction()
            : cb.equal(root.get("name"), name);
}
~~~

Combine filters with and/or based on request parameters. Validate allowed sort fields; do not pass arbitrary user input into query fragments.

## 9. Soft delete

Soft delete marks a record as deleted instead of physically removing it.

~~~java
@Entity
class User {
    @Id
    private Long id;

    private boolean deleted;
}
~~~

~~~java
@Modifying
@Query("update User u set u.deleted = true where u.id = :id")
void softDelete(@Param("id") Long id);
~~~

Filter deleted records from normal reads. Consider audit fields, unique constraints, restoration and admin queries. Hibernate-specific annotations can simplify this, but are provider/version dependent.

## 10. Transactions and persistence context

- A persistence context tracks managed entities.
- Changes to managed entities can be flushed to the database.
- A transaction groups operations into one unit of work.
- Use @Transactional at a suitable service boundary.

## Interview questions

1. What problem does JPA solve?
2. JPA vs Hibernate vs Spring Data JPA?
3. JPQL vs SQL?
4. What is the N+1 problem?
5. Lazy vs eager fetching?
6. How do you implement pagination?
7. What is a Specification?
8. How do you implement soft delete?
9. What is the persistence context?
10. What does dirty checking mean?

## Common mistakes

- Treating JPA and Hibernate as the same thing.
- Using EAGER everywhere to avoid lazy-loading errors.
- Returning entities directly from controllers.
- Ignoring N+1 queries.
- Forgetting stable sort order for pagination.
- Assuming a soft-deleted row is physically removed.
- Building dynamic queries from unvalidated user input.

## Quick revision

> **JPA:** persistence specification. **Hibernate:** implementation.  
> **Spring Data JPA:** repository abstraction.  
> **JPQL:** entity names and fields.  
> **LAZY:** load when accessed. **EAGER:** fetch eagerly.  
> **N+1:** repeated relation queries.  
> **Pagination:** Pageable + Page/Slice.

## Practice quiz

1. Does JPQL query table names directly? **No, it queries entities and fields.**
2. Which abstraction supports page requests? **Pageable.**
3. What causes N+1? **Loading related data separately for many parent records.**
4. Is soft delete a physical DELETE? **No, it updates a deletion marker or status.**
5. Is Hibernate the JPA specification? **No, it is an implementation/provider.**

## Related notes

- [[Spring Boot]]
- [[Spring Security]]
- [[../Architecture/Microservices]]
