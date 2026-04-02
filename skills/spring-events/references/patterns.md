# Spring Events Advanced Patterns

## Choreography-Based Saga

Multiple modules collaborate through events without a central orchestrator:

```
OrderModule                  PaymentModule                InventoryModule
    |                            |                            |
    |-- OrderPlaced ------------>|                            |
    |                            |-- PaymentProcessed ------->|
    |                            |                            |-- StockReserved --> done
    |                        (on failure)                     |
    |                            |-- PaymentFailed ---------->|
    |<-- OrderCancelled ---------|                            |-- StockReleased
```

Each step is an `@ApplicationModuleListener`. The Event Publication Registry ensures delivery.

**Design rule:** For every forward event, define what compensating event is needed if a later step fails. Compensation is not optional.

```java
@ApplicationModuleListener
void on(PaymentFailed event) {
    inventoryService.releaseStock(event.orderId());
    events.publishEvent(new StockReleased(event.orderId()));
}
```

## Event Versioning

Events are contracts. Prefer additive evolution:

### Additive Changes (Non-Breaking)

```java
// V1
public record OrderCompleted(String orderId, BigDecimal totalAmount) {}

// V2 — new field with default, backward compatible
public record OrderCompleted(String orderId, BigDecimal totalAmount, String currencyCode) {
    public OrderCompleted(String orderId, BigDecimal totalAmount) {
        this(orderId, totalAmount, "EUR");
    }
}
```

### Breaking Changes

1. Create a new event type (`OrderCompletedV2`)
2. Publish both during migration
3. Migrate listeners to the new type
4. Remove the old event

Avoid breaking changes — additive evolution is almost always sufficient.

## Idempotent Listeners

The Event Publication Registry guarantees at-least-once delivery. Listeners must handle redelivery.

### Natural Idempotency (Preferred)

```java
@ApplicationModuleListener
void on(OrderCompleted event) {
    shipment.setStatus(ShipmentStatus.READY);     // Safe to repeat
    shipmentRepository.save(shipment);
}
```

### Deduplication by Event ID

For non-idempotent operations (increments, transfers):

```java
public record OrderCompleted(UUID eventId, String orderId, BigDecimal totalAmount, Instant completedAt) {
    public OrderCompleted(String orderId, BigDecimal totalAmount) {
        this(UUID.randomUUID(), orderId, totalAmount, Instant.now());
    }
}

@ApplicationModuleListener
void on(OrderCompleted event) {
    if (processedEventRepository.existsByEventId(event.eventId())) {
        return;
    }
    account.incrementBalance(event.totalAmount());
    processedEventRepository.save(new ProcessedEvent(event.eventId()));
}
```

Use database constraints (unique indexes) as a safety net even with deduplication.

## Event Enrichment

### Listener Queries Its Own Data (Preferred)

```java
// Publisher sends minimal event
events.publishEvent(new OrderCompleted(orderId, totalAmount));

// Listener enriches from its own data
@ApplicationModuleListener
void on(OrderCompleted event) {
    var customer = customerRepository.findByOrderId(event.orderId());
    notificationService.send(customer.getEmail(), "Order completed");
}
```

**Never query another module's data to enrich an event** — it creates hidden coupling.

## @EventListener Advanced Features

### Return Value Chaining

`@EventListener` methods can return an event (or `Collection<?>`) to publish automatically:

```java
@EventListener
OrderShipped on(PaymentProcessed event) {
    return new OrderShipped(event.orderId());    // Published automatically
}
```

Does **not** work with `@Async` — return value is silently ignored.

## Conditional Listening

### SpEL Conditions

```java
@EventListener(condition = "#event.totalAmount.compareTo(T(java.math.BigDecimal).valueOf(1000)) > 0")
void onHighValueOrder(OrderCompleted event) {
    vipService.flagForReview(event.orderId());
}
```

Requires `-parameters` compiler flag for argument name access in SpEL.

### Multiple Event Types

```java
@EventListener({OrderCompleted.class, OrderCancelled.class})
void on(Object event) { /* instanceof to branch */ }
```

Prefer separate methods per event type — `instanceof` in listeners is a code smell.

## Generic Events and Type Erasure

