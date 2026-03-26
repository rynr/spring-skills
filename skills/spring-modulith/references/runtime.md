# Spring Modulith Runtime & Infrastructure — Reference

## Module-Aware Flyway (v2.0+)

```properties
spring.modulith.runtime.flyway-enabled=true
```

Convention:
```
db/migration/
├── __root/              # Root migrations (shared schema, default tracking table)
│   └── V1__init.sql
├── order/               # Order module migrations (flyway_schema_history_order)
│   └── V1__create_orders.sql
└── inventory/           # Inventory module (flyway_schema_history_inventory)
    └── V1__create_inventory.sql
```

- Version numbers are **scoped per module** (each module has its own V1, V2, etc.)
- Migrations execute in **module dependency order**
- Module tests only run migrations for included modules
- Root migrations use the default `flyway_schema_history` table

## ApplicationModuleInitializer

Executes initialization code in module dependency order at startup:

```java
@Component
class MyInitializer implements ApplicationModuleInitializer {
    @Override
    public void initialize() { /* runs after dependent module initializers */ }
}
```

## Runtime Verification

```properties
spring.modulith.runtime.verification-enabled=true  # Verify module structure at startup; violations abort app
```

## Actuator Endpoint

`/actuator/modulith` — exposes module structure as JSON. Requires `spring-modulith-starter-insight`.

Response includes per module:
- `name` — module identifier
- `basePackage` — root package
- `dependencies` — list with `target` and `types` (`DEFAULT`, `USES_COMPONENT`, `EVENT_LISTENER`)
- `namedInterfaces` — exposed named interfaces
- `parent` / `nested` — nesting relationships (1.3+)

Use the dependency `types` field to identify coupling patterns: many `USES_COMPONENT` dependencies suggest tight coupling that should be replaced with events.

## Observability

`spring-modulith-starter-insight` auto-instruments all module API beans with Micrometer spans. Traces cross-module calls and async event flows. Compatible with Zipkin, OpenTelemetry, Datadog.

For debugging async event flows across modules:
- Each `@ApplicationModuleListener` invocation gets its own span, linked to the publishing span
- Use distributed tracing to follow event chains across module boundaries
- The span names include the module and listener method for easy identification

```properties
spring.modulith.default-async-termination=2s  # Grace period for async event processing on shutdown
```

## Moments API (Passage of Time)

```java
@Component
class SubscriptionManager {

    @EventListener
    void on(MonthHasPassed event) {
        // Monthly billing, subscription renewal, etc.
    }
}
```

Available: `HourHasPassed`, `DayHasPassed`, `WeekHasPassed`, `MonthHasPassed`, `QuarterHasPassed`, `YearHasPassed`.

```properties
spring.modulith.moments.enable-time-machine=false  # Enable TimeMachine bean for testing
spring.modulith.moments.granularity=hours           # hours or days
spring.modulith.moments.zone-id=UTC
spring.modulith.moments.locale=en
spring.modulith.moments.quarter-start-month=JANUARY
```

## All Configuration Properties

```properties
# Event Publication
spring.modulith.events.republish-outstanding-events-on-restart=true
spring.modulith.events.completion-mode=UPDATE|DELETE|ARCHIVE
spring.modulith.events.jdbc.schema-initialization.enabled=true
spring.modulith.events.jdbc.schema=<schema-name>
spring.modulith.events.jdbc.use-legacy-structure=false
spring.modulith.events.externalization.enabled=true
spring.modulith.events.externalization.serialize-externalization=true
spring.modulith.events.kafka.enable-json=true
spring.modulith.events.rabbitmq.enable-json=true

# Event Staleness Monitor (2.0+)
spring.modulith.events.staleness.published=5m
spring.modulith.events.staleness.processing=5m
spring.modulith.events.staleness.resubmitted=5m
spring.modulith.events.staleness.check-interval=1m

# Module Detection
spring.modulith.detection-strategy=direct-sub-packages|explicitly-annotated|<custom-class>

# Runtime
spring.modulith.runtime.verification-enabled=true|false
spring.modulith.runtime.flyway-enabled=true|false
spring.modulith.default-async-termination=2s

# Moments
spring.modulith.moments.enable-time-machine=false
spring.modulith.moments.granularity=hours|days
spring.modulith.moments.zone-id=UTC
spring.modulith.moments.locale=en
spring.modulith.moments.quarter-start-month=JANUARY

# Change-Aware Tests
spring.modulith.test.reference-commit=<commit-sha>
```
