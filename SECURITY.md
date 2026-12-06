# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 2.x     | :white_check_mark: |
| 1.x     | :x:                |

## Reporting a Vulnerability

If you discover a security vulnerability, please
[email us](mailto:security@thekbb.net?subject=terraform-plan-commenter-action%20security%20concern)
instead of opening a public issue.

We'll respond within 48 hours and work with you to understand and address the issue.

## Security Considerations

This action:

- Requires `pull-requests: write` to post PR comments
- Works with `${{ github.token }}` by default, so consumer workflows do not
  need an extra GitHub token just to post comments
- Posts plan output to a PR comment, so treat that output as potentially
  visible to anyone who can read the pull request
- Treats `init-args` and `plan-args` as trusted configuration only.
  Do not populate them from untrusted input such as PR content, comments,
  or manually entered dispatch fields without validation.

Use a release tag with a GitHub Actions dependency lockfile in the repository
that runs your workflow. The lockfile records the exact commits and source
repository identities for this action and its nested actions. Review lockfile
changes as part of dependency updates. [Workflow lockfile setup](README.md#update-strategy)

## Trust Model & Limits

This repo ships a composite action with a checked-in JavaScript runtime compiled
from TypeScript. Releases use signed tags, generated runtime provenance, and
immutable GitHub releases. Consumers can lock the reviewed release commit in
their own workflow dependency lockfile.

Use this action only if you are comfortable posting Terraform plan output back
to GitHub as a PR comment.

Comment updates require the supplied token's authenticated author ID and an
exact leading directory/workspace marker. A `Bot` account type or the workflow
actor's identity is not sufficient. Failed author lookup stops commenting;
comments owned by other users or applications are not adopted. Legacy marker
migration additionally requires the original header to identify the directory.
Markers encode identity, not authorization: keep workflows using the same
comment author and plan identity within the same trust boundary.

Plan output uses a code fence longer than any backtick run in the displayed
plan. Directory labels use safe inline-code delimiters and visible control
character escapes. These rendering boundaries keep that text from changing
the comment structure; they do not redact sensitive plan content.
`COMMENT_NOTE` remains trusted workflow-controlled Markdown, not sanitized
untrusted content.

Do not use this action if:

- your plan output may reveal operational detail you do not want in PR comments
- you need provenance covering Terraform, providers, modules, or nested actions
- you would need to run untrusted pull request code with `pull_request_target`

Use `pull_request` to run plans for trusted pull request code.
Keep `init-args` and `plan-args` limited to trusted, repo-controlled values.

`verify-release.sh` checks that the release tag is signed, that it resolves to
the expected commit on `main`, and that the published GitHub release is
immutable. It also verifies provenance for every `dist/*.js` file from the
release commit. It does not prove anything about GitHub settings outside the
repo. Older releases without runtime attestations fail this check rather than
receiving a reduced verification result marked as success.

The release workflow rebuilds the runtime on Ubuntu and requires it to match
the reviewed commit before generating GitHub SLSA build provenance. Both jobs
independently verify every runtime file's digest and require the exact
repository, `.github/workflows/release.yml` signer, workflow commit, version-tag
source ref, and source commit. Verification requires GitHub's Actions OIDC
issuer and rejects self-hosted runners. Attestation lookup failures are retried
at most five times per file with two-second delays, then fail the release.

The signed tag authenticates the complete composite-action commit.
`build:check` verifies that committed JavaScript matches its TypeScript source.
Provenance covers only generated `dist/*.js`; it does not cover `action.yml`,
inline shell, Terraform, providers, modules, or nested actions. It is a build
origin claim, not a guarantee that the source or its dependencies are safe.
See [GitHub's attestation verification policy options](https://cli.github.com/manual/gh_attestation_verify).

Both jobs in the tag-push release workflow additionally pin the tag signature to primary key
`353AAFB21CE81D843634AD3EDE52EEA6AF0D8779`, using an isolated keyring. They require
GitHub's GraphQL evidence for the exact tagged commit: a valid `GpgSignature`,
`state: VALID`, `wasSignedByGitHub: true`, signer `web-flow`, and approved key ID
`B5690EEEBB952194`. Missing evidence or GraphQL errors block the release. They
also confirm the commit is the merge result of the corresponding same-repository
release-candidate PR into `main`. This commit check trusts GitHub's API,
explicitly on `github.com`; it is not independent local signature verification.
GitHub signing-key changes require a reviewed policy update, following the
[key-rotation procedure](CONTRIBUTING.md#github-signing-key-rotation).

Publication depends directly on successful verification in the same workflow.
It uses a job-scoped `GITHUB_TOKEN` with `contents: write`; verification has
`contents: read`. Verification also has `id-token: write` and
`attestations: write` to generate provenance; publication has
`attestations: read`. Both have `pull-requests: read` for the release-candidate
check. Release preparation, verification, and publication disable dependency
caching. Both jobs compare the event SHA, checked-out SHA, current signed tag,
workflow ref and SHA, ancestry, workflow tree on `main`, and package metadata.
The publication job alone creates or resumes a draft and publishes it.

The signed major tag is updated only after verified immutable publication, with
an explicit push lease protecting against concurrent changes. See the
[release procedure and signature policy](CONTRIBUTING.md#releases).

The local `npm run release` command guides preparation, review, signing, and
verification. It checks both origin URLs, the exact candidate merge commit,
signatures, ancestry, workflow files, and release metadata before pushing a
version tag. After the hosted workflow succeeds, it runs the consumer verifier
and requires immutable publication before a leased major-tag update. Workflow
run titles are used to find runs to watch, not as signing or publication
authorization. The command never creates drafts or publishes releases locally.
