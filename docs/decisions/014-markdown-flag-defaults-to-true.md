# ADR-014: The `markdown` flag defaults to `true`

- **Date:** 2026-12-28
- **Status:** Accepted

Supersedes [ADR-012](012-markdown-flag-means-markdown-standards.md) together with [ADR-013](013-markdown-flag-attaches-the-token-and-requires-the-checks.md), restating its decisions on current facts.

## Context

[ADR-013](013-markdown-flag-attaches-the-token-and-requires-the-checks.md) defines what `markdown = true` does.
The `terraform` flag ([ADR-010](010-terraform-flag-means-terraform-standards.md)) defaults to `false`, because few repositories hold Terraform configuration.
Every repository has documentation, though, and every one is meant to follow the Markdown standards.
[ADR-003](003-standard-repository-module.md) has the composite encode the standard, with each call stating only where a repository differs.

## Decision

**The `markdown` flag defaults to `true`, and a repository that has not adopted the Markdown standards sets `markdown = false`, with a comment saying what adopting them needs.**

A repository being created sets `markdown = false` on the call that creates it, because it has no caller workflows yet and its first pull request could never meet the required checks.
The [creation runbook](../runbooks/creating-repositories.md) removes that line, together with `repository_exists`, once the first pull request has brought in the callers.

## Consequences

- A call with no `markdown` line follows the standard, and every exception carries a written reason, so a missing flag can no longer be mistaken for an oversight.
- The default fails closed.
  A repository that hasn't adopted the workflows blocks its own merges until someone sets the flag to `false`.
  The failure is loud and fixed in one line, whereas a `false` default fails silently, leaving a repository that gates nothing.
- `markdown = false` on the creating call is transient configuration, which the creation runbook removes.
