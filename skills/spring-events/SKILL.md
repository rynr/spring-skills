---
name: spring-events
description: Guide Spring application events including publishing, listening, transactional event handling, async processing, and the event publication registry. Use when implementing event-driven communication within a Spring application.
version: 0.1.0
tags: [events, async, event-driven, pub-sub]
triggers:
  - implementing event-driven communication within a Spring application
  - publishing or listening to application events
  - configuring async event processing
  - using the event publication registry for guaranteed delivery
  - ensuring transactional event delivery
  - designing event classes and payload conventions
spring_versions:
  boot: ">=3.2"
depends_on: [spring-boot]
---

# Spring Events

Conventions for event-driven communication within Spring Boot 3.2+ applications. Covers event design, publishing, listening, transactional binding, async processing, and the event publication registry.

**Do NOT Load** for external messaging (Kafka, RabbitMQ) — use spring-kafka or the appropriate messaging skill. For module-boundary enforcement and module-aware event patterns, combine with the spring-modulith skill.

## Event Design

Events are immutable records describing something that happened. Name them in past tense:

```java
// Good — past tense, describes what happened
public record OrderCompleted(String orderId, BigDecimal totalAmount, Instant completedAt) {}
public record PaymentReceived(String paymentId, String orderId, BigDecimal amount) {}
public record StockReserved(String orderId, List<String> productIds) {}

// Bad — imperative, describes what should happen (that's a command, not an event)
// public record CompleteOrder(String orderId) {}
```

### Event Payload Rules

- **Include the aggregate ID** — listeners need it to look up related data
- **Include only data the publisher owns** — don't query other domains to enrich the event
- **Keep payloads small** — include IDs and essential fields, not full entity graphs. Listeners query their own data if needed
- **Use value types** — `String`, `BigDecimal`, `Instant`, `UUID`, enums. Never include entities or Spring beans

### Event Location

Place event records where they belong in the dependency graph:

- **Same module/package**: in the package that publishes them (part of the public API)
- **Cross-module (Spring Modulith)**: in the publishing module's root package — see spring-modulith skill

## Publishing Events

```java
@Service
@RequiredArgsConstructor
class OrderService {

    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher events;

    @Transactional
    public Order completeOrder(String orderId) {
        var order = orderRepository.findById(orderId)
            .orElseThrow(() -> new OrderNotFoundException(orderId));

        order.complete();
        orderRepository.save(order);

        events.publishEvent(new OrderCompleted(
            order.getId(),
            order.getTotalAmount(),
            Instant.now()
        ));

        return order;
    }
}
```

- **Publish within a `@Transactional` method** — this ensures `@TransactionalEventListener` handlers fire at the right phase
- **Publish after the state change** — the event describes something that already happened in this transaction
- **One event per significant state change** — not every setter call, but meaningful domain transitions

## Listening to Events

### @EventListener — Synchronous, Same Transaction

```java
@Component
class OrderMetricsListener {

    @EventListener
    void on(OrderCompleted event) {
        // Runs synchronously in the publisher's thread and transaction
        // If this throws, the publisher's transaction rolls back
        metrics.incrementOrderCount();
    }
}
```

Use for: in-process side effects that **must** succeed or fail with the publisher.

### @TransactionalEventListener — After Transaction Commit

```java
@Component
class NotificationListener {

    @TransactionalEventListener                          // Default: AFTER_COMMIT
    void on(OrderCompleted event) {
        // Runs after the publishing transaction commits
        // Failure here does NOT roll back the publisher's transaction
        notificationService.sendOrderConfirmation(event.orderId());
    }
}
```

Use for: side effects that should only happen if the main operation succeeded (notifications, cache updates, logging).

### Transaction Phases

| Phase | When it Fires | Typical Use |
|-------|--------------|-------------|
| `AFTER_COMMIT` (default) | After successful commit | Notifications, cache invalidation, async triggers |
| `AFTER_ROLLBACK` | After rollback | Compensation, alert on failure |
| `AFTER_COMPLETION` | After commit or rollback | Cleanup regardless of outcome |
| `BEFORE_COMMIT` | Before commit, still in transaction | Validation, enrichment, derived writes |

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_ROLLBACK)
void on(PaymentAttempted event) {
    alertService.paymentFailed(event.orderId());
}
```

### @ApplicationModuleListener (Spring Modulith)

```java
@ApplicationModuleListener    // = @Async + @Transactional(REQUIRES_NEW) + @TransactionalEventListener
void on(OrderCompleted event) {
    // Runs asynchronously in its own transaction after publisher commits
    // Tracked by the Event Publication Registry for retry on failure
}
```

**Prefer `@ApplicationModuleListener`** for cross-module events when using Spring Modulith. It combines async execution, its own transaction, and guaranteed delivery in one annotation.

## Choosing the Right Listener

| Scenario | Annotation | Why |
|----------|-----------|-----|
| Update in-memory cache/counter | `@EventListener` | Must be immediate, in same transaction |
| Send notification after success | `@TransactionalEventListener` | Only if the main operation committed |
| Cross-module side effect | `@ApplicationModuleListener` | Async, own transaction, retry support |
| Write to another aggregate | `@TransactionalEventListener(BEFORE_COMMIT)` | Still in publisher's transaction |

## Async Event Processing

### Without Spring Modulith

```java
@Configuration
@EnableAsync
class AsyncConfig {

