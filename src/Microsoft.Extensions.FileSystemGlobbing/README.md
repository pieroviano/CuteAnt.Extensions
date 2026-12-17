# Net4x.Extensions.FileSystemGlobbing

`Matcher`, which finds files using glob patterns such as `**/*.cs`. A port of `Microsoft.Extensions.FileSystemGlobbing`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.FileSystemGlobbing" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.IO;
using Microsoft.Extensions.FileSystemGlobbing;

public static class Program
{
    public static void Main()
    {
        string root = Path.Combine(AppDomain.CurrentDomain.BaseDirectory, "sample");
        Directory.CreateDirectory(Path.Combine(root, "src"));
        Directory.CreateDirectory(Path.Combine(root, "obj"));
        File.WriteAllText(Path.Combine(root, "src/app.cs"), "");
        File.WriteAllText(Path.Combine(root, "obj/temp.cs"), "");

        var matcher = new Matcher();
        matcher.AddInclude("**/*.cs");
        matcher.AddExclude("obj/**");

        foreach (string path in matcher.GetResultsInFullPath(root))
            Console.WriteLine(Path.GetFileName(path)); // app.cs
    }
}
```

| Pattern | Matches |
| --- | --- |
| `*.txt` | `.txt` files in the root directory |
| `**/*.txt` | `.txt` files at any depth |
| `docs/` or `docs/**` | Everything below `docs` |
| `../shared/*.txt` | `.txt` files in a sibling directory |

## Notes

- Matching ignores case by default. Pass a `StringComparison` to the constructor to change this.
- The `Match` extension methods test a list of paths without accessing the disk.

## Related packages

- `Net4x.Extensions.FileProviders.Physical`: reads and watches files

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
