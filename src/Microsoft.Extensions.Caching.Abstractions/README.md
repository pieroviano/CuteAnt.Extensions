# Net4x.Extensions.Caching.Abstractions

Caching abstractions: `IMemoryCache` for in-process objects and `IDistributedCache` for byte payloads, with the entry options and extension methods that go with them. A port of `Microsoft.Extensions.Caching.Abstractions`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Caching.Abstractions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

Reference this package from libraries that consume a cache; the application chooses the implementation, such as `Net4x.Extensions.Caching.Memory`.

```csharp
using System;
using Microsoft.Extensions.Caching.Memory;

public class PriceService
{
    private readonly IMemoryCache _cache;
    public PriceService(IMemoryCache cache) { _cache = cache; }

    public decimal GetPrice(string sku)
    {
        return _cache.GetOrCreate("price:" + sku, entry =>
        {
            entry.SetAbsoluteExpiration(TimeSpan.FromMinutes(5));
            return LoadPrice(sku);
        });
    }

    private static decimal LoadPrice(string sku) { return 9.99m; }
}
```

## Notes

- `IMemoryCache` is in `Microsoft.Extensions.Caching.Memory`; `IDistributedCache` is in `Microsoft.Extensions.Caching.Distributed`.
- This package contains no cache implementation.

## Related packages

- `Net4x.Extensions.Caching.Memory`: in-memory implementations of both interfaces

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
