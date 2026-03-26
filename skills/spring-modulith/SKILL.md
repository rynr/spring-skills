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
  - nested module structures
spring_versions:
  boot: ">=3.2"
  project: "Spring Modulith >=2.0"
depends_on: [spring-boot]
---

# Spring Modulith

Enforces modular architecture in Spring Boot through package conventions, event-driven communication, and verification tests.

**Do NOT Load** for general Spring Boot development without modular structure concerns.

## When to Use

- Structuring a Spring Boot application into logical modules with enforced boundaries
- Deciding between event-driven and direct API communication between modules
- Setting up module verification tests and architecture documentation
- Configuring module-aware Flyway migrations or module initialization order
- Migrating an existing monolith to a modular architecture
- Debugging module boundary violations or event publication failures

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
│       ├── internal/             # Internal to nested module
│       └── TrackingService.java  # Nested module API
└── shared/                       # Shared kernel (@Modulithic.sharedModules)
```

### Nested Modules (1.3+)

Annotate a sub-package with `@ApplicationModule` to create a nested module inside a parent:

```java
// package-info.java in com.example.app.inventory.tracking
@ApplicationModule
package com.example.app.inventory.tracking;
```

Access rules for nested modules:
- Nested modules **can** access their parent module's internals
- Parent modules **can** access nested module code
- Other top-level modules **cannot** access nested module internals
- Use for large modules that need internal structure without splitting into separate top-level modules

### Module Configuration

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

### Module Detection Strategies

```properties
spring.modulith.detection-strategy=direct-sub-packages|explicitly-annotated|<custom-class>
```

| Strategy | Behavior | When to Use |
|----------|----------|-------------|
| `direct-sub-packages` (default) | Every direct sub-package of the main class is a module | Convention-over-configuration projects |
| `explicitly-annotated` | Only `@ApplicationModule`-annotated packages become modules | Multi-module Gradle/Maven projects where not every package is a module |
| Custom class | Implement `ApplicationModuleDetectionStrategy` | Non-standard package layouts |

For multi-project builds contributing modules from external JARs, implement `ApplicationModuleSourceFactory` and register via `META-INF/spring.factories`.

### Documentation Generation

```java
new Documenter(modules)
    .writeModulesAsPlantUml()                // C4/UML component diagram
    .writeIndividualModulesAsPlantUml()       // Per-module diagrams
    .writeModuleCanvases();                   // Tabular overview per module
```

Module Canvas auto-detects per module: Spring components by stereotype, aggregate roots, published events, listened events, and configuration properties. Useful for onboarding and architecture review.

### Guidelines

- **One module = one bounded context** — align modules with domain boundaries
- **Events over direct calls** for cross-module communication (see Decision Guide for when direct calls are acceptable)
- **Keep module APIs small** — expose only what other modules genuinely need
- **Run `ApplicationModules.of(App.class).verify()` in CI** to catch violations early
- **Event types in publisher's root package** (part of module API); **listeners in `internal/`** (implementation detail)
- **Declare `allowedDependencies`** to make module contracts explicit and enforceable
- **Use named interfaces for SPIs** — expose extension points without exposing internals
- **Many `@MockitoBean` in a module test = high coupling** — replace direct cross-module bean references with events

## Decision Guide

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

## Anti-Patterns

- **The Leaky Repository** — Never expose repositories in module root package. They are implementation details; other modules should call service methods, not query your data directly. Leaking repositories creates tight data coupling that prevents independent module evolution.
- **The Synchronous Trap** — Never use `@EventListener` for cross-module events. Use `@ApplicationModuleListener` instead. Plain `@EventListener` runs synchronously in the publisher's transaction, so a listener failure rolls back the publisher — cascading failures across module boundaries.
- **The Consumer-Owned Event** — Never put event types in the consumer's package. Events belong in the *publisher's* root package. Placing them in the consumer creates a reverse dependency that `verify()` will reject — the publisher would depend on the consumer.
- **The God Context** — Never default to `ALL_DEPENDENCIES` bootstrap mode. It bootstraps the entire context, defeating the speed and isolation benefits of `@ApplicationModuleTest`. Start with `STANDALONE`, escalate only when proven necessary.
- **The Silent Drift** — Never skip `modules.verify()` in CI. Architectural violations accumulate silently. By the time you notice, untangling is 10x harder than preventing. Add it to your CI pipeline as a non-optional gate.
- **The False Open** — Never use `Type.OPEN` on new modules. It exists solely as a migration aid for legacy code. New modules should always be `CLOSED` to enforce encapsulation from the start.

## Migration Playbook

Adopting Spring Modulith in an existing monolith:

1. **Add dependencies and `@Modulithic`** — Add the BOM and starter-core. Annotate your main class. Run `ApplicationModules.of(App.class)` to see what Spring Modulith auto-detects as modules.

2. **Start all modules as `OPEN`** — This makes the existing code compile without violations. Run `verify()` — it will pass because `OPEN` modules expose everything.

3. **Generate documentation** — Use the `Documenter` to produce PlantUML diagrams and Module Canvases. This reveals the actual dependency graph — often surprising.

4. **Tighten one module at a time** — Pick the module with fewest inbound dependencies. Change it to `CLOSED`. Run `verify()`. Fix violations by:
   - Moving shared types to the module's root package (making them API)
   - Creating named interfaces (`spi/`) for extension points
   - Replacing direct bean access with events
   - Moving truly shared types to a `shared` module

5. **Use `detectViolations().filter()` during transition** — Suppress known violations you plan to fix later:
   ```java
   ApplicationModules.of(App.class)
       .detectViolations()
       .filter(v -> !v.getMessage().contains("legacy.util"))
       .throwIfPresent();
   ```

6. **Add event-driven communication incrementally** — Don't convert everything at once. Start with the most painful coupling points where module changes frequently cascade.

7. **Gate CI on `verify()`** — Once all modules are `CLOSED`, make verification a CI gate. From this point, the architecture is enforced automatically.

## Dependencies

### Gradle

```gradle
dependencyManagement {
    imports { mavenBom "org.springframework.modulith:spring-modulith-bom:${springModulithVersion}" }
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

### Maven

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.modulith</groupId>
            <artifactId>spring-modulith-bom</artifactId>
            <version>${spring-modulith.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Use the BOM version compatible with your Spring Boot version. Check the [Spring Modulith releases](https://github.com/spring-projects/spring-modulith/releases) for the mapping.

## Resource Files

Load these when working on specific topics:

- **`resources/events.md`** — Event publishing, listening, externalization, publication registry, lifecycle states, staleness monitoring, saga patterns, and managing incomplete/completed/failed publications
- **`resources/testing.md`** — Scenario API patterns (stimulate, publish, state-change), verification tests, bootstrap modes, change-aware CI testing
- **`resources/runtime.md`** — Module-aware Flyway conventions, ApplicationModuleInitializer, Moments API, observability, all configuration properties

## References

- [Spring Modulith Reference Documentation](https://docs.spring.io/spring-modulith/reference/)
- [Spring Modulith API Documentation](https://docs.spring.io/spring-modulith/docs/current/api/)
