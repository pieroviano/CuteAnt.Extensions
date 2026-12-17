# Net4x.Extensions.Configuration.Json

Configuration provider that reads JSON files. A port of `Microsoft.Extensions.Configuration.Json`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Json" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Given this `appsettings.json`, copied to the output directory:

```json
{
  "Server": {
    "Host": "localhost",
    "Ports": [ 80, 443 ]
  }
}
```

```csharp
using System;
using Microsoft.Extensions.Configuration;

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)
            .Build();

        Console.WriteLine(configuration["Server:Host"]);    // localhost
        Console.WriteLine(configuration["Server:Ports:1"]); // 443
    }
}
```

## Notes

- Array elements use their zero-based index as the key.
- Files are parsed with Newtonsoft.Json.
- Relative paths start from the application's base directory. Call `SetBasePath` to change it.
- A missing file throws `FileNotFoundException` unless you pass `optional: true`.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Configuration.Binder`: binding to objects

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
