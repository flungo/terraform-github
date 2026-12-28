# Architecture Decision Records

Decisions are numbered sequentially and never deleted or renumbered.
Each file documents the context, decision, and consequences for a key architectural choice.
Superseded decisions keep their file and get a note at the top pointing to the newer ADR.

| # | Title | Status | Summary |
| --- | --- | --- | --- |
| [001](001-dedicated-terraform-github-repo.md) | Dedicated `terraform-github` repository for GitHub resources | Accepted | Manage GitHub resources across the personal account and organisations as code in a dedicated, provider-scoped repository, structured as one directory per owner consuming shared modules. HCP Terraform backend and CI conventions are inherited from `terraform-grafana-cloud`. |
| [002](002-workspace-per-owner-topology.md) | Workspace-per-owner backend topology | Accepted | One HCP workspace per owner directory (`github-<login>`) in a dedicated `terraform-github` project, Local execution. Chosen for credential scoping and blast-radius isolation; per-owner overhead stays low because the HCP token and GitHub App key are shared and workspaces auto-create on first `init`. |
| [003](003-standard-repository-module.md) | Standard repository module | Accepted | Extract `modules/repository` encoding the opinionated baseline (feature toggles, merge strategy) with a small per-repo input set; route every owner-directory repository through it, migrating existing resources via `moved {}` blocks (no destroy/recreate). Standard first; deviation inputs added only on explicit confirmation. |
| [004](004-branch-protection-rulesets.md) | Branch protection via repository rulesets | Accepted | Protect default branches with a shared `modules/branch-protection` — a `github_repository_ruleset` (chosen over `github_branch_protection`): require PR (0 approvals) + conversation resolution + linear history, admin bypass unless `strict`, targeting `~DEFAULT_BRANCH`. Piloted on `authentik.flungo.net`. |
| [005](005-shared-secrets-module.md) | Shared secrets via the repository-secrets module | Accepted | A `modules/repository-secrets` wraps `github_actions_secret` to attach the common set — `LYCHEE_GITHUB_TOKEN` on every repo, `TF_TOKEN_APP_TERRAFORM_IO` gated on a `terraform` flag; values arrive via the reusable workflow's new `tf_secret_vars` secret (composed from the owner's own secrets; `sensitive`). Per-repo only — org-level secrets are a future `org-secrets` module. Piloted on `authentik.flungo.net`. |
| [006](006-standard-repository-composite.md) | Standard-repository composite module | Accepted | A `modules/standard-repository` composes the three primitives (repository + branch-protection + repository-secrets) so an owner directory declares one module call per repo; migrated via `moved {}` blocks. Secret values come from one owner-level `shared_secrets` local passed uniformly to every call; a `manage_secrets` opt-out covers the self-referential case. The `terraform` flag's second half — a required plan-check context — was deferred here and resolved by ADR-010. |
| [007](007-release-branch-protection.md) | Release-branch protection with an App push bypass | Accepted | Extend `modules/branch-protection` with `name` and `push_bypass_app_ids` (numeric App IDs — a private App cannot be resolved by slug — granted an `"always"` bypass, kept under `strict`) and encode `non_fast_forward`; a `release_branches` composite input creates a second `"release"` ruleset. First case: `github-workflows`' moving-major `v*` branches, pushed only by its `flungo-release` App or a merged PR. |
| [008](008-restrict-release-branch-creation.md) | Restrict release-branch creation to the release automation | Accepted | Ruleset ref targeting is fnmatch, not regex, so `v[0-9]*` also reaches `v1x`/`v2-test` — and with `deletion` blocked and the admin bypass being PR-scoped, such a branch could not be deleted by anyone. Add `restrict_creation`, set by the composite for release rulesets, so only the release App can create a matching ref: the trap becomes a clean rejection. The broad glob is then kept deliberately — narrowing to enumerated shapes would leave a silent under-reach (`v100`), whereas over-reach nobody can create costs nothing. `update` stays unrestricted (it would block backport PRs). Refines ADR-007. |
| [009](009-plan-time-classic-protection-guard.md) | Evaluate the classic-protection guard at plan time, in the composite | Accepted | Terraform defers a data source that depends on a resource with pending changes, and an adoption always leaves the repository resource pending — so ADR-004's guard was never evaluated at plan time for the case it exists for, and fired only during apply, *after* the rulesets it should have blocked were created. The guard moves to `modules/standard-repository` and reads `var.name` (plan-time known) instead of `module.repository.name`. Creation then needs the guard skipped — the data source cannot query a repository that does not exist — so a transient `repository_exists` input (default `true`) gates it. Also removes ADR-007's duplicate read: one guard per repository, not per ruleset. Refines ADR-004. |
| [010](010-terraform-flag-means-terraform-standards.md) | The `terraform` flag means "follows Fabrizio's Terraform standards" | Accepted | Only two of five `terraform = true` repos actually used the `flungo/github-workflows` Terraform jobs, so the flag's read as "holds Terraform config" was wrong: that is a different property and the fleet proved they diverge. The flag now asserts the repo follows Fabrizio's Terraform standards — those jobs, under the conventional job and secret names — and both effects follow from that: the HCP token they read is attached, and the `terraform / terraform` check they report is required. `required_status_checks` becomes additional-only, and a new `excluded_status_checks` drops an implied context where a repo follows the standards but cannot report the check (`stalwart.flungo.net`), generalising to any future flag/check conflict. Resolves ADR-006's deferral. |
| [011](011-strict-required-status-checks.md) | Require branches to be up to date before merging | Accepted | A required check proves CI passed on the pull request's head, not on anything like what will land — two pull requests can each be green against an older `main` and break it together. `strict_required_status_checks_policy = true` is encoded in `modules/branch-protection` rather than exposed: there is no coherent position that wants a required check but not its strictness, and a second "strict" input beside the existing `strict` (which removes the admin bypass) would misread both. The block it lives in is emitted only where contexts are supplied, so it is absent entirely where none are required and arrives with each repository's CI adoption rather than needing its own rollout. Merge queue — the richer answer — is gated on *organisation* ownership rather than plan tier, so no upgrade reaches a personal account; its only added value here is throughput, which is worth nothing at one-pull-request-at-a-time volume. Refines ADR-004. |
| [012](012-markdown-flag-means-markdown-standards.md) | The `markdown` flag means "follows Fabrizio's Markdown standards" | Superseded by ADR-013, ADR-014 | `LYCHEE_GITHUB_TOKEN` was attached to every managed repo since ADR-005, but only the external URL sweep reads it and four of nine repos run neither Markdown workflow — so the credential sat unread on nearly half the fleet, while the four that do run them gated nothing on the result. A `markdown` flag now asserts the repo follows Fabrizio's Markdown standards — the `flungo/github-workflows` Markdown workflows under the conventional caller job names `markdown-lint` and `markdown-links` — and both effects follow: the lychee token those jobs read is attached, and the `markdown-lint / lint` and `markdown-links / internal` checks they report are required. The sweep's own `markdown-links / external` is deliberately not required: it self-skips on `pull_request` so an outage cannot block a merge. First reuse of ADR-010's pattern for a second standard, which is what that ADR's framing was for. Reviewing the naming requirement produced `github-workflows`' own ADR-010 (a caller's job id is the reusable workflow's filename), which is what makes the caller half of a context predictable enough to hardcode; the four existing adopters were realigned to it first. **Amended 2026-09-16:** the standard is three workflows now — `markdown-sembr / sembr` is required too, after every `markdown = true` repo was reflowed to semantic line breaks and watched reporting it green. |
| [013](013-markdown-flag-attaches-the-token-and-requires-the-checks.md) | The `markdown` flag attaches the lychee token and requires the Markdown checks | Accepted | `markdown = true` means the repo follows the Markdown standards: `LYCHEE_GITHUB_TOKEN` is attached and the `markdown-lint / lint`, `markdown-links / internal` and `markdown-sembr / sembr` checks are required. `markdown-links / external` is not. Restates ADR-012. |
| [014](014-markdown-flag-defaults-to-true.md) | The `markdown` flag defaults to `true` | Accepted | Every repo is meant to follow the Markdown standards, so the flag defaults to `true` and each exception gives its reason. A repo being created sets it `false` until its first PR brings in the callers. Restates ADR-012. |

## Adding a new ADR

1. Create `docs/decisions/<NNN>-<kebab-case-title>.md` using the template below
2. Update this index with a one-sentence summary
3. If the new decision supersedes an existing one, update the older ADR's status to `Superseded by ADR-NNN`

### ADR template

```markdown
# ADR-NNN: Title

- **Date:** YYYY-MM-DD
- **Status:** Accepted

## Context

Why does this decision need to be made?

## Decision

What was decided?

## Consequences

**Positive:**
- ...

**Negative / trade-offs:**
- ...
```
