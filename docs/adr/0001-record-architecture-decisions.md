# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-17

## Context

Ongola Express was built quickly, in many small pull requests. The reasons behind its structure (why no Redis, why the database checks order transitions, why the courier app keeps an outbox) were spread across pull request descriptions and READMEs. A new developer, or the same one six months later, needs them in one place before changing them.

## Decision

Significant decisions are recorded as short Markdown files in `docs/adr/`, numbered, in English, following [`template.md`](template.md). The first records (0002 to 0007) describe decisions already in force when this practice started.

## Consequences

- Reviewers can ask for an ADR when a pull request changes a boundary or a cross-cutting rule.
- Accepted ADRs are not edited; a new ADR supersedes an old one, so the history of the reasoning stays.
