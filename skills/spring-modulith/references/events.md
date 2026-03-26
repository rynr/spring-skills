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
spring.modulith.events.externalization.serialize-externalization=true
```

| Completion Mode | Behavior | When to Use |
|-----------------|----------|-------------|
| `UPDATE` | Sets completion date; entries remain; requires manual purging | Default for most apps; pair with scheduled purge job |
| `DELETE` | Removes entry on completion; no audit trail | High-throughput systems where audit trail is unnecessary |
| `ARCHIVE` | Copies to archive table, deletes original | Regulated domains requiring event audit trail (finance, healthcare) |

## Managing Event Publications

```java
@Autowired CompletedEventPublications completed;
@Autowired IncompleteEventPublications incomplete;

// Resubmit failed events older than 1 hour
incomplete.resubmit(pub -> pub.getPublicationDate().isOlderThan(Duration.ofHours(1)));

// Purge completed events older than 7 days
completed.deletePublicationsOlderThan(Duration.ofDays(7));
```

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
