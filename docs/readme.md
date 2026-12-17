# CuteAnt.Extensions

Ports of the `Microsoft.Extensions.*` libraries, and of a few `System.*` and ASP.NET Core ones, to
older versions of the .NET Framework: most packages target **.NET Framework 2.0 to 4.5.1**.

This is a fork of [cuteant/CuteAnt.Extensions](https://github.com/cuteant/CuteAnt.Extensions). Its
packages are published under the `Net4x.*` prefix. Types in the `Microsoft.Extensions.*` packages
keep their original namespaces, so the usual `using` directives still apply.

## Usage

Reference the packages you need:

```xml
<ItemGroup>
  <PackageReference Include="Net4x.Extensions.Configuration.Library" Version="2.5.0.*" />
  <PackageReference Include="Net4x.Extensions.DependencyInjection.Library" Version="2.5.0.*" />
</ItemGroup>
```

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

public interface IGreeter { string Greet(); }

public class Greeter : IGreeter
{
    private readonly IConfiguration _configuration;
    public Greeter(IConfiguration configuration) { _configuration = configuration; }
    public string Greet() { return "Hello, " + _configuration["Greeting:Name"]; }
}

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string> { { "Greeting:Name", "world" } })
            .Build();

        var services = new ServiceCollection();
        services.AddSingleton<IConfiguration>(configuration);
        services.AddSingleton<IGreeter, Greeter>();

        using (var provider = services.BuildServiceProvider())
        {
            Console.WriteLine(provider.GetRequiredService<IGreeter>().Greet()); // Hello, world
        }
    }
}
```

## Packages

Unless noted otherwise, packages target `net20`, `net30`, `net35`, `net40`, `net45` and `net451`.

Four package names end in `.Library`: Configuration, DependencyInjection, Logging and Options.

| Package | Description |
| --- | --- |
| **Caching** | |
| `Net4x.Extensions.Caching.Abstractions` | In-memory and distributed cache abstractions |
| `Net4x.Extensions.Caching.Memory` | In-memory cache (`IMemoryCache`) |
| **Configuration** | |
| `Net4x.Extensions.Configuration.Abstractions` | Key-value configuration abstractions |
| `Net4x.Extensions.Configuration.Library` | Configuration implementation and in-memory provider |
| `Net4x.Extensions.Configuration.Binder` | Binds objects to configuration values |
| `Net4x.Extensions.Configuration.CommandLine` | Command-line provider |
| `Net4x.Extensions.Configuration.EnvironmentVariables` | Environment variable provider |
| `Net4x.Extensions.Configuration.FileExtensions` | Shared support for file-based providers |
| `Net4x.Extensions.Configuration.Ini` | INI provider |
| `Net4x.Extensions.Configuration.Json` | JSON provider |
| `Net4x.Extensions.Configuration.Xml` | XML provider |
| **Dependency injection** | |
| `Net4x.Extensions.DependencyInjection.Abstractions` | Dependency injection abstractions |
| `Net4x.Extensions.DependencyInjection.Library` | Default container (see [known limitations](#known-limitations)) |
| **File system** | |
| `Net4x.Extensions.FileProviders.Abstractions` | File and directory abstractions |
| `Net4x.Extensions.FileProviders.Composite` | Combines several file providers |
| `Net4x.Extensions.FileProviders.Embedded` | Files in embedded resources |
| `Net4x.Extensions.FileProviders.Physical` | Files on disk |
| `Net4x.Extensions.FileSystemGlobbing` | Finds files matching a pattern |
| **Logging** | |
| `Net4x.Extensions.Logging.Abstractions` | Logging abstractions |
| `Net4x.Extensions.Logging.Library` | Default logging infrastructure |
| **Options** | |
| `Net4x.Extensions.Options.Library` | Strongly typed settings |
| `Net4x.Extensions.Options.ConfigurationExtensions` | Configuration support for options |
| `Net4x.Extensions.Options.DataAnnotations` | DataAnnotations support for options |
| **Other** | |
| `Net4x.AspNetCore.JsonPatch` | JSON Patch support |
| `Net4x.Extensions.ObjectPool` | Simple object pool |
| `Net4x.Extensions.Primitives` | Primitives shared by the other packages |
| **`System.*` ports** | |
| `Net4x.Buffers` | Array pooling (`net20`–`net40`) |
| `Net4x.Collections.Immutable` | Immutable collections (`net20`–`net40`) |
| `Net4x.Reflection.Metadata` | Low-level ECMA-335 metadata reader and writer (`net40`) |
| `Net4x.Security.Claims` | Claims-based identity (`net35`, `net40`) |
| `Net4x.Text.Encodings.Web` | HTML, JavaScript and URL encoding (`net40`) |
| `Net4x.Text.RegularExpressions` | Regular expression engine (`net20`–`net40`) |

## Building

You need Windows and MSBuild (Visual Studio or its Build Tools). Some shared sources live in a Git
submodule, so clone recursively:

```bat
git clone --recurse-submodules https://github.com/pieroviano/CuteAnt.Extensions.git
cd CuteAnt.Extensions
```

In an existing clone, run `git submodule update --init` instead. Then, from a Developer Command Prompt:

```bat
MSBuild.exe Net4x.Extensions.sln -t:restore -p:Configuration=Release
MSBuild.exe Net4x.Extensions.sln -m -p:Configuration=Release
```

The build writes the NuGet packages to `Packages/`, which `NuGet.Config` also registers as a local
package source. Versions have the form `2.5.0.<yyDDD>`, where `yyDDD` is the year and day of the build.

> [!WARNING]
> `Build.bat` is a maintainer script. After building, it stages **every** change in the working tree,
> commits it and **pushes**. It also overwrites `System.Buffers.dll` files in your NuGet cache with
> empty ones. Use the commands above for a local build.

`clean.cmd` deletes every `bin` and `obj` folder below the current directory.

## Repository layout

| Path | Contents |
| --- | --- |
| `src/` | Library projects, one per package |
| `test/` | xUnit test projects and a dependency injection benchmark |
| `CuteAnt.Extensions.Common/` | Submodule with shared source projects |
| `shared/` | Source files shared within this repository |
| `build/` | Dependency versions, common assembly info and the signing key |
| `Directory.Build.props`, `Directory.NuGet.props` | Common build settings and package versions |

## Known limitations

- **Dependency injection on .NET Framework 2.0, 3.0 and 3.5:** in packages up to `2.5.0.26309`,
  `BuildServiceProvider()` throws `NotSupportedException` and singleton factory registrations don't
  work. Both are fixed in the source; use a later build.
- **Tests:** `Net4x.Extensions.WithTests.sln` and several test projects still reference library
  projects by their old names, so they need updating before the full test suite can be built.

## License

The repository is under the [MIT License](LICENSE). The NuGet packages declare `Apache-2.0`, the
license named in the headers of source files that come from the .NET Foundation.
