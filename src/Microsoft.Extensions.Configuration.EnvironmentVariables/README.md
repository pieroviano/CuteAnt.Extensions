# Net4x.Extensions.Configuration.EnvironmentVariables

Configuration provider that reads environment variables. A port of `Microsoft.Extensions.Configuration.EnvironmentVariables`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.EnvironmentVariables" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using Microsoft.Extensions.Configuration;

public static class Program
{
    public static void Main()
    {
        // Normally set outside the application
        Environment.SetEnvironmentVariable("MYAPP_Server__Host", "localhost");

        IConfiguration configuration = new ConfigurationBuilder()
            .AddEnvironmentVariables("MYAPP_")
            .Build();

        Console.WriteLine(configuration["Server:Host"]); // localhost
    }
}
```

Call `AddEnvironmentVariables()` without a prefix to load every variable.

## Notes

- A double underscore (`__`) in a variable name becomes the `:` separator. The prefix is removed from the key.
- The prefix is compared after that replacement. If yours contains `__`, write it as `:`: use `"MYAPP:"` for variables named `MYAPP__...`.
- Without a prefix, variables starting with `SQLCONNSTR_`, `SQLAZURECONNSTR_`, `MYSQLCONNSTR_` or `CUSTOMCONNSTR_` are loaded under `ConnectionStrings:`, so `GetConnectionString` can read them.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Configuration.CommandLine`: command-line arguments

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
