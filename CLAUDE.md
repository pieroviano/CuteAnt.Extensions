# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Ports of `Microsoft.Extensions.*` (2.x era), plus a few `System.*` and ASP.NET Core libraries, to old .NET Framework versions. Each project in `src/` produces one NuGet package with the `Net4x.*` prefix. Most target `net20;net30;net35;net40;net45;net451`; the `System.*` ports and `CuteAnt.Text.RegularExpressions` target subsets of `net20`–`net40`.

## Build

Requires Windows and MSBuild (Visual Studio or Build Tools). The `CuteAnt.Extensions.Common` submodule must be present (`git submodule update --init`), because several projects import shared sources from it.

```bat
:: Everything, from a Developer Command Prompt
MSBuild.exe Net4x.Extensions.sln -t:restore -p:Configuration=Release
MSBuild.exe Net4x.Extensions.sln -m -p:Configuration=Release

:: One project, one framework
dotnet build src/Microsoft.Extensions.Primitives/Microsoft.Extensions.Primitives.csproj -c Release -f net40
```

Builds have side effects outside `bin`/`obj`:

- Every library build also packs (`GeneratePackageOnBuild`) into `Packages/`, which `NuGet.Config` registers as a local feed. `Packages` may be a link to a folder shared with other repositories.
- The `Net4x.CleanCache` package, referenced from `Directory.Build.props`, deletes older versions of the package from `Packages/` and the package's folder from the user's NuGet cache. Set the `DontCleanCache=true` environment variable or MSBuild property to prevent this.

There is no separate lint step.

## Tests

Test projects are in `test/` and use xUnit. `Net4x.Extensions.WithTests.sln` is out of date (it references projects that were renamed), so run test projects individually:

```bat
dotnet test test/Microsoft.Extensions.ObjectPool.Test/Microsoft.Extensions.ObjectPool.Test.csproj
dotnet test test/Microsoft.Extensions.ObjectPool.Test/Microsoft.Extensions.ObjectPool.Test.csproj --filter "FullyQualifiedName~DefaultObjectPoolTest"
```

Check the output for a pass count: exit code 0 alone doesn't mean tests ran.

- **Working with `dotnet test`:** `CuteAnt.Text.RegularExpressions.Tests`, `Microsoft.AspNetCore.JsonPatch.Test`, `Microsoft.Extensions.ObjectPool.Test`.
- **Exit 0 but report no results:** `FS.*.Tests`, `System.Buffers.Tests`, `Microsoft.Extensions.DependencyInjection.Specification.Tests` and its `.Net40` variant.
- **Don't compile:** `Config.Json.Test`, `Microsoft.Extensions.Primitives.Tests`, `System.Collections.Immutable.Tests`, `System.Reflection.Metadata.Tests`.
- **Reference missing project files:** the other `Config.*` projects, `Microsoft.Extensions.Caching.Memory.Tests`, `Microsoft.Extensions.DependencyInjection.Tests` (and `.Net40`, `.Performance`), `Microsoft.Extensions.Options.Test`, `System.Text.Encodings.Web.Tests`. They point to old names such as `src/Config.Json` or `Microsoft.Extensions.DependencyInjection.csproj`.

The tests target `net45`, `net471` or `netcoreapp2.2`, so they never exercise the `net20`–`net40` code paths. Check changes to those paths separately, for example with a small console program that targets `net35` and references the build output.

## Architecture

### Naming

Four names differ between folder, project and package. The project files and packages of Configuration, DependencyInjection, Logging and Options end in `.Library`: for example, `src/Microsoft.Extensions.Options/Microsoft.Extensions.Options.Library.csproj` produces `Net4x.Extensions.Options.Library`. The `System.Text.Encodings.Web` project file is `Net4x.Text.Encodings.Web.csproj`.

Namespaces follow the original libraries, with two exceptions: the regex port uses `CuteAnt.Text.RegularExpressions`, and the claims port uses `System.Text.Claims` (its `GenericIdentity` and `GenericPrincipal` are in `CuteAnt.Security.Principal`).

### Supporting old frameworks

- Framework differences are handled with `#if NET40 || NET35 || NET30 || NET20` blocks, and by `Net35/` folders that hold replacements for types missing from the framework.
- APIs missing from old frameworks (LINQ, `Func`/`Action`, `Task`, `TypeInfo`, `ValueTuple`) come from bridge packages: `Net20.LinqBridge`, `Net20.TypeInfo`, `Net4x.AsyncBridge`, `Net4x.MinimalLinq` and others. Several define the same types, so some references use `Aliases` to avoid ambiguity.
- Dependency injection uses only the reflection-based runtime engine on `net20`–`net35`; the compiled engines are excluded there.

### Shared source

Code is shared as source through `.projitems` imports, not as assemblies. The shared projects are in the `CuteAnt.Extensions.Common` submodule and `src/CuteAnt.Extensions.ActivatorUtilities.Sources`. A change to one affects every package that imports it, and changes in the submodule belong to a separate repository.

### Versions and build properties

- `Directory.NuGet.props` holds the package version (`Net4xExtensionsVersion`) and the bridge package versions. `build/dependencies.props` holds other dependency versions and is imported later, so it wins when both define a property, such as `NewtonsoftJsonVersion`.
- Package versions are `<Net4xExtensionsVersion>.<yyDDD>`, where `yyDDD` is the year and day of the build. Two builds on the same day have the same version.
- Bridge packages are referenced with a floating last component (`VersionBuildSuffix` is `*`), so a restore can pick up newer builds.
- Assemblies are strong-named with `build/StrongKey.snk`.

### Package READMEs

Each `src/*/README.md` is packed into its NuGet package and shown on the package page. Update it when the public behavior changes.

## Known bugs

Remove the matching notes from the package READMEs when you fix these:

- **`System.Collections.Immutable`:** `ImmutableList<T>.Add`, `ImmutableStack<T>.Empty` and other members throw `NullReferenceException`. The failing members are those with `Contract.Ensures(Contract.Result<...>().<member>)` lines, which appear to run at run time.
- **`Configuration.Binder` on `net20`–`net35`:** binding to a class throws `NullReferenceException` in `TypeInfo.DeclaredProperties`, called from `ConfigurationBinder.GetAllProperties`. This also breaks `Options.ConfigurationExtensions`.
