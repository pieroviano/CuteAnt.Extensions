# Net4x.Extensions.Options.Library

Strongly typed settings through `IOptions<T>`, `IOptionsSnapshot<T>` and `IOptionsMonitor<T>`, with named options and validation. A port of `Microsoft.Extensions.Options`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Options.Library" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

This example also needs `Net4x.Extensions.DependencyInjection.Library`.

```csharp
using System;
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
        var services = new ServiceCollection();
        services.AddOptions<MailOptions>()
            .Configure(o => { o.Host = "localhost"; o.Port = 25; })
            .Validate(o => o.Port > 0, "Port must be positive.");

        using (var provider = services.BuildServiceProvider())
        {
            MailOptions options = provider.GetRequiredService<IOptions<MailOptions>>().Value;
            Console.WriteLine(options.Host + ":" + options.Port); // localhost:25
        }
    }
}
```

| Interface | Lifetime | Use it when |
| --- | --- | --- |
| `IOptions<T>` | Singleton | Settings don't change while the application runs |
| `IOptionsSnapshot<T>` | Scoped | Each scope should see current settings |
| `IOptionsMonitor<T>` | Singleton | You need current settings at any time, or change notifications |

## Notes

- Options classes need a public parameterless constructor.
- Validation runs when the options are first created, not at startup. A failure throws `OptionsValidationException`.

## Related packages

- `Net4x.Extensions.Options.ConfigurationExtensions`: binds options to configuration
- `Net4x.Extensions.Options.DataAnnotations`: validates options with attributes

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