    @Bean
    TaskExecutor applicationEventExecutor() {
        var executor = new ThreadPoolTaskExecutor();
        executor.setCorePoolSize(4);
        executor.setMaxPoolSize(8);
        executor.setQueueCapacity(100);
        executor.setThreadNamePrefix("event-");
        executor.setRejectedExecutionHandler(new CallerRunsPolicy());
        return executor;
    }
}
```

```java
@Async
@TransactionalEventListener
void on(OrderCompleted event) {
    // Runs in a separate thread after commit
    // WARNING: No retry on failure unless you add it manually
}
```

### With Spring Modulith

Use `@ApplicationModuleListener` — it handles async, transactions, and retry via the Event Publication Registry. No manual `@EnableAsync` or thread pool needed for module events.

## Event Publication Registry

Built-in outbox pattern provided by Spring Modulith. Tracks event publications transactionally — if a listener fails, the event is retained for resubmission.

```yaml
spring:
  modulith:
    events:
      republish-outstanding-events-on-restart: true
      completion-mode: UPDATE                              # UPDATE, DELETE, or ARCHIVE
      jdbc:
        schema-initialization:
          enabled: true                                    # Auto-create the event_publication table
```

### Managing Publications

```java
@Scheduled(fixedDelay = 60_000)
void resubmitFailedEvents() {
    incompleteEvents.resubmit(
        pub -> pub.getPublicationDate().isBefore(Instant.now().minus(Duration.ofMinutes(5)))
    );
}

@Scheduled(cron = "0 0 3 * * *")                          // Daily at 3 AM
void purgeOldEvents() {
    completedEvents.deletePublicationsOlderThan(Duration.ofDays(30));
}
```

See the spring-modulith skill's `references/events.md` for full registry configuration and completion modes.

## Testing Events

### AssertablePublishedEvents (Synchronous)

```java
@Test
void shouldPublishOrderCompleted(AssertablePublishedEvents events) {
    orderService.completeOrder("order-1");

    assertThat(events)
        .contains(OrderCompleted.class)
        .matching(OrderCompleted::orderId, "order-1");
}
```

### Scenario API (Async, Spring Modulith)

```java
@ApplicationModuleTest
class OrderModuleTest {

    @Test
    void shouldTriggerInventoryOnOrderCompleted(Scenario scenario) {
        scenario.stimulate(() -> orderService.completeOrder("order-1"))
            .andWaitForEventOfType(StockReserved.class)
            .matchingMappedValue(StockReserved::orderId, "order-1")
            .toArrive();
    }
}
```

### Unit Testing Listeners

Test listeners as plain units — inject the event directly:

```java
class NotificationListenerTest {

    NotificationService notificationService = mock(NotificationService.class);
    NotificationListener listener = new NotificationListener(notificationService);

    @Test
    void shouldSendConfirmation() {
        listener.on(new OrderCompleted("order-1", BigDecimal.TEN, Instant.now()));

        verify(notificationService).sendOrderConfirmation("order-1");
    }
}
```

## NEVER

- **Never use `@EventListener` for cross-module side effects** — it runs synchronously in the publisher's transaction. Listener failures roll back the publisher. Use `@TransactionalEventListener` or `@ApplicationModuleListener`
- **Never publish events outside a `@Transactional` method** — `@TransactionalEventListener` won't fire without a transaction context. The event is silently lost unless `fallbackExecution = true` is set
- **Never include mutable objects in event payloads** — events may be processed asynchronously or retried. Mutable payloads cause race conditions. Use records
- **Never create circular event chains** — if A publishes an event that triggers B, and B publishes an event that triggers A, you get infinite loops. Design event flows as directed acyclic graphs
- **Never assume exactly-once delivery** — listeners must be idempotent. The Event Publication Registry retries failed deliveries, and async processing may duplicate events on restart
- **Never publish dozens of fine-grained events per operation** — each event adds overhead (persistence, async dispatch, listener invocation). Publish meaningful domain events, not field-level change notifications
- **Never catch and swallow exceptions in listeners** — the Event Publication Registry tracks failures for retry. Swallowing exceptions marks the publication as complete when the work wasn't done

## Reference Files

- **`references/patterns.md`** — Advanced patterns: event sourcing basics, saga/choreography, compensation, event versioning, event upcasting

## References

- [Spring Framework Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring Modulith Events](https://docs.spring.io/spring-modulith/reference/events.html)
- [@TransactionalEventListener](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
