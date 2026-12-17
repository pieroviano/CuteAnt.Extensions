# Net4x.Extensions.Configuration.Library

The key-value configuration implementation: `ConfigurationBuilder`, the base class for providers, and the in-memory and chained providers. A port of `Microsoft.Extensions.Configuration`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Library" Version="2.5.0.*" />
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
        IConfiguration configuration = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string>
            {
                { "Server:Host", "localhost" },
                { "Server:Port", "8080" }
            })
            .Build();

        Console.WriteLine(configuration["Server:Host"]); // localhost

        IConfigurationSection server = configuration.GetSection("Server");
        Console.WriteLine(server["Port"]); // 8080
    }
}
```

## Notes

- When several providers define the same key, the one added last wins.
- Keys are case-insensitive.
- To write a provider, derive from `ConfigurationProvider` and implement `IConfigurationSource`.

## Related packages

- `Net4x.Extensions.Configuration.Json`: JSON files
- `Net4x.Extensions.Configuration.Xml`: XML files
- `Net4x.Extensions.Configuration.Ini`: INI files
- `Net4x.Extensions.Configuration.EnvironmentVariables`: environment variables
- `Net4x.Extensions.Configuration.CommandLine`: command-line arguments
- `Net4x.Extensions.Configuration.Binder`: binding to objects

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
