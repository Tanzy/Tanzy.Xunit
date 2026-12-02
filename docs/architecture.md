# Architecture

Tanzy.Xunit provides trait attributes for xUnit. A trait is a key/value pair
attached to a test, which test runners use for filtering (for example
`dotnet test --filter "Category=Bug"`). Every attribute in this repository
produces one or two traits.

## Attributes and the traits they produce

| Attribute | Applies to | Traits produced |
| --- | --- | --- |
| `[Category("X")]` | class, method | `Category = X` (nothing if `X` is empty or whitespace) |
| `[Bug]` | method | `Category = Bug` |
| `[Bug(88)]` / `[Bug("Name")]` | method | `Category = Bug`, `Bug = 88` / `Bug = Name` |
| `[UserStory]` | method | `Category = UserStory` |
| `[UserStory(33)]` / `[UserStory("Name")]` | method | `Category = UserStory`, `UserStory = 33` / `UserStory = Name` |
| `[Task]` | method | `Category = Task` |
| `[Task(33)]` / `[Task("Name")]` | method | `Category = Task`, `Task = 33` / `Task = Name` |
| `[UnitTests]` | class | `Category = Unit` |
| `[IntegrationTests]` | class | `Category = Integration` |
| `[SystemTests]` | class | `Category = System` |

All attributes allow multiple instances (`AllowMultiple = true`). Numeric ids
are stored as strings (`bug.ToString()`). The id trait is only emitted when the
id is not null or whitespace.

These keys and values are the package's public contract: users filter on them.

## xUnit v2: `src/Tanzy.Xunit`

xUnit v2 discovers traits through a separate discoverer class, so each
attribute is a pair of files:

- `<Name>Attribute.cs` implements `Xunit.Sdk.ITraitAttribute` (a marker
  interface) and is decorated with
  `[TraitDiscoverer(<Name>Discoverer.FullyQualifiedName, NamespaceUtil.Namespace)]`.
  It stores its argument in a public property (for example `BugId`).
- `<Name>Discoverer.cs` implements `Xunit.Sdk.ITraitDiscoverer`. Its
  `GetTraits(IAttributeInfo)` reads the attribute's property **by name** with
  `GetNamedArgument<string>("BugId")` and yields the traits.
- `FullyQualifiedName` is built from `NamespaceUtil.Namespace` (`"Tanzy.Xunit"`)
  plus `"Categories"` plus the class name, and `NamespaceUtil.Namespace` is also
  the assembly name xUnit loads the discoverer from.

Consequences:

- Renaming an attribute property breaks its discoverer at run time, not at
  compile time. Update the string in the discoverer in the same change.
- Renaming the assembly, the root namespace, or moving discoverers out of the
  `Categories` namespace breaks discovery.

Tests (`Tests/Tanzy.Xunit.Tests/CategoryTest.cs`) take a method or class from
`DummyTests/` via reflection and call xUnit's `TraitHelper.GetTraits(...)`,
which runs the real discovery path.

## xUnit v3: `src/Tanzy.Xunit.v3`

xUnit v3 dropped discoverers for traits. Each attribute implements
`Xunit.v3.ITraitAttribute` and returns its own traits from
`IReadOnlyCollection<KeyValuePair<string, string>> GetTraits()`. There is one
file per attribute and no `NamespaceUtil`.

Tests (`Tests/Tanzy.Xunit.v3.Tests/CategoryAttributeTests.cs`) construct the
attribute directly and assert on `GetTraits()`. The `DummyTests/` folder holds
sample usages that also run as normal tests.

The v3 test project is an executable using Microsoft.Testing.Platform
(`OutputType` `Exe`, `UseMicrosoftTestingPlatformRunner`), so run it with
`dotnet run --project ...`, not `dotnet test`.

## Target frameworks

| Project | Target | Why |
| --- | --- | --- |
| `src/Tanzy.Xunit` | `netstandard2.0` | Widest consumer compatibility |
| `src/Tanzy.Xunit.v3` | `netstandard2.0` | Widest consumer compatibility |
| `Tests/*` | `net11.0` | Latest .NET; CI uses the matching SDK |

Both package projects pack the repository `README.md` as the package readme,
so README edits appear on nuget.org with the next release.

## Adding or changing an attribute

1. **v2:** add `src/Tanzy.Xunit/Categories/<Name>Attribute.cs` and
   `<Name>Discoverer.cs`, following `BugAttribute`/`BugDiscoverer` (with an id)
   or `UnitTestsAttribute`/`UnitTestsDiscoverer` (without). Make sure the
   property name string in the discoverer matches the attribute property.
2. **v3:** add `src/Tanzy.Xunit.v3/Categories/<Name>Attribute.cs`, following
   the v3 `BugAttribute` or `UnitTestsAttribute`. Produce exactly the same
   traits as the v2 version.
3. **Tests:** add a sample to `DummyTests/` in both test projects, a v2 test in
   `CategoryTest.cs` and a v3 test in `CategoryAttributeTests.cs`.
4. **Docs:** add the usage to `README.md` and the trait table above.
5. **Build and run both test projects** (see [AGENTS.md](../AGENTS.md#build-and-test)).
6. Label the PR `feature` (or `enhancement`) so it lands in the right section of
   the release notes.

If you change an existing attribute's name, constructor, `AttributeUsage`, or
the traits it emits, treat it as a breaking change and say so in the PR.
