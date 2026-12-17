# Net4x.Extensions.DependencyInjection.Library

The default dependency injection container: `ServiceCollection` and `ServiceProvider`, with constructor injection and singleton, scoped and transient lifetimes. A port of `Microsoft.Extensions.DependencyInjection`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.DependencyInjection.Library" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;

public interface IGreeter { string Greet(string name); }

public class Greeter : IGreeter
{
    public string Greet(string name) { return "Hello, " + name; }
}

public class App
{
    private readonly IGreeter _greeter;
    public App(IGreeter greeter) { _greeter = greeter; }
    public void Run() { Console.WriteLine(_greeter.Greet("world")); }
}

public static class Program
{
    public static void Main()
    {
        var services = new ServiceCollection();
        services.AddSingleton<IGreeter, Greeter>();
        services.AddScoped<App>();

        using (var provider = services.BuildServiceProvider(validateScopes: true))
        using (var scope = provider.CreateScope())
        {
            scope.ServiceProvider.GetRequiredService<App>().Run(); // Hello, world
        }
    }
}
```

## Notes

- Pass `validateScopes: true` to detect scoped services that are resolved from the root provider or injected into singletons.
- Disposing the provider or a scope disposes the services it created.
- On `net20`, `net30` and `net35`, use a version later than `2.5.0.26309`. Up to that version, `BuildServiceProvider()` throws `NotSupportedException` on these targets.

## Related packages

- `Net4x.Extensions.DependencyInjection.Abstractions`: the interfaces and registration methods
- `Net4x.Extensions.Options.Library`: strongly typed settings
- `Net4x.Extensions.Logging.Library`: logging

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
