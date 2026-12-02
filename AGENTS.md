# AGENTS.md

Guidance for AI coding agents (and humans) working on Tanzy.Xunit. Read this
first; the files under [`docs/`](docs/) go deeper on specific topics.

## What this repository is

Two small NuGet packages that add shorthand trait attributes to xUnit, so a
test can say `[Bug(88)]` instead of `[Trait("Category", "Bug")]`:

| Package | xUnit version | Namespace | Source |
| --- | --- | --- | --- |
| `Tanzy.Xunit` | v2 (`xunit.extensibility.core`) | `Tanzy.Xunit.Categories` | `src/Tanzy.Xunit/` |
| `Tanzy.Xunit.v3` | v3 (`xunit.v3.extensibility.core`) | `Tanzy.Xunit.v3.Categories` | `src/Tanzy.Xunit.v3/` |

Both packages ship the same set of attributes: `Category`, `Bug`, `UserStory`,
`Task` (methods) and `UnitTests`, `IntegrationTests`, `SystemTests` (classes).
The two packages implement them differently because xUnit v2 and v3 have
different extensibility models; see [docs/architecture.md](docs/architecture.md).

## Repository layout

```
src/
  Tanzy.Xunit/Categories/       xUnit v2: <Name>Attribute.cs + <Name>Discoverer.cs pairs
  Tanzy.Xunit.v3/Categories/    xUnit v3: <Name>Attribute.cs only (attributes return their own traits)
Tests/
  Tanzy.Xunit.Tests/            xUnit v2 tests (VSTest, run with `dotnet test`)
  Tanzy.Xunit.v3.Tests/         xUnit v3 tests (Microsoft.Testing.Platform, run with `dotnet run`)
.github/
  actions/build-test-pack/      Composite action shared by ci.yml and release.yml
  workflows/                    ci.yml, release.yml, codeql-analysis.yml, workflow-cleanup.yml
  release-drafter.yml           Draft release notes config
  labeler.yml                   Automatic PR labels
GitVersion.yml                  Versioning config (GitVersion 5.x, ContinuousDelivery)
Tanzy.Xunit.sln                 Solution containing all four projects
README.md                       User docs, also packed into both NuGet packages
```

## Build and test

Requires the .NET 11 SDK (the test projects target `net11.0`; CI installs
`11.x`). Run from the repository root:

```shell
dotnet restore
dotnet build -c Release --no-restore

# xUnit v2 tests (VSTest)
dotnet test Tests/Tanzy.Xunit.Tests/Tanzy.Xunit.Tests.csproj -c Release --no-build

# xUnit v3 tests (Microsoft.Testing.Platform): use `dotnet run`, not `dotnet test`
dotnet run --project Tests/Tanzy.Xunit.v3.Tests/Tanzy.Xunit.v3.Tests.csproj -c Release --no-build

# Pack (CI packs each package project separately)
dotnet pack src/Tanzy.Xunit/Tanzy.Xunit.csproj -c Release --no-build -o ./nupkg
dotnet pack src/Tanzy.Xunit.v3/Tanzy.Xunit.v3.csproj -c Release --no-build -o ./nupkg
```

These mirror the steps in `.github/actions/build-test-pack/action.yml`, which is
the source of truth for what CI runs.

Do not run a bare `dotnet test` on the whole solution: with the .NET 10+ SDK the
v3 test project rejects VSTest mode. Run the two test projects as shown above.

If only an older SDK is available (for example in a sandbox where the .NET 11
SDK can't be installed), you may temporarily change `<TargetFramework>` in the
two test projects to a version you have to verify locally, but **revert it
before committing**. CI builds the real `net11.0` targets.

## Rules that must not be broken

- **Packages stay on `netstandard2.0`.** This is deliberate, for consumer
  compatibility. Don't retarget or multi-target `src/` projects, and don't use
  APIs that netstandard2.0 lacks. `LangVersion` is `latestmajor`, so modern
  syntax is fine (file-scoped namespaces are already used), but features that
  need runtime types missing from netstandard2.0 (for example `init`,
  `required`, records) won't compile without polyfills: avoid them.
- **Test projects and CI use the latest .NET** (`net11.0` today). When a new
  .NET major ships, update both test projects and the `dotnet-version` in
  `build-test-pack/action.yml` together.
- **Keep the two packages in step.** A new attribute, trait key or behaviour
  change goes into both `Tanzy.Xunit` and `Tanzy.Xunit.v3`, with tests in both
  test projects and an update to `README.md`. Checklist in
  [docs/architecture.md](docs/architecture.md#adding-or-changing-an-attribute).
- **The public API is what users type in their tests.** Attribute names,
  constructor overloads, namespaces and the trait keys/values they produce
  (`Category = Bug`, `Bug = 88`, ...) are effectively public contract. Renaming
  or changing any of them is a breaking change; call it out in the PR.
- **v2 discoverers read attribute properties by name.** For example
  `BugDiscoverer` calls `GetNamedArgument<string>("BugId")`. Renaming a
  property on a v2 attribute silently drops the trait. Change both together.
- **Don't rename the v2 assembly or root namespace.** `NamespaceUtil.Namespace`
  (`"Tanzy.Xunit"`) is passed to `[TraitDiscoverer]` as the assembly name.
- **Keep the workflow file name `release.yml`.** The nuget.org Trusted
  Publishing policy is tied to it.
- **Don't add SonarCloud** back to any workflow; it's no longer available.
- **Pin third-party GitHub Actions to a full commit SHA** with a version
  comment, as the existing workflows do (`actions/*` are on major tags).
- **Don't add secrets or API keys.** Publishing uses NuGet Trusted Publishing
  (OIDC); see [docs/release.md](docs/release.md).

## Code conventions

- C# with 4-space indentation. Newer files use file-scoped namespaces; some
  older v2 files use block namespaces. Match the file you're editing, and
  don't reformat untouched code.
- Public types and members get XML doc comments (`/// <summary>`).
- Test names: v2 tests use `Given..._When..._Then...`; v3 tests use
  descriptive sentence-style names (`BugWithNumberReturnsBugAndCategoryTraits`).
  Follow the style of the file you're adding to.
- Tests compare traits as sorted `"Key = Value"` strings; reuse that pattern.
- `DummyTests/` folders hold sample test classes decorated with the attributes.
  The v2 tests read their traits through xUnit's `TraitHelper`; they also run
  as ordinary (trivially passing) tests.

## Pull requests and releases

- Branch from `main` and open a PR to `main`. CI (`ci.yml`) builds, tests and
  packs every PR; CodeQL also runs.
- Keep PRs focused on one change; don't fold unrelated work into an open PR.
- `actions/labeler` adds `test`, `categories` and `workflow` labels
  automatically. Release notes are grouped by the `feature`/`enhancement`,
  `fix`/`bugfix`/`bug`, `chore` and `workflow` labels, so add the right one.
- Merging to `main` updates a **draft** GitHub release (docs-only merges are
  skipped, see `paths-ignore` in `ci.yml`). Publishing that draft
  (a maintainer action) triggers `release.yml`, which pushes both packages to
  nuget.org. Agents should never publish releases or push packages. Details in
  [docs/release.md](docs/release.md).

## Further reading

- [docs/architecture.md](docs/architecture.md): how the v2 and v3 attributes
  work, and the checklist for adding or changing one.
- [docs/release.md](docs/release.md): CI, versioning, and the release flow.
- [README.md](README.md): user-facing usage docs (shipped inside the packages).
