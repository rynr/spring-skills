---
name: spring-boot
description: Guide Spring Boot project setup, configuration, profiles, and auto-configuration. Use when starting new Spring Boot projects, structuring configuration, working with profiles, or troubleshooting auto-configuration.
version: 1.0.0
tags: [core, configuration, profiles, auto-configuration]
triggers:
  - setting up a new Spring Boot project
  - configuring application properties or YAML
  - working with Spring profiles
  - understanding or customizing auto-configuration
  - configuring embedded server or Docker Compose integration
spring_versions:
  boot: ">=3.2"
---

# Spring Boot

Core conventions for Spring Boot 3.2+ application setup, configuration, and auto-configuration.

**Do NOT Load** for framework-specific topics (security, data, web) — use the dedicated skill instead.

## Project Structure

```
com.example.app/
├── AppApplication.java          # @SpringBootApplication — one per app, in root package
├── config/                      # Cross-cutting configuration (@Configuration beans)
│   ├── SecurityConfig.java
│   └── CorsConfig.java
├── order/                       # Feature package (or module — see spring-modulith)
│   ├── Order.java
│   ├── OrderService.java
│   └── OrderController.java
└── shared/                      # Shared utilities, base classes
```

- Place `@SpringBootApplication` in the root package — component scanning starts here
- Organize by feature, not by layer (`order/` not `controllers/`, `services/`, `repositories/`)
- Only use a `config/` package for cross-cutting concerns that span multiple features

## Configuration

### application.yml over application.properties

Use YAML for readability and hierarchy. One file per concern when complexity grows.

```
src/main/resources/
├── application.yml                    # Shared defaults
├── application-local.yml              # Local development overrides
├── application-test.yml               # Test-specific (e.g., log levels)
└── application-prod.yml               # Production overrides (prefer env vars)
```

### Type-Safe Configuration Properties

Always bind configuration to typed records or classes. Never scatter `@Value` annotations across services.

```java
@ConfigurationProperties(prefix = "app.order")
record OrderProperties(
    Duration timeout,
    int maxRetries,
    URI serviceUrl
) {}
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan       // Auto-discovers @ConfigurationProperties in root package
class AppApplication {}
```

```yaml
app:
  order:
    timeout: 30s
    max-retries: 3
    service-url: https://orders.example.com
```

### Configuration Hierarchy

Spring Boot resolves properties in this order (last wins):

1. `application.yml` defaults
2. Profile-specific `application-{profile}.yml`
3. Environment variables (`APP_ORDER_TIMEOUT=30s`)
4. Command-line arguments (`--app.order.timeout=30s`)

Use this to your advantage: sensible defaults in `application.yml`, environment-specific overrides via env vars or profile files.

## Profiles

### Profile Strategy

| Profile | Purpose | Activated by |
|---------|---------|-------------|
| (none) | Sensible defaults for production | Default |
| `local` | Local development (Docker Compose, debug logging) | `--spring.profiles.active=local` |
| `test` | Test configuration (overrides in `application-test.yml`) | `@ActiveProfiles("test")` |

- **Keep the number of profiles small** — 2-3 is typical. Configuration that varies per deployment should use environment variables, not profiles
- **Never use profiles for feature flags** — use a feature flag library or configuration properties
- **Default config should be production-ready** — profiles only override what is genuinely different

### Docker Compose Integration

For local development, use `spring-boot-docker-compose` to auto-manage containers:

```gradle
dependencies {
    developmentOnly 'org.springframework.boot:spring-boot-docker-compose'
}
```

```yaml
# application-local.yml
spring:
  docker:
    compose:
      lifecycle-management: start_only    # Don't stop containers on app shutdown
```

```yaml
# compose.yml (project root)
services:
  postgres:
    image: postgres:17
    ports: ["5432:5432"]
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: myapp
      POSTGRES_PASSWORD: myapp
```

Spring Boot auto-detects `compose.yml` and configures the datasource. No manual `spring.datasource.*` needed for local.

## Auto-Configuration

### Understanding What's Active

```bash
# Add to application-local.yml for debugging
logging.level.org.springframework.boot.autoconfigure: DEBUG
# Or run with:
java -jar app.jar --debug
```

