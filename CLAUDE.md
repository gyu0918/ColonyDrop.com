# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

ColonyDrop is a Spring Boot 4.0.5 backend for a Gundam merchandise e-commerce site. The primary engineering challenge is handling concurrent transactions — 100+ simultaneous users trying to purchase a limited inventory (28 items sold in two batches of 14 at 5,000 KRW each).

The source code lives in the `ColonyDrop/` subdirectory. `ColonyDropFront/` is reserved for the future React frontend.

## Build & Run Commands

All commands run from `ColonyDrop/`:

```bash
./gradlew bootRun          # Start dev server (port 8080)
./gradlew build            # Compile and package
./gradlew test             # Run all tests
./gradlew test --tests "com.example.colonydrop.SomeTest"  # Single test class
./gradlew nativeCompile    # Compile GraalVM native image
```

## Architecture

**Package:** `com.example.colonydrop`

**Infrastructure dependencies:**
- **Redis** — stores JWT refresh tokens (key: `username`, value: refresh token, TTL: 14 days)
- **JPA database** — member/product/order persistence
- **MongoDB** — dependency included but not yet used

**Required `application.properties` / env vars:**
```properties
jwt.secret=<signing-secret>
jwt.expirationTime=<access-token-ttl-in-ms>
jwt.header=Authorization
```

## Security & Auth Flow

The security layer (`config/security/`) is the most complete part of the codebase:

1. `POST /api/login` → `JwtAuthenticationFilter` reads `{email, password}` JSON body, calls `AuthenticationManager`
2. On success: issues a short-lived **access token** in `Authorization: Bearer <token>` response header + a 14-day **refresh token** as `HttpOnly` cookie + stores refresh token in Redis
3. `JwtAuthorizationFilter` validates the access token on every subsequent request
4. `POST /api/auth/refresh` — refresh endpoint (currently permit-all in security config)
5. Tokens use HMAC512 signing via `auth0/java-jwt`

**CORS** is configured for `localhost:3000`, `localhost:5173`, and `192.168.0.32:5173` (Vite dev server).

**OAuth2** providers (Google, Kakao, Naver, Facebook) are wired in `config/security/oauth2/provider/` but `CustomOAuth2UserService` and `OAuth2SuccessHandler` are currently commented out in `SecurityConfig`.

## Known Issues

**Broken package imports:** Several files in `config/security/` import from `com.app.medibear` (a previous project) instead of `com.example.colonydrop`. The classes that need to be created/refactored:
- `com.app.medibear.entity.Member` → needs `com.example.colonydrop.entity.Member`
- `com.app.medibear.repository.MemberRepository` → needs `com.example.colonydrop.repository.MemberRepository`

The `Member` entity must have at least `email` and `password` fields (used in `JwtAuthenticationFilter`).

**Not yet implemented:** `controller/`, `service/`, `repository/`, `entity/`, `dto/` — all directories are empty. Core business logic (product catalog, inventory management, order/payment processing, concurrency control) has not been started.

## GraphQL

Netflix DGS codegen is configured. Schema files go in `src/main/resources/graphql-client/`. Generated client code lands in `com.example.colonydrop.codegen`.
