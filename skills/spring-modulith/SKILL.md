---
name: spring-modulith
description: Guide Spring Modulith architecture and development. Use when structuring Spring Boot applications into modules, defining module boundaries, working with application events, configuring module-aware Flyway migrations, or when the user mentions modulith, application modules, or inter-module communication.
version: 0.1.1
tags: [architecture, modularity, events, modules, modular-monolith]
triggers:
  - structuring Spring Boot applications into modules
  - defining module boundaries and named interfaces
  - working with application events across modules
  - configuring module-aware Flyway migrations
  - inter-module communication patterns
  - migrating a monolith to modular architecture
spring_versions:
  boot: ">=3.2"
  project: "Spring Modulith >=2.0"
depends_on: [spring-boot]
---

# Spring Modulith

Enforces modular architecture in Spring Boot through package conventions, event-driven communication, and verification tests.

**Do NOT Load** for general Spring Boot development without modular structure concerns.

## When to Use

- Structuring modules with enforced boundaries or named interfaces
- Choosing between event-driven and direct API communication
- Setting up verification tests or architecture documentation
- Configuring module-aware Flyway or initialization order
- Migrating a monolith to modular architecture
- Debugging boundary violations or event publication failures

## Conventions

### Package Structure

```
com.example.app/                  # Main application package
├── AppApplication.java           # @SpringBootApplication + @Modulithic
├── order/                        # Module API = root package (public types)
│   ├── OrderCompleted.java       # Event record (API)
│   ├── OrderManagement.java      # Service interface (API)
│   ├── internal/                 # Internal — NOT accessible by other modules
│   └── spi/                      # @NamedInterface("spi") — selectively exposed
├── inventory/                    # Another module
│   └── tracking/                 # Nested module (@ApplicationModule on package-info.java)
└── shared/                       # Shared kernel (@Modulithic.sharedModules)
```

**Nested modules (1.3+):** Annotate a sub-package's `package-info.java` with `@ApplicationModule`. Nested modules can access parent internals and vice versa; other top-level modules cannot access nested internals.

### Module Configuration

```java
@Modulithic(systemName = "My System", sharedModules = {"shared", "security"})
@SpringBootApplication
class AppApplication {}
```

```java
@ApplicationModule(
    type = Type.CLOSED,                                  // OPEN for legacy migration only
    allowedDependencies = {"order", "shipping :: spi"}   // "module", "module :: named", "module :: *"
)
package com.example.app.inventory;
```

| Module Type | Behavior | Use Case |
|-------------|----------|----------|
| `CLOSED` (default) | Sub-packages are internal, only root = API | New modules |
| `OPEN` | All types exposed including sub-packages | Legacy migration only — tighten to CLOSED |

### Detection Strategies

| Strategy | Behavior | When to Use |
|----------|----------|-------------|
| `direct-sub-packages` (default) | Every direct sub-package = a module | Convention-over-configuration |
| `explicitly-annotated` | Only `@ApplicationModule`-annotated packages | Multi-module Gradle/Maven projects |
| Custom `ApplicationModuleDetectionStrategy` | Full control | Non-standard package layouts |

Set via `spring.modulith.detection-strategy`. For external JARs, implement `ApplicationModuleSourceFactory` (register via `META-INF/spring.factories`).

### Guidelines

- **One module = one bounded context** — align with domain boundaries
- **Events over direct calls** for cross-module communication (see Decision Guide for exceptions)
- **Keep module APIs small** — expose only what other modules genuinely need
- **Run `verify()` in CI** — catch violations early
- **Event types in publisher's root package**; listeners in `internal/`
- **Declare `allowedDependencies`** — make contracts explicit and enforceable
- **Named interfaces for SPIs** — expose extension points without exposing internals
- **Many `@MockitoBean` = high coupling** — replace direct cross-module bean references with events

## Decision Guide

### Events vs Direct API Calls
- **Events**: modules should be independently deployable, listener failure must not fail publisher, multiple modules react to same trigger
- **Direct calls**: caller needs synchronous return value, single well-known consumer, same bounded context

### Completion Mode (Event Publication Registry)
- **`UPDATE`** (default): entries remain; pair with scheduled purge
- **`DELETE`**: high-throughput, no audit trail needed
- **`ARCHIVE`**: regulated domains requiring event audit trail

### Bootstrap Mode (@ApplicationModuleTest)
- **`STANDALONE`** (default): use for all module tests; mock cross-module deps
- **`DIRECT_DEPENDENCIES`**: testing event flows between two specific modules
- **`ALL_DEPENDENCIES`**: almost never — recreates `@SpringBootTest`

### @Externalized vs Programmatic Config
- **`@Externalized`**: simple topic + routing key per event (most cases)
- **`EventExternalizationConfiguration`**: complex routing, custom serialization, centralized control

## Anti-Patterns

- **The Leaky Repository** — Never expose repositories in root package. Other modules should call services, not query your data.
- **The Synchronous Trap** — Never use `@EventListener` for cross-module events. Use `@ApplicationModuleListener`. Plain `@EventListener` runs in the publisher's transaction — listener failure rolls back the publisher.
- **The Consumer-Owned Event** — Never put events in the consumer's package. Events belong in the publisher's root package. Consumer placement creates a reverse dependency `verify()` rejects.
- **The God Context** — Never default to `ALL_DEPENDENCIES` bootstrap mode. It defeats isolation. Start with `STANDALONE`.
- **The Silent Drift** — Never skip `verify()` in CI. Violations accumulate silently; untangling later is 10x harder.
- **The False Open** — Never use `Type.OPEN` on new modules. It exists solely for legacy migration.
- **The Missing Idempotency** — Never assume listeners execute exactly once. The Event Publication Registry resubmits failed events. Listeners must be idempotent — use unique constraints, conditional updates, or deduplication checks.

## Supporting Files

Load on demand for specific topics:

**References:**
- **`references/events.md`** — Publishing, listening, externalization, publication lifecycle, staleness, saga patterns, failed event management
- **`references/testing.md`** — Scenario API, verification tests, bootstrap modes, change-aware CI
- **`references/runtime.md`** — Flyway conventions, initializers, Moments API, observability, all config properties
- **`references/migration.md`** — Migration playbook (monolith to modulith), troubleshooting, dependencies (Gradle + Maven)

**Examples:**
- **`examples/patterns.md`** — Module setup, cross-module events with idempotent listeners, event externalization, Scenario API tests, production event management, module-aware Flyway

## References

- [Spring Modulith Reference Documentation](https://docs.spring.io/spring-modulith/reference/)
- [Spring Modulith API Documentation](https://docs.spring.io/spring-modulith/docs/current/api/)
