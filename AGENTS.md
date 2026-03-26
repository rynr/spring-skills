# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Project Overview

Spring Skills is a curated collection of **agent-agnostic skills** for the Spring (Java) ecosystem. This is a documentation repository, not a compilable project — there are no build tools, tests, or source code. Each skill is a self-contained markdown file that any AI coding assistant can consume to provide expert-level Spring guidance.

**Repository**: `gitlab.com/rynr/spring-skills`

## Repository Structure

```
skills/<skill-name>/
  SKILL.md              # Main skill file (required)
  references/           # Deep-dive reference files (optional)
CATALOG.md              # Browsable index with tags and suggested combinations
FORMAT.md               # Skill authoring guide and format specification
```

## Skill Format

Every skill follows the structure defined in `FORMAT.md`:

- **YAML frontmatter**: `name`, `description`, `version`, `tags` (required); `triggers`, `spring_versions`, `depends_on` (optional)
- **Markdown body**: Overview, When to Use, Conventions, Decision Guide, Anti-Patterns, Code Examples, References
- **Version**: `1.0.0` for complete skills, `0.1.0` for stubs/in-progress
- Target size: 150-300 lines in SKILL.md, move deeper content to `references/`

## Authoring Conventions

- **Be opinionated**: "Use X" over "you could use X, Y, or Z"
- **Explain WHY**: Every rule needs a rationale
- **Name anti-patterns**: Named patterns are memorable and referenceable
- **Use imperative mood**: "Use X", "Prefer Y over Z", "Never do W"
- **Code examples**: Show patterns and decisions, not boilerplate. Keep minimal and annotated
- **Triggers must be specific**: "creating JPA entities" not "doing database stuff"
- All guidance targets **Spring Boot 3.2+** and **Java 17+**

## Current Skill Status

10 skills in evaluation (`0.1.0`): spring-boot, spring-web, spring-data-jpa, spring-security, spring-testing, spring-events, spring-flyway, spring-modulith, spring-graphql, spring-kafka

## Working With Skills

- When editing a skill, always check `FORMAT.md` for the expected structure
- When adding a new skill, also update `CATALOG.md` with the entry and appropriate tags
- Skills declare `depends_on` to indicate complementary skills — keep these consistent with `CATALOG.md` combinations
- Reference files go in `references/` subdirectory within the skill folder

# currentDate
Today's date is 2026-03-26.
