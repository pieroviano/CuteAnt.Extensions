# Net4x.Extensions.Configuration.Xml

Configuration provider that reads XML files. A port of `Microsoft.Extensions.Configuration.Xml`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Configuration.Xml" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Given this `settings.xml`, copied to the output directory:

```xml
<settings>
  <Server Host="localhost">
    <Port>8080</Port>
  </Server>
  <Endpoint Name="Admin">
    <Url>/admin</Url>
  </Endpoint>
</settings>
```

```csharp
using System;
using Microsoft.Extensions.Configuration;

public static class Program
{
    public static void Main()
    {
        IConfiguration configuration = new ConfigurationBuilder()
            .AddXmlFile("settings.xml", optional: false, reloadOnChange: true)
            .Build();

        Console.WriteLine(configuration["Server:Host"]);        // localhost
        Console.WriteLine(configuration["Server:Port"]);        // 8080
        Console.WriteLine(configuration["Endpoint:Admin:Url"]); // /admin
    }
}
```

## Notes

- The root element isn't part of the key. Attributes and child elements are both read as values.
- A `Name` attribute adds its value to the key, which lets you repeat an element.
- DTDs and XML namespaces aren't supported.
- Relative paths start from the application's base directory. Call `SetBasePath` to change it.
- A missing file throws `FileNotFoundException` unless you pass `optional: true`.

## Related packages

- `Net4x.Extensions.Configuration.Library`: the configuration implementation
- `Net4x.Extensions.Configuration.Binder`: binding to objects

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
