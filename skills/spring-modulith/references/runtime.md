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

`/actuator/modulith` — exposes module structure (names, dependencies, types) as JSON. Requires `spring-modulith-starter-insight`.

## Observability

`spring-modulith-starter-insight` auto-instruments all module API beans with Micrometer spans. Traces cross-module calls and async event flows. Compatible with Zipkin, OpenTelemetry, Datadog.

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
```

## All Configuration Properties

```properties
# Event Publication
spring.modulith.events.republish-outstanding-events-on-restart=true
spring.modulith.events.completion-mode=UPDATE|DELETE|ARCHIVE
spring.modulith.events.jdbc.schema-initialization.enabled=true
spring.modulith.events.externalization.serialize-externalization=true

# Module Detection
spring.modulith.detection-strategy=direct-sub-packages|explicitly-annotated|<custom-class>

# Runtime
spring.modulith.runtime.verification-enabled=true|false
spring.modulith.runtime.flyway-enabled=true|false

# Moments
spring.modulith.moments.enable-time-machine=false
spring.modulith.moments.granularity=hours|days
spring.modulith.moments.zone-id=UTC
spring.modulith.moments.quarter-start-month=JANUARY

# Change-Aware Tests
spring.modulith.test.reference-commit=<commit-sha>
```
