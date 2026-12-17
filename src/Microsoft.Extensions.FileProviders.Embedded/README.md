# Net4x.Extensions.FileProviders.Embedded

`EmbeddedFileProvider`, which reads files embedded in an assembly as resources. A port of `Microsoft.Extensions.FileProviders.Embedded`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.FileProviders.Embedded" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Embed the files in the project:

```xml
<ItemGroup>
  <EmbeddedResource Include="Templates\welcome.txt" />
</ItemGroup>
```

Then read them by path. The second constructor argument is the project's root namespace:

```csharp
using System;
using System.IO;
using System.Reflection;
using Microsoft.Extensions.FileProviders;

public static class Program
{
    public static void Main()
    {
        var files = new EmbeddedFileProvider(Assembly.GetExecutingAssembly(), "MyApp");

        IFileInfo file = files.GetFileInfo("Templates/welcome.txt");
        using (var reader = new StreamReader(file.CreateReadStream()))
            Console.WriteLine(reader.ReadToEnd());
    }
}
```

## Notes

- Without the second argument, the base namespace is the assembly name.
- Resource names are flat: `Templates/welcome.txt` is looked up as `Templates.welcome.txt`. Only the root directory can be listed.
- Resource names are case-sensitive.
- `Watch` never signals a change, because embedded files can't change.

## Related packages

- `Net4x.Extensions.FileProviders.Abstractions`: the interfaces
- `Net4x.Extensions.FileProviders.Composite`: combines providers

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
