---
name: spring-modulith
description: Guide Spring Modulith architecture and development. Use when structuring Spring Boot applications into modules, defining module boundaries, working with application events, configuring module-aware Flyway migrations, or when the user mentions modulith, application modules, or inter-module communication.
version: 1.0.0
tags: [architecture, modularity, events, modules]
triggers:
  - structuring Spring Boot applications into modules
  - defining module boundaries
  - working with application events
  - configuring module-aware Flyway migrations
  - inter-module communication patterns
spring_versions:
  boot: ">=3.2"
  project: "Spring Modulith >=2.0"
depends_on: [spring-boot]
---

# Spring Modulith

Enforces modular architecture in Spring Boot through package conventions, event-driven communication, and verification tests.

**Do NOT Load** for general Spring Boot development without modular structure concerns.

## Package Structure

```
com.example.app/                  # Main application package
├── AppApplication.java           # @SpringBootApplication + @Modulithic
├── order/                        # Module API = root package (public types)
│   ├── OrderCompleted.java       # Event record (API)
│   ├── OrderManagement.java      # Service interface (API)
│   ├── internal/                 # Internal — NOT accessible by other modules
│   └── spi/                      # @NamedInterface("spi") — selectively exposed
├── inventory/                    # Another module
└── shared/                       # Shared kernel (@Modulithic.sharedModules)
```

## Module Configuration

```java
@Modulithic(systemName = "My System", sharedModules = {"shared", "security"})
@SpringBootApplication
class AppApplication {}
```

```java
// package-info.java — explicit dependency whitelist
@ApplicationModule(
    type = Type.CLOSED,                                  // OPEN for legacy migration only
    allowedDependencies = {"order", "shipping :: spi"}   // "module", "module :: named", "module :: *"
)
package com.example.app.inventory;
```

| Module Type | Behavior | Use Case |
|-------------|----------|----------|
| `CLOSED` (default) | Sub-packages are internal, only root = API | New modules |
| `OPEN` | All types exposed including sub-packages | Legacy migration (transitional — tighten to CLOSED) |

## Key Decisions

### Events vs Direct API Calls
- **Use events when**: modules should be independently deployable later, listener failure should NOT fail the publisher, multiple modules react to the same trigger
- **Use direct API calls when**: the caller needs a synchronous return value, there is a single well-known consumer, the operation is within the same bounded context

### Completion Mode (Event Publication Registry)
- **`UPDATE`** (default): Entries remain after completion. Pair with scheduled purge via `CompletedEventPublications.deletePublicationsOlderThan()`
- **`DELETE`**: High-throughput systems where audit trail is unnecessary
- **`ARCHIVE`**: Regulated domains requiring event audit trail (finance, healthcare)

### Bootstrap Mode (@ApplicationModuleTest)
- **`STANDALONE`** (default): Use for all module tests. Mock cross-module dependencies with `@MockitoBean`
- **`DIRECT_DEPENDENCIES`**: Only when testing event flows between two specific modules
- **`ALL_DEPENDENCIES`**: Almost never — recreates `@SpringBootTest` and defeats isolation purpose

### @Externalized vs Programmatic Config
- **`@Externalized`**: Simple topic + routing key per event. Use for most cases
- **`EventExternalizationConfiguration`**: Complex routing logic, custom serialization/headers, or centralized externalization control

## NEVER

- **Never expose repositories in module root package** — they are implementation details; other modules should call service methods, not query your data directly
- **Never use `@EventListener` for cross-module events** — use `@ApplicationModuleListener`; plain `@EventListener` runs synchronously in the publisher's transaction, so a listener failure rolls back the publisher
- **Never put event types in the consumer's package** — events belong in the *publisher's* root package; placing them in the consumer creates a reverse dependency that `verify()` will reject
- **Never default to `ALL_DEPENDENCIES` bootstrap mode** — it bootstraps the entire context, defeating the speed and isolation benefits of `@ApplicationModuleTest`
- **Never skip `modules.verify()` in CI** — architectural violations accumulate silently; by the time you notice, untangling is 10x harder than preventing
- **Never use `Type.OPEN` on new modules** — it exists solely as a migration aid for legacy code; new modules should always be `CLOSED`

## Dependencies (Gradle)

```gradle
dependencyManagement {
    imports { mavenBom 'org.springframework.modulith:spring-modulith-bom:2.0.3' }
}
dependencies {
    implementation 'org.springframework.modulith:spring-modulith-starter-core'
    implementation 'org.springframework.modulith:spring-modulith-starter-jpa'      // or -jdbc, -mongodb
    implementation 'org.springframework.modulith:spring-modulith-events-kafka'     // event externalization
    implementation 'org.springframework.modulith:spring-modulith-moments'          // passage of time
    runtimeOnly    'org.springframework.modulith:spring-modulith-runtime'          // initializers + module-aware Flyway
    runtimeOnly    'org.springframework.modulith:spring-modulith-starter-insight'  // actuator + observability
    testImplementation 'org.springframework.modulith:spring-modulith-starter-test'
    testImplementation 'org.springframework.modulith:spring-modulith-junit'        // change-aware tests (CI)
}
```

## Guidelines

- **One module = one bounded context** — align modules with domain boundaries
- **Events over direct calls** for cross-module communication (see Key Decisions for when direct calls are acceptable)
- **Keep module APIs small** — expose only what other modules genuinely need
- **Run `ApplicationModules.of(App.class).verify()` in CI** to catch violations early
- **Event types in publisher's root package** (part of module API); **listeners in `internal/`** (implementation detail)
- **Declare `allowedDependencies`** to make module contracts explicit and enforceable
- **Use named interfaces for SPIs** — expose extension points without exposing internals
- **Many `@MockitoBean` in a module test = high coupling** — replace direct cross-module bean references with events

## Reference Files

Load these when working on specific topics:

- **`references/events.md`** — Event publishing, listening, externalization, publication registry, saga patterns, and managing incomplete/completed publications
- **`references/testing.md`** — Scenario API patterns (stimulate, publish, state-change), verification tests, bootstrap modes, change-aware CI testing
- **`references/runtime.md`** — Module-aware Flyway conventions, ApplicationModuleInitializer, Moments API, observability, all configuration properties

## References

- [Spring Modulith Reference Documentation](https://docs.spring.io/spring-modulith/reference/)
- [Spring Modulith API Documentation](https://docs.spring.io/spring-modulith/docs/current/api/)
