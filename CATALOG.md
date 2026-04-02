# Skill Catalog

Browse skills by category or search by tag.

## By Category

### Core
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-framework](skills/spring-framework/SKILL.md) | DI, bean lifecycle, AOP, proxy mechanics, @Transactional, @Async, @Configuration | `core` `dependency-injection` `aop` `transactions` `proxies` `lifecycle` `async` |
| [spring-boot](skills/spring-boot/SKILL.md) | Project setup, configuration, profiles, observability, auto-configuration | `core` `configuration` `profiles` `auto-configuration` `observability` `virtual-threads` |
| [spring-versions](skills/spring-versions/SKILL.md) | Version numbers, release schedule, compatibility matrix, support timelines | `versions` `releases` `compatibility` `dependencies` `bom` |

### Architecture
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-modulith](skills/spring-modulith/SKILL.md) | Module boundaries, events, verification, migration, testing | `architecture` `modularity` `events` `modules` `modular-monolith` |

### Web
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-web](skills/spring-web/SKILL.md) | REST controllers, validation, error handling, CORS | `rest` `controllers` `validation` `error-handling` |
| [spring-graphql](skills/spring-graphql/SKILL.md) | DGS/Spring GraphQL, federation, data loaders | `graphql` `dgs` `federation` `data-loaders` |

### Data
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-data-jpa](skills/spring-data-jpa/SKILL.md) | Entities, repositories, queries, projections | `database` `jpa` `repositories` `queries` `entities` |
| [spring-flyway](skills/spring-flyway/SKILL.md) | Database migrations, naming, versioning, module-aware | `database` `migrations` `flyway` `schema` |

### Security
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-security](skills/spring-security/SKILL.md) | OAuth2, JWT, security filters, method security | `security` `oauth2` `jwt` `authentication` `authorization` |

### Messaging & Events
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-events](skills/spring-events/SKILL.md) | Application events, transactional listeners, async processing, event publication registry | `events` `async` `event-driven` `pub-sub` `transactional-events` |
| [spring-kafka](skills/spring-kafka/SKILL.md) | Consumers, producers, error handling, testing | `kafka` `messaging` `streaming` `consumers` `producers` |

### AI
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-ai](skills/spring-ai/SKILL.md) | ChatClient, structured output, tool calling, RAG, advisors, chat memory, MCP | `ai` `llm` `rag` `tool-calling` `chatclient` `structured-output` `mcp` |

### Testing
| Skill | Description | Tags |
|-------|-------------|------|
| [spring-testing](skills/spring-testing/SKILL.md) | MockMvc, Testcontainers, Spock, test slices | `testing` `mockmvc` `testcontainers` `spock` `junit` |

## Tag Index

| Tag | Skills |
|-----|--------|
| `ai` | spring-ai |
| `architecture` | spring-modulith |
| `aop` | spring-framework |
| `async` | spring-framework, spring-events |
| `modular-monolith` | spring-modulith |
| `authentication` | spring-security |
| `authorization` | spring-security |
| `auto-configuration` | spring-boot |
| `bom` | spring-versions |
| `compatibility` | spring-versions |
| `configuration` | spring-boot |
| `chatclient` | spring-ai |
| `consumers` | spring-kafka |
| `controllers` | spring-web |
| `core` | spring-framework, spring-boot |
| `database` | spring-data-jpa, spring-flyway |
| `dependencies` | spring-versions |
| `dependency-injection` | spring-framework |
| `data-loaders` | spring-graphql |
| `dgs` | spring-graphql |
| `entities` | spring-data-jpa |
| `error-handling` | spring-web |
| `event-driven` | spring-events |
| `events` | spring-modulith, spring-events |
| `federation` | spring-graphql |
| `flyway` | spring-flyway |
| `graphql` | spring-graphql |
| `jpa` | spring-data-jpa |
| `lifecycle` | spring-framework |
| `llm` | spring-ai |
| `junit` | spring-testing |
| `jwt` | spring-security |
| `kafka` | spring-kafka |
| `mcp` | spring-ai |
| `messaging` | spring-kafka |
| `mockmvc` | spring-testing |
| `modularity` | spring-modulith |
| `modules` | spring-modulith |
| `oauth2` | spring-security |
| `producers` | spring-kafka |
| `profiles` | spring-boot |
| `proxies` | spring-framework |
| `pub-sub` | spring-events |
| `transactional-events` | spring-events |
| `queries` | spring-data-jpa |
| `rag` | spring-ai |
| `releases` | spring-versions |
| `repositories` | spring-data-jpa |
| `rest` | spring-web |
| `schema` | spring-flyway |
| `security` | spring-security |
| `spock` | spring-testing |
| `streaming` | spring-kafka |
| `structured-output` | spring-ai |
| `testcontainers` | spring-testing |
| `testing` | spring-testing |
| `tool-calling` | spring-ai |
| `transactions` | spring-framework |
| `validation` | spring-web |
| `versions` | spring-versions |

## Suggested Combinations

**REST API with database:**
spring-framework + spring-boot + spring-web + spring-data-jpa + spring-flyway + spring-security + spring-testing

**Event-driven modular monolith:**
spring-framework + spring-boot + spring-modulith + spring-events + spring-kafka + spring-data-jpa + spring-testing

**GraphQL API:**
spring-framework + spring-boot + spring-graphql + spring-data-jpa + spring-security + spring-testing

**AI-powered application:**
spring-framework + spring-boot + spring-ai + spring-web + spring-data-jpa + spring-testing
