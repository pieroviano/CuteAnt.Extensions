# Net4x.Extensions.Options.DataAnnotations

Validates options classes with `System.ComponentModel.DataAnnotations` attributes. A port of `Microsoft.Extensions.Options.DataAnnotations`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Options.DataAnnotations" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

This example also needs `Net4x.Extensions.DependencyInjection.Library` and, on `net35` and later, a reference to the framework's `System.ComponentModel.DataAnnotations` assembly.

```csharp
using System;
using System.ComponentModel.DataAnnotations;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Options;

public class MailOptions
{
    [Required]
    public string Host { get; set; }
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddOptions<MailOptions>()
            .Configure(o => o.Host = null)
            .ValidateDataAnnotations();

        using (var provider = services.BuildServiceProvider())
        {
            try
            {
                MailOptions options = provider.GetRequiredService<IOptions<MailOptions>>().Value;
            }
            catch (OptionsValidationException ex)
            {
                foreach (string failure in ex.Failures)
                    Console.WriteLine(failure); // ... 'The Host field is required.'.
            }
        }
    }
}
```

## Notes

- Validation runs when the options are first created, not at startup.
- Nested objects aren't validated.
- The .NET Framework has no DataAnnotations before 3.5. On `net20` and `net30`, `[Required]` is available, but other attributes such as `[Range]` aren't; derive from `ValidationAttribute` or use `Validate(...)` for those checks.

## Related packages

- `Net4x.Extensions.Options.Library`: the options implementation
- `Net4x.Extensions.Options.ConfigurationExtensions`: binds options to configuration

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
