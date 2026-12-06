# Contributing

Thanks for your interest in contributing! If you have questions, aren't sure where to start, or are stuck,
reach out! I will help.

## Development Setup

Use Node.js 24 for local development.

```bash
# Clone the repo
git clone https://github.com/thekbb/terraform-plan-commenter-action.git
cd terraform-plan-commenter-action

# Install dependencies
npm install

# Run the same checks as the main CI job
npm run check

# Rebuild the checked-in runtime after changing TypeScript source
npm run build

# Run tests only
npm test

# Run tests in watch mode
npm run test:watch

# Lint
npm run lint

# Lint markdown
npm run lint:md

# Fix lint issues
npm run lint:fix
```

## Running Tests

```bash
npm run check              # Run lint, typecheck, build verification, docs lint, and coverage
npm run build              # Rebuild dist/ from TypeScript source
npm run build:check        # Verify dist/ matches TypeScript source
npm test                    # Run once
npm run test:watch          # Watch mode
```

The local suite tests the TypeScript plan runner with fake Terraform executables
to check exit handling, output capture, and temporary-file cleanup. Runner tests
are also TypeScript so they share the production contracts and type checking.

The repository also has GitHub-side end-to-end workflow tests in
`.github/workflows/e2e.yml`. Those jobs exercise the checked-in composite
action against real Terraform fixtures and verify the resulting PR-comment
behavior in GitHub Actions itself.

On same-repo pull requests, these tests leave one stable comment per scenario:

- smoke test
- large-plan truncation
- plan-failure

Each comment identifies itself as an automated end-to-end test artifact and is
expected to be updated by later runs of the same scenario.

## Updating Workflow Dependencies

Use exact semantic version tags (for example, `actions/checkout@v7.0.1`) in
workflow `uses:` references. GitHub runs the commits recorded in
`.github/workflows/actions.lock`, including transitive action dependencies.
Keep SHA pins in the published composite `action.yml`: this repository's
workflow lockfile does not protect consumers of that action. The end-to-end
workflow uses `$/.` to run the root composite action at the workflow's commit and
include its dependencies in the lockfile.

Install the GitHub CLI extension with an authenticated `gh`:

```bash
gh extension install github/gh-actions-lock --pin v0.5.1
```

After adding, removing, or changing workflows or composite action dependencies,
regenerate and verify the lockfile from the repository root:

```bash
gh actions-lock
gh actions-lock --verify
```

