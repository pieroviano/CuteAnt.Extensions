# Net4x.Extensions.Configuration.FileExtensions

Shared support for file-based configuration providers: the base path, the file provider, reload on change and load error handling. A port of `Microsoft.Extensions.Configuration.FileExtensions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.FileExtensions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

The JSON, XML and INI providers already depend on this package. Reference it directly to write your own file-based provider:

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using Microsoft.Extensions.Configuration;

// Reads "key value" lines
public class TextConfigurationSource : FileConfigurationSource
{
    public override IConfigurationProvider Build(IConfigurationBuilder builder)
    {
        EnsureDefaults(builder);
        return new TextConfigurationProvider(this);
    }
}

public class TextConfigurationProvider : FileConfigurationProvider
{
    public TextConfigurationProvider(TextConfigurationSource source) : base(source) { }

    public override void Load(Stream stream)
    {
        var data = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
        using (var reader = new StreamReader(stream))
        {
            string line;
            while ((line = reader.ReadLine()) != null)
            {
                int space = line.IndexOf(' ');
                if (space > 0)
                    data[line.Substring(0, space)] = line.Substring(space + 1);
            }
        }
        Data = data;
    }
}

public static class Program
{
    public static void Main()
    {
        string directory = AppDomain.CurrentDomain.BaseDirectory;
        File.WriteAllText(Path.Combine(directory, "settings.txt"), "Server:Host localhost");

        IConfiguration configuration = new ConfigurationBuilder()
            .SetBasePath(directory)
            .Add(new TextConfigurationSource { Path = "settings.txt" })
            .Build();

        Console.WriteLine(configuration["Server:Host"]); // localhost
    }
}
```

## Notes

- `SetBasePath` sets the directory for relative paths. The default is the application's base directory, not the current directory.
- `SetFileLoadExceptionHandler` lets you handle load errors; set `context.Ignore = true` to continue.

## Related packages

- `Net4x.Extensions.Configuration.Json`: JSON files
- `Net4x.Extensions.Configuration.Xml`: XML files
- `Net4x.Extensions.Configuration.Ini`: INI files
- `Net4x.Extensions.FileProviders.Physical`: the default file provider

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
