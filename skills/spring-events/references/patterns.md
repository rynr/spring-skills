# Spring Events Advanced Patterns — Reference

## Choreography-Based Saga

Multiple modules collaborate through events without a central orchestrator. Each module reacts to events and publishes its own:

```
OrderModule                  PaymentModule                InventoryModule
    |                            |                            |
    |-- OrderPlaced ------------>|                            |
    |                            |-- PaymentProcessed ------->|
    |                            |                            |-- StockReserved --> done
    |                            |                            |
    |                        (on failure)                     |
    |                            |-- PaymentFailed ---------->|
    |<-- OrderCancelled ---------|                            |-- StockReleased
```

Each step is an `@ApplicationModuleListener` in its module. The Event Publication Registry ensures delivery.

### Compensation

When a downstream step fails, publish a compensating event:

```java
// In InventoryModule
@ApplicationModuleListener
void on(PaymentFailed event) {
    inventoryService.releaseStock(event.orderId());
    events.publishEvent(new StockReleased(event.orderId()));
}

// In OrderModule
@ApplicationModuleListener
void on(PaymentFailed event) {
    orderService.cancel(event.orderId());
    events.publishEvent(new OrderCancelled(event.orderId()));
}
```

Design rule: for every forward event, consider what compensating event is needed if a later step fails.

## Event Versioning

Events are contracts. When you need to change an event's structure:

### Additive Changes (Non-Breaking)

Add new optional fields with defaults:

```java
// V1
public record OrderCompleted(String orderId, BigDecimal totalAmount) {}

// V2 — backward compatible, new field with default
public record OrderCompleted(
    String orderId,
    BigDecimal totalAmount,
    String currencyCode           // New — listeners that don't use it are unaffected
) {
    // Convenience constructor for backward compatibility in tests
    public OrderCompleted(String orderId, BigDecimal totalAmount) {
        this(orderId, totalAmount, "EUR");
    }
}
```

### Breaking Changes

If you must remove or rename fields:

1. **Create a new event type** (`OrderCompletedV2`)
2. **Publish both versions** during a migration period
3. **Migrate listeners** to the new type
4. **Remove the old event** once all listeners are migrated

Avoid breaking changes — additive evolution is almost always sufficient.

## Idempotent Listeners

Listeners must handle redelivery gracefully. The Event Publication Registry retries on failure, and application restarts resubmit outstanding events.

### Deduplication by Event ID

```java
public record OrderCompleted(
    UUID eventId,                   // Unique per publication
    String orderId,
    BigDecimal totalAmount,
    Instant completedAt
) {
    public OrderCompleted(String orderId, BigDecimal totalAmount) {
        this(UUID.randomUUID(), orderId, totalAmount, Instant.now());
    }
}
```

```java
@ApplicationModuleListener
void on(OrderCompleted event) {
    if (processedEventRepository.existsByEventId(event.eventId())) {
        return;     // Already processed — skip
    }
    // ... process event
    processedEventRepository.save(new ProcessedEvent(event.eventId()));
}
```

### Natural Idempotency

Prefer operations that are naturally idempotent:

```java
// Idempotent — setting a status is safe to repeat
@ApplicationModuleListener
void on(OrderCompleted event) {
    shipment.setStatus(ShipmentStatus.READY);     // Same result if called twice
    shipmentRepository.save(shipment);
}

// NOT idempotent — incrementing is dangerous to repeat
@ApplicationModuleListener
void on(OrderCompleted event) {
    account.incrementBalance(event.totalAmount()); // Doubles the amount on retry
}
```

For non-idempotent operations, use deduplication or database constraints (unique indexes).

## Event Enrichment

Sometimes listeners need data the publisher doesn't own. Two approaches:

### Approach 1: Listener Queries Its Own Data (Preferred)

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

### Approach 2: Enrichment in the Event (Only When Publisher Owns the Data)

```java
// Only include data the publisher already has
events.publishEvent(new OrderCompleted(orderId, totalAmount, customerEmail));
```

**Never query another module's data to enrich an event** — it creates a hidden coupling.

## Conditional Listening

### SpEL Conditions

```java
@EventListener(condition = "#event.totalAmount > 1000")
void on(OrderCompleted event) {
    // Only triggered for high-value orders
    vipService.flagForReview(event.orderId());
}
```

### Multiple Event Types

```java
@EventListener({OrderCompleted.class, OrderCancelled.class})
void on(Object event) {
    // Triggered for both event types — use instanceof to branch
}
```

Prefer separate methods per event type — `instanceof` checks in listeners are a code smell.

## Scheduled Event Resubmission

For production systems, schedule periodic resubmission of stuck events:

```java
@Configuration
@EnableScheduling
class EventMaintenanceConfig {}

@Component
@RequiredArgsConstructor
class EventMaintenanceJob {

    private final IncompleteEventPublications incompleteEvents;
    private final CompletedEventPublications completedEvents;

    @Scheduled(fixedDelay = 60_000)    // Every minute
    void resubmitStuckEvents() {
        incompleteEvents.resubmit(pub ->
            pub.getPublicationDate().isBefore(Instant.now().minus(Duration.ofMinutes(5))));
    }

    @Scheduled(cron = "0 0 3 * * *")  // Daily at 3 AM
    void purgeCompletedEvents() {
        completedEvents.deletePublicationsOlderThan(Duration.ofDays(30));
    }
}
```

## Key Guidelines

- **Design event flows as DAGs** — never create cycles. Draw the flow before implementing
- **Compensation is not optional** — every saga step needs a reverse. Plan it upfront
- **Version events additively** — add fields, don't remove or rename
- **Idempotency is the listener's responsibility** — the infrastructure guarantees at-least-once, not exactly-once
- **Keep events thin** — IDs and essential state. Listeners query their own stores for details
