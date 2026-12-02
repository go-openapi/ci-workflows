# Copilot Instructions

This repository provides shared, reusable GitHub Actions workflows for the go-openapi organization.

When editing workflow files, follow the conventions documented in `.github/copilot/` (formatting, security, common gotchas).

## Key Rules

- Refer to actions by full semver tag in `uses:` (e.g. `actions/checkout@v7.0.1`), never by SHA; SHAs are pinned in `.github/workflows/actions.lock`
- After changing any `uses:` line, run `gh actions-lock` and commit the updated lockfile; never edit `actions.lock` by hand
- Set minimal permissions at workflow level, elevate at job level only when needed
- Use `${{ }}` with spaces inside braces in all expressions and `if:` conditions
- Use `type: string` for boolean-like workflow inputs (never `type: boolean`)
- Format step arrays with `-` on its own line before `name:`

## Repository Structure

- **Shared workflows** (`.github/workflows/*.yml`): called by other go-openapi repos
- **Local test workflows** (`local-*.yml`): test the shared workflows within this repo
- New reusable actions belong in `go-openapi/gh-actions`, not here

## Contributions

- Every commit must be DCO signed-off (`git commit -s`)
- Agents may be co-authors but the commit author must be a human
- PRs must clearly describe the problem and include tests
- Run `golangci-lint run --new-from-rev master` before pushing
