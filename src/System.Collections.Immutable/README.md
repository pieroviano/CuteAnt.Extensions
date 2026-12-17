# Net4x.Collections.Immutable

Immutable collections: `ImmutableArray<T>`, `ImmutableList<T>`, `ImmutableDictionary<TKey, TValue>`, and immutable sets, sorted collections, queues and stacks. A port of `System.Collections.Immutable`.

## Installation

```xml
<PackageReference Include="Net4x.Collections.Immutable" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`.

## Usage

```csharp
using System;
using System.Collections.Immutable;

public static class Program
{
    public static void Main()
    {
        ImmutableArray<int> first = ImmutableArray.Create(1, 2, 3);
        ImmutableArray<int> second = first.Add(4);
        Console.WriteLine(first.Length + " " + second.Length); // 3 4

        // Use a builder to make many changes at once
        var builder = ImmutableDictionary.CreateBuilder<string, int>();
        builder["one"] = 1;
        builder["two"] = 2;
        ImmutableDictionary<string, int> map = builder.ToImmutable();
        Console.WriteLine(map["two"]); // 2
    }
}
```

### Known issues

In version `2.5.0.26351`, these members throw `NullReferenceException` on every target framework:

| Type | Members that fail |
| --- | --- |
| `ImmutableList<T>` | `Add`, `AddRange`, `Insert`, `Remove`, `RemoveAt`, `ImmutableList.Create` with items, `ToImmutableList` |
| `ImmutableQueue<T>`, `ImmutableStack<T>` | `Empty` and `Create`, so these types can't be used |
| `ImmutableDictionary<TKey, TValue>` | `SetItem` (use `SetItems`) |
| `ImmutableSortedDictionary<TKey, TValue>` | `SetItem`, `Clear`, `WithComparers`, and `Remove` of the last item |
| `ImmutableHashSet<T>`, `ImmutableSortedSet<T>` | `Clear` (use `Empty`) |

To create or change an `ImmutableList<T>`, use a builder: `ImmutableList.CreateBuilder<T>()` or `list.ToBuilder()`, then `ToImmutable()`.

## Notes

- Methods such as `Add` return a new collection; the original doesn't change. Remember to use the result.
- `default(ImmutableArray<T>)` isn't an empty array: most members throw. Use `ImmutableArray<T>.Empty`.
- `ImmutableInterlocked` updates a shared reference safely from several threads.

## Related packages

- `Net4x.Reflection.Metadata`: uses these collections

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
