# Spring Modulith Migration — Reference

## Migration Playbook

Adopting Spring Modulith in an existing monolith:

1. **Add dependencies + `@Modulithic`** — run `ApplicationModules.of(App.class)` to see auto-detected modules
2. **Start all modules as `OPEN`** — existing code compiles without violations
3. **Generate documentation** — `Documenter` produces PlantUML diagrams and Module Canvases revealing the actual dependency graph
4. **Tighten one module at a time** — pick the module with fewest inbound deps, change to `CLOSED`, fix violations:
   - Move shared types to the module's root package (making them API)
   - Create named interfaces (`spi/`) for extension points
   - Replace direct bean access with events
   - Move truly shared types to a `shared` module
5. **Suppress known violations during transition**:
   ```java
   ApplicationModules.of(App.class)
       .detectViolations()
       .filter(v -> !v.getMessage().contains("legacy"))
       .throwIfPresent();
   ```
6. **Add events incrementally** — start with the most painful coupling points where module changes frequently cascade
7. **Gate CI on `verify()`** — once all modules are `CLOSED`, enforce automatically

## Troubleshooting

### `verify()` Fails

1. Read the violation message — it names source module, target module, and the offending type
2. If the type is in `internal/`, move it to root package (API) or expose via named interface
3. Check for reverse event dependencies — move events to publisher's package
4. Check `allowedDependencies` — add the target or replace with an event
5. During migration, use `detectViolations().filter().throwIfPresent()` to suppress temporarily

### Events Silently Disappear

1. Query `EVENT_PUBLICATION` table — check `STATUS` column for stuck `PUBLISHED`/`PROCESSING` entries
2. Configure `spring.modulith.events.staleness.*` — without it, crashed listeners leave events stuck forever
3. Check listener exceptions — failures move publications to `FAILED`; use `FailedEventPublications.resubmit()` to retry
4. Use distributed tracing (`spring-modulith-starter-insight`) to see if listeners were invoked
5. Check `republish-outstanding-events-on-restart` setting

### Slow Module Tests

1. Switch from `ALL_DEPENDENCIES` to `STANDALONE`
2. Many `@MockitoBean` = high coupling — replace with events
3. Mock or disable heavy `ApplicationModuleInitializer` implementations

## Dependencies

### Gradle

```gradle
dependencyManagement {
    imports { mavenBom "org.springframework.modulith:spring-modulith-bom:${springModulithVersion}" }
}
dependencies {
    // Always include
    implementation 'org.springframework.modulith:spring-modulith-starter-core'
    testImplementation 'org.springframework.modulith:spring-modulith-starter-test'

    // Pick one persistence backend for event publication registry
    implementation 'org.springframework.modulith:spring-modulith-starter-jpa'      // or -jdbc, -mongodb

    // Add if needed
    implementation 'org.springframework.modulith:spring-modulith-events-kafka'     // event externalization (or -amqp, -jms)
    implementation 'org.springframework.modulith:spring-modulith-moments'          // passage-of-time events
    runtimeOnly    'org.springframework.modulith:spring-modulith-runtime'          // module-aware Flyway + initializers
    runtimeOnly    'org.springframework.modulith:spring-modulith-starter-insight'  // actuator + observability
    testImplementation 'org.springframework.modulith:spring-modulith-junit'        // change-aware test execution (CI)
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
