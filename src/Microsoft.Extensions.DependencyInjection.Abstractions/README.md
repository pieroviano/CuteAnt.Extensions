# Net4x.Extensions.DependencyInjection.Abstractions

Dependency injection abstractions: `IServiceCollection`, `ServiceDescriptor`, service lifetimes, scopes, and the extension methods that register and resolve services. A port of `Microsoft.Extensions.DependencyInjection.Abstractions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.DependencyInjection.Abstractions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Reference this package from libraries that register services without depending on a container.

```csharp
using System;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;

public interface IClock { DateTime UtcNow { get; } }

public class SystemClock : IClock
{
    public DateTime UtcNow { get { return DateTime.UtcNow; } }
}

public static class ClockServiceCollectionExtensions
{
    public static IServiceCollection AddClock(this IServiceCollection services)
    {
        // Keeps an IClock that the application registered earlier
        services.TryAddSingleton<IClock, SystemClock>();
        return services;
    }
}
```

## Notes

- `TryAdd*`, `Replace` and `RemoveAll` are in `Microsoft.Extensions.DependencyInjection.Extensions`.
- `ServiceCollection` and `BuildServiceProvider()` are in `Net4x.Extensions.DependencyInjection.Library`.

## Related packages

- `Net4x.Extensions.DependencyInjection.Library`: the default container

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
