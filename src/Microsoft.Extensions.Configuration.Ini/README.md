# Net4x.Extensions.Configuration.Ini

Configuration provider that reads INI files. A port of `Microsoft.Extensions.Configuration.Ini`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Ini" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Given this `settings.ini`, copied to the output directory:

```ini
; Comments start with ;, # or /
[Server]
Host = localhost
Greeting = "Hello, world"
```

```csharp
using System;
using Microsoft.Extensions.Configuration;

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddIniFile("settings.ini", optional: false, reloadOnChange: true)
            .Build();

        Console.WriteLine(configuration["Server:Host"]);     // localhost
        Console.WriteLine(configuration["Server:Greeting"]); // Hello, world
    }
}
```

## Notes

- Section names prefix the keys below them. A section such as `[Server:Limits]` creates a deeper level.
- Double quotes around a value are removed.
- Relative paths start from the application's base directory. Call `SetBasePath` to change it.
- A missing file throws `FileNotFoundException` unless you pass `optional: true`.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Configuration.Binder`: binding to objects

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
