# Net4x.Text.RegularExpressions

A port of the .NET Core regular expression engine, which brings features such as match timeouts to older versions of the .NET Framework.

## Installation

```xml
<PackageReference Include="Net4x.Text.RegularExpressions" Version="2.5.0.*" />
```

Target frameworks: `net20`, `net30`, `net35`, `net40`.

## Usage

> [!IMPORTANT]
> The types are in **`CuteAnt.Text.RegularExpressions`**, so they don't conflict with the framework's `System.Text.RegularExpressions`.

```csharp
using System;
using CuteAnt.Text.RegularExpressions;

public static class Program
{
    public static void Main()
    {
        var regex = new Regex(@"(?<key>\w+)=(?<value>\w+)", RegexOptions.None, TimeSpan.FromSeconds(1));

        Match match = regex.Match("color=blue");
        Console.WriteLine(match.Groups["key"].Value);   // color
        Console.WriteLine(match.Groups["value"].Value); // blue

        Console.WriteLine(Regex.Replace("a1b22", @"\d+", "#")); // a#b#
    }
}
```

## Notes

- When matching exceeds the timeout, `RegexMatchTimeoutException` is thrown. Always set a timeout for untrusted patterns or input.
- `RegexOptions.Compiled` is accepted but has no effect: patterns are always interpreted.
- These types aren't interchangeable with the framework's, so you can't pass this `Regex` to an API that expects `System.Text.RegularExpressions.Regex`.

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
