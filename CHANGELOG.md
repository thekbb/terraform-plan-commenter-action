# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.1.2] - 2026-12-06

### Changed

- Lock direct and transitive action dependencies in all seven GitHub Actions
  workflows. End-to-end tests load the composite action from the workflow's
  commit so its dependencies are covered too.
- Update the README and security policy to recommend release tags with a
  workflow dependency lockfile. Document lockfile setup and Dependabot updates.
- Update CI actions to CodeQL v4.39.0, `actions/setup-node` v7.1.0,
  Codecov v7.1.1, `reviewdog/action-actionlint` v1.83.0, and `zizmor-action` v0.8.1.
- Update the `typescript-eslint` development dependency to 8.69.0.

### Fixed

- Stop release preparation early when `RELEASE_PREP_PAT` is missing instead of
  falling back to a read-only token

## [2.1.1] - 2026-09-07

### Fixed

- Remove conflicting GitHub CLI flags that blocked release provenance verification
- Report unsupported or conflicting verification flags without retrying or logging
  raw CLI output

## [2.1.0] - 2026-09-07

### Changed

- Add a guided `npm run release -- VERSION` command with review pause and
  `--continue` recovery, reusing the existing signing and publication checks
- Reorganize the README around setup and troubleshooting, pin Terraform in
  examples, and document Linux runner support
- Log the ID and URL after creating, updating, or migrating a plan comment,
  and warn with the rendered size when full plan output is omitted
- Build reviewed release runtime files on Ubuntu and require verified provenance
  for every generated JavaScript file before publication and in the consumer verifier
- Require GitHub signing-origin evidence and an approved GPG signing key for
  release-candidate merge commits
- Begin an incremental move to TypeScript by compiling the PR comment runtime
  from strict TypeScript while keeping the action composite
- Verify that the checked-in `dist` output matches its TypeScript source in CI
- Use a TypeScript and `typescript-eslint` version pairing with declared
  compatibility for type-aware linting

### Fixed

- Reject invalid setup and summary-theme inputs before Terraform runs, and
  reject missing or invalid recorded exit codes before posting comments
- Keep plan backticks from closing the code block, and safely display directory
  names containing backticks or control characters in full and oversized comments
- Normalize interior and trailing single-dot directory segments in comment
  identities while preserving parent segments, with migration for older markers
- Match PR comments to the authenticated token author, including PAT users,
  instead of accepting any bot comment
- Use collision-resistant versioned directory/workspace markers, conservatively
  migrate owned legacy comments, and warn about duplicates without deleting them
- Parse the actual Terraform `Plan:` summary line when building the PR comment
  summary so unrelated resource content like `to add` does't prevent summary in comment
- Normalize `working-directory` before building the PR comment identity marker so
  equivalent values such as `terraform-infra`, `./terraform-infra`,
  `terraform-infra/`, and `./terraform-infra/` update the same comment

### Notes

- Existing open PR comments created with non-normalized `working-directory`
  markers may not be updated after upgrading. The next run will create one new
  normalized comment for that directory/workspace, and subsequent runs will
  update it.

## [2.0.0] - 2026-04-29

### Removed

- Remove the `plan-stdout` action output from the public interface

### Changed

- Keep the full Terraform plan in a temporary file for comment generation
  instead of transporting it through GitHub Actions step outputs
- Add draft-release verification from the signed tag before publication
- Publish verified draft releases only after re-checking the signed tag,
  release metadata, and draft-release state
- Standardize CI and package metadata on Node.js `24.14.1`
- Update docs to describe the workflow-driven release process and composite
  action release model
- Prevent Dependabot from proposing Node 25 major updates while continuing to
  track the latest Node 24 line

### Added

- Workflow linting with `actionlint` and `zizmor`
- Dependency review on pull requests
- CodeQL analysis for JavaScript
- CI timeout and concurrency controls
- Add JavaScript typechecking
- Additional regression coverage for parser edge cases and non-`Error` failures

### Notes

- This is a breaking release because workflows that consumed `plan-stdout`
  directly must stop depending on that removed output

## [1.2.2] - 2026-04-16

### Fixed

- Omit the workflow run link from truncated PR comments when `GITHUB_SERVER_URL` is unavailable
- Show a neutral placeholder instead of raw refresh noise when filtered plan output is empty
- Show a neutral summary instead of partial counts when Terraform plan count fragments are malformed

### Added

- Regression coverage for truncated comments when the GitHub server URL is missing
- Coverage for all-noise filtered plan output and empty plan rendering
- Coverage for malformed and mixed-validity Terraform plan count summaries

## [1.2.1] - 2026-04-11

### Added

- Include the armored public GPG key used to sign release tags

### Changed

- Pin external GitHub Actions to full SHA
- Move the failed-plan check to a step-level `if`
- Dependency updates
- Document SHA pinning guidance, release tag usage, and signed tag verification in the README

## [1.2.0] - 2026-03-18

### Changed

- Stop including Terraform state refresh output in PR comments
- Route `init-args` and `plan-args` through Terraform command-specific
  CLI env vars internally, avoiding raw shell expansion in action steps
- Mark `init-args` and `plan-args` as trusted-only configuration in action metadata and security documentation
- Refresh workflow examples.
- Move CI and package metadata to Node.js 24
- Use GitHub comment pagination when looking up existing PR comments

### Added

- Coverage for PR comment create/update, truncation, pagination, and API failure handling in `format-comment.cjs`
- npm-based release automation for validating the changelog, creating release commits, and moving tags
  while updating README release examples

## [1.1.0] - 2024-12-23

### Added

- **Theme support** for accessibility via new `summary-theme` input
  - `default`: Colored circle emojis (🔵🟢🟡🔴)
  - `colorblind`: Shape-based icons (📥➕✏️➖)
  - `minimal`: Text labels (`[import]`, `[create]`, `[update]`, `[destroy]`)
- **Terraform workspaces support**, works with multiple Terraform workspaces (dev/staging/prod) in the same PR

### Changed

- **Comment markers now unique per workspace and directory** for safe concurrent runs
  - Enables monorepos to run plans in multiple directories simultaneously
  - Each workspace/directory combination maintains its own independent comment

## [1.0.0] - 2024-12-20

### Added

- Initial release
- Automatic PR comment creation and updates
- Collapsible state refresh sections
- Support for Terraform imports
- Multi-directory/monorepo support
- Graceful handling of large plans with truncation
- Comprehensive test coverage

[Unreleased]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v2.1.2...HEAD
[2.1.2]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v2.0.0...v2.1.0
[2.0.0]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v1.2.2...v2.0.0
[1.2.2]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/thekbb/terraform-plan-commenter-action/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/thekbb/terraform-plan-commenter-action/releases/tag/v1.0.0
