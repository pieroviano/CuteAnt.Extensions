# Net4x.Extensions.Configuration.Binder

Binds configuration values to objects and converts single values to .NET types. A port of `Microsoft.Extensions.Configuration.Binder`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Binder" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Extensions.Configuration;

public class ServerSettings
{
    public string Host { get; set; }
    public int Port { get; set; }
    public List<string> Tags { get; set; }
}

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string>
            {
                { "Server:Host", "localhost" },
                { "Server:Port", "8080" },
                { "Server:Tags:0", "web" },
                { "Server:Tags:1", "test" }
            })
            .Build();

        ServerSettings settings = configuration.GetSection("Server").Get<ServerSettings>();
        Console.WriteLine(settings.Host + ":" + settings.Port); // localhost:8080
        Console.WriteLine(settings.Tags.Count); // 2

        int timeout = configuration.GetValue<int>("Server:Timeout", 30);
        Console.WriteLine(timeout); // 30
    }
}
```

Use `configuration.Bind(instance)` to fill an object that already exists.

## Notes

- **Known issue in `2.5.0.26351`:** on `net20`, `net30` and `net35`, binding to a class with `Get<T>()` or `Bind` throws `NullReferenceException`. `GetValue<T>`, lists, arrays and dictionaries work.
- Only public properties are bound by default. Set `BinderOptions.BindNonPublicProperties` to include non-public ones.
- A value that can't be converted to the target type throws `InvalidOperationException`.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Options.ConfigurationExtensions`: binds configuration to options

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
