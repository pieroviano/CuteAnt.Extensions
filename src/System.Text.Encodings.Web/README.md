# Net4x.Text.Encodings.Web

Encoders that make text safe to use in HTML, JavaScript strings and URLs. A port of `System.Text.Encodings.Web`.

## Installation

```xml
<PackageReference Include="Net4x.Text.Encodings.Web" Version="2.5.0.*" />
```

Target frameworks: `net40`.

## Usage

```csharp
using System;
using System.Text.Encodings.Web;
using System.Text.Unicode;

public static class Program
{
    public static void Main()
    {
        Console.WriteLine(HtmlEncoder.Default.Encode("<b>Tom & Ann</b>")); // &lt;b&gt;Tom &amp; Ann&lt;/b&gt;
        Console.WriteLine(UrlEncoder.Default.Encode("a b&c"));             // a%20b%26c
        Console.WriteLine(JavaScriptEncoder.Default.Encode("it's"));       // it\u0027s

        // Leave accented Latin letters as they are
        HtmlEncoder encoder = HtmlEncoder.Create(UnicodeRanges.BasicLatin, UnicodeRanges.Latin1Supplement);
        Console.WriteLine(encoder.Encode("caf\u00e9") == "caf\u00e9"); // True
    }
}
```

## Notes

- The default encoders escape everything outside Basic Latin. Use `Create` to allow other Unicode ranges.
- Characters that are dangerous in HTML, such as `<`, `>`, `&` and quotes, are always escaped.
- Use the encoder that matches the place where the text goes. They aren't interchangeable.

## More information

This package is part of [CuteAnt.Extensions](https://github.com/pieroviano/CuteAnt.Extensions), a set of ports of .NET libraries to older versions of the .NET Framework. It's licensed under Apache-2.0.
