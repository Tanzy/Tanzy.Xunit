# CI, versioning and releases

## Workflows

| File | Trigger | What it does |
| --- | --- | --- |
| `.github/workflows/ci.yml` | every PR, push to `main` (except docs-only), manual | Builds, tests and packs; labels PRs; on `main` updates the draft release |
| `.github/workflows/release.yml` | a GitHub release is **published** | Builds the release tag, tests, packs and pushes both packages to nuget.org |
| `.github/workflows/codeql-analysis.yml` | PRs and pushes to `main` | CodeQL code scanning |
| `.github/workflows/workflow-cleanup.yml` | manual | Deletes old workflow runs |

`ci.yml` and `release.yml` both call the composite action
`.github/actions/build-test-pack`, which installs the .NET 11 SDK, restores,
builds, runs both test projects, packs `Tanzy.Xunit` and `Tanzy.Xunit.v3`, and
uploads them as the `nupkg` artifact. Change build or test steps there so CI
and release stay identical.

## Versioning

Versions come from [GitVersion](https://gitversion.net/) 5.x
(`GitVersion.yml`, `ContinuousDelivery` mode), based on the `v*` tags in the
history. `ci.yml` checks out with full history (`fetch-depth: 0`) for this.
By default each release bumps the patch version. To bump minor or major,
GitVersion's commit-message convention applies (for example `+semver: minor`
in a commit message).

## Release flow

1. A PR merges to `main`. If every changed file is documentation (`**/*.md`,
   `docs/**`, `LICENSE`, `.github/ISSUE_TEMPLATE/**`), `ci.yml` doesn't run and
   the draft is left alone; the PR still appears in the notes the next time a
   code change updates the draft. Because `README.md` is packed into the
   packages, a README-only change reaches nuget.org with the next code release.
2. `ci.yml` builds and tests `main`, then `release-drafter` creates or updates
   a single **draft** GitHub release named after the GitVersion version
   (tag `v<major>.<minor>.<patch>`), with notes grouped by PR label
   (`.github/release-drafter.yml`).
3. A maintainer reviews the draft and **publishes** it. Publishing is the
   approval to release.
4. `release.yml` runs on `release: published`: it checks out the tag, checks
   the tag looks like `v1.2.3` (or `v1.2.3-suffix`), builds, tests and packs
   with that version, then pushes both packages to nuget.org
   (`--skip-duplicate`).

Publishing to nuget.org uses
[NuGet Trusted Publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing):
`NuGet/login` exchanges the job's GitHub OIDC token for a short-lived API key.
The nuget.org policy is tied to this repository and the workflow file name
`release.yml`, so **do not rename `release.yml`**. The only secret involved is
`NUGET_USER` (the nuget.org profile name).

## What agents should and shouldn't do

- Do: change code, tests, docs and workflows through PRs to `main`.
- Do: keep third-party actions pinned to a commit SHA with a version comment.
- Don't: publish, edit or delete GitHub releases or tags, or run
  `dotnet nuget push`. Releasing is a maintainer decision.
- Don't: add long-lived NuGet API keys or other secrets to workflows.
- Don't: re-add SonarCloud; it was removed because it's no longer available.
