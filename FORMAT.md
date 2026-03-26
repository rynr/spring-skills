# Skill Format

Every skill is a markdown file (`SKILL.md`) inside a named directory under `skills/`. This document defines the format for Spring-focused skills in this repository.

These skills follow the [Agent Skills](https://agentskills.io) open standard, extended with Spring-specific frontmatter fields.

## Directory Structure

```
skills/<skill-name>/
├── SKILL.md              # Main instructions (required)
├── references/           # Deep-dive reference material (optional)
│   ├── events.md         # Topic-focused reference docs
│   └── testing.md
├── examples/             # Worked examples and patterns (optional)
│   └── patterns.md
└── scripts/              # Executable scripts (optional)
    └── validate.sh
```

- `SKILL.md` is the entrypoint — always required
- Supporting files are loaded on demand, not at startup
- Reference files from `SKILL.md` so the agent knows what each file contains and when to load it

## SKILL.md Structure

### Frontmatter

YAML frontmatter between `---` markers provides metadata. The `name` and `description` fields follow the Agent Skills standard; the rest are extensions for this repository.

```yaml
---
name: spring-data-jpa
description: Guide Spring Data JPA usage including entities, repositories, and queries. Use when creating JPA entities or repositories, writing custom queries or projections, or configuring database access with Spring Data.
version: 1.0.0
tags: [database, jpa, repositories, queries, entities]
triggers:
  - creating JPA entities or repositories
  - writing custom queries or projections
  - configuring database access with Spring Data
spring_versions:
  boot: ">=3.0"
  project: "Spring Data JPA >=3.0"
depends_on: [spring-boot]
---
```

**Standard fields (Agent Skills spec):**
- `name` — Unique identifier, matches directory name. Lowercase letters, numbers, hyphens only (max 64 chars)
- `description` — What the skill does AND when to use it. Include keywords for task matching. Claude uses this to decide when to load the skill automatically (max 1024 chars)

**Repository-specific fields:**
- `version` — Semantic version of the skill content
- `tags` — Keywords for discovery and categorization
- `triggers` — Specific conditions where this skill is relevant
- `spring_versions` — Minimum Spring versions the guidance applies to
- `depends_on` — Other skills that complement this one

### Body Structure

```markdown
# Skill Name

One-paragraph overview. What does this skill cover?

**Do NOT Load** for <scenarios where this skill is irrelevant>.

## When to Use

Bullet list of activation scenarios. Helps agents decide relevance.

## Conventions

Core guidance organized by topic. Imperative mood: "Use X", "Never do W".

### Subsection per Topic

Group related conventions together.

## Decision Guide

Frameworks for choices. Tables, flowcharts, or "if X then Y" patterns.

## Anti-Patterns

Named anti-patterns: **The Pattern Name** — what goes wrong and why.

## Resource Files

Pointers to supporting files with descriptions of when to load each.

## References

Links to official documentation.
```

## Supporting Files

### References (`references/`)

Deep-dive material on specific topics. Keep each file focused on one area. An agent loads these only when working on that topic.

Good reference files:
- API details and configuration properties
- Migration guides and troubleshooting
- Infrastructure and runtime concerns

### Examples (`examples/`)

Worked examples showing patterns in context. Examples should be:
- **Self-contained** — runnable or understandable without other context
- **Annotated** — comments explain key decisions, not just what the code does
- **Focused** — one pattern per example, not full applications

### Scripts (`scripts/`)

Executable scripts the agent can run. Use `${CLAUDE_SKILL_DIR}` to reference scripts from SKILL.md regardless of working directory.

### Referencing Supporting Files

Always reference files from SKILL.md with a description of content and when to load:

```markdown
## Resource Files

Load on demand for specific topics:

- **`references/events.md`** — Event publishing, lifecycle, staleness monitoring
- **`examples/patterns.md`** — Module setup, event flows, testing patterns
```

## Authoring Guidelines

1. **Be opinionated** — Make clear recommendations. "Use X" beats "you could use X, Y, or Z"
2. **Explain WHY** — Every rule needs a reason. Agents give better guidance when they understand rationale
3. **Stay current** — Pin guidance to specific Spring Boot versions. Update when best practices change
4. **Keep SKILL.md concise** — Aim for 100-200 lines. Move detailed material to supporting files. Hard limit: 500 lines
5. **Use code examples sparingly in SKILL.md** — Show patterns, not applications. Move worked examples to `examples/`
6. **Name your anti-patterns** — "You're doing The Eager Fetch" is clearer than a paragraph of explanation
7. **Make descriptions specific** — Include keywords users would naturally say. "Guide Spring Data JPA entity mapping" beats "database stuff"
8. **Write for progressive disclosure** — Agent sees description first, then SKILL.md, then supporting files only when needed. Front-load the most important guidance
