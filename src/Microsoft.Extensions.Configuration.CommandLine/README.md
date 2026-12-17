# Net4x.Extensions.Configuration.CommandLine

Configuration provider that reads command-line arguments. A port of `Microsoft.Extensions.Configuration.CommandLine`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.CommandLine" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Extensions.Configuration;

public static class Program
{
    public static void Main()
    {
        // Normally the args parameter of Main
        string[] args = { "--Server:Host=localhost", "/Server:Port", "8080", "-v", "debug" };

        var switchMappings = new Dictionary<string, string> { { "-v", "Logging:Level" } };

        IConfiguration configuration = new ConfigurationBuilder()
            .AddCommandLine(args, switchMappings)
            .Build();

        Console.WriteLine(configuration["Server:Host"]);   // localhost
        Console.WriteLine(configuration["Server:Port"]);   // 8080
        Console.WriteLine(configuration["Logging:Level"]); // debug
    }
}
```

Accepted forms are `key=value`, `--key=value`, `--key value`, `/key=value` and `/key value`.

## Notes

- Switches with a single dash need a mapping. Without one, `-v debug` is ignored and `-v=debug` throws `FormatException`.
- Switch mapping keys must start with `-` or `--`.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Configuration.EnvironmentVariables`: environment variables

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
