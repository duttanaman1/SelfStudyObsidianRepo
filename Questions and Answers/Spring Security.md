# 1. What is OAuth 2.0 and what problems does it solve?

OAuth 2.0 is an authorization framework that allows a client to access resources on behalf of a user without exposing user credentials.

Key roles:

- Resource Owner (user)
- Client (application)
- Authorization Server
- Resource Server

Senior insight:
OAuth is about delegation (authorization), not authentication—authentication is layered via OpenID Connect.

# 2. What is the Authorization Code flow and when should you use it?

Used for user-based authentication in web/mobile apps.

Flow:

1. User redirected to Authorization Server
2. User logs in and consents
3. Authorization code returned
4. Client exchanges code for access token

Client → Auth Server → Code → Token → API access

Supports PKCE for public clients.

Senior insight:
Most secure flow for user login—never expose tokens in browser directly.

# 3. What is Client Credentials flow and when is it used?

Used for service-to-service communication (no user).

Flow:

- Client directly requests access token using its credentials

Client → Auth Server → Access Token

Senior insight:
Ideal for microservices calling each other—no user context required.

# 4. What is JWT and what is its structure?

JWT (JSON Web Token) is a compact, self-contained token.

Structure:

- Header → algorithm
- Payload → claims
- Signature → integrity check

header.payload.signature

Example claims:

- sub (user)
- exp (expiry)
- roles

Senior insight:
JWT is stateless—no DB lookup needed for validation.

# 5. How is a JWT validated?

Steps:

1. Verify signature (public/secret key)
2. Check expiration (exp)
3. Validate issuer/audience

if (token.isExpired()) throw new Exception();

Senior insight:
Never trust JWT without signature verification.

# 6. What are access tokens vs refresh tokens?

Access token:

- Short-lived
- Used for API calls

Refresh token:

- Long-lived
- Used to obtain new access tokens

Senior insight:
Short-lived access tokens reduce risk of token leakage.

# 7. What is a good refresh token strategy?

Approach:

- Store refresh tokens securely (DB or secure storage)
- Rotate refresh tokens (issue new on each use)
- Revoke on logout

Senior insight:
Stateless JWT + stateful refresh tokens = balanced security.

# 8. What are common JWT pitfalls?

- Storing sensitive data in payload
- Not validating signature
- Long expiration times
- No revocation strategy

Senior insight:
JWT is not encrypted by default—payload is readable.

# 9. What is SecurityFilterChain in Spring Security?

Defines the chain of filters that process requests.

@Bean
SecurityFilterChain security(HttpSecurity http) throws Exception {
    return http
        .authorizeHttpRequests(auth -> auth.anyRequest().authenticated())
        .build();
}

Senior insight:
Spring Security is fundamentally filter-based.

# 10. How does filter order affect security behavior?

Filters execute in a specific order:

- Authentication filters
- Authorization filters
- Exception handling

Wrong order can:

- Skip authentication
- Break security flow

Senior insight:
Order defines security correctness—misplacement causes silent failures.

# 11. What are common filters in Spring Security?

- UsernamePasswordAuthenticationFilter
- BasicAuthenticationFilter
- BearerTokenAuthenticationFilter

Senior insight:
Custom filters should be placed carefully relative to these.

# 12. How do you add a custom filter?

http.addFilterBefore(new MyFilter(), UsernamePasswordAuthenticationFilter.class);

Senior insight:
Always define position relative to existing filters.

# 13. What is method-level security?

Applies security at method level instead of URL level.

Enabled via:

@EnableMethodSecurity

Senior insight:
Provides fine-grained control beyond HTTP endpoints.

# 14. What is @PreAuthorize and how does it work?

Uses SpEL to define access rules.

@PreAuthorize("hasRole('ADMIN')")
public void deleteUser() {}

Evaluated before method execution.

Senior insight:
Very powerful but can become complex—keep expressions readable.

# 15. What is @Secured and how is it different from @PreAuthorize?

@Secured:

- Simple role-based checks
- No SpEL

@Secured("ROLE_ADMIN")

@PreAuthorize:

- More flexible (SpEL)

Senior insight:
Prefer @PreAuthorize for flexibility.

# 16. What is the difference between authentication and authorization?

Authentication:

- Who are you?

Authorization:

- What can you do?

Senior insight:
JWT validates authentication; roles/claims handle authorization.

# 17. How does Spring Security store authentication context?

Uses SecurityContextHolder.

Authentication auth = SecurityContextHolder.getContext().getAuthentication();

Thread-local storage.

Senior insight:
In reactive apps, context is not thread-local → handled differently.

# 18. How do you secure REST APIs using JWT in Spring Boot?

Flow:

1. Client sends JWT in Authorization header
2. Filter extracts and validates token
3. Sets authentication in context

Authorization: Bearer <token>

Senior insight:
Stateless security—no session required.

# 19. What are common security mistakes in Spring apps?

- Disabling CSRF blindly
- Exposing endpoints without auth
- Improper JWT validation
- Hardcoding secrets

Senior insight:
Security failures are usually configuration mistakes, not code bugs.

# 20. What are best practices for Spring Security in production?

- Use HTTPS everywhere
- Short-lived tokens
- Secure refresh token handling
- Principle of least privilege
- Monitor and audit access

Senior insight:
Security is layered—no single mechanism is enough.
