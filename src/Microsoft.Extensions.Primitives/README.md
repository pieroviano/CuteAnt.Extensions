# Net4x.Extensions.Primitives

Low-level types shared by the other packages: `StringValues`, `StringSegment`, `StringTokenizer` and change tokens. A port of `Microsoft.Extensions.Primitives`.

## Installation

```xml
<PackageReference Include="Net4x.Extensions.Primitives" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`, `net45`, `net451`.

## Usage

```csharp
using System;
using System.Threading;
using Microsoft.Extensions.Primitives;

public static class Program
{
    public static void Main()
    {
        // Zero, one or many strings
        StringValues values = new[] { "a", "b" };
        Console.WriteLine(values.Count + " " + values); // 2 a,b

        // Part of a string, without copying it
        var segment = new StringSegment("Hello, world", 7, 5);
        Console.WriteLine(segment); // world

        // Splits without allocating an array
        foreach (StringSegment part in new StringTokenizer("x;y", new[] { ';' }))
            Console.WriteLine(part); // x, then y

        // Change notification
        var source = new CancellationTokenSource();
        IChangeToken token = new CancellationChangeToken(source.Token);
        token.RegisterChangeCallback(state => Console.WriteLine("Changed"), null);
        source.Cancel(); // Changed
    }
}
```

## Notes

- A change token signals only once. Use `ChangeToken.OnChange` to keep listening with a new token each time.
- The `Span<char>` and `Memory<char>` members of `StringSegment` exist only on `net451`.

## Related packages

- `Net4x.Extensions.FileProviders.Abstractions`: uses change tokens to watch files
- `Net4x.Extensions.Configuration.Abstractions`: uses change tokens to reload

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
