# Net4x.Extensions.FileProviders.Physical

`PhysicalFileProvider`, which reads and watches files below a directory on disk. A port of `Microsoft.Extensions.FileProviders.Physical`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.FileProviders.Physical" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.IO;
using Microsoft.Extensions.FileProviders;
using Microsoft.Extensions.Primitives;

public static class Program
{
    public static void Main()
    {
        string root = AppDomain.CurrentDomain.BaseDirectory;
        File.WriteAllText(Path.Combine(root, "notes.txt"), "Hello");

        using (var files = new PhysicalFileProvider(root))
        {
            IFileInfo file = files.GetFileInfo("notes.txt");
            Console.WriteLine(file.Exists); // True
            Console.WriteLine(file.Length); // 5

            // Calls back each time a .txt file changes, until disposed
            using (ChangeToken.OnChange(
                () => files.Watch("**/*.txt"),
                () => Console.WriteLine("Changed")))
            {
                // ...
            }
        }
    }
}
```

## Notes

- The root must be an absolute path to an existing directory. Paths outside it are reported as not found.
- Hidden files, system files and files whose name starts with a dot are excluded by default. Pass `ExclusionFilters` to change this.
- On network shares and other places where file system events are unreliable, set the `DOTNET_USE_POLLING_FILE_WATCHER` environment variable to `1` to poll for changes instead.
- Dispose the provider to stop watching.

## Related packages

- `Net4x.Extensions.FileProviders.Abstractions`: the interfaces
- `Net4x.Extensions.FileSystemGlobbing`: the pattern matching used by `Watch`

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
