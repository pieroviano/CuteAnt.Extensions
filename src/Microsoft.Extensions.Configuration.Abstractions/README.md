# Net4x.Extensions.Configuration.Abstractions

Abstractions for key-value configuration: `IConfiguration`, `IConfigurationSection`, `IConfigurationBuilder`, and the interfaces that configuration providers implement. A port of `Microsoft.Extensions.Configuration.Abstractions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Abstractions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Reference this package from libraries that read configuration or implement a provider.

```csharp
using Microsoft.Extensions.Configuration;

public class Database
{
    private readonly string _connectionString;

    public Database(IConfiguration configuration)
    {
        // Reads the "ConnectionStrings:Default" key
        _connectionString = configuration.GetConnectionString("Default");

        IConfigurationSection retry = configuration.GetSection("Database:Retry");
        if (retry.Exists())
            MaxAttempts = int.Parse(retry["MaxAttempts"]);
    }

    public int MaxAttempts { get; private set; }
}
```

## Notes

- Keys are hierarchical and use `:` as the separator (`ConfigurationPath.KeyDelimiter`).
- `GetSection` never returns `null`. Use `Exists()` to check whether a section has a value or children.

## Related packages

- `Net4x.Extensions.Configuration.Library`: `ConfigurationBuilder` and the in-memory provider
- `Net4x.Extensions.Configuration.Binder`: typed access to values

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
