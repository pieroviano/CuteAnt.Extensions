# Net4x.Extensions.Options.ConfigurationExtensions

Binds options classes to configuration and updates them when the configuration reloads. A port of `Microsoft.Extensions.Options.ConfigurationExtensions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Options.ConfigurationExtensions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

This example also needs `Net4x.Extensions.DependencyInjection.Library`.

```csharp
using System;
using System.Collections.Generic;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;

public class MailOptions
{
    public string Host { get; set; }
    public int Port { get; set; }
}

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddInMemoryCollection(new Dictionary<string, string>
            {
                { "Mail:Host", "localhost" },
                { "Mail:Port", "25" }
            })
            .Build();

        var services = new ServiceCollection();
        services.Configure<MailOptions>(configuration.GetSection("Mail"));

        using (var provider = services.BuildServiceProvider())
        {
            MailOptions options = provider.GetRequiredService<IOptions<MailOptions>>().Value;
            Console.WriteLine(options.Host + ":" + options.Port); // localhost:25
        }
    }
}
```

With the options builder, use `services.AddOptions<MailOptions>().Bind(configuration.GetSection("Mail"))`.

## Notes

- **Known issue in `2.5.0.26351`:** on `net20`, `net30` and `net35`, creating the options throws `NullReferenceException`, because the binder can't bind to classes there. Set each property yourself instead: `services.Configure<MailOptions>(o => o.Host = configuration["Mail:Host"])`.
- To see values from reloaded configuration, inject `IOptionsSnapshot<T>` or `IOptionsMonitor<T>`. `IOptions<T>` keeps its first value.

## Related packages

- `Net4x.Extensions.Options.Library`: the options implementation
- `Net4x.Extensions.Configuration.Binder`: the binding rules
- `Net4x.Extensions.Configuration.Json`: settings in JSON files

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
