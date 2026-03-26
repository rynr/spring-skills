# Spring Modulith Testing — Reference

## Module Structure Verification

```java
class ModularityTests {

    ApplicationModules modules = ApplicationModules.of(AppApplication.class);

    @Test
    void verifyModularStructure() {
        modules.verify();
    }

    @Test
    void createDocumentation() {
        new Documenter(modules)
            .writeModulesAsPlantUml()
            .writeIndividualModulesAsPlantUml()
            .writeModuleCanvases();
    }
}
```

### Programmatic Violation Handling

```java
ApplicationModules.of(Application.class)
    .detectViolations()
    .filter(violation -> /* custom filtering */)
    .throwIfPresent();
```

Use `detectViolations().filter()` during migration to suppress known violations while progressively tightening module boundaries.

### Custom Verification (jMolecules)

```java
ApplicationModules.of(Application.class)
    .verify(VerificationOptions.defaults()
        .addingCustomVerification(/* custom ArchUnit rules */));
```

When jMolecules is on the classpath, hexagonal architecture rules (ports/adapters) are verified automatically alongside module boundaries.

## @ApplicationModuleTest

Replaces `@SpringBootTest` — bootstraps only the target module's Spring context.

### Scenario API: Stimulate + Wait for Event

```java
@ApplicationModuleTest
class OrderModuleIntegrationTest {

    @Autowired OrderManagement orders;

    @Test
    void shouldPublishEventOnCompletion(Scenario scenario) {
        scenario.stimulate(() -> orders.completeOrder("order-1"))
            .andWaitForEventOfType(OrderCompleted.class)
            .matchingMappedValue(OrderCompleted::orderId, "order-1")
            .toArrive();
    }
}
```

### Scenario API: Publish Event + Wait for State Change

```java
@ApplicationModuleTest(mode = BootstrapMode.DIRECT_DEPENDENCIES)
class InventoryModuleIntegrationTest {

    @Test
    void shouldDecreaseStockOnOrderCompleted(Scenario scenario) {
        scenario.publish(new OrderCompleted("order-1"))
            .andWaitForStateChange(() -> inventoryRepo.findByOrderId("order-1"))
            .andVerify(result -> assertThat(result.getStatus()).isEqualTo("RESERVED"));
    }
}
```

### AssertablePublishedEvents (Synchronous Verification)

```java
@Test
void shouldPublishEvents(AssertablePublishedEvents events) {
    orderService.completeOrder("order-1");

    assertThat(events)
        .contains(OrderCompleted.class)
        .matching(OrderCompleted::orderId, "order-1");
}
```

### Scenario Customization (Timeouts)

```java
scenario.publish(event)
    .customize(cf -> cf.atMost(Duration.ofSeconds(2)))
    .andWaitForEventOfType(SomeEvent.class)
    .toArrive();
```

**Important:** Database changes are **never rolled back** in Scenario tests. Use `andCleanup(...)` for manual cleanup.

## Bootstrap Modes

| Mode | Description | When to Use |
|------|-------------|-------------|
| `STANDALONE` (default) | Only the module under test | Default for all module tests; mock cross-module deps |
| `DIRECT_DEPENDENCIES` | Module + direct dependencies | Testing event flows between two specific modules |
| `ALL_DEPENDENCIES` | Module + transitive dependencies | Almost never; only for full integration smoke tests |

If `@ApplicationModuleTest` requires many `@MockitoBean` annotations, it indicates **high coupling** — replace direct cross-module bean references with events.

## Change-Aware Test Execution (CI Optimization)

Add `spring-modulith-junit` dependency. Tests are skipped if:
- Module has no changes since reference commit
- No transitive dependency on a changed module

Backs off when build files (`build.gradle`, `pom.xml`) or classpath resources changed.

```properties
# CI configuration
spring.modulith.test.reference-commit=<base-branch-sha>
```
