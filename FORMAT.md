# Skill Format

Every skill is a markdown file (`SKILL.md`) inside a named directory under `skills/`. This document defines the format.

## Directory Structure

```
skills/<skill-name>/
├── SKILL.md              # Main skill file (required)
└── resources/            # Additional reference files (optional)
    ├── examples.md
    └── migration-guide.md
```

## SKILL.md Structure

### Frontmatter

YAML frontmatter provides machine-readable metadata:

```yaml
---
name: spring-data-jpa
description: Guide Spring Data JPA usage including entities, repositories, and queries
version: 1.0.0
tags: [database, jpa, repositories, queries, entities]
triggers:
  - creating JPA entities or repositories
  - writing custom queries or projections
  - configuring database access with Spring Data
spring_versions:
  boot: ">=3.0"
  project: "Spring Data JPA >=3.0"
---
```

**Required fields:**
- `name` — Unique identifier, matches directory name
- `description` — One-line summary of what the skill covers
- `version` — Semantic version of the skill content
- `tags` — List of keywords for discovery and categorization

**Optional fields:**
- `triggers` — Conditions/contexts where this skill is relevant
- `spring_versions` — Minimum Spring versions the guidance applies to
- `depends_on` — Other skills that complement this one

### Body Structure

The markdown body follows a consistent structure:

```markdown
# Skill Name

One-paragraph overview of what this skill covers and when to use it.

## When to Use

Bullet list of scenarios where this skill applies. Helps AI agents
decide whether to activate this skill for the current task.

## Conventions

The core guidance. Organized by topic with clear, actionable rules.
Use imperative mood ("Use X", "Prefer Y over Z", "Never do W").

### Subsection per Topic

Group related conventions together.

## Decision Guide

Frameworks for making choices. Use tables, flowcharts, or
"if X then Y" patterns to guide decision-making.

## Anti-Patterns

Named anti-patterns with explanations of WHY they are problematic.
Format: **The Pattern Name** — description of what goes wrong.

## Code Examples

Minimal, focused examples showing the RIGHT way. Annotate with
comments explaining key decisions. Keep examples self-contained.

## References

Links to official documentation and authoritative sources.
```

## Authoring Guidelines

1. **Be opinionated** — Skills should make clear recommendations, not list every option. "Use X" is better than "you could use X, Y, or Z"
2. **Explain WHY** — Every rule should have a reason. AI agents give better guidance when they understand the rationale
3. **Stay current** — Pin guidance to specific Spring Boot versions. Update when new versions change best practices
4. **Keep it concise** — Aim for 150-300 lines in the main SKILL.md. Move detailed reference material to `resources/`
5. **Use code examples sparingly** — Show patterns, not complete applications. Examples should illustrate decisions, not boilerplate
6. **Name your anti-patterns** — Named anti-patterns are memorable and referenceable. "You're doing The Eager Fetch" is clearer than a paragraph of explanation
7. **Make triggers specific** — Triggers help AI agents decide relevance. "working with JPA entities" is better than "doing database stuff"
