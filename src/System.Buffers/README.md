# Net4x.Buffers

`System.Buffers.ArrayPool<T>`, which rents and reuses arrays to reduce garbage collection. A port of `System.Buffers`.

## Installation

```xml
<PackageReference Include="Net4x.Buffers" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`.

## Usage

```csharp
using System;
using System.Buffers;

public static class Program
{
    public static void Main()
    {
        byte[] buffer = ArrayPool<byte>.Shared.Rent(1000);
        try
        {
            Console.WriteLine(buffer.Length >= 1000); // True
        }
        finally
        {
            ArrayPool<byte>.Shared.Return(buffer);
        }
    }
}
```

## Notes

- `Rent` can return an array longer than requested, and its contents aren't cleared. Track the length you need separately.
- Return each array once, and don't use it afterwards. Pass `clearArray: true` if it held sensitive data.
- The shared pool keeps arrays of up to 1,048,576 elements. Longer ones are allocated and not pooled; use `ArrayPool<T>.Create` to set other limits.

## Related packages

- `Net4x.Extensions.ObjectPool`: pools other kinds of objects

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