`@EventListener` for generic events (e.g., `EntityCreatedEvent<Person>`) doesn't work due to type erasure. The fix:

```java
public class EntityCreatedEvent<T> implements ResolvableTypeProvider {
    private final T entity;

    public EntityCreatedEvent(T entity) { this.entity = entity; }

    @Override
    public ResolvableType getResolvableType() {
        return ResolvableType.forClassWithGenerics(
            getClass(), ResolvableType.forInstance(entity));
    }

    public T getEntity() { return entity; }
}
```

Now `@EventListener` for `EntityCreatedEvent<Person>` correctly matches.

## Event Publication Registry Deep Dive

### Publication Lifecycle (Modulith 2.0)

| State | Description |
|-------|-------------|
| `PUBLISHED` | Stored, waiting to be processed |
| `PROCESSING` | Listener claimed and is executing |
| `COMPLETED` | Listener finished successfully |
| `FAILED` | Listener threw or marked by staleness monitor |
| `RESUBMITTED` | Previously failed, queued for reprocessing |

Tracked metadata: `getLastResubmissionDate()`, `getCompletionAttempts()`.

### Staleness Monitor

Automatically marks stuck publications as `FAILED`:

```yaml
spring:
  modulith:
    events:
      staleness:
        published: PT1H        # Mark PUBLISHED entries older than 1h as FAILED
        processing: PT1H       # Mark PROCESSING entries older than 1h as FAILED
        resubmitted: PT1H      # Mark RESUBMITTED entries older than 1h as FAILED
        check-interval: PT10S  # How often to check
```

Default: all zero (disabled). Enable in production to catch stuck publications.

### Resubmission with Policies

```java
@Scheduled(fixedDelay = 60_000)
void resubmitFailedEvents() {
    failedEvents.resubmit(
        ResubmissionOptions.defaults()
            .withBatchSize(100)
            .withMinAge(Duration.ofMinutes(5))
            .withFilter(pub -> pub.getCompletionAttempts() < 3)
    );
}

@Scheduled(cron = "0 0 3 * * *")
void purgeCompletedEvents() {
    completedEvents.deletePublicationsOlderThan(Duration.ofDays(30));
}
```

### Completion Modes

| Mode | Behavior | Use When |
|------|----------|----------|
| `UPDATE` | Marks row as complete (keeps in same table) | Simple setups, small volume |
| `DELETE` | Removes row on completion | High volume, no audit trail needed |
| `ARCHIVE` | Moves to archive table on completion | Audit trail + clean active table |

### Registry Trigger Annotation (Modulith 2.1)

By default, all `@TransactionalEventListener(AFTER_COMMIT)` create registry entries — including Spring's internal events which may not be serializable.

```yaml
spring:
  modulith:
    events:
      registry-trigger-annotation: org.springframework.modulith.events.ApplicationModuleListener
```

Set this to only track `@ApplicationModuleListener` events, avoiding serialization failures with non-serializable framework events.

## Scheduled Event Maintenance

Production checklist for event-driven systems:

```java
@Component
@RequiredArgsConstructor
class EventMaintenanceJob {
    private final FailedEventPublications failedEvents;
    private final CompletedEventPublications completedEvents;

    @Scheduled(fixedDelay = 60_000)
    void resubmitStuckEvents() {
        failedEvents.resubmit(
            ResubmissionOptions.defaults()
                .withMinAge(Duration.ofMinutes(5))
                .withFilter(pub -> pub.getCompletionAttempts() < 3));
    }

    @Scheduled(cron = "0 0 3 * * *")
    void purgeCompletedEvents() {
        completedEvents.deletePublicationsOlderThan(Duration.ofDays(30));
    }
}
```

## Key Guidelines

- **Design event flows as DAGs** — never create cycles. Draw the flow before implementing
- **Compensation is not optional** — every saga step needs a reverse
- **Version events additively** — add fields, don't remove or rename
- **Idempotency is the listener's responsibility** — infrastructure guarantees at-least-once, not exactly-once
- **Keep events thin** — IDs and essential state. Listeners query their own stores
- **Enable staleness monitoring in production** — stuck publications are invisible without it
- **Set max completion attempts** — prevent infinite retry loops with `withFilter(pub -> pub.getCompletionAttempts() < N)`
