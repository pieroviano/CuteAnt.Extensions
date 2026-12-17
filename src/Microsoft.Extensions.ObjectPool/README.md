# Net4x.Extensions.ObjectPool

A simple object pool for reusing objects that are expensive to create. A port of `Microsoft.Extensions.ObjectPool`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.ObjectPool" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.Text;
using Microsoft.Extensions.ObjectPool;

public static class Program
{
    public static void Main()
    {
        ObjectPool<StringBuilder> pool = new DefaultObjectPoolProvider().CreateStringBuilderPool();

        StringBuilder builder = pool.Get();
        try
        {
            builder.Append("Hello, ").Append("world");
            Console.WriteLine(builder.ToString()); // Hello, world
        }
        finally
        {
            pool.Return(builder); // Clears the builder
        }
    }
}
```

For other types, derive from `PooledObjectPolicy<T>` to control how objects are created and reset, and pass the policy to `provider.Create(policy)`.

## Notes

- By default, a pool keeps up to twice as many objects as there are processors. Extra objects are left to the garbage collector.
- The pool doesn't limit how many objects can be in use: `Get` creates one when the pool is empty.
- `DefaultPooledObjectPolicy<T>` doesn't reset objects when they're returned.

## Related packages

- `Net4x.Buffers`: pools arrays

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
