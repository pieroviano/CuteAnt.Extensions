# Net4x.Extensions.Caching.Memory

In-memory cache: `MemoryCache`, an implementation of `IMemoryCache`, and `MemoryDistributedCache`, an in-process implementation of `IDistributedCache`. A port of `Microsoft.Extensions.Caching.Memory`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Caching.Memory" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using Microsoft.Extensions.Caching.Memory;

public static class Program
{
    public static void Main()
    {
        using (var cache = new MemoryCache(new MemoryCacheOptions()))
        {
            cache.Set("answer", 42, TimeSpan.FromMinutes(5));

            int answer;
            if (cache.TryGetValue("answer", out answer))
                Console.WriteLine(answer); // 42

            string name = cache.GetOrCreate("name", entry =>
            {
                entry.SetSlidingExpiration(TimeSpan.FromMinutes(1));
                return "world";
            });
            Console.WriteLine(name); // world
        }
    }
}
```

With dependency injection, call `services.AddMemoryCache()` to register `IMemoryCache`, or `services.AddDistributedMemoryCache()` to register `IDistributedCache`.

## Notes

- The cache has no size limit by default. If you set `MemoryCacheOptions.SizeLimit`, every entry must specify its size, for example with `entry.SetSize(1)`.
- `MemoryDistributedCache` lives in the current process. It isn't shared between processes or servers.

## Related packages

- `Net4x.Extensions.Caching.Abstractions`: the interfaces and entry options

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
