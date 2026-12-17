# Net4x.Extensions.FileProviders.Composite

`CompositeFileProvider`, which presents several file providers as one. A port of `Microsoft.Extensions.FileProviders.Composite`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.FileProviders.Composite" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

This example overlays a directory of customized files on the default ones. It also needs `Net4x.Extensions.FileProviders.Physical`.

```csharp
using System;
using System.IO;
using Microsoft.Extensions.FileProviders;

public static class Program
{
    public static void Main()
    {
        string root = AppDomain.CurrentDomain.BaseDirectory;
        string custom = Directory.CreateDirectory(Path.Combine(root, "custom")).FullName;
        string defaults = Directory.CreateDirectory(Path.Combine(root, "defaults")).FullName;
        File.WriteAllText(Path.Combine(custom, "a.txt"), "custom a");
        File.WriteAllText(Path.Combine(defaults, "a.txt"), "default a");
        File.WriteAllText(Path.Combine(defaults, "b.txt"), "default b");

        using (var customFiles = new PhysicalFileProvider(custom))
        using (var defaultFiles = new PhysicalFileProvider(defaults))
        {
            IFileProvider files = new CompositeFileProvider(customFiles, defaultFiles);

            Console.WriteLine(File.ReadAllText(files.GetFileInfo("a.txt").PhysicalPath)); // custom a
            Console.WriteLine(File.ReadAllText(files.GetFileInfo("b.txt").PhysicalPath)); // default b
        }
    }
}
```

## Notes

- Providers are searched in order, and the first one that has the file wins.
- Directory listings merge the contents of all providers.
- The composite doesn't dispose the providers you pass to it.

## Related packages

- `Net4x.Extensions.FileProviders.Physical`: files on disk
- `Net4x.Extensions.FileProviders.Embedded`: embedded resources

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
