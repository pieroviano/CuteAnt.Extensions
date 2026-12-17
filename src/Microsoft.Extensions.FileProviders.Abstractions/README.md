# Net4x.Extensions.FileProviders.Abstractions

File provider abstractions: `IFileProvider`, `IFileInfo` and `IDirectoryContents`, for reading files without depending on where they're stored. A port of `Microsoft.Extensions.FileProviders.Abstractions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.FileProviders.Abstractions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System.IO;
using Microsoft.Extensions.FileProviders;

public class TemplateLoader
{
    private readonly IFileProvider _files;
    public TemplateLoader(IFileProvider files) { _files = files; }

    public string Load(string path)
    {
        IFileInfo file = _files.GetFileInfo(path);
        if (!file.Exists)
            throw new FileNotFoundException("Template not found.", path);

        using (var reader = new StreamReader(file.CreateReadStream()))
            return reader.ReadToEnd();
    }
}
```

## Notes

- `GetFileInfo` doesn't return `null` for a missing file. Check `Exists`.
- `NullFileProvider` is an empty provider, useful as a default or in tests.

## Related packages

- `Net4x.Extensions.FileProviders.Physical`: files on disk
- `Net4x.Extensions.FileProviders.Embedded`: embedded resources
- `Net4x.Extensions.FileProviders.Composite`: combines providers

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
