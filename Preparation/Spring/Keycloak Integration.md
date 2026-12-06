---
type: study-note
tags: [keycloak, spring-security, oauth2, oidc, jwt]
---
# 🔐 Keycloak + Spring Boot

## Concepts
Keycloak is an identity and access management server supporting OAuth 2.0 and OpenID Connect (OIDC).

- Realm: isolated identity space.
- Client: registered application/service.
- Role: permission label.
- Access token: sent to API.
- ID token: identity information for client.
- Refresh token: obtains replacement tokens under an allowed flow.

OAuth2 is an authorization framework. OIDC adds identity/authentication.

## Request flow

~~~mermaid
sequenceDiagram
 participant U as User
 participant K as Keycloak
 participant F as Frontend
 participant A as Spring API
 U->>K: Sign in
 K-->>F: Access token + ID token
 F->>A: Bearer access token
 A->>A: Validate signature, issuer, expiry, audience
 A-->>F: Protected response
~~~

The API normally validates JWT locally using Keycloak's JWKS public keys. It need not call Keycloak on every request.

## Spring resource server
Add Spring Security OAuth2 resource-server support.

~~~yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://sso.example.com/realms/company
~~~

~~~java
@Configuration
@EnableMethodSecurity
class SecurityConfig {
    @Bean
    SecurityFilterChain security(HttpSecurity http) throws Exception {
        return http
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/public/**").permitAll()
                .requestMatchers("/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()))
            .build();
    }
}
~~~

Choose session and CSRF settings based on credential transport. Cookie-authenticated browser flows differ from stateless bearer-token APIs.

## Roles and claims
Keycloak commonly puts realm roles under realm_access.roles and client roles under resource_access.{client}.roles. Spring's default converter may not map nested claims automatically.

hasRole("ADMIN") conventionally checks ROLE_ADMIN. hasAuthority("invoice:read") checks exact authority. Write/test a custom JWT converter for the token claim shape configured in your realm.

## Setup checklist
1. Create realm.
2. Register client and exact redirect URIs.
3. Define realm/client roles.
4. Assign roles to users/groups.
5. Configure protocol mappers/claims.
6. Configure issuer URI and audience validation.
7. Map claims to Spring authorities.
8. Test allowed and denied requests.
9. Use HTTPS and protect client secrets.

## Common mistakes
- Sending ID token to API instead of access token.
- Skipping issuer, audience or expiry validation.
- Assuming JWT claims are encrypted.
- Trusting a role in request body.
- Broad redirect URI/CORS wildcard.
- Committing client secrets.
- Treating valid signature as proof token is intended for this API.

## Interview questions
**Why Keycloak?** Centralizes SSO, MFA, federation, token issuance and user administration. Apps still enforce authorization.

**What is a resource server?** An API that validates access tokens before serving protected resources.

**What happens when token expires?** API rejects it; client obtains a new token through an allowed flow.

**Why audience validation?** Ensures the token is intended for this API.

## Quiz
1. Access token vs ID token? 2. Why custom role converter? 3. Does signature prove audience?

<details><summary>Answers</summary>
1. API authorization vs client identity. 2. Nested Keycloak claims may not match Spring defaults. 3. No; audience is checked separately.
</details>
