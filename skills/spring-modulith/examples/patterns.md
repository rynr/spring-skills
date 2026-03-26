# Spring Modulith Examples

## Module Setup

### Minimal Modulith Application

```java
@Modulithic(systemName = "Order System", sharedModules = {"shared"})
@SpringBootApplication
class OrderSystemApplication {}
```

```java
// com/example/ordersystem/order/package-info.java
@ApplicationModule(allowedDependencies = {"inventory :: spi", "shared"})
package com.example.ordersystem.order;
```

```java
// com/example/ordersystem/inventory/spi/package-info.java
@NamedInterface("spi")
package com.example.ordersystem.inventory.spi;
```

### Module Verification Test

```java
class ModularityTests {

    private final ApplicationModules modules = ApplicationModules.of(OrderSystemApplication.class);

    @Test
    void verifyModularStructure() {
        modules.verify();
    }

    @Test
    void generateDocumentation() {
        new Documenter(modules)
            .writeModulesAsPlantUml()
            .writeModuleCanvases();
    }
}
```

## Cross-Module Event Communication

### Publisher Module (Order)

```java
// com/example/ordersystem/order/OrderCompleted.java — module API
public record OrderCompleted(String orderId, String customerId, BigDecimal total) {}

// com/example/ordersystem/order/internal/OrderService.java
@Service
@RequiredArgsConstructor
class OrderService {

    private final OrderRepository orders;
    private final ApplicationEventPublisher events;

    @Transactional
    public void completeOrder(String orderId) {
        var order = orders.findById(orderId).orElseThrow();
        order.markCompleted();
        orders.save(order);
        events.publishEvent(new OrderCompleted(orderId, order.customerId(), order.total()));
    }
}
```

### Consumer Module (Inventory) — Idempotent Listener

```java
// com/example/ordersystem/inventory/internal/InventoryEventListener.java
@Component
@RequiredArgsConstructor
class InventoryEventListener {

    private final ReservationRepository reservations;

    @ApplicationModuleListener  // async + new transaction + transactional event listener
    void on(OrderCompleted event) {
        // Idempotent: only reserve if not already reserved for this order
        if (reservations.existsByOrderId(event.orderId())) {
            return;
        }
        reservations.save(new Reservation(event.orderId(), ReservationStatus.RESERVED));
    }
}
```

### Consumer Module (Notification) — Externalized Event

```java
// com/example/ordersystem/notification/internal/NotificationEventListener.java
@Component
@RequiredArgsConstructor
class NotificationEventListener {

    private final NotificationService notifications;

    @ApplicationModuleListener
    void on(OrderCompleted event) {
        notifications.sendOrderConfirmation(event.customerId(), event.orderId());
    }
}
```

## Event Externalization to Kafka

```java
// Event annotated for Kafka externalization — routing key is orderId
@Externalized("order-events::#{#this.orderId()}")
public record OrderCompleted(String orderId, String customerId, BigDecimal total) {}
```

```java
// Alternative: programmatic config for complex routing
@Bean
EventExternalizationConfiguration externalConfig() {
    return EventExternalizationConfiguration.externalizing()
        .select(EventExternalizationConfiguration.annotatedAsExternalized())
        .routeKey(OrderCompleted.class, OrderCompleted::orderId)
        .build();
}
```

## Testing Patterns

### Test: Service Publishes Event

```java
@ApplicationModuleTest
class OrderModuleTest {

    @Autowired OrderService orders;

    @Test
    void completingOrderPublishesEvent(Scenario scenario) {
        scenario.stimulate(() -> orders.completeOrder("order-42"))
            .andWaitForEventOfType(OrderCompleted.class)
            .matchingMappedValue(OrderCompleted::orderId, "order-42")
            .toArrive();
    }
}
```

### Test: Event Triggers State Change in Another Module

```java
@ApplicationModuleTest(mode = BootstrapMode.DIRECT_DEPENDENCIES)
class InventoryModuleTest {

    @Autowired ReservationRepository reservations;

    @Test
    void orderCompletedReservesStock(Scenario scenario) {
        scenario.publish(new OrderCompleted("order-42", "cust-1", BigDecimal.TEN))
            .andWaitForStateChange(() -> reservations.findByOrderId("order-42"))
            .andVerify(reservation ->
                assertThat(reservation.getStatus()).isEqualTo(ReservationStatus.RESERVED));
    }
}
```

### Test: Synchronous Event Assertion

```java
@ApplicationModuleTest
class OrderModuleTest {

    @Autowired OrderService orders;

    @Test
    void publishesOrderCompleted(AssertablePublishedEvents events) {
        orders.completeOrder("order-42");

        assertThat(events)
            .contains(OrderCompleted.class)
            .matching(OrderCompleted::orderId, "order-42");
    }
}
```

## Production Event Management

### Scheduled Purge and Retry

```java
@Component
@RequiredArgsConstructor
class EventMaintenanceJob {

    private final CompletedEventPublications completed;
    private final FailedEventPublications failed;

    @Scheduled(cron = "0 0 3 * * *")  // daily at 3 AM
    void purgeOldCompletedEvents() {
        completed.deletePublicationsOlderThan(Duration.ofDays(7));
    }

    @Scheduled(fixedDelay = 300_000)  // every 5 minutes
    void retryFailedEvents() {
        failed.resubmit(ResubmissionOptions.builder()
            .batchSize(50)
            .maxInFlight(10)
            .minimumAge(Duration.ofMinutes(5))
            .filter(pub -> pub.getCompletionAttempts() < 3)
            .build());
    }
}
```

## Module-Aware Flyway

```
db/migration/
├── __root/
│   └── V1__shared_schema.sql
├── order/
│   ├── V1__create_orders.sql
│   └── V2__add_status_column.sql
└── inventory/
    └── V1__create_reservations.sql
```

```properties
spring.modulith.runtime.flyway-enabled=true
```

Each module gets its own `flyway_schema_history_<module>` tracking table. Version numbers are scoped per module — each can have its own V1, V2, etc.
