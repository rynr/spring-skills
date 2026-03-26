# Spring Modulith Events — Reference

## Publishing Events

```java
// Event record in module's root package (part of module API)
public record OrderCompleted(String orderId) {}

@Service
@RequiredArgsConstructor
public class OrderManagement {

    private final ApplicationEventPublisher events;

    @Transactional
    public void completeOrder(String orderId) {
        // ... business logic
        events.publishEvent(new OrderCompleted(orderId));
    }
}
```

## Listening to Events

```java
// In the inventory module's internal sub-package
@Component
@RequiredArgsConstructor
class InventoryEventListener {

    private final InventoryService inventoryService;

    @ApplicationModuleListener  // = @Async + @Transactional(REQUIRES_NEW) + @TransactionalEventListener
    void on(OrderCompleted event) {
        inventoryService.decreaseStock(event.orderId());
    }
}
```

## Externalized Events (Kafka, AMQP, JMS)

```java
@Externalized("order-events::#{#this.orderId()}")
public record OrderCompleted(String orderId) {}

// SpEL with Spring bean reference for complex routing
@Externalized("topic::#{@routingService.computeKey(#this)}")
public record SomeEvent() {}
```

### Programmatic Configuration (alternative to @Externalized)

```java
@Bean
EventExternalizationConfiguration eventExternalizationConfiguration() {
    return EventExternalizationConfiguration.externalizing()
        .select(EventExternalizationConfiguration.annotatedAsExternalized())
        .mapping(SomeEvent.class, event -> /* transform */)
        .routeKey(WithKeyProperty.class, WithKeyProperty::getKey)
        .build();
}
```

Use programmatic config when: routing logic is complex, you need custom serialization/headers, or you want centralized externalization control instead of per-event annotations.

## Event Publication Registry

Tracks event publications transactionally — built-in outbox pattern.

```properties
spring.modulith.events.republish-outstanding-events-on-restart=true
spring.modulith.events.completion-mode=UPDATE
spring.modulith.events.jdbc.schema-initialization.enabled=true
spring.modulith.events.externalization.enabled=true
spring.modulith.events.externalization.serialize-externalization=true
```

| Completion Mode | Behavior | When to Use |
|-----------------|----------|-------------|
| `UPDATE` | Sets completion date; entries remain; requires manual purging | Default for most apps; pair with scheduled purge job |
| `DELETE` | Removes entry on completion; no audit trail | High-throughput systems where audit trail is unnecessary |
| `ARCHIVE` | Copies to archive table, deletes original | Regulated domains requiring event audit trail (finance, healthcare) |

## Event Publication Lifecycle (2.0+)

Publications move through a 5-state lifecycle:

```
PUBLISHED → PROCESSING → COMPLETED (success)
                       → FAILED (listener threw exception)
FAILED → RESUBMITTED → PROCESSING → ...
```

| State | Meaning |
|-------|---------|
| `PUBLISHED` | Event persisted, not yet picked up by a listener |
| `PROCESSING` | Listener is currently handling the event |
| `COMPLETED` | Listener finished successfully |
| `FAILED` | Listener threw an exception; eligible for resubmission |
| `RESUBMITTED` | Previously failed, retrying |

Each publication tracks `completionAttempts` and `lastResubmissionDate` for retry policy decisions.

## Staleness Monitor (2.0+)

A scheduled background task marks stuck publications as `FAILED` after configurable durations. This prevents events from being stuck forever if a listener crashes mid-processing.

```properties
# How long before a PUBLISHED event is considered stuck
spring.modulith.events.staleness.published=5m

# How long before a PROCESSING event is considered stuck
spring.modulith.events.staleness.processing=5m

# How long before a RESUBMITTED event is considered stuck
spring.modulith.events.staleness.resubmitted=5m

# How often to check for stale publications
spring.modulith.events.staleness.check-interval=1m
```

**Configure these in production.** Without staleness monitoring, a crashed listener leaves events in `PUBLISHED` or `PROCESSING` forever — they will never be retried.

## Managing Event Publications

```java
@Autowired CompletedEventPublications completed;
@Autowired IncompleteEventPublications incomplete;
@Autowired FailedEventPublications failed;

// Resubmit failed events older than 1 hour
incomplete.resubmit(pub -> pub.getPublicationDate().isOlderThan(Duration.ofHours(1)));

// Purge completed events older than 7 days
completed.deletePublicationsOlderThan(Duration.ofDays(7));

// Resubmit failed publications with options
failed.resubmit(ResubmissionOptions.builder()
    .batchSize(50)                              // Process in batches
    .maxInFlight(10)                            // Concurrent resubmissions
    .minimumAge(Duration.ofMinutes(5))          // Wait before retrying
    .filter(pub -> pub.getCompletionAttempts() < 3)  // Max retry limit
    .build());
```

## JDBC Event Publication Schema

For teams managing DDL manually (not using `schema-initialization.enabled=true`):

```sql
CREATE TABLE EVENT_PUBLICATION (
    ID                     UUID NOT NULL,
    LISTENER_ID            VARCHAR(512) NOT NULL,
    EVENT_TYPE             VARCHAR(512) NOT NULL,
    SERIALIZED_EVENT       TEXT NOT NULL,
    PUBLICATION_DATE       TIMESTAMP NOT NULL,
    COMPLETION_DATE        TIMESTAMP,
    STATUS                 VARCHAR(20),           -- 2.0+: PUBLISHED, PROCESSING, COMPLETED, FAILED, RESUBMITTED
    COMPLETION_ATTEMPTS    INTEGER DEFAULT 0,     -- 2.0+: retry count
    LAST_RESUBMISSION_DATE TIMESTAMP,             -- 2.0+: last retry timestamp
    PRIMARY KEY (ID)
);
```

Use `spring.modulith.events.jdbc.schema` to specify a custom schema name. Set `spring.modulith.events.jdbc.use-legacy-structure=true` only when migrating from pre-2.0 schema.

## Saga Pattern (Multi-Module Event Chains)

```
OrderModule                   PaymentModule                InventoryModule
    |-- OrderPlaced ------------>|                            |
    |                            |-- PaymentProcessed ------->|
    |                            |                            |-- StockReserved
    |<-- OrderConfirmed ---------|                            |
```

Each step is an `@ApplicationModuleListener` in its respective module. The Event Publication Registry ensures each step is tracked and retried on failure.

Compensation (rollback):
```java
@ApplicationModuleListener
void on(PaymentFailed event) {
    events.publishEvent(new StockReleaseRequested(event.orderId()));
}
```
