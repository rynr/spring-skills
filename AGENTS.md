# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Project Overview

Spring Skills is a curated collection of **agent-agnostic skills** for the Spring (Java) ecosystem, following the [Agent Skills](https://agentskills.io) open standard. This is a documentation repository, not a compilable project — there are no build tools, tests, or source code. Each skill is a self-contained markdown file that any AI coding assistant can consume to provide expert-level Spring guidance.

**Repository**: `gitlab.com/rynr/spring-skills`

## Repository Structure

```
.claude-plugin/
  plugin.json             # Plugin manifest
  agents/                 # Autonomous agents for Claude Code
skills/<skill-name>/
  SKILL.md                # Main skill file (required)
  references/             # Deep-dive reference material (optional)
  examples/               # Worked examples and patterns (optional)
  scripts/                # Executable scripts (optional)
CATALOG.md                # Browsable index with tags and suggested combinations
FORMAT.md                 # Skill authoring guide and format specification
```

## Skill Format

Every skill follows the structure defined in `FORMAT.md`:

- **YAML frontmatter**: `name`, `description` (standard fields); `version`, `tags`, `triggers`, `spring_versions`, `depends_on` (repository-specific)
- **Markdown body**: Overview, When to Use, Conventions, Decision Guide, Anti-Patterns, Supporting Files, References
- **Version**: `1.0.0` for complete skills, `0.1.0` for stubs/in-progress
- Target size: 100-200 lines in SKILL.md, hard limit 500 lines. Move detailed content to supporting files

## Authoring Conventions

- **Be opinionated**: "Use X" over "you could use X, Y, or Z"
- **Explain WHY**: Every rule needs a rationale
- **Name anti-patterns**: Named patterns are memorable and referenceable
- **Use imperative mood**: "Use X", "Prefer Y over Z", "Never do W"
- **Code examples**: Show patterns and decisions, not boilerplate. Move worked examples to `examples/`
- **Triggers must be specific**: "creating JPA entities" not "doing database stuff"
- **Progressive disclosure**: Agent sees description first, then SKILL.md, then supporting files only when needed
- All guidance targets **Spring Framework 6.1+ / Spring Boot 3.2+** and **Java 17+**

## Current Skill Status

12 skills in evaluation (`0.1.0`): spring-framework, spring-boot, spring-web, spring-data-jpa, spring-security, spring-testing, spring-events, spring-flyway, spring-modulith, spring-graphql, spring-kafka, spring-ai

## Plugin Agents

The `.claude-plugin/agents/` directory contains autonomous agents available when the plugin is installed:

- **`spring-project-analyzer`** — Audits a Spring Boot project against all skill best practices. Scans build files, configuration, and source code to detect anti-patterns, map relevant skills, and produce a structured report with findings ranked by severity.

## Working With Skills

- When editing a skill, always check `FORMAT.md` for the expected structure
- When adding a new skill, also update `CATALOG.md` with the entry and appropriate tags
- Skills declare `depends_on` to indicate complementary skills — keep these consistent with `CATALOG.md` combinations
- Reference material goes in `references/`, worked examples in `examples/`, scripts in `scripts/`

# currentDate
Today's date is 2026-03-26.