This prints the conditions evaluation report showing which auto-configurations matched and why.

### Excluding Auto-Configuration

Only exclude when you have a specific reason and a replacement:

```java
@SpringBootApplication(exclude = {
    DataSourceAutoConfiguration.class    // Only if you genuinely don't use a datasource
})
```

### Custom Conditional Configuration

```java
@Configuration
@ConditionalOnProperty(name = "app.feature.notifications", havingValue = "true")
class NotificationConfig {
    // Only loaded when the property is explicitly set to true
}
```

## Dependencies

### Starters

Use starters — they bring transitive dependencies aligned to your Spring Boot version:

```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-validation'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
}
```

- **Never specify versions for managed dependencies** — the Spring Boot BOM handles version alignment
- **Never add individual Spring jars** (e.g., `spring-web`) when a starter exists
- **Use `developmentOnly`** for dev-time dependencies: devtools, docker-compose

### BOM for Non-Boot Dependencies

When adding libraries outside Spring Boot's managed set, use a BOM if available:

```gradle
dependencyManagement {
    imports {
        mavenBom 'org.springframework.modulith:spring-modulith-bom:2.0.3'
    }
}
```

## Actuator

Always include `spring-boot-starter-actuator`. Expose minimally:

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus
  endpoint:
    health:
      show-details: when_authorized
```

- `/actuator/health` — liveness and readiness probes for Kubernetes
- `/actuator/info` — build info, git commit
- `/actuator/prometheus` — metrics scrape endpoint

## Logging

Spring Boot uses Logback by default. Configure via `application.yml`:

```yaml
logging:
  level:
    root: INFO
    com.example.app: DEBUG              # Your application
    org.springframework.web: WARN       # Reduce framework noise
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
```

- **Use SLF4J** (`LoggerFactory.getLogger`) — never use framework-specific loggers directly
- **Set `DEBUG` only in local/test profiles** — production should be `INFO` or `WARN`
- **Use structured logging** in production (JSON format via Logback encoder)

## Key Decisions

### Build Tool: Gradle vs Maven

| Aspect | Gradle | Maven |
|--------|--------|-------|
| Build speed | Faster (incremental, daemon, caching) | Slower |
| Configuration | Groovy/Kotlin DSL (flexible) | XML (verbose, rigid) |
| Multi-module | Native, straightforward | Works but more boilerplate |
| IDE support | Excellent | Excellent |
| **Recommendation** | Prefer for new projects | Fine for existing projects |

### Java Version

Use the latest LTS release supported by your Spring Boot version. Spring Boot 3.2+ requires Java 17 minimum. Prefer Java 21+ for virtual threads, pattern matching, and records.

### Embedded Server

| Server | Use Case |
|--------|----------|
| Tomcat (default) | Standard web apps, servlet-based |
| Netty | Reactive (WebFlux), non-blocking |
| Undertow | High concurrency servlet alternative |

Stick with Tomcat unless you have a specific reason to switch.

## NEVER

- **Never scatter `@Value` across services** — use `@ConfigurationProperties` records for type-safe, validated, documented configuration
- **Never hardcode URLs, credentials, or environment-specific values** — externalize via configuration properties and environment variables
- **Never create multiple `@SpringBootApplication` classes** — one per deployable unit; use `@Configuration` for additional bean definitions
- **Never override managed dependency versions without cause** — Spring Boot's BOM ensures compatibility; overriding one version can break transitive alignment
- **Never use `spring.main.allow-bean-definition-overriding=true`** — it hides wiring errors; fix the duplicate bean definition instead
- **Never put test configuration in `src/main`** — test-only beans (`TestSecurityConfig`, `TestcontainersConfiguration`) belong in `src/test`
- **Never use `@ComponentScan` with custom base packages** — it bypasses Spring Boot's root-package convention and causes subtle scanning issues
- **Never disable auto-configuration to "simplify"** — understand why it activated first; disabling without a replacement creates hidden gaps

## References

- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/)
- [Common Application Properties](https://docs.spring.io/spring-boot/appendix/application-properties/)
- [Auto-configuration Classes](https://docs.spring.io/spring-boot/specification/auto-configuration.html)
- [Docker Compose Support](https://docs.spring.io/spring-boot/reference/features/dev-services.html)
