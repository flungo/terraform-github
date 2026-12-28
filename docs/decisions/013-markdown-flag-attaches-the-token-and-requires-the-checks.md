# ADR-013: The `markdown` flag attaches the lychee token and requires the Markdown checks

- **Date:** 2026-12-28
- **Status:** Accepted

Supersedes [ADR-012](012-markdown-flag-means-markdown-standards.md) together with [ADR-014](014-markdown-flag-defaults-to-true.md), restating its decisions on current facts.

## Context

`LYCHEE_GITHUB_TOKEN` was attached to every managed repository by [ADR-005](005-shared-secrets-module.md), but only the external URL sweep in `flungo/github-workflows`' `markdown-links.yml` reads it.
A survey on 2026-08-01 found three of nine repositories running no Markdown workflow, so the token sat there unread, while the repositories that did run the workflows required none of their checks.

[ADR-010](010-terraform-flag-means-terraform-standards.md) settled the same gap for Terraform by making the `terraform` flag mean "follows the Terraform standards", with both of its effects following from that one fact.

## Decision

**`markdown = true` asserts that the repository follows Fabrizio's Markdown standards, so the composite attaches `LYCHEE_GITHUB_TOKEN` and requires the checks the Markdown workflows report.**

The standards are the `flungo/github-workflows` workflows `markdown-lint.yml`, `markdown-links.yml` and `markdown-sembr.yml`, called under the conventional caller job names.
The flag says nothing about whether the repository contains Markdown, since every repository does.

The required contexts are `markdown-lint / lint`, `markdown-links / internal` and `markdown-sembr / sembr`.
Both halves of each are fixed by convention in `flungo/github-workflows`: a caller's job id is the workflow's filename ([its ADR-010](https://github.com/flungo/github-workflows/blob/main/docs/decisions/010-caller-job-ids-match-the-workflow-filename.md)), and a reusable job's id is its check name ([its ADR-011](https://github.com/flungo/github-workflows/blob/main/docs/decisions/011-reusable-job-ids-are-the-check-name.md)).

`markdown-links / external` is not required.
It skips itself on `pull_request` so that a third-party outage cannot block a merge, and a required context that never runs would block every pull request.

A repository that reports a context under another job name renames its caller job.
`excluded_status_checks` ([ADR-010](010-terraform-flag-means-terraform-standards.md)) is only for a repository that follows the standards but cannot run a check.

## Consequences

- The token is attached only where a workflow reads it.
- The `markdown` and `terraform` flags are independent, so a repository can follow one standard and not the other, as `authentik.flungo.net` follows the Markdown standards but not the Terraform ones.
- Every repository with the flag set has its Markdown checks required before merge, and so also requires branches to be up to date ([ADR-011](011-strict-required-status-checks.md)).
  While its Markdown checks are red, it cannot merge.
- The caller job names are a condition of the flag that nothing validates at the call site.
  A repository using other names blocks its own merges until it renames them.
- A repository whose prose has not been reflowed to semantic line breaks would fail `markdown-sembr / sembr` as soon as the check was required, so it sets `markdown = false` until it has been reflowed.
- The naming contract is also written in `flungo/github-workflows`' `adopting-markdown-workflows.md` runbook, which `CLAUDE.md` § Docs in other repos that mirror this one tracks.