Review and commit the generated lockfile with the changes. The generator
preserves SHA pins in the published composite `action.yml`.
`gh actions-lock --verify-local` provides an offline coverage check, while
`--verify` also verifies the locked commits against upstream repositories.
GitHub validates locked dependencies at runtime. The **Require lockfile** policy
blocks targeted workflows that have no entry in the lockfile. Dependabot updates
versions and lockfile entries together for onboarded workflows.
For local security checks, use zizmor 1.32.0
or newer for lockfile support; zizmor-action v0.8.1 includes that version.
For local workflow linting, use [kjanat/actionlint](https://github.com/kjanat/actionlint)
v1.17.0, matching reviewdog/action-actionlint v1.83.0, for `$/` syntax support.

See GitHub's [workflow lockfile documentation](https://docs.github.com/en/actions/how-tos/secure-your-work/lock-workflow-dependencies)
for details.

## Making Changes

1. Fork the repository
1. Create a feature branch (`git checkout -b my-change`)
1. Make your changes
1. If you changed `src/`, run `npm run build` and include the generated `dist/` changes
1. Run the local check suite (`npm run check`)
1. Commit with a descriptive message
1. Push and open a PR

## Releases

Run the release command from a clean `main` checkout. It requires Node.js 24,
Git, GnuPG with the documented signing key, Bash, curl, and an authenticated
GitHub CLI. Both fetch and push URLs for `origin` must point to this repository
on `github.com`.

Before you start, make sure `main` already contains any changelog, code, or
documentation changes you want in the release.

Start a release with a version number, without the leading `v`:

```bash
npm run release -- 2.1.0
```

The command checks local prerequisites, dispatches `Prepare Release` on `main`,
watches that exact run, and prints the release-candidate PR link. If the PR is
already open, it reuses it. Review and merge the PR yourself, then press Enter
to continue. The command does not commit changes or merge the PR for you.

If you close the terminal, or run without an interactive terminal, resume after
merging:

```bash
npm run release -- 2.1.0 --continue
```

Continuation rechecks the clean checkout and fast-forwards local `main`. It
resolves the exact candidate merge commit, verifies its signature and release
metadata, then creates and pushes the signed version tag. Later commits on
`main` do not change which commit gets tagged.

The tag push starts `Verify and Publish Release`. The command watches it,
runs the consumer verifier, confirms immutable publication, then signs and
pushes the major tag with an explicit lease. It never creates a draft or
publishes a release locally.

Matching existing version tags can be reused; conflicting tags are never
overwritten. An existing signed major tag at the same commit needs no update.
The command refuses to move a major tag backward in commit ancestry or
overwrite one changed by another release while it was waiting.

If a hosted run fails, inspect it and rerun the original run when the failure
is recoverable, then use `--continue`. A run-discovery or watch timeout also
leaves remote work running; check GitHub Actions before retrying. Code or
workflow fixes require a new release version, not moving the version tag.

Untracked files count as a dirty checkout. Commit them, move them out of the
checkout, or locally exclude files that are intentionally not part of the repo.
The command does not stash, delete, or commit them.

For metadata validation without starting a release:

```bash
npm run release:check -- 2.1.0
```

Enable GitHub release immutability in repository settings before releasing.
Pushing a signed version tag is the publication authorization; there is no
separate manual dispatch or draft-creation step. Major tags do not trigger this
workflow. Both jobs use scoped `GITHUB_TOKEN` permissions. `RELEASE_PREP_PAT`
is a required repository secret, used only to push release-candidate branches
and open PRs that trigger normal CI. Preparation stops before checkout or builds
if the secret is missing; there is no fallback to `GITHUB_TOKEN`. This check
only confirms the secret is set, not that the token is valid or has access.

`release:check` validates metadata without writing files. `release:prepare`
updates only `CHANGELOG.md`, `README.md`, `package.json`, and `package-lock.json`
in the current directory; rerunning it for an already prepared version preserves
the result. The workflow also builds `dist/*.js` on Ubuntu and includes those
files in the release-candidate PR for review. It selects `main` and does not
use dependency caching.
Neither metadata command runs Git. `npm run release` is the separate operator
command in `scripts/release-cli.ts`; it guides the workflow and signed-tag
operations above. Calling `scripts/release.mjs` without exactly one explicit
metadata mode still fails.

### Generated runtime provenance

The release workflow attests all generated `dist/*.js` files after rebuilding
them and checking that no tracked or untracked runtime changes remain. The
attestation is stored through GitHub's attestation service; it is not a release
asset or a new checked-in file. Publication does not install npm dependencies.

`scripts/verify-provenance.ts` runs directly on Node.js 24 and uses GitHub CLI
verification to require the artifact digest, repository, release workflow and
workflow commit, version-tag source ref, source commit, GitHub Actions OIDC
issuer, and GitHub-hosted runner. Both release jobs use this helper, as does
`verify-release.sh` from the consumer's trusted checkout.

Use a current authenticated GitHub CLI supporting the
[attestation verification flags](https://cli.github.com/manual/gh_attestation_verify).
All provenance requests target `github.com`, regardless of `GH_HOST`. Missing
or mismatched attestations block publication; lookup failures receive five
attempts per file with two-second delays for indexing propagation. A CLI launch
failure or 15-second command timeout fails immediately. Resolve the cause and
rerun the original release workflow; never skip provenance or move a version
tag to recover. The major tag stays unchanged until publication succeeds.

No local npm installation is needed to run the consumer verifier. Historical
releases without these attestations fail its provenance check. The generated
runtime is verified as data and is not executed by the consumer verifier.

### Release signature policy

`scripts/verify-release.ts` provides the shared checks used by both verification
and publication. It runs directly on Node.js 24 and is maintainer tooling, so it
does not add files to the action's generated `dist/` runtime.

- Tags must be annotated and have a valid OpenPGP signature from primary key
  `353AAFB21CE81D843634AD3EDE52EEA6AF0D8779` or one of its signing subkeys.
  Verification uses a temporary keyring and checks GnuPG's machine-readable
  fingerprint, independently of the operator's personal keyring.
- For the exact tagged SHA, GitHub's GraphQL response must report a matching
  commit OID and a `GpgSignature` with `isValid: true`, `state: VALID`,
  `wasSignedByGitHub: true`, signer `web-flow`, and approved signing key ID
  `B5690EEEBB952194`. Missing evidence and GraphQL errors fail verification.
  Committer name or email alone is not signing-origin evidence.
- That SHA must also be the recorded merge commit of a merged PR from this
  repository's `release-candidate/vX.Y.Z` branch into its `main` branch.
  Merge or squash-merge the PR through GitHub; local merges and rebase merges
  that do not satisfy this policy are rejected.

The commit policy trusts GitHub's API verification result; it does not perform
an independent local verification of GitHub's commit signature. All release
API requests explicitly target `github.com`, regardless of `GH_HOST`. See
[GitHub's signature verification documentation](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
and the [GraphQL GPG signature fields](https://docs.github.com/en/graphql/reference/git#gpgsignature).

#### GitHub signing-key rotation

The approved GitHub signing key is separate from the maintainer's release-tag
key.

If GitHub starts signing with a new key, stop release attempts and verify the
replacement against [GitHub's published web-flow key](https://github.com/web-flow.gpg)
and the signature evidence for a known GitHub-created merge commit. Do not
approve a key solely because it appeared in a failed release attempt.

Update `GITHUB_SIGNING_KEY_ID` in `scripts/verify-release.ts`, tests, and
security documentation through a reviewed PR before
retrying. Document the reason for the rotation and whether the old key remains
trusted; any overlap must be an explicit reviewed policy change. Do not add an
environment override, automatically learn keys, or fall back to committer
identity. If a version tag already exists and its verifier needs changing,
prepare a new release version rather than moving that tag.

### Create the version tag

The release command handles this step. These commands are available for manual
operation using the same verification policy.

Run this Bash block from the reviewed repository checkout, replacing the tag
and PR number placeholders. It selects the merged PR's commit, not `HEAD`.

```bash
set -euo pipefail
RELEASE_REPO=thekbb/terraform-plan-commenter-action
RELEASE_TAG=vX.Y.Z
RELEASE_PR=123
RELEASE_KEY=353AAFB21CE81D843634AD3EDE52EEA6AF0D8779

git fetch origin main --tags
RELEASE_SHA=$(gh api --hostname github.com "repos/$RELEASE_REPO/pulls/$RELEASE_PR" --jq '.merge_commit_sha')
node scripts/verify-release.ts commit "$RELEASE_REPO" "$RELEASE_SHA" "$RELEASE_TAG"
git merge-base --is-ancestor "$RELEASE_SHA" origin/main
git tag -s -u "$RELEASE_KEY" "$RELEASE_TAG" "$RELEASE_SHA" -m "Release $RELEASE_TAG"
node scripts/verify-release.ts tag "$RELEASE_TAG"
git push origin "refs/tags/$RELEASE_TAG"
```

Watch the automatically triggered workflow. Do not move the major tag while
verification or publication is pending.

### Move the major tag after publication

In the same Bash session, after the publication workflow succeeds:

```bash
node scripts/verify-release.ts tag "$RELEASE_TAG"
test "$(git rev-parse "$RELEASE_TAG^{commit}")" = "$RELEASE_SHA"
test "$(gh release view "$RELEASE_TAG" --repo "github.com/$RELEASE_REPO" \
  --json isDraft,isImmutable --jq '(.isDraft == false) and (.isImmutable == true)')" = true

RELEASE_MAJOR_TAG="${RELEASE_TAG%%.*}"
RELEASE_OLD_MAJOR_OID=$(git ls-remote --refs origin "refs/tags/$RELEASE_MAJOR_TAG" | cut -f1)
git tag -f -s -u "$RELEASE_KEY" "$RELEASE_MAJOR_TAG" "$RELEASE_SHA" -m "Release $RELEASE_TAG"
git push --force-with-lease="refs/tags/$RELEASE_MAJOR_TAG:$RELEASE_OLD_MAJOR_OID" \
  origin "refs/tags/$RELEASE_MAJOR_TAG"
```

The lease compares the remote tag object, not its peeled commit. An empty
expected value permits creating the first major tag only if it is still absent.
If the lease fails, inspect the remote change before deciding whether to retry;
do not blindly refresh the expected value and overwrite a newer release.

If verification or publication fails, leave the major tag at its previous
release. An existing version tag is never force-moved. If it points at the
wrong commit or requires code changes, prepare a new release version. An API
outage or temporarily unavailable merge metadata can be retried against the
same SHA using GitHub Actions' rerun controls on the original tag-push run.
If publication succeeded but the major-tag push failed, recover only
that final step after rechecking publication and the remote tag.

The publication job resumes an existing draft only when its tag, exact target
SHA, title, changelog notes, prerelease flag, and empty asset list match the
reviewed release. Conflicting drafts fail without being overwritten. A release
that is already published and immutable succeeds on rerun without writes.
API failures are never treated as proof that a release is absent.

Each job fetches the current tag and `main` and checks them against the original
event SHA. The tagged workflow files must still match `main`. A moved tag or
changed workflow tree blocks a rerun; prepare a new release version when code
changes are needed. Concurrent attempts for the same tag are serialized.

### Inspect a release tag

To check a tag manually, run these commands from a trusted checkout and replace
`vX.Y.Z` with the release version:

```bash
gpg --import keys/release-signing-key.asc
gpg --show-keys --fingerprint keys/release-signing-key.asc
git fetch origin main --tags
git verify-tag vX.Y.Z
git rev-parse 'vX.Y.Z^{commit}'
git merge-base --is-ancestor 'vX.Y.Z^{commit}' origin/main
```

The fingerprint must match `353AAFB21CE81D843634AD3EDE52EEA6AF0D8779`.
For a separate cross-check, the public key is also published on
`keys.openpgp.org` for `kevin@thekbb.net`.

These commands check the tag signature and reachability from `main`, not
immutable publication or runtime provenance. Use
[`verify-release.sh`](README.md#verify-a-release) for those checks.

## Generated Runtime

This repository publishes a [composite action](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action),
with its Node.js runtime compiled from `src/` into `dist/`. Commit both the
TypeScript source and generated runtime. CI rejects stale generated files with
`npm run build:check`.

Input validation, the Terraform runner, and comment handling live in `src/`.
The action remains composite; `action.yml` wires the steps together.

## Code Style

- ESLint enforces style rules
- Prefix unused function arguments with `_` (e.g., `_core`)
- Use single quotes for strings
- Always use semicolons
