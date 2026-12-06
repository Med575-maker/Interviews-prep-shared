---
type: study-note
area: spring
tags: [spring, security, jwt, oauth2, keycloak, interview]
---

# 🔐 Spring Security

> Protect endpoints by verifying identity and checking permissions.

## 1. Authentication vs authorization

- **Authentication:** Who are you?
- **Authorization:** What are you allowed to do?

~~~mermaid
flowchart LR
  R["Request"] --> A["Authentication"]
  A -->|valid identity| Z["Authorization"]
  A -->|invalid| U["401 Unauthorized"]
  Z -->|allowed| C["Controller"]
  Z -->|denied| F["403 Forbidden"]
~~~

- 401: authentication is missing or invalid.
- 403: identity is known, but access is not allowed (or access is explicitly forbidden).

## 2. Spring Security basics

Spring Security uses a filter chain to process requests before they reach controllers.

~~~java
@Configuration
@EnableWebSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain securityFilterChain(HttpSecurity http)
            throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated()
            )
            .httpBasic(Customizer.withDefaults())
            .build();
    }
}
~~~

This is a basic example, not a complete production configuration. Choose the authentication mechanism and CSRF policy based on the application.

## 3. SecurityContext

SecurityContext holds the current Authentication object. It is commonly accessed through SecurityContextHolder. It contains the authenticated principal and granted authorities.

## 4. Session vs stateless

| Session-based | Stateless token-based |
|---|---|
| Server stores session state | Server does not need a login session |
| Browser often sends session cookie | Client sends token, often Bearer token |
| Logout can invalidate server session | Token expiry/revocation strategy is needed |
| CSRF matters with automatically sent cookies | CSRF depends on how credentials are sent/stored |

Stateless does not automatically mean more secure. Security depends on storage, transport, expiry, validation and threat model.

## 5. JWT

A JSON Web Token is a compact claims format. A signed JWT commonly has three Base64URL-encoded parts:

~~~mermaid
flowchart LR
  H["Header"] --> DOT1["."]
  DOT1 --> P["Payload / claims"]
  P --> DOT2["."]
  DOT2 --> S["Signature"]
~~~

- Header: token type and signing algorithm.
- Payload: claims such as subject, issuer, audience and expiry.
- Signature: protects integrity and verifies issuer under the chosen algorithm/key.

A signed JWT is **not encrypted by default**. Do not put secrets or sensitive personal data in its payload.

## 6. Encryption vs hashing

| Encryption | Hashing |
|---|---|
| Reversible with the correct key | Designed to be one-way |
| Protects confidentiality | Supports integrity checks / password verification |
| Example: AES | Example: SHA-256; password hashes use Argon2id, bcrypt or PBKDF2 |

Passwords should be stored with a dedicated slow password-hashing algorithm and unique salt, not plain SHA-256 and not reversible encryption.

## 7. JWT validation and storage

Validate at least:
- Signature using a trusted key.
- Expected issuer and audience.
- Expiration and not-before claims where used.
- Allowed algorithms; never trust an algorithm chosen by untrusted input.
- Required scopes/roles and application rules.

Storage options depend on the client:
- Browser apps often use Secure, HttpOnly, SameSite cookies with a deliberate CSRF strategy.
- Avoid storing long-lived tokens in localStorage when XSS exposure is a concern.
- Mobile/native apps should use platform-protected secure storage.
- Always use HTTPS; keep access tokens short-lived and design refresh-token rotation/revocation.

There is no one storage choice that is best for every architecture.

## 8. CORS and CSRF

- **CORS:** browser policy controlling cross-origin requests. Configure allowed origins, methods and headers narrowly.
- **CSRF:** attacker causes a browser to send an authenticated request using credentials automatically attached by the browser, commonly cookies.

CSRF protection is often disabled for APIs that authenticate only with explicitly supplied Authorization headers and do not use ambient browser credentials. Do not disable it blindly for cookie-based authentication.

## 9. Roles, authorities and expressions

- Role is commonly represented as an authority prefixed with `ROLE_`.
- `hasRole("ADMIN")` checks for `ROLE_ADMIN` by default.
- `hasAuthority("user:read")` checks an exact authority.

~~~java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(long id) { }

@PreAuthorize("hasAuthority('user:read')")
public UserDto getUser(long id) { }
~~~

Enable method security with @EnableMethodSecurity. Use @PreAuthorize for checks before execution. @PostAuthorize checks after execution; use it carefully because the method has already run.

## 10. Dynamic authorization

Use a clear policy model:
- Roles for broad job functions.
- Authorities/permissions for specific actions.
- Ownership and tenant checks for resource-level access.
- A central authorization service for complex rules.

Do not rely only on a role string from a request. Derive identity and permissions from validated authentication data and trusted server-side rules.

## 11. OAuth2 and Keycloak

OAuth 2.0 is an authorization framework. OpenID Connect (OIDC) adds an identity layer.

Keycloak is an identity and access management server that can act as an OAuth2/OIDC provider.

Typical flow:
1. User is redirected to the identity provider.
2. User authenticates.
3. Client receives an authorization code.
4. Client exchanges it for tokens.
5. API validates the access token and checks authorities.

For user login, use OIDC Authorization Code flow with PKCE for public clients. For service-to-service access, use an appropriate client credentials flow.

~~~mermaid
sequenceDiagram
  participant User
  participant App
  participant IdP as Keycloak
  participant API
  User->>App: Open protected page
  App->>IdP: Redirect to login
  IdP-->>App: Authorization code
  App->>IdP: Exchange code + PKCE
  IdP-->>App: Tokens
  App->>API: Request with access token
  API->>API: Validate token and permissions
  API-->>App: Protected response
~~~

## Interview questions

1. Authentication vs authorization?
2. What happens inside the Spring Security filter chain?
3. What is SecurityContext?
4. Session vs stateless?
5. What are the parts of a JWT?
6. Is JWT payload encrypted?
7. Encryption vs hashing?
8. When can CSRF protection be disabled?
9. CORS vs CSRF?
10. hasRole vs hasAuthority?
11. What does Keycloak provide?
12. How do you validate a JWT?

## Common mistakes

- Treating a JWT as encrypted when it is only signed.
- Trusting claims before verifying the token.
- Storing passwords with a fast general-purpose hash.
- Disabling CSRF for cookie-authenticated browser applications.
- Using wildcard CORS origins with credentials.
- Confusing roles with exact authorities.
- Accepting tokens without checking issuer, audience and expiry.

## Quick revision

> **Authentication:** identity. **Authorization:** permission.  
> **JWT:** header + claims + signature; signed does not mean encrypted.  
> **CORS:** browser cross-origin rules. **CSRF:** unwanted authenticated browser action.  
> **OAuth2:** authorization. **OIDC:** identity layer.  
> **Keycloak:** identity provider / access management.

## Practice quiz

1. What does 401 usually mean? **Authentication is missing or invalid.**
2. Is JWT payload secret by default? **No.**
3. What is the difference between CORS and CSRF? **Cross-origin browser policy vs forged authenticated requests.**
4. What does hasRole("ADMIN") usually check? **ROLE_ADMIN.**
5. Does stateless authentication remove the need for token revocation planning? **No.**

## Related notes

- [[Spring Boot]]
- [[../Architecture/Microservices]]
