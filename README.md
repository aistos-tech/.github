# aistos-tech/.github

Organisation-wide defaults and shared CI for Aistos repositories.

## What is automatic, and what is not

This distinction decides what belongs here.

| | Applies | Needs a file in each repo |
|---|---|---|
| **Community-health files** — PR template, issue templates, `CONTRIBUTING`, `SECURITY` | automatically to every repo that lacks its own | ❌ no |
| **Reusable workflows** | only when called | ✅ **yes** |

Reusable workflows are **pull-based**: this repo cannot make another repo run CI. Each repository
commits a small caller. What lives here is the *body*, so changing a check changes it everywhere at
once — the per-repo file is four lines and does not change again.

## Callers

```yaml
# .github/workflows/guards.yml, in any repository
name: Guards
on:
  pull_request:
  push:
    branches: [main]

jobs:
  secrets:
    uses: aistos-tech/.github/.github/workflows/gitleaks.yml@main
  commits:
    uses: aistos-tech/.github/.github/workflows/commitlint.yml@main
  workflows:
    uses: aistos-tech/.github/.github/workflows/actionlint.yml@main
```

All three work with no configuration. A repo with a `.gitleaks.toml`, a `commitlint.config.js` or a
`.github/actionlint.yaml` has it picked up; a repo without gets the shared default, so a repository
with no JS toolchain still gets its commit messages checked.

`actionlint.yml` fails on every finding, shellcheck's info and style levels included, and it runs a
pinned shellcheck rather than the runner's. A repo on self-hosted runners (Blacksmith) declares their
labels in `.github/actionlint.yaml`:

```yaml
self-hosted-runner:
  labels: ["blacksmith-*"]
```

⚠️ Push a change to these shared workflows **before** any caller that needs it. GitHub rejects the
whole caller file at startup when a called workflow is missing or invalid, so every job in that
`guards.yml` stops, the secret scan included. `lint.yml` lints this repo's own workflows on every PR.

Merged head branches are deleted by a second caller, in its own file because it triggers on
`closed`:

```yaml
# .github/workflows/delete-head-branch.yml, in any repository
name: Delete head branch on merge
on:
  pull_request:
    types: [closed]

jobs:
  delete:
    uses: aistos-tech/.github/.github/workflows/delete-head-branch.yml@main
    permissions:
      contents: write
```

It never deletes a fork's branch, the default branch, `main`, `staging`, or a name passed in
`keep`.

The scope check has its own caller too: it must re-run when the PR body is edited or a label
changes, which would re-run every `guards.yml` job. It checks that a PR opened by the Claude Code
pipeline (its body carries `<!-- aistos:scope -->`) has a current "Beyond the ticket" section and no
held item: the rule is aistos-dev's `includes/scope-guard.md`, the logic `scripts/scope-check.sh`.
Any other PR passes with a notice. The caller is in `scope-check.yml`'s header; pin `uses:` and
`script-ref` to the same SHA.

## Files fetched by tools

`mcp/google-oauth-offline.json` is Google's OpenID configuration with
`?access_type=offline&prompt=consent` on `authorization_endpoint` and the revocation fields left
out. aistos-dev's Google MCP installer points every Google Workspace server's
`oauth.authServerMetadataUrl` at it, so Claude Code gets refresh tokens instead of a one-hour
sign-in, and a new sign-in to one server does not revoke the grant the others share. It must be
public because Claude Code fetches it without a token. The installer pins it by commit SHA: never
rewrite this repository's history, and change the file only together with a new pin.

## What is deliberately NOT here

**A shared lint/test workflow.** The stacks do not converge: a TypeScript monorepo on turbo, a
VS Code extension, and two shell repositories share no build. `debt-collection` alone runs 11
workflows and 2,000 lines of CI with integration databases, Inngest and coverage merging on paid
runners — nothing in it is extractable, and a lowest-common-denominator `ci.yml` would fit none of
them.

What generalises is what is about **git** rather than about the stack: secrets, commit messages
and branch hygiene.
That is the line this repo holds. Pushing past it produces a workflow every repo overrides.

## Pinning

Callers use `@main` above for legibility. Pin to a SHA where a check must not change under a repo
without a review — `uses: aistos-tech/.github/.github/workflows/gitleaks.yml@<sha>`.
