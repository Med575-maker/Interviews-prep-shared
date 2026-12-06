---
type: study-note
area: testing
tags: [testing, junit, mockito, spring-boot, interview]
---

# 🧪 JUnit & Mockito

> Test behavior in isolation, then test how the application works together.

## 1. Unit vs integration tests

| Unit test | Integration test |
|---|---|
| Tests a small unit in isolation | Tests multiple components together |
| Usually fast | Usually slower |
| Dependencies are often mocked | Uses real or test infrastructure |
| Finds logic errors | Finds wiring and integration errors |

A useful test suite has both. Do not mock every dependency in an integration test.

## 2. JUnit 5 basics

~~~java
class CalculatorTest {
    private final Calculator calculator = new Calculator();

    @Test
    void addsTwoNumbers() {
        assertEquals(5, calculator.add(2, 3));
    }
}
~~~

Common annotations:
- @Test — test method.
- @BeforeEach / @AfterEach — run before/after each test.
- @BeforeAll / @AfterAll — run once per test class (usually static unless per-class lifecycle).
- @ParameterizedTest — run a test with multiple inputs.
- @Nested — group related tests.

## 3. Mockito

Mockito creates test doubles so a unit can be tested without calling real external dependencies.

~~~java
@ExtendWith(MockitoExtension.class)
class UserServiceTest {
    @Mock
    UserRepository repository;

    @InjectMocks
    UserService service;

    @Test
    void returnsUser() {
        User user = new User(1L, "Mona");
        when(repository.findById(1L)).thenReturn(Optional.of(user));

        User result = service.findById(1L);

        assertEquals("Mona", result.getName());
        verify(repository).findById(1L);
    }
}
~~~

- @Mock creates a mock.
- @InjectMocks creates the class under test and injects mocks where possible.
- `when(...).thenReturn(...)` stubs a result.
- `verify(...)` checks an interaction.

Prefer testing observable behavior and outcomes. Avoid verifying every internal call.

## 4. Spring Boot tests

~~~java
@SpringBootTest
class UserServiceIntegrationTest {
    @Autowired
    UserService service;

    @Test
    void loadsServiceFromContext() {
        assertNotNull(service);
    }
}
~~~

@SpringBootTest loads the Spring application context. It is useful for integration tests but can be slower than a plain unit test.

## 5. @MockBean and @MockitoBean

Historically, @MockBean from Spring Boot replaced a bean in the ApplicationContext with a Mockito mock. In newer Spring Framework / Spring Boot versions, @MockitoBean is the preferred framework-level annotation; check the version in the project.

Use @Mock for a plain Mockito unit test. Use a context-level mock annotation when the Spring test context must inject a mock instead of a real bean.

## 6. Security test annotations

- @WithMockUser: runs a test with a mock authenticated user.
- @WithAnonymousUser: runs with an anonymous user.
- Useful for testing method or web security behavior without performing a real login.

~~~java
@Test
@WithMockUser(username = "mona", roles = {"ADMIN"})
void adminCanAccess() {
    // call secured method or endpoint
}
~~~

Remember: roles are commonly converted to authorities with the ROLE_ prefix.

## 7. Test a REST endpoint

Use MockMvc for Spring MVC controller tests. A web-layer slice such as @WebMvcTest can load the MVC components without the full application.

~~~java
@WebMvcTest(UserController.class)
class UserControllerTest {
    @Autowired
    MockMvc mockMvc;

    @MockitoBean
    UserService service;

    @Test
    void returnsOk() throws Exception {
        when(service.findById(1L)).thenReturn(new UserDto(1L, "Mona"));

        mockMvc.perform(get("/users/1"))
            .andExpect(status().isOk());
    }
}
~~~

Imports and annotations may differ by Spring Boot version. Add the required static MockMvc imports.

## 8. Good test structure

Use Arrange → Act → Assert:

1. **Arrange:** prepare input and dependencies.
2. **Act:** call the method.
3. **Assert:** check the result or behavior.

Test:
- Happy path.
- Invalid input.
- Missing data.
- Permission denied.
- Boundary cases.
- Failure from an external dependency.

## Interview questions

1. Unit test vs integration test?
2. What is JUnit?
3. What does Mockito solve?
4. @Mock vs @InjectMocks?
5. What is stubbing?
6. What does verify() do?
7. What does @SpringBootTest load?
8. @WebMvcTest vs @SpringBootTest?
9. @WithMockUser vs @WithAnonymousUser?
10. What is the difference between @MockBean and @MockitoBean?

## Common mistakes

- Mocking the class being tested instead of its dependencies.
- Testing implementation details rather than behavior.
- Using @SpringBootTest for every simple unit test.
- Forgetting to assert the result.
- Assuming @WithMockUser performs a real authentication flow.
- Copying @MockBean into a project version where @MockitoBean is preferred or required.

## Quick revision

> **JUnit:** test framework. **Mockito:** creates test doubles.  
> **@Mock:** dependency mock. **@InjectMocks:** class under test.  
> **@SpringBootTest:** full application context.  
> **@WebMvcTest:** MVC slice.  
> **@WithMockUser:** mock authenticated principal.  
> **AAA:** Arrange → Act → Assert.

## Practice quiz

1. Which annotation marks a JUnit test? **@Test.**
2. What does verify() check? **That an interaction happened.**
3. Which annotation loads the full Spring context? **@SpringBootTest.**
4. Does @WithMockUser perform a real login? **No.**
5. Which is usually faster: a unit test or full-context integration test? **Unit test.**

## Related notes

- [[../Spring/Spring Boot]]
- [[../Spring/Spring Security]]
