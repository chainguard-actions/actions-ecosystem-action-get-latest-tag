<!-- markdownlint-disable -->

# Hardening Report: actions-ecosystem--action-get-latest-tag/v1.5.0

> This file was generated automatically by the hardening agent.

**Policy SHA:** `d636be7e43ef829af6e853da6b3c7566db9f72fe`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **actions-ecosystem--action-get-latest-tag/v1.5.0** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

All `uses:` references across all four workflow files use mutable version tags (e.g., @v1, @v2) instead of full 40-character commit SHA pins. This exposes the action to supply-chain attacks where a tag can be silently moved to point to malicious code. Affected references include: actions/checkout@v2, actions-ecosystem/action-release-label@v1, actions-ecosystem/action-get-latest-tag@v1, actions-ecosystem/action-bump-semver@v1, actions-ecosystem/action-create-comment@v1, reviewdog/action-shellcheck@v1, actions-ecosystem/action-get-merged-pull-request@v1, actions-ecosystem/action-regex-match@v2, actions-ecosystem/action-push-tag@v1, actions/create-release@v1, actions-ecosystem/action-size@v2, actions-ecosystem/action-remove-labels@v1, actions-ecosystem/action-add-labels@v1.

Locations:

- `.github/workflows/check-release.yml:11`
- `.github/workflows/check-release.yml:13`
- `.github/workflows/check-release.yml:19`
- `.github/workflows/check-release.yml:25`
- `.github/workflows/check-release.yml:31`
- `.github/workflows/lint.yml:11`
- `.github/workflows/lint.yml:12`
- `.github/workflows/release.yml:11`
- `.github/workflows/release.yml:13`
- `.github/workflows/release.yml:20`
- `.github/workflows/release.yml:27`
- `.github/workflows/release.yml:33`
- `.github/workflows/release.yml:39`
- `.github/workflows/release.yml:45`
- `.github/workflows/release.yml:51`
- `.github/workflows/release.yml:60`
- `.github/workflows/size.yml:11`
- `.github/workflows/size.yml:12`
- `.github/workflows/size.yml:13`
- `.github/workflows/size.yml:17`

### missing-permissions (severity: medium)

None of the four workflow files define a top-level `permissions:` block, and no individual job defines its own `permissions:` block. Without explicit permissions, workflows run with the default token permissions (which may be read/write depending on repository settings), violating the principle of least privilege. This is especially concerning for workflows triggered by `pull_request_target`, which runs with write access to the base repository even for PRs from forks.

Locations:

- `.github/workflows/check-release.yml:1`
- `.github/workflows/lint.yml:1`
- `.github/workflows/release.yml:1`
- `.github/workflows/size.yml:1`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, missing-permissions

**Notes:**

Fixed all four workflow files (.github/workflows/check-release.yml, lint.yml, release.yml, size.yml):

1. unpinned-uses: Replaced all 13 mutable tag references with full 40-character commit SHAs. Each reference preserves the original tag as an inline comment (e.g., `actions/checkout@0717577d45739eb3c851188b29f50ed6c0b2194e # v2`).

2. missing-permissions: Added top-level `permissions:` blocks to all four workflows with minimal required permissions:
   - check-release.yml: contents: read, pull-requests: write
   - lint.yml: contents: read, pull-requests: write, checks: write
   - release.yml: contents: write, pull-requests: write
   - size.yml: contents: read, pull-requests: write

